# Interview-QA-TBank

## Java

### Какие преимущества есть в Java по сравнению с другими языками?

Java хорошо подходит для enterprise backend разработки по нескольким причинам.

1. Платформенная независимость: код компилируется в байткод и выполняется на JVM.
2. Зрелая экосистема: Spring, Hibernate, Kafka clients, observability stack, тестовые библиотеки, профилировщики.
3. Хорошая обратная совместимость.
4. Сильная типизация и развитые инструменты статического анализа.
5. Автоматическое управление памятью.
6. Хорошая поддержка многопоточности и конкурентных примитивов.
7. Удобная эксплуатация в production: heap dump, thread dump, JFR, метрики, профилирование.
8. Большой рынок, большое комьюнити и много готовых решений.

Минусы тоже есть: язык многословный, старт приложения тяжелее, чем у части нативных решений, GC требует понимания при высокой нагрузке.

### Что такое ООП. Как понимаешь главные принципы ООП?

ООП представляет собой подход, в котором программа моделируется через объекты с состоянием и поведением.

Основные принципы:

1. Инкапсуляция: объект скрывает внутреннее состояние и дает доступ через методы.
2. Наследование: можно переиспользовать поведение базового класса в наследнике.
3. Полиморфизм: с объектами разных реализаций можно работать через общий контракт.
4. Абстракция: наружу выносится важное поведение, детали скрываются.

На практике важнее не само наследование, а грамотное моделирование ответственности. Часто композиция полезнее наследования, так как дает меньше связности.

### Параметры передаются по ссылке или по значению? Что выведет этот код?

В Java параметры всегда передаются по значению.

Для примитивов копируется само значение. Для объектов копируется значение ссылки.

Это означает:

1. Метод может изменить состояние объекта, если у него есть ссылка на тот же объект.
2. Метод не может заменить объект у вызывающей стороны, если он просто переназначает свой локальный параметр.

В приведенном коде будет выведено:

```java
First
```

Причина состоит в том, что внутри `changeName(dog)` параметр `dog` начинает ссылаться на новый объект, но переменная `dog1` в `main` продолжает ссылаться на исходный объект.

### Что такое Exception? В чем отличие Error от Exception? Checked и Unchecked Exception?

Все ошибки выполнения в Java наследуются от `Throwable`.

Иерархия:

```text
Throwable
├── Error
└── Exception
    └── RuntimeException
```

Разделение по смыслу:

1. `Error`: тяжелые проблемы уровня JVM или окружения. Обычно не обрабатываются в бизнес логике.
2. `Exception`: проблемы, которые приложение теоретически может обработать.

Checked exceptions:
1. должны быть либо обработаны через `try catch`
2. либо объявлены в `throws`

Примеры: `IOException`, `SQLException`, `ClassNotFoundException`.

Unchecked exceptions:
1. не требуют обязательной обработки
2. не требуют обязательного `throws`

Сюда относятся:
1. `RuntimeException` и его наследники
2. `Error`

Примеры `RuntimeException`: `NullPointerException`, `IllegalArgumentException`, `IllegalStateException`, `IndexOutOfBoundsException`.

### Как устроена память в Java? В чем отличие Heap от Stack? Metaspace? Xms -Xmx -Xss?

Основные области памяти JVM:

1. Heap: хранит объекты и массивы. Это общая память для потоков.
2. Stack: у каждого потока свой стек. Там лежат stack frame, локальные переменные, ссылки на объекты, адрес возврата.
3. Metaspace: хранит metadata классов. В современных JVM находится в native memory, а не в heap.
4. Program Counter Register: текущая позиция выполнения потока.
5. Native memory: direct buffers, JVM internals, Metaspace, thread stacks.

Разница между heap и stack:

1. Heap общий для потоков и чаще участвует в работе GC.
2. Stack принадлежит конкретному потоку и освобождается при завершении frame или потока.

Параметры:
1. `-Xms`: начальный размер heap.
2. `-Xmx`: максимальный размер heap.
3. `-Xss`: размер стека на поток.

### Сколько памяти выделяется при new Integer()? new Long()? Почему в Java память выравнивается?

При `new Integer()` или `new Long()` создается полноценный объект в heap, а не только число. Память уходит не только на поле значения, но и на object header, ссылку на класс и alignment padding.

Из за этого реальный размер объекта больше, чем размер примитива.

Почему есть выравнивание памяти:
1. CPU и JVM эффективнее работать с выровненными адресами.
2. Object layout в памяти требует alignment.
3. JVM может добавлять padding, в связи с чем размер объекта становится больше простой суммы его полей.

Нужно также помнить, что при autoboxing не всегда создается новый объект, так как часть wrapper значений берется из кэша.

### Почему String immutable? Что такое String pool? Integer pool?

`String` immutable, то есть после создания строку нельзя изменить.

Это полезно по нескольким причинам:

1. Безопасность: строка часто используется в SQL, URL, токенах, путях.
2. Переиспользование: строковые литералы можно хранить в пуле.
3. Стабильный `hashCode()`: важно для `HashMap`.
4. Упрощение многопоточного использования.

`String pool` представляет собой пул строковых литералов и интернированных строк. Если два литерала одинаковые, они могут ссылаться на один объект.

Пример:

```java
String a = "abc";
String b = "abc";
System.out.println(a == b); // true
```

`Integer pool` представляет собой кэш wrapper объектов `Integer` в диапазоне обычно от `-128` до `127`.

