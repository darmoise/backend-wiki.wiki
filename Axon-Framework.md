# Axon Framework
Axon Framework представляет собой Java-фреймворк для реализации DDD, Event Sourcing и Saga. Берёт на себя всю инфраструктурную часть, как итог не нужно вручную писать логику оркестрации, отслеживания состояния Saga и компенсирующих транзакций.

Axon популярен в enterprise-проектах где DDD и Event Sourcing являются основой архитектуры.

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
- Восстановление состояния Aggregate из событий.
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
| Saga управление | ✅ автоматически | ❌ вручную |
| Популярность в РФ | Низкая | Высокая |
| Когда | Enterprise, DDD в основе архитектуры | Большинство проектов |
