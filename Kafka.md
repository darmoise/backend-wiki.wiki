# Kafka
Kafka представляет собой распределенную платформу для хранения и чтения событий. Практический смысл состоит в том, что события записываются в append-only log, а consumer-ы читают этот log в своем темпе.

Kafka полезна не только как транспорт между сервисами. Она часто становится общей событийной шиной для backend-системы: сервисы публикуют факты, другие сервисы строят проекции, запускают бизнес-процессы, обновляют кеши, отправляют уведомления или пишут аналитику.

# Базовая модель
Основные элементы Kafka:
1. topic: логическое имя потока событий;
2. partition: физический append-only log внутри topic;
3. offset: монотонно возрастающая позиция сообщения внутри partition;
4. broker: узел Kafka-кластера;
5. producer: клиент, который пишет сообщения;
6. consumer: клиент, который читает сообщения;
7. consumer group: группа consumer-ов, между которыми Kafka распределяет partitions.

Сообщение в Kafka физически попадает не просто в topic, а в конкретную partition этого topic. Внутри partition Kafka сохраняет порядок записей по offset.

```text
invoice-events
  partition-0: offset 0, 1, 2, 3
  partition-1: offset 0, 1, 2, 3
  partition-2: offset 0, 1, 2, 3
```

Offset имеет смысл только внутри конкретной partition. Offset `10` в `partition-0` и offset `10` в `partition-1` являются разными позициями.

# Topic, partition и порядок
Kafka гарантирует порядок только внутри одной partition.

Если producer отправляет события с ключом:

```text
key = invoiceId
```

то все события с одинаковым `invoiceId` будут попадать в одну partition, пока не меняется количество partitions и используется один и тот же partitioner.

Пример:

```text
key=inv-777, value=INVOICE_CREATED -> partition-3, offset 100
key=inv-777, value=INVOICE_PAID    -> partition-3, offset 101
key=inv-777, value=INVOICE_CLOSED  -> partition-3, offset 102
```

Для одного invoice порядок будет сохранен:

```text
CREATED -> PAID -> CLOSED
```

Между разными invoice глобального порядка нет. Это нормальная модель Kafka: разные ключи могут попасть в разные partitions и обрабатываться параллельно.

## Что может сломать порядок
Порядок по бизнес-ключу может сломаться в следующих случаях:
1. часть событий отправляется с `key = invoiceId`, а часть с `key = null`;
2. разные типы событий используют разные ключи, например `invoiceId` и `customerId`;
3. количество partitions увеличили после запуска topic;
4. события одного invoice пишут разные producer-ы без единого бизнес-порядка;
5. consumer внутри одной partition отдает записи в thread pool и обрабатывает их параллельно;
6. retry topic или DLT возвращает старое событие позже нового;
7. producer настроен так, что retry может привести к дублям или переупорядочиванию batch-ей.

Увеличение количества partitions является особенно важной production-ловушкой. Hash от того же ключа при новом числе partitions может начать указывать на другую partition. Старые события останутся в старой partition, новые события по тому же ключу могут попасть в новую partition. Поэтому для topic, где важен порядок по ключу, количество partitions лучше выбирать с запасом заранее.

# Consumer group
Consumer group позволяет нескольким instances одного сервиса параллельно читать один topic.

Правило Kafka:

```text
Внутри одной consumer group одна partition назначается только одному consumer instance.
```

Если topic имеет 6 partitions и в group 3 consumer-а, Kafka примерно распределит partitions так:

```text
consumer-1 -> partition-0, partition-1
consumer-2 -> partition-2, partition-3
consumer-3 -> partition-4, partition-5
```

Если consumer-ов станет больше, чем partitions, лишние consumer-ы будут простаивать:

```text
6 partitions
10 consumers in the same group

6 consumers active
4 consumers idle
```

Это не ускоряет обработку, но добавляет потоки, память, heartbeats, участие в rebalance и шум в диагностике.

Если разным сервисам нужно независимо прочитать один и тот же поток событий, они должны использовать разные `group.id`.

# Spring Kafka concurrency
В Spring Kafka параметр `concurrency` задает количество Kafka consumer instances внутри одного listener container.

Пример:

```java
@KafkaListener(
    topics = "invoice-events",
    groupId = "billing-service",
    concurrency = "3"
)
public void handle(InvoiceEvent event) {
    service.process(event);
}
```

Если в Kubernetes запущено 4 pod-а, то всего в consumer group будет:

```text
4 pods * concurrency 3 = 12 consumer instances
```

Если topic имеет 6 partitions, реально читать одновременно смогут максимум 6 consumer-ов. Остальные будут idle.

Практическое правило:

```text
total consumers = pods * concurrency
active consumers <= partitions
```

`concurrency` не должен выбираться отдельно от количества partitions, connection pool и downstream-систем. Если consumer пишет в PostgreSQL, рост concurrency увеличивает количество одновременных транзакций, давление на HikariCP, lock contention и retry storms.

Для topic с 6 partitions разумные варианты:
1. `3 pods * concurrency 2 = 6 consumers`;
2. `6 pods * concurrency 1 = 6 consumers`;
3. `4 pods * concurrency 1 = 4 consumers`, если полная загрузка partitions не обязательна.

# Offset и commit
Consumer не удаляет сообщение из Kafka после чтения. Он коммитит offset для пары:

```text
consumer group + topic + partition
```

Если consumer обработал offsets `0`, `1`, `2`, он обычно коммитит offset `3`. Это означает: следующая позиция для чтения равна `3`.

Offset хранится в служебном topic Kafka. При рестарте consumer group продолжает чтение с последнего закоммиченного offset.

## `auto.offset.reset`: применяется только при отсутствии валидной позиции

`auto.offset.reset` **не сбрасывает позицию при обычном перезапуске consumer**. Если для **конкретной topic-partition** у consumer group уже есть валидный **committed offset**, consumer стартует с него независимо от `earliest` или `latest`.

