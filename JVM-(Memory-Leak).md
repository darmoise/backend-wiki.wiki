Утечка памяти в JVM представляет собой ситуацию, когда объект уже не нужен бизнес-логике, но остается достижимым от GC Roots. Пока существует цепочка сильных ссылок от GC Roots до объекта, сборщик мусора считает объект живым и не освобождает его.

Важно отличать утечку от нормального роста памяти. Нормальный кэш может расти до заданного лимита, затем стабилизироваться. Утечка обычно продолжает расти после прогрева приложения, переживает сборки мусора и со временем приводит к частым GC, деградации latency или `OutOfMemoryError`.

**_Типичные источники утечек:_**
1. статические коллекции, в которые добавляют объекты и не удаляют их;
2. `ThreadLocal` без `remove()` в потоках из пула;
3. неограниченный кэш без TTL, лимита размера и политики вытеснения;
4. listeners и callbacks, которые зарегистрировали, но не отписали;
5. `ClassLoader` leak после redeploy в application server;
6. direct memory и native memory, которые удерживаются вне Java heap;
7. незакрытые ресурсы, например файлы, сокеты, JDBC-объекты и внешние handles.

Практический признак утечки состоит не в самом факте большого heap, а в том, что объем живых объектов после Full GC или старших сборок продолжает расти и не возвращается к стабильному уровню.

## RSS / PSS / JVM Heap / Container Memory

**RSS (Resident Set Size)**: сколько страниц памяти конкретного процесса сейчас резидентны в физической RAM. Это **не размер Java Heap** и **не вся память контейнера**. В RSS входят резидентные страницы heap, off-heap/native allocations, загруженные shared libraries и memory mappings. Общие страницы могут попасть в RSS нескольких процессов одновременно.

**PSS (Proportional Set Size)**: как RSS, но shared memory распределяется между процессами пропорционально числу пользователей этих страниц. Если нужно оценить вклад одного процесса с учётом shared mappings, PSS часто полезнее RSS.

**VmSize / VSZ**: виртуальное адресное пространство процесса, в том числе зарезервированное, но физически не занятое. Большой VmSize сам по себе не означает leak и не равен RSS.

**Used Heap**: сколько памяти JVM считает занятой Java-объектами. **NMT** показывает отслеживаемые HotSpot native allocations (`reserved`/`committed`), но не является измерением RSS и не учитывает все сторонние allocations. **Container memory (`memory.current` для cgroup v2)** учитывает память на уровне cgroup: anonymous memory, file cache, tmpfs/shmem, kernel memory и процессы в этой cgroup. Нельзя приравнивать `used heap`, NMT, RSS и `memory.current`.

```bash
# Память Java PID
cat /proc/<pid>/status | grep -E 'VmRSS|VmSize|RssAnon|RssFile|RssShmem'
cat /proc/<pid>/smaps_rollup  # Rss / Pss / shared-private breakdown

# Память cgroup v2
cat /sys/fs/cgroup/memory.current
cat /sys/fs/cgroup/memory.stat
```

**Production кейс:** heap после GC = 400 MB (стабилен), NMT = stable, RSS Java PID = 750 MB (стабилен), `memory.current` вырос с 900 MB до 1.9 GiB. **Сразу искать JNI leak ошибочно**: утечка внутри Java-процесса обычно проявилась бы в его RSS. Сначала разделить cgroup accounting и процессы, затем смотреть `memory.stat` (`anon`, `file`, `shmem`, `slab`), page cache, tmpfs и другие процессы. Рост `file` не всегда leak: часть page cache ядро может освободить. Если же **RSS Java PID растёт, а NMT стабилен**, тогда проверять buffer pools (прежде всего `mapped`), JNI/native libraries и allocator fragmentation.

Подробный порядок расследования: раздел «Почему Native Memory Tracking может не показывать утечку» ниже и сценарий «JVM OOMKilled в Kubernetes при свободном Heap» в `Production-Incident-Troubleshooting.md`.

## Что смотреть до heap dump
Heap dump не всегда нужен первым шагом, иногда достаточно быстро понять направление проблемы по метрикам и срезам работающего процесса.

**_Минимальный порядок диагностики:_**
1. посмотреть, растет ли used heap после GC;
2. проверить частоту GC и время пауз;
3. снять class histogram несколько раз с интервалом;
4. проверить thread dump, если есть подозрение на `ThreadLocal`, зависшие задачи или слишком много потоков;
5. проверить native memory, если ошибка связана с direct memory, metaspace или native thread;
6. снять heap dump, если нужно понять, кто удерживает объекты.

**_Полезные команды:_**
```bash
# показывает запущенные Java-процессы и их main class или jar
jps -l

# показывает статистику GC каждую секунду: загрузку поколений heap, metaspace и время GC
jstat -gcutil <pid> 1000

# показывает краткую информацию по heap: размер, используемую память и параметры heap
jcmd <pid> GC.heap_info

# показывает histogram объектов в heap: класс, количество instances и shallow size
jcmd <pid> GC.class_histogram

# снимает thread dump: состояния потоков и stack trace каждого потока
jcmd <pid> Thread.print
```