Пример:

```java
Integer a = 100;
Integer b = 100;
System.out.println(a == b); // true

Integer x = 200;
Integer y = 200;
System.out.println(x == y); // false
```

Для wrapper типов в прикладном коде следует использовать `equals()`, а не `==`.

### Как работает garbage collector? Какие типы ссылок вы знаете?

GC освобождает память объектов, которые больше не достижимы из GC Roots.

GC Roots обычно включают:
1. локальные переменные активных stack frame
2. статические поля
3. JNI references
4. системные объекты JVM

Общий принцип:
1. определяется множество достижимых объектов
2. недостижимые объекты могут быть собраны
3. для разных поколений heap используются разные стратегии

Типы ссылок:

1. Strong reference: обычная ссылка. Пока она достижима, объект не будет удален.
2. Soft reference: объект можно удалить при нехватке памяти.
3. Weak reference: объект можно удалить уже на ближайшем цикле GC.
4. Phantom reference: используется вместе с `ReferenceQueue` для отслеживания окончательного ухода объекта.

---

## Collection API

### Можете назвать иерархию Collection API?

Упрощенно иерархия выглядит так:

```text
Iterable
└── Collection
    ├── List
    │   ├── ArrayList
    │   ├── LinkedList
    │   └── Vector
    ├── Set
    │   ├── HashSet
    │   ├── LinkedHashSet
    │   └── TreeSet
    └── Queue
        ├── Deque
        │   ├── ArrayDeque
        │   └── LinkedList
        └── PriorityQueue

Map
├── HashMap
├── LinkedHashMap
├── TreeMap
├── Hashtable
└── ConcurrentHashMap
```

Важно понимать, что `Map` не наследуется от `Collection`.

### Как реализован внутри LinkedList?

`LinkedList` в Java представляет собой двусвязный список.

Каждый узел обычно хранит:
1. значение
2. ссылку на предыдущий узел
3. ссылку на следующий узел

Плюсы:
1. быстрое добавление и удаление по известному узлу
2. удобно использовать как deque

Минусы:
1. плохая локальность данных в памяти
2. доступ по индексу `O(n)`
3. выше overhead по памяти на ссылки

На практике `ArrayList` обычно полезнее для большинства задач.

### Какие реализации интерфейса Map вы знаете?

Основные реализации:

1. `HashMap`: неупорядоченная map, средняя сложность основных операций близка к `O(1)`.
2. `LinkedHashMap`: сохраняет порядок вставки или порядок доступа.
3. `TreeMap`: хранит данные в отсортированном виде, операции обычно `O(log n)`.
4. `Hashtable`: устаревшая synchronized реализация.
5. `ConcurrentHashMap`: concurrent map для многопоточной работы.
6. `WeakHashMap`: ключи хранятся через weak references.
7. `IdentityHashMap`: сравнение ключей по `==`, а не по `equals()`.

### Как внутри устроен HashMap?

`HashMap` хранит массив бакетов.

Алгоритм общий такой:

1. По ключу вычисляется `hashCode()`.
2. Хэш дополнительно перемешивается.
3. По индексу выбирается бакет.
4. Внутри бакета лежит либо список узлов, либо red black tree при большой коллизии.
5. Если ключ уже найден по `equals()`, значение обновляется.
6. Иначе добавляется новая entry.

Важные детали:
1. размер массива обычно степень двойки
2. индекс бакета вычисляется через побитовую операцию
3. при превышении `load factor` происходит resize
4. начиная с Java 8 длинные цепочки могут превращаться в дерево

### Какого типа данных hash? Что будет если добавить в hashmap элементов больше, чем размерность типа данных у hash? (коллизия)

В Java `hashCode()` возвращает `int`, то есть 32 бит.

Это не означает, что `HashMap` ограничен количеством элементов размером `int` хэша. Это означает только то, что пространство хэш значений конечно, в связи с чем коллизии неизбежны.

Если разные ключи дают один и тот же хэш:
1. они попадают в один бакет
2. дальше `HashMap` различает их через `equals()`

Коллизия представляет собой нормальную часть работы `HashMap`, а не ошибку. При большом числе коллизий производительность падает.

### Работали с concurrent вариантами коллекции?

Да, типичные concurrent коллекции в Java такие:

1. `ConcurrentHashMap`
2. `CopyOnWriteArrayList`
3. `ConcurrentLinkedQueue`
4. `BlockingQueue`
5. `ConcurrentSkipListMap`
6. `ConcurrentSkipListSet`

Когда что использовать:
1. `ConcurrentHashMap`: конкурентный доступ по ключу
2. `CopyOnWriteArrayList`: много чтений и мало изменений
3. `BlockingQueue`: producer consumer сценарии
4. skip list структуры: когда нужна concurrent сортировка

---

## Многопоточность

### В чем отличие процесса и потока?

Процесс представляет собой независимую единицу выполнения со своим адресным пространством.

Поток представляет собой единицу выполнения внутри процесса.

В Java обычно есть один процесс JVM и несколько потоков внутри него.

Что разделяют потоки:
1. heap
2. metaspace
3. ресурсы процесса

Что у каждого потока свое:
1. stack
2. program counter
3. состояние выполнения

Создание и переключение потока обычно дешевле, чем процесса.

### В чем отличие пользовательского потока и потока демона?

`User thread` удерживает JVM от завершения.

