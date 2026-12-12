# Spring Framework и Spring Boot
## Spring Framework
Spring Framework представляет собой экосистему для построения Java приложений.

Базовые идеи Spring:
1. IoC container
2. Dependency Injection
3. управление жизненным циклом бинов
4. AOP
5. декларативные абстракции для web, data access, security, caching и других задач

Spring Framework даёт набор модулей и инфраструктуры, на которых строится приложение.

## Spring Boot
Spring Boot представляет собой надстройку над Spring Framework, которая упрощает запуск и настройку приложения.

Что дает Spring Boot:
1. auto configuration
2. starter зависимости
3. embedded web server
4. единый подход к внешней конфигурации
5. production ready возможности через Actuator
6. меньше ручной конфигурации

Spring Boot не заменяет Spring Framework, а использует его и автоматизирует типовые сценарии.

## Разница между Spring Framework и Spring Boot
Spring Framework отвечает за инфраструктуру и основные абстракции.

Spring Boot отвечает за быстрый старт, автоматическую конфигурацию и удобную сборку production приложения.

Если говорить проще:
1. Spring представляет собой фундамент
2. Spring Boot представляет собой удобную надстройку над этим фундаментом

## Почему Spring Boot удобен
1. Не нужно вручную собирать большое количество конфигурации для типовых сценариев.
2. Можно быстро поднять web приложение, подключение к БД, валидацию, security и monitoring.
3. Конфигурация приложения обычно сводится к зависимостям, `application.yml` и нескольким бинам.

# IoC Container
Центральной частью Spring является **подход** Inversion of Control (**IoC**).  
Это архитектурный принцип, при котором управление созданием объектов и связыванием зависимостей передается не самому приложению, а внешнему контейнеру.

В обычном Java-коде разработчик сам управляет зависимостями: создает объекты через `new`, передает их друг другу и контролирует порядок инициализации.  
При использовании Spring эта ответственность переносится на контейнер: разработчик описывает компоненты и их зависимости, а контейнер сам создает, настраивает и связывает объекты между собой.

В Spring IoC обычно реализуется через **Dependency Injection (DI)** (внедрение зависимостей).  
Это значит, что объект не создает нужные ему зависимости самостоятельно, а получает их извне: чаще всего через конструктор, реже через setter или field injection.

**_Контейнер Spring отвечает за:_**
- создание объектов;
- хранение и управление ими;
- внедрение зависимостей;
- вызов методов инициализации и уничтожения;
- настройку scope бинов;
- применение дополнительных механизмов, таких как AOP, прокси и post-processors.

Объекты, создаваемые и управляемые контейнером, называются **beans**.

## Плюсы
1. отделение выполнения задачи от ее реализации;
2. легкое переключение между различными реализациями;
3. большая модульность программы;
4. более легкое тестирование программы путем изоляции компонента или проверки его зависимостей и обеспечения взаимодействия компонентов через контракты.

