# ClickHouse
ClickHouse — колоночная аналитическая БД, заточенная под OLAP-запросы (агрегации, фильтрации по большим объёмам данных). Читает аналитические запросы в десятки раз быстрее PostgreSQL.

## Колоночное хранение vs строковое
- **PostgreSQL (строковое):** данные лежат построчно. Чтобы посчитать `sum(amount)` по миллиарду строк, производится чтение всех строк целиком, включая поля которые не нужны.
```
[id=1, user_id=42, amount=100, country=RU],
[id=2, user_id=43, amount=200, country=US],
...
```
- **ClickHouse (колоночное):** каждая колонка лежит отдельным файлом. Читает только нужные колонки:
```
amount:  [100, 200, 150, 300, ...]
country: [RU,  US,  RU,  DE,  ...]
```

**_Два преимущества:_**
- Читаем в разы меньше данных с диска
- Однотипные данные в колонке **очень хорошо сжимаются**

## OLTP vs OLAP
| | PostgreSQL (OLTP) | ClickHouse (OLAP) |
|---|---|---|
| Операции | INSERT/UPDATE/DELETE | INSERT + SELECT |
| Запросы | Много мелких | Редкие но по миллиардам строк |
| Транзакции | ✅ | ❌ |
| Агрегации | Медленно | Очень быстро |
| Когда | Пользователи, заказы, балансы | Статистика, отчёты, дашборды |

Классическая связка в проде:
```
PostgreSQL (транзакционные данные)
        ↓
Kafka / ETL pipeline
        ↓
ClickHouse (аналитика)
```

## MergeTree — главный движок
При INSERT ClickHouse создаёт на диске отдельный **part** — папку где каждая колонка лежит отдельным файлом:
```
/data/events/
    part_1/
        user_id.bin     ← сжатые данные колонки
        amount.bin
        created_at.bin
        primary.idx     ← разреженный индекс
```

Со временем parts накапливаются и ClickHouse **в фоне мёржит их** в более крупные — отсюда название MergeTree.

### ORDER BY — самое важное решение
При создании таблицы обязательно указывать `ORDER BY` (данные внутри каждого part сортируются по этому ключу). На его основе строится разреженный индекс (`primary.idx`) в котором каждые 8192 строки записывается значение ключа. Если записей больше, чем 8192, то в индексе будет несколько меток.

При запросе `WHERE country = 'RU'` ClickHouse смотрит в индекс и читает **только нужный диапазон**, остальное не трогает. Например, если индекс выглядит так:
```sql
строка 0:      country=DE
строка 8192:   country=DE   <- DE ещё продолжается
строка 16384:  country=RU   <- DE закончился, начался RU
строка 24576:  country=RU   <- RU продолжается
строка 32768:  country=US   <- RU закончился, начался US
```
То строки с 0 до 8191 — `DE`, с 8192 до 16383 — `DE`, с 16384 до 24575 — `RU`, с 24576 до 32767 — `RU`, с 32768 до конца — `US`.

**Важно:** индекс **разреженный**, т.е. между метками данные не проверяются. ClickHouse читает весь гранул (8192 строк) целиком, даже если нужных строк там только 100. Это осознанный компромисс **маленький индекс в памяти** vs **точность поиска**. В отличие от PostgreSQL B-tree который ведёт до конкретной строки, ClickHouse ведёт только до ближайшей метки.

**Правило:** ORDER BY выбирать по полям которые чаще всего в WHERE. Если необходимо фильтровать по нескольким полям, сначала то у которого меньше уникальных значений:
```sql
ORDER BY (country, user_id, created_at)
-- country (их мало: RU/US/DE) → user_id (много) → created_at
```

Если ORDER BY не совпадает с условиями WHERE, то ClickHouse придется делать full scan всей таблицы.

### Создание таблицы
```sql
CREATE TABLE events (
    user_id    UInt64,
    event_type String,
    amount     Float64,
    country    String,
    created_at DateTime
) ENGINE = MergeTree()
ORDER BY (country, user_id, created_at)
PARTITION BY toYYYYMM(created_at);  -- опционально: партиционирование по месяцам
```

### Партиционирование
`PARTITION BY` разбивает данные на логические части; запрос за конкретный месяц читает только нужную партицию:
```sql
-- Читает только партицию 2024-01, остальные не трогает
SELECT sum(amount) FROM events
WHERE created_at >= '2024-01-01' AND created_at < '2024-02-01'
```

