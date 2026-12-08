# Введение
## Spring Data
Абстрактный проект (семейство) для доступа к данным, который позволяет создавать репозитории для JPA, MongoDB, Redis, Cassandra и т.д.

## Spring Data JPA
Это абстракция над JPA (например, Hibernate), которая упрощает работу с базой данных за счёт автоматической генерации SQL-запросов из имен методов, она включает:
1. JDBC представляет собой низкоуровневый API для работы с БД из Java.
2. JPA представляет собой спецификацию ORM.
3. Hibernate представляет собой популярную реализацию JPA.
4. Spring Data JPA представляет собой Spring абстракцию над JPA, которая уменьшает количество шаблонного кода.

### ORM
ORM представляет собой подход, при котором данные из таблиц отображаются на Java объекты.

**_Плюсы ORM:_**
1. Меньше шаблонного кода при обычном CRUD.
2. Работа идет через сущности и связи между ними.
3. Есть dirty checking, persistence context и декларативные транзакции.
4. Удобно моделировать доменную логику вокруг сущностей.

**_Минусы ORM:**_
1. SQL становится менее явным.
2. Легко получить N+1 или тяжёлый граф загрузки.
3. Сложные запросы часто проще и понятнее писать явно.
4. Требуется понимать lifecycle сущностей и поведение persistence context.

ORM хорошо подходит для типового CRUD и доменной модели с сущностями. Для тяжелой отчетности, массовых обновлений и очень сложных выборок часто удобнее JPQL, native SQL, JdbcTemplate или jOOQ.

# JDBC (Java Database Connectivity)
Это универсальный интерфейс для работы Java-приложений с базами данных. Он не ограничивается какой-то одной СУБД, а поддерживает любой тип базы данных, для которой существует JDBC-драйвер (как SQL, так и NoSQL).
Низкоуровневый API (Statement, PreparedStatement, CallableStatement, транзакции JDBC, вызов процедур в pgJDBC): см. JDBC.md.

## JdbcTemplate
`JdbcTemplate` представляет собой Spring обертку над JDBC, которая убирает шаблонный код вокруг:
1. получения соединения
2. создания statement
3. обработки `ResultSet`
4. закрытия ресурсов
5. перевода SQL исключений в Spring иерархию `DataAccessException`

Когда `JdbcTemplate` особенно уместен:
1. SQL должен быть явным и полностью контролируемым.
2. Нужны сложные запросы без overhead ORM.
3. Нужны batch операции.
4. Сущности JPA избыточны для конкретного сценария.

Пример:
```java
@Repository
public class UserJdbcRepository {
    private final JdbcTemplate jdbcTemplate;

    public UserJdbcRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }

    public List<UserDto> findActiveUsers() {
        return jdbcTemplate.query(
            """
            select id, name, email
            from users
            where active = true
            """,
            (rs, rowNum) -> new UserDto(
                rs.getLong("id"),
                rs.getString("name"),
                rs.getString("email")
            )
        );
    }
}
```

## NamedParameterJdbcTemplate
`NamedParameterJdbcTemplate` представляет собой вариант `JdbcTemplate`, в котором вместо позиционных параметров используются именованные.

Это особенно удобно, когда параметров много или запрос собирается динамически.

Пример:
```java
String sql = """
    select id, name
    from users
    where status = :status
      and created_at >= :from
""";

MapSqlParameterSource params = new MapSqlParameterSource()
    .addValue("status", "ACTIVE")
    .addValue("from", from);

return namedParameterJdbcTemplate.query(sql, params, rowMapper);
```

## Spring Data JPA vs JdbcTemplate
Критерий | Spring Data JPA | JdbcTemplate
-- | -- | --
Подход | Работа через сущности и ORM | Работа через явный SQL
Скорость старта | Выше для CRUD | Выше для точечных SQL сценариев
Контроль над SQL | Ниже | Максимальный
Сложные запросы | Иногда неудобно | Обычно проще
Lifecycle сущностей | Есть | Нет
Dirty checking | Есть | Нет

На практике эти подходы часто сочетаются в одном приложении. Для обычного CRUD используется JPA, а для отчетов, batch обработки и сложных выборок используется `JdbcTemplate`.

## HikariCP
Высокопроизводительный JDBC-пул соединений, разработанный с упором на:
* скорость;
* низкую задержку;
* минимальные накладные расходы;
* простоту настройки.

Когда мы используем Spring Boot Starter Data JPA или любой другой `spring-boot-starter-*`, связанный с БД, Spring Boot:
* автоматически конфигурирует `DataSource`;
* если в `classpath` есть `HikariCP` (он там есть по умолчанию), Spring Boot выбирает его как пул соединений;
* конфигурация берётся из `application.yml`.

### Основные параметры HikariCP
Параметр | Значение по умолчанию | Описание
-- | -- | --
maximumPoolSize | 10 | Макс. число соединений
minimumIdle | такое же, как max | Мин. число "спящих" соединений
connectionTimeout | 30 секунд | Таймаут ожидания свободного соединения
idleTimeout | 600 секунд | Сколько соединение может быть неактивным
maxLifetime | 30 минут | Максимальное "время жизни" соединения

### Размер пула соединений
При запуске приложения пул соединений изначально пуст — соединения создаются по мере появления запросов, но не более значения, заданного в `maximumPoolSize`. Параметр `minimumIdle` определяет минимальное количество соединений, которое Hikari будет стараться поддерживать в состоянии простоя. Если соединение простаивает и превышает лимит по времени жизни (`maxLifetime`), оно будет закрыто. Однако при этом Hikari автоматически создаст новое, чтобы сохранить минимум `minimumIdle` свободных соединений.

### Какое количество соединений оптимально
Большое количество соединений в пуле, например 1000 или 10 000, не улучшает производительность, а, наоборот, создаёт избыточную нагрузку. Каждое соединение потребляет ресурсы: память, сокеты, потоки. Если в приложении создаются тысячи потоков, а у CPU всего 4 ядра, то он физически не может выполнять их одновременно — происходит постоянное переключение контекста, которое само по себе требует времени и снижает общую эффективность. Чтобы избежать deadlock, когда потоки одновременно требуют несколько соединений, применяют формулу:
```
pool size = Tₙ × (Cₘ − 1) + 1
```
* **Tₙ** — максимальное количество потоков;
* **Cₘ** — максимальное количество одновременно требуемых соединений одним потоком;

**Примеры:**
1. Если 3 потока (Tₙ = 3), каждый требует по 4 соединения (Cₘ = 4):
```
3 × (4‑1) + 1 = 10
```

2. Если 8 потоков требуют по 3 соединения:</p>
```
8 × (3‑1) + 1 = 17
```

### HikariCP в Kubernetes и connection budget
В Kubernetes размер пула нужно считать не на один pod изолированно, а на весь deployment.

Если задано:

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 100
```

и запущено 10 pod-ов, сервис потенциально может открыть:

```text
100 * 10 = 1000 PostgreSQL connections
```

Если у PostgreSQL `max_connections = 300`, такой конфиг приведет к ошибкам подключения и ожиданию connection в HikariCP.

Практический подход:

```text
per-pod pool size = available connection budget for service / max number of pods
```

Пример:

```text
PostgreSQL max_connections = 300
reserve for admin, migrations, monitoring = 50
reserve for other services = 50
available for this service = 200
max pods = 20