`GC.class_histogram` показывает классы, количество объектов и shallow heap. Он отвечает на вопрос, каких объектов много. Он не отвечает на вопрос, кто удерживает эти объекты. Для поиска удерживающей цепочки нужен heap dump и анализ через MAT или VisualVM.

Class histogram полезно снимать несколько раз:

```bash
jcmd <pid> GC.class_histogram > hist-1.txt
sleep 30
jcmd <pid> GC.class_histogram > hist-2.txt
sleep 30
jcmd <pid> GC.class_histogram > hist-3.txt
```

Если одни и те же классы постоянно растут, это хороший кандидат для дальнейшего анализа.

**_Примеры диагностических команд_**
- **команда `jps -l`** показывает запущенные Java-процессы и их PID:
  ```bash
  jps -l
  # Вывод
  18420 org.springframework.boot.loader.launch.JarLauncher
  19177 wiki.jvm.memory.MemoryLeakLabApplication
  19204 jdk.jcmd/sun.tools.jps.Jps
  ```
  
  **_Где:_**
  1. `19177` это PID Java-процесса;
  2. `wiki.jvm.memory.MemoryLeakLabApplication` это main class;
  3. этот PID можно передавать в `jcmd`, `jmap`, `jstack` и `jstat`.
- **команда `jstat -gcutil`** показывает краткую статистику по heap и GC в процентах:
  ```bash
  jstat -gcutil <pid> 1000
  # Вывод
  S0     S1     E      O      M     CCS     YGC    YGCT    FGC    FGCT     CGC    CGCT       GCT
  0.00  92.31  44.12  78.45  88.01  76.10    42   0.321      2   0.184       0   0.000     0.505
  0.00  92.31  61.77  79.02  88.01  76.10    43   0.329      2   0.184       0   0.000     0.513
  0.00  92.31  73.42  80.10  88.01  76.10    43   0.329      2   0.184       0   0.000     0.513
  ```
  
  **_Где:_**
  1. `E` показывает заполнение Eden;
  2. `O` показывает заполнение old generation;
  3. `M` показывает заполнение Metaspace;
  4. `YGC` показывает количество young GC;
  5. `FGC` показывает количество Full GC;
  6. `GCT` показывает суммарное время GC.
  
  Если `O` после сборок продолжает расти и не возвращается к стабильному уровню, это признак роста live set или утечки; если `FGC` растет, а память почти не освобождается, нужно снимать heap dump.
- **команда `GC.heap_info`** показывает сводку по heap текущего процесса:
  ```bash
  jcmd <pid> GC.heap_info
  
  #Вывод
  19177:
   garbage-first heap   total 65536K, used 59218K [0x00000000fc000000, 0x0000000100000000)
    region size 1024K, 8 young (8192K), 2 survivors (2048K)
   Metaspace       used 10432K, committed 10624K, reserved 1114112K
    class space    used 1210K, committed 1280K, reserved 1048576K
  ```
  
  **_Где:_**
  1. `total` показывает текущий размер heap;
  2. `used` показывает занятый heap;
  3. `region size` полезен для G1 GC;
  4. `Metaspace used` показывает занятый Metaspace.
  
  Важно запомнить, что `GC.heap_info` дает быстрый снимок состояния памяти, но не показывает, какие объекты удерживают heap.

- **команда `GC.class_histogram`** показывает, какие классы занимают память в heap в момент выполнения команды.
   ```bash
   jcmd <pid> GC.class_histogram
   
   # Вывод
    num     #instances         #bytes  class name
   -------------------------------------------------------
      1:          10360       32956056  [B
      2:           1161        2452064  java.lang.String
      3:           1338         192672  java.util.HashMap$Node
      4:           1030         164800  wiki.jvm.memory.Payload
      5:            124          32768  java.util.ArrayList
      6:            341          27280  java.lang.Object[]
   ```
   
   **_Где:_**
   1. `num` показывает порядковый номер строки в отчете;
   2. `#instances` показывает количество объектов этого класса;
   3. `#bytes` показывает суммарный shallow heap объектов этого класса;
   4. `class name` показывает имя класса.
   
   Важно понимать, что `#bytes` показывает shallow heap, а не retained heap. Shallow heap (поверхностный размер) это память самих объектов выбранного класса. Retained heap (удерживаемый размер) показывает, сколько памяти освободится, если удалить объект вместе со всеми объектами, которые он удерживает.

   **_Пример:_**
   ```text
      1:          10360       32956056  [B
   ```

   `[B` означает `byte[]`. Такая строка часто оказывается наверху, потому что строки, буферы, payload-объекты и сериализованные данные внутри используют массивы байт.
   
   **_Пример вывода для static collection leak:_**
   ```text
    num     #instances         #bytes  class name
   -------------------------------------------------------
      1:          12000       62914560  [B
      2:           1200         192000  wiki.jvm.memory.Payload
      3:              1             24  java.util.ArrayList
   ```
   
   Такой вывод говорит, что в heap много `Payload` и связанных с ними `byte[]`. Причина удержания будет видна только в heap dump. Например, в Eclipse MAT можно увидеть цепочку:
   
   ```text
   GC Root
     -> class StaticCollectionLeakScenario
        -> static field LEAK
           -> ArrayList
              -> Payload
                 -> byte[]
   ```
   
   `GC.class_histogram` подходит для быстрого ответа на вопрос, какие объекты сейчас занимают heap. Для ответа на вопрос, кто удерживает эти объекты, нужно смотреть heap dump, dominator tree и path to GC roots.
