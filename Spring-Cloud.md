# Spring Cloud Context
Клиент для загрузки properties файлов с Config Server и загрузки в DI-контейнер бинов, специфичных для Spring Cloud компонентов. Поддерживает

# Spring Cloud Security
Расширение Spring Security, реализует:
* Единый вход OAuth2, с ретрансляцией токенов (проброс токенов извне, через Gateway).
* Защиту ресурсов токенами OAuth2

Пример:
Создаем конфигурацию для web security:
```java
@Configuration
public class WebSecurityConfiguration {
    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .csrf(AbstractHttpConfigurer::disable)
            .authorizeHttpRequests(ahr -> {
                ahr.requestMatchers(
                        // путь, доступ к которому возможен только после авторизации
                        "/api/v1/private/**" 
                    ).fullyAuthenticated()
                    .anyRequest().permitAll(); // любой запрос, разрешить всем
            })
            .httpBasic(Customizer.withDefaults()) // basic auth используем
            .build();
    }

    // использщуется для хранения пароля в хэшированном виде
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder(8);
    }
}
```

Далее создаем сервис, который обращается к БД для получения данных о пользователе (должен реализовывать интерфейс UserDetailsService):
```java
@Service
@RequiredArgsConstructor
public class UserService implements UserDetailsService {
    private final PasswordEncoder passwordEncoder;
    private final UserHelperService userHelperService;
    private final UserMapper userMapper;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        /* 
         * Получаем данные пользователя из таблицы
         * Модель реализует интерфейс UserDetails
         */
        return userMapper.toModel(
            userHelperService.findByUsername(username)
        );
    }
    
    // ...
    // ТУТ ДРУГОЙ КОД
    // ...

    // создаем пользователя, пароль хэшируем
    private UserEntity createUserEntity(final RegUser model) {
        val account = new Account();
        val encodedPassword = passwordEncoder.encode(model.password());
        val spk = Base58.encode(account.getSecretKey());

        return userMapper.toEntity(model)
            .setPassword(encodedPassword)
            .setAddress(account.getPublicKey().toBase58())
            .setPk(spk);
    }
}
```

Создаем authorization provider для basic auth:
```java
@Slf4j
@Component
@RequiredArgsConstructor
public class UserAuthenticationProvider implements AuthenticationProvider {
    private final PasswordEncoder passwordEncoder;
    private final UserService userService;

    @Override
    public Authentication authenticate(Authentication authentication) throws AuthenticationException {
        val username = authentication.getName(); // получаем имя пользователя из запроса
        val rawPassword = authentication.getCredentials().toString(); // получаем пароль
        
        // получаем данные для пользователя из таблицы
        UserDetails userDetails = userService.loadUserByUsername(username); 
        val encodedPassword = userDetails.getPassword();

        // проверяем хэши паролей
        if (passwordEncoder.matches(rawPassword, encodedPassword)) {
            return new UsernamePasswordAuthenticationToken(
                username,
                encodedPassword,
                userDetails.getAuthorities()
            );
        }
        else {
            // выбрасываем исключение, если данные для авторизации некорректные
            throw new BadCredentialsException(ErrorCode.CREDENTIALS.getMessage());
        }
    }

    @Override
    public boolean supports(Class<?> authentication) {
        return authentication.equals(UsernamePasswordAuthenticationToken.class);
    }
}
```

# Spring Cloud OpenFeign
Декларативный REST клиент: HTTP вызов описывается интерфейсом с аннотациями, а реализацию во время старта приложения создает Spring Cloud OpenFeign (прокси поверх библиотеки Feign). В платежных и переводных сервисах такой клиент обычно стоит на границе с внешними системами: процессинг, антифрод, курсы валют, справочники, соседние микросервисы.

## FeignClient: объявление и настройка
Включение выполняется через `@EnableFeignClients` на конфигурационном классе или на главном классе приложения. Клиент объявляется интерфейсом:

```java
@FeignClient(
    name = "antifraud-client",
    url = "${integration.antifraud.url}",
    configuration = AntifraudFeignConfig.class
)
public interface AntifraudClient {

    @PostMapping("/v1/checks")
    CheckResponse check(
        @RequestHeader("Idempotency-Key") String idempotencyKey,
        @RequestBody CheckRequest request
    );
}
```

Основные атрибуты `@FeignClient`:
1. `name` (идентификатор клиента): служит префиксом для настроек `spring.cloud.openfeign.client.config.<name>.*`, именем бина и, при наличии service discovery, логическим именем сервиса;
2. `url`: прямой адрес; при его отсутствии адрес определяется через discovery и балансировщик нагрузки (Spring Cloud LoadBalancer);
3. `configuration`: класс с бинами только для этого клиента (`Retryer`, `ErrorDecoder`, `RequestInterceptor`, `Logger.Level`, `Contract`, `Encoder`, `Decoder`);
4. `fallbackFactory` и `fallback`: запасная реализация (фабрика дает доступ к причине сбоя, поэтому предпочтительнее). Работают только при `spring.cloud.openfeign.circuitbreaker.enabled=true`, иначе атрибут молча игнорируется (сверить с документацией);
5. `path`: общий префикс путей клиента.

Важно понимать следующее. Класс из `configuration` не должен попадать в общий component scan: иначе его бины станут глобальными для всех Feign клиентов. Поэтому такой класс либо не помечают `@Configuration`, либо выносят за пределы сканируемого пакета.