per-pod pool size = 200 / 20 = 10
```

Важно считать не текущее число pod-ов, а максимум при autoscaling.

Большой pool не равен высокой производительности. Если база реально может эффективно выполнять 30 активных запросов, 300 одновременных запросов чаще дадут lock contention, context switching, IO pressure и рост latency.

Симптомы маленького pool-а:
1. `active connections` постоянно около maximum;
2. `pending threads` растет;
3. `connection acquire time` растет;
4. PostgreSQL при этом не загружен по CPU и IO.

Симптомы слишком большого pool-а:
1. PostgreSQL CPU или IO уже насыщены;
2. много active queries;
3. растут lock waits;
4. latency растет, а throughput почти не увеличивается;
5. много idle connections, которые держат ресурсы без пользы.

Для диагностики смотрят Hikari metrics, `pg_stat_activity`, waits, locks, slow queries, `pg_stat_statements`, CPU, IO и `idle in transaction`.

### Параметры HikariCP для production
Таблица параметров выше задаёт значения по умолчанию. Здесь разобрано, как к ним подходить в production. Точные значения по умолчанию и минимальные пороги зависят от версии HikariCP: сверить с документацией (Проверка: README HikariCP, https://github.com/brettwooldridge/HikariCP).

Для `maximumPoolSize` различают три подхода, которые отвечают на разные вопросы:
1. формула избегания взаимной блокировки `Tₙ × (Cₘ − 1) + 1` (раздел «Какое количество соединений оптимально» выше): нижняя граница, при которой потоки не блокируют друг друга при вложенных соединениях;
2. подход от возможностей БД: статья «About Pool Sizing» в Hikari wiki предлагает отправную точку `core_count * 2 + effective_spindle_count` (число ядер сервера БД и число эффективных дисковых шпинделей; сверить формулу с первоисточником). Это стартовое значение для нагрузочного теста, а не закон;
3. бюджет соединений на весь сервис с учётом числа pod-ов (раздел «HikariCP в Kubernetes и connection budget» выше): верхняя граница, которую задаёт `max_connections` базы.

Итоговый размер лежит между нижней границей из пункта 1 и верхней из пункта 3, а конкретное значение подтверждается нагрузочным тестом. Небольшой пул с очередью ожидающих потоков предпочтительнее перегрузки БД: очередь на стороне приложения дешевле, чем сотни конкурирующих backend-процессов в PostgreSQL. Увеличение пула не лечит медленные запросы: оно лишь переносит очередь в базу.

Остальные параметры:
1. `connectionTimeout` (максимальное ожидание свободного соединения): по истечении бросается `SQLTransientConnectionException`, в сообщении которого указаны `total`, `active`, `idle`, `waiting` (формат сверить для своей версии). Слишком большое значение вредно: потоки запросов накапливаются в ожидании, и сервис деградирует целиком, вместо того чтобы быстро отдать ошибку;
2. `maxLifetime` (предельный возраст соединения): задают на несколько секунд или десятков секунд меньше, чем таймаут закрытия простаивающих соединений на стороне БД, балансировщика, сетевого оборудования или PgBouncer. Иначе пул выдаст соединение, которое уже оборвали снаружи (сверить по README);
3. `minimumIdle` и `idleTimeout`: README рекомендует пул фиксированного размера (`minimumIdle` равен `maximumPoolSize`, значение по умолчанию). `idleTimeout` действует только при `minimumIdle` меньше `maximumPoolSize` (сверить). Динамический пул экономит соединения, но при всплеске нагрузки платит за открытие новых;
4. `keepaliveTime` (периодическая проверка простаивающих соединений): появился в HikariCP 4.0 с умолчанием 0 (выключен), начиная с 5.1 по умолчанию 2 минуты, минимум 30 с (сверить по README Hikari для своей версии).

Метрики Micrometer `hikaricp.connections.*` перечислены в Production-Incident-Troubleshooting.md, список здесь не повторяется. Смысл ключевых: `pending` (число потоков, ожидающих соединение, устойчивый рост означает нехватку соединений или их удержание), `hikaricp.connections.acquire` (время получения соединения из пула, рост опережает таймауты), `hikaricp.connections.usage` (время, которое соединение удерживается кодом, помогает найти долгие транзакции).

Свойства Spring Boot (сверить по Spring Boot reference): `spring.datasource.hikari.maximum-pool-size`, `spring.datasource.hikari.connection-timeout`, `spring.datasource.hikari.max-lifetime`, `spring.datasource.hikari.leak-detection-threshold`.

### Исчерпание пула: причины и диагностика
Исчерпание пула означает, что все соединения заняты, а новые потоки ждут их до `connectionTimeout`. Причина почти всегда в том, что соединение держится дольше, чем нужно, а не в слишком маленьком числе соединений. Типичные причины:
1. `REQUIRES_NEW` внутри транзакции: поток держит соединение внешней транзакции и просит второе. Механизм и пример разобраны в разделе «`REQUIRES_NEW`: отдельная транзакция ≠ новый поток» ниже (в нём же расчёт для `maximumPoolSize=10`), здесь не повторяются;
2. медленный внешний вызов (HTTP, брокер) внутри `@Transactional`: соединение занято на всё время вызова;
3. Open Session In View (раздел `open-in-view` ниже): сессия Hibernate живёт до конца обработки запроса. Удержание физического соединения зависит от режима: от `spring.jpa.open-in-view` и режима освобождения соединения Hibernate (сверить поведение для своей версии), поэтому утверждать, что соединение занято на весь запрос, нельзя. Но риск неожиданных запросов и удержания соединений при рендеринге реален;
4. утечка соединения: `getConnection()` без закрытия (см. ниже и JDBC.md, раздел «Пул соединений»);
5. долгие транзакции и состояние `idle in transaction`: приложение открыло транзакцию и ждёт (ответ клиента, другой сервис, пауза в коде), соединение и блокировки при этом удерживаются;
6. всплеск нагрузки на фоне уже небольшого пула: диагностируется по `pending` и `acquire` (признаки перечислены выше в списках «Симптомы маленького pool-а» и «Симптомы слишком большого pool-а»).

Причина 2 в коде. Плохо: соединение удерживается на время HTTP-вызова.

```java
@Transactional
public void createOrder(OrderRequest request) {
    Order order = orderRepository.save(Order.from(request));
    paymentClient.charge(order.getId(), order.getTotal()); // медленный HTTP внутри транзакции
    order.markPaid();
}
```

Лучше: вызов вне транзакции, запись короткой транзакцией через `TransactionTemplate`.

```java
public void createOrder(OrderRequest request) {
    Order order = tx.execute(status -> orderRepository.save(Order.from(request)));
    PaymentResult result = paymentClient.charge(order.getId(), order.getTotal()); // без соединения
    tx.executeWithoutResult(status -> orderRepository.markPaid(order.getId(), result));
}
```

Если после внешнего вызова нужна надёжная доставка результата, применяют Transactional Outbox (Kafka.md, раздел «Transactional Outbox»). Платёж и запись в БД остаются разными системами, поэтому нужна идемпотентность вызова.

Причина 4 в коде. Плохо: при исключении или раннем `return` соединение не возвращается в пул.

```java
Connection c = dataSource.getConnection();
PreparedStatement ps = c.prepareStatement("SELECT 1");
ps.executeQuery(); // close() не вызван: соединение утекло
```

Правильно: `try (Connection c = dataSource.getConnection(); PreparedStatement ps = c.prepareStatement(...)) { ... }`. Для пула `close()` означает возврат соединения, а не физическое закрытие.

Диагностика сверх списков симптомов выше:
1. thread dump: много потоков в `HikariPool.getConnection` означает ожидание соединения; стеки удерживающих потоков показывают, что они делают (JVM.md, раздел «Thread Dump: анализ зависаний и deadlock»);
2. сопоставление с `pg_stat_activity`: сколько соединений в `idle in transaction`, у каких самый старый `xact_start`, кто кого блокирует (PostgreSQL.md, [раздел 5.10](PostgreSQL.md#510-диагностика-блокировок)). Много `idle in transaction` при малой нагрузке на CPU БД указывает на транзакции, которые держатся без работы.

Виртуальные потоки не снимают лимит пула: они делают ожидание дешёвым, но число одновременных SQL по-прежнему ограничено `maximumPoolSize` (Java-(Asynchronous-Programming).md, раздел про virtual threads).

### Утечки соединений и leakDetectionThreshold
`leakDetectionThreshold` задаёт время удержания соединения, по превышении которого Hikari пишет в лог предупреждение со stack trace места, где соединение было получено. По умолчанию 0 (выключено), минимальное допустимое значение сверить по README (указывается 2000 мс). Параметр помогает найти код, который взял соединение и не вернул его, но это диагностика, а не лечение. Ложные срабатывания возможны на легитимно долгих транзакциях (отчёты, batch), поэтому порог подбирают выше обычной длительности операций и включают осознанно. Через `usage` и логи порога отличают утечку (соединение не возвращается никогда) от долгой работы (возвращается поздно).

### Пул приложения, max_connections и PgBouncer
Арифметика `pods × maximumPoolSize` и правило считать максимум pod-ов при autoscaling описаны выше в разделе «HikariCP в Kubernetes и connection budget» и здесь не повторяются.

Каждое соединение с PostgreSQL обслуживает отдельный серверный процесс (backend), который занимает память и входит в планирование ОС (сверить формулировку по документации PostgreSQL). Поэтому `max_connections` нельзя поднимать без ограничений. При исчерпании лимита клиент получает ошибки вида `FATAL: sorry, too many clients already` или `FATAL: remaining connection slots are reserved for non-replication superuser connections` (тексты сверить для своей версии). Второе сообщение означает, что остались только слоты, зарезервированные для администраторов.

Внешний пулер (PgBouncer и аналоги) нужен, когда:
1. реплик много, и сумма пулов приложений упирается в `max_connections`;
2. сервисы короткоживущие или масштабируются автоматически (serverless, job-ы), и постоянные пулы в каждом экземпляре неэффективны;
3. требуется мультиплексирование: тысячи клиентских соединений на десятки серверных.

### PgBouncer: режимы пулинга и prepared statements
PgBouncer возвращает серверное соединение в пул в зависимости от режима:
1. `session`: серверное соединение закреплено за клиентом до его отключения; экономия минимальна, поведение ближе всего к прямому подключению;
2. `transaction`: соединение выдаётся на время одной транзакции и после `COMMIT` или `ROLLBACK` возвращается в пул; для Java-сервисов типичный выбор;
3. `statement`: соединение возвращается после каждого оператора, многооператорные транзакции запрещены.

В режиме `transaction` соседние транзакции одного клиента могут попасть на разные серверные соединения, поэтому ломается всё, что опирается на состояние сессии:
1. `SET` без `LOCAL` (настройка останется на соединении и «протечёт» к другому клиенту);
2. session-level advisory locks (PostgreSQL.md, раздел 5.4): блокировка привязана к соединению, а не к транзакции;
3. `LISTEN/NOTIFY`;
4. временные таблицы, курсоры `WITH HOLD`;
5. prepared statements уровня сессии.

Prepared statements: pgJDBC по умолчанию переходит на серверные prepared statements после `prepareThreshold` выполнений (JDBC.md, раздел «Производительность и prepare на стороне сервера»). В классической схеме transaction pooling такой statement может оказаться не на том серверном соединении, поэтому серверные prepared statements отключают (`prepareThreshold=0`). PgBouncer начиная с версии 1.21 умеет отслеживать prepared statements в transaction mode при ненулевом `max_prepared_statements` (описано на примере `pgx` в Go-Data-and-Messaging.md, раздел про PgBouncer). Совместимость конкретной версии pgJDBC с этим механизмом сверить по документациям PgBouncer и pgJDBC, без проверки не утверждать.

Hikari поверх PgBouncer: размер пула приложения выбирают с учётом `default_pool_size` PgBouncer (число серверных соединений на пару база-пользователь, значение по умолчанию сверить). Пул приложения может быть больше серверного, но лишние потоки просто ждут в очереди PgBouncer, а не получают параллелизм. `maxLifetime` задаётся меньше таймаутов PgBouncer.

**Типичные ошибки.** Увеличивать `maximumPoolSize` при медленных запросах: очередь переезжает в БД. Ставить большой `connectionTimeout` и получать накопление потоков вместо быстрой ошибки. Держать `maxLifetime` больше сетевых таймаутов. Включить `leakDetectionThreshold` и принимать каждое предупреждение за утечку. Использовать `SET` без `LOCAL` или session-level advisory lock за PgBouncer в режиме `transaction`.

# Spring Data JPA/Hibernate
Hibernate — это реализация JPA, которая позволяет работать с базой через Java-объекты, без необходимости писать SQL-запросы вручную.
Spring Data JPA — это абстракция от Spring, которая позволяет использовать JPA (и, соответственно, Hibernate) через простые интерфейсы без лишнего шаблонного кода.
Под капотом Spring Data JPA использует Hibernate как провайдер, но можно заменить на другой.

## CrudRepository
Представляет функции CRUD (Create, Read, Update, Delete).

### Вопросы
1. Можно ли сменить логику существующих методов в репозитории? Например есть findAll() и нужно, не переименовывая метод, сделать, например, чтобы данные сортировались.
   На практике делать так стоит осторожно: переопределение методов базового репозитория с `@Query` поддерживается не для всех сценариев одинаково прозрачно и может вести себя не так, как ожидается. Обычно безопаснее либо использовать `findAll(Sort sort)` и `Pageable`, либо выносить отдельный метод с явным именем и `@Query`.

### Методы
1. save(S entity);
2. Iterable<S> saveAll(Iterable<S> entities);
3. findById(ID id);
4. existsById(ID id);
5. findAll();
6. findAllById(Iterable<ID> ids);
7. count();
8. deleteById(ID id);
9. delete(T entity);
10. deleteAllById(Iterable<? extends ID> ids);
11. void deleteAll(Iterable<? extends T> entities);
12. void deleteAll().

## PagingAndSortingRepository
Этот интерфейс предоставляет метод findAll(Pageable pageable), который позволяет разбивать на страницы (Pageable). Pageable - page size, current page number, sorting (ASC, DESC).

### Методы
1. findAll(Sort sort);
2. findAll(Pageable pageable);

## JpaRepository
### Методы
1. findAll();
2. findAll(Example example, Sort sort);
3. saveAll(Iterable<S> entities);
4. flush() – сбросить все ожидающие задачи в БД;
5. saveAndFlush(S entity) – сохранить объект и немедленно flush изменения, используется, когда нашей бизнес-логике необходимо прочитать сохраненные изменения на более позднем этапе той же транзакции до commit;
6. deleteAllInBatch(Iterable<T> entities) – удалить итерируемый объект, можем передать несколько объектов, чтобы удалить их в batch режиме.

## Query methods
Spring Data умеет строить запросы по имени метода репозитория.

Примеры:
```java
List<User> findByStatus(String status);
List<User> findByStatusAndCreatedAtAfter(String status, Instant from);
boolean existsByEmail(String email);
long countByStatus(String status);
```

Подход удобен для простых и читаемых выборок. Если имя метода становится слишком длинным или запрос сложный, лучше перейти к `@Query`, `Specification`, `Criteria API` или явному SQL.

## @Query
`@Query` позволяет явно задать запрос в репозитории.

По умолчанию в `@Query` используется JPQL. При необходимости можно включить `nativeQuery = true`.

Пример JPQL:
```java
@Query("select u from User u where u.status = :status")
List<User> findByStatus(@Param("status") String status);
```

Пример native SQL:
```java
@Query(value = "select * from users where status = :status", nativeQuery = true)
List<User> findByStatusNative(@Param("status") String status);
```

## JPQL
JPQL представляет собой язык запросов к сущностям JPA, а не к таблицам БД.

Особенности JPQL:
1. В запросе используются имена сущностей и их полей.
2. Результатом обычно являются сущности, DTO или scalar значения.
3. Запрос не привязан жестко к конкретной СУБД.

Пример:
```java
@Query("""
    select new com.example.dto.UserSummary(u.id, u.name)
    from User u
    where u.status = :status
""")
List<UserSummary> findSummaries(String status);
```

## Native SQL
Native SQL представляет собой обычный SQL запрос к конкретной БД.

Когда native SQL особенно уместен:
1. Нужны CTE, window functions, vendor specific возможности.
2. Нужен точный контроль плана и структуры запроса.
3. Запрос слишком сложен или неудобен для JPQL.
4. Нужно делать массовые обновления или сложную отчетность.

Минус состоит в том, что такой запрос сильнее привязывает код к конкретной СУБД.

## Criteria API
Criteria API представляет собой типобезопасный программный способ строить запросы JPA.

Подход полезен, когда фильтры динамические и нельзя заранее удобно записать один статический запрос.

Пример:
```java
CriteriaBuilder cb = entityManager.getCriteriaBuilder();
CriteriaQuery<User> cq = cb.createQuery(User.class);
Root<User> root = cq.from(User.class);

