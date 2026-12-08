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

# Модели метрик, SLO и PromQL

## RED, USE и golden signals
Четыре golden signals (Latency, Traffic, Errors, Saturation) перечислены ниже, в разделе «Ключевые показатели состояния сервиса». Здесь они сопоставляются с конкретными метриками Spring Boot и запросами. Дополнительно используются две более узкие модели:
1. **RED** (Rate, Errors, Duration): частота запросов, доля ошибок, длительность; применяется к сервисам и endpoint, то есть к тому, что видит клиент;
2. **USE** (Utilization, Saturation, Errors): загрузка, насыщение (очередь ожидания), ошибки; применяется к ресурсам (CPU, пул соединений, диск, thread pool).

RED отвечает на вопрос «плохо ли пользователю», USE объясняет «почему плохо»: например, рост Duration в RED при `pending > 0` в пуле Hikari по USE указывает на нехватку соединений.

| Сигнал | Метрика Spring Boot (в Prometheus) | PromQL-пример |
|---|---|---|
| Rate / Traffic | `http_server_requests_seconds_count` | `sum(rate(http_server_requests_seconds_count[5m]))` |
| Errors | `http_server_requests_seconds_count{status=~"5.."}` | `sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) / sum(rate(http_server_requests_seconds_count[5m]))` |
| Duration / Latency | `http_server_requests_seconds_bucket` (нужны бакеты, см. раздел про histogram) | `histogram_quantile(0.99, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))` |
| Saturation: пул | `hikaricp_connections_active`, `hikaricp_connections_pending`, `hikaricp_connections_max` | `hikaricp_connections_active / hikaricp_connections_max` |
| Utilization: heap | `jvm_memory_used_bytes`, `jvm_memory_max_bytes` | `jvm_memory_used_bytes{area="heap"} / jvm_memory_max_bytes{area="heap"}` |
| Saturation: GC | `jvm_gc_pause_seconds_sum` | `rate(jvm_gc_pause_seconds_sum[5m])` |

Точные имена и теги зависят от версии Micrometer и Spring Boot (сверить с документацией и фактическим выводом `/actuator/prometheus`). Список метрик Hikari: Production-Incident-Troubleshooting.md.

## SLI, SLO и error budget
**SLI** (Service Level Indicator, измеряемый показатель качества) представляет собой отношение «хороших событий» к «всем событиям»: например, доля запросов с ответом не 5xx и быстрее 500 мс. **SLO** (Service Level Objective, целевое значение SLI на окне времени) задаёт цель: «99,9% хороших запросов за 30 дней». **SLA** (Service Level Agreement) представляет собой договорное обязательство перед клиентом со штрафами; SLO внутренний и, как правило, строже SLA.

**Error budget** (бюджет ошибок) равен `1 - SLO`: допустимая доля плохих событий на окне. Расчёт для 99,9% за 30 дней:
1. окно: 30 дней × 24 часа × 60 минут = 43 200 минут;
2. допустимая доля отказов: 1 - 0,999 = 0,001;
3. бюджет: 43 200 × 0,001 = 43,2 минуты полной недоступности (или эквивалентная доля плохих запросов).

Для 99,99% бюджет составляет около 4,3 минуты, для 99% около 7,2 часа.

**Burn rate** (скорость сжигания бюджета) равен `фактическая доля ошибок / (1 - SLO)`. Значение 1 означает, что бюджет будет израсходован ровно к концу окна; значение 14,4 означает, что месячный бюджет закончится примерно за 2 дня. Практика из Google SRE Workbook (глава «Alerting on SLOs»): многооконные алерты (быстрое окно, например 5 минут, подтверждает, что проблема идёт прямо сейчас, длинное окно, например 1 час, отсекает кратковременные всплески), для срочных алертов порог burn rate высокий, для тикетов низкий. Конкретные пороги и окна сверить с первоисточником перед использованием.

```text
# burn rate по ошибкам за 1 час для SLO 99,9% (пример, пороги сверить)
(
  sum(rate(http_server_requests_seconds_count{status=~"5.."}[1h]))
  / sum(rate(http_server_requests_seconds_count[1h]))
) / 0.001 > 14.4
```

Практический вывод: алертить следует по сжиганию бюджета, а не по любому всплеску ошибок. Это развивает идею раздела «Actionable алерты»: сработавший алерт означает реальную угрозу цели, а не шум. Исчерпанный бюджет служит основанием замедлить релизы и заняться надёжностью.

**Типичные ошибки.** SLO 100% (бюджет нулевой, любое изменение нарушает цель); SLI по среднему latency вместо доли быстрых запросов; SLO без согласования с продуктом; алерт на каждый всплеск при наличии SLO.

## Кардинальность лейблов
**Кардинальность** (cardinality, число уникальных значений) метрики определяется числом комбинаций значений лейблов. Каждая уникальная комбинация представляет собой отдельный временной ряд (time series). Метрика с лейблами `uri` (100 значений), `method` (4), `status` (10) даёт до 4000 рядов, а добавление лейбла с миллионом значений даёт миллионы рядов.

Почему это опасно:
1. рост памяти Prometheus (активные ряды хранятся в оперативной памяти head-блока);
2. рост хранилища и стоимости remote storage;
3. замедление запросов и правил (агрегация по множеству рядов);
4. при histogram множитель ещё больше: каждый бакет это отдельный ряд.

Анти-примеры лейблов: `userId`, `orderId`, `traceId`, сырой URL с идентификаторами (`/orders/8f3a...`), текст исключения, e-mail. Такие данные принадлежат логам и трейсам, а не метрикам.

