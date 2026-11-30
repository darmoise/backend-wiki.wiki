# Рабочая схема диагностики production-инцидента

Production-инцидент представляет собой ситуацию, в которой сервис, база данных, брокер, кэш или инфраструктурный слой перестали выполнять ожидаемую функцию с нужным качеством. На собеседовании важно показать не набор случайных гипотез, а управляемый порядок диагностики: сначала понять симптом и радиус поражения, затем быстро сузить слой проблемы, после этого смотреть конкретные метрики, логи, трейсы и конфигурации.

Хороший ответ не начинается с фразы `надо посмотреть логи`. Логи нужны, но сначала важно понять, какой именно сигнал говорит о проблеме: latency, error rate, saturation, backlog, GC pause, connection pool, lock wait, consumer lag или деградация downstream-сервиса.

# Базовый порядок действий

Первый проход диагностики обычно выглядит так:

1. Зафиксировать симптом: выросла задержка, появились 5xx, увеличился consumer lag, сервис не проходит readiness probe, пользователи видят некорректные данные;
2. Оценить impact: сколько пользователей, какие endpoints, какие tenants, какие регионы, какие бизнес-операции затронуты;
3. Проверить время начала: когда началось, совпадает ли это с релизом, миграцией, ростом нагрузки, изменением конфигурации, деградацией внешней зависимости;
4. Посмотреть golden signals: latency, traffic, errors, saturation;
5. Разделить проблему по слоям: приложение, JVM, база данных, брокер, Redis, внешний сервис, Kubernetes, сеть;
6. Найти самый узкий bottleneck: пул потоков, пул соединений, CPU, память, GC, блокировки БД, slow query, lag, retry storm;
7. Принять стабилизирующее действие: rollback, feature flag, throttling, временное отключение тяжелого сценария, увеличение лимита, масштабирование, остановка проблемного consumer, перевод трафика;
8. После стабилизации собрать root cause: конкретная причина, почему мониторинг сработал или не сработал, какие guardrails нужно добавить.

Практический смысл состоит в том, что во время инцидента нельзя прыгать между гипотезами. Нужно идти от симптома к слою, затем от слоя к конкретной причине.

# Готовая формулировка для собеседования

На вопрос о production-инцидентах можно отвечать так:

Я бы начал не с конкретной гипотезы, а с определения симптома и радиуса поражения. Сначала смотрю, что именно деградировало: latency, error rate, consumer lag, availability или корректность данных. Затем проверяю, когда это началось и был ли рядом релиз, изменение конфига, миграция, рост нагрузки или проблема у внешнего сервиса. После этого иду по слоям: входящий трафик, приложение, JVM, thread pools, connection pools, база данных, Kafka или Redis, downstream-зависимости и Kubernetes. Если вижу, что забит HikariCP, смотрю active, idle, pending, connection timeout, slow queries, lock waits и pg_stat_activity. Если вижу long GC pauses, смотрю heap usage, allocation rate, GC logs, тип пауз, promotion в old generation, большие аллокации и heap dump. Если это reactive-сервис, отдельно проверяю, не заблокирован ли event loop: thread dump, BlockHound в тестах, boundedElastic, WebClient и отсутствие блокирующих JDBC или файловых вызовов в event loop. Для Kafka смотрю lag, скорость обработки, retries, DLT, rebalance, max.poll.interval.ms и состояние downstream, куда consumer пишет. После локализации сначала стабилизирую систему, например rollback, throttling, отключение тяжелого сценария, масштабирование или временное снижение consumer concurrency, а уже потом разбираю root cause.

Эта формулировка показывает, что диагностика строится не вокруг одного любимого инструмента, а вокруг симптома и ограничивающего ресурса.

# Карта симптомов и первых проверок