Включение `spring.cloud.openfeign.circuitbreaker.enabled=true` имеет побочные эффекты: каждый вызов Feign оборачивается собственным размыкателем Spring Cloud CircuitBreaker и, при Resilience4j, `TimeLimiter` с таймаутом по умолчанию 1 секунда, который сработает раньше `readTimeout`; а fallback клиента перехватывает ошибку раньше аспектов `@Retry` и `@CircuitBreaker` на вызывающем сервисе, и они перестают видеть исключения. Поэтому в одном вызове нужен один слой устойчивости: либо Feign fallback, либо Resilience4j аспекты на сервисе (в примерах ниже выбраны аспекты, а `fallbackFactory` у клиента не используется).

Fallback скрывает сбой от вызывающего кода. Для платежных операций это опасно: «заглушка», возвращающая успешный ответ, превращает отказ антифрода в разрешение операции. Fallback допустим для справочников и кэшируемых данных; для операций, меняющих деньги, правильнее вернуть явную ошибку или статус «неизвестно» (см. раздел про неопределенный результат вызова).

### Что сказать на собеседовании по FeignClient
1. Feign клиент представляет собой интерфейс с аннотациями, реализацию создает Spring при старте; настройки задаются через `configuration` и через `spring.cloud.openfeign.client.config.<name>`;
2. конфигурационный класс клиента нельзя класть в общий component scan, иначе настройки применятся ко всем клиентам;
3. fallback на операциях, меняющих состояние, опасен: он превращает сбой в «успех» или в молчаливое решение, а работает только при включенном `circuitbreaker.enabled`;
4. для фабрики fallback полезна причина сбоя: от нее зависит, ретраить, возвращать ошибку или помечать операцию как неизвестную.

## Выбор клиента: OpenFeign, RestClient, WebClient, HTTP Interface
В экосистеме Spring есть несколько способов писать HTTP клиенты:
1. Spring Cloud OpenFeign: декларативный клиент с богатой интеграцией со Spring Cloud (LoadBalancer, Resilience4j, Micrometer); по состоянию на последние известные автору релизы проект находится в режиме поддержки, а Spring рекомендует HTTP Interface (сверить с документацией по актуальной версии Spring Cloud);
2. `RestClient` (Spring Framework 6.1+): синхронный fluent клиент, замена `RestTemplate` для блокирующего кода;
3. `WebClient`: неблокирующий клиент для реактивного стека; в блокирующем сервисе используется редко, если нет нужды в потоковой обработке;
4. HTTP Interface (`@HttpExchange`, Spring Framework 6+): декларативный интерфейс, как в Feign, но поверх `RestClient` или `WebClient`; прокси создается через `HttpServiceProxyFactory`.

Пример HTTP Interface поверх `RestClient`:

```java
public interface RatesApi {
    @GetExchange("/v1/rates/{pair}")
    RateResponse rate(@PathVariable String pair);
}

@Bean
RatesApi ratesApi(RestClient.Builder builder) {
    RestClient client = builder.baseUrl("https://rates.example.com").build();
    return HttpServiceProxyFactory
        .builderFor(RestClientAdapter.create(client))
        .build()
        .createClient(RatesApi.class);
}
```

Практический выбор такой: в существующем проекте на Spring Cloud OpenFeign остается стабильным и понятным вариантом; в новом коде на Spring Boot 3.2+ естественнее `@HttpExchange` с `RestClient`, поскольку не требует отдельной библиотеки и развивается вместе с фреймворком. В обоих случаях принципы одинаковы: явные таймауты, маппинг ошибок, пул соединений, наблюдаемость.

### Что сказать на собеседовании по выбору клиента
1. Feign, `RestClient` и `@HttpExchange` решают одну задачу: типизированный HTTP клиент; различаются интеграцией и скоростью развития;
2. OpenFeign в режиме поддержки (сверить с документацией), для нового кода стоит рассматривать `@HttpExchange` на `RestClient`;
3. `WebClient` нужен для реактивной модели, в блокирующем сервисе он не дает выигрыша;
4. выбор клиента вторичен по отношению к таймаутам, ретраям и идемпотентности.

## Таймауты Feign клиента
Таймауты относятся к главным настройкам клиента. Нужно знать два значения:
1. `connectTimeout`: время ожидания установления TCP соединения;
2. `readTimeout`: время ожидания данных после отправки запроса (между байтами ответа, а не на весь ответ целиком).

Дефолты Feign (порядка 10 секунд на соединение и 60 секунд на чтение, сверить с документацией) слишком велики для синхронного сценария «перевод»: поток запроса, соединение пула и поток Tomcat будут заняты минуту, и при деградации внешней системы пул потоков исчерпается. Таймауты нужно задавать явно, исходя из бюджета времени всей операции (см. раздел про таймаут бюджет).

```yaml
spring:
  cloud:
    openfeign:
      client:
        config:
          default:
            connectTimeout: 500
            readTimeout: 2000
            loggerLevel: basic
          antifraud-client:
            readTimeout: 600
```

Раздел `default` задает значения для всех клиентов, раздел с именем клиента переопределяет их. Для `readTimeout` важна разница между чтением и общим временем: медленный ответ, отдаваемый по байту, может обходить `readTimeout`, поэтому поверх него нужен общий дедлайн операции (в OkHttp это `callTimeout`; `TimeLimiter` Resilience4j для синхронного Feign не подходит, он работает только с `CompletableFuture`).