## Специализированные движки
### ReplacingMergeTree (эмуляция UPDATE)
Вместо UPDATE вставляет новую строку с тем же ключом. При мёрже оставляет только последнюю версию (по указанной колонке версии):
```sql
CREATE TABLE users_log (
    user_id  UInt64,
    email    String,
    version  UInt64
) ENGINE = ReplacingMergeTree(version)
ORDER BY user_id;

-- Обновление через новую вставку
INSERT INTO users_log VALUES (42, 'old@mail.ru', 1);
INSERT INTO users_log VALUES (42, 'new@mail.ru', 2);
-- После мёржа останется только вторая строка
```

**Важно:** мёрж происходит в фоне и не сразу (до мёржа обе строки существуют). Для гарантированной дедупликации при чтении следует использовать `FINAL`:
```sql
SELECT * FROM users_log FINAL WHERE user_id = 42;
-- FINAL медленнее — дедуплицирует прямо при чтении
```

### SummingMergeTree (автоматическая агрегация)
При мёрже суммирует числовые колонки у строк с одинаковым `ORDER BY` ключом. Как итог, миллиард строк преобразуется в одну строка на каждую комбинацию ключей:
```sql
CREATE TABLE page_views (
    url   String,
    date  Date,
    views UInt64
) ENGINE = SummingMergeTree(views)
ORDER BY (url, date);

INSERT INTO page_views VALUES ('/home', '2024-01-01', 100);
INSERT INTO page_views VALUES ('/home', '2024-01-01', 50);
INSERT INTO page_views VALUES ('/home', '2024-01-01', 200);
-- После мёржа: /home | 2024-01-01 | 350
```

### Сравнение движков
| Движок | Зачем |
|---|---|
| `MergeTree` | Базовый, для большинства задач |
| `ReplacingMergeTree` | Эмуляция UPDATE — оставляет последнюю версию |
| `SummingMergeTree` | Автоматическая агрегация счётчиков при мёрже |

## Основной синтаксис
```sql
-- Создание таблицы
CREATE TABLE events (
    user_id    UInt64,
    event_type String,
    amount     Float64,
    country    LowCardinality(String),  -- оптимизация для полей с малым кол-вом уникальных значений
    created_at DateTime
) ENGINE = MergeTree()
ORDER BY (country, user_id, created_at)
PARTITION BY toYYYYMM(created_at)
TTL created_at + INTERVAL 1 YEAR;  -- автоудаление старых данных

-- Вставка (всегда батчами, не по одной строке!)
INSERT INTO events VALUES (1, 'click', 100.0, 'RU', now());
INSERT INTO events SELECT * FROM staging_events;

-- Агрегации
SELECT
    country,
    count()           AS total_events,
    sum(amount)       AS total_amount,
    avg(amount)       AS avg_amount,
    -- `uniq(user_id)` - приближённый count distinct, который быстрее обычного `count(distinct user_id)`
    -- но имеет, погрешность 2-3% (использует алгоритм `HyperLogLog`)
    uniq(user_id)     AS unique_users  
FROM events
WHERE created_at >= '2024-01-01'
GROUP BY country
ORDER BY total_amount DESC;

-- Мутации (они асинхронны, выполняются в фоне)
ALTER TABLE events UPDATE amount = 0 WHERE user_id = 42;
ALTER TABLE events DELETE WHERE created_at < '2020-01-01';

-- Посмотреть статус мутаций
SELECT * FROM system.mutations WHERE table = 'events';

-- Принудительный мёрж (в проде не злоупотреблять)
OPTIMIZE TABLE events FINAL;
```

## EXPLAIN (анализ запросов)
```sql
-- Базовый план запроса
EXPLAIN SELECT sum(amount) FROM events WHERE country = 'RU';

-- С деталями использования индекса (самый полезный)
EXPLAIN indexes = 1 SELECT sum(amount) FROM events WHERE country = 'RU';

-- Pipeline выполнения
EXPLAIN PIPELINE SELECT sum(amount) FROM events WHERE country = 'RU';
```

`EXPLAIN indexes = 1` показывает:
```
ReadFromMergeTree
  Indexes:
    PrimaryKey
      Condition: (country in ['RU', 'RU'])
      Parts: 2/10        ← читает 2 parts из 10
      Granules: 5/120    ← читает 5 гранул из 120
```

**Parts: 10/10** и **Granules: 120/120** — индекс не работает, идёт full scan. Нужно смотреть на ORDER BY.

