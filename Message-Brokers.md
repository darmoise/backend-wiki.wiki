# Kafka vs RabbitMQ
Основное отличие между ними в том, что в RabbitMQ используется push подход, а в Kafka - pull. RabbitMQ проталкивает сообщения получателям, это может переполнить получателей, если сообщения прибудут в очередь быстрее, чем получатели смогут их обработать. Чтобы избежать переполнение, получатель может настроить предел предварительной выборки - по сути это ограничение на количество скопившихся неподтвержденных получателем сообщений. 

Kafka использует publish-subscribe модель, где producer'ы публикуют сообщения в топики, and consumer'ы подписываются на эти топики для получения сообщений.
В свою очередь Kafka, вместо того, чтобы помещать сообщения в очередь FIFO и отслеживать сообщения в очереди, Kafka просто добавляет их в журнал и все. Сообщение остается вне зависимости от того, будет ли оно получено один или несколько раз. Каждый получатель отслеживает, где она находится в журнале: имеется указатель на последнее полученное сообщение и этот указатель называется адресом смещения. 

## Когда что выбирать
| | Kafka | RabbitMQ |
|---|---|---|
| Модель | Pull (консьюмер сам забирает) | Push (брокер проталкивает) |
| Хранение сообщений | Долгосрочное (дни, недели) | До успешной обработки |
| Порядок | Гарантирован внутри партиции | Гарантирован внутри очереди |
| Пропускная способность | Очень высокая (млн сообщений/сек) | Высокая (тысячи/сек) |
| Повторное чтение | можно перечитать с любого offset | сообщение удаляется после ack |
| Routing | Простой (по топику/партиции) | Гибкий (exchange, binding, routing key) |
| Exactly-once | через транзакции | at-least-once |
| Когда выбирать | Event streaming, аналитика, CDC, audit log | Task queue, RPC, сложный routing |

# Kafka
Kafka ориентирована на обработку потоков данных и является распределенной платформой для публикации, хранения и чтения событий. 
Kafka хранит сообщения в течение настроенного retention-периода или пока не будет достигнут лимит по размеру сегментов. Это позволяет обрабатывать и анализировать данные в любой момент времени, даже после их передачи. 

Подходит для сценариев, где данные передаются между компонентами в виде непрерывных потоков событий, а также для аналитики в реальном времени (больше похожа на шину, чем на очередь).

## Ключевые отличия от традицинных баз данных:
1. Ориентация на потоковую обработку данных.
2. Сохранение данных, как событий - Kafka не поддерживает полнотекстовый поиск или выполнение сложных запросов. Вместо этого она сохраняет события и данные в своих топика для последующей обработки.
3. Сообщения вместо записей - данные организованы в виде сообщения, а не записей, как в реляционных базах данных.

## Структура данных
Сообщения в Kafka хранятся в именнованных топик, каждый топик состоит из одной и более партиций, распределенных между брокерами (брокер используется для хранения, получения и отправки сообщений, может быть множество брокеров) внутри одного кластера. Подобная распределённость важна для горизонтального масштабирования кластера, так как она позволяет клиентам писать и читать сообщения с нескольких брокеров одновременно. 

## Распределение сообщений по партициям
Kafka гарантирует порядок сообщений **только внутри одной партиции**, между партициями порядок не гарантируется.
Когда новое сообщение добавляется в топик, на самом деле оно записывается в одну из партиций этого топика. 
- Round Robin: сообщения равномерно распределяются по партициям без гарантии порядка.
- Ключевое распределение: используется хэш-функция для определения партиции по **message key**. Kafka хэширует ключ и всегда отправляет сообщения с одинаковым ключом в одну партицию.
- Произвольный выбор: продюсер самостоятельно реализует логику выбора партиции.

**Важно:** если добавить новую партицию в топик — хэш ключей пересчитается и сообщения начнут попадать в другие партиции. Исторические данные не перераспределятся. Поэтому количество партиций лучше задавать с запасом сразу.

## Репликация и лидерство
Для гарантии сохранности данных каждая партиция в Kafka может быть реплицирована n раз, где n — replication factor. Replication factor включает лидера, то есть при factor = 3 существует один лидер и две follower-реплики. Таким образом гарантируется наличие нескольких копий данных, хранящихся на разных брокерах.
У каждой партиции есть «лидер» (Leader) — брокер, который работает с клиентами. Именно лидер работает с продюсерами и в общем случае отдаёт сообщения консьюмерам. Набор (список) реплик, которые синхронизированы (т.е. не отстают от него по оффсету) с лидером партиции называют ISR (In-Sync Replicas).
К лидеру осуществляют запросы фолловеры (Follower) — брокеры, которые хранят реплику всех данных партиций. Сообщения всегда отправляются лидеру и, в общем случае, читаются с лидера. Поэтому если все лидер-реплики партиций окажутся на одном узле кластера, то этот узел станет самым нагруженным, а остальные будут просто отдыхать. В этом случае надо вручную перебалансировать кластер.
Чтобы понять, кто является лидером партиции, перед записью и чтением клиенты делают запрос метаданных от брокера. Причём они могут подключаться к любому брокеру в кластере. 