- **команда `Thread.print`** показывает thread dump работающего процесса.
   ```bash
   jcmd <pid> Thread.print
   ```
   
   **_Фрагмент вывода:_**
   ```text
   "pool-1-thread-2" #24 prio=5 os_prio=0 cpu=120.42ms elapsed=90.31s tid=0x00007f... nid=0x5b03 waiting on condition
      java.lang.Thread.State: TIMED_WAITING (sleeping)
           at java.lang.Thread.sleep(java.base@17.0.10/Native Method)
           at wiki.jvm.memory.ThreadLocalLeakScenario.lambda$run$0(ThreadLocalLeakScenario.java:24)
           at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1136)
           at java.lang.Thread.run(Thread.java:840)
   ```
   
   **_Что можно понять:_**
   1. поток `pool-1-thread-2` жив;
   2. поток находится в состоянии `TIMED_WAITING`;
   3. стек показывает, что поток выполнял код `ThreadLocalLeakScenario`;
   4. если heap dump показывает удержание памяти через этот поток, нужно проверить `ThreadLocalMap` и локальные переменные потока.
   
   Thread dump не показывает retained heap. Он помогает связать память с живыми потоками, зависшими задачами, thread pool и `ThreadLocal`.
- **команда `GC.heap_dump`** снимает heap dump с работающего процесса.
   ```bash
   jcmd <pid> GC.heap_dump /tmp/app.hprof
   ```
   
   **_Пример вывода:_**
   ```text
   19177:
   Heap dump file created [/tmp/app.hprof]
   ```
   
   После этого файл можно открыть в VisualVM или Eclipse MAT. Для production важно помнить, что снятие dump может остановить приложение на время и создать большой файл.
- **команду `jmap`** можно использовать как альтернативу для снятия heap dump.
    ```bash
    jmap -dump:format=b,file=/tmp/app.hprof <pid>
    ```

    **_Пример вывода:_**
    ```text
    Dumping heap to /tmp/app.hprof ...
    Heap dump file created [73541891 bytes in 1.243 secs]
    ```

    Для новых JDK обычно удобнее начинать с `jcmd`, но `jmap` тоже часто встречается в инструкциях и старых runbook.
- **команда `VM.native_memory`** нужна, когда проблема может быть не в Java heap, а в native memory. Например, direct buffers, Metaspace, thread stacks или native allocations.
   Запуск приложения должен быть с включенным Native Memory Tracking:
   ```bash
   java \
     -XX:NativeMemoryTracking=summary \
     -jar app.jar
   ```
   
   **_Проверка работающего процесса:_**
   ```bash
   jcmd <pid> VM.native_memory summary scale=MB
   ```
   
   **_Фрагмент вывода:_**
   ```text
   Native Memory Tracking:
   
   Total: reserved=1814MB, committed=362MB
          malloc: 112MB #24587
          mmap:   reserved=1702MB, committed=250MB
   
   -                 Java Heap (reserved=256MB, committed=256MB)
   -                     Class (reserved=1024MB, committed=14MB)
   -                    Thread (reserved=42MB, committed=42MB)
   -                      Code (reserved=240MB, committed=18MB)
   -                        GC (reserved=28MB, committed=28MB)
   -                  Internal (reserved=12MB, committed=12MB)
   ```
   
   Что смотреть:
   1. `Java Heap` показывает память heap;
   2. `Class` связан с Metaspace и class metadata;
   3. `Thread` показывает память под thread stacks;
   4. `Code` связан с JIT code cache;
   5. `Internal`, `Other` (в JDK 11+ сюда попадают direct buffers через `Unsafe.allocateMemory`) и другие разделы могут расти из-за внутренних структур JVM или native библиотек.
   
   Практический вывод: если ошибка связана с `Direct buffer memory`, `Metaspace` или `unable to create new native thread`, одного heap dump может быть недостаточно. Нужно смотреть native memory и лимиты процесса.

### Почему Native Memory Tracking может не показывать утечку

**Ключевой момент: `NMT summary.diff не растёт` НЕ означает `Native Memory не растёт`.**

Native Memory Tracking (NMT) представляет собой механизм HotSpot, отслеживающий определённые внутренние allocations самой JVM. Это **не универсальный профилировщик всего процесса** и не полноценный счётчик RSS. NMT не обязан учитывать allocations сторонних native libraries, JNI-кода и некоторые allocations библиотек JDK. Выделения через `Unsafe.allocateMemory`, включая `ByteBuffer.allocateDirect()`, в JDK 11+ видны в категории `Other` (в JDK 8 в `Internal`); не видны `malloc` из JNI и сторонних библиотек, а также file-backed `mmap`.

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