Подробнее можно прочитать [[тут](https://spring-projects.ru/guides/lessons/lesson-2/)](https://spring-projects.ru/guides/lessons/lesson-2/).

## spring-boot-starter-*
Представляет собой готовый набор зависимостей под конкретную задачу.

Примеры:
1. `spring-boot-starter-web`
2. `spring-boot-starter-data-jpa`
3. `spring-boot-starter-security`
4. `spring-boot-starter-validation`
5. `spring-boot-starter-actuator`

Смысл состоит в том, что не нужно вручную подбирать десятки совместимых библиотек и их версии.

## Auto configuration
Auto configuration представляет собой механизм, при котором Spring Boot сам поднимает типовую конфигурацию на основе:
1. зависимостей в classpath
2. существующих бинов
3. свойств из конфигурации
4. условных аннотаций вида `@ConditionalOn...`

**Пример:** если в проекте есть web starter, Boot поднимает web infrastructure. Если в classpath есть JPA и datasource properties, Boot может автоматически настроить datasource, transaction manager и базовую JPA конфигурацию.

Важно понимать, что auto configuration не является магией, это обычные `@Configuration` классы с условиями.

Также важно понимать механизм back-off: если разработчик сам объявил подходящий бин, auto configuration обычно отступает и не создаёт дублирующий бин. Именно поэтому пользовательская конфигурация обычно имеет приоритет над типовой автоконфигурацией Boot.

## Embedded server
Spring Boot позволяет запускать приложение как самостоятельный jar, внутри которого уже есть embedded server.

Обычно используются:
1. Tomcat
2. Jetty
3. Undertow

Это удобно, так как приложение не зависит от внешнего application server и проще деплоится.

Для обработки запросов на virtual threads (Spring Boot 3.2+, Java 21+): `spring.threads.virtual.enabled=true`; подробности и ограничения см. в Java-(Asynchronous-Programming).md, раздел Virtual Threads.

# Жизненный цикл context
1. Парсирование конфигурации (XML, JavaConfig и тд). После парсирования конфигурации создается BeanDefinition - мета информация, описывающая будущий бин;
2. Настройка уже созданных BeanDefinition - на этом этапе мы можем повлиять на то, какими будут наши бины еще до их создания;
3. Создание кастомных FactoryBean - можно самостоятельно создать фабрику, которая будет создавать бины определенного типа;
4. Создание экземпляров бинов - тут происходит создание классов или проксей. На этом этапе можно организовать инжект поля через конструктор;
5. Настройка созданных бинов - BeanPostProcessor - именно то, что нам нужно. На этом этапе конструктор бина уже выполнился и бин создан, но бин еще не попал в контекст.

![Основные этапы поднятия ApplicationContext](https://habrastorage.org/r/w1560/getpro/habr/post_images/0bc/ceb/842/0bcceb8429a61045baa91c6caeb84908.png)

## 1. Парсирование конфигурации и создание BeanDefinition
Цель первого этапа создание всех BeanDefinition — специального интерфейса, через который можно получить доступ к метаданным будущего бина. 

### Способы конфигурирования контекста:
#### XML-конфигурации 
Для Xml конфигурации используется класс — XmlBeanDefinitionReader, который реализует интерфейс BeanDefinitionReader. Тут все достаточно прозрачно. XmlBeanDefinitionReader получает InputStream и загружает Document через DefaultDocumentLoader. Далее обрабатывается каждый элемент документа и если он является бином, то создается BeanDefinition на основе заполненных данных (id, name, class, alias, init-method, destroy-method и др.). 

Контекст можно получить следующим образом:
```java
ClassPathXmlApplicationContext("context.xml");
```
Каждый BeanDefinition помещается в Map. Map хранится в классе DefaultListableBeanFactory. В коде Map выглядит вот так.
```java
/** Map of bean definition objects, keyed by bean name */
private final Map<String, BeanDefinition> beanDefinitionMap = new ConcurrentHashMap<String, BeanDefinition>(64);
```

Пример XML:
```xml
<beans....>
 <bean class="com.inwhite.spring.compare.CoolDaoImpl" id="coolDao"/>

    <bean id ="coolService"  class="com.inwhite.spring.compare.CoolServiceImpl"
                             init-method="init" 
                             destroy-method="closeResources"
                             scope="prototype">
           <property name="dao" ref="coolDao"/>
    </bean>

</beans>
```

####  Конфигурация через аннотации с указанием пакета для сканирования 
Контекст можно получить следующим образом:
```java
new AnnotationConfigApplicationContext(“package.name”);
```

####  Конфигурация через аннотации с указанием класса с @Configuration или с указанием пакета сканирования
Используется класс AnnotationConfigApplicationContext:
```java
new AnnotationConfigApplicationContext(JavaConfig.class); // JavaConfig
new AnnotationConfigApplicationContext(“package.name”); // указание пакета для сканирования
```

Внутри AnnotationConfigApplicationContext есть следующие поля:
```java
/*
 * Работает в два этапа
 * 1. Регистрацияя всех @Configuration для парсирования. 
 * Если в конфигурации используется @Conditional, 
 * то будут задействованы только те конфигурации, 
 * для которых проверка вернет true;
 * 2. Регистрация специального BeanFactoryPostProcessor, 
 * а именно BeanDefinitionRegistryPostProcessor, который (при помощи класса ConfigurationClassParser) 
 * парсирует JavaConfig и создает BeanDefinition.
 */
private final AnnotatedBeanDefinitionReader reader; 
/* 
 * сканирует указанный пакет на наличие классов, 
 * помеченных аннотацией @Component, 
 * помеченные классы парсируются и для них создается BeanDefinition.
 */
private final ClassPathBeanDefinitionScanner scanner; 
```

####  Groovy конфигурация
По стилю похожа на XML, за исключением, что используется Groovy. Контекст получается следующим образом:
```java
new GenericGroovyApplicationContext(“context.groovy”).
```

Внутри GenericGroovyApplicationContext находится поле:
```java
private final GroovyBeanDefinitionReader reader; // занимается чтением конфигуарции
```

## 2. Настройка созданных BeanDefinition
После первого этапа у нас есть Map, в котором хранятся BeanDefinition. У нас есть возможность повлиять на то, какими будут наши бины еще до их фактического создания, иначе говоря мы имеем доступ к метаданным класса. Для этого существует специальный интерфейс BeanFactoryPostProcessor, реализовав который, мы получаем доступ к созданным BeanDefinition и можем их изменять:
```java
public interface BeanFactoryPostProcessor {
        /*
         * ConfigurableListableBeanFactory - фабрика, которая содержит много полезных методов, например,
         * getBeanDefinitionNames, который позволяет получить все имена BeanDefinition, а уже по имени получить
         * BeanDefinition для обработки метаданных.
         */
	void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory) throws BeansException;
}
```

Одна из родных реализаций интерфейса BeanFactoryPostProcessor - PropertySourcesPlaceholderConfigurer. Например, из application.property считывается данные для подключения к БД этого конфигуратора и inject'ятся в нужное поле. 
Так как inject делается по ключу, то до создания экземпляра бина нужно заменить ключ на заначение из файла.

Пример класса для inject'а:
```java
/* 
 * Если PropertySourcesPlaceholderConfigurer не обработает этот BeanDefinition, 
 * то после создания экземпляра ClassName, 
 * в поле host проинжектится значение — "${host}" 
 * (в остальные поля проинжектятся соответствующие значения).
 */
@Component
public class ClassName {

    @Value("${host}")
    private String host;

    @Value("${user}")
    private String user;

    @Value("${password}")
    private String password;

    @Value("${port}")
    private Integer port;
} 
```

![Настройка созданных BeanDefinition](https://habrastorage.org/r/w1560/getpro/habr/post_images/fd0/940/3bf/fd09403bf3bc3e96c0862386cbbcd721.png)

Чтобы конфигуратор был добавлен в цикл настройки созданных BeanDefinition, создать для него бин:
```java
@Configuration
@PropertySource("classpath:property.properties")
public class DevConfig {
	@Bean
	public static PropertySourcesPlaceholderConfigurer configurer() {
	    return new PropertySourcesPlaceholderConfigurer();
	}
}
```

## 3. Создание кастомных FactoryBean 
FactoryBean — это generic интерфейс, которому можно делегировать процесс создания бинов типа . В те времена, когда конфигурация была исключительно в xml, разработчикам был необходим механизм с помощью которого они бы могли управлять процессом создания бинов. Именно для этого и был сделан этот интерфейс. 
Даже при использовании JavaConfig этот интерфейс не является абсолютно бесполезным, но в прикладном коде используется значительно реже, так как многие задачи проще решаются обычными `@Bean` методами и конфигурацией на Java.

```xml
<!-- На первый взгляд, тут все нормально и нет никаких проблем -->
<!-- А что если нужен еще один цвет, или вообще случайный, вот тут на помощь приходит FactoryBean -->
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd">

    <bean id="redColor" scope="prototype" class="java.awt.Color">
        <constructor-arg name="r" value="255" />
        <constructor-arg name="g" value="0" />
        <constructor-arg name="b" value="0" />
    </bean>
    
</beans>
```

Создадим фабрику для создания бинов типа Color:
```java
package com.malahov.factorybean;

import org.springframework.beans.factory.FactoryBean;
import org.springframework.stereotype.Component;

import java.awt.*;
import java.util.Random;

public class ColorFactory implements FactoryBean<Color> {
    @Override
    public Color getObject() throws Exception {
        Random random = new Random();
        Color color = new Color(random.nextInt(255), random.nextInt(255), random.nextInt(255));
        return color;
    }

    @Override 
    public Class<?> getObjectType() { return Color.class; }

    @Override
    public boolean isSingleton() { return false; }
}
```

Теперь добавим эту фабрику в xml-конфиг:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd">
	<bean id="colorFactory" class="com.malahov.temp.ColorFactory"/>
</beans>
```

Теперь создание бина типа Color.class будет делегироваться ColorFactory, у которого при каждом создании нового бина будет вызываться метод getObject.

## 4. Создание экземпляров бинов
Созданием экземпляров бинов занимается BeanFactory при этом, если нужно, делегирует это кастомным FactoryBean. Экземпляры бинов создаются на основе ранее созданных BeanDefinition.

![Создание экземпляров бинов](https://habrastorage.org/getpro/habr/post_images/5c6/9d6/853/5c69d6853d00726067868447d414e478.png)

## 5. Настройка созданных бинов
Интерфейс BeanPostProcessor позволяет вклиниться в процесс настройки ваших бинов до того, как они попадут в контейнер. Интерфейс несет в себе несколько методов.
```java
public interface BeanPostProcessor {
	Object postProcessBeforeInitialization(Object bean, String beanName) throws BeansException;
	Object postProcessAfterInitialization(Object bean, String beanName) throws BeansException;
}
```
Оба метода вызываются для каждого бина. На данном [эта](https://habr.com/ru/articles/720794/)пе экземпляр бина уже создан и идет его донастройка, соответственно:
1. Оба метода в итоге должны вернуть бин (обычно исходный bean или proxy).
   **Если какой-то BeanPostProcessor возвращает `null`, это НЕ означает, что из контекста начнут возвращаться null для всех бинов.** В стандартном Spring lifecycle цепочка post-processors для текущего этапа на этом прервётся, а контейнер продолжит с последним ненулевым объектом. Это видно в `AbstractAutowireCapableBeanFactory.applyBeanPostProcessorsBeforeInitialization/AfterInitialization`. Возвращать `null` всё равно не надо: можно случайно пропустить важные post-processors для конкретного bean;
2. Если вы хотите сделать прокси над вашим объектом, то это принято делать после вызова init метода, иначе говоря в методе `postProcessAfterInitialization`. При обычной proxy-based AOP обработке итоговый proxy часто появляется именно на этом этапе, то есть **после `@PostConstruct`**. Это имеет значение для транзакций в init методах.

![Процесс донастройки бина](https://habrastorage.org/r/w1560/getpro/habr/post_images/6b1/89c/2a3/6b189c2a39bff01734928d4d408e57de.png)

Полезной может быть [эта](https://habr.com/ru/articles/720794/) статья.

## JDK dynamic proxy и BeanPostProcessor
В некоторых задачах можно создать прокси-класс для логирования:
1. Создадим аннотацию `@Logging`, которая будет вешаться над классом, методы которого нужно логировать
   Пример:
```java
@Retention(RetentionPolicy.RUNTIME)
public @interface Logging {

}
```

Создаем кастомный BeanPostProcessor:
```java
@Slf4j
@Component
public class LoggingBeanPostProcessor implements BeanPostProcessor {
    private final Map<String, Class<?>> map = new HashMap<>(); // Мапа, в которую сохраняются классы, помеченные аннотацией Logging

    @Override
    public Object postProcessBeforeInitialization(Object bean, String beanName) throws BeansException {
        Class<?> cls = bean.getClass();
        if (cls.isAnnotationPresent(Logging.class)) {
            map.put(beanName, cls);
        }
        return bean;
    }

    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) throws BeansException {
        val cls = map.get(beanName);

        if (cls != null) {
            return Proxy.newProxyInstance(
                bean.getClass().getClassLoader(),
                bean.getClass().getInterfaces(),
                (proxy, method, args) -> {
                    val methodName = method.getName();
                    val argsAsString = Arrays.stream(args)
                        .map(Object::toString)
                        .collect(Collectors.joining(", "));

                    log.info("Start " + methodName + "(" + argsAsString + ")");
                    val retVal = method.invoke(bean, args);
                    log.info("Finish " + methodName);

                    return retVal;
                }
            );
        }

        return bean;
    }
}
```

## Proxy-механизм Spring
Многие инфраструктурные возможности Spring работают через proxy: `@Transactional`, `@Async`, `@Cacheable`, часть AOP advice, security interception и другие механизмы.

Идея состоит в том, что Spring часто возвращает не "голый" объект, а обёртку вокруг него. Внешний вызов попадает сначала в proxy, а уже затем в целевой объект. Именно в proxy может быть добавлена транзакция, логирование, кэширование или другая инфраструктурная логика.

Практически важно понимать две вещи:
1. если вызов метода идёт извне через proxy, инфраструктурная логика срабатывает;
2. если один метод класса вызывает другой метод этого же класса напрямую через `this`, вызов обходит proxy, и такие механизмы как `@Transactional`, `@Cacheable` или advice Spring AOP могут не сработать.

Это явление часто называют `self-invocation`. В качестве обходных вариантов используют:
1. вынесение логики в отдельный бин;
2. self-injection и вызов через proxy;
3. более низкоуровневые механизмы, если они действительно нужны.

## JDK proxy vs CGLIB
Spring может создавать прокси двумя основными способами:
1. JDK dynamic proxy (используется, когда есть интерфейс, проксируется именно интерфейсный);
2. CGLIB proxy (создаётся наследник класса, используется когда нужно проксировать класс без интерфейса или когда это явно выбрано).

Ограничения состоят в том, что `final` класс нельзя проксировать через наследование, а `final` метод нельзя переопределить в прокси-наследнике. Поэтому такие методы не подходят для типичного CGLIB interception.

### `final` метод: JDK dynamic proxy vs CGLIB

```java
public interface PaymentOperations { void pay(); }

@Service
public class PaymentService implements PaymentOperations {
    @Override
    @Transactional
    public final void pay() { /* ... */ }
}
```

- **JDK dynamic proxy** перехватывает вызов через `PaymentOperations` и может обернуть транзакцией даже `final` метод реализации. Он **не наследуется** от `PaymentService`.
- **CGLIB (class-based proxy)** создаёт subclass `PaymentService`. `final pay()` нельзя override, поэтому обычный Spring AOP advice, включая `@Transactional`, на этот метод не сработает.
- `final class` нельзя проксировать через CGLIB, но можно использовать JDK proxy, если он реализует нужный интерфейс.
- При CGLIB вызов `final` метода идёт в сам proxy-объект, а не в target: его поля не инициализированы, поэтому помимо пропуска advice возможен `NullPointerException`.

**Важно:** Spring Framework и Spring Boot могут иметь разные настройки proxying. Для Spring Boot обычно `spring.aop.proxy-target-class=true` по умолчанию; при `false` разрешается JDK dynamic proxy для interface-based beans. На собеседовании сначала уточнять реальную конфигурацию.

# Bean
Bean представляет собой объект, жизненным циклом которого управляет Spring container.

Обычный Java объект становится bean, если Spring создает его сам или регистрирует в контексте как управляемый компонент.

По умолчанию bean имеет scope `singleton`, то есть в рамках одного Spring context обычно существует один экземпляр такого bean.

Важно понимать:
1. singleton не означает thread safe;
2. scope сам по себе не делает объект потокобезопасным;
3. потокобезопасность определяется состоянием объекта и способом доступа к этому состоянию.

Если singleton bean хранит изменяемое состояние в полях, при параллельном доступе возможны race condition.

## Свойства
1. name - уникальный идентификатор бина;
5. initialization method - метод инициализации бина;
6. destroy method - метод уничтожения бина, который будет использоваться при уничтожении контейнера, содержащего бин;
7. autowireCandidate - является ли этот компонент кандидатом на автоматическое подключение к какому-либо другому компоненту.

## Scope
1. singleton - один единственный bean для каждого контейнера Spring IoC (используется по умолчанию).
2. prototype - создает новый экземляр бина на каждое обращение к объекту (т.е. будет иметь неограниченное количество экземпляров bean).
3. request - создается один экземпляр бина на каждый HTTP-запрос.
4. session - создается один экземпляр бина на каждую HTTP-сессию.
5. web socket - создается определенный экземпляр для определенного сокета.
6. application - создаётся один экземпляр бина на весь `ServletContext`. Похоже на singleton, но область видимости относится именно к web приложению, а не ко всему Spring container.


Важно понимать, что:
1. `prototype` не делает объект автоматически thread safe;
2. `request`, `session` и `application` работают в web контексте;
3. для `prototype` Spring управляет созданием, но обычно не управляет полным жизненным циклом после выдачи объекта;
4. если `prototype` внедрен в `singleton`, то без дополнительных механизмов singleton получит один экземпляр при создании, а не новый объект на каждый вызов.

Если нужен новый объект при каждом обращении из singleton bean, обычно используют:
1. `ObjectProvider`
2. `Provider`
3. lookup method injection

Пример с `ObjectProvider`:
```java
@Service
@RequiredArgsConstructor
public class ReportService {
    private final ObjectProvider<ExpensiveFormatter> formatterProvider;

    public String buildReport() {
        ExpensiveFormatter formatter = formatterProvider.getObject();
        return formatter.format();
    }
}
```

Такой подход нужен, потому что прямое внедрение `prototype` в `singleton` через конструктор приводит к тому, что `singleton` получит один экземпляр `prototype` в момент собственного создания.

## Жизненный цикл
1. Загрузка описаний бинов, создание графа зависимостей(между бинами);
2. Создание и запуск BeanFactoryPostProcessors;
3. Создание бинов;
4. Spring внедряет значения и зависимости в свойства бина;
5. Если бин реализует метод setBeanName() из интерфейса BeanNameAware, то ID бина передается в метод
6. Если бин реализует BeanFactoryAware, то Spring устанавливает ссылку на bean factory через setBeanFactory() из этого интерфейса;
7. Если бин реализует интерфейс ApplicationContextAware, то Spring устанавливает ссылку на ApplicationContext через setApplicationContext();
8. BeanPostProcessor это специальный интерфейс, и Spring позволяет бинам имплементировать этот интерфейс. Реализуя метод postProcessBeforeInitialization(), можно изменить экземпляр бина перед его(бина) инициализацией(установка свойств и т.п.);
9. Если определены методы обратного вызова, то Spring вызывает их. Например, это метод, аннотированный @PostConstruct или метод initMethod из аннотации @Bean;
10. Теперь бин готов к использованию. Его можно получить с помощью метода ApplicationContext#getBean();
11. После того как контекст будет закрыт(метод close() из ApplicationContext), бин уничтожается;
12. Если в бине есть метод, аннотированный @PreDestroy, то перед уничтожением вызовется этот метод; Если бин имплементирует DisposableBean, то Spring вызовет метод destroy(), чтобы очистить ресурсы или убить процессы в приложении. Если в аннотации @Bean определен метод destroyMethod, то вызовется и он.


## Способы внедрения зависимостей
Основные варианты внедрения зависимостей:
- constructor injection (обычно является предпочтительным вариантом):
  1. зависимость обязательна и видна сразу;
  2. объект нельзя создать в некорректном состоянии;
  3. проще писать тесты;
  4. проще делать поля `final`.
- setter injection (подходит, когда зависимость необязательна или должна задаваться позже);
- field injection (использовать нежелательно.):
  1. зависимость скрыта
  2. сложнее тестировать класс без Spring
  3. нельзя сделать зависимость `final`
   4. объект сложнее создавать вручную

## Статическое внедрение зависимости
Spring не внедряет зависимости напрямую в статические поля. Если требуется передать зависимость в статический контекст, обычно используют нестатический setter или отдельный управляемый бин, который инициализирует нужную структуру. Важно понимать, что такое решение считается компромиссным и обычно лучше избегать статического состояния в коде, который должен управляться Spring

# MVC (Model-View-Controller)
* Model - блок объединяет данные приложения (на практике POJO классы);
* View - блок отвечает за возвращения клиенту наполнения в виде текста или изображений.;
* Controller - включен между Model и View. Управляет процессом преобразования входящих запросов в адекватные ответы. Действует как ворота, направляющие всю поступающую информацию. Переключает поток информации из модели в представление и обратно.

# Некоторые аннотации
## ConditionalOn* (ConditionalOnProperty, ConditionalOnMissingBean и т.д.)
Создает условие бин, если выполняется условие.

## @Profile
`@Profile` позволяет включать bean или конфигурацию только для определенных окружений.

Пример:
```java
@Configuration
@Profile("prod")
public class ProdConfig {
}
```

Обычно профили используют для разделения конфигурации между `dev`, `test`, `stage`, `prod`.

Важно не превращать профили в механизм ветвления всей бизнес логики: их лучше использовать именно для конфигурации окружения.

## @Controller
Указывает, что класс является MVC controller и обрабатывает web запросы. Важно понимать, что front controller в Spring MVC представляет собой `DispatcherServlet`, а `@Controller` отмечает конкретный обработчик запросов.

## @Service
Указывает, что класс осуществляет функции сервиса. Можно указать название сервиса в параметрах.

## @Scheduled

Используется для запуска методов по расписанию (для включения нужна аннотация `@EnableScheduling` на конфиг-классе или главном классе приложения).

### Режимы запуска
* **fixedRate** — запускает задачу каждые N миллисекунд **с момента старта предыдущей**. Не ждёт завершения — если задача выполняется дольше интервала, следующий запуск всё равно стартует (в том же потоке — встанет в очередь, в разных потоках — запустится параллельно).

* **fixedDelay** — запускает задачу через N миллисекунд **после завершения предыдущей**. Гарантирует паузу между выполнениями.

```java
@Scheduled(fixedRate = 5000)       // каждые 5 сек от старта
public void fixedRateTask() { ... }

@Scheduled(fixedDelay = 5000)      // через 5 сек после завершения
public void fixedDelayTask() { ... }

@Scheduled(fixedDelay = 5000, initialDelay = 10000)  // первый запуск через 10 сек
public void withInitialDelay() { ... }
```

### Cron-выражение

```
@Scheduled(cron = "0 0 3 * * *")
                   │ │ │ │ │ │
                   │ │ │ │ │ └── день недели (0-7, 0 и 7 = воскресенье)
                   │ │ │ │ └──── месяц (1-12)
                   │ │ │ └────── день месяца (1-31)
                   │ │ └──────── час (0-23)
                   │ └────────── минута (0-59)
                   └──────────── секунда (0-59)
```

```java
@Scheduled(cron = "0 0 3 * * *")      // каждый день в 03:00
@Scheduled(cron = "0 0/30 * * * *")   // каждые 30 минут
@Scheduled(cron = "0 0 9 * * MON-FRI") // в 9:00 по будням
@Scheduled(cron = "0 0 0 1 * *")      // 1-го числа каждого месяца в полночь
```

Таймзона по умолчанию — серверная. Можно указать явно:
```java
@Scheduled(cron = "0 0 3 * * *", zone = "Europe/Moscow")
```

### Проблема: один поток на все задачи

По умолчанию Spring создаёт **один поток** для всех `@Scheduled` задач. Это значит:
- задачи выполняются строго последовательно
- если одна задача зависла — все остальные стоят и ждут

Поэтому настраивают пул потоков:
```java
@Configuration
public class SchedulerConfig implements SchedulingConfigurer {

    @Override
    public void configureTasks(ScheduledTaskRegistrar registrar) {
        registrar.setScheduler(Executors.newScheduledThreadPool(10));
    }
}
```

### Проблема: @Scheduled в кластере

Если запущено несколько инстансов приложения (K8s, несколько pod'ов): `@Scheduled` запустится **на каждом инстансе**. Для большинства задач это критично: отчёт отправится дважды, данные синхронизируются параллельно с конфликтами.

**Решения:**

1. **ShedLock** — популярная библиотека. Перед запуском задачи берёт распределённый замок в БД/Redis. Второй инстанс замок не получит — пропустит выполнение:

```java
@Scheduled(cron = "0 0 3 * * *")
@SchedulerLock(name = "syncData", lockAtMostFor = "10m", lockAtLeastFor = "1m")
public void syncData() { ... }
```
2. **Quartz Scheduler** — полноценный планировщик с кластеризацией из коробки, хранит состояние в БД.
3. **Один инстанс-планировщик** — выделить отдельный pod только для задач по расписанию (простое, но не всегда применимое решение).

## @RequestMapping
Используется для связывания с URL. 

## @RequestBody
Связывает тело HTTP-запроса с параметром метода контроллера. Обычно используется для JSON или XML payload.

## @RequestParam
Связывает query-параметр, form-параметр или часть параметров запроса с аргументом метода.

## @PathVariable
Связывает переменную из URI path с аргументом метода контроллера.

## @Qualifier
@Qualifier - используется совместно с @Autowired для уточнения данных связывания, когда возможны коллизии (например одинаковых имен\типов).

## @Scope
Указывает scope для бина.

## @Lazy
Указывает на то, что бин должен быть инициализирован лениво. Для того, чтобы бин создавался в момент обращения к нему, можно использовать `@Lazy` как на самом бине, так и в точке внедрения. Это работает не только через setter, но и через конструктор или поле:
```java
@Configuration
public class ChildConfig {
    @Bean
    @Lazy
    public Child1 child1() {
        return new Child1();
    }
}

public class Child1 {
    private String value = "2";

    @PostConstruct
    void onInit() {
        System.out.println("child1");
    }

    public void setValue(String value) {
        this.value = value;
    }
}

@RestController
@RequestMapping(value = "/api/v1/")
public class Controller {
    private final Child1 child1;

    public Controller(@Lazy final Child1 child1) {
        this.child1 = child1;
    }
}
// or
@RestController
@RequestMapping(value = "/api/v1/")
public class Controller {
    private Child1 child1;

    @Autowired
    public void setChild1(@Lazy Child1 child1) {
        this.child1 = child1;
    }

}
```

Аннотацию @Lazy надо повесить над бином и над сеттером/конструктором, в который зависимость внедряется.


## @ConfigurationProperties
`@ConfigurationProperties` используется для привязки группы настроек к типизированному Java объекту.

Это удобнее, чем большое количество `@Value`, когда настроек много или они вложенные.

Пример:

```java
@ConfigurationProperties(prefix = "client.payment")
public class PaymentClientProperties {
    private String baseUrl;
    private int connectTimeoutMs;
    private int readTimeoutMs;

    public String getBaseUrl() {
        return baseUrl;
    }

    public void setBaseUrl(String baseUrl) {
        this.baseUrl = baseUrl;
    }

    public int getConnectTimeoutMs() {
        return connectTimeoutMs;
    }

    public void setConnectTimeoutMs(int connectTimeoutMs) {
        this.connectTimeoutMs = connectTimeoutMs;
    }

    public int getReadTimeoutMs() {
        return readTimeoutMs;
    }

    public void setReadTimeoutMs(int readTimeoutMs) {
        this.readTimeoutMs = readTimeoutMs;
    }
}
```

Пример конфигурации:

```yaml
client:
  payment:
    base-url: https://payment.local
    connect-timeout-ms: 1000
    read-timeout-ms: 3000
```

Преимущества `@ConfigurationProperties`:
1. типобезопасность
2. удобная группировка настроек
3. лучше читается
4. проще валидировать конфигурацию


# Циклические зависимости
Если вы используете преимущественно внедрение через конструктор, можно создать неразрешимый сценарий циклической зависимости.
Например: Класс A требует экземпляр класса B через внедрение на основе конструктора, а класс B требует экземпляр класса A через внедрение на основе конструктора. Если сконфигурировать бины классов A и B на внедрение друг в друга, IoC-контейнер Spring обнаружит эту циклическую ссылку во время выполнения и сгенерирует исключение BeanCurrentlyInCreationException.

Одним из возможных решений является редактирование исходного кода некоторых классов, чтобы конфигурирование осуществлялось с помощью сеттеров, а не конструкторов. Еще один вариант, использование аннотации @Lazy:
```java
@Service
public class AService {
    private final BService service;

    @Autowired
    public AService(@Lazy BService service) {
        this.service = service;
    }

    public String get() {
        return String.valueOf(service.hashCode());
    }
}

@Service
public class BService {
    private final AService service;

    @Autowired
    public BService(@Lazy AService service) {
        this.service = service;
    }

    public String get() {
        return String.valueOf(service.hashCode());
    }
}
```

Отдельно стоит помнить про self-injection. Иногда бин внедряет ссылку на самого себя, чтобы вызвать собственный метод через Spring proxy, а не напрямую через `this`. Это может понадобиться, например, для `@Transactional`, `@Cacheable` или `@Async`.

```java
@Service
@RequiredArgsConstructor
public class PaymentService {
    @Lazy
    @Autowired
    private PaymentService self;

    public void process() {
        self.saveInNewTransaction();
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void saveInNewTransaction() {
        // ...
    }
}
```

Такой подход рабочий, но с архитектурной точки зрения часто предпочтительнее вынести транзакционную или кэшируемую операцию в отдельный бин.

# @Component vs @Service vs @Repository vs @Controller
Они все служат для обозначения класса как бин:
1. @Component - общий stereotype для кандидата на создание bean;
2. @Service - класс содержит бизнес-логику и вызывает методы на уровне хранилища. Ничем не отличается от классов с @Component;
3. @Repository - указывает, что класс выполняет роль хранилища (объект доступа к DAO). При этом отлавливает определенные исключения персистентности и пробрасывает их как одно непроверенное исключение Spring Framework. Для этого Spring оборачивает эти классы в прокси, и в контекст должен быть добавлен класс PersistenceExceptionTranslationPostProcessor;
4. @Controller - указывает, что класс выполняет роль контроллера MVC. Диспетчер сервлетов просматривает такие классы для поиска @RequestMapping;
   4.1. @RestController
   Автоматически добавляются аннотации @Controller, а так же @ResponseBody (позволяет отправлять Object в ответе) применяется ко всем методам;

С точки зрения регистрации bean все эти аннотации являются stereotype annotation.

Но семантика важна:
1. `@Controller` и `@RestController` участвуют в web слое
2. `@Repository` участвует в persistence слое и может включать translation исключений
3. `@Service` обозначает бизнес слой
4. `@Component` представляет собой общий вариант, когда более точная роль не подходит

То есть разница нужна не только для красоты, но и для читаемости архитектуры.

# Как работать с Redis в Spring
Общие понятия Redis разобраны отдельно: [Redis](https://github.com/darmoise/backend-wiki/wiki/Redis). 

Основные элементы Spring Data Redis:
1. `StringRedisTemplate` используется для работы со строковыми ключами и значениями;
2. `RedisTemplate<K, V>` используется для типизированной работы с Redis и требует явной настройки сериализации;
3. `@RedisHash` описывает объект, который Spring Data Redis хранит как Redis hash;
4. `@Id` отмечает поле, которое становится частью ключа;
5. `@Indexed` добавляет индекс для поиска по полю, но такие индексы нужно воспринимать как Redis-специфичный механизм, а не как аналог SQL-индексов.

# Кэширование в Spring
## @Cacheable
1. value/cacheNames - имя (имена) кэшей, в которых хранятся результаты вызова методов;
2. key - выражение в SpEL (Spring Expression Language) для динамического вычисления ключа;
3. conditional - выражение в SpEL для условия кэширования.

## @CacheEvict
Проблема кэша в том, что он не может быть бесконечным. Аннотация позволяет удалить одно или несколько (все) значений. allEntries = true говорит о том, что нужно полностью очистить кэш.

## @CachePut
Позволяет обновлять содержание кэша во время выполнения метода. Отличие этой аннотации от @Cachable в том, что @CachePut сначала запустит метод, а потом поместит его результаты в кэш.

# AOP

Основная идея — выделение сквозной функциональности (логирование, безопасность, транзакции), которая повторяется во многих местах, в отдельный модуль. Вместо того чтобы писать `log.info(...)` в каждом методе описывается один Aspect, и он применяется автоматически.

Под капотом Spring создаёт **прокси** вокруг бина и перехватывает вызовы методов.

## Термины
* **Join point** — точка в коде, где можно внедрить функциональность. В Spring AOP это всегда **вызов метода**;
* **Pointcut** — фильтр: какие именно join point'ы нас интересуют. Описывается через выражение;
* **Advice** — что делать в выбранных точках. Тип advice определяет момент выполнения:

| Тип | Когда выполняется |
|---|---|
| `@Before` | перед вызовом метода |
| `@After` | после вызова (всегда, как finally) |
| `@AfterReturning` | после успешного возврата значения |
| `@AfterThrowing` | если метод выбросил исключение |
| `@Around` | обёртка вокруг метода — полный контроль |

На один Pointcut можно повесить несколько Advice разного типа.

* **Aspect** — класс, в котором собраны Pointcut и Advice.

## Синтаксис Pointcut-выражений
```
execution(модификатор? возвращаемый_тип пакет.класс.метод(аргументы))

*  — любой один элемент
.. — любое количество элементов
```

```java
/*
 * `*`  — любой один элемент;
 * `..` — любое количество элементов
 */
// все методы в пакете service
execution(* com.example.service.*.*(..))

// все public методы любых классов
execution(public * *(..))

// методы начинающиеся на "get"
execution(* get*(..))

// все методы класса UserService
execution(* com.example.service.UserService.*(..))

// методы с аннотацией @Loggable
@annotation(com.example.annotation.Loggable)
```

## Примеры
### @Before — логирование входа в метод

```java
@Aspect
@Component
public class LoggingAspect {

    private static final Logger log = LoggerFactory.getLogger(LoggingAspect.class);

    // Pointcut: все методы во всех классах пакета service
    @Before("execution(* com.example.service.*.*(..))")
    public void logBefore(JoinPoint joinPoint) {
        log.info("Вызов метода: {} с аргументами: {}",
            joinPoint.getSignature().getName(),
            joinPoint.getArgs());
    }
}
```

### @AfterReturning — логирование результата
```java
@AfterReturning(
    pointcut = "execution(* com.example.service.*.*(..))",
    returning = "result"          // имя параметра должно совпадать
)
public void logAfterReturning(JoinPoint joinPoint, Object result) {
    log.info("Метод {} вернул: {}", joinPoint.getSignature().getName(), result);
}
```

### @AfterThrowing — перехват исключений
```java
@AfterThrowing(
    pointcut = "execution(* com.example.service.*.*(..))",
    throwing = "ex"
)
public void logException(JoinPoint joinPoint, Exception ex) {
    log.error("Метод {} выбросил исключение: {}",
        joinPoint.getSignature().getName(), ex.getMessage());
}
```

### @Around — полный контроль (самый мощный)
```java
@Around("execution(* com.example.service.*.*(..))")
public Object measureTime(ProceedingJoinPoint joinPoint) throws Throwable {
    long start = System.currentTimeMillis();

    Object result;
    try {
        result = joinPoint.proceed();   // вызываем оригинальный метод
                                        // без этой строки метод НЕ выполнится
    } finally {
        long duration = System.currentTimeMillis() - start;
        log.info("Метод {} выполнился за {} мс",
            joinPoint.getSignature().getName(), duration);
    }

    return result;
}
```

Как мы видим, в `@Around` нужно вызывать `joinPoint.proceed()`: если не вызвать — оригинальный метод будет пропущен (так работает `@Transactional` под капотом).

### Порядок нескольких аспектов: `@Order` и `@Around`
Если на метод повешено несколько `@Around`, они работают как **вложенные вызовы**, а не как несколько независимых вызовов метода. `@Order(1)` имеет более высокий приоритет, чем `@Order(2)`; на входе первый аспект выполняется первым, на выходе — последним.

```java
@Aspect
@Component
@Order(1)
class LoggingAspect {
    @Around("execution(* PaymentService.pay(..))")
    public Object log(ProceedingJoinPoint pjp) throws Throwable {
        System.out.println("Logging BEFORE");
        try {
            return pjp.proceed();
        } finally {
            System.out.println("Logging AFTER");
        }
    }
}

@Aspect
@Component
@Order(2)
class MetricsAspect {
    @Around("execution(* PaymentService.pay(..))")
    public Object metrics(ProceedingJoinPoint pjp) throws Throwable {
        System.out.println("Metrics BEFORE");
        try {
            return pjp.proceed();
        } finally {
            System.out.println("Metrics AFTER");
        }
    }
}
```

Для `pay()`, который выводит `PAYMENT`, результат:

```text
Logging BEFORE
Metrics BEFORE
PAYMENT
Metrics AFTER
Logging AFTER
```

Аналогия: `logging(() -> metrics(() -> pay()))`. На входе порядок прямой, на выходе обратный: по сути обычный call stack.

**Production-нюанс:** расположение metrics-аспекта относительно `TransactionInterceptor` влияет на измеряемую latency. Если metrics advice находится снаружи транзакционного, он измеряет также время на begin/commit/rollback; если внутри — может не захватывать commit. Порядок транзакционного advisor можно конфигурировать, поэтому не стоит думать, что пользовательский `@Order` всегда даёт один и тот же результат без проверки реальной advisor chain. По умолчанию order транзакционного advisor равен `Ordered.LOWEST_PRECEDENCE` (настраивается через `@EnableTransactionManagement(order = …)`), поэтому аспекты с `@Order(1)` и `@Order(2)` обычно оборачивают транзакцию снаружи и включают в измерение время begin/commit.

При комбинации `@Async` + `@Transactional` важно учитывать **границу потока** и **порядок advisors**. В типичном JDBC/JPA приложении транзакция привязана к текущему thread, а `@Async` переносит выполнение в `TaskExecutor` и не наследует транзакцию caller. Подробный пример — `Spring-Data.md`, раздел «`@Async` + `@Transactional`: где заканчивается транзакция».

### Кастомная аннотация + AOP
Часто удобнее вешать аннотацию на нужный метод, а не описывать пакет в pointcut:

```java
// 1. Создаём аннотацию
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Loggable {}

// 2. Вешаем на метод
@Service
public class UserService {
    @Loggable
    public User findById(Long id) { ... }
}

// 3. Aspect реагирует на аннотацию
@Aspect
@Component
public class LoggingAspect {
    @Before("@annotation(com.example.annotation.Loggable)")
    public void log(JoinPoint jp) {
        log.info("Вызван метод: {}", jp.getSignature().getName());
    }
}
```

## Ограничения Spring AOP
- Работает только через **прокси**, таким образом self-invocation не перехватывается. Если метод внутри того же класса вызывает другой метод с аспектом — аспект не сработает (та же проблема что у `@Transactional`).
- На практике в Spring AOP обычно ориентируются на **public** методы, вызываемые через proxy. Вызовы private методов и self-invocation стандартный proxy-based AOP не перехватывает.
- Для более глубокого перехвата (private методы, конструкторы, field access и т.д.) — нужен AspectJ с байткод-инструментацией.

# Feature Flags (feature toggle)
Условие в коде, которое позволяет включать или выключать функциональность без деплоя (условие читается из конфига, БД или Redis).
```java
if (featureFlags.isEnabled("new-checkout")) {
    return newCheckoutService.process(order);   // новый код
} else {
    return oldCheckoutService.process(order);   // старый код
}
```

## Зачем нужны
- **Безопасный релиз** — код задеплоен, но выключен. Включается когда готово, выключается если что-то пошло не так — без отката деплоя.
- **Canary release** — включить фичу для 5% пользователей, проверить метрики, раскатить на всех.
- **A/B тестирование** — группа А видит старый UI, группа Б — новый.
- **Trunk-based development** — все коммитят в `main`, незаконченный код скрыт за флагом. Нет долгоживущих feature-веток.
- **Ops toggle** — аварийный выключатель. Например, отключить тяжёлый поиск при высокой нагрузке.

## Типы флагов
| Тип | Назначение | Время жизни |
|---|---|---|
| Release toggle | Скрывает незаконченную фичу | Временный, удаляется после раскатки |
| Ops toggle | Аварийный выключатель | Долгоживущий |
| Experiment toggle | A/B тест | До принятия решения |
| Permission toggle | Фича только для определённых ролей | Долгоживущий |

## Реализации в Spring Boot
### Простой вариант — через `@Value`
Минус: нужен рестарт приложения чтобы изменить значение.

```java
@Service
public class CheckoutService {
    @Value("${features.new-checkout:false}")   // false — дефолт если не задано
    private boolean newCheckoutEnabled;

    public OrderResult process(Order order) {
        if (newCheckoutEnabled) {
            return newCheckoutService.process(order);
        }
        return oldCheckoutService.process(order);
    }
}
```

### Динамический вариант — через Redis
Можно менять без рестарта (флаг читается при каждом вызове).

```java
@Service
@RequiredArgsConstructor
public class FeatureFlagService {

    private final StringRedisTemplate redis;

    public boolean isEnabled(String flagName) {
        String value = redis.opsForValue().get("feature:" + flagName);
        return "true".equals(value);
    }
}
```

### Через Unleash (open-source, self-hosted)
Полноценный сервис управления флагами. Поддерживает стратегии: по userId, по проценту трафика, по окружению.

```java
@Service
@RequiredArgsConstructor
public class CheckoutService {

    private final Unleash unleash;

    public OrderResult process(Order order, String userId) {
        UnleashContext context = UnleashContext.builder()
            .userId(userId)
            .build();

        if (unleash.isEnabled("new-checkout", context)) {
            return newCheckoutService.process(order);
        }
        return oldCheckoutService.process(order);
    }
}
```

Аналоги: **LaunchDarkly** (SaaS, платный), **Flagsmith** (open-source).

## Главная проблема — технический долг
Флаги необходимо удалять после раскатки. Накопившиеся старые флаги превращаются в мёртвый код. Хорошая практика — заводить задачу на удаление флага сразу при его создании.

# Практические уточнения по Spring lifecycle и auto-configuration
## Auto-configuration и пользовательские bean-ы
Spring Boot auto-configuration обычно применяется после регистрации пользовательских конфигураций приложения. Поэтому starter может объявить дефолтный bean через `@ConditionalOnMissingBean`, а пользовательский bean из приложения будет иметь приоритет.

Пример:

```java
@Bean
@ConditionalOnMissingBean(ExternalClient.class)
public ExternalClient externalClient(WebClient.Builder builder,
                                     ExternalClientProperties properties) {
    return new DefaultExternalClient(
        builder.baseUrl(properties.getBaseUrl()).build()
    );
}
```

Если приложение уже объявило свой `ExternalClient`, условие не выполнится и starter не создаст дефолтную реализацию.

## Порядок auto-configuration
Если одна auto-configuration зависит от другой, порядок нужно указывать явно.

Для Spring Boot 3:

```java
@AutoConfiguration(after = WebClientAutoConfiguration.class)
public class MyClientAutoConfiguration {
}
```

Для старого стиля:
```java
@AutoConfigureAfter(WebClientAutoConfiguration.class)
public class MyClientAutoConfiguration {
}
```

Это не управляет порядком создания всех bean-ов напрямую. Это управляет порядком применения auto-configuration classes, что важно для условий и регистрации bean definitions.

## `AutoConfiguration.imports`, `@Import` и `@ComponentScan`
Для полноценного Spring Boot starter-а auto-configuration нужно регистрировать через файл:

```text
META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

Внутри файла перечисляются классы auto-configuration:

```text
com.company.client.MyClientAutoConfiguration
```

`@Import` является рабочим ручным механизмом. Его удобно использовать внутри auto-configuration для разбиения конфигурации на части:

```java
@AutoConfiguration
@Import({
    MyClientWebClientConfiguration.class,
    MyClientMetricsConfiguration.class,
    MyClientResilienceConfiguration.class
})
@EnableConfigurationProperties(MyClientProperties.class)
public class MyClientAutoConfiguration {
}
```

Но если сервис должен вручную писать:

```java
@SpringBootApplication
@Import(MyClientConfiguration.class)
public class OrderApplication {
}
```

то это уже ближе к shared library, а не к полноценному starter-у.

`@ComponentScan` внутри starter-а обычно плохая идея. Auto-configuration classes не должны быть целью component scan. Иначе можно случайно подтянуть лишние bean-ы, усложнить условия подключения и получить неожиданные конфликты.

## BeanFactoryPostProcessor и BeanPostProcessor
`BeanFactoryPostProcessor` и `BeanPostProcessor` работают на разных этапах lifecycle.

`BeanFactoryPostProcessor` вызывается после чтения конфигураций и создания `BeanDefinition`, но до создания объектов bean-ов. На этом этапе можно менять metadata будущего bean-а:

```java
public class CustomBeanFactoryPostProcessor implements BeanFactoryPostProcessor {

    @Override
    public void postProcessBeanFactory(ConfigurableListableBeanFactory beanFactory) {
        BeanDefinition beanDefinition = beanFactory.getBeanDefinition("externalClient");
        beanDefinition.setLazyInit(true);
        beanDefinition.setScope(BeanDefinition.SCOPE_SINGLETON);
        beanDefinition.getPropertyValues().add("url", "https://api.example.com");
    }
}
```

`BeanPostProcessor` вызывается уже для реального объекта bean-а: до и после initialization callbacks. На этом этапе можно проверить аннотации, изменить состояние объекта или вернуть proxy вместо оригинала.

```java
public class MetricsBeanPostProcessor implements BeanPostProcessor {

    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        if (bean.getClass().isAnnotationPresent(Monitored.class)) {
            return createProxy(bean);
        }
        return bean;
    }
}
```

Практическая формулировка:

```text
BeanFactoryPostProcessor работает с BeanDefinition.
BeanPostProcessor работает с объектом bean-а.
```

AOP в Spring концептуально ближе к `BeanPostProcessor`: Spring создает bean, понимает, что ему нужен advice, и возвращает proxy.

### `@PostConstruct` + `@Transactional`: транзакция не гарантируется

```java
@Service
class PaymentService {
    @PostConstruct
    void init() { initializePayments(); }

    @Transactional
    public void initializePayments() { /* SQL */ }
}
```

Здесь работают сразу две причины. Во-первых, `this.initializePayments()` является self-invocation и обходит proxy. Во-вторых, `@PostConstruct` обрабатывается до завершения создания AOP proxy (proxy обычно появляется в `postProcessAfterInitialization`). **Нельзя рассчитывать на транзакцию метода `initializePayments()`**. Нужно вынести SQL в отдельный Spring bean и запускать его после инициализации контекста, например через `ApplicationRunner` или `ApplicationReadyEvent`. Отдельно продумать readiness/startup, идемпотентность запуска на нескольких репликах Kubernetes и миграции (для схемы лучше Flyway/Liquibase).

## `@Configuration` full mode и lite mode
`@Configuration` в full mode проксируется через CGLIB. Это нужно, чтобы inter-bean method calls проходили через Spring context.

```java
@Configuration
public class AppConfig {

    @Bean
    public ServiceA serviceA() {
        return new ServiceA(serviceB());
    }

    @Bean
    public ServiceB serviceB() {
        return new ServiceB();
    }
}
```

Вызов `serviceB()` внутри `serviceA()` выглядит как обычный Java-вызов, но Spring перехватывает его и возвращает singleton `ServiceB` из context.

Если заменить `@Configuration` на `@Component`, `@Bean`-методы могут быть зарегистрированы, но класс будет работать в lite mode. Внутренний вызов `serviceB()` станет обычным Java-вызовом и может создать новый объект, не тот singleton, который лежит в context.

Если используется:

```java
@Configuration(proxyBeanMethods = false)
public class AppConfig {
}
```

то поведение тоже ближе к lite mode. Это нормально, если `@Bean`-методы независимы. Если зависимость нужна, лучше передавать ее параметром:

```java
@Configuration(proxyBeanMethods = false)
public class AppConfig {

    @Bean
    public ServiceA serviceA(ServiceB serviceB) {
        return new ServiceA(serviceB);
    }

    @Bean
    public ServiceB serviceB() {
        return new ServiceB();
    }
}
```

## Request scope внутри singleton
Если singleton зависит от request-scoped bean-а, Spring обычно внедряет не сам request object, а scoped proxy.

```java
@Component
@RequestScope
public class RequestContext {
    private String userId;
    private String traceId;
}
```

```java
@Service
public class OrderService {

    private final RequestContext requestContext;

    public OrderService(RequestContext requestContext) {
        this.requestContext = requestContext;
    }
}
```

В поле singleton-а попадает proxy. Во время конкретного HTTP request proxy достает актуальный `RequestContext` из request scope.

Альтернатива:

```java
@Service
public class OrderService {

    private final ObjectProvider<RequestContext> requestContextProvider;

    public OrderService(ObjectProvider<RequestContext> requestContextProvider) {
        this.requestContextProvider = requestContextProvider;
    }

    public void createOrder() {
        RequestContext requestContext = requestContextProvider.getObject();
    }
}
```

Важное ограничение: request scope не работает автоматически в `@Async`, scheduler-ах и Kafka listener-ах. Там нет обычного HTTP request context.

## Prototype внутри singleton
Если prototype bean внедрен в singleton напрямую, он не будет новым на каждый вызов метода. Он создастся один раз при создании singleton-а.

Наглядно: если у prototype-бина есть поле `final UUID id = UUID.randomUUID()` и он внедрён через конструктор в singleton `PaymentService`, то три вызова `process()` выведут один и тот же `id`. Prototype означает новый экземпляр при каждом обращении к контейнеру, а не при каждом вызове метода уже полученного объекта.

```java
@Component @Scope("prototype")
class RequestProcessor { final UUID id = UUID.randomUUID(); }

@Service
@RequiredArgsConstructor
class PaymentService {
    private final RequestProcessor processor;
    void process() { System.out.println(processor.id); }
}
```

Тот же случай в общем виде:

```java
@Service
public class ReportService {

    private final ReportBuilder reportBuilder;

    public ReportService(ReportBuilder reportBuilder) {
        this.reportBuilder = reportBuilder;
    }
}
```

Чтобы получать новый prototype каждый раз, используют `ObjectProvider` или `@Lookup`.

```java
@Service
public class ReportService {

    private final ObjectProvider<ReportBuilder> reportBuilderProvider;

    public Report buildReport(List<String> rows) {
        ReportBuilder reportBuilder = reportBuilderProvider.getObject();
        rows.forEach(reportBuilder::addRow);
        return reportBuilder.build();
    }
}
```

Spring не вызывает destroy-callbacks (`@PreDestroy`) для выданных prototype-бинов, освобождение ресурсов нужно продумать отдельно.

## `@EventListener` и `@TransactionalEventListener`
`@EventListener` обрабатывает событие как обычный application event. Если событие опубликовано внутри транзакционного метода, listener может выполниться до commit транзакции.

```java
@Component
public class InvoiceEventListener {

    @EventListener
    public void handle(InvoiceCreatedEvent event) {
        // может выполниться до commit той транзакции, где событие опубликовано
    }
}
```

`@TransactionalEventListener` привязывает обработку события к фазе транзакции.

```java
@Component
public class InvoiceTransactionalEventListener {

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void handleAfterCommit(InvoiceCreatedEvent event) {
        // выполнится только после успешного commit
    }
}
```

Практический смысл: если нужно реагировать только на успешно сохраненное состояние, используют `AFTER_COMMIT`.

Но это не замена outbox для надежной интеграции с Kafka или внешней системой. Если приложение упало после commit, но до отправки события во внешний broker, событие может потеряться. Для надежной публикации используют transactional outbox.

### `BEFORE_COMMIT` vs `AFTER_COMMIT` и `REQUIRES_NEW`

```java
@TransactionalEventListener(phase = TransactionPhase.BEFORE_COMMIT)
public void before(OrderCreatedEvent event) {
    auditRepository.save(new AuditEvent());
}
```

`BEFORE_COMMIT` вызывается во время commit processing, пока **исходная транзакция ещё активна**. Сам listener может не иметь `@Transactional`, но синхронно выполняется в transactional context. Если здесь вылетит `RuntimeException`, exception прервёт commit и исходная транзакция (`Order`) откатится. Отсутствие `@Transactional` на listener ≠ отсутствие текущей транзакции.

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void after(OrderCreatedEvent event) {
    auditRepository.save(new AuditEvent());
}
```

`AFTER_COMMIT`: исходный commit **уже выполнен**, но transactional resources ещё могут быть привязаны к потоку до cleanup. Поэтому код доступа к данным с `REQUIRED` «участвует» в уже завершённой транзакции: SQL может выполниться, но следующего commit не будет (поведение Spring до 6.1). Начиная с Spring Framework 6.1 `@Transactional` с `REQUIRED` на таком listener отклоняется при старте контекста. Для новой записи в БД нужна отдельная физическая транзакция: `@Transactional(propagation = REQUIRES_NEW)` (при вызове через Spring proxy). Это не обеспечивает reliable delivery: при crash между commit и обработкой in-memory listener событие потеряется. Если требуется гарантия отправки в Kafka, используют Transactional Outbox + worker/retry/idempotency. Самая частая ловушка: вызов репозитория (`REQUIRED` по умолчанию) внутри `AFTER_COMMIT` listener без `@Transactional` на самом listener тоже не будет закоммичен; проверка Spring 6.1 смотрит только на `@Transactional` listener-метода или его класса (`findMergedAnnotation`), а не на вызываемые внутри репозитории, поэтому ошибки при старте в этом случае нет.

**Сравнение:**
- `BEFORE_COMMIT` → можно откатить текущую транзакцию, если listener бросит ошибку.
- `AFTER_COMMIT` → уже нельзя отменить исходный commit; для новых изменений нужна отдельная транзакция.

**Нюанс:** sync/async event multicaster и реальный порядок обработки важно учитывать отдельно; здесь приведён обычный синхронный listener для Spring thread-bound транзакций.

## Circular dependency
Циклическая зависимость вида:

```text
AService -> BService -> AService
```

обычно указывает на плохие границы ответственности. При constructor injection такой граф часто не соберется.

Технические обходы существуют:
1. `@Lazy`;
2. `ObjectProvider`;
3. setter injection.

Но для бизнес-логики правильнее сначала пересмотреть дизайн:
1. вынести общую логику в третий сервис;
2. разделить ответственность;
3. заменить обратный вызов на domain event;
4. выделить более узкий interface;
5. убрать двустороннее знание сервисов друг о друге.

# Обработка ошибок REST API и Problem Details
Единый формат ошибок нужен для того, чтобы клиенты (frontend, другие сервисы) разбирали отказы одним кодом, а не угадывали структуру по каждому контроллеру. Стандартный формат описывает RFC 7807 «Problem Details for HTTP APIs», который заменён RFC 9457 в июле 2023 (сверить с документацией: https://www.rfc-editor.org/rfc/rfc9457). Медиатип ответа: `application/problem+json`.

Стандартные поля тела:
1. `type`: URI, идентифицирующий вид проблемы (по умолчанию `about:blank`);
2. `title`: краткое название вида проблемы, не меняющееся от случая к случаю;
3. `status`: HTTP статус;
4. `detail`: описание конкретного случая, понятное клиенту;
5. `instance`: URI конкретного вхождения проблемы (например путь запроса).

Помимо них допускаются расширения (extension members): дополнительные поля, например `errors` или `traceId`. Коды ответов и их семантика описаны в API.md, раздел «HTTP коды».

## @RestControllerAdvice и @ExceptionHandler
`@ExceptionHandler` помечает метод, который превращает исключение в ответ. Внутри одного контроллера он действует только для него. `@RestControllerAdvice` (комбинация `@ControllerAdvice` и `@ResponseBody`) применяет обработчики глобально ко всем контроллерам, что и даёт единый формат.

Порядок разрешения: выбирается обработчик с наиболее специфичным типом исключения (ближайший по иерархии). Обработчик внутри контроллера имеет приоритет над глобальным. Если два метода одного класса объявлены на один и тот же тип исключения, Spring при инициализации резолвера бросает `IllegalStateException` («Ambiguous @ExceptionHandler method mapped for ...»). Несколько advice-классов упорядочиваются через `@Order`.

## ProblemDetail в Spring 6
В Spring Framework 6 (Spring Boot 3) появился класс `ProblemDetail`, который представляет собой модель тела RFC 7807/9457. Основные элементы:
1. `ProblemDetail.forStatusAndDetail(HttpStatus, String)` (фабрика); `forStatus(...)` без detail;
2. `setType(URI)`, `setTitle(String)`, `setInstance(URI)`;
3. `setProperty(String, Object)`: расширение, которое при сериализации через Jackson попадает на верхний уровень JSON, а не во вложенный объект (сверить с документацией);
4. `ErrorResponse` (интерфейс) и `ErrorResponseException` (готовая реализация): исключение, которое само знает свой статус и `ProblemDetail`, поэтому не требует отдельного обработчика (тело `problem+json` формируется, только если зарегистрирован `ResponseEntityExceptionHandler`: собственный advice или `spring.mvc.problemdetails.enabled`; иначе стандартный резолвер выставит только статус, а тело будет стандартным для `/error`, сверить с документацией);
5. `ResponseEntityExceptionHandler`: базовый класс advice, который обрабатывает стандартные исключения Spring MVC (неверный метод, тип контента, `MethodArgumentNotValidException` и другие) и формирует для них `ProblemDetail`.

Для стандартных ошибок MVC без собственного advice включается свойство `spring.mvc.problemdetails.enabled=true` (сверить имя свойства и версию по Spring Boot reference). При включении Boot регистрирует `ResponseEntityExceptionHandler`, и стандартные отказы возвращаются как `application/problem+json`. Если свой advice уже наследует `ResponseEntityExceptionHandler`, дополнительно включать свойство не нужно.

## Расширение ProblemDetail и ошибки валидации
Доменные ошибки и ошибки валидации удобно описывать в одном advice, наследующем `ResponseEntityExceptionHandler`.

```java
@RestControllerAdvice
class ApiExceptionHandler extends ResponseEntityExceptionHandler {

    @ExceptionHandler(OrderNotFoundException.class)
    ProblemDetail handleNotFound(OrderNotFoundException ex) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
            HttpStatus.NOT_FOUND, "Заказ не найден: " + ex.getOrderId());
        pd.setTitle("Order not found");
        pd.setType(URI.create("https://api.example.com/problems/order-not-found"));
        pd.setProperty("orderId", ex.getOrderId());
        return pd;
    }

    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex, HttpHeaders headers,
            HttpStatusCode status, WebRequest request) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
            HttpStatus.BAD_REQUEST, "Запрос содержит некорректные поля");
        pd.setTitle("Validation failed");
        pd.setProperty("errors", ex.getBindingResult().getFieldErrors().stream()
            .map(e -> Map.of("field", e.getField(), "message", String.valueOf(e.getDefaultMessage())))
            .toList());
        return ResponseEntity.badRequest().body(pd);
    }
}
```

Результат для невалидного запроса (расширение `errors` лежит рядом со стандартными полями):

```json
{
  "type": "about:blank",
  "title": "Validation failed",
  "status": 400,
  "detail": "Запрос содержит некорректные поля",
  "instance": "/orders",
  "errors": [{"field": "amount", "message": "must be positive"}]
}
```

Сигнатуру переопределяемого метода (`HttpStatusCode` вместо `HttpStatus` в Spring 6) и точный состав полей ответа сверить с документацией используемой версии.

Что не раскрывать клиенту: stack trace, текст SQL и сообщения драйвера, имена внутренних классов, таблиц и хостов. В `detail` попадает только то, что клиент может использовать для исправления запроса. Подробности пишутся в лог, а клиенту при необходимости отдаётся идентификатор корреляции (`traceId`) для поиска записи.

## Типичные ошибки обработки исключений
1. Ответ со статусом 200 и телом ошибки: клиенты, кеши и мониторинг ориентируются на статус, поэтому такая ошибка невидима для алертов по доле 5xx и 4xx;
2. Разные форматы ошибок в разных контроллерах (локальные `@ExceptionHandler` рядом с глобальным advice): клиенту приходится поддерживать несколько парсеров;
3. `detail` с внутренними данными (SQL, stack trace, имя класса): утечка информации об устройстве системы;
4. Общий `@ExceptionHandler(Exception.class)` без логирования: ошибка превращается в аккуратный 500, а причина нигде не фиксируется, и расследование инцидента невозможно;
5. Один статус для всего (всегда 400 или всегда 500): теряется различие между ошибкой клиента (4xx, повтор бессмыслен) и ошибкой сервера (5xx, повтор может помочь), от которого зависит retry на стороне клиента.

# API-First, SDD и OpenAPI Generator
Контракт (спецификация API) пишется и согласуется до реализации, а код сервера и клиентов получается из него генерацией. Это снимает расхождение между документацией и кодом и позволяет потребителям и поставщику работать параллельно.

## Термины: API-First, contract-first, spec-driven
1. API-First: API рассматривается как продукт, первым артефактом становится спецификация (OpenAPI для REST, AsyncAPI для событий, Protobuf для gRPC), реализация вторична;
2. contract-first (design-first): то же самое, акцент на том, что контракт утверждается до кода, в противовес code-first, где спека выводится из аннотаций (springdoc);
3. SDD (spec-driven development): разработка, в которой спецификация является источником истины для кода, тестов и документации; расшифровку аббревиатуры в конкретной команде стоит уточнять, встречается также и в смысле разработки по спецификациям, которые пишет и ИИ;
4. code-first быстрее на старте, но контракт меняется неявно вместе с кодом, и breaking change легко пропустить на ревью.

## Процесс работы с контрактом
1. Спецификация живёт в отдельном репозитории или отдельном модуле (например `*-api`), у неё свой релизный цикл и версия артефакта;
2. Изменение контракта идёт через merge request и ревью потребителей, а не только автора сервиса;
3. В CI запускаются линтер спеки (например Spectral) и проверка совместимости (openapi-diff или аналог, сверить с документацией);
4. Из спеки генерируются серверные интерфейсы и модели, клиентские библиотеки публикуются как артефакты для потребителей;
5. Реализация подключается к сгенерированному интерфейсу, поэтому отклонение от контракта ломает компиляцию.

## Обратная совместимость и версионирование
Обратно совместимые изменения: добавление необязательного поля в ответ, нового эндпоинта, нового необязательного параметра запроса.

Ломающие изменения (breaking change): удаление или переименование поля, смена типа, ужесточение валидации, превращение необязательного поля в обязательное, удаление значения или добавление нового значения enum в ответе (старые клиенты могут упасть на неизвестном значении), смена семантики статуса.

Подходы к версиям: версия в пути (`/v1/`), в заголовке или медиатипе; параллельная поддержка двух версий на период миграции; пометка `deprecated: true` в спеке и срок вывода из эксплуатации. Принцип устойчивого клиента (tolerant reader): клиент игнорирует неизвестные поля, поэтому добавление полей безопасно.

## openapi-generator-maven-plugin для Spring
Плагин `org.openapitools:openapi-generator-maven-plugin` подключается к фазе `generate-sources`. Типичная конфигурация для серверной части:
```xml
<plugin>
  <groupId>org.openapitools</groupId>
  <artifactId>openapi-generator-maven-plugin</artifactId>
  <executions>
    <execution>
      <goals><goal>generate</goal></goals>
      <configuration>
        <inputSpec>${project.basedir}/src/main/resources/openapi.yaml</inputSpec>
        <generatorName>spring</generatorName>
        <apiPackage>com.example.api</apiPackage>
        <modelPackage>com.example.api.model</modelPackage>
        <configOptions>
          <interfaceOnly>true</interfaceOnly>
          <useSpringBoot3>true</useSpringBoot3>
          <useJakartaEe>true</useJakartaEe>
          <skipDefaultInterface>true</skipDefaultInterface>
          <useTags>true</useTags>
        </configOptions>
      </configuration>
    </execution>
  </executions>
