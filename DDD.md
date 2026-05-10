# Domain-Driven Design (DDD)
## Bounded Context (ограниченный контекст)
Граница, внутри которой термины имеют однозначный смысл. Одно и то же понятие в разных контекстах представляет собой **разные модели**.

**_Пример:_** `Product` в e-commerce:
- **Каталог:** название, описание, фотографии, категория, цена.
- **Заказ:** product_id, количество, цена на момент покупки (зафиксированная).
- **Склад:** SKU, остаток, ячейка хранения.

Описание товара складу не нужно, а ячейка хранения не нужна каталогу. Три разных класса `Product` в трёх контекстах — норма. Каждый контекст знает только то, что ему нужно.

**Правило:** один микросервис = один bounded context.

## Aggregate (агрегат)
Кластер объектов с единым корнем (**Aggregate Root**), который гарантирует консистентность всего кластера.

**_Пример:_** 
1. `Order` (корень);
2. `OrderItem` (внутренняя сущность);
3. `DeliveryAddress` (value object).

`OrderItem` существует только в контексте заказа. Бессмысленно менять цену строки заказа в обход самого заказа, потому что заказ должен пересчитать общую сумму, проверить бизнес-правила.

### Правила агрегата
- внешний мир обращается **только к корню**, никогда напрямую к внутренним сущностям;
- корень гарантирует **консистентность** (инварианты);
- в базу агрегат сохраняется и загружается **целиком**;
- между агрегатами ссылка только по **ID**, не по объекту.

```java
// Order (Aggregate Root)
public class Order {
    private OrderId id;
    private List<OrderItem> items;        // внутренняя сущность (Entity)
    private DeliveryAddress address;       // Value Object
    private Money totalPrice;

    // Внешний мир вызывает метод корня
    public void addItem(ProductId productId, int quantity, Money price) {
        if (items.size() >= 50) {
            throw new OrderLimitExceededException();
        }
        items.add(new OrderItem(productId, quantity, price));
        recalculateTotal();  // корень поддерживает консистентность
    }

    // Нельзя получить item и менять снаружи
    public List<OrderItem> getItems() {
        return Collections.unmodifiableList(items);
    }
}
```

## Entity vs Value Object
**Entity** — объект с идентичностью (ID). Два `OrderItem` с одинаковым товаром могут быть разными строками.

**Value Object** — объект без ID, определяется только значениями полей, иммутабелен. Два адреса с одинаковой улицей, домом и квартирой равны.

## Domain Event (доменное событие)
Событие, через которое агрегаты общаются между bounded context'ами. Вместо синхронного вызова (`paymentService.charge()`) агрегат регистрирует событие, которое публикуется в Kafka/RabbitMQ.

**Проблема синхронного вызова:** если payment-service недоступен, заказ уже сохранён, а платёж не создан (распределённая транзакция).

```java
public class Order {

    private List<DomainEvent> events = new ArrayList<>();

    public static Order create(UserId userId, List<OrderItem> items) {
        Order order = new Order(userId, items);
        order.events.add(new OrderCreatedEvent(
            order.getId(),
            order.getTotalPrice()
        ));
        return order;
    }

    public List<DomainEvent> getDomainEvents() {
        return Collections.unmodifiableList(events);
    }
}
```

Payment-service **подписан** на `OrderCreatedEvent` через Kafka и обрабатывает его независимо. Если payment-service лежит, сообщение ждёт в очереди. Это принцип **eventual consistency**: данные между сервисами придут в согласованное состояние через некоторое время.

## Transactional Outbox Pattern
Проблема: `save()` в БД и `publish()` в Kafka — две операции в разных системах. Если приложение упадёт между ними, событие потеряется.

**Решение:** событие сохраняется **в ту же базу** в таблицу `outbox` в **одной транзакции** с агрегатом:
```java
@Transactional
public Order createOrder(OrderRequest request) {
    Order order = Order.create(request.getUserId(), request.getItems());
    orderRepository.save(order);

    // событие пишется в таблицу outbox, НЕ в Kafka
    order.getDomainEvents().forEach(event ->
        outboxRepository.save(OutboxMessage.from(event))
    );
    return order;
}
```

