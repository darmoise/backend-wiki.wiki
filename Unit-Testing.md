# Стратегия тестирования backend-сервиса
Тестовая стратегия представляет собой распределение проверок по уровням. Цель состоит не в максимальном количестве тестов, а в быстром сигнале о регрессии при разумной стоимости поддержки.

## Пирамида тестов
| Уровень | Что проверяется | Инструменты | Доля |
|---|---|---|---|
| Unit | Чистая бизнес-логика без Spring и инфраструктуры | JUnit 5, Mockito, AssertJ | Основная |
| Slice | Отдельный слой приложения | `@WebMvcTest`, `@DataJpaTest`, `@JsonTest` | Средняя |
| Integration | Связка приложения с реальной инфраструктурой | `@SpringBootTest`, Testcontainers, WireMock | Меньшая |
| E2E | Критические пользовательские сценарии | HTTP через контур | Минимальная |

**Важно понимать**, что чем выше уровень теста, тем он медленнее и дороже (в связи с этим `@SpringBootTest` не рекомендуется использовать как режим по умолчанию).

## Что проверять на каждом уровне
### Unit tests
Unit tests применяются для следующего:
- расчёты;
- бизнес-правила;
- мапперы;
- оркестрация без инфраструктуры.

Unit tests обычно не подходят для следующего:
- SQL и JPA mapping;
- поведение транзакций;
- JSON serialization;
- интеграции с БД, брокером и HTTP.

### Slice tests
Slice tests позволяют поднять только нужный слой приложения.

`@WebMvcTest` используется для:
- контроллеров;
- валидации;
- HTTP кодов;
- JSON contract;
- обработки исключений.

`@DataJpaTest` используется для:
- repository;
- JPQL и native SQL;
- mapping;
- ограничений и индексов;
- транзакционного поведения на уровне persistence.

`@JsonTest` используется для:.
- проверки Jackson mapping;
- проверки кастомных serializer и deserializer;
- проверки `@JsonComponent`;
- проверки структуры JSON без поднятия всего приложения.

### Integration tests
Integration tests применяются, если требуется проверить реальную инфраструктуру:
- PostgreSQL вместо H2;
- Kafka или RabbitMQ вместо mock;
- HTTP интеграцию через WireMock;
- миграции Flyway или Liquibase;
- транзакционные сценарии и locking.

## Mock vs Real Dependencies
Обычно имеет смысл мокать:
- внешние HTTP клиенты на уровне unit и slice tests;
- `Clock`, id generator и прочие технические зависимости;
- тяжёлые внешние системы, поведение которых не относится к цели теста.

Не следует мокать
- JPA repository, если проверяется реальный SQL;
- PostgreSQL-специфичное поведение через H2;
- broker, если требуется проверить retry, DLT или semantics доставки.

## H2 vs PostgreSQL
H2 является легкой встраиваемой реляционной БД, она удобна для быстрых smoke tests, но не повторяет PostgreSQL полностью. Отличия обычно состоят в следующем:
- другой SQL dialect;
- другое поведение planner и индексов;
- нет части PostgreSQL-специфичных возможностей (`jsonb`, locking, `FOR UPDATE SKIP LOCKED`).

**Важно понимать**, что если сервис зависит от SQL, транзакций или locking, рекомендуется использовать PostgreSQL через Testcontainers.

## Testcontainers
Testcontainers представляет собой способ поднимать реальную инфраструктуру в Docker на время теста.

Преимущества состоят в следующем:
- поведение ближе к production;
- проверяются миграции, SQL и интеграция;
- меньше риск ложноположительного сигнала, который часто возникает с H2 и mock.

```java
@Testcontainers
@SpringBootTest
class UserRepositoryIT {

    @Container
    static PostgreSQLContainer<?> postgres =
        new PostgreSQLContainer<>("postgres:16");

    @DynamicPropertySource
    static void properties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }
}
```

## `@DataJpaTest`
`@DataJpaTest` представляет собой test slice для persistence слоя.

```java
@DataJpaTest
class OrderRepositoryTest {

    @Autowired
    private OrderRepository orderRepository;

    @Test
    void shouldFindOnlyPendingOrders() {
        ...
    }
}
```

Этот режим применяется для repository, mapping и SQL. Если поведение H2 недостаточно показательно, его имеет смысл сочетать с Testcontainers.

