# Circuit Breaker & Resilience4j
Circuit Breaker (автоматический выключатель) представляет собой паттерн защиты от каскадных отказов в микросервисной архитектуре. 
При недоступности внешнего сервиса запросы к нему прекращаются на определённое время вместо того чтобы копить ошибки и таймауты.

Основная библиотека для реализации в Spring Boot: **Resilience4j**.

## Три состояния Circuit Breaker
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

## Интеграция со Spring Boot
### Зависимость
```xml
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
    <version>2.1.0</version>
</dependency>
```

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

## Дополнительные паттерны Resilience4j
Circuit Breaker часто используется в связке с Retry и Timeout.

### Retry (повторные попытки)
```java
@Retry(name = "bankService")
@CircuitBreaker(name = "bankService", fallbackMethod = "paymentFallback")
public PaymentResponse processPayment(PaymentRequest request) {
    return bankClient.process(request);
}
```

```yaml
resilience4j:
  retry:
    instances:
      bankService:
        max-attempts: 3
        wait-duration: 1s
        # Экспоненциальная задержка между попытками
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2  # 1s, 2s, 4s
```

### Timeout (ограничение времени ожидания)
```yaml
resilience4j:
  timelimiter:
    instances:
      bankService:
        timeout-duration: 3s
```

### Порядок применения паттернов
Порядок применения важен: сначала Circuit Breaker проверяет можно ли пропустить запрос, потом Timeout ограничивает время ожидания, потом Retry повторяет при случайных ошибках:
```
Запрос
   ↓
Circuit Breaker (пропускать или нет?)
   ↓ (пропустил)
Timeout (не ждать дольше 3 секунд)
   ↓ (не истёк)
Retry (попробовать ещё раз если упало)
   ↓
Внешний сервис
```

В коде при комбинировании нескольких аннотаций:

```java
@CircuitBreaker(name = "bankService", fallbackMethod = "paymentFallback")
@TimeLimiter(name = "bankService")
@Retry(name = "bankService")
public CompletableFuture<PaymentResponse> processPayment(PaymentRequest request) {
    return CompletableFuture.supplyAsync(() -> bankClient.process(request));
}
```

## Мониторинг
Resilience4j интегрируется с Micrometer и автоматически выставляет метрики в Prometheus:
```
resilience4j_circuitbreaker_state         -- текущее состояние (0=CLOSED, 1=OPEN, 2=HALF_OPEN)
resilience4j_circuitbreaker_calls_total   -- количество вызовов по статусам
resilience4j_circuitbreaker_failure_rate  -- текущий процент ошибок
```

В Grafana можно настроить алерт когда CB переходит в OPEN — сигнал что внешний сервис недоступен.