- `memory.current`: текущее потребление памяти cgroup;
- `memory.max`: лимит;
- `memory.events`: в том числе счётчики `oom` и `oom_kill`;
- `memory.stat anon`: anonymous memory, куда может попадать память Java Heap и native malloc;
- `memory.stat file`: file cache, в том числе tmpfs/shared memory;
- `memory.stat slab`, `sock`, `kernel`: другие категории памяти, учитываемые cgroup (ключ `kernel` присутствует не во всех версиях ядра, на старых ядрах его нет).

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

- **RSS** (resident memory процесса): включает shared pages, поэтому RSS разных процессов нельзя просто складывать без двойного счёта;
- **PSS** (proportional set size): shared pages распределяются между процессами;
- **Private_Dirty / Private_Clean**: помогают увидеть приватную память процесса;
- **VIRT/VmSize**: размер виртуального адресного пространства, не означает, что столько физической RAM занято.

`/proc/<pid>/smaps_rollup` даёт суммарную картину, а `/proc/<pid>/smaps` и `pmap -x` дают детализацию по mappings. По одному имени mapping нельзя всегда точно определить Java Heap, direct buffers или конкретную native library. Некоторые команды требуют доступа к `/proc` и прав на чтение чужого процесса.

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
| RSS Java-процесса растёт, Heap стабилен, NMT растёт | растёт | JVM-tracked native memory: Class/Thread/Code/GC/Internal и другие категории, в т.ч. категория `Other` (direct buffers) |
| RSS Java-процесса растёт, Heap стабилен, NMT стабилен | стабилен | JNI/third-party native allocations, `mmap`-файлы (пул `mapped`), JDK allocations вне NMT, allocator retention/fragmentation; уточняем пул `mapped`, native profiling и (если NMT показывает `Other` без роста) исключаем `allocateDirect`-буферы |
| RSS и NMT стабильны, `memory.current` растёт | стабилен | проблема может быть вовсе не в Java-процессе; cgroup file/cache/kernel или другой процесс |

**Самое важное:** NMT помогает объяснить часть памяти, но **не измеряет «реальную native memory целиком»**. Для этого нет одной универсальной Java-команды. Нужны ОС-метрики процесса, cgroup memory accounting и инструменты библиотеки, которая делает allocation.

#### Если RSS растёт, а NMT стабилен: что дальше

1. Проверить, что растёт именно Java PID, а не page cache или другой процесс (`memory.current` vs RSS/PSS, `memory.stat`);
2. Посмотреть Buffer Pools (`BufferPoolMXBean`), прежде всего пул `mapped` (`MappedByteBuffer`, file-backed `mmap`: NMT его не видит), затем пул `direct`. Обычные direct buffers (`ByteBuffer.allocateDirect()`) резервируются через `Bits.reserveMemory` и `Unsafe.allocateMemory`: они считаются пулом `direct` и видны в NMT (категория `Other`, JDK 11+), поэтому при стабильной категории `Other` в NMT рост пула `direct` для `allocateDirect` невозможен. Обратный случай реален: direct-память Netty в режиме `noCleaner` растит `Other` в NMT без роста пула `direct`. Память, выделенная native-библиотеками в обход `Unsafe.allocateMemory` (в т.ч. обёрнутая через JNI `NewDirectByteBuffer`), не видна ни в NMT, ни в пуле `direct`: её ищут средствами ОС и native profiling. Рост метрик пулов повод искать соответствующие буферы, но они не охватывают любую native allocation;
3. Если используется Netty: смотреть `usedDirectMemory`, pooled allocator metrics, утечки `ByteBuf`, корректность `release()`; сравнить `active allocations` и pool retention;
4. Сопоставить рост с библиотеками и нагрузкой: JNI, compression, TLS/native SSL, image processing, mmap, RocksDB и другие native components;
5. При необходимости исследовать native allocations средствами ОС/аллокатора: `/proc/<pid>/smaps`, `pmap`, `heaptrack`, `jemalloc` profiling, `perf`/eBPF-based allocation tracing. Эти инструменты могут иметь overhead, требовать root/capabilities или пересборки приложения. Сначала воспроизводить на staging; на production собирать данные осторожно;
6. Проверить не только **leak**, но и allocator retention/fragmentation: память могла быть освобождена библиотекой логически, но allocator ещё не вернул страницы ОС, поэтому RSS остаётся высоким.

## Heap dump
`heap dump` представляет собой снимок Java heap в конкретный момент времени, в нем есть объекты, классы, поля и ссылки между объектами, нужен, чтобы понять не только какие объекты занимают память, но и почему они остаются достижимыми для GC.

Автоматическое снятие dump при `OutOfMemoryError`:

```bash
java \
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/var/log/app/dumps \
  -jar app.jar
```

Ручное снятие dump с работающего процесса:

```bash
jcmd <pid> GC.heap_dump /tmp/app.hprof
```

Альтернатива через `jmap`:

```bash
jmap -dump:format=b,file=/tmp/app.hprof <pid>
```

Для production важно учитывать, что снятие heap dump может остановить приложение на заметное время и создать большой файл. Размер dump часто близок к объему занятого heap. Перед снятием нужно проверить свободное место на диске.

## VisualVM
VisualVM удобен для первичной диагностики JVM-приложения. Его можно использовать в двух режимах:
1. подключиться к работающему Java-процессу;
2. открыть уже снятый heap dump в формате `.hprof`.