## Retryer и опасность ретраев на POST
Библиотека Feign сама по себе ретраит запросы стандартным `Retryer.Default`, но Spring Cloud OpenFeign подставляет `Retryer.NEVER_RETRY` (сверить с документацией). Любые ретраи лучше выносить в Resilience4j, чтобы не получить два вложенных слоя повторов и умножение нагрузки (3 повтора Feign на 3 повтора Resilience4j дают 9 запросов).

Главная опасность состоит в том, что ретрай на операции, меняющей состояние, может выполнить ее дважды. Сценарий: запрос `POST /transfers` дошел до внешней системы, деньги списаны, но ответ потерян из за таймаута; повтор создает второй перевод. Правила:
1. безопасно повторять методы идемпотентные по семантике: `GET`, `PUT`, `DELETE`;
2. `POST` повторять только вместе с ключом идемпотентности (`Idempotency-Key`), который внешняя система умеет распознавать;
3. повторять только ошибки, которые могут быть временными: сетевые сбои, `503`, `429` (с учетом `Retry-After`), но не `400`, `401`, `403`, `404`, `409`, `422`;
4. ограничивать число попыток и общее время, использовать экспоненциальную задержку с джиттером;
5. после таймаута чтения на не идемпотентной операции не повторять вслепую, а сначала выяснить статус (см. раздел про неопределенный результат).

## ErrorDecoder и классификация ошибок
`ErrorDecoder` превращает HTTP ответ с ошибкой в исключение. Без него Feign бросает общий `FeignException`, и вызывающий код вынужден разбирать статусы. Правильная схема: перевести ответы внешней системы в доменные исключения и разделить их на повторяемые и неповторяемые.

```java
public class AntifraudErrorDecoder implements ErrorDecoder {
    private final ErrorDecoder fallback = new ErrorDecoder.Default();

    @Override
    public Exception decode(String methodKey, Response response) {
        int status = response.status();
        if (status == 429 || status == 503) {
            return new RetryableIntegrationException(methodKey, status);
        }
        if (status == 502 || status == 504) {
            // шлюз не получил ответ: запрос мог дойти до партнера, результат неизвестен
            return new UnknownOutcomeException(methodKey, status);
        }
        if (status == 409) {
            return new DuplicateRequestException(methodKey);
        }
        if (status >= 400 && status < 500) {
            return new RejectedByPartnerException(methodKey, status);
        }
        return fallback.decode(methodKey, response);
    }
}
```

Классификация состоит в том, что:
1. `RetryableIntegrationException` (`429`, `503`: запрос заведомо не обработан): допускает повтор при условии идемпотентности;
2. `RejectedByPartnerException` (ошибка запроса или отказ): повтор бессмыслен, ошибку нужно показать пользователю или перевести в статус «отклонено»;
3. таймаут, обрыв соединения, `502` и `504` от шлюза (`UnknownOutcomeException`): результат неизвестен, это отдельный класс, не равный ни успеху, ни отказу; повторять такой вызов можно только с тем же `Idempotency-Key` или после запроса статуса.

Исключения Feign для таймаутов (`RetryableException` с причиной `SocketTimeoutException`) не должны превращаться в «ошибку, операция не выполнена»: это неверно для запросов, которые могли дойти до сервера.

## RequestInterceptor: заголовки, трассировка, авторизация
`RequestInterceptor` выполняется перед каждым запросом и подходит для сквозных заголовков:
1. трассировка (`traceparent`, `X-Request-Id`): при наличии Micrometer Tracing и подключенной интеграции с Feign заголовки добавляются автоматически (проверить, что клиент создан как Spring бин, а не вручную через `Feign.builder()`); иначе заголовок проставляется вручную из MDC;
2. авторизация: Bearer токен из `OAuth2AuthorizedClientManager`, подпись запроса, API key;
3. `Idempotency-Key`: ключ должен создаваться на уровне бизнес-операции и сохраняться в БД, а не генерироваться заново при каждой попытке; поэтому передавать его лучше аргументом метода (как в примере выше), а не генерировать в перехватчике.

```java
@Bean
RequestInterceptor correlationInterceptor() {
    return template -> {
        String traceId = MDC.get("traceId");
        if (traceId != null) {
            template.header("X-Request-Id", traceId);
        }
    };
}
```

Если ключ генерируется в перехватчике, каждая попытка получит новый ключ, и идемпотентность на стороне партнера не сработает. Это типичная ошибка.

## Logger.Level и безопасность логов
`Logger.Level` управляет подробностью логирования Feign:
1. `NONE`: без логов (значение по умолчанию);
2. `BASIC`: метод, URL, статус и время;
3. `HEADERS`: плюс заголовки запроса и ответа;
4. `FULL`: плюс тела запроса и ответа.

Логирование Feign работает только на уровне `DEBUG` для логгера интерфейса клиента. В платежном домене `FULL` в production запрещен: в логи попадут номера карт, токены, персональные данные. Рекомендуемая практика: `BASIC` в production, а при расследовании временно повышать уровень для конкретного клиента и маскировать чувствительные поля.