</plugin>
```
Имена опций и их умолчания меняются между версиями генератора (сверить с документацией: https://openapi-generator.tech/docs/generators/spring).

Основные опции:
1. `interfaceOnly`: генерируются только интерфейсы с аннотациями `@RequestMapping`, `@Valid` и модели; контроллер пишется вручную и реализует интерфейс;
2. `delegatePattern`: генерируются интерфейс, контроллер и интерфейс-делегат `XxxApiDelegate`; реализуется только делегат, а аннотации и маршрутизация остаются в сгенерированном контроллере;
3. `useSpringBoot3` и `useJakartaEe`: пакеты `jakarta.*` вместо `javax.*`, аннотации под Spring Boot 3 (без них сгенерированный код не скомпилируется на Boot 3);
4. `skipDefaultInterface`: не генерировать default-методы, возвращающие 501, чтобы забытый метод ловился компилятором;
5. `useTags`: группировка интерфейсов по тегам спеки, одно API на тег;
6. `generateSupportingFiles=false` и `openapiNullable`: убрать лишние файлы и управлять обёрткой `JsonNullable` для nullable-полей.

Сгенерированный код попадает в `target/generated-sources/openapi` и не коммитится в репозиторий. Плагин добавляет эту папку в source roots сам, IDE нужно подхватить её через import Maven-проекта.

## interfaceOnly против delegatePattern
1. `interfaceOnly`: меньше слоёв, контроллер виден в коде, на нём удобно вешать `@PreAuthorize`, обработку и дополнительные аннотации; расхождения с контрактом ловит компилятор;
2. `delegatePattern`: сгенерированный контроллер можно не трогать и не ревьюить, бизнес-код полностью отделён от веб-слоя; минус в лишнем уровне косвенности и в том, что доступ к `HttpServletRequest` и заголовкам идёт через методы делегата;
3. Выбор фиксируется в команде один раз, смешивать два режима в одном сервисе не стоит.

## Клиенты из спецификации
Тот же плагин выдаёт клиент и модели двумя путями. С `generatorName=java` доступны библиотеки `feign` (чистый OpenFeign с `@RequestLine`), `native`, `resttemplate`, `webclient`, `restclient`. С `generatorName=spring` и `library=spring-cloud` генерируются интерфейсы с `@FeignClient`, а с `library=spring-http-interface` интерфейсы для `@HttpExchange`. Список доступных библиотек зависит от версии генератора (сверить с документацией). Правила использования:
1. Клиент оформляется отдельным артефактом версии контракта, сервис-потребитель подключает его зависимостью;
2. Таймауты, ретраи, circuit breaker и авторизация настраиваются в конфигурации потребителя, а не правкой сгенерированного кода;
3. Сгенерированные модели не протекают в доменный слой: на границе делается маппинг (MapStruct) в доменные объекты.

## Валидация из спецификации
Ограничения схемы (`required`, `minLength`, `maxLength`, `pattern`, `minimum`, `maximum`, `format: email`) превращаются в аннотации Bean Validation (`@NotNull`, `@Size`, `@Pattern`, `@Min`, `@Email`) на моделях. Они срабатывают при `@Valid` на параметре запроса, а нарушения обрабатываются единым `@RestControllerAdvice` (см. раздел про Problem Details). Валидация в спеке защищает только границу: бизнес-инварианты (достаточно ли средств, не превышен ли лимит) проверяются в сервисе.

## Типичные проблемы генерации
1. nullable: различие между «поле отсутствует», «поле равно null» и «значение задано» требует `JsonNullable`, иначе PATCH-запросы теряют семантику; опция `openapiNullable` и версия генератора влияют на результат;
2. `oneOf` и `discriminator`: генерация полиморфных моделей зависит от версии, иногда выдаёт неудобные обёртки или пустые классы; проверяется явными тестами сериализации и десериализации;
3. enum: добавление значения ломает старого клиента с жёстким enum; в ответах клиент должен обрабатывать неизвестное значение, сервер при добавлении значения согласует это с потребителями;
4. Имена: коллизии имён схем, `allOf` с наследованием, спецсимволы в именах превращаются в странные классы; выручает явное `title` и расширения `x-`;
5. Кастомные шаблоны Mustache (`templateDirectory`): позволяют добавить аннотации или поменять код, но привязывают к версии генератора и усложняют обновление; сначала искать опцию конфигурации, шаблон считать последним средством;
6. Обновление версии плагина меняет сгенерированный код: апгрейд делается отдельным изменением с прогоном тестов.

## GraphQL Codegen кратко
Для GraphQL схема `.graphqls` является аналогом OpenAPI, а генерация типов и клиентов делается GraphQL Codegen (на стороне TypeScript, а для Java есть плагины под Maven, сверить с документацией выбранного плагина). Принцип тот же: схема источник истины, код генерируется на сборке.

## Как ревьюить код на соответствие спецификации
1. Смотреть сначала diff спеки: нет ли breaking change, описаны ли ошибки (4xx, 5xx с Problem Details), примеры, `operationId`, `deprecated`;
2. Убедиться, что реализация не добавляет поведения за пределами контракта (лишние поля, другие статусы, неописанные заголовки);
3. Проверить, что коды ответов в коде совпадают с описанными в спеке для каждого сценария;
4. Проверить идемпотентность изменяющих эндпоинтов: описан ли `Idempotency-Key` и как ведёт себя повтор;
5. Убедиться, что сгенерированный код не правится руками и не закоммичен.

## Контрактные тесты и проверки в CI
1. Проверка спеки: линтер (Spectral), валидность по схеме OpenAPI, проверка совместимости с прошлой версией (openapi-diff, сверить с документацией);
2. Spring Cloud Contract: контракты (Groovy/YAML) хранятся у провайдера и генерируют тесты провайдера и stub-ы для потребителя; контракт может писать потребитель (CDC, через PR в репозиторий провайдера) или сам провайдер;
3. Pact: контракт пишет потребитель (consumer-driven), поставщик проверяет его через verification, контракты публикуются в брокер Pact; подходит при множестве потребителей с разными ожиданиями;
4. Тест поставщика против спеки: сравнение реальных ответов с OpenAPI-схемой (например валидатор запросов и ответов на MockMvc), это ловит дрейф между кодом и спекой;
5. Для Kafka аналогом служат схемы (Avro или Protobuf в Schema Registry) с проверкой совместимости при регистрации.

## Что сказать на собеседовании про API-First
1. Спецификация первична: контракт ревьюится и версионируется отдельно, код сервера и клиентов генерируется, расхождение ломает сборку;
2. Различие `interfaceOnly` и `delegatePattern` и выбор между ними с обоснованием;
3. Обратная совместимость: что считается breaking change, tolerant reader, deprecated и срок вывода, проверка совместимости в CI;
4. Опыт проблем генератора: nullable, oneOf, enum, обновление версии плагина как отдельное изменение;
5. Контрактные тесты: когда Spring Cloud Contract, когда Pact, и что они не заменяют интеграционные тесты.

# Maven: многомодульные проекты, профили и генерация кода
Maven описывает сборку декларативно: проект (POM), жизненный цикл из фаз и плагины, привязанные к фазам. Для многомодульных сервисов важны наследование, управление версиями зависимостей и порядок сборки.

## Parent POM и modules
1. Parent POM с `<packaging>pom</packaging>` задаёт общие версии, плагины и свойства, дочерние модули наследуют их через `<parent>`;
2. Агрегатор перечисляет `<modules>`; один POM может быть и parent, и агрегатором, но это разные роли (наследование и сборка вместе, не одно и то же);
3. Типичная структура сервиса: `*-api` (спека и сгенерированный контракт), `*-domain` или `*-core`, `*-persistence`, `*-app` (Spring Boot, запускаемый jar), иногда `*-client`;
4. Spring Boot parent можно подключить как `spring-boot-starter-parent` или через BOM, если собственный parent уже занят.

## dependencyManagement и dependencies
1. `dependencyManagement` только задаёт версии и исключения, зависимость в проект не добавляет;
2. `dependencies` реально подключает артефакт к модулю; версию он берёт из `dependencyManagement`, если она там указана;
3. Правило: версии в parent, использование в модулях без версии, это единая точка обновления;
4. Ближайшее объявление в дереве побеждает (nearest definition), а не наибольшая версия; на это нужно опираться при разборе конфликтов.

## BOM и import scope
BOM (Bill of Materials) это POM только с `dependencyManagement`, выравнивающий версии семейства библиотек: `spring-boot-dependencies`, `spring-cloud-dependencies`, `testcontainers-bom`. Подключается так:
```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.cloud</groupId>
      <artifactId>spring-cloud-dependencies</artifactId>
      <version>${spring-cloud.version}</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
