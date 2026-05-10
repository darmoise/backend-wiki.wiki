# Scylla
Scylla распределённая NoSQL БД, совместимая с Apache Cassandra по протоколу (CQL), но переписанная на C++ с использованием фреймворка Seastar.

## Scylla vs Cassandra
Cassandra написана на Java, главная проблема в проде это **GC паузы**. JVM периодически останавливает всё (Stop-The-World) и собирает мусор в связи с чем латентность скачет непредсказуемо.
Scylla написана на C++, как итог, нет JVM, нет GC, нет STW пауз. Латентность предсказуемая и стабильная.
Дополнительно Scylla использует **Seastar** (каждое ядро CPU работает независимо и обслуживает свой набор данных). 

Никаких блокировок между ядрами:
```
Cassandra:
Ядро 1 ──┐
Ядро 2 ──┤── общая память ── GC паузы, локи
Ядро 3 ──┘

Scylla (Seastar):
Ядро 1 -> свои данные, своя память
Ядро 2 -> свои данные, своя память
Ядро 3 -> свои данные, своя память
```

Совместима с Cassandra по протоколу => можно мигрировать без изменения кода.

## Архитектура (кольцо и consistent hashing)
Scylla использует **кольцо (ring)** для распределения данных между узлами. Каждый узел отвечает за диапазон токенов на кольце.

При записи данных:
```
hash(partition_key) -> токен -> узел на кольце
```
Если узлов мало и распределение неравномерное, то каждый узел получает несколько позиций на кольце (**vnodes**), что выравнивает нагрузку.

## Replication Factor (RF)
Сколько копий каждого partition хранится на разных узлах:
```
RF = 3:
Partition (user_id=42) хранится на узлах 1, 2, 3
```
Если узел 1 упал, то данные всё равно есть на узлах 2 и 3.

## Модель данных — Partition Key и Clustering Key
PRIMARY KEY состоит из двух частей:
- **Partition key:** определяет на какой узел попадут данные (по нему хэшируется токен и находится узел на кольце);
- **Clustering key:** определяет порядок данных **внутри** одного partition. Данные внутри партиции хранятся отсортированными по **clustering key** (запросы с ORDER BY по этим полям очень быстрые).

**_Грубая аналогия:_**
```
Partition key = номер ящика (на каком узле лежит)
Clustering key = порядок файлов внутри ящика (как отсортированы)
```

**_Кейс:_**
```sql
CREATE TABLE events (
    user_id    UUID,
    event_type TEXT,
    created_at TIMESTAMP,
    data       TEXT,
    PRIMARY KEY (???, event_type, created_at)
);
```

Хорошим **partition key** для этой таблицы будет user_id (много уникальных значений -> равномерное распределение по узлам).

Но один partition не может бесконечно расти: все события одного user_id лежат на одном узле в одном partition. 
Если у одного юзера миллиард событий, то этот partition становится огромным, один узел перегружен чтением/записью именно этого юзера, в итоге возникает **hot partition**.
Чтобы этого избежать добавим поле `bucket`, который будет представлять собой временной промежуток (**минус:** при запросе всех событий юзера нужно читать все buckets).

**_Пример PRIMARY KEY:_**
```sql
PRIMARY KEY ((user_id, bucket), event_type, created_at)
--           ^^^^^^^^^^^^^^^^   ^^^^^^^^^^^^^^^^^^^^^^
--           PARTITION KEY      CLUSTERING KEY
```

**_Пример данных:_**
```
Partition (user_id=42, bucket=2024-01):
    click  | 2024-01-01 10:00  | data...
    click  | 2024-01-01 10:05  | data...
    buy    | 2024-01-01 11:00  | data...
    scroll | 2024-01-01 11:30  | data...
```

## Query-driven design
В Scylla/Cassandra схема проектируется **под запросы**, а не под данные. Сначала необходимо прийти к выводу, какие запросы будут делаться, а потом уже проектировать схему (в отличие от PostgreSQL где сначала проектируется модель данных, а потом уже пишутся запросы).

**Причина:** нет JOIN, нет произвольных WHERE, как итог, можно фильтровать только по **partition key** и **clustering key**.