| Симптом | Первый слой проверки | Что смотреть дальше |
|---|---|---|
| Вырос p95 или p99 latency | HTTP метрики и tracing | endpoint, downstream, SQL, connection pool, GC, thread pool |
| Пошли 5xx | error rate и логи по traceId | exception type, timeout, circuit breaker, retry, dependency failure |
| Timeout к БД | HikariCP и PostgreSQL | pending connections, slow query, locks, pg_stat_activity, pg_stat_statements |
| Вырос consumer lag | Kafka consumer metrics | processing rate, retries, DLT, rebalance, max.poll.records, downstream |
| Под завис, но не упал | JVM thread dump | BLOCKED, WAITING, deadlock, зависшие HTTP или JDBC вызовы |
| CPU вырос | приложение и JVM | hot methods, serialization, compression, regex, JSON parsing, GC overhead |
| Memory растет | JVM heap и off-heap | heap dump, allocation rate, caches, ThreadLocal, direct buffers |
| Long GC pause | GC logs и heap | old generation, humongous objects, allocation spikes, promotion failure |
| Redis отвечает медленно | Redis metrics | memory, evictions, slowlog, big keys, network, persistence fork |
| Kubernetes перезапускает pod | events и probes | OOMKilled, readiness, liveness, resource limits, startup time |

# Если проблема похожа на забитый пул БД

Забитый пул БД обычно означает, что приложению не хватает свободных соединений для выполнения SQL-запросов. Но сама нехватка соединений часто является следствием другой причины: медленные запросы, блокировки, деградация БД, слишком длинные транзакции, внешний вызов внутри транзакции или резкий рост RPS.

Сначала стоит смотреть метрики HikariCP:

1. `hikaricp.connections.active`;
2. `hikaricp.connections.idle`;
3. `hikaricp.connections.pending`;
4. `hikaricp.connections.timeout`;
5. время выполнения SQL-запросов на уровне приложения;
6. долю запросов, которые ждут соединение.

Если `active` около максимума, `idle` около нуля, а `pending` больше нуля, приложение ждет соединения. Дальше важно понять, почему соединения долго заняты.

В PostgreSQL обычно смотрят:

```sql
SELECT pid,
       state,
       wait_event_type,
       wait_event,
       now() - query_start AS query_age,
       now() - xact_start AS tx_age,
       query
FROM pg_stat_activity
WHERE datname = current_database()
ORDER BY query_age DESC;
```

Для поиска тяжелых запросов:

```sql
SELECT query,
       calls,
       total_exec_time,
       mean_exec_time,
       rows
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;
```