## `@WebMvcTest` и `MockMvc`
`@WebMvcTest` применяется для web слоя без поднятия полной инфраструктуры.

```java
@WebMvcTest(OrderController.class)
class OrderControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private OrderService orderService;

    @Test
    void shouldReturn400WhenAmountIsNegative() throws Exception {
        mockMvc.perform(post("/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .content("""
                    {"amount": -1}
                """))
            .andExpect(status().isBadRequest());
    }
}
```

Подход применяется для проверки контракта HTTP, валидации и ошибок контроллера.

## WireMock
WireMock используется для стабилизации внешнего HTTP API в тестах.

```java
stubFor(get(urlEqualTo("/customers/42"))
    .willReturn(okJson("{\"id\":42,\"status\":\"ACTIVE\"}")));
```

Подход позволяет не зависеть от внешней системы на CI и при этом проверить HTTP integration.

## Интеграции с брокером
Для интеграции с брокером полезно иметь хотя бы следующие проверки:
- успешная публикация и обработка;
- retry;
- DLT или DLQ;
- идемпотентная повторная обработка;
- сериализация и contract сообщения.

## Частые ошибки
Типичные ошибки состоят в следующем:
- всё тестируется через `@SpringBootTest`;
- repository mock используется вместо реальной проверки persistence;
- количество тестов ставится выше качества сигнала;
- negative cases и retry сценарии не покрываются;
- H2 используется там, где важны особенности PostgreSQL.

# Mockito 4
## Аннотации
1. _@Mock_ используется для создания mock-зависимости.
2. _@Spy_ используется для слежки за уже существующим экземпляром класса.

**Пример:**
```java
@Spy
List<String> spiedList = new ArrayList<String>();

@Test
public void whenUseSpyAnnotation_thenSpyIsInjectedCorrectly() {
    spiedList.add("one");
    spiedList.add("two");

    Mockito.verify(spiedList).add("one");
    Mockito.verify(spiedList).add("two");

    assertEquals(2, spiedList.size());

    Mockito.doReturn(100).when(spiedList).size();
    assertEquals(100, spiedList.size());
}
```
3. _@InjectMocks_ используется, чтобы указать класс, в который необходимо внедрить зависимости.

## Функции
### Mockito
1. _when_ используется, чтобы указать метод для заглушки.
2. _lenient_ используется, чтобы отключить проверку на наличие потенциальных проблем заглушки, таких как "unnecessary stubbing" (лишняя заглушка) и "stubbing argument mismatch" (неподходящий аргумент заглушки).
3. _doNothing_ используется, чтобы создать заглушку void-метода.
4. _verify_ используется, чтобы проверить факт вызова метода.

### OngoingStubbing
1. _thenReturn_ используется, чтобы указать какие значения будут возвращены при вызове метода.
2. _thenThrow_ использует, чтобы указать какой тип исключения будет выброшен при вызове метода.
3. _thenCallRealMethod_ используется, чтобы указать, что будет вызван _реальный_ метод.
4. _thenAnswer_ используется, чтобы указать реализацию интерфейса _Answer_ метод которого и будет вызван.

# Assertins
## JUnit 5
1. _assertEquals_ используется для проверки, что ожидаемое (expected) и фактическое (actual) значения равны.
2. _assertThrow_ используется для проверки, что выполняемый код выбрасывает исключение определенного типа.
3. _assertDoesNotThrow_ используется для проверки, что код выполняется без выброса исключения.

## AssertJ 3
### Assertions
1. _assertThat_ используется, чтобы указать актуальное значение и создать новый экземпляр assert-класса.
2. _assertThatCode_ используется для захвата и последующей проверки на Throwable. 
3. _assertThatThrownBy_ используется для захвата и последующей проверки, что выбрасывается Throwable. 

### AbstractAssert
1. _isEqualTo_ используется для проверки, что ожидаемое (expected) и фактическое (actual) значения равны.
2. _isInstanceOf_ используется для проверки, что значение является экземпляром определенного типа.

**Пример:**
```java
class ExampleTest {
    @Test
    void whenThrowsNewException() {
        Assertions.assertThatThrownBy(() -> { throw new Exception("Hello world"); })
            .isInstanceOf(Exception.class);
    }
}
```

### AbstractObjectAssert
1. _usingRecursiveComparison_ используется для включения рекурсивной стратегии сравнения полей при вызове связанного утвеждения (например, _isEqualTo_). 
Можно использовать если для класса не переопределен метод _equals_.