## Пул соединений HTTP клиента
Стандартный клиент Feign работает поверх `HttpURLConnection`: у JDK есть внутренний keep-alive кэш соединений (`http.maxConnections`, по умолчанию 5), но нет управляемого пула, метрик и настройки на каждый маршрут, поэтому при нагрузке соединения создаются заново, а это дорого из за TCP и TLS рукопожатий. Для production подключают клиент с пулом:
1. Apache HttpClient 5 (`feign-hc5`): пул, настройка `maxTotal` и `maxPerRoute`, время жизни соединения, проверка устаревших соединений, поддержка mTLS через `SSLContext`;
2. OkHttp (`feign-okhttp`): пул соединений, HTTP/2, настройка таймаутов;
3. в Spring Cloud OpenFeign включается свойствами `spring.cloud.openfeign.httpclient.hc5.enabled=true` или `spring.cloud.openfeign.okhttp.enabled=true` (сверить с документацией).

Размер пула нужно согласовывать с нагрузкой и с лимитами партнера: `maxPerRoute` ниже числа одновременных запросов превращает пул в очередь, выше лимитов партнера приводит к `429`. Время жизни соединения (`timeToLive`) должно быть меньше таймаута простоя на балансировщиках и прокси, иначе клиент будет получать обрыв на «протухшем» соединении.

### Что сказать на собеседовании по таймаутам, ретраям и ошибкам
1. Таймауты задаются явно и согласуются с бюджетом всей операции; дефолты Feign слишком велики;
2. ретраи выносятся в один слой (Resilience4j) и допустимы для идемпотентных операций или для `POST` с ключом идемпотентности;
3. `ErrorDecoder` разделяет ошибки на повторяемые (`429`, `503`), окончательные отказы и «неизвестный результат» (таймаут, `502`, `504`);
4. `Idempotency-Key` создается один раз на бизнес-операцию и передается во все попытки;
5. в production используется клиент с пулом (HC5 или OkHttp), а `Logger.Level.FULL` не включается из за чувствительных данных.

## Resilience4j в интеграциях
Resilience4j представляет собой набор легких модулей устойчивости для Java: каждый модуль независим и подключается аннотациями (`@CircuitBreaker`, `@Retry`, `@Bulkhead`, `@TimeLimiter`, `@RateLimiter`) или программно. В Spring Boot 3 используется стартер `resilience4j-spring-boot3` (сверить с документацией).

Назначение модулей:
1. `CircuitBreaker` (размыкатель цепи): при высокой доле ошибок или медленных вызовов переходит в `OPEN` и быстро отклоняет запросы, затем через `waitDurationInOpenState` пробует `HALF_OPEN`; защищает и вызывающую сторону (не копит потоки), и партнера (дает ему восстановиться);
2. `Retry`: повторяет вызов при указанных исключениях с числом попыток и интервалом; поддерживает экспоненциальный backoff и случайный разброс (jitter);
3. `Bulkhead` (переборка): ограничивает число параллельных вызовов (семафор) или выделяет отдельный пул потоков; изолирует медленного партнера, чтобы он не забрал все потоки сервиса;
4. `TimeLimiter`: ограничивает время выполнения асинхронного вызова (`CompletableFuture`); для синхронных вызовов основной защитой остаются таймауты HTTP клиента;
5. `RateLimiter`: ограничивает частоту вызовов, чтобы не превысить квоту партнера.

Порядок аспектов в Resilience4j Spring Boot по умолчанию такой: `Retry ( CircuitBreaker ( RateLimiter ( TimeLimiter ( Bulkhead ( функция ) ) ) ) )`. Практическое следствие состоит в том, что `Retry` стоит снаружи: каждая попытка отдельно учитывается размыкателем, а когда он разомкнут, `CallNotPermittedException` не должен повторяться (это исключение нужно добавить в `ignoreExceptions` для `Retry`). Порядок можно менять через свойства `*AspectOrder` (сверить с документацией).

Экспоненциальный backoff с джиттером нужен, чтобы клиенты не ретраили синхронно и не создавали «волну» повторов (thundering herd). Задержка растет в `multiplier` раз, а случайный разброс (`randomizedWaitFactor`) размазывает повторы во времени.

```yaml
resilience4j:
  circuitbreaker:
    instances:
      antifraud:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 50
        minimumNumberOfCalls: 20
        failureRateThreshold: 50
        slowCallDurationThreshold: 500ms
        slowCallRateThreshold: 80
        waitDurationInOpenState: 10s
        permittedNumberOfCallsInHalfOpenState: 5
        ignoreExceptions:
          - com.example.RejectedByPartnerException
  retry:
    instances:
      antifraud:
        maxAttempts: 2
        waitDuration: 100ms
        enableExponentialBackoff: true
        exponentialBackoffMultiplier: 2
        enableRandomizedWait: true
        randomizedWaitFactor: 0.5
        retryExceptions:
          - com.example.RetryableIntegrationException
        ignoreExceptions:
          - io.github.resilience4j.circuitbreaker.CallNotPermittedException
  bulkhead:
    instances:
      antifraud:
        maxConcurrentCalls: 20
        maxWaitDuration: 0
  ratelimiter:
    instances:
      antifraud:
        limitForPeriod: 100
        limitRefreshPeriod: 1s
        timeoutDuration: 0
```

Пример использования:

```java
@Service
@RequiredArgsConstructor
public class AntifraudGateway {
    private final AntifraudClient client;

    // fallback стоит на внешнем слое (@Retry), поэтому срабатывает только после исчерпания повторов
    @Retry(name = "antifraud", fallbackMethod = "onCheckFailed")
    @CircuitBreaker(name = "antifraud")
    @Bulkhead(name = "antifraud")
    public CheckResult check(String idempotencyKey, CheckRequest request) {
        return CheckResult.from(client.check(idempotencyKey, request));
    }

    private CheckResult onCheckFailed(String idempotencyKey, CheckRequest request, Throwable cause) {
        // антифрод недоступен: операция уходит на ручную проверку, а не разрешается молча
        return CheckResult.manualReview(cause.getClass().getSimpleName());
    }
}
```

Расположение `fallbackMethod` важно. Аспекты вложены (`Retry` снаружи), и fallback внутреннего аспекта перехватывает исключение раньше внешних: если поставить `fallbackMethod` с параметром `Throwable` на `@CircuitBreaker`, `@Retry` никогда не увидит ошибку, и повторов не будет. Поэтому fallback ставят на самый внешний аспект или сужают тип параметра fallback до конкретного исключения.

Метрики Resilience4j публикуются через Micrometer (`resilience4j_circuitbreaker_state`, `resilience4j_circuitbreaker_calls_seconds`, `resilience4j_retry_calls`, `resilience4j_bulkhead_available_concurrent_calls`, `resilience4j_ratelimiter_available_permissions`) и показываются в Grafana. Нужны алерты на длительное нахождение в состоянии `OPEN`, рост доли медленных вызовов и частые переходы между состояниями.

Типичные ошибки:
1. вложенные ретраи в Feign, Resilience4j и в вызывающем сервисе, умножающие нагрузку;
2. ретраи `POST` без ключа идемпотентности;
3. `CircuitBreaker`, считающий бизнес отказы (`4xx`) ошибками и размыкающийся на корректных ответах;
4. общий `Bulkhead` на всех партнеров, вместо отдельного на каждого;
5. fallback, молча разрешающий операцию;
6. отсутствие алертов на состояние размыкателей;
7. `@Retry` и `@CircuitBreaker` на методе, вызываемом из того же класса (аспект не сработает, вызов идет мимо прокси).

### Что сказать на собеседовании по Resilience4j
1. Модули независимы: `CircuitBreaker` защищает от каскадных сбоев, `Retry` от кратковременных, `Bulkhead` изолирует партнера, `RateLimiter` защищает квоту, `TimeLimiter` ограничивает время;
2. порядок аспектов по умолчанию: `Retry(CircuitBreaker(RateLimiter(TimeLimiter(Bulkhead))))`; `CallNotPermittedException` нужно исключить из повторов, а fallback ставить на внешний аспект;
3. backoff экспоненциальный с джиттером, чтобы избежать синхронной волны повторов;
4. бизнес отказы (`4xx`) не должны размыкать цепь;
5. метрики и алерты на состояние размыкателя обязательны, иначе защита работает вслепую.


# Spring Validation
Используется для валидации полей в запросе (пример, аннотации `@NotNull`, `@Size`, `@NotEmpty`, `@Positive`).
Можно создать кастомную аннотацию, для примера создадим аннотацию для проверки password и confirmPassword на эквивалетность.

Создадим саму аннотацию:
```java
@Documented
 // указываем класс, который используется для валидации
@Constraint(validatedBy = PasswordsEqualsValidator.class)
@Target({ElementType.TYPE, ElementType.METHOD, ElementType.FIELD, ElementType.PARAMETER})
@Retention(RUNTIME)
public @interface PasswordsEquals {
    String password(); // название поля пароля с паролем
    String confirmPassword(); // название поля с подтверждением пароля

    String message() default "Invalid password";

    Class<?>[] groups() default {};

    Class<? extends Payload>[] payload() default {};

    @Target({ ElementType.TYPE })
    @Retention(RetentionPolicy.RUNTIME)
    @interface List {
        PasswordsEquals[] value();
    }
}
```

Создадим сам валидатор (должен реализовывать ConstraintValidator):
```java
public class PasswordsEqualsValidator implements ConstraintValidator<PasswordsEquals, Object> {
    private String password;
    private String confirmPassword;

    @Override
    public void initialize(PasswordsEquals constraintAnnotation) { // принимает аннотацию на вход
        this.password = constraintAnnotation.password();
        this.confirmPassword = constraintAnnotation.confirmPassword();
    }

    @Override
    public boolean isValid(Object value, ConstraintValidatorContext context) { // 
        String passwordValue = (String) new BeanWrapperImpl(value).getPropertyValue(password);
        String confirmPasswordValue = (String) new BeanWrapperImpl(value).getPropertyValue(confirmPassword);

        return Objects.equals(passwordValue, confirmPasswordValue);
    }
}
```

Создадим объект, в котором будем проверять поля:
```java
@PasswordsEquals(
    password = "password",
    confirmPassword = "confirmPassword"
)
public record RegUserDto(
    @NotBlank(message = "Invalid username")
    String username,
    @NotBlank(message = "Password is empty")
    String password,
    @NotBlank(message = "Confirm password is empty")
    String confirmPassword
) {
}
```

## Config Server
Config Server представляет собой центральный сервис для хранения и выдачи внешней конфигурации приложениям в распределенной системе. Его практический смысл состоит в том, чтобы не хранить environment specific настройки внутри jar-файлов и не размазывать конфигурацию по каждому сервису вручную.
В микросервисной архитектуре разные сервисы обычно имеют разные настройки для `dev`, `test`, `stage` и `prod`: URL внешних систем, feature flags, timeout, retry policy, настройки интеграций, лимиты и параметры инфраструктуры. Config Server позволяет вынести эти настройки в отдельное централизованное хранилище и отдавать их приложениям при старте.
**Config Server отвечает на вопрос:** как приложениям централизованно получать конфигурацию по имени сервиса, профилю и версии?

