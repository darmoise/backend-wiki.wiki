# REST
Расшифровывается как REpresentational State Transfer.

## Общее
### Принципы REST API
#### Отделение клиента от сервера
В REST API код запросов остается на стороне клиента, а код для доступа к данным — на стороне сервера. Это упрощает организацию API, позволяет легко переносить пользовательский интерфейс на другую платформу и дает возможность лучше масштабировать серверное хранение данных.

#### Отсутствие записи состояния клиента
Сервер не должен хранить информацию о состоянии (проведенных операций) клиента. Каждый запрос от клиента должен содержать только ту информацию, которая нужна для получения данных от сервера.

#### Кэшируемость
В данных запроса должно быть указано, нужно ли кэшировать данные (сохранять в специальном буфере для частых запросов). Если такое указание есть, клиент получит право обращаться к этому буферу при необходимости.

#### Единство интерфейса
В REST важен не один URL-адрес для всех данных, а единообразный интерфейс взаимодействия с ресурсами: ресурсы идентифицируются URI, над ними выполняются стандартные HTTP-методы, а представление ресурса передается в согласованном формате. Это упрощает архитектуру сайта или приложения и делает взаимодействие с сервером понятнее.

#### Многоуровневость системы
В RESTful сервера могут располагаться на разных уровнях, при этом каждый сервер взаимодействует только с ближайшими уровнями и не связан запросами с другими.

#### Предоставление кода по запросу
Серверы могут отправлять клиенту код (например, скрипт для запуска видео). Так общий код приложения или сайта становится сложнее только при необходимости.

#### Начало от нуля
Клиент знает только одну точку входа на сервер. Дальнейшие возможности по взаимодействию обеспечиваются сервером.

### Ресурс
Ресурс — это ключевая абстракция, на которой концентрируется протокол HTTP. Ресурс — это все, что вы хотите показать внешнему миру через ваше приложение. Например, если мы пишем приложение для управления задачами, экземпляры ресурсов будут следующие:

1. Конкретный пользователь
2. Конкретная задача
3. Список задач

### URI ресурса
Когда вы разрабатываете RESTful сервисы, вы должны сосредоточить свое внимание на ресурсах приложения. Способ, которым мы идентифицируем ресурс для предоставления, состоит в том, чтобы назначить ему URI — универсальный идентификатор ресурса. 
* Создать пользователя: POST /users
* Удалить пользователя: DELETE /users/1
* Получить всех пользователей: GET /users
* Получить одного пользователя: GET /users/1

### Методы HTTP-запроса 
Метод, используемый в HTTP-запросе, указывает, какое действие вы хотите выполнить с этим запросом. Важные примеры: 
1. GET: получить подробную информацию о ресурсе
2. POST: создать новый ресурс
3. PUT: обновить существующий ресурс
4. DELETE: Удалить ресурс

### Из чего состоит HTTP-запрос
HTTP-запрос обычно включает:
1. Стартовую строку: метод, URI и версию протокола, например `GET /users/1 HTTP/1.1`
2. Заголовки: `Host`, `Authorization`, `Accept`, `Content-Type`, `If-None-Match` и другие
3. Пустую строку между заголовками и телом
4. Тело запроса: обычно используется у `POST`, `PUT`, `PATCH`, иногда у `DELETE`; для `GET` тело либо не используется, либо игнорируется многими компонентами

**Важно:**
- `Content-Type` описывает формат тела запроса, например `application/json`
- `Accept` описывает, какой формат ответа ожидает клиент
- `Authorization` обычно содержит токен или схему аутентификации
- `Host` обязателен в HTTP/1.1

### Safety и Idempotency HTTP-методов
#### Safe методы
Safe метод не должен менять состояние сервера с точки зрения бизнес-логики. К таким методам обычно относят:
1. `GET`
2. `HEAD`
3. `OPTIONS`