## Системные таблицы
```sql
-- История запросов — самые медленные
SELECT
    query,
    read_rows,
    formatReadableSize(read_bytes) AS read_size,
    query_duration_ms
FROM system.query_log
WHERE type = 'QueryFinish'
  AND query LIKE '%events%'
ORDER BY query_duration_ms DESC
LIMIT 10;

-- Информация о parts таблицы
SELECT
    partition,
    count()                        AS parts_count,
    sum(rows)                      AS total_rows,
    formatReadableSize(sum(bytes)) AS size
FROM system.parts
WHERE table = 'events' AND active = 1
GROUP BY partition
ORDER BY partition;

system.query_log    -- история всех запросов
system.parts        -- информация о parts таблиц
system.mutations    -- статус ALTER UPDATE/DELETE
system.processes    -- текущие выполняющиеся запросы
system.replicas     -- статус репликации
system.errors       -- последние ошибки
```

## Пример анализа медленного запроса
**Ситуация:** запрос тормозит:
```sql
SELECT sum(amount) FROM events WHERE country = 'RU' AND created_at >= '2024-01-01';
```

### Шаг 1
Cмотрим сколько реально читает:
```sql
SELECT read_rows, formatReadableSize(read_bytes) AS read_size, query_duration_ms
FROM system.query_log
WHERE type = 'QueryFinish' AND query LIKE '%sum(amount)%'
ORDER BY event_time DESC LIMIT 1;
-- read_rows: 1,000,000,000 — явно full scan
```

### Шаг 2
Проверяем EXPLAIN:
```sql
EXPLAIN indexes = 1 SELECT sum(amount) FROM events WHERE country = 'RU';
-- Parts: 100/100, Granules: 5000/5000 — индекс не помог вообще
```

### Шаг 3
Находим причину: `ORDER BY` таблицы имеет вид `(user_id, created_at)`, а фильтруем по `country` которого в ORDER BY нет, в итоге ClickHouse читает всё.

### Шаг 4
Производим исправление, добавляем в `ORDER BY` столбец `country`:
```sql
-- Вариант 1: поменять ORDER BY под реальные запросы
ORDER BY (country, created_at, user_id)

-- Вариант 2: партиционирование
PARTITION BY (country, toYYYYMM(created_at))
```

## Шардирование
Шарды настраиваются через конфиг на сервере (`config.xml`):
```xml
<remote_servers>
    <my_cluster>
        <shard>
            <replica><host>clickhouse-1</host><port>9000</port></replica>
        </shard>
        <shard>
            <replica><host>clickhouse-2</host><port>9000</port></replica>
        </shard>
        <shard>
            <replica><host>clickhouse-3</host><port>9000</port></replica>
        </shard>
    </my_cluster>
</remote_servers>
```

Локальная таблица создаётся на каждом сервере, а Distributed представляет собой фасад поверх них:

```sql
-- Локальная таблица на каждом шарде
CREATE TABLE events_local (...) ENGINE = MergeTree() ORDER BY (...);

-- Distributed таблица — сама данные не хранит, только маршрутизирует
CREATE TABLE events AS events_local
ENGINE = Distributed(
    my_cluster,    -- имя кластера из конфига
    default,       -- база данных
    events_local,  -- локальная таблица
    cityHash64(user_id)  -- ключ шардирования
);
```

### Ключи шардирования
- `rand()`: случайный, равномерное распределение (подходит когда запросы всегда по всем данным):
```sql
ENGINE = Distributed(my_cluster, default, events_local, rand())
```
- `user_id`: все события одного юзера на одном шарде (подходит для запросов по конкретному юзеру):
```sql
ENGINE = Distributed(my_cluster, default, events_local, user_id)
```
- `cityHash64(user_id)` (хэш): равномернее чем просто user_id:
```sql
ENGINE = Distributed(my_cluster, default, events_local, cityHash64(user_id))
```

При SELECT Distributed опрашивает все шарды параллельно и объединяет результат.

## LowCardinality — оптимизация для колонок с малым числом уникальных значений
`LowCardinality` представляет собой обёртку над типом данных которая дает понять ClickHouse, что в колонке мало уникальных значений. Под капотом ClickHouse превращает это в **dictionary encoding**, как итог, вместо хранения строки "RU" миллиард раз, хранится словарь:
```
Словарь: { 0: "RU", 1: "US", 2: "DE" }
Данные:  [ 0, 0, 1, 0, 2, 1, 0, 0, ... ]  <- числа вместо строк
```