### AbstractThrowableAssert
1. _doesNotThrowAnyException_ используется для проверки, что код выполняется без выброса исключения.

**Пример:**
```java
class ExampleTest {
    @Test
    void whenPrint_thenDoesNotThrowsException() {
        Assertions.assertThatCode(() -> System.out.println("Hello world"))
            .doesNotThrowAnyException();
    }
}
```

## Кейсы
### Создание mock'ов для даты
```java
LocalDateTime fixedDateTime = LocalDateTime.of(2024, 2, 27, 12, 0, 0);

try (MockedStatic<LocalDateTime> mockedStatic = mockStatic(LocalDateTime.class, Mockito.CALLS_REAL_METHODS)) {
    mockedStatic.when(LocalDateTime::now).thenReturn(fixedDateTime);
    // тестируемый код
}
```

### Тестирование @Async методов
```java
@SpringBootTest
@ExtendWith(SpringExtension.class)
@ContextConfiguration(classes = {OrderService.class})
class OrderServiceTest {
    @MockitoSpyBean // работает, как @Autowired
    private OrderService sut;

    @Test
    void processOrderAsync_shouldReturnCompletedFuture() throws Exception {
        CompletableFuture<String> future = sut.processOrderAsync("789");

        await()
            .atMost(2, TimeUnit.SECONDS)
            .until(future::isDone);

        assertThat(future).isCompletedWithValue("Order processed: 789 processed");
    }

    @Test
    void notifyExternalSystem_shouldBeCalledAsynchronously() {
        sut.notifyExternalSystem("ORDER-42"); // @Async-метод

        await()
            .atMost(2, TimeUnit.SECONDS)
            .untilAsserted(() -> {
                verify(sut, times(1)).notifyExternalSystem("ORDER-42");
            });
    }
}
```

# Helpers
```java
@Slf4j
@NoArgsConstructor(access = AccessLevel.PRIVATE)
public final class ResourceUtils {
    public static ObjectMapper create() {
        return JsonMapper.builder()
            .addModule(new JavaTimeModule())
            .addModule(new Jdk8Module())
            .addModule(new ParameterNamesModule(JsonCreator.Mode.PROPERTIES))
            .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false)
            .build();
    }
    
    private static final ObjectMapper objectMapper = create();

    public static <T> T readObject(
        final String path,
        final String name,
        final TypeReference<T> typeRef
    ) {
        T result;
        try {
            URL url = Resources.getResource(path + name);

            result = objectMapper.readValue(
                url,
                typeRef
            );
        } catch (IOException e) {
            throw new RuntimeException(e);
        }

        return result;
    }

    public static <T> T readObject(
        final String path,
        final String name,
        final Class<T> clazz
    ) {
        return readObject(
            path,
            name,
            new TypeReference<>() {
                @Override
                public Type getType() {
                    return clazz;
                }
            }
        );
    }

    public static String readString(
        final String path,
        final String name
    ) {
        try {
            URL url = Resources.getResource(path + name);

            return objectMapper.readTree(url)
                .toString();
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }

    public static Map<String, Object> readAndMergeMaps(
        final String path,
        final String... names
    ) {
        val map = new HashMap<String, Object>();

        for (String fileName : names) {
            map.putAll(
                readObject(
                    path,
                    fileName,
                    new TypeReference<>() {
                    }
                )
            );
        }

        return map;
    }

    public static Map<String, Object> readMap(
        final String path,
        final String name
    ) {
        return readObject(
            path,
            name,
            new TypeReference<>() {
            }
        );
    }

    public static <T> T generateObject(
        final String path,
        final String fileName,
        final Map<String, Object> context,
        final TypeReference<T> typeRef
    ) {
        val loader = new MustacheResourceTemplateLoader(
            Resources.getResource(path).toString(),
            ""
        );
        val reader = loader.getTemplate(fileName);
        val template = Mustache.compiler()
            .compile(reader);

        val json = template.execute(
            context
        );

        return objectMapper.readValue(
            json,
            typeRef
        );
    }
}
```

# Источники
1. https://www.baeldung.com/mockito-annotations
2. https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html
3. https://junit.org/junit5/docs/5.0.3/api/org/junit/jupiter/api/Assertions.html
4. https://javadoc.io/doc/org.assertj/assertj-core/latest/index.html