### Анализ работающего приложения
Если приложение еще работает, VisualVM позволяет наблюдать heap, metaspace, потоки и GC в реальном времени. Если приложение уже упало с `OutOfMemoryError`, можно открыть heap dump и посмотреть, какие объекты занимали память в момент падения.
**_Типовой порядок работы:_**
1. открыть VisualVM;
2. выбрать Java-процесс в списке `Applications -> Local`;
3. открыть вкладку `Monitor`;
4. посмотреть графики `Heap` и `Metaspace`;
5. проверить, уменьшается ли heap после GC;
6. открыть вкладку `Threads`, если нужно посмотреть живые потоки;
7. нажать `Heap Dump`, если нужно снять dump из UI;
8. открыть созданный dump внутри VisualVM.

В режиме работающего процесса **VisualVM помогает быстро понять:**
1. растет ли heap во времени;
2. освобождается ли память после GC;
3. растет ли Metaspace;
4. какие потоки живут в приложении;
5. нужно ли снимать heap dump для дальнейшего анализа.

### Анализ дампа
Если открыт `.hprof` файл, VisualVM работает как просмотрщик heap dump. В этом режиме вкладки `Monitor` нет, потому что процесс уже не выполняется.
В heap dump стоит начинать с вкладки `Summary`, на ней можно увидеть:
1. общий размер heap dump;
2. количество классов;
3. количество объектов;
4. количество GC Roots;
5. поток, в котором возник `OutOfMemoryError`;
6. классы с большим количеством instances;
7. классы с большим суммарным размером instances;
8. dominators по retained size.

**_Пример summary-страницы:_**
```text
Heap size: 66,312,720 B
Classes: 1,892
Instances: 84,521
GC Roots: 1,153

OutOfMemoryError Thread:
"main" prio=5 tid=3 RUNNABLE

Classes by Number of Instances:
byte[]             10,360
java.lang.String   10,211
HashMap$Node        1,338

Classes by Size of Instances:
byte[]             32,956,056 B
int[]              32,550,240 B
java.lang.String      245,064 B

Dominators by Retained Size:
java.util.concurrent.ConcurrentHashMap  49,318,768 B  97.0%
java.lang.Thread pool-1-thread-2         12,480,512 B  24.1%
java.util.ArrayList                       8,192,144 B  15.8%
```

**_Как читать:_**
1. `Heap size` показывает размер heap dump;
2. `Classes` показывает количество классов в dump;
3. `Instances` показывает количество объектов;
4. `OutOfMemoryError Thread` показывает поток, в котором был создан dump при падении;
5. `Classes by Number of Instances` помогает понять, каких объектов больше всего;
6. `Classes by Size of Instances` помогает понять, какие классы занимают больше всего shallow heap;
7. `Dominators by Retained Size` показывает объекты, которые удерживают значительную часть heap.

На summary-странице полезно нажать:
```text
Dominators by Retained Size -> view all
```

После этого нужно отсортировать объекты по retained size и открыть самый крупный подозрительный объект. Часто это `ConcurrentHashMap`, `ArrayList`, `Thread`, cache-класс приложения или singleton.

**Пример интерпретации:** если VisualVM показывает, что `ConcurrentHashMap` удерживает почти весь heap, нужно проверить, не является ли это static cache без лимита. Если крупный dominator это `Thread`, стоит проверить `ThreadLocal`, локальные переменные активного метода и задачи внутри thread pool. Если крупный dominator это `ArrayList`, нужно понять, кто удерживает эту коллекцию.

VisualVM хорошо подходит для быстрого ответа на вопрос, что примерно занимает память. Для доказательства причины утечки обычно удобнее открыть тот же dump в Eclipse MAT и проверить `Dominator Tree` и `Path To GC Roots`.

## VisualVM vs Eclipse MAT
VisualVM и Eclipse MAT частично пересекаются, но удобны для разных этапов диагностики.

VisualVM хорошо подходит для первичного анализа:
1. подключиться к работающему JVM-процессу;
2. посмотреть динамику heap;
3. посмотреть потоки;
4. снять heap dump;
5. быстро открыть histogram;
6. быстро посмотреть dominators.

VisualVM помогает ответить на вопрос: что примерно занимает память и как ведет себя процесс сейчас.

Eclipse MAT лучше подходит для глубокого анализа уже снятого heap dump:
1. построить `Leak Suspects Report`;
2. открыть `Dominator Tree`;
3. отсортировать объекты по `Retained Heap`;
4. найти, какой объект удерживает большую часть памяти;
5. открыть `Path To GC Roots`;
6. доказать, почему объект не может быть собран GC.

Eclipse MAT помогает понять, кто именно удерживает память и по какой цепочке ссылок объект остается достижимым от GC Roots.

Обычно порядок следующий:
1. использовать VisualVM для live-наблюдения и быстрого осмотра;
2. снять heap dump;
3. открыть heap dump в MAT;
4. найти dominator;
5. проверить `Path To GC Roots -> exclude weak references`;
6. сформулировать причину утечки.