`Daemon thread` не удерживает JVM от завершения. Если все пользовательские потоки завершились, JVM может завершить процесс, даже если daemon thread еще работает.

Daemon thread обычно используют для служебных фоновых задач.

### Как создаются потоки в Java?

Базовые способы:

1. Наследование от `Thread`
2. Реализация `Runnable`
3. Реализация `Callable`
4. Использование `ExecutorService`
5. Использование `CompletableFuture`
6. Использование virtual threads в современных версиях Java

На практике чаще используют не ручное создание `Thread`, а executors или virtual threads, так как это лучше управляется и проще масштабируется.

### Что такое valotile?

Правильное имя: `volatile`.

`volatile` гарантирует две вещи:

1. visibility: запись в переменную одним потоком становится видна другим потокам
2. ordering: вокруг volatile операций действуют определенные правила memory barrier

`volatile` не делает сложную операцию атомарной.

Пример:

```java
volatile int counter = 0;
counter++; // не атомарно
```

Здесь есть чтение, вычисление и запись, в связи с чем возможна гонка.

### Может ли valotile int заменить AtomicInteger?

Нет.

`volatile int` дает visibility, но не дает атомарность для операций вида `increment`, `decrement`, `compare and set`.

`AtomicInteger` подходит, когда нужно атомарно менять значение без `synchronized`.

Пример:
1. `volatile int` подходит для флага остановки
2. `AtomicInteger` подходит для счетчика с конкурентным инкрементом

### Как под капотом работает AtomicInteger? (CAS алгоритм)

`AtomicInteger` использует CAS, то есть compare and set.

Идея такая:
1. читается текущее значение
2. вычисляется новое значение
3. выполняется попытка заменить старое значение новым только если старое не изменилось

Если другой поток успел изменить значение раньше, операция не проходит и выполняется повтор.

Плюсы:
1. нет тяжелой блокировки
2. хорошо подходит для легких конкурентных обновлений

Минусы:
1. возможны повторы в цикле
2. есть ABA проблема для некоторых сценариев
3. при сильной конкуренции может быть дорого

---

## Spring

### Что такое spring? Какие плюсы спринга? В чем отличие Spring boot и Spring?

Spring Framework представляет собой экосистему для построения Java приложений.

Базовые идеи:
1. IoC container
2. Dependency Injection
3. AOP
4. декларативные транзакции
5. удобная интеграция с web, data access, security

Плюсы:
1. модульность
2. зрелая экосистема
3. удобное тестирование
4. много готовой инфраструктуры
5. хорошая интеграция с enterprise стеком

Spring Boot представляет собой надстройку над Spring Framework.

Что дает Boot:
1. auto configuration
2. starter зависимости
3. embedded server
4. Actuator
5. меньше ручной конфигурации

То есть Spring представляет собой фундамент, а Spring Boot упрощает запуск и типовые настройки.

### Какими модулями спринга приходилось пользоваться? AOP? Security? WebFlux?

Типичный набор для backend проекта:

1. Spring Boot
2. Spring Web
3. Spring Data JPA
4. Spring Transaction
5. Spring Security
6. Spring Validation
7. Spring Actuator
8. Spring AOP
9. Spring Test

Если проект реактивный, тогда добавляется WebFlux. Если нет явной реактивной модели, чаще используется обычный MVC стек.

### Что такое Inversion of control(IoC) и Dependency injection?

IoC представляет собой принцип, при котором объектами и их жизненным циклом управляет контейнер, а не прикладной код вручную.

DI представляет собой конкретный механизм передачи зависимостей объекту извне.

Пример:
1. без DI класс сам создает `new Repository()`
2. с DI контейнер передает готовый `Repository` через конструктор

Это уменьшает связность и упрощает тестирование.

### Что такое бины(Bean)? Как они создаются? какие скоупы бинов знаешь? Как их инджектить (inject) в другие бины?

Bean представляет собой объект, жизненным циклом которого управляет Spring container.

Как создаются:
1. через stereotype annotations: `@Component`, `@Service`, `@Repository`, `@Controller`
2. через `@Bean` в `@Configuration`
3. через auto configuration

Основные scopes:
1. `singleton`
2. `prototype`
3. `request`
4. `session`
5. `application`

Инжектить зависимости лучше через constructor injection.

Важно:
1. `singleton` не означает thread safe
2. `prototype` тоже сам по себе не делает объект потокобезопасным

### Как работали с базой данных через Spring? Использовали Spring data? JdbcTemplate?

Основные варианты:

1. Spring Data JPA
2. `JdbcTemplate`
3. `NamedParameterJdbcTemplate`
4. при необходимости native SQL

Когда использовать Spring Data JPA:
1. типовые CRUD операции
2. удобная работа с entity
3. query methods, `@Query`, пагинация, sorting

Когда использовать `JdbcTemplate`:
1. сложный SQL
2. тонкий контроль запроса
3. когда ORM дает лишний overhead
4. read heavy сценарии с кастомным маппингом

На практике они спокойно могут жить в одном проекте.

### Как открыть транзакцию через Spring? Что случится, если вызвать метод аннотированный(@Transactional) из сервиса(@Service) A из этого же сервиса

Транзакцию обычно открывают через `@Transactional`.

Spring делает это через proxy. Когда внешний код вызывает метод bean, вызов проходит через proxy, который открывает и закрывает транзакцию.