**_Типичная схема выглядит так:_**
```text
service-a
service-b
service-c
    ↓
Spring Cloud Config Server
    ↓
Git repository / Vault / JDBC / другое backend-хранилище
```

Чаще всего Config Server связывают с Git repository. Это удобно, потому что изменения конфигурации становятся версионируемыми: можно посмотреть историю, сделать code review, откатить изменение и разделить настройки по профилям.

Пример структуры конфигурации в Git:

```text
config-repo/
  application.yml
  order-service.yml
  order-service-prod.yml
  payment-service.yml
  payment-service-prod.yml
```

При старте сервис обращается к Config Server и получает набор properties для своего имени приложения и активного профиля. Для Spring Boot приложения эти значения затем попадают в обычную модель конфигурации Spring: `Environment`, `PropertySource`, `@ConfigurationProperties` и `@Value`.

Пример клиентской настройки:

```yaml
spring:
  application:
    name: order-service
  config:
    import: "optional:configserver:http://config-server:8888"
```

Практический смысл Config Server особенно хорошо виден в нескольких сценариях:

1. нужно централизованно управлять настройками нескольких сервисов;
2. нужно разделять конфигурацию по окружениям;
3. нужно иметь историю изменений конфигурации;
4. нужно быстро откатить ошибочный конфиг;
5. нужно отделить сборку приложения от настроек конкретного runtime окружения;
6. нужно хранить часть конфигурации в более защищенном backend-хранилище, например Vault.

Важно не путать Config Server с service discovery. Config Server отвечает за конфигурацию приложений. Service discovery отвечает за поиск сетевых адресов сервисов. Также Config Server не должен быть местом для хранения произвольного бизнес-состояния.

В production нужно учитывать надежность Config Server. Если сервис не может получить конфигурацию при старте, он может не запуститься или запуститься с неполной конфигурацией. Поэтому Config Server обычно деплоят отказоустойчиво, ограничивают доступ к нему, защищают секреты и аккуратно управляют изменениями конфигурации.

Типичные ошибки:

1. хранить секреты в открытом Git repository без шифрования или интеграции с secret storage;
2. менять production конфигурацию без review;
3. делать Config Server единственной точкой отказа;
4. хранить в конфигурации бизнес-данные вместо технических настроек;
5. не версионировать изменения конфигурации;
6. не понимать, какие настройки применяются только при старте, а какие можно обновить во время работы приложения.

На собеседовании можно сказать так:

Config Server я понимаю как централизованный сервис внешней конфигурации для микросервисов. Сервисы при старте получают настройки для своего имени и профиля, а в Spring Boot эти значения попадают в обычный `Environment` и `PropertySource`. Чаще всего конфигурацию хранят в Git, чтобы иметь историю, review и rollback. Важно отдельно продумывать безопасность секретов, отказоустойчивость Config Server и не путать его с service discovery.

## Конфигурация в Kubernetes: ConfigMap, Secret и Spring Cloud Kubernetes
Config Server не единственный способ вынести конфигурацию. В Kubernetes чаще используют родные механизмы платформы:
1. `ConfigMap`: несекретные настройки; монтируются как файлы (`application.yml` в каталоге `config/`, подхватывается через `spring.config.import=optional:file:/config/`) или передаются переменными окружения;
2. `Secret`: пароли, токены, ключи, сертификаты; монтируются файлами или переменными окружения; сами по себе в `etcd` хранятся в кодировке base64, поэтому нужно шифрование на стороне кластера и ограничение доступа (RBAC);
3. внешние хранилища секретов (Vault, облачные менеджеры секретов) через операторы синхронизации или Spring Cloud Vault;
4. Spring Cloud Kubernetes: читает `ConfigMap` и `Secret` напрямую через API Kubernetes как источники свойств и умеет перезагружать конфигурацию (сверить с документацией по включению и правам ServiceAccount).

Практическое различие состоит в том, что при обновлении `ConfigMap` содержимое смонтированных файлов в поде со временем меняется, а переменные окружения не меняются до пересоздания пода. Приложение при этом не узнает об изменении само: нужен либо перезапуск (самый предсказуемый вариант, выкатка через `rollout restart`), либо механизм обновления в рантайме.

## RefreshScope и обновление конфигурации без перезапуска
`@RefreshScope` помечает бин, который пересоздается при событии обновления (`POST /actuator/refresh` или событие шины). Следует учитывать:
1. обновляются только бины в `@RefreshScope` и `@ConfigurationProperties` (через `ConfigurationPropertiesRebinder`); значения, уже прочитанные в обычные singleton бины через `@Value` в конструкторе, остаются прежними;
2. пулы соединений, `DataSource`, Kafka consumers и клиенты с состоянием так просто не обновляются: пересоздание таких бинов небезопасно и может привести к потерянным соединениям;
3. обновление выполняется на каждом экземпляре отдельно, поэтому в течение времени рассылки разные поды могут работать с разной конфигурацией;
4. изменение конфигурации в production, особенно таймаутов, лимитов и feature flags, должно проходить review и откатываться так же, как код.