Пример: VisualVM может показать, что `ConcurrentHashMap` удерживает почти весь heap. MAT позволяет доказать причину: `GC Root -> class -> static field CACHE -> ConcurrentHashMap -> values`.

Если VisualVM уже показал очевидную причину, MAT может не понадобиться. Но для production-инцидента, спорного анализа или ответа на вопрос, почему GC не освобождает объекты, MAT обычно удобнее и убедительнее.

## Eclipse MAT
Eclipse MAT предназначен для глубокого анализа heap dump. Он строит индекс объектов, показывает подозрения на утечки, retained heap, dominator tree и пути до GC Roots.

После открытия `.hprof` MAT обычно предлагает стартовый отчет:
1. `Leak Suspects Report`;
2. `Component Report`;
3. `Re-open previously run reports`.

Для первого анализа обычно выбирают `Leak Suspects Report`. Этот отчет пытается автоматически найти объекты или группы объектов, которые удерживают большую часть heap.

`Component Report` нужен, когда уже известно, какой компонент нужно разобрать отдельно. Например, конкретный пакет приложения, `ClassLoader`, cache или библиотека. Для первого прохода он обычно не нужен.

`Re-open previously run reports` используется, если отчет по этому dump уже строился раньше.

## Leak Suspects Report
В нем можно:
1. посмотреть `Problem Suspect` и список крупных retained объектов. В этом блоке MAT часто сразу пишет предполагаемую суть проблемы: какой поток, коллекция, массив, cache или объект удерживает значительную часть heap;
2. открыть `Histogram`, если нужно понять, каких классов больше всего;
3. открыть `Dominator Tree`, если нужно понять, кто удерживает больше всего памяти;
4. на подозрительном объекте выбрать `Path To GC Roots` (для первого прохода выбрать `exclude weak references`);
5. найти цепочку сильных ссылок от GC Root до подозрительного объекта.

`Histogram` показывает классы, количество объектов и shallow heap. Это удобно для ответа на вопрос, каких объектов много.

`Dominator Tree` показывает объекты, которые удерживают другие объекты. Это удобно для ответа на вопрос, какой объект освобождает больше всего памяти, если его ссылка исчезнет.

`Path To GC Roots` показывает, почему объект не может быть собран GC. Это основной инструмент для доказательства утечки.

Пример стартового вывода `Leak Suspects Report`:
```text
Problem Suspect 1
One instance of java.util.concurrent.ConcurrentHashMap loaded by <system class loader>
occupies 49,318,768 bytes. The memory is accumulated in one instance of java.util.concurrent.ConcurrentHashMap$Node[].
```

Это надо понимать следующим образом:
1. MAT нашел объект, который удерживает большую часть heap;
2. `ConcurrentHashMap` сам по себе может быть маленьким объектом;
3. большой retained heap обычно находится в его внутренних массивах, узлах и значениях;
4. следующий шаг состоит в проверке `Path To GC Roots`.

Пример цепочки `Path To GC Roots` для static cache:
```text
GC Root: System Class
  class wiki.jvm.memory.UnboundedCacheLeakScenario
    static CACHE
      java.util.concurrent.ConcurrentHashMap
        table
          java.util.concurrent.ConcurrentHashMap$Node[]
            value
              java.util.ArrayList
                elementData
                  wiki.jvm.memory.Payload
                    data
                      byte[]
```

В данном случае, память удерживается static полем `CACHE`. Пока это поле ссылается на map, GC не может освободить значения внутри map.

## Shallow heap и retained heap
- `Shallow heap` (поверхностный размер объекта) представляет собой размер самого объекта без объектов, на которые он ссылается.
- `Retained heap` (удерживаемый размер) представляет собой объем памяти, который освободится, если этот объект станет недостижимым и вместе с ним станут недостижимыми объекты, удерживаемые только через него.

**_Пример:_**
```text
ArrayList
  -> Object[] elementData
     -> Payload
        -> byte[]
```

Сам `ArrayList` может иметь маленький shallow heap. При этом его retained heap может быть большим, потому что через него удерживаются массив элементов, объекты `Payload` и большие `byte[]`.

**Как итог**, при поиске утечки важнее смотреть на _retained heap_ и путь до GC Roots, чем только на _shallow heap_.

## Dominator Tree
Показывает объекты, которые доминируют над другими объектами в графе ссылок. Если объект A доминирует над объектом B, значит все пути от GC Roots к B проходят через A.

Таким образом, если убрать ссылку на доминирующий объект, можно освободить все объекты, которые удерживаются только через него.

В MAT обычно делают так:
1. открыть `Dominator Tree`;
2. отсортировать по `Retained Heap`;
3. найти крупный объект приложения или коллекцию;
4. раскрыть его дочерние объекты;
5. проверить, что именно он удерживает;
6. открыть `Path To GC Roots` для подтверждения причины удержания.

## Path To GC Roots
`Path To GC Roots` показывает цепочку ссылок от GC Root до выбранного объекта; для первого анализа обычно выбирают:
```text
Path To GC Roots -> exclude weak references
```

