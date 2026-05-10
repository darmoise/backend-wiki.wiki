# MyBatis
Популярный Java-фреймворк для работы с базой данных, который предоставляет гибкий способ маппинга SQL-запросов к Java-объектам, что позволяет:
- получить полный контроль над SQL-запросами;
- не разбираться с ленивой загрузкой, кэшами, состояниями сущностей, как в Hibernate;
- делать быстрый и тонкий доступ к базе без магии ORM.

## Пример
1. **Интерфейс**
```java
public interface UserMapper {
    User findById(Long id);
}
```
2. **XML-маппинг**
```xml
<mapper namespace="com.example.UserMapper">
  <select id="findById" parameterType="long" resultType="User">
    SELECT * FROM users WHERE id = #{id}
  </select>
</mapper>
```
3. **Вариант с аннотацией**:
```java
@Mapper
public interface UserMapper {
    @Select("SELECT * FROM users WHERE id = #{id}")
    User findById(Long id);
}
```

## Преимущества MyBatis
Плюс | Комментарий
-- | --
Полный контроль над SQL | Ты сам пишешь запросы → предсказуемость и точность
Лёгкий, быстро работает | Нет тяжёлого ORM
Хорош для сложных JOIN'ов | Особенно в legacy схемах
Удобен для запросов к view, proc | Часто используется с Oracle / legacy БД

## Минусы по сравнению с JPA
Минус | Комментарий
-- | --
Больше кода руками | Нужно писать каждый SQL-запрос
Нет управления состоянием сущностей | Всё на тебе: апдейты, инсёрты, удаление
Нет автоматического кэширования | Всё нужно настраивать вручную
Нет миграций, как в Flyway | Но это не про сам MyBatis, а в целом подход

# jOOQ (Java Object Oriented Querying)
Библиотека для построения типобезопасных SQL-запросов на Java. В отличие от Hibernate, jOOQ не скрывает SQL — он его **моделирует** средствами языка.

## Ключевая идея
```java
// В Hibernate мы оперируем объектами, ORM генерирует SQL
List<User> users = em.createQuery("FROM User WHERE active = true", User.class).getResultList();

// А в jOOQ имеем дело с SQL, но типобезопасным
List<UserRecord> users = dsl
    .selectFrom(USER)
    .where(USER.ACTIVE.isTrue())
    .fetch();
```

В jOOQ таблицы, колонки и типы — это **Java-классы**, сгенерированные из схемы БД. Если переименовать колонку в БД и перегенерировать — проект не скомпилируется. Ошибка поймана на этапе компиляции, а не в рантайме.

## Когда выбирать jOOQ вместо Hibernate
| Ситуация | Hibernate | jOOQ |
|---|---|---|
| CRUD операции, простые запросы | ✅ | ✅ |
| Сложные JOIN'ы, подзапросы, оконные функции | ❌ неудобно | ✅ |
| Полный контроль над SQL | ❌ | ✅ |
| Нужен dirty checking, кэши, lazy loading | ✅ | ❌ |
| Работа с legacy схемой | ❌ | ✅ |
| Аналитические запросы (ClickHouse, отчёты) | ❌ | ✅ |
| Командный стандарт — "никакой магии ORM" | ❌ | ✅ |

## Подключение в Spring Boot
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jooq</artifactId>
</dependency>

<!-- Плагин для кодогенерации -->
<plugin>
    <groupId>org.jooq</groupId>
    <artifactId>jooq-codegen-maven</artifactId>
    <configuration>
        <jdbc>
            <driver>org.postgresql.Driver</driver>
            <url>jdbc:postgresql://localhost:5432/mydb</url>
            <user>postgres</user>
            <password>secret</password>
        </jdbc>
        <generator>
            <database>
                <name>org.jooq.meta.postgres.PostgresDatabase</name>
                <includes>.*</includes>
                <inputSchema>public</inputSchema>
            </database>
            <target>
                <packageName>com.example.generated</packageName>
                <directory>src/main/java</directory>
            </target>
        </generator>
    </configuration>