## Выбор Partition Key — Hot Partition проблема
Плохой **partition key** приводит к тому, что **все данные на одном узле**, это приводит к **hot partition**, когда один узел перегружен, остальные простаивают.

**Правило:** partition key должен иметь много уникальных значений и равномерное распределение:
```sql
-- ❌ Плохо (всего 3 уникальных значения)
PRIMARY KEY (event_type, ...)  -- click, buy, scroll

-- ✅ Хорошо (много уникальных значений, равномерное распределение)
PRIMARY KEY (user_id, ...)
```

### Bucket — решение для больших партиций
Если один user_id генерирует огромное количество данных, то partition растёт бесконечно и один узел перегружен. 

Решением является добавление **bucket**:
```sql
PRIMARY KEY ((user_id, bucket), event_type, created_at)
```

Bucket формируется в коде при INSERT:
```java
// По времени (все события юзера за месяц на одном partition)
String bucket = YearMonth.from(event.getCreatedAt()).toString(); // "2024-01"

session.execute(
    "INSERT INTO events (user_id, bucket, event_type, created_at, data) VALUES (?, ?, ?, ?, ?)",
    userId, bucket, eventType, createdAt, data
);
```

Данные одного юзера размазаны по нескольким партициям и узлам.

**Минус** этого подхода в том, что при запросе всех событий юзера нужно читать все buckets:
```java
// Несколько запросов вместо одного
List<String> buckets = List.of("2024-01", "2024-02", "2024-03");
```

Bucket по дате удобен не только для распределения нагрузки, но и для **эффективного удаления** старых данных (удалить целый partition дёшево):
```sql
-- Дорого (множество tombstones)
DELETE FROM events WHERE user_id = 42 AND created_at < '2024-01-01';

-- Дёшево (один tombstone на весь partition)
DELETE FROM events WHERE user_id = 42 AND bucket = '2023-12';
```

## Уровни консистентности
Так как данные реплицированы на RF узлах необходимо выбрать количество узлов, которые должны подтвердить операцию:

| Уровень | Поведение | Когда |
|---|---|---|
| ONE | Достаточно 1 узла | Скорость важнее точности (счётчики просмотров) |
| QUORUM | Большинство (RF/2 + 1) | Баланс скорости и консистентности — дефолт |
| ALL | Все узлы | Почти никогда в проде — один упавший узел блокирует всё |

При RF=3, QUORUM=2:
```
Запись подтверждена на 2 узлах из 3
Чтение с 2 узлов из 3
Всегда минимум 1 узел пересекается -> данные всегда актуальные
```

- **QUORUM запись + QUORUM чтение** = **_strong consistency_** (всегда читаются последние данные);
- **ONE запись + ONE чтение** = **_eventual consistency_** (можно прочитать устаревшие данные если запись ещё не реплицировалась).

## Tombstones
При DELETE данные не удаляются сразу, Scylla записывает **tombstone** (переводится, как "надгробие"). Причина проста, при немедленном удалении, узел, который был недоступен в момент удаления, "воскресит" данные когда поднимется обратно. 
Tombstone реплицируется как обычные данные (все узлы получают информацию об удалении).

Физически данные удаляются при **compaction**, но только если tombstone старше **gc_grace_seconds** (по умолчанию 10 дней): времени, чтобы все узлы гарантированно получили tombstone.

### Проблема с tombstones
```sql
DELETE FROM events WHERE user_id = 42;
-- Создаёт миллион tombstones (по одному на каждую строку)
```

При SELECT Scylla читает **все tombstones** чтобы понять что удалено. Миллион tombstones = миллион лишних чтений = запросы тормозят.

### Как избегать
- **TTL вместо DELETE** (tombstones создаются равномерно):
```sql
INSERT INTO events (user_id, event_type, created_at)
VALUES (42, 'click', toTimestamp(now()))
USING TTL 2592000;  -- умрёт через 30 дней
```
- **Soft delete** в случае, если пользователь может удалить запись в любой момент (например сервис заметок), вместо DELETE следует ставить флаг:
```sql
-- Никаких tombstones (просто обновление поля)
UPDATE notes SET is_deleted = true WHERE user_id = 42 AND note_id = 1;
```
- **Удалять партициями** (удаление целого partition создаёт один tombstone вместо миллиона).