Числа вместо строк дают:
- **меньше места** на диске;
- **быстрее сравнение** (число сравнивать быстрее чем строку);
- **лучше сжатие** (повторяющиеся числа сжимаются отлично);

**Правило:** использовать если уникальных значений меньше 10,000:

```sql
-- Хорошо для LowCardinality
country    LowCardinality(String)  -- ~200 стран
status     LowCardinality(String)  -- active, inactive, banned
event_type LowCardinality(String)  -- click, buy, scroll
platform   LowCardinality(String)  -- ios, android, web

-- Плохо для LowCardinality
email      String   -- у каждого юзера свой
url        String   -- миллионы уникальных URL
user_agent String   -- огромное количество вариантов
```

Если уникальных значений много — словарь разрастается и выигрыша нет, только накладные расходы.

## Materialized View — предагрегация данных
Materialized View представляет собой **триггер** + **отдельная таблица**. При каждом INSERT в исходную таблицу автоматически считает агрегацию и пишет результат в отдельную таблицу. В отличие от PostgreSQL где View просто сохранённый запрос который выполняется каждый раз, в ClickHouse результат уже посчитан и хранится на диске.

Если провести аналогию, есть миллиард чеков из магазина, каждый раз считать итог по всем чекам занимает очень много времени. Materialized View — это кассир который **сразу при получении чека** добавляет сумму в итоговый журнал. Когда нужен итог, смотришь в журнал, не перебираешь все чеки.

### Пример
Есть таблица заказов интернет-магазина — миллиарды строк:

```sql
CREATE TABLE orders (
    order_id   UInt64,
    user_id    UInt64,
    amount     Float64,
    country    LowCardinality(String),
    created_at DateTime
) ENGINE = MergeTree()
ORDER BY (country, user_id, created_at);
```

Часто нужен такой запрос — читает миллиарды строк каждый раз:
```sql
SELECT country, sum(amount), count()
FROM orders
GROUP BY country;
```

Создаём Materialized View:
```sql
-- 1. Таблица куда будут писаться агрегаты
CREATE TABLE orders_by_country (
    country     LowCardinality(String),
    total       Float64,
    cnt         UInt64,
    date        Date
) ENGINE = SummingMergeTree(total, cnt)
ORDER BY (country, date);

-- 2. Materialized View — триггер который считает агрегаты при каждом INSERT
CREATE MATERIALIZED VIEW orders_by_country_mv
TO orders_by_country
AS SELECT
    country,
    sum(amount) AS total,
    count()     AS cnt,
    toDate(created_at) AS date
FROM orders
GROUP BY country, date;
```

Теперь вместо миллиардов строк читаем только агрегаты:
```sql
SELECT country, sum(total), sum(cnt)
FROM orders_by_country
GROUP BY country;
```

### Что происходит по этапам
**_Этап 1_** (первый батч INSERT):
```sql
INSERT INTO orders VALUES
(1, 42, 1500.0, 'RU', '2024-01-01 10:00:00'),
(2, 43, 3200.0, 'US', '2024-01-01 10:01:00'),
(3, 44, 800.0,  'RU', '2024-01-01 10:02:00');
```

Materialized View срабатывает и пишет в `orders_by_country`:
```
country | total  | cnt | date
RU      | 2300.0 | 2   | 2024-01-01   ← 1500 + 800
US      | 3200.0 | 1   | 2024-01-01
```

**_Этап 2_:** (второй батч INSERT):
```sql
INSERT INTO orders VALUES
(4, 45, 500.0,  'RU', '2024-01-01 11:00:00'),
(5, 46, 1200.0, 'US', '2024-01-01 11:01:00');
```

Materialized View снова срабатывает, в `orders_by_country` появляется новый part:
```
country | total  | cnt | date
RU      | 2300.0 | 2   | 2024-01-01   ← part 1
US      | 3200.0 | 1   | 2024-01-01   ← part 1
RU      | 500.0  | 1   | 2024-01-01   ← part 2 (мёрж ещё не случился!)
US      | 1200.0 | 1   | 2024-01-01   ← part 2
```

**_Этап 3_** (SELECT до мёржа):
Если сделать SELECT без `sum()`, получается **неправильный** результат:
```sql
SELECT country, total, cnt FROM orders_by_country;
-- RU | 2300.0 | 2   <- две строки для RU!
-- US | 3200.0 | 1
-- RU | 500.0  | 1   <- неправильно
-- US | 1200.0 | 1
```