Этот режим убирает слабые ссылки из вывода и помогает увидеть сильные ссылки, которые реально удерживают объект от удаления (если выбрать `with all references`, MAT покажет больше путей, включая слабые и мягкие ссылки). 
Это может быть полезно для сложных случаев, но на первом проходе часто дает лишний шум.

**_Типовая цепочка для static collection leak:_**
```text
GC Root
  -> class StaticCollectionLeakScenario
     -> static field LEAK
        -> ArrayList
           -> Object[] elementData
              -> Payload
                 -> byte[]
```

**_Типовая цепочка для `ThreadLocal` leak:_**
```text
GC Root
  -> java.lang.Thread
     -> threadLocals
        -> ThreadLocalMap
           -> Entry
              -> value
                 -> ArrayList
                    -> Payload
                       -> byte[]
```

Если MAT показывает путь через `<Java Local>`, это может означать, что объект удерживается локальной переменной выполняющегося метода. Такой путь нужно отличать от настоящей утечки через `ThreadLocalMap`.

## Кейсы утечек
### Static collection leak
Статическое поле живет столько, сколько живет загруженный класс (в обычном backend-приложении это почти всегда означает время жизни всего процесса).

**_Пример причины:_**
```java
public class StaticCollectionLeakScenario {
    private static final List<Payload> LEAK = new ArrayList<>();

    public void handle() {
        LEAK.add(new Payload(new byte[1024 * 1024]));
    }
}
```

**_Что будет видно в MAT:_**
```text
GC Root
  -> class StaticCollectionLeakScenario
     -> static field LEAK
        -> ArrayList
           -> Payload
           -> byte[]
```

Вывод можно сделать следующий: объекты `Payload` не удаляются, потому что их удерживает static collection. Решение состоит в том, чтобы удалять элементы, ограничивать размер коллекции или заменить ее на кэш с лимитом и политикой вытеснения.

### ThreadLocal leak
Хранит значение внутри потока, если поток короткоживущий, проблема может не проявиться, если поток взят из thread pool, он может жить все время работы приложения. В таком случае значение внутри `ThreadLocalMap` тоже может жить очень долго.

**_Опасный пример:_**
```java
private static final ThreadLocal<List<Payload>> LOCAL = new ThreadLocal<>();

public void handle() {
    LOCAL.set(loadLargeData());
    process();
}
```

**_Безопаснее:_**
```java
public void handle() {
    try {
        LOCAL.set(loadLargeData());
        process();
    } finally {
        LOCAL.remove();
    }
}
```

Что будет видно в MAT при настоящей `ThreadLocal` утечке:
```text
java.lang.Thread
  -> threadLocals
     -> ThreadLocalMap
        -> Entry
           -> value
              -> ArrayList
              -> Payload
```

Вывод можно сделать следующий, если данные кладутся в `ThreadLocal` во время обработки запроса или фоновой задачи, нужно почти всегда делать `remove()` в `finally`.

### Unbounded cache leak
Неограниченный кэш представляет собой коллекцию, которая растет без лимита. Формально это может быть не баг в GC, а ошибка дизайна: приложение само продолжает держать ссылки на старые данные.

**_Опасный пример:_**
```java
private static final Map<String, List<Payload>> CACHE = new ConcurrentHashMap<>();

public List<Payload> get(String key) {
    return CACHE.computeIfAbsent(key, this::loadLargeData);
}
```

**_Что будет видно в MAT:_**
```text
GC Root
  -> class UnboundedCacheLeakScenario
     -> static field CACHE
        -> ConcurrentHashMap
           -> Node[]
              -> List
                 -> Payload
                    -> byte[]
```

Решение состоит в том, чтобы задать максимальный размер кэша, время жизни записей и правила удаления старых данных. Также нужно собирать метрики: сколько запросов попадает в кэш, сколько проходит мимо кэша, сколько записей было вытеснено и какой текущий размер кэша (для Java-кэшей часто используют Caffeine).

### ClassLoader leak
Часто встречается в application servers и системах с hot reload (обновление кода приложения без полного ручного перезапуска всего процесса или сервера). Приложение выгрузили, но его `ClassLoader` остался достижимым через static fields, `ThreadLocal`, живой поток, JDBC driver, logger или callback.

Это утечка проявляется следующим образом:
1. растет Metaspace после каждого redeploy;
2. старые версии классов не выгружаются;
3. в MAT видны несколько похожих `ClassLoader`;
4. путь до GC Roots часто идет через поток, static field или `ThreadLocal`.

При росте Metaspace после redeploy нужно искать, кто удерживает старый `ClassLoader`.

Кеш вида `WeakHashMap<String, Class<?>>` не лечит утечку: weak-ключ не ослабляет значение `Class<?>`, которое удерживает ClassLoader; см. Java-Core.md, раздел WeakHashMap.

### Direct memory leak
Direct memory находится вне Java Heap, но сам `DirectByteBuffer` представляет собой Java-объект в Heap, содержащий информацию о native allocation. Поэтому heap dump/class histogram могут показать wrapper'ы и ссылки, но не дают полного размера нативной памяти за ними.

**_Симптомы:_**
- Java `OutOfMemoryError: Cannot reserve ... bytes of direct buffer memory` (в JDK 13+; в более старых JDK сообщение `OutOfMemoryError: Direct buffer memory`);
- растёт память контейнера при стабильном Java Heap;
- при работе с Netty растёт использование pooled direct buffers либо число неосвобождённых `ByteBuf`.

