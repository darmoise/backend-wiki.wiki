# UPDATE.md — дополнения к Backend Wiki

**Источник:** архив `wiki.zip` (58 Markdown-файлов). Номера строк относятся **к файлам в этом архиве**, а не к возможной более свежей версии GitHub Wiki. Если строки уже сдвинулись — ориентироваться по указанным заголовкам и якорным фразам.

**Задача:** не переписывать заметки целиком, а устранить технические неточности и добавить недостающую связь между JVM memory, Linux, Kubernetes и production troubleshooting. Текст ниже можно переносить прямо в соответствующие `.md` файлы. Исходные файлы не изменены.

## 1. `JVM.md` — уточнить Direct Memory vs Native Memory

**Строки 63–80**, разделы `## Off-heap memory` и `### Direct memory`.

**Действие:** заменить описание этих двух подразделов до заголовка `#### Отличия от on-heap memory` следующим текстом. Сейчас фраза «буфер не живёт в Heap» неточна: Java-объект живёт в heap, а данные direct buffer — вне него. Кроме того, Direct Memory — не синоним всей Native Memory.

**Текст для вставки:**

````markdown
## Off-heap memory
Off-heap — память вне Java Heap. Не всё, что находится вне Heap, является Direct Memory. Часть этой памяти выделяется и учитывается самой JVM, часть — JDK/native libraries и сторонними библиотеками.

**Native Memory** — широкое понятие, куда входят thread stacks, Metaspace, JIT Code Cache, внутренние структуры GC/JVM, а также native allocations библиотек и direct buffers.

**Direct Memory** — один из способов работы с памятью вне Heap, чаще всего через `ByteBuffer.allocateDirect()` и связанные API. То есть **Direct Memory является частью Native Memory, но не наоборот**.

### Direct memory
```java
ByteBuffer heapBuffer = ByteBuffer.allocate(1024);
ByteBuffer directBuffer = ByteBuffer.allocateDirect(1024);
```

В первом случае данные буфера находятся в Java Heap. Во втором сам Java-объект `DirectByteBuffer` находится в Heap, а основной блок данных — в native/off-heap memory. Именно из-за этого можно иметь небольшой used heap и при этом большое потребление памяти Java-процессом.

**Зачем нужен direct buffer:** при некоторых I/O операциях нативный код может обращаться к данным без промежуточного копирования из heap в native buffer. Это может улучшать throughput и снижать копирование, но не гарантирует zero-copy для любого вызова. Создание direct buffer обычно дороже создания обычного heap buffer.

**Жизненный цикл:** GC не сканирует содержимое native allocation как обычный Java heap, но Java-обёртка всё равно находится под контролем GC. В обычной реализации HotSpot освобождение памяти direct buffer связано с недостижимостью Java-объекта и механизмом `Cleaner`. Если обёртка продолжает удерживаться, native allocation тоже может удерживаться. Сторонние библиотеки, например Netty, могут использовать собственные memory pools и reference counting — там нужно отдельно проверять `release()` и метрики allocator'а.

Лимит `-XX:MaxDirectMemorySize` относится к определённым direct buffer allocations, **но не ограничивает всю native memory Java-процесса**. Реальное значение и поведение лучше проверять для конкретного JDK и используемого allocator'а; считать `-Xmx + MaxDirectMemorySize` верхней границей RSS нельзя.

**Важное различие ошибок:**
1. `OutOfMemoryError: Cannot reserve ... bytes of direct buffer memory` — JVM не удалось зарезервировать direct buffer, например из-за лимита или отсутствия ресурсов;
2. `OutOfMemoryError: Java heap space` — проблема с Java Heap;
3. `OOMKilled` / exit code 137 в Kubernetes — процесс был убит извне, например из-за memory cgroup limit. Heap при этом может быть свободен.

Итого: **Direct Memory — off-heap, но off-heap/native memory не ограничивается direct buffers**.
````

**Дополнительно:** в существующей таблице после этого подраздела (строки 82–89) уточнить строку «Управление памятью»: для direct buffers часто используется Java wrapper + Cleaner, для native libraries — свой lifecycle, для Netty — allocator/reference counting. Не надо писать, что любой DirectByteBuffer обязательно требует ручного `free()`.

---

## 2. `JVM.md` — исправить формулировку про утечки вне Heap

**Строки 1228–1229**, `### Off-Heap / JNI`.

**Действие:** заменить текущий абзац: сейчас он смешивает direct buffers, JNI и Netty в один механизм и связывает любую native leak только с `Direct buffer memory`.

**Текст для вставки:**

````markdown
### Off-Heap / JNI
Утечки бывают не только в Java Heap. Память могут удерживать direct buffers, JNI/native libraries, memory pools, Metaspace и другие структуры. Но механизмы управления у них разные: обычный `DirectByteBuffer` связан с Java wrapper и `Cleaner`, Netty может использовать reference counting, JNI/C/C++ код — собственные `malloc/free` или `mmap/munmap`.

При native memory leak мы не обязаны получить Java `OutOfMemoryError: Direct buffer memory`. Процесс может продолжать работать с почти пустым Heap, но RSS будет расти, пока контейнер не получит `OOMKilled`.

**Главное:** `Heap не растёт` не означает `память процесса не растёт`, а `NMT не растёт` не означает `native memory не растёт`.
````

---

## 3. `JVM-(Memory-Leak).md` — самое важное дополнение: NMT ≠ вся Native Memory

**После строки 245**, сразу после абзаца `Практический вывод: если ошибка связана...` в разделе про `VM.native_memory`.

**Действие:** добавить отдельный подраздел. Это ключевая ловушка в нашем интервью: процесс/контейнер потребляет больше памяти, а NMT не показывает роста.

**Текст для вставки:**

````markdown
### Почему Native Memory Tracking может не показывать утечку

**Ключевой момент: `NMT summary.diff не растёт` НЕ означает `Native Memory не растёт`.**

Native Memory Tracking (NMT) — механизм HotSpot, отслеживающий определённые внутренние allocations самой JVM. Это **не универсальный профилировщик всего процесса** и не полноценный счётчик RSS. NMT не обязан учитывать allocations сторонних native libraries, JNI-кода и некоторые allocations библиотек JDK.

Например, Java-сервис вызывает C/C++ библиотеку через JNI. Библиотека выделяет память через `malloc()`, но по ошибке не освобождает её. Возможный сценарий:

1. Java Heap после GC держится около 400 MB;
2. количество platform threads стабильно;
3. `VM.native_memory summary.diff` почти не меняется;
4. `VmRSS`/`Rss` Java-процесса растёт с 800 MB до 1.8 GB;
5. контейнер достигает memory limit и получает `OOMKilled`.

Это **не противоречие**. Источник роста может находиться за пределами покрытия NMT. Кроме того, `reserved`/`committed` в NMT не равны resident memory (RSS), а `committed` NMT включает в том числе память Java Heap, учтённую JVM.

#### Как смотреть реальную память: три разных уровня

**1. Container / cgroup memory.** Отвечает на вопрос: сколько памяти учитывается в лимите контейнера. Для cgroup v2:

```bash
cat /sys/fs/cgroup/memory.current
cat /sys/fs/cgroup/memory.max
cat /sys/fs/cgroup/memory.events
cat /sys/fs/cgroup/memory.stat | grep -E '^(anon|file|shmem|kernel|slab|sock) '
```

- `memory.current` — текущее потребление памяти cgroup;
- `memory.max` — лимит;
- `memory.events` — в том числе счётчики `oom` и `oom_kill`;
- `memory.stat anon` — anonymous memory, куда может попадать память Java Heap и native malloc;
- `memory.stat file` — file cache, в том числе tmpfs/shared memory;
- `memory.stat slab`, `sock`, `kernel` — другие категории памяти, учитываемые cgroup.

Важно: `shmem` является детализацией/подмножеством некоторых счётчиков, а не независимым слагаемым к `file`; **нельзя просто сложить все поля `memory.stat`**. Для cgroup v1 пути и названия файлов другие.

В Kubernetes сначала проверяем конкретный контейнер, а не весь Pod:

```bash
kubectl describe pod <pod> -n <namespace>
kubectl top pod <pod> -n <namespace> --containers
kubectl logs <pod> -n <namespace> -c <container> --previous
```

`kubectl top` полезен для тренда, но его memory metric не равна буквально RSS Java-процесса. Sidecar обычно находится в отдельном контейнере, а дополнительный процесс может работать и внутри того же контейнера.

**2. Process RSS/PSS.** Отвечает на вопрос: растёт ли реально resident memory самого Java-процесса (а не только cgroup/page cache).

```bash
PID=<java-pid>
ps -p "$PID" -o pid,comm,rss,vsz
cat /proc/$PID/status | grep -E 'VmRSS|VmSize|RssAnon|RssFile|RssShmem'
cat /proc/$PID/smaps_rollup | grep -E '^(Rss|Pss|Private_Clean|Private_Dirty|Shared_Clean|Shared_Dirty):'
pmap -x "$PID" | tail -n 5
```

- **RSS** — resident memory процесса, включая shared pages (поэтому RSS разных процессов нельзя просто складывать без двойного счёта);
- **PSS** — proportional set size, shared pages распределяются между процессами;
- **Private_Dirty / Private_Clean** — помогают увидеть приватную память процесса;
- **VIRT/VmSize** — размер виртуального адресного пространства, не означает, что столько физической RAM занято.

`/proc/<pid>/smaps_rollup` даёт суммарную картину, а `/proc/<pid>/smaps` и `pmap -x` — детализацию по mappings. По одному имени mapping нельзя всегда точно определить Java Heap, direct buffers или конкретную native library. Некоторые команды требуют доступа к `/proc` и прав на чтение чужого процесса.

**3. JVM-level memory.** Отвечает на вопрос: что JVM видит со своей стороны.

```bash
# NMT нужно включить при старте: -XX:NativeMemoryTracking=summary
jcmd <pid> VM.native_memory summary scale=MB
jcmd <pid> VM.native_memory baseline
# Повторить через некоторое время:
jcmd <pid> VM.native_memory summary.diff scale=MB

# Дополнительная проверка конфигурации JVM:
jcmd <pid> VM.flags
jcmd <pid> VM.command_line
```

Параллельно смотрим `jvm.memory.used` по heap/non-heap, количество threads, class loading, Direct Buffer Pool metrics (`BufferPoolMXBean`) и, при использовании Netty, allocator metrics.

#### Как читать комбинации метрик

| Что растёт | NMT | Вероятное направление |
|---|---|---|
| `memory.current` растёт, а RSS Java-процесса стабилен | любой | page cache/tmpfs/kernel memory либо другой процесс; смотрим `memory.stat` |
| RSS Java-процесса растёт, Heap растёт | любой | Java heap leak, unbounded cache, queue; GC logs/heap dump |
| RSS Java-процесса растёт, Heap стабилен, NMT растёт | растёт | JVM-tracked native memory: Class/Thread/Code/GC/Internal и другие категории |
| RSS Java-процесса растёт, Heap стабилен, NMT стабилен | стабилен | JNI/third-party native allocations, JDK allocations вне NMT, allocator retention/fragmentation; уточняем Direct Buffer Pool и native profiling |
| RSS и NMT стабильны, `memory.current` растёт | стабилен | проблема может быть вовсе не в Java-процессе; cgroup file/cache/kernel или другой процесс |

**Самое важное:** NMT помогает объяснить часть памяти, но **не измеряет «реальную native memory целиком»**. Для этого нет одной универсальной Java-команды. Нужны ОС-метрики процесса, cgroup memory accounting и инструменты библиотеки, которая делает allocation.

#### Если RSS растёт, а NMT стабилен — что дальше

1. Проверить, что растёт именно Java PID, а не page cache или другой процесс (`memory.current` vs RSS/PSS, `memory.stat`).
2. Посмотреть Direct Buffer Pool: `count`, `totalCapacity`, `memoryUsed`. Рост этих метрик — повод искать direct buffers, но они не охватывают любую native allocation.
3. Если используется Netty — смотреть `usedDirectMemory`, pooled allocator metrics, утечки `ByteBuf`, корректность `release()`; сравнить `active allocations` и pool retention.
4. Сопоставить рост с библиотеками и нагрузкой: JNI, compression, TLS/native SSL, image processing, mmap, RocksDB и другие native components.
5. При необходимости исследовать native allocations средствами ОС/аллока́тора: `/proc/<pid>/smaps`, `pmap`, `heaptrack`, `jemalloc` profiling, `perf`/eBPF-based allocation tracing. Эти инструменты могут иметь overhead, требовать root/capabilities или пересборки приложения. Сначала воспроизводить на staging; на production собирать данные осторожно.
6. Проверить не только **leak**, но и allocator retention/fragmentation: память могла быть освобождена библиотекой логически, но allocator ещё не вернул страницы ОС, поэтому RSS остаётся высоким.

**Формулировка на Senior-интервью:** «Я бы сначала уточнил, что именно растёт: memory cgroup или RSS Java PID. Потом разделил бы heap, JVM-tracked native memory и allocations вне NMT. Если NMT стабилен, это не опровергает native leak. Смотрю `/proc/<pid>/smaps_rollup`, cgroup `memory.stat`, Direct Buffer Pool и метрики native libraries. После локализации уже подключаю профайлер с учётом его overhead».
````

---

## 4. `JVM-(Memory-Leak).md` — Direct memory leak: поправить алгоритм

**Строки 615–641**, раздел `### Direct memory leak`.

**Действие:** заменить абзац, который называет NMT основным инструментом для direct buffers. NMT полезен для HotSpot, но **не гарантирует учёт всех direct/native allocations**. Важно отдельно смотреть buffer pools и источник allocation.

**Текст для вставки:**

````markdown
### Direct memory leak
Direct memory находится вне Java Heap, но сам `DirectByteBuffer` — это Java-объект в Heap, содержащий информацию о native allocation. Поэтому heap dump/class histogram могут показать wrapper'ы и ссылки, но не дают полного размера нативной памяти за ними.

**_Симптомы:_**
- Java `OutOfMemoryError: Cannot reserve ... bytes of direct buffer memory`;
- растёт память контейнера при стабильном Java Heap;
- при работе с Netty растёт использование pooled direct buffers либо число неосвобождённых `ByteBuf`.

Для JVM-tracked native memory можно включить NMT при старте:

```bash
java -XX:NativeMemoryTracking=summary -jar app.jar
jcmd <pid> VM.native_memory summary scale=MB
```

Но NMT **не является универсальным счётчиком DirectByteBuffer и native allocations**. Для standard direct buffer pool используем `BufferPoolMXBean`:

```java
import java.lang.management.BufferPoolMXBean;
import java.lang.management.ManagementFactory;

for (BufferPoolMXBean pool : ManagementFactory.getPlatformMXBeans(BufferPoolMXBean.class)) {
    System.out.printf("%s: count=%d, capacity=%d, memoryUsed=%d%n",
        pool.getName(), pool.getCount(), pool.getTotalCapacity(), pool.getMemoryUsed());
}
```

`memoryUsed` и `totalCapacity` — оценки, а не размер всей native memory процесса. Netty pooled allocations также требуют собственных метрик allocator'а.

Дополнительно смотрим Java wrapper'ы:

```bash
jcmd <pid> GC.class_histogram | grep -E 'DirectByteBuffer|ByteBuffer'
```

**Ограничение:** histogram показывает количество и heap shallow size Java-объектов, не размер native blocks, которыми они владеют. Сбор histogram может вызвать safepoint/GC и повлиять на latency; в production запускать осознанно.

Если direct pool растёт — ищем место выделения, ссылки, удерживающие wrapper'ы, и lifecycle буферов. Если растёт RSS, но direct pool и NMT стабильны — проверяем JNI/third-party native allocations или allocator retention, а не делаем вывод «native leak нет».
````

**Дополнительная мини-правка:** строка 649 таблицы `Типичные OutOfMemoryError`: для `Direct buffer memory` в колонке «Что смотреть» написать `MaxDirectMemorySize, BufferPoolMXBean, Netty allocator metrics, NMT как дополнительный источник`, а не только NMT.

---

## 5. `JVM.md` — переписать алгоритм «Как лечить»

**Строки 1241–1255**, раздел `### Как лечить`.

**Действие:** заменить универсальный совет «снимаем 2–3 heap dump» диагностикой по типу OOM. Для native memory проблема может вообще не отображаться в heap dump.

**Текст для вставки:**

````markdown
### Как диагностировать OOM в production

1. Сначала уточнить **что именно произошло**: `Java heap space`, `Metaspace`, direct buffer OOME, `unable to create new native thread` или `OOMKilled` от контейнера. Это разные ветки диагностики.
2. Если растёт Heap after GC — проверить GC logs, allocation rate, caches, queues, `ThreadLocal`, при необходимости снять heap dump и открыть MAT.
3. Если Heap стабилен, а память контейнера растёт — сравнить cgroup memory (`memory.current`, `memory.stat`) с RSS/PSS Java-процесса (`/proc/<pid>/smaps_rollup`).
4. Если растёт RSS Java-процесса — посмотреть NMT (`VM.native_memory summary.diff`), Direct Buffer Pool, Metaspace, Thread count, Netty allocator и native libraries.
5. Если NMT стабилен — это не значит, что native memory не растёт. NMT не учитывает все сторонние native allocations, а RSS может расти из-за JNI, сторонних allocator'ов и fragmentation.
6. Сначала стабилизировать сервис (rollback, ограничение нагрузки, временный workaround), затем собрать evidence и найти root cause. Увеличивать `-Xmx` или container memory limit без проверки источника роста опасно.

**Запомнить:** `-Xmx` ограничивает heap, `MaxDirectMemorySize` — определённые direct buffers, а container memory limit учитывает гораздо больше памяти. `reserved/committed` NMT нельзя напрямую приравнивать к RSS.
````

---

## 6. `Production-Incident-Troubleshooting.md` — добавить готовый сценарий Kubernetes OOM

**Перед строкой 317**, непосредственно перед заголовком `# Если pod жив, но сервис недоступен`.

**Действие:** вставить production runbook, пригодный для Senior/Staff интервью.

**Текст для вставки:**

````markdown
# JVM OOMKilled в Kubernetes при свободном Heap

**_Сценарий:_** Java 21, `-Xmx1g`, memory limit контейнера 2GiB. Heap after GC — около 400 MB. Thread count стабилен, Full GC нет. Но память контейнера растёт до лимита, после чего Kubernetes показывает `OOMKilled`, exit code 137.

**_Порядок диагностики:_**
1. Уточнить, что растёт: конкретный контейнер, весь Pod или RSS Java PID. Не предполагаем, что все три значения одинаковые.
2. Проверить `kubectl describe pod`, status `lastState.terminated`, memory limit, события и `kubectl logs --previous`. Exit code 137 означает SIGKILL, а `OOMKilled` в status помогает связать его с memory pressure.
3. Для cgroup v2 посмотреть `memory.current`, `memory.max`, `memory.events`, `memory.stat` (`anon`, `file`, `shmem`, `slab`, `sock`). Если растёт `file`, проверять page cache/tmpfs, а не сразу искать Java memory leak.
4. Найти Java PID и проверить RSS/PSS (`/proc/<pid>/smaps_rollup`), наличие других процессов в контейнере. Если RSS Java PID стабилен, причина роста cgroup может быть вне Java.
5. Если RSS Java PID растёт, а Heap стабилен — сравнить NMT, direct buffer pool, Netty allocator, threads, Metaspace, JIT Code Cache и native libraries.
6. Если NMT `summary.diff` стабилен, не закрывать расследование. NMT не видит все сторонние native allocations. Подозревать JNI, сторонний allocator, fragmentation; использовать OS tools и native profiling с учётом overhead.
7. Зафиксировать гипотезу, подтверждающую метрику и безопасное стабилизирующее действие. После устранения — добавить мониторинг и regression test.

**_Как отвечать интервьюеру:_** «Heap здесь не объясняет всё потребление памяти. Сначала разделю container accounting и память конкретного Java-процесса, затем JVM heap, HotSpot-tracked native memory и сторонние allocations. Ровный NMT не доказывает отсутствия native leak. Сравню `memory.stat`, RSS/PSS, buffer pool и allocator metrics, затем буду локализовать источник».

**_Типичная ошибка:_** сказать «Heap свободен, NMT стабилен — значит JVM ни при чём». Это преждевременный вывод.
````

---

## 7. `Interview-QA-Beeline.md` — дополнить короткий интервью-ответ

**После строки 156** в вопросе `### 7. Как диагностировать OutOfMemoryError в production?`.

**Действие:** добавить один абзац к «Сильному ответу» и один пункт к «Типичным ошибкам».

**Текст для вставки:**

````markdown
Если Heap стабилен, а container memory растёт, сначала разделяю cgroup usage и RSS Java-процесса. Смотрю `memory.stat` (`anon/file/slab`), `/proc/<pid>/smaps_rollup`, затем `VM.native_memory`, Direct Buffer Pool и метрики allocator'ов. **NMT без роста не доказывает отсутствие native leak**, потому что он не учитывает все allocations JNI и сторонних native libraries. Если RSS Java PID стабилен, а container memory растёт, проверяю page cache, tmpfs, kernel accounting и другие процессы.
````

**В конец списка «Типичные ошибки» (после строки 168) добавить:**

````markdown
- Считать, что `VM.native_memory summary.diff == 0` доказывает отсутствие роста native memory, или что `reserved/committed` NMT равны RSS процесса.
````

---

## 8. `Spring-Data.md` — JPA equals/hashCode, Lombok и optimistic locking

**После строки 506**, до заголовка `## Transactional`.

**Действие:** вставить компактное дополнение по проблеме, которая всплыла во время интервью. Общий раздел JPA/Hibernate уже есть, но конкретного разбора `@Data`, mutable fields и generated ID там нет.

**Текст для вставки:**

````markdown
### equals/hashCode для JPA Entity

У Entity есть две разные концепции: **identity** (это одна и та же бизнес-сущность/строка БД) и **state equality** (совпадают все значения полей). Это не одно и то же.

**Проблема с Lombok `@Data`:** он генерирует `equals/hashCode` по полям класса по умолчанию. Если в них попали mutable поля (`name`, `status`) или lazy associations, можно получить:
1. Изменение `hashCode()` после добавления entity в `HashSet` / использования ключом `HashMap`;
2. Lazy loading или дополнительные SQL-запросы во время `equals/hashCode`;
3. Рекурсию через двунаправленные связи (`User -> Orders -> User`) вплоть до `StackOverflowError`;
4. Нюансы сравнения Hibernate proxies;
5. С `@GeneratedValue` — изменение ID после `persist`, из-за чего hash-based коллекция может перестать находить объект.

Поэтому не стоит бездумно использовать `@Data` на JPA Entity. Лучше явно определить семантику равенства и учитывать lifecycle entity. Если есть **стабильный immutable business key**, его можно использовать для equals/hashCode. Если сравниваем по generated ID — нужна отдельная аккуратная реализация, сохраняющая hash стабильно до/после persist и учитывающая proxies; простой Lombok `@EqualsAndHashCode.Include` на nullable generated ID не является универсальным решением.

**Как понять, что строку кто-то обновил?** `equals()` всех полей для этого ненадёжен: это сравнение локальных состояний, а не контроль конкурентных изменений. Для optimistic locking используют `@Version`: Hibernate проверяет версию при обновлении и обнаруживает конфликт с другой транзакцией.

**Senior-вывод:** `equals/hashCode` решает семантику equality, `@Version` — конфликт concurrent updates, а DTO/snapshot comparison — сравнение содержимого. Это разные задачи, их не стоит смешивать.
````

---

## 9. `Java-Core.md` — закрепить кейс с HashSet и mutable key

**После строки 960**, сразу перед `### Отличие HashMap`.

**Действие:** добавить маленький follow-up к уже существующему примеру `HashMap`. Базовая теория уже написана — не дублируем её полностью.

**Текст для вставки:**

````markdown
**_Follow-up для HashSet:_** `HashSet` использует `HashMap`, а `HashMap` сохраняет hash, вычисленный при вставке. Если после `add()` меняется поле, участвующее в `hashCode()`, новая операция ищет запись по новому hash, а старая запись остаётся с прежним сохранённым hash.

```java
User user = new User(1); // equals/hashCode зависят только от id
Set<User> users = new HashSet<>();
users.add(user);
user.setId(2);

System.out.println(users.contains(user)); // false
System.out.println(users.add(user));      // true
System.out.println(users.size());         // 2
System.out.println(users.remove(user));   // true
System.out.println(users.size());         // 1
System.out.println(users.contains(user)); // false
```

Две записи до `remove()` могут ссылаться **на тот же самый Java-объект**. `remove(user)` удалит новую запись, добавленную уже с hash от `id = 2`, а первоначальная запись станет недоступной через обычный `contains/remove` с текущим `id`. Поэтому поля, участвующие в `equals/hashCode`, нельзя изменять, пока объект находится в hash-based коллекции. Исправление — immutable key либо корректная последовательность remove → mutate → add до нарушения инварианта.
````

---

## 10. `Spring-Boot.md` — добавить порядок вложенных `@Around` аспектов (вопрос 13)

**После строки 940**, сразу после абзаца «Как мы видим, в `@Around` нужно вызывать `joinPoint.proceed()`», **перед строкой 942** (`### Кастомная аннотация + AOP`). Номера относятся к исходному `wiki.zip`.

**Действие:** добавить отдельный пример. В заметках есть `@Around`, но нет объяснения, почему `@Order` определяет внешний/внутренний advice, а логирование «после» выполняется в обратном порядке.

**Текст для вставки:**

````markdown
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

**Production-нюанс:** расположение metrics-аспекта относительно `TransactionInterceptor` влияет на измеряемую latency. Если metrics advice находится снаружи транзакционного, он измеряет также время на begin/commit/rollback; если внутри — может не захватывать commit. Порядок транзакционного advisor можно конфигурировать, поэтому не стоит думать, что пользовательский `@Order` всегда даёт один и тот же результат без проверки реальной advisor chain.
````

**Документация:** https://docs.spring.io/spring-framework/reference/core/aop/ataspectj/advice.html#_advice_ordering

---

## 11. `Spring-Data.md` и `Spring-Boot.md` — `@Async` не наследует thread-bound транзакцию (вопрос 14)

**Куда вставить:**
- `Spring-Data.md`: **после строки 515**, после объяснения proxy/self-invocation и **перед `### Атрибуты` (строка 517)**.
- `Spring-Boot.md`: в разделе `# AOP` (начало на строке **825**) можно дать короткую ссылку на материал из `Spring-Data.md`; полную теорию лучше не дублировать.

**Действие:** добавить примеры thread-bound transaction и async advisor ordering. Важно не писать, что `@Async` автоматически наследует `TransactionSynchronizationManager` и не считать, будто порядок аннотаций на методе задаёт порядок interceptors.

**Текст для вставки в `Spring-Data.md`:**

````markdown
### `@Async` + `@Transactional`: где заканчивается транзакция
Для типичного Spring MVC + JDBC/JPA используется `PlatformTransactionManager`: transaction resources и synchronization context привязываются к текущему Java thread через `ThreadLocal` (`TransactionSynchronizationManager`). Другой поток **не наследует** открытую транзакцию автоматически.

```java
@Service
class OrderService {
    @Transactional
    public void createOrder() {
        orderRepository.save(new Order());
        notificationService.sendAsync();
        throw new RuntimeException("fail");
    }
}

@Service
class NotificationService {
    @Async
    @Transactional
    public void sendAsync() {
        notificationRepository.save(new Notification());
    }
}
```

При включённом `@EnableAsync`, вызове через Spring proxy и обычном порядке advisors задача выполняется через `TaskExecutor` в другом потоке. Для `sendAsync()` откроется **своя транзакция**, а не продолжение транзакции `createOrder()`:

```text
HTTP thread:  Transaction A → INSERT Order → RuntimeException → ROLLBACK
Worker thread: Transaction B → INSERT Notification → COMMIT (если успешно)
```

**Order откатится, Notification может сохраниться.** Кто завершится раньше, не гарантируется. Например, async-задача может ещё не стартовать, когда внешняя транзакция уже откатится. А если async-код читает незакоммиченный Order, он не обязан его видеть; FK на такой Order может вызвать ожидание/ошибку.

**Порядок interceptors:** по умолчанию Spring `AsyncAnnotationBeanPostProcessor` старается разместить async advisor перед существующими, чтобы переключиться на executor как можно раньше, а уже там выполнить транзакционный advice. Но при кастомной конфигурации order/proxies поведение надо проверять; сами `@Async` и `@Transactional` **не обеспечивают совместный commit**. Транзакция, открытая в вызывающем потоке вокруг отправки задачи, не переносится вместе с runnable в worker.

**Ошибки:** exception из `@Async void` нельзя поймать обычным `try/catch` вокруг вызова. Для него используют `AsyncUncaughtExceptionHandler`; для наблюдаемого результата и ошибок — `CompletableFuture`. Отдельно проверять rejection/task executor saturation, retries и дублирование отправки уведомлений.

**Как делать безопаснее:** если действие должно стартовать только после commit, возможен `@TransactionalEventListener(phase = AFTER_COMMIT)`, но он сам по себе не гарантирует надёжную внешнюю доставку при crash. Для reliable messaging и интеграции с брокером часто применяют **Transactional Outbox** + retry/idempotency.

