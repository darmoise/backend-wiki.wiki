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
- Entity Graph - декларативный способ сказать Hibernate: "При выполнении этого запроса подгрузи ассоциацию customer сразу, в одном SQL-запросе, а не лениво";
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

## Transactional
Spring ищет бин `TransactionManager`. Если он есть — подключает автоматически. Если нет — нужно указать явно через `transactionManager` атрибут.

Важно понимать, что в типичном Spring приложении `@Transactional` обычно работает через proxy. Это означает следующее:
1. Аннотация применяется при вызове метода через Spring proxy, а не при прямом вызове `this.someMethod()` внутри того же класса;
2. Внутренний self-invocation обычно обходит proxy, поэтому транзакция с новыми параметрами может не стартовать;
3. В классическом proxy based подходе особенно надёжно рассчитывать на public методы Spring бина.

Именно из-за этого иногда используют self-injection, вынос транзакционного метода в отдельный бин или получают текущий proxy явным образом.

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
- **`rollbackFor`** (default: `{}`) — типы исключений на которые делать rollback (дополнительно к RuntimeException);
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

- **`READ_UNCOMMITTED`** — самый низкий уровень. Транзакция видит незакоммиченные изменения других транзакций.
```java
@Transactional(isolation = Isolation.READ_UNCOMMITTED)
```

| Dirty Read | Non-Repeatable Read | Phantom Read |
|---|---|---|
| возможен | возможен | возможен |

**Использовать:** практически никогда. Только если критична максимальная скорость и допустима грязь в данных (например, приблизительная статистика).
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
| Уровень | Dirty Read | Non-Repeatable Read | Phantom Read | Производительность |
|---|---|---|---|---|
| READ_UNCOMMITTED | возможен | возможен | возможен | максимальная |
| READ_COMMITTED | [НЕТ] | возможен | возможен | высокая |
| REPEATABLE_READ | [НЕТ] | [НЕТ] | возможен | средняя |
| SERIALIZABLE | [НЕТ] | [НЕТ] | [НЕТ] | низкая |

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

#### Rollback: checked vs unchecked
По умолчанию откат происходит **только на `RuntimeException` и `Error`**. На checked exceptions — коммит:
```java
@Transactional
public void createUser(User user) throws IOException {
    userRepository.save(user);
    throw new IOException();       // checked -> COMMIT => данные сохранятся
}

@Transactional
public void createUser(User user) {
    userRepository.save(user);
    throw new IllegalStateException(); // unchecked -> ROLLBACK ✅
}
```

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