Для критичных платежных настроек надежнее считать конфигурацию неизменной на время жизни пода и менять ее через выкатку. Обновление без перезапуска разумно оставлять для feature flags и уровней логирования.

## ConfigurationProperties и валидация настроек
`@ConfigurationProperties` связывает группу свойств с типизированным классом, что надежнее разрозненных `@Value`. Для интеграции с внешней системой удобно использовать `record` и валидацию:

```java
@Validated
@ConfigurationProperties(prefix = "integration.antifraud")
public record AntifraudProperties(
    @NotBlank String url,
    @NotNull @DurationMin(millis = 100) Duration readTimeout,
    @NotNull Duration connectTimeout,
    @Min(1) @Max(50) int maxPerRoute
) {}
```

Смысл валидации состоит в том, что приложение падает при старте (`fail fast`) с понятной ошибкой, а не в ночь на пятницу при первом обращении. Для включения нужна зависимость Bean Validation и регистрация класса через `@EnableConfigurationProperties` или `@ConfigurationPropertiesScan`.

## Секреты, профили и порядок источников
Правила работы с секретами:
1. секреты не попадают в Git, образ и логи; в логах и в `/actuator/env` значения маскируются, а `/actuator/configprops` и `/actuator/env` в production закрываются или ограничиваются;
2. ключи и сертификаты mTLS подключаются через хранилище (`Secret`, Vault) и ротируются без пересборки образа;
3. разные значения для окружений выбираются профилями (`application-prod.yml`) или переменными окружения, но не условной логикой в коде;
4. порядок источников важен: переменные окружения и аргументы командной строки перекрывают файлы, внешние файлы перекрывают упакованные в jar; в Spring Boot 3 дополнительные источники подключаются через `spring.config.import`;
5. профили не должны менять бизнес поведение: профиль `prod` отличает инфраструктурные адреса и лимиты, но не логику.

### Что сказать на собеседовании по конфигурации
1. Config Server, `ConfigMap` и `Secret` решают одну задачу: отделить настройки от сборки; в Kubernetes чаще используют `ConfigMap` и `Secret`;
2. `@RefreshScope` обновляет только помеченные бины; пулы, `DataSource` и consumers лучше менять перезапуском;
3. Настройки интеграций оформляются через `@ConfigurationProperties` с валидацией, чтобы приложение падало при старте, а не в работе;
4. Секреты хранятся вне Git, маскируются в логах и Actuator, ротируются без пересборки образа;
5. Профиль меняет окружение, но не бизнес логику.

# Интеграция с внешними системами в платежном сценарии
Платежный сервис почти всегда вызывает внешние системы (процессинг, антифрод, курсы валют, клиентские данные, внешние банки). Эти системы недоступны для отладки, имеют собственные лимиты и могут отвечать медленно или неоднозначно. Поэтому интеграционный слой проектируется отдельно от бизнес логики.

## Таймаут бюджет цепочки вызовов
Бюджет времени (`timeout budget`) представляет собой общее время, которое операция может потратить, распределенное по шагам. Если клиент ждет ответа 5 секунд, то внутри сервиса вызовы должны укладываться в меньшее значение, иначе клиент уйдет по таймауту раньше, а сервис продолжит работу над уже ненужным запросом.

Пример расчета для синхронного перевода с лимитом 5 секунд на входе:
1. запас на обработку и сериализацию: 500 мс;
2. проверка антифрода: до 1,5 секунды (две попытки по 600 мс и пауза 100 мс дают 1,3 секунды и помещаются, а при `readTimeout` 1500 мс повтор в бюджет не поместился бы);
3. запрос курса или лимитов: до 500 мс;
4. вызов процессинга: до 2 секунд;
5. запись в БД и публикация события: до 500 мс.

Правила:
1. таймаут нижнего вызова меньше таймаута вызывающего: для цепочки A → B → C таймаут B на вызов C должен быть меньше, чем таймаут A на вызов B (с учетом повторов), иначе возникает «зомби работа»;
2. суммарное время повторов (`попытки × таймаут + паузы`) должно помещаться в бюджет;
3. долгие шаги выносятся в асинхронную обработку: клиенту возвращается `202 Accepted` и статус операции, а итог приходит опросом или уведомлением.

## Передача дедлайна по цепочке
Распространение дедлайна (`deadline propagation`) состоит в том, что вызывающий сервис передает вызываемому оставшееся время, а вызываемый учитывает его и прекращает работу, когда время вышло. В gRPC дедлайн встроен в протокол и передается автоматически. В HTTP он передается заголовком (например `X-Request-Deadline` или `Request-Timeout`, единого стандарта нет, поэтому формат согласуется внутри компании).

Практическая реализация:
1. на входе определяется абсолютное время завершения (`Instant`) из заголовка или из значения по умолчанию;
2. значение сохраняется в контексте запроса (`ThreadLocal`, `MDC`, контекст реактивной цепочки);
3. `RequestInterceptor` Feign вычисляет оставшееся время и передает остаток дальше в заголовке; изменить таймаут конкретного вызова он не может (ему доступен только `RequestTemplate`), поэтому `readTimeout` на вызов задается параметром `Request.Options` в сигнатуре метода Feign интерфейса или настройкой клиента;
4. если остаток меньше минимально разумного, вызов не выполняется, возвращается ошибка таймаута сразу.