List<Predicate> predicates = new ArrayList<>();
predicates.add(cb.equal(root.get("status"), status));

if (from != null) {
    predicates.add(cb.greaterThanOrEqualTo(root.get("createdAt"), from));
}

cq.where(predicates.toArray(new Predicate[0]));

return entityManager.createQuery(cq).getResultList();
```

Минус Criteria API состоит в том, что код получается более многословным и хуже читается, чем JPQL.

## @Query vs JPQL vs Native SQL vs Criteria API vs JdbcTemplate
1. Query methods: простые выборки по понятным условиям.
2. `@Query` + JPQL: когда запрос уже не помещается в имя метода, но еще хорошо выражается через сущности.
3. Criteria API: когда фильтры динамические и запрос собирается из многих опциональных частей.
4. Native SQL: когда нужен полный контроль над SQL или специфичные возможности СУБД.
5. `JdbcTemplate`: когда SQL должен быть полностью явным и ORM не дает заметной пользы.

# Работа с Entity
## @Entity
Говорит Hibernate (ORM), что класс является сущностью.
## @Table
Указывает схему и таблицу в БД. Если имя класса и имя таблицы совпадают, то аннотацию можно не указывать.
## @Column(name, unique, nullable, length)
Указывает колонку таблицы.
## @Id
Указывает на primary key.
## @GeneratedValue
Указывает на то, что Hibernate должен сгенерировать ID объекта, в соответствии с одной из стратегий: AUTO, IDENTITY, SEQUENCE, TABLE. Эти четыре типа генерации приведут к созданию одинаковых значений, но с использованием разных механизмов базы данных.

### AUTO
Будет применен генератор на основе типа ключа (UUID, Integer и т.д.).

### IDENTITY
Идентификатор будет автоматически увеличиваться, но будут отключены batch-обновления.

### SEQUENCE
Использует последовательности (если БД поддерживает, если не поддерживает, то переключается на table-генерацию). 
```java
@Entity
public class User {
    @Id
    @GeneratedValue(generator = "sequence-generator")
    @GenericGenerator(
      name = "sequence-generator",
      strategy = "org.hibernate.id.enhanced.SequenceStyleGenerator",
      parameters = {
        @Parameter(name = "sequence_name", value = "user_sequence"),
        @Parameter(name = "initial_value", value = "4"),
        @Parameter(name = "increment_size", value = "1")
        }
    )
    private long userId;
    
    // ...
}
```
В этом примере мы также установили начальное значение для последовательности, что означает, что генерация первичного ключа начнется с 4.

### TABLE
Этот генератор использует сегменты генерации значений идентификаторов базовой таблицы БД.

## Аннотация @PrePersist
Хук при помощи которого можно произвести вызов метода перед тем, как Hibernate вставляет новую запись в базу. Его можно использовать для автозаполнения `createdAt`:
```java
@Entity
public class User {
    @Id @GeneratedValue
    private Long id;

    private String email;

    private LocalDateTime createdAt;

    @PrePersist
    public void prePersist() {
        this.createdAt = LocalDateTime.now();
    }
}
```

## Аннотация @GenericGenerator 
При помощи этой аннотация можно указать кастомный генератор id.

## Связь на уровне таблиц
Некоторые аргументы аннотаций:
1. cascade - операции могут быть каскадными, по умолчанию отключено;
2. fetch type - тип выборки данных, может быть ленивым (`LAZY`) и жадным (`EAGER`).

### @OneToOne
Одна запись в таблице A ссылается на одну запись в таблице B.

### @OneToMany
Одна запись в таблице A ссылается на много записей в таблице B. 

### @ManyToOne
Много записей в таблице B, ссылаются на одну запись в таблице A.

### @ManyToMany
Много записей в таблице A (сотрудники) ссылается на много записей в таблице B (задачи).

### @JoinColumn
Аннотация @JoinColumn определяет столбец, который объединит два объекта. Он определяет столбец foreign key сущности и связанное с ним поле primary key. Эта аннотация позволяет нам создавать связи между сущностями, быстро сохранять данные и получать к ним доступ. Обычно он используется с аннотациями @ManyToOne или @OneToOne для определения ассоциации.

## Проблема N+1
Это когда вместо одного оптимального SQL-запроса к базе ORM делает один запрос за “основным” списком объектов и потом по одному дополнительному запросу для каждой записи ради связанных данных.

В итоге для выборки из N элементов мы делаем:
- 1 (основной запрос);
- [+] N (по одному на каждый элемент);
- = N+1 SQL-запросов.


На больших объёмах это убивает производительность.

**Почему плохо:**
- Лишние round-trip к базе;
- Количество запросов и суммарное время выполнения растут как минимум линейно, а при тяжёлых ассоциациях и сетевых round-trip деградация становится особенно заметной;
- На проде такие штуки быстро убивают latency.

### Пример
```java
@Entity
class Order {
    @Id Long id;

    @ManyToOne
    private Customer customer;
}

List<Order> orders = orderRepository.findAll(); // 1 запрос
for (Order o : orders) {
    System.out.println(o.getCustomer().getName()); // SELECT * FROM customers WHERE id = ? для каждого запроса
}
```

### Методы решения
- JOIN FETCH. **ВАЖНО:** не LEFT JOIN или RIGHT JOIN, так как в этом случае также будет lazy. FETCH говорит Hibernate, что ассоциации нужно инициализировать прямо в этом запросе вместе с основной выборкой. **ОДНАКО:** это касается только HQL, если мы говорим про SQL, то можем использовать любой JOIN;
- Entity Graph - декларативно описывает fetch plan (какие ассоциации загрузить вместе с корневой сущностью); конкретная стратегия (JOIN или дополнительные select) зависит от Hibernate, версии и запроса, это не гарантия одного SQL. Подробнее: раздел `@EntityGraph`: что гарантирует, а чего не гарантирует;
```java
@EntityGraph(attributePaths = "customer")
List<Order> findAll();
```
- Batch fetching - погрузка пойдет батчами, а не отдельными запросами:
```
SELECT * FROM customers WHERE id IN (?, ?, ?, ...)
...
spring.jpa.properties.hibernate.default_batch_fetch_size=50
```
- Проекция:
```
@Query("""
       SELECT new com.example.OrderDto(o.id, c.name)
       FROM Order o
       JOIN o.customer c
       """)
List<OrderDto> findOrdersWithCustomerNames(); // для DTO


@Query("SELECT o.id AS orderId, c.name AS customerName FROM Order o JOIN o.customer c")
List<OrderView> findOrders(); // для интерфейса
```

### `@EntityGraph`: что гарантирует, а чего не гарантирует

`@EntityGraph(attributePaths = "items")` описывает **fetch plan** — какие связи/атрибуты нужно загрузить при операции. Это **не контракт на ровно один SQL-запрос** и не обещание, что Hibernate всегда сформирует один `JOIN`. Реальная стратегия зависит от Hibernate/JPA provider, версии, запроса, типа association и других fetch-настроек. В простом случае Hibernate может сделать JOIN, но корректность и стоимость надо проверять SQL-логами, Hibernate statistics и профилированием.

**Не гарантируется:**
- строго один SQL (возможны secondary selects и другие fetching strategies);
- отсутствие N+1 для всех остальных associations, не включённых в граф;
- корректная и дешёвая SQL-level pagination при `JOIN FETCH` коллекций (`OneToMany`): JOIN размножает строки; Hibernate может делать пагинацию в памяти или предупреждать/ошибаться в зависимости от настроек;
- отсутствие дублей SQL-строк и ограниченного объёма результата при нескольких `to-many` associations.

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    @EntityGraph(attributePaths = "items")
    List<Order> findAllByStatus(OrderStatus status);
}
```

Если нужен **контроль формы запроса**, рассмотреть `JOIN FETCH` (с оговорками про pagination), DTO projection, batch fetching (`@BatchSize` или `hibernate.default_batch_fetch_size`), двухшаговую загрузку ID страницы и associations. Не выставлять `FetchType.EAGER` повсюду ради избежания `LazyInitializationException`.

## JPA и Hibernate
JPA представляет собой спецификацию. Hibernate представляет собой реализацию JPA. Spring Data JPA представляет собой Spring слой поверх JPA.

Из этого следует важная мысль: при работе через Spring Data JPA приложение все равно должно понимать поведение JPA и Hibernate, так как именно они отвечают за persistence context, dirty checking, lazy loading, flush и SQL, который в итоге уйдет в БД.

Использование FetchType.EAGER для JPA - плохая идея, тем более он подвержен проблеме N + 1. Поэтому стоит использовать FetchType.LAZY. Либо сделать запрос JOIN FETCH через EntityManager:
```java
List<PostComment> comments = entityManager.createQuery("""
    select pc
    from PostComment pc
    join fetch pc.post p
    """, PostComment.class)
.getResultList();
 
for(PostComment comment : comments) {
    LOGGER.info(
        "The Post '{}' got this review '{}'",
        comment.getPost().getTitle(),
        comment.getReview()
    );
}
```

### equals/hashCode для JPA Entity

У Entity есть две разные концепции: **identity** (это одна и та же бизнес-сущность/строка БД) и **state equality** (совпадают все значения полей). Это не одно и то же.

**Проблема с Lombok `@Data`:** он генерирует `equals/hashCode` по полям класса по умолчанию. Если в них попали mutable поля (`name`, `status`) или lazy associations, можно получить:
1. Изменение `hashCode()` после добавления entity в `HashSet` / использования ключом `HashMap`;
2. Lazy loading или дополнительные SQL-запросы во время `equals/hashCode`;
3. Рекурсию через двунаправленные связи (`User -> Orders -> User`) вплоть до `StackOverflowError`;
4. Нюансы сравнения Hibernate proxies;
5. С `@GeneratedValue` — изменение ID после `persist`, из-за чего hash-based коллекция может перестать находить объект.

Поэтому не стоит бездумно использовать `@Data` на JPA Entity. Лучше явно определить семантику равенства и учитывать lifecycle entity. Если есть **стабильный immutable business key**, его можно использовать для equals/hashCode. Если сравниваем по generated ID — нужна отдельная аккуратная реализация, сохраняющая hash стабильно до/после persist и учитывающая proxies; простой Lombok `@EqualsAndHashCode.Include` на nullable generated ID не является универсальным решением. Подробнее про `@Version` см. раздел «Optimistic locking» ниже в этом файле.

**Обнаружение конкурентных изменений.** Сравнение `equals()` по всем полям для этого ненадёжно: это сравнение локальных состояний, а не контроль конкурентных изменений. Для optimistic locking используют `@Version`: Hibernate проверяет версию при обновлении и обнаруживает конфликт с другой транзакцией.

**Практический вывод:** `equals/hashCode` решает семантику equality, `@Version` — конфликт concurrent updates, а DTO/snapshot comparison — сравнение содержимого. Это разные задачи, их не стоит смешивать.

## Transactional
Spring ищет бин `TransactionManager`. Если он есть — подключает автоматически. Если нет — нужно указать явно через `transactionManager` атрибут.

Важно понимать, что в типичном Spring приложении `@Transactional` обычно работает через proxy. Это означает следующее:
1. Аннотация применяется при вызове метода через Spring proxy, а не при прямом вызове `this.someMethod()` внутри того же класса;
2. Внутренний self-invocation обычно обходит proxy, поэтому транзакция с новыми параметрами может не стартовать;
3. В классическом proxy based подходе особенно надёжно рассчитывать на public методы Spring бина.

Именно из-за этого иногда используют self-injection, вынос транзакционного метода в отдельный бин или получают текущий proxy явным образом.

### `@Async` + `@Transactional`: где заканчивается транзакция
Для типичного Spring MVC + JDBC/JPA используется `PlatformTransactionManager`: transaction resources и synchronization context привязываются к текущему Java thread через `ThreadLocal` (`TransactionSynchronizationManager`). Другой поток **не наследует** открытую транзакцию автоматически.