Настройка используется, когда у группы **нет committed offset для этой partition** (новая группа, новое назначение partition без сохранённого offset, offset удалён: committed offsets группы без активных consumer'ов удаляются по `offsets.retention.minutes`, по умолчанию 7 суток), **либо сохранённая позиция больше недоступна/недействительна** (например, данные уже удалены по retention). Решение принимается для каждой partition отдельно, а не глобально для всей consumer group.

- `earliest`: перейти на **самый ранний ещё доступный offset** в partition (не обязательно `0`: старые records могли быть удалены);
- `latest`: перейти на текущий **log end offset**, т.е. пропустить уже доступную историю в этой partition и читать новые записи;
- `none`: не выбирать начальную позицию автоматически; при отсутствии подходящего offset consumer получит ошибку (`NoOffsetForPartitionException`);
- начиная с Kafka Clients 4.0 (KIP-1106) также поддерживается `by_duration:<ISO 8601 duration>` (например, `by_duration:P7D`): начать с позиции «сейчас минус указанная длительность»; для более старых клиентов недоступно.

```yaml
# New group: начальная позиция для каждой partition без committed offset
spring:
  kafka:
    consumer:
      group-id: payment-service-v2
      auto-offset-reset: earliest
```

**Сценарии:**

| Сценарий | Что будет |
| --- | --- |
| Та же группа, есть валидный committed offset 150 | Продолжение с 150 независимо от `earliest`/`latest` |
| Новая `group.id`, `earliest` | Чтение с раннего **доступного** offset каждой partition |
| Новая `group.id`, `latest` | Старт с конца каждой partition, без replay прошлых записей |
| Committed offset больше недоступен | Применяется reset policy; история, удалённая retention, невосстановима одним `earliest` |

Для **replay существующей группы** недостаточно сделать restart или поменять `auto.offset.reset`. Нужно **явно сбросить offsets** нужных partitions (например, административной командой при остановленных consumers) либо создать новую `group.id`, учитывая дублирующие бизнес-эффекты. `seek()`/ручное управление позициями представляют собой отдельные механизмы.

`auto.offset.reset` не следует путать с `enable.auto.commit`: первый определяет стартовую позицию при отсутствии валидного offset, второй определяет, коммитит ли consumer offsets автоматически по таймеру (см. `# Auto commit и manual ack`).

**Production gotcha:** при `latest` для partitions, добавленных после старта consumer'ов, записи, пришедшие в новую partition до того, как группа получила для неё позицию, могут быть пропущены; для таких topic нужна явная политика (`earliest`/`none`) и идемпотентная обработка. При replay помнить о retention.

# Auto commit и manual ack
Auto commit означает, что consumer может периодически коммитить offset независимо от того, завершилась ли бизнес-обработка. Для важных бизнес-сценариев это опасно.

Опасный сценарий:

```text
1. consumer получил сообщение INVOICE_PAID
2. offset успел закоммититься автоматически
3. запись в PostgreSQL упала
4. consumer перезапустился
5. Kafka считает сообщение уже обработанным
6. бизнес-эффект потерян
```

Manual ack позволяет коммитить offset только после успешной обработки.

Но есть обратный сценарий:

```text
1. consumer записал результат в PostgreSQL
2. приложение упало до commit offset
3. Kafka снова отдаст то же сообщение
4. будет повторная обработка
```

Поэтому важная обработка в Kafka почти всегда строится как at-least-once:
1. сначала выполнить бизнес-действие;
2. потом подтвердить offset;
3. сделать обработчик идемпотентным.

В Spring Kafka часто используют `AckMode.MANUAL` или `AckMode.MANUAL_IMMEDIATE`:

```java
@KafkaListener(topics = "invoice-events", groupId = "billing-service")
public void handle(InvoicePaidEvent event, Acknowledgment ack) {
    invoiceEventService.process(event);
    ack.acknowledge();
}
```

Если `process()` открывает транзакцию через `@Transactional`, важно понимать, где реально происходит commit PostgreSQL. Если `ack.acknowledge()` вызывается внутри того же метода до завершения транзакции, offset может быть подтвержден раньше, чем данные надежно записаны в БД.

Более безопасная структура:

```java
@Component
public class InvoiceKafkaListener {

    private final InvoiceEventProcessor processor;

    public InvoiceKafkaListener(InvoiceEventProcessor processor) {
        this.processor = processor;
    }

    @KafkaListener(topics = "invoice-events", groupId = "billing-service")
    public void handle(InvoicePaidEvent event, Acknowledgment ack) {
        processor.processInTransaction(event);
        ack.acknowledge();
    }
}

@Service
public class InvoiceEventProcessor {

    @Transactional
    public void processInTransaction(InvoicePaidEvent event) {
        // запись в PostgreSQL, идемпотентная проверка, бизнес-логика
    }
}
```

Здесь `ack.acknowledge()` выполняется после выхода из transactional-метода. Если транзакция упала, ack не вызывается, и сообщение будет обработано повторно или попадет в retry/DLT по настройкам error handler.

# Producer: acks, retries и idempotence
Producer durability определяется несколькими настройками.

## `acks=0`
Producer не ждет подтверждения от broker.

```text
producer отправил record
producer сразу считает send успешным
```

Потери возможны, producer может о них не узнать. Для важных бизнес-событий почти не подходит.

## `acks=1`
Leader partition должен записать сообщение и ответить producer-у.

Риск:

```text
1. leader записал сообщение
2. leader отправил ACK producer-у
3. leader упал до репликации на followers
4. новый leader был выбран из follower, который сообщение не получил
5. producer считал send успешным, но сообщение потеряно
```

## `acks=all`
При `acks=all` leader подтверждает запись, когда её подтвердили **все реплики текущего ISR**; при этом размер ISR должен быть не меньше `min.insync.replicas`, иначе запись отклоняется.

Типичная production-связка для важных событий:

```properties
replication.factor=3
min.insync.replicas=2
acks=all
enable.idempotence=true
unclean.leader.election.enable=false
```

Такой набор означает:
1. у каждой partition есть 3 replica;
2. успешная запись требует минимум 2 актуальные replica;
3. если надежно записать нельзя, producer получит ошибку;
4. retry producer-а не должен создавать дубли на уровне Kafka;
5. Kafka не должна выбирать сильно отставшую replica как leader.

## `enable.idempotence=true`
Idempotent producer защищает от дублей при retry producer-а.

Типичный сценарий без idempotence:

```text
1. producer отправил batch
2. broker batch записал
3. ACK потерялся по сети
4. producer получил timeout
5. producer повторил send
6. broker записал дубль
```

При `enable.idempotence=true` producer использует producer id, epoch и sequence number. Broker понимает, что повтор уже записанного batch-а не надо добавлять второй раз.

Важно: idempotent producer не делает всю систему exactly-once. Если приложение само два раза вызвало `kafkaTemplate.send(...)` с одним бизнес-событием, Kafka не поймет, что это бизнес-дубль. Для этого нужен `eventId` и идемпотентные consumer-ы.

# Репликация, ISR и leader election
Каждая partition имеет одну leader replica и несколько follower replicas.

Пример при `replication.factor=3`:

```text
partition-0:
  broker-1: leader
  broker-2: follower
  broker-3: follower
```

Producer пишет в leader. Followers копируют данные с leader. Набор актуальных replica называется ISR, то есть In-Sync Replicas. Leader тоже входит в ISR.

Если follower отстает слишком сильно, Kafka может убрать его из ISR. Если он догонит leader, его можно вернуть в ISR.

`min.insync.replicas` задает минимальный размер ISR, при котором producer с `acks=all` может успешно писать.

Если ISR стал меньше `min.insync.replicas`, producer получит ошибку вроде `NotEnoughReplicasException`. Это лучше, чем молча принять важное сообщение на одну replica и потерять его при сбое.

Различаются два исключения: `NotEnoughReplicasException` (ISR недостаточно до принятия записи) и `NotEnoughReplicasAfterAppendException` (ISR сократился после добавления записи leader'ом, но до выполнения гарантии; результат неоднозначен для producer). Без `enable.idempotence=true` повторная отправка может создать дубликат записи в Kafka. С idempotent producer (по умолчанию включён с Kafka 3.0) повторы внутри producer не дублируют запись, но прикладной повторный `send()` и внешние побочные эффекты (PostgreSQL, HTTP) требуют идемпотентности consumer'а.

`replication.factor` считает все replica, включая leader: при `replication.factor=3` всего три replica (leader L и followers F1, F2). Leader входит в ISR, поэтому размер ISR тоже включает leader: при `min.insync.replicas=2` достаточно leader и одного follower, а не leader и двух followers. Для `acks=all`:

```text
RF=3, minISR=2:
ISR={L,F1,F2}, acks=all → OK после подтверждения всех трёх replica из ISR
ISR={L,F1},    acks=all → OK после подтверждения обеих replica из ISR
ISR={L},       acks=all → нет успешной записи: размер ISR меньше minISR

RF=4, minISR=3:
ISR={L,F1},    acks=all → нет успешной записи: размер ISR равен 2, что меньше minISR
ISR={L,F1},    acks=1   → leader может подтвердить запись, но надёжность ниже
```

Ловушка: при трёх replica в ISR `acks=all` не означает, что достаточно любых двух ACK. `minISR` задаёт минимальный допустимый размер ISR, а `acks=all` ориентируется на весь текущий ISR. `min.insync.replicas` действует только для записей с `acks=all` и представляет собой порог для записи, а не минимальное число replica для работы кластера. При ошибке producer может повторять отправку в пределах `delivery.timeout.ms`, а не пассивно ждать возврата replica.

**Важные ограничения:** `replication.factor=3` не означает, что все три copies обязательно участвуют в текущей записи: смотрим на размер ISR. `min.insync.replicas=2` не делает replication синхронной в смысле отдельного 2PC/консенсуса между произвольными внешними системами и не гарантирует сохранность в любом мыслимом failure scenario. Настройки повышают durability ценой availability при отказах. Producer idempotence помогает избежать дублирования при retries в поддерживаемом контексте Kafka, но **не делает внешние PostgreSQL side effects exactly-once**. В версиях Kafka с включённым Eligible Leader Replicas (ELR) детали `min.insync.replicas` следует сверять с документацией конкретного кластера.

**Production scenario:** topic с RF=3, minISR=2, `acks=all`. Две followers вышли из ISR, остался один leader. Producer будет повторять отправку в пределах `retries`/`delivery.timeout.ms` (ошибки `NotEnoughReplicas*` retriable) и вернёт ошибку по исчерпании срока. Если остались две in-sync replicas, запись возможна после подтверждения обеих. Следует мониторить `UnderMinIsrPartitionCount`, ISR shrink/expand rate, ошибки и latency producer и broker health; не решать проблему автоматическим уменьшением `min.insync.replicas` без оценки риска потери данных.

## Unclean leader election
Unclean leader election означает, что Kafka может выбрать новым leader replica, которая не была в ISR и могла отставать.

Это повышает availability, но может привести к потере уже подтвержденных сообщений. Для важных бизнес-событий обычно важнее временная недоступность partition, чем потеря acknowledged records.

# Delivery semantics
В Kafka обычно обсуждают три уровня доставки.

## At-most-once
Сообщение может быть потеряно, но не будет обработано повторно.

Пример: offset коммитится до обработки, затем обработка падает. Kafka считает сообщение обработанным.

## At-least-once
Сообщение не должно потеряться, но может быть обработано повторно.

Пример: обработка успешно записала данные в PostgreSQL, но offset не успел закоммититься. После рестарта сообщение придет снова.

Это самый частый production-режим для бизнес-consumer-ов. Он требует идемпотентной обработки.

## Exactly-once в Kafka
Exactly-once в Kafka не означает, что событие магически ровно один раз дошло во все внешние системы.

Точнее:

```text
Kafka exactly-once помогает в read-process-write pipeline внутри Kafka.
```

Хороший сценарий:

```text
input topic -> consumer/process -> output topic
```

Kafka transaction позволяет атомарно записать output records и consumer offsets. Либо downstream consumer увидит результат и offset будет закоммичен, либо не увидит ничего и input record будет прочитан повторно.

Для этого используется `transactional.id` и операция `sendOffsetsToTransaction(...)`.

Общая картина гарантий доставки и роль идемпотентности: [System-Design: Гарантии доставки](https://github.com/darmoise/backend-wiki/wiki/System-Design#%D0%B3%D0%B0%D1%80%D0%B0%D0%BD%D1%82%D0%B8%D0%B8-%D0%B4%D0%BE%D1%81%D1%82%D0%B0%D0%B2%D0%BA%D0%B8).

# Kafka transactions и PostgreSQL
Kafka transactions не решают автоматически атомарность между PostgreSQL и Kafka.

Проблема состоит в том, что PostgreSQL transaction и Kafka transaction являются разными транзакционными системами. Если сначала commit Kafka, а потом падает commit PostgreSQL, событие уже видно consumer-ам, но состояние в БД не сохранено. Если сначала commit PostgreSQL, а потом падает commit Kafka, данные в БД есть, но события может не быть.

Сценарий с двумя commit всегда имеет окно отказа:

```text
commit PostgreSQL -> success
process crash
commit Kafka не выполнен
```

или:

```text
commit Kafka -> success
commit PostgreSQL -> fail
```

После успешного commit одной системы откатить его через rollback другой системы уже нельзя.

Для связки PostgreSQL и Kafka обычно используют transactional outbox.

# Transactional Outbox
Outbox pattern нужен, чтобы связать бизнес-изменение в PostgreSQL и публикацию события в Kafka без распределенной транзакции.

Общая концепция (проблема dual write, inbox, идемпотентность): [System-Design: Transactional outbox](https://github.com/darmoise/backend-wiki/wiki/System-Design#transactional-outbox).

Плохой вариант:

```java
@Transactional
public void payInvoice(UUID invoiceId) {
    Invoice invoice = repository.findById(invoiceId).orElseThrow();
    invoice.setStatus(InvoiceStatus.PAID);

    kafkaTemplate.send("invoice-events", event);
}
```

Даже если `save()` не упал сразу, ошибка может появиться позже на `flush` или commit. Kafka-сообщение уже могло уйти, а DB transaction может откатиться.

Нормальная схема outbox:

```text
В одной PostgreSQL transaction:
1. обновить invoice;
2. вставить outbox_event со статусом NEW;
3. сделать commit.
```

Пример:

```java
@Transactional
public void payInvoice(UUID invoiceId) {
    Invoice invoice = invoiceRepository.findById(invoiceId).orElseThrow();
    invoice.setStatus(InvoiceStatus.PAID);

    outboxRepository.save(new OutboxEvent(
        UUID.randomUUID(),
        "invoice-events",
        invoice.getId().toString(),
        "INVOICE_PAID",
        toJson(new InvoicePaidEvent(invoice.getId())),
        OutboxStatus.NEW
    ));
}
```

После commit отдельный publisher читает outbox и отправляет события в Kafka.

## Несколько pod-ов publisher-а
Если несколько pod-ов читают одну outbox-таблицу, они могут попытаться взять одну запись. В PostgreSQL для этого часто используют `FOR UPDATE SKIP LOCKED`.

```sql
with picked as (
    select id
    from outbox_event
    where status = 'NEW'
      and next_attempt_at <= now()
    order by created_at
    limit :limit
    for update skip locked
)
update outbox_event e
set status = 'PROCESSING',
    locked_at = now(),
    locked_by = :workerId
from picked
where e.id = picked.id
returning e.*;
```

Важно не держать DB transaction открытой во время отправки в Kafka. Лучше короткой транзакцией забрать batch и пометить `PROCESSING`, затем отправить события в Kafka, затем отдельной транзакцией пометить `PUBLISHED`.

Если pod упал после отправки в Kafka, но до `PUBLISHED`, событие будет отправлено повторно. Поэтому downstream consumer-ы должны быть идемпотентными.

Outbox обычно дает at-least-once publication, а не глобальный exactly-once во всей системе.

## CDC через Debezium
Для низкой задержки можно использовать CDC. Приложение пишет бизнес-строку и outbox-запись в PostgreSQL. Debezium читает WAL и публикует outbox events в Kafka. Тогда Spring-сервис не занимается polling outbox-таблицы.

Это не отменяет необходимости думать о schema evolution, идемпотентности и мониторинге lag.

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

Флаг `sent` относится к варианту таблицы outbox для polling: [System-Design: Transactional outbox](https://github.com/darmoise/backend-wiki/wiki/System-Design#transactional-outbox).

По сути Debezium превращает базу данных в источник событий.

# Retry, poison messages и DLT
Kafka broker не знает бизнес-смысла ошибки в consumer-е. Retry обычно реализуется на стороне consumer-а или через retry topics.

Ошибки удобно делить на retryable и non-retryable.

| Ошибка | Retry | Причина |
|---|---|---|
| PostgreSQL временно недоступен | Да | Может восстановиться |
| Deadlock или serialization failure | Да | Часто помогает повтор всей операции |
| HTTP 503, 502, 504 | Да | Downstream может восстановиться |
| Timeout внешнего HTTP-сервиса | Да | Сетевая ошибка может быть временной |
| Невалидный JSON | Нет | Повтор не исправит payload |
| Нет обязательного поля | Нет | Сообщение некорректно |
| Validation error бизнес-данных | Обычно нет | Повтор не изменит данные |
| Баг на конкретном payload | В DLT | После исправления можно переобработать |

Бесконечный blocking retry опасен. Consumer застрянет на одном offset, а следующие сообщения этой partition не будут обработаны.

```text
partition-0:
  offset 100 -> падает
  offset 101 -> ждет
  offset 102 -> ждет
```

После исчерпания попыток проблемное сообщение обычно отправляют в DLT, то есть Dead Letter Topic.

В DLT полезно сохранять:
1. original topic;
2. original partition;
3. original offset;
4. key;
5. payload;
6. exception class;
7. error message;
8. timestamp;
9. correlation id или trace id.

## Spring Kafka DefaultErrorHandler
Пример базовой настройки:

```java
@Bean
DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<Object, Object> kafkaTemplate) {
    DeadLetterPublishingRecoverer recoverer = new DeadLetterPublishingRecoverer(
        kafkaTemplate,
        (record, ex) -> new TopicPartition(record.topic() + ".DLT", record.partition())
    );

    DefaultErrorHandler handler = new DefaultErrorHandler(
        recoverer,
        new FixedBackOff(10_000L, 3L)
    );

    handler.addRetryableExceptions(
        TransientDataAccessException.class,
        RecoverableDataAccessException.class,
        SocketTimeoutException.class,
        ConnectException.class
    );

    handler.addNotRetryableExceptions(
        IllegalArgumentException.class,
        ValidationException.class,
        DeserializationException.class
    );

    return handler;
}
```

Для долгих задержек можно использовать retry topics. Но retry topics могут нарушить строгий порядок, потому что следующее сообщение из основной partition может быть обработано раньше, чем старое сообщение вернется из retry topic.

# Consumer lag
Consumer lag показывает, насколько consumer group отстает от конца topic.

Упрощенно:

```text
lag = latest offset in partition - committed offset of group
```

Если lag равен 2 000 000 сообщений, это значит, что consumer group не успевает читать или обрабатывать поток.

Типичные причины роста lag:
1. producer пишет быстрее, чем consumer обрабатывает;
2. consumer пишет в медленную PostgreSQL;
3. выросли lock waits или slow queries;
4. HikariCP заполнен и потоки ждут connection;
5. HTTP downstream отвечает медленно;
6. consumer часто retry-ит сообщения;
7. много сообщений уходит в DLT;
8. начались частые rebalance;
9. слишком большой `max.poll.records` при долгой обработке batch-а;
10. недостаточно partitions или consumer concurrency;
11. приложение уперлось в CPU, GC или thread pool.

Что смотреть:
1. Kafka: lag по partitions, records consumed rate, rebalance rate, assigned partitions, commit latency;
2. Spring: время обработки listener, retry count, DLT count, ошибки десериализации, saturation executor-ов;
3. PostgreSQL: slow queries, locks, `pg_stat_activity`, `idle in transaction`, CPU, IO, connection pool;
4. HikariCP: active, idle, pending, acquire time, timeout count;
5. Kubernetes: рестарты pod-ов, readiness/liveness, CPU throttling, memory, OOMKilled.

Уменьшать lag нужно не только увеличением consumer-ов. Если bottleneck находится в PostgreSQL, рост concurrency может ухудшить ситуацию. Сначала нужно найти ограничивающий ресурс.

# Rebalance
Rebalance представляет собой перераспределение partitions между consumer-ами внутри одной consumer group.

Он происходит, когда:
1. consumer запустился;
2. consumer остановился;
3. pod рестартнулся;
4. произошел scale up или scale down;
5. consumer слишком долго не вызывает `poll()`;
6. превышен `max.poll.interval.ms`;
7. изменилось количество partitions;
8. изменился набор subscribed topic.

Частые rebalance вредны:
1. растет lag;
2. throughput становится нестабильным;
3. возможна повторная обработка;
4. часть partitions временно не читается;
5. диагностика становится сложнее.

`max.poll.interval.ms` задает максимальное время между вызовами `poll()`. Если listener взял batch и обрабатывает его дольше этого времени, consumer могут исключить из group (подробнее ниже, в разделе «max.poll.interval.ms и max.poll.records: что происходит при долгой обработке»).

Практические меры:
1. уменьшить `max.poll.records`, если batch обрабатывается долго;
2. увеличить `max.poll.interval.ms` под реальное worst-case время обработки;
3. не ставить общее количество consumer-ов сильно выше количества partitions;
4. использовать `CooperativeStickyAssignor` для более мягкого rebalance;
5. подумать про static membership, если есть стабильные identities pod-ов;
6. настроить graceful shutdown в Kubernetes;
7. не делать агрессивные liveness probes;
8. следить за PostgreSQL latency, потому что медленная БД может выбивать consumer из group.

## max.poll.interval.ms и max.poll.records: что происходит при долгой обработке
```properties
enable.auto.commit=false
max.poll.interval.ms=300000 # 5 минут (значение по умолчанию)
max.poll.records=500        # значение по умолчанию
```

Механика:
1. `KafkaConsumer.poll()` вызывает приложение, а не Kafka по расписанию. `max.poll.interval.ms` представляет собой максимально допустимый интервал между вызовами `poll()` при использовании consumer group management, а не минимальную задержку и не интервал таймера: `poll()` можно вызывать через секунду или через три минуты, но если до следующего вызова прошло больше пяти минут, это нарушение;
2. отдельно выполняются heartbeats для членства в consumer group; их наличие не заменяет прогресс через `poll()`. `heartbeat.interval.ms` с session timeout и `max.poll.interval.ms` относятся к разным механизмам;
3. `max.poll.records` ограничивает число records, возвращаемых за один вызов `poll()`, и не является лимитом общего размера внутренней fetch-загрузки. Меньшее число records обычно сокращает максимальную длительность синхронного цикла обработки, но не гарантирует предсказуемое время, если отдельные операции долго блокируются.

В Spring Kafka `poll()` вызывает listener container, а время работы listener между двумя вызовами `poll()` и есть время обработки, которое должно укладываться в `max.poll.interval.ms`.

Пример: batch из 500 records, PostgreSQL обрабатывает его 10 минут.

| Момент | Что происходит |
|---|---|
| `t=0` | `poll()` возвращает до 500 records; приложение начинает выполнять SQL |
| `t≈5 мин` | Превышен `max.poll.interval.ms=300000`, потому что новый `poll()` не был вызван |
| После превышения | При обычном динамическом членстве consumer теряет членство и partitions, а группа может перераспределить их через rebalance |
| `t=10 мин` | Обработка в PostgreSQL завершилась; запоздалый offset commit может завершиться `CommitFailedException` (проблемой поколения группы); уже обработанные records могут быть повторно доставлены другому consumer |

После превышения интервала consumer на следующем вызове `poll()` заново вступает в группу, то есть он не «мёртв навсегда».

Нюанс static membership: при `group.instance.id` после превышения `max.poll.interval.ms` consumer перестаёт слать heartbeats, но assignment может быть переназначен лишь после истечения session timeout; при новом consumer group protocol используются настройки session timeout, управляемые брокером. Поведение зависит от версии и протокола группы, обобщать без контекста не стоит.

Отдельные границы commit: `enable.auto.commit=false` означает только отсутствие автоматического commit Kafka offsets, но не означает, что PostgreSQL не сделал commit. PostgreSQL может успешно зафиксировать изменения, а Kafka offset останется неподтверждённым, и тогда обработка повторится. Поэтому нужен idempotent consumer или deduplication в одной транзакции БД, либо другая корректная гарантия обработки. Offset commit не равен commit в БД.

Варианты решения (простые меры из списка практических мер выше повторять не нужно):
1. увеличить интервал, например `max.poll.interval.ms=900000` (15 минут) при характерных 10-минутных batch: быстрый допустимый fix, но дольше замечается зависшая обработка и растёт recovery latency, а при редких превышениях проблема остаётся; значение нужно выбирать по реальному распределению времени обработки с запасом;
2. уменьшить batch, например `max.poll.records=50`, если обработка примерно пропорциональна числу records: больше вызовов `poll()` и возможный overhead, а один зависший record всё равно может превысить интервал; полезно рассмотреть batch insert и upsert в PostgreSQL, bulk operations и таймауты downstream;
3. polling loop плюс workers: consumer thread регулярно вызывает `poll()`, а длительная работа делегируется bounded worker pool с backpressure; для загруженных partitions применяются `pause` и `resume`, а `poll()` продолжает вызываться ради жизненного цикла группы. `KafkaConsumer` не thread-safe, поэтому операции consumer и commit выполняются на управляющем потоке. Нельзя коммитить offset дальше самого раннего незавершённого record в partition: нужны упорядоченные завершённые offsets, обработка revocation и rebalance, отмены, retry, bounded queue и idempotency. Это сложнее, чем увеличить timeout;
4. операционно: измерять max и percentile времени обработки batch, consumer lag, poll interval, rebalance rate и насыщение пула соединений с БД. Масштабирование consumers помогает при достаточном числе partitions, но не заменяет контроль длительности одного batch.

Пример выше относится к обычному `KafkaConsumer`, который напрямую вызывает `poll()` в приложении. В Kafka Connect жизненным циклом polling и выполнения task управляет connector framework, а доступные настройки зависят от connector и worker.

# Retention и log compaction
Retention и log compaction решают разные задачи.

```text
retention  = хранить сообщения ограниченное время или размер
compaction = хранить последнее значение по каждому key
```

## Retention
Обычный topic с `cleanup.policy=delete` хранит сообщения до истечения retention или лимита по размеру.

```properties
cleanup.policy=delete
retention.ms=604800000
```

Если retention равен 7 дням, consumer, который был выключен 10 дней, может потерять часть истории. Kafka удаляет данные по log segments, поэтому удаление не происходит отдельно для каждого сообщения ровно в момент истечения срока.

## Log compaction
Compacted topic с `cleanup.policy=compact` оставляет последнее значение по key.

Если key равен `invoiceId`, было:

```text
invoice-1 -> CREATED
invoice-1 -> PAID
invoice-1 -> CLOSED
```

После compaction может остаться:

```text
invoice-1 -> CLOSED
```

Compacted topic плохо подходит для event history, потому что промежуточные бизнес-факты могут исчезнуть. Для истории событий нужен append-only topic с retention, достаточным для требований бизнеса.

Compaction хорошо подходит для current state:
1. product catalog;
2. user settings;
3. feature flags;
4. customer profile;
5. invoice current status;
6. Kafka Streams changelog topic;
7. CDC/upsert-сценарии.

Для удаления key в compacted topic используют tombstone:

```text
key=invoice-1, value=null
```

# Schema evolution
Schema evolution важна, потому что producer и consumer-ы почти никогда не деплоятся одновременно. Consumer может читать старые сообщения, новые сообщения, отставшие сообщения или replay всей истории.

Kafka сама хранит bytes и не понимает JSON-схему. Совместимость является ответственностью контрактов, сериализации и, если используется, Schema Registry.

Безопасные правила для JSON-событий:
1. новые поля делать optional;
2. consumer-ы должны игнорировать неизвестные поля;
3. новые consumer-ы должны уметь читать старые сообщения без новых полей;
4. существующие поля не удалять без миграционного периода;
5. поля не переименовывать напрямую;
6. тип существующего поля не менять;
7. breaking changes выносить в новый event type или новый topic;
8. добавлять `schemaVersion`, если это помогает consumer-у явно выбрать ветку обработки.

Добавление optional поля обычно безопасно:

```json
{
  "eventId": "e-123",
  "eventType": "INVOICE_PAID",
  "schemaVersion": 2,
  "invoiceId": "inv-777",
  "amount": 1000,
  "currency": "RUB",
  "paidAt": "2026-06-15T10:00:00Z"
}
```

Удаление, переименование или изменение типа поля являются breaking changes. Rename технически выглядит как удаление старого поля и добавление нового.

Compatibility terms:
1. backward compatibility: новый consumer читает старые сообщения;
2. forward compatibility: старый consumer читает новые сообщения;
3. full compatibility: работают оба направления.

Для строгих контрактов лучше использовать Schema Registry с Avro, Protobuf или JSON Schema и включенной compatibility policy.

# Blue/Green и офсеты
Blue/Green переключение Kafka consumer-сервиса нужно проектировать отдельно, потому что offset принадлежит не приложению, а паре:

```text
consumer group + topic + partition
```

Сценарии:
1. Blue и Green используют один Kafka-кластер и один `group.id`: offset-ы общие, но при одновременной работе будет rebalance;
2. Blue и Green используют один Kafka-кластер, но разные `group.id`: Green не наследует offset-ы Blue;
3. Blue и Green используют разные Kafka-кластеры: offset-ы не появятся автоматически;
4. topic реплицируется между кластерами: offset в source topic и target topic не обязан совпадать.

Практически безопасные варианты:
1. остановить Blue consumer-ы, дождаться commit offset-ов, затем запустить Green consumer-ы с тем же `group.id`;
2. если Green является новой group, явно выбрать стартовую позицию и не полагаться на дефолтный `auto.offset.reset`;
3. для критичных consumer-ов использовать `auto.offset.reset=none`, чтобы отсутствие offset-а было явной ошибкой;
4. для cross-cluster migration использовать механизм checkpoint-ов consumer group offsets;
5. иметь идемпотентную обработку, потому что переключения могут дать дубликаты.

# Spring Kafka container factory
Для production-сервиса обычно создают отдельный `ConcurrentKafkaListenerContainerFactory`. Это делает retry, DLT, ack mode, фильтрацию и concurrency явной частью надежности consumer-а.

```java
@Configuration
@EnableKafka
public class BillingKafkaConsumerConfiguration {
    @Bean
    public ConsumerFactory<String, OrderEvent> ordersConsumerFactory(
        KafkaProperties kafkaProperties,
        ObjectMapper kafkaObjectMapper
    ) {
        Map<String, Object> props = new HashMap<>(kafkaProperties.buildConsumerProperties());

        JsonDeserializer<OrderEvent> valueDeserializer =
            new JsonDeserializer<>(OrderEvent.class, kafkaObjectMapper, false);

        valueDeserializer.addTrustedPackages("com.example.orders");

        return new DefaultKafkaConsumerFactory<>(
            props,
            new StringDeserializer(),
            valueDeserializer
        );
    }
    
    @Bean
    public ConcurrentKafkaListenerContainerFactory<String, InvoiceEvent> invoiceKafkaListenerContainerFactory(
        ConsumerFactory<String, InvoiceEvent> consumerFactory,
        DefaultErrorHandler errorHandler
    ) {
        ConcurrentKafkaListenerContainerFactory<String, InvoiceEvent> factory =
            new ConcurrentKafkaListenerContainerFactory<>();

        factory.setConsumerFactory(consumerFactory);
        factory.setConcurrency(3);
        factory.setCommonErrorHandler(errorHandler);
        factory.getContainerProperties().setAckMode(ContainerProperties.AckMode.MANUAL_IMMEDIATE);

        return factory;
    }

    @Bean
    DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<Object, Object> kafkaTemplate) {
        var recoverer = new DeadLetterPublishingRecoverer(
            kafkaTemplate,
            (record, ex) -> new TopicPartition(record.topic() + ".DLT", record.partition())
        );

        var backOff = new FixedBackOff(10_000L, 3L);

        var handler = new DefaultErrorHandler(recoverer, backOff);

        handler.addRetryableExceptions(
            TransientDataAccessException.class,
            RecoverableDataAccessException.class,
            SocketTimeoutException.class,
            ConnectException.class
        );

        handler.addNotRetryableExceptions(
            IllegalArgumentException.class,
            ValidationException.class,
            JsonProcessingException.class
        );

        return handler;
    }
}
```

Пример настроек:

```yaml
spring:
  kafka:
    consumer:
      group-id: billing-service
      enable-auto-commit: false
      auto-offset-reset: none
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        spring.json.trusted.packages: "com.example.billing.events"
        max.poll.records: 100
        max.poll.interval.ms: 300000
        session.timeout.ms: 45000
        heartbeat.interval.ms: 3000
        partition.assignment.strategy: org.apache.kafka.clients.consumer.CooperativeStickyAssignor
    listener:
      ack-mode: manual_immediate
      type: single
      concurrency: 3
```

На что обращать внимание:
1. `enable.auto.commit=false` для важной бизнес-обработки;
2. `auto.offset.reset=none` для production, где отсутствие offset-а должно быть явной ошибкой;
3. `max.poll.records` должен соответствовать времени обработки batch-а;
4. `max.poll.interval.ms` должен быть больше нормального worst-case времени обработки;
5. `concurrency` должен учитывать partitions и downstream capacity;
6. `DefaultErrorHandler` должен разделять retryable и non-retryable errors;
7. consumer должен быть идемпотентным.

# Spring Kafka: AckMode, commit и rebalance на практике
Раздел дополняет «Spring Kafka concurrency», «Auto commit и manual ack» и «Rebalance»: здесь собрана связка настроек listener container, которую обычно спрашивают на собеседовании по Spring Boot 3.x.

## Как устроен @KafkaListener
`@KafkaListener` регистрирует listener container, созданный `ConcurrentKafkaListenerContainerFactory`. Container представляет собой обертку над `KafkaConsumer`: он сам вызывает `poll()`, передает records в метод и делает commit offset-ов согласно `AckMode`.

Практические свойства:
1. один `KafkaConsumer` не потокобезопасен, поэтому `ConcurrentMessageListenerContainer` создает `concurrency` дочерних контейнеров, у каждого свой consumer и свой поток;
2. метод listener выполняется в потоке consumer-а, поэтому долгая обработка блокирует `poll()` и упирается в `max.poll.interval.ms`;
3. `concurrency` больше числа partitions бесполезен (подробнее в разделе «Spring Kafka concurrency»);
4. имя группы задается в `groupId` или в `spring.kafka.consumer.group-id`; разные сервисы с одним `groupId` будут делить сообщения между собой, а не получать копии.

## AckMode
`AckMode` определяет, когда container делает commit offset-ов.

| AckMode | Когда commit | Практический смысл |
|---|---|---|
| `BATCH` (по умолчанию) | После обработки всех records, полученных одним `poll()` | Меньше commit-ов; при падении повторяется весь batch |
| `RECORD` | После каждого успешно обработанного record | Меньше повторов, больше commit-ов |
| `TIME`, `COUNT`, `COUNT_TIME` | По времени или числу records | Редко нужны для критичной обработки |
| `MANUAL` | После вызова `ack.acknowledge()`, commit откладывается до конца batch | Явный контроль, но commit не мгновенный |
| `MANUAL_IMMEDIATE` | Сразу при вызове `ack.acknowledge()` | Явный контроль в момент после бизнес-действия |

Важные детали:
1. при `AckMode.MANUAL` и `MANUAL_IMMEDIATE` метод принимает параметр `Acknowledgment`;
2. container сам выставляет `enable.auto.commit=false`, но в явном виде это значение стоит зафиксировать в конфигурации (проверить по версии spring-kafka, сверить с документацией);
3. commit offset-а после успешной обработки дает at-least-once: падение между бизнес-действием и commit приводит к повтору;
4. commit до обработки дает at-most-once и потерю сообщения при падении, поэтому для платежей не используется;
5. если метод выбросил исключение, container не коммитит offset и передает ошибку в `CommonErrorHandler`; после успешного recoverer (например, публикации в DLT) `DefaultErrorHandler` коммитит offset обработанной записи (`ackAfterHandle=true` по умолчанию).

```java
@KafkaListener(topics = "transfer-commands", groupId = "transfers-service")
public void handle(ConsumerRecord<String, TransferCommand> record, Acknowledgment ack) {
    transferService.process(record.key(), record.value()); // транзакция БД внутри
    ack.acknowledge(); // commit offset только после commit БД
}
```

## Rebalance: eager и cooperative
Классический eager rebalance (`RangeAssignor`, `RoundRobinAssignor`) отзывает все partitions у всех consumer-ов и раздает заново: на время rebalance вся группа не читает. `CooperativeStickyAssignor` перераспределяет только те partitions, которые действительно переезжают, остальные consumer-ы продолжают работу. Переход с eager на cooperative требует двух rolling-перезапусков, так как стратегии должны быть совместимы (сверить с документацией для своей версии клиента).

Static membership (`group.instance.id`) позволяет pod-у перезапуститься и вернуть те же partitions без rebalance, если он вернулся раньше `session.timeout.ms`. В Kubernetes для этого нужен стабильный идентификатор, например имя pod-а в StatefulSet.

## ConsumerRebalanceListener
`ConsumerRebalanceListener` вызывается при отзыве и назначении partitions. В Spring Kafka `ConsumerAwareRebalanceListener` является интерфейсом, который расширяет `ConsumerRebalanceListener` и дает доступ к `Consumer`; регистрируется listener через `ContainerProperties.setConsumerRebalanceListener`.

Типичное применение:
1. в `onPartitionsRevoked` дозавершить обработку и закоммитить offset-ы текущих records;
2. в `onPartitionsAssigned` инициализировать локальное состояние или кэш;
3. логировать и считать метрики rebalance.

Для идемпотентной обработки с проверкой в БД такой listener обычно не нужен: повторная доставка после rebalance безопасна, потому что дубль отсекается по ключу сообщения.

## Что сказать на собеседовании про listener container и commit
1. Consumer не потокобезопасен, `concurrency` создает несколько consumer-ов в одном процессе, и их сумма по pod-ам не должна превышать число partitions;
2. Для платежей: `enable.auto.commit=false`, `MANUAL_IMMEDIATE` или `RECORD`, commit строго после commit транзакции БД;
3. Дубли после rebalance неизбежны, поэтому обработка идемпотентна, а не «мы коммитим вовремя»;
4. Долгая обработка приводит к превышению `max.poll.interval.ms`, rebalance и повторной обработке: лечится меньшим `max.poll.records`, ускорением БД, а не только ростом таймаута;
5. `CooperativeStickyAssignor` и static membership уменьшают паузы при деплоях.

# Spring Kafka: ошибки, retry topics и DLT
Раздел дополняет «Retry, poison messages и DLT» и «Spring Kafka DefaultErrorHandler». Базовый пример `DefaultErrorHandler` с `DeadLetterPublishingRecoverer` уже приведен выше, здесь разобраны детали.

## BackOff и классификация исключений
По умолчанию `DefaultErrorHandler` делает `seek` на упавшую запись и все оставшиеся записи из полученного batch, выдерживает паузу `BackOff`, после чего новый `poll()` возвращает ту же запись. Повтор без нового `poll()` (обработка на месте) включается только через `setSeekAfterError(false)`. Пауза между попытками задается `BackOff`.

| BackOff | Поведение |
|---|---|
| `FixedBackOff(interval, maxAttempts)` | Фиксированная пауза, ограниченное число повторов |
| `ExponentialBackOff(initial, multiplier)` | Растущая пауза; нужно задать `maxInterval` и `maxElapsedTime` |
| `ExponentialBackOffWithMaxRetries` | Экспоненциальная пауза с лимитом числа повторов (сверить с документацией по версии) |

Правила классификации:
1. по умолчанию часть исключений считается not retryable (например `DeserializationException`, `MessageConversionException`, `ClassCastException`, `NoSuchMethodException`), список зависит от версии;
2. `addNotRetryableExceptions` пополняет список, `addRetryableExceptions` включает повтор для конкретных типов;
3. исключение из listener оборачивается в `ListenerExecutionFailedException`, классификатор смотрит на причину (cause);
4. not retryable ошибка сразу уходит в recoverer, без пауз.

Blocking retry держит partition: пока идут повторы, остальные records этой partition ждут. В режиме по умолчанию (seek и новый `poll()`) в `max.poll.interval.ms` должны укладываться одна пауза `BackOff` и время обработки; при `setSeekAfterError(false)` в этот лимит входит сумма всех пауз. Суммарное время повторов определяет, как долго простаивает partition, поэтому `BackOff` на DefaultErrorHandler делают коротким (секунды, до десятков секунд), а долгие паузы переносят в retry topics.

## Poison pill и ErrorHandlingDeserializer
Poison pill (сообщение, которое невозможно десериализовать) без защиты вызывает исключение внутри `poll()`, consumer застревает на одном offset и бесконечно падает. `ErrorHandlingDeserializer` оборачивает настоящий десериализатор и ловит ошибку. Для record-listener контейнер видит заголовок ошибки и сразу передает `DeserializationException` в error handler, сам listener не вызывается; `DefaultErrorHandler` отправляет запись в DLT как not retryable. Только batch-listener получает запись со значением `null` и заголовком ошибки.

```yaml
spring:
  kafka:
    consumer:
      key-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.key.delegate.class: org.apache.kafka.common.serialization.StringDeserializer
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JsonDeserializer
```

## DeadLetterPublishingRecoverer и DLT
`DeadLetterPublishingRecoverer` публикует исчерпавшую попытки запись в другой topic. По умолчанию `DeadLetterPublishingRecoverer` публикует в `<topic>.DLT` (как в примерах выше), а `@RetryableTopic` по умолчанию использует суффиксы `-retry` и `-dlt`. Это два разных механизма с разными именами, поэтому имя DLT лучше задать явно, а число partitions в DLT сделать не меньше исходного topic (иначе при адресации «та же partition» публикация упадет).

В заголовки записи Spring добавляет:
1. `kafka_dlt-original-topic`, `kafka_dlt-original-partition`, `kafka_dlt-original-offset`;
2. `kafka_dlt-exception-fqcn`, `kafka_dlt-exception-message`, `kafka_dlt-exception-stacktrace`;
3. `kafka_dlt-original-timestamp`.

Точные имена заголовков сверить с документацией используемой версии.

## @RetryableTopic: non-blocking retry
`@RetryableTopic` создает цепочку retry topics, например `orders-retry-0`, `orders-retry-1` и итоговый `orders-dlt`. Неуспешное сообщение публикуется в retry topic с задержкой, а основная partition продолжает двигаться вперед.

```java
@RetryableTopic(
    attempts = "4",
    backoff = @Backoff(delay = 5_000, multiplier = 3.0, maxDelay = 120_000),
    dltStrategy = DltStrategy.FAIL_ON_ERROR,
    exclude = { ValidationException.class }
)
@KafkaListener(topics = "payment-events", groupId = "payments")
public void handle(PaymentEvent event) { service.process(event); }

@DltHandler
public void dlt(PaymentEvent event, @Header(KafkaHeaders.RECEIVED_TOPIC) String topic) {
    alerting.deadLetter(topic, event);
}
```

Свойства подхода:
1. порядок сообщений по ключу теряется: событие B (offset 101) может быть обработано раньше события A (offset 100), которое ушло на retry;
2. для сущностей, где важен порядок (баланс, статусы платежа), нужна проверка версии или состояния в consumer-е, иначе используется blocking retry;
3. retry topics увеличивают число topics и partitions, а в кластере с политикой запрета автосоздания topics их нужно создавать заранее (или настраивать `autoCreateTopics`);
4. `DltStrategy`: `FAIL_ON_ERROR` (ошибка в DLT handler не зацикливает сообщение), `ALWAYS_RETRY_ON_ERROR`, `NO_DLT`;
5. задержка реализуется паузой partition retry topic, а не `Thread.sleep`.

## Blocking и non-blocking retry
| Критерий | Blocking (`DefaultErrorHandler`) | Non-blocking (`@RetryableTopic`) |
|---|---|---|
| Порядок по ключу | Сохраняется | Теряется |
| Влияние на partition | Блокирует до исхода | Не блокирует |
| Подходит для | Коротких сбоев, строгого порядка | Долгих сбоев downstream, независимых событий |
| Сложность | Низкая | Выше: topics, мониторинг |

## Переобработка DLT
DLT представляет собой не помойку, а очередь для разбора. Порядок работы:
1. алерт на рост сообщений в DLT и на возраст самого старого сообщения;
2. анализ причины по заголовкам (баг, плохие данные, недоступный downstream);
3. исправление кода или данных;
4. replay: отдельный инструмент или временный consumer, который читает DLT и публикует записи обратно в исходный topic (с сохранением ключа, чтобы вернуть то же распределение по partitions);
5. обработка идемпотентна, поэтому повторное воспроизведение безопасно; без идемпотентности replay дублирует платежи.

Метрики для DLT: число сообщений за период, возраст, разбивка по типу исключения, lag consumer-а DLT, число успешных replay.

## Что сказать на собеседовании про ошибки и DLT
1. Ошибки делю на retryable и not retryable; poison pill не должен блокировать partition (`ErrorHandlingDeserializer` и сразу DLT);
2. Blocking retry короткий и сохраняет порядок; для долгих сбоев `@RetryableTopic`, но порядок по ключу теряется, и это нужно компенсировать версией в consumer-е;
3. В DLT сохраняется оригинальный topic, partition, offset и причина; DLT мониторится алертом;
4. Replay из DLT возможен только при идемпотентной обработке;
5. Пока идет blocking retry, partition простаивает; между poll-ами должны укладываться пауза и время обработки (`max.poll.interval.ms`).

# Spring Kafka: гарантии доставки в платежном сервисе
Раздел собирает практическую схему для сервиса переводов. Теория semantics описана выше в разделах «Delivery semantics», «Exactly-once в Kafka», «Kafka transactions и PostgreSQL», «Transactional Outbox».

## Producer: настройки надежной отправки
| Параметр | Значение для платежей | Смысл |
|---|---|---|
| `acks` | `all` | Подтверждение от всех in-sync реплик |
| `enable.idempotence` | `true` | Брокер отсекает дубли повторной отправки одного producer-а в рамках partition |
| `retries` | большое значение (по умолчанию очень большое) | Повторы при временных ошибках |
| `delivery.timeout.ms` | например 120000 | Общий лимит на доставку с учетом повторов |
| `max.in.flight.requests.per.connection` | не больше 5 при idempotence | Порядок сохраняется при повторах |
| `min.insync.replicas` (на topic) | 2 при `replication.factor=3` | Без нее `acks=all` теряет смысл |

Идемпотентный producer защищает только от дублей, вызванных ретраями одного producer-сессии. Он не защищает от повторной отправки после перезапуска приложения: для этого нужны Outbox и идемпотентный consumer.

## Транзакционный producer и EOS
Для `transactional.id` в Spring задается `spring.kafka.producer.transaction-id-prefix`. Тогда `KafkaTemplate` работает в транзакции, а `KafkaTransactionManager` и `isolation.level=read_committed` у consumer-а дают exactly-once для цепочки «прочитать из Kafka, обработать, записать в Kafka» внутри одного кластера.

Границы:
1. EOS не охватывает PostgreSQL: запись в БД и в Kafka атомарно не коммитятся (разобрано в разделе «Kafka transactions и PostgreSQL»);
2. внешние HTTP-вызовы остаются вне транзакции Kafka;
3. EOS добавляет задержку и сложность, поэтому для сервисов с БД выбирают схему «at-least-once плюс идемпотентный consumer».

## Идемпотентный consumer с таблицей inbox
Схема в одной транзакции PostgreSQL:

```sql
CREATE TABLE processed_messages (
    message_id   uuid NOT NULL,
    consumer     text NOT NULL,
    processed_at timestamptz NOT NULL DEFAULT now(),
    PRIMARY KEY (message_id, consumer)
);
```

```java
@Transactional
public void process(UUID messageId, TransferCommand cmd) {
    int inserted = jdbc.update("""
        INSERT INTO processed_messages(message_id, consumer) VALUES (?, ?)
        ON CONFLICT (message_id, consumer) DO NOTHING""", messageId, "transfers");
    if (inserted == 0) return; // дубль, бизнес-логику не повторяем
    transferRepository.apply(cmd); // бизнес-изменение в той же транзакции
}
```

Свойства:
1. `INSERT ... ON CONFLICT DO NOTHING` атомарен: конкурентный дубль на другом consumer-е будет ждать commit первого и затем пропустится;
2. ключ берется из `message-id` в заголовке или из бизнес-ключа (`paymentId`, `Idempotency-Key` клиента), а не из `topic:partition:offset`, потому что offset меняется при replay и при переносе в retry topic;
3. запись в inbox и бизнес-изменение откатываются вместе, поэтому нет состояния «пометили обработанным, но не выполнили»;
4. commit offset выполняется после commit транзакции; если он не прошел, повтор отсекается inbox;
5. таблицу нужно чистить по сроку (partition по дате или job), срок хранения больше максимального окна повторной доставки и replay из DLT.

## Порядок и partition key
Порядок гарантирован только внутри partition, поэтому все события одного платежа или одного счета должны иметь одинаковый key.

1. `paymentId` как key: порядок событий конкретного платежа, равномерное распределение;
2. `accountId` как key: порядок операций по счету (списания и зачисления), риск hot partition для очень активных счетов;
3. смена числа partitions меняет отображение key на partition, поэтому порядок в переходный период не гарантируется.

## Дубли при rebalance
После rebalance record, обработанный прежним владельцем partition, но не закоммиченный, будет доставлен новому. Уменьшение окна (cooperative assignor, меньше `max.poll.records`, commit в `onPartitionsRevoked`) снижает число дублей, но не убирает их. Убирает только идемпотентный consumer: inbox, уникальные ограничения, условные обновления вида `UPDATE ... WHERE status = 'NEW'`.

## Outbox: polling publisher и Debezium
Producer-сторона описана в разделе «Transactional Outbox». Для сервиса переводов выбор такой:
1. polling publisher: проще, нужен claim через `FOR UPDATE SKIP LOCKED` и индекс по не отправленным строкам, задержка равна интервалу опроса;
2. Debezium (CDC по WAL PostgreSQL): низкая задержка, нет нагрузки опросом, но нужны логическая репликация, слот репликации и мониторинг его отставания (неподтвержденный слот раздувает WAL);
3. в обоих случаях гарантия at-least-once, поэтому событие содержит `eventId`, по которому consumer отсекает дубли.

## Что сказать на собеседовании про гарантии доставки
1. Надежный producer: `acks=all`, idempotence, `min.insync.replicas=2`, `delivery.timeout.ms`;
2. Между БД и Kafka нет общей транзакции: Outbox на отправке и идемпотентный consumer на приеме;
3. Идемпотентность: уникальный ключ сообщения и запись в inbox в одной транзакции с бизнес-изменением;
4. Key по `paymentId` или `accountId` дает порядок внутри сущности; есть риск hot partition;
5. EOS Kafka решает задачу внутри Kafka, но не заменяет идемпотентность при записи во внешнюю БД.

# Spring Kafka: тестирование
Уровни тестов consumer-ов и producer-ов:
1. unit-тест бизнес-логики без Kafka: listener вызывается как обычный метод;
2. интеграционный тест с Testcontainers: настоящий брокер в Docker;
3. `@EmbeddedKafka` (spring-kafka-test): брокер в процессе JVM, быстрее старта, но менее похож на прод;
4. контрактные тесты схемы сообщения (Schema Registry, Pact для сообщений).

## Testcontainers KafkaContainer
Класс `org.testcontainers.containers.KafkaContainer` (образ `cp-kafka`) в Testcontainers 1.20 и выше помечен deprecated. Альтернативы: `org.testcontainers.kafka.KafkaContainer` (образ `apache/kafka`) и `ConfluentKafkaContainer` (сверить с документацией для своей версии). В примере ниже показан классический вариант.

```java
@SpringBootTest
@Testcontainers
class TransferConsumerIT {

    @Container
    @ServiceConnection
    static KafkaContainer kafka = new KafkaContainer(DockerImageName.parse("confluentinc/cp-kafka:7.6.0"));

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> pg = new PostgreSQLContainer<>("postgres:16");

    @Autowired KafkaTemplate<String, TransferCommand> template;
    @Autowired JdbcTemplate jdbc;

    @Test
    void duplicateMessageProcessedOnce() {
        var cmd = new TransferCommand(...);
        // ключ дедупликации берется из бизнес-ключа paymentId; если он берется из заголовка message-id,
        // оба send должны явно ставить один и тот же заголовок, иначе дубли получат разные id
        template.send("transfer-commands", cmd.paymentId().toString(), cmd);
        template.send("transfer-commands", cmd.paymentId().toString(), cmd); // дубль

        await().atMost(Duration.ofSeconds(10)).untilAsserted(() ->
            assertThat(jdbc.queryForObject(
                "select count(*) from transfers where payment_id = ?", Integer.class, cmd.paymentId())).isEqualTo(1));
    }
}
```

Детали:
1. `@ServiceConnection` (Spring Boot 3.1 и выше) автоматически подставляет адрес контейнера в свойства; версии образов сверить с документацией;
2. асинхронность проверяется через Awaitility (`await().untilAsserted`), а не через `Thread.sleep`;
3. сценарии, которые стоит покрыть: дубль сообщения, poison pill в DLT, исключение listener и повтор, сообщение с невалидным payload, порядок по ключу;
4. DLT проверяется отдельным тестовым consumer-ом, читающим `<topic>.DLT` (для `DeadLetterPublishingRecoverer`) или `<topic>-dlt` (для `@RetryableTopic`);
5. контейнер брокера лучше делать статическим и переиспользовать между тестами для скорости.

## EmbeddedKafka
`@EmbeddedKafka(partitions = 3, topics = {"transfer-commands"})` поднимает брокер внутри JVM. Свойство `spring.kafka.bootstrap-servers=${spring.embedded.kafka.brokers}` направляет приложение на него. Минус: поведение отличается от настоящего брокера (версии, KRaft и ZooKeeper-режимы), поэтому для критичных сценариев надежнее Testcontainers.

## Что сказать на собеседовании про тесты Kafka
1. Интеграционные тесты на Testcontainers с настоящими Kafka и PostgreSQL;
2. Асинхронные проверки через Awaitility;
3. Обязательные сценарии: дубль, poison pill, retry, DLT;
4. Контракт сообщения проверяется отдельно (схема или Pact), чтобы изменение producer-а не ломало consumer.

# Внутренняя обертка caldera-kafka-lib
`caldera-kafka-lib` относится к внутренним библиотекам работодателя: открытой документации у нее нет, и ее устройство в этой wiki не описано. Разумное предположение состоит в том, что это обертка над Spring Kafka с едиными настройками для сервисов (десериализация, DLT, идемпотентность, метрики, трассировка).

Что имеет смысл уточнить на собеседовании:
1. какие настройки библиотека навязывает по умолчанию (`AckMode`, `concurrency`, `acks`, `enable.idempotence`);
2. как реализованы retry и DLT (blocking, retry topics, имя DLT, формат заголовков);
3. есть ли готовый механизм идемпотентности (inbox) или он остается на сервисе;
4. как устроен Outbox и кто отвечает за публикацию;
5. как делается replay из DLT и какие метрики доступны.

Честный ответ кандидата: общие механизмы Spring Kafka знаю и могу объяснить, детали внутренней обертки уточню в команде.

# Приоритизация сообщений
Kafka не является брокером с классическими priority queues. Если требуется ускоренно обрабатывать отдельный класс событий, обычно используют отдельный topic.

Варианты:
1. отдельный topic для priority-событий и отдельная consumer group;
2. отдельный сервис для priority flow;
3. отдельный routing layer, который переносит важные сообщения в topic ускоренной обработки;
4. разделение по key или partition, если это не ломает порядок и SLA.

Самый прозрачный вариант обычно состоит в отдельном topic, потому что он не смешивает разные SLA в одном backlog.

# ZooKeeper и KRaft
ZooKeeper исторически использовался Kafka как внешнее хранилище metadata и механизм координации кластера. Через него отслеживались broker-ы, controller, состояние partitions и replicas.

В современных Kafka-кластерах основной режим для новых установок представляет собой KRaft. В KRaft metadata хранится внутри Kafka quorum controller, и ZooKeeper не является обязательным компонентом.

Знание ZooKeeper полезно для legacy-кластеров, но для новых установок важно понимать KRaft.

# Практическая памятка
Для важных бизнес-событий Kafka-настройки обычно выглядят так:

```properties
acks=all
enable.idempotence=true
retries>0
replication.factor=3
min.insync.replicas=2
unclean.leader.election.enable=false
```

Для consumer-а:
1. `enable.auto.commit=false`;
2. manual ack после успешного бизнес-действия;
3. идемпотентная обработка;
4. ограниченный retry;
5. DLT для poison messages;
6. мониторинг lag, retries, DLT, rebalance и processing time;
7. аккуратная настройка `concurrency`, `max.poll.records` и `max.poll.interval.ms`.

Для связки PostgreSQL и Kafka:
1. не отправлять событие напрямую внутри бизнес-транзакции как единственный механизм надежности;
2. использовать transactional outbox;
3. для нескольких publisher pod-ов использовать claim через `FOR UPDATE SKIP LOCKED` или CDC;
4. считать дубли нормальным failure scenario;
5. проектировать consumer-ы идемпотентными по `eventId`.
