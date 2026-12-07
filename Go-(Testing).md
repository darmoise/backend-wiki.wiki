# Тестирование Go-сервисов: от табличных тестов до интеграции
Тестовая инфраструктура Go входит в стандартную поставку: пакет `testing`, команда `go test`, `httptest` для HTTP, встроенные фаззинг (fuzzing, автоматический подбор входных данных для поиска ошибок), бенчмарки и измерение покрытия. Внешних фреймворков для запуска тестов не требуется, а специализированные библиотеки (`testify`, генераторы заглушек, Testcontainers) закрывают отдельные потребности. Этот файл описывает организацию тестов, подмену зависимостей, проверку HTTP-обработчиков и клиентов, тесты отмены и таймеров без реального ожидания, интеграцию с PostgreSQL, golden-файлы (эталонные файлы с ожидаемым выводом), фаззинг, покрытие и команды запуска. Общая стратегия, пирамида тестов и аргументы за настоящую БД вместо H2 описаны в [Unit-Testing](https://github.com/darmoise/backend-wiki/wiki/Unit-Testing) для Java и применимы без изменений. Обработчик `getUser` берётся из [Go-Backend](https://github.com/darmoise/backend-wiki/wiki/Go-Backend), измерения и профилирование находятся в [Go-Performance](https://github.com/darmoise/backend-wiki/wiki/Go-Performance), модули и теги сборки в [Go-Modules-and-Tooling](https://github.com/darmoise/backend-wiki/wiki/Go-Modules-and-Tooling). Примеры рассчитаны на модуль с директивой `go 1.25`, версионно-зависимое помечено.

# Организация тестов
## Соответствие JUnit
Тест представляет собой функцию `TestXxx(t *testing.T)` в файле с суффиксом `_test.go`. Файл с `package order` видит неэкспортируемые идентификаторы (тест «изнутри»), файл с `package order_test` пользуется только публичным API (тест «снаружи»), и второй вариант предпочтителен для проверки контракта.

| JUnit 5, Mockito | Go |
|---|---|
| `@Test` | `TestXxx` в `_test.go` |
| `@ParameterizedTest` | Табличный тест с `t.Run` |
| `@BeforeEach`, `@AfterEach` | Вспомогательная функция и `t.Cleanup` |
| `@BeforeAll` | `TestMain` |
| `@TempDir` | `t.TempDir()` |
| `@Tag`, `Assumptions` | Теги сборки, `testing.Short()`, `t.Skip` |
| Mockito | Ручные fake, `gomock`, `mockery`, `moq` |
| AssertJ | `if` с `t.Errorf`, `testify`, `go-cmp` |
| `@Timeout` | `-timeout`, контекст с дедлайном |

## Fake, stub и mock
В модульном тесте заменяют границу ввода-вывода, а само правило оставляют настоящим. Терминология:
1. stub (заглушка) возвращает заранее заданные ответы и ничего не проверяет;
2. fake (упрощённая рабочая реализация) хранит состояние, например репозиторий в памяти на `map`;
3. mock (имитация с ожиданиями) проверяет, какие вызовы и в каком порядке произошли.

Статическая типизация позволяет небольшому интерфейсу, объявленному на стороне потребителя, реализоваться ровно одной нужной операцией: stub часто выглядит как функциональный тип с методом (см. `lookupFn` ниже). Fake надёжнее, когда важен результат, а не последовательность вызовов: тест не ломается при рефакторинге внутренностей. Mock оправдан, когда порядок или состав вызовов и есть правило, например «не коммитить offset при ошибке записи». Генераторы:

| Инструмент | Как работает | Компромисс |
|---|---|---|
| `go.uber.org/mock` (`gomock`) | Генерирует mock с ожиданиями `EXPECT().Method(...).Return(...)` | Строгие ожидания делают тест хрупким |
| `mockery` | Генерирует mock поверх `testify/mock` | Типизация ожиданий слабее |
| `moq` | Генерирует структуру с полем-функцией на каждый метод | Проверки порядка вызовов нет, зато код читается как обычный Go |

Правило выбора: сначала fake и stub, mock только там, где вызов является наблюдаемым поведением. Тест, который повторяет реализацию построчно, не защищает от регрессий.

## Утверждения и сравнение
`testify` даёт пакеты `require` (при невыполненном условии завершает текущий тест) и `assert` (фиксирует ошибку и позволяет собрать несколько расхождений). Методы, завершающие тест через `FailNow` (`t.Fatal`, `require.*`), можно вызывать только из горутины теста: из другой горутины следует использовать `t.Error` и передать результат каналом. Для сравнения сложных значений `reflect.DeepEqual` даёт лишь «да или нет», а `cmp.Diff` из `github.com/google/go-cmp` печатает различия по полям. Пакет `testify/suite` воспроизводит жизненный цикл JUnit (`SetupTest`), но скрывает поток управления и усложняет `t.Parallel`, поэтому многие команды обходятся функциями-помощниками.

# Табличные тесты
Табличный тест перечисляет сценарии срезом структур и запускает каждый через `t.Run`. Фрагмент проверяет `getUser` из [Go-Backend](https://github.com/darmoise/backend-wiki/wiki/Go-Backend) (предполагаются `User`, `Lookup`, `ErrUserMissing` и `getUser` оттуда). Запрос проходит через настоящий `ServeMux`, поэтому проверяются и маршрут, и `PathValue`:
```go
type lookupFn func(context.Context, int64) (User, error)

func (f lookupFn) ByID(ctx context.Context, id int64) (User, error) {
    return f(ctx, id)
}

func TestGetUser(t *testing.T) {
    repo := lookupFn(func(_ context.Context, id int64) (User, error) {
        if id == 7 {
            return User{ID: id}, nil
        }
        return User{}, ErrUserMissing
    })
    tests := []struct {
        name   string
        path   string
        status int
    }{
        {"found", "/users/7", http.StatusOK},
        {"missing", "/users/42", http.StatusNotFound},
        {"bad id", "/users/x", http.StatusBadRequest},
    }
    for _, tc := range tests {
        t.Run(tc.name, func(t *testing.T) {
            t.Parallel() // модуль go 1.22+: у каждой итерации собственная tc
            mux := http.NewServeMux()
            mux.HandleFunc("GET /users/{id}", getUser(repo))
            w := httptest.NewRecorder()
            mux.ServeHTTP(w, httptest.NewRequest(http.MethodGet, tc.path, nil))
            if w.Code != tc.status {
                t.Fatalf("status = %d, want %d", w.Code, tc.status)
            }
            if tc.status == http.StatusOK {
                var u User
                if err := json.Unmarshal(w.Body.Bytes(), &u); err != nil || u.ID != 7 {
                    t.Fatalf("body = %q, err = %v", w.Body.String(), err)
                }
            }
        })
    }
}
```
Что важно в этом тесте:
1. `t.Run` даёт сценарию отдельный результат и имя: пробелы в имени заменяются подчёркиванием, поэтому нужный случай запускается как `go test -run 'TestGetUser/bad_id'`;
2. `t.Parallel()` приостанавливает подтест до завершения последовательной части родителя, затем подтесты идут одновременно (не более `-parallel`, по умолчанию `GOMAXPROCS`);
3. до Go 1.22 переменная цикла была общей, и параллельные подтесты видели только последний сценарий: тест оставался зелёным, проверяя один случай. Тогда писали `tc := tc`, теперь для модулей с `go 1.22` и выше это не нужно (подробнее в [Go-Core](https://github.com/darmoise/backend-wiki/wiki/Go-Core));
4. параллельные тесты должны владеть своими fixture (тестовые данные и окружение). Изменение глобальной конфигурации, переменных окружения или общей строки в тестовой БД делает результат зависимым от порядка. `t.Setenv` и `t.Chdir` в параллельном тесте запрещены: они меняют состояние всего процесса.

## Помощники и окружение
Методы `testing.T` убирают шаблонный код:

| Метод | Назначение |
|---|---|
| `t.Helper()` | Помечает функцию как помощника: сообщение об ошибке указывает на строку вызывающего теста |
| `t.Cleanup(f)` | Выполняет `f` после теста и его подтестов в порядке LIFO (последним зарегистрирован, первым выполнен) |
| `t.TempDir()` | Каталог, удаляемый после теста |
| `t.Setenv(k, v)` | Переменная окружения до конца теста |
| `t.Context()` | Контекст, отменяемый перед вызовом функций очистки (с Go 1.24) |
| `t.Chdir(dir)` | Смена рабочего каталога на время теста (с Go 1.24) |
| `t.ArtifactDir()` | Каталог для файлов результата, сохраняется при флаге `-artifacts` (с Go 1.26) |

Подготовку на весь пакет (запуск контейнера, чтение конфигурации) выполняет `TestMain`:
```go
func TestMain(m *testing.M) {
    setup()          // предполагается: подготовка пакета
    defer teardown() // предполагается: освобождение ресурсов
    m.Run()
}
```
С Go 1.15 вызывать `os.Exit` вручную не нужно: если `TestMain` возвращается, обёртка передаёт в `os.Exit` результат `m.Run`, а отложенные вызовы выполняются. Явный `os.Exit(m.Run())` их пропускает. Перед вызовом `TestMain` флаги ещё не разобраны (`flag.Parse` вызывается самим кодом `TestMain`, если он зависит от флагов).

# HTTP-тесты
Выбор способа зависит от того, что проверяется:

| Способ | Что проходит | Когда использовать |
|---|---|---|
| `httptest.NewRecorder` | Прямой вызов `ServeHTTP`, без сети | Маршрут, статус, тело, заголовки обработчика и цепочки middleware (промежуточных обработчиков) |
| `httptest.NewServer` | Настоящий сервер на loopback-интерфейсе | HTTP-клиент, редиректы, повторы, таймауты; `NewTLSServer` добавляет TLS |
| `httptest.NewTestServer(t, h)` | Сервер на сетевом стеке в памяти, принимает `testing.TB` (с Go 1.27) | Те же случаи вместе с `testing/synctest`, где настоящие сокеты мешают |

Recorder не проверяет поведение сети: таймауты сервера, закрытие соединения и потоковую запись он не воспроизводит. Результат читают через `w.Result()`, а целиком `http.Response` с `DeepEqual` не сравнивают: документация предупреждает, что набор полей будет расти. Middleware проверяют вызовом цепочки с «пробным» обработчиком: он записывает то, что получил из контекста запроса, а тест сравнивает это с ожиданием. Для middleware восстановления после паники достаточно обработчика, вызывающего `panic`, и проверки ответа 500 без падения теста.

Клиент с повторными попытками проверяют на сервере, который отвечает ошибкой нужное число раз:
```go
func TestClientRetriesOn503(t *testing.T) {
    var calls atomic.Int32
    srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        if calls.Add(1) < 3 {
            w.WriteHeader(http.StatusServiceUnavailable)
            return
        }
        w.Write([]byte(`{"id":7}`))
    }))
    t.Cleanup(srv.Close)

    c := NewClient(srv.URL, srv.Client()) // предполагается клиент с повтором при 503
    u, err := c.User(t.Context(), 7)
    if err != nil || u.ID != 7 {
        t.Fatalf("user = %+v, err = %v", u, err)
    }
    if got := calls.Load(); got != 3 {
        t.Errorf("calls = %d, want 3", got)
    }
}
```
Обработчик выполняется в другой горутине, поэтому счётчик атомарный, а ошибки внутри него сообщают через `t.Error`, а не `t.Fatal`. Паузы между попытками делают такой тест медленным: интервал выносят в параметр клиента или используют `synctest` (ниже).

Корректное завершение сервера проверяют тестом с «зависшим» запросом: обработчик сообщает о старте закрытием канала и ждёт сигнала, а тест запускает `Shutdown` и убеждается, что тот не вернулся, пока запрос не завершён:
```go
func TestShutdownDrainsInFlight(t *testing.T) {
    started, release := make(chan struct{}), make(chan struct{})
    srv := &http.Server{Handler: http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        close(started)
        <-release
        w.WriteHeader(http.StatusNoContent)
    })}
    ln, err := net.Listen("tcp", "127.0.0.1:0")
    if err != nil {
        t.Fatal(err)
    }
    go srv.Serve(ln)

    status := make(chan int, 1)
    go func() {
        resp, err := http.Get("http://" + ln.Addr().String())
        if err != nil {
            status <- -1
            return
        }
        resp.Body.Close()
        status <- resp.StatusCode
    }()
    <-started // запрос принят и ожидает внутри обработчика

    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    done := make(chan error, 1)
    go func() { done <- srv.Shutdown(ctx) }()

    select {
    case err := <-done:
        t.Fatalf("Shutdown вернулся при активном запросе: %v", err)
    case <-time.After(100 * time.Millisecond): // окно проверки «ещё не вернулся»
    }
    close(release)
    if err := <-done; err != nil {
        t.Fatalf("Shutdown: %v", err)
    }
    if got := <-status; got != http.StatusNoContent {
        t.Errorf("status = %d, want 204", got)
    }
}
```
Это единственное место, где ожидание по времени оправдано: тест доказывает отсутствие события, и верхняя граница неизбежна.

# Отмена, таймеры и конкурентность
## Проверка отмены
Fake сообщает закрытием канала «я начал» и ждёт `ctx.Done()`. Тест дожидается сигнала, вызывает `cancel()` и проверяет возврат через `errors.Is(err, context.Canceled)`. Канал определяет порядок, таймаут в тесте служит верхней границей при регрессии. `time.Sleep` не доказывает, что контекст был передан в нужную зависимость.

## testing/synctest
Пакет `testing/synctest` (экспериментальный в Go 1.24, стабилен с Go 1.25) выполняет тест в «пузыре» (bubble): горутины внутри него видят виртуальное время. Когда все они заблокированы без возможности пробуждения извне, часы мгновенно прыгают к ближайшему таймеру, и ожидание в минуту не занимает реального времени.
```go
func slowCall(ctx context.Context) error {
    select {
    case <-ctx.Done():
        return ctx.Err()
    case <-time.After(time.Minute):
        return nil
    }
}

func TestSlowCallTimeout(t *testing.T) {
    synctest.Test(t, func(t *testing.T) {
        ctx, cancel := context.WithTimeout(t.Context(), 5*time.Second)
        defer cancel()

        errc := make(chan error, 1)
        go func() { errc <- slowCall(ctx) }()

        synctest.Wait() // все горутины пузыря заблокированы, виртуальное время не ушло
        select {
        case err := <-errc:
            t.Fatalf("завершилась до таймаута: %v", err)
        default:
        }
        time.Sleep(5 * time.Second) // в пузыре время продвигается мгновенно
        synctest.Wait()
        if err := <-errc; !errors.Is(err, context.DeadlineExceeded) {
            t.Fatalf("err = %v, want DeadlineExceeded", err)
        }
    })
}
```
Правила пузыря:
1. надёжно блокируют горутину («durably blocked») отправка и приём по каналу, созданному в пузыре, `select` по таким каналам, `sync.Cond.Wait`, `sync.WaitGroup.Wait` и `time.Sleep`;
2. ожидание `sync.Mutex`, сетевой ввод-вывод и системные вызовы не считаются блокировкой такого рода, поэтому настоящий сокет не даёт пузырю «успокоиться»: используют `net.Pipe` или, с Go 1.27, `httptest.NewTestServer`;
3. внутри пузыря нельзя вызывать `t.Run`, `t.Parallel` и `t.Deadline`;
4. `synctest.Test` ждёт завершения всех горутин пузыря, а если все они заблокированы навсегда, это считается взаимной блокировкой, и тест завершается аварийно: так находят утечки горутин;
5. с Go 1.27 есть `synctest.Sleep(d)`, который объединяет `time.Sleep` и `synctest.Wait`.

## Утечки горутин
Пакет `go.uber.org/goleak` проверяет, что после теста не осталось лишних горутин: `defer goleak.VerifyNone(t)` в отдельном тесте или `goleak.VerifyTestMain(m)` для всего пакета. Причины утечек и способы их поиска описаны в [Go-(Concurrency)](https://github.com/darmoise/backend-wiki/wiki/Go-(Concurrency)). Гонки данных ищет флаг `-race` (см. таблицу команд ниже).

# Интеграционные тесты
Миграции, уникальный индекс, блокировки и отмену SQL проверяют с настоящим PostgreSQL. Mock драйвера проверяет последовательность вызовов, но не семантику запроса: ограничения, уровни изоляции, `FOR UPDATE SKIP LOCKED`. Библиотеки `sqlmock` и `pgxmock` применимы для редких путей (ошибка драйвера на середине транзакции), и их тест ломается при любом изменении текста запроса. Testcontainers-Go запускает контейнер в Docker на время теста (модуль `postgres` подключается из `github.com/testcontainers/testcontainers-go/modules/postgres`):
```go
func startPostgres(t *testing.T) *pgxpool.Pool {
    t.Helper()
    if testing.Short() {
        t.Skip("интеграционный тест: нужен Docker")
    }
    ctx := context.Background()
    ctr, err := postgres.Run(ctx, "postgres:16-alpine",
        postgres.WithDatabase("app"),
        postgres.WithUsername("app"),
        postgres.WithPassword("secret"),
        postgres.BasicWaitStrategies(), // ожидание готовности принимать SQL
    )
    testcontainers.CleanupContainer(t, ctr) // регистрируется до проверки ошибки
    if err != nil {
        t.Fatal(err)
    }
    dsn, err := ctr.ConnectionString(ctx, "sslmode=disable")
    if err != nil {
        t.Fatal(err)
    }
    pool, err := pgxpool.New(ctx, dsn)
    if err != nil {
        t.Fatal(err)
    }
    t.Cleanup(pool.Close) // выполнится раньше остановки контейнера (LIFO)
    return pool
}
```
Практические правила:
1. контейнер на каждый тест стартует секунды, поэтому его поднимают один раз на пакет (в `TestMain`) и изолируют данные: транзакция с откатом в конце теста, очистка таблиц или снимок и восстановление средствами модуля (`ctr.Snapshot`, `ctr.Restore`);
2. миграции накатывают перед первым тестом тем же кодом, что и в проде (встроенные файлы описаны в [Go-Modules-and-Tooling](https://github.com/darmoise/backend-wiki/wiki/Go-Modules-and-Tooling));
3. быстрый набор отделяют от медленного: `testing.Short()` и `go test -short`, либо тег сборки `//go:build integration` и `go test -tags=integration`;
4. в CI нужен доступ к Docker, иначе тест завершается ошибкой старта, а не пропуском: пропуск стоит делать явным условием;
5. данные теста не должны зависеть от порядка запуска (`-shuffle=on` выявляет такие зависимости).

# Golden-файлы
Golden-файл хранит эталонный вывод (отрендеренный отчёт, JSON ответа, SQL), а тест сравнивает с ним результат. Флаг `-update` перезаписывает эталон:
```go
var update = flag.Bool("update", false, "перезаписать golden-файлы")

func TestRenderReport(t *testing.T) {
    got := renderReport(sampleData) // предполагается: возвращает []byte
    golden := filepath.Join("testdata", "report.golden")
    if *update {
        if err := os.WriteFile(golden, got, 0o644); err != nil {
            t.Fatal(err)
        }
    }
    want, err := os.ReadFile(golden)
    if err != nil {
        t.Fatal(err)
    }
    if !bytes.Equal(got, want) {
        t.Errorf("вывод отличается от %s\ngot:\n%s", golden, got)
    }
}
```
Обновление запускают командой `go test -run TestRenderReport -update`. Каталог `testdata` игнорируется инструментами сборки и служит для данных тестов. Ловушка состоит в том, что `-update` легко применить вслепую: изменения эталона просматривают в diff так же внимательно, как код. Вывод должен быть детерминированным: порядок ключей карты, время и случайные значения нормализуют заранее.

# Фаззинг и проверка свойств
Фаззинг подбирает входы, нарушающие заявленное свойство. Для функции вида «закодировать и раскодировать» свойством служит круговое преобразование:
```go
func FuzzHexRoundTrip(f *testing.F) {
    f.Add([]byte(""))
    f.Add([]byte{0, 0, 0})
    f.Add([]byte{0x80, 0xff})
    f.Fuzz(func(t *testing.T, data []byte) {
        enc := hex.EncodeToString(data)
        dec, err := hex.DecodeString(enc)
        if err != nil {
            t.Fatalf("decode %q: %v", enc, err)
        }
        if !bytes.Equal(dec, data) {
            t.Fatalf("got %x, want %x", dec, data)
        }
    })
}
```
Правила по документации Go:
1. имя функции начинается с `Fuzz`, цель задаётся ровно одним вызовом `f.Fuzz`, её параметры после `*testing.T` ограничены базовыми типами (`string`, `[]byte`, числа, `bool`);
2. обычный `go test` прогоняет только начальные входы (`f.Add`) и сохранённый корпус из `testdata/fuzz/FuzzИмя`, а подбор запускает `go test -fuzz=FuzzHexRoundTrip -fuzztime=30s`: шаблон должен совпадать с одной fuzz-функцией пакета;
3. найденный сбойный вход сохраняется в `testdata/fuzz/...` и превращается в регрессионный тест: файл коммитят;
4. цель должна быть быстрой и детерминированной, на одно исполнение действует ограничение (по документации сейчас одна секунда).

Начальный набор включает пустой ввод, повторяющиеся байты и значения выше 127. Для парсера полезны свойства «не паникует на произвольном входе» и «разбор результата сериализации даёт исходный объект». Фаззинг требует платформы с инструментированием покрытия.

# Бенчмарки, примеры и покрытие
Бенчмарки в стиле `for b.Loop()` (с Go 1.24), `-benchmem` и сравнение через `benchstat` описаны в [Go-Performance](https://github.com/darmoise/backend-wiki/wiki/Go-Performance). В тестовом наборе они служат наблюдением за регрессиями, а не условием прохождения сборки: на общих CI-узлах шум превышает типичные изменения, поэтому сравнение запускают отдельной задачей на выделенном оборудовании.

Функция `ExampleXxx` с комментарием `// Output:` одновременно служит документацией и тестом: `go test` сравнивает вывод с комментарием.
```go
func ExampleParseAmount() {
    a, _ := ParseAmount("12.50") // предполагается объявленная функция
    fmt.Println(a)
    // Output: 12.50
}
```
Покрытие собирают командами `go test -coverprofile=cover.out ./...` и `go tool cover -func=cover.out` (или `-html=cover.out`). Оно показывает, какие операторы исполнялись, но не проверяет утверждений: тест без проверок даёт высокое покрытие. Ключ `-coverpkg=./...` учитывает код соседних пакетов. Начиная с Go 1.20 покрытие собирают и для работающих программ: `go build -cover` строит инструментированный бинарник, а профили он пишет в каталог из переменной `GOCOVERDIR`; так оценивают интеграционные и сквозные сценарии.

# Команды
| Команда | Как читать результат |
|---|---|
| `go test ./...` | Находит `*_test.go`, компилирует пакеты, выполняет тесты. Успешные результаты кэшируются, `-count=1` исключает повторное использование |
| `go test -run 'TestX/case' -v` | Запускает тесты по регулярному выражению; `/` отделяет подтесты |
| `go test -short`, `-failfast`, `-shuffle=on` | Пропуск медленных тестов, остановка на первой ошибке, случайный порядок (зерно печатается для воспроизведения) |
| `go test -race -count=10 ./...` | Ищет конфликты доступа к памяти в исполненных путях |
| `go test -timeout 30s ./...` | Верхняя граница на пакет; по умолчанию 10 минут |
| `go test -coverprofile=cover.out ./...` | Профиль покрытия, затем `go tool cover -func=cover.out` |
| `go test -run='^$' -bench=. -benchmem -count=10` | Бенчмарки без обычных тестов, несколько повторов для `benchstat` |
| `go test -fuzz=FuzzName -fuzztime=30s` | Подбор входов для одной fuzz-функции |
| `go vet ./...`, `golangci-lint run` | Статические проверки; подробности в [Go-Modules-and-Tooling](https://github.com/darmoise/backend-wiki/wiki/Go-Modules-and-Tooling) |

Детектор гонок `-race` требует включённого cgo, а на системах, кроме Darwin, ещё и установленного компилятора C. По официальной статье для типичной программы расход памяти вырастает в 5-10 раз, время выполнения в 2-20 раз, поэтому его включают в CI, но не в продакшене. Он находит только гонки, реально произошедшие на выполненных путях: повтор с `-count=10` повышает шанс. Разбор отчёта и примеры гонок приведены в [Go-(Concurrency)](https://github.com/darmoise/backend-wiki/wiki/Go-(Concurrency)).

# Типичные ошибки
1. `time.Sleep` вместо сигнала: тест то падает, то проходит; вместо паузы ждут канал, `WaitGroup` или используют `synctest`;
2. `t.Fatal` или `require` внутри чужой горутины: `FailNow` рассчитан на горутину теста, из других используют `t.Error`;
3. общее состояние в параллельных тестах: глобальные переменные, одна строка в БД, переменные окружения;
4. захват переменной цикла в модуле до `go 1.22`: параллельные подтесты запускают один сценарий;
5. тест зависит от порядка итерации карты, текущего времени или случайных чисел: ожидание нормализуют или подставляют источник времени;
6. не закрыто `resp.Body` или `Rows` в тестовом клиенте: тест проходит, но утекают соединения;
7. моки повторяют реализацию: тест падает при любом рефакторинге и не ловит реальных ошибок;
8. кэш результатов `go test` скрывает изменение внешнего состояния (файл, БД, сеть): для таких тестов применяют `-count=1`;
9. покрытие как цель: высокий процент без проверок результата создаёт ложную уверенность.

## Источники
- [Пакет testing](https://pkg.go.dev/testing)
- [Пакет net/http/httptest](https://pkg.go.dev/net/http/httptest)
- [Пакет testing/synctest](https://pkg.go.dev/testing/synctest)
- [Race detector](https://go.dev/doc/articles/race_detector)
- [Go Fuzzing](https://go.dev/doc/security/fuzz/)
- [Go 1.24 Release Notes](https://go.dev/doc/go1.24)
- [Go 1.25 Release Notes](https://go.dev/doc/go1.25)
- [Go 1.26 Release Notes](https://go.dev/doc/go1.26)
- [Go 1.27 Release Notes](https://go.dev/doc/go1.27)
- [Testcontainers for Go: модуль Postgres](https://golang.testcontainers.org/modules/postgres/)
- [go-cmp](https://pkg.go.dev/github.com/google/go-cmp/cmp)
- [goleak](https://pkg.go.dev/go.uber.org/goleak)