```java
@Service
class OrderService {
    @Transactional
    public void createOrder() {
        orderRepository.save(new Order());
        notificationService.sendAsync();
        throw new RuntimeException("fail");
    }
}

@Service
class NotificationService {
    @Async
    @Transactional
    public void sendAsync() {
        notificationRepository.save(new Notification());
    }
}
```

При включённом `@EnableAsync`, вызове через Spring proxy и обычном порядке advisors задача выполняется через `TaskExecutor` в другом потоке. Для `sendAsync()` откроется **своя транзакция**, а не продолжение транзакции `createOrder()`:

```text
HTTP thread:  Transaction A → INSERT Order → RuntimeException → ROLLBACK
Worker thread: Transaction B → INSERT Notification → COMMIT (если успешно)
```

**Order откатится, Notification может сохраниться.** Кто завершится раньше, не гарантируется. Например, async-задача может ещё не стартовать, когда внешняя транзакция уже откатится. А если async-код читает незакоммиченный Order, он не обязан его видеть; вставка записи с FK на такой Order может завершиться ошибкой нарушения внешнего ключа (в PostgreSQL) или ожиданием блокировки (в ряде других СУБД).

**Порядок interceptors:** по умолчанию Spring `AsyncAnnotationBeanPostProcessor` старается разместить async advisor перед существующими, чтобы переключиться на executor как можно раньше, а уже там выполнить транзакционный advice. Но при кастомной конфигурации order/proxies поведение надо проверять; сами `@Async` и `@Transactional` **не обеспечивают совместный commit**. Транзакция, открытая в вызывающем потоке вокруг отправки задачи, не переносится вместе с runnable в worker.

**Ошибки:** exception из `@Async void` нельзя поймать обычным `try/catch` вокруг вызова. Для него используют `AsyncUncaughtExceptionHandler`; для наблюдаемого результата и ошибок — `CompletableFuture`. Отдельно проверять rejection/task executor saturation, retries и дублирование отправки уведомлений.

**Как делать безопаснее:** если действие должно стартовать только после commit, возможен `@TransactionalEventListener(phase = AFTER_COMMIT)`, но он сам по себе не гарантирует надёжную внешнюю доставку при crash. Для reliable messaging и интеграции с брокером часто применяют **Transactional Outbox** + retry/idempotency.

**Практический вывод:** одна annotation над методом не создаёт общий transaction context между потоками. Сначала выясняем execution thread и proxy/advisor chain, затем — transaction boundary, ошибки и гарантию доставки.

### Атрибуты
- **`propagation`** — поведение при наличии/отсутствии активной транзакции:

| Тип | Поведение |
|---|---|
| `REQUIRED` (default) | Использует существующую. Нет транзакции — создаёт новую |
| `SUPPORTS` | Выполняется в существующей если есть, иначе без транзакции |
| `MANDATORY` | Требует существующую транзакцию. Нет — бросает exception |
| `REQUIRES_NEW` | Всегда создаёт новую. Существующая приостанавливается |
| `NOT_SUPPORTED` | Выполняется без транзакции. Существующая приостанавливается |
| `NEVER` | Запрещает транзакцию. Если есть — бросает exception |
| `NESTED` | Вложенная через savepoint*. Нет транзакции — работает как REQUIRED |
- **`isolation`** (default: DEFAULT) — уровень изоляции: `DEFAULT`, `READ_UNCOMMITTED`, `READ_COMMITTED`, `REPEATABLE_READ`, `SERIALIZABLE`.
- **`timeout`** (default: -1, т.е. нет лимита) — таймаут транзакции в секундах. По истечении — rollback;
- **`readOnly`** (default: false) — подсказка провайдеру что транзакция только читает данные;
- **`rollbackFor`** (default: `{}`) — типы исключений на которые делать rollback (дополнительно к умолчанию: `RuntimeException` и `Error`);
- **`rollbackForClassName`** (default: `String[]`) — то же самое, но через имя класса строкой;
- **`noRollbackFor`** (default: `Class[]`) — типы исключений на которые НЕ делать rollback;
- **`noRollbackForClassName`** (default: `String[]`) — то же самое, но через имя класса строкой;
- **`transactionManager`** (default: "") — имя бина TransactionManager (если их несколько);
- **`label`** — Метки для кастомной логики TransactionManager (редко используется).

*`savepoint` - это отметка внутри транзакции, к которой можно откатиться частично, не отменяя всю транзакцию. 
Если провести аналогию, Это как нажать Ctrl+S при редактировании. Если что-то пошло не так дальше — можно откатиться к этому сохранению, а не к пустому листу.

**Пример:**
```java
@Transactional(
    propagation = Propagation.REQUIRED,
    isolation = Isolation.READ_COMMITTED,
    timeout = 30,
    readOnly = false,
    rollbackFor = {IOException.class, SQLException.class},
    noRollbackFor = IllegalArgumentException.class
)
public void processOrder(Order order) throws IOException { ... }
```

### Rollback по умолчанию: checked vs unchecked exceptions

При использовании Spring `@Transactional` через Spring proxy и отсутствии специальных rollback rules:

| Что покинуло transactional method | Поведение по умолчанию |
| --- | --- |
| `RuntimeException` (unchecked) | Rollback |
| `Error` | Rollback |
| `IOException` или другая checked `Exception` | Commit, **если транзакция не помечена rollback-only** |
| Исключение поймано и не вышло из transactional method | Обычно метод завершается нормально; по одному лишь факту catch Spring не обязан делать rollback (но участвующая транзакция с propagation REQUIRED могла уже пометить её rollback-only; тогда внешний commit завершится `UnexpectedRollbackException`) |

```java
@Transactional
public void createOrder() throws IOException {
    orderRepository.save(new Order());
    throw new IOException("External service failed");
}
// В типичной настройке БД изменения будут COMMIT, несмотря на исключение наружу.

@Transactional(rollbackFor = IOException.class)
public void createOrderWithRollback() throws IOException {
    orderRepository.save(new Order());
    throw new IOException("External service failed");
}
// IOException теперь вызывает ROLLBACK.
```

`rollbackFor = Exception.class` — откатывать также при checked exceptions; `noRollbackFor` — явно исключить тип из правил rollback. Правила по конкретным типам предпочтительнее строковых шаблонов `rollbackForClassName`.

**Версионная оговорка (Spring Framework 6.2+):** `@EnableTransactionManagement(rollbackOn = RollbackOn.ALL_EXCEPTIONS)` позволяет глобально выбрать rollback для checked exceptions. Без изменения политики стандартное поведение остаётся rollback на unchecked и `Error`.

**Production-смысл:** переводить каждое checked исключение в `RuntimeException` только ради rollback — не универсальная архитектурная рекомендация. Решать по контракту API и бизнес-семантике ошибки; сохранять cause, определять retryability и следить, что исключение не теряется при catch. При ошибке внешнего HTTP-вызова rollback PostgreSQL не отменяет внешние side effects.

### Spring vs Jakarta версия
В проекте могут быть два разных `@Transactional` (IntelliJ иногда предлагает Jakarta-версию):
```java
// Spring — полный функционал
import org.springframework.transaction.annotation.Transactional;

// Jakarta — урезанная версия, нет readOnly / isolation / NESTED
import jakarta.transaction.Transactional;
```

### Уровни изоляции (isolation)
Изоляция определяет насколько одна транзакция защищена от изменений которые вносят другие параллельные транзакции. Чем выше уровень — тем больше защита, но меньше производительность (больше блокировок).

- **`READ_UNCOMMITTED`** — самый низкий уровень. Транзакция видит незакоммиченные изменения других транзакций (по SQL-стандарту; в PostgreSQL ведёт себя как `READ_COMMITTED`, dirty read невозможен).
```java
@Transactional(isolation = Isolation.READ_UNCOMMITTED)
```

По SQL-стандарту:

| Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|
| возможен | возможен | возможен |

**Использовать:** практически никогда. Только если критична максимальная скорость и допустима грязь в данных (например, приблизительная статистика); в PostgreSQL уровень равен `READ_COMMITTED`.
- **`READ_COMMITTED`** — транзакция видит только закоммиченные изменения. Дефолт в PostgreSQL.
```java
@Transactional(isolation = Isolation.READ_COMMITTED)
```

| Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|
| защищён | возможен | возможен |

**Использовать:** большинство CRUD операций. Хороший баланс производительности и безопасности.
- **`REPEATABLE_READ`** — гарантирует что если транзакция дважды читает одну и ту же строку, результат будет одинаковым в рамках её представления данных.
```java
@Transactional(isolation = Isolation.REPEATABLE_READ)
```

| Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|
| защищён | защищён | зависит от реализации БД |

**Важно:** в PostgreSQL `REPEATABLE_READ` реализован через snapshot isolation. Это означает, что классические non-repeatable read и phantom read не проявляются в привычной форме, но всё ещё возможны аномалии наподобие `write skew`, поэтому этот уровень всё ещё не эквивалентен `SERIALIZABLE`.

**Использовать:** операции, где важно консистентное чтение набора данных в рамках транзакции, но цена `SERIALIZABLE` уже слишком высока.
- **`SERIALIZABLE`** — максимальная изоляция. Транзакции выполняются так, как будто шли строго последовательно, хотя физически могут выполняться параллельно.
```java
@Transactional(isolation = Isolation.SERIALIZABLE)
```

| Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|
| защищён | защищён | защищён |

**Использовать:** критически важные операции (банковские переводы, биллинг). Цена — максимальные блокировки, низкая пропускная способность.
- **`DEFAULT`** — использует дефолтный уровень изоляции базы данных:

| БД | Дефолтный уровень |
|---|---|
| PostgreSQL | READ_COMMITTED |
| MySQL InnoDB | REPEATABLE_READ |
| Oracle | READ_COMMITTED |
| SQL Server | READ_COMMITTED |

#### Сводная таблица
По SQL-стандарту (для PostgreSQL см. примечание ниже):

| Уровень | Dirty Read | Non-Repeatable Read | Phantom Read | Производительность |
|---|---|---|---|---|
| READ_UNCOMMITTED | возможен | возможен | возможен | максимальная |
| READ_COMMITTED | [НЕТ] | возможен | возможен | высокая |
| REPEATABLE_READ | [НЕТ] | [НЕТ] | возможен | средняя |
| SERIALIZABLE | [НЕТ] | [НЕТ] | [НЕТ] | низкая |

**Примечание к строке `REPEATABLE_READ`:** в PostgreSQL `REPEATABLE_READ` не допускает phantom read (snapshot isolation); `SERIALIZABLE` в PostgreSQL реализован через SSI (предикатные блокировки без блокировки читателей), а не через «максимальные блокировки». Подробности: PostgreSQL.md, разделы 5.1.1–5.1.4, и сводная таблица в Database-Systems.md («Сводная таблица: уровни изоляции и аномалии (PostgreSQL)»).

### Что еще?
1. `@Transactional` может быть, как на классе, так и на методе: на классе применяется ко всем public методам.
2. `readOnly = true` помечает транзакцию как предназначенную для чтения. Это **подсказка инфраструктуре**, а не строгий запрет на запись:
```java
@Transactional(readOnly = true)
public List<User> findAll() { ... }
```

**Что реально даёт:**
- Hibernate уменьшает overhead на flush и отслеживание изменений — сессия знает что запись не предполагается
- Может использоваться инфраструктурой как сигнал для маршрутизации на read-реплику

**Важные оговорки:**
- **Не запрещает физически делать INSERT/UPDATE/DELETE** на уровне Java-кода. Фактическое поведение зависит от JPA-провайдера, драйвера и БД — где-то запись пройдёт, где-то будет исключение
- **Не отправляет запросы на реплику автоматически** — для этого нужна отдельная конфигурация `RoutingDataSource` с логикой выбора источника по признаку read-only
- Всё равно **открывает транзакцию** и занимает connection из пула. При большом количестве таких методов под нагрузкой — возможен connection starvation