</plugin>
```

## Кодогенерация
jOOQ подключается к БД и генерирует Java-классы по реальной схеме. Запускается командой:
```bash
mvn jooq-codegen:generate
```

После генерации появляются классы:
```
com.example.generated/
  tables/
    Users.java          # класс таблицы — USER
    Posts.java          # класс таблицы — POST
  tables/records/
    UsersRecord.java    # строка таблицы users — умеет save(), delete()
    PostsRecord.java
  Keys.java             # первичные и внешние ключи
  Indexes.java          # индексы
```

```java
// Импорты сгенерированных классов
import static com.example.generated.Tables.USER;
import static com.example.generated.Tables.POST;
```

## DSLContext — точка входа
`DSLContext` — главный объект jOOQ, аналог `EntityManager` в Hibernate. Spring Boot автоматически создаёт его бин при наличии `DataSource`.
```java
@Service
@RequiredArgsConstructor
public class UserRepository {
    private final DSLContext dsl;   // Spring инжектирует автоматически
}
```

## SELECT запросы
### Выборка всех записей

```java
// Все пользователи
List<UsersRecord> users = dsl
    .selectFrom(USER)
    .fetch();

// Только активные
List<UsersRecord> active = dsl
    .selectFrom(USER)
    .where(USER.ACTIVE.isTrue())
    .fetch();
```

### Выборка конкретных колонок
```java
// Результат маппится в POJO
List<UserDto> dtos = dsl
    .select(USER.ID, USER.NAME, USER.EMAIL)
    .from(USER)
    .where(USER.ACTIVE.isTrue())
    .fetchInto(UserDto.class);   // jOOQ маппит по именам полей
```

### Поиск по id — один результат
```java
// fetchOne — бросает исключение если результатов > 1
UsersRecord user = dsl
    .selectFrom(USER)
    .where(USER.ID.eq(42L))
    .fetchOne();

// fetchOneInto — сразу в POJO
UserDto dto = dsl
    .selectFrom(USER)
    .where(USER.ID.eq(42L))
    .fetchOneInto(UserDto.class);

// fetchOptional — возвращает Optional
Optional<UsersRecord> optional = dsl
    .selectFrom(USER)
    .where(USER.ID.eq(42L))
    .fetchOptional();
```

### Условия (WHERE)
```java
dsl.selectFrom(USER)
    .where(
        USER.AGE.gt(18)                          // age > 18
        .and(USER.ACTIVE.isTrue())               // AND active = true
        .and(USER.NAME.like("%ivan%"))           // AND name LIKE '%ivan%'
        .and(USER.ROLE.in("ADMIN", "MODERATOR")) // AND role IN ('ADMIN', 'MODERATOR')
        .and(USER.DELETED_AT.isNull())           // AND deleted_at IS NULL
    )
    .fetch();
```

### ORDER BY, LIMIT, OFFSET
```java
List<UsersRecord> page = dsl
    .selectFrom(USER)
    .where(USER.ACTIVE.isTrue())
    .orderBy(USER.CREATED_AT.desc(), USER.NAME.asc())
    .limit(20)
    .offset(40)    // страница 3 (0-based: 0, 20, 40)
    .fetch();
```

### JOIN
```java
// INNER JOIN users и posts
List<Record> result = dsl
    .select(USER.NAME, POST.TITLE, POST.CREATED_AT)
    .from(USER)
    .join(POST).on(POST.AUTHOR_ID.eq(USER.ID))
    .where(USER.ACTIVE.isTrue())
    .orderBy(POST.CREATED_AT.desc())
    .fetch();

// LEFT JOIN — включая пользователей без постов
List<Record> result = dsl
    .select(USER.NAME, POST.TITLE)
    .from(USER)
    .leftJoin(POST).on(POST.AUTHOR_ID.eq(USER.ID))
    .fetch();

// Маппинг JOIN-результата в POJO
List<UserWithPostDto> dtos = dsl
    .select(USER.ID, USER.NAME, POST.TITLE)
    .from(USER)
    .join(POST).on(POST.AUTHOR_ID.eq(USER.ID))
    .fetchInto(UserWithPostDto.class);
