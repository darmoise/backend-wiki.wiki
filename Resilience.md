# Resilience: паттерны устойчивости
Resilience (устойчивость к сбоям зависимостей) представляет собой набор приёмов, которые не дают отказу или замедлению одной внешней зависимости превратиться в каскадный отказ (cascading failure) всего сервиса. Основная библиотека для реализации в Spring Boot: **Resilience4j**. Каждый паттерн подключается отдельной аннотацией и настраивается в `application.yml` по имени экземпляра.

Circuit Breaker часто используется в связке с Retry, Timeout и Bulkhead.

| Паттерн | От чего защищает | Resilience4j | Где описан |
|---|---|---|---|
| Timeout | от бесконечного ожидания одного вызова | `@TimeLimiter` | раздел Timeout |
| Retry | от кратковременных сбоев | `@Retry` | раздел Retry |
| Circuit Breaker | от постоянных вызовов в уже деградировавшую зависимость | `@CircuitBreaker` | раздел Circuit Breaker |
| Bulkhead | от захвата всех потоков и соединений одной зависимостью | `@Bulkhead` | раздел Bulkhead |
| Rate Limiter | от перегрузки зависимости или самого сервиса потоком запросов | `@RateLimiter` | см. System-Design → Rate Limiting |
| Fallback | от «голой» ошибки для пользователя | `fallbackMethod` | раздел Circuit Breaker → Использование |

Порядок, в котором эти паттерны оборачивают вызов, описан в разделе «Порядок применения паттернов».

## Интеграция со Spring Boot
### Зависимость
```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
    <version>2.1.0</version>
</dependency>
```

Для работы аннотаций Resilience4j в проекте также должен быть подключён `spring-boot-starter-aop` (аспекты строятся на Spring AOP).

## Circuit Breaker
Circuit Breaker (автоматический выключатель) представляет собой паттерн защиты от каскадных отказов в микросервисной архитектуре. 
При недоступности внешнего сервиса запросы к нему прекращаются на определённое время вместо того чтобы копить ошибки и таймауты.

### Три состояния Circuit Breaker
- **CLOSED** (замкнут): всё работает нормально, запросы проходят свободно.
- **OPEN** (разомкнут): сервис упал, запросы не проходят вообще. Сразу возвращается ошибка или fallback без обращения к сервису. Длится заданное время (например 60 секунд).
- **HALF_OPEN** (полуоткрыт): после таймаута пропускается несколько тестовых запросов. Если прошли успешно — переходит обратно в CLOSED. Если снова ошибки — возвращается в OPEN.

**_Схема:_**
```
CLOSED → (много ошибок) → OPEN → (таймаут истёк) → HALF_OPEN
  ↑                                                      |
  └──────── (тестовые запросы прошли) ──────────────────┘
```

Когда CB в состоянии OPEN, Resilience4j бросает `CallNotPermittedException` не обращаясь к сервису.

### Использование
```java
@Service
public class PaymentService {

    private final BankClient bankClient;

    public PaymentService(BankClient bankClient) {
        this.bankClient = bankClient;
    }

    @CircuitBreaker(name = "bankService", fallbackMethod = "paymentFallback")
    public PaymentResponse processPayment(PaymentRequest request) {
        return bankClient.process(request);  // вызов внешнего сервиса
    }

    // Вызывается когда CB в состоянии OPEN или запрос упал
    public PaymentResponse paymentFallback(PaymentRequest request, Exception ex) {
        // Вариант 1: вернуть дефолтный ответ
        return new PaymentResponse("PENDING", "Платёж поставлен в очередь");

        // Вариант 2: бросить понятную ошибку (клиент получит 503)
        // throw new ServiceUnavailableException("Платёжный сервис временно недоступен");
    }
}
```

Вариант fallback зависит от бизнес-логики: 
- для платежей лучше поставить в очередь (вариант 1);
- для критичных операций, где нельзя продолжать без ответа лучше бросить ошибку (вариант 2).

### Настройка в application.yml

```yaml
resilience4j:
  circuitbreaker:
    instances:
      bankService:
        # Процент ошибок после которого CB переходит в OPEN
        failure-rate-threshold: 50

        # Минимум запросов для анализа (не срабатывает на 1 ошибке из 1)
        minimum-number-of-calls: 10

        # Сколько времени CB в состоянии OPEN
        wait-duration-in-open-state: 60s

        # Сколько тестовых запросов пропускать в HALF_OPEN
        permitted-number-of-calls-in-half-open-state: 3

        # Размер скользящего окна для подсчёта ошибок
        sliding-window-size: 20
```