```sql
CREATE TABLE outbox (
    id          UUID PRIMARY KEY,
    event_type  VARCHAR(255),
    payload     JSONB,
    created_at  TIMESTAMP,
    sent        BOOLEAN DEFAULT FALSE
);
```

Отдельный процесс читает `outbox` и отправляет в Kafka. Это дает гарантию, что если транзакция прошла, и заказ, и событие в базе; если упала — ни того, ни другого. 
Атомарность через обычную ACID-транзакцию.

### Debezium (Change Data Capture)
**Debezium** представляет собой инструмент для CDC: отслеживает изменения в базе данных и автоматически отправляет их в Kafka.

```
PostgreSQL (INSERT в outbox)
    -> WAL (журнал изменений)
    -> Debezium (читает WAL)
    -> Kafka (топик outbox.events)
    -> payment-service (consumer)
```

**Преимущества перед шедулером (polling):**
- Минимальная задержка (миллисекунды вместо интервала опроса)
- Нет нагрузки на базу от постоянных SELECT-запросов
- Не нужен флаг `sent`: Debezium отслеживает позицию в WAL, как Kafka consumer отслеживает offset

По сути Debezium превращает базу данных в источник событий.

## SAGA
Цепочка локальных транзакций для сложных бизнес-процессов, затрагивающих несколько микросервисов; каждый шаг имеет **компенсирующее действие** на случай отката.

| Шаг | Действие | Компенсация |
|---|---|---|
| 1 | Создать заказ (PENDING) | Отменить заказ (CANCELLED) |
| 2 | Списать деньги | Вернуть деньги |
| 3 | Зарезервировать товар | Снять резерв |
| 4 | Назначить доставку | Отменить доставку |

Если товара нет на шаге 3, то запускаются компенсации в обратном порядке (вернуть деньги -> отменить заказ).

### Оркестрация
Центральный координатор (OrderSaga) командует каждым шагом:

```java
@Component
public class CreateOrderSaga {

    public void execute(OrderId orderId, Money amount, ProductId productId) {
        orderService.createOrder(orderId);
        try {
            paymentService.charge(orderId, amount);
            try {
                warehouseService.reserve(orderId, productId);
            } catch (OutOfStockException e) {
                paymentService.refund(orderId);   // компенсация шага 2
                orderService.cancel(orderId);     // компенсация шага 1
            }
        } catch (PaymentException e) {
            orderService.cancel(orderId);         // компенсация шага 1
        }
    }
}
```

На практике реализуется через state machine (Axon Framework, Spring State Machine).

### Хореография
Нет координатора, сервисы реагируют на события друг друга:

```
order-service:     OrderCreated ->
payment-service:   (слушает) -> PaymentCharged ->
warehouse-service: (слушает) -> ItemReserved ->
delivery-service:  (слушает) -> DeliveryScheduled

warehouse-service: ItemOutOfStock ->
payment-service:   (слушает) -> PaymentRefunded ->
order-service:     (слушает) -> OrderCancelled
```

| | Оркестрация | Хореография |
|---|---|---|
| Управление | Центральный координатор | Каждый сервис сам решает |
| Видимость процесса | Вся логика в одном месте | Размазана по сервисам |
| Связанность | Оркестратор знает обо всех участниках | Сервисы независимы |
| Когда выбирать | Сложные процессы (5+ шагов) | Простые цепочки (2-3 шага) |

Важно: SAGA гарантирует **eventual consistency**, а не ACID. Между шагами система находится в промежуточном состоянии, поэтому заказ имеет статус `PENDING`, пока вся цепочка не завершится.

## Anti-Corruption Layer (ACL)
Прослойка-переводчик между чужой моделью и своим доменом. Защищает домен от просачивания legacy/внешних структур.