## Основная структура данных в Kafka
Основная структура данных в Kafka — это распределённый, реплицируемый лог. Каждая партиция — это и есть тот самый реплицируемый лог, который хранится на диске. Каждое новое сообщение, отправленное продюсером в партицию, сохраняется в «голову» этого лога и получает свой уникальный, монотонно возрастающий offset (64-битное число, которое назначается самим брокером).
Время гарантированного хранения данных на брокере **можно контролировать с помощью специальных настроек**. Важно учитывать, что очистка в Kafka может настраиваться не только по времени, но и по размеру, а для compacted topic дополнительно действует log compaction по ключу. Обычной практикой является автоматическая очистка по retention-политике, а не удаление отдельных сообщений вручную.

## Гарантии доставки
Существуют три уровня гарантий доставки в Kafka.

### At-most-once
Сообщение доставляется не более одного раза (отправил и забыл). Повторов нет, потери допустимы. Подходит для метрик, логов, аналитики — где потеря нескольких сообщений некритична.

**_Как работает:_**
```
Producer отправил -> не получил подтверждение -> не повторил
Результат: сообщение потеряно
```

**_Пример:_**
```java
/**
 * Конфигурация Producer'а
 * Не ждем подтверждения от брокера
 * При ошибке не делаем повторов
 */
props.put(ProducerConfig.ACKS_CONFIG, "0"); 
props.put(ProducerConfig.RETRIES_CONFIG, 0);

/**
 * Consumer
 * Коммитит offset ДО обработки => если при обработке будет выброшено исключение, 
 * сообщение будет потеряно и повторно не придет
 */
@KafkaListener(topics = "orders")
public void consume(ConsumerRecord<String, String> record) {
    acknowledgment.acknowledge();              
    orderService.process(record.value());
}
```

## At-least-once
Сообщение доставляется хотя бы один раз, но возможны дубли. Дефолтное поведение в большинстве систем. Подходит для большинства случаев если обработчик идемпотентен (повторная обработка не вредит).

**_Как работает:_**
```
Producer отправил -> брокер сохранил -> подтверждение потерялось -> Producer повторил
Результат: сообщение в топике дважды
```

**_Пример:_**
```java
/**
 * Конфигурация Consumer'а:
 * Ждет подтверждения от всех ISR (In-Sync Replicas);
 * При ошибке делаем повтор;
 * Идемпотентность выключена => возможны дубли.
 */
props.put(ProducerConfig.ACKS_CONFIG, "all");                
props.put(ProducerConfig.RETRIES_CONFIG, Integer.MAX_VALUE); 
props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, false);

/**
 * Consumer:
 * Сначала производится обработка сообщения;
 * Затем производится commit offset'а => если при обработке будет выброшено исключение, 
 * при рестарте сообщение будет прочитано вновь, таким образом возможны дубли
 */
@KafkaListener(topics = "orders")
public void consume(ConsumerRecord<String, String> record) {
    orderService.process(record.value());

    acknowledgment.acknowledge();
}
```

### Exactly-once
#### Идемпотентный Producer
Чтобы избежать дублей при повторной отправке включается идемпотентность (свойство операции или действия, при котором их многократное повторение приводит к тому же результату, что и однократное, не изменяя состояние системы дальше).
```java
/**
  * автоматически устанавливает:
  * acks = all
  * retries = Integer.MAX_VALUE
  * max.in.flight.requests.per.connection = 5
  */
props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
```

Брокер присваивает каждому producer'у `producer_id` и отслеживает `sequence_number` каждого сообщения. Если приходит сообщение с уже известным sequence — брокер его игнорирует. Дубль не записывается.
```
Producer (id=1) отправляет:
  seq=1: msg_A -> брокер сохранил
  seq=2: msg_B -> сеть упала, Producer не получил подтверждение
  seq=2: msg_B -> повторная отправка
  Брокер: seq=2 уже видел от producer_id=1 -> игнорирую
```

Идемпотентность защищает от дублей **только в рамках одной сессии** producer'а. При рестарте producer получает новый `producer_id`.

