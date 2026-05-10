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