```java
@Component
public class CustomerAcl {

    private final LegacyAccountingClient legacyClient;

    public Customer findCustomer(CustomerId id) {
        LegacyCustRec raw = legacyClient.getCustRec(id.getValue());

        return new Customer(
            new CustomerId(raw.getCustNo()),
            new FullName(raw.getNmFirst(), raw.getNmLast()),
            Money.rubles(raw.getAcctBalRub()),
            mapStatus(raw.getStatCd())
        );
    }

    private CustomerStatus mapStatus(String code) {
        return switch (code) {
            case "A" -> CustomerStatus.ACTIVE;
            case "S" -> CustomerStatus.SUSPENDED;
            default -> CustomerStatus.UNKNOWN;
        };
    }
}
```

Домен работает с `Customer`, `FullName`, `CustomerStatus`, т.е. со **своими** понятиями. Если legacy-система поменяет формат, изменится только ACL, бизнес-логика не затрагивается.

Тот же принцип при интеграции со сторонними API (платёжные системы, CRM).

## CQRS (Command Query Responsibility Segregation)
Разделение модели на **запись** (Command) и **чтение** (Query).

Проблема выглядит следующим образом: агрегат `Order` хорош для записи (бизнес-правила, инварианты), но для чтения нужно джойнить заказы с товарами, пользователями, статусами доставки, а загружать целый агрегат ради строки в таблице неэффективно.

```
Command (запись):                    Query (чтение):
Order aggregate                      OrderView (плоская проекция)
    ↓                                    ↑
orders, order_items (норм.)          order_views (денорм. таблица или ES)
    ↓                                    ↑
OrderCreatedEvent ──── Kafka ────-> проекция обновляется
```

```java
// Command-сторона (агрегат с бизнес-логикой)
public class Order {
    public void addItem(ProductId productId, int quantity, Money price) {
        if (items.size() >= 50) throw new OrderLimitExceededException();
        items.add(new OrderItem(productId, quantity, price));
        recalculateTotal();
        events.add(new ItemAddedEvent(this.id, productId, quantity, price));
    }
}

// Query-сторона (плоская read-модель, никакой бизнес-логики)
@Table("order_views")
public class OrderView {
    private UUID orderId;
    private String customerName;
    private String productNames;     // уже склеенные
    private BigDecimal totalPrice;
    private String deliveryStatus;
    private LocalDateTime createdAt;
}

// Обновление read-модели при получении события
@Component
public class OrderViewProjection {

    @KafkaListener(topics = "order-events")
    public void handle(ItemAddedEvent event) {
        OrderView view = orderViewRepository.findById(event.getOrderId());
        view.setProductNames(appendProductName(view.getProductNames(), event.getProductId()));
        view.setTotalPrice(event.getNewTotal());
        orderViewRepository.save(view);
    }
}
```

Read-модель может лежать в другой базе: PostgreSQL для записи, Elasticsearch для полнотекстового поиска, ClickHouse для аналитики.

**Важно:** CQRS не обязательно означает две разные базы.
Самый простым вариантом будет создать два разных репозитория в одной базе (один для агрегата, другой для VIEW/денормализованной таблицы).

## Domain Service vs Application Service
### Domain Service
Содержит **бизнес-логику**, которая не принадлежит ни одному агрегату.

```java
// Domain Service: бизнес-правило "нельзя создать заказ при наличии неоплаченных"
@Component
public class OrderCreationPolicy {

    private final OrderRepository orderRepository;

    public void validateCanCreateOrder(UserId userId) {
        List<Order> unpaid = orderRepository.findByUserIdAndStatus(userId, OrderStatus.UNPAID);
        if (!unpaid.isEmpty()) {
            throw new UnpaidOrderExistsException(userId, unpaid.get(0).getId());
        }
    }
}
```

### Application Service
**Оркестратор**, который не содержит бизнес-логики, он координирует вызовы (загрузить данные, вызвать domain service, сохранить агрегат, опубликовать событие).

```java
@Service
@RequiredArgsConstructor
public class CreateOrderUseCase {

    private final OrderCreationPolicy creationPolicy;    // domain service
    private final OrderRepository orderRepository;
    private final OutboxRepository outboxRepository;

    @Transactional
    public Order execute(CreateOrderCommand command) {
        // 1. проверка бизнес-правила (domain service)
        creationPolicy.validateCanCreateOrder(command.getUserId());

        // 2. создание агрегата (бизнес-логика внутри агрегата)
        Order order = Order.create(command.getUserId(), command.getItems());

        // 3. сохранение
        orderRepository.save(order);

        // 4. публикация событий
        order.getDomainEvents().forEach(event ->
            outboxRepository.save(OutboxMessage.from(event))
        );

        return order;
    }
}
```

