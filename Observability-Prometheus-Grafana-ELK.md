# Observability (Prometheus, Grafana, ELK)
## Три столпа observability

| Столп | Инструменты | Что даёт | Отвечает на вопрос |
|---|---|---|---|
| **Метрики** | Prometheus + Grafana | Числовые показатели во времени (CPU 85%, latency p99 = 500ms) | "Что происходит прямо сейчас?" |
| **Логи** | ELK (Elasticsearch + Logstash/Filebeat + Kibana) | Текстовые записи о событиях | "Почему это произошло?" |
| **Трейсы** | Jaeger, Zipkin | Путь одного запроса через цепочку микросервисов | "Где именно тормозит?" |

Эти инструменты не взаимозаменяемы, а дополняют друг друга. Prometheus показал рост latency. В Grafana видно, что проблема началась в 14:32. В Kibana нашли логи с ошибками в это время. Через trace-id проследили конкретный запрос и нашли медленный SQL.

# Метрики: Micrometer + Prometheus + Grafana
## Как метрики попадают из Spring Boot в Grafana
```
Spring Boot -> Micrometer -> /actuator/prometheus <- Prometheus (pull) -> Grafana
```

**Micrometer** представляет собой **фасад для метрик** (аналогия: SLF4J для логирования). Приложение пишет метрики через Micrometer API, а он отдаёт их в любую систему мониторинга (Prometheus, Datadog, InfluxDB) без изменения кода.

Важно учитывать, что Prometheus работает по **pull-модели**. Приложение не отправляет метрики, а **Prometheus сам ходит** на эндпоинт `/actuator/prometheus` каждые N секунд и забирает текущие значения.

## Подключение
```kotlin
// build.gradle.kts
implementation("org.springframework.boot:spring-boot-starter-actuator")
implementation("io.micrometer:micrometer-registry-prometheus")
```

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health, prometheus
  metrics:
    tags:
      application: order-service   # тег на все метрики
```

Spring Boot Actuator + Micrometer из коробки дают десятки метрик без единой строчки кода: 
- JVM (heap, GC, threads); 
- HTTP (latency, count, errors);
- HikariCP (active connections, pending);
- Kafka (consumer lag) и т.д.

## Типы метрик

| Тип | Суть | Пример |
|---|---|---|
| **Counter** | Только растёт (монотонно) | Количество запросов, количество ошибок |
| **Gauge** | Текущее значение, может расти и падать | Активные соединения в пуле, размер очереди |
| **Histogram** | Распределение значений по бакетам | Время ответа (p50, p95, p99) |
| **Summary** | Похож на histogram, но перцентили считает на стороне приложения | Используется реже, histogram предпочтительнее |

## Actuator
Представляет собой набор production ready endpoint для наблюдаемости и диагностики приложения.

Часто используются:
1. `/actuator/health`
2. `/actuator/info`
3. `/actuator/metrics`
4. `/actuator/prometheus`
5. `/actuator/env`
6. `/actuator/loggers`

Практическая польза:
1. health check для orchestration platform
2. метрики для Prometheus
3. базовая диагностика состояния приложения
4. просмотр активных конфигураций и environment свойств

Важно не открывать все actuator endpoint наружу без ограничений доступа.

## Кастомные метрики
```java
@Component
@RequiredArgsConstructor
public class OrderMetrics {

    private final MeterRegistry registry;

    // Counter: сколько заказов создано
    public void orderCreated(String type) {
        registry.counter("orders.created", "type", type).increment();
    }

    // Gauge: текущий размер очереди
    public void registerQueueSize(BlockingQueue<?> queue) {
        Gauge.builder("orders.queue.size", queue, BlockingQueue::size)
             .register(registry);
    }

    // Timer: замер времени обработки
    public void measureProcessing(Runnable task) {
        Timer.builder("orders.processing.time")
             .tag("step", "validation")
             .register(registry)
             .record(task);
    }
}
```

Аннотация `@Timed` для замера методов:
```java
@Timed(value = "orders.create.time", description = "Time to create order")
public Order createOrder(OrderRequest request) { ... }
```

## Alerting
**Цепочка:** Prometheus (проверяет правила) -> **Alertmanager** (группирует, маршрутизирует) -> Slack / PagerDuty / Email

Prometheus не отправляет уведомления напрямую. Он вычисляет alerting rules и при срабатывании передаёт алерт в **Alertmanager** (отдельный компонент), который решает куда отправить, как сгруппировать, кого не будить ночью.

**_Пример prometheus-rules.yml:_**
```yaml
groups:
  - name: order-service
    rules:
      - alert: HighErrorRate
        expr: rate(http_server_requests_seconds_count{status=~"5.."}[5m]) > 0.1
        for: 2m # срабатывает, если условие истинно 2 минуты подряд
        labels:
          severity: critical
        annotations:
          summary: "Error rate > 10% на order-service"

      - alert: HighLatency
        expr: histogram_quantile(0.99, rate(http_server_requests_seconds_bucket[5m])) > 2
        for: 3m
        labels:
          severity: warning
        annotations:
          summary: "p99 latency > 2s"
