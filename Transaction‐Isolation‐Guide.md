# Transaction Isolation & Anomalies — Database Systems → PostgreSQL

> **Как использовать:** раздел **I** — основа для `Database Systems / Transactions`; раздел **II** — дополнение для `PostgreSQL / Transactions / MVCC`. Таблица намеренно идёт **первой**, затем определения уровней, затем описания аномалий и только потом механика PostgreSQL. Это готовая редакция для переноса в Wiki; исходная Wiki этим файлом не изменена.

## I. Database Systems — карта уровней изоляции и аномалий

### 1. Таблица-памятка (фактическое поведение PostgreSQL)

**«Да» = аномалия возможна; «Нет» = не допускается.** Ниже именно **PostgreSQL**; формально стандарт SQL допускает Phantom Read при `REPEATABLE READ`, но PostgreSQL — нет.

| Isolation level | Dirty Read | Non-repeatable Read | Phantom Read | Serialization Anomaly |
|---|---|---|---|---|
| `READ UNCOMMITTED` **в PostgreSQL** | Нет | Да | Да | Да |
| `READ COMMITTED` | Нет | Да | Да | Да |
| `REPEATABLE READ` | Нет | Нет | **Нет** | Да |
| `SERIALIZABLE` | Нет | Нет | Нет | Нет* |

\* **Нет для успешно завершившихся транзакций:** PostgreSQL может отменить транзакцию с `SQLSTATE 40001` (`serialization_failure`); нужен retry **всей** транзакции с повторными чтениями и проверками.

### 2. Что означает каждый уровень

| Level | Какой снимок видит SELECT в PostgreSQL | Ключевая гарантия / цена |
|---|---|---|
| `READ UNCOMMITTED` | Фактически `READ COMMITTED` | Dirty Read всё равно невозможен |
| `READ COMMITTED` (**default**) | **Новый MVCC snapshot на каждый statement** | Не видит чужих uncommitted изменений; два последовательных SELECT могут увидеть разные committed версии |
| `REPEATABLE READ` | **Один snapshot**, начиная с первого SQL statement, не являющегося командой управления транзакцией | Повторные чтения и predicate reads стабильны; но Write Skew возможен. Собственные изменения транзакции видны |
| `SERIALIZABLE` | Snapshot + Serializable Snapshot Isolation (SSI) / проверка зависимостей | Итог успешных concurrent транзакций эквивалентен некоторому последовательному исполнению; возможны abort/retry |

**Важно:** `BEGIN` сам по себе ещё не фиксирует snapshot для PostgreSQL `REPEATABLE READ`. Фиксация происходит при первом `SELECT`/`UPDATE`/`INSERT` и т.п. (первом non-transaction-control statement). `READ COMMITTED` не обещает «стабильность в рамках BEGIN/COMMIT».

### 3. Определения аномалий: не путать симптомы

| Термин | Как узнать по сценарию | Мини-пример | Возможность в PostgreSQL |
|---|---|---|---|
| **Dirty Read** | Читаем **чужое незакоммиченное** изменение | A: UPDATE без COMMIT; B: SELECT увидел новое | **Ни на одном** уровне |
| **Non-repeatable Read** | Два `SELECT` **той же строки** в одной транзакции дают разные результаты | A читает 1000; B COMMIT 2000; A читает 2000 | `READ COMMITTED` |
| **Phantom Read** | Повторный **предикатный запрос** видит другой **набор строк** | A: `COUNT WHERE status='NEW'`=5; B INSERT+COMMIT; A COUNT=6 | `READ COMMITTED` |
| **Lost Update** | Вычисление по устаревшему read **затирает результат** другой записи | Оба читали 1000; A пишет 900; B пишет 800; итог 800 вместо 700 | Возможен при read-modify-write на `READ COMMITTED`; способы защиты ниже |
| **Write Skew** | Две транзакции видят общий инвариант и обновляют **разные строки**, вместе ломая условие | Два дежурных врача оба снимают себя с дежурства | Даже `REPEATABLE READ` |
| **Serialization Anomaly** | Результат нельзя объяснить **никаким** последовательным выполнением транзакций | Классический случай — Write Skew | `READ COMMITTED`, `REPEATABLE READ`; не допускается для успешных `SERIALIZABLE` |