| | Domain Service | Application Service |
|---|---|---|
| Содержит | Бизнес-правила | Координацию (workflow) |
| Знает про | Доменные объекты | Domain-сервисы, репозитории, инфраструктуру |
| Пример | "нельзя с неоплаченным заказом" | "проверить -> создать -> сохранить -> опубликовать" |
| **_Аналогия_** | Правило в голове бухгалтера | Секретарь, который передаёт документы между отделами |

**Типичная ошибка:** засунуть бизнес-логику в Application Service. В этом случае он разрастается, логика размазывается, как итог, тестировать бизнес-правила можно только через интеграционные тесты.

## Repository в контексте DDD
Не следует путать со Spring Data `JpaRepository`. 
В DDD Repository представляет собой **абстракцию _коллекции агрегатов_**, которая скрывает детали хранения.

```java
// Доменный интерфейс (в пакете domain)
public interface OrderRepository {
    Order findById(OrderId id);
    List<Order> findByUserIdAndStatus(UserId userId, OrderStatus status);
    void save(Order order);
}

// Реализация (в пакете infrastructure), домен о ней не знает
@Repository
public class JpaOrderRepository implements OrderRepository {

    private final SpringDataOrderRepo springRepo;

    @Override
    public Order findById(OrderId id) {
        OrderEntity entity = springRepo.findById(id.getValue())
            .orElseThrow(() -> new OrderNotFoundException(id));
        return OrderMapper.toDomain(entity);
    }
}
```

Домен не зависит от JPA, Hibernate, Spring Data. Можно заменить реализацию на jOOQ, R2DBC, или in-memory хранилище для тестов. Это **Dependency Inversion** из SOLID применительно к DDD.

## Ubiquitous Language (единый язык)
Разработчики и бизнес используют **одни и те же термины** в коде, документации, разговорах.

```java
// Плохо (технические термины, бизнес не узнает свой домен)
class TransactionProcessor {
    void executeTransaction(DataRecord record) { ... }
    void rollbackTransaction(String txId) { ... }
}

// Хорошо (код говорит на языке бизнеса)
class Order {
    void place() { ... }                        // "оформить заказ"
    void cancel(String reason) { ... }          // "отменить заказ"
    void applyDiscount(Discount discount) { ... } // "применить скидку"
}
```

Менеджер говорит "клиент оформляет заказ" -> в коде `customer.placeOrder()`. 
Перевод между "бизнес-языком" и "языком кода" не нужен, потому что это один и тот же язык.

Относится также к таблицам, Kafka-топикам (`order-created`, а не `event-type-7`), REST-эндпоинтам.

## Частые вопросы на собеседованиях
- **Bounded Context vs модуль:** bounded context определяется бизнесом (единый язык), модуль определяется техникой (пакеты, зависимости); часто совпадают, но не всегда
- **Как определить границы контекста:** если одно и то же слово означает разное для разных команд/процессов, это разные контексты
- **Aggregate Root:** единственная точка входа, гарантирует инварианты; загружается и сохраняется целиком
- **Outbox Pattern:** решает проблему атомарности "save + publish" через одну ACID-транзакцию
- **SAGA vs распределённая транзакция:** SAGA обеспечивает eventual consistency через компенсации, распределённая транзакция (2PC) обеспечивает ACID, но не масштабируется
- **CQRS:** разделение записи и чтения, разные модели оптимизированы под разные задачи
- **Domain Service vs Application Service:** бизнес-правила vs оркестрация; если Application Service содержит if-else по бизнесу, логику надо вынести в Domain Service или агрегат

## Event Storming / Event Modeling
**Event Storming** представляет собой workshop-формат (рабочую сессию, на которой несколько участиников вместе разбирают задачу и сразу фиксируют результат) для разборa бизнес-процесса через доменные события. Подход применяется на раннем этапе проектирования, когда требуется понять поток процесса, выделить bounded context и найти проблемные места.