Проблема self invocation:
если метод одного класса вызывает другой метод этого же класса через `this`, вызов идет напрямую в объект, а не через proxy. В таком случае `@Transactional` не сработает.

Типичные решения:
1. вынести метод в отдельный bean
2. вызывать его через внешний bean
3. реже использовать более сложные proxy техники

---

## ORM

### Что такое ORM? Какие ORM использовал? Зачем он нужен?

ORM представляет собой подход, который связывает объекты приложения и таблицы БД.

Зачем нужен:
1. меньше ручного JDBC кода
2. работа с объектной моделью
3. декларативные связи
4. dirty checking
5. единый persistence слой

Минусы:
1. может скрывать дорогие запросы
2. легко получить N plus 1
3. не всегда удобен для сложной аналитики и сложного SQL

Популярные варианты:
1. Hibernate
2. EclipseLink
3. MyBatis чаще относят к SQL mapper, а не к классическому ORM

### Что такое JPA? В чем отличие Hibernate от JPA?

JPA представляет собой спецификацию.

Hibernate представляет собой конкретную реализацию ORM, которая поддерживает JPA.

То есть:
1. JPA задает API и контракт
2. Hibernate реализует этот контракт и добавляет свои расширения

Правильнее говорить, что приложение обычно работает через JPA API, а под капотом использует Hibernate.

### Как работает First level cache в Hibernate? В каких стейтах(State) бывают объекты в Hibernate? Что такое dirty checking?

First level cache живет внутри persistence context, то есть внутри `EntityManager` или `Session`.

Если в рамках одного persistence context сущность уже загружена, Hibernate возвращает тот же managed объект, а не делает новый select.

Основные состояния entity:
1. transient: объект создан через `new`, но не сохранен
2. managed: объект находится под управлением persistence context
3. detached: объект был managed, но больше не привязан к текущему context
4. removed: объект помечен на удаление

Dirty checking представляет собой механизм, при котором Hibernate отслеживает изменения managed объекта и при flush генерирует `update`, если состояние изменилось.

### Что такое Second level cache? Приходилось его включать?

Second level cache представляет собой кэш между разными persistence context.

Если first level cache локален для одной сессии, то second level cache может переиспользоваться между разными запросами и транзакциями.

Обычно его включают осторожно, когда:
1. много чтения
2. данные редко меняются
3. есть понятная стратегия invalidation

Если данные часто меняются, L2 cache может усложнить систему и не дать ожидаемой пользы.

Да. В контексте `JpaRepository` кэш второго уровня находится **ниже репозитория**: `JpaRepository` работает через `EntityManager`, а second-level cache привязан к `EntityManagerFactory`, тогда как first-level cache живет только внутри текущего persistence context и очищается при закрытии `EntityManager`. Hibernate прямо пишет, что second-level cache tied to an `EntityManagerFactory`, а first-level cache short-lived и исчезает вместе с `EntityManager`. ([Hibernate Documentation][1])

Практически это выглядит так:

1. `userRepository.findById(1L)` в транзакции №1 читает сущность.
2. Hibernate загружает ее из БД и кладет:

   * в first-level cache текущего `EntityManager`
   * в second-level cache, если сущность cacheable
3. Следующий `findById(1L)` уже в другой транзакции и с другим `EntityManager` может взять сущность из second-level cache без SQL к БД. Hibernate показывает именно такой сценарий: во второй `Session` сущности могут прийти из second-level cache без SQL. ([Hibernate Documentation][1])

Важный нюанс: second-level cache лучше всего помогает для загрузки сущностей по id и для других операций, где Hibernate может адресно взять entity region. Для произвольных JPQL или derived queries от `JpaRepository` SQL обычно все равно выполняется, если отдельно не включен query cache. При этом query cache по умолчанию выключен. ([Hibernate Documentation][1])

## Как это выглядит с `JpaRepository`

Пример:

```java
@Service
public class ProductService {
    private final ProductRepository productRepository;

    public ProductService(ProductRepository productRepository) {
        this.productRepository = productRepository;
    }

    @Transactional(readOnly = true)
    public Product getProduct(Long id) {
        return productRepository.findById(id).orElseThrow();
    }
}
```

Если `Product` помечен как cacheable, то первый вызов `findById(id)` обычно идет в БД и прогревает L2 cache, а следующий вызов в другой транзакции уже может отдать сущность из L2 cache. Это работает именно потому, что кэш живет на уровне `EntityManagerFactory`, а не на уровне одного `EntityManager`. ([Hibernate Documentation][1])

## Что именно нужно включить

Hibernate рекомендует selective-подход: по умолчанию entities не кэшируются, если их явно не отметить как cacheable. Для этого используется `@Cacheable`, а стратегию конкурентного доступа задают Hibernate-аннотацией `@org.hibernate.annotations.Cache(...)`. Hibernate также документирует 4 стратегии: `READ_ONLY`, `READ_WRITE`, `NONSTRICT_READ_WRITE`, `TRANSACTIONAL`. ([Hibernate Documentation][1])

Самый практичный вариант для Spring Boot сейчас такой:

### 1. Зависимости

Для JCache-подхода Boot рекомендует иметь `org.hibernate.orm:hibernate-jcache`, а Hibernate в своей документации приводит среди провайдеров, например, Ehcache или Caffeine JCache. ([Home][2])

Пример для Maven:

```xml
<dependencies>
    <dependency>
        <groupId>org.hibernate.orm</groupId>
        <artifactId>hibernate-jcache</artifactId>
    </dependency>

    <dependency>
        <groupId>org.ehcache</groupId>
        <artifactId>ehcache</artifactId>
    </dependency>
</dependencies>
```

### 2. Подключить Hibernate к CacheManager

Spring Boot в how-to прямо рекомендует не заставлять Hibernate самостоятельно искать cache provider, а передать ему тот `CacheManager`, который уже есть в Spring context, через `HibernatePropertiesCustomizer`. ([Home][2])

```java
import org.hibernate.cache.jcache.ConfigSettings;
import org.springframework.boot.hibernate.autoconfigure.HibernatePropertiesCustomizer;
import org.springframework.cache.jcache.JCacheCacheManager;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration(proxyBeanMethods = false)
public class HibernateSecondLevelCacheConfig {

    @Bean
    public HibernatePropertiesCustomizer hibernateSecondLevelCacheCustomizer(
            JCacheCacheManager cacheManager
    ) {
        return properties -> properties.put(
                ConfigSettings.CACHE_MANAGER,
                cacheManager.getCacheManager()
        );
    }
}
```

### 3. Включить Hibernate cache properties

Если provider настроен, second-level cache у Hibernate может включаться автоматически, но на практике обычно это фиксируют явно через JPA properties. Hibernate документирует `hibernate.cache.use_second_level_cache`; также `sharedCache.mode` по умолчанию и рекомендуется как `ENABLE_SELECTIVE`, то есть кэшируются только сущности, явно помеченные как cacheable. ([Hibernate Documentation][1])

`application.yml`:

```yaml
spring:
  jpa:
    properties:
      hibernate:
        cache:
          use_second_level_cache: true
      jakarta:
        persistence:
          sharedCache:
            mode: ENABLE_SELECTIVE
```

### 4. Пометить сущность

```java
import jakarta.persistence.Cacheable;
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.persistence.Version;
import org.hibernate.annotations.Cache;
import org.hibernate.annotations.CacheConcurrencyStrategy;

@Entity
@Cacheable
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
public class Product {

    @Id
    private Long id;

    private String name;

    private java.math.BigDecimal price;

    @Version
    private long version;

    // getters/setters
}
```

Такая схема соответствует примеру из Hibernate docs: `@Cacheable` плюс `@org.hibernate.annotations.Cache(usage = ...)`. Для изменяемых сущностей `READ_WRITE` обычно хороший дефолт, а `READ_ONLY` подходит для неизменяемых справочников. `TRANSACTIONAL` использует JTA и нужен заметно реже. ([Hibernate Documentation][1])

## Что выбрать по стратегии

Нормальное практическое правило такое:

* `READ_ONLY`: справочники, валюты, страны, роли, статусы, которые после загрузки почти не меняются. ([Hibernate Documentation][1])
* `READ_WRITE`: обычный безопасный вариант для редко или умеренно изменяемых сущностей. Hibernate прямо называет `READ_WRITE` very good default. ([Hibernate Documentation][1])
* `NONSTRICT_READ_WRITE`: можно пережить редкие stale reads, но консистентность слабее. ([Hibernate Documentation][1])
* `TRANSACTIONAL`: когда нужен transactional provider и JTA. ([Hibernate Documentation][1])

## Где `JpaRepository` реально выиграет

Наиболее понятный выигрыш:

```java
public interface ProductRepository extends JpaRepository<Product, Long> {
}
```

```java
service.getProduct(1L); // первый вызов: скорее всего SQL + put в L2
service.getProduct(1L); // другой transaction/request: hit из L2
```

А вот здесь выгода уже не автоматическая:

```java
List<Product> findByPriceGreaterThan(BigDecimal price);
```

Derived query обычно все равно требует SQL, если не включать query cache отдельно. Даже когда query cache включен, он отличается от entity cache: query cache кэширует результаты запроса, а second-level cache кэширует сущности и коллекции по регионам. Query cache у Hibernate по умолчанию `false`. ([Hibernate Documentation][1])

## Что часто путают

Не стоит путать три вещи:

1. **Hibernate second-level cache**
   Это кэш сущностей и коллекций на уровне ORM, между разными `EntityManager`. ([Hibernate Documentation][1])

2. **Spring Cache abstraction** с `@EnableCaching` и `@org.springframework.cache.annotation.Cacheable`
   Это кэширование результатов методов Spring, а не JPA entity cache. Spring Boot пишет, что `@EnableCaching` включает именно Spring cache infrastructure. Для Hibernate L2 cache это не главный механизм. ([Home][3])

3. **JPA `@Cacheable` на entity**
   Это маркер, что entity может участвовать во втором уровне, если shared cache mode и provider это позволяют. ([Hibernate Documentation][1])

## Когда это хорошая идея

Second-level cache обычно оправдан, когда:

* много повторных чтений одних и тех же сущностей;
* данные меняются редко;
* есть справочники, reference data, настройки, тарифы, catalog-like сущности;
* проблема именно в повторных round-trip к БД, а не в плохом SQL, индексах или N+1. Hibernate сам советует сначала подумать о тюнинге БД, индексах и statement/query optimization, и только потом добавлять second-level cache. ([Hibernate Documentation][1])

## Когда лучше не включать сразу

Осторожнее, если:

* сущности часто обновляются;
* много конкурентных изменений;
* нет ясной модели консистентности;
* хочется “ускорить все запросы сразу”.

Hibernate прямо рекомендует selective-подход, а не кэширование всего подряд. ([Hibernate Documentation][1])

## Минимальный рабочий набор

Если совсем кратко, то для Spring Boot + `JpaRepository`:

1. добавить `hibernate-jcache` и провайдер, например Ehcache; ([Hibernate Documentation][4])
2. передать Hibernate тот `CacheManager`, который видит Spring, через `HibernatePropertiesCustomizer`; ([Home][2])
3. включить `hibernate.cache.use_second_level_cache=true`; ([Hibernate Documentation][1])
4. оставить `sharedCache.mode=ENABLE_SELECTIVE`; ([Hibernate Documentation][1])
5. пометить конкретные entity как `@Cacheable` + `@Cache(usage = READ_WRITE или READ_ONLY)`; ([Hibernate Documentation][1])

Если хочешь, я могу следующим сообщением дать готовый минимальный пример проекта на Spring Boot 3.x: `pom.xml` + `application.yml` + `Product` + `Repository` + конфиг кэша.

### Чем отличается Lazy от Eager в Hibernate?

`Lazy` означает, что связанная сущность или коллекция подгружается не сразу, а при первом обращении.

`Eager` означает, что связанная сущность подгружается сразу вместе с основной.

Практика:
1. `Eager` опасен тем, что легко приводит к лишним загрузкам
2. `Lazy` обычно безопаснее по умолчанию
3. нужные данные лучше выбирать явно через `join fetch`, entity graph или DTO projection

### При каких обстоятельствах можно получить LazyInitializationException?

Обычно это происходит, когда lazy поле пытаются прочитать вне активного persistence context.

Типичный сценарий:
1. транзакция завершилась
2. entity вышла наружу
3. код обращается к lazy association
4. Hibernate уже не может выполнить дополнительный запрос

Типовые решения:
1. читать нужные связи внутри транзакции
2. использовать `join fetch`
3. делать DTO projection
4. не тащить entity напрямую в web слой

### Приходилось использовать Criteria API? или JPQL?

Да.

`JPQL` удобно использовать, когда запрос понятный и читаемый в виде строки.

`Criteria API` полезен, когда запрос строится динамически:
1. много необязательных фильтров
2. условия собираются программно
3. нужна type safe композиция на уровне API

Минусы:
1. `JPQL` легче читать
2. `Criteria API` многословен

Для очень сложных запросов или специфики СУБД иногда удобнее native SQL.

---

## БД

### Какими БД вы пользовались? Приходилось ли работать с NoSQL?

Типичный стек:
1. PostgreSQL
2. Oracle
3. MySQL или MariaDB
4. Redis как key value storage или cache
5. Elasticsearch как search engine
6. MongoDB или Cassandra при отдельных сценариях

Когда использовать NoSQL:
1. нет жесткой реляционной модели
2. нужен гибкий schema design
3. очень высокие требования к горизонтальному масштабированию
4. это cache, document store, key value store или search engine

Когда лучше реляционная БД:
1. важна транзакционность
2. нужны сложные join
3. есть строгая схема и связи
4. важны ACID свойства

### В чем разница между where и having в SQL?

`WHERE` фильтрует строки до группировки.

`HAVING` фильтрует группы после `GROUP BY`.

Пример:

```sql
SELECT department, COUNT(*)
FROM employee
WHERE active = true
GROUP BY department
HAVING COUNT(*) > 5;
```

Здесь:
1. `WHERE active = true` сначала отбрасывает строки
2. `HAVING COUNT(*) > 5` потом фильтрует уже готовые группы

### Что такое индексы? Какие типы вы знаете?

Индекс представляет собой вспомогательную структуру данных, которая ускоряет поиск строк по условию.

Минусы индексов:
1. занимают место
2. замедляют `insert`, `update`, `delete`
3. не каждый индекс полезен

Типы:
1. B tree или B+ tree индексы
2. Hash index
3. Bitmap в отдельных СУБД
4. Full text index
5. GiST, GIN, BRIN в PostgreSQL
6. Composite index
7. Unique index
8. Partial index

Важно понимать селективность, порядок полей в composite index и влияние индексов на plan запроса.

### Что такое свойство ACID?

ACID представляет собой набор свойств транзакции:

1. Atomicity: либо все операции выполняются, либо ни одна
2. Consistency: данные переходят из одного корректного состояния в другое
3. Isolation: параллельные транзакции не должны ломать друг другу корректность
4. Durability: после commit данные сохраняются надежно

### Какие уровни изоляции транзакции вы знаете?

Основные уровни:

1. Read Uncommitted
2. Read Committed
3. Repeatable Read
4. Serializable

Типичные аномалии:
1. dirty read
2. non repeatable read
3. phantom read

На практике часто используется `Read Committed`. Более высокий уровень дает больше изоляции, но обычно дороже по concurrency.

### Что такое SQL-инъекция

SQL injection представляет собой уязвимость, при которой пользовательский ввод попадает в SQL как часть команды, а не как данные.

Плохой пример:

```java
String sql = "select * from users where login = '" + login + "'";
```

Опасность:
1. можно подменить условие
2. можно изменить логику запроса
3. иногда можно читать или менять чужие данные

Защита:
1. prepared statements
2. bind parameters
3. ORM и query API при корректном использовании
4. валидация входных данных
5. принцип минимально необходимых прав у БД пользователя