**Senior-вывод:** одна annotation над методом не создаёт общий transaction context между потоками. Сначала выясняем execution thread и proxy/advisor chain, затем — transaction boundary, ошибки и гарантию доставки.
````

**Текст для ссылки в `Spring-Boot.md` (после объяснения AOP/advice ordering):**

```markdown
При комбинации `@Async` + `@Transactional` важно учитывать **границу потока** и **порядок advisors**. В типичном JDBC/JPA приложении транзакция привязана к текущему thread, а `@Async` переносит выполнение в `TaskExecutor` и не наследует транзакцию caller. Подробный пример — `Spring-Data.md`, раздел «`@Async` + `@Transactional`: где заканчивается транзакция».
```

**Документация:**
- https://docs.spring.io/spring-framework/reference/integration/scheduling.html#scheduling-annotation-support-async
- https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/annotation/Transactional.html
- https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/scheduling/annotation/AsyncAnnotationBeanPostProcessor.html

---


---

## 12. `Spring-Boot.md` — исправить неверное объяснение `BeanPostProcessor` (вопрос 11)

**Где:** строки **312–320** (пункт 1 сразу после интерфейса `BeanPostProcessor`). **Действие:** заменить ошибочное утверждение «если вернуть `null`, из контекста все будут получать `null`».

**Текст на замену:**

````markdown
`BeanPostProcessor` позволяет обработать **экземпляр**, а не `BeanDefinition`. Методы `postProcessBeforeInitialization` и `postProcessAfterInitialization` последовательно вызываются для bean при его инициализации. Обычно возвращают исходный bean или proxy.

**Если какой-то BeanPostProcessor возвращает `null`, это НЕ означает, что из контекста начнут возвращаться null для всех бинов.** В стандартном Spring lifecycle цепочка post-processors для текущего этапа на этом прервётся, а контейнер продолжит с последним ненулевым объектом. Это видно в `AbstractAutowireCapableBeanFactory.applyBeanPostProcessorsBeforeInitialization/AfterInitialization`. Возвращать `null` всё равно не надо: можно случайно пропустить важные post-processors для конкретного bean.

При обычной proxy-based AOP обработке итоговый proxy часто появляется на этапе `postProcessAfterInitialization`, то есть **после `@PostConstruct`**. Это имеет значение для транзакций в init methods.
````

**Проверить:** https://github.com/spring-projects/spring-framework/blob/main/spring-beans/src/main/java/org/springframework/beans/factory/support/AbstractAutowireCapableBeanFactory.java

## 13. `Spring-Boot.md` — уточнить JDK Proxy / CGLIB и `final` (вопрос 12)

**Где:** после строки **401**, перед `# Bean` (строка 403). **Действие:** добавить короткий Code Review пример.

**Текст для вставки:**

````markdown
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

**Важно:** Spring Framework и Spring Boot могут иметь разные настройки proxying. Для Spring Boot обычно `spring.aop.proxy-target-class=true` по умолчанию; при `false` разрешается JDK dynamic proxy для interface-based beans. На собеседовании сначала уточнять реальную конфигурацию.
````

**Документация:** https://docs.spring.io/spring-framework/reference/core/aop/proxying.html ; https://docs.spring.io/spring-boot/reference/features/aop.html

## 14. `Spring-Data.md` — `REQUIRES_NEW`: соединения, exceptions, rollback-only (вопросы 8–10, 18)

**Где:** после примера `REQUIRES_NEW` на строках **652–667**, перед блоком `NESTED`. **Действие:** дополнить production trade-offs и отдельно объяснить передачу exception.

**Текст для вставки:**

````markdown
### `REQUIRES_NEW`: отдельная транзакция ≠ новый поток

```java
@Transactional
public void outer() {
    saveOrder();
    auditService.saveAudit(); // @Transactional(REQUIRES_NEW)
}
```

При обычном Spring JDBC/JPA вызове через proxy:
1. `outer()` уже держит JDBC connection и имеет незавершённую физическую транзакцию A.
2. При входе в `REQUIRES_NEW` транзакция A **приостанавливается**, но её connection обычно остаётся занятым; в этом **же Java thread** Spring берёт **второе** connection для транзакции B.
3. После commit/rollback B второе connection возвращается в pool, A возобновляется на своём connection.

**Connection pool starvation:** допустим, `maximumPoolSize=10`, десять HTTP-запросов держат по одному connection во внешних транзакциях и одновременно входят в `REQUIRES_NEW`. Для B нужны ещё соединения, но свободных нет, а внешние вызовы не могут завершиться, пока не закончится B. Получаем ожидание и затем `connectionTimeout`/5xx. 11-е connection может позволить одной B за раз завершаться, но это лишь минимальное условие прогресса в таком упрощённом сценарии, а не production-sizing: высокий latency, очереди, низкий throughput и другие пользователи pool остаются проблемой.

**PostgreSQL locks:** транзакция A сохраняет row locks. B не видит незакоммиченные изменения A и может ждать lock/FK-проверку, удерживаемую A. A при этом ожидает B на уровне Java. Цикл приложения может быть невидим механизму обнаружения deadlocks в PostgreSQL. Нужны `lock_timeout`, `statement_timeout`, transaction timeout, адекватный pool sizing и мониторинг.

**HikariCP метрики:** `hikaricp.connections.active`, `.idle`, `.pending`, `.timeout`; плюс `pg_stat_activity` и thread dump.

**Исключения и независимый rollback — разные механизмы:**

```java
@Transactional
public void outer() {
    saveOrder();
    try {
        innerService.run(); // REQUIRES_NEW выбрасывает RuntimeException
    } catch (RuntimeException e) {
        log.warn("inner failed", e);
    }
}
```

B откатится; A **может** закоммититься: `REQUIRES_NEW` не помечает физическую транзакцию A как rollback-only только из-за ошибки B. Но если исключение **не ловить** и оно выйдет из `outer()`, сработают rollback rules внешнего `@Transactional`, и A тоже откатится. `REQUIRES_NEW` не подавляет Java exceptions автоматически.

**Для сравнения:** если `innerService.run()` использует `REQUIRED`, обе логические области работают с одной физической транзакцией. Если внутренняя область пометила её rollback-only, внешний `catch` не «отменяет» эту метку. На внешнем commit возможен `UnexpectedRollbackException`. Внутренний rollback обычно не означает немедленный физический rollback всей транзакции.

**Senior вывод:** выбирая `REQUIRES_NEW`, всегда оценивать не только независимость commit, но и pool sizing, locks, duration, exception propagation и операционные метрики.
````

**Документация:** https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html

## 15. `Spring-Boot.md` — `@PostConstruct` и AOP, prototype в singleton (вопросы 15–16)

**Где:** после объяснения BeanPostProcessor и создания proxy (строки **1179–1182**) для startup; возле раздела `## Scope` (**строки 423–440**) для prototype. **Действие:** не менять перечисление scopes, а добавить короткие практические примеры.

**Текст для вставки возле BeanPostProcessor:**

````markdown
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

При вызове из `@PostConstruct` — и `self-invocation` (`this.initializePayments()`), и ранний lifecycle: `@PostConstruct` обрабатывается до обычного завершения AOP proxying. **Нельзя рассчитывать на транзакцию метода `initializePayments()`**. Вынести SQL в отдельный Spring bean и запускать после инициализации контекста, например через `ApplicationRunner`/`ApplicationReadyEvent`. Отдельно продумать readiness/startup, идемпотентность запуска на нескольких Kubernetes replicas и миграции (для схемы лучше Flyway/Liquibase).
````

**Текст для вставки возле Scope:**

````markdown
### Prototype внутри Singleton: подводный камень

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

При трёх вызовах `process()` в **одном singleton PaymentService** будет **один и тот же UUID**: Spring выдал prototype только один раз при constructor injection. Prototype значит новый bean при **новом запросе к контейнеру**, а не при вызове Java-метода уже полученного объекта.

Если нужен новый экземпляр на каждую операцию:

```java
private final ObjectProvider<RequestProcessor> provider;
void process() { System.out.println(provider.getObject().id); }
```

Spring не вызывает automatically destroy callbacks для всех выданных prototype beans: освобождение ресурсов нужно продумать отдельно.
````

**Документация:** https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html

## 16. `Spring-Boot.md` — TransactionalEventListener: BEFORE_COMMIT / AFTER_COMMIT (вопросы 17–18)

**Где:** после существующего раздела `@EventListener` / `@TransactionalEventListener`, примерно **после строк 1338–1342**, до `## Circular dependency`. **Действие:** расширить уже существующий раздел, не дублируя определения аннотаций.

**Текст для вставки:**

````markdown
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
@Transactional // default REQUIRED
public void after(OrderCreatedEvent event) {
    auditRepository.save(new AuditEvent());
}
```

`AFTER_COMMIT` — исходный commit **уже выполнен**. Но некоторые JDBC/JPA transactional resources могут ещё быть привязаны к thread до cleanup. Поэтому обычный `REQUIRED` может «подцепить» завершённый контекст, SQL выполнится, но **следующего commit не будет**. Для новой записи в БД из `AFTER_COMMIT` нужен явно отдельный physical transaction — обычно `@Transactional(propagation = REQUIRES_NEW)` на вызове через Spring proxy. Это не обеспечивает reliable delivery: при crash между commit и обработкой in-memory listener событие потеряется. Если требуется гарантия отправки в Kafka — Transactional Outbox + worker/retry/idempotency.

**Сравнение:**
- `BEFORE_COMMIT` → можно откатить текущую транзакцию, если listener бросит ошибку.
- `AFTER_COMMIT` → уже нельзя отменить исходный commit; для новых изменений нужна отдельная транзакция.

**Нюанс:** sync/async event multicaster и реальный порядок обработки важно учитывать отдельно; здесь приведён обычный синхронный listener для Spring thread-bound транзакций.
````

**Документация:**
- https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html
- https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html
- https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/support/TransactionSynchronization.html


## 17. `JVM-(Memory-Leak).md` — RSS, PSS и container memory: отдельное определение (вопрос 19)

**Где:** исходный `JVM-(Memory-Leak).md`, **после строки 15**, прямо перед `## Что смотреть до heap dump` (строка 16). Существующий runbook в разделе №3 этого `UPDATE.md` не заменять — это краткое определение, которое должно быть в основных заметках, а runbook отвечает на вопрос «как расследовать».

**Действие:** добавить блок с определениями и коротким диагностическим примером. Во время интервью возникла путаница: пользователь вспомнил NMT, но не отделил память Java PID от памяти cgroup.

**Текст для вставки:**

````markdown
## RSS / PSS / JVM Heap / Container Memory

**RSS (Resident Set Size)** — сколько страниц памяти конкретного процесса сейчас резидентны в физической RAM. Это **не размер Java Heap** и **не вся память контейнера**. В RSS входят резидентные страницы heap, off-heap/native allocations, загруженные shared libraries и memory mappings. Общие страницы могут попасть в RSS нескольких процессов одновременно.

**PSS (Proportional Set Size)** — как RSS, но shared memory распределяется между процессами пропорционально числу пользователей этих страниц. Если нужно оценить вклад одного процесса с учётом shared mappings, PSS часто полезнее RSS.

**VmSize / VSZ** — виртуальное адресное пространство процесса, в том числе зарезервированное, но физически не занятое. Большой VmSize сам по себе не означает leak и не равен RSS.

**Used Heap** — сколько памяти JVM считает занятой Java-объектами. **NMT** показывает отслеживаемые HotSpot native allocations (`reserved`/`committed`), но не является измерением RSS и не учитывает все сторонние allocations. **Container memory (`memory.current` для cgroup v2)** — учитывает память на уровне cgroup: anonymous memory, file cache, tmpfs/shmem, kernel memory и процессы в этой cgroup. Нельзя приравнивать `used heap`, NMT, RSS и `memory.current`.

```bash
# Память Java PID
cat /proc/<pid>/status | grep -E 'VmRSS|VmSize|RssAnon|RssFile|RssShmem'
cat /proc/<pid>/smaps_rollup  # Rss / Pss / shared-private breakdown

# Память cgroup v2
cat /sys/fs/cgroup/memory.current
cat /sys/fs/cgroup/memory.stat
```

**Production кейс:** heap после GC = 400 MB (стабилен), NMT = stable, RSS Java PID = 750 MB (стабилен), `memory.current` вырос с 900 MB до 1.9 GiB. **Сразу искать JNI leak ошибочно**: утечка внутри Java-процесса обычно проявилась бы в его RSS. Сначала разделить cgroup accounting и процессы, затем смотреть `memory.stat` (`anon`, `file`, `shmem`, `slab`), page cache, tmpfs и другие процессы. Рост `file` не всегда leak — часть page cache ядро может освободить. Если же **RSS Java PID растёт, а NMT стабилен**, тогда проверять direct buffer pool, JNI/native libraries и allocator fragmentation.

**Формула для интервью:** «Сначала выясняю, чья память растёт: PID или cgroup. RSS — resident memory процесса, NMT — только HotSpot-tracked allocations, container memory — более широкий cgroup accounting. Их нельзя сравнивать как равные величины».
````

**Документация:**
- https://docs.kernel.org/filesystems/proc.html — `/proc` и `smaps_rollup`.
- https://docs.kernel.org/admin-guide/cgroup-v2.html — `memory.current`, `memory.stat`.

## 18. `PostgreSQL.md` — SQL Live Coding: JOIN + GROUP BY + HAVING (вопрос 20)

**Где:** исходный `PostgreSQL.md`, **после строки 1713**, под `### HAVING`, до заголовка `## 7.5. ORDER BY` (строка 1715). В заметках уже есть короткий пример `HAVING`, не дублировать определение: добавить именно реалистичную задачу со смешанными фильтрами и разбором ошибок.

**Действие:** добавить один связный SQL-пример и несколько типичных ошибок, которые реально возникли на тренировке. Пользователь решал с Google; самостоятельное написание требуется отдельно перепроверить.

**Текст для вставки:**

````markdown
### Live Coding: платные заказы клиента за месяц

**Задача:** вывести `customer_id`, `name`, `orders_count`, `total_amount` для клиентов, у которых в октябре 2026 года **не меньше 3 заказов `PAID`** на общую сумму **строго больше 20 000**. Сортировать по сумме по убыванию.

```sql
SELECT
    c.id AS customer_id,
    c.name,
    COUNT(*) AS orders_count,
    SUM(o.amount) AS total_amount
FROM customers c
JOIN orders o ON o.customer_id = c.id
WHERE o.status = 'PAID'
  AND o.created_at >= TIMESTAMPTZ '2026-10-01 00:00:00+00'
  AND o.created_at <  TIMESTAMPTZ '2026-11-01 00:00:00+00'
GROUP BY c.id, c.name
HAVING COUNT(*) >= 3
   AND SUM(o.amount) > 20000
ORDER BY total_amount DESC;
```

Здесь временные границы указаны **в UTC как пример**. Если бизнес считает октябрь по другой timezone, конвертировать начало и конец месяца из этой timezone в `timestamptz`. Интервал лучше делать полуоткрытым `[start, end)`, а не `BETWEEN`, чтобы корректно работать с временем и границей следующего месяца.

**Как рассуждать:** `FROM/JOIN` связывает клиентов с заказами → `WHERE` оставляет только `PAID` за месяц → `GROUP BY` собирает заказы по клиенту → `HAVING` оставляет группы с нужными count и sum → `ORDER BY` сортирует результат. `INNER JOIN` достаточно: клиенты без подходящих заказов не проходят условие `HAVING`.

**Ошибки, на которых легко провалить Live Coding:**
- `GROUP_BY` / `ORDER_BY` — неверный синтаксис; порядок SQL clauses: `SELECT → FROM/JOIN → WHERE → GROUP BY → HAVING → ORDER BY`.
- Неоднозначный `id` в `JOIN`: указывать `c.id`, `o.customer_id`.
- `WHERE customer_id = customer_id` внутри подзапроса не связывает его с внешним запросом (нужна корреляция по alias). Но в данном случае подзапрос для `SUM` вообще не нужен: `SUM(o.amount)`.
- `COUNT(o.status = 'PAID')` не считает только оплаченные: выражение `FALSE` — **не NULL**, а `COUNT(expr)` учитывает любые non-NULL значения. Фильтровать через `WHERE` или, если нужен условный агрегат, писать `COUNT(*) FILTER (WHERE o.status = 'PAID')`.
- Не путать `WHERE` (строки до агрегации) и `HAVING` (агрегированные группы); не забывать и `COUNT(*) >= 3`, и `SUM(amount) > 20000`, и фильтр дат.

**Self-check:** сначала написать без подсказок и IDE, затем объяснить каждую часть, а потом проверить результат на данных с граничными случаями: 2/3 заказа, сумма ровно 20 000, заказ в 00:00 1 ноября, `CANCELLED` с большой суммой.
````

## 19. `PostgreSQL.md` — Bitmap Scan: exact/lossy, `work_mem` и `Recheck Cond` (вопросы 25–26)

**Где:** исходный `PostgreSQL.md` из `wiki.zip`:
- **После строки 401**, перед `## 2.6. GIN` (строка 403), дополнить раздел `### 2.5.3. Bitmap Index Scan + Bitmap Heap Scan` основным объяснением механизма.
- **Строки 1022–1023**, раздел `### 4.15.4. Bitmap Index Scan и Bitmap Heap Scan`: исправить излишне категоричное толкование `Recheck Cond` и дать ссылку на новый подраздел.
- **После строки 791**, раздел `### Recheck Cond`: уточнить, что наличие `Recheck Cond` само по себе не доказывает lossy bitmap.

**Почему:** сейчас в Wiki написано, *когда* planner использует bitmap-план и что он собирает TID, но нет подробного ответа, *как* bitmap уменьшает случайные обращения к heap; `exact/lossy` упоминаются лишь в `EXPLAIN`, а `work_mem` описан только применительно к сортировкам и hash-операциям.

**Текст для вставки после строки 401:**

````markdown
#### Как работает Bitmap Index Scan + Bitmap Heap Scan

**Bitmap Index Scan** — это **способ выполнения запроса через обычный индекс** (например, B-tree), а не отдельный тип индекса. Он получает кандидатов из индекса и формирует в памяти bitmap, которая связывает heap pages с подходящими позициями tuples (`TID`). Само чтение heap выполняет следующий узел — **Bitmap Heap Scan**.

При обычном `Index Scan` переходы `index -> heap` могут идти по индексному порядку: условно `page 900 -> page 10 -> page 900 -> page 50`. Если подходящих строк много и они разбросаны, это дорогие произвольные обращения к страницам.

При bitmap-плане сначала собираются ссылки на кандидатов, затем heap pages посещаются в физическом порядке. Например:

```text
Bitmap Index Scan:
  TID (900, 2), (10, 4), (900, 7), (50, 1)

Bitmap Heap Scan:
  page 10  -> tuple 4
  page 50  -> tuple 1
  page 900 -> tuples 2, 7
```

Это позволяет эффективнее группировать чтения heap pages. Поэтому Bitmap Heap Scan часто выгоден при промежуточной селективности: строк уже слишком много для дешёвого точечного Index Scan, но полный Seq Scan ещё невыгоден. **Фиксированного процента строк для переключения нет** — planner оценивает стоимость с учётом статистики, страниц, селективности, корреляции и стоимости I/O.

#### Exact bitmap vs Lossy bitmap

**Exact bitmap** знает не только номер heap page, но и точные позиции tuples-кандидатов на этой странице. Например, `page 42 -> offsets 2, 5, 9`.

**Lossy bitmap** знает, что `page 42` содержит кандидатов, но уже **не помнит конкретные позиции**. Такой формат экономит память. При чтении этой страницы PostgreSQL должен проверить index condition для потенциальных tuples повторно, чтобы отбросить лишние строки. При этом корректность результата сохраняется, но может увеличиться количество проверок и CPU-затраты.

Почему возникает lossy? Когда точная bitmap слишком велика для доступной рабочей памяти, PostgreSQL может уплотнить часть сведений о tuple positions до представления уровня heap page. **Не путать lossy bitmap с тем, что сам индексный метод может возвращать неточные кандидаты** (например, у некоторых GiST/BRIN условий тоже нужен recheck).

```text
Bitmap Heap Scan on orders
  Recheck Cond: (status = 'PENDING')
  Heap Blocks: exact=200 lossy=500
```

Здесь `exact=200` и `lossy=500` — **количество heap blocks**, а не количество строк. Для 200 страниц известны точные offsets, для 500 — только сами страницы. `Rows Removed by Index Recheck`, если есть, показывает число строк, которые реально не прошли перепроверку индексного условия. Не путать с `Rows Removed by Filter`.

**Важно:** `Recheck Cond` может показываться в плане **даже при `lossy=0`**. Он указывает условие, которое нужно перепроверять там, где recheck требуется; одна только эта строка не доказывает, что bitmap стала lossy.

#### `work_mem` и Bitmap Heap Scan

`work_mem` задаёт **базовый лимит рабочей памяти на отдельную операцию запроса**, а не общий лимит PostgreSQL, одного соединения или одной транзакции. Им пользуются в том числе сортировки, hash-операции и построение bitmap. Например, если точной bitmap не хватает памяти, часть страниц может перейти в lossy-представление.

```text
work_mem = 4MB:
  Heap Blocks: exact=200 lossy=500

work_mem = 64MB:
  Heap Blocks: exact=700
```

Это **иллюстративный результат**, а не гарантия, что любое увеличение `work_mem` уберёт lossy pages. В данном примере 700 heap pages удалось представить точно, и повторных проверок из-за потери точности bitmap стало меньше.

**Production trade-off:** нельзя просто глобально поднять `work_mem` до большого значения. Один сложный запрос может содержать несколько memory-consuming operations, а одновременных запросов может быть много. Суммарное потребление памяти существенно превышает `work_mem` и при неудачной настройке может привести к OOM. Для hash-операций учитывается ещё и `hash_mem_multiplier`.

**Как проверять:**

```sql
SHOW work_mem;

EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders WHERE status = 'PENDING';

-- Для контролируемого эксперимента на одной транзакции/сессии:
BEGIN;
SET LOCAL work_mem = '64MB';
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders WHERE status = 'PENDING';
ROLLBACK;
```

Сравнить `Heap Blocks: exact/lossy`, `Rows Removed by Index Recheck`, `Execution Time`, `Buffers: shared hit/read`, количество возвращённых строк и изменения самого плана. `work_mem` может повлиять не только на bitmap, поэтому при изменившемся плане важно сравнивать одинаковые узлы, параметры и данные. `EXPLAIN ANALYZE` **выполняет запрос**: особенно осторожно с `UPDATE/DELETE/INSERT`.

**Для интервью:** Bitmap Index Scan собирает TID в bitmap, Bitmap Heap Scan читает heap pages в физическом порядке. Exact хранит page + offsets, lossy — только page и требует recheck. `work_mem` может уменьшить число lossy pages, но увеличение глобального `work_mem` несёт риск роста RAM при конкурентных запросах.
````

**Точечная правка строк 1022–1023** (вместо прежних пунктов 3–4):

````markdown
3. `Recheck Cond` показывает условие для повторной проверки там, где она требуется (например, при lossy bitmap или неточном индексном методе). Сама по себе строка `Recheck Cond` не означает, что recheck реально выполнялся для всех строк;
4. `Heap Blocks: exact=533` означает 533 heap pages с точными позициями кандидатов внутри bitmap; не путать это число с количеством строк. При недостатке памяти в плане могут появиться также `lossy` pages — подробнее в разделе «Exact bitmap vs Lossy bitmap».
````

**Добавление после строки 791** (одно предложение):

````markdown
В bitmap-плане `Recheck Cond` часто присутствует даже при `Heap Blocks: lossy=0`; чтобы увидеть реальную потерю точности, смотри `Heap Blocks: exact/lossy` и `Rows Removed by Index Recheck` (если она есть).
````

**Документация:**
- https://www.postgresql.org/docs/current/using-explain.html — Bitmap Index/Heap Scan, `Recheck Cond`, `EXPLAIN ANALYZE`.
- https://www.postgresql.org/docs/current/runtime-config-resource.html — `work_mem`, параллельные операции и память.
- https://www.postgresql.org/docs/current/index-scanning.html — lossy index conditions и recheck.

## 20. `Java-Core.md` — HashSet хранит references, а не копии Java-объектов (вопросы 5–7, повторение 2026-11-08)

**После строки 960** исходного `wiki.zip`, рядом с уже запланированной правкой **№9**, сразу перед заголовком `### Отличие HashMap`. Добавлять **после** follow-up из №9: примеры дополняют друг друга, но не заменяют базовое описание `HashMap`.

**Действие:** уточнить распространённое смешение терминов «объект», «ссылка» и «entry в HashMap»; объяснить memory cost, а не только поиск и `equals/hashCode`. Исходная Wiki не редактируется — это план правки.

**Текст для вставки:**

````markdown
#### Количество объектов ≠ количество записей в `HashSet`

При `set.add(user)` в Java **не создаётся копия объекта** `user`. `HashSet` хранит ключ-ссылку на уже существующий объект в backing `HashMap`. Каждый элемент представлен записью (`HashMap.Node`) с сохранённым при вставке `hash`, `key` (reference на объект), служебным `value` и ссылкой `next`.

```java
User user = new User("a@test.com");
Set<User> set = new HashSet<>();
set.add(user);
user.setEmail("b@test.com"); // email участвует в equals/hashCode
set.add(user);

System.out.println(set.size()); // 2 — при различающихся hash
```

При этом **не существуют два `User`**: две разные `HashMap.Node` содержат **одну и ту же ссылку на один объект** `User`. Он изменился *на месте*; первая запись сохраняет старый `Node.hash`, вторая — новый. Смена поля не перемещает старую запись автоматически. Следствие — `remove(user)` может удалить новую запись, а старая останется в коллекции, но будет недоступна поиску по текущему hash.

**Память:** если один `User` условно занимает 1 KiB, то десять записей, указывающих на *один и тот же экземпляр*, занимали бы примерно `1 KiB + 10 × размер HashMap.Node + backing array / HashSet overhead`, **а не 10 KiB под объекты User**. Например, обычный `Node` может занимать около 32 байт на типичной 64-bit HotSpot JVM с compressed references, но это не гарантированный размер: он зависит от object header, alignment и конфигурации JVM. При создании десяти независимых `new User(...)` память под User-объекты уже примерно десятикратная.

В нормальном случае добавить одну и ту же неизменённую ссылку в `HashSet` несколько раз нельзя: повторный `add()` не создаёт запись. Несколько записей с одинаковой ссылкой — следствие изменения состояния, влияющего на `hashCode()`, между вставками, а не штатный способ работы `HashSet`.

**Собеседование:** различать (1) object identity (`a == b`), (2) logical equality (`a.equals(b)`), (3) количество `HashMap.Node`, (4) расход Heap на объекты, ссылки и внутренние массивы коллекций. `HashMap`/`HashSet` не копируют ключевой объект при добавлении.
````

---

## 21. `Kafka.md` — `auto.offset.reset` не перематывает committed offsets при restart (вопрос 11, 2026-11-08)

**Место в исходной Wiki:** в `Kafka.md`, в блоке о **consumer groups / committed offsets / consumer configuration**, непосредственно рядом с существующим описанием `auto.offset.reset` (либо добавить компактный подпункт после объяснения offset commit). **Номер строки не подтверждён:** оригинальный `Kafka.md` из `wiki.zip` в текущем занятии недоступен для сверки; не выдумывать строку. Если есть отдельные подразделы `earliest`/`latest`, дополнить их, а не повторять всю теорию Kafka.

**Действие:** исправить возможное заблуждение «`earliest` = перечитать топик при каждом рестарте»; привести сценарии с existing group, new group и retention. Оригинальная Wiki не изменена.

**Текст для вставки:**

````markdown
### `auto.offset.reset`: применяется только при отсутствии валидной позиции

`auto.offset.reset` **не сбрасывает позицию при обычном перезапуске consumer**. Если для **конкретной topic-partition** у consumer group уже есть валидный **committed offset**, consumer стартует с него независимо от `earliest` или `latest`.

Настройка используется, когда у группы **нет committed offset для этой partition** (новая группа, новое назначение partition без сохранённого offset, offset удалён), **либо сохранённая позиция больше недоступна/недействительна** (например, данные уже удалены по retention). Решение принимается для каждой partition отдельно, а не глобально для всей consumer group.

- `earliest` — перейти на **самый ранний ещё доступный offset** в partition (не обязательно `0`: старые records могли быть удалены);
- `latest` — перейти на текущий **log end offset**, т.е. пропустить уже доступную историю в этой partition и читать новые записи;
- `none` — не выбирать начальную позицию автоматически; при отсутствии подходящего offset consumer получит ошибку;
- в новых версиях Apache Kafka также поддерживается `by_duration:<ISO8601 duration>` — начинать относительно заданной длительности до текущего момента; проверять поддержку и формат по версии клиента.

```properties
# New group: начальная позиция для каждой partition без committed offset
spring.kafka.consumer.group-id=payment-service-v2
spring.kafka.consumer.auto-offset-reset=earliest
```

**Сценарии:**