#### Idempotent методы
Idempotent метод при многократном повторении с теми же параметрами должен приводить систему к одному и тому же итоговому состоянию. К таким методам обычно относят:
1. `GET`
2. `PUT`
3. `DELETE`
4. `HEAD`
5. `OPTIONS`

`POST` обычно не является idempotent, так как повторный вызов может создать несколько ресурсов или несколько побочных эффектов.

**Важно:**
- safe не означает, что сервер вообще ничего не делает: он может писать логи, метрики, audit trail
- idempotent не означает одинаковый HTTP-ответ: второй `DELETE` после успешного удаления может вернуть `404`, но состояние ресурса всё равно уже соответствует результату первого вызова

### PUT vs PATCH
#### PUT
`PUT` обычно понимается как полная замена представления ресурса по известному URI. На практике во многих API `PUT` используют и для полного upsert-обновления, но с точки зрения семантики это именно замена представления.

#### PATCH
`PATCH` используется для частичного изменения ресурса. Клиент передает не полное новое представление, а набор изменений.

Практический вывод:
1. Если клиент посылает весь объект целиком и заменяет текущее состояние, обычно выбирают `PUT`
2. Если клиент меняет только несколько полей, обычно выбирают `PATCH`
3. `PATCH` не обязан быть idempotent, но может быть реализован как idempotent в зависимости от формата и логики патча

## HTTP коды
Код | Название | Когда использовать
-- | -- | --
200 OK | Успешный запрос | Возврат ресурса или подтверждение действия
201 Created | Ресурс создан | POST успешно создал новый объект, в Location — URL ресурса
202 Accepted | Принято в обработку | Долгий процесс, результат будет позже
204 No Content | Успешно, без тела | DELETE, PUT, PATCH без ответа в теле
301 Moved Permanently | Постоянный редирект | Ресурс переехал на новый URL
302 Found / 307 Temporary Redirect | Временный редирект | Ресурс временно доступен по другому URL
304 Not Modified | Не изменён | Кэш актуален (If-Modified-Since / ETag)
400 Bad Request | Некорректный запрос | Ошибка валидации входных данных
401 Unauthorized | Не аутентифицирован | Нет токена/сессии или они недействительны
403 Forbidden | Нет прав | Аутентификация есть, но доступ запрещён
404 Not Found | Ресурс не найден | URL или ID не существует
405 Method Not Allowed | Метод запрещён | Например, POST на read-only ресурс
409 Conflict | Конфликт | Нарушение уникальности, состояние ресурса не позволяет операцию
415 Unsupported Media Type | Формат не поддерживается | Неверный Content-Type
422 Unprocessable Entity | Необрабатываемый запрос | Семантически некорректные данные
429 Too Many Requests | Лимит запросов | Превышен rate limit
500 Internal Server Error | Ошибка сервера | Необработанное исключение
502 Bad Gateway | Ошибка шлюза | Некорректный ответ от upstream
503 Service Unavailable | Сервис недоступен | Тех. работы, перегрузка
504 Gateway Timeout | Таймаут шлюза | Upstream не ответил вовремя

**Практические замечания по кодам:**
1. `400 Bad Request` обычно означает синтаксически некорректный или плохо сформированный запрос
2. `401 Unauthorized` исторически называется `Unauthorized`, но по смыслу обычно означает, что клиент не аутентифицирован
3. `403 Forbidden` означает, что клиент аутентифицирован, но операция ему запрещена
4. `404 Not Found` может использоваться и для сокрытия существования ресурса
5. `409 Conflict` часто возвращают при конфликте состояния, например при optimistic locking или нарушении уникальности
6. `422 Unprocessable Entity` обычно используют, когда JSON синтаксически корректен, но его семантика не проходит бизнес-валидацию

## Swagger (OpenAPI)
Набор инструментов для документирования и тестирования REST API.
OpenAPI Specification (OAS) — открытый стандарт описания API в YAML/JSON.

**Преимущества:**
- Автоматическая генерация документации из кода.
- Визуальное тестирование API в браузере (Swagger UI).

