# Axon Framework
Axon Framework представляет собой Java-фреймворк для реализации DDD, Event Sourcing и Saga. Берёт на себя инфраструктурную часть: хранение событий, маршрутизацию команд и событий, управление жизненным циклом и персистентностью Saga (при корректной конфигурации). Шаги процесса и бизнес-компенсации (возврат платежа, отмена заказа и т.п.) по-прежнему проектирует и пишет разработчик; Saga сама не гарантирует автоматический успешный откат.

Axon популярен в enterprise-проектах где DDD и Event Sourcing являются основой архитектуры.

Примеры на этой странице соответствуют API Axon Framework 4.x (`@Saga`, `@SagaEventHandler`, `@Aggregate`). В Axon Framework 5.0 Saga в прежнем виде отсутствует, замена по документации 5.0 ещё не выпущена; для 5.x сверяться с документацией используемой версии.

## Event Sourcing — фундамент Axon
Event Sourcing представляет собой паттерн где состояние объекта не хранится напрямую. Вместо этого хранится история всех событий которые привели к этому состоянию. Текущее состояние восстанавливается путём воспроизведения всех событий с начала.

**Обычный подход (хранение состояния):**
```
accounts таблица:
id=42, balance=1500
```

**Event Sourcing (хранение событий):**
```
events таблица:
id=42, ACCOUNT_CREATED,  amount=0
id=42, MONEY_DEPOSITED,  amount=2000
id=42, MONEY_WITHDRAWN,  amount=500
-- текущий баланс: 0 + 2000 - 500 = 1500
```

**Преимущества:**
- полная история изменений (аудит из коробки);
- возможность восстановить состояние на любой момент времени;
- удобно строить аналитику по событиям.

**Недостатки:**
- восстановление состояния медленнее (нужно проиграть все события);
- сложнее запрашивать текущее состояние, это решается через **проекции** (отдельные read-модели).

## Что берёт на себя Axon
- Хранение событий (Event Store).
- Восстановление состояния Aggregate из событий (для event-sourced aggregate). Axon поддерживает и state-stored aggregates, Event Sourcing для Aggregate не обязателен.
- Управление жизненным циклом Saga.
- Маршрутизацию команд и событий между компонентами.

## Основные концепции
### Aggregate
Объект который принимает команды и генерирует события. Состояние восстанавливается из событий:

```java
@Aggregate
public class OrderAggregate {

    @AggregateIdentifier
    private String orderId;
    private OrderStatus status;

    // Обработчик команды (принимает команду, генерирует событие)
    @CommandHandler
    public OrderAggregate(CreateOrderCommand command) {
        AggregateLifecycle.apply(new OrderCreatedEvent(
            command.getOrderId(),
            command.getUserId(),
            command.getAmount()
        ));
    }

    // Обработчик события (меняет состояние агрегата)
    @EventSourcingHandler
    public void on(OrderCreatedEvent event) {
        this.orderId = event.getOrderId();
        this.status = OrderStatus.CREATED;
    }
}
```

### Saga
Отдельный класс который слушает события и отправляет команды. Управляет распределённой транзакцией и компенсирующими действиями:

```java
@Saga
public class OrderSaga {

    @Autowired
    private transient CommandGateway commandGateway;

    @StartSaga
    @SagaEventHandler(associationProperty = "orderId")
    public void on(OrderCreatedEvent event) {
        // заказ создан (отправляем команду списать деньги)
        commandGateway.send(new ProcessPaymentCommand(
            event.getOrderId(),
            event.getAmount()
        ));
    }

    @SagaEventHandler(associationProperty = "orderId")
    public void on(PaymentCompletedEvent event) {
        // деньги списаны (резервируем товар)
        commandGateway.send(new ReserveStockCommand(event.getOrderId()));
    }

    @SagaEventHandler(associationProperty = "orderId")
    public void on(StockFailedEvent event) {
        // товара нет -> компенсируем (возвращаем деньги)
        commandGateway.send(new RefundPaymentCommand(event.getOrderId()));
    }

    @EndSaga
    @SagaEventHandler(associationProperty = "orderId")
    public void on(OrderConfirmedEvent event) {
        // всё прошло успешно (Saga завершена)
    }
}
```

Состояние Saga хранится в SagaStore. В Axon 4.x при конфигурации без явного SagaStore используется InMemorySagaStore (состояние теряется при перезапуске); Spring Boot starter при наличии JPA автоматически настраивает JpaSagaStore, поэтому важно проверять, какое хранилище фактически используется. Команды компенсации (например, `RefundPaymentCommand`) и их обработчики пишет разработчик. Общее описание Saga, оркестрации, хореографии и гарантий: [System-Design: Распределённые транзакции и Saga](https://github.com/darmoise/backend-wiki/wiki/System-Design#%D1%80%D0%B0%D1%81%D0%BF%D1%80%D0%B5%D0%B4%D0%B5%D0%BB%D1%91%D0%BD%D0%BD%D1%8B%D0%B5-%D1%82%D1%80%D0%B0%D0%BD%D0%B7%D0%B0%D0%BA%D1%86%D0%B8%D0%B8-%D0%B8-saga).

### Command Bus / Event Bus
Axon сам маршрутизирует команды и события между компонентами. Не нужно вручную настраивать Kafka топики для каждого события.

```java
// Отправка команды
commandGateway.send(new CreateOrderCommand(orderId, userId, amount));

// Публикация события происходит внутри Aggregate через AggregateLifecycle.apply()
```

## Когда Axon, когда просто Kafka

| | Axon | Kafka + свой оркестратор |
|---|---|---|
| Сложность настройки | Высокая | Средняя |
| Event Sourcing из коробки | ✅ | ❌ |
| Saga: инфраструктура (lifecycle, persistence) | ✅ из коробки; шаги и компенсации вручную | ❌ вручную |
| Популярность в РФ | Низкая | Высокая |
| Когда | Enterprise, DDD в основе архитектуры | Большинство проектов |
