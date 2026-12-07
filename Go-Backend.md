# HTTP-сервис на Go: сервер, клиент, gRPC, наблюдаемость и архитектура

Backend-сервис на Go собирается из стандартной библиотеки и небольшого числа явно подключаемых пакетов, а не из контейнера, который настраивает всё сам. Поэтому каждая граница (таймауты, остановка, ограничение размера тела, пул соединений, метки метрик) задаётся в коде и проверяется ревью. Этот файл разбирает серверную и клиентскую часть `net/http`, JSON-контракты, middleware (промежуточные обработчики, оборачивающие основной), запуск и остановку в Kubernetes, gRPC, конфигурацию, `slog`, метрики и трассировку, организацию зависимостей и приёмы устойчивости. Контекст, отмена и паттерны горутин описаны в [Go-(Concurrency)](https://github.com/darmoise/backend-wiki/wiki/Go-(Concurrency)), база данных, Redis и Kafka вынесены в [Go-Data-and-Messaging](https://github.com/darmoise/backend-wiki/wiki/Go-Data-and-Messaging). Сравнение с Spring Boot приведено в коротких врезках, подробности контейнера описаны в [Spring-Boot](https://github.com/darmoise/backend-wiki/wiki/Spring-Boot).

# Путь запроса от HTTP до PostgreSQL
У запроса есть владелец, бюджет времени и граница ответа. Обработчик извлекает `r.Context()`, ограничивает и разбирает вход, вызывает сервис, переводит результат в HTTP и завершает ответ. Контекст идёт первым параметром вплоть до `QueryContext`, `pgx.Query` или исходящего HTTP-запроса. Сохранение контекста запроса в синглтоне смешивает жизненные циклы клиентов. `context.WithTimeout` ограничивает бюджет дочерней операции более ранним из двух дедлайнов; возвращённый `cancel` вызывают и при успешном завершении.

| Слой | Ответственность | Типичная ошибка |
|---|---|---|
| Обработчик | Разбор входа, проверка формата, перевод ошибки в статус | Бизнес-правила и SQL в обработчике |
| Сервис | Сценарий, транзакционная граница, доменные ошибки | Знание про HTTP-коды и тип роутера |
| Репозиторий | Запросы, преобразование строк в структуры, ошибки драйвера в доменные | Утечка `sql.ErrNoRows` и `*pgconn.PgError` наружу |
| Клиент внешнего API | Таймауты, повторы, перевод статусов | Отсутствие общего дедлайна |

```go
type User struct {
    ID int64 `json:"id"`
}
type Lookup interface {
    ByID(context.Context, int64) (User, error)
}

func getUser(users Lookup) http.HandlerFunc {
    return func(w http.ResponseWriter, r *http.Request) {
        id, err := strconv.ParseInt(r.PathValue("id"), 10, 64)
        if err != nil || id < 1 {
            http.Error(w, "invalid id", http.StatusBadRequest)
            return
        }
        u, err := users.ByID(r.Context(), id)
        switch {
        case errors.Is(err, ErrUserMissing):
            http.Error(w, "not found", http.StatusNotFound)
        case errors.Is(err, context.DeadlineExceeded):
            http.Error(w, "upstream timeout", http.StatusGatewayTimeout)
        case err != nil:
            http.Error(w, "internal error", http.StatusInternalServerError)
        default:
            w.Header().Set("Content-Type", "application/json")
            if err := json.NewEncoder(w).Encode(u); err != nil {
                slog.Error("encode response", "err", err)
            }
        }
    }
}
```
Фрагмент предполагает доменную ошибку `var ErrUserMissing = errors.New("user missing")` и маршрут `mux.HandleFunc("GET /users/{id}", getUser(repo))` в `ServeMux` с правилами Go 1.22+. После начала записи тела статус уже отправлен. Ошибку записи регистрируют для диагностики. Попытка отправить новый JSON с кодом 500 испортит начатый ответ. Неожиданные ошибки в ответ не раскрывают: текст уходит в лог с идентификатором запроса, клиент получает общее сообщение. Правила сопоставления статусов, идемпотентности и версионирования описаны в [API](https://github.com/darmoise/backend-wiki/wiki/API).

# HTTP-сервер
## Конфигурация http.Server
Функция `http.ListenAndServe` создаёт сервер без единого таймаута: по документации нулевое или отрицательное значение означает отсутствие ограничения. Один клиент, который открывает соединения и посылает заголовки по байту в минуту (атака Slowloris), удерживает горутину, дескриптор и память на каждое соединение. Поэтому в production используют собственный `http.Server`.
```go
func newServer(addr string, h http.Handler) *http.Server {
    return &http.Server{
        Addr:              addr,
        Handler:           h,
        ReadHeaderTimeout: 5 * time.Second,
        ReadTimeout:       30 * time.Second,
        WriteTimeout:      30 * time.Second,
        IdleTimeout:       90 * time.Second,
        MaxHeaderBytes:    1 << 16,
        ErrorLog:          slog.NewLogLogger(slog.Default().Handler(), slog.LevelError),
    }
}
```
Последняя строка перенаправляет внутренние сообщения сервера в структурированный лог.

| Параметр | Что ограничивает | Что происходит без него |
|---|---|---|
| `Server.ReadHeaderTimeout` | Время чтения заголовков | Slowloris, соединения копятся |
| `Server.ReadTimeout` | Чтение всего запроса, включая тело | Медленная загрузка занимает горутину |
| `Server.WriteTimeout` | Запись ответа с момента окончания чтения заголовков | Зависший клиент держит обработчик |
| `Server.IdleTimeout` | Ожидание следующего запроса на keep-alive соединении | Пустые соединения живут бесконечно (если не задан, берётся `ReadTimeout`) |
| `Client.Timeout` | Весь исходящий обмен, включая redirects и чтение тела | Запрос к медленному сервису висит вечно |
| `Transport` | Отдельные этапы: подключение, TLS, ожидание заголовков ответа, пул | Исчерпание дескрипторов, нет повторного использования соединений |
| `NewRequestWithContext` | Отмена конкретного запроса и чтения ответа | Нельзя прервать вызов при отмене входящего запроса |

Единый `WriteTimeout` мешает потоковым ответам и загрузке больших файлов: для таких обработчиков дедлайн переопределяют через `http.NewResponseController(w).SetWriteDeadline(time.Time{})` (с Go 1.20). Обёртка `ResponseWriter` должна иметь метод `Unwrap() http.ResponseWriter`, иначе контроллер не доберётся до исходного объекта. Каждое соединение (в HTTP/2 каждый поток) обслуживается своей горутиной без общего предела, поэтому ограничение одновременных запросов (семафор или балансировщик) задаётся явно: в Spring Boot роль такого предела играет размер пула потоков Tomcat, в Go он отсутствует по умолчанию.

## ServeMux с Go 1.22
Стандартный мультиплексор принимает шаблоны вида `[МЕТОД ][ХОСТ]/[ПУТЬ]`.
```go
mux := http.NewServeMux()
mux.HandleFunc("GET /users/{id}", getUser(repo))
mux.HandleFunc("POST /users", createUser(svc))
mux.HandleFunc("GET /files/{path...}", serveFile)
mux.HandleFunc("GET /{$}", index)
```
Правила, которые проверяют на собеседованиях:
1. `{id}` захватывает один сегмент, `{path...}` остаток пути, `{$}` совпадает только с концом URL: шаблон `/` ловит все пути, а `/{$}` только корень;
2. шаблон `GET` совпадает также с `HEAD`, шаблон без метода совпадает с любым методом;
3. при нескольких совпадениях побеждает более специфичный шаблон (множество его запросов строго меньше); если ни один не специфичнее, шаблоны конфликтуют, и регистрация вызывает панику при запуске, а не при запросе;
4. если путь есть, а метод не подходит, ответ 405 содержит заголовок `Allow` со списком методов;
5. значение сегмента читается через `r.PathValue("id")`, сопоставленный шаблон доступен как `r.Pattern` с Go 1.23;
6. подкаталог без завершающего слеша перенаправляется на путь со слешем; с Go 1.26 код этого редиректа 307 вместо 301.

`r.Pattern` используют как метку маршрута в метриках: сырой путь с идентификаторами создаёт неограниченное число меток. Поле заполняется на том экземпляре `*http.Request`, который дошёл до мультиплексора; если внешняя middleware передала дальше копию через `r.WithContext`, читать нужно эту копию.

| Вариант | Сильные стороны | Ограничения |
|---|---|---|
| `ServeMux` (1.22) | Нет зависимостей, методы и параметры пути, `http.Handler` | Нет групп с общими middleware, нет регулярных выражений в сегментах |
| chi | Совместим с `http.Handler`, вложенные роутеры и группы, готовые middleware | Внешняя зависимость |
| gin, echo | Собственный контекст, binding и валидация, быстрый роутинг | Обработчик привязан к типу контекста фреймворка, миграция дорога |

Скорость выбора маршрута почти никогда не определяет задержку сервиса, поэтому решают удобство групп и привязка к типам. Доменный сервис принимает стандартный `context.Context` при любом роутере.

## Защита от тяжёлых и медленных запросов
Размер тела ограничивает `http.MaxBytesReader`: при превышении чтение возвращает `*http.MaxBytesError`, а сервер по возможности закрывает соединение. `http.TimeoutHandler` отвечает 503 по истечении времени и отменяет контекст запроса, но не прерывает сам обработчик и не поддерживает `Flusher` и `Hijacker`, поэтому стримингу он не подходит. Дедлайн на уровне БД и клиентов задают контекстом. Для защиты от перегрузки, частоты запросов и каскадных отказов см. раздел о resilience ниже.

## Безопасность на границе
Аутентификацию оформляют как middleware: она проверяет токен (например, JWT, формат описан в [Authentication-&-Authorization](https://github.com/darmoise/backend-wiki/wiki/Authentication-&-Authorization)), кладёт субъект в контекст запроса под собственным типом ключа и отвечает 401 или 403. В Go нет неявного `SecurityContext` на потоке (ThreadLocal), поэтому субъект передают явно через `context.Context`, а в горутину, запущенную из обработчика, его нужно передать намеренно. Защиту от CSRF для браузерных клиентов даёт `http.CrossOriginProtection` с Go 1.25: отклоняет небезопасные кросс-доменные запросы по заголовкам Fetch metadata без токенов. Терминирование TLS обычно выполняет ingress или балансировщик.

# JSON и контракты
Строгое чтение тела состоит из трёх шагов: ограничить размер, разобрать значение, убедиться, что после него нет данных.
```go
func decodeJSON(w http.ResponseWriter, r *http.Request, dst any) error {
    r.Body = http.MaxBytesReader(w, r.Body, 1<<20)
    dec := json.NewDecoder(r.Body)
    dec.DisallowUnknownFields()
    if err := dec.Decode(dst); err != nil {
        return err
    }
    if err := dec.Decode(&struct{}{}); !errors.Is(err, io.EOF) {
        return errors.New("body must contain a single JSON value")
    }
    return nil
}

func badRequest(w http.ResponseWriter, err error) {
    var tooBig *http.MaxBytesError
    if errors.As(err, &tooBig) {
        http.Error(w, "body too large", http.StatusRequestEntityTooLarge)
        return
    }
    http.Error(w, "invalid json", http.StatusBadRequest)
}
```
Один успешный `Decode` допускает хвост со вторым JSON-документом; поэтому второй вызов должен вернуть `io.EOF`. `DisallowUnknownFields` уместен, когда неизвестное поле считается ошибкой клиента (опечатка), и неуместен, если клиентам разрешено присылать расширения. Входные структуры отделяют от доменных: теги `json` в доменной модели привязывают её к формату API.

## omitempty, omitzero и отсутствие значения
| Тип поля | `omitempty` | `omitzero` (Go 1.24) |
|---|---|---|
| `int`, `bool`, `string` | Опускает `0`, `false`, `""`, в том числе осмысленные | Опускает те же нулевые значения |
| `time.Time` | Не опускает: структура никогда не «пуста» | Опускает нулевое время (используется метод `IsZero`) |
| указатель | Опускает `nil` | Опускает `nil` |
| слайс, карта | Опускает `nil` и пустые | Опускает только `nil` |

Значение `int` не различает отсутствующее поле и явный ноль; `*int` различает ноль и отсутствие, но не отличает отсутствие от `null`. Для PATCH нужны три состояния: поля нет (не менять), `null` (очистить), значение (записать).
```go
type Optional[T any] struct {
    Set   bool // поле присутствовало в JSON
    Null  bool // значение было null
    Value T
}

func (o *Optional[T]) UnmarshalJSON(b []byte) error {
    o.Set = true
    if string(b) == "null" {
        o.Null = true
        return nil
    }
    return json.Unmarshal(b, &o.Value)
}
```
Для отсутствующего поля `UnmarshalJSON` не вызывается, поэтому `Set` остаётся `false`. Числа больше 2^53 теряют точность при разборе в `float64` (например, при `any`): для идентификаторов используют `int64` в структуре, `Decoder.UseNumber` или строки. С Go 1.27 пакет `encoding/json` работает поверх реализации v2, поведение сохранено (кроме текста ошибок), а новые пакеты `encoding/json/v2` и `jsontext` доступны напрямую; v2 по умолчанию строже (отвергает дубликаты имён и некорректный UTF-8). До 1.27 v2 был экспериментом под `GOEXPERIMENT=jsonv2`. Откат на прежнюю реализацию: `GOEXPERIMENT=nojsonv2`.

# Middleware
Middleware имеет форму `func(http.Handler) http.Handler`: она оборачивает следующий обработчик и выполняет код до и после вызова `next.ServeHTTP`. Цепочка собирается функцией, порядок которой задаёт вложенность: первая в списке становится внешней.
```go
type Middleware func(http.Handler) http.Handler

func Chain(h http.Handler, mws ...Middleware) http.Handler {
    for i := len(mws) - 1; i >= 0; i-- {
        h = mws[i](h)
    }
    return h
}

type ctxKey struct{}

func RequestID(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        id := r.Header.Get("X-Request-Id")
        if id == "" || len(id) > 64 {
            id = rand.Text() // crypto/rand, Go 1.24+
        }
        w.Header().Set("X-Request-Id", id)
        ctx := context.WithValue(r.Context(), ctxKey{}, id)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

func RequestIDFrom(ctx context.Context) string {
    id, _ := ctx.Value(ctxKey{}).(string)
    return id
}
```
Идентификатор от клиента принимают с ограничением длины и набора символов, иначе он попадёт в логи как вектор внедрения строк. Тип ключа неэкспортируемый, чтобы пакеты не пересекались по ключам (правила `Value` описаны в [Go-(Concurrency)](https://github.com/darmoise/backend-wiki/wiki/Go-(Concurrency))).

Для журнала запросов нужны статус и размер ответа, поэтому `ResponseWriter` оборачивают:
```go
type statusRecorder struct {
    http.ResponseWriter
    status int
    bytes  int
}

func (s *statusRecorder) WriteHeader(code int) {
    if s.status == 0 {
        s.status = code
    }
    s.ResponseWriter.WriteHeader(code)
}

func (s *statusRecorder) Write(p []byte) (int, error) {
    if s.status == 0 {
        s.status = http.StatusOK // неявный 200
    }
    n, err := s.ResponseWriter.Write(p)
    s.bytes += n
    return n, err
}

// Unwrap позволяет http.ResponseController добраться до исходного writer.
func (s *statusRecorder) Unwrap() http.ResponseWriter { return s.ResponseWriter }

func Logging(log *slog.Logger) Middleware {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            start := time.Now()
            rec := &statusRecorder{ResponseWriter: w}
            next.ServeHTTP(rec, r)
            if rec.status == 0 {
                rec.status = http.StatusOK
            }
            log.LogAttrs(r.Context(), slog.LevelInfo, "request",
                slog.String("method", r.Method),
                slog.String("path", r.URL.Path),
                slog.Int("status", rec.status),
                slog.Int("bytes", rec.bytes),
                slog.Duration("took", time.Since(start)))
        })
    }
}
```
Встраивание интерфейса `http.ResponseWriter` скрывает дополнительные возможности исходного объекта (`Flusher`, `Hijacker`, `Pusher`): утверждение `w.(http.Flusher)` на обёртке не сработает. Метод `Unwrap` решает это для `ResponseController`, остальные интерфейсы нужно пробрасывать явно.

Перехват паники превращает падение обработчика в ответ 500 и запись в лог:
```go
func Recover(log *slog.Logger) Middleware {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            defer func() {
                p := recover()
                if p == nil {
                    return
                }
                if p == http.ErrAbortHandler {
                    panic(p) // намеренное прерывание ответа, сервер обработает сам
                }
                log.ErrorContext(r.Context(), "panic in handler",
                    "value", p, "stack", string(debug.Stack()))
                if rec, ok := w.(*statusRecorder); ok && rec.status != 0 {
                    panic(http.ErrAbortHandler) // ответ уже начат, 500 отправить нельзя
                }
                http.Error(w, "internal error", http.StatusInternalServerError)
            }()
            next.ServeHTTP(w, r)
        })
    }
}

handler := Chain(mux, RequestID, Logging(log), Recover(log))
```
Код 500 возможен только до начала записи ответа: `Recover` стоит внутри `Logging`, поэтому `w` здесь `*statusRecorder`, и ненулевой `status` означает, что ответ уже начат. Тогда паника сначала логируется (стек уже записан), затем ответ обрывается через `panic(http.ErrAbortHandler)`, иначе вторая запись испортила бы его. Сервер и без этой middleware перехватывает панику обработчика на уровне соединения, но клиент получает обрыв, а не 500. Перехват действует только в горутине обработчика: паника в горутине, запущенной из него, завершает процесс, это разобрано в [Go-(Concurrency)](https://github.com/darmoise/backend-wiki/wiki/Go-(Concurrency)). Порядок в примере: `RequestID` снаружи, чтобы идентификатор был виден внутренним слоям; `Logging` снаружи `Recover`, чтобы журнал увидел статус 500, записанный после паники.

# HTTP-клиент
`http.Client` и `Transport` потокобезопасны и рассчитаны на совместное использование. Новый `Transport` на каждый запрос лишает сервис пула соединений и накапливает сокеты. Значения `DefaultTransport` (по документации: `MaxIdleConns` 100, `IdleConnTimeout` 90 с, `TLSHandshakeTimeout` 10 с, таймаут установки соединения 30 с) разумны, но `MaxIdleConnsPerHost` по умолчанию равен 2 (`DefaultMaxIdleConnsPerHost`): при высокой нагрузке на один хост соединения сверх двух закрываются после использования и открываются заново.
```go
func newClient() *http.Client {
    tr := http.DefaultTransport.(*http.Transport).Clone()
    tr.MaxIdleConnsPerHost = 20
    tr.MaxConnsPerHost = 100
    tr.ResponseHeaderTimeout = 5 * time.Second
    return &http.Client{Transport: tr, Timeout: 10 * time.Second}
}

func getJSON(ctx context.Context, c *http.Client, url string, out any) error {
    req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
    if err != nil {
        return err
    }
    resp, err := c.Do(req)
    if err != nil {
        return err
    }
    defer resp.Body.Close()
    if resp.StatusCode != http.StatusOK {
        io.Copy(io.Discard, io.LimitReader(resp.Body, 4<<10)) // дочитать немного ради повторного использования
        return &StatusError{Code: resp.StatusCode}
    }
    return json.NewDecoder(io.LimitReader(resp.Body, 1<<20)).Decode(out)
}

type StatusError struct{ Code int }

func (e *StatusError) Error() string { return "upstream status " + strconv.Itoa(e.Code) }
```
`Do` возвращает ошибку только при сбое обмена; статусы 404 и 503 приходят как обычный ответ, и `resp.Body` закрывают на всех путях. До Go 1.27 для повторного использования HTTP/1-соединения тело нужно было дочитать до конца самому; с Go 1.27 при `Close` оставшееся содержимое HTTP/1 дочитывается автоматически до консервативного предела. Явный `io.LimitReader` остаётся безопасным вариантом для версий ниже и не позволяет огромному ошибочному ответу расходовать время и память. `Client.Timeout` включает чтение тела, поэтому для потоковых ответов вместо него используют контекст запроса.

## Повторы с экспоненциальной задержкой
Повтор безопасен для идемпотентных операций (GET, PUT, DELETE); для POST нужен ключ идемпотентности (заголовок `Idempotency-Key`), иначе вызов с неизвестным исходом выполнится дважды. Общий бюджет задаёт дедлайн контекста, а не число попыток.
```go
func retry(ctx context.Context, attempts int, base time.Duration, fn func(context.Context) error) error {
    var err error
    for i := 0; i < attempts; i++ {
        if err = fn(ctx); err == nil || !retryable(err) {
            return err
        }
        // полный jitter: случайная пауза от 0 до base*2^i, чтобы клиенты не повторяли синхронно
        t := time.NewTimer(rand.N(base << i))
        select {
        case <-ctx.Done():
            t.Stop()
            return errors.Join(err, ctx.Err())
        case <-t.C:
        }
    }
    return fmt.Errorf("after %d attempts: %w", attempts, err)
}
```
Здесь `rand` означает `math/rand/v2`, а `retryable` предполагается заданной: повторяются сетевые ошибки и статусы 429, 502, 503, 504, но не `context.Canceled` и не 4xx. Без jitter (случайного разброса) клиенты, потерявшие связь одновременно, повторяют запросы одновременно и добивают восстанавливающийся сервис. Кроме повторов от перегрузки защищают circuit breaker и ограничение скорости, см. раздел о resilience.

# Запуск и остановка
Остановка включает пять шагов: перестать принимать новую работу, отдать балансировщику время убрать экземпляр из ротации, дать активным обработчикам закончить, остановить фоновых работников, закрыть зависимости в порядке, обратном созданию.
```go
func run(ctx context.Context, cfg Config, log *slog.Logger) error {
    ctx, stop := signal.NotifyContext(ctx, os.Interrupt, syscall.SIGTERM)
    defer stop()

    var ready atomic.Bool
    mux := http.NewServeMux()
    mux.HandleFunc("GET /livez", func(w http.ResponseWriter, _ *http.Request) {
        w.WriteHeader(http.StatusOK)
    })
    mux.HandleFunc("GET /readyz", func(w http.ResponseWriter, _ *http.Request) {
        if !ready.Load() {
            http.Error(w, "not ready", http.StatusServiceUnavailable)
            return
        }
        w.WriteHeader(http.StatusOK)
    })
    srv := newServer(cfg.Addr, Chain(mux, RequestID, Logging(log), Recover(log)))

    errc := make(chan error, 1)
    go func() {
        if err := srv.ListenAndServe(); !errors.Is(err, http.ErrServerClosed) {
            errc <- err
        }
        close(errc)
    }()
    ready.Store(true)

    select {
    case err := <-errc:
        return err // сервер не стартовал, например порт занят
    case <-ctx.Done():
    }
    stop() // повторный сигнал завершит процесс сразу
    ready.Store(false)
    time.Sleep(cfg.DrainDelay) // время, чтобы балансировщик убрал экземпляр

    shutdownCtx, cancel := context.WithTimeout(context.WithoutCancel(ctx), cfg.ShutdownTimeout)
    defer cancel()
    if err := srv.Shutdown(shutdownCtx); err != nil {
        _ = srv.Close()
        return fmt.Errorf("shutdown: %w", err)
    }
    return <-errc // дождаться выхода ListenAndServe
}
```
Предполагается тип `Config` из раздела о конфигурации. Важные детали:
1. контекст для `Shutdown` создают из `context.WithoutCancel`, потому что исходный контекст уже отменён сигналом, а `WithTimeout` от него дал бы немедленный отказ;
2. `ListenAndServe` возвращает `ErrServerClosed` сразу после вызова `Shutdown`, и `main` не должен завершаться, пока `Shutdown` не вернулся, иначе активные запросы оборвутся;
3. `Shutdown` по документации закрывает слушающие сокеты, закрывает простаивающие соединения и ждёт, пока остальные станут простаивающими; перехваченные (hijacked) соединения, например WebSocket, он не ждёт, их закрывают отдельно через `RegisterOnShutdown`;
4. если бюджет истёк, `Shutdown` возвращает ошибку контекста, и вызывающий решает, нужен ли `Server.Close` (так сделано в примере);
5. нельзя задавать `Server.BaseContext` отменяемым сигнальным контекстом: все активные обработчики получат отмену в момент SIGTERM, и мягкая остановка превратится в обрыв.

Порядок закрытия зависимостей: сервер (новые запросы), потребители сообщений (дочитать текущие, закоммитить, выйти из группы), очереди и пулы работников, клиенты БД и Redis, провайдер трассировки (сброс буфера). Подробнее о мягкой остановке работников и канале-владельце в [Go-(Concurrency)](https://github.com/darmoise/backend-wiki/wiki/Go-(Concurrency)). В Spring Boot аналогом служит `server.shutdown=graceful`.

## Kubernetes: сигналы и пробы
| Событие | Что происходит | Реакция сервиса |
|---|---|---|
| Удаление пода | Под помечается завершающимся; удаление из списка адресов Service и отправка SIGTERM идут параллельно и асинхронно | Запросы ещё приходят после SIGTERM: нужна пауза `DrainDelay` или `preStop` |
| SIGTERM | `kubelet` просит остановить главный процесс контейнера | `signal.NotifyContext`, `readyz` начинает отвечать 503, затем `Shutdown` |
| Истечение `terminationGracePeriodSeconds` | Процессу отправляется SIGKILL | `DrainDelay + ShutdownTimeout` должны быть меньше этого периода (по умолчанию 30 с) |
| Проба `readiness` | Неготовый под исключается из балансировки | Отвечает неготовностью при перегрузке, потере БД, во время остановки |
| Проба `liveness` | Неживой контейнер перезапускается | Не зависит от внешних систем, иначе сбой БД вызовет каскад перезапусков |

Процесс должен быть PID 1 контейнера или получать сигналы от init, иначе обёртка-оболочка не перешлёт SIGTERM. Лимиты памяти и CPU связываются с рантаймом через `GOMEMLIMIT` (мягкий предел памяти рантайма) и `GOMAXPROCS` (число процессоров для горутин), см. [Go-Runtime](https://github.com/darmoise/backend-wiki/wiki/Go-Runtime). Манифесты, пробы и стратегии выкатки разобраны в [Docker-Kubernetes-Helm](https://github.com/darmoise/backend-wiki/wiki/Docker-Kubernetes-Helm).

# gRPC в Go
Контракт описывается в `.proto`, генератор создаёт интерфейс сервера и клиентские заглушки; теория (типы вызовов, protobuf, сравнение с REST) приведена в [gRPC](https://github.com/darmoise/backend-wiki/wiki/gRPC). Go-специфика состоит в следующем.
1. Клиентский `ClientConn` создают один раз: `grpc.NewClient(target, opts...)` (функции `Dial` и `DialContext` объявлены устаревшими). `NewClient` не выполняет сетевого ввода-вывода, соединение устанавливается при первом вызове; без схемы в адресе по документации используется DNS-резолвер;
2. Дедлайн передаётся в контексте вызова и пересылается серверу; на сервере `ctx` уже содержит его, поэтому БД и нижестоящие вызовы получают остаток бюджета автоматически. Без дедлайна вызов может ждать бесконечно;
3. Ошибки домена отображают на границе в статусы: `status.Error(codes.NotFound, ...)`; необработанная ошибка превращается в `codes.Unknown`;
4. Общие обязанности (метрики, трассировка, перехват паники, отображение ошибок) выносят в interceptor (перехватчик вызова): аналог middleware, `grpc.ChainUnaryInterceptor` и `grpc.ChainStreamInterceptor`. Трассировка подключается через `grpc.StatsHandler(otelgrpc.NewServerHandler())`;
5. Максимальный размер входящего сообщения по умолчанию 4 МиБ; больший вызов завершается ошибкой, лимит меняют опциями сервера и клиента, но потоковая передача обычно лучше.
```go
func mapErrors(ctx context.Context, req any, _ *grpc.UnaryServerInfo, h grpc.UnaryHandler) (any, error) {
    resp, err := h(ctx, req)
    if err == nil {
        return resp, nil
    }
    if _, ok := status.FromError(err); ok {
        return nil, err // уже статус
    }
    switch {
    case errors.Is(err, ErrUserMissing):
        return nil, status.Error(codes.NotFound, "user not found")
    case errors.Is(err, context.DeadlineExceeded):
        return nil, status.Error(codes.DeadlineExceeded, "deadline exceeded")
    default:
        return nil, status.Error(codes.Internal, "internal error")
    }
}

func stopGRPC(s *grpc.Server, grace time.Duration) {
    done := make(chan struct{})
    go func() {
        s.GracefulStop()
        close(done)
    }()
    select {
    case <-done:
    case <-time.After(grace):
        s.Stop() // принудительно обрывает оставшиеся вызовы
    }
}
```
`GracefulStop` по документации блокируется, пока не завершатся все текущие вызовы, а долгий стрим задерживает его бесконечно, поэтому нужен путь к принудительному `Stop`. В grpc-java аналогом служат `shutdown` и `awaitTermination` с последующим `shutdownNow`. Готовые перехватчики для логирования и восстановления после паники собраны в проекте `go-grpc-middleware`.

# Конфигурация
Сервис читает конфигурацию при старте один раз, проверяет её целиком и завершается с понятной ошибкой, если значение отсутствует или неверно. Источник по принципу двенадцати факторов (12-factor app) переменные окружения: Kubernetes передаёт их из ConfigMap и Secret, а изменение требует перезапуска пода. Структура с явными полями и функцией чтения, получающей `getenv` параметром, проверяется тестом без изменения окружения процесса.
```go
type Config struct {
    Addr            string
    DatabaseURL     string
    DrainDelay      time.Duration
    ShutdownTimeout time.Duration
}

func loadConfig(getenv func(string) string) (Config, error) {
    var errs []error
    dur := func(key string, def time.Duration) time.Duration {
        v := getenv(key)
        if v == "" {
            return def
        }
        d, err := time.ParseDuration(v)
        if err != nil {
            errs = append(errs, fmt.Errorf("%s: %w", key, err))
        }
        return d
    }
    cfg := Config{
        Addr:            cmp.Or(getenv("ADDR"), ":8080"),
        DatabaseURL:     getenv("DATABASE_URL"),
        DrainDelay:      dur("DRAIN_DELAY", 5*time.Second),
        ShutdownTimeout: dur("SHUTDOWN_TIMEOUT", 20*time.Second),
    }
    if cfg.DatabaseURL == "" {
        errs = append(errs, errors.New("DATABASE_URL is required"))
    }
    return cfg, errors.Join(errs...)
}
```
Вызов `loadConfig(os.Getenv)` в `main` собирает все ошибки сразу через `errors.Join`, а не по одной за запуск. Библиотеки (`caarlos0/env`, `envconfig`, `viper`, `koanf`) добавляют разбор тегов, файлы и слои источников; взамен вырастает неявность, поэтому для сервиса с десятком параметров хватает стандартной библиотеки. Секреты в лог не попадают: тип с методом `LogValue() slog.Value` (интерфейс `slog.LogValuer`) печатает `***`. В Spring Boot эту роль играет `@ConfigurationProperties` с валидацией, в Go проверка пишется явно.

# Логирование и slog
Пакет `log/slog` (Go 1.21) разделяет три роли: `Logger` принимает сообщение и атрибуты, `Handler` форматирует и пишет (`NewJSONHandler`, `NewTextHandler`), `Record` переносит данные между ними. Журнал в production пишут в формате JSON в stdout, а сборку и доставку делает платформа (подробнее об ELK в [Observability-Prometheus-Grafana-ELK](https://github.com/darmoise/backend-wiki/wiki/Observability-Prometheus-Grafana-ELK)).
1. `slog.SetDefault` заменяет логгер по умолчанию и перенаправляет туда вывод стандартного пакета `log`;
2. `logger.With("service", "orders")` возвращает логгер с постоянными полями; `slog.Group` собирает вложенные;
3. `LogAttrs` с типизированными `slog.String`, `slog.Int` не создаёт промежуточных `any` и быстрее вариативной формы `Info(msg, "k", v)`; нечётное число аргументов в вариативной форме даёт поле `!BADKEY`;
4. `HandlerOptions.Level` может быть `*slog.LevelVar`, тогда уровень меняют на лету без перезапуска; `AddSource` добавляет файл и строку; `ReplaceAttr` переименовывает и скрывает поля;
5. `slog.NewMultiHandler` с Go 1.26 пишет в несколько обработчиков.

В Java идентификатор запроса хранится в MDC (ThreadLocal), в Go потоков-владельцев нет, поэтому поля берут из контекста. Методы `InfoContext` и аналоги передают `ctx` обработчику, но стандартные обработчики его не читают: нужна обёртка.
```go
type ctxHandler struct{ slog.Handler }

func (h ctxHandler) Handle(ctx context.Context, r slog.Record) error {
    if id := RequestIDFrom(ctx); id != "" {
        r.AddAttrs(slog.String("request_id", id))
    }
    if sc := trace.SpanContextFromContext(ctx); sc.HasTraceID() {
        r.AddAttrs(slog.String("trace_id", sc.TraceID().String()))
    }
    return h.Handler.Handle(ctx, r)
}

func (h ctxHandler) WithAttrs(a []slog.Attr) slog.Handler { return ctxHandler{h.Handler.WithAttrs(a)} }
func (h ctxHandler) WithGroup(n string) slog.Handler     { return ctxHandler{h.Handler.WithGroup(n)} }
```
Без переопределения `WithAttrs` и `WithGroup` логгер после `With(...)` получит внутренний обработчик без обёртки, и поля контекста пропадут. Ошибку либо возвращают, либо логируют, но не оба действия сразу ([Go-Types-and-Interfaces](https://github.com/darmoise/backend-wiki/wiki/Go-Types-and-Interfaces)). Полное тело запроса, токены и персональные данные в поля не включают.

# Метрики и трассировка
## Prometheus
Клиентская библиотека `client_golang` предоставляет счётчик (`Counter`), измеритель (`Gauge`), гистограмму (`Histogram`) и сводку. Для HTTP-сервиса обычно собирают набор RED: число запросов (rate), ошибки (errors), длительность (duration). `promauto` регистрирует метрику в реестре по умолчанию сразу при создании, а реестр по умолчанию уже содержит коллекторы рантайма Go (`go_goroutines`, `go_memstats_*`) и процесса.
```go
var httpDuration = promauto.NewHistogramVec(prometheus.HistogramOpts{
    Name:    "http_request_duration_seconds",
    Help:    "Request latency by method, route and status.",
    Buckets: prometheus.DefBuckets,
}, []string{"method", "route", "status"})

func Metrics(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        rec := &statusRecorder{ResponseWriter: w}
        next.ServeHTTP(rec, r)
        if rec.status == 0 {
            rec.status = http.StatusOK
        }
        route := r.Pattern // пусто, если запрос не дошёл до ServeMux
        httpDuration.WithLabelValues(r.Method, route, strconv.Itoa(rec.status)).
            Observe(time.Since(start).Seconds())
    })
}
```
Ловушка с `r.Pattern` описана выше: чтобы значение было видно, `Metrics` должна получать тот же экземпляр запроса, что и мультиплексор (например, быть самой внутренней в цепочке). Главная опасность метрик состоит в кардинальности меток (cardinality): каждая новая комбинация значений создаёт отдельный временной ряд, поэтому идентификатор пользователя, сырой путь и текст ошибки в метках запрещены. Эндпоинт `promhttp.Handler()` публикуют на внутреннем порту, а не в публичном роутере. Готовые обёртки `promhttp.InstrumentHandlerDuration` и `InstrumentHandlerCounter` решают ту же задачу. Метрики Micrometer и Actuator в Spring создаются автоматически, в Go инструментирование добавляют явно.

## OpenTelemetry
Трассировка (tracing) показывает путь запроса через сервисы как дерево спанов (span, участок работы с началом и длительностью). Идентификатор трассы передаётся между сервисами в заголовке `traceparent` (W3C Trace Context) и внутри процесса в `context.Context`. Поэтому горутина, запущенная с `context.Background()`, обрывает трассу, а `context.WithoutCancel` сохраняет её, убирая только отмену.
```go
func setupTracing(ctx context.Context) (shutdown func(context.Context) error, err error) {
    exp, err := otlptracegrpc.New(ctx) // адрес из стандартных переменных OTEL_EXPORTER_OTLP_*
    if err != nil {
        return nil, err
    }
    tp := sdktrace.NewTracerProvider(sdktrace.WithBatcher(exp))
    otel.SetTracerProvider(tp)
    otel.SetTextMapPropagator(propagation.NewCompositeTextMapPropagator(
        propagation.TraceContext{}, propagation.Baggage{}))
    return tp.Shutdown, nil
}

func (s *Billing) Charge(ctx context.Context, id int64) error {
    ctx, span := otel.Tracer("billing").Start(ctx, "Charge")
    defer span.End()
    if err := s.repo.Debit(ctx, id); err != nil {
        span.RecordError(err)
        span.SetStatus(otelcodes.Error, "debit failed")
        return err
    }
    return nil
}
```
Здесь `otelcodes` служит псевдонимом пакета `go.opentelemetry.io/otel/codes`, чтобы имя не пересекалось с `codes` из gRPC. Сервер оборачивают `otelhttp.NewHandler(mux, "http")`, исходящий клиент оборачивают `otelhttp.NewTransport(base)`, gRPC подключается через stats handler. Экспорт идёт пакетами (`WithBatcher`), поэтому `tp.Shutdown` вызывают при остановке, иначе последние спаны теряются. В Java тот же эффект часто даёт агент без изменения кода; в Go инструментирование явное. Оценка доли записываемых трасс (sampling) настраивается в провайдере, а не в коде обработчиков.

# Архитектура и DI
Типовая раскладка: `cmd/api/main.go` читает и проверяет конфигурацию, создаёт пул, репозиторий и обработчики (точка сборки, composition root). `internal/users` содержит сценарий работы с пользователем. Сервис объявляет небольшой интерфейс хранилища там, где потребляет его; структура PostgreSQL удовлетворяет ему неявно. Конструктор принимает обязательные зависимости явно. Функциональные опции (`WithTimeout`) подходят для необязательных параметров с разумным значением по умолчанию. Если параметры обязательны, конструктор с именованной структурой конфигурации проще проверить. Раскладка каталогов и `internal` описаны в [Go-Modules-and-Tooling](https://github.com/darmoise/backend-wiki/wiki/Go-Modules-and-Tooling).

При таком устройстве HTTP и PostgreSQL служат адаптерами, бизнес-правило можно испытать без сети. Здесь проявляются инверсия зависимостей и разделение интерфейсов из SOLID. Выделение слоя оправдано, если он задаёт транзакционную границу, преобразует ошибку или изолирует внешний протокол. Механическая пара `FooService/FooServiceImpl` для каждой структуры усложняет навигацию.

| Способ | Как работает | Когда выбирать | Компромисс |
|---|---|---|---|
| Ручная сборка в `main` | Конструкторы вызываются явно | Почти всегда, до сотни зависимостей | Длинная функция сборки, зато читаемая и проверяется компилятором |
| `google/wire` | Генерирует код сборки по провайдерам, ошибки видны при генерации | Большой граф, желание проверок до запуска | Репозиторий помечен архивным на GitHub, шаг генерации |
| `uber-go/fx` (на `dig`) | Контейнер на рефлексии, хуки `OnStart` и `OnStop` | Модульные приложения со сложным жизненным циклом | Ошибки графа проявляются при старте, неявные зависимости |

Spring решает ту же задачу контейнером IoC на рефлексии и прокси; идиома Go предпочитает явную сборку, потому что граф зависимостей читается в одном месте. Антипаттерны: глобальные переменные и побочные эффекты в `init()` (подключение к БД при импорте), `context.Context` в полях структуры, пакеты `utils` и `common`, передача `*sql.DB` в обработчики, интерфейсы «на вырост» без второго потребителя, сервис-локатор через контекст.

# Устойчивость к отказам
Паттерны (circuit breaker, retry, timeout, bulkhead) и их порядок описаны в [Resilience](https://github.com/darmoise/backend-wiki/wiki/Resilience) на примере Resilience4j. В Go готового аннотационного слоя нет: приёмы собирают из примитивов.

| Приём | Реализация в Go | Ловушка |
|---|---|---|
| Таймаут | Дедлайн контекста, `Client.Timeout`, `ReadHeaderTimeout` | Таймаут нижестоящего вызова больше остатка бюджета входящего |
| Повтор | Функция `retry` выше, только для идемпотентных операций | Повторы на всех уровнях умножают нагрузку (усиление повторов) |
| Circuit breaker (размыкатель цепи) | `sony/gobreaker` | Счёт ошибок включает отмены клиента |
| Bulkhead (перегородка) | Семафор на буферизованном канале или `semaphore.Weighted` | Общий пул на все зависимости |
| Ограничение скорости | `golang.org/x/time/rate` | Карта лимитеров по клиентам без вытеснения растёт бесконечно |
| Сброс нагрузки (load shedding) | Быстрый отказ 503 при полной очереди | Отказ без `Retry-After` вызывает шторм повторов |

```go
cb := gobreaker.NewCircuitBreaker[*Quote](gobreaker.Settings{
    Name:        "pricing",
    MaxRequests: 3,                // пробных запросов в полуоткрытом состоянии
    Interval:    30 * time.Second, // период сброса счётчиков в закрытом состоянии
    Timeout:     15 * time.Second, // сколько цепь остаётся открытой
    ReadyToTrip: func(c gobreaker.Counts) bool {
        return c.Requests >= 20 && float64(c.TotalFailures)/float64(c.Requests) > 0.5
    },
    IsExcluded: func(err error) bool { return errors.Is(err, context.Canceled) },
})

quote, err := cb.Execute(func() (*Quote, error) { return pricing.Get(ctx, id) })
if errors.Is(err, gobreaker.ErrOpenState) || errors.Is(err, gobreaker.ErrTooManyRequests) {
    return fallbackQuote(id), nil // деградация вместо ошибки
}
```
Поля `Settings`, `Counts`, `IsExcluded` и ошибки `ErrOpenState`, `ErrTooManyRequests` соответствуют документации версии v2 (`github.com/sony/gobreaker/v2`, обобщённый `NewCircuitBreaker[T]`). Типичный пример ограничения частоты как middleware:
```go
func RateLimit(l *rate.Limiter) Middleware {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            if !l.Allow() {
                w.Header().Set("Retry-After", "1")
                http.Error(w, "too many requests", http.StatusTooManyRequests)
                return
            }
            next.ServeHTTP(w, r)
        })
    }
}
```
Один общий лимитер защищает сервис в целом; лимит на клиента требует карты лимитеров с удалением неактивных записей. Ограничение скорости, семафоры и мягкий сброс нагрузки в терминах горутин описаны в [Go-(Concurrency)](https://github.com/darmoise/backend-wiki/wiki/Go-(Concurrency)).

## Источники
- [Пакет net/http](https://pkg.go.dev/net/http)
- [Routing Enhancements for Go 1.22](https://go.dev/blog/routing-enhancements)
- [Пакет encoding/json](https://pkg.go.dev/encoding/json)
- [Пакет log/slog](https://pkg.go.dev/log/slog)
- [Пакет golang.org/x/time/rate](https://pkg.go.dev/golang.org/x/time/rate)
- [gRPC-Go](https://pkg.go.dev/google.golang.org/grpc)
- [Prometheus client_golang: promauto](https://pkg.go.dev/github.com/prometheus/client_golang/prometheus/promauto)
- [Prometheus client_golang: promhttp](https://pkg.go.dev/github.com/prometheus/client_golang/prometheus/promhttp)
- [OpenTelemetry Go: otelhttp](https://pkg.go.dev/go.opentelemetry.io/contrib/instrumentation/net/http/otelhttp)
- [OpenTelemetry Go: otelgrpc](https://pkg.go.dev/go.opentelemetry.io/contrib/instrumentation/google.golang.org/grpc/otelgrpc)
- [sony/gobreaker v2](https://pkg.go.dev/github.com/sony/gobreaker/v2)
- [uber-go/fx](https://pkg.go.dev/go.uber.org/fx)
- [google/wire](https://pkg.go.dev/github.com/google/wire)
- [Kubernetes: жизненный цикл пода](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Go 1.22 Release Notes](https://go.dev/doc/go1.22)
- [Go 1.24 Release Notes](https://go.dev/doc/go1.24)
- [Go 1.25 Release Notes](https://go.dev/doc/go1.25)
- [Go 1.26 Release Notes](https://go.dev/doc/go1.26)
- [Go 1.27 Release Notes](https://go.dev/doc/go1.27)