Из последних 20 запросов если 50% и более упали, то CB переходит в OPEN на 60 секунд. Потом пропускает 3 тестовых запроса, если прошли, снова CLOSED.

## Retry (повторные попытки)
```java
@Retry(name = "bankService", fallbackMethod = "paymentFallback")
@CircuitBreaker(name = "bankService")
public PaymentResponse processPayment(PaymentRequest request) {
    return bankClient.process(request);
}
```

Fallback ставят на внешний аспект: fallback внутреннего аспекта перехватит исключение, и внешние аспекты (Retry) его не увидят.

```yaml
resilience4j:
  retry:
    instances:
      bankService:
        max-attempts: 3
        wait-duration: 1s
        # Экспоненциальная задержка между попытками
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2  # паузы 1s, 2s (пауз на одну меньше, чем попыток)
```

Retry уместен только для временных ошибок и безопасных (идемпотентных) операций. Паузы между попытками увеличивают (backoff) и добавляют случайный разброс (jitter), чтобы много клиентов не повторяли запросы одновременно и не создавали «лавину» повторов (retry storm). Повторы брокерных сообщений (Retry и DLT, Backoff) описаны в System-Design.

## Timeout (ограничение времени ожидания)
```yaml
resilience4j:
  timelimiter:
    instances:
      bankService:
        timeout-duration: 3s
```

`@TimeLimiter` работает с асинхронными методами (`CompletableFuture`), поэтому в примере порядка применения метод возвращает `CompletableFuture`. Для блокирующих клиентов основной защитой остаются таймауты самого HTTP-клиента (connect и read).

## Bulkhead (изоляция ресурсов)
Bulkhead (переборка: по аналогии с водонепроницаемыми отсеками корабля) представляет собой паттерн, который ограничивает ресурсы или число одновременных вызовов, доступных одной зависимости или одному классу запросов. Практический смысл состоит в том, что проблема в одном направлении не должна занять все ресурсы приложения и вызвать каскадный отказ.

Пример. Сервис обрабатывает до 100 одновременных HTTP-запросов (100 потоков сервлет-контейнера) и синхронно вызывает DocumentService и PayrollService. DocumentService иногда зависает на время от 10 до 15 секунд. Если каждый запрос ждёт DocumentService, свободных потоков не остаётся даже для endpoint'ов, которые работают только с PayrollService. Для DocumentService вводится лимит, например не более 10 одновременных вызовов на один pod. Остальные вызовы получают быстрый отказ или fallback, без бесконечной очереди. Для PayrollService задаётся отдельный бюджет ресурсов. Реальные значения подбираются по concurrency, latency, SLO и метрикам, а не берутся как «магическое число 10».

При превышении лимита Resilience4j бросает `BulkheadFullException`; при наличии `fallbackMethod` вызывается он.

### Semaphore Bulkhead и Thread Pool Bulkhead
1. Semaphore Bulkhead ограничивает число одновременных вызовов счётчиком разрешений (permits). Выполняется в потоке вызывающей стороны: отдельный пул не создаётся, поток при ожидании I/O не освобождается, но число таких занятых вызовов жёстко ограничено. Если разрешения нет, вызов сразу получает отказ (при `max-wait-duration: 0`) или ждёт не дольше заданного времени;
2. Thread Pool Bulkhead выполняет вызовы зависимости в отдельном executor с фиксированным числом потоков и ограниченной очередью. Это защищает остальные пулы от блокировки, но перенос работы в executor сам по себе не освобождает HTTP-поток, если он синхронно ждёт результат через `Future.get()` или `join()`. Метод возвращает `CompletableFuture`, а модель ожидания и отказов (deadline, rejection) нужно продумывать отдельно.

```java
// Semaphore (тип по умолчанию)
@Bulkhead(name = "documentService", fallbackMethod = "documentsFallback")
public DocumentList loadDocuments(long employeeId) {
    return documentClient.load(employeeId);
}

// Thread Pool: метод возвращает CompletableFuture
@Bulkhead(name = "documentService", type = Bulkhead.Type.THREADPOOL)
public CompletableFuture<DocumentList> loadDocumentsAsync(long employeeId) {
    // метод уже выполняется в потоке пула Bulkhead
    return CompletableFuture.completedFuture(documentClient.load(employeeId));
}

// Честный fallback: не выдумывать документы
public DocumentList documentsFallback(long employeeId, BulkheadFullException ex) {
    return DocumentList.unavailable();  // клиент увидит «документы временно недоступны»
}
```

