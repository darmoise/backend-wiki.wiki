# Термины
Термин | Объяснение простыми словами | Пример использования
-- | -- | --
GA (General Availability) | финальная версия фичи, доступна без флагов | record Point(int x, int y) {} (GA с Java 16)
Preview | временная фича, включается через --enable-preview, может измениться | switch как выражение (Java 12–13 preview)
Incubator | экспериментальный API в отдельном модуле, для обратной связи | jdk.incubator.vector.Vector
Record | класс-контейнер для данных с автогенерацией конструктора, геттеров и toString | record User(String name, int age) {}
Pattern Matching | упрощённая проверка типа с «распаковкой» объекта | if (obj instanceof String s) { s.length(); }
Sealed classes | ограничение, кто может наследовать базовый класс/интерфейс | sealed interface Shape permits Circle, Square {}
Virtual Threads | лёгкие потоки JVM, можно создавать миллионы | Thread.startVirtualThread(() -> handle(req));
Structured Concurrency | управление группой задач как единым целым: общий таймаут/ошибка | try (var scope = new StructuredTaskScope.ShutdownOnFailure()) { ... }
Scoped Values | альтернатива ThreadLocal, безопасно передаёт данные в virtual threads | ScopedValue<String> USER = ScopedValue.newInstance();
Text Blocks | многострочные строки с """ для SQL/JSON/XML | String q = """SELECT * FROM users WHERE id=1""";
Switch expressions | switch может возвращать значение, меньше бойлерплейта | int len = switch(day) { case MONDAY -> 6; default -> 0; };
Helpful NullPointerException | в NPE сообщение указывает, что именно было null | Exception: Cannot invoke "User.getName()" because "user" is null
Sequenced Collections | новые интерфейсы коллекций с порядком (first, last, reversed) | list.getFirst(), map.reversed()
Stream Gatherers | расширения стримов: скользящие окна, группировки и т.д. | stream.gather(Gatherers.windowFixed(3))
Class-File API | API для анализа .class файлов без сторонних либ | ClassFile.of().parse(bytes)
Compact Object Headers | экономия памяти: меньше overhead на объект | включается экспериментально в Java 24
Generational ZGC / Shenandoah | низкопаузные GC с разделением объектов по поколениям | -XX:+UseZGC или -XX:+UseShenandoahGC
KEM API / KDF API | современные крипто API для обмена ключами и derivation | KeyEncapsulation.generateKeyPair()
UTF-8 по умолчанию | все операции ввода-вывода текста используют UTF-8 | Files.readString(path) всегда UTF-8
Simple Web Server | встроенный http-сервер для разработки/тестов | jwebserver в консоли

# История изменений
## Java 8 (2014, LTS)
* лямбды и ссылки на методы — позволили писать компактнее:
  ```java
  list.forEach(s -> System.out.println(s));
  ```

  до этого нужно было писать анонимные классы;
* streams api — декларативная работа с коллекциями: фильтрация, маппинг, агрегации;
* optional — замена `null` для возвращаемых значений;
* completablefuture — удобный способ писать асинхронный код без колбэков;
* новая date/time api (`java.time`) — нормальный api вместо ужасного `date/calendar`.

**Итог:** java стала современной, можно писать более функционально и параллельно.

## Java 9 (2017)
* модульная система (jpms) — делим проект на модули, явные зависимости, лучше инкапсуляция;
* jshell — repl для экспериментов прямо в консоли;
* новый http-клиент (пока preview) с поддержкой http/2;
* компактные строки — уменьшение памяти для строк, если они ascii;
* jlink — сборка минимальной jre с только нужными модулями.

**Итог:** возможность строить модульные приложения и быстро тестировать идеи.

## Java 10 (2018)
* `var` для локальных переменных:
  ```java
  var list = new ArrayList<String>();
  ```

  тип выводится автоматически, меньше бойлерплейта;
* оптимизации запуска (cds) и поддержка контейнеров (docker).

**Итог:** код стал короче, запуск быстрее.

## Java 11 (2018, LTS)
* новый стандартный http-клиент (`java.net.http`) — асинхронный, с поддержкой http/2 и websocket;
* запуск single-file программ: `java Hello.java` без компиляции;
* tls 1.3 — более современная и безопасная криптография;
* java flight recorder — профилирование производительности встроено в jdk;
* удалены устаревшие java ee и corba.

**Итог:** стандартные средства для сетевого кода и анализа производительности.

## Java 12 (2019)
* switch выражения (preview) — можно писать как выражение с возвращаемым значением:
  ```java
  int numLetters = switch (day) {
      case MONDAY, FRIDAY, SUNDAY -> 6;
      default -> throw new IllegalArgumentException();
  };
  ```
* новый gc shenandoah (экспериментальный).

**Итог:** удобнее писать switch, появляются альтернативы gc.

## Java 13 (2019)
* text blocks (preview) — многострочные строки:
  ```java
  String json = """
    {
      "name": "Bob"
    }
    """;
  ```
* улучшения zgc и cds.

**Итог:** проще писать sql/json/xml прямо в коде.

## Java 14 (2020)
* switch expressions (ga) — окончательно в языке;
* records (preview) — компактный способ объявить класс-dto:
  ```java
  record Point(int x, int y) {}
  ```
* pattern matching для `instanceof` (preview):
  ```java
  if (obj instanceof String s) {
      System.out.println(s.toLowerCase());
  }
  ```
* helpful NPE — теперь NPE показывает конкретно, что null.

**Итог:** меньше шаблонного кода, легче дебажить.

## Java 15 (2020)
* text blocks (ga);
* sealed classes (preview) — можно ограничить наследование:
  ```java
  sealed interface Shape permits Circle, Square {}
  ```
* zgc/shenandoah — production (готовы для продакшена).

**Итог:** контроль над иерархиями классов, стабильные низкопаузные gc.

## Java 16 (2021)
* records (ga) и pattern matching для `instanceof` (ga);
* sealed classes (2nd preview);
* инкапсуляция внутренних api — доступ к `sun.*` почти полностью закрыт.

**Итог:** можно уверенно использовать records, код становится чище.

## Java 17 (2021, LTS)
* sealed classes (ga);
* pattern matching для switch (preview);
* новые генераторы случайных чисел с разными алгоритмами;
* полная инкапсуляция внутренних api.

**Итог:** язык стал богаче, плюс долгосрочная lts-версия.

## Java 18 (2022)
* utf-8 по умолчанию (больше нет проблем с кодировками);
* simple web server — лёгкий встроенный сервер для статики и тестов;
* pattern matching для switch (2nd preview).

**Итог:** меньше проблем с кодировкой, удобно для локальной разработки и прототипов.

## Java 19 (2022)
* virtual threads (preview) — «лёгкие» потоки (как корутины), можно запускать тысячи потоков без overhead;
* structured concurrency (incubator) — удобная работа с группами задач;
* record patterns (preview) — деструктуризация record прямо в switch/if.

**Итог:** огромный шаг для конкурентного кода.

## Java 20 (2023)
* virtual threads (2nd preview);
* scoped values (incubator) — безопасный способ передавать контекст в потоки вместо threadlocal;
* продолжение работы над record patterns и structured concurrency.

**Итог:** инструменты для многопоточности становятся более зрелыми.

## Java 21 (2023, LTS)
* virtual threads (ga) — теперь официально часть языка;
* record patterns (ga) и pattern matching для switch (ga);
* sequenced collections — новый интерфейс для коллекций, где есть порядок (`first`, `last`, `reversed`);
* string templates (preview) — безопасные строковые шаблоны вместо конкатенации;
* scoped values и structured concurrency (preview);
* generational zgc — улучшенный gc.

**Итог:** java получила современную конкурентность и удобные коллекции.

## Java 22 (2024)
* string templates (2nd preview);
* statements before super(...) (preview) — можно писать код до вызова конструктора родителя;
* stream gatherers (preview) — расширения стримов, например, для группировки/скользящих окон;
* class-file api (preview) — работа с .class файлами.

**Итог:** язык становится гибче, стримы мощнее.

## Java 23 (2024)
* примитивные типы в паттернах и switch (preview);
* flexible constructor bodies (preview) — более свободный синтаксис конструкторов;
* module import declarations (preview);
* stream gatherers (2nd preview);
* javadoc теперь поддерживает markdown;
* generational zgc — по умолчанию.

**Итог:** улучшения языка и документации, gc по умолчанию быстрый.

## Java 24 (2025)
* stream gatherers (ga) — новые возможности в стримах официально;
* примитивные паттерны (2nd preview);
* simple source files и instance main (preview) — ещё упрощение запуска программ;
* синхронизация virtual threads без pinning — лучше производительность;
* generational shenandoah (experimental) и compact object headers — экономия памяти;
* новые крипто-api (kdf, постквантовые алгоритмы);
* class-file api (ga);
* удалён порт для 32-бит windows.

**Итог:** стримы и конкурентность ещё сильнее, память эффективнее, безопасность современнее.