### Когда Scylla не лучший выбор
Если в твоём сервисе пользователи часто удаляют данные в произвольный момент (сервис заметок, корзина товаров), то Scylla не оптимальна. Она заточена под данные которые в основном только добавляются, для таких сценариев лучше PostgreSQL.

## Compaction Strategies
Scylla периодически объединяет файлы на диске, удаляет tombstones и освобождает место. Этот процесс называется **compaction** (аналог мёржа в ClickHouse).

- **STCS (Size Tiered)** объединяет файлы похожего размера (маленькие файлы мёржатся в средние, средние в большие):
```
[1MB][1MB][1MB][1MB] → [4MB]
[4MB][4MB][4MB][4MB] → [16MB]
```
- **LCS (Leveled):** данные организованы по уровням (каждый уровень в 10 раз больше предыдущего, внутри уровня файлы не перекрываются):
```
Level 0: [новые данные]
Level 1: [  10MB, без перекрытий  ]
Level 2: [      100MB, без перекрытий      ]
```
- **TWCS (Time Window)** объединяет данные в временные окна (все данные за один час/день/неделю в одном файле):
```
[данные за январь] [данные за февраль] [данные за март]
```

### STCS vs LCS vs TWCS
| Стратегия  | Как работает | Плюсы | Минусы | Когда |
|------------|---|---|---|---|
| **STCS**   | Объединяет файлы похожего размера | Быстрая запись | Много места, медленное чтение | Много записей, чтение редкое |
| **LCS**    | Данные по уровням, каждый в 10x больше | Быстрое чтение, мало места | Медленная запись | Много чтений, данные обновляются |
| **TWCS**   | Данные в временных окнах | Эффективное удаление по TTL — весь файл целиком | Плохо для неупорядоченных по времени данных | Timeseries + TTL (логи, события) |

Для **таблицы событий с bucket по месяцам и TTL** следует использовать **TWCS** (когда TTL истекает для временного окна, Scylla удаляет файл целиком без tombstones).

## Репликация и топология
Keyspace можно сравнить с схемой/базой данных в PostgreSQL, но здесь настраивается **replication factor** и стратегия репликации:
```sql
-- SimpleStrategy стоит применять для одного дата-центра (dev/test)
CREATE KEYSPACE my_app
WITH replication = {
    'class': 'SimpleStrategy',
    'replication_factor': 3
};

-- NetworkTopologyStrategy стоит применять для прода
CREATE KEYSPACE my_app
WITH replication = {
    'class': 'NetworkTopologyStrategy',
    'dc1': 3,  -- 3 реплики в первом дата-центре
    'dc2': 3   -- 3 реплики во втором дата-центре
};
```

**_Список страгений:_**
- **SimpleStrategy:** размещает реплики на следующих узлах кольца, не ничего знает про дата-центры (используется для dev/test);
- **NetworkTopologyStrategy:** знает про топологию сети, гарантирует что реплики попадут в **разные** дата-центры (если один упал, данные можно будет получить из другого).

В проде **всегда NetworkTopologyStrategy** следует использовать даже если дата-центр один, так как потом проще будет добавить второй ДЦ без миграции схемы.

## Особенности фильтрации
В Scylla нельзя фильтровать по произвольным колонкам (только по **partition key** и **clustering key**) из-за того, что Scylla не знает на каких узлах искать данные без **partition key**.

### ALLOW FILTERING
Этот флаг говорит Scylla читать все данные и фильтровать на лету (при миллиарде строк будет читаться миллиард строк => огромная нагрузка на все узлы):
```sql
-- ❌ Вернёт ошибку (amount не входит в PRIMARY KEY)
SELECT * FROM events WHERE amount > 100;

-- ✅ Выполнится, но прочитает ВСЮ таблицу
SELECT * FROM events WHERE amount > 100 ALLOW FILTERING;
```

Использование `ALLOW FILTERING` в проде говорит о том, что схема спроектирована неправильно под этот запрос.