```

### Агрегация и GROUP BY
```java
// Количество постов на пользователя
List<Record2<String, Integer>> result = dsl
    .select(USER.NAME, DSL.count(POST.ID).as("post_count"))
    .from(USER)
    .join(POST).on(POST.AUTHOR_ID.eq(USER.ID))
    .groupBy(USER.ID, USER.NAME)
    .having(DSL.count(POST.ID).gt(5))   // только у кого постов > 5
    .orderBy(DSL.count(POST.ID).desc())
    .fetch();

// Доступные агрегатные функции
DSL.count(POST.ID)          // COUNT
DSL.sum(ORDER.TOTAL)        // SUM
DSL.avg(ORDER.TOTAL)        // AVG
DSL.max(USER.CREATED_AT)    // MAX
DSL.min(USER.AGE)           // MIN
```

### Подзапросы
```java
// WHERE id IN (subquery)
dsl.selectFrom(USER)
    .where(USER.ID.in(
        dsl.select(POST.AUTHOR_ID)
           .from(POST)
           .where(POST.PUBLISHED.isTrue())
    ))
    .fetch();

// EXISTS
dsl.selectFrom(USER)
    .where(DSL.exists(
        dsl.selectOne()
           .from(POST)
           .where(POST.AUTHOR_ID.eq(USER.ID))
    ))
    .fetch();
```

### Оконные функции (Window Functions)
```java
// ROW_NUMBER — нумерация постов внутри каждого пользователя
dsl.select(
        POST.ID,
        POST.TITLE,
        POST.AUTHOR_ID,
        DSL.rowNumber()
            .over(DSL.partitionBy(POST.AUTHOR_ID)
                     .orderBy(POST.CREATED_AT.desc()))
            .as("row_num")
    )
    .from(POST)
    .fetch();

// RANK, DENSE_RANK, LAG, LEAD — аналогично через DSL
```

### CTE (Common Table Expressions)
```java
// WITH active_users AS (...) SELECT ...
CommonTableExpression<Record> activeUsers = DSL
    .name("active_users")
    .as(dsl.selectFrom(USER).where(USER.ACTIVE.isTrue()));

dsl.with(activeUsers)
   .select()
   .from(activeUsers)
   .join(POST).on(POST.AUTHOR_ID.eq(activeUsers.field(USER.ID)))
   .fetch();
```

## INSERT
```java
// Вариант 1 — через Record
UsersRecord newUser = dsl.newRecord(USER);
newUser.setName("Ivan");
newUser.setEmail("ivan@example.com");
newUser.setActive(true);
newUser.store();   // INSERT + автоматически заполняет ID после вставки

// Вариант 2 — через DSL (более явный)
dsl.insertInto(USER)
    .set(USER.NAME, "Ivan")
    .set(USER.EMAIL, "ivan@example.com")
    .set(USER.ACTIVE, true)
    .execute();

// Вариант 3 — с возвратом сгенерированного ID
Long id = dsl.insertInto(USER)
    .set(USER.NAME, "Ivan")
    .set(USER.EMAIL, "ivan@example.com")
    .returning(USER.ID)
    .fetchOne()
    .getId();

// INSERT ... ON CONFLICT DO NOTHING (upsert)
dsl.insertInto(USER)
    .set(USER.EMAIL, "ivan@example.com")
    .set(USER.NAME, "Ivan")
    .onConflict(USER.EMAIL)
    .doNothing()
    .execute();

// INSERT ... ON CONFLICT DO UPDATE (upsert с обновлением)
dsl.insertInto(USER)
    .set(USER.EMAIL, "ivan@example.com")
    .set(USER.NAME, "Ivan")
    .onConflict(USER.EMAIL)
    .doUpdate()
    .set(USER.NAME, "Ivan Updated")
    .execute();
```

## UPDATE
```java
// Обновить одно поле
dsl.update(USER)
    .set(USER.NAME, "Ivan Updated")
    .where(USER.ID.eq(42L))
    .execute();

// Обновить несколько полей
dsl.update(USER)
    .set(USER.NAME, "Ivan")
    .set(USER.ACTIVE, false)
    .set(USER.UPDATED_AT, LocalDateTime.now())
    .where(USER.ID.eq(42L))
    .execute();

