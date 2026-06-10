# Message Brokers
Message broker представляет собой инфраструктурный компонент для обмена сообщениями между частями системы. Практический смысл состоит в том, что producer может передать работу или событие не напрямую конкретному consumer, а через промежуточный слой.

Брокеры обычно используют для следующих задач:
1. асинхронная интеграция сервисов;
2. сглаживание пиков нагрузки;
3. доставка событий между bounded context;
4. фоновые задачи;
5. fan-out, когда одно событие нужно нескольким независимым обработчикам;
6. повышение устойчивости при временной недоступности downstream-сервисов.

Важно различать два больших класса задач:
1. очередь задач, где сообщение обычно должно быть обработано одним worker и удалено после подтверждения;
2. поток событий, где сообщение сохраняется в логе и может быть прочитано разными consumer group независимо.

# Kafka vs RabbitMQ
Kafka и RabbitMQ решают пересекающиеся, но не одинаковые задачи.

RabbitMQ ближе к классическому брокеру очередей. Он хорошо подходит для task queue, гибкого routing, RPC-подобных сценариев и случаев, где сообщение после успешной обработки обычно исчезает из очереди.

Kafka ближе к распределенному журналу событий. Она хорошо подходит для event streaming, CDC, audit log, аналитики, интеграции множества независимых consumer group и повторного чтения истории.

| Критерий | Kafka | RabbitMQ |
|---|---|---|
| Базовая модель | Распределенный append-only log | Очереди и exchange routing |
| Получение сообщений | Pull: consumer сам делает poll | Обычно push: broker доставляет consumer |
| Хранение | По retention, размеру или compaction | Обычно до ack или истечения TTL |
| Повторное чтение | Да, через offset и retention | Обычно нет после ack |
| Порядок | Внутри partition | Внутри queue при аккуратной настройке |
| Масштабирование consumer | Через partitions и consumer group | Через несколько consumer на queue |
| Routing | Простое: topic, key, partition | Гибкое: exchange, binding, routing key |
| Типичный use case | События, CDC, audit, stream processing | Очередь задач, routing, request reply |
| Риск при проблемном сообщении | Может заблокировать partition до retry или DLT | Может зациклиться в retry или уйти в DLQ |

# Когда что выбирать
Kafka обычно выбирают, если важны:
1. высокая пропускная способность;
2. независимые consumer group;
3. повторное чтение событий;
4. хранение истории за retention-период;
5. порядок по бизнес-ключу внутри partition;
6. интеграция через события, CDC или outbox.

RabbitMQ обычно выбирают, если важны:
1. гибкий routing;
2. классическая очередь задач;
3. разные exchange-модели;
4. простая доставка work item одному worker;
5. delayed retry и dead-letter механика вокруг очередей;
6. сценарии, где stream history не нужна.

Для подробной методички по Kafka лучше использовать отдельный файл: `Kafka.md`.

# RabbitMQ
## Queue
_Очередь (queue)_ — последовательная структура данных, которая **хранит ссылки** на сообщения и отдает копии сообщений _потребителям (consumers)_. Одна _очередь_ может использоваться несколькими _потребителями_.

### Пример создания очереди
```java
@Configuration
public class RabbitConfiguration {
    private static final String QUEUE_NAME = "queue.user";

    @Bean
    public Queue userQueue() {
        return new Queue(
            QUEUE_NAME,
            false,
            false,
            true
        );
    }
}
```

### Свойства очереди
1. _Name_ — имя _очереди_;
2. _Durable_ — свойство, говорящее, что _очередь_ сохранит состояние после перезапуска брокера; 
3. _Exclusive_ — свойство, говорящее, что _очередь_ используется только одним _потребителем_;
4. _Auto-delete_ — свойство, говорящее, что _очередь_ будет удалена, когда последний _потребитель_ от нее отпишется;
5. _Arguments_ (optional) — поле используется плагинами, а также для настройки брокера (установки TTL, ограничения длины _очереди_ и др.).

## Publisher (или Producer)
_Издатель (publisher)_ публикует сообщения.

### Пример публикации сообщения
```java
@Component
@RequiredArgsConstructor
public class UserPublisher {
    private static final String QUEUE_NAME = "queue.user";
    
    private final RabbitTemplate template;
    
    public void publishUser(User user) {
        template.convertAndSend(
            QUEUE_NAME,
            user
        );
    }
}
```

## Consumer
_Потребитель (consumer)_ получает и подтверждает сообщения. Чтобы в Spring AMQP сделать метод _потребителем_ к нему нужно добавить аннотацию `@RabbitListener`.