Это экономит ресурсы: сервисы не продолжают выполнять работу для клиента, который уже получил ошибку.

## Антикоррупционный слой
Антикоррупционный слой (`anti-corruption layer`, ACL) представляет собой прослойку между внешней моделью и доменной моделью сервиса. Он нужен для того, чтобы формат, названия, коды ошибок и особенности партнера не проникали в доменный код.

Состав слоя:
1. интерфейс порта в домене (`FraudCheckPort`), описанный терминами домена;
2. адаптер, реализующий порт через Feign или `RestClient`;
3. мапперы между DTO партнера и доменными объектами; отдельные DTO на клиент, не общие с доменом;
4. перевод кодов ошибок партнера в доменные исключения и статусы (см. `ErrorDecoder`);
5. учет особенностей партнера: ограничения на длину полей, форматы дат и сумм, собственные идентификаторы, отличающиеся от внутренних.

Практический смысл состоит в том, что при замене партнера или смене версии его API меняется только адаптер, а доменный код и тесты остаются прежними. Для денег важно не использовать `double`: суммы передаются как `BigDecimal` и строки с явной валютой и числом знаков, а округление фиксируется правилом.

## Неопределенный результат вызова: таймаут не означает отказ
При таймауте чтения или обрыве соединения результат вызова неизвестен: запрос мог дойти до партнера и выполниться, а ответ не вернулся. Рассматривать это как «операция не выполнена» нельзя, потому что можно не провести деньги и потерять перевод; рассматривать как «операция выполнена» тоже нельзя.

Схема работы с неопределенным результатом:
1. перед вызовом операция сохраняется в БД в статусе `PENDING` (или `SENT`) вместе с ключом идемпотентности и идентификатором операции, переданным партнеру;
2. при таймауте статус меняется на `UNKNOWN` (или остается `PENDING`), клиенту возвращается «в обработке», а не «ошибка»;
3. сверка (`reconciliation`): отдельный процесс или запланированная задача запрашивает у партнера статус по идентификатору операции (`GET /operations/{id}`) и переводит операцию в `SUCCESS` или `FAILED`;
4. повторная отправка допустима только с тем же ключом идемпотентности, чтобы партнер распознал дубль и вернул прежний результат;
5. если партнер не поддерживает идемпотентность и запрос статуса, нужна ручная или пакетная сверка (выписки, реестры по итогам дня);
6. для исходящих сообщений используется Outbox, для входящих Inbox, чтобы запись состояния и отправка не расходились.

Это основной ответ на вопрос о надежности интеграции: идемпотентность, повторы с ключом, статус «неизвестно» и сверка вместе дают корректность без распределенной транзакции.

## Мокирование внешних систем в тестах
Интеграционные тесты не должны ходить к реальным партнерам: они нестабильны, медленны и небезопасны. Основные инструменты:
1. `WireMock`: поднимает HTTP сервер в тесте, позволяет описать ответы, задержки (`withFixedDelay`), обрывы соединения (`Fault.CONNECTION_RESET_BY_PEER`), сценарии с состоянием (первый вызов `503`, второй `200`); в Spring Boot подключается через `WireMockExtension` и `@DynamicPropertySource` для подстановки адреса;
2. `MockWebServer` (OkHttp): легкий сервер очереди ответов, подходит для проверки запросов и простых сценариев;
3. контрактные тесты (Pact, Spring Cloud Contract): фиксируют согласованный контракт между потребителем и поставщиком и проверяют его на обеих сторонах;
4. `Testcontainers`: реальные PostgreSQL и Kafka вместе с WireMock в одном интеграционном тесте.

```java
@RegisterExtension
static WireMockExtension partner = WireMockExtension.newInstance()
    .options(wireMockConfig().dynamicPort())
    .build();

@DynamicPropertySource
static void props(DynamicPropertyRegistry registry) {
    registry.add("integration.antifraud.url", partner::baseUrl);
}

@Test
void timeoutLeavesTransferInUnknownStatus() {
    partner.stubFor(post("/v1/checks")
        .willReturn(ok().withFixedDelay(5_000)));

    transferService.submit(command);

    assertThat(repository.findStatus(command.id())).isEqualTo(Status.UNKNOWN);
}
```

Что обязательно проверять тестами интеграции:
1. успешный ответ и разбор тела;
2. `4xx`: нет повторов, операция отклонена;
3. `503` и `429`: повторы с ожидаемым числом попыток и одним и тем же ключом идемпотентности;
4. таймаут: статус `UNKNOWN`, а не `FAILED`;
5. разомкнутый размыкатель: быстрый отказ без обращения к партнеру;
6. дубликат ответа партнера и повторная доставка сообщения: состояние не меняется второй раз.

### Что сказать на собеседовании по интеграциям
1. Таймауты по цепочке убывают вниз; суммарное время с повторами помещается в бюджет операции; дедлайн передается дальше;
2. Внешняя модель отделяется антикоррупционным слоем: порт в домене, адаптер, отдельные DTO, перевод ошибок;
3. Таймаут означает «результат неизвестен»: операция сохраняется до вызова, повтор идет с тем же ключом идемпотентности, итог выясняется сверкой;
4. Внешние системы мокируются через WireMock или MockWebServer, а контракт проверяется Pact или Spring Cloud Contract;
5. Согласованность между БД и внешним миром достигается Outbox, Inbox и идемпотентностью, а не распределенной транзакцией.