// Через Record — удобно когда объект уже загружен
UsersRecord user = dsl.selectFrom(USER).where(USER.ID.eq(42L)).fetchOne();
user.setName("Ivan Updated");
user.store();   // UPDATE только изменённых полей
```

## DELETE
```java
dsl.deleteFrom(USER)
    .where(USER.ID.eq(42L))
    .execute();

// Мягкое удаление (soft delete) — обычно через UPDATE
dsl.update(USER)
    .set(USER.DELETED_AT, LocalDateTime.now())
    .where(USER.ID.eq(42L))
    .execute();
```

## Batch-операции
Когда нужно вставить/обновить много записей — батчинг значительно эффективнее отдельных запросов:
```java
// Batch INSERT
List<UsersRecord> records = users.stream()
    .map(u -> {
        UsersRecord r = dsl.newRecord(USER);
        r.setName(u.getName());
        r.setEmail(u.getEmail());
        return r;
    })
    .toList();

dsl.batchInsert(records).execute();

// Batch через bindValues — один PreparedStatement, много наборов параметров
dsl.batch(
    dsl.insertInto(USER, USER.NAME, USER.EMAIL)
       .values((String) null, (String) null)
)
.bind("Ivan", "ivan@example.com")
.bind("Petr", "petr@example.com")
.bind("Anna", "anna@example.com")
.execute();
```

## Транзакции
```java
// Вариант 1 — через Spring @Transactional (рекомендуется)
@Transactional
public void transferPoints(Long fromId, Long toId, int points) {
    dsl.update(USER)
        .set(USER.POINTS, USER.POINTS.minus(points))
        .where(USER.ID.eq(fromId))
        .execute();

    dsl.update(USER)
        .set(USER.POINTS, USER.POINTS.plus(points))
        .where(USER.ID.eq(toId))
        .execute();
}

// Вариант 2 — через jOOQ transactionResult
dsl.transactionResult(config -> {
    DSLContext tx = DSL.using(config);

    tx.update(USER)
        .set(USER.POINTS, USER.POINTS.minus(points))
        .where(USER.ID.eq(fromId))
        .execute();

    tx.update(USER)
        .set(USER.POINTS, USER.POINTS.plus(points))
        .where(USER.ID.eq(toId))
        .execute();

    return "ok";
});
```

## Маппинг результатов
```java
// В сгенерированный Record
UsersRecord record = dsl.selectFrom(USER).where(USER.ID.eq(1L)).fetchOne();

// В произвольный POJO (по именам полей через рефлексию)
UserDto dto = dsl.selectFrom(USER).where(USER.ID.eq(1L)).fetchOneInto(UserDto.class);

// В Map
Map<String, Object> map = dsl.selectFrom(USER).where(USER.ID.eq(1L)).fetchOneMap();

// В примитив
int count = dsl.fetchCount(USER, USER.ACTIVE.isTrue());

// Кастомный маппинг через лямбду
List<UserDto> dtos = dsl
    .selectFrom(USER)
    .fetch(r -> new UserDto(r.getId(), r.getName(), r.getEmail()));