| Сценарий | Что будет |
| --- | --- |
| Та же группа, есть валидный committed offset 150 | Продолжение с 150 независимо от `earliest`/`latest` |
| Новая `group.id`, `earliest` | Чтение с раннего **доступного** offset каждой partition |
| Новая `group.id`, `latest` | Старт с конца каждой partition, без replay прошлых записей |
| Committed offset больше недоступен | Применяется reset policy; история, удалённая retention, невосстановима одним `earliest` |

Для **replay существующей группы** недостаточно сделать restart или поменять `auto.offset.reset`. Нужно **явно сбросить offsets** нужных partitions (например, административной командой при остановленных consumers) либо создать новую `group.id`, учитывая дублирующие бизнес-эффекты. `seek()`/ручное управление позициями — отдельные механизмы.

**Production gotcha:** при увеличении числа partitions и политике `latest` для новых partitions без committed offset consumer может пропустить records, записанные до того, как он установил позицию. При replay использовать idempotent processing; помнить о retention.
````

**Проверка по документации:** https://kafka.apache.org/42/configuration/consumer-configs/ (`auto.offset.reset`); https://kafka.apache.org/44/configuration/consumer-configs/ (новые параметры и предупреждение о добавлении partitions). Важно учитывать версию Java Kafka client и поддерживаемые значения.

---

## 22. Java Memory Model — `volatile` и транзитивность `happens-before` (вопросы 15–16, 2026-11-14)

**Место в исходной Wiki:** рядом с существующим описанием **Java Memory Model / `volatile` / visibility / happens-before** (предположительно в `JVM.md` или заметках по Java concurrency). **Точный файл и номер строки не подтверждены:** живой исходный Wiki-раздел сейчас не был доступен для сверки, а поиск по GitHub `darmoise/backend-wiki` не дал совпадений. Найти фактический раздел перед переносом и не дублировать уже имеющуюся теорию.

**Действие:** добавить сравнительный Code Review пример с двумя порядками операций. Выявленный на интервью пробел: ошибочное предположение, что поле `value` обязательно само должно быть `volatile` даже при корректной публикации через другое volatile-поле. Отдельно отметить, что запись *после* volatile write не публикуется этой записью.

**Текст для вставки:**

````markdown
### `volatile` публикует предшествующие записи: `happens-before` на примере

```java
class SharedState {
    int value = 0;
    volatile boolean ready = false;
}
```

**Вариант A — правильный порядок записи данных и флага:**

```java
// Thread A
state.value = 42;   // обычная запись
state.ready = true;  // volatile write

// Thread B
while (!state.ready) { } // volatile read
System.out.println(state.value); // гарантированно 42
```

При условии отсутствия других записей в `value` и `ready` и выхода B из цикла:

1. В A `value = 42` **happens-before** `ready = true` по **program order**.
2. `volatile write` `ready = true` **synchronizes-with** последующим `volatile read` того же поля, увидевшим это значение.
3. В B чтение `ready` **happens-before** чтения `value` по **program order**.
4. По **transitivity** запись `value = 42` happens-before чтения `value` в B → B обязан увидеть `42`.

Поле `value` **не обязано быть volatile**: публикация сделана через `ready`. `volatile` даёт visibility и ordering, но **не взаимное исключение** и не атомарность составных операций вроде `count++`.

**Вариант B — флаг устанавливается слишком рано:**

```java
// Thread A
state.ready = true; // volatile write
state.value = 42;  // обычная запись ПОСЛЕ флага

// Thread B
while (!state.ready) { }
System.out.println(state.value); // возможно 0 или 42
```

Здесь volatile write на `ready` **не публикует** следующую за ним обычную запись `value = 42`: отсутствует необходимое `happens-before` между этой записью и чтением `value` в B. B может увидеть `ready == true`, когда `value` ещё равен `0` (или не иметь гарантии видимости уже выполненной обычной записи). **«Не гарантированно видно» ≠ «гарантированно не видно».**

**Важно:** `happens-before` — отношение гарантий JMM, а не просто хронологическое «A произошло раньше B» на часах. Отсутствие `happens-before` само по себе не означает, что запись обязательно будет невидима. Для реального протокола публикации учитывайте также отсутствие последующих гонок данных и согласованность жизненного цикла объекта.
````

**Проверка по первоисточнику:** Java Language Specification, §17.4.5 `Happens-before Order`: https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html#jls-17.4.5 .

---

## 23. `Java-Core.md` — Java Generics: PECS, `extends` / `super` и безопасное копирование (интенсив, 2026-11-14)

**Где:** `Java-Core.md`, в разделе **Generics / Wildcards** (`? extends`, `? super`), сразу после объяснения wildcard bounds или примеров использования списков. **Точный номер строки исходной Wiki не подтверждён**: ориентироваться на заголовки и не дублировать уже имеющееся объяснение.

**Действие:** добавить короткое правило PECS и Code Review-пример с `copy()`. На интервью возникло ошибочное предположение, что запись в `List<? extends Number>` допустима, раз `Integer extends Number`. Исправить представление о неизвестном фактическом типе списка.

**Готовый текст для вставки:**

````markdown
### PECS — Producer Extends, Consumer Super

- **`? extends T` (producer)**: можно безопасно читать элементы как `T`, но нельзя добавлять ненулевые значения `T`. Фактический тип может оказаться более узким: `List<? extends Number>` может ссылаться на `List<Integer>` **или** `List<Double>`. Даже `add(10)` нельзя, потому что это мог бы быть `List<Double>`. `add(null)` допустим.
- **`? super T` (consumer)**: можно добавлять значения типа `T` и его подтипов, но при чтении гарантирован только `Object`. `List<? super Integer>` может оказаться `List<Integer>`, `List<Number>` или `List<Object>`.

```java
List<? extends Number> numbers = new ArrayList<Integer>();
List<? super Integer> integers = new ArrayList<Number>();

numbers.add(10);           // НЕ компилируется
Number n = numbers.get(0); // компилируется
integers.add(10);          // компилируется
Integer i = integers.get(0); // НЕ компилируется: результат только Object
```

**Применение: безопасное копирование из producer в consumer:**

```java
public static void copy(
        List<? extends Number> source,
        List<? super Number> destination) {
    for (Number number : source) {
        destination.add(number);
    }
}

List<Integer> source = List.of(1, 2, 3);
List<Object> destination = new ArrayList<>();
copy(source, destination); // компилируется и копирует 1, 2, 3
```

В `source` можно читать значения как `Number`; `destination` умеет принимать любые `Number`, так как её элементный тип — `Number` или надтип (`Object`). При этом `copy(source, new ArrayList<Integer>())` **не скомпилируется**: `List<Integer>` не является `List<? super Number>`.

**Важно:** `List<Integer>` **не** является подтипом `List<Number>` — Java generics инвариантны. Wildcards позволяют выразить нужную направленность совместимости, а не делают generic-типы ковариантными или контравариантными автоматически.
````

---

## 24. `Java-Core.md` — `try/catch/finally`: выполнение при `return` и исключении (интенсив, 2026-11-14)

**Где:** `Java-Core.md`, раздел **Exceptions / try-catch-finally**, рядом с объяснением `finally`; перед или рядом с **try-with-resources**. **Точный номер строки исходной Wiki не подтверждён**; найти соответствующий подраздел по заголовку.

**Действие:** добавить примеры, потому что на интервью возникли два пробела: (1) неверное предположение, что неперехваченное исключение пропускает `finally`; (2) неуверенность в том, что `return` из `finally` подавляет и возврат, и исключение. Не дублировать базовое объяснение `try/catch`.

**Готовый текст для вставки:**

````markdown
### `finally`: что происходит при `return` и неперехваченном исключении

Блок `finally` в обычном выполнении срабатывает при выходе из `try` или `catch`, в том числе через `return` или `throw`. Отсутствие подходящего `catch` **не отменяет** `finally` — исключение передаётся вызывающему коду **после** выполнения `finally`.

```java
static void demo() {
    try {
        System.out.println("A");
        throw new IllegalStateException("failed");
    } finally {
        System.out.println("B");
    }
}
// Выводит A, B, затем исключение выходит из demo().
```

`return` в `catch` тоже не мешает выполнению `finally`:

```java
static void demo() {
    try {
        System.out.println("A");
        throw new RuntimeException();
    } catch (RuntimeException e) {
        System.out.println("B");
        return;
    } finally {
        System.out.println("C");
    }
}
// A, B, C
```

**Опасный случай:** `return` из самого `finally` заменяет результат предшествующего `return` **и подавляет выбрасываемое исключение** независимо от его типа (checked / unchecked / `Error`):

```java
static int calculate() {
    try {
        return 10;
    } finally {
        return 20; // результат 20
    }
}

static int dangerous() throws java.io.IOException {
    try {
        throw new java.io.IOException("File failed");
    } finally {
        return 20; // исключение IOException НЕ выйдет из метода
    }
}
```

Поэтому **не делать `return`, `throw`, `break` или `continue` в `finally` без очень веских причин**: можно перезаписать исходное завершение и потерять настоящую причину сбоя.

`finally` **не гарантирован**, когда управление вообще не выходит из `try` (например, бесконечный цикл), а также при завершении JVM/процесса (`System.exit`, `Runtime.halt`, `SIGKILL`, падение процесса, отключение питания). В обычном потоке управления он исполняется.

Для закрытия `AutoCloseable` использовать **try-with-resources**. Отличать подавление исходного исключения через `return` в `finally` от специальных **suppressed exceptions** в try-with-resources (`Throwable.getSuppressed()`), когда ошибка закрытия ресурса прикрепляется к основной ошибке.
````

**Первоисточник для проверки:** Java Language Specification §14.20.2 (execution of `try-finally`): https://docs.oracle.com/javase/specs/jls/se21/html/jls-14.html#jls-14.20.2 .

---

## 25. `Java-Core.md` — Stream API: lazy evaluation, `filter` vs `map` и порядок операций (интенсив, 2026-11-14)

**Где:** `Java-Core.md`, раздел **Stream API / Intermediate and Terminal Operations**, рядом с `filter`, `map`, `toList` или lazy evaluation. Точный номер строки Wiki **не проверен**.

**Действие:** добавить короткий Code Review, так как пользователь ошибочно предположил, что `filter()` превращает `Stream<Integer>` в `Stream<Boolean>` и что сначала `filter` проходит все элементы, а затем `map` начинает обработку. Закрепить правило на конкретном консольном выводе.

**Готовый текст для вставки:**

````markdown
### Stream pipeline: ленивые операции и поэлементная обработка

```java
List<Integer> numbers = List.of(1, 2, 3, 4, 5);

Stream<Integer> stream = numbers.stream()
    .filter(n -> {
        System.out.println("filter: " + n);
        return n % 2 == 0;
    })
    .map(n -> {
        System.out.println("map: " + n);
        return n * 10;
    });

System.out.println("Before");
List<Integer> result = stream.toList();
System.out.println(result);
```

**Результат последовательного pipeline в этом примере:**

```text
Before
filter: 1
filter: 2
map: 2
filter: 3
filter: 4
map: 4
filter: 5
[20, 40]
```

- `filter(...)` и `map(...)` — **intermediate/lazy operations**: они формируют pipeline, а не немедленно обрабатывают элементы. `toList()` — **terminal operation**, запускает выполнение.
- У `filter(n -> n % 2 == 0)` результат лямбды типа `boolean`, но **это не новый элемент Stream**: `true` оставляет исходный `Integer n`, `false` отбрасывает его. Поэтому в `map` попадают `2` и `4`, а не `true` и `false`.
- `n % 2` — остаток от деления; `n % 2 == 0` означает чётность.
- В этом простом **sequential** pipeline stateless-операции применяются поэлементно: `filter(2)` сразу сопровождается `map(2)` до `filter(3)`. Это часто называют **pipeline fusion**.
- **Не обобщать** такой точный порядок логов на любой Stream: `sorted()` и другие stateful intermediate operations могут требовать буферизации, `parallel()` меняет порядок выполнения, а некоторые оптимизации могут устранять побочные эффекты intermediate operations. В production избегать зависимости бизнес-логики от `println`/side effects внутри `filter`/`map`.
````

**Первоисточник:** JDK Stream package summary: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/package-summary.html .

---

## 26. `Java-Core.md` — Big O: Time Complexity, Space Complexity и таблица для собственных заметок (интенсив, 2026-11-14)

**Где:** `Java-Core.md`, раздел **Algorithms / Data Structures / Big O** (или создать такой раздел рядом с Collections). Точный номер строки Wiki **не проверен**.

**Действие:** добавить таблицу типичных сложностей с колонкой **«Мои заметки»**, которую можно редактировать/заполнять самостоятельно. Пользователь определил `O(n²)` для вложенных циклов, но не смог оценить дополнительную память `O(1)`; нужно разнести понятия времени и памяти и повторить через Active Recall.

**Готовый текст для вставки:**

````markdown
### Big O: Time Complexity и Space Complexity

**Time Complexity** — как растёт количество операций по мере увеличения размера входных данных `n`; **Space Complexity** — как растёт объём используемой памяти. На практике отдельно оговаривать **auxiliary space** (дополнительная память сверх входных данных) и **total space** (с учётом входных данных), если вопрос неоднозначен.

| Big O | Интуиция / типичный пример | Мои заметки |
|---|---|---|
| `O(1)` | Постоянное количество действий или доп. переменных; доступ к `array[i]` |  |
| `O(log n)` | Уменьшаем область поиска в несколько раз: binary search |  |
| `O(n)` | Один проход по `n` элементам |  |
| `O(n log n)` | Например, merge sort по времени |  |
| `O(n²)` | Попарное сравнение всех элементов |  |
| `O(2^n)` | Например, наивное рекурсивное решение ряда задач перебора |  |
| `O(n!)` | Перебор всех перестановок `n` элементов |  |

**Пример с интервью:**

```java
public int countPairs(int[] numbers) {
    int count = 0;
    for (int i = 0; i < numbers.length; i++) {
        for (int j = i + 1; j < numbers.length; j++) {
            if (numbers[i] == numbers[j]) count++;
        }
    }
    return count;
}
```

- Сравнений: `(n - 1) + (n - 2) + ... + 1 = n(n - 1)/2` → **Time `O(n²)`**. Начало внутреннего цикла с `i + 1` уменьшает число сравнений, но не меняет асимптотику.
- Дополнительная память: только `count`, `i`, `j` → **Auxiliary Space `O(1)`**. Сам входной массив не создаётся методом.
- Метод считает **число равных пар**, а не число значений, у которых существуют дубликаты: для `[5, 5, 5]` вернёт `3`.
- Не путать вложенные циклы с вложенным выделением памяти: **Time и Space считаются независимо**.
- При рекурсии учитывать call stack (например, глубина `n` → `O(n)` дополнительной памяти). Аллокация массива длины `n` → `O(n)` дополнительной памяти.

**Мои заметки по примеру:**

- Time Complexity: 
- Space Complexity: 
- Почему: 
- Как улучшить и какие trade-offs: 

**Повторение (без подсказки):** для `countPairs` назвать `Time` и `Space`; затем сравнить с подходом через `HashMap` частот (обычно `O(n)` expected time и до `O(n)` auxiliary space), а также объяснить trade-off по памяти.
````

---

## 27. `Java-Core.md` — Space Complexity: дополнительная память, новый массив и рекурсия (интенсив, 2026-11-14)

**Где:** `Java-Core.md`, раздел **Algorithms / Big O**, сразу после таблицы и примера `countPairs()` из правки №26. Точная строка Wiki **не проверена**.

**Действие:** отдельным блоком закрепить разницу между **auxiliary space** и входными данными. В вопросе №10 пользователь правильно назвал Time `O(n)`, но ошибочно поставил Space `O(1)` для метода, который выделяет выходной массив длиной `n`. Таблица Big O с колонкой «Мои заметки» **уже включена в правку №26**, её не дублировать.

**Готовый текст для вставки:**

````markdown
### Space Complexity: что именно мы считаем

- **Time Complexity** — асимптотический рост количества выполняемых операций при увеличении размера входа `n`.
- **Space Complexity** — асимптотический рост используемой памяти. Уточнять, считают ли **total space** (включая входные данные) или **auxiliary space** (дополнительную память сверх входа).
- Для интервью: если спрашивают *auxiliary space*, учитываем **новые массивы, коллекции, объекты и call stack рекурсии**, но не приплюсовываем входной массив как дополнительно выделенный методом.
- Число вложенных циклов **не задаёт** Space Complexity. Цикл может потреблять `O(1)` памяти, если только меняет счётчики, и `O(n)` памяти, если накапливает результаты.

**Пример 1: одинаковое линейное время, разная дополнительная память**

```java
// Time O(n), Auxiliary Space O(1): меняем входной массив на месте.
public void doubleInPlace(int[] numbers) {
    for (int i = 0; i < numbers.length; i++) {
        numbers[i] *= 2;
    }
}

// Time O(n), Auxiliary Space O(n): создаём НОВЫЙ массив длины n.
public int[] doubleValues(int[] numbers) {
    int[] result = new int[numbers.length];
    for (int i = 0; i < numbers.length; i++) {
        result[i] = numbers[i] * 2;
    }
    return result;
}
```

Во втором случае `result` занимает `O(n)` дополнительной памяти, **даже если метод лишь один раз обходит вход**. Возврат массива не обнуляет стоимость выделения памяти.

**Пример 2: вложенные циклы без дополнительных коллекций**

```java
int count = 0;
for (int i = 0; i < n; i++) {
    for (int j = i + 1; j < n; j++) {
        count++;
    }
}
// Time O(n²), Auxiliary Space O(1)
```

**Пример 3: рекурсия**

```java
void countdown(int n) {
    if (n == 0) return;
    countdown(n - 1);
}
// Time O(n), Auxiliary Space O(n) из-за глубины call stack.
```

В Java компилятор/JVM **не гарантируют tail-call optimization**: такой код нельзя считать `O(1)` по stack space.

| Паттерн | Time | Auxiliary Space | Мои заметки |
|---|---|---|---|
| Один цикл, только счётчики | `O(n)` | `O(1)` | |
| Один цикл, новый массив длины `n` | `O(n)` | `O(n)` | |
| Два вложенных цикла, только счётчики | `O(n²)` | `O(1)` | |
| Линейная рекурсия глубины `n` | `O(n)` | `O(n)` | |
| HashMap частот по `n` элементам | `O(n)` expected | `O(n)` worst-case space | |

**Active Recall:** В методе `doubleValues` почему память `O(n)`, а в `doubleInPlace` — `O(1)`? Когда имеет смысл тратить дополнительную память, чтобы не мутировать входной массив? Приведи production-пример trade-off.
````

**Связанные правки:** №26 (общая таблица Big O, `countPairs`), №27 (память на конкретных примерах); не дублировать общую таблицу при внесении в Wiki.

---

## 28. `Redis.md` — Redis Sentinel vs Cluster failover, голосование, consistency и replica reads (интенсив, 2026-11-15)

**Где:** `Redis.md` или раздел Redis Replication / Sentinel / Cluster / High Availability. Конкретный номер строки Wiki не проверен.

**Причина правки:** в интервью разобран failover; остались вопросы «как Cluster выбирает, за кого голосовать», «означает ли Sentinel strong consistency», «что гарантирует `SET OK`» и «как приложение выбирает чтение с replica». Добавить не просто определения, а механизм и production-последствия.

**Готовый текст для вставки:**

````markdown
### Redis Sentinel vs Redis Cluster: кто выбирает новый master

| Свойство | Redis Sentinel | Redis Cluster |
|---|---|---|
| Главная задача | HA и automatic failover для master с replicas | Sharding (16 384 hash slots) + HA/failover |
| Кто обнаруживает/подтверждает сбой | Sentinel: `SDOWN` (один Sentinel), `ODOWN` (quorum Sentinels) | Cluster nodes: `PFAIL`, затем подтверждённый `FAIL` |
| Кто выбирает лидера failover | Sentinels авторизуют Sentinel-лидера; для failover нужна также majority Sentinels | Реплика сама выдвигается; за неё голосуют **master-узлы** кластера |
| Как выбирают реплику | Sentinel-лидер оценивает доступность, priority, offset и другие критерии | Более актуальная replica обычно **первой начинает election**, а masters голосуют за **первую подходящую** заявку, не сравнивая offsets всех реплик |
| Strong consistency? | **Нет** | **Нет** |

#### Redis Cluster: механизм election

1. Исходный master обслуживал slots и был признан `FAIL`. Реплика должна быть достаточно свежей/подходящей, чтобы участвовать в election.
2. Реплики назначают себе `REPLICA_RANK` по **replication offset** (более свежая replica имеет меньший rank: 0, 1, 2...). Отправить заявку они пытаются после задержки:

   `500ms + random(0..500ms) + REPLICA_RANK * 1000ms`.

3. Кандидат увеличивает `currentEpoch` и рассылает master-узлам `FAILOVER_AUTH_REQUEST`.
4. Каждый master проверяет, что прежний master в `FAIL`, эпоха заявки актуальна, он не отдал голос в этом election epoch и выполняются остальные ограничения. **Master не выбирает самую свежую replica сравнением offsets всех кандидатов.**
5. Получив подтверждения от **большинства master-узлов**, replica побеждает, становится новым master и объявляет новый `configEpoch` для hash slots. Если большинство не получено — повторные выборы после задержки.
6. Вернувшийся прежний master не возвращает себе роль автоматически: топология и более новый `configEpoch` приводят к переподчинению его новому master (обычно в роли replica).

Важно: это **не «выбираем строго самый большой replication offset»** и не «кто первый громче объявил себя master». Это сочетание приоритета свежести на этапе старта election, голосования master-узлов и majority. Даже победившая самая свежая replica может не содержать последние подтверждённые записи.

#### `SET key value` → `OK`: что гарантирует Redis?

`OK` означает, что master **успешно применил команду** в своём состоянии. **Не гарантирует**, что запись:
- уже была доставлена replica (обычная replication асинхронная);
- сохранена на диск (зависит от persistence/AOF/RDB);
- сохранится после failover.

Потеря данных возможна, если master упал до доставки записи той replica, которую повысили. **Sentinel — механизм availability/failover, а не strong consistency.** Redis Cluster тоже не даёт strong consistency.

`WAIT numreplicas timeout` дожидается acknowledgement репликации предыдущих записей данного соединения от нужного количества реплик либо истечения тайм-аута. Проверяйте возвращённое количество ACK. **Даже `WAIT` не превращает Redis в strongly consistent store** и не заменяет требования durability/правильную бизнес-модель. При необходимости изучить `WAITAOF` и конфигурацию persistence отдельно.

#### Как решать, разрешены ли stale reads?

Это **бизнес-требование**, а не свойство, которое Redis автоматически знает. Для рекомендаций и некритичных кешей допустима устаревшая копия; для проверки денежного баланса, прав доступа или одноразовых токенов требования строже. Выяснять допустимую staleness, read-your-writes, последствия lag и failover.

Технически приложение/Redis client выбирает, куда направить **read operations**: на master (предпочтение актуальности данных) либо на replica (масштабирование чтений с риском lag).

Пример Spring Data Redis + Lettuce (master-replica конфигурация):

```java
LettuceClientConfiguration clientConfig = LettuceClientConfiguration.builder()
    .readFrom(ReadFrom.REPLICA_PREFERRED)
    .build();
```

`REPLICA_PREFERRED` предпочитает чтения с replicas при их доступности; `ReadFrom.MASTER` — с master. Для разных классов операций могут потребоваться отдельные connection factories/clients. Это **read routing, а не включение strong consistency**. В Redis Cluster чтения с replica требуют поддержки и соответствующего поведения cluster-aware client (в низкоуровневом протоколе используется `READONLY`).

**Production:** не хранить единственную неповторимую запись о финансовой операции только в асинхронно реплицируемом Redis; проектировать durable source of truth, idempotency и восстановление после failover.

**Active Recall:** (1) В кластере с 3 master-нодами и двумя replicas упавшего master кто голосует и почему rank 0 имеет преимущество? (2) Почему `SET OK` не означает сохранность при failover? (3) Что на самом деле гарантирует `WAIT 1 1000`? (4) Из-за чего read from replica может нарушать read-your-writes?
````

**Проверенные источники:**
- Redis Cluster specification, Replica election / Replica rank: https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/
- Redis Sentinel HA: https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/
- Redis WAIT, consistency limitations: https://redis.io/docs/latest/commands/wait/
- Spring Data Redis, Write to Master / Read from Replica: https://docs.spring.io/spring-data/redis/reference/redis/connection-modes.html

**Связанные темы будущего повторения:** Redis Streams (`XREADGROUP`, PEL, `XACK`, retry/claim); `min-replicas-to-write`, `min-replicas-max-lag`, persistence (AOF/RDB), lost writes after failover. Их не считать уже проверенными.

---


## 29. `PostgreSQL.md` — `CREATE INDEX` vs `CREATE INDEX CONCURRENTLY` в production (интенсив, 2026-11-15)

**Где:** `PostgreSQL.md`, раздел Indexes / Index Maintenance / Zero-downtime migrations. Точную строку Wiki не проверяли.

**Причина правки:** на интервью вспомнили блокировки записи и разницу по стоимости, но пользователю нужна отдельная заметка о фазах concurrent index build, `INVALID`, ограничениях миграций и trade-offs. Изучено с Google, проверить closed-book в следующий день.

**Готовый текст для вставки:**

````markdown
### PostgreSQL: безопасное создание индекса на работающей таблице

Для таблицы `orders` с десятками миллионов строк и постоянной записью:

```sql
-- Обычная операция: обычно быстрее, но блокирует INSERT/UPDATE/DELETE
CREATE INDEX idx_orders_customer_id ON orders (customer_id);

-- Online-oriented операция: записи продолжаются
CREATE INDEX CONCURRENTLY idx_orders_customer_id ON orders (customer_id);
```

| Критерий | `CREATE INDEX` | `CREATE INDEX CONCURRENTLY` | Мои заметки |
|---|---|---|---|
| `SELECT` во время build | Разрешён | Разрешён | |
| `INSERT`, `UPDATE`, `DELETE` | Блокируются до завершения создания индекса | Обычная запись разрешена | |
| Сканирование таблицы | Обычно один проход | Два сканирования + ожидания транзакций | |
| Нагрузка и общая длительность | Обычно быстрее/дешевле | Обычно дольше, больше CPU/I/O; возможна деградация latency | |
| Внутри `BEGIN ... COMMIT` | Можно | **Нельзя** | |
| После ошибки | Обычная транзакционная семантика | Может остаться `INVALID` индекс | |
| Параллельные builds на той же таблице | Обычные builds могут идти одновременно | **Только один concurrent build на таблицу** | |
| Подходящий случай | Maintenance window, пустая/маленькая таблица, низкая нагрузка | Большая активно обновляемая таблица, где блокировка записи неприемлема | |

**Механика `CONCURRENTLY`:** PostgreSQL регистрирует индекс в каталоге как invalid, проводит **два сканирования** таблицы в отдельных транзакционных этапах, ждёт окончания соответствующих транзакций/старых snapshots и лишь затем делает индекс valid. Это не «без блокировок вообще» — он не блокирует обычные DML writes, но ждёт некоторые транзакции и мешает некоторым DDL/schema modifications.

**`INVALID` после ошибки:** такой индекс обычно не выбирается planner для чтения, но может продолжать расходовать место и создавать write overhead. Проверить наличие invalid index; исправление — `DROP INDEX CONCURRENTLY` (при допустимости) + повторное создание либо `REINDEX INDEX CONCURRENTLY`. Для `UNIQUE INDEX CONCURRENTLY` есть дополнительный нюанс: уникальность может начать применяться ещё до окончательного завершения build, а иногда даже после его сбоя. Не игнорировать ошибку миграции.

**Ограничения миграций:** `CREATE INDEX CONCURRENTLY` нельзя выполнять в transaction block. Убедиться, что migration framework (Flyway / Liquibase) умеет выполнять конкретную миграцию без общей транзакции; не заворачивать команду в `@Transactional`.

**Диагностика:** прогресс можно наблюдать в `pg_stat_progress_create_index`; проверять длительные транзакции, нагрузку CPU/I/O, свободное место, lock waits и timeout. `CONCURRENTLY` не гарантирует нулевого влияния на сервис.

**Нюанс partitioned tables:** в PostgreSQL 18 нельзя непосредственно сделать concurrent build на partitioned parent; индексы можно создавать `CONCURRENTLY` на отдельных partitions, затем выполнить metadata-only создание partitioned index без CONCURRENTLY.

**Active Recall:** Почему обычный индекс блокирует запись? Зачем concurrent build нужны два сканирования и ожидания? Почему нельзя запускать concurrent build внутри транзакции? Как обнаружить и убрать `INVALID` индекс? Когда обычный build предпочтительнее?
````

**Проверенные источники (официальная документация PostgreSQL 18):**
- https://www.postgresql.org/docs/18/sql-createindex.html (Building Indexes Concurrently)
- https://www.postgresql.org/docs/18/sql-reindex.html (Rebuilding Indexes Concurrently)

**Связанные темы:** PostgreSQL MVCC, lock modes, long-running transactions, migration runbooks, zero-downtime deployment, index-only scans, index maintenance cost.

---

## 30. `Java-Core.md` / `Spring-Boot.md` — Virtual Threads, Reactor vs Loom, Spring Boot (интенсив, 2026-11-15)