### REQUIRES_NEW vs NESTED
| | REQUIRES_NEW | NESTED |
|---|---|---|
| Своя транзакция | полностью отдельная | часть внешней |
| Откат внешней | Не затрагивает вложенную | Откатывает и вложенную |
| Откат вложенной | Не затрагивает внешнюю | Только до savepoint |
| Применение | Аудит, логи — должны сохраниться всегда | Попробовать часть, при неудаче — откатить только её |

- **REQUIRES_NEW** — полностью независимая транзакция:
```java
@Transactional
public void processOrder(Order order) {
    orderRepository.save(order);      // внешняя транзакция

    auditService.log("created");      // REQUIRES_NEW — своя транзакция

    throw new RuntimeException();     // внешняя откатится
}

@Transactional(propagation = REQUIRES_NEW)
public void log(String message) {
    auditRepository.save(message);    // закоммитится несмотря на откат внешней
}
```
- **NESTED** — вложенная через `savepoint`, часть внешней транзакции:
```java
@Transactional
public void processOrder(Order order) {
    orderRepository.save(order);          // выполнилось

    // ↓ Spring делает автоматически перед вызовом send():
    // connection.setSavepoint("SAVEPOINT_1");

    try {
        notificationService.send(order);  // Exception
        // Spring: connection.rollback(savepoint)
        //         notificationRepository.save() откатился
        //         БД вернулась к состоянию после orderRepository.save()

    } catch (Exception e) {
        // поймали — код продолжается ↓
    }

    // ↓ если send() завершился нормально — Spring делает:
    // connection.releaseSavepoint("SAVEPOINT_1");
    contactRepository.save(new Contact()); // выполнилось
}

@Transactional(propagation = NESTED)
public void send(Order order) {
    notificationRepository.save(order);
}
```

#### `REQUIRES_NEW`: отдельная транзакция ≠ новый поток

```java
@Transactional
public void outer() {
    saveOrder();
    auditService.saveAudit(); // @Transactional(REQUIRES_NEW)
}
```

При обычном Spring JDBC/JPA вызове через proxy:
1. `outer()` уже держит JDBC connection и имеет незавершённую физическую транзакцию A;
2. При входе в `REQUIRES_NEW` транзакция A **приостанавливается**, но её connection обычно остаётся занятым; в этом **же Java thread** Spring берёт **второе** connection для транзакции B;
3. После commit/rollback B второе connection возвращается в pool, A возобновляется на своём connection.

**Connection pool starvation:** допустим, `maximumPoolSize=10`, десять HTTP-запросов держат по одному connection во внешних транзакциях и одновременно входят в `REQUIRES_NEW`. Для B нужны ещё соединения, но свободных нет, а внешние вызовы не могут завершиться, пока не закончится B. Получаем ожидание и затем `connectionTimeout`/5xx. Пул размером на одно соединение больше числа параллельных внешних транзакций лишь даёт минимальное условие прогресса, но не является production-sizing: высокая latency, очереди и конкуренция других пользователей пула остаются проблемой. Общее правило избегания такого deadlock: размер пула не меньше `Tn × (Cm − 1) + 1`, где `Tn` число потоков, `Cm` максимальное число соединений на один поток.

**PostgreSQL locks:** транзакция A сохраняет row locks. B не видит незакоммиченные изменения A и может ждать lock/FK-проверку, удерживаемую A. A при этом ожидает B на уровне Java. Цикл приложения может быть невидим механизму обнаружения deadlocks в PostgreSQL. Нужны `lock_timeout`, `statement_timeout`, transaction timeout, адекватный pool sizing и мониторинг.

**HikariCP метрики:** `hikaricp.connections.active`, `.idle`, `.pending`, `.timeout`; плюс `pg_stat_activity` и thread dump.

**Исключения и независимый rollback — разные механизмы:**

```java
@Transactional
public void outer() {
    saveOrder();
    try {
        innerService.run(); // REQUIRES_NEW выбрасывает RuntimeException
    } catch (RuntimeException e) {
        log.warn("inner failed", e);
    }
}
```

B откатится; A **может** закоммититься: `REQUIRES_NEW` не помечает физическую транзакцию A как rollback-only только из-за ошибки B. Но если исключение **не ловить** и оно выйдет из `outer()`, сработают rollback rules внешнего `@Transactional`, и A тоже откатится. `REQUIRES_NEW` не подавляет Java exceptions автоматически.

**Для сравнения:** если `innerService.run()` использует `REQUIRED`, обе логические области работают с одной физической транзакцией. Если внутренняя область пометила её rollback-only, внешний `catch` не «отменяет» эту метку. На внешнем commit возможен `UnexpectedRollbackException`. Внутренний rollback обычно не означает немедленный физический rollback всей транзакции.

**Практический вывод:** выбирая `REQUIRES_NEW`, всегда оценивать не только независимость commit, но и pool sizing, locks, duration, exception propagation и операционные метрики.

#### Rollback: checked vs unchecked
Подробно: раздел «Rollback по умолчанию: checked vs unchecked exceptions» выше.

#### @Transactional в тестах
```java
@SpringBootTest
@Transactional // rollback после каждого теста (Spring Test)
class UserServiceTest {
    @Test
    void shouldCreateUser() {
        userService.create("Ivan");
        // данные будут откатаны после теста, если внутри нет REQUIRES_NEW/@Async и т.п.
    }
}
```

### rollback-only и UnexpectedRollbackException
При `REQUIRED` внутренний и внешний методы работают в одной физической транзакции. Если внутренний метод завершился исключением, правила rollback (по умолчанию `RuntimeException` и `Error`) срабатывают на границе внутреннего прокси. Физический rollback в этот момент выполнять нельзя, потому что транзакция принадлежит внешнему методу, поэтому прокси лишь помечает общую транзакцию как rollback-only. Если внешний код поймал исключение и дошёл до конца, он пытается сделать commit, и Spring бросает `UnexpectedRollbackException` («Transaction silently rolled back because it has been marked as rollback-only»).

```java
@Service
class OrderService {
    @Transactional
    public void placeOrder(Order order) {
        orderRepository.save(order);
        try {
            loyaltyService.addPoints(order); // REQUIRED, бросает RuntimeException
        } catch (RuntimeException e) {
            log.warn("points failed", e);    // исключение проглочено
        }
    } // commit: UnexpectedRollbackException, order не сохранён
}

@Service
class LoyaltyService {
    @Transactional
    public void addPoints(Order order) { throw new IllegalStateException("no account"); }
}
```

Решения:
1. не глотать исключение, если внутренняя операция обязательна для результата (пусть транзакция откатится целиком и явно);
2. `REQUIRES_NEW` во внутреннем методе: ошибка откатит только внутреннюю транзакцию. Цена: второе соединение в том же потоке и риск исчерпания пула (раздел «`REQUIRES_NEW`: отдельная транзакция ≠ новый поток» выше);
3. `NESTED`: откат до savepoint, внешняя транзакция продолжается.

Условия применимости `NESTED`: менеджер транзакций должен поддерживать savepoint. Для `DataSourceTransactionManager` (JDBC) это работает; для JPA зависит от `JpaDialect` (`HibernateJpaDialect`) и настройки `nestedTransactionAllowed` у `JpaTransactionManager`; для JTA обычно недоступно (сверить по документации Spring). Откат к savepoint возвращает состояние базы, но не состояние persistence context Hibernate: сущности, изменённые во вложенной части, остаются в контексте и могут быть сброшены позже (сверить поведение для своей версии Hibernate).

Связанные абзацы про `UnexpectedRollbackException` в разделе «`REQUIRES_NEW`: отдельная транзакция ≠ новый поток» выше здесь не повторяются. Причины, по которым `@Transactional` может не сработать вообще (self-invocation, `private` и `final` методы), описаны в Spring-Boot.md, разделы «Proxy-механизм Spring» и «@PostConstruct + @Transactional: транзакция не гарантируется».

**Типичные ошибки.** Данные сохранились после `IOException`: checked исключение по умолчанию не вызывает rollback (раздел «Rollback по умолчанию: checked vs unchecked exceptions» выше), нужен `rollbackFor`. `try/catch` не спас транзакцию: пометка rollback-only уже поставлена прокси внутреннего метода и не снимается перехватом. `REQUIRES_NEW` как универсальное лекарство: он требует второго соединения, и при нагрузке под потоки с внешними транзакциями пул исчерпывается.

## TransactionManager
Он создает EntityManager, если он необходим, и осуществляет старт новой транзакции.  В зависимости от того, выполняется ли хоть одна транзакция в текущий момент или нет и параметра “propagation” у метода, аннотированного @Transactional, создается новая транзакция.

### Алгоритм создания новой транзакции:
1. создается новый EntityManager;
2. EntityManager привязывается к “текущему потоку Thread”;
3. берется соединение из пула соединений БД;
4. это соединение привязывается к “текущему потоку Thread” при помощи ThreadLocal (Класс ThreadLocal предоставляет локальные переменные потока. Каждый поток имеет свою собственную инициализированную копию переменной).

## Persistence Context
Persistence Context представляет собой контейнер (кэш первого уровня) в котором Hibernate хранит все managed-сущности в рамках одной транзакции. Каждый `EntityManager` имеет ровно один Persistence Context.
Если в рамках одного контекста дважды запросить сущность по одному id, обычно будет возвращен один и тот же managed object.
Простыми словами: это "рабочий стол" Hibernate. Пока транзакция открыта, все загруженные и сохранённые сущности лежат на этом рабочем столе. Hibernate отслеживает изменения в них и синхронизирует с БД при `flush()` или `commit()`.

### Как работает

```java
@Transactional
public void example() {
    // 1. Сущность загружается из БД и помещается в Persistence Context
    User user = em.find(User.class, 1L);

    // 2. Повторный запрос с тем же id — БД НЕ дёргается, берётся из кэша
    User sameUser = em.find(User.class, 1L);
    System.out.println(user == sameUser); // true — один и тот же объект

    // 3. Изменение отслеживается автоматически (Dirty Checking)
    user.setEmail("new@email.com");

    // 4. При flush/commit Hibernate сам генерирует UPDATE
} // транзакция завершена — Persistence Context очищается
```

### Скоупы Persistence Context
**Transaction-scoped (по умолчанию):** Persistence Context живёт ровно столько сколько транзакция. После завершения транзакции все сущности переходят в состояние `detached`:

```java
@PersistenceContext // transaction-scoped по умолчанию
private EntityManager em;
```

**Extended:** Persistence Context живёт дольше одной транзакции (актуально для Stateful EJB или специальных сценариев). В Spring Boot используется редко.

### Кэш первого уровня
Persistence Context выступает кэшем первого уровня, повторные запросы одной и той же сущности в рамках одной транзакции не идут в БД:

```java
@Transactional
public void cacheExample() {
    User u1 = em.find(User.class, 1L); // SELECT в БД
    User u2 = em.find(User.class, 1L); // из кэша, SELECT не выполняется
    User u3 = userRepository.findById(1L).get(); // тоже из кэша

    // Все три ссылки указывают на один объект
    System.out.println(u1 == u2); // true
    System.out.println(u1 == u3); // true
}
```

Кэш первого уровня нельзя отключить (он всегда активен в рамках транзакции).

### Проблемы и подводные камни
**1. detached сущность вне транзакции:**

```java
// Метод БЕЗ @Transactional
public User getUser(Long id) {
    return userRepository.findById(id).get();
    // транзакция завершилась — сущность detached
}

// Где-то в другом месте:
User user = getUser(1L);
user.getComments(); // LazyInitializationException!
// Persistence Context уже закрыт, lazy коллекцию загрузить нельзя
```

**2. Большой объём данных в Persistence Context:**

```java
@Transactional
public void processAll() {
    List<User> users = em.createQuery("FROM User", User.class).getResultList();
    // Все User теперь в Persistence Context (Hibernate отслеживает каждый объект)
    // При миллионе записей получаем OutOfMemoryError

    // Решение: использовать проекции или очищать контекст вручную
    em.clear(); // очистить Persistence Context
}
```