В Spring Boot тег `uri` по умолчанию содержит шаблон пути (`/orders/{id}`), а не фактический путь; поэтому важно не подставлять в `uri` собственные значения. Для защиты от взрыва числа тегов существует ограничение (например `management.metrics.web.server.max-uri-tags`; имя и поведение сверить с документацией для вашей версии Spring Boot). Для собственных метрик значения тегов должны быть из ограниченного множества (тип операции, статус, код ошибки), а не из пользовательского ввода.

Диагностика (запросы сверить с версией Prometheus, тяжёлые запросы не выполнять на production без нужды):
```text
prometheus_tsdb_head_series
topk(10, count by (__name__) ({__name__=~".+"}))
```
Первый запрос показывает число активных рядов, второй (дорогой) находит метрики с наибольшим числом рядов. Дополнительно в UI Prometheus есть страница TSDB Status (Status, затем TSDB Status) со списками метрик и лейблов по числу рядов.

## Основы PromQL
PromQL (Prometheus Query Language) работает с двумя основными типами выражений:
1. **instant vector**: набор рядов с одним значением на текущий момент, например `http_server_requests_seconds_count{status="500"}`;
2. **range vector**: набор рядов с историей за интервал, например `http_server_requests_seconds_count[5m]`; напрямую не отображается, передаётся в функции (`rate`, `increase`, `avg_over_time`).

**Функции для counter.** Counter только растёт (при перезапуске приложения сбрасывается в 0), поэтому сырое значение бесполезно:
1. `rate(x[5m])`: средняя скорость в секунду за окно, корректно обрабатывает сброс счётчика; основная функция для графиков и алертов;
2. `irate(x[5m])`: скорость по двум последним точкам окна, чувствительна к всплескам, подходит для детальных графиков, но не для алертов;
3. `increase(x[1h])`: прирост за окно (по сути `rate × длительность`).

Окно должно включать несколько интервалов scrape (практическое правило: не менее 4, сверить с документацией Prometheus), иначе в окне окажется меньше двух точек и результат будет пустым или шумным.

**Агрегация.**
```text
# RPS по каждому uri
sum by (uri) (rate(http_server_requests_seconds_count[5m]))

# сумма без учёта лейбла instance
sum without (instance) (rate(http_server_requests_seconds_count[5m]))

# топ-5 самых частых uri
topk(5, sum by (uri) (rate(http_server_requests_seconds_count[5m])))

# среднее значение gauge за 10 минут
avg_over_time(hikaricp_connections_active[10m])
```
`by (...)` оставляет перечисленные лейблы, `without (...)` убирает перечисленные и оставляет остальные.

**Доля ошибок, а не частота.** Выражение `rate(...{status=~"5.."}[5m]) > 0.1` из раздела «Alerting» выше показывает частоту (больше 0,1 ошибки в секунду на ряд), а не процент от запросов; подпись «Error rate > 10%» к нему не соответствует. Доля считается делением:
```text
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
/
sum(rate(http_server_requests_seconds_count[5m])) > 0.1
```
Теперь `0.1` означает 10% запросов. Знаменатель при нулевом трафике даёт пустой результат (деление на 0 даёт `NaN`), что нужно учитывать в алертах.

**Перцентили из гистограмм.**
```text
histogram_quantile(0.99,
  sum by (le, uri) (rate(http_server_requests_seconds_bucket[5m])))
```
Агрегировать по `le` обязательно: `histogram_quantile` ожидает полный набор бакетов; без `sum by (le, ...)` квантиль считается отдельно по каждому ряду (по каждому pod, status, method), а не по сервису в целом. В примере `HighLatency` из раздела «Alerting» выше `rate` передан без `sum by (le)`: он работает только пока ряд один, при нескольких pod результат окажется набором отдельных квантилей по каждому ряду. Результат `histogram_quantile` представляет собой оценку: внутри бакета значения предполагаются распределёнными равномерно (линейная интерполяция), поэтому точность определяется границами бакетов. Если все запросы укладываются в один широкий бакет, p99 будет неточным.

## Histogram и summary: выбор
Краткое различие типов дано в разделе «Типы метрик». Дополнение:
1. **Histogram** хранит счётчики по бакетам (`_bucket{le="0.5"}`), а также `_sum` и `_count`. Перцентиль вычисляется при запросе (`histogram_quantile`) и поэтому агрегируется между инстансами: можно получить p99 по всему сервису из всех pod;
2. **Summary** считает квантили на стороне приложения и отдаёт готовые значения (`{quantile="0.99"}`). Квантили разных инстансов нельзя агрегировать (среднее или максимум p99 по pod не равны p99 по сервису), зато точность выше и ряды дешевле, а набор квантилей фиксируется заранее в коде.

В Micrometer бакеты для `http.server.requests` по умолчанию не публикуются. Включение (имена свойств сверить с документацией вашей версии Spring Boot):
```yaml
management:
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
      slo:
        http.server.requests: 50ms,100ms,300ms,500ms,1s
```
`percentiles-histogram` публикует бакеты для расчёта квантилей на стороне Prometheus, `slo` добавляет бакеты на границах целевых значений (удобно для SLI вида «доля запросов быстрее 500 мс»: `le="0.5"` даёт точную долю без интерполяции). Для старых версий Spring Boot вместо `slo` использовалось имя `sla` (сверить).

Выбор: для микросервисов с несколькими экземплярами почти всегда histogram, так как нужна агрегация между pod. Стоимость: каждый бакет это отдельный ряд, поэтому число бакетов умножает кардинальность (бакеты по `uri` с большим числом значений резко увеличивают число рядов). Практика: включать histogram для ключевых метрик, ограничивать число бакетов и тегов.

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