```

## jOOQ vs Hibernate — когда что выбирать
| | Hibernate/JPA | jOOQ |
|---|---|---|
| **Философия** | Объектная модель, SQL генерируется | SQL как первый класс |
| **Простой CRUD** | ✅ меньше кода | ✅ чуть больше кода |
| **Сложные запросы** | ❌ JPQL/HQL ограничен | ✅ полный SQL |
| **Оконные функции** | ❌ нативный SQL строкой | ✅ типобезопасно |
| **Контроль над SQL** | ❌ | ✅ |
| **Ошибки** | В рантайме | На этапе компиляции |
| **Lazy loading** | ✅ | ❌ |
| **1st/2nd level cache** | ✅ | ❌ |
| **Dirty checking** | ✅ | ❌ |
| **Кривая обучения** | Высокая (много магии) | Средняя (нужно знать SQL) |
| **Подходит для** | Бизнес-логика, CRUD | Аналитика, отчёты, legacy схемы |

На практике jOOQ и Hibernate часто **используются вместе**: Hibernate для простых CRUD операций, jOOQ для сложных аналитических запросов.

# Redis
Redis представляет собой in-memory хранилище данных, которое может использоваться как кэш, брокер сообщений, хранилище сессий, счётчиков и distributed locks (данные хранятся в RAM, как следствие, операции выполняются за микросекунды).

## Структуры данных
Выбор структуры данных определяет какие операции будут эффективны.

### String
Базовый тип. Хранит строку, число или бинарные данные (максимум 512 МБ).

**_Когда использовать:_** 
Кэш объектов, счётчики, сессии, feature flags:
```
SET user:42 "{name: Ivan}" EX 3600 // с TTL
GET user:42
INCR page:views                    // атомарный счётчик
```

### Hash
Словарь внутри ключа. Как объект с полями можно читать и писать отдельные поля без сериализации всего объекта.

**_Когда использовать:_**
Объект с частичным доступом к полям:
```
HSET user:42 name "Ivan" age 30 role "admin"
HGET user:42 name          // читаем одно поле
HGETALL user:42            // читаем все поля
HINCRBY user:42 age 1      // инкремент конкретного поля
```

### List
Двусвязный список. Быстрая вставка и удаление с обоих концов — O(1).

**_Когда использовать:_**
Очереди задач, лента событий, история последних N действий:
```
LPUSH queue:emails "msg1"   // добавить в начало
RPOP queue:emails           // забрать с конца (FIFO очередь)
LRANGE feed:user:42 0 49    // последние 50 событий
```

### Set
Неупорядоченное множество уникальных элементов. Проверка наличия — O(1).

**_Когда использовать:_**
Уникальные посетители, теги, проверка "видел ли пользователь"
```
SADD online:users 42 43 44
SISMEMBER online:users 42          // проверить наличие — O(1)
SINTER tags:post:1 tags:post:2     // пересечение множеств
```

### Sorted Set (ZSet)
Множество с числовым score у каждого элемента, которое автоматически сортируется по score.

**_Когда использовать:_**
Лидерборды, рейтинги, задачи с приоритетом:
```
ZADD leaderboard 1500 "user:42"
ZADD leaderboard 2300 "user:43"
ZREVRANGE leaderboard 0 9 WITHSCORES  // топ-10
ZRANK leaderboard "user:42"           // место в рейтинге
```

## Паттерны кэширования
### Cache-aside (lazy loading)
Самый распространённый паттерн, в нем приложение само управляет кэшем:
```java
public User getUser(Long id) {
    // 1. смотрим в кэш
    User cached = redis.get("user:" + id);
    if (cached != null) {
        return cached;
    }

    // 2. cache miss — идём в БД
    User user = userRepository.findById(id);

    // 3. кладём в кэш с TTL
    redis.set("user:" + id, user, Duration.ofHours(1));
    return user;
}
```

**_Плюсы:_** простота, кэш содержит только то что реально запрашивается. 
**_Минусы:_** первый запрос всегда медленный; при падении Redis нагрузка падает на БД.

### Write-through
При каждой записи в БД сразу обновляем кэш:
```java
public User updateUser(User user) {
    userRepository.save(user);
    redis.set("user:" + user.getId(), user, Duration.ofHours(1));
    return user;
}
```

**_Плюсы:_**  кэш всегда актуален.
**_Минусы:_** пишем в Redis даже для данных которые никто не читает.

### Инвалидация кэша
Главная сложность кэширования в том, чтобы, когда данные изменились, удалить или обновить кэш. Классическая проблема: обновили БД, удалили из кэша, но между этими операциями другой поток успел закэшировать старые данные.

В Spring через аннотации:
```java
@Cacheable("users") // читать из кэша
public User findById(Long id) { ... }

@CachePut(value = "users", key = "#user.id")  // обновить кэш
public User update(User user) { ... }