### Некоторые свойства аннотации `@RabbitListener`:
1. _ackMode_ — правило подтверждения сообщений (AUTO, MANUAL, NONE);
2. _bindings_ — массив с именами _очередей_, _exchange_, ключами _маршрутизации (routing keys)_ и др.;
3. _concurrency_ — количество потоков обработки сообщений;
4. _containerFactory_ — имя бина `RabbitListenerContainerFactory`, который используется для создания контейнера этого листенера;
5. _errorHandler_ — обработчик исключений `RabbitListenerErrorHandler` этого метода;
6. _id_ — идентификатор данного листенера;
7. _queues_ — имена _очередей_.

## Exchange
_Exchange_ — точка обмена, в которую отправляются сообщения, затем они распределяются в одну или несколько _очередей_. Сообщения маршрутизируется в _очередь_ на основе созданных _связей (bindings)_ между ним и _очередью_.

### Default Exchange 
По умолчанию в Rabbit создается _direct exchange_ без имени, каждая _очередь_ автоматически привязывается к ней. При использовании _default exchange_, сообщение доставляется в _очередь_ с именем, равным _ключу маршрутизации_ сообщения. 

### Direct Exchange
Используется, когда нужно доставить сообщение в определенн**ые** _очереди_. Сообщение отправляется в _exchange_ вместе с ключом маршрутизации.
Затем оно попадает во все _очереди_, связанные с _exchange_ эквивалентным ключом.

### Fanout Exchange
Сообщение отправляется во все _очереди_, привязанные к определенному _exchange_. Отправка происходит вне зависимости от _ключей или шаблонов маршрутизации_.

### Topic Exchange
Принцип работы аналогичен _direct exchange_, но маршрутизация осуществляется в соответствии с _шаблоном (маской) маршрутизации_. В _шаблоне_ используются такие символы, как точка, звездочка и решетка:
* `.` — используется для разделения слов; 
* `*` — может быть заменен на ровно одно слово;
* `#` — может быть заменен на ноль или более слов.

### Header Exchange
Данный _exchange_ вместо ключа маршрутизации использует _заголовки_ (пары _ключ-значение_) для привязки к определенной _очереди_. Сообщение отправляется в _exchange_ вместе с _заголовками_, затем оно попадает в _очереди_, связанные с _exchange_ эквивалентными _заголовками_.

Следует обратить внимание на заголовок `x-match`, добавляемый при _связке (binding)_ _exchange_ и _очереди_. Он определяет должны ли совпадать все _заголовки_ (значение `all`) или только хотя бы один (значение `any`). По умолчанию для этого _заголовка_ установлено значение `all`. 

Если для привязывания _очереди_ к _exchange_ используется `BindingBuilder`, правило совпадения _заголовков_ устанавливается при помощи `where`, `whereAll` и `whereAny`.

### Пример
```java
private static final String EXCHANGE_NAME = "exchange.user";

@Bean
public DirectExchange producerServiceDirectExchange() {
    return new DirectExchange(EXCHANGE_NAME);
}
```

## Binding
_Binding_ — правило, которое сообщает _exchange_ в какую из _queue_ эти сообщения должны попадать.
## Пример
```java
@Bean
public Binding fanoutQueueBinding(
    final FanoutExchange fanoutExchange,
    final Queue fanoutQueue
) {
    return BindingBuilder.bind(fanoutQueue)
                         .to(producerServiceFanoutExchange);
}
```

## Acknowledgment (ack, подтверждение обработки)
Когда консьюмер получил сообщение, RabbitMQ не знает обработал ли он его успешно. Ack — явное подтверждение "я обработал, можешь удалить из очереди".

**Три режима (`ackMode`):**
- **`NONE`**: RabbitMQ удаляет сообщение сразу после отправки, не дожидаясь подтверждения; самый быстрый, но если консьюмер упал, то сообщение будет потеряно;
- **`AUTO`** (дефолт в Spring): Spring автоматически отправляет ack если метод завершился без исключения, nack если выбросилось исключение;
- **`MANUAL`** — разработчик явно в коде прописывает отправку ack:
```java
@RabbitListener(queues = "queue.orders", ackMode = "MANUAL")
public void process(Order order, Channel channel, @Header(AmqpHeaders.DELIVERY_TAG) long tag) throws IOException {
    try {
        orderService.handle(order);
        channel.basicAck(tag, false);         // ошибок нет -> подтверждаем
    } catch (Exception e) {
        // ошибка -> вернуть в очередь, 
        // где false = только это сообщение, а true = requeue (вернуть в очередь)
        channel.basicNack(tag, false, true);
    }
}
```

## Retry Policy — повторные попытки
Если консьюмер выбросил исключение, сообщение можно вернуть в очередь и попробовать снова. В Spring AMQP настраивается через `RetryInterceptorBuilder`:

```java
@Bean
public SimpleRabbitListenerContainerFactory rabbitListenerContainerFactory(final ConnectionFactory connectionFactory) {

    SimpleRabbitListenerContainerFactory factory = new SimpleRabbitListenerContainerFactory();
    factory.setConnectionFactory(connectionFactory);

    factory.setAdviceChain(
        RetryInterceptorBuilder.stateless()
            .maxAttempts(3)                 // максимум 3 попытки
            .backOffOptions(
                1000,   // начальный интервал — 1 сек
                2.0,    // множитель — каждый раз в 2 раза дольше
                10000   // максимальный интервал — 10 сек
            )
            // 1-я попытка -> сразу
            // 2-я попытка -> через 1 сек
            // 3-я попытка -> через 2 сек
            // после 3-й -> recoveryCallback
            .recoveryCallback(ctx -> {
                // все попытки исчерпаны — отправить в DLQ
                rabbitTemplate.convertAndSend(
                    "exchange.dlx", "dlq.orders",
                    ctx.getLastThrowable().getMessage());
                return null;
            })
            .build()
    );
    return factory;
}
```

## Dead Letter Queue (DLQ)
DLQ — отдельная очередь куда попадают сообщения, которые не удалось обработать после всех retry, что позволяет не терять сообщения и разобраться с ними позже.

В RabbitMQ реализуется через **Dead Letter Exchange (DLX)** — это обычный exchange с особой ролью. 
**Сообщение попадает в DLX когда:**
- исчерпаны все retry;
- сообщение отклонено через `basicNack` с `requeue=false`;
- истёк TTL сообщения.

```java
@Configuration
public class RabbitConfig {

    // Создается DLX и DLQ
    @Bean
    public DirectExchange deadLetterExchange() {
        return new DirectExchange("exchange.dlx");
    }

    @Bean
    public Queue deadLetterQueue() {
        return new Queue("queue.orders.dlq");
    }

    @Bean
    public Binding deadLetterBinding() {
        return BindingBuilder
            .bind(deadLetterQueue())
            .to(deadLetterExchange())
            .with("dlq.orders");
    }

    // Связывание основной очереди связываем с DLX
    @Bean
    public Queue ordersQueue() {
        return QueueBuilder
            .durable("queue.orders")
            .withArgument("x-dead-letter-exchange", "exchange.dlx")   // при отказе отправляем в указанный exchange
            .withArgument("x-dead-letter-routing-key", "dlq.orders")  // с ключом dlq.orders
            .withArgument("x-message-ttl", 60000)                     // TTL 60 сек (опционально)
            .build();
    }
}
```

## Poisoned Message — ядовитое сообщение
Сообщение которое **всегда** вызывает исключение при обработке (невалидный JSON, неожиданная структура, баг в бизнес-логике). 
Без защиты блокирует всю очередь (консьюмер из раза в раз пытается обработать это сообщение, не давая попасть в обработку следующим за ним сообщениям):
- **Решение 1**: ограничить retry + DLQ (рекомендуется). После N попыток сообщение уходит в DLQ через `recoveryCallback`, очередь разблокируется.
- **Решение 2**: проверять `x-delivery-count`** вручную. В таком случае код будет выглядеть сл. образом:
```java
@RabbitListener(queues = "queue.orders", ackMode = "MANUAL")
public void process(
    Order order, 
    Channel channel,
    @Header(AmqpHeaders.DELIVERY_TAG) long tag,
    @Header(name = "x-delivery-count", required = false)
    Integer deliveryCount
) throws IOException {
    if (deliveryCount != null && deliveryCount > 3) {
        channel.basicNack(tag, false, false);  // requeue = false => уйдёт в DLX
        return;
    }

    try {
        orderService.handle(order);
        channel.basicAck(tag, false);
    } catch (Exception e) {
        channel.basicNack(tag, false, true);   // requeue=true => пробуем повторно
    }
}
```
- **Решение 3**: TTL на очереди. Тогда код будет выглядеть сл. образом:
```java
QueueBuilder.durable("queue.orders")
    .withArgument("x-message-ttl", 30000) // 30 сек и в DLQ
    .withArgument("x-dead-letter-exchange", "exchange.dlx")
    .build();
```

# Источники
1. https://www.codeusingjava.com/boot/rabbitexc
2. https://www.rabbitmq.com/queues.html
3. https://habr.com/ru/post/488654/
4. https://medium.com/trendyol-tech/rabbitmq-exchange-types-d7e1f51ec825
5. https://habr.com/ru/post/489086/
6. https://www.rabbitmq.com/consumers.html
7. https://habr.com/ru/company/otus/blog/500936/
8. https://docs.spring.io/spring-amqp/api/org/springframework/amqp/rabbit/annotation/RabbitListener.html
9. https://www.rabbitmq.com/publishers.html
10. https://habr.com/ru/companies/itsumma/articles/416629/
11. https://habr.com/ru/companies/itsumma/articles/416629/d