Для JVM-tracked native memory можно включить NMT при старте:

```bash
java -XX:NativeMemoryTracking=summary -XX:MaxDirectMemorySize=256m -jar app.jar
jcmd <pid> VM.native_memory summary scale=MB
```

В JDK 11+ NMT показывает выделения через `Unsafe.allocateMemory`, в том числе direct buffers, в категории `Other`, но **не является универсальным счётчиком native allocations**: `malloc` из JNI и сторонних библиотек, а также file-backed `mmap` он не учитывает. Для standard direct buffer pool используем `BufferPoolMXBean`:

```java
import java.lang.management.BufferPoolMXBean;
import java.lang.management.ManagementFactory;

for (BufferPoolMXBean pool : ManagementFactory.getPlatformMXBeans(BufferPoolMXBean.class)) {
    System.out.printf("%s: count=%d, capacity=%d, memoryUsed=%d%n",
        pool.getName(), pool.getCount(), pool.getTotalCapacity(), pool.getMemoryUsed());
}
```

`memoryUsed` и `totalCapacity` являются оценками, а не размером всей native memory процесса. Netty pooled allocations также требуют собственных метрик allocator'а.

Дополнительно смотрим Java wrapper'ы:

```bash
jcmd <pid> GC.class_histogram | grep -E 'DirectByteBuffer|ByteBuffer'
```

**Ограничение:** histogram показывает количество и heap shallow size Java-объектов, не размер native blocks, которыми они владеют. Сбор histogram может вызвать safepoint/GC и повлиять на latency; в production запускать осознанно.

Если direct pool растёт, ищем место выделения, ссылки, удерживающие wrapper'ы, и lifecycle буферов. Если растёт RSS, но direct pool и NMT стабильны, проверяем JNI/third-party native allocations или allocator retention, а не делаем вывод «native leak нет».

## Типичные OutOfMemoryError
| Ошибка | Частая причина | Что смотреть |
|---|---|---|
| `Java heap space` | heap заполнен живыми объектами или есть on-heap leak | heap dump, MAT, Dominator Tree |
| `GC overhead limit exceeded` | GC почти не освобождает память | GC logs, heap dump, live set |
| `Metaspace` | много классов или `ClassLoader` leak | NMT, class loading, MAT |
| `Direct buffer memory` | исчерпана direct memory | MaxDirectMemorySize, BufferPoolMXBean, Netty allocator metrics, NMT (категория Other) как дополнительный источник |
| `unable to create new native thread` | слишком много потоков или лимиты ОС | thread dump, `ulimit`, `-Xss`, лимиты контейнера |


**_Примеры сообщений в логах:_**
1. java.lang.OutOfMemoryError: Java heap space
   Обычно означает, что heap заполнен живыми объектами. Основной путь анализа состоит в heap dump, MAT, dominator tree и path to GC roots.
2. java.lang.OutOfMemoryError: GC overhead limit exceeded
   Обычно означает, что JVM тратит слишком много времени на GC и почти не освобождает память. Нужно смотреть GC logs и heap dump.
3. java.lang.OutOfMemoryError: Direct buffer memory
   Обычно означает, что исчерпан лимит direct memory. Нужно смотреть `-XX:MaxDirectMemorySize`, `BufferPoolMXBean`, использование direct buffers и Netty allocator; NMT полезен как дополнительный источник.
4. java.lang.OutOfMemoryError: unable to create new native thread
   Обычно означает, что процесс или ОС больше не может создать поток. Причина может быть в большом количестве потоков, лимитах контейнера, `ulimit` или слишком большом `-Xss`.

**_Алгоритм анализа утечки:_**
1. зафиксировать симптом: рост heap, частые GC, OOME или деградация latency;
2. проверить графики heap before GC и heap after GC;
3. снять `GC.class_histogram` несколько раз с интервалом;
4. определить классы, которые стабильно растут;
5. снять heap dump вручную или дождаться автоматического dump при OOME;
6. открыть dump в Eclipse MAT;
7. выбрать `Leak Suspects Report`;
8. проверить `Dominator Tree` и отсортировать по retained heap;
9. открыть `Path To GC Roots -> exclude weak references`;
10. найти сильную цепочку ссылок, которая удерживает объект;
11. связать цепочку с конкретным кодом;
12. исправить удерживающую ссылку, лимиты кэша или очистку ресурса;
13. повторить проверку на новом запуске.

## Отличие утечки от нормального кэша
**_Нормальный кэш:_**
1. имеет ограничение по размеру или весу;
2. имеет TTL или другую политику устаревания;
3. стабилизируется после прогрева;
4. показывает, сколько записей было удалено из кэша по правилам вытеснения;;
5. может объяснить, почему данные еще нужны.

Подозрительная утечка:
1. растет без верхней границы;
2. переживает GC и не возвращается к стабильному уровню;
3. не имеет понятной политики удаления;
4. удерживается через static field, singleton, thread pool или listener;
5. содержит данные, которые больше не нужны бизнес-логике.