## HTTPS и TLS
HTTPS представляет собой HTTP поверх TLS. Это означает, что прикладной протокол HTTP остается тем же, но транспорт защищается криптографическим протоколом TLS.

TLS обеспечивает:
1. Конфиденциальность: данные нельзя просто прочитать по дороге
2. Целостность: данные нельзя незаметно изменить по дороге
3. Аутентификацию сервера: клиент может проверить, что общается именно с тем сервером, которому доверяет

### Что происходит при установлении защищённого соединения
Упрощённо процесс выглядит так:
1. Клиент подключается к серверу и начинает TLS handshake
2. Сервер отправляет сертификат
3. Клиент проверяет цепочку доверия сертификата, срок действия, имя хоста и другие параметры
4. Стороны договариваются о криптографических параметрах и вырабатывают общий сеансовый ключ
5. Дальнейший HTTP-трафик передаётся уже в зашифрованном виде

**Важно:**
- асимметричная криптография обычно используется на этапе handshake и проверки подлинности
- симметричная криптография обычно используется для основной передачи данных, потому что она значительно дешевле
- сам по себе HTTPS не заменяет авторизацию, rate limiting, CSRF-защиту и валидацию входных данных

## HATEOAS (Hypermedia as the Engine of Application State)
Принцип, по которому API вместе с данными возвращает ссылки на доступные действия для этого ресурса.
Благодаря этому принципу, клиент может динамически узнавать, какие действия допустимы в текущем состоянии ресурса. Архитектура становится более гибкой и самодокументируемой.

### Базовые сущности
- `RepresentationModel` — базовый тип, содержит List<Link>.
- `EntityModel<T>` — обёртка одного объекта.
- `CollectionModel<T>` — коллекция объектов + ссылки.
- `RepresentationModelAssembler<S, D extends RepresentationModel<?>>` — преобразует доменную модель S в HATEOAS-модель D.

Важно отметить, что необязательно использовать обертки вида `EntityModel<T>`, можно сделать кастомную модель:
```java
@Data
public class OrderModel extends RepresentationModel<OrderModel> {
    private Long id;
    private String description;
    private String status;
}
...
@GetMapping("/{id}")
public OrderModel getOrder(@PathVariable Long id) {
    var order = repo.findById(id).orElseThrow();
    var model = new OrderModel();
    model.setId(order.getId());
    model.setDescription(order.getDescription());
    model.setStatus(order.getStatus());
    model.add(linkTo(methodOn(OrderController.class).getOrder(id)).withSelfRel());
    return model;
}
```

### Примеры:
#### Ассемблер для Order
```java
@Component
public class OrderModelAssembler
        implements RepresentationModelAssembler<Order, EntityModel<Order>> {

    @Override
    public EntityModel<Order> toModel(Order order) {
        var self = linkTo(methodOn(OrderController.class).get(order.getId())).withSelfRel();
        var list = linkTo(methodOn(OrderController.class).list(null, null)).withRel("orders");

        var model = EntityModel.of(order, self, list);

        // условные ссылки по состоянию
        if (order.getStatus() == OrderStatus.IN_PROGRESS) {
            model.add(linkTo(methodOn(OrderController.class).cancel(order.getId())).withRel("cancel"));
            model.add(linkTo(methodOn(OrderController.class).pay(order.getId())).withRel("pay"));
        }
        return model;
    }
}
```

#### Контроллер
```java
@RestController
@RequestMapping("/orders")
@RequiredArgsConstructor
public class OrderController {

    private final OrderRepository repo;
    private final OrderModelAssembler assembler;

    @GetMapping("/{id}")
    public EntityModel<Order> get(@PathVariable Long id) {
        var order = repo.findById(id).orElseThrow(() -> new NotFoundException("Order", id));
        return assembler.toModel(order);
    }

    @GetMapping
    public CollectionModel<EntityModel<Order>> list(
            @RequestParam(required = false) Integer page,
            @RequestParam(required = false) Integer size) {

        var all = repo.findAll().stream().map(assembler::toModel).toList();
        return CollectionModel.of(
                all,
                linkTo(methodOn(OrderController.class).list(page, size)).withSelfRel()
        );
    }

    @PostMapping("/{id}/cancel")
    public ResponseEntity<Void> cancel(@PathVariable Long id) {
        // бизнес-логика отмены
    }

    @PostMapping("/{id}/pay")
    public ResponseEntity<Void> pay(@PathVariable Long id) {
        // бизнес-логика оплаты
    }
}
```