#### Kafka Transactions
Для exactly-once между несколькими топиками или между producer и consumer — используются транзакции.
На стороне консьюмера, при этом, нужно читать только закоммиченные сообщения.
```java
/**
 * Конфигурация
 * Producer 
 * transactional.id должен быть уникальным и стабильным между перезапусками
 */
props.put(ProducerConfig.TRANSACTIONAL_ID_CONFIG, "my-service-producer-1");
producer.initTransactions();

/**
 * Конфигурация
 * Consumer
 * read_uncommitted (default): читает все, включая незакоммиченные транзакции
 * read_committed: читает только успешно закоммиченные
 */
props.put(ConsumerConfig.ISOLATION_LEVEL_CONFIG, "read_committed");

// сам producer
try {
    producer.beginTransaction();

    // читаем из входного топика и пишем в выходной — атомарно
    producer.send(new ProducerRecord<>("output-topic", key, value));

    // коммитим офсеты входного топика вместе с транзакцией
    producer.sendOffsetsToTransaction(offsets, consumerGroupMetadata);

    producer.commitTransaction();   // всё или ничего
} catch (Exception e) {
    producer.abortTransaction();    // откат
}
```

В свою очередь, в Spring Kafka это реализуется следующим образом:
```java
import org.springframework.transaction.annotation.Transactional;
...

@Bean
public KafkaTransactionManager<String, String> kafkaTransactionManager(ProducerFactory<String, String> producerFactory) {
    return new KafkaTransactionManager<>(producerFactory);
}

@Transactional("kafkaTransactionManager")
public void processAndForward(String message) {
    kafkaTemplate.send("output-topic", message);
}
```

## Retry Policy и Dead Letter Topic (DLT)
В отличие от RabbitMQ, в Kafka нет встроенного механизма retry на уровне брокера. Retry реализуется на стороне консьюмера.
**Важно:** нельзя просто пропустить сообщение и перейти к следующему — это нарушит порядок. Поэтому retry в Kafka блокирует партицию пока сообщение не обработано или не отправлено в DLT.

**_Пример:_**
```java
// Конфигурация
// Подключение к фабрике консьюмеров
@Bean
public ConcurrentKafkaListenerContainerFactory<String, String> kafkaListenerContainerFactory(
    ConsumerFactory<String, String> consumerFactory,
    DefaultErrorHandler errorHandler) {

    ConcurrentKafkaListenerContainerFactory<String, String> factory =
        new ConcurrentKafkaListenerContainerFactory<>();
    factory.setConsumerFactory(consumerFactory);
    factory.setCommonErrorHandler(errorHandler);
    return factory;
}

@Bean
public DefaultErrorHandler errorHandler(KafkaTemplate<String, String> kafkaTemplate) {
    // куда отправлять после исчерпания попыток
    DeadLetterPublishingRecoverer recoverer =
        new DeadLetterPublishingRecoverer(kafkaTemplate,
            (record, ex) -> new TopicPartition(
                record.topic() + ".DLT",   // топик-источник + ".DLT"
                record.partition()          // в ту же партицию
            ));

    // exponential backoff: 1 сек -> 2 сек -> 4 сек, максимум 3 попытки
    ExponentialBackOffWithMaxRetries backOff =
        new ExponentialBackOffWithMaxRetries(3);
    backOff.setInitialInterval(1000);
    backOff.setMultiplier(2.0);
    backOff.setMaxInterval(10000);

    DefaultErrorHandler handler = new DefaultErrorHandler(recoverer, backOff);

    // некоторые исключения не стоит ретраить — сразу в DLT
    handler.addNotRetryableExceptions(
        JsonParseException.class,          // невалидный JSON — retry бесполезен
        IllegalArgumentException.class
    );

    return handler;
}

/**
 * Консьюмер DLT представляет собой отдельный listener для разбора проблемных сообщений:
 */
@KafkaListener(topics = "orders.DLT", groupId = "orders-dlt-group")
public void handleDlt(
    @Payload String message,
    @Header(KafkaHeaders.RECEIVED_TOPIC) String topic,
    @Header(KafkaHeaders.EXCEPTION_MESSAGE) String errorMessage) {

    log.error("Сообщение не удалось обработать. Топик: {}, Ошибка: {}", topic, errorMessage);
}
```

## Consumer groups
### Структура группы
Каждый консьюмер Kafka обычно является частью какой-нибудь консьюмер-группы. Каждая группа имеет уникальное название и регистрируется брокерами в кластере Kafka. 

### Распределение партиций
Каждый консюмер обрабатывает одну или несколько партиций. Если партиций больше, чем консюмеров, часть консьюмеров будет обрабатывать несколько партиций. Если 6 партиций и 3 консюмера, то каждый консюмер будет обрабатывать примерно по две партиции. Возможен сценарий, когда несколько потребителей (consumer instances) принадлежат одной и той же группе, Kafka автоматически распределяет партиции между ними. Т.е., таким образом, несколько инстансов одного сервиса внутри одной consumer group могут параллельно читать данные из одного топика. Если же нужны независимые чтения одного и того же потока разными сервисами, для этого обычно используются разные consumer group.

### Перераспределение партиций (ребалансировка)
Ребалансировкой называют перераспределение партиций между консьюмерами в группе. Происходит когда:
- новый консьюмер присоединяется к группе;
- консьюмер упал или отключился;
- добавлены новые партиции в топик.