```yaml
resilience4j:
  bulkhead:
    instances:
      documentService:
        max-concurrent-calls: 10     # одновременно занятых вызовов на pod (по умолчанию 25)
        max-wait-duration: 0ms       # не ждать разрешение: сразу отказ или fallback (по умолчанию 0)
  thread-pool-bulkhead:
    instances:
      documentService:
        core-thread-pool-size: 5
        max-thread-pool-size: 10
        queue-capacity: 20           # очередь обязательно ограничена (по умолчанию 100)
```
Числа иллюстративные: их подбирают по concurrency, latency, SLO и метрикам. В документации Resilience4j ключи приведены в camelCase (`maxConcurrentCalls`); в `application.yml` Spring Boot принимает и kebab-case благодаря relaxed binding (так же записаны остальные примеры этой страницы). Для одного имени `documentService` можно настроить оба вида Bulkhead (это разные экземпляры в разных блоках).

### Bulkhead, Circuit Breaker, Timeout и Retry: сравнение
**Circuit Breaker и Bulkhead обычно применяют вместе (плюс Timeout).** Это не взаимоисключающие решения: Circuit Breaker измеряет здоровье зависимости и включает fail-fast (быстрый отказ без обращения к ней) после ошибок или медленных вызовов, а Bulkhead сразу ограничивает число занятых ресурсов, даже пока Circuit Breaker закрыт. Timeout ограничивает длительность каждого допущенного вызова. Связка не обязательна всегда: набор и лимиты зависят от критичности операции, concurrency, общего бюджета ресурсов и SLO.

- **Circuit Breaker** отвечает на вопрос «продолжать ли вызывать зависимость?». При превышении порогов failure rate или slow call rate переходит CLOSED в OPEN, затем HALF_OPEN пропускает пробные вызовы.
- **Bulkhead** отвечает на вопрос «сколько вызовов или ресурсов зависимость может занять одновременно?». Работает и пока Circuit Breaker CLOSED и ещё собирает статистику, и когда зависимость медленная, но пороги открытия не достигнуты.
- **Гонка по времени:** DocumentService внезапно зависает, Circuit Breaker ещё CLOSED (статистика не набралась, `minimum-number-of-calls` не достигнут), десятки запросов успевают занять все потоки. Bulkhead срабатывает с первого превышения лимита. Динамический Circuit Breaker не заменяет контроль входа (admission control).

| Механизм | Ключевое ограничение | Что не гарантирует |
|---|---|---|
| Timeout | максимальное время ожидания одного вызова (при поддержке таймаута HTTP-клиентом: connect, read, при необходимости общий deadline) | не ограничивает число одновременно зависших запросов; отмена может не прервать работу downstream |
| Circuit Breaker | прекращает вызовы в деградирующую зависимость после достижения порогов | не ограничивает concurrency в состоянии CLOSED и до набора статистики |
| Bulkhead | лимит concurrency или ресурсов на зависимость, ограниченная очередь либо немедленный отказ | не диагностирует здоровье зависимости и не заменяет Timeout |
| Retry | повтор при отдельных временных ошибках, с backoff, jitter и бюджетом попыток | без ограничений усиливает перегрузку; без идемпотентности может дублировать побочные эффекты |

Практика для сценария с DocumentService и PayrollService:
1. DocumentService не критичен для открытия профиля: Timeout (значение по SLO, не назначать вслепую), semaphore Bulkhead, Circuit Breaker и честный fallback «документы временно недоступны»;
2. PayrollService: отдельный бюджет ресурсов, свой Timeout и fallback по бизнес-требованиям; финансовые операции при ошибке не маскировать под успех. Учитывать общий пул потоков сервлет-контейнера, пулы соединений, суммарную concurrency по всем pod и общую перегрузку downstream;
3. Retry только там, где он допустим: не на каждый таймаут под перегрузкой, с ограниченным числом попыток, backoff, jitter, идемпотентностью и общим deadline запроса;
4. метрики: свободные и занятые разрешения Bulkhead, отклонённые вызовы, состояние и переходы Circuit Breaker, error rate и slow call rate, активные HTTP-потоки, глубина очереди, p95 и p99 downstream, доля fallback.

