# Данные и сообщения в Go: database/sql, pgx, миграции, Redis и Kafka

Слой данных в Go строится из тонких библиотек, и многие решения, которые в Java скрыты за HikariCP, Spring Data и Spring Kafka, приходится принимать в коде: размер пула, границы транзакции, момент коммита offset, порядок остановки. Этот файл разбирает Go-специфику работы с PostgreSQL (`database/sql`, `pgx`), миграциями, transactional outbox, Redis и Kafka, а теорию оставляет профильным файлам: [PostgreSQL](https://github.com/darmoise/backend-wiki/wiki/PostgreSQL), [Redis](https://github.com/darmoise/backend-wiki/wiki/Redis), [Kafka](https://github.com/darmoise/backend-wiki/wiki/Kafka), [Message-Brokers](https://github.com/darmoise/backend-wiki/wiki/Message-Brokers) и [JDBC](https://github.com/darmoise/backend-wiki/wiki/JDBC). Контекст, горутины и остановка описаны в [Go-(Concurrency)](https://github.com/darmoise/backend-wiki/wiki/Go-(Concurrency)), HTTP-часть сервиса в [Go-Backend](https://github.com/darmoise/backend-wiki/wiki/Go-Backend).

# database/sql
## Пул соединений
`*sql.DB` представляет собой не соединение, а потокобезопасный пул соединений. Его создают один раз на конфигурацию БД и закрывают при остановке сервиса. Функция `sql.Open` может не устанавливать связь, поэтому проверку выполняют через `PingContext` при старте.

| Метод | Значение по умолчанию | Смысл и ловушка |
|---|---|---|
| `SetMaxOpenConns(n)` | Без ограничения | Верхняя граница соединений процесса. Без неё всплеск нагрузки открывает сотни соединений и упирается в `max_connections` сервера |
| `SetMaxIdleConns(n)` | 2 | Сколько готовых соединений держать. При пульсирующей нагрузке и значении 2 соединения постоянно закрываются и открываются заново |
| `SetConnMaxLifetime(d)` | Не ограничено | Ротация соединений. Значение задают меньше таймаутов балансировщика и PgBouncer, иначе обрыв обнаружится на запросе |
| `SetConnMaxIdleTime(d)` | Не ограничено | Закрытие долго простаивающих соединений после пика |

Ограничение сверху выбирают от сервера, а не от желания ускориться: число реплик, умноженное на `MaxOpenConns`, плюс резерв для миграций и администратора не должно превышать `max_connections`. Средняя одновременная нагрузка оценивается как скорость запросов, умноженная на среднее время запроса: 500 запросов в секунду по 10 мс занимают около пяти соединений, и увеличение пула сверх потребности не ускоряет работу, а только перегружает базу: PostgreSQL заводит процесс на каждое соединение. В HikariCP по умолчанию 10 соединений и тайм-аут ожидания 30 с, в `database/sql` ожидание свободного соединения ограничено только контекстом вызова: без дедлайна горутины копятся бесконечно.
```go
func openDB(ctx context.Context, dsn string) (*sql.DB, error) {
    db, err := sql.Open("pgx", dsn) // драйвер зарегистрирован импортом github.com/jackc/pgx/v5/stdlib
    if err != nil {
        return nil, err
    }
    db.SetMaxOpenConns(20)
    db.SetMaxIdleConns(20)
    db.SetConnMaxLifetime(30 * time.Minute)
    db.SetConnMaxIdleTime(5 * time.Minute)
    if err := db.PingContext(ctx); err != nil {
        db.Close()
        return nil, fmt.Errorf("ping db: %w", err)
    }
    return db, nil
}
```
Метод `DB.Stats()` возвращает `OpenConnections`, `InUse`, `Idle`, а также накопительные `WaitCount` и `WaitDuration`. Рост `WaitCount` означает, что запросы ждут свободное соединение, но причину не объясняет: это могут быть медленные запросы, незакрытый итератор или транзакция, которая держит соединение во время вызова внешнего сервиса. Эти значения экспортируют как метрики (см. [Go-Backend](https://github.com/darmoise/backend-wiki/wiki/Go-Backend)).

## Строки, NULL и ошибки
```go
func activeIDs(ctx context.Context, db *sql.DB, tenant int64) ([]int64, error) {
    rows, err := db.QueryContext(ctx,
        "SELECT id FROM users WHERE tenant_id = $1 AND active ORDER BY id", tenant)
    if err != nil {
        return nil, fmt.Errorf("query users: %w", err)
    }
    defer rows.Close()
    ids := make([]int64, 0)
    for rows.Next() {
        var id int64
        if err := rows.Scan(&id); err != nil {
            return nil, err
        }
        ids = append(ids, id)
    }
    if err := rows.Err(); err != nil {
        return nil, err
    }
    return ids, nil
}
```
Правила обращения с `Rows`:
1. пока `Rows` не закрыт, соединение занято; при `Next()==false` итератор закрывается сам, но выход из цикла по `return` или `break` без `defer rows.Close()` оставляет соединение занятым и приводит к исчерпанию пула;
2. `Next()==false` означает конец строк или ошибку итерации, поэтому `rows.Err()` проверяют всегда;
3. в `QueryRowContext` ошибка запроса и `sql.ErrNoRows` появляются на `Scan`;
4. параметры (`$1` в PostgreSQL, `?` в MySQL) отделяют значения от SQL; динамическое имя столбца, например для сортировки, выбирают из заранее разрешённого списка, а не подставляют строкой;
5. отмена контекста обычно прерывает запрос на стороне драйвера и освобождает соединение, поэтому каждый вызов получает контекст с дедлайном.

Значение NULL нельзя сканировать в обычный `string` или `int64`: `Scan` вернёт ошибку преобразования. Для этого служат `sql.Null[T]` (с Go 1.22, поля `V` и `Valid`), типы `sql.NullString`, `sql.NullInt64` или указатели.
```go
func (r *Repo) ByID(ctx context.Context, id int64) (User, error) {
    var u User // структура User с полями ID, Name и Phone *string (предполагается)
    var phone sql.Null[string]
    err := r.db.QueryRowContext(ctx,
        "SELECT id, name, phone FROM users WHERE id = $1", id).Scan(&u.ID, &u.Name, &phone)
    if errors.Is(err, sql.ErrNoRows) {
        return User{}, ErrUserMissing // доменная ошибка, драйвер наружу не течёт
    }
    if err != nil {
        return User{}, fmt.Errorf("select user %d: %w", id, err)
    }
    if phone.Valid {
        u.Phone = &phone.V
    }
    return u, nil
}
```
Для условия `IN` с драйвером pgx передают срез и используют `= ANY($1)`; генерировать строку с набором плейсхолдеров вручную нужно только для драйверов без поддержки массивов. Репозиторий переводит `sql.ErrNoRows` и ошибки драйвера в доменные ошибки, чтобы HTTP-слой не зависел от БД ([Go-Types-and-Interfaces](https://github.com/darmoise/backend-wiki/wiki/Go-Types-and-Interfaces)).

## Транзакции
Транзакция привязана к одному соединению. После успешного `BeginTx` ставят `defer tx.Rollback()`, все запросы выполняют через `tx`, ошибку `Commit` проверяют. После успешного коммита отложенный откат возвращает `sql.ErrTxDone` и безвреден. Если внутри транзакции вызвать `db.ExecContext`, операция окажется вне неё и может ждать другое соединение (при пуле из одного соединения это взаимная блокировка). Отмена контекста, переданного в `BeginTx`, откатывает транзакцию. Внутри транзакции не вызывают внешние сервисы и не отправляют сообщения: она держит соединение и блокировки строк, и медленный вызов исчерпывает пул.
```go
func inTx(ctx context.Context, db *sql.DB, opts *sql.TxOptions, fn func(*sql.Tx) error) error {
    tx, err := db.BeginTx(ctx, opts)
    if err != nil {
        return fmt.Errorf("begin tx: %w", err)
    }
    defer tx.Rollback() // после Commit вернёт ErrTxDone, это нормально
    if err := fn(tx); err != nil {
        return err
    }
    if err := tx.Commit(); err != nil {
        return fmt.Errorf("commit: %w", err)
    }
    return nil
}

func retryTx(ctx context.Context, db *sql.DB, fn func(*sql.Tx) error) error {
    opts := &sql.TxOptions{Isolation: sql.LevelSerializable}
    var err error
    for attempt := 0; attempt < 3; attempt++ {
        if err = inTx(ctx, db, opts, fn); !isSerializationFailure(err) {
            return err
        }
    }
    return fmt.Errorf("transaction failed after retries: %w", err)
}

func isSerializationFailure(err error) bool {
    var pgErr *pgconn.PgError
    return errors.As(err, &pgErr) && (pgErr.Code == "40001" || pgErr.Code == "40P01")
}
```
Уровень `Serializable` и взаимная блокировка в PostgreSQL завершаются ошибками с кодами SQLSTATE 40001 (конфликт сериализации) и 40P01 (deadlock); такую транзакцию безопасно выполнить заново целиком. Поэтому функция `fn` не должна иметь побочных эффектов вне БД и должна заново читать данные. Между повторами уместна небольшая пауза с jitter (случайным разбросом), как в клиенте из [Go-Backend](https://github.com/darmoise/backend-wiki/wiki/Go-Backend). Если связь оборвалась в момент коммита, исход неизвестен клиенту: повтор денежной операции требует ключа идемпотентности с уникальным ограничением в БД.

Очередь заданий в таблице строится на `FOR UPDATE SKIP LOCKED`: конкурирующие экземпляры пропускают строки, уже захваченные другими, и не ждут их.
```go
const claimSQL = `
    UPDATE jobs SET status = 'running', started_at = now()
    WHERE id = (
        SELECT id FROM jobs
        WHERE status = 'new'
        ORDER BY id
        FOR UPDATE SKIP LOCKED
        LIMIT 1)
    RETURNING id, payload`
```
Выполнение через `QueryRowContext(ctx, claimSQL).Scan(&id, &payload)` захватывает ровно одно задание атомарно. Задание, оставшееся в статусе `running` после падения воркера, возвращают по таймауту отдельным запросом. Блокировки и уровни изоляции описаны в [PostgreSQL](https://github.com/darmoise/backend-wiki/wiki/PostgreSQL), аналог транзакции в Java разобран в [JDBC](https://github.com/darmoise/backend-wiki/wiki/JDBC).

## Диагностика слоя данных
| Симптом | Что смотреть | Типичная причина |
|---|---|---|
| Рост задержек при низкой нагрузке БД | `WaitCount`, `WaitDuration`, `InUse` равен максимуму | Незакрытый `Rows`, долгая транзакция, внешний вызов внутри транзакции |
| Ошибка `too many connections` | Сумма `MaxOpenConns` всех реплик и `max_connections` | Реплик стало больше, лимит не пересчитали |
| Редкие ошибки `bad connection` или `unexpected EOF` | `SetConnMaxLifetime` и таймаут простоя прокси | Соединение закрыто балансировщиком, пока лежало в пуле |
| Горутины висят в `database/sql.(*DB).conn` | Профиль `goroutine`, [Go-Performance](https://github.com/darmoise/backend-wiki/wiki/Go-Performance) | Запрос без дедлайна ждёт свободное соединение |
| Взаимная блокировка в тесте с одним соединением | Вызов `db.` вместо `tx.` внутри транзакции | Второй запрос ждёт соединение, занятое транзакцией |

## Выбор слоя доступа
| Выбор | Практический смысл | Когда брать |
|---|---|---|
| `database/sql` и драйвер | Стандартный контракт, ручное сканирование, явные запросы | Небольшой слой, нужна переносимость между драйверами |
| `pgx` и `pgxpool` | Нативный API PostgreSQL: COPY, batch, типы PostgreSQL, производительность | Сервис только на PostgreSQL |
| `sqlc` | Генерирует типизированный Go-код из SQL и схемы, ошибки в запросе видны при генерации | Много запросов, SQL остаётся источником истины |
| `sqlx` | Надстройка над `database/sql`: сканирование в структуры, именованные параметры | Минимальный шаг от стандартной библиотеки |
| `squirrel` | Построитель SQL для динамических фильтров | Условия запроса собираются по параметрам |
| GORM | Ускоряет типовой CRUD, связи, миграции по моделям | Админки и прототипы; планы запросов и число обращений проверяют |
| `ent` | Схема как код, генерация клиента и графовых запросов | Сложная модель связей, готовность к генерации |

В Spring Data репозиторий вычисляет запросы из имён методов и управляет сессией; в Go такого слоя нет, и граница между SQL и доменной моделью проходит явно ([Spring-Data](https://github.com/darmoise/backend-wiki/wiki/Spring-Data)). GORM ближе всего к JPA (и повторяет его ловушки: ленивые загрузки, лишние запросы), `sqlc` ближе к MyBatis с проверкой на этапе сборки.

# pgx и pgxpool
Драйвер `pgx` v5 работает с протоколом PostgreSQL напрямую, без интерфейса `database/sql`. Пул `pgxpool.Pool` потокобезопасен, а одиночный `pgx.Conn` для конкурентного использования не предназначен. Значения конфигурации задаются через `pgxpool.ParseConfig`, затем меняются поля.
```go
func newPool(ctx context.Context, dsn string) (*pgxpool.Pool, error) {
    cfg, err := pgxpool.ParseConfig(dsn)
    if err != nil {
        return nil, err
    }
    cfg.MaxConns = 20                         // по умолчанию max(4, число CPU)
    cfg.MinConns = 2
    cfg.MaxConnLifetime = 30 * time.Minute    // по умолчанию 1 час
    cfg.MaxConnIdleTime = 5 * time.Minute     // по умолчанию 30 минут
    cfg.MaxConnLifetimeJitter = 2 * time.Minute // разброс, чтобы соединения не закрывались разом
    cfg.HealthCheckPeriod = time.Minute
    return pgxpool.NewWithConfig(ctx, cfg)
}
```
Методы `pool.Query`, `pool.Exec`, `pool.QueryRow` берут соединение и возвращают его автоматически (для `Query` после закрытия `Rows`). `pool.Acquire` возвращает соединение, которое нужно вернуть вызовом `Release`; забытый `Release` и незакрытые `Rows` исчерпывают пул так же, как в `database/sql`. Состояние пула даёт `pool.Stat()`.
```go
// отдельный репозиторий на pgxpool, поле pool *pgxpool.Pool
type User struct {
    ID   int64
    Name string
}

func (r *Repo) ListActive(ctx context.Context, tenant int64) ([]User, error) {
    rows, err := r.pool.Query(ctx,
        "SELECT id, name FROM users WHERE tenant_id = $1 AND active ORDER BY id", tenant)
    if err != nil {
        return nil, fmt.Errorf("query users: %w", err)
    }
    return pgx.CollectRows(rows, pgx.RowToStructByName[User]) // закрывает rows сам
}
```
`CollectRows` читает все строки и закрывает `Rows`; `RowToStructByName` сопоставляет столбцы с полями по имени (регистр не учитывается, тег `db` переопределяет имя) и требует совпадения числа столбцов и полей. Ошибка `pgx.ErrNoRows` с версии pgx 5.7.0 (по CHANGELOG) оборачивает `sql.ErrNoRows` и удовлетворяет `errors.Is(err, sql.ErrNoRows)`, поэтому единая проверка работает с обоими драйверами.

Возможности, которых нет в `database/sql`:
1. `pool.CopyFrom(ctx, pgx.Identifier{"events"}, cols, pgx.CopyFromRows(rows))` загружает данные протоколом COPY на порядки быстрее, чем построчные `INSERT`;
2. `pgx.Batch` отправляет несколько запросов за один сетевой обмен: по документации все запросы выполняются в неявной транзакции, если явно не заданы команды управления транзакцией;
3. `pgx.BeginTxFunc(ctx, pool, pgx.TxOptions{IsoLevel: pgx.Serializable}, func(tx pgx.Tx) error {...})` фиксирует транзакцию при возврате `nil` и откатывает при ошибке;
4. `pgxpool` можно подключить к коду на `database/sql` через `stdlib.OpenDBFromPool(pool)`.
```go
b := &pgx.Batch{}
for _, id := range ids {
    b.Queue("UPDATE users SET seen_at = now() WHERE id = $1", id)
}
br := pool.SendBatch(ctx, b)
defer br.Close()
for range ids {
    if _, err := br.Exec(); err != nil {
        return fmt.Errorf("batch update: %w", err)
    }
}
```
Ошибки PostgreSQL приходят как `*pgconn.PgError` с полями `Code` (SQLSTATE), `ConstraintName`, `Detail`. Нарушение уникальности (23505) переводят в доменную ошибку, не полагаясь на разбор текста:
```go
var pgErr *pgconn.PgError
if errors.As(err, &pgErr) && pgErr.Code == pgerrcode.UniqueViolation {
    return ErrEmailTaken // пакет github.com/jackc/pgerrcode содержит константы SQLSTATE
}
```
PgBouncer в режиме пула транзакций (transaction pooling) выдаёт клиенту серверное соединение только на время транзакции, поэтому именованные prepared statements, которые `pgx` по умолчанию кэширует, могут оказаться на другом соединении. Рекомендации из документации `pgx`:

| Ситуация | Что настроить |
|---|---|
| PgBouncer 1.21 и новее, `max_prepared_statements` больше нуля | Режим по умолчанию `QueryExecModeCacheStatement` работает |
| Старый PgBouncer или выключенная поддержка | `ConnConfig.DefaultQueryExecMode = pgx.QueryExecModeExec` |
| Альтернативы | `QueryExecModeCacheDescribe` и `QueryExecModeSimpleProtocol` совместимы, но `Exec` предпочтительнее простого протокола |
| Транзакционный режим | `QueryExecModeDescribeExec` не использовать, SQL-команду `PREPARE` тоже |

# Миграции схемы
Схема версионируется файлами, которые применяются по порядку и фиксируются в служебной таблице.
- `goose`: SQL-файлы с разделами `-- +goose Up` и `-- +goose Down` или миграции на Go; программный запуск через `goose.NewProvider(dialect, db, fsys)`;
- `golang-migrate`: пары файлов `NNN_name.up.sql` и `NNN_name.down.sql`, библиотека `migrate.New(sourceURL, databaseURL)`, метод `Up()` возвращает `migrate.ErrNoChange`, если применять нечего;
- Atlas: версионные миграции и декларативный режим со сравнением желаемой схемы с реальной.

В Java аналогами служат Flyway и Liquibase. Файлы встраивают в бинарник через `//go:embed migrations/*.sql`, чтобы версия схемы и версия кода не расходились. Запуск миграции из каждой реплики при старте создаёт гонку и риск долгой блокировки при выкатке, поэтому миграции выполняют отдельным шагом (Job или init-контейнер) до обновления приложения.

При выкатке без простоя старая и новая версия приложения работают одновременно, поэтому изменения делают по схеме expand-contract (расширение, затем сжатие):
1. добавить новый столбец или таблицу, не удаляя старое, с допустимыми для старого кода значениями;
2. выкатить код, пишущий в оба места и читающий из нового с запасным чтением старого;
3. перенести существующие данные пакетами, без долгих блокировок;
4. переключить чтение полностью на новое;
5. удалить старое отдельной миграцией после выкатки, которая его больше не использует.

Нельзя в одной миграции переименовать столбец и выкатить код: между шагами старые реплики падают. Нельзя добавлять `NOT NULL` с `DEFAULT` к огромной таблице без проверки поведения конкретной версии PostgreSQL и блокировок.

# Transactional outbox в Go
Запись доменных данных и исходящее сообщение сохраняются в одной транзакции одной БД, а отдельный процесс публикует сообщения в брокер и тем самым снимает проблему двойной записи (теория, варианты с опросом и Debezium в [Kafka](https://github.com/darmoise/backend-wiki/wiki/Kafka#transactional-outbox) и [System-Design](https://github.com/darmoise/backend-wiki/wiki/System-Design#transactional-outbox)). Публикатор (предполагается тип `Publisher` с полями `pool *pgxpool.Pool` и `w *kafka.Writer`) читает порцию неотправленных записей с `SKIP LOCKED`, чтобы несколько реплик не публиковали одно и то же:
```go
type outboxRow struct {
    ID      int64
    Key     []byte
    Payload []byte
}

func (p *Publisher) flush(ctx context.Context) error {
    return pgx.BeginFunc(ctx, p.pool, func(tx pgx.Tx) error {
        rows, err := tx.Query(ctx, `SELECT id, key, payload FROM outbox
            WHERE sent_at IS NULL ORDER BY id LIMIT 100 FOR UPDATE SKIP LOCKED`)
        if err != nil {
            return err
        }
        batch, err := pgx.CollectRows(rows, pgx.RowToStructByName[outboxRow])
        if err != nil || len(batch) == 0 {
            return err
        }
        msgs := make([]kafka.Message, len(batch))
        ids := make([]int64, len(batch))
        for i, m := range batch {
            ids[i] = m.ID
            msgs[i] = kafka.Message{Key: m.Key, Value: m.Payload}
        }
        if err := p.w.WriteMessages(ctx, msgs...); err != nil {
            return fmt.Errorf("publish: %w", err)
        }
        _, err = tx.Exec(ctx, "UPDATE outbox SET sent_at = now() WHERE id = ANY($1)", ids)
        return err
    })
}
```
Гарантия здесь доставка минимум один раз: если процесс упал после `WriteMessages` и до коммита, запись опубликуется повторно, поэтому потребитель обязан быть идемпотентным (ниже). Порядок сообщений одного ключа сохраняется, пока запись идёт одним публикатором в одну партицию. Транзакция держит блокировки на время сетевой записи; поэтому порция ограничена, а `Writer` настроен на `RequireAll` и короткий `BatchTimeout`. Для больших потоков чтение журнала транзакций через CDC (Change Data Capture, захват изменений) снимает нагрузку опроса.

# Redis
Клиент `go-redis` v9 содержит пул соединений и потокобезопасен: `redis.NewClient` создают один раз на приложение. Размер пула по умолчанию равен 10, умноженному на `GOMAXPROCS`. Каждую команду выполняют с контекстом, а `DialTimeout`, `ReadTimeout`, `WriteTimeout` задают явно. Отсутствие ключа сообщается ошибкой `redis.Nil`, а сбой сети другой ошибкой: обработка их одинаково как промаха кэша перегрузит БД при аварии Redis.

Шаблон cache-aside с защитой от лавины запросов при промахе (cache stampede) использует `singleflight`: параллельные вызовы с одним ключом объединяются в один поход в БД ([Redis](https://github.com/darmoise/backend-wiki/wiki/Redis#cache-stampede-dogpile-и-single-flight)).
```go
type Cache struct {
    rdb *redis.Client
    db  interface {
        ByID(context.Context, int64) (User, error)
    }
    sf singleflight.Group
}

func (c *Cache) User(ctx context.Context, id int64) (User, error) {
    key := "user:" + strconv.FormatInt(id, 10)
    raw, err := c.rdb.Get(ctx, key).Bytes()
    if err == nil {
        var u User
        if json.Unmarshal(raw, &u) == nil {
            return u, nil
        }
    } else if !errors.Is(err, redis.Nil) {
        slog.WarnContext(ctx, "redis unavailable, falling back to db", "err", err)
    }
    v, err, _ := c.sf.Do(key, func() (any, error) {
        // отмена лидера не должна ломать ожидающих: свой таймаут без наследования отмены
        ctx, cancel := context.WithTimeout(context.WithoutCancel(ctx), 2*time.Second)
        defer cancel()
        u, err := c.db.ByID(ctx, id)
        if err != nil {
            return User{}, err
        }
        if b, err := json.Marshal(u); err == nil {
            ttl := 5*time.Minute + rand.N(time.Minute) // разброс, чтобы ключи не истекали разом
            if err := c.rdb.Set(ctx, key, b, ttl).Err(); err != nil {
                slog.WarnContext(ctx, "cache set failed", "err", err)
            }
        }
        return u, nil
    })
    if err != nil {
        return User{}, err
    }
    return v.(User), nil
}
```
Здесь `rand` означает `math/rand/v2`. Без `WithoutCancel` отмена контекста первого вызывающего вернула бы ошибку всем ожидающим на этом ключе. Один `singleflight.Group` защищает только процесс: на N репликах в БД уйдёт до N запросов, что обычно допустимо.

Конвейер (`Pipeline`) сокращает число сетевых обменов, но атомарности не даёт: команды выполняются по очереди, ошибки возвращаются по каждой. `TxPipeline` оборачивает команды в `MULTI/EXEC`, и сервер выполняет их подряд без вмешательства других клиентов, но откатов нет: команда с ошибкой не отменяет остальные. Для условного обновления используют `Watch(ctx, fn, keys...)` (оптимистичная блокировка, при конфликте возвращается `redis.TxFailedErr`) или Lua-скрипт `redis.NewScript`. Клиент по умолчанию повторяет команды при сетевых ошибках (по документации `MaxRetries` равен 3), поэтому повтор `INCR` после тайм-аута может увеличить счётчик дважды. Ограничение скорости, блокировки и кластерные ограничения описаны в [Redis](https://github.com/darmoise/backend-wiki/wiki/Redis).

# Kafka
## Клиенты
| Клиент | Реализация и API | Фиксация offset | Что важно по умолчанию |
|---|---|---|---|
| `segmentio/kafka-go` | Чистый Go, `Reader` и `Writer` | `ReadMessage` коммитит сам при использовании группы, `FetchMessage` и `CommitMessages` дают ручной контроль | У `Writer` `RequiredAcks` равен `RequireNone`, балансировщик циклический (ключ не учитывается), `BatchTimeout` 1 с, `Async` скрывает ошибки |
| `IBM/sarama` | Чистый Go, низкоуровневый API, интерфейс `ConsumerGroupHandler` с `Setup`, `ConsumeClaim`, `Cleanup` | Отметка `MarkMessage` и периодический коммит либо `session.Commit()` | `Producer.RequiredAcks` по умолчанию `WaitForLocal`; `Idempotent` требует `WaitForAll` и `Net.MaxOpenRequests` равным 1; асинхронный продюсер требует читать канал `Errors` (включён по умолчанию), а `Successes` только при `Producer.Return.Successes = true` |
| `twmb/franz-go` (`kgo`) | Чистый Go, единый `kgo.Client`, опрос `PollFetches` | `DisableAutoCommit`, `CommitRecords`, `BlockRebalanceOnPoll` | Продюсер идемпотентен и ждёт подтверждения всех реплик в ISR по умолчанию; есть транзакции |
| `confluent-kafka-go` | Обёртка над C-библиотекой librdkafka через cgo | Конфигурация librdkafka | Зрелая реализация протокола, но cgo усложняет кросс-сборку и образы на Alpine |

Сведения в таблице сверены с документацией на pkg.go.dev. Выбор определяют не скорость, а модель обработки rebalance (перераспределения партиций между участниками группы) и контроль над коммитом: `franz-go` и `sarama` дают больше рычагов, `kafka-go` проще для типовых случаев, `confluent-kafka-go` оправдан, если cgo приемлем. В Spring Kafka контейнер сам вызывает `@KafkaListener`, управляет коммитом и повторами ([Kafka](https://github.com/darmoise/backend-wiki/wiki/Kafka#spring-kafka-concurrency)); в Go цикл потребителя пишется явно.

## Producer
```go
w := &kafka.Writer{
    Addr:         kafka.TCP("kafka-1:9092", "kafka-2:9092"),
    Topic:        "orders",
    Balancer:     kafka.Murmur2Balancer{}, // партиция по ключу, как в Java-клиенте
    RequiredAcks: kafka.RequireAll,
    BatchTimeout: 20 * time.Millisecond,
    WriteTimeout: 10 * time.Second,
}
defer w.Close() // сбрасывает буфер и дожидается записи
```
Три настройки, которые чаще всего забывают. Подтверждения: значение `RequireNone` по умолчанию означает отправку без ожидания ответа брокера, и потерю данных клиент не заметит. Балансировщик: по умолчанию циклический, поэтому сообщения с одним ключом разъезжаются по партициям, и порядок по ключу теряется; `kafka.Hash` использует FNV-1a, а `kafka.Murmur2Balancer` повторяет разбиение каноничного Java-клиента, что важно при смешанных продюсерах. Задержка пакета: `BatchTimeout` по умолчанию 1 с добавляет секунду к задержке одиночных сообщений. Метод `WriteMessages` синхронный и возвращает ошибку доставки; при `Async: true` он не блокируется и ошибки теряются, если не задан обработчик завершения. Если у `Writer` задан `Topic`, в сообщениях `Topic` задавать нельзя. Гарантии `acks`, идемпотентности и семантики доставки описаны в [Kafka](https://github.com/darmoise/backend-wiki/wiki/Kafka#delivery-semantics).

## Consumer: коммит и повторная обработка
Kafka хранит одну позицию на партицию в группе. Коммит большего offset подтверждает и все предыдущие записи этой партиции. Пусть задания 41 и 42 выполняются параллельно и 42 завершилось первым: ранний коммит 42 при падении или rebalance потеряет 41. Поэтому внутри партиции записи обрабатывают последовательно, а параллелизм достигается между партициями; альтернатива требует учёта непрерывного префикса завершённых записей и смены владельца партиции.
```go
func consume(ctx context.Context, r *kafka.Reader, dlq *kafka.Writer, handle func(context.Context, kafka.Message) error) error {
    for {
        msg, err := r.FetchMessage(ctx)
        if err != nil {
            if ctx.Err() != nil {
                return nil // штатная остановка
            }
            return fmt.Errorf("fetch: %w", err)
        }
        // рабочий контекст не отменяется остановкой: текущее сообщение доводится до коммита
        workCtx, cancel := context.WithTimeout(context.WithoutCancel(ctx), 30*time.Second)
        err = handleWithRetry(workCtx, msg, handle)
        if err != nil {
            if errors.Is(err, context.Canceled) || ctx.Err() != nil {
                cancel()
                return nil // остановка: без коммита, сообщение будет прочитано заново
            }
            // повторы исчерпаны: отправить в DLQ и только затем закоммитить
            if dlqErr := sendToDLQ(workCtx, dlq, msg, err); dlqErr != nil {
                cancel()
                return dlqErr
            }
        }
        err = r.CommitMessages(workCtx, msg)
        cancel()
        if err != nil {
            return fmt.Errorf("commit: %w", err)
        }
    }
}
```
Функции `handleWithRetry` и `sendToDLQ` предполагаются заданными. Коммит и обработка идут не по контексту остановки, потому что отменённый контекст сразу вернул бы ошибку из `CommitMessages` и обработанное сообщение осталось бы без коммита; ограничивает их собственный таймаут. Если обработка завершилась ошибкой уже после сигнала остановки, сообщение не отправляют в DLQ и не коммитят, оно будет прочитано заново (обработчик идемпотентен). Граничный случай: если `workCtx` истёк по таймауту, отправка в DLQ и коммит получат истёкший контекст, потребитель завершится с ошибкой, и сообщение тоже будет прочитано заново. Метод `ReadMessage` при группе коммитит автоматически до завершения обработки, то есть даёт семантику «не более одного раза» при падении, поэтому для работы с БД используют `FetchMessage`. После записи в PostgreSQL и до коммита возможен повтор, поэтому потребитель идемпотентен: событие записывается в таблицу обработанных в той же транзакции, что и результат.
```go
tag, err := tx.Exec(ctx,
    "INSERT INTO processed_events(id) VALUES ($1) ON CONFLICT DO NOTHING", eventID)
if err != nil {
    return err
}
if tag.RowsAffected() == 0 {
    return nil // событие уже обработано
}
// далее бизнес-эффект в той же транзакции
```
Уникальный ключ события берут из заголовка или тела сообщения, а не из `partition/offset`: после смены топика или репликации они меняются. Нельзя запускать горутину на каждое сообщение без ограничения и коммитить сразу: порядок и учёт нагрузки теряются. Остальные способы (ручной коммит `sarama` через `session.MarkMessage`, `CommitRecords` в `franz-go`) подчиняются тому же правилу префикса. В `franz-go` при ручном коммите задают `OnPartitionsRevoked`, иначе после rebalance часть записей обрабатывается дважды; `BlockRebalanceOnPoll` откладывает rebalance до вызова `AllowRebalance`, пока идёт обработка.

## DLQ и остановка
Запись, которую не удаётся обработать после повторов (ядовитое сообщение, poison message), нельзя пропускать молча и нельзя бесконечно повторять на месте: она блокирует партицию. Её отправляют в отдельный топик (DLQ, dead letter queue) с заголовками причины и исходного адреса, после чего коммитят. Тот, кто пишет в DLQ, использует отдельный `Writer` без фиксированного `Topic`.
```go
func sendToDLQ(ctx context.Context, w *kafka.Writer, m kafka.Message, cause error) error {
    h := append(slices.Clone(m.Headers),
        kafka.Header{Key: "x-error", Value: []byte(cause.Error())},
        kafka.Header{Key: "x-origin", Value: fmt.Appendf(nil, "%s/%d/%d", m.Topic, m.Partition, m.Offset)})
    return w.WriteMessages(ctx, kafka.Message{Topic: m.Topic + ".dlq", Key: m.Key, Value: m.Value, Headers: h})
}
```
Схемы с топиками повторов и задержкой описаны в [Kafka](https://github.com/darmoise/backend-wiki/wiki/Kafka#retry-poison-messages-и-dlt).

Порядок мягкой остановки потребителя и продюсера:
1. остановить приём новой работы (HTTP-сервер и опрос брокера), то есть отменить контекст цикла `consume`;
2. дождаться завершения обработки текущего сообщения в пределах рабочего таймаута (`WaitGroup` или `errgroup`) и закоммитить его; прерванное остановкой сообщение остаётся без коммита;
3. закрыть `Reader`: в штатном случае участник покидает группу, и партиции перераспределяются без ожидания таймаута сессии;
4. закрыть `Writer`: он сбрасывает буфер и ждёт записи в пределах контекста;
5. закрыть БД и Redis последними.

Каждое ожидание ограничивают общим таймаутом, как в [Go-Backend](https://github.com/darmoise/backend-wiki/wiki/Go-Backend). Лаг, rebalance и параметры `max.poll.interval.ms` разобраны в [Kafka](https://github.com/darmoise/backend-wiki/wiki/Kafka#rebalance). Выбор брокера и сравнение с RabbitMQ даёт [Message-Brokers](https://github.com/darmoise/backend-wiki/wiki/Message-Brokers).

## Источники
- [Пакет database/sql](https://pkg.go.dev/database/sql)
- [Доступ к БД на Go: транзакции](https://go.dev/doc/database/execute-transactions)
- [pgx v5](https://pkg.go.dev/github.com/jackc/pgx/v5)
- [pgxpool](https://pkg.go.dev/github.com/jackc/pgx/v5/pgxpool)
- [pgconn](https://pkg.go.dev/github.com/jackc/pgx/v5/pgconn)
- [pgerrcode](https://pkg.go.dev/github.com/jackc/pgerrcode)
- [PgBouncer: параметр max_prepared_statements](https://www.pgbouncer.org/config.html)
- [goose](https://pkg.go.dev/github.com/pressly/goose/v3)
- [golang-migrate](https://pkg.go.dev/github.com/golang-migrate/migrate/v4)
- [go-redis v9](https://pkg.go.dev/github.com/redis/go-redis/v9)
- [Пакет singleflight](https://pkg.go.dev/golang.org/x/sync/singleflight)
- [kafka-go](https://pkg.go.dev/github.com/segmentio/kafka-go)
- [sarama](https://pkg.go.dev/github.com/IBM/sarama)
- [franz-go (kgo)](https://pkg.go.dev/github.com/twmb/franz-go/pkg/kgo)
- [confluent-kafka-go](https://github.com/confluentinc/confluent-kafka-go)
- [Go 1.22 Release Notes](https://go.dev/doc/go1.22)