**Куда вставлять:** основную теорию — `Java-Core.md`, подраздел `Concurrency / Threads / Virtual Threads` (если такого нет, создать после обычных platform threads и executors); Spring Boot property и эксплуатационные нюансы — продублировать краткой ссылкой в `Spring-Boot.md` в разделе `Web / Threading / Configuration`. Не утверждать точные номера строк: свежая Wiki не сверена.

**Причина:** пользователь впервые изучает Virtual Threads; нужны фундамент, пример создания, конфигурация Spring Boot и честное сравнение с Reactor/WebFlux, включая версионно-зависимое pinning.

**Готовый текст для Wiki:**

````markdown
### Virtual Threads (Project Loom): когда и зачем

**Версии:** preview — Java 19/20; полноценная поддержка (JEP 444) — **Java 21**. Не Java 17. Virtual thread — обычный `java.lang.Thread` на уровне API, но **не привязан один-к-одному к OS/platform thread**. JVM выполняет множество virtual threads на сравнительно небольшом количестве **carrier threads** (по умолчанию планировщик на базе `ForkJoinPool`).

**Модель:** при поддерживаемой блокирующей операции (например, network I/O в JDK/совместимых библиотеках) JVM может **unmount** virtual thread с carrier; carrier продолжит другие задачи. Когда I/O завершается, virtual thread снова получает carrier и продолжает код после блокирующего вызова. Это не ускоряет сам SQL и не создаёт одновременное исполнение миллион CPU-bound операций. Число virtual threads может быть очень большим, но ограничено памятью, downstream capacity и прочими ресурсами. Стек virtual thread представлен chunk-ами/объектами в Java Heap и управляется динамически; некорректно обещать фиксированный размер «несколько KB» на каждый поток.

```java
// Java 21+: одна задача — один virtual thread
Thread t = Thread.ofVirtual().start(() -> {
    User user = userRepository.loadUser(42L); // blocking code
    System.out.println(user);
});
t.join();

// Обычно удобнее через ExecutorService:
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<User> future = executor.submit(() -> userRepository.loadUser(42L));
    User user = future.get();
}
```

**Практический Spring MVC пример БЕЗ явного `Executor`:** обычный синхронный endpoint можно оставить как есть — Spring Boot с поддерживаемым Servlet container использует virtual threads для обработки запросов после настройки ниже.

```java
@RestController
@RequiredArgsConstructor
class UserController {
    private final UserRepository repository;

    @GetMapping("/users/{id}")
    public User get(@PathVariable Long id) {
        // Обычный blocking JDBC / Spring Data JPA. Никаких Mono и newVirtualThreadPerTaskExecutor.
        System.out.println("virtual=" + Thread.currentThread().isVirtual());
        return repository.findById(id).orElseThrow();
    }
}
```

Контроллеру не нужна «виртуальная парадигма» и ручное создание `Executor`: исходный императивный код остаётся прежним. **Настройка не гарантирует**, что *все* пользовательские executors, сторонние библиотеки и компоненты WebFlux переключатся на виртуальные потоки. В существующем WebFlux/Netty pipeline работа event-loop остаётся реактивной; не следует автоматически запускать блокирующий JDBC на Netty event loop. Включение виртуальных потоков не снимает лимиты HikariCP/DB connections и не ускоряет CPU-bound задачи. Нужны измерения latency, throughput, connection pool wait и нагрузочное тестирование.

**Spring Boot 3.2+ / Java 21+:**

```yaml
spring:
  threads:
    virtual:
      enabled: true
  main:
    keep-alive: true # при необходимости не давать JVM завершиться,
                     # когда остались только daemon virtual threads
```

С этой настройкой поддерживаемый embedded servlet container (например, Tomcat) может обрабатывать запросы на virtual threads, и автоматически создаваемые task executors/schedulers Boot используют virtual threads. **Но не произвольный вручную определённый Executor bean**, и не вся библиотека автоматически начинает работать без блокировок. `spring.main.keep-alive` особенно релевантен приложениям с `@Scheduled` и отсутствующими non-daemon threads. Настройки размера обычных thread pools могут перестать влиять на virtual-thread execution — сверять с версией Spring Boot.

**Virtual Threads vs Reactor/WebFlux:**

| Аспект | Virtual Threads | Reactor / WebFlux | Мои заметки |
|---|---|---|---|
| Модель | Императивный последовательный код, `Thread` | Асинхронный `Mono`/`Flux` pipeline | |
| Ожидание I/O | Virtual thread паркуется/обычно unmount | Non-blocking callbacks / event loop | |
| Blocking JDBC | Естественно подходит; ждёт DB, но не обязан занимать carrier | Blocking JDBC нельзя выполнять на event loop; R2DBC или явный offloading | |
| Backpressure | Нет встроенного протокола Reactive Streams | `request(n)` и операторы потока | |
| Streaming и композиция | Возможны, но нужны свои механизмы управления | Сильная сторона Reactor | |
| CPU-bound задачи | Не повышают вычислительную параллельность | Также ограничены CPU и scheduler | |
| Дебаг/контекст | Привычный call stack, `ThreadLocal` осторожно | Reactor Context и асинхронный pipeline | |

**Выбор:** для типичного Spring MVC + blocking JDBC сервиса с высоким количеством I/O waits virtual threads — хороший кандидат (после нагрузочных тестов); для существующего Reactor/WebFlux приложения с non-blocking I/O, streaming, backpressure не стоит автоматически переписывать всё на Loom. Это не абсолютное «одно лучше другого».

**Критичные production нюансы:**
1. Virtual threads не снимают ограничения `HikariCP maximumPoolSize`, DB max connections, rate limits, file descriptors, CPU/RAM. Для 1000 запросов и пула на 20 connections одновременно выполнять SQL смогут не более ~20 запросов — остальные ждут.
2. **Pinning зависит от JDK.** В Java 21-23 blocking I/O внутри `synchronized` может удерживать carrier; в **Java 24+ JEP 491** существенно устранил pinning на `synchronized`/мониторах. Для native/foreign calls и некоторых других случаев pinning всё ещё возможен. Не учить устаревшее универсальное правило «с `synchronized` Virtual Threads нельзя». Для проблем проверять JFR / thread dumps и версию JDK.
3. Virtual threads обычно **не нужно pooling-овать** (create per task); ограничивать дорогие downstream operations отдельно — semaphore / connection pool / bulkhead.
4. Дорогой `ThreadLocal` на миллионах virtual threads может резко увеличить расход памяти. Virtual thread — daemon thread; JVM lifecycle проверять.

**Active Recall:** (1) Что такое carrier и когда virtual thread unmount? (2) Почему 1000 virtual threads не делают 1000 JDBC queries при pool=20? (3) Где нужен Reactor/backpressure? (4) Что изменилось с pinning в JDK 24? (5) Как включить виртуальные потоки в Spring Boot и зачем `keep-alive`?
````

**Проверенные источники:**
- OpenJDK/JDK virtual threads: https://dev.java/learn/new-features/virtual-threads/
- Oracle Java 21 virtual threads: https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html
- Oracle Java 24 / JEP 491: https://docs.oracle.com/en/java/javase/24/core/virtual-threads.html
- Spring Boot virtual threads: https://docs.spring.io/spring-boot/reference/features/spring-application.html
- Spring Boot Task Execution/Scheduling: https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html
- Reactor reference: https://projectreactor.io/docs/core/release/reference/reactiveProgramming.html

**Отдельно повторить позднее:** `ExecutorService`, `ThreadPoolExecutor` vs `ForkJoinPool`, work-stealing, common pool, `parallelStream()` и отличие пула carrier threads от обычного пула задач.

---

## 31. `Java-Core.md` — `WeakHashMap`, weak keys vs strong values и ClassLoader cache (интенсив, 2026-11-15)

**Куда вставлять:** `Java-Core.md`, раздел `Collections / Map / WeakHashMap` рядом с `HashMap` и `WeakReference`; дать перекрёстную ссылку из `JVM-(Memory-Leak).md` на ClassLoader leaks. Точные строки свежей Wiki не проверялись.

**Причина:** возник вопрос, зачем нужна `WeakHashMap`, если она держит weak reference на **ключ**, а не значение; отдельно разобрать, почему `WeakHashMap<String, Class<?>>` не является гарантированным лечением утечки ClassLoader.

**Готовый текст для Wiki:**

````markdown
### WeakHashMap: weak keys, strong values

`HashMap<K,V>` обычно удерживает и ключи, и значения через **strong references**. `WeakHashMap<K,V>` хранит **ключи через weak references**, а **значения — через strong references**. Если на ключ **вне WeakHashMap** не осталось strong references, GC вправе собрать ключ; запись затем удалится, и значение перестанет удерживаться этой записью. Это не мгновенная TTL/eviction: время зависит от GC и обслуживания внутренних очередей ссылок.

```java
Map<Object, String> cache = new WeakHashMap<>();
Object key = new Object();
cache.put(key, "metadata");
key = null; // нет strong reference на ключ вне map
// В будущем GC может очистить ключ, а map — удалить entry.
// Нельзя предсказывать конкретное время удаления.
```

**Для чего:** дополнительные metadata/association для объектов, жизненный цикл которых определяется другими владельцами, а кеш не должен удерживать их специально.

**Практический use case — вспомогательная диагностика плагинов (key = реальный ClassLoader, НЕ ID):**

```java
final class PluginDiagnostics {
    // Несколько потоков могут обращаться к диагностике.
    private final Map<ClassLoader, String> pluginNames =
        Collections.synchronizedMap(new WeakHashMap<>());

    void register(ClassLoader loader, String name) {
        pluginNames.put(loader, name);
    }

    String findName(ClassLoader loader) {
        return pluginNames.get(loader);
    }
}

// При загрузке плагина:
ClassLoader loader = createPluginClassLoader();
pluginManager.activate(loader); // другой компонент владеет loader, strong reference
diagnostics.register(loader, "billing-plugin");

// При выгрузке плагина:
pluginManager.deactivate(loader); // освобождает собственную strong reference
// ... закрыть ресурсы/остановить потоки плагина и убрать все иные strong references ...
loader = null;
// Теперь GC МОЖЕТ собрать ClassLoader, а WeakHashMap затем удалить запись.
// Никакой гарантии, что это произойдёт немедленно, нет.
```

**Почему полезно:** вспомогательный кеш не мешает GC выгрузить plugin ClassLoader после того, как настоящий владелец завершил lifecycle. Значение здесь — `String`, **не ссылающееся на ClassLoader**; иначе weak key может удерживаться через сильную ссылку значения. Для обязательного освобождения ресурсов/реестров предпочтительна явная очистка при unload, а не ожидание GC. `WeakHashMap` — не замена управлению lifecycle.

**Почему не `WeakHashMap<Long, User>` для обычного кеша по ID:** ключи `Long`/`String` могут создаваться на каждый запрос, становиться weakly reachable и исчезать из кеша непредсказуемо; интернированные/долго удерживаемые ключи, напротив, могут не исчезнуть вообще. Если нужен cache по бизнес-ID, лучше управлять временем/размером/инвалидацией (`Caffeine`, Redis, TTL), а не GC reachability.

**Важное:** `WeakHashMap` хранит ключи weakly, значения strongly и **не thread-safe**; `Collections.synchronizedMap(...)` — один из способов обеспечить внешнюю синхронизацию. Итерацию по обёрнутой map тоже следует синхронизировать вручную.


**Неочевидные ловушки:**
- `WeakHashMap<String, Class<?>>` ослабляет `String`-ключи, **а не `Class<?>`-значения**. Value может по-прежнему удерживать ClassLoader и метаданные класса в Metaspace.
- Если значение прямо или косвенно strongly ссылается на собственный ключ, цепочка `map → value → key` удерживает ключ, и weak-key eviction не сработает.
- `WeakHashMap` **не thread-safe**, в отличие от `ConcurrentHashMap`; нужна внешняя синхронизация при concurrent access.
- Если нужна явная управляемая выгрузка плагинов, предпочтительно удалять кешированные классы и закрывать ресурсы на `unload`, очищать `ThreadLocal`, callbacks/threads. `WeakReference<Class<?>>` можно рассмотреть при корректной модели владения, но это не замена lifecycle cleanup.

**Active Recall:** (1) Что именно ослабляет `WeakHashMap` — key или value? (2) Почему `WeakHashMap<String, Class<?>>` может не помочь от Metaspace leak? (3) Что произойдёт, если value strongly ссылается на key? (4) Гарантирует ли `WeakHashMap` удаление записи за N секунд?
````

**Источник:** Java API `WeakHashMap`: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/WeakHashMap.html

---

## 32. `Spring-Boot.md` / `Hibernate-JPA.md` — `@EntityGraph` НЕ гарантирует один SQL; OSIV=false, `LazyInitializationException` и DTO (интенсив, 2026-11-15)

**Куда вставлять:** раздел Spring Data JPA / Hibernate — Fetch Strategies, N+1, `@EntityGraph`, Transaction Boundaries / Open Session in View; точный путь файла и строки Wiki следует проверить. В `UPDATE.md` только план правок, исходные файлы Wiki не изменены.

**Причина:** на собеседовании разобрали N+1 и `LazyInitializationException`. Важно не превращать `@EntityGraph` в неправильное правило «всегда один SQL-запрос» и не рассчитывать, что возвращённая из репозитория entity автоматически содержит все LAZY associations.

**Готовый текст для Wiki:**

````markdown
### `@EntityGraph`: что гарантирует, а чего не гарантирует

`@EntityGraph(attributePaths = "items")` описывает **fetch plan** — какие связи/атрибуты нужно загрузить при операции. Это **не контракт на ровно один SQL-запрос** и не обещание, что Hibernate всегда сформирует один `JOIN`. Реальная стратегия зависит от Hibernate/JPA provider, версии, запроса, типа association и других fetch-настроек. В простом случае Hibernate может сделать JOIN, но корректность и стоимость надо проверять SQL-логами, Hibernate statistics и профилированием.

**Не гарантируется:**
- строго один SQL (возможны secondary selects и другие fetching strategies);
- отсутствие N+1 для всех остальных associations, не включённых в граф;
- корректная и дешёвая SQL-level pagination при `JOIN FETCH` коллекций (`OneToMany`): JOIN размножает строки; Hibernate может делать пагинацию в памяти или предупреждать/ошибаться в зависимости от настроек;
- отсутствие дублей SQL-строк и ограниченного объёма результата при нескольких `to-many` associations.

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    @EntityGraph(attributePaths = "items")
    List<Order> findAllByStatus(OrderStatus status);
}
```

Если нужен **контроль формы запроса**, рассмотреть `JOIN FETCH` (с оговорками про pagination), DTO projection, batch fetching (`@BatchSize` или `hibernate.default_batch_fetch_size`), двухшаговую загрузку ID страницы и associations. Не выставлять `FetchType.EAGER` повсюду ради избежания `LazyInitializationException`.

### `spring.jpa.open-in-view=false` и `LazyInitializationException`

При `spring.jpa.open-in-view=false` Hibernate Session/EntityManager не держится открытым специально до конца HTTP request. Если `@OneToMany(fetch = LAZY)` не инициализирована, а Jackson, JSP или шаблон попробует получить `order.getItems()` **после закрытия persistence context**, возникнет `LazyInitializationException`.

Важная ловушка: `@Transactional` только на repository/service method сама по себе НЕ гарантирует, что LAZY-коллекция доступна при последующей JSON-сериализации: транзакция/контекст закончились при выходе из метода. Repository `findAll()` не обязан заранее загрузить `items`.

Предпочтительный вариант для REST: **внутри сервисной транзакции загрузить необходимые associations и собрать DTO**, затем отдать DTO контроллеру:

```java
@Service
@RequiredArgsConstructor
class OrderService {
    private final OrderRepository repository;

    @Transactional(readOnly = true)
    public List<OrderDto> findOrders() {
        return repository.findAllWithItems().stream()
            .map(o -> new OrderDto(o.getId(),
                o.getItems().stream().map(OrderItemDto::from).toList()))
            .toList();
    }
}
```

`findAllWithItems()` здесь условный repository method с явно выбранным fetch plan (`JOIN FETCH` / `@EntityGraph`, по потребности). Для больших наборов данных не забывать про paging и размер коллекций.

OSIV=true позволяет LAZY-загрузку во время сериализации/рендеринга, **но не означает одну DB transaction на весь HTTP-запрос**. Риски: скрытые SQL из view/Jackson, N+1, неожиданная нагрузка и сложнее контролируемые транзакционные границы. Выключение OSIV не означает «сделать все associations EAGER» — нужно проектировать явный read model/fetch plan.

### Явный Entity → DTO mapper на уровне Service (важная практика)

**Не возвращать JPA entity напрямую из REST Controller как стандартный read model.** Контроллеру отдавать DTO, собранный в service layer, пока открыта нужная транзакция / persistence context. Маппер может быть ручным, MapStruct или другим — принцип важнее библиотеки.

```java
@Service
@RequiredArgsConstructor
class OrderService {
    private final OrderRepository repository;
    private final OrderMapper orderMapper; // например, MapStruct

    @Transactional(readOnly = true)
    public List<OrderDto> getOrders() {
        return repository.findAllWithItems().stream()
            .map(orderMapper::toDto) // тут допустим доступ к LAZY-полям
            .toList();
    }
}

@RestController
@RequiredArgsConstructor
class OrderController {
    private final OrderService service;

    @GetMapping("/orders")
    public List<OrderDto> getOrders() {
        return service.getOrders(); // Jackson сериализует DTO, не entity
    }
}
```

**Ключевой нюанс:** само наличие MapStruct/mapper **не решает** `LazyInitializationException` или N+1, если mapper вызван уже после закрытия Session либо если каждая association загружается отдельным SQL. Нужно *вместе* выбрать подходящий fetch plan / DTO projection, провести mapping внутри сервисной транзакции и контролировать количество SQL. `@Transactional` на сервисе не продлевает транзакцию до JSON-сериализации в контроллере. Для pageable list особенно внимательно выбирать fetch plan, чтобы `JOIN FETCH` коллекции не породил in-memory pagination.

**Active Recall:** (1) Гарантирует ли `@EntityGraph` один SQL и почему? (2) Почему `@Transactional` на service не спасает Jackson от `LazyInitializationException`? (3) Какие риски у `JOIN FETCH` + `Page<Order>`? (4) Почему DTO projection удобна для REST? (5) Чем OSIV отличается от одной длинной DB transaction?
````

**Источники:**
- Hibernate ORM 8 user guide, Entity graphs: https://docs.hibernate.org/orm/8.0/userguide/html_single/
- Hibernate ORM 6.4 user guide, fetching strategies / JPQL joins: https://docs.hibernate.org/orm/6.4/userguide/html_single/
- Hibernate ORM 6 introduction, lazy fetching and session lifetime: https://docs.hibernate.org/orm/6.2/introduction/html_single/

---

### №33 — PostgreSQL: B-tree Forward/Backward Index Scan, composite index и смешанный ORDER BY (добавить в PostgreSQL / Indexes / Query Planner)

**Ключевая мысль:** B-tree индекс хранит значения в заданном порядке. PostgreSQL может читать его **вперёд (Forward Index Scan)** или **назад (Backward Index Scan)**, но при обратном обходе составного индекса **обращаются направления всех колонок**, а не одной выбранной.

```sql
CREATE INDEX idx_orders_customer_created
    ON orders (customer_id ASC, created_at ASC);
```

| ORDER BY в запросе | Можно получить прямо из этого индекса? | Объяснение / мои заметки |
|---|---|---|
| `customer_id ASC, created_at ASC` | Да: Forward Scan | |
| `customer_id DESC, created_at DESC` | Да: Backward Scan | |
| `customer_id ASC, created_at DESC` | **Нет**, не чистым полным Index Scan | |
| `customer_id DESC, created_at ASC` | **Нет**, не чистым полным Index Scan | |

**Пример 1 — DESC по второй колонке при равенстве первой:**

```sql
SELECT * FROM orders
WHERE customer_id = 42
ORDER BY created_at DESC
LIMIT 10;
```

Исходный индекс `(customer_id ASC, created_at ASC)` подходит: в пределах фиксированного `customer_id=42` записи уже отсортированы по `created_at`; можно читать подходящий диапазон **назад**, получать последние 10 строк без отдельного `Sort`. Query planner не обязан выбрать именно такой план, если стоимость альтернатив ниже.

**Пример 2 — смешанные направления на всей таблице:**

```sql
SELECT * FROM orders
ORDER BY customer_id ASC, created_at DESC;
```

Обычный индекс `(customer_id ASC, created_at ASC)` не обеспечивает такой **полный** порядок простым Forward/Backward Scan. Можно создать индекс с нужными направлениями:

```sql
CREATE INDEX idx_orders_customer_created_desc
    ON orders (customer_id ASC, created_at DESC);
```

Либо планировщик может выбрать `Index Scan` по старому индексу для части порядка (`customer_id ASC`) и затем `Incremental Sort` внутри групп customer_id; или иной план с обычной сортировкой. **«Нельзя избежать всей сортировки» ≠ «индекс вообще не используется».** Проверять фактический план через `EXPLAIN (ANALYZE, BUFFERS)` при безопасной нагрузке.

**NULLS нюанс:** B-tree индекс с `ASC` по умолчанию использует `NULLS LAST`, а Backward Scan соответствует `DESC NULLS FIRST`. Явные `NULLS FIRST/LAST` могут изменить пригодность индекса для `ORDER BY`; смотреть точные условия запроса.

**Active Recall:**
1. Для `(a ASC, b ASC)` назови направления сортировки при Forward и Backward Scan.
2. Почему `WHERE a=42 ORDER BY b DESC LIMIT 10` может использовать `(a,b)` без Sort?
3. Почему `ORDER BY a ASC, b DESC` не обеспечивается чистым Backward Scan по `(a ASC,b ASC)`?
4. Что делает `Incremental Sort` и что означает `Presorted Key` в EXPLAIN?
5. Какие дополнительные факторы заставят planner выбрать Seq Scan + Sort, даже если подходящий индекс существует?

**Источники:**
- PostgreSQL, *Indexes and ORDER BY*: https://www.postgresql.org/docs/current/indexes-ordering.html
- PostgreSQL, *Using EXPLAIN*, Incremental Sort: https://www.postgresql.org/docs/current/using-explain.html

---

### №34 — Kafka Producer Durability: `acks`, `replication.factor`, ISR и `min.insync.replicas` (добавить в Kafka / Producer / Reliability)

**Шпаргалка L + F (вынести сразу в начало блока Kafka Reliability и выделить в оригинальной Wiki):** `ISR = leader + in-sync followers`. **Leader тоже является replica и входит в ISR**. При `min.insync.replicas=2` достаточно **leader + 1 follower**, а не leader + 2 followers. `replication.factor=3` — три копии *всего*, включая leader. Для `acks=all` все члены текущего ISR должны подтвердить запись, а размер ISR должен быть не меньше `min.insync.replicas`. Если ISR = {L,F1}, запись может быть успешной; если ISR = {L}, запись с `acks=all` не может успешно подтвердиться при minISR=2. Это определение нужно сделать видимым в первых 3–5 строках в `Kafka.md` рядом с ISR; добавить небольшой рисунок/таблицу и closed-book проверку.

**Ключевая идея:** `replication.factor` задаёт **общее** количество replicas для partition; ISR (*in-sync replicas*) — множество replicas, считающихся достаточно синхронизированными с leader, **включая leader**. `min.insync.replicas` — **минимально допустимое** количество членов ISR для успешной записи при `acks=all`. Параметр `acks=all` означает, что для успешного ответа должны подтвердить запись **все участники текущего ISR**, а не просто `min.insync.replicas` штук (при обычной семантике Kafka без специальных ELR-режимов).

Пример:

```properties
# Topic
replication.factor=3
min.insync.replicas=2

# Producer
acks=all
```

| Состояние ISR | Сможет ли запись с `acks=all` завершиться успешно? | Почему / мои заметки |
|---|---|---|
| 3 реплики (leader + две followers) | Да, если подтвердят все три | `acks=all` ждёт все ISR, не только две |
| 2 реплики (leader + одна follower) | Да, если подтвердят обе | Требование `min.insync.replicas=2` выполнено |
| 1 реплика (только leader) | **Нет** | ISR меньше `min.insync.replicas=2` |

**Ошибки:** `NotEnoughReplicasException` — недостаточно ISR до принятия записи; `NotEnoughReplicasAfterAppendException` — ISR сократился после того, как запись была добавлена лидером, но до выполнения гарантий подтверждения. Во втором случае состояние записи может быть неоднозначным с точки зрения producer; бездумный повтор способен породить дубликат на уровне бизнес-эффектов. Разбираться с retries, producer idempotence и idempotent consumers отдельно.

**Чем отличаются `acks`:**

| Producer `acks` | Что означает | Главный риск / мои заметки |
|---|---|---|
| `0` | Producer не ждёт подтверждения broker | Потеря записи может остаться незамеченной |
| `1` | Достаточно подтверждения leader | Leader может упасть прежде, чем запись скопируется на followers |
| `all` / `-1` | Запись подтверждают все текущие ISR; учитывается `min.insync.replicas` | При нехватке ISR запись отклоняется ради durability; меньше availability |

**Важные ограничения:** `replication.factor=3` не означает, что все три copies обязательно участвуют в текущей записи: смотрим на размер ISR. `min.insync.replicas=2` не делает replication синхронной в смысле отдельного 2PC/консенсуса между произвольными внешними системами и не гарантирует сохранность в любом мыслимом failure scenario. Настройки повышают durability ценой availability при отказах. Producer idempotence помогает избежать дублирования при retries в поддерживаемом контексте Kafka, но **не делает внешние PostgreSQL side effects exactly-once**. В версиях Kafka с включённым Eligible Leader Replicas (ELR) детали `min.insync.replicas` следует сверять с документацией конкретного кластера.

**Production scenario:** Topic RF=3, minISR=2, `acks=all`. Две followers вышли из ISR, остался один leader. Producer получит ошибку (`NotEnoughReplicas...`) и не сможет подтвердить запись. Если остались две in-sync replicas — запись возможна после подтверждения обеих. Следует мониторить UnderMinIsrPartitionCount, ISR shrink/expand, ошибки producer, latency и broker health; не решать проблему автоматическим уменьшением `min.insync.replicas` без оценки риска потери данных.

**Active Recall:**
1. RF=3, minISR=2, `acks=all`, ISR содержит все три replica. Сколько acknowledgements требуется для успеха?
2. RF=3, minISR=2, `acks=all`, осталось две ISR — запись возможна? Что с одной?
3. Почему `acks=1` при том же topic config может дать более слабую durability?
4. Чем различаются `NotEnoughReplicas` и `NotEnoughReplicasAfterAppend`?
5. Почему эти настройки не дают exactly-once для PostgreSQL?

**Источник (официальная документация Kafka):** https://kafka.apache.org/43/configuration/topic-configs/ (`min.insync.replicas`).

---


---

## 35. PostgreSQL — MVCC vs UNIQUE constraint: конкурентные INSERT при READ COMMITTED (2026-11-21)

**Куда вставлять в Wiki:** PostgreSQL → Transactions / MVCC / Unique Indexes / Idempotent Consumer. Это важное дополнение к Kafka + PostgreSQL processed-events pattern.

### Ключевая идея

`READ COMMITTED` означает, что **обычный `SELECT` не видит незакоммиченные строки других транзакций**. Однако `PRIMARY KEY` и `UNIQUE` обеспечиваются **уникальным индексом** и должны учитывать конкурирующие незавершённые вставки; иначе две транзакции могли бы успешно закоммитить одинаковый ключ.

**Это разные механизмы:** snapshot visibility у MVCC и проверка уникальности при `INSERT`. Не делать вывод «строки пока не видно, значит, обе транзакции могут вставить её и закоммитить».

### Пример: идемпотентный Kafka consumer, два Spring Boot pod'а

```sql
CREATE TABLE accounts (
    id BIGINT PRIMARY KEY,
    balance NUMERIC NOT NULL
);

CREATE TABLE processed_events (
    event_id BIGINT PRIMARY KEY,
    account_id BIGINT NOT NULL,
    amount NUMERIC NOT NULL
);
```

Обработчик использует **одну PostgreSQL transaction** для записи маркера и изменения баланса. Следующий SQL иллюстрирует порядок операций; Java-сервис с `@Transactional` должен откатывать всю транзакцию при ошибке.

```sql
BEGIN;

INSERT INTO processed_events (event_id, account_id, amount)
VALUES (123, 42, 100)
ON CONFLICT (event_id) DO NOTHING
RETURNING event_id;

-- Если INSERT вернул одну строку: обновляем баланс.
UPDATE accounts
SET balance = balance + 100
WHERE id = 42;