```

`for: 2m` представляет собой важную деталь: без неё каждый кратковременный всплеск вызовет алерт, а с `for` Prometheus ждёт 2 минуты устойчивого состояния, отсекая ложные срабатывания.

**Alertmanager** маршрутизирует по тяжести проблемы:
- `critical` -> PagerDuty (будит дежурного)
- `warning` -> Slack-канал команды
- `info` -> просто логируется

### Actionable алерты
Алерт должен быть **actionable**: при срабатывании понятно, что делать.

**Плохой алерт:** 

"CPU > 80%". Из него непонятно, что делать (ждать, скейлить, искать утечку); через неделю таких алертов команда начинает их игнорировать.

**Хороший алерт:** 
"Connection pool exhaustion: 0 свободных соединений в HikariCP более 2 минут". 
Тут сразу понятно, что следует проверить медленные запросы, возможно нужно увеличить пул или найти незакрытые соединения.

### Какие алерты настроить для нового сервиса
- Error rate (5xx);
- Latency p99;
- JVM heap usage;
- Connection pool exhaustion (HikariCP);
- Consumer lag (для Kafka).

# Логи: ELK
## Компоненты
**Elasticsearch** представляет собой поисковый движок, который хранит логи и позволяет искать по ним за миллисекунды (по сути база данных, оптимизированная для полнотекстового поиска).

**Logstash / Fluentd / Filebeat** представляет собой сборщик логов. Забирает логи из разных источников, парсит, обогащает (добавляет имя сервиса, окружение) и отправляет в Elasticsearch. 
В Kubernetes чаще используют Fluentd или Filebeat, которые работают как DaemonSet (по одному экземпляру на каждой ноде) и автоматически собирают stdout всех контейнеров.

**Kibana** представляет собой веб-интерфейс для поиска и визуализации логов.

## Путь логов из Spring Boot в Kibana (в Kubernetes)
Приложению ничего специального делать не нужно (Spring Boot по умолчанию пишет логи в stdout); filebeat подхватит автоматически.
```
Spring Boot (пишет в stdout)
    -> контейнер (Docker перехватывает stdout)
    -> Filebeat/Fluentd (DaemonSet на ноде, читает логи контейнеров)
    -> Elasticsearch (индексирует и хранит)
    -> Kibana (поиск и дашборды)
```

### Почему `kubectl logs` недостаточно
- если Pod пересоздался, то логи пропали;
- нельзя искать по нескольким сервисам одновременно;
- нет полнотекстового поиска;
- при 20 микросервисах искать ошибку через `kubectl logs` каждого Pod'а уже не вариант.

## Structured logging (JSON-логи)
Человекочитаемый формат парсится Elasticsearch с трудом:
```
2024-03-15 14:32:15.123 ERROR [order-service] OrderService - Failed to create order: Connection refused
```

**Structured logging (JSON)** значительно лучше для поиска и фильтрации:
```json
{
  "timestamp": "2024-03-15T14:32:15.123",
  "level": "ERROR",
  "service": "order-service",
  "class": "OrderService",
  "message": "Failed to create order",
  "error": "Connection refused",
  "traceId": "abc123",
  "userId": "user-42"
}
```

### Включение в Spring Boot 3
```yaml
# application.yml
logging:
  structured:
    format:
      console: ecs     # Elastic Common Schema — JSON-формат