### Secondary Index
Выглядит как решение, но только прячет проблему:
```sql
CREATE INDEX ON events (amount);
SELECT * FROM events WHERE amount > 100;  -- работает без ALLOW FILTERING
```

Под капотом работает сл. образом: отдельная скрытая таблица где `amount` становится **partition key**. 
**_При запросе два round-trip:_** 
- Скрытая таблицу на всех узлах;
- Запрос к реальным данным. 

При большой таблице будет работать медленно, но такой подход может быть оправдан для следующих случаев:
- Редкие запросы;
- Высокая кардинальность (количество уникальных значений в колонке) колонки;
- Небольшая таблица.

**В общем случае** правильным решением будет создание отдельной таблицы, заточенной под запрос:
```sql
-- Основная таблица
CREATE TABLE events (
    user_id    UUID,
    bucket     TEXT,
    event_type TEXT,
    created_at TIMESTAMP,
    amount     FLOAT,
    PRIMARY KEY ((user_id, bucket), event_type, created_at)
);

-- Отдельная таблица для запросов по amount
CREATE TABLE events_by_amount (
    amount_bucket INT,  -- amount округлена до сотен: 100, 200, 300...
    amount        FLOAT,
    user_id       UUID,
    created_at    TIMESTAMP,
    PRIMARY KEY (amount_bucket, amount, user_id)
);
```

## Восстановление консистентности
### Read Repair
При чтении Scylla опрашивает несколько узлов и сравнивает результаты, если данные расходятся, то возвращает актуальные (по timestamp) и **в фоне** обновляет отставший узел:
```
Клиент читает данные (QUORUM)
        ↓
Узел 1: timestamp=1704067200  <- новее
Узел 3: timestamp=1704067100  <- старее
        ↓
Клиент получает данные с узла 1
В фоне: узел 3 получает актуальные данные
```

Актуальность определяется по **timestamp** каждой записи (его Scylla проставляет автоматически в микросекундах). Больший timestamp = актуальные данные (Last Write Wins).
**Важно отметить**, что часы на узлах должны быть синхронизированы через **NTP**: рассинхронизация часов -> неправильное определение актуальных данных -> потеря данных молча.

Read repair срабатывает только для читаемых данных. Данные которые давно никто не читает не починятся.

### Hinted Handoff
Пока узел недоступен координатор сохраняет **hints**; когда узел поднимется, отправит ему пропущенные записи:
```
Узел 3 упал
        ↓
Координатор сохраняет hint:
"для узла 3: user_id=42, data=..., timestamp=..."
        ↓
Узел 3 поднялся -> координатор отправляет накопленные hints
        ↓
Узел 3 догнал остальных
```

**Ограничение:** hints хранятся по умолчанию 3 часа, если узел лежал дольше, hints протухнут и нужен будет repair.

### Anti-Entropy Repair
Ручной (или по расписанию) инструмент полной синхронизации узлов. Использует **Merkle tree**, который сравнивает хеши данных между репликами и синхронизирует только расходящиеся диапазоны:

```bash
nodetool repair my_keyspace my_table
```

**Обязательно запускать раз в gc_grace_seconds (10 дней)**, иначе tombstones истекут на живых узлах раньше чем упавший узел их получит, и удалённые данные "воскреснут".

| Механизм | Когда срабатывает | Ограничение |
|---|---|---|
| **Hinted handoff** | Пока узел недоступен | Только короткий даунтайм (часы) |
| **Read repair** | При чтении данных | Только читаемые данные |
| **Anti-entropy repair** | Вручную / по расписанию | Нужно запускать регулярно |

## Синтаксис CQL

### Keyspace
```sql
CREATE KEYSPACE my_app
WITH replication = {
    'class': 'NetworkTopologyStrategy',
    'dc1': 3
};

USE my_app;
```

### Таблицы
```sql
-- Создание таблицы
CREATE TABLE events (
    user_id    UUID,
    bucket     TEXT,
    event_type TEXT,
    created_at TIMESTAMP,
    amount     FLOAT,
    data       TEXT,
    PRIMARY KEY ((user_id, bucket), event_type, created_at)
) WITH CLUSTERING ORDER BY (event_type ASC, created_at DESC)
  AND compaction = {'class': 'TimeWindowCompactionStrategy',
                    'compaction_window_size': '1',
                    'compaction_window_unit': 'MONTHS'}
  AND default_time_to_live = 2592000;  -- TTL по умолчанию 30 дней

-- Посмотреть схему таблицы
DESCRIBE TABLE events;

-- Изменить таблицу
ALTER TABLE events ADD new_column TEXT;
```