### Что такое хранимые процедуры, хранимые функции? Триггеры? View? MaterializedView?

Хранимая процедура представляет собой код, который выполняется в БД и обычно вызывается командой `CALL`.

Функция похожа на процедуру, но обычно возвращает значение и может использоваться внутри выражений.

Триггер представляет собой код, который автоматически выполняется при событии:
1. `INSERT`
2. `UPDATE`
3. `DELETE`

`View` представляет собой сохраненный SQL запрос. Данные там обычно не хранятся физически.

`Materialized view` хранит результат запроса физически и требует обновления.

Когда полезно:
1. `View`: скрыть сложный запрос или дать единый интерфейс
2. `Materialized view`: ускорить тяжелое чтение за счет предвычисления

### В чем разница между оптимистической и пессимистической блокировками? Как устроена оптимистическая блокировка в Hibernate?

Пессимистическая блокировка предполагает, что конфликт вероятен, в связи с чем запись блокируется заранее.

Оптимистическая блокировка предполагает, что конфликты редки. Проверка делается в момент записи.

В Hibernate оптимистическая блокировка обычно делается через `@Version`.

Пример:
1. у строки есть поле версии
2. при `update` Hibernate добавляет в `where` старое значение версии
3. если строка уже была изменена другой транзакцией, обновится 0 строк
4. Hibernate выбросит исключение оптимистической блокировки

---

## Общие вопросы

### Какие оркестраторы контейнеров использовали?

Самый типичный вариант это Kubernetes.

Также встречаются:
1. Docker Swarm
2. Nomad
3. managed варианты в облаках, например EKS

Практические задачи:
1. deployment
2. scaling
3. service discovery
4. rolling update
5. config и secret management
6. health checks

### Когда стоит использовать NoSql БД, а когда реляционные?

Реляционные БД лучше, когда:
1. есть четкая схема
2. важны транзакции и связи
3. нужны join и сложные запросы
4. бизнес сущности хорошо ложатся в нормализованную модель

NoSQL полезен, когда:
1. данные слабо структурированы
2. нужен document model
3. важен очень быстрый key value доступ
4. нужен search engine
5. требуется экстремальное горизонтальное масштабирование под конкретный профиль нагрузки

Выбор идет от характера данных и запросов, а не от моды.

### Когда-нибудь занимались профилированием? Какие инструменты использовали? Что стоит делать если тормозит запрос на БД?

Инструменты:
1. JFR
2. VisualVM
3. MAT
4. thread dump
5. heap dump
6. APM решения
7. `EXPLAIN` и `EXPLAIN ANALYZE`
8. slow query log

Если тормозит запрос к БД:
1. посмотреть execution plan
2. проверить, используются ли индексы
3. проверить селективность и порядок колонок в composite index
4. убедиться, что нет лишних join и сортировок
5. проверить, нет ли N plus 1 на уровне ORM
6. проверить блокировки и long running transactions
7. проверить размер данных и актуальность статистики
8. проверить сеть, connection pool и таймауты

### Как реализовать межсервисное взаимодействие в микросервисной архитектуре? Kafka? Service discovery? REST?

Основные варианты:

1. REST или gRPC для synchronous запросов
2. Kafka или другой брокер для asynchronous взаимодействия
3. service discovery для поиска инстансов сервиса
4. API gateway для внешнего входа

REST удобен и прост.
gRPC полезен для строгих контрактов и высокой эффективности.
Kafka полезна для событийной интеграции, буферизации и развязки по времени.

Service discovery нужен, чтобы сервисы находили друг друга без хардкода адресов.

### Как можно настроить балансировку на свои сервисы?

Типовые варианты:

1. Nginx или HAProxy
2. ingress controller в Kubernetes
3. cloud load balancer
4. client side load balancing

На что смотреть:
1. L4 или L7 балансировка
2. health checks
3. sticky sessions при необходимости
4. timeout, retry, circuit breaker
5. graceful shutdown и draining connections

### За счет чего в ES или solr происходит быстрый поиск?

Быстрый поиск достигается за счет inverted index.

Идея:
1. текст разбивается на токены
2. для каждого токена хранится список документов
3. поиск идет по индексу, а не полным сканированием строк

Также помогают:
1. analyzers
2. хранение term statistics
3. сегменты
4. оптимизированные структуры для full text search

Поэтому поиск по тексту обычно намного эффективнее, чем `LIKE '%text%'` в реляционной БД.

### Приходилось использовать AWS? Какие сервисы?

Типичные сервисы, с которыми сталкиваются backend команды:

1. EC2
2. S3
3. RDS
4. EKS
5. SQS
6. SNS
7. CloudWatch
8. IAM
9. ElastiCache
10. Lambda в отдельных сценариях

Если нет глубокой облачной специализации, обычно важно понимать базовые роли этих сервисов и типовые use case.

### Как у вас утроен механизм авторизации? Oauth?

Обычно нужно разделять аутентификацию и авторизацию.

1. Аутентификация отвечает на вопрос, кто пользователь.
2. Авторизация отвечает на вопрос, что ему разрешено.

Типичная схема:
1. внешний identity provider
2. OAuth2 или OpenID Connect
3. access token в JWT или opaque token
4. роли и permissions в claims или во внутреннем сервисе авторизации
5. проверка токена на gateway или в самом сервисе