Базовая идея состоит в том, что сначала раскладываются факты, которые уже произошли, а уже потом добавляются команды, акторы и внешние системы.

**_Базовые элементы:_**
- **Domain Event**: факт из предметной области, который уже произошёл (`OrderCreated`, `PaymentCharged`).
- **Command**: намерение выполнить действие (`CreateOrder`, `ChargePayment`).
- **Actor**: источник команды (пользователь, оператор, внешний сервис, scheduler).
- **Policy**: правило вида `если произошло X, нужно сделать Y`.
- **External System**: внешняя система, которая участвует в процессе.
- **Read Model**: представление данных, оптимизированное для чтения.

**_Минимальная схема потока:_**
```text
Customer -> [CreateOrder] -> OrderCreated
OrderCreated -> [ChargePayment] -> PaymentCharged
PaymentCharged -> [ReserveItem] -> ItemReserved
ItemReserved -> [ScheduleDelivery] -> DeliveryScheduled
```

**Event Storming позволяет:**
1. увидеть процесс в хронологическом порядке;
2. отделить команды от событий;
3. найти ручные шаги, интеграции и точки отказа;
4. понять, где нужны инварианты, а где допустима eventual consistency;
5. упростить выделение bounded context и агрегатов.

**Результат** обычно применяется для следующего:
1. определения границ bounded context;
2. поиска кандидатов в aggregate root;
3. выбора между synchronous call и event driven взаимодействием;
4. поиска мест, где имеет смысл использовать outbox, saga и идемпотентность.

Данный подход **особенно полезен** в следующих случаях:
- новый домен со сложным процессом;
- декомпозиция монолита;
- процесс с несколькими сервисами и событиями;
- разбор legacy-потока, который плохо формализован.

Подход бывает **избыточен** в следующих случаях:
- маленький CRUD-сервис;
- локальный модуль без сложной доменной логики;
- хорошо понятный процесс без интеграций и асинхронности.

### Разница между подходами
Event Storming представляет собой способ быстро разобраться, как устроен бизнес-процесс. На сессии последовательно раскладываются ключевые события предметной области: что произошло, после чего это произошло, кто это инициировал и какие команды к этому привели. Такой подход применяется, когда требуется быстро понять домен, найти проблемные места и выделить границы контекстов.

Event Modeling представляет собой способ формального описания процесса. В модели явно фиксируется последовательность шагов: 
- пользовательское действие;
- команда
- событие и данные, которые должны быть показаны на чтение. 

Такой подход применяется, когда процесс уже понятен и требуется описать его в более строгом и проектируемом виде.

**Практическое правило:**
- если требуется быстро разобраться в новой предметной области, обычно используется Event Storming;
- если процесс уже понятен и требуется зафиксировать его в виде более строгой модели, обычно используется Event Modeling.

**_Пример:_**
```text
Предположим, требуется описать процесс обновления риск-профиля клиента после загрузки новой финансовой отчётности.

Если используется **Event Storming**, процесс раскладывается через события:
- финансовая отчётность загружена;
- данные отчётности сохранены;
- расчёт рейтинга запущен;
- рейтинг пересчитан;
- риск-профиль клиента обновлён;
- аналитик получил результат.

Далее уточняется следующее:
- кто инициирует действие;
- какая команда приводит к событию;
- какие шаги выполняются автоматически;
- где находятся проблемные места и границы контекстов.

Если используется **Event Modeling**, тот же процесс описывается более формально:
1. пользователь загружает отчётность;
2. система получает команду `UploadFinancialStatements`;
3. возникает событие `FinancialStatementsUploaded`;
4. система строит read model с данными отчётности;
5. система получает команду `RecalculateRating`;
6. возникает событие `RatingRecalculated`;
7. обновляется read model риск-профиля клиента.

Практический смысл состоит в следующем:
- **Event Storming** позволяет быстро понять, какие события вообще существуют в процессе;
- **Event Modeling** позволяет уже в более строгом виде зафиксировать поток: действие, команда, событие и данные для чтения.
```