### INSERT
```sql
-- Обычная вставка
INSERT INTO events (user_id, bucket, event_type, created_at, amount, data)
VALUES (uuid(), '2024-01', 'click', toTimestamp(now()), 100.0, 'some data');

-- С TTL
INSERT INTO events (user_id, bucket, event_type, created_at, amount)
VALUES (uuid(), '2024-01', 'click', toTimestamp(now()), 100.0)
USING TTL 2592000;  -- 30 дней

-- Вставляется только если не существует
INSERT INTO events (user_id, bucket, event_type, created_at)
VALUES (uuid(), '2024-01', 'click', toTimestamp(now()))
IF NOT EXISTS;
```

### SELECT
```sql
-- Обязательно указывать все поля, 
-- которые входят в partition key, 
-- чтобы Scylla знала на какой узел идти.
-- Это связано с тем, что Scylla берёт partition key, 
-- хэширует его и точно знает на каком узле лежат данные. 
-- Если partition key неполный, то 
-- хэш будет другой => узел другой => данные не там
SELECT * FROM events
WHERE user_id = 42 AND bucket = '2024-01';

-- Фильтрация по clustering key,
-- причем в исходном порядке (как указали при создании таблицы),
-- иначе будет ошибка, но можно указать только первый.
SELECT * FROM events
WHERE user_id = 42 AND bucket = '2024-01'
  AND event_type = 'click'
  AND created_at >= '2024-01-01';

-- ORDER BY только по clustering key
SELECT * FROM events
WHERE user_id = 42 AND bucket = '2024-01'
ORDER BY created_at DESC;

-- LIMIT
SELECT * FROM events
WHERE user_id = 42 AND bucket = '2024-01'
LIMIT 100;
```

### UPDATE и DELETE
```sql
-- UPDATE
UPDATE events
SET amount = 200.0
WHERE user_id = 42 AND bucket = '2024-01'
  AND event_type = 'click' AND created_at = '2024-01-01 10:00:00';

-- Soft delete (предпочтительнее физического DELETE)
UPDATE notes SET is_deleted = true
WHERE user_id = 42 AND note_id = 1;

-- DELETE строки
DELETE FROM events
WHERE user_id = 42 AND bucket = '2024-01'
  AND event_type = 'click' AND created_at = '2024-01-01 10:00:00';

-- DELETE целого partition (дёшево, один tombstone)
DELETE FROM events
WHERE user_id = 42 AND bucket = '2023-12';
```

### Индексы
```sql
-- Secondary Index — использовать осторожно
CREATE INDEX ON events (amount);
DROP INDEX events_amount_idx;
```

## Nodetool — управление кластером
```bash
# Состояние кластера, первое что стоит проанализировать если что-то пошло не так
# U=Up, D=Down, N=Normal, L=Leaving, J=Joining
nodetool status

# Запуск repair
nodetool repair my_keyspace my_table

# Текущая нагрузка (reads/writes в секунду)
nodetool tpstats

# Статистика таблицы (размер, reads/writes, tombstones)
nodetool cfstats my_keyspace.my_table

# Принудительный compaction
nodetool compact my_keyspace my_table

# На каких узлах лежит конкретный partition
nodetool getendpoints my_keyspace my_table "partition_key_value"
```

| | Scylla | PostgreSQL | Redis |
|---|---|---|---|
| Объём данных | Терабайты, горизонтальный рост | Гигабайты | Гигабайты (RAM) |
| Паттерн записи | Много INSERT, редко UPDATE/DELETE | INSERT/UPDATE/DELETE | Любой |
| Запросы | По partition key | Произвольные JOIN, WHERE | Простые get/set |
| Транзакции | ❌ | ✅ | ❌ |
| Когда | Timeseries, логи, события, IoT | Транзакционные данные | Кэш, сессии, счётчики |