OAuth2 представляет собой framework для делегированной авторизации. Для логина пользователя чаще говорят вместе с OpenID Connect.

### Приходилось писать распределенные транзакции?

В микросервисах классическая распределенная транзакция через 2PC используется редко, так как она дорогая и плохо масштабируется.

Чаще используют:
1. Saga
2. outbox pattern
3. идемпотентные обработчики
4. ретраи
5. компенсационные действия

Идея в том, чтобы достигать согласованности не через глобальную блокировку, а через последовательность локальных транзакций и событий.

### Что такое SOLID?

SOLID представляет собой набор принципов объектного проектирования.

1. Single Responsibility Principle
2. Open Closed Principle
3. Liskov Substitution Principle
4. Interface Segregation Principle
5. Dependency Inversion Principle

Смысл SOLID состоит не в механическом следовании буквам, а в уменьшении связности, повышении расширяемости и упрощении сопровождения.

### Какие паттерны знаете? Каких видов бывают?

Обычно паттерны делят на три большие группы:

1. Порождающие
2. Структурные
3. Поведенческие

Примеры:
1. Factory Method
2. Abstract Factory
3. Builder
4. Singleton
5. Adapter
6. Facade
7. Decorator
8. Proxy
9. Strategy
10. Observer
11. Command
12. Template Method

Важно не просто знать названия, а понимать trade off и где паттерн действительно упрощает код.

### В чем отличие монолитной и микросервисной архитектуры

Монолит представляет собой одно приложение, которое деплоится как единое целое.

Микросервисы представляют собой набор независимых сервисов с отдельным deployment циклом.

Плюсы монолита:
1. проще разработка и отладка
2. меньше инфраструктурной сложности
3. проще транзакции и согласованность

Плюсы микросервисов:
1. независимый деплой
2. независимое масштабирование
3. отдельные bounded context
4. технологическая изоляция при необходимости

Минусы микросервисов:
1. выше операционная сложность
2. сложнее observability
3. сложнее согласованность данных
4. сложнее тестирование интеграции

### Что такое REST? Чем отличается от SOAP?

REST представляет собой архитектурный стиль для построения сетевых API.

Типичные свойства:
1. работа через ресурсы
2. HTTP методы
3. stateless взаимодействие
4. использование стандартных кодов ответа

SOAP представляет собой более формализованный протокол обмена сообщениями, обычно на XML.

Различия:
1. REST обычно проще и легче
2. SOAP строже стандартизован
3. SOAP часто использует WSDL и богатый набор WS стандартов
4. REST чаще используется в современных web API
5. SOAP до сих пор встречается в enterprise интеграциях

### Как работает HTTPS?

HTTPS представляет собой HTTP поверх TLS.

Общий сценарий:
1. клиент подключается к серверу
2. сервер отправляет сертификат
3. клиент проверяет сертификат и цепочку доверия
4. стороны договариваются о session keys через TLS handshake
5. дальше трафик шифруется симметричным алгоритмом

Идея такая:
1. асимметричная криптография помогает безопасно согласовать секрет
2. симметричная используется для основного обмена данными, так как она быстрее

HTTPS дает:
1. шифрование
2. целостность
3. аутентификацию сервера

### Приходилось работать с Kafka?

Да.

Kafka представляет собой распределенный журнал событий.

Базовые сущности:
1. topic
2. partition
3. offset
4. producer
5. consumer
6. consumer group

Плюсы:
1. высокая пропускная способность
2. развязка сервисов по времени
3. replay событий
4. удобная событийная интеграция

Важно понимать:
1. partition ordering
2. at least once delivery
3. идемпотентность обработчиков
4. consumer lag
5. retry и DLQ стратегии

### Можете описать как ваш код доходит до прода? CI/CD

Типичный pipeline:

1. разработчик пушит код в репозиторий
2. запускаются unit test и static checks
3. собирается артефакт
4. создается Docker image
5. image публикуется в registry
6. деплой идет в test или stage
7. выполняются интеграционные проверки
8. дальше rollout в production

Часто используются:
1. GitLab CI
2. Jenkins
3. GitHub Actions
4. Argo CD
5. Helm
6. Kubernetes

Важно также понимать:
1. rollback
2. blue green или canary rollout
3. миграции БД
4. секреты и конфигурацию

### Каким образом построить monitoring в Java? Grafana? Prometheus?

Обычно monitoring строят так:

1. приложение отдает метрики через Micrometer
2. Prometheus их собирает
3. Grafana визуализирует
4. логи собираются отдельно через ELK или Loki
5. алерты настраиваются через Alertmanager или другую систему

Что полезно мониторить:
1. latency
2. throughput
3. error rate
4. JVM heap
5. GC pauses
6. thread count
7. connection pool
8. Kafka lag
9. внешние зависимости

То есть monitoring представляет собой не только графики, но и метрики, логи, алерты и корреляцию между ними.

### Работали с Kotlin? Camunda? Kubernetes?

Kotlin:
1. часто используется для backend на Spring Boot
2. дает более компактный синтаксис
3. null safety помогает уменьшать часть ошибок

Camunda:
1. BPM engine для бизнес процессов
2. позволяет моделировать flow через BPMN
3. полезна для long running business workflows и orchestration

Kubernetes:
1. deployment и scaling контейнеров
2. service discovery
3. config и secret management
4. health checks
5. rolling update
6. self healing