@CacheEvict(value = "users", key = "#id") // удалить из кэша
public void delete(Long id) { ... }
```

## Distributed Lock
Нужен когда несколько инстансов приложения не должны выполнять одно и то же одновременно (например, @Scheduled job в кластере).
Самый просто (но дилетантский) использовать только `SET NX`. Его проблема в том, что если приложение упало после получения блокировки lock останется навсегда.
Правильным будет применить `SET NX + EX`, в данном случае TTL будет страховка на случай падения (при снятии блокировки нужно проверить что снимаем свою блокировку, а не чужую).

**_Пример:_**
В Redis:
```redis
SET lock:job "uuid-1234" NX EX 30
```
В Java:
```java
String lockValue = UUID.randomUUID().toString();

Boolean acquired = redis.setIfAbsent("lock:job", lockValue, 30, SECONDS);

try {
    if (acquired) {
        doWork();
    }
} finally {
    // проверяем и удаляем атомарно
    String script = """
        if redis.call('get', KEYS[1]) == ARGV[1] then
            return redis.call('del', KEYS[1])
        else
            return 0
        end
    """;
    redis.execute(script, List.of("lock:job"), lockValue);
}
```

Для нескольких нескольких независимых узлов Redis можно применить **RedLock**. Блокировка считается полученной если её взяли на большинстве (N/2 + 1) узлов, она защищает от ситуации когда один Redis-узел упал.
Но на практике часто используют **Redisson**, который реализует RedLock из коробки:
```java
RLock lock = redisson.getLock("lock:job");
try {
    if (lock.tryLock(0, 30, TimeUnit.SECONDS)) {
        doWork();
    }
} finally {
    lock.unlock();
}
```

## Distributed Counters и Rate Limiting
1. Атомарный счётчик (`INCR` атомарен, не нужны транзакции):
```
INCR page:views:home     → 1
INCR page:views:home     → 2
INCRBY page:views:home 5 → 7
```
2. Rate limiting:
- Фиксированное окно:
```java
public boolean isAllowed(String userId) {
    String key = "rate:" + userId + ":" + currentMinute();
    Long count = redis.increment(key);
    if (count == 1) redis.expire(key, 60, SECONDS);
    return count <= 100;   // не более 100 запросов в минуту
}
```
**Проблема:** пользователь может сделать 100 запросов в конце одной минуты и 100 в начале следующей — 200 запросов за 2 секунды.

- Rate limiting (sliding window через ZSet):
```java
public boolean isAllowed(String userId) {
    long now = System.currentTimeMillis();
    long windowStart = now - 60_000;   // последние 60 сек
    String key = "rate:" + userId;

    redis.zRemRangeByScore(key, 0, windowStart);  // удалить старые запросы
    long count = redis.zCard(key); // сколько осталось в окне

    if (count < 100) {
        redis.zAdd(key, now, now + ""); // добавить текущий запрос
        redis.expire(key, 70, SECONDS);
        return true;
    }
    return false;
}
```

## Персистентность — RDB vs AOF
Redis — in-memory, но данные можно сохранять на диск. Можно сделать **RDB (Redis Database Snapshot)**, снапшот всей БД в определённый момент. Из плюсов - быстрый старта и компактный файл. Минусом является то, что между снапшотами данные могут потеряться.
Также можно произвести **AOF (Append Only File)**, который представляет собой лог всех операций записи, это надёжнее (можно восстановить до последней операции), но файл со временем растет, в связи с чем, старт происходит медленнее.

| | RDB | AOF |
|---|---|---|
| Надёжность | Потери между снапшотами | До последней операции |
| Скорость старта | быстрый | медленнее |
| Размер | компактный | растёт |
| Когда использовать | Кэш, допустима потеря | Счётчики, locks, важные данные |

Для кэша персистентность часто не нужна вообще так как данные можно восстановить из БД. Для счётчиков и distributed locks стоит использовать AOF или RDB с частыми снапшотами.

## Eviction Policy — что происходит когда память заполнена
Когда Redis достигает лимита памяти (`maxmemory`), он должен что-то удалить чтобы принять новые данные. Политика удаления настраивается через `maxmemory-policy`:

| Политика | Поведение |
|---|---|
| `noeviction` | Отказывает в записи с ошибкой. Данные не теряются |
| `allkeys-lru` | Удаляет наименее недавно использованные ключи из всех |
| `volatile-lru` | Удаляет LRU только среди ключей с TTL |
| `allkeys-lfu` | Удаляет наименее **часто** используемые ключи из всех |
| `volatile-ttl` | Удаляет ключи с наименьшим оставшимся TTL |
| `allkeys-random` | Удаляет случайные ключи |

**Как выбрать:**
- если Redis используется **только как кэш**, то`allkeys-lru` (все ключи равноценны, пусть вытесняет давно не используемые);
- если Redis хранит **смешанные данные** (и кэш и важные счётчики/locks), то `volatile-lru` (важные данные просто не ставим TTL и Redis их никогда не удалит);
- если Redis хранит **только важные данные** которые нельзя терять, то `noeviction`. Лучше получить ошибку чем потерять данные молча.

## Cluster vs Sentinel (отказоустойчивость и масштабирование)
### Redis Sentinel
Решает проблему **отказоустойчивости** для одного мастера. Sentinel представляет собой отдельный процесс который следит за мастером и репликами. Если мастер упадет, Sentinel автоматически повысит одну из реплик до мастера (failover).

**Когда использовать:** один инстанс Redis, нужна автоматическая замена при падении; данные не шардируются — всё на одном мастере.

### Redis Cluster
Решает проблему **горизонтального масштабирования**. Данные автоматически шардируются по 16384 слотам между несколькими мастерами; у каждого мастера есть свои реплики.
```
Master 1 (слоты 0-5460)      -> Replica 1
Master 2 (слоты 5461-10922)  -> Replica 2
Master 3 (слоты 10923-16383) -> Replica 3
```

Ключ попадает в слот по формуле `CRC16(key) % 16384`, Redis сам знает на каком мастере лежит любой ключ.

**Когда использовать:** данных много и они не помещаются на один сервер, либо нагрузка на запись слишком высокая для одного мастера.
**Ограничение кластера:** нельзя делать операции над ключами которые лежат на разных мастерах (например `MGET key1 key2` если key1 и key2 на разных шардах). Решением будет использовать hash tags: `{user:42}:profile` и `{user:42}:settings` гарантированно попадут на один шард.

| | Sentinel | Cluster |
|---|---|---|
| Шардирование | ❌ | ✅ |
| Автофейловер | ✅ | ✅ |
| Масштабирование записи | ❌ | ✅ |
| Сложность | низкая | высокая |
| Когда | один мастер, нужна надёжность | данных много, нужен горизонтальный рост |

## Pub/Sub (публикация и подписка на сообщения)
Redis может работать как простой брокер сообщений (один сервис публикует сообщение в канал, все подписчики получают его мгновенно):
```
Publisher → PUBLISH channel "message" → Redis → Subscriber 1
                                               → Subscriber 2
```
**_Пример:_**
```java
// Подписчик (Spring Data Redis)
@Component
public class RedisSubscriber implements MessageListener {

    @Override
    public void onMessage(Message message, byte[] pattern) {
        String body = new String(message.getBody());
        System.out.println("Получено: " + body);
    }
}

// Конфигурация подписки
@Bean
RedisMessageListenerContainer container(RedisConnectionFactory factory,
                                        RedisSubscriber subscriber) {
    RedisMessageListenerContainer container = new RedisMessageListenerContainer();
    container.setConnectionFactory(factory);
    container.addMessageListener(subscriber, new ChannelTopic("my-channel"));
    return container;
}

// Публикация
redisTemplate.convertAndSend("my-channel", "hello");
```

**Важное ограничение:** Redis Pub/Sub является это **fire and forget**. Если подписчик не онлайн в момент публикации, то сообщение теряется (нет персистентности, нет подтверждений доставки).
**Когда использовать:** инвалидация кэша между инстансами (один инстанс обновил данные -> уведомил остальных), простые real-time уведомления внутри системы где потеря сообщения не критична.
**Когда НЕ использовать:** когда нужна гарантия доставки или очередь задач (тут нужен Kafka или RabbitMQ).