COMMIT;
```

**ВАЖНО:** `UPDATE` выше выполняется **только если INSERT вернул одну строку**. Если `RETURNING` пустой (конфликт), пропускаем изменение баланса, завершаем транзакцию. Если аккаунт не найден или произошла ошибка, **ROLLBACK**, а не COMMIT маркера. Kafka offset подтверждаем после успешного DB commit.

### Что происходит при действительно одновременной вставке

| Момент | Transaction A | Transaction B |
|---|---|---|
| 1 | `BEGIN`; `INSERT event_id=123` успешен, но **не COMMIT** | `BEGIN` |
| 2 | Строка ещё не видна обычному `SELECT` из B | `INSERT event_id=123` встречает конфликтующий ключ в unique index и **ожидает исход A** |
| 3а | A обновляет balance и делает `COMMIT` | B после ожидания видит подтверждённый конфликт: `ON CONFLICT DO NOTHING`, **0 строк**; balance не обновляет |
| 3б | **Альтернативный исход:** A делает `ROLLBACK` | B после ожидания может вставить `123`, изменить balance и `COMMIT` |

**Почему ожидание возможно, хотя `READ COMMITTED` ничего «не видит»?** Проверка unique index должна взаимодействовать с состоянием конфликтующей транзакции. PostgreSQL ждёт её завершения, чтобы понять, может ли ключ существовать как валидная строка. Это не обычное чтение через snapshot. Документация отдельно отмечает, что `ON CONFLICT DO NOTHING` может не вставить строку из-за другой транзакции, чей результат не виден снимку текущего `INSERT`.

**Нюанс:** `UNIQUE` / `PRIMARY KEY` обычно проверяются немедленно для `NOT DEFERRABLE` constraints; `ON CONFLICT` работает с подходящим неоткладываемым уникальным арбитром. Здесь не нужно специально повышать isolation до `SERIALIZABLE` или пытаться `SELECT ... FOR UPDATE` несуществующей строки. `existsById` → `save` само по себе не атомарно.

**Пределы гарантии:** дедупликация распространяется на один стабильный `event_id`, а не на все мыслимые бизнес-дубликаты; повторные события должны иметь **тот же** ID. Если под одним ID прислали отличающийся payload, нужно отдельно определить политику проверки и обработки. Атомарность охватывает операции **в этой PostgreSQL**, но не внешние HTTP-платежи или сам Kafka offset.

### Что ответить на интервью

> Для idempotent Kafka consumer делаю `processed_events(event_id PRIMARY KEY)`. В одной DB transaction сначала `INSERT ... ON CONFLICT DO NOTHING RETURNING`, потом, только при успешной вставке, `UPDATE accounts`, затем commit. Конкурентный `INSERT` ждёт исход незавершённой транзакции из-за unique index, даже на `READ COMMITTED`. При rollback первой вторая сможет обработать событие. Kafka offset подтверждаю после DB commit.

### Active Recall — без конспекта

1. Почему `SELECT WHERE event_id=123` в транзакции B возвращает 0 строк, но `INSERT event_id=123` всё равно может блокироваться?
2. Что произойдёт с B, если A закоммитит? А если откатится?
3. Почему `existsById()` перед `save()` без unique constraint не защищает от race?
4. Почему `@Transactional` должен включать и INSERT маркера, и UPDATE баланса?
5. Почему Kafka producer idempotence и key-based partitioning не заменяют эту защиту?

**Официальная документация:**
- https://www.postgresql.org/docs/18/transaction-iso.html — `READ COMMITTED` и `ON CONFLICT DO NOTHING` при invisible conflict.
- https://www.postgresql.org/docs/18/index-unique-checks.html — проверка уникальности при конкурирующих транзакциях.


---

## 36. `Spring-Boot.md` — `@Transactional`: checked vs unchecked exceptions, rollback rules (вопрос 35, 2026-11-21)

**Место в исходной Wiki:** раздел Spring Transactions / `@Transactional`, сразу рядом с rollback semantics и `rollbackFor`. **Исходную Wiki не меняли**; номер строки не подтверждён.

**Пробел по Active Recall:** пользователь помнил, что поведение зависит от `rollbackFor`, но не смог уверенно воспроизвести default и сверился с Google. Нужен новый закрытый вопрос с кодом позднее. Не путать с `propagation` и `isolation`.

### Правила по умолчанию

При использовании Spring `@Transactional` через Spring proxy и отсутствии специальных rollback rules:

| Что покинуло transactional method | Поведение по умолчанию |
| --- | --- |
| `RuntimeException` (unchecked) | Rollback |
| `Error` | Rollback |
| `IOException` или другая checked `Exception` | Commit, **если транзакция не помечена rollback-only** |
| Исключение поймано и не вышло из transactional method | Обычно метод завершается нормально; по одному лишь факту catch Spring не обязан делать rollback (но ресурс/вложенный транзакционный участник мог уже пометить rollback-only) |

```java
@Transactional
public void createOrder() throws IOException {
    orderRepository.save(new Order());
    throw new IOException("External service failed");
}
// В типичной настройке БД изменения будут COMMIT, несмотря на исключение наружу.

@Transactional(rollbackFor = IOException.class)
public void createOrderWithRollback() throws IOException {
    orderRepository.save(new Order());
    throw new IOException("External service failed");
}
// IOException теперь вызывает ROLLBACK.
```

`rollbackFor = Exception.class` — откатывать также при checked exceptions; `noRollbackFor` — явно исключить тип из правил rollback. Правила по конкретным типам предпочтительнее строковых шаблонов `rollbackForClassName`.

**Версионная оговорка (Spring Framework 6.2+):** `@EnableTransactionManagement(rollbackOn = ALL_EXCEPTIONS)` позволяет глобально выбрать rollback для checked exceptions. Без изменения политики стандартное поведение остаётся rollback на unchecked и `Error`.

**Production-смысл:** переводить каждое checked исключение в `RuntimeException` только ради rollback — не универсальная архитектурная рекомендация. Решать по контракту API и бизнес-семантике ошибки; сохранять cause, определять retryability и следить, что исключение не теряется при catch. При ошибке внешнего HTTP-вызова rollback PostgreSQL не отменяет внешние side effects.

### Не путать Kafka consumer настройки

`auto.offset.reset` — выбор стартовой позиции **при отсутствии валидного committed offset** (а также когда он вне доступного диапазона). Это **не** `enable.auto.commit`: второй параметр определяет, коммитит ли consumer offsets автоматически по таймеру. Пример новой группы с `earliest` → ранний доступный offset; существующей группы с committed `750` → `750`. Полное объяснение уже есть в разделе **№21** — не копировать его второй раз.

### Active Recall

1. При каких типах исключений Spring откатывается по умолчанию?
2. Что меняет `rollbackFor = IOException.class`?
3. Если RuntimeException перехватили внутри `@Transactional` и не пробросили наружу, обязателен ли rollback?
4. Как настроить глобальный rollback для checked exceptions в Spring Framework 6.2+?
5. Чем `auto.offset.reset` отличается от `enable.auto.commit` в Kafka consumer?

**Документация:** https://docs.spring.io/spring/reference/6.2/data-access/transaction/declarative/annotations.html и https://docs.spring.io/spring-framework/docs/6.2.x/javadoc-api/org/springframework/transaction/annotation/Transactional.html


---

## 37. `Redis.md` — Redis Streams с нуля: consumer groups, PEL, XACK, retry и idempotency (вопросы 36–37, 2026-11-21)

**Место в исходной Wiki:** раздел Redis Streams / Consumer Groups, либо новый подраздел рядом с Redis data structures и messaging. Оригинальную Wiki **не изменяли**, точный номер строки не подтверждён.

**Диагностика:** пользователь ранее не изучал Redis Streams и по аналогии с Kafka предположил, что второй consumer **автоматически** получит сообщение после падения первого. Это неверно для обычного чтения новых сообщений (`XREADGROUP ... >`). На следующий production-сценарий правильно сказал «нужна DB idempotency», но без реализации. Это **новая тема**, а не забытая освоенная механика.

### Краткая модель

Redis Stream — упорядоченный журнал записей с ID вида `1730000000000-0`. `XADD` добавляет запись; consumer groups позволяют разным consumers в **одной группе** распределять между собой новые сообщения. Несколько consumers могут работать одновременно — это не active/passive схема.

| Команда | Что делает | Ключевой нюанс |
| --- | --- | --- |
| `XADD` | Записывает событие в Stream | Redis message ID ≠ обязательно стабильный бизнесовый `eventId` |
| `XGROUP CREATE` | Создаёт consumer group | `0` читает существующую историю, `$` — только новые сообщения после создания группы |
| `XREADGROUP ... >` | Получает **новые** сообщения для consumer group | Полученное сообщение становится *pending* до подтверждения; не подхватывает чужие зависшие pending автоматически |
| `XPENDING` | Показывает PEL (Pending Entries List) | Pending = доставлено consumer, но не подтверждено |
| `XAUTOCLAIM` | Передаёт другому consumer зависшие pending после `min-idle-time` | Появился в Redis 6.2; надо организовать recovery worker / цикл reclaim |
| `XACK` | Убирает сообщение из PEL группы после успешной обработки | **Не удаляет** сообщение из самого Stream |

### Практический сценарий: один consumer упал

```redis
XGROUP CREATE orders:events order-processors 0 MKSTREAM
XADD orders:events * eventId 123 orderId 456 status PAID

# Consumer 1 — новые записи
XREADGROUP GROUP order-processors consumer-1 COUNT 10 STREAMS orders:events >
# Consumer 1 начал обработку, упал ДО XACK.

XPENDING orders:events order-processors
# Для consumer-2 обычный XREADGROUP ... > вернёт только НОВЫЕ записи,
# а не pending запись consumer-1.

# Recovery: reclaim после 30 секунд простоя
XAUTOCLAIM orders:events order-processors consumer-2 30000 0-0 COUNT 10