**3. Изменения без транзакции не сохранятся:**

```java
// БЕЗ @Transactional
public void update(Long id) {
    User user = em.find(User.class, id); // managed
    user.setEmail("new@email.com");       // dirty change
    // flush никогда не вызовется — UPDATE не выполнится
}
```

### Явное управление
```java
em.persist(entity);   // new → managed
em.merge(entity);     // detached → managed (возвращает новый managed объект)
em.detach(entity);    // managed → detached
em.remove(entity);    // managed → removed (DELETE при flush)
em.clear();           // очистить весь Persistence Context (все сущности → detached)
em.flush();           // синхронизировать с БД (не завершает транзакцию)
em.refresh(entity);   // перезагрузить сущность из БД (отменить несохранённые изменения)
```

**Важно про `merge()`:**
```java
User detachedUser = ...; // detached сущность
detachedUser.setEmail("new@email.com");

User managedUser = em.merge(detachedUser); // возвращает НОВЫЙ managed объект
// detachedUser остаётся detached!
// работать нужно с managedUser
```

## EntityManager
Представляет необходимый интерфейс для работы с несколькими объектами в контексте сохранения. Определить границы транзакции вручную можно следующим образом:
```java
EntityManagerFactory entityManagerFactory = Persistence.createEntityManagerFactory("jpa-example");
EntityManager entityManager = entityManagerFactory.createEntityManager();
try {
    entityManager.getTransaction().begin();
    entityManager.persist(firstEntity);
    entityManager.persist(secondEntity);
    entityManager.getTransaction().commit();
} catch (Exception e) {
    entityManager.getTransaction().rollback();
}
```

### `flush()`/`commit()`/`save()`
`flush()` представляет собой синхронизацию persistence context с базой в рамках текущей транзакции, `commit()` завершает транзакцию и делает изменения видимыми для других транзакций.

```java
@Transactional
public void createUser() {
    User user = new User("a@b.com");
    entityManager.persist(user);
    entityManager.flush();

    throw new RuntimeException();
}
```

После `flush()` SQL уже может быть отправлен в базу, но rollback всё равно отменит изменения.
Он обычно используется в следующих случаях:
- требуется раньше получить constraint violation;
- требуется выполнить SQL до конца транзакции;
- дальше в той же транзакции нужно опираться на результат записи.

Важно понимать, что `save()` не означает немедленную запись: `repository.save(entity)` обычно переводит сущность в managed-state. Реальный `INSERT` или `UPDATE` часто выполняется при `flush()` или `commit()`.

Это может вызвать путаницу в сценариях, если ожидается ошибка уникальности прямо на `save()`, предполагается, что другая транзакция уже увидит запись или если JPA смешивается с прямым SQL в одной транзакции.

### Flush mode
`flush` может происходить не только на `commit()`, но и перед выполнением запроса, если провайдер считает это необходимым для согласованности.

Высокоуровнево полезно помнить два режима:
1. `AUTO` — стандартное поведение, Hibernate может делать `flush` перед запросом или на `commit()`;
2. `COMMIT` — `flush` в основном откладывается до завершения транзакции.

С практической точки зрения это важно потому, что SQL может уйти в БД раньше, чем разработчик ожидает, хотя сама транзакция ещё не завершена.

## open-in-view
Если true (по умолчанию), то сессия Hibernate держится открытой все время обработки HTTP-запроса, включая этап создания представления (View) - JSON-ресурса и HTML-странице. Это делает возможным ленивую загрузку данных в слое представления после коммита транзакции в слое бизнес-логики. 
Например, мы запрашиваем из БД сущность Article. Статья должна быть отображена вместе с комментариями. OSIV (Open session in View) позволяет при рендеринге HTML просто вызвать метод сущности getComments(), и комментарии будут загружены отдельным запросом. При отключенном режиме OSIV мы получим LazyInitializationException, так как сессия уже закрыта, и сущность Article больше не управляется Hibernate.

Плюсы:
1. Обратная совместимость;
2. Если отключить OSIV, новичкам может быть непонятно, почему не работает такая интуитивно ожидаемая вещь, как получение коллекции связанных элементов при обращении к методу сущности. Вместо этого пользователь получит LazyInitializationException, это замедлит его путь к работающему приложению;
3. OSIV позволяет увеличить простоту кода, удобство и скорость разработки. 

Минусы:
1. Запросы к БД без транзакции работают в режиме авто-коммита, сильно ее нагружая;
2. Долгие соединения с БД опять же увеличивают нагрузку на нее и уменьшают пропускную способность.

OSIV=true позволяет LAZY-загрузку во время сериализации/рендеринга, **но не означает одну DB transaction на весь HTTP-запрос**. Риски: скрытые SQL из view/Jackson, N+1, неожиданная нагрузка и сложнее контролируемые транзакционные границы. Выключение OSIV не означает «сделать все associations EAGER» — нужно проектировать явный read model/fetch plan.

## Hibernate Extended
### Жизненный цикл сущности
Состояние | Что это такое | Пример
-- | -- | --
new/transient | Только созданный объект, не отслеживается Hibernate | User user = new User("email");
managed | Сущность находится под контролем Persistence Context (EntityManager) | em.persist(user); → Hibernate начинает отслеживать изменения
detached | Сущность вне контекста, Hibernate её больше не отслеживает | После em.detach(user) или после завершения транзакции
removed | Сущность помечена как удалённая, будет удалена при flush() | em.remove(user);

### Dirty Checking
Это мехнизм, с помощью которого Hibernate автоматически определяет, были ли изменены поля у managed-сущности, и если да, то генерирует нужные запросы к БД при `flush()` (синхронизацией изменений с БД) или `commit()` (завершение транзакции). Таким образом нет необходимости писать вручную `save()` или `update()`.

```java
User user = em.find(User.class, 1L); // managed
user.setEmail("new@email.com");     // dirty change

// Hibernate сам выполнит UPDATE при flush/commit
em.flush();
```

**dirty checking** может не привести к автоматическому попадению измененной сущности в БД по следующим причинам:
- Например, сущность была загружена в одной сессии, потом сессия закрылась, объект изменили уже вне persistence context (сущность detached);
- Сущность вообще не managed (например, это новый объект, который не был persist или save) и не находится в текущем контексте;
- контекст был очищен при помощи `entityManager.clear()` или `entityManager.detach(entity)` до `flush()`;
- транзакция откатилась,

### Ключевые методы в EntityManager / Hibernate API
Стоит отметить, что persist обычно использует для новой сущности, которой нет в БД, а merge чаще используют для detached сущности.
1. `persist(Object entity)`
- добавляет новую сущность в контекст (состояние managed);
- вызывает INSERT при flush.
```java
User user = new User("email");
em.persist(user); // user теперь managed
```
2. `merge(Object entity)`
- возвращает managed-копию переданной сущности, при этом сам объект не становится managed (managed - только возвращенный объект);
- используется для detached-сущностей;
- не синхронизирует данные с базой — значения полей из переданного объекта затирают то, что в БД;
- если данные в базе изменились параллельно, они будут **перезаписаны устаревшими значениями** из detached-объекта, т.е. Hibernate не сверяет данные с базой — он просто заливает то, что было в объекте.
```java
User detached = new User(...);
detached.setId(1L); // из базы

User managed = em.merge(detached);
```
3. `flush()`
- принудительно синхронизирует изменения с базой (но не закрывает транзакцию);
- вызывает INSERT, UPDATE, DELETE, если нужно.
```java
em.flush(); // Все накопленные изменения идут в БД
```
4. `refresh(Object entity)`
- перезагружает сущность из базы, отменяя все несохранённые изменения
```java
user.setName("temporary name");
em.refresh(user); // вернёт имя как в БД
```
5. `detach(Object entity)`
- убирает сущность из контекста
- больше не отслеживается Hibernate
```java
em.detach(user); // теперь detached
```
6. `remove(Object entity)`
- помечает сущность как "удалённую"
- будет выполнен DELETE при flush()
```java
em.remove(user); // mark for deletion
```

#### Пример
```java
// NEW
User user = new User("test");

// MANAGED
em.persist(user); // теперь под контролем

user.setName("changed"); // Hibernate зафиксирует это изменение

em.flush(); // будет INSERT (с dirty field)

em.detach(user); // теперь DETACHED

user.setName("again"); // не отслеживается

User merged = em.merge(user); // вернёт managed копию

em.remove(merged); // будет DELETE при flush
```

### Кэш
#### 1st-level cache (обязательный)
Персистентный контекст Hibernate (EntityManager), все сущности, которые читаются/пишутся в рамках одного EntityManager, автоматически попадают в кэш. Таким образом, все сущности с одинаковым id внутри одной транзакции загружаются из памяти, а не из БД повторно
```java
User u1 = em.find(User.class, 1L);
User u2 = em.find(User.class, 1L); // не будет SQL — вернётся из кэша
```
Это встроено по умолчанию. Работает в рамках одного контекста/транзакции.

#### 2nd-level cache (опциональный)
Глобальный кэш на уровне SessionFactory, между сессиями, он кэширует сущности и может использовать Redis, Ehcache, Caffeine и т.д.

1. **Entity**
```java
@Entity
@org.hibernate.annotations.Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
public class User {
   ...
}
```
2. **application.yml**
```yml
spring:
  jpa:
    properties:
      hibernate:
        cache.use_second_level_cache: true
        cache.region.factory_class: org.redisson.hibernate.RedissonRegionFactory
        redisson.config: classpath:redisson.yaml
```
3. **redisson.yaml**
```yaml
singleServerConfig:
  address: "redis://localhost:6379"
```
4. **Пример**
```java
// Первый вызов — пойдёт в базу
User user1 = entityManager.find(User.class, 1L);

// Второй вызов — будет извлечён из Redis (если между ними завершилась сессия)
User user2 = entityManager.find(User.class, 1L);
```

##### Режимы кэширования
Режим | Что делает
-- | --
READ_ONLY | Только чтение (immutable сущности)
READ_WRITE | Стандартный режим с безопасностью и блокировками
NONSTRICT_READ_WRITE | Быстрее, но может быть неактуальные данные
TRANSACTIONAL | Полная согласованность (требует JTA)

## `LazyInitializationException`
Возникает, когда ленивая ассоциация читается вне активного persistence context.

```java
Order order = orderRepository.findById(id).orElseThrow();
return order.getItems().size();
```

Если доступ к `items` произойдёт после закрытия сессии, будет выброшено исключение.

Для решения обычно используются **следующие подходы**:
- получить нужные данные внутри транзакции;
- использовать `JOIN FETCH`;
- использовать `EntityGraph`;
- использовать DTO projection.

Однако, обычно не рекомендуется следующее:
- включать `FetchType.EAGER` для всех связей;
- считать OSIV универсальным решением.

При `spring.jpa.open-in-view=false` Hibernate Session/EntityManager не держится открытым специально до конца HTTP request. Если `@OneToMany(fetch = LAZY)` не инициализирована, а Jackson, JSP или шаблон попробует получить `order.getItems()` **после закрытия persistence context**, возникнет `LazyInitializationException`.

**Важная ловушка:** `@Transactional` только на repository/service method сама по себе НЕ гарантирует, что LAZY-коллекция доступна при последующей JSON-сериализации: транзакция/контекст закончились при выходе из метода. Repository `findAll()` не обязан заранее загрузить `items`.

Предпочтительный вариант для REST: **внутри сервисной транзакции загрузить необходимые associations и собрать DTO**, затем отдать DTO контроллеру:

```java
@Service
@RequiredArgsConstructor
class OrderService {
    private final OrderRepository repository;

    @Transactional(readOnly = true)
    public List<OrderDto> findOrders() {
        return repository.findAllWithItems().stream()
            .map(o -> new OrderDto(o.getId(),
                o.getItems().stream().map(OrderItemDto::from).toList()))
            .toList();
    }
}
```

`findAllWithItems()` здесь условный repository method с явно выбранным fetch plan (`JOIN FETCH` / `@EntityGraph`, по потребности). Для больших наборов данных не забывать про paging и размер коллекций.