Если запрос подозрительный, его смотрят через:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT ...;
```

При чтении плана в первую очередь проверяют:

1. где `actual rows` сильно отличается от `rows`;
2. где много `shared read` и `shared hit`;
3. есть ли `Seq Scan` на большой таблице;
4. есть ли тяжелая сортировка;
5. есть ли `Nested Loop` с большим числом повторов;
6. есть ли ожидание lock;
7. используется ли нужный индекс.

Типичные причины:

1. медленный SQL удерживает соединения дольше обычного;
2. транзакции слишком длинные;
3. приложение делает внешний HTTP-вызов внутри транзакции;
4. увеличился RPS, а пул и БД не рассчитаны на такую параллельность;
5. запрос потерял индекс из-за изменения селективности или статистики;
6. появилась блокировка из-за миграции или массового update;
7. включился retry storm, который умножил нагрузку на БД.

Стабилизирующие действия:

1. откатить релиз или выключить проблемный feature flag;
2. временно ограничить входящий трафик или конкретный тяжелый endpoint;
3. остановить batch job или consumer, который перегружает БД;
4. убить явно зависшую транзакцию, если это безопасно;
5. временно увеличить пул только если БД реально выдержит дополнительную конкуренцию;
6. добавить индекс или переписать запрос после проверки плана;
7. вынести внешний вызов за пределы транзакции.

Важно не отвечать, что решение состоит только в увеличении размера пула. Большой пул может усилить деградацию БД, если причина состоит в медленных запросах или lock waits.

# Если проблема похожа на slow query в PostgreSQL

Медленный запрос диагностируется не только через сам SQL. Нужно понять, является ли он причиной инцидента или следствием общей деградации БД.

Порядок анализа:

1. Найти запросы с максимальным вкладом в общее время через `pg_stat_statements`;
2. Проверить `pg_stat_activity`, чтобы увидеть активные запросы, ожидания и возраст транзакций;
3. Проверить блокировки через `pg_locks` и `wait_event`;
4. Запустить `EXPLAIN (ANALYZE, BUFFERS)` на репрезентативных параметрах;
5. Сравнить `rows` и `actual rows`;
6. Проверить статистику и актуальность `ANALYZE`;
7. Проверить bloat, autovacuum и размер индексов, если деградация накопительная;
8. Проверить, не изменился ли профиль данных, например один tenant стал слишком большим.

Типичные исправления:

1. составной индекс под `WHERE`, `ORDER BY` и `LIMIT`;
2. partial index для частого условия;
3. functional index для выражения;
4. переписывание запроса, если фильтрация происходит слишком поздно;
5. разбиение тяжелого batch на маленькие порции;
6. `VACUUM` или настройка autovacuum, если проблема связана с bloat;
7. секционирование, если таблица большая и запросы естественно режутся по времени или tenant.

# Если проблема похожа на GC pause или частые minor GC

Частые сборки в young generation сами по себе не всегда являются проблемой. Проблемой они становятся, если растет pause time, падает throughput, приложение тратит заметную долю CPU на GC или объекты быстро продвигаются в old generation.

Сначала смотрят:

1. heap usage до и после GC;
2. pause time по minor, mixed, major или full GC;
3. allocation rate;
4. promotion rate в old generation;
5. частоту humongous allocations, если используется G1;
6. размер JSON, payload, batch и response body;
7. изменения в релизе, которые могли увеличить аллокации.

Инструменты:

1. GC logs;
2. JFR (Java Flight Recorder);
3. heap dump, если память не освобождается;
4. allocation profiler;
5. метрики Micrometer по JVM memory и GC pauses.

Если приходят большие JSON-объекты, возможные причины такие:

1. весь payload читается в память вместо streaming parsing;
2. слишком большой batch в Kafka или HTTP;
3. не ограничен размер запроса;
4. ответ из БД или внешнего сервиса материализуется целиком;
5. используется промежуточное преобразование `String -> byte[] -> object -> String`;
6. кэш хранит слишком большие объекты;
7. в лог пишется большой payload.

Что можно сделать:

1. ограничить размер входящего payload;
2. уменьшить batch size;
3. перейти на потоковую обработку JSON, если это реально нужно;
4. не логировать большие тела запросов и ответов;
5. убрать лишние копирования данных;
6. проверить настройки heap и G1, если приложение действительно упирается в память;
7. использовать backpressure или throttling на входе;
8. проверить, не удерживаются ли объекты через cache, static map, ThreadLocal или очередь.

Важно понимать следующее: если есть только частые minor GC, но паузы маленькие и old generation не растет, это может быть нормальной ценой высокой аллокации. Если растут long pauses, old generation или full GC, нужно искать удержание объектов, humongous allocations или неверный размер heap.

# Если сервис reactive и есть подозрение на blocking

В reactive-сервисе проблема часто состоит не в самой реактивности, а в том, что блокирующий вызов попал в event loop. Тогда небольшое число event loop потоков начинает ждать JDBC, файловую систему, синхронный HTTP-клиент, sleep, lock или тяжелый CPU-bound код.

Проверки:

1. thread dump: потоки `reactor-http-nio` не должны долго стоять в блокирующих вызовах;
2. метрики latency по endpoint и downstream;
3. наличие `block()`, `toFuture().get()`, `Thread.sleep()`, синхронного клиента или JDBC в reactive chain;
4. использование `boundedElastic` для допустимой изоляции блокирующего кода;
5. наличие BlockHound в тестах;
6. размер очередей и saturation scheduler-ов.

Типичный плохой фрагмент:

```java
public Mono<OrderDto> findOrder(String id) {
    return Mono.just(orderRepository.findById(id))
        .map(this::toDto);
}
```

Проблема состоит в том, что `orderRepository.findById(id)` вызывается сразу и блокирует текущий поток.

Более безопасный вариант для временной интеграции с blocking-кодом:

```java
public Mono<OrderDto> findOrder(String id) {
    return Mono.fromCallable(() -> orderRepository.findById(id))
        .subscribeOn(Schedulers.boundedElastic())
        .map(this::toDto);
}
```

Это не делает JDBC реактивным, но изолирует blocking-вызов от event loop. Долгосрочно лучше использовать нормальный blocking stack или полноценный reactive driver, если он действительно нужен.

# Если резко вырос RPS

Рост RPS проверяется не только по входящему `http.server.requests`. Нужно понять, вырос ли полезный трафик, ретраи, health checks, бот-трафик, batch, replay из Kafka или ошибочный клиент.

Что смотреть:

1. входящий RPS по endpoint;
2. распределение по tenant, user agent, API key или source service;
3. рост 4xx и 5xx;
4. rate limit и rejected requests;
5. downstream RPS от сервиса к БД, Kafka, Redis и внешним API;
6. retry count;
7. queue length и in flight requests.

Стабилизация:

1. включить rate limit для проблемного клиента или endpoint;
2. временно отключить тяжелый сценарий feature flag-ом;
3. уменьшить retry или добавить jitter;
4. масштабировать stateless слой, если downstream выдерживает;
5. остановить replay или batch, если он конкурирует с online-трафиком;
6. включить circuit breaker для деградирующего downstream.

# Если проблема в Kafka consumer lag

Consumer lag означает, что consumer group читает медленнее, чем producer записывает. Причина может быть в Kafka, но чаще она находится в обработчике или в downstream-системе.

Первый набор проверок:

1. lag по topic, partition и consumer group;
2. скорость чтения и скорость обработки;
3. количество partitions и количество consumer instances;
4. `max.poll.records`, `max.poll.interval.ms`, `session.timeout.ms`, `heartbeat.interval.ms`;
5. частота rebalance;
6. retry rate и DLT rate;
7. latency записи в БД или вызова downstream из обработчика;
8. ошибки десериализации;
9. размер сообщений и batch.

Типичные причины:

1. обработчик стал медленнее из-за БД или внешнего сервиса;
2. сообщений стало больше;
3. один partition стал горячим из-за неравномерного key;
4. consumer часто ребалансируется;
5. обработчик падает и крутится в retry;
6. `max.poll.records` слишком большой для текущего времени обработки;
7. порядок по ключу не позволяет распараллелить конкретный поток.

Стабилизирующие действия:

1. временно уменьшить batch или concurrency, если downstream перегружен;
2. увеличить число instances только если partitions достаточно и downstream выдержит;
3. отключить проблемный тип сообщений через фильтр или DLT, если это допустимо;
4. исправить retry storm через backoff и DLT;
5. вынести тяжелую обработку в отдельный pipeline;
6. проверить key distribution и hot partition.

# Если проблема в Redis

Redis часто используют как кэш, но во время инцидента важно понять, является ли Redis причиной или только усилителем проблемы.

Что смотреть:

1. latency команд;
2. `used_memory`, `maxmemory`, `evicted_keys`;
3. `keyspace_hits` и `keyspace_misses`;
4. Redis slowlog;
5. big keys;
6. количество подключений;
7. network latency;
8. persistence events, особенно fork для RDB или AOF rewrite;
9. eviction policy;
10. TTL на кэш-ключах.

Типичные причины:

1. big key, например огромный Set, Hash или List;
2. команда с высокой ценой, например полный `SMEMBERS` на большом множестве;
3. cache stampede после массового истечения TTL;
4. evictions удаляют нужные ключи;
5. Redis используется одновременно как кэш, lock manager и очередь без изоляции;
6. приложение делает слишком много round-trip вместо pipeline или Lua там, где нужна атомарность.

# JVM OOMKilled в Kubernetes при свободном Heap

**_Сценарий:_** Java 21, `-Xmx1g`, memory limit контейнера 2GiB. Heap after GC: около 400 MB. Thread count стабилен, Full GC нет. Но память контейнера растёт до лимита, после чего Kubernetes показывает `OOMKilled`, exit code 137.

**_Порядок диагностики:_**
1. Уточнить, что растёт: конкретный контейнер, весь Pod или RSS Java PID. Не предполагаем, что все три значения одинаковые;
2. Проверить `kubectl describe pod`, status `lastState.terminated`, memory limit, события и `kubectl logs --previous`. Exit code 137 означает SIGKILL, а `OOMKilled` в status помогает связать его с memory pressure;
3. Для cgroup v2 посмотреть `memory.current`, `memory.max`, `memory.events`, `memory.stat` (`anon`, `file`, `shmem`, `slab`, `sock`). Если растёт `file`, проверять page cache/tmpfs, а не сразу искать Java memory leak;
4. Найти Java PID и проверить RSS/PSS (`/proc/<pid>/smaps_rollup`), наличие других процессов в контейнере. Если RSS Java PID стабилен, причина роста cgroup может быть вне Java;
5. Если RSS Java PID растёт, а Heap стабилен: сравнить NMT, direct buffer pool, Netty allocator, threads, Metaspace, JIT Code Cache и native libraries;
6. Если NMT `summary.diff` стабилен, не закрывать расследование. NMT не видит все сторонние native allocations. Подозревать JNI, сторонний allocator, fragmentation; использовать OS tools и native profiling с учётом overhead;
7. Зафиксировать гипотезу, подтверждающую метрику и безопасное стабилизирующее действие. После устранения: добавить мониторинг и regression test.

**_Как отвечать интервьюеру:_** «Heap здесь не объясняет всё потребление памяти. Сначала разделю container accounting и память конкретного Java-процесса, затем JVM heap, HotSpot-tracked native memory и сторонние allocations. Ровный NMT не доказывает отсутствия native leak. Сравню `memory.stat`, RSS/PSS, buffer pool и allocator metrics, затем буду локализовать источник».

**_Типичная ошибка:_** сказать «Heap свободен, NMT стабилен, значит JVM ни при чём». Это преждевременный вывод.

# Если pod жив, но сервис недоступен

Ситуация, когда pod жив, но сервис фактически не отвечает, часто связана с тем, что process еще работает, но полезная работа невозможна.

Проверки:

1. readiness probe и liveness probe;
2. thread dump;
3. CPU throttling;
4. memory limit и OOMKilled events;
5. connection pool;
6. DNS и network policy;
7. доступность downstream;
8. зависшие startup hooks или migrations;
9. deadlock в приложении.

Команды уровня Kubernetes:

```bash
kubectl describe pod <pod>
kubectl logs <pod> --previous
kubectl top pod <pod>
kubectl get events --sort-by=.lastTimestamp
```

# Что важно проговорить на интервью

Сильный ответ обычно содержит следующие мысли:

1. Сначала определяется симптом и impact, а не выбирается случайная гипотеза;
2. Метрики показывают слой проблемы, логи и tracing помогают привязать проблему к конкретному запросу;
3. Connection pool почти всегда является индикатором, а не корневой причиной сам по себе;
4. GC нужно анализировать через pause time, allocation rate и удержание объектов;
5. В reactive-сервисе отдельно проверяется блокировка event loop;
6. Kafka lag чаще вызван обработчиком или downstream, а не самим брокером;
7. Увеличение лимитов без понимания bottleneck может усилить инцидент;
8. Сначала нужна стабилизация, затем root cause и предотвращение повторения.

# Мини-шпаргалка по веткам диагностики

| Если видно | Следующий вопрос | Инструмент |
|---|---|---|
| Hikari pending connections | почему соединения заняты | Hikari metrics, pg_stat_activity, pg_stat_statements |
| Long GC pause | что удерживается или много аллоцируется | GC logs, JFR, heap dump |
| Высокий p99 | какой endpoint и какой downstream | tracing, percentiles, logs by traceId |
| BLOCKED threads | какой lock или monitor | thread dump |
| Kafka lag | медленный handler или rebalance | consumer metrics, logs, DLT |
| Redis evictions | какие ключи вытесняются и почему | INFO memory, keyspace stats, slowlog |
| CPU high | CPU-bound код или GC overhead | profiling, JFR, top endpoints |
| 5xx после релиза | что изменилось | deployment history, feature flags, logs |