# После успешной обработки:
XACK orders:events order-processors <redis-message-id>
```

`XAUTOCLAIM` возвращает cursor: если pending записей много, повторять обход, пока не просмотрим нужные части PEL. `min-idle-time` следует выбирать с учётом максимальной нормальной длительности обработки: если значение слишком маленькое, можно забрать сообщение у **ещё живого, но медленного** consumer и начать параллельную обработку. Recovery / retry — **логика приложения**, не автоматический rebalancing Kafka.

В Redis 8.4+ есть дополнительная опция `XREADGROUP ... CLAIM min-idle-time`, позволяющая совмещать получение сообщений и reclaim; **не считать её доступной на старых версиях Redis**. Точный контракт проверять для используемой версии.

### Идемпотентная обработка с PostgreSQL (at-least-once effect)

**Сценарий:** Consumer 1 получил событие, закоммитил заказ в PostgreSQL, упал до `XACK`. Consumer 2 использовал `XAUTOCLAIM`, получает ту же запись повторно. Без защиты неидемпотентное изменение (например, `balance = balance + 100`) может выполниться дважды.

Таблица маркеров (пример числовых business IDs):

```sql
CREATE TABLE processed_events (
    event_id BIGINT PRIMARY KEY,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Алгоритм **одной DB transaction**:

```sql
BEGIN;
INSERT INTO processed_events(event_id)
VALUES (:eventId)
ON CONFLICT (event_id) DO NOTHING;
-- если row count = 1:
UPDATE orders SET status = :newStatus WHERE id = :orderId;
-- убедиться, что нужная строка обновлена, иначе ROLLBACK
COMMIT;
-- ТОЛЬКО после успешного DB COMMIT -> XACK <redis-message-id>.
```

Если `INSERT` вернул 0 строк, обработка уже закоммичена другой транзакцией: допустимо не повторять бизнесовый side effect и подтвердить (`XACK`) дубликат. При rollback основной транзакции marker тоже откатывается и retry может выполнить действие. Unique constraint защищает и от **конкурентного** повторного выполнения в разных экземплярах приложения при `READ COMMITTED`.

**Отличать IDs:** Redis Stream message ID назначается конкретной записи. Если один бизнес-event повторно публикуют через другой `XADD`, он получает другой Redis ID. Для дедупликации такого случая нужен **стабильный business `eventId`** в полях события, а не только Redis message ID.

**Delivery guarantees:** между PostgreSQL COMMIT и Redis `XACK` нет общей atomic transaction. Crash между ними создаёт redelivery — идемпотентность обязательна. `XACK` до commit рискует потерей бизнес-эффекта при сбое БД. Потеря/обрезка самих записей Redis (replication/failover/retention, `XTRIM`/`XDEL`) — отдельный риск: PEL не заменяет политику долговечности и удержания payload. Для повторных ошибок потребуются retry policy, ограничение числа попыток, мониторинг PEL/idle/delivery count и собственный DLQ / parking-stream workflow.

### Сравнение с Kafka

| Ситуация | Kafka consumer group | Redis Streams consumer group |
| --- | --- | --- |
| После выдачи сообщения | Consumer продвигает локальную позицию; committed offsets хранятся отдельно | Запись появляется в PEL конкретного consumer группы |
| Crash до подтверждения | Новый владелец partition может перечитать после последнего committed offset | Pending остается за прежним consumer; нужен `XAUTOCLAIM` или другая recovery-логика |
| Подтверждение | Commit offset (позиция следующего сообщения) | `XACK` конкретного Redis message ID |
| Повторная обработка DB side effect | Нужна идемпотентность | Нужна идемпотентность |

### Active Recall (без подсказок)

1. Если consumer получил через `XREADGROUP ... >` и упал до `XACK`, где хранится сообщение и получит ли его второй consumer автоматически?
2. Различие `XPENDING`, `XAUTOCLAIM`, `XACK`; удаляет ли `XACK` payload из Stream?
3. Что будет при `min-idle-time=1000ms`, если обычная обработка занимает 5 секунд?
4. Почему Redis message ID не всегда подходит как deduplication key бизнес-события?
5. Где должна заканчиваться PostgreSQL transaction относительно `XACK`? Что если crash после commit и до ack?
6. Почему нужно следить за trimming и retention в stream, а не только за PEL?

**Документация Redis (проверено 2026-11-21):**
- https://redis.io/docs/latest/commands/xreadgroup/
- https://redis.io/docs/latest/commands/xpending/
- https://redis.io/docs/latest/commands/xautoclaim/
- https://redis.io/docs/latest/commands/xack/

## 38. Redis / Caching — Cache Stampede (Dogpile), Single Flight и защита от одновременных Cache Miss (2026-11-21)

**Куда вставить:** основной раздел Redis / Caching (поблизости от Cache Aside, TTL, Redis locks); в System Design / Caching сделать ссылку на этот блок и таблицу trade-offs. Исходная Wiki не изменена.

**Production-сценарий:** `product:42` — очень популярный ключ. TTL одновременно истёк, пришло 1000 HTTP-запросов. Если каждый независимый `cache.get` обнаружит miss и вызовет `repository.findById`, получится до 1000 одинаковых запросов к PostgreSQL. Это **cache stampede / dogpile**. Состояние может усугубить одновременное истечение TTL многих ключей (*cache avalanche*; случайные TTL jitter помогают против синхронного expiry).

**Single Flight / Request Coalescing:** для одного ключа запускаем одну загрузку, а остальных ждём ограниченное время (или возвращаем stale value при допустимости). Внутри одного Java-процесса можно координировать загрузки через per-key `CompletableFuture`, loading cache вроде Caffeine или per-key lock. **Java `synchronized` не координирует несколько pod'ов.** Между pod'ами можно использовать Redis lease:

```redis
SET lock:product:42 <random-unique-token> NX PX 5000
```

- Успешно получивший lock **ещё раз** проверяет cache (double-check), читает БД, записывает значение с TTL, затем освобождает lock только если token совпадает (Lua compare-and-delete или документированная атомарная команда подходящей версии Redis).
- Остальные не штурмуют PostgreSQL: ждут с **bounded backoff + jitter**, пробуют cache повторно, имеют timeout/fallback; если разрешено, могут получить stale value.
- Нельзя безусловно делать `DEL lock:product:42`: lease мог истечь, после чего lock получил другой процесс.
- Если DB load дольше lease TTL, возможен второй loader. Если владелец умер, lock должен исчезнуть по TTL. Redis failover и network partitions тоже влияют на гарантию; **Single Flight — защита от нагрузки, не транзакционная гарантия «ровно один SQL»**.
- Параллельные *разные* ключи загружаются независимо; глобальная очередь для всех ключей может стать bottleneck.

**Дополнительные подходы:** TTL jitter; раннее обновление популярных ключей (refresh-ahead); stale-while-revalidate (soft TTL для обновления, hard TTL как предел устаревания); stale-if-error, если бизнес допускает старые данные; rate limit / semaphore на загрузку из БД; negative caching отсутствующих ключей с коротким TTL (защита от cache penetration), осторожно с последствиями новых данных.

| Механизм | Польза | Ограничения | Мои заметки |
| --- | --- | --- | --- |
| Local per-key single flight | Простота в одном JVM | Не работает между pod'ами | |
| Redis lock `SET NX PX` | Координация pod'ов | TTL, ownership, Redis faults, ожидание | |
| TTL jitter | Снижает одновременное истечение | Не устраняет горячий одиночный ключ | |
| Stale-while-revalidate | Низкая latency при refresh | Допускает stale reads | |
| Refresh-ahead | Греет hot keys | Лишняя работа при спадe популярности | |

**Сценарий для ответа на интервью:** 1000 requests → 1 key → cache miss → один loader с per-key lock и double-check → PostgreSQL → cache.set → остальные получают value; обязательно назвать bounded wait, lock timeout, fallback, race и метрики `cache_hit_ratio`, `db_load`, `lock_wait`, `stale_served`.

## 39. Redis / Caching + Spring / PostgreSQL — Cache Invalidation и race conditions (2026-11-21)

**Куда вставить:** Redis / Caching — основной раздел; System Design / Caching — сравнительная таблица и consistency trade-offs; Spring / Transactions — короткая ссылка на post-commit invalidation. В исходной Wiki эти дополнения ещё не внесены.

**Cache Aside:** читать Redis; при miss читать БД и записывать в Redis с TTL; при update менять DB и инвалидировать Redis key. Опасно удалять ключ **до PostgreSQL COMMIT**:

```
Writer                         Reader
BEGIN
UPDATE users SET name='Bob'
DEL user:42
                               GET user:42 -> MISS
                               SELECT PostgreSQL -> 'Alice' (READ COMMITTED)
                               SET user:42 = 'Alice'
COMMIT                         # Redis содержит Alice, DB содержит Bob
```

**Сбой Redis:** если `redis.delete` внутри `@Transactional` выбросил unchecked exception и оно вышло из proxy method, Spring обычно откатит DB write, хотя сама Redis-операция не участвует в DB transaction. Наоборот, если Redis DEL успел пройти, а DB затем откатилась, Redis не «откатит» DEL. Это может без причины связать доступность основной бизнес-записи с доступностью кеша.

**Первый шаг исправления:** инвалидировать **после успешного DB COMMIT**, например с `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` или соответствующим `TransactionSynchronization`. Это исключает конкретную гонку *delete before commit*, но само по себе **не обеспечивает строгую согласованность**: Reader может прочитать старые данные до Writer commit, а записать их в Redis уже после Writer post-commit delete (late stale fill). Падение процесса между DB COMMIT и инвалидацией тоже оставляет старый cache.

```
Reader                           Writer
GET Redis -> MISS
SELECT DB -> Alice
                                 UPDATE DB -> Bob, COMMIT
                                 DEL user:42
SET Redis -> Alice               # stale re-population после DELETE!
```

**Приёмы управления риском:**

- Для bounded staleness: TTL + post-commit invalidation + retries/monitoring; допустимый уровень устаревания задаёт бизнес, не Redis.
- Для надёжного delivery invalidation: transactional outbox (запись события в той же DB transaction), отдельный publisher/CDC, idempotent invalidation consumer; требует продуманного ordering и retry, не даёт «мгновенную атомарность» DB/Redis.
- Для защиты от late stale fill: версии записей / versioned cache keys, fencing / version-aware CAS при записи в cache, протокол сравнения версии с авторитетным источником; проектировать последовательность и способ получения актуальной версии, иначе простой `SET` всегда способен затереть новое старым.
- Cache update/write-through создают две записи в независимые системы; при сбое между ними нужна стратегия repair/retry, говорить «строгая консистентность автоматически гарантирована» **нельзя**.
- Для баланса и критичных read-after-write сценариев: понять бизнес-требования; можно не использовать eventual cache для проверки прав/баланса/доступных средств, читать authoritative DB или поддерживать специально спроектированные consistency guarantees.

| Паттерн | Как работает | Trade-off | Мои заметки |
| --- | --- | --- | --- |
| Cache Aside / Lazy Loading | На miss читает DB; при записи инвалидирует | Прост, но stampede + stale-fill races | |
| Write-Through | Пишет в DB и cache при update | Больше write-latency, **нет общей атомарности** | |
| Write-Behind / Write-Back | Сначала cache, затем асинхронно DB | Быстро, но есть риск потери неподтверждённого DB-write | |
| Write-Around | Пишет сразу в DB без cache; данные кешируются при чтении | Удобно для редко читаемых записей, первый read — miss | |
| Stale-While-Revalidate | Можно временно вернуть stale и перезагрузить фоновой задачей | Лучшая latency ценой возможного устаревания | |
| Event-driven invalidation + Outbox | DB commit и durable event, затем удаление/обновление cache | Надёжная доставка, но eventual consistency и lag | |

**Особо проверить в исходном уроке System Design «Повышение отзывчивости»:** формулировка «Write-Through = гарантированная консистентность» слишком сильная для отдельных PostgreSQL и Redis без атомарного протокола. Исправить на «уменьшает окно рассогласования в обычном случае; отказы между двумя записями требуют repair strategy».

## 40. Redis / System Design — Multi-region Redis, failover и требования к консистентности (2026-11-21)

**Куда вставить:** Redis / Replication + System Design / Multi-region / Disaster Recovery.

- Различать: Redis OSS replication + Sentinel (failover внутри replica set), Redis OSS Cluster (sharding + local failover) и **Redis Software/Cloud Active-Active** (отдельная multi-region CRDT/eventually-consistent модель, доступность зависит от edition/configuration). Обычный Redis Cluster **не даёт автоматически strong consistency между географическими регионами**.
- Определить **RPO** (сколько данных можно потерять) и **RTO** (сколько времени восстанавливаться), допустимость stale reads/writes, network partition поведение, read locality, собственный источник истины (обычно DB), routing traffic между регионами, DNS/proxy/client failover.
- Асинхронная репликация допускает потерю последних записей при failover. `WAIT` не превращает Redis в CP/strongly consistent store.
- При полном падении региона: нужна отдельная DR-стратегия (другой регион, доступные реплики, маршрутизация клиентов, cache warm-up, разгрузка DB); не предполагать, что Sentinel в одном регионе автоматически поднимет отдельный Redis Cluster в другом.
- Для нескольких независимых Redis caches в разных регионах — паттерны invalidation events / CDC и локальный TTL, явная **eventual consistency**; для Active-Active необходимо учитывать conflict resolution и availability trade-offs.

**Active Recall:**
1. Один ключ с 1000 Cache Miss: как получить максимум одну *одновременно* активную загрузку на pod и между pod'ами? Какие ограничения у lease?
2. Почему `DEL` до DB COMMIT приводит к stale cache при `READ COMMITTED`?
3. Почему post-commit invalidation сама по себе не закрывает гонку поздней записи в cache?
4. Чем Write-Through отличается от Outbox invalidation? Почему нет автоматической атомарности?
5. Какие вопросы про RPO/RTO нужно задать до проектирования multi-region Redis?

**Источники (2026-11-21):**
- https://redis.io/docs/latest/develop/use-cases/cache-aside/
- https://redis.io/docs/latest/develop/use-cases/cache-aside/java-lettuce/
- https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html
- https://redis.io/docs/latest/operate/oss_and_stack/management/replication/
- https://redis.io/docs/latest/operate/rs/databases/active-active/

---


---

## 41. PostgreSQL — аномалии конкурентных транзакций, READ COMMITTED / REPEATABLE READ / SERIALIZABLE (вопрос 41, 2026-11-22)

**Место в исходной Wiki:** PostgreSQL / Transactions / Isolation levels / MVCC. Добавить рядом с описанием уровней изоляции: **не полагаться только на SQL-standard таблицу**, отделить реальное поведение PostgreSQL. Оригинальная GitHub Wiki этим UPDATE не изменяется.

**Диагностика:** пользователь самостоятельно вспомнил Lost Update, Non-repeatable Read, Phantom Read, спрашивал о Serialization Anomaly и её isolation-level; в задаче с параллельным `SELECT balance=1000`, `UPDATE balance=900; COMMIT` (A), затем `UPDATE balance=800; COMMIT` (B) правильно узнал, что одно списание потеряется, но назвал финальный результат случайным вместо **800** по заданному порядку и не назвал способ предотвращения. **3/5, closed-book, низкая уверенность в деталях.** Разрозненные знания; нужна таблица + проверка несколькими interleavings.

### Шпаргалка: аномалии и уровни изоляции в PostgreSQL

| Аномалия/феномен | READ COMMITTED | REPEATABLE READ (PostgreSQL) | SERIALIZABLE |
|---|---|---|---|
| Dirty Read: прочитал чужой *uncommitted* write | Нет | Нет | Нет |
| Non-repeatable Read: повторный `SELECT` той же строки увидел другое committed значение | Да | Нет | Нет |
| Phantom Read: повторный предикатный `SELECT` вернул другой набор строк | Да | **Нет в PostgreSQL** | Нет |
| Serialization Anomaly: итог concurrent committed transactions не соответствует никакому последовательному порядку | Да | **Да** (например, Write Skew) | **Нет** для успешно committed; возможен abort `40001` |

**Критически важно:** PostgreSQL `READ UNCOMMITTED` фактически ведёт себя как `READ COMMITTED`. По SQL-стандарту Phantom Read при `REPEATABLE READ` может быть разрешён, **но PostgreSQL не допускает его**: там используется Snapshot Isolation. Отсутствие phantoms **не означает** отсутствие Serialization Anomaly.

### Визуальные мысленные примеры для интервью

**Dirty Read** (невозможен в PostgreSQL): A обновляет `balance=0` без commit; B якобы читает `0` до commit A. PostgreSQL обычным SELECT не читает чужие незакоммиченные изменения.

**Non-repeatable Read** (возможен RC): T1 `SELECT balance` → `1000`; T2 меняет balance на `900` и COMMIT; T1 **новым SQL-запросом** `SELECT balance` → `900`. В RC новый snapshot для каждого statement.

**Phantom Read** (возможен RC): T1 `SELECT count(*) FROM orders WHERE status='NEW'` → 5; T2 INSERT подходящего NEW order и COMMIT; T1 повторяет count → 6. При PG RR один стабильный snapshot не показывает новый ряд.

**Lost Update на уровне приложения при RC** (не отдельная колонка в официальной таблице из четырёх феноменов): обе транзакции читают `1000`, рассчитывают новое значение вне SQL. A делает `UPDATE accounts SET balance=900 WHERE id=42; COMMIT`, B **после этого** `UPDATE accounts SET balance=800 WHERE id=42; COMMIT`. Конечный balance **800**, хотя нужно **700**. `UPDATE` блокирует строку, но не пересчитывает заданную **константу 800**, основанную на старом SELECT. Если порядок записей меняется, финальный value может быть 900.

**Исправление для одного числового счётчика:**

```sql
UPDATE accounts SET balance = balance - 100 WHERE id = 42;
UPDATE accounts SET balance = balance - 200 WHERE id = 42;
-- при обеих успешных транзакциях => 700
```

При `READ COMMITTED` конкурентный `UPDATE` ждёт блокировку строки и применяет изменение к актуальной версии после commit конкурента. Альтернативы: `SELECT balance ... FOR UPDATE` перед вычислением **в одной транзакции**, optimistic locking `UPDATE ... SET balance=?, version=version+1 WHERE id=? AND version=?` с проверкой affected rows и retry. Если требуется предотвратить отрицательный остаток, используйте условие в **атомарном SQL** `WHERE balance >= amount` и проверяйте affected rows.

**Lost Update vs Non-repeatable Read:** первый — результат *перезаписан* устаревшим вычислением, второй — последовательные чтения одной транзакции получили разные committed versions. Они не синонимы. Более высокий isolation — не единственный способ предотвращения Lost Update.

**Write Skew / Serialization Anomaly при PG REPEATABLE READ:** два дежурных врача A/B, минимум один всегда должен быть on-call; оба видят 2 активных врача в своём snapshot, каждый независимо выключает *себя* (обновляют **разные** строки), оба могут COMMIT, остаётся 0 врачей. Никакой последовательный запуск обоих бизнес-решений с повторной проверкой инварианта к этому не привёл бы. PG RR не допускает concurrent same-row update без ошибки `40001`, но проверка *общего условия* с изменением **разных строк** допускает write skew. Для настоящей serializability — SERIALIZABLE + **retry whole transaction** после SQLSTATE `40001`; либо явные, правильно спроектированные lock/constraint механизмы. Не путать невозможность Dirty/Non-repeatable/Phantom в RR с полной serializability.

**SERIALIZABLE:** PostgreSQL использует Serializable Snapshot Isolation, отслеживая опасные зависимости. Он может принудительно отменить транзакцию с SQLSTATE `40001`, а не молча пропустить несерилизуемый исход. Ретраить нужно **всю бизнес-транзакцию с повторным чтением**, не только последний SQL UPDATE.

### Active Recall и интервалы

- **2026-11-23** (следующий день, без конспекта): короткая таблица «что возможно в RC/RR/S» и один Non-repeatable vs Phantom interleaving. Оценка/уверенность ниже 4 → интервал оставить коротким.
- После успешного closed-book: 3, 7, 14, 30, 60 дней; вопрос каждый раз менять (код, two-session SQL, on-call write skew, `40001` retry, optimistic version).
- Важные вопросы: (1) Dirty Read vs Non-repeatable Read; (2) Phantom Read в **PG** REPEATABLE READ vs стандарт; (3) Почему Lost Update в `SET balance=800` и не в `SET balance=balance-200`? (4) Почему RR допускает Write Skew, хотя phantom нет? (5) Что делать после `40001`?

**Официальная документация PostgreSQL:**
- https://www.postgresql.org/docs/18/transaction-iso.html (Table 13.1, RC, RR, Serializable)
- https://www.postgresql.org/docs/18/mvcc-serialization-failure-handling.html (SQLSTATE 40001, retry complete transaction)

## Порядок применения правок

**Приоритет P0 (сначала):** №3 (NMT vs Native Memory), №4 (direct leak diagnostics), №6 (Kubernetes OOM runbook). Именно эти места закрывают текущий пробел в production troubleshooting.

**Приоритет P1:** №1, №2, №5, №7 (корректировка основной теории JVM и интервью-ответа).

**Приоритет P2:** №8 и №9 (JPA/HashSet — закрепление пройденного на интервью).

**Spring/AOP дополнения:** №10–16 (`@Order` / `@Around`, `@Async` + `@Transactional`, BeanPostProcessor, final proxy, `REQUIRES_NEW`, `@PostConstruct`, prototype и transactional events).

**Новое после занятия 8 ноября:** №17 — определения RSS/PSS и cgroup vs PID; №18 — SQL-агрегаты из предыдущей тренировки (SQL Live Coding в чате позднее отложен по просьбе пользователя); **№19 — PostgreSQL Bitmap Scan: exact/lossy, work_mem, Recheck Cond и production trade-offs**; **№20 — HashSet: несколько Node могут ссылаться на один объект и расход памяти не равен числу записей × размер объекта**; **№21 — Kafka: `auto.offset.reset` срабатывает только при отсутствии валидной позиции, не на каждом restart**; **№22 — JMM: volatile write публикует предшествующие записи; порядок `ready`/`value` меняет гарантию visibility**; **№23 — Java Generics: PECS и пример копирования producer → consumer**; **№24 — Exceptions: finally при return/throw и опасность return в finally**; **№25 — Stream API: lazy evaluation, filter vs map, порядок вызовов**; **№26 — Big O: таблица для заметок, Time vs Space, разбор `countPairs()`**; **№27 — Space Complexity: новый массив `O(n)`, in-place `O(1)`, рекурсивный stack и таблица для заметок**; **№28 — Redis Sentinel / Cluster: Replica rank, election majority, `SET OK` и replica reads**; **№29 — PostgreSQL `CREATE INDEX` vs `CONCURRENTLY`: блокировки, два скана, `INVALID`, миграции**.; **№30 — Virtual Threads: JDK 21+, carrier/unmount, Reactor vs Loom, Spring Boot config, JDK 24 pinning**; **№31 — WeakHashMap: weak keys / strong values, практическая диагностика Plugin ClassLoader, ClassLoader leak и Reference semantics**; **№32 — Spring Data JPA: EntityGraph не гарантирует один SQL, OSIV=false, LazyInitializationException, DTO mapping и pagination**.; **№33 — PostgreSQL B-tree Forward/Backward Index Scan, mixed ORDER BY, NULLS и Incremental Sort**; **№34 — Kafka: acks, RF, ISR, min.insync.replicas, NotEnoughReplicas и durability vs availability**.; **№35 — PostgreSQL: `READ COMMITTED` MVCC snapshot vs unique index conflict, concurrent `INSERT ... ON CONFLICT` + atomic idempotent consumer transaction**.; **№36 — Spring `@Transactional`: checked / unchecked rollback, `rollbackFor`, global `ALL_EXCEPTIONS` и различие Kafka `auto.offset.reset` vs `enable.auto.commit`**.; **№37 — Redis Streams: `XADD`, consumer groups, PEL, `XREADGROUP`, `XPENDING`, `XAUTOCLAIM`, `XACK`, crash recovery и PostgreSQL idempotency**.; **№38 — Cache Stampede / Single Flight: локальный и distributed per-key lock, TTL jitter и SWR**; **№39 — Cache Invalidation: Cache Aside races, post-commit invalidation, stale-fill, Outbox, таблица паттернов**; **№40 — Redis multi-region: Sentinel/Cluster vs Active-Active, RPO/RTO, failover**.; **№41 — PostgreSQL transaction anomalies: Dirty/Non-repeatable/Phantom/Lost Update/Write Skew, PostgreSQL RC/RR/S, `40001` и retry**.

После внесения правок перепроверить Wiki поиском по фразам `NMT`, `Direct buffer memory`, `Off-Heap / JNI`, `OOMKilled`: устаревшие формулировки не должны противоречить новому разделу.

## Источники для проверки версионно-зависимых деталей

1. Oracle JDK 21, [Native Memory Tracking](https://docs.oracle.com/en/java/javase/21/vm/native-memory-tracking.html) — покрытие NMT, ограничения, режимы summary/detail.
2. Oracle JDK 21, [Troubleshooting Guide (PDF)](https://docs.oracle.com/en/java/javase/21/troubleshoot/troubleshooting-guide.pdf) — диагностика native leaks в HotSpot и за её пределами.
3. Oracle Java API, [BufferPoolMXBean](https://docs.oracle.com/en/java/javase/22/docs/api/java.management/java/lang/management/BufferPoolMXBean.html) — `count`, `totalCapacity`, `memoryUsed`, ограничения оценок.
4. Linux Kernel, [cgroup v2: memory controller](https://docs.kernel.org/admin-guide/cgroup-v2.html) — `memory.current`, `memory.stat`, `memory.events`.
5. Linux Kernel, [/proc filesystem](https://docs.kernel.org/filesystems/proc.html) — `/proc/<pid>/smaps_rollup`, RSS/PSS.

**Примечание:** команды приведены для Linux и преимущественно для cgroup v2/HotSpot JDK 21. В distroless-контейнерах `ps`, `pmap`, `jcmd` могут отсутствовать; диагностику иногда проводят с debug container/ephemeral container при наличии соответствующих прав и namespace visibility. Не включать тяжёлый профайлинг и heap histogram в нагруженном production без оценки impact.


---

## 42. РЕСТРУКТУРИЗАЦИЯ Wiki: `Database Systems / Transactions` → `PostgreSQL / Transactions` (запрос пользователя, 2026-11-22)

**Статус:** подготовлена **готовая, полностью структурированная заметка** `Transaction-Isolation-Guide.md` в Library `/Backend Interview/`. **Исходная GitHub Wiki не отредактирована:** основной репозиторий `darmoise/backend-wiki` открывается, но реальный контент Wiki (указана отдельная `darmoise/wiki`) через доступные GitHub-методы не получен; не утверждать, что исходные разделы уже исправлены. До получения исходных Markdown это **точные инструкции по замене/реорганизации**, а не подтверждённый diff существующего текста.

### Зачем реорганизовать

Пользователю тяжело воспринимать `READ COMMITTED` / `REPEATABLE READ` в `Database Systems` и `PostgreSQL`, поскольку определения и аномалии разбросаны. **Требуемый порядок изложения:**

1. **Вверху таблица** `isolation level × Dirty Read / Non-repeatable Read / Phantom Read / Serialization Anomaly`.
2. **Сразу под таблицей** короткие определения RC/RR/S и что означает snapshot на каждый SQL statement vs стабильный snapshot.
3. **Далее** отдельные определения каждого феномена (что именно меняется: одно значение, набор строк, write, общий invariant) и SQL examples.
4. **Потом** защита: atomic SQL UPDATE, `SELECT FOR UPDATE`, optimistic version, `SERIALIZABLE` + retry whole transaction.
5. **В PostgreSQL-специфическом разделе** — MVCC, `READ UNCOMMITTED` как RC, PG RR без phantom reads, SSI, `40001`, блокировки и практические гонки. Избегать дублирования общей теории, сослаться на Database Systems.

### Ключевая таблица для самого начала `Database Systems`

| PostgreSQL isolation level | Dirty Read | Non-repeatable Read | Phantom Read | Serialization Anomaly |
|---|---|---|---|---|
| `READ UNCOMMITTED` (= RC в PostgreSQL) | Нет | Да | Да | Да |
| `READ COMMITTED` (default) | Нет | Да | Да | Да |
| `REPEATABLE READ` | Нет | Нет | **Нет** | **Да** |
| `SERIALIZABLE` | Нет | Нет | Нет | Нет для успешного COMMIT; возможен `40001` |

**Границы стандарта:** SQL-стандарт допускает phantoms при RR, **PostgreSQL RR их не допускает**. Для RC snapshot **на каждый statement**; для RR snapshot **при первом обычном SQL statement**, не просто на `BEGIN`. Dirty Read нет даже при `READ UNCOMMITTED`. `Lost Update` и `Write Skew` дать в блоке дополнительных практических аномалий, а не механически добавлять как стандартные столбцы официальной таблицы.

### Как разнести содержание

| Где в Wiki | Что вставить | Что убрать/перенести |
|---|---|---|
| **Database Systems / Transactions** | Таблица, определения 4 уровней, Dirty / Non-repeatable / Phantom / Lost Update / Write Skew, конкретные interleavings, сравнительная карта решений | Дублирующиеся объяснения уровней перенести в этот единый входной раздел |
| **PostgreSQL / Transactions / MVCC** | Ссылка на общую таблицу, `READ COMMITTED` snapshots, RR PG-specific, row locks, atomic SQL, `SERIALIZABLE` SSI + `40001`, SQL examples | Дубли полной базовой теории не нужны; PostgreSQL оставить как implementation deep dive |

**Готовый Markdown для переноса:** `/Backend Interview/Transaction-Isolation-Guide.md`, раздел I для Database Systems, раздел II для PostgreSQL. В нём есть самостоятельные примеры `SELECT` 1000 → 2000, Phantom COUNT, Lost Update 800 вместо 700, Write Skew (два врача) и Active Recall. Не копировать одновременно все старые фрагменты и новые — после доступа к оригинальным .md нужен аккуратный merge.

**Коррекция интерпретации ответа на вопрос 46:** пользователь сначала сказал «второй SELECT вернёт 1000», потому что **не заметил COMMIT B в условии**, затем самостоятельно исправил на `2000` и объяснил зависимость от commit. Оценка **3/5, closed-book, после самокоррекции** (не трактовать как 0 знания). Следующая проверка по другой формулировке 2026-11-23; отдельная цель — быстро и без подсказок различать четыре аномалии.

**Документация для сверки:** https://www.postgresql.org/docs/current/transaction-iso.html ; https://www.postgresql.org/docs/current/sql-set-transaction.html .


---

## 43. Java Concurrency — `synchronized` / intrinsic monitor, visibility и CAS / Compare-And-Set (вопросы 50–51, 2026-11-22)

**Куда внести в исходную Wiki:** раздел **Java / Concurrent Programming** (точное имя файла и строки проверить при доступе к исходной GitHub Wiki), подраздел **Synchronization / Java Memory Model**. Сначала добавить объяснение `synchronized`, lock monitor и happens-before; рядом с `AtomicInteger`/`volatile` — Compare-And-Set и CAS-loop. При переносе в Wiki ссылаться между двумя разделами. **Это инструкция для Wiki, исходная Wiki не изменена.**

**Почему добавляем:** на closed-book вопросе про два экземпляра `Counter`, общий `static count` и `synchronized` пользователь правильно сказал, что итог 2000 не гарантирован, но приписал проблему отсутствию visibility. Главное уточнение: `synchronized` обеспечивает **взаимное исключение и visibility, если обращение к общему состоянию координируется тем же monitor**. Параллельно зафиксировать механику CAS: `compareAndSet(expected, update)` не сверяет разницу «на один», а атомарно сравнивает фактическое значение с `expected` и, только если равно, устанавливает произвольное `update`.

### 1. Что именно блокирует `synchronized`

```java
class Counter {
    private static int count = 0;

    public synchronized void increment() { // monitor = this
        count++;
    }

    public static int getCount() { return count; }
}

Counter a = new Counter();
Counter b = new Counter();
// Thread A: a.increment() 1000 раз
// Thread B: b.increment() 1000 раз
// После успешного join обоих потоков: Counter.getCount()
```

**2000 НЕ гарантировано**: `static count` один на класс, а `synchronized` instance method захватывает **разные** monitors `a` и `b`. Оба потока могут одновременно делать `read -> add -> write` одной переменной; случается Lost Update.

| Java-форма | Какой монитор захватывается |
|---|---|
| `synchronized void foo()` (instance method) | `this` — конкретный экземпляр |
| `static synchronized void foo()` | `ClassName.class` — объект `Class` |
| `synchronized (lock) { ... }` | ровно объект `lock` |
| `synchronized (ClassName.class) { ... }` | монитор класса `ClassName.class` |

**Корректный вариант A, один монитор на static state:**

```java
class Counter {
    private static int count = 0;

    public static synchronized void increment() { count++; }

    public static synchronized int getCount() { return count; }
}
```

**Корректный вариант B, atomic update без intrinsic monitor:**

```java
class Counter {
    private static final AtomicInteger count = new AtomicInteger();
    public static void increment() { count.incrementAndGet(); }
    public static int getCount() { return count.get(); }
}
```

Важный нюанс: **`synchronized` даёт visibility**. В JMM `monitor unlock` happens-before каждого **последующего `monitor lock` на том же monitor**. Это не означает, что чтение без захвата общего монитора автоматически корректно. В конкретном примере `getCount()` после **успешного `Thread.join()` обоих рабочих потоков** видит их завершённые действия через `join()` happens-before; однако `join()` не исправляет Lost Updates, которые уже произошли во время гонки. Если reading в конкурентном режиме, синхронизируйте чтение на том же мониторе, используйте atomics или другую корректную публикацию.

Дополнительно: `synchronized` reentrant (поток может повторно захватить уже удерживаемый им же monitor), monitor освобождается при нормальном и исключительном выходе; `volatile` visibility/ordering без mutual exclusion; `synchronized` гарантирует и ordering, и mutual exclusion через один monitor.

### Дополнение для Java / Concurrent Programming Wiki: `volatile` здесь не нужен, но мониторы должны совпадать

**Чётко разграничить две разные проблемы:**

1. `static` относится к тому, **кому принадлежит поле** (`count` — одно на класс). `synchronized` относится к тому, **какой монитор блокируется**. `synchronized` instance method (`this`) и `static synchronized` method (`Counter.class`) — **разные мониторы**. Само по себе объявление поля `static` не переключает монитор instance method на класс.
2. `synchronized` на **одном и том же мониторе** обеспечивает mutual exclusion **и** visibility: `unlock(m)` happens-before последующего `lock(m)`. Для этого поля не требуется дополнительный `volatile`, **если все конкурентные записи и чтения корректно синхронизированы** через тот же монитор (либо используются другие подходящие happens-before отношения).
3. **`volatile` не исправляет неправильный монитор**: `static volatile int count; synchronized void increment() { count++; }` по-прежнему теряет increments при вызове на разных экземплярах. `count++` — неатомарный read-modify-write. `volatile` сам по себе не обеспечивает mutual exclusion.

**Пример из интервью (два экземпляра и общая переменная):**

```java
class Counter {
    private static int count;

    public synchronized void increment() { // lock = this, НЕ Counter.class
        count++;
    }
    public static int getCount() { return count; }
}

Counter a = new Counter();
Counter b = new Counter();
// Thread A: a.increment() × 1000
// Thread B: b.increment() × 1000
// После join() обоих: не гарантировано 2000
```

**Исправление с одним монитором, без `volatile`:**

```java
class Counter {
    private static int count; // volatile здесь не нужен

    public static synchronized void increment() { // lock = Counter.class
        count++;
    }

    public static synchronized int getCount() { // тот же lock
        return count;
    }
}
```

Если чтение выполняется **только после успешного `join()` обоих потоков**, отдельная синхронизация такого итогового чтения не нужна: завершение потока happens-before возвращения из `join()`. Но если другие потоки читают поле **параллельно с инкрементами**, нужно синхронизировать и чтение тем же монитором или использовать `AtomicInteger` (в этом конкретном счётчике). `join()` не предотвращает Lost Update из-за разных monitors.

**Вставить в Wiki:** сразу под таблицей «instance synchronized vs static synchronized vs synchronized(lock)» или создать такой подраздел рядом с `volatile`/JMM; поместить отдельно от CAS-loop, чтобы не спутать visibility и atomicity. Сопровождать коротким Active Recall: «Что изменится, если сделать `count` volatile, не меняя `synchronized` instance method?» (Ответ: гонка не исчезнет.)

### 2. CAS: `compareAndSet(expected, update)`

```java
AtomicInteger balance = new AtomicInteger(100);
boolean ok = balance.compareAndSet(100, 70); // true, balance=70
boolean nope = balance.compareAndSet(100, 50); // false, balance остаётся 70
```

CAS атомарно: если **actual == expected**, заменить actual на **update** и вернуть true; иначе оставить actual прежним и вернуть false. `update` **не обязан** отличаться на 1. Один CAS success/failure — единая атомарная операция (не отдельные наблюдаемые read и write); внутренняя JVM/JDK реализация может применять hardware compare-and-swap или эквивалентные механизмы.

Для **conditional read-modify-write** обычно нужен **CAS-loop**, потому что проигранный CAS может означать конкуренцию, а не провал бизнес-проверки:

```java
boolean withdraw(int amount) {
    if (amount <= 0) throw new IllegalArgumentException();
    while (true) {
        int current = balance.get();
        if (current < amount) return false; // реальный недостаток средств
        if (balance.compareAndSet(current, current - amount)) return true;
        // Состояние изменилось; повторить чтение и условие.
    }
}
```

**Почему исходный одноразовый CAS ошибочен как бизнес-API:** при балансе 100 два потока вызывают `withdraw(30)`. Оба читают 100, A выполняет `CAS(100,70)` успешно, B получает false без retry. Баланса хватало на оба списания, но B возвращает ложный отказ. С циклом B перечитает 70, сделает `CAS(70,40)` и вернёт true.

**Границы и нюансы:**
- CAS-loop **может многократно повторяться** при contention: atomic/lock-free ≠ wait-free для каждой операции; возможны задержки/голодание. Для `AtomicInteger` доступны высокоуровневые атомарные операции вроде `incrementAndGet`, `getAndAdd`, `updateAndGet`.
- CAS сравнивает **expected vs actual**; для ссылочных структур знать **ABA problem** (состояние A→B→A выглядит неизменным при проверке только A); версии/stamps помогают отличить. Не сводить всякий CAS на integer к ABA.
- `AtomicInteger`, monitor и `LongAdder` работают с памятью **одной JVM**. Для нескольких pod'ов нужна отдельная транзакционная/распределённая координация.
- `LongAdder` оптимизирован под high contention counters; `sum()` не атомарный snapshot относительно конкурентных обновлений, а `sum() -> проверка -> add(-x)` не заменяет conditional CAS.
- **CAS (Compare-And-Set)** не то же самое, что SQL `ON CONFLICT` или Kafka compare semantics; каждый механизм действует в своём concurrency domain.

### 3. Мини-проверка Active Recall (не показывать ответы до попытки)

1. `static long value; synchronized void add()` вызывают два разных объекта. Чей monitor и почему возможен Lost Update?
2. Меняет ли `synchronized` visibility? Формулировка нужного monitor happens-before edge.
3. `AtomicInteger x=5; x.compareAndSet(5,100); x.compareAndSet(5,6)` — два boolean результата и итоговое число?
4. Почему одного CAS недостаточно для условного списания? Как отличить CAS conflict от insufficient funds?
5. `synchronized (this)` внутри метода двух разных instances — общая блокировка или две? Как сделать один monitor на static state?
6. Что обеспечивает `join()` и почему оно не восстанавливает потерянные increments?

**Следующее повторение:** 2026-11-23 для `synchronized` / monitor + CAS на другом коде; затем 3/7/14/30/60 дней при уверенных closed-book ответах. Формулировать вопросы **нейтрально, без намёков**, не повторять буквально `Counter` + 1000.

**Ссылки для верификации перед переносом:**
- JLS 17.4.5 Happens-before Order: https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html#jls-17.4.5
- Java SE 21 `AtomicInteger`: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html
- Java SE 21 `Thread.join`: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html#join()


---

## 44. Java Concurrency — `Object.wait()`, `notify()`, `notifyAll()`, guarded blocks и producer/consumer (вопрос 52, 2026-11-22)

**Куда перенести в оригинальную Wiki:** `Java / Concurrent Programming` → `Synchronization / Intrinsic Monitors / Producer–Consumer` рядом с `synchronized` (§43 UPDATE.md). Если рядом есть `Object` или Thread States — сделать ссылку; точное название исходной страницы проверить при доступе к GitHub Wiki. **Это предложение доработки: исходная Wiki не изменена.**

**Диагностика:** пользователь до этого не изучал `wait/notify`; после самостоятельного поиска правильно объяснил, что `wait` отпускает monitor, блокирует поток и после `notify` нужно снова захватить monitor. Пока не видит flaws в коде (`if`, overwritten slot, notify vs notifyAll), поэтому **2/5, частично open-book, новая тема**, без интерпретации как недостатка engineering experience. Следующее закрытое повторение **2026-11-23** на другом producer–consumer примере, затем 3/7/14/30/60 дней при успехах.

### 1. Модель: intrinsic monitor, wait set и три метода `Object`

- `wait()`, `notify()`, `notifyAll()` — методы **`java.lang.Object`**, не `Thread`.
- Вызывающий поток должен **владеть монитором того же объекта**, на котором вызывает метод (например, `synchronized` instance method и `this.wait()`). Иначе `IllegalMonitorStateException`.
- `obj.wait()` атомарно отпускает **monitor `obj`** (в том числе его reentrant acquisitions) и ставит вызывающий поток в wait set; это `WAITING` для обычного `wait()`, `TIMED_WAITING` для timed wait. **Другие захваченные monitors wait не отпускает**.
- `obj.notify()` выбирает **одного произвольного** ожидающего в wait set `obj`; `obj.notifyAll()` уведомляет всех. Ни порядок выбора, ни fairness не гарантируются. Это не передача CPU напрямую и не передача владения monitor.
- Уведомлённый поток должен заново получить **тот же монитор**; если notifier ещё находится внутри `synchronized`, awakened thread ждёт монитор (`BLOCKED`) и не продолжает тело после `wait` сразу.
- `wait()` может вернуться без ожидаемого уведомления (*spurious wakeup*); другие потоки также могут изменить predicate, пока разбуженный ждёт monitor. **Всегда проверять условие в `while`**, а не `if`.
- Interrupt во время ожидания приводит к `InterruptedException` после восстановления monitor; вызывающий код должен осмысленно обработать остановку/пробросить исключение (при явном перехвате и невозможности пробросить часто восстанавливают interrupt flag, `Thread.currentThread().interrupt()`). `wait()` без timeout не имеет гарантированного пробуждения по времени; `wait(long timeout)` имеет timeout, но по пробуждению всё равно нужен `while`.
- `notify()` до фактического `wait()` **не запоминается** как future signal: состояние задаёт predicate (`message == null`), а уведомление только побуждает перепроверить его.
- В JMM unlock monitor happens-before subsequent lock на этом же monitor; `volatile` на guarded fields **не требуется**, если *все* обращения к состоянию защищены одним monitor.

### 2. Code Review: оригинальный MessageBox

```java
public class MessageBox {
    private String message;

    public synchronized String receive() throws InterruptedException {
        if (message == null) wait();  // BUG: if вместо while
        String result = message;      // может быть null после spurious wakeup или конкуренции
        message = null;
        return result;                // sender не уведомлён об освобождении слота
    }

    public synchronized void send(String value) {
        message = value;              // BUG: может затереть невычитанное сообщение
        notify();                     // при нескольких waiters может разбудить не того
    }
}
```

**Сценарий потери данных:** `send("A")` → `send("B")` → `receive()`; первый payload `A` потерян. **Сценарий неверного чтения:** reader пробудился без реального `send` или после того, как другой reader забрал сообщение, `if` не перепроверяет `message`, возвращает `null`.

**Нюанс:** в узком примере строго *одного* producer и *одного* consumer с *ровно одной* отправкой, при отсутствии spurious wakeup, оригинал обычно выполнится, но это не надёжная общая реализация producer–consumer. `notify()` для узкого 1:1 может быть достаточно, однако `notifyAll()` проще для учебного буфера с несколькими waiters и разными условиями; при высокой конкуренции имеет trade-off лишних пробуждений.

### 3. Исправленная учебная реализация — bounded buffer размером 1

```java
import java.util.Objects;

public class MessageBox {
    private String message;

    public synchronized String receive() throws InterruptedException {
        while (message == null) {
            wait();  // отпускает this monitor; при возобновлении захватывает вновь
        }
        String result = message;
        message = null;
        notifyAll(); // уведомить senders, ожидающих свободный слот
        return result;
    }

    public synchronized void send(String value) throws InterruptedException {
        Objects.requireNonNull(value);
        while (message != null) {
            wait(); // подождать, если слот занят
        }
        message = value;
        notifyAll(); // уведомить receivers
    }
}
```

- `while` защищает от spurious wakeups и конкурентных изменений состояния; проверять predicate **под монитором**.
- `notifyAll()` вызывается после изменения predicate как для consumers, так и для producers; пробуждение ≠ немедленное выполнение.
- `Objects.requireNonNull()` нужен, так как `null` — маркер пустого буфера.
- Для production обычно предпочитают `BlockingQueue` (`ArrayBlockingQueue<>(1)`, `put`, `take`) или `ReentrantLock` + `Condition` для разных очередей ожидания. В отличие от ручного monitor-кода проще корректно обрабатывать backpressure и shutdown.
- Это **внутри одного JVM**; между разными pod'ами механизмы другие (Kafka, Redis, БД и др.).

### 3a. ПОШАГОВО: на какой строке останавливается `wait()` и что делает `notify()`

**`wait()` приостанавливает выполнение вызвавшего потока непосредственно в точке вызова.** Он НЕ ждёт, пока метод завершится. При этом он освобождает монитор объекта `wait`, позволяя другому потоку войти в `synchronized`. Когда поток уведомили, прервали или произошёл spurious wakeup, он может вернуться из `wait()` **только после повторного захвата того же монитора**.

```java
synchronized (box) {
    System.out.println("A1");
    box.wait(); // A останавливается ЗДЕСЬ и освобождает monitor box
    System.out.println("A2"); // не выполнится, пока A не проснётся и не вернёт monitor
}

// В другом потоке:
synchronized (box) {
    System.out.println("B1");
    box.notify(); // будит ожидателя; поток B НЕ останавливается и monitor НЕ отпускает
    System.out.println("B2");
} // только теперь B отпускает monitor box
```

**Иллюстративный порядок при условии, что A уже находится в `wait()` перед входом B:** `A1 -> B1 -> B2 -> A2`. `A2` не может выполниться между `B1` и `B2`, потому что B продолжает владеть монитором `box`. При отсутствии/задержке `notify` A может ждать дальше; возможен spurious wakeup. `wait` можно вызывать только владея **тем же** monitor, не любым `synchronized`.

**Сравнение:** `Thread.sleep()` также останавливает текущий поток немедленно, но **не отпускает monitors**; `notify()` пробуждает другого ожидателя, но **не приостанавливает notifier**. Это не очередь сообщений: уведомления не накапливаются, если в момент `notify()` никто не ждёт.

### 4. Сопоставление с `sleep`, `join`, `synchronized`

| Метод/механизм | Освобождает захваченный intrinsic monitor? | Действие |
|---|---|---|
| `Object.wait()` | Да, monitor **объекта вызова** | Ждёт изменения условия / сигнал / interrupt / возможный spurious wakeup |
| `Object.notify()` | **Нет** | Уведомляет одного waiter; notifier продолжает удерживать monitor до unlock |
| `Object.notifyAll()` | **Нет** | Уведомляет всех waiters для данного object; каждый потом конкурирует за monitor |
| `Thread.sleep()` | **Нет** | Приостанавливает текущий поток на время, не уступая monitors |
| `synchronized` | Освобождение при выходе из блока/метода | Mutual exclusion, monitor-based visibility / happens-before |

**Active Recall (не выдавать ответы заранее):**
1. Почему `wait()` внутри `if (ready == false)` неверен даже при одном producer?
2. Сразу ли поток начинает читать данные после `notify()` внутри длинного `synchronized` блока?
3. Что произойдёт после `send("first"); send("second");` без reader в исходном MessageBox?
4. Когда лучше `notifyAll()`, чем `notify()`, и какова цена?
5. Почему `volatile String message` не заменяет мониторы в `wait`-based producer–consumer?
6. При каких условиях `wait()` выбросит `IllegalMonitorStateException`?
7. Чем `Thread.sleep()` отличается от `Object.wait()` относительно monitors?

**Документация:**
- `Object.wait()/notify()` JDK API: https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html
- JLS §17 Threads and Locks / happens-before: https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html
- Oracle Concurrency Tutorial, guarded blocks: https://docs.oracle.com/javase/tutorial/essential/concurrency/guardmeth.html


---

## 45. Kafka — `max.poll.interval.ms`, `max.poll.records`, превышение времени обработки и offsets (вопросы 53–54, 2026-11-22)

**Куда переносить в Wiki:** `Kafka` → Consumer Groups / Consumer Configuration / Polling & Rebalancing (рядом с `enable.auto.commit`, commit offsets и `max.poll.interval.ms`). Исходная Wiki не изменена; проверить фактический файл/строки при доступе к Wiki и не дублировать материал. **По состоянию на это занятие отдельного объяснения `max.poll.interval.ms` в `UPDATE.md` не было.**

### Механика: это maximum delay, а не расписание

```properties
enable.auto.commit=false
max.poll.interval.ms=300000 # 5 минут
max.poll.records=500
```

- `KafkaConsumer.poll()` вызывает **приложение**, а не Kafka по расписанию. `max.poll.interval.ms` — **максимально допустимый интервал между вызовами `poll()`** при использовании consumer group management, не минимальная задержка и не интервал таймера. Можно вызывать `poll()` через секунду, можно через три минуты; если прошло больше пяти минут без следующего вызова — нарушение.
- Отдельно выполняются **heartbeats** для consumer group membership; наличие heartbeats **не заменяет** прогресс через `poll()`. `heartbeat.interval.ms` / session timeout и `max.poll.interval.ms` — разные механизмы.
- `max.poll.records` ограничивает **число records, возвращаемых за один вызов `poll()`** (не лимит общего размера внутренней fetch-загрузки). Уменьшение числа records обычно сокращает максимальную длительность синхронного цикла обработки, но не гарантирует предсказуемое время, если отдельные операции долго блокируются.

### Пример: batch 500 records, PostgreSQL обрабатывает 10 минут

| Момент | Что происходит |
|---|---|
| `t=0` | `poll()` возвращает до 500 records; приложение начинает выполнять SQL |
| `t≈5 мин` | Превышен `max.poll.interval.ms=300000`, поскольку новый `poll()` не был вызван |
| После превышения | Для **обычного динамического** consumer group membership consumer теряет членство/partitions, группа может перераспределить их через rebalance |
| `t=10 мин` | PostgreSQL обработка завершилась; запоздалый offset commit может завершиться `CommitFailedException` / проблемой поколения группы; уже обработанные records могут быть повторно доставлены другому consumer |

**Static membership nuance:** при `group.instance.id` после превышения `max.poll.interval.ms` consumer перестаёт слать heartbeats, но assignment может быть переназначен лишь после истечения session timeout; при новом consumer group protocol используются broker-controlled настройки session timeout. Не запоминать одно обобщение без контекста версии/protocol.

**Отдельные commit boundaries:** `enable.auto.commit=false` означает только отсутствие автоматического commit Kafka offsets; **не означает**, что PostgreSQL не сделал commit. PostgreSQL может успешно зафиксировать изменения, а Kafka offset — остаться неподтверждённым. Тогда обработка повторится: нужен idempotent consumer / deduplication в одной DB transaction, либо другой корректный processing guarantee. Offset commit — это не DB commit.

### Варианты решения и trade-offs

1. **Увеличить интервал:** `max.poll.interval.ms=900000` (15 минут) при характерных 10-минутных batches — допустимый быстрый fix. Минус: дольше замечаем зависшую обработку, увеличиваем recovery latency; если `max.poll.interval.ms` иногда будет превышен, проблема останется. Нужны реальное распределение processing latency и запас, а не число наугад.
2. **Уменьшить batch:** например, `max.poll.records=50`, если обработка примерно пропорциональна числу records. Минусы: больше вызовов `poll`, возможные дополнительные overhead/неполная утилизация; один зависший record всё равно может превысить интервал. Рассмотреть PostgreSQL batch insert/upsert, bulk operations и таймауты downstream.
3. **Polling loop + workers:** consumer thread регулярно вызывает `poll`, а длительная работа делегируется bounded worker pool с backpressure; для загруженных partitions применять `pause`/`resume` и продолжать `poll` для жизненного цикла группы. **`KafkaConsumer` не thread-safe** — операции consumer и commits выполнять на управляющем потоке. Не коммитить offset дальше самого раннего незавершённого record в partition: нужны ordered completed offsets, обработка revocation/rebalance, отмены, retry, bounded queue и idempotency. Сложнее, чем просто увеличить timeout.
4. **Операционно:** измерять max/percentile batch processing time, consumer lag, poll interval, rebalance rate, DB pool saturation. Масштабирование consumers помогает при достаточном количестве partitions, но не заменяет контроль длительности одного batch.

### Kafka Connect vs KafkaConsumer — не смешивать

Пример выше — **обычный `KafkaConsumer`**, который напрямую вызывает `poll()` в приложении. В **Kafka Connect** lifecycle polling и task execution управляются connector framework; его конфигурации и consumer overrides зависят от sink/source connector и worker. Не утверждать, что все детали пользовательского `poll`-цикла напрямую доступны или настраиваются одинаково для произвольного Kafka Connect task.

### Active Recall

1. `max.poll.interval.ms=300000`: можно ли делать `poll()` каждые 2 секунды? Кто вызывает `poll()`?
2. Почему heartbeats продолжаются, а отсутствие `poll` всё равно опасно?
3. Что значит `max.poll.records=500`: сколько records **возвращает** вызов vs сколько данных consumer внутренне prefetch?
4. Что будет, если DB commit успешен, а offset commit не удался из-за rebalance?
5. Что лучше для batch 10 минут: увеличить timeout, уменьшить batch, выделить worker pool? Какие риски каждого?
6. Как обрабатывать offset commits и revoked partitions, если работа делегирована worker pool?

**Следующее повторение:** 2026-11-23 закрытый вопрос с другой конфигурацией и конкретным timeline; затем 3/7/14/30/60 дней при уверенных ответах. Текущее знание `max.poll.interval.ms` — новая для пользователя тема, не путать с отсутствием опыта Kafka вообще.

**Документация:**
- Apache Kafka 4.1 Consumer Configs (`max.poll.interval.ms`, `max.poll.records`, `group.instance.id`): https://kafka.apache.org/41/configuration/consumer-configs/
- Oracle Java `Object.wait` / `notify`, с описанием release/restore monitor: https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Object.html


---

## 46. Глобальная реорганизация Wiki: `Design Principles` / `Design Patterns` (GoF) / DDD / System Design (запрос 2026-11-25)

**Тип задачи:** аудит структуры ВСЕХ заметок по проектированию и сокращение пересечений, а не локальное добавление одного паттерна. Пользователь сообщил, что **SOLID встречается и в `Patterns`, и в `Design Principles`**; проверить конкретные дубли и ссылки в живой Wiki до правок. До проверки не утверждать, что известны конкретные файлы/строки. Приоритет высокий: пользователь знает подходы интуитивно, но забывает термины и названия (например, не может расшифровать букву S в SOLID, хотя предлагает разумные интерфейсы и декомпозицию). **В исходную Wiki пока ничего не записано; этот документ — план правок.**

### Этап 1 — провести инвентаризацию ссылок, файлов и дубликатов

1. Получить реальные исходные страницы из Wiki, включая вложения и aliases; выписать заголовки и якоря для `Design Principles`, `Patterns` / `Design Patterns`, `DDD`, `System Design` / `Distributed Systems`, Java concurrency и Kafka reliability.
2. Найти все вхождения `SOLID`, `SRP/OCP/LSP/ISP/DIP`, `Strategy`, `Factory`, `Decorator`, `Proxy`, `Saga`, `CAP`, `Outbox`, `CQRS` и пометить: основное объяснение, пример, повтор, перекрёстная ссылка. Не переписывать по совпадению слова, если контекст разный.
3. Назначить для каждого понятия **один канонический материал**, а в других местах оставить 1–2 предложения контекста и относительную ссылку на него. Убрать дословные повторы, сохранить полезные примеры из разных областей.
4. Построить индекс «Название → что решает → как распознать в Java/Spring → где читать → мини-вопрос». Проверить, что ссылки работают и нет потерянных технических нюансов после merge.

### Предлагаемая конечная структура (после проверки реальных названий страниц)

| Канонический раздел | Что хранить | Что оставить ссылкой, не дублировать |
|---|---|---|
| **Design Principles** | SOLID: Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion; DRY/KISS/YAGNI, separation of concerns, cohesion/coupling, composition over inheritance | В GoF и DDD — ссылки на релевантные принципы, без второго полного SOLID-конспекта |
| **Design Patterns / GoF** | 23 паттерна в Creational / Structural / Behavioral, когда применять, trade-offs, признаки в Java/Spring, anti-patterns, 1–2 компактных Code Review задачи | SOLID упоминать как мотивацию (например, Strategy и OCP/DIP), но не переносить туда пять полных принципов |
| **DDD** | Bounded Context, Ubiquitous Language, Entities, Value Objects, Aggregates, Repositories, Domain Events, domain services, strategic vs tactical patterns | Ссылки на SOLID, Strategy и CQRS там, где они *реально* используются; DDD — не синоним GoF |
| **System Design / Distributed Systems** | CAP theorem, consistency models, Saga orchestration/choreography, Outbox, idempotency, delivery guarantees, distributed transactions, resilience | CAP — **теорема**, а не GoF-паттерн; Saga — архитектурный/распределённый паттерн, не GoF |
| **Java / Concurrency** | CAS, locks, JMM, `wait/notify`, `AtomicInteger`, thread-safe collections | Ссылки на паттерны для реализации (если уместно); не смешивать с GoF терминологией |
| **Kafka / Redis / PostgreSQL** | Детали конкретных технологий и настройки; например leader входит в ISR | Ссылки на общие Outbox/Saga/consistency без копирования целых страниц |

### Практический GoF-пример, который пользователь решил правильно — Strategy

Сценарий: `FeeService` с `if/else` по `PaymentType`. Вместо роста одного метода — `FeeCalculator` + несколько реализаций `CardFeeCalculator`, `BankTransferFeeCalculator`; Spring инжектирует `List<FeeCalculator>`, а service создаёт типизированный реестр `Map<PaymentType, FeeCalculator>` по `supportedType()`. Явно обработать неизвестный тип и дубликаты ключей. Альтернатива `Map<String, FeeCalculator>` по bean names допустима, но связывает бизнес-ключ со строковыми именами Spring beans. **Название GoF — Strategy**, задача: выбирать алгоритм во время выполнения; relate к **Open/Closed**. Не обязателен преждевременный Strategy при одном простом `if`: учитывать частоту расширений и тестовую стоимость.

**Важно:** на первом этапе пользователь мог не назвать Strategy, но самостоятельно предложил интерфейс, реализации и Spring Map. Оценка **4/5 closed-book за инженерное решение**; знание **названий** паттернов тестировать отдельно, не считать отсутствие термина отсутствием навыка.

### Этап 2 — добавить Fundamentals Assessment / Active Recall и Spaced Repetition

**По одному короткому вопросу за раз**, без подсказок до ответа. Чередовать: назвать понятие по сценарию → расшифровать буквы/термины → Code Review → trade-offs; не требовать определения слово в слово.

- SOLID: 5 букв и смысл каждой (особенно S=Single Responsibility), на Java примерах отличать SRP от «класс должен содержать один метод» и OCP от «никогда не изменять код».
- GoF: распознать Strategy, State, Factory Method, Abstract Factory, Builder, Decorator, Adapter, Proxy, Observer, Template Method и Chain of Responsibility; различать схожие.
- Saga: чем отличается orchestration от choreography, где compensation, почему не ACID rollback распределённых side effects.
- CAP theorem: объяснить C/A/P для сетевого partition; не учить ошибочный лозунг «всегда выбираем любые 2 из 3»; примеры trade-offs в Redis/Kafka/PG.
- Outbox и CQRS: отличать архитектурные паттерны от GoF и от технологических инструментов.

**Режим повторения:** вопросы про названия/definitions включать в каждое обычное занятие как часть 30% review; если забыто — на следующий день, затем интервалы 3 / 7 / 14 / 30 / 60 дней при уверенных закрытых ответах. Для сегодняшних новых GoF/терминов начальную точку 2026-11-25, следующая проверка 2026-11-26, без повторения того же вопроса дословно.

**Статус источников обновлён 2026-11-25:** полный ZIP с 58 исходными Markdown-файлами сохранён в Library как `/Backend Interview/Wiki Source/wiki.zip`, файлы распакованы в ту же папку (например `Design-Principles.md`, `DDD.md`, `Kafka.md`, `PostgreSQL.md`). `Strategy` находится в `Design-Principles.md` → «Паттерны проектирования» → «Поведенческие паттерны» → «Стратегия». Теперь можно выполнять аудит **фактических исходных страниц**, не выдумывая структуру. GitHub Wiki при этом не изменена; эта папка — сохранённая копия на момент выгрузки.

---

## 47. Kafka `ISR` — выделить leader-count явно в исходной `Kafka.md` (запрос 2026-11-25)

**Статус проверки:** готовая теория уже есть в **§34 этого UPDATE.md** (включая correct table ISR=3/2/1 и термин «включая leader»), но пользователь на новом интервью не заметил/не удержал эту деталь. Нужно не повторять длинный раздел, а **вынести короткую формулировку в начало исходного Kafka producer/durability раздела, сделать таблицу и затем повторить без подсказки**. Исходная Wiki не изменялась.

```text
RF = 3  →  всего 3 replica (L + F1 + F2)
ISR={L,F1,F2}, minISR=2, acks=all → OK после подтверждения всех 3 ISR
ISR={L,F1},    minISR=2, acks=all → OK после подтверждения обеих ISR
ISR={L},       minISR=2, acks=all → нет успешной записи: ISR < minISR
```

**Отдельная ловушка:** `acks=all` при трёх ISR не означает «достаточно любых двух ACK»; `minISR=2` — минимальный размер допустимого ISR, а `acks=all` ориентируется на **весь текущий ISR**. При ошибке producer может повторять отправку в пределах retry/delivery timeout; он не обязательно пассивно «ждёт, пока реплика оживёт».

**Active Recall:** через 1 день спросить с RF=4/minISR=3 и необычным числом ISR, без формулировки «leader входит в ISR». Вопрос closed-book, оценку open-book сегодняшнего ответа не засчитывать за устойчивое знание.


---

## 48. PostgreSQL — MVCC, dead tuples, `VACUUM`, visibility map и Transaction ID Wraparound (вопрос 61, 2026-11-25)

**Цель переноса:** в исходный `/Backend Interview/Wiki Source/PostgreSQL.md` рядом с разделом `1.10. VACUUM, autovacuum, VACUUM FULL` добавить самостоятельный подраздел `XID wraparound / freezing`. Исходная Wiki уже содержит *одно упоминание* `autovacuum ... замораживает старые XID для защиты от wraparound`, но **не объясняет почему**. `UPDATE.md` до этого обновления не содержал ни термина `wraparound`, ни самостоятельной модели freeze. **Этот документ — предложение правки, исходный PostgreSQL.md не переписывать без отдельного запроса.**

### Уточнение MVCC, на котором пользователь ошибся при чтении конспекта

- **Snapshot != копия данных и != новая физическая версия строки.** Snapshot фиксирует сведения о транзакциях, необходимые для MVCC visibility. `UPDATE` создаёт новую tuple version в heap; старая остаётся, пока кому-то ещё может быть видимой. Сами snapshots не объясняют рост таблицы; его объясняют накопленные tuple versions, когда не успевает/не может выполняться cleanup, и возможный bloat индексов.
- `xmin` — XID, создавший tuple; `xmax` может означать удаление/обновление или row locking (нельзя сводить любой `xmax` к «версия умерла» без учёта статуса/битов); `t_ctid` в типичном UPDATE связан с переходом к новой версии.
- **Plain VACUUM** удаляет пригодные к очистке dead tuples, делает место доступным **для последующих writes** (обычно не возвращает физический размер файла OS), обслуживает visibility map и может выполнять freezing. **Autovacuum** автоматизирует VACUUM и ANALYZE; ANALYZE обновляет planner statistics. **VACUUM FULL** переписывает таблицу, может вернуть место ОС, но требует `ACCESS EXCLUSIVE` lock и дополнительное временное дисковое пространство.
- **Visibility Map all-visible != «индекс синхронизирован с таблицей».** Это page-level признак того, что все tuples на heap page видимы всем транзакциям: значит `Index Only Scan`, при покрытии запросных столбцов индексом, может пропустить heap visibility check. `INCLUDE` помогает покрыть колонки, но не устанавливает `all-visible`; многие UPDATE сбрасывают бит. Существуют отдельные признаки `all-visible` и `all-frozen`.

### Что такое XID wraparound — сохранить компактную интуитивную модель

1. PostgreSQL использует **32-bit transaction ID (XID)** в MVCC. Конечное пространство номеров (~2^32 значений) циклически повторяется. Упрощённый пример: транзакции ...4294967294 → 4294967295 → 0 → 1; зарезервированные XID и конкретные значения нужно учитывать отдельно. **Нельзя навсегда сравнивать номера XID простым `>` / `<`.**
2. Для определения «старая / новая» PostgreSQL использует ограниченное окно порядка в циклическом пространстве XID. Если очень старые XID доживут до оборота счётчика, они могут начать выглядеть как транзакции из **будущего**; это угрожает корректной visibility и сохранности данных.
3. **Freezing** — маркировка достаточно старой, заведомо видимой tuple version как замороженной (в современных PostgreSQL через служебные hint/tuple flags, не обязательно физическая замена `xmin` на число 2). Для проверки MVCC её создание рассматривается как произошедшее в достаточно далёком прошлом даже после wraparound. Заморозка нужна **и для живых старых tuple**, это не то же, что удаление dead tuples.
4. `VACUUM` и autovacuum выполняют freezing; специальные **anti-wraparound autovacuum** запускаются при большом XID age независимо от того, сколько dead tuples накопилось. Когда проблема критична, PostgreSQL защищает целостность отказом в новых XID-assigning writes, пока старые XID не заморожены: это реальный риск отказа записи в production.
5. Диагностика: `age(datfrozenxid)` и `age(relfrozenxid)` относительно `autovacuum_freeze_max_age`, `pg_stat_activity` (старые транзакции / backend_xmin), `pg_stat_user_tables` (dead tuples, времена vacuum), настройки `autovacuum_freeze_max_age`, `vacuum_freeze_table_age`, `vacuum_freeze_min_age`. Сопоставлять с версией PostgreSQL и следить за anti-wraparound vacuum, long-running transactions, replication slots / xmin retention. `age(...)` в XID, а не в днях.

**Главное отличие для собеседования:**

| Проблема | Последствия | Что делает VACUUM |
|---|---|---|
| Dead tuples / table bloat | Heap и индексы расходуют больше места, лишние чтения, более долгие запросы | Reclaim/reuse dead tuple space, cleanup и иногда index cleanup |
| XID wraparound | Очень старые XID могут интерпретироваться неверно; критическая угроза MVCC/записи | Freeze **живые** старые tuple versions и поддерживает `relfrozenxid` |

**Active Recall (отложенный, не выдавать решение до попытки):**
1. Почему `VACUUM` нужен на таблице, где **вообще нет UPDATE/DELETE**, но есть долгоживущие строки?
2. Что означает `age(relfrozenxid)`, в каких единицах значение и что будет при его опасном росте?
3. Почему `VACUUM FULL` не надо советовать автоматически при dead tuples?
4. Что именно сообщает `all-visible` и почему INCLUDE-index с большим числом UPDATE может иметь `Heap Fetches`?
5. Что мешает VACUUM очистить dead tuples при долгой транзакции?

**Результат интервью:** **3/5, open-book**; пользователь правильно связал `UPDATE → versions → dead tuples → VACUUM`, вспомнил `VACUUM FULL`, autovacuum и покрывающие индексы, но ошибочно назвал snapshots причиной роста, неверно толковал all-visible как индекс/heap sync и не мог объяснить wraparound. Закрытое повторение **2026-11-26**, затем 3/7/14/30/60 дней при устойчивом ответе. Уверенность: умеренная после чтения, без конспекта пока не проверена; успешных closed-book повторений: 0.

**Официальные источники, версия-зависимые детали проверить при переносе:**
- PostgreSQL 18, Routine Vacuuming / wraparound: https://www.postgresql.org/docs/18/routine-vacuuming.html
- PostgreSQL 18, Index-Only Scans: https://www.postgresql.org/docs/18/indexes-index-only-scans.html
- PostgreSQL 18, Visibility Map: https://www.postgresql.org/docs/18/storage-vm.html
- PostgreSQL 18, Vacuuming Settings: https://www.postgresql.org/docs/18/runtime-config-vacuum.html


---

## 49. System Design — уточнить CAP theorem, убрать ложную трактовку «любые 2 из 3» (вопрос 67, 2026-11-29)

**Исходный источник:** `/Backend Interview/Wiki Source/System-Design.md` → `# Ключевые концепции и теоремы` → `## CAP theorem` (около строк 434–443). Сейчас там сказано: «при сетевом сбое можно обеспечить только два из трёх свойств». Это распространённая, но **неточная** мнемоника. **Действие:** заменить вводный абзац и уточнить определения, оставить ссылку на PACELC. Копия Wiki и оригинальная GitHub Wiki пока не изменялись — здесь готовый план/текст для переноса.

**Текст для замены / вставки:**

```markdown
## CAP theorem

**CAP**: Consistency, Availability, Partition tolerance. **При сетевом разделении (`network partition`) распределённая система не может одновременно гарантировать CAP Consistency и CAP Availability.** Это не выбор «любых двух свойств из трёх» на все времена: partition — реальная возможность отказа связи, и во время него приходится решать, что делать с запросами, которым нужна недоступная часть данных.

- **Consistency (C)** — в модели CAP обычно **linearizability**: успешные операции выглядят как происходящие атомарно в едином порядке, согласованном с реальным временем. Не просто «всем репликам всегда приходят одинаковые байты».
- **Availability (A)** — каждый запрос к неотказавшему узлу получает завершающийся корректный ответ, а не бесконечное ожидание/отказ обслужить запрос ради строгой consistency. Это не «все ноды всегда живы».
- **Partition tolerance (P)** — система рассматривает сценарий, в котором работающие узлы **не могут обмениваться сообщениями** из-за отказа сети. Сам partition — разрыв связи, а не расхождение данных.

**Пример:** Москва и Ташкент держат реплики одного баланса; сеть между ними пропала. Если обе стороны подтверждают независимые изменения и остаются доступны, нельзя гарантировать единую линейризуемую историю (AP trade-off). Если оставляем право подтверждать операции лишь стороне, способной сохранять consistency, другая сторона отклоняет/не завершает часть запросов (CP trade-off). Важно: поведение определяется **операцией/дизайном**, не обязательно единым ярлыком всей системы.

**PACELC** добавляет компромисс **latency vs consistency при отсутствии partition**. Не путать CAP Consistency с различными уровнями SQL isolation или с eventual consistency без указания контекста.
```

**Результат Active Recall:** пользователь *самостоятельно* назвал C/A/P и объяснил финансовый сценарий CP vs лента новостей AP; **4/5, closed-book**. Пробелы: P ошибочно связывал с самими разными балансами, C/A описывал слишком широко; важно закрепить понятия network partition, linearizability, availability under partition. **Следующая проверка:** 2026-11-30 или на следующем занятии, другим примером; далее 3/7/14/30/60 дней.

**Короткие вопросы на повторение (не показывать ответ до попытки):**
1. Если при partition одна сторона не может подтвердить запись, чем именно пожертвовали?
2. Почему система может быть доступной в целом, но не удовлетворять строгому A в CAP?
3. Как объяснить CAP vs PACELC на проектировании HR-профиля, не навешивая один AP/CP ярлык на всю платформу?

---

## 50. Saga и Axon Framework — терминология и границы гарантий (вопрос 68, 2026-11-29)

**Источники для правки:** `/Backend Interview/Wiki Source/Design-Principles.md` → `# SAGA` (примерно с строки 70); `/Backend Interview/Wiki Source/Axon-Framework.md` → введение / `### Saga`. Разделы **есть**, не создавать дубликат GoF. В рамках плана реорганизации §46 каноническое место — Distributed Systems / Saga с ссылками из Design Principles и Axon. Исходные файлы не переписаны.

**Что уже хорошо в источнике:** Saga = цепочка локальных транзакций и бизнес-компенсаций, orchestration с координатором, choreography без центрального координатора, react-to-events model, Camunda / Temporal / Axon как возможные инструменты.

**Что выделить/уточнить при переносе:**
- **Choreography** — участники реагируют на события и публикуют новые; не означает, что «каждый синхронно вызывает предыдущий сервис». Например: `PaymentAuthorized → InventoryFailed → PaymentService` получает событие и запускает `RefundPayment`, а `OrderService` независимо помечает заказ отменённым.
- **Orchestration** — один процесс/координатор хранит workflow-state и определяет следующие команды и compensation steps. Его отказ / доступность, хранение состояния и восстановление требуют внимания.
- **Compensation не равна техническому rollback:** refund — новая бизнес-операция, которая может завершиться неуспешно, потребовать retry, reconciliation или ручного вмешательства. Внешние irreversible effects (отправленное письмо, выданный доступ, внешние API) не всегда можно идеально отменить. Eventual consistency возможна при успешной обработке всей цепочки; Saga сама по себе не гарантирует автоматический успешный откат.
- **Обязательные production-механизмы:** idempotency ключи для повторных команд и компенсаций; durable state / inbox+outbox или другая надёжная публикация событий; retries/backoff/dead-letter/reconciliation; наблюдаемость по correlation/saga ID; версии и timeout/long-running workflows. Явно различать Kafka at-least-once и exactly-once внешних DB side effects.
- **Axon Framework:** `@Aggregate`, `@CommandHandler`, `@EventSourcingHandler`, `@Saga`, `@SagaEventHandler`, `CommandGateway` — инструменты обработки команд, событий и lifecycle. Текущее введение `Axon-Framework.md` сформулировано слишком сильно: «не нужно вручную писать логику оркестрации ... и компенсирующих транзакций». **Исправить** на «Axon предоставляет инфраструктуру routing, event handling, Saga lifecycle/persistence при корректной конфигурации; developer по-прежнему проектирует шаги и реализует бизнес-компенсации». Не отождествлять все Aggregates с обязательным Event Sourcing независимо от режима использования/версии Framework.

**Оценка вопроса 68:** **4/5, частично open-book**, потому что пользователь открыл свои заметки. Правильно воспроизвёл local tx + compensation и названия двух подходов; ошибочно объяснил choreography как вызовы предыдущих сервисов. **Следующий closed-book recall:** 2026-11-30, короткая задача на последовательность событий и 1 production edge case, не пересказ определения. Уверенность высокая в общем назначении, средняя в различии подходов; успешных подряд closed-book: 0.

**В контексте интервью 2026-11-30 на Java/Spring/Kafka HR-платформу:** Saga/Outbox/idempotency важнее знания Axon-specific annotations — Axon не указан в описании вакансии. Сценарий для тренировки: оформление/перевод сотрудника через HR, IAM и payroll и поведение при неуспешной выдаче доступа после успешного создания профиля.


---

## 51. JDBC — `Statement`, `PreparedStatement`, `CallableStatement`; SQL injection, bind parameters, PL/SQL (вопрос 72, 2026-11-29)

**Куда перенести в Wiki:** `/Backend Interview/Wiki Source/Java-&-Databases.md` → новый раздел **JDBC Fundamentals: Statement vs PreparedStatement vs CallableStatement** (логически перед jOOQ); в `Oracle-DB.md` → короткая ссылка из раздела PL/SQL procedures/functions на пример `CallableStatement`. Исходные Markdown файлы пока НЕ изменены; эта правка — план. Проверено по оригиналам: в `Java-&-Databases.md` есть только побочное упоминание PreparedStatement в примере jOOQ batching; отдельного сопоставления `Statement`, `PreparedStatement`, `CallableStatement` нет; `Oracle-DB.md` объясняет процедуры/PLSQL, но `CallableStatement` не упоминает.

**Диагностика:** пользователь (вопрос 72) самостоятельно вспомнил `PreparedStatement` и позиционные bind-параметры и назначение для защиты от SQL injection, но предположил, что это «автоматическое экранирование кавычек», а `CallableStatement` — вероятно «callback»; `Statement` предположительно выполняет готовую строку SQL. **2/5, closed-book, низкая уверенность; первая проверка 2026-11-30 перед интервью** или в ближайшем занятии, затем 1/3/7/14/30/60 дней. Пробел в знании терминов не эквивалентен отсутствию опыта ORM/Spring Data.

### Три JDBC интерфейса

| Тип | Получение | Назначение и параметры | Важные ограничения |
|---|---|---|---|
| `Statement` | `connection.createStatement()` | SQL передаётся строкой в `executeQuery(sql)`/`executeUpdate(sql)`/`execute(sql)`; нет JDBC bind placeholders | Конкатенация непроверенного пользовательского ввода в SQL опасна (SQL injection); сам `Statement` не «всегда небезопасен» для константного SQL |
| `PreparedStatement` | `connection.prepareStatement("SELECT ... WHERE id = ?")` | Bind placeholders `?`, `setLong(1, id)`, `setString(2, name)`; многократное исполнение с разными значениями; `executeQuery()`/`executeUpdate()` без SQL-строки в аргументе | Значения привязываются как данные, а не как новые SQL tokens; не просто «подставить кавычки». `?` не предназначен для динамических имён таблиц/колонок и структур SQL |
| `CallableStatement` | `connection.prepareCall("{call procedure_name(?, ?)}")` | Stored procedures/functions; `IN` через `setXxx`, `OUT` через `registerOutParameter`, `IN OUT` — и bind, и register; результат через `getXxx` после `execute()` | Название *Callable* — вызов DB routine, **не Java callback**; синтаксис и возврат/типы могут зависеть от СУБД/драйвера |

**Иерархия:** `Statement` ← `PreparedStatement` ← `CallableStatement` (интерфейсы расширяют предыдущие).

```java
// Statement: подходит для константного SQL; НЕ конкатенировать сюда пользовательский ввод.
try (Statement st = connection.createStatement();
     ResultSet rs = st.executeQuery("SELECT id FROM employees")) {
    while (rs.next()) { System.out.println(rs.getLong(1)); }
}

// PreparedStatement: позиции параметров нумеруются с ЕДИНИЦЫ.
try (PreparedStatement ps = connection.prepareStatement(
        "SELECT id FROM employees WHERE department_id = ? AND status = ?")) {
    ps.setLong(1, departmentId);
    ps.setString(2, "ACTIVE");
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) { System.out.println(rs.getLong("id")); }
    }
}

// CallableStatement: условный Oracle PL/SQL routine с IN и OUT.
// Процедура: calculate_bonus(p_employee_id IN NUMBER, p_bonus OUT NUMBER).
try (CallableStatement cs = connection.prepareCall("{call calculate_bonus(?, ?)}")) {
    cs.setLong(1, employeeId);
    cs.registerOutParameter(2, java.sql.Types.NUMERIC);
    cs.execute();
    java.math.BigDecimal bonus = cs.getBigDecimal(2);
}
```

**SQL injection:** binding `PreparedStatement` обеспечивает разделение структуры SQL и значений параметров в стандартном сценарии. Нельзя строить SQL через `"... WHERE name='" + userInput + "'"`. Для динамических identifiers (`ORDER BY` field, table name) выбираем allowlist и безопасно строим идентификатор, а не ставим `?` вместо имени колонки. Это не оправдывает передачу целого SQL fragment как bind-value.

**Performance / non-guarantees:** подготовка может уменьшить overhead разбора/планирования при повторных executions и облегчить batch operations, но не гарантирует большей скорости каждого запроса. Реальное server-side prepare, кеширование и reusable execution plan зависят от драйвера и DB; для pgJDBC релевантен `prepareThreshold` и statement cache, PostgreSQL может выбирать custom/generic plan. Не утверждать, что любой вызов `connection.prepareStatement` сразу создаёт server-side prepared plan или обязательно ускоряет запрос. Ссылка на pgJDBC документацию: https://jdbc.postgresql.org/documentation/server-prepare/ .

**JDBC транзакции:** `Connection` по умолчанию обычно работает в `autoCommit=true` (каждый SQL завершает свою транзакцию при выполнении по правилам JDBC). Для нескольких SQL в одной JDBC transaction: `setAutoCommit(false)`, `commit()`/`rollback()` + корректное закрытие/возврат connection. Не путать `Connection.autoCommit` с Kafka consumer `enable.auto.commit` или публикацией Kafka producer.

**Тест на 30 секунд (не выдавать ответы заранее):**
1. Назвать три JDBC statements, где bind parameters и где stored procedure OUT.
2. Почему `?` не подходит для `ORDER BY ?` как выбора имени колонки?
3. Почему `PreparedStatement` не обязан ускорять один короткий запрос?
4. Когда выбирать JdbcTemplate с parameters вместо голого `Statement`?

**Сверка терминов и API:** Java 21 JDBC `CallableStatement` https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/CallableStatement.html ; pgJDBC https://jdbc.postgresql.org/documentation/server-prepare/ .

---

## 52. Resilience: Bulkhead vs Circuit Breaker — изоляция ресурсов зависимостей (вопросы 76–77, 2026-11-29)

**Куда перенести в Wiki:** `/Backend Interview/Wiki Source/System-Design.md` → новый или дополненный раздел `Resilience Patterns / Bulkhead`; из Spring Cloud / REST разделов добавить ссылку на применение в Java/Spring (Resilience4j, timeout, fallback). **Этот текст — запланированное дополнение, исходные страницы Wiki не изменены.** Сценарий: `EmployeeService` синхронно вызывает `DocumentService` и `PayrollService`; `DocumentService` иногда зависает на 10–15 сек; функциональность payroll не должна деградировать из-за документов.

### Что такое Bulkhead

**Bulkhead** (*корабельная водонепроницаемая переборка*) — resilience pattern, который **ограничивает ресурсы или конкурентность, доступные одной зависимости / классу запросов**, чтобы проблема в одном направлении не заняла все ресурсы приложения и не вызвала *cascading failure*. При превышении лимита новые вызовы быстро отклоняются или ждут в строго ограниченной очереди; возможен честный fallback «Документы временно недоступны». Не подменять отсутствующие документы выдуманными данными.

**Пример:** `EmployeeService` обрабатывает 100 одновременных HTTP-запросов, 100 servlet threads. Если каждый запрос ждёт зависший `DocumentService`, не останется servlet threads для других endpoint, включая `PayrollService`. Вводим лимит, например **не более 10 одновременно исполняемых вызовов DocumentService на pod**. Остальным — быстрый отказ/fallback, без бесконечной очереди. Для `PayrollService` — отдельная квота/изоляция. В реальности выбирать размеры по concurrency, latency/SLO, нагрузке и метрикам, а не магическое число 10.

### Почему Circuit Breaker один не решает задачу

**ОСОБО ВЫДЕЛИТЬ В WIKI И НА ИНТЕРВЬЮ — `Circuit Breaker` + `Bulkhead` обычно полезно применять ВМЕСТЕ (плюс `Timeout`).** Это не взаимоисключающие решения: `Circuit Breaker` измеряет здоровье downstream и включает fail-fast после ошибок/slow calls; `Bulkhead` сразу ограничивает одновременно занятые ресурсы, даже пока breaker `CLOSED`. `Timeout` ограничивает длительность каждого допущенного вызова. При отказе `DocumentService` такой набор защищает `PayrollService` от cascading failure. **Не обещать, что связка обязательна всегда:** выбор и лимиты зависят от критичности операции, concurrency, общего resource budget и SLO. `Retry` — только выборочно, в рамках deadline и при безопасной семантике/idempotency.


- **Circuit Breaker** — динамический механизм на основе исходов вызовов: при превышении failure-rate / slow-call-rate thresholds переходит `CLOSED → OPEN` (fail-fast); позднее `HALF_OPEN` допускает ограниченное количество пробных вызовов и может снова закрыться. Отвечает на вопрос **«продолжать ли вызывать зависимость?»**
- **Bulkhead** — устанавливает жёсткий предел **«сколько вызовов / ресурсов зависимость может занять одновременно?»**, в том числе **пока Circuit Breaker ещё CLOSED** и собирает статистику, и когда зависимость медленная, но не превышает пороги открытия.
- Гонка по времени: DocumentService внезапно зависает, Circuit Breaker ещё CLOSED, десятки запросов могут занять все servlet threads до накопления статистики для открытия. Bulkhead срабатывает с первого превышения concurrency-limit. Динамический Breaker не эквивалентен admission control.
- Если Circuit Breaker «просто навечно открыть», документы перестанут возвращаться даже после восстановления. Продуманное recovery предполагает переход в HALF_OPEN или иной механизм проверки доступности.

| Механизм | Ключевое ограничение | Что не гарантирует |
|---|---|---|
| Timeout | Максимальная длительность ожидания вызова при корректной поддержке timeout в HTTP-клиенте (connect/read/response и общий deadline при необходимости) | Не гарантирует ограничение количества одновременных зависших запросов; отмена может не прервать уже начатую работу downstream |
| Circuit Breaker | Предотвращает постоянные вызовы в деградирующий downstream после достижения порогов | **Не** ограничивает concurrency до срабатывания / в CLOSED |
| Bulkhead | Concurrency/resource cap per dependency, bounded queue or fail fast | Не диагностирует здоровье downstream и не заменяет timeout |
| Retry | Повтор при *отдельных временных* ошибках, с backoff/jitter и budget | Без ограничений усугубляет перегрузку, может дублировать побочные эффекты без idempotency |

### Два варианта Bulkhead

1. **Semaphore Bulkhead:** например, semaphore на 10 permits вокруг обращения к DocumentService. Один request thread продолжает исполнять блокирующий HTTP-вызов, но не более 10 таких вызовов идут одновременно; остальные могут немедленно получить fallback при отсутствии permit. **Не создаёт отдельный пул потоков**, не освобождает автоматически servlet thread при ожидании I/O, но резко ограничивает количество таких занятых вызовов. Учитывать permit-acquisition wait и timeout.
2. **Thread Pool Bulkhead:** отдельный executor с фиксированным числом workers и **ограниченной** очередью для вызовов конкретной зависимости (если модель выполнения допускает offload). Защищает другие executor pools от блокировки workers, но **перенос работы в executor сам по себе не освобождает вызывающий HTTP thread**, если тот синхронно ждёт результат через `Future.get()/join()`. Нужны deadlines и осмысленная модель async/rejection. У Resilience4j имеются `SemaphoreBulkhead` и `ThreadPoolBulkhead`; наличие/поведение интеграции зависит от используемого API и версий Spring/Resilience4j.

**Практическая стратегия в HR:**
- `DocumentService` не критичен для открытия профиля; `timeout` (примерно сотни мс – несколько сек по SLO, не назначать значение вслепую) + `semaphore bulkhead` + `circuit breaker` + truthful fallback «документы временно недоступны».
- `PayrollService` — отдельные capacity budget, timeout, приоритеты и fallback по бизнес-требованиям; финансовые операции не маскировать как успешные при ошибке. Учитывать общий HTTP/servlet thread pool, connection pools, per-pod/total concurrency, shared downstream saturation.
- `Retry` только когда допустим, обычно не на каждый таймаут под перегрузкой; bounded retries/backoff/jitter, idempotency и общий deadline запроса.
- Метрики: bulkhead available/occupied permits, rejected calls, breaker state/open transitions, error/slow-call rate, HTTP active threads, queue depth, downstream p95/p99 latency, fallback rate и пользовательские SLO.

**Результат Active Recall:** пользователь сначала не знал термина Bulkhead (вопрос 76, **3/5** за набор resilience patterns); после объяснения (вопрос 77) **самостоятельно объяснил разделение пулов для DocumentService/PayrollService**, но справедливо уточнил, зачем нужен Bulkhead, если Circuit Breaker тоже может fail-fast. После разбора различия — **4/5 за понимание, с подсказкой ранее**. Не считать паттерн устойчиво усвоенным: проверить **2026-11-30** или на следующем занятии, закрытая книга, новый сценарий с CLOSED breaker и резким ростом latency; далее интервалы 3/7/14/30/60 дней при стабильных правильных ответах.

**Короткий тест на повторение (не раскрывать ответ заранее):** `DocumentService` начал отвечать 10 секунд, Circuit Breaker ещё CLOSED; 100 HTTP threads, 100 запросов одновременно. Какие ресурсы кончатся первыми? Что изменит semaphore bulkhead на 10 permits? Почему timeout и breaker всё равно полезны?

---

## 53. PostgreSQL TOAST: хранение больших `text` / `bytea` / `jsonb`; отличие от Large Objects (вопрос 82, 2026-11-29)

**Куда перенести:** `/Backend Interview/Wiki Source/PostgreSQL.md` → расширить существующий подраздел `## 1.12. TOAST`. **Не Oracle: только PostgreSQL.** Этот `UPDATE.md` — план и готовый материал для переноса; оригинальный Markdown Wiki пока не редактировался.

### Что такое TOAST и как устроен физически

`TOAST` = **The Oversized Attribute Storage Technique** — встроенный механизм PostgreSQL для переменно-размерных полей (`text`, `bytea`, `jsonb` и др.), чьё значение велико относительно размера страницы heap (обычно 8 KiB). TOAST не является SQL-типом `BLOB` и не является отдельной внешней файловой системой.

- В обычной heap-строке могут находиться короткие значения и **TOAST pointer** на вынесенное большое значение.
- PostgreSQL **может сжать** значение; если строка всё ещё слишком велика, **может вынести** его в связанную с основной таблицей внутреннюю TOAST-таблицу (`pg_toast`). Вынесенный объект хранится во фрагментах (**chunks**, примерно 2 KiB по умолчанию), каждая часть имеет идентификатор значения и номер части; PostgreSQL при необходимости восстанавливает исходное значение.
- **Не все значения `text`/`bytea` хранятся снаружи**: маленькое значение может остаться inline; решение зависит от фактической длины, сжатия и storage strategy (`EXTENDED` — стандартно для многих подходящих типов, `EXTERNAL`, `MAIN`, `PLAIN`).
- PostgreSQL по возможности не читает TOAST chunks, если запросу не требуется само значение. В примере ниже чтение PDF **обычно не требуется**:

```sql
SELECT id, document_name
FROM employee_documents
WHERE id = 42;
```

Читается нужная heap/index информация; столбец `content bytea` не выбран и не используется в фильтрах или вычислениях, поэтому большие out-of-line данные **не нужно deTOAST-ить**. Но `SELECT content`, функция над ним или фильтр по содержимому могут потребовать чтения/распаковки и добавить I/O/CPU.

**Нюанс UPDATE:** если обновить **другой** столбец и не менять вынесенное значение, PostgreSQL обычно может **сохранить прежний TOAST pointer** без повторного копирования всего PDF. Поэтому утверждение «любой UPDATE широкой строки непременно переписывает весь TOAST» — ошибочно. При изменении большого `content` может потребоваться создание новой версии и новых TOAST chunks, WAL, повышенный I/O и последующая очистка мёртвых версий VACUUM.

### `BYTEA` + TOAST против PostgreSQL Large Objects

| Вариант | Как использовать | Характерные свойства |
|---|---|---|
| `BYTEA` | Обычный столбец таблицы; TOAST работает прозрачно | Простой SQL/JDBC mapping, атомарно управляется с записью; доступ к большому полю обычно как к одному значению, максимальный размер одного значения около 1 GiB |
| Large Objects (`pg_largeobject`) | Отдельный объект, на который обычно хранят `oid` | Отдельное хранилище и streaming/частичный доступ, может быть полезно для очень больших файлов (до ~4 TiB); важно отдельно управлять жизненным циклом, правами и удалением/`lo_unlink` |

**PostgreSQL не имеет привычного Oracle `BLOB` как отдельного встроенного типа столбца**: для бинарного содержимого часто используют `bytea` или интерфейс Large Objects. Слово *BLOB* в общем разговоре означает «большой бинарный объект», но не тождественно PostgreSQL TOAST.

Для документов HR-платформы 5–10 MiB сравнивать также **object storage + metadata в PostgreSQL** против хранения содержимого в БД: нужно учитывать транзакционность, backup/restore, WAL/replication, стоимость I/O, security/permissions и организационные требования. Нельзя делать категорический вывод «PDF всегда хранить в БД» или «никогда не хранить в БД».

**Уместная диагностика:** `pg_total_relation_size('employee_documents')` включает дополнительные структуры; найти связанную TOAST-таблицу можно через `pg_class.reltoastrelid`; далее оценить `pg_total_relation_size` для TOAST relation. `pg_column_size()` показывает размер значения в его текущем представлении, но не является простым счётчиком «байт, прочитанных из TOAST». Для профилирования реального чтения использовать `EXPLAIN (ANALYZE, BUFFERS)` (учитывать воздействие на production и cache effects).

**Active Recall (closed-book, новый контекст):** большой `jsonb` в `employee_profile`, два запроса — только `id` и `status` vs `SELECT profile`; какой запрос, вероятнее, читает TOAST? Что будет, если обновить только `status`, не меняя `profile`? Чем `bytea` отличается от Large Objects?

**Источники:**
- https://www.postgresql.org/docs/18/storage-toast.html
- https://www.postgresql.org/docs/18/lo-intro.html
- https://www.postgresql.org/docs/18/datatype-binary.html

---

## 54. PostgreSQL PL/pgSQL: процедуры, функции и exception handling — НЕ Oracle PL/SQL (2026-11-29)

**Куда перенести:** `/Backend Interview/Wiki Source/PostgreSQL.md` → новый короткий раздел `PL/pgSQL Fundamentals` рядом с разделами SQL/transactions; в `Java-&-Databases.md` можно сделать ссылку на вызовы функций/процедур через JDBC. **Не изменять `Oracle-DB.md`: пользователь уточнил, что хочет материал именно по PostgreSQL.**

**Название:** `PL/pgSQL` — процедурный язык PostgreSQL. `PL/SQL` — процедурный язык Oracle; похожи по задачам, но **не тождественны по синтаксису и поведению**. `PL/pgSQL` позволяет использовать переменные, блоки `DECLARE/BEGIN/END`, `IF`, циклы, `EXCEPTION`, триггеры, функции и процедуры.

### Функция: возвращает значение, вызывается в `SELECT`

```sql
CREATE OR REPLACE FUNCTION employee_document_count(p_employee_id bigint)
RETURNS bigint
LANGUAGE plpgsql
AS $$
DECLARE
    v_count bigint;
BEGIN
    SELECT count(*) INTO v_count
    FROM employee_documents
    WHERE employee_id = p_employee_id;
    RETURN v_count;
END;
$$;

SELECT employee_document_count(42);
```

Синтаксис `SELECT ... INTO переменная` внутри `PL/pgSQL` — присваивание результата запроса переменной, не `SELECT INTO new_table` из обычного SQL. Для строго одного результата можно использовать `INTO STRICT`, тогда отсутствие/множественность строки вызывает ошибку.

### Процедура: вызывается через `CALL`

```sql
CREATE OR REPLACE PROCEDURE rename_employee_document(p_id bigint, p_name text)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE employee_documents
    SET document_name = p_name
    WHERE id = p_id;

    IF NOT FOUND THEN
        RAISE EXCEPTION 'Document id % not found', p_id;
    END IF;
END;
$$;

CALL rename_employee_document(42, 'contract.pdf');
```

`FOUND` в PL/pgSQL после `UPDATE` показывает, затронуты ли строки. `RAISE EXCEPTION` прерывает обычное выполнение и влияет на текущую транзакцию, если исключение не обработано. **Ошибка не означает автоматическое «успешно проглотили исключение»**.

### Транзакции и исключения: интервью-нюансы

- Вызов функции внутри SQL выполняется в транзакционном контексте SQL-запроса; **функция не делает независимый commit**. Не переносить Java `@Transactional` механически на PL/pgSQL.
- PostgreSQL **процедура**, вызванная подходящим top-level `CALL`, может в разрешённых условиях управлять транзакциями (`COMMIT`/`ROLLBACK`); **функция** — нет. Внутри явной `BEGIN ... COMMIT` внешней транзакции при `CALL` собственное transaction control процедуры недопустимо. Есть и другие ограничения (например, блок с `EXCEPTION` реализует subtransaction и не разрешает завершить транзакцию внутри такого блока).
- Обработка `EXCEPTION WHEN ... THEN` в PL/pgSQL позволяет перехватить определённую ошибку, но **не стоит бездумно использовать `WHEN OTHERS THEN NULL`**: это скрывает реальные сбои.
- `CallableStatement` в Java JDBC может вызывать процедуры с параметрами; `SELECT function(...)` — также нормальный путь вызова PostgreSQL функции. Не смешивать PostgreSQL функцию, PostgreSQL процедуру и Oracle PL/SQL procedure.

**Active Recall (closed-book):** чем `CREATE FUNCTION` отличается от `CREATE PROCEDURE` в PostgreSQL? В каких случаях вызов выполняется через `SELECT`, а в каких через `CALL`? Что произойдёт с незахваченным `RAISE EXCEPTION`?

**Источники:**
- https://www.postgresql.org/docs/18/plpgsql-overview.html
- https://www.postgresql.org/docs/18/plpgsql-structure.html
- https://www.postgresql.org/docs/18/sql-createprocedure.html
- https://www.postgresql.org/docs/18/sql-call.html

---

## 55. Итог последнего блока интервью: Java Concurrency, MVCC, Kafka ISR, JVM Heap, PostgreSQL Indexes, JDBC (вопросы 78–86, 2026-11-29)

**Назначение:** уточнения и компактный журнал после последней серии ответов перед интервью 2026-11-30. Это **дополнение** к уже существующим §43–54, а не дублирование/замена всего конспекта. Исходная GitHub Wiki не изменена. Для переноса использовать файлы в `/Backend Interview/Wiki Source/`.

### Java `synchronized`: monitor, atomicity и visibility (№78)

**Оценка: 4/5, closed-book.** Пользователь правильно вспомнил: `public synchronized void increment()` блокирует монитор `this`. Два объекта `Counter c1/c2` используют разные мониторы, тогда как `static count` общий. `count++` неатомарен, возможен lost update. Верные исправления: общий `static synchronized` / `synchronized(Counter.class)` либо `AtomicInteger.incrementAndGet()`.

**Точечная коррекция:** «разные мониторы» НЕ означает, что `main` после `t1.join(); t2.join();` не увидит записи. Завершение потока *happens-before* успешному возврату `join()`; видимость есть, но потерянные инкременты не восстановятся. `volatile` обеспечивает visibility, но не превращает `count++` в atomic RMW. `synchronized` обеспечивает mutual exclusion **только между потоками, использующими один и тот же monitor**, а также соответствующую happens-before связь unlock → последующий lock того же монитора. Повторить новым примером без подсказки, не тем же кодом.

### PostgreSQL MVCC: long transactions и `xmin horizon` (№79)

**Оценка: 2/5, closed-book.** Пользователь снова объяснял bloat «ростом количества snapshots» и предполагал только высокие thresholds autovacuum. **Коррекция:** `UPDATE` создаёт новые tuple versions; snapshots не являются копиями строк. Если транзакция удерживает snapshot/XID, препятствующий продвижению cleanup horizon (`xmin`), VACUUM может запускаться, но не вправе удалять ещё потенциально видимые старые versions. Накопление tuples ведёт к bloat. Диагностика: `pg_stat_activity` (`xact_start`, `state`, `backend_xmin`, `backend_xid`), `pg_stat_user_tables` (`n_dead_tup` как оценка), `pg_stat_progress_vacuum`, replication slots и prepared transactions.

**Уточнение условий задачи:** сам факт длительного `idle in transaction` после завершённого `SELECT` не всегда удерживает snapshot, который мешает VACUUM: при `READ COMMITTED` обычный statement snapshot освобождается после statement; при `REPEATABLE READ` долгоживущий snapshot может удерживать старые tuples. Нельзя автоматически диагностировать bloat исключительно по длительности транзакции; проверять фактический `backend_xmin`/XID и другие источники horizon. Повторить 2026-11-30/следующее занятие: *что именно растёт — snapshot или heap tuple versions, что VACUUM не может удалить и почему?*

### Kafka ISR / producer acks (№80)

**Оценка: 4/5, closed-book.** При `replication.factor=4`, `min.insync.replicas=3`, текущем ISR={leader, 1 follower} (2): с `acks=all` запись не может успешно подтвердиться; producer получит ошибку недостаточного ISR (возможны retries). При `acks=1` лидер может подтвердить запись, хотя повышается риск потери сообщения при его отказе до репликации. **Важно:** `min.insync.replicas` ограничивает записи при `acks=all`, а не является «минимальным числом реплик для работы всего Kafka cluster»; `acks=all` ждёт текущие in-sync replicas, а не просто произвольные 3. Следующий повтор — другой RF/minISR и failure scenario, через ~3 дня после уверенного closed-book ответа.

### JVM: `Java heap space`, leak vs working set (№81)

**Оценка: 3/5, частично open-book.** Пользователь правильно вспомнил class histogram, heap dump, VisualVM, Eclipse MAT, Dominator Tree и `Path To GC Roots`, а также понятия young/old generations. Но начал с native/JNI, хотя явно дано `OutOfMemoryError: Java heap space`. **Приоритет — Heap**, прежде всего динамика used heap **после GC** при сопоставимой нагрузке. Реальная Java-heap leak — ненужные бизнес-объекты остаются *strongly reachable* из GC roots; устойчивое увеличение live set after GC при стабильной нагрузке — сигнал. Большой легитимный рабочий набор может достигать плато и всё равно не влезать в -Xmx, это не обязательно leak. Old Gen сам по себе не доказывает leak, и молодое поколение не исключает её.

**Терминология для восстановления по памяти:** `shallow heap` (не *shadow heap*) — размер самого объекта; `retained heap` — объём памяти, который станет освобождаемым при исключении удерживающего объекта и удерживаемых им объектов из графа; в Eclipse MAT `Leak Suspects Report` содержит блоки `Problem Suspect` (не *Problem Inspector*). `GC.class_histogram` показывает классы/количество/shallow bytes, но не цепочки удержания. Источник в Wiki — `JVM-(Memory-Leak).md`; проверить `Dominator Tree`, `Path To GC Roots`, разницу leak vs undersized heap. Повторить 2026-11-30 коротким closed-book вопросом.

### PostgreSQL TOAST, B-tree, Index Only Scan (№82–84)

- **TOAST №82: 3/5, частично open-book**. Верно назван смысл: сжатие и при необходимости out-of-line хранение больших `text`/`bytea`/`jsonb`. Расшифровка: **The Oversized Attribute Storage Technique**. Внешнее значение хранится в chunk-ах отдельной TOAST-таблицы; основная tuple хранит pointer. Не каждое значение обязательно выносится. При `SELECT id, document_name ...` большой PDF в `content BYTEA` обычно не нужно читать/детоастить, если колонка не нужна; это пользователь объяснил верно самостоятельно в follow-up. §53 уже содержит подробный блок, повторить без чтения заметок. PostgreSQL `BYTEA`/TOAST и Large Objects (`oid`/`pg_largeobject`) — разные механизмы.
- **B-tree №83: 4/5, closed-book**. Уверенно вспомнил balanced tree root/internal/leaf и порядок ключей `(a,b,c)`; эффективны запросы по ведущему левому префиксу, типичная комбинация equality по начальным колонкам и range по следующей. Условие только по `b` без `a` часто менее эффективно, но индекс не обязательно полностью непригоден; решения зависят от статистики, selectivity и версии PostgreSQL (в т.ч. skip scan).
- **Index Only Scan №84: 5/5, closed-book**. Для `(department_id) INCLUDE(name,salary)` индекс содержит все нужные поля, но для отсутствия heap fetches нужна MVCC visibility: страницы в visibility map помечены `all-visible`. После UPDATE/INSERT бит может сбрасываться; VACUUM восстанавливает его при выполнении условий. `EXPLAIN (ANALYZE, BUFFERS)` и `Heap Fetches` помогают проверить реальный heap access. Это сильный результат; позже повторить новым запросом, не исключать из spaced repetition.

### Java `equals`/`hashCode` (№85)

**Оценка: 4/5, closed-book.** В `HashMap<Employee,String>`, где `Employee.equals` сравнивает ID, а `hashCode` не переопределён, `map.get(new Employee(42))` обычно вернёт `null`, хотя ключ с равным ID был ранее вставлен; разные identity hash могут направить поиск иначе. Редкие hash collisions не гарантируют результат, поэтому нарушение контракта критично. Правило: `a.equals(b) == true` ⇒ `a.hashCode() == b.hashCode()`. Исправление `Long.hashCode(id)` и стабильные поля ключа. Повторить через 3–7 дней с mutable key или HashSet, не тем же примером.

### JDBC `CallableStatement` (№86 — НЕ завершён)

Пользователь смог узнать название `CallableStatement`, но не воспроизвёл передачу `IN`/`OUT` параметров до остановки занятия. **Не засчитывать как успешный closed-book ответ**. В §51 уже есть основная теория, §54 — PL/pgSQL. Для PostgreSQL различать: функции обычно удобно вызывать обычным параметризованным `SELECT get_employee_salary(?)` через `PreparedStatement` (результат `ResultSet`), процедуры — `CALL ...`; использование JDBC escape call syntax через `CallableStatement` зависит от особенностей pgJDBC и режима вызова. Конкретный JDBC callback к Java здесь ни при чём. Для `CallableStatement` — `setXxx` для IN, `registerOutParameter` для OUT, `execute`, `getXxx` для результата. На интервью не смешивать Oracle PL/SQL и PostgreSQL PL/pgSQL.

### Режим следующего занятия / перед интервью

**Следующие вопросы, по одному, без выдачи решения:**
1. JDBC: самостоятельно назвать `Statement`/`PreparedStatement`/`CallableStatement`, IN vs OUT, чем PostgreSQL FUNCTION отличается от PROCEDURE — высокая срочность.
2. PostgreSQL: long snapshot, xmin horizon, VACUUM без очистки; связь с isolation level — 2/5, высокая срочность.
3. JVM: OOME heap vs actual leak и 2-3 диагностических инструмента — 3/5 частично open-book.
4. Java JMM: `synchronized` instance/static, monitors, `join()`, visibility vs atomicity — укрепить 4/5.
5. Kafka: consumer poll/rebalance `max.poll.interval.ms`, `max.poll.records`, offset commit — ранее 2–3/5; не заменять повторение ISR только успешным №80.
6. Короткий раунд терминов: `Builder`, `Strategy`, SOLID, Saga choreography/orchestration, CAP, Bulkhead; периодически return to HashMap/HashSet.

**Текущий статус документа:** это мастер-план правок для исходных Wiki Markdown; §1–55 включают прежние материалы и эту финальную серию. **Не утверждать, что исходная Wiki/GitHub изменена.**