##### Пагинация
```java
@GetMapping
public PagedModel<EntityModel<Order>> page(@PageableDefault(size = 20) Pageable pageable,
                                           PagedResourcesAssembler<Order> pagedAssembler) {
    var page = repo.findAll(pageable);
    return pagedAssembler.toModel(page, assembler,
            linkTo(methodOn(OrderController.class).page(pageable, pagedAssembler)).withSelfRel());
}
```

#### Ответ
```json
{
  "id": 42,
  "description": "MacBook Pro 16",
  "status": "IN_PROGRESS",
  "_links": {
    "self": { "href": "http://localhost:8080/orders/42" },
    "orders": { "href": "http://localhost:8080/orders" },
    "cancel": { "href": "http://localhost:8080/orders/42/cancel" },
    "pay": { "href": "http://localhost:8080/orders/42/pay" }
  }

```

# GraphQL

GraphQL — это язык запросов для API, разработанный Facebook в 2015 году. В отличие от REST, где сервер диктует структуру ответа, в GraphQL клиент сам описывает что хочет получить. Весь API доступен через один эндпоинт (`/graphql`). 

## Проблемы REST которые решает GraphQL
* **Overfetching** — сервер возвращает больше данных чем нужно. Мобильному приложению нужны только `id` и `name`, а REST отдаёт весь объект со всеми полями. Фронт явно передает список полей в запросе, которые хочет получить в ответ.
* **Underfetching** — чтобы собрать экран, нужно сделать несколько запросов: `/users/42`, `/users/42/posts`, `/users/42/followers`. В GraphQL — один запрос.

## Ключевые концепции
**Schema** — контракт API, который описывает типы и доступные операции на SDL (Schema Definition Language). Схема = документация (отдельный Swagger не нужен).

* **Query** — чтение данных (аналог GET).
* **Mutation** — изменение данных (аналог POST/PUT/DELETE).
* **Subscription** — подписка на события через WebSocket.
* **Resolver** — функция на сервере, которая знает как достать данные для конкретного поля схемы.

**Важно:** в GraphQL резолверы вызываются только для тех полей, которые реально запрошены клиентом. Именно поэтому GraphQL хорошо решает проблему overfetching, но без аккуратной реализации может приводить к проблеме `N+1`.

## Пример
### Схема (`src/main/resources/graphql/schema.graphqls`)

```graphql
type User {
    id: ID! #                # ! означает non-null
    username: String!
    email: String!
    posts: [Post!]!          # поле резолвится отдельно — не джоин в БД
}

type Post {
    id: ID!
    title: String!
    content: String!
    author: User!
}

type AuthPayload {
    token: String!           # JWT который возвращаем после логина/регистрации
    user: User!
}

# Все операции чтения
type Query {
    user(id: ID!): User
    post(id: ID!): Post
    posts: [Post!]!
}

# Все операции изменения
type Mutation {
    register(username: String!, email: String!, password: String!): AuthPayload!
    login(email: String!, password: String!): AuthPayload!
    createPost(title: String!, content: String!): Post!
    deletePost(id: ID!): Boolean!
}
```

### Контроллер
Spring при старте читает схему и связывает методы с операциями по имени метода, если имя метода совпадает с именем операции в схеме, то связь установлена автоматически.