```

### Включение в Spring Boot 2 (через Logback)
```xml
<!-- logback-spring.xml -->
<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <encoder class="net.logstash.logback.encoder.LogstashEncoder"/>
</appender>
```

## Correlation-id (trace-id)

Когда запрос проходит через несколько микросервисов, уникальный ID привязывается к запросу и передаётся между сервисами. В Kibana можно найти все логи по одному запросу через фильтр `traceId: "abc123"`, даже если он прошёл через 5 сервисов.

## Частые вопросы на собеседованиях
- **Метрики vs логи vs трейсы:** метрики показывают что происходит, логи объясняют почему, трейсы показывают где именно тормозит.
- **Pull vs push:** Prometheus сам забирает метрики (pull), приложение просто отдаёт на `/actuator/prometheus`.
- **Типы метрик:** counter (только растёт), gauge (текущее значение), histogram (распределение).
- **Micrometer:** фасад для метрик, аналог SLF4J для логирования.
- **Structured logging:** JSON-формат логов, необходим для эффективного поиска в Elasticsearch.
- **Какие алерты для нового сервиса:** error rate, latency p99, heap usage, connection pool, consumer lag.

# Production troubleshooting
## Ключевые показатели состояния сервиса
Представляют собой базовый набор сигналов для первичной диагностики сервиса:
1. **Latency**: время ответа;
2. **Traffic**: объём запросов или сообщений;
3. **Errors**: доля и тип ошибок;
4. **Saturation**: близость к пределу ресурсов.

Этот набор позволяет быстро понять, проблема связана с качеством сервиса, нагрузкой или ресурсами.

## Что смотреть у backend-сервиса в первую очередь
Для **HTTP** слоя обычно смотрят:
- RPS;
- p50, p95, p99 latency (соответственно: 50%, 95% и 99% запросов выполняются быстрее этого значения и только 50%, 5% и 1% медленнее);
- 4xx и 5xx rate;
- число in flight запросов (т.е. запросов, которые часто находится в обработке: ждут ответ от БД, выполняют бизнес-логику, жду внешний сервис и т.д.).

Для **JVM** обычно смотрят:
- heap usage;
- GC pause time;
- число потоков;
- CPU;
- saturation thread pool и длину очередей executor.

Для **базы данных** обычно смотрят:
- active, idle и pending connections в HikariCP;
- latency SQL запросов;
- число slow query;
- ожидание блокировки и deadlock;
- исчерпание пула соединений.

Для **Kafka или RabbitMQ** обычно смотрят:
- consumer lag;
- throughput;
- retry;
- DLT или DLQ rate;
- возраст необработанного сообщения.

## p95 и p99
Среднее latency часто скрывает проблему. В связи с этим в production обычно смотрят перцентили.
- `p95` означает, что 95 процентов запросов укладываются в это время.
- `p99` означает, что 99 процентов запросов укладываются в это время.

Если среднее значение низкое, а `p99` высокое, это означает, что заметная часть запросов испытывает серьёзную деградацию.

## Correlation ID и tracing
`traceId` или `correlationId` используются для того, чтобы собрать весь путь одного запроса через несколько сервисов.

Подход позволяет:
- связать логи нескольких сервисов;
- локализовать проблемный downstream;
- отличить локальную проблему сервиса от проблемы соседней системы.

**Важно помнить**, что метрики показывают, что сломалось, correlation ID и tracing помогают понять, где именно это произошло.

## Типовые симптомы и первый набор проверок
При **росте задержки** обычно проверяют следующее:
1. не изменилась ли входящая нагрузка;
2. не выросла ли доля ошибок;
3. не исчерпан ли пул соединений с базой данных;
4. не появился ли backlog (очередь из сообщений) или lag у consumer;
5. не увеличились ли паузы сборщика мусора;
6. не исчерпаны ли рабочие пулы потоков;
7. не деградировал ли внешний зависимый сервис.

При **timeout и ошибках 5xx** обычно проверяют следующее:
1. дамп потоков;
2. состояние пула соединений с базой данных;
3. зависшие вызовы внешних сервисов;
4. не возник ли storm повторных попыток;
5. не выросли ли очереди и lag у consumer.

При росте **consumer lag** обычно проверяют следующее:
1. скорость обработчика;
2. состояние БД;
3. ошибки retry и DLT;
4. число partition и запущенных инстансов приложения;
5. rebalance storm.

В случае, если **pod жив, но сервис фактически недоступен**, обычно проверяют следующее:
1. readiness probe;
2. зависшие потоки;
3. исчерпанный connection pool;
4. внешнюю зависимость, без которой сервис не может выполнять полезную работу.

**Thread dump** представляет собой один из самых полезных инструментов JVM troubleshooting, его стоит снимать первым, если приложение выглядит зависшим; он помогает увидеть:
- deadlock;
- блокировку на monitor или lock;
- зависший HTTP вызов;
- ожидание в очереди;
- исчерпанный executor.

На типовом ackend-сервисе обычно **делают alert'ы** для следующего:
- 5xx error rate;
- p95 и p99 latency;
- pending connections в HikariCP;
- heap usage и long GC pause;
- consumer lag;
- рост DLT;
- размер outbox и возраст старейшей записи;
- failure rate внешнего downstream.

Хороший alert должен отвечать на вопрос, какое действие требуется выполнить. Alert вида `CPU > 80%` сам по себе часто мало полезен. Alert вида `Hikari pending connections > 0 в течение N минут` даёт более понятный сигнал.

## Частые антипаттерны
Типичные ошибки состоят в следующем:
- анализируется только среднее latency;
- логи пишутся без `traceId`;
- не мониторится HikariCP;
- отсутствуют метрики retry, DLT и outbox;
- alert не подсказывает следующий шаг диагностики.