```
Версия Spring Cloud выбирается под версию Spring Boot по таблице совместимости релизных train (сверить с документацией). Собственная запись в `dependencyManagement` текущего POM (и унаследованная от parent) всегда приоритетнее импортированного BOM, порядок значения не имеет. Правило «побеждает первое объявление» действует только между несколькими импортированными BOM.

Если `spring-boot-dependencies` подключён через import вместо `spring-boot-starter-parent`, переопределение версий через свойства (например `<jackson-bom.version>`) не работает, нет готового `pluginManagement`, а execution `repackage` у `spring-boot-maven-plugin` нужно объявлять явно.

## pluginManagement
Аналог `dependencyManagement` для плагинов: версии и конфигурация плагинов в parent, модули подключают плагин без версии. Привязку плагина к фазе и целям нужно всё равно объявлять в `<build><plugins>` модуля, иначе плагин в сборке не участвует (кроме тех, что уже привязаны жизненным циклом по умолчанию).

## Profiles
Профиль меняет часть POM при выполнении условия. Активация:
1. Явная: `-P integration`;
2. По свойству: `<activation><property><name>env</name><value>ci</value></property></activation>`;
3. По JDK, ОС, наличию файла;
4. `activeByDefault`: отключается при включении любого другого профиля, поэтому ненадёжен, лучше явная активация.

Типичные применения: профиль `integration-test` с запуском failsafe и Testcontainers, профиль CI с проверкой качества, профиль генерации клиентов. Профили в Maven не то же самое, что `spring.profiles`: первые влияют на сборку, вторые на конфигурацию в рантайме. Свойства (`<properties>`) можно переопределять профилем и командной строкой `-Dkey=value`; ресурсная фильтрация (`<filtering>true</filtering>`) подставляет `${...}` в файлы ресурсов. Секреты в профилях и `settings.xml` в репозиторий не кладутся.

## Surefire и failsafe
1. `maven-surefire-plugin` запускает unit-тесты в фазе `test` (классы `*Test`, `Test*`, `*Tests`);
2. `maven-failsafe-plugin` запускает интеграционные тесты (классы `*IT`, `IT*`, `*ITCase`) в фазах `integration-test` и `verify`;
3. Две фазы у failsafe нужны для того, чтобы после падения теста выполнился `post-integration-test` (остановка окружения), а проверка результата происходила в `verify`: цели `integration-test` и `verify` должны быть привязаны обе;
4. Результат: `mvn test` быстрый и без Docker, `mvn verify` запускает Testcontainers; интеграционные тесты можно спрятать за профилем;
5. Если тесты с Testcontainers называются `*Test`, их запустит surefire, и разделения не будет: важно имя класса или явная конфигурация `includes`.

## Жизненный цикл и фазы
Основные фазы цикла `default`: `validate`, `initialize`, `generate-sources`, `process-sources`, `generate-resources`, `process-resources`, `compile`, `process-classes`, `generate-test-sources`, `process-test-sources`, `generate-test-resources`, `process-test-resources`, `test-compile`, `process-test-classes`, `test`, `prepare-package`, `package`, `pre-integration-test`, `integration-test`, `post-integration-test`, `verify`, `install`, `deploy`. Запуск фазы выполняет все предыдущие. Отдельно существуют циклы `clean` и `site`. Цель плагина можно вызвать напрямую (`mvn dependency:tree`), и она не зависит от фаз. Генерация кода из спеки привязана к `generate-sources`, поэтому `mvn compile` её уже включает, а `mvn clean` стирает `target` вместе со сгенерированным кодом.

## Reactor и выбор модулей
Reactor строит граф зависимостей между модулями и собирает их в нужном порядке. Полезные ключи:
1. `-pl module-a,module-b`: собрать только указанные модули;
2. `-am` (also-make): плюс модули, от которых они зависят;
3. `-amd` (also-make-dependents): плюс зависящие от них;
4. `-rf :module`: продолжить с модуля после падения;
5. `-T 1C`: параллельная сборка по ядрам (модули и тесты должны быть потокобезопасны по портам, файлам и контейнерам);
6. `-DskipTests` компилирует тесты, но не запускает их, а `-Dmaven.test.skip=true` пропускает и компиляцию.

## Генерация кода и build-helper
OpenAPI Generator и protobuf-плагин работают в `generate-sources`, а MapStruct и Lombok это annotation processors, они выполняются внутри `javac` в фазе `compile` (результат попадает в `target/generated-sources/annotations`). Если генератор пишет не в стандартную папку, `build-helper-maven-plugin` с целью `add-source` добавляет её в source roots. Процессоры (Lombok, MapStruct, `lombok-mapstruct-binding`) задаются в `maven-compiler-plugin` через `annotationProcessorPaths`; без `lombok-mapstruct-binding` MapStruct не видит геттеры и сеттеры, созданные Lombok, и появляются предупреждения `Unmapped target properties` и пустые маппинги, а при явных `@Mapping` ошибки `Unknown property`. Для Java 17 в компиляторе указывается `<release>17</release>`.

## Версии модулей: revision и flatten
Единая версия всех модулей задаётся свойством `${revision}` в parent: `<version>${revision}</version>` во всех POM, значение переопределяется в CI (`-Drevision=1.4.0`). Чтобы установленные или опубликованные POM содержали подставленную версию, а не `${revision}`, подключается `flatten-maven-plugin` (`flattenMode=resolveCiFriendliesOnly`, сверить с документацией). Без него потребители артефакта получают нераскрытое свойство.

## Воспроизводимость сборки
1. Фиксировать версии плагинов (`maven-enforcer-plugin` с правилом `requirePluginVersions`);
2. Не использовать `SNAPSHOT` и диапазоны версий в релизах;
3. Зафиксировать версию Maven через Maven Wrapper (`mvnw`) и JDK через toolchains или образ CI;
4. Для воспроизводимых артефактов задавать `project.build.outputTimestamp` (сверить с документацией);
5. Команда `mvn verify` должна давать одинаковый результат локально и в CI. Настройки репозитория (Nexus, зеркало) выносятся в `settings.xml` и не зашиваются в POM.

## Дерево зависимостей и конфликты
1. `mvn dependency:tree -Dincludes=groupId:artifactId` показывает, откуда пришла версия; режим `-Dverbose` показывает отвергнутые версии (поведение зависит от версии плагина, сверить с документацией);
2. Транзитивный конфликт решается через `dependencyManagement` (закрепить версию) или `<exclusions>` (убрать нежелательную транзитивную зависимость);
3. `maven-enforcer-plugin` с правилами `dependencyConvergence` и `requireUpperBoundDeps` падает при расхождении версий в графе, а `banDuplicatePomDependencyVersions` ловит дубли объявлений зависимости внутри одного POM;
4. `dependency:analyze` находит объявленные, но неиспользуемые зависимости и используемые, но необъявленные;
5. Типичная причина `NoSuchMethodError` и `ClassNotFoundException` в рантайме: в classpath оказалась не та версия транзитивной библиотеки, лечится выравниванием через BOM.

## Что сказать на собеседовании про Maven
1. Parent POM, `dependencyManagement` и BOM с import scope как единая точка управления версиями; различие объявления версии и подключения зависимости;
2. Surefire для unit-тестов в `test`, failsafe для интеграционных в `verify`, Testcontainers только в IT и под профилем;
3. Фазы жизненного цикла: генерация OpenAPI в `generate-sources`, запуск фазы выполняет все предыдущие;
4. Reactor: `-pl`, `-am`, `-rf`, чем это помогает в большом проекте и CI;
5. Диагностика конфликтов: `dependency:tree`, enforcer, выравнивание через BOM, причина `NoSuchMethodError`.

# Источники
1. https://spring-projects.ru/guides/lessons/lesson-2/
2. https://habr.com/ru/articles/222579/
3. https://github.com/Shell26/Java-Developer/blob/master/spring.md#%D0%9E%D1%81%D0%BE%D0%B1%D0%B5%D0%BD%D0%BD%D0%BE%D1%81%D1%82%D0%B8-%D0%B8-%D0%BF%D1%80%D0%B5%D0%B8%D0%BC%D1%83%D1%89%D0%B5%D1%81%D1%82%D0%B2%D0%B0-spring-framework
4. https://javarush.com/quests/lectures/questspring.level06.lecture22
5. https://www.baeldung.com/hibernate-identifiers
6. https://javarush.com/quests/lectures/questhibernate.level13.lecture02
7. https://habr.com/ru/articles/674882/
8. https://medium.com/@kirill.sereda/%D1%82%D1%80%D0%B0%D0%BD%D0%B7%D0%B0%D0%BA%D1%86%D0%B8%D0%B8-%D0%B2-spring-framework-a7ec509df6d2
9. https://habr.com/ru/companies/otus/articles/764244/
10. https://habr.com/ru/companies/jugru/articles/218203/
11. https://habr.com/ru/companies/otus/articles/529692/