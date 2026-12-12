# JSON Web Token (JWT)
## Общее
JSON объект, который определен в открытом стандарте [RFC 7519](https://tools.ietf.org/html/rfc7519). Он содержит три блока, разделенных точками: заголовок(header), набор полей (payload) и сигнатуру. Первые два блока представлены в JSON-формате и дополнительно закодированы в формат base64. Набор полей содержит произвольные пары имя/значения, притом стандарт JWT определяет несколько зарезервированных имен (iss, aud, exp и др). Сигнатура может генерироваться при помощи и симметричных алгоритмов подписи/хеширования, и асимметричных. Кроме того, существует отдельный стандарт, отписывающий формат зашифрованного JWT-токена.

При попытке хакером подменить данные в header'ре или payload'е, токен станет не валидным, поскольку сигнатура не будет соответствовать изначальным значениям. А возможность сгенерировать новую сигнатуру у хакера отсутствует, поскольку секретный ключ для зашифровки лежит на сервере. Когда пользователь делает запрос к API приложения он добавляет полученный ранее access token, приложение, получив данный запрос с токеном, проверяет что данный токен действительный вычитывает полезные данные, которые помогут идентифицировать пользователя и проверить, что он имеет право на запрашиваемые ресурсы.

## Принцип работы
Первым делом пользователь проходит аутентификацию, конечно же если не делал этого ранее и в этом есть необходимость, а именно, например, вводит свой логин и пароль и приложение выдает ему 2 токена: access token и refresh token.

![Принцип работы](https://habrastorage.org/r/w1560/getpro/habr/upload_files/68f/886/85f/68f88685f07b452f29b048101cb024b4.png)

## Проверка подлинности
Для проверки подлинности токена достаточно взять его header и payload и получить по ним signature, используя ключ, который хранится на сервере. При подмене данных токена signature не будет совпадать.

## Header
Содержит информацию о том, как должна вычисляться JWT подпись. Хедер — это тоже JSON объект, который выглядит следующим образом (alg - алгоритм подписи, а typ - тип токена):
```json
{
  "header": { 
    "alg": "HS256", 
    "typ": "JWT" 
  }
}
```

Для подписи могут использоваться, как симметричные, так и асимметричные алгоритмы.

## Payload
Payload — это полезные данные, которые хранятся внутри JWT. Эти данные также называют JWT-claims (заявки). 
```json
{
  "payload": { "userId": "b08f86af-35da-48f2-8fab-cef3904660bd" }
}
````
В данном примере, сервер создает JWT с информацией о userId. Существует также список стандартных заявок, в частности:
* iss (issuer) — определяет приложение, из которого отправляется токен;
* sub (subject) — определяет тему токена (например, email пользователя);
* exp (expiration time) — время жизни токена.

Эти поля могут быть полезными, но они не являются обязательными.

## Signature и создание токена
Подпись вычисляется следующим образом:
```js
const SECRET_KEY = 'cAtwa1kkEy';
const unsignedToken = base64urlEncode(header) + '.' + base64urlEncode(payload);
const signature = HMAC-SHA256(unsignedToken, SECRET_KEY);
```
Затем на основе header, payload и signature создается сам токен:
```js
const token = encodeBase64Url(header) + '.' + encodeBase64Url(payload) + '.' + encodeBase64Url(signature);
```

## Access и refresh token
Мы, конечно, можем использовать только один токен, но в случае его перехвата злоумышленник получит неограниченный доступ к системе (единственный вариант отзыва токена, при этом, смена секретного ключа, но тогда пострадают все остальные пользователи). Для решения этой проблемы используются access и refresh токены.

Одно из главных свойств токена - время жизни, причем оно небольшое (10-30 минут). Это нужно для защиты от перехвата токена. Для получения нового access token нужен refresh token. По истечении жизни access token мы отсылаем на сервер refresh token, а в ответ получаем два токена:
1. access token - многоразовый, но ограниченный по времени;
2. refresh token - одноразовый, но долгоживущий.

Если refresh token перестает быть валидным, пользователю нужно авторизоваться по логину/паролю заново.

## Некоторые аспекты безопасности
Что если refresh token был украден и злоумышленник запросил access token, и в то же время это сделал сам пользователь? Auth0 решает эту проблему - если refresh token используется повторно, то нужно немедленно сделать недействительным все семейство токенов.
Еще одна проблема - доступ с нескольких устройств, для этого в `payload` можно передавать `deviceId`.

## Stateful vs Stateless авторизация
**Stateful (session-based):** пользователь логинится, сервер создаёт сессию в памяти (или Redis), отдаёт клиенту `JSESSIONID` в cookie. При каждом запросе сервер ищет сессию по ID и достаёт из неё данные о пользователе. Сервер **помнит** состояние.

**Stateless (JWT-based):** пользователь логинится, сервер выдаёт подписанный JWT. При каждом запросе клиент отправляет JWT в заголовке. Сервер **ничего не хранит**: проверяет подпись токена и читает claims (роли, userId) прямо из него. Всё состояние внутри самого токена.

Для микросервисов обычно выбирают stateless: при наличии нескольких инстансов за балансировщиком stateful-подход требует либо sticky sessions, либо общего хранилища сессий (Redis). Stateless решает проблему: любой инстанс может обработать любой запрос, потому что вся информация уже в токене.

### Logout при stateless JWT
JWT нельзя "отозвать" напрямую, так как он самодостаточен. Варианты:
- **Blacklist токенов в Redis** (по `jti` claim): при logout записывается `jti` с TTL равным оставшемуся времени жизни токена
- **Короткий TTL access-токена** (5-15 минут) + refresh-ротация: при logout инвалидируется refresh token в базе

# OAuth2 2.0
Протокол делегированной авторизации (доступ к ресурсам от имени пользователя/приложения) через **IdP (Identity Platform)**. IdP - система, которая хранит учётные записи пользователей, аутентифицирует их, а также выдаёт токены (пример: **Keycloak**).

- **Client (OAuth2 Client / Login)**: серверное приложение (наш микросервис), которое редиректит пользователя к провайдеру и получает токены;
- **Resource Server**: защищённый API, проверяет токены (обычно JWT) и маппит их на Authentication (наш микросервис - методы, которые требуют авторизации).
- **Authorization Server**: сам провайдер (Keycloak/Google) или свой на базе Spring Authorization Server).

## OpenID Connect
Надстройка над OAuth 2.0 для аутентификации (кто пользователь), добавляет ID Token и well-known discovery. 
1. **ID Token**: JWT, который IdP выдает OIDC-флоу. Он не используется для доступа к API, а нужен для идентефикации на стороне фронта. В нем хранится email, photo, ФИО и т.д.
2. **Well-Known Discovery**: механизм автоконфигурации клиента по спецификации OIDC, способ клиенту узнать, куда идти за токенами, ключами и профилем, чтобы работать с IdP.

**Пример:**
```json
{
  "issuer": "https://id.example.com/realms/demo",
  "authorization_endpoint": "https://id.example.com/realms/demo/protocol/openid-connect/auth",
  "token_endpoint": "https://id.example.com/realms/demo/protocol/openid-connect/token",
  "userinfo_endpoint": "https://id.example.com/realms/demo/protocol/openid-connect/userinfo",
  "jwks_uri": "https://id.example.com/realms/demo/protocol/openid-connect/certs"
}
```

## Токены:
- **Access Token (часто JWT)**: несет roles (например, `ROLE_ADMIN`, `ROLE_USER`) и scopes (например, `scope=email`), email не передается так как accessToken создается для API-доступа, email необязателен, так как API часто хранит пользователя по sub (уникальный ID в IdP);
- **ID Token (OIDC)**: JWT с утверждениями о пользователе (`sub`, `email`, и т.п.);
- **Refresh Token**: долгоживущий токен, нужен для обновления accessToken'а без повторной авторизации пользователя.

## Типичный флоу
1. Пользователь нажимает "Войти", происходит редирект на Authorization Server (например keycloak).
2. Authorization Server производит авторизацию (показывает форму с email/password), если все успешно происходит редирект на redirect_uri, добавляется поле `authorization_code`.
3. Client меняет `authorization_code` на токен и возвращает его на фронт.
 
### Resource Owner Password Credentials (ROPC)
В этом сценарии клиентское приложение отправляет логин/пароль пользователя непосредственно в бэкенд, а тот обращается к Authorization Server (например, Keycloak) с grant_type=password для получения токенов.
Используется, когда нет возможности применить стандартный Authorization Code + PKCE (CLI, внутренние сервисы, миграция со старых схем).

**Минусы:**
- Пароль проходит через ваше приложение -> выше требования к хранению и защите.
- Нет SSO, 2FA, consent-экранов (экран согласия на котором пользователь видит, какие права (scopes) запрашивает наш сервис и может согласиться или отказаться), PKCE (Proof Key for Code Exchange).
- Больше риск утечки и брутфорса.

## Пример конфигурации OAuth2 Client
```yml
spring:
  security:
    oauth2:
      client:
        registration:
          google: # В Spring есть интеграция с Google
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            scope: openid, profile, email
          keycloak: # Через issuer-uri понимает куда идти и автоматически все находит (если в keycloak включен OIDC IdP)
            client-id: demo-client
            client-secret: ${KEYCLOAK_SECRET}
            scope: openid, profile, email, roles
            provider: keycloak
            authorization-grant-type: authorization_code
            redirect-uri: "{baseUrl}/login/oauth2/code/{registrationId}"
        provider:
          keycloak:
            issuer-uri: https://id.example.com/realms/demo

```

```java
@Bean
SecurityFilterChain security(HttpSecurity http) throws Exception {
  http
    .authorizeHttpRequests(auth -> auth
      .requestMatchers("/public/**").permitAll()
      .anyRequest().authenticated()
    )
    .oauth2Login(oauth -> {
       // oauth2UserService - сервис, который обрабатывает данные авторизации, может сохранить 
       // пользователя в локальную базу, если его там еще нет
       return oauth
           .userInfoEndpoint(u -> u.userService(oauth2UserService())) 
    })
    .oauth2Client();
  return http.build();
}
```
```java
public class CustomOAuth2UserService implements OAuth2UserService<OAuth2UserRequest, OAuth2User> {

    private final UserRepository userRepository;

    public CustomOAuth2UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }

    @Override
    public OAuth2User loadUser(OAuth2UserRequest userRequest) throws OAuth2AuthenticationException {
        OAuth2UserService<OAuth2UserRequest, OAuth2User> delegate =
            new DefaultOAuth2UserService();

        OAuth2User oAuth2User = delegate.loadUser(userRequest);

        String registrationId = userRequest.getClientRegistration().getRegistrationId();
        String userNameAttributeName = userRequest
            .getClientRegistration()
            .getProviderDetails()
            .getUserInfoEndpoint()
            .getUserNameAttributeName();

        Map<String, Object> attributes = oAuth2User.getAttributes();
        String email = (String) attributes.get("email");
        String name = (String) attributes.get("name");

        User user = userRepository.findByEmail(email)
            .orElseGet(null);

        return new DefaultOAuth2User(
            Collections.singleton(new SimpleGrantedAuthority("ROLE_USER")),
            attributes,
            userNameAttributeName
        );
    }
}

```

## Multi-tenant
Архитектура, в которой одно приложение обслуживает несколько изолированных групп пользователей (тенантов), например разные компании в SaaS-сервисе.
Данные и настройки каждого тенанта отделены друг от друга, но код и инфраструктура — общие.
В авторизации это часто означает отдельные IdP или realm для каждого тенанта и необходимость в коде динамически определять tenant_id и конфигурацию логина

# Spring Security
## Архитектура: цепочка фильтров
Spring Security построен на цепочке сервлет-фильтров. Каждый HTTP-запрос проходит через `FilterChainProxy`: единственный фильтр, который Spring Security регистрирует в Servlet Container. Внутри он держит список `SecurityFilterChain` и для каждого запроса выбирает подходящий по `securityMatcher`. Первый совпавший побеждает, остальные **полностью игнорируются**.

Фильтры внутри цепочки наследуют `OncePerRequestFilter` (гарантирует однократное выполнение на запрос).

### Ключевые фильтры (для JWT-сценария, в порядке выполнения)
1. **SecurityContextHolderFilter** (Spring 6+): создаёт пустой `SecurityContext` в `ThreadLocal`;
2. **CorsFilter**: проверяет CORS-заголовки (если настроен);
3. **CsrfFilter**: проверка CSRF-токена (для stateless JWT обычно отключен);
4. **BearerTokenAuthenticationFilter**: извлекает токен из заголовка `Authorization`, вызывает `JwtDecoder.decode()`, создаёт `JwtAuthenticationToken` и кладёт в `SecurityContext`;
5. **ExceptionTranslationFilter**: ловит `AccessDeniedException` / `AuthenticationException`, преобразует в 401/403;
6. **AuthorizationFilter** (Spring 6+): проверяет правила из `authorizeHttpRequests`.

Только после прохождения всей цепочки запрос попадает в `DispatcherServlet` и далее в контроллер.

### Несколько SecurityFilterChain: порядок критичен

```java
// @Order(1): более специфичный, объявляется первым
@Bean
@Order(1)
SecurityFilterChain publicApi(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/api/public/**")
        .authorizeHttpRequests(a -> a.anyRequest().permitAll())
        .csrf(c -> c.disable());
    return http.build();
}

// @Order(2): более общий, объявляется вторым
@Bean
@Order(2)
SecurityFilterChain securedApi(HttpSecurity http) throws Exception {
    http
        .securityMatcher("/api/**")
        .authorizeHttpRequests(a -> a.anyRequest().authenticated())
        .oauth2ResourceServer(rs -> rs.jwt(Customizer.withDefaults()));
    return http.build();
}
```

Если поменять местами (общий `/api/**` первым), то `/api/public/health` попадёт в secured-цепочку и потребует JWT.

### securityMatcher vs requestMatchers
`securityMatcher` определяет, **какие запросы попадают** в данный `SecurityFilterChain`. Это "входной фильтр" на уровне всей цепочки.
`requestMatchers` внутри `authorizeHttpRequests` определяет правила **внутри** уже выбранной цепочки.

**_Аналогия:_**
`securityMatcher` представляет собой вывеску на двери "вход только для сотрудников admin-API".
А `requestMatchers` представляет собой проверку пропуска внутри здания: на 2-й этаж пускают аналитиков, на остальные этажи только админов.

```java
@Bean
SecurityFilterChain adminApi(HttpSecurity http) throws Exception {
    http
        // securityMatcher: какие запросы ПОПАДАЮТ в эту цепочку
        .securityMatcher("/api/admin/**")
        // requestMatchers: правила ВНУТРИ цепочки
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/admin/reports").hasRole("ANALYST")
            .requestMatchers("/api/admin/**").hasRole("ADMIN")
        )
        .oauth2ResourceServer(rs -> rs.jwt(Customizer.withDefaults()));
    return http.build();
}
```

Если `securityMatcher` не указан, цепочка матчит **все** запросы. Поэтому "общую" цепочку без `securityMatcher` всегда объявляют последней по `@Order`, иначе она перехватит всё.

`securityMatcher` принимает не только пути, но и `RequestMatcher`:
```java
// Только запросы с определённым заголовком
http.securityMatcher(request -> 
    request.getHeader("X-Internal-Service") != null
);

// Комбинация: путь + HTTP-метод
http.securityMatcher(
    new AntPathRequestMatcher("/api/**", "POST")
);
```

**Подводный камень с @Order:** если цепочка с `.securityMatcher("/api/admin/**")` объявлена с `@Order(2)`, а цепочка без `securityMatcher` (матчит всё) с `@Order(1)`, то запрос `GET /api/admin/users` попадёт в общую цепочку, потому что она проверяется первой и матчит любой запрос (специфичная цепочка никогда не сработает).

## CORS (Cross-Origin Resource Sharing)
Механизм браузера, который блокирует запросы к другому origin, если сервер явно не разрешил это через заголовки. CORS представляет собой **контролируемое ослабление** Same-Origin Policy.
```java
@Bean
CorsConfigurationSource corsConfig() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("https://frontend.example.com"));
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type"));
    config.setAllowCredentials(true);

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", config);
    return source;
}
```

Если CORS настроен и в Spring Security, и через `@CrossOrigin` на контроллере, побеждает конфигурация Security (выполняется раньше в цепочке фильтров).

### Same-Origin Policy (SOP)
Правило безопасности браузера: JavaScript на одном origin (`scheme + host + port`) не может читать ответы и отправлять произвольные заголовки к другому origin.

**_Примеры:_**
- `https://evil.com` -> запрос к `https://bank.com/api`: браузер **отправит** простой POST (форма), но **не позволит** JavaScript добавить заголовок `Authorization`;
- `https://app.example.com:3000` и `https://app.example.com:8080` представляют собой **разные** origin (порт отличается).

## CSRF (Cross-Site Request Forgery)
Атака, при которой вредоносный сайт отправляет запрос от имени авторизованного пользователя.

**_Механизм:_**
1. Пользователь авторизован на `bank.com`, браузер хранит session cookie
2. Пользователь заходит на вредоносный сайт, содержащий скрытую форму:
```html
<form action="https://bank.com/api/transfer" method="POST">
    <input name="to" value="hacker"/>
    <input name="amount" value="10000"/>
</form>
<script>document.forms[0].submit();</script>
```
3. Браузер **автоматически** прикладывает cookie к запросу на `bank.com`
4. Сервер видит валидную сессию и выполняет перевод

### Когда CSRF нужен, а когда нет
| Способ авторизации | CSRF нужен? | Почему |
|---|---|---|
| Session cookie | **Да** | Браузер прикладывает cookie автоматически |
| JWT в заголовке `Authorization` | **Нет** | JavaScript на чужом origin не может добавить заголовок (SOP) |
| JWT в httpOnly cookie | **Да** | Cookie прикладывается автоматически, как и session |

```java
// Для stateless JWT API
http.csrf(csrf -> csrf.disable());

// Для SPA с cookies: токен в cookie, фронт читает и отправляет в заголовке
http.csrf(csrf -> csrf
    .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())
    .csrfTokenRequestHandler(new XorCsrfTokenRequestAttributeHandler())
);
```

### Пример уязвимости
Пользователь авторизован на `app.com`, браузер хранит session cookie. CSRF отключен.
Вредоносный сайт делает POST-запрос к `app.com`. Браузер автоматически прикладывает cookie.
Сервер видит валидную сессию, выполняет действие.
Никакой защиты нет, потому что:
- CSRF-токен отключен (некому проверить, что запрос пришёл с легитимного фронтенда);
- Cookie прикладывается автоматически (в отличие от заголовка `Authorization`);
- SOP не спасает: браузер **отправляет** простой POST через форму на другой origin, он лишь запрещает **читать ответ**.

Поэтому комбинация "session cookie + CSRF отключен" представляет собой дыру в безопасности. На code review это повод для reject.

## Кастомный фильтр
```java
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final JwtDecoder jwtDecoder;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        String header = request.getHeader("Authorization");

        if (header != null && header.startsWith("Bearer ")) {
            String token = header.substring(7);
            try {
                Jwt jwt = jwtDecoder.decode(token);
                List<GrantedAuthority> authorities = extractAuthorities(jwt);
                var auth = new JwtAuthenticationToken(jwt, authorities);
                SecurityContextHolder.getContext().setAuthentication(auth);
            } catch (JwtException e) {
                // невалидный токен: контекст остаётся пустым,
                // AuthorizationFilter вернёт 401
            }
        }

        chain.doFilter(request, response);
    }

    private List<GrantedAuthority> extractAuthorities(Jwt jwt) {
        List<String> roles = jwt.getClaimAsStringList("roles");
        if (roles == null) return List.of();
        return roles.stream()
            .map(r -> new SimpleGrantedAuthority("ROLE_" + r))
            .collect(Collectors.toList());
    }
}
```

Регистрация в цепочке:
```java
http.addFilterBefore(
    new JwtAuthenticationFilter(jwtDecoder),
    UsernamePasswordAuthenticationFilter.class
);
```

## Method Security (@PreAuthorize)
Включается через `@EnableMethodSecurity` (Spring Security 6+, Boot 3+), который заменяет deprecated `@EnableGlobalMethodSecurity`.
```java
@EnableMethodSecurity // prePostEnabled = true по умолчанию (в старой версии был false)
@Configuration
public class SecurityConfig { }
```

### Механизм работы
`@PreAuthorize` работает через **Spring AOP прокси**.
При старте контекста Spring находит бины с аннотациями `@PreAuthorize`/`@PostAuthorize` и оборачивает их в прокси (JDK dynamic proxy для интерфейсов, CGLIB для классов).
Прокси перехватывает вызов, извлекает `Authentication` из `SecurityContextHolder`, вычисляет SpEL-выражение, либо пропускает вызов, либо бросает `AccessDeniedException`.

**_Пример:_**
```java
@Service
public class OrderService {

    @PreAuthorize("hasRole('ADMIN')")
    public void deleteOrder(Long id) { ... }

    @PreAuthorize("#order.userId == authentication.principal.claims['sub']")
    public void updateOrder(Order order) { ... }

    @PostAuthorize("returnObject.userId == authentication.principal.claims['sub']")
    public Order getOrder(Long id) { ... }

    @PostFilter("filterObject.department == authentication.principal.claims['dept']")
    public List<Employee> getAllEmployees() { ... }
}
```

### @PreAuthorize vs @Secured
- `@Secured("ROLE_ADMIN")` принимает только роли, без SpEL
- `@PreAuthorize` поддерживает SpEL, что даёт возможность проверять поля аргументов, комбинировать условия, вызывать методы бинов (`@accessService.canDelete(#id)`)
- В Spring 6+ рекомендуется `@PreAuthorize`, так как покрывает все сценарии `@Secured` и значительно больше
- Поддержка `@Secured` в `@EnableMethodSecurity` по умолчанию выключена, для включения: `@EnableMethodSecurity(securedEnabled = true)`

### Когда @PreAuthorize молча не сработает
- **Self-invocation** (вызов внутри того же класса):
```java
@Service
public class UserService {

    public void processUser(Long id) {
        deleteUser(id); // вызов через this, минуя прокси — аннотация игнорируется!
    }

    @PreAuthorize("hasRole('ADMIN')")
    public void deleteUser(Long id) { ... }
}
```
`this` представляет собой оригинальный объект, а не прокси. Та же проблема, что и с `@Transactional`, `@Cacheable` и любым Spring AOP.
- **Отсутствует `@EnableMethodSecurity`:** аннотации на методах есть, но Spring их не обрабатывает. Никаких ошибок, просто нет защиты.
- **Метод `private`:** CGLIB-прокси не может переопределить private-метод, аннотация игнорируется.

## SecurityContext и многопоточность
`SecurityContextHolder` по умолчанию использует `ThreadLocal`. При переходе в другой поток (`@Async`, `CompletableFuture`) контекст теряется, `getAuthentication()` возвращает `null`.

### Решение 1: DelegatingSecurityContextAsyncTaskExecutor (рекомендуемый)
```java
@Bean
public Executor taskExecutor() {
    ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
    executor.setCorePoolSize(5);
    executor.initialize();
    // обёртка копирует SecurityContext в дочерний поток перед каждым выполнением
    return new DelegatingSecurityContextAsyncTaskExecutor(executor);
}
```

### Решение 2: MODE_INHERITABLETHREADLOCAL (глобально)
```java
SecurityContextHolder.setStrategyName(
    SecurityContextHolder.MODE_INHERITABLETHREADLOCAL
);
```

Работает через `InheritableThreadLocal`: дочерний поток наследует контекст родительского.

**Подводный камень:** в пуле потоков поток создаётся один раз и переиспользуется, а `InheritableThreadLocal` копируется только при **создании** потока.
Если пул уже прогрет, новые запросы могут получить контекст другого пользователя. Первый вариант надёжнее.

### Решение 3: передать явно параметром
Получить `Authentication` до вызова `@Async`-метода и передать как аргумент. Самый простой и прозрачный вариант.

## `@AuthenticationPrincipal`
Аннотация из Spring Security, которая позволяет прямо в аргументе метода контроллера получить текущего аутентифицированного пользователя (`Principal`), минуя ручную работу с `SecurityContextHolder`.

### Откуда берётся объект
1. Клиент отправляет запрос с токеном (например, `Authorization: Bearer <access_token>`).
2. Spring Security фильтры (в случае OAuth2 Resource Server — `BearerTokenAuthenticationFilter` + `JwtAuthenticationProvider` или `OidcAuthenticationProvider`):
3. Извлекают токен, валидируют подпись и срок жизни.
4. Преобразуют клеймы токена в объект аутентификации (Authentication), внутри которого есть principal.
5. `AuthenticationPrincipal` берёт именно этот principal из текущего `SecurityContext`. Важно: это работает, как для OAuth2, так и Jwt (в этом случае передается не User, а Jwt), кроме того можно сделать конвертер, который будет возвращать кастомного юзера.

### Примеры
```java
@GetMapping("/me")
public Map<String, Object> me(@AuthenticationPrincipal OidcUser user) {
    return Map.of(
        "sub", user.getSubject(),
        "email", user.getEmail(),
        "name", user.getFullName(),
        "roles", user.getAuthorities()
                       .stream()
                       .map(GrantedAuthority::getAuthority)
                       .toList()
    );
}

@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
  http
    .authorizeHttpRequests(a -> a.anyRequest().authenticated())
    .oauth2ResourceServer(rs -> rs
      .jwt(j -> j.jwtAuthenticationConverter(customAuthConverter()))
    );
  return http.build();
}

@Bean
Converter<Jwt, ? extends AbstractAuthenticationToken> customAuthConverter() {
  return jwt -> {
    String email = jwt.getClaimAsString("email");
    String group = jwt.getClaimAsString("group");
    if (group == null) group = "USER";

    var scopes = new JwtGrantedAuthoritiesConverter();
    scopes.setAuthorityPrefix("SCOPE_");
    scopes.setAuthoritiesClaimName("scope");

    CustomUser principal = new CustomUser(email, scopes);
    var auth = new UsernamePasswordAuthenticationToken(principal, "N/A", authorities);
    auth.setDetails(jwt);
    return auth;
  };
}

```

## OAuth2 Resource Server (JWT)
Минимальная конфигурация для микросервиса, который **только проверяет** JWT (не выдаёт):

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://keycloak.example.com/realms/demo
          # или jwk-set-uri: https://keycloak.example.com/.../certs
```

```java
@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(a -> a
            .requestMatchers("/actuator/health").permitAll()
            .anyRequest().authenticated()
        )
        .oauth2ResourceServer(rs -> rs
            .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtConverter()))
        );
    return http.build();
}

// Маппинг realm_access.roles из Keycloak в GrantedAuthority
@Bean
JwtAuthenticationConverter jwtConverter() {
    JwtGrantedAuthoritiesConverter grantedAuthorities = new JwtGrantedAuthoritiesConverter();
    grantedAuthorities.setAuthorityPrefix("ROLE_");
    grantedAuthorities.setAuthoritiesClaimName("realm_access.roles");

    JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
    converter.setJwtGrantedAuthoritiesConverter(grantedAuthorities);
    return converter;
}
```

## Типичная конфигурация (stateless JWT API)
```java
@Configuration
@EnableMethodSecurity
public class SecurityConfig {

    @Bean
    SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
            .csrf(csrf -> csrf.disable())
            .cors(cors -> cors.configurationSource(corsConfig()))
            .sessionManagement(sm -> sm
                .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**", "/actuator/health").permitAll()
                .requestMatchers("/api/admin/**").hasRole("ADMIN")
                .requestMatchers("/api/**").authenticated()
            )
            .oauth2ResourceServer(rs -> rs
                .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtConverter()))
            );

        return http.build();
    }

    // Маппинг realm_access.roles из Keycloak в GrantedAuthority
    @Bean
    JwtAuthenticationConverter jwtConverter() {
        JwtGrantedAuthoritiesConverter authorities = new JwtGrantedAuthoritiesConverter();
        authorities.setAuthorityPrefix("ROLE_");
        authorities.setAuthoritiesClaimName("realm_access.roles");

        JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(authorities);
        return converter;
    }
}
```

## Частые вопросы на собеседованиях
- **Аутентификация vs авторизация:** аутентификация подтверждает личность (кто), авторизация проверяет права (что можно делать)
- **Почему CSRF отключен при JWT:** JWT передаётся в заголовке, браузер не прикладывает заголовки автоматически (SOP), в связи с чем CSRF-атака невозможна
- **Порядок SecurityFilterChain:** первый совпавший по `securityMatcher` побеждает, поэтому специфичные цепочки объявляются первыми
- **@PreAuthorize не работает:** self-invocation (вызов через `this`), отсутствие `@EnableMethodSecurity`, private-метод
- **SecurityContext в другом потоке:** `DelegatingSecurityContextAsyncTaskExecutor` или явная передача параметром

# TLS и mTLS в сервисах
## TLS и mTLS: в чём разница
`TLS` (протокол защиты канала) обеспечивает шифрование трафика и подлинность сервера: клиент проверяет сертификат сервера. `mTLS` (взаимный TLS) добавляет проверку клиента: сервер запрашивает сертификат клиента и проверяет его по своему списку доверенных центров сертификации. Практический смысл состоит в том, что клиентом признаётся не тот, кто знает пароль или токен, а тот, у кого есть закрытый ключ с сертификатом, выпущенным доверенным центром.

Где встречается: взаимодействие сервисов внутри периметра (service mesh, Istio и аналоги выполняют mTLS автоматически), интеграции банка с партнёрами и платёжными системами, доступ к Kafka и PostgreSQL по защищённому каналу. В финтехе mTLS часто требуется регламентом для межсистемных вызовов. mTLS отвечает на вопрос «какая система вызывает», а авторизация конкретного действия по-прежнему решается ролями, scope или токеном.

## Handshake и цепочка доверия
Порядок рукопожатия в общих чертах (для TLS 1.2 и 1.3 детали отличаются, сверить с документацией):
1. `ClientHello`: клиент сообщает версию, наборы шифров, расширения (включая `SNI`, имя запрашиваемого хоста);
2. сервер выбирает параметры и присылает свой сертификат (с промежуточными);
3. клиент проверяет цепочку: подпись каждого звена, срок действия, соответствие имени хоста, назначение ключа, статус отзыва (если включено);
4. при mTLS сервер отправляет `CertificateRequest`, клиент присылает свой сертификат и подтверждает владение ключом подписью;
5. стороны согласуют сеансовые ключи и переходят к шифрованному обмену.

Цепочка доверия состоит из конечного сертификата (leaf), промежуточных центров (intermediate) и корневого центра (root CA). Корневой сертификат лежит в хранилище доверия клиента. Типовая ошибка: сервер отдаёт только конечный сертификат без промежуточных, часть клиентов не может достроить цепочку и падает с `unable to find valid certification path`. Сервер должен отдавать leaf и все промежуточные, но не корневой.

## SAN и проверка имени
Имя хоста проверяется по полю `SAN` (Subject Alternative Name, список допустимых DNS и IP). Поле `CN` современными клиентами для проверки имени не используется. Если сервис вызывают по `payments.internal`, а в SAN только `payments.svc.cluster.local`, соединение отклоняется с ошибкой проверки имени (в Java для DNS-имени `No subject alternative DNS name matching <host> found`, для IP-адреса `No subject alternative names matching IP address ...`). Отключение проверки имени (`HostnameVerifier` всегда `true`) в проде недопустимо, это молчаливая дыра в безопасности. Для внутренних сервисов в SAN включают все реальные имена обращения, включая короткие имена Kubernetes и wildcard там, где это разрешено политикой.

## Keystore и truststore
Различие состоит в назначении:
1. `keystore` хранит собственную идентичность: закрытый ключ и сертификат с цепочкой; предъявляется собеседнику;
2. `truststore` хранит чужие доверенные сертификаты (корневые и промежуточные центры); по нему проверяется собеседник.

Форматы:
1. `PKCS12` (`.p12`, `.pfx`) является стандартом и значением по умолчанию начиная с Java 9;
2. `JKS` является устаревшим форматом, специфичным для Java;
3. `PEM` (текст с `-----BEGIN CERTIFICATE-----`) широко используется вне Java: nginx, Go, curl, Kubernetes secrets.

Для Go (`crypto/tls`) хранилищ нет: сертификат и ключ загружаются из PEM, пул доверенных центров собирается в `x509.CertPool`, а mTLS включается через `tls.Config{Certificates, RootCAs, ClientCAs, ClientAuth: tls.RequireAndVerifyClientCert}`.

## Spring Boot SSL bundles
Начиная со Spring Boot 3.1 доступны `SSL bundles` (именованные наборы настроек keystore и truststore, которые используются клиентами и серверами; точные свойства сверить с документацией используемой версии):

```yaml
spring:
  ssl:
    bundle:
      jks:
        payments-server:
          keystore:
            location: file:/etc/tls/server.p12
            password: ${TLS_SERVER_KEYSTORE_PASSWORD}
            type: PKCS12
          truststore:
            location: file:/etc/tls/clients-ca.p12
            password: ${TLS_TRUSTSTORE_PASSWORD}
            type: PKCS12
        payments-client:
          keystore:
            location: file:/etc/tls/client.p12
            password: ${TLS_KEYSTORE_PASSWORD}
            type: PKCS12
          truststore:
            location: file:/etc/tls/ca.p12
            password: ${TLS_TRUSTSTORE_PASSWORD}
            type: PKCS12
      pem:
        partner-client:
          keystore:
            certificate: file:/etc/tls/tls.crt
            private-key: file:/etc/tls/tls.key
          truststore:
            certificate: file:/etc/tls/ca.crt
server:
  ssl:
    bundle: payments-server
    client-auth: need   # требовать клиентский сертификат (mTLS)
```

Пароли берутся из переменных окружения или секретного хранилища, а не из репозитория. Перечитывание файлов при изменении (`reload-on-update`) поддерживается и для JKS-, и для PEM-бандлов; для встроенного веб-сервера (Tomcat, Netty) оно доступно начиная со Spring Boot 3.2 (сверить с документацией). Клиентские `SSLContext`, созданные заранее, сами не перечитываются: клиенту нужно получать контекст из бандла заново или пересоздавать клиент по событию обновления.

## Клиенты: RestClient, Feign, Kafka
Исходящие вызовы используют тот же бандл:
1. `RestClient` и `RestTemplate` получают настройки через `RestClientSsl` и `RestTemplateBuilder` (метод `.sslBundle(...)`, сверить с документацией версии);
2. `Feign` использует HTTP-клиент, поэтому SSL настраивается у него: для `Apache HttpClient 5` в `SSLContext` из бандла (`sslBundles.getBundle("payments-client").createSslContext()`), для `OkHttp` через `sslSocketFactory`; в `spring-cloud-openfeign` есть собственные свойства, детали зависят от версии (сверить);
3. `Kafka` в Spring Kafka и в клиенте Apache Kafka настраивается свойствами `security.protocol=SSL`, `ssl.keystore.location`, `ssl.keystore.password`, `ssl.key.password`, `ssl.truststore.location`, `ssl.truststore.password`; при `SASL_SSL` добавляется аутентификация по SASL; в более новых Spring Boot (вероятно, с 3.2, сверить с документацией) можно указать `spring.kafka.ssl.bundle`;
4. `PostgreSQL JDBC` использует параметры `sslmode=verify-full`, `sslrootcert`, `sslcert`, `sslkey` (ключ в формате PKCS8 DER или через настройки драйвера, сверить с документацией драйвера).

```java
@Bean
RestClient partnerClient(RestClient.Builder builder, RestClientSsl ssl) {
    return builder
            .baseUrl("https://partner.example.org")
            .apply(ssl.fromBundle("partner-client"))
            .build();
}
```

## Ротация сертификатов без простоя
Сертификаты имеют срок жизни (у публичных центров максимальный срок сокращается по решению CA/B Forum: 200 дней с марта 2026, затем 100 и 47 дней, сверить с актуальным графиком; у внутреннего PKI срок задаётся политикой и может быть иным, в том числе короче). Ротацию надо автоматизировать, а не делать вручную раз в год.

Приёмы:
1. выпускать новый сертификат заранее, до истечения старого (с запасом в недели);
2. на время перехода добавлять в truststore оба центра сертификации или оба сертификата (старый и новый), чтобы обе стороны принимали обе версии;
3. перечитывать сертификаты без перезапуска: SSL bundles с перезагрузкой, `cert-manager` в Kubernetes с обновлением секрета, sidecar или service mesh, берущие ротацию на себя;
4. иначе выполнять rolling restart, где при перезапуске сервис подхватывает новые файлы, а балансировщик выводит инстанс из ротации корректно (graceful shutdown);
5. после перехода убирать старый сертификат из доверия.

Закрытый ключ при ротации желательно менять вместе с сертификатом, а не продлевать на старом ключе.

## Истечение сертификата как причина инцидента
Истёкший сертификат является классической причиной внезапных массовых отказов: всё работало, код не менялся, и в одну секунду все вызовы падают с `CertificateExpiredException` или `certificate has expired`. Профилактика:
1. метрика и алерт на срок до истечения всех сертификатов (экспортёр `x509-certificate-exporter`, `blackbox_exporter`, проверка на стороне платформы), порог предупреждения за 30, 14 и 7 дней;
2. календарь и владелец у каждого сертификата, включая сертификаты партнёров и корневые центры;
3. автоматическое продление (ACME, cert-manager, внутренний PKI);
4. проверка не только leaf, но и промежуточных и корневых сертификатов;
5. runbook: как быстро выпустить и выкатить новый сертификат.

Симптомы при разборе: ошибки handshake в логах клиента и сервера, рост 5xx на границе, резкий обрыв входящего трафика от конкретного партнёра. Часы на хостах влияют на проверку срока, рассинхронизация времени (NTP) тоже даёт `certificate not yet valid`.

## Диагностика: openssl и keytool
Типовые команды:

```bash
# Что отдаёт сервер: цепочка, срок, SAN, версия протокола
openssl s_client -connect host:443 -servername host -showcerts

# Проверка mTLS: клиент с сертификатом
openssl s_client -connect host:443 -cert client.crt -key client.key -CAfile ca.crt

# Срок и SAN сертификата из файла
openssl x509 -in cert.pem -noout -subject -issuer -dates -ext subjectAltName

# Проверка цепочки
openssl verify -CAfile ca.crt -untrusted intermediate.crt leaf.pem

# Содержимое хранилищ Java
keytool -list -v -keystore client.p12 -storetype PKCS12
keytool -importcert -alias partner-ca -file ca.crt -keystore truststore.p12

# Запрос через curl с клиентским сертификатом
curl -v --cert client.crt --key client.key --cacert ca.crt https://host/health
```

Для Java полезен флаг отладки `-Djavax.net.debug=ssl:handshake` (очень многословный, включать временно).

## Типичные ошибки handshake
1. `PKIX path building failed` / `unable to find valid certification path`: клиент не доверяет цепочке; нужного центра нет в truststore либо сервер не прислал промежуточный сертификат;
2. `No subject alternative DNS name matching <host> found` (для IP: `No subject alternative names matching IP address`): имя хоста отсутствует в SAN;
3. `certificate expired` или `not yet valid`: срок или рассинхронизация часов;
4. `certificate_required` (TLS 1.3) или `bad_certificate` при mTLS: клиент не прислал сертификат; `unknown_ca` или `certificate_unknown` (Java часто шлёт его): сервер не доверяет издателю клиентского сертификата;
5. `handshake_failure`: не нашлось общих версий протокола или наборов шифров (например, сервер требует TLS 1.2 и выше, а клиент старый);
6. `unrecognized_name`: проблемы с SNI при нескольких виртуальных хостах;
7. `keystore was tampered with, or password was incorrect`: неверный пароль или формат хранилища;
8. путаница keystore и truststore: ключ положен в truststore, а доверенный центр в keystore.

Порядок разбора: проверить сеть и порт, затем `openssl s_client` с обеих сторон (что реально отдаётся), срок и SAN, цепочку, затем доверие (truststore), затем версии протокола. Сверять надо то, что действительно используется процессом: путь к хранилищу и права доступа к файлам внутри контейнера.

# Источники
1. https://gist.github.com/zmts/802dc9c3510d79fd40f9dc38a12bccfc
2. https://habr.com/ru/companies/doubletapp/articles/764424/
3. https://habr.com/ru/articles/533868/
4. https://habr.com/ru/articles/340146/