**Отличия, которые любят спрашивать:** Non-repeatable Read — **про чтение**, Lost Update — **про запись**; Phantom Read — **про набор строк по условию**, Write Skew — **про нарушение общего бизнес-инварианта**. Lost Update и Write Skew — дополнительные практические термины, не отдельные колонки официальной таблицы четырёх феноменов PostgreSQL.

### 4. Как выбирать защиту, не поднимая isolation вслепую

| Проблема | Типичный инструмент | Что не следует обещать |
|---|---|---|
| Изменить счётчик/баланс | `UPDATE ... SET balance = balance - :amount` (+ условие `WHERE balance >= :amount` при необходимости) | `SELECT` → вычисление в Java → `UPDATE balance = :constant` **не** защищён |
| Read-modify-write одной строки | `SELECT ... FOR UPDATE` в одной транзакции, optimistic version column + retry | Просто `@Transactional` не превращает пару SELECT/UPDATE в атомарную операцию |
| Кросс-строчный инвариант | `SERIALIZABLE` + retry whole transaction; подходящий guard row / explicit locking / DB constraints | `REPEATABLE READ` не исключает Write Skew |
| Внешние Redis/Kafka/HTTP side effects | Outbox, идемпотентность, Saga и явная модель consistency | PostgreSQL isolation **не** делает внешние системы частью DB transaction |

### 5. Самопроверка (Active Recall, без подсказок)

1. Два SELECT одной строки в одной PostgreSQL транзакции: между ними другой COMMIT. Что вернут при RC и RR? Почему?
2. Когда PostgreSQL фиксирует snapshot при RR — на `BEGIN` или первом обычном SQL statement?
3. В каком уровне PostgreSQL возможен Dirty Read? А почему `READ UNCOMMITTED` не помогает его увидеть?
4. Почему PostgreSQL RR не допускает Phantom Read, но допускает Write Skew?
5. Почему `UPDATE balance=balance-100` и `UPDATE balance=900` дают разный результат при гонке?
6. Для чего SQLSTATE `40001` и что именно нужно повторять после него?

---

## II. PostgreSQL — реализация, SQL и production trade-offs

### 1. MVCC и snapshot — механика

- Обычный `SELECT` видит версии строк, допустимые согласно своему snapshot. PostgreSQL не читает чужие незакоммиченные версии (Dirty Read невозможен).
- В `READ COMMITTED` **каждая команда** начинает с нового snapshot: транзакция **не** обязана читать повторно то же значение.
- В `REPEATABLE READ` snapshot сохраняется с первого обычного SQL statement; **собственные writes видны** несмотря на стабильный snapshot.
- `UPDATE` захватывает row-level lock. На RC он может ждать конкурента и затем работать с актуальной версией; но `SET balance = 800` **не пересчитает** 800 как бизнес-результат.
- При конфликтующей попытке обновить ту же строку в RR PostgreSQL может abort с ошибкой сериализации; при обновлении **разных** строк Write Skew остаётся возможным.

### 2. Non-repeatable Read: две сессии

```sql
-- Session A, READ COMMITTED (default)
BEGIN;
SELECT balance FROM accounts WHERE id = 42; -- 1000

-- Session B
BEGIN;
UPDATE accounts SET balance = 2000 WHERE id = 42;
COMMIT;

-- Session A, всё ещё в той же транзакции
SELECT balance FROM accounts WHERE id = 42; -- 2000 при READ COMMITTED
COMMIT;
```

При `REPEATABLE READ` в A второй `SELECT` вернёт **1000** при условии, что её snapshot был зафиксирован до COMMIT B. Это и есть ответ на вопрос интервью №46 (2026-11-22).

### 3. Phantom Read: повторяется предикат

