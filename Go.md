# Go для backend-разработчика на Java и Kotlin: карта материалов и сравнение платформ
Go представляет собой статически типизированный компилируемый язык с небольшим синтаксисом, встроенной конкурентностью (горутины, goroutine: функция, которую планировщик рантайма выполняет независимо от вызывающего кода, и каналы) и богатой стандартной библиотекой. Он компилируется в один статический бинарник и стал основным языком облачной инфраструктуры (Docker, Kubernetes, Prometheus) и сетевых backend-сервисов. Набор из двенадцати файлов рассчитан на разработчика с опытом Java, Kotlin и Spring, который готовится к собеседованию на Go middle и middle+: каждая тема даётся по пути «понятие, устройство, ловушка, выбор» с параллелями с Java. На момент написания актуальна Go 1.27 (go1.27.0 вышла 19 августа 2026 года), по политике проекта поддерживаются две последние основные версии, то есть 1.27 и 1.26. Примеры во всех файлах рассчитаны на модуль с директивой `go 1.25`, версионно-зависимое поведение помечено.

# Состав материалов
| Файл | О чём | Когда читать |
| --- | --- | --- |
| Go (этот файл) | Карта материалов, сравнение платформ, шкала версий, экосистема | Первым, для ориентации |
| [Go-Core](https://github.com/darmoise/backend-wiki/wiki/Go-Core) | Значения, строки, слайсы, карты, поток управления, `defer`, `panic`, сравнение синтаксиса с Java | Первым после этого файла, основа для всего остального |
| [Go-Types-and-Interfaces](https://github.com/darmoise/backend-wiki/wiki/Go-Types-and-Interfaces) | Структуры, методы, embedding, интерфейсы, ошибки, дженерики, итераторы | После Go-Core |
| [Go-(Concurrency)](https://github.com/darmoise/backend-wiki/wiki/Go-(Concurrency)) | Горутины, каналы, `select`, `context`, `sync`, модель памяти, паттерны, утечки | Ядро собеседования, читать вдумчиво |
| [Go-Runtime](https://github.com/darmoise/backend-wiki/wiki/Go-Runtime) | Планировщик, стеки, аллокатор, сборщик мусора, контейнеры | Для вопросов «как это устроено» |
| [Go-Performance](https://github.com/darmoise/backend-wiki/wiki/Go-Performance) | Бенчмарки, `pprof`, трассировка, оптимизации | Перед вопросами о производительности и инцидентах |
| [Go-Modules-and-Tooling](https://github.com/darmoise/backend-wiki/wiki/Go-Modules-and-Tooling) | Модули, сборка, линтеры, контейнеры | Для вопросов о сборке и деплое |
| [Go-(Testing)](https://github.com/darmoise/backend-wiki/wiki/Go-(Testing)) | Табличные тесты, моки, HTTP и интеграционные тесты, `synctest`, фаззинг | Для вопросов о качестве кода |
| [Go-Backend](https://github.com/darmoise/backend-wiki/wiki/Go-Backend) | HTTP, JSON, middleware (промежуточные обработчики запроса), клиент, gRPC, slog, метрики, архитектура | Для практических вопросов о сервисах |
| [Go-Data-and-Messaging](https://github.com/darmoise/backend-wiki/wiki/Go-Data-and-Messaging) | `database/sql`, pgx, транзакции, миграции, outbox (таблица исходящих событий), Redis, Kafka | Для вопросов о данных и брокерах |
| [Go-Live-Coding](https://github.com/darmoise/backend-wiki/wiki/Go-Live-Coding) | Восемь задач с разбором и восемь фрагментов «что выведет код» | После теории, для тренировки |
| [Go-Interview-QA](https://github.com/darmoise/backend-wiki/wiki/Go-Interview-QA) | 50 вопросов с краткими ответами и ссылками на теорию | В конце, для проверки готовности |

## Порядок чтения
Полный маршрут:
1. [Go-Core](https://github.com/darmoise/backend-wiki/wiki/Go-Core) и [Go-Types-and-Interfaces](https://github.com/darmoise/backend-wiki/wiki/Go-Types-and-Interfaces): язык и типы;
2. [Go-(Concurrency)](https://github.com/darmoise/backend-wiki/wiki/Go-(Concurrency)) и [Go-Runtime](https://github.com/darmoise/backend-wiki/wiki/Go-Runtime): конкурентность и её реализация;
3. [Go-Performance](https://github.com/darmoise/backend-wiki/wiki/Go-Performance) и [Go-(Testing)](https://github.com/darmoise/backend-wiki/wiki/Go-(Testing)): измерение и проверка;
4. [Go-Backend](https://github.com/darmoise/backend-wiki/wiki/Go-Backend), [Go-Data-and-Messaging](https://github.com/darmoise/backend-wiki/wiki/Go-Data-and-Messaging) и [Go-Modules-and-Tooling](https://github.com/darmoise/backend-wiki/wiki/Go-Modules-and-Tooling): прикладной слой и сборка;
5. [Go-Live-Coding](https://github.com/darmoise/backend-wiki/wiki/Go-Live-Coding) и [Go-Interview-QA](https://github.com/darmoise/backend-wiki/wiki/Go-Interview-QA): тренировка.

Для повторения перед собеседованием достаточно начать с вопросов и фрагментов «что выведет код», а к теории возвращаться по ссылкам из ответов.

# Сравнение платформы Go и Java
Синтаксис и семантика языка (структуры и классы, `nil` и `null`, `defer` и `try/finally`) сравниваются в разделе [Сравнение синтаксиса и семантики с Java](https://github.com/darmoise/backend-wiki/wiki/Go-Core#сравнение-синтаксиса-и-семантики-с-java), а здесь приведены различия на уровне платформы.

| Аспект | Java и Kotlin | Go |
| --- | --- | --- |
| Конкурентность | Потоки ОС (стек около 1 МиБ), виртуальные потоки Java 21, корутины Kotlin с точками `suspend`, структурная конкурентность в Kotlin и `StructuredTaskScope` (preview) | Горутины на планировщике рантайма (модель M:N), стек от 2 КиБ, асинхронное вытеснение; структурность собирают из `context` и `errgroup` |
| Сборщик мусора | Выбор из G1, ZGC и других, десятки параметров, поколения и уплотнение | Один сборщик без поколений и уплотнения, основные параметры `GOGC` (прирост кучи до следующего цикла в процентах) и `GOMEMLIMIT` (мягкий предел памяти) |
| Ошибки | Исключения, checked и unchecked | Значение `error` в результатах, `panic` для аварий, цепочки через `%w` |
| Дженерики | Стирание типов, wildcards, вариантность | Stenciling по GC shape (одна копия кода на группу типов с одинаковым представлением), ограничения как множества типов, вариантности нет; методы с собственными параметрами типа с Go 1.27 |
| Композиция | Наследование, абстрактные классы, records и `sealed` (Java 17 и новее) | Встраивание типов (embedding) и неявные интерфейсы, наследования нет, `sealed` и enum с данными нет |
| Деплой | JRE или образ с JVM плюс JAR, прогрев JIT | Статический бинарник, образ `scratch` или distroless, прогрева нет |
| Внедрение зависимостей | Контейнер Spring, аннотации, рефлексия | Конструкторы и ручная сборка в `main`, при необходимости `wire` или `fx` |
| Старт и ресурсы | Старт Spring-приложения занимает секунды, базовое потребление памяти выше; помогают AOT и native image | Старт за миллисекунды, меньший базовый расход; точные цифры зависят от приложения |
| Диагностика | JFR, JMX, thread dump, async-profiler | `pprof`, `go tool trace`, дамп стеков по `SIGQUIT`, встроены в поставку |
| Экосистема | Spring, Hibernate, зрелая реактивность, богатые корпоративные библиотеки | Сильная стандартная библиотека, меньше фреймворков и «магии», слабее ORM |

Практический вывод состоит в том, что Go выигрывает простотой эксплуатации и дешёвой конкурентностью, а Java и Kotlin выигрывают экосистемой и выразительностью для сложной предметной логики. Подробности: горутины и корутины в [Go-(Concurrency)](https://github.com/darmoise/backend-wiki/wiki/Go-(Concurrency)), сравнение сборщиков в [Go-Runtime](https://github.com/darmoise/backend-wiki/wiki/Go-Runtime), модель Java в [Java-(Asynchronous-Programming)](https://github.com/darmoise/backend-wiki/wiki/Java-(Asynchronous-Programming)), [JVM](https://github.com/darmoise/backend-wiki/wiki/JVM) и [Kotlin-Coroutines](https://github.com/darmoise/backend-wiki/wiki/Kotlin-Coroutines).

# Эволюция языка от 1.19 до 1.27
Сведения сверены с официальными заметками к релизам (ссылки в разделе «Источники»).

| Версия | Что изменилось | Почему важно |
| --- | --- | --- |
| 1.19 | Типизированные `atomic.Int64` и `atomic.Pointer[T]`; мягкий предел памяти `GOMEMLIMIT`; начальный размер стека горутины по статистике | Безопасные атомики без `unsafe`, настройка памяти в контейнерах |
| 1.20 | `errors.Join`, несколько `%w` в `Errorf`; `context.WithCancelCause`; `go build -cover` | Богаче цепочки ошибок и причины отмены, покрытие интеграционных запусков |
| 1.21 | `min`, `max`, `clear`; пакеты `slices`, `maps`, `cmp`; `log/slog`; `context.WithoutCancel`, `AfterFunc`, `WithDeadlineCause`; `sync.OnceFunc`; `toolchain`; `panic(nil)` даёт `*runtime.PanicNilError` | Начало современного стиля стандартной библиотеки, структурные логи в стандарте |
| 1.22 | Новая переменная цикла на каждую итерацию; `range` по целому; `ServeMux` с методом и `{id}`; `math/rand/v2`; `cmp.Or`, `slices.Concat` | Снят классический баг горутин в цикле, роутер без сторонних библиотек |
| 1.23 | Range-over-func и пакет `iter`; `slices.Collect`, `Sorted`, `maps.Keys` как итераторы; `unique`; новая семантика таймеров; директива `godebug` | Итераторы в языке, меньше утечек из `time.After` |
| 1.24 | Дженерик-алиасы; Swiss-таблицы в `map`; `testing.B.Loop`; `T.Context`; `os.Root`; `weak`, `runtime.AddCleanup`; `omitzero`; директива `tool`; `strings.SplitSeq` | Быстрее карты, корректнее бенчмарки, управление инструментами в `go.mod` |
| 1.25 | `GOMAXPROCS` учитывает лимит CPU контейнера; `sync.WaitGroup.Go`; стабильный `testing/synctest`; `FlightRecorder`; Green Tea и `encoding/json/v2` как эксперименты; `http.CrossOriginProtection` | Меньше троттлинга в Kubernetes, детерминированные тесты времени |
| 1.26 | `new(expr)`; Green Tea по умолчанию; cgo быстрее примерно на 30%; `errors.AsType`; `slog.NewMultiHandler`; профиль `goroutineleak` (эксперимент); `T.ArtifactDir`; переписанный `go fix`; редирект `ServeMux` по слэшу с кодом 307 | Новый сборщик по умолчанию, типобезопасный разбор ошибок |
| 1.27 | Методы с собственными параметрами типа; `goroutineleak` без флага; `encoding/json` на основе v2; тело HTTP/1 дочитывается при `Close`; `asynctimerchan` удалён; `synctest.Sleep`; `httptest.NewTestServer`; метки горутин в трассировках | Поиск утечек в проде, поведение клиента при закрытии тела |

Практическое правило: версия языка берётся из директивы `go` в `go.mod`, а не из компилятора, поэтому часть изменений (например, переменная цикла) включается только после её повышения (подробности в [Go-Modules-and-Tooling](https://github.com/darmoise/backend-wiki/wiki/Go-Modules-and-Tooling)).

# Карта экосистемы backend
| Задача | Стандартное решение | Популярная библиотека | Компромисс |
| --- | --- | --- | --- |
| HTTP-роутинг | `net/http` с `ServeMux` (Go 1.22) | chi, gin, echo | Сторонний роутер удобнее группами и middleware, но добавляет зависимость |
| RPC | Нет (`net/rpc` заморожен и для новых сервисов не применяется) | gRPC (`google.golang.org/grpc`) | Строгий контракт и стриминг, но требуется генерация кода |
| Доступ к БД | `database/sql` | pgx и pgxpool, sqlc, sqlx, GORM | Чем выше уровень, тем меньше контроля над SQL и аллокациями |
| Миграции | Нет | goose, golang-migrate, Atlas | Нужна дисциплина совместимых изменений схемы |
| Кэш | Нет | go-redis | Ловушки: `redis.Nil`, лавина промахов |
| Брокеры | Нет | kafka-go, sarama, franz-go | Различия в управлении коммитом и перераспределением партиций (rebalance) |
| Логирование | `log/slog` | zap, zerolog | slog достаточно для большинства сервисов, остальные нужны для предельной скорости |
| Метрики и трассировка | `expvar`, `runtime/metrics` | Prometheus client, OpenTelemetry | Богатые метки повышают кардинальность метрик |
| Внедрение зависимостей | Конструкторы | wire, fx | Ручная сборка читаема, контейнеры скрывают граф |
| Тестирование | `testing`, `httptest` | testify, gomock, mockery, Testcontainers | Моки нужны реже, чем в Java, из-за малых интерфейсов |
| Устойчивость | `context`, `errgroup`, `time` | gobreaker, `x/time/rate` | Часть паттернов собирается вручную |
| Качество кода | `gofmt`, `go vet` | golangci-lint, staticcheck | Набор правил нужно согласовать в команде |

Backend-слой разобран в [Go-Backend](https://github.com/darmoise/backend-wiki/wiki/Go-Backend) и [Go-Data-and-Messaging](https://github.com/darmoise/backend-wiki/wiki/Go-Data-and-Messaging), теория по соседним технологиям находится в [gRPC](https://github.com/darmoise/backend-wiki/wiki/gRPC), [PostgreSQL](https://github.com/darmoise/backend-wiki/wiki/PostgreSQL), [Redis](https://github.com/darmoise/backend-wiki/wiki/Redis), [Kafka](https://github.com/darmoise/backend-wiki/wiki/Kafka) и [Spring-Boot](https://github.com/darmoise/backend-wiki/wiki/Spring-Boot).

## Источники
- [Go Release Policy и история релизов](https://go.dev/doc/devel/release)
- [Go 1.19 Release Notes](https://go.dev/doc/go1.19)
- [Go 1.20 Release Notes](https://go.dev/doc/go1.20)
- [Go 1.21 Release Notes](https://go.dev/doc/go1.21)
- [Go 1.22 Release Notes](https://go.dev/doc/go1.22)
- [Go 1.23 Release Notes](https://go.dev/doc/go1.23)
- [Go 1.24 Release Notes](https://go.dev/doc/go1.24)
- [Go 1.25 Release Notes](https://go.dev/doc/go1.25)
- [Go 1.26 Release Notes](https://go.dev/doc/go1.26)
- [Go 1.27 Release Notes](https://go.dev/doc/go1.27)
- [Effective Go](https://go.dev/doc/effective_go)