```java
@Controller
public class GraphQLController {

    private final UserService userService;
    private final PostService postService;

    @QueryMapping                              // имя метода "user" -> Query { user }
    public User user(@Argument Long id) {
        return userService.findById(id);
    }

    @QueryMapping                              // "posts" -> Query { posts }
    public List<Post> posts() {
        return postService.findAll();
    }

    @MutationMapping                           // "register" -> Mutation { register }
    public AuthPayload register(
            @Argument String username,
            @Argument String email,
            @Argument String password
    ) {
        User user = userService.register(username, email, password);
        String token = jwtService.generateToken(user);
        return new AuthPayload(token, user);
    }

    @MutationMapping                           // "login" -> Mutation { login }
    public AuthPayload login(
            @Argument String email,
            @Argument String password
    ) {
        User user = userService.authenticate(email, password);
        String token = jwtService.generateToken(user);
        return new AuthPayload(token, user);
    }

    @MutationMapping                           // "createPost" → Mutation { createPost }
    public Post createPost(
            @Argument String title,
            @Argument String content
    ) {
        return postService.create(title, content);
    }

    @MutationMapping                           // "deletePost" → Mutation { deletePost }
    public Boolean deletePost(@Argument Long id) {
        postService.delete(id);
        return true;
    }

    // Когда клиент запросил user { posts { ... } } Spring вызывает этот метод
    // user — родительский объект, Spring передаёт его автоматически
    @SchemaMapping(typeName = "User", field = "posts")
    public List<Post> posts(User user) {
        return postService.findByAuthorId(user.getId());
    }
}
```

### Запросы со стороны клиента

**Регистрация:**
```graphql
mutation {
    register(username: "ivan", email: "ivan@example.com", password: "secret") {
        token
        user { # список данных, которые фронт хочет получить в ответ
            id
            username
        }
    }
}
```

**Логин:**
```graphql
mutation {
    login(email: "ivan@example.com", password: "secret") {
        token
        user {
            id
            username
        }
    }
}
```

**Создать пост:**
```graphql
mutation {
    createPost(title: "Мой первый пост", content: "Привет мир") {
        id
        title
    }
}
```

**Удалить пост:**
```graphql
mutation {
    deletePost(id: "42")
}
```

**Получить пользователя с постами — один запрос:**
```graphql
query {
    user(id: "1") {
        username
        email
        posts {            # без этого поля — postService вообще не вызовется
            id
            title
        }
    }
}
```

## GraphQL vs REST

| | REST | GraphQL |
|---|---|---|
| Эндпоинты | Много (`/users`, `/posts`, ...) | Один (`/graphql`) |
| Структура ответа | Фиксированная | Клиент описывает сам |
| Overfetching | Частая проблема | Нет |
| Несколько сущностей | Несколько запросов | Один запрос |
| Версионирование | `/v1/`, `/v2/` | Эволюция схемы без версий |
| Кэширование | Легко (HTTP GET cache) | Сложнее: часто используют POST, хотя query-операции могут передаваться и через GET |
| Документация | Swagger отдельно | Схема = документация |

## Проблема N+1

```graphql
query {
    posts {              # 1 запрос → 100 постов
        author {         # 100 запросов — по одному на каждый пост 💥
            username
        }
    }
}
```

**Решение — DataLoader**: батчит запросы. Вместо 100 отдельных запросов делает один `WHERE id IN (1, 2, ..., 100)`. В Spring GraphQL поддерживается через `@BatchMapping`:

```java
@BatchMapping(typeName = "Post", field = "author")
public Map<Post, User> author(List<Post> posts) {
    // Spring собирает все посты, передаёт списком — делаем один запрос к БД
    List<Long> authorIds = posts.stream().map(Post::getAuthorId).toList();
    Map<Long, User> users = userService.findByIds(authorIds)
        .stream().collect(toMap(User::getId, identity()));
    return posts.stream().collect(toMap(identity(), p -> users.get(p.getAuthorId())));
}
```

## Подключение в Spring Boot

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-graphql</artifactId>
</dependency>
```

```yaml
spring:
  graphql:
    graphiql:
      enabled: true     # включает браузерную IDE для тестирования на /graphiql
```