**_Пример_:**
| Консьюмер | До rebalance | После падения consumer-2 |
|---|---|---|
| consumer-1 | p0, p1 | p0, p1, p2, p3 |
| consumer-2 | p2, p3 | упал |
| consumer-3 | p4, p5 | p4, p5 |

Стоит отметить проблему **STW (Stop-The-World)**, когда во время rebalance **все** консьюмеры группы останавливают обработку (это может длиться секунды).
Также могут происходить ложные (лишние) ребалансировка в следующих случаях:
1. консьюмер не успевает отправить heartbeat -> брокер считает его мёртвым;
2. консьюмер слишком долго обрабатывает сообщение -> превышает `max.poll.interval.ms`.

#### Конфигурация:
```java
// Как часто консьюмер шлёт heartbeat брокеру
props.put(ConsumerConfig.HEARTBEAT_INTERVAL_MS_CONFIG, 3000); // 3 сек

// Если брокер не получил heartbeat за это время, консьюмер считается мёртвым
props.put(ConsumerConfig.SESSION_TIMEOUT_MS_CONFIG, 10000); // 10 сек

// Максимальное время между двумя poll(), если превышено, консьюмер исключается из группы
props.put(ConsumerConfig.MAX_POLL_INTERVAL_MS_CONFIG, 300000); // 5 минут

// Сколько записей возвращает один poll() — уменьшить если обработка медленная
props.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, 100);
```

### Обработка сообщений
Данные из одного и того же топика могут считываться множеством консьюмер-групп одновременно. Когда несколько консьюмеров читают данные из Kafka и являются членами одной и той же группы, то каждый из них получает сообщения из разных партиций топика, таким образом распределяя нагрузку. Если консьюмеры не справляются с текущим объёмом данных, то следует добавить новую партицию в топик. **Если один из консюмеров в группе упадет, то партиции автоматически распределятся между оставшимися консюмерами в группе.** Если же консьюмеров больше, чем партиций, часть консьюмеров будет простаивать и не получит ни одной партиции.

### Управление офсетами
Каждое сообщение партиции имеет уникальный монотонно возврастающий оффсет. Именно этот оффсет и используется консюмерами для сохранения партиций. 
Консьюмер делает специальный запрос к брокеру, так называемый offset-commit с указанием своей группы, идентификатора топик-партиции и, собственно, офсета, который должен быть отмечен как обработанный. Брокер сохраняет эту информацию в своём собственном специальном топике. При рестарте консьюмер запрашивает у сервера последний закоммиченный офсет для нужной топик-партиции, и просто продолжает чтение сообщений с этой позиции.

**_Пример:_**
Консьюмер в группе email-service-group, читающий партицию p1 в топике registrations, успешно обработал три сообщения с офсетами 0, 1 и 2. Для сохранения позиций консьюмер делает запрос к брокеру, коммитя офсет 3. В случае рестарта консьюмер запросит свою последнюю закоммиченную позицию у брокера и получит в ответе 3. После чего начнёт читать данные с этого офсета. 

## Producer
У отправителя есть опции отправки — acks. Она принимает параметры 0 (отправителя не интересует подтверждение доставки и сообщения могут теряться), 1 (отправитель ожидает подтверждения доставки сообщения) и −1/all (отправитель ждет синхронизации сообщения между всеми ISR-репликами лидер-реплики).

## Приоритизация сообщений в Kafka
Kafka сама по себе не является брокером с классическими приоритетными очередями. Если требуется ускоренно обрабатывать отдельный класс сообщений, например VIP-события, обычно используют один из следующих подходов:
1. Выделяют отдельный топик для приоритетного трафика и отдельную consumer group или отдельный сервис для его обработки.
2. Выделяют отдельные партиции или отдельный producer-routing по ключу, если это согласуется с требованиями по порядку.
3. Делают промежуточную маршрутизацию: обычный consumer читает основной топик, отбирает приоритетные сообщения и публикует их в отдельный topик ускоренной обработки.

С практической точки зрения наиболее прозрачным и управляемым обычно является отдельный топик для приоритетного потока, потому что он не смешивает разные SLA в одной и той же очереди обработки.

## Apache ZooKeeper
ZooKeeper исторически использовался Kafka как внешнее хранилище метаданных и механизм координации кластера. Через него отслеживались живые брокеры, контроллер кластера, состояние лидеров партиций и их реплик. Важно обратить внимание, что в современных версиях Kafka основной архитектурой является **KRaft** mode, где Kafka больше не требует обязательного ZooKeeper и хранит метаданные внутри собственного quorum-контроллера. Поэтому знание ZooKeeper полезно как исторический и legacy-контекст, но для новых установок нужно помнить про KRaft.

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