```sql
-- Session A (READ COMMITTED)
BEGIN;
SELECT count(*) FROM orders WHERE status = 'NEW'; -- 5

-- Session B
BEGIN;
INSERT INTO orders(id, status) VALUES (101, 'NEW');
COMMIT;

-- Session A
SELECT count(*) FROM orders WHERE status = 'NEW'; -- 6
COMMIT;
```

**Точность примера:** для воспроизведения в psql заранее создайте подходящую таблицу и убедитесь, что нет иных writers; в Session B явные `BEGIN`/`COMMIT` показывают границы транзакции.

### 4. Lost Update: устаревшее вычисление vs атомарный SQL

```sql
-- A и B сначала прочитали balance=1000 и считают в Java
-- A: 1000 - 100 = 900
-- B: 1000 - 200 = 800
-- A
UPDATE accounts SET balance = 900 WHERE id=42;
COMMIT;
-- B (после A)
UPDATE accounts SET balance = 800 WHERE id=42;
COMMIT;
-- Итог 800, хотя списать следовало 300: ожидали 700.
```

**Безопасная форма для одного баланса:**

```sql
UPDATE accounts
SET balance = balance - :amount
WHERE id = :id AND balance >= :amount
RETURNING balance;
```

При конфликте PostgreSQL упорядочит обновления одной строки. Проверять, вернулась ли строка: отсутствие результата означает, например, отсутствие счёта или недостаточный баланс. Для сложной бизнес-операции может потребоваться дополнительная транзакционная логика.

### 5. Write Skew / Serialization Anomaly

Дежурят врачи A и B. Бизнес-инвариант: **минимум один врач on-call**. Обе транзакции при RR видят, что дежурят двое, поэтому каждая выключает **себя**; обновляются разные строки, нет same-row write conflict. Обе транзакции могут COMMIT, в итоге дежурных ноль. Никакой корректный последовательный запуск с повторной проверкой условия не дал бы этот исход.

При `SERIALIZABLE` PostgreSQL SSI может отклонить одну из транзакций как `serialization_failure (40001)`. Повторять **всю бизнес-транзакцию**, потому что нужно заново прочитать текущие данные и принять решение. Альтернатива — корректно сериализовать такие решения через общий lock или schema-level invariant.

### 6. Эксплуатационные нюансы

- `SERIALIZABLE` не означает «все операции проходят по очереди»; используются optimistic dependency checks и возможны abort/retry, что влияет на latency и contention.
- Не выполняйте external HTTP side effects внутри легко ретраимой транзакции без idempotency: можно повторить внешний эффект.
- Длинные транзакции увеличивают давление на MVCC/VACUUM и удерживают ресурсы; не повышайте isolation без проверки профиля нагрузки.
- Spring `@Transactional(isolation = Isolation.REPEATABLE_READ)` применим, когда реально начинается новая транзакция; нельзя предполагать, что это переопределит isolation уже открытой внешней `REQUIRED` transaction.

**Проверка:** PostgreSQL docs — https://www.postgresql.org/docs/current/transaction-iso.html и https://www.postgresql.org/docs/current/sql-set-transaction.html .

---

## Как встраивать в действующие заметки, избегая дублирования

1. **Database Systems → Transactions:** таблица §I.1 в самом начале (перед определениям), затем §I.2 «Уровни», §I.3 «Аномалии», §I.4 «Решения». От старых разделов оставить только уникальные примеры, а не повторять одну и ту же таблицу в разных местах.
2. **PostgreSQL → Transactions / MVCC:** не копировать всю общеобразовательную теорию: короткая ссылка на Database Systems, затем §II.1–II.6, SQL interleavings, PostgreSQL-specific facts и production debugging.
3. Если старые определения «Repeatable Read допускает phantoms» относятся к **SQL-стандарту**, явно пометить это и не выдавать за реальное PostgreSQL поведение.
4. Вопросы из §I.5 повторять через 1, 3, 7, 14, 30, 60 дней; неверное воспоминание «A видит 1000» при RC после COMMIT B считать проблемой чтения условия/времени, но повторить snapshot per statement на следующем занятии.
