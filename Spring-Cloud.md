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
Декларативный REST клиент.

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