### Entity → DTO в сервисном слое

**Не возвращать JPA entity напрямую из REST Controller как стандартный read model.** Контроллеру отдавать DTO, собранный в service layer, пока открыта нужная транзакция / persistence context. Маппер может быть ручным, MapStruct или другим — принцип важнее библиотеки.

```java
@Service
@RequiredArgsConstructor
class OrderService {
    private final OrderRepository repository;
    private final OrderMapper orderMapper; // например, MapStruct

    @Transactional(readOnly = true)
    public List<OrderDto> getOrders() {
        return repository.findAllWithItems().stream()
            .map(orderMapper::toDto) // тут допустим доступ к LAZY-полям
            .toList();
    }
}

@RestController
@RequiredArgsConstructor
class OrderController {
    private final OrderService service;

    @GetMapping("/orders")
    public List<OrderDto> getOrders() {
        return service.getOrders(); // Jackson сериализует DTO, не entity
    }
}
```

**Ключевой нюанс:** само наличие MapStruct/mapper **не решает** `LazyInitializationException` или N+1, если mapper вызван уже после закрытия Session либо если каждая association загружается отдельным SQL. Нужно *вместе* выбрать подходящий fetch plan / DTO projection, провести mapping внутри сервисной транзакции и контролировать количество SQL. `@Transactional` на сервисе не продлевает транзакцию до JSON-сериализации в контроллере. Для pageable list особенно внимательно выбирать fetch plan, чтобы `JOIN FETCH` коллекции не породил in-memory pagination.

## Использование `EAGER` 
По умолчанию связи рекомендуется держать `LAZY`, а форму выборки задавать запросом.
`FetchType.EAGER` хоть и кажется простым решением, но на практике часто приводит к следующим эффектам:
- лишние join;
- тяжёлые графы объектов;
- скрытый N+1;
- непредсказуемый SQL.

## Optimistic locking
Оптимистическая блокировка используется, если конфликты редки и блокировать строку заранее не требуется.

```java
@Entity
public class Account {
    @Id
    private Long id;

    @Version
    private Long version;

    private BigDecimal balance;
}
```

Hibernate добавит `version` в `WHERE` части `UPDATE`. Если строка уже была изменена другой транзакцией, будет выброшено `OptimisticLockException`.
Обычно это выглядит как `update ... where id = ? and version = ?`. Если обновлено `0` строк, Hibernate понимает, что состояние уже изменилось конкурентно.

Подход подходит для следующих случаев:
- обычный CRUD;
- редкие конфликты обновления;
- сценарии, в которых допустим повтор операции.

## Pessimistic locking
Пессимистическая блокировка используется, если конфликтов много или операция критична к race condition.

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select a from Account a where a.id = :id")
Optional<Account> findForUpdate(Long id);
```

Этот режим ближе к `SELECT FOR UPDATE` на уровне SQL.
Ограничение состоит в том, что пессимистические блокировки увеличивают время удержания row lock, могут снижать пропускную способность и повышают риск lock wait timeout или deadlock при неудачном порядке доступа к строкам.

Подход особенно уместен для следующих сценариев:
- деньги;
- лимиты;
- резервы;
- логика вида `прочитал -> проверил -> изменил`.

## Lost update в сценарии load modify flush
Типичный сценарий JPA состоит из следующих шагов:
1. сущность загружается;
2. поля меняются в памяти;
3. Hibernate выполняет `UPDATE` при `flush()`.

Если две транзакции читают одно и то же состояние и потом сохраняют изменения, возможно lost update. `@Transactional` сам по себе не защищает от этого.

Основные способы защиты:
- `@Version`;
- pessimistic lock;
- корректный уровень изоляции и явный locking там, где это требуется.

-----

### Оценка

**Балл:** 8/10
**Уровень:** Senior- / Senior
**Вердикт:** хороший ответ. Ты правильно объяснил `LazyInitializationException`, смысл Open Session in View и почему это спорный подход. Есть несколько неточностей в формулировках, но по сути ты ответил сильно.

### Что хорошо

Ты правильно сказал:

* `LazyInitializationException` возможен, если `customer` lazy и Hibernate session уже закрыта;
* без внешнего `@Transactional` `findById()` может отработать в короткой транзакции, после чего entity станет detached;
* при обращении к `invoice.getCustomer().getName()` Hibernate уже не сможет догрузить `customer`;
* Open Session in View держит Hibernate session открытой дольше, включая web/view layer;
* это удобно для разработки, но опасно для production;
* OSIV может приводить к дополнительным запросам уже вне нормальной бизнес-транзакции;
* лучше не использовать OSIV как универсальное решение;
* простой фикс — добавить `@Transactional(readOnly = true)` на service-метод.

### Уточнения

Не “во время всего SQL-запроса”, а **во время всего HTTP request**.

Open Session in View означает примерно:

```text
HTTP request начался
  -> открыли Hibernate Session / EntityManager
  -> controller
  -> service
  -> repository
  -> view rendering / JSON serialization
HTTP request закончился
  -> закрыли Session
```

То есть lazy association может догрузиться даже в controller/view/serializer-слое.

И ещё момент: `@Transactional(readOnly = true)` — нормальное исправление, но не всегда лучшее. Оно решает проблему с открытым persistence context внутри service-метода:

```java
@Transactional(readOnly = true)
public InvoiceDto getInvoice(UUID id) {
    Invoice invoice = invoiceRepository.findById(id).orElseThrow();

    return new InvoiceDto(
        invoice.getId(),
        invoice.getCustomer().getName()
    );
}
```

Но если ты заранее знаешь, что нужен `customer`, лучше явно загрузить его:

```java
@Query("""
    select i
    from Invoice i
    join fetch i.customer
    where i.id = :id
""")
Optional<Invoice> findByIdWithCustomer(UUID id);
```

Или сразу DTO projection:

```java
@Query("""
    select new com.company.InvoiceDto(i.id, c.name)
    from Invoice i
    join i.customer c
    where i.id = :id
""")
Optional<InvoiceDto> findDtoById(UUID id);
```

Для read API projection часто лучше, потому что не тащит лишний entity graph.

### Как ответить сильнее

На интервью можно сказать так:

> Да, здесь может быть `LazyInitializationException`, если OSIV выключен и метод не выполняется внутри внешней транзакции. `findById()` загрузит `Invoice`, но `customer` останется lazy proxy. После выхода из repository-метода persistence context может закрыться, entity станет detached. Когда мы потом вызовем `invoice.getCustomer().getName()`, Hibernate попытается lazy-load association, но session уже закрыта, поэтому получим `LazyInitializationException`.
>
> Open Session in View решает это тем, что держит session открытой до конца HTTP request, поэтому lazy loading может происходить даже во время JSON-сериализации или рендеринга view. Но это спорно: запросы в БД начинают появляться вне service layer, сложнее контролировать SQL, легко получить N+1, дольше удерживаются ресурсы, а границы транзакций становятся менее очевидными.
>
> Я бы исправлял не включением OSIV, а явной загрузкой нужных данных в service/repository layer: `@Transactional(readOnly = true)`, `JOIN FETCH`, `@EntityGraph` или DTO projection. Для API, где нужен только `invoiceId` и `customerName`, я бы скорее выбрал DTO projection.

### Что подтянуть

* `LazyInitializationException`;
* `Open Session in View`;
* lazy proxy;
* detached entity;
* service-layer transaction boundary;
* `JOIN FETCH` vs DTO projection;
* почему JSON-сериализация entity — плохая идея.

### Следующий вопрос: Hibernate optimistic locking

Есть entity:

```java
@Entity
public class Invoice {

    @Id
    private UUID id;

    private BigDecimal amount;

    private InvoiceStatus status;

    @Version
    private Long version;
}
```

Два пользователя одновременно открыли один и тот же invoice со статусом `NEW`.

Пользователь A меняет статус на `PAID`.
Пользователь B почти одновременно меняет amount.

Оба сохраняют изменения.

Вопросы:

1. Что делает `@Version`?
2. Что произойдёт при конкурентном обновлении?
3. Какой SQL примерно сгенерирует Hibernate?
4. Как правильно обработать ошибку optimistic locking в API?


-----

### Оценка

**Балл:** 7/10
**Уровень:** Strong Middle / Senior-
**Вердикт:** ты правильно понял идею `@Version` и optimistic locking: Hibernate добавляет проверку версии в `UPDATE`, и если строка уже изменилась, будет exception. Но ответу не хватило точного SQL, обработки HTTP-статуса и аккуратности в выборе pessimistic locking “для денег”.

### Что хорошо

Ты правильно сказал:

* `@Version` используется для optimistic locking;
* при update Hibernate проверяет версию;
* если другая транзакция уже обновила строку, будет `OptimisticLockException`;
* optimistic locking хорошо подходит, когда конфликты редкие;
* pessimistic locking может быть вариантом, если конфликты частые или надо жёстко сериализовать доступ;
* в API надо вернуть понятное сообщение пользователю.

### Что уточнить

`@Version` не просто “добавляет версию в части при апдейте”, а делает примерно так:

```sql
update invoice
set amount = ?,
    status = ?,
    version = version + 1
where id = ?
  and version = ?
```

Если пользователь A прочитал invoice с `version = 1`, он обновит:

```sql
update invoice
set status = 'PAID',
    version = 2
where id = '...'
  and version = 1;
```

Успешно: обновлена 1 строка.

Пользователь B тоже читал старую версию `version = 1`. Он пытается обновить:

```sql
update invoice
set amount = 1000,
    version = 2
where id = '...'
  and version = 1;