## Порядок применения паттернов
Порядок важен. Spring Boot starter Resilience4j по умолчанию оборачивает вызов аспектами так (внешний слева): Retry, CircuitBreaker, RateLimiter, TimeLimiter, Bulkhead, затем сам вызов. Retry оказывается снаружи: каждая попытка проходит через Circuit Breaker и попадает в его статистику.
```
Запрос
   ↓
Retry (повторить, если вызов упал)
   ↓
Circuit Breaker (пропускать или нет?)
   ↓ (пропустил)
Rate Limiter (не превышен ли лимит вызовов?)
   ↓
Time Limiter (не ждать дольше 3 секунд)
   ↓
Bulkhead (есть ли свободное разрешение?)
   ↓
Внешний сервис
```

Порядок аннотаций над методом на это не влияет. Его меняют свойствами `resilience4j.retry.retryAspectOrder`, `resilience4j.circuitbreaker.circuitBreakerAspectOrder`, `resilience4j.ratelimiter.rateLimiterAspectOrder`, `resilience4j.timelimiter.timeLimiterAspectOrder` и `resilience4j.bulkhead.bulkheadAspectOrder`: порядок задаётся по правилам Spring `Ordered`: аспект с меньшим значением выполняется раньше (оказывается снаружи). По умолчанию у Retry наименьшее значение, у Bulkhead наибольшее. Чтобы сделать аспект внешним, ему задают значение меньше, чем у остальных. Источник: документация Resilience4j, раздел Spring Boot (Aspect order) и исходники `*ConfigurationProperties`.

В коде при комбинировании аннотаций:

```java
@Retry(name = "bankService", fallbackMethod = "paymentFallbackAsync")
@CircuitBreaker(name = "bankService")
@TimeLimiter(name = "bankService")
@Bulkhead(name = "bankService", type = Bulkhead.Type.THREADPOOL)
public CompletableFuture<PaymentResponse> processPayment(PaymentRequest request) {
    // метод уже выполняется в потоке пула Bulkhead, поэтому supplyAsync здесь не нужен
    return CompletableFuture.completedFuture(bankClient.process(request));
}

// Fallback того же типа, что и защищаемый метод
public CompletableFuture<PaymentResponse> paymentFallbackAsync(PaymentRequest request, Exception ex) {
    // бизнес-решение: для операций, которые нельзя ставить в очередь, бросать ошибку
    return CompletableFuture.completedFuture(new PaymentResponse("PENDING", "Платёж поставлен в очередь"));
}
```
Fallback должен возвращать тот же тип, что и защищаемый метод (здесь `CompletableFuture`). Порядок строк здесь условный: фактическая вложенность определяется порядком аспектов, а не расположением аннотаций. Fallback ставят на внешний аспект (здесь Retry): fallback внутреннего аспекта перехватит исключение, и внешние аспекты (Retry) его не увидят.

Важный нюанс: раз Retry внешний, без настройки `ignore-exceptions` он будет повторять и `CallNotPermittedException` (Circuit Breaker открыт), и `BulkheadFullException` (Bulkhead переполнен). Такие повторы бессмысленны и только добавляют нагрузку, поэтому эти исключения исключают из повторов:

```yaml
resilience4j:
  retry:
    instances:
      bankService:
        max-attempts: 3
        ignore-exceptions:
          - io.github.resilience4j.circuitbreaker.CallNotPermittedException
          - io.github.resilience4j.bulkhead.BulkheadFullException
```

Bulkhead стоит внутри Circuit Breaker, поэтому `BulkheadFullException` по умолчанию попадает в статистику ошибок Circuit Breaker, и переполнение Bulkhead может открыть его. Это нужно решить осознанно: при необходимости добавить `BulkheadFullException` в `ignore-exceptions` самого Circuit Breaker.

## Мониторинг
Resilience4j интегрируется с Micrometer и автоматически выставляет метрики в Prometheus:
```
resilience4j_circuitbreaker_state         -- текущее состояние (0=CLOSED, 1=OPEN, 2=HALF_OPEN)
resilience4j_circuitbreaker_calls_total   -- количество вызовов по статусам
resilience4j_circuitbreaker_failure_rate  -- текущий процент ошибок
```

```
resilience4j_bulkhead_available_concurrent_calls      -- свободные разрешения semaphore Bulkhead
resilience4j_bulkhead_max_allowed_concurrent_calls    -- настроенный лимит
resilience4j_bulkhead_queue_depth                     -- глубина очереди Thread Pool Bulkhead
```

Для отклонённых вызовов отдельной метрики в Bulkhead нет: следить за событиями `BulkheadFullException` в логах или счётчиком fallback. Рост занятых разрешений Bulkhead при закрытом Circuit Breaker означает медленную, но ещё не «упавшую» зависимость.

В Grafana можно настроить алерт когда CB переходит в OPEN — сигнал что внешний сервис недоступен.