**Правильный SELECT** — всегда с `sum()`:
```sql
SELECT country, sum(total), sum(cnt)
FROM orders_by_country
GROUP BY country;
-- RU | 2800.0 | 3   <- правильно в любом случае
-- US | 4400.0 | 2
```

**_Этап 4_** (после мёржа):
SummingMergeTree схлопывает строки с одинаковым `(country, date)`:
```
country | total  | cnt | date
RU      | 2800.0 | 3   | 2024-01-01   ← одна строка
US      | 4400.0 | 2   | 2024-01-01   ← одна строка
```

**Возникает вопрос:** зачем SummingMergeTree если Materialized View уже агрегирует?
Materialized View агрегирует **внутри одного батча**. Но каждый батч пишет новый part, как итог, со временем таблица агрегатов накапливает тысячи частичных результатов. SummingMergeTree при мёрже автоматически схлопывает их в одну строку на каждый ключ, не давая таблице расти бесконечно.

Итого два механизма работают вместе:
- **Materialized View** — агрегирует при записи, избавляет от необходимости читать исходную таблицу
- **SummingMergeTree** — схлопывает накопившиеся parts, держит агрегированную таблицу компактной
- **sum() в SELECT** — страховка на случай если мёрж ещё не произошёл

## TTL (Time-To-Live)
Аавтоматическое удаление данных по истечении времени (физически удаляется при мёрже, не сразу).
- **TTL на таблицу** удаляет строки целиком:
```sql
CREATE TABLE logs (
    service    LowCardinality(String),
    message    String,
    created_at DateTime
) ENGINE = MergeTree()
ORDER BY (service, created_at)
TTL created_at + INTERVAL 1 YEAR;  -- удалить через год после created_at
```
- **TTL на колонку** удаляет только конкретное поле, строка остаётся (полезно для GDPR, чтобы персональные данные удалялись автоматически):
```sql
CREATE TABLE users (
    user_id    UInt64,
    email      String,
    phone      String TTL created_at + INTERVAL 1 YEAR,  -- телефон удалится через год
    created_at DateTime
) ENGINE = MergeTree()
ORDER BY user_id;
```
- **Tiered storage** позволяет установить разные правила для разных периодов. Горячие данные на быстром диске, холодные на дешёвом:
```sql
TTL
    created_at + INTERVAL 1 MONTH TO DISK 'ssd',   -- месяц на быстром SSD
    created_at + INTERVAL 1 YEAR  TO DISK 'hdd',   -- год на медленном HDD
    created_at + INTERVAL 3 YEAR  DELETE;           -- через 3 года удалить
```

Диски настраиваются в `config.xml` на сервере; ClickHouse не знает физически что это за диск, просто пишет по указанному пути:
```xml
<storage_configuration>
    <disks>
        <ssd>
            <path>/mnt/ssd/clickhouse/</path>
        </ssd>
        <hdd>
            <path>/mnt/hdd/clickhouse/</path>
        </hdd>
        <!-- S3 как диск является популярной схемой для экономии на хранении -->
        <s3_cold>
            <type>s3</type>
            <endpoint>https://s3.amazonaws.com/my-bucket/</endpoint>
            <access_key_id>...</access_key_id>
            <secret_access_key>...</secret_access_key>
        </s3_cold>
    </disks>

    <policies>
        <tiered>
            <volumes>
                <hot>
                    <disk>ssd</disk>
                </hot>
                <cold>
                    <disk>hdd</disk>
                </cold>
            </volumes>
        </tiered>
    </policies>
</storage_configuration>
```

После настройки дисков их имена можно использовать в правилах TTL:
```sql
TTL
    created_at + INTERVAL 1 MONTH TO DISK 'ssd',
    created_at + INTERVAL 1 YEAR  TO DISK 's3_cold',  -- автоматически в S3
    created_at + INTERVAL 3 YEAR  DELETE;
```

## ClickHouse vs PostgreSQL
**ClickHouse:**
- аналитика, отчёты, дашборды;
- данные только растут (события, логи, метрики);
- запросы — агрегации по большим диапазонам дат.

**PostgreSQL:**
- транзакционные данные (пользователи, заказы, балансы);
- частые UPDATE/DELETE;
- нужны JOIN между разными сущностями;
- важна консистентность данных.