```

Но в БД уже `version = 2`, поэтому `updated rows = 0`. Hibernate понимает, что entity была конкурентно изменена, и бросает optimistic locking exception.

### Важный нюанс про “деньги”

Ты сказал:

> В данном случае дело в деньгах, поэтому я бы делал пессимистичную.

Это не всегда так. Деньги сами по себе не означают “нужен pessimistic lock”.

Senior-ответ лучше такой:

> Если это редактирование invoice в UI, где конфликты редкие, optimistic locking обычно нормальный выбор. Он не держит блокировки долго и хорошо масштабируется.
> Если это операция списания денег, изменение баланса или критичная последовательность операций, где нельзя даже временно допускать гонки, я бы смотрел на модель: row-level lock через `SELECT FOR UPDATE`, атомарный `UPDATE ... WHERE balance >= amount`, отдельный ledger, идемпотентность и транзакционные ограничения. Pessimistic lock — один из вариантов, но не автоматический ответ на всё, что связано с деньгами.

Для финансов часто лучше не “перезаписывать баланс”, а вести ledger/проводки и защищать операции идемпотентностью и constraints.

### Как обработать в API

Обычно варианты:

#### 1. `409 Conflict`

Если пользователь редактировал старую версию ресурса:

```http
409 Conflict
```

Тело:

```json
{
  "code": "INVOICE_CONCURRENTLY_MODIFIED",
  "message": "Invoice was changed by another user. Please reload and try again."
}
```

Это хорошо для UI: пользователь должен перечитать актуальное состояние.

#### 2. Retry

Для технических фоновых операций можно сделать retry, но осторожно. Нельзя просто blindly retry для пользовательского изменения, иначе можно затереть чужие данные.

Например:

* для идемпотентной технической операции retry допустим;
* для ручного редактирования лучше вернуть `409 Conflict`;
* для бизнес-операции нужно заново перечитать состояние и проверить правила.

### Как ответить сильнее

> `@Version` добавляет optimistic locking. Hibernate хранит версию entity и при update добавляет её в `WHERE`: `where id = ? and version = ?`, а саму версию увеличивает. Если другая транзакция уже обновила эту строку, версия в БД изменилась, update затронет 0 строк, и Hibernate бросит `OptimisticLockException` / `ObjectOptimisticLockingFailureException`.
>
> В примере оба пользователя прочитали invoice с одной версией. Первый commit пройдёт и увеличит version. Второй при commit получит optimistic lock exception, потому что пытается обновить старую версию.
>
> В API я бы для пользовательского редактирования вернул `409 Conflict` с понятным сообщением: ресурс был изменён, перечитайте данные и повторите действие. Для технических идемпотентных операций можно рассмотреть retry после повторного чтения.
>
> Pessimistic locking я бы выбирал не просто потому, что “деньги”, а если реально нужны сериализация доступа и блокировка строки на время транзакции. У него есть цена: ожидания, deadlocks, снижение throughput.

### Следующий вопрос: pessimistic locking

Есть метод:

```java
@Transactional
public void payInvoice(UUID invoiceId) {
    Invoice invoice = invoiceRepository.findById(invoiceId).orElseThrow();

    if (invoice.getStatus() == InvoiceStatus.PAID) {
        return;
    }

    invoice.setStatus(InvoiceStatus.PAID);
}
```

Два запроса одновременно вызывают `payInvoice()` для одного invoice.

Вопросы:

1. Какая race condition здесь возможна?
2. Как исправить через pessimistic locking в JPA?
3. Какой SQL примерно будет под капотом в PostgreSQL?
4. Какие минусы у pessimistic locking в production?

----

### Оценка

**Балл:** 7.5/10
**Уровень:** Strong Middle / Senior-
**Вердикт:** ответ хороший. Ты правильно описал race condition, правильно предложил `@Lock(PESSIMISTIC_WRITE)` / `SELECT FOR UPDATE`, и хорошо назвал production-минусы. До Senior не хватило нюанса: даже если сейчас метод “просто ставит PAID”, обычно рядом есть side effects, и именно они делают гонку опасной.

### Что хорошо

Ты правильно сказал:

* оба запроса могут одновременно прочитать invoice со статусом `NEW`;
* оба пройдут проверку `if status == PAID`;
* оба могут попытаться пометить invoice как `PAID`;
* для блокировки можно сделать метод `findByIdForUpdate`;
* в JPA можно использовать `@Lock(LockModeType.PESSIMISTIC_WRITE)`;
* под капотом это примерно `SELECT ... FOR UPDATE`;
* минусы: ожидание блокировок, снижение throughput, lock timeout, deadlocks.

### Важный production-нюанс

Ты верно заметил:

> Если метод только ставит `PAID`, то вроде бы ничего страшного.

Да, если операция строго идемпотентная и side effects нет, двойное выставление `PAID` может быть не проблемой.

Но в реальной системе рядом часто есть:

```java
if (invoice.getStatus() != PAID) {
    invoice.setStatus(PAID);
    paymentProvider.charge(...);
    kafkaTemplate.send(...);
    receiptRepository.save(...);
}
```

И тогда race condition уже опасна:

```text
1. Request A прочитал NEW
2. Request B прочитал NEW
3. A списал деньги / отправил событие / создал receipt
4. B тоже списал деньги / отправил событие / создал receipt
```

То есть проблема не только в финальном статусе, а в **двойном выполнении side effects**.

### Как сделать pessimistic locking

В репозитории:

```java
public interface InvoiceRepository extends JpaRepository<Invoice, UUID> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select i from Invoice i where i.id = :id")
    Optional<Invoice> findByIdForUpdate(@Param("id") UUID id);
}
```

В сервисе:

```java
@Transactional
public void payInvoice(UUID invoiceId) {
    Invoice invoice = invoiceRepository.findByIdForUpdate(invoiceId)
        .orElseThrow();

    if (invoice.getStatus() == InvoiceStatus.PAID) {
        return;
    }

    invoice.setStatus(InvoiceStatus.PAID);
}
```

В PostgreSQL это примерно:

```sql
select *
from invoice
where id = ?
for update;
```

Первый запрос возьмёт row-level lock. Второй запрос на тот же invoice будет ждать, пока первая транзакция завершится. После этого он перечитает строку и увидит уже `PAID`.

### Что ещё можно сделать кроме pessimistic lock

Для такого простого кейса иногда лучше атомарный conditional update:

```sql
update invoice
set status = 'PAID'
where id = :id
  and status <> 'PAID';
```

И проверить количество обновлённых строк.

Если `updated rows = 1`, значит именно этот запрос перевёл invoice в `PAID` и может делать дальнейшие действия.

Если `updated rows = 0`, значит invoice уже был оплачен или не найден.

В Spring Data:

```java
@Modifying
@Query("""
    update Invoice i
    set i.status = 'PAID'
    where i.id = :id
      and i.status <> 'PAID'
""")
int markPaidIfNotPaid(@Param("id") UUID id);
```

Но если после этого есть сложная логика, чтение связанных данных и side effects, надо аккуратно проектировать транзакцию, outbox и идемпотентность.

### Как ответить сильнее

> Здесь race condition в том, что два запроса могут одновременно прочитать invoice в статусе `NEW`, оба пройти проверку и оба выполнить бизнес-действия. Если метод только выставляет статус, это может быть не страшно, но если рядом есть списание денег, создание receipt или отправка события, можно получить двойной side effect.
>
> Один вариант исправления — pessimistic locking: в репозитории сделать метод с `@Lock(PESSIMISTIC_WRITE)`, который под PostgreSQL даст `SELECT ... FOR UPDATE`. Тогда первый поток заблокирует строку до конца транзакции, а второй будет ждать и после разблокировки увидит уже обновлённый статус.
>
> Минусы pessimistic locking: блокировки держатся до commit, падает throughput, появляются lock waits, возможны deadlocks и timeouts. Поэтому для простых переходов статуса иногда лучше атомарный `UPDATE ... WHERE status <> 'PAID'` с проверкой affected rows, а для side effects — outbox и идемпотентность.

### Следующий вопрос: JPA каскады и orphanRemoval

Есть entity:

```java
@Entity
public class Order {

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();
}
```

```java
@Entity
public class OrderItem {

    @ManyToOne
    private Order order;
}
```

Вопросы:

1. Что делает `cascade = CascadeType.ALL`?
2. Что делает `orphanRemoval = true`?
3. В чём разница между `orphanRemoval = true` и `CascadeType.REMOVE`?
4. Какие production-проблемы можно получить, если неаккуратно использовать каскады?

----

### Оценка

**Балл:** 7/10
**Уровень:** Strong Middle / Senior-
**Вердикт:** смысл ты понял правильно: `cascade` распространяет операции на дочерние entity, `orphanRemoval` удаляет “сирот”, а неосторожные каскады могут снести лишние данные. До Senior не хватило точности по `CascadeType.ALL`, owning side и конкретной разнице `orphanRemoval` vs `CascadeType.REMOVE`.

### Что хорошо

Ты правильно сказал:

* cascade управляет тем, что делать с дочерними объектами при операциях над родителем;
* `CascadeType.REMOVE` удаляет child при удалении parent;
* `orphanRemoval = true` удаляет child, если он больше не принадлежит parent;
* неосторожные каскады могут привести к массовому удалению данных.

### Уточнение по `CascadeType.ALL`

`CascadeType.ALL` — это не только удаление. Это набор каскадов:

```java
PERSIST
MERGE
REMOVE
REFRESH
DETACH
```

То есть если мы сохраняем `Order`, Hibernate может сохранить новые `OrderItem`; если merge’им detached `Order`, может merge’ить items; если удаляем `Order`, может удалить items. В JPA `cascade` и `orphanRemoval` являются настройками связи `@OneToMany`; `orphanRemoval` применяется к элементам коллекции, когда они перестают быть связаны с parent. ([Jakarta EE][1])

### `orphanRemoval = true`

Пример:

```java
@Transactional
public void removeItem(UUID orderId, UUID itemId) {
    Order order = orderRepository.findById(orderId).orElseThrow();

    OrderItem item = order.getItems().stream()
        .filter(i -> i.getId().equals(itemId))
        .findFirst()
        .orElseThrow();

    order.getItems().remove(item);
    item.setOrder(null);
}
```

Если `orphanRemoval = true`, то при flush Hibernate поймёт: `OrderItem` больше не находится в коллекции parent’а, значит это orphan, и его надо удалить из БД.

То есть `orphanRemoval` срабатывает **не только при удалении parent**, а при удалении child из relationship.

### `CascadeType.REMOVE` vs `orphanRemoval`

Разница такая:

```java
cascade = CascadeType.REMOVE
```

означает:

> Если удаляем parent, удалить и children.

Например:

```java
entityManager.remove(order);
```

Тогда удалятся и `OrderItem`.

А:

```java
orphanRemoval = true
```

означает:

> Если child убрали из parent collection, удалить child из БД.

Например:

```java
order.getItems().remove(item);
```

Hibernate User Guide тоже формулирует `CascadeType.REMOVE` как удаление child entity вместе с parent. ([docs.hibernate.org][2])

### Важный нюанс: owning side

У тебя связь bidirectional:

```java
@OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
private List<OrderItem> items = new ArrayList<>();
```

```java
@ManyToOne
private Order order;
```

Здесь owning side — `OrderItem.order`, потому что `mappedBy = "order"` стоит на стороне `Order`.

Поэтому в коде лучше поддерживать обе стороны связи через helper-методы:

```java
@Entity
public class Order {

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();

    public void addItem(OrderItem item) {
        items.add(item);
        item.setOrder(this);
    }

    public void removeItem(OrderItem item) {
        items.remove(item);
        item.setOrder(null);
    }
}
```

Если менять только одну сторону связи, можно получить неожиданное поведение, особенно в рамках текущего persistence context.

### Production-проблемы

Ты очень правильно сказал про риск “почистить полбазы”. Конкретнее:

1. **Каскады на `ManyToMany` опасны.**
   Если поставить `CascadeType.REMOVE` между, например, `User` и `Role`, удаление одного user может попытаться удалить shared role, которая нужна другим users.

2. **Большой graph deletion.**
   Удаление одного parent может привести к огромному числу `DELETE` по child-таблицам, долгим транзакциям, lock’ам и deadlock’ам.

3. **Неожиданные merge/persist cascade.**
   `CascadeType.ALL` может сохранить или merge’ить большой граф объектов, хотя ты хотел изменить только parent.

4. **Проблемы с audit/history.**
   Для финансовых/юридически значимых данных физическое удаление child через orphan removal может быть недопустимо. Нужен soft delete, archive или status.

5. **Производительность.**
   Hibernate может генерировать много отдельных SQL-запросов вместо bulk operation.

### Как ответить сильнее

> `CascadeType.ALL` означает, что операции `persist`, `merge`, `remove`, `refresh`, `detach` будут распространяться от `Order` к `OrderItem`. Например, при сохранении order могут сохраниться новые items, а при удалении order удалятся его items.
>
> `orphanRemoval = true` — это отдельная настройка жизненного цикла child entity. Если `OrderItem` убрали из коллекции `order.items`, Hibernate считает его orphan и удаляет из БД при flush.
>
> Разница такая: `CascadeType.REMOVE` работает, когда удаляется parent. `orphanRemoval` работает, когда child отсоединяется от parent relationship.
>
> В production я бы осторожно использовал `CascadeType.ALL`. Он нормален для composition, где child не имеет смысла без parent, например `Order -> OrderItem`. Но опасен для shared associations, особенно `ManyToMany`, потому что можно случайно удалить общие данные или большой граф entity.

### Следующий вопрос: PostgreSQL isolation levels

Переходим к PostgreSQL, это прямо важно по вакансии.

Объясни:

**Какие аномалии возможны на уровне изоляции `READ COMMITTED` в PostgreSQL?**

И пример:

```text
Transaction A:
1. select balance from account where id = 1;
2. ...
3. select balance from account where id = 1;

Transaction B между этими select:
1. update account set balance = balance - 100 where id = 1;
2. commit;
```

Что увидит Transaction A при втором `select` на `READ COMMITTED`?

[1]: https://jakarta.ee/specifications/persistence/3.1/apidocs/jakarta.persistence/jakarta/persistence/onetomany?utm_source=chatgpt.com "OneToMany (Jakarta Persistence API documentation)"
[2]: https://docs.hibernate.org/orm/6.6/userguide/html_single/?utm_source=chatgpt.com "Hibernate ORM User Guide"
