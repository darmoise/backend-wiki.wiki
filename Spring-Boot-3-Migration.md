# Миграция с Spring Boot 2 на Spring Boot 3
В ноябре 2022 вышла мажорная версия Spring Boot 3, которая требует Java 17+ и переходит на Jakarta EE 10.

**_Порядок миграции:_**
1. Обновить Java до 17 или выше;
2. Обновить Spring Boot до последней версии 2.x (она подскажет deprecations);
3. Исправить все deprecation warnings;
4. Обновить до Spring Boot 3.x;
5. Произвести автозамену `javax` на `jakarta` через IDE;
6. Исправить код, который не совместим с Hibernate 6;
7. Переписать конфигурацию Spring Security;
8. Прогнать все тесты, проверить схему БД.

## 1. Java 17+
Spring Boot 3 не запустится на Java 11 или ниже, также следует проверить, что все зависимости совместимы с Java 17.

## 2. javax -> jakarta
Самое массовое изменение. Oracle не отдала торговую марку `javax` при передаче Java EE в Eclipse Foundation, поэтому все пакеты переименованы. Это затрагивает весь код, где есть JPA-сущности, валидация, сервлеты, фильтры. 

## 3. Hibernate 6
Spring Boot 3 переходит на Hibernate 6. 

**_Ключевые изменения:_**
- У аннотации `@Type` изменился пакет и API:
```java
// Spring Boot 2
@Type(type = "json")
private Map<String, Object> metadata;

// Spring Boot 3
@JdbcTypeCode(SqlTypes.JSON)
private Map<String, Object> metadata;
```
- У аннотации `@Cascade`** изменился пакет:
```java
// Spring Boot 2
import org.hibernate.annotations.Cascade;

// Spring Boot 3 — используй стандартный JPA
import jakarta.persistence.CascadeType;
```

### Implicit Naming Strategy
Hibernate использует naming strategy чтобы преобразовывать имена Java-классов и полей в имена таблиц и колонок в БД.

Существуют два типа стратегий:
- **Physical naming strategy** — финальное преобразование имени перед отправкой в БД (например, добавить префикс ко всем таблицам)
- **Implicit naming strategy** — что делать когда имя **не указано явно** через `@Table` или `@Column`

#### Пример:
```java
@Entity
// нет @Table — Hibernate сам придумывает имя таблицы
public class UserAccount {

    @Column
    // нет name — Hibernate сам придумывает имя колонки
    private String firstName;
}
```

В Hibernate 5 (Spring Boot 2) дефолтная стратегия была от Spring (`SpringImplicitNamingStrategy`), которая преобразовывала `camelCase` в `snake_case`. В Hibernate 6 (Spring Boot 3) стратегия изменилась и в некоторых случаях **имена генерируются иначе**, особенно это затрагивает join-таблицы у `@ManyToMany`:
1. В Hibernate 5: `user_roles` (snake_case от имени поля)
2. В Hibernate 6: `user_role` (другое правило формирования имени)

Таким образом, если таблица в БД называется `user_roles`, а Hibernate 6 ищет `user_role`, то при старте приложения будет ошибка. Аналогично могут поехать имена внешних ключей и индексов без явного имени.

**Самый надёжный способ защититься** — указывать имена явно везде, в таком случае naming strategy вообще не будет влияет на код. Если явных имён нет нигде, то после миграции можно запустить с `ddl-auto: validate`, Hibernate сам скажет где имена не совпадают.

## 4. Spring Security 6
Самое болезненное изменение, конфигурацию Security пришлось переписывать.

Убрали `WebSecurityConfigurerAdapter`, в Spring Boot 2 конфигурация наследовалась от него:
```java
// Spring Boot 2 (больше не работает)
@Configuration
public class SecurityConfig extends WebSecurityConfigurerAdapter {
    @Override
    protected void configure(HttpSecurity http) throws Exception {
        http.authorizeRequests()
            .antMatchers("/api/public/**").permitAll()
            .anyRequest().authenticated();
    }
}

// Spring Boot 3 (компонентный подход через бин)
@Configuration
public class SecurityConfig {

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http.authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/public/**").permitAll()
                .anyRequest().authenticated()
            );
        return http.build();
    }
}
```

Также `authorizeRequests()` был переименован в `authorizeHttpRequests()`, `antMatchers()` в `requestMatchers()`, а цепочки теперь `.and()` в лямбда-стиль.

**_Пример:_**
```java
// Spring Boot 2
http.cors().and().csrf().disable();

// Spring Boot 3
http.cors(cors -> cors.disable())
    .csrf(csrf -> csrf.disable());
```

## 5. Actuator (изменения эндпоинтов)
Некоторые эндпоинты переименованы или изменили структуру ответа. Дефолт стал строже, теперь нужно явно открывать нужные эндпоинты:
```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
```

## 6. Properties и константы
| Spring Boot 2 | Spring Boot 3 |
|---|---|
| `spring.datasource.initialization-mode` | `spring.sql.init.mode` |
| `spring.redis.*` | `spring.data.redis.*` |

`HttpMethod` константы стали нестатическими — `HttpMethod.GET` теперь не строка, нужно использовать `.name()` при сравнении.
