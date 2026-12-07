# Практикум по Go: задачи для живого кодинга и разбор вывода кода
На собеседовании на Go middle и middle+ обычно просят написать небольшую функцию или структуру за 15-30 минут и предсказать вывод короткого фрагмента. Первое проверяет владение языком (слайсы, карты, обобщения) и конкурентностью (отмена, завершение горутин, гонки), второе проверяет понимание семантики: переменная цикла, общая память слайсов, `defer`, интерфейсы. Файл состоит из двух частей: восемь задач с решением, ловушками и вопросами, которые задаёт интервьюер, и восемь фрагментов «что выведет код» с точным ответом. Теория вынесена в [Go-Core](https://github.com/darmoise/backend-wiki/wiki/Go-Core), [Go-Types-and-Interfaces](https://github.com/darmoise/backend-wiki/wiki/Go-Types-and-Interfaces) и [Go-(Concurrency)](https://github.com/darmoise/backend-wiki/wiki/Go-(Concurrency)). Решения рассчитаны на модуль с директивой `go 1.25`, предполагается, что объявлены нужные импорты и вспомогательные функции. Выводы фрагментов приведены для этой же директивы, отличия для старых версий помечены.

Общий порядок работы над задачей:
1. уточнить условие: пустой и `nil` вход, отрицательные числа, ограничения по памяти и числу горутин, нужна ли потокобезопасность;
2. сначала описать сигнатуру и контракт (кто владеет данными, кто закрывает канал, что возвращается при ошибке), затем писать код;
3. сразу назвать сложность по времени и памяти и узкие места;
4. для конкурентного кода проговорить, кто и как завершает горутины, и проверить решение детектором гонок (`go test -race`).

# Задачи
## Задача 1: GroupByParity
Условие: написать функцию `GroupByParity`, которая принимает слайс целых чисел и возвращает `map[string][]int`. По ключу `even` лежат чётные числа, по ключу `odd` нечётные, порядок внутри каждого слайса сохраняется. Для входа `[1, 2, 3, 4, 5, 6]` результат равен `map[even:[2 4 6] odd:[1 3 5]]`.

Интервьюер смотрит на то, присваивается ли результат `append` обратно, инициализирована ли карта и как обработаны отрицательные числа.

```go
const (
    even = "even"
    odd  = "odd"
)

func GroupByParity(nums []int) map[string][]int {
    m := make(map[string][]int)
    for _, v := range nums {
        if v%2 == 0 {
            m[even] = append(m[even], v)
        } else {
            m[odd] = append(m[odd], v)
        }
    }
    return m
}
```
Ловушки:
1. `append` возвращает новый слайс, который нужно записать обратно в карту; `append(m[even], v)` без присваивания теряет результат;
2. запись в `nil`-карту (`var m map[string][]int`) паникует, поэтому нужен `make`;
3. проверка нечётности через `v%2 == 1` ломается на отрицательных числах: в Go остаток от деления сохраняет знак делимого, `-3 % 2 == -1`; ветка `else` или условие `v%2 != 0` корректны;
4. при пустом входе или отсутствии чётных чисел ключ отсутствует, а не указывает на пустой слайс; если контракт требует оба ключа, их создают заранее. Для JSON разница между `nil` и `[]` видна как `null` и `[]`.

## Задача 2: удаление дубликатов с сохранением порядка
Условие: вернуть слайс без повторов, оставив первое вхождение каждого элемента. Тип элементов любой сравнимый.

Интервьюер ждёт множество на карте (`map[T]struct{}`), знание ограничения `comparable` и вопрос о том, можно ли менять входной слайс.

```go
func Dedup[T comparable](in []T) []T {
    seen := make(map[T]struct{}, len(in))
    out := make([]T, 0, len(in))
    for _, v := range in {
        if _, ok := seen[v]; ok {
            continue
        }
        seen[v] = struct{}{}
        out = append(out, v)
    }
    return out
}
```
Сложность: время `O(n)`, память `O(n)`. Ловушки и варианты:
1. решение с двумя вложенными циклами даёт `O(n²)` и допустимо только для малых входов;
2. пустая структура `struct{}` не занимает памяти, поэтому множество дешевле, чем `map[T]bool`;
3. для вещественных чисел `NaN` не равен самому себе, поэтому каждый `NaN` считается новым ключом и дубликаты `NaN` не удаляются;
4. вариант без дополнительной памяти: отсортировать и применить `slices.Compact`, но порядок теряется, а `Compact` меняет входной слайс;
5. фильтрация «на месте» через `out := in[:0]` экономит память, но портит исходные данные, поэтому её применяют только с явного разрешения.

## Задача 3: LRU-кэш и потокобезопасный вариант
Условие: реализовать кэш фиксированной ёмкости с вытеснением наименее недавно использованного элемента (LRU, least recently used). `Get` и `Put` работают за `O(1)`.

Интервьюер ждёт двусвязный список плюс карта: список хранит порядок использования, карта даёт доступ к узлу по ключу. Стандартный `container/list` подходит, но хранит `any`, поэтому нужно приведение типа (type assertion).

```go
type entry[K comparable, V any] struct {
    key K
    val V
}

type LRU[K comparable, V any] struct {
    cap   int
    ll    *list.List // фронт: самый свежий элемент
    items map[K]*list.Element
}

func NewLRU[K comparable, V any](capacity int) *LRU[K, V] {
    return &LRU[K, V]{
        cap:   capacity,
        ll:    list.New(),
        items: make(map[K]*list.Element, capacity),
    }
}

func (c *LRU[K, V]) Get(k K) (V, bool) {
    if el, ok := c.items[k]; ok {
        c.ll.MoveToFront(el)
        return el.Value.(*entry[K, V]).val, true
    }
    var zero V
    return zero, false
}

func (c *LRU[K, V]) Put(k K, v V) {
    if el, ok := c.items[k]; ok {
        el.Value.(*entry[K, V]).val = v
        c.ll.MoveToFront(el)
        return
    }
    c.items[k] = c.ll.PushFront(&entry[K, V]{key: k, val: v})
    if c.ll.Len() > c.cap {
        last := c.ll.Back()
        c.ll.Remove(last)
        delete(c.items, last.Value.(*entry[K, V]).key) // ключ нужен для удаления из карты
    }
}
```
Потокобезопасная версия оборачивает кэш мьютексом:
```go
type SafeLRU[K comparable, V any] struct {
    mu sync.Mutex
    c  *LRU[K, V]
}

func NewSafeLRU[K comparable, V any](capacity int) *SafeLRU[K, V] {
    return &SafeLRU[K, V]{c: NewLRU[K, V](capacity)}
}

func (s *SafeLRU[K, V]) Get(k K) (V, bool) {
    s.mu.Lock()
    defer s.mu.Unlock()
    return s.c.Get(k)
}

func (s *SafeLRU[K, V]) Put(k K, v V) {
    s.mu.Lock()
    defer s.mu.Unlock()
    s.c.Put(k, v)
}
```
Ловушки:
1. `Get` изменяет порядок списка, то есть является записью: `RWMutex` с `RLock` в `Get` даёт гонку данных (data race, одновременный доступ к памяти без синхронизации, где хотя бы один доступ пишет);
2. в узле хранят ключ, иначе при вытеснении не удалить запись из карты;
3. под одним мьютексом кэш становится узким местом: для нагрузки применяют шардирование (несколько кэшей, выбираемых по хешу ключа) или готовые библиотеки;
4. кэш не защищает от одновременного промаха по одному ключу (cache stampede, лавина одинаковых обращений к источнику): для этого используют `singleflight` из [Go-(Concurrency)](https://github.com/darmoise/backend-wiki/wiki/Go-(Concurrency));
5. значение `capacity <= 0` в этом решении превращает кэш в пустой, что допустимо, но интервьюер может попросить явный контракт.

## Задача 4: пул работников с отменой
Условие: обработать поток заданий `N` работниками, вернуть результаты потоком. При отмене контекста все горутины должны завершиться без утечек.

Интервьюер смотрит, кто закрывает канал результатов, не блокируются ли работники на отправке после ухода потребителя и нет ли `wg.Add` внутри горутины.

```go
type Result struct {
    Job   int
    Value int
    Err   error
}

func Pool(ctx context.Context, workers int, jobs <-chan int,
    f func(context.Context, int) (int, error)) <-chan Result {
    out := make(chan Result)
    var wg sync.WaitGroup
    wg.Add(workers) // до запуска горутин
    for range workers {
        go func() {
            defer wg.Done()
            for {
                select {
                case <-ctx.Done():
                    return
                case j, ok := <-jobs:
                    if !ok {
                        return
                    }
                    v, err := f(ctx, j)
                    select {
                    case out <- Result{Job: j, Value: v, Err: err}:
                    case <-ctx.Done():
                        return
                    }
                }
            }
        }()
    }
    go func() {
        wg.Wait()
        close(out) // единственный владелец закрытия: координатор
    }()
    return out
}
```
Использование:
```go
func sumSquares(ctx context.Context) (int, error) {
    ctx, cancel := context.WithCancel(ctx)
    defer cancel() // освобождает работников при раннем выходе

    jobs := make(chan int)
    go func() {
        defer close(jobs)
        for i := 1; i <= 100; i++ {
            select {
            case jobs <- i:
            case <-ctx.Done():
                return
            }
        }
    }()

    total := 0
    for r := range Pool(ctx, 4, jobs, func(_ context.Context, n int) (int, error) {
        return n * n, nil
    }) {
        if r.Err != nil {
            return 0, r.Err // defer cancel остановит остальных
        }
        total += r.Value
    }
    return total, nil
}
```
Ловушки:
1. закрытие `out` из самих работников приводит к панике при отправке в закрытый канал: закрывает координатор после `wg.Wait`;
2. без `ctx.Done()` в отправке работник навсегда остаётся на `out <-`, если потребитель вышел раньше (утечка горутины);
3. порядок результатов не совпадает с порядком заданий, для сохранения порядка см. задачу 8;
4. буфер у `jobs` и `out` задаёт очередь и давление обратной нагрузки (backpressure, медленный потребитель замедляет источник); безбуферные каналы дают самую жёсткую синхронизацию.

## Задача 5: конвейер и слияние потоков
Условие: собрать конвейер (pipeline, цепочка стадий, где выход одной стадии является входом следующей) из источника и стадии возведения в квадрат, запустить два экземпляра стадии на одном входе и слить результаты. Отмена контекста завершает все стадии.

Интервьюер ждёт функцию слияния (fan-in, сбор нескольких потоков в один; fan-out, раздача одного потока нескольким обработчикам). Стадии `generate` и `square` приведены в разделе «Паттерны» файла [Go-(Concurrency)](https://github.com/darmoise/backend-wiki/wiki/Go-(Concurrency)).

```go
func merge(ctx context.Context, cs ...<-chan int) <-chan int {
    out := make(chan int)
    var wg sync.WaitGroup
    wg.Add(len(cs))
    for _, c := range cs {
        go func() { // Go 1.22+: переменная c своя на каждой итерации
            defer wg.Done()
            for v := range c {
                select {
                case out <- v:
                case <-ctx.Done():
                    return
                }
            }
        }()
    }
    go func() {
        wg.Wait()
        close(out)
    }()
    return out
}

func main() {
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()

    src := generate(ctx, 1, 2, 3, 4, 5)
    a := square(ctx, src) // две стадии читают один источник
    b := square(ctx, src)

    sum := 0
    for v := range merge(ctx, a, b) {
        sum += v
    }
    fmt.Println(sum) // 55: сумма не зависит от порядка
}
```
Ловушки:
1. порядок значений на выходе не определён, поэтому тест сравнивает множество или сумму;
2. если слияние завершилось по `ctx.Done()`, стадии выше по течению тоже должны слушать контекст, иначе они остановятся на отправке;
3. количество `Add` должно совпадать с числом входов, а `close` выполняется ровно один раз после `Wait`;
4. в модуле с директивой `go` ниже 1.22 переменную `c` нужно передать параметром горутины.

## Задача 6: ограничитель частоты
Условие: реализовать ограничитель по алгоритму «ведро токенов» (token bucket: токены пополняются с постоянной скоростью до предела `burst`, каждый запрос забирает один токен). Метод `Allow` отвечает сразу, потокобезопасность обязательна.

Интервьюер смотрит, не запущена ли горутина-пополнитель (лишняя горутина и тикер не нужны: токены досчитываются по прошедшему времени), и как тестируется код со временем.

```go
type Limiter struct {
    mu     sync.Mutex
    rate   float64 // токенов в секунду
    burst  float64
    tokens float64
    last   time.Time
    now    func() time.Time // подменяется в тесте
}

func NewLimiter(rate float64, burst int) *Limiter {
    l := &Limiter{rate: rate, burst: float64(burst), tokens: float64(burst), now: time.Now}
    l.last = l.now()
    return l
}

func (l *Limiter) Allow() bool {
    l.mu.Lock()
    defer l.mu.Unlock()
    now := l.now()
    elapsed := now.Sub(l.last).Seconds()
    l.last = now
    l.tokens = min(l.burst, l.tokens+elapsed*l.rate)
    if l.tokens < 1 {
        return false
    }
    l.tokens--
    return true
}
```
Ловушки:
1. запрос без мьютекса дублирует токены при параллельных вызовах;
2. пополнение горутиной с тикером тратит ресурсы на каждый ограничитель и ломается при остановке без `Stop`; расчёт по времени лишён этих проблем;
3. для теста время передают через функцию `now`, `time.Sleep` в тесте делает его медленным и нестабильным (подробнее о `testing/synctest` в [Go-(Testing)](https://github.com/darmoise/backend-wiki/wiki/Go-(Testing)));
4. блокирующий вариант `Wait(ctx)` вычисляет время до следующего токена и ждёт его через `time.NewTimer` вместе с `ctx.Done()`;
5. ограничитель на пользователя хранится в карте под мьютексом, и записи нужно вытеснять по давности, иначе карта растёт без предела. В продакшене применяют `rate.Limiter` из `golang.org/x/time/rate`.

## Задача 7: запрос к N сервисам с общим таймаутом
Условие: получить ответы от `N` сервисов параллельно. При первой ошибке остальные запросы отменяются. Весь вызов ограничен общим таймаутом. Результаты возвращаются в порядке входных адресов.

Интервьюер ждёт `errgroup.WithContext`, контекст в каждом вызове и запись результата по индексу без общего `append`.

```go
func fetchAll(ctx context.Context, urls []string, timeout time.Duration,
    get func(context.Context, string) (string, error)) ([]string, error) {
    ctx, cancel := context.WithTimeout(ctx, timeout)
    defer cancel()

    g, gctx := errgroup.WithContext(ctx)
    bodies := make([]string, len(urls))
    for i, u := range urls {
        g.Go(func() error {
            body, err := get(gctx, u)
            if err != nil {
                return fmt.Errorf("get %s: %w", u, err)
            }
            bodies[i] = body // каждая горутина пишет свой элемент
            return nil
        })
    }
    if err := g.Wait(); err != nil {
        return nil, err
    }
    return bodies, nil
}
```
Ловушки:
1. запись в разные элементы заранее выделенного слайса не является гонкой, а `append` из горутин является; чтение после `Wait` безопасно, потому что `Wait` устанавливает отношение happens-before (гарантия порядка видимости записей между горутинами);
2. при истечении таймаута `Wait` вернёт ошибку, для которой `errors.Is(err, context.DeadlineExceeded)` истинно, если `get` вернул её с оборачиванием через `%w`;
3. функция `get` обязана учитывать контекст (например, через `http.NewRequestWithContext`), иначе отмена не прерывает ожидание;
4. для большого `N` перед циклом задают `g.SetLimit(k)`, иначе запустится `N` одновременных запросов;
5. если нужен частичный ответ, функция возвращает `nil` из каждой горутины и складывает ошибки в слайс по индексу, затем объединяет их через `errors.Join`.

## Задача 8: параллельная обработка с сохранением порядка
Условие: обработать поток значений заданной функцией в `N` горутинах и выдать результаты в том же порядке, в каком значения пришли.

Интервьюер ждёт нумерацию входа, буфер переупорядочивания и объяснение, почему результатов в буфере может накопиться много.

```go
type indexed[T any] struct {
    i int
    v T
}

func OrderedMap[In, Out any](ctx context.Context, in <-chan In, workers int,
    f func(In) Out) <-chan Out {
    jobs := make(chan indexed[In])
    results := make(chan indexed[Out])
    out := make(chan Out)

    go func() { // нумерация входа
        defer close(jobs)
        i := 0
        for {
            select {
            case v, ok := <-in:
                if !ok {
                    return
                }
                select {
                case jobs <- indexed[In]{i, v}:
                    i++
                case <-ctx.Done():
                    return
                }
            case <-ctx.Done():
                return
            }
        }
    }()

    var wg sync.WaitGroup
    wg.Add(workers)
    for range workers {
        go func() {
            defer wg.Done()
            for j := range jobs {
                select {
                case results <- indexed[Out]{j.i, f(j.v)}:
                case <-ctx.Done():
                    return
                }
            }
        }()
    }
    go func() {
        wg.Wait()
        close(results)
    }()

    go func() { // восстановление порядка
        defer close(out)
        pending := make(map[int]Out)
        next := 0
        for r := range results {
            pending[r.i] = r.v
            for {
                v, ok := pending[next]
                if !ok {
                    break
                }
                delete(pending, next)
                select {
                case out <- v:
                case <-ctx.Done():
                    return
                }
                next++
            }
        }
    }()
    return out
}
```
Вызов:
```go
func main() {
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()

    in := make(chan int)
    go func() {
        defer close(in)
        for i := 1; i <= 5; i++ {
            in <- i
        }
    }()
    for v := range OrderedMap(ctx, in, 3, func(n int) int { return n * n }) {
        fmt.Println(v) // 1, 4, 9, 16, 25 строго по порядку
    }
}
```
Ловушки:
1. если один элемент обрабатывается долго, остальные работники продолжают брать задания, и `pending` растёт; для ограничения вводят окно (например, семафор на число элементов, находящихся в обработке и ожидающих выдачи);
2. когда размер входа известен, достаточно слайса результатов по индексу и `errgroup` из задачи 7, переупорядочивание нужно только для потока;
3. потребитель, вышедший без отмены контекста, оставляет горутины заблокированными на отправке;
4. функция `f` в этом решении не принимает контекст, поэтому отмена не прерывает уже начатую обработку.

# Что выведет код
Каждый фрагмент выполняется как отдельная программа в модуле с директивой `go 1.25`, нужные импорты (`fmt`, во фрагменте 8 также `errors`) предполагаются. Порядок обхода карт и горутин в ответах не используется: недетерминированные места помечены.

## Фрагмент 1: переменная цикла
```go
func main() {
    var fs []func() int
    for i := 0; i < 3; i++ {
        fs = append(fs, func() int { return i })
    }
    for _, f := range fs {
        fmt.Print(f(), " ")
    }
}
```
Вывод:
```text
0 1 2 
```
С Go 1.22 для модулей с директивой `go 1.22` и выше на каждой итерации создаётся своя переменная `i`, и замыкания помнят значения `0`, `1`, `2`. В модуле с директивой `go 1.21` и ниже переменная одна, цикл завершается при `i == 3`, и вывод равен `3 3 3 `. Пробел после последнего числа остаётся: `Print` сам пробелов не добавляет, если один из операндов строка, а разделитель `" "` выводится как есть.

## Фрагмент 2: общая память после append
```go
func main() {
    a := make([]int, 3, 4)
    b := append(a, 1)
    c := append(a, 2)
    fmt.Println(a, b, c)
}
```
Вывод:
```text
[0 0 0] [0 0 0 2] [0 0 0 2]
```
У слайса `a` длина 3 и ёмкость 4, поэтому оба вызова `append` помещаются в тот же базовый массив и пишут в индекс 3: сначала `1`, затем `2`. Слайсы `b` и `c` имеют длину 4 и указывают на один массив, поэтому оба показывают `2`. Слайс `a` длиной 3 четвёртый элемент не видит. Исправление состоит в копии (`slices.Clone`) или в трёхиндексном срезе `a[:3:3]`, который заставляет `append` выделить новый массив.

## Фрагмент 3: defer и именованный результат
```go
func f() (n int) {
    defer func() { n *= 2 }()
    defer fmt.Println("deferred arg:", n)
    n = 5
    return n + 1
}

func main() {
    fmt.Println(f())
}
```
Вывод:
```text
deferred arg: 0
12
```
Аргументы отложенного `fmt.Println` вычисляются в момент выполнения `defer`, когда `n` равен `0`. Оператор `return n + 1` записывает `6` в именованный результат `n` и только затем запускаются отложенные вызовы в обратном порядке: сначала печать (аргумент `0`), затем замыкание удваивает `n` до `12`. Функция возвращает значение `n` после отложенных вызовов.

## Фрагмент 4: typed nil
```go
type MyErr struct{}

func (*MyErr) Error() string { return "my" }

func run() error {
    var e *MyErr
    return e
}

func main() {
    err := run()
    fmt.Println(err == nil)
    fmt.Println(err != nil && err.Error() == "my")
}
```
Вывод:
```text
false
true
```
Функция возвращает интерфейс `error`, в котором лежит пара: динамический тип `*MyErr` и нулевой указатель. Интерфейс равен `nil` только при пустом типе и пустых данных, поэтому `err == nil` ложно. Вызов `err.Error()` не падает: метод получает нулевой указатель и не обращается к полям. Правильный код возвращает литерал `nil` в успешной ветке. Устройство `iface` описано в [Go-Types-and-Interfaces](https://github.com/darmoise/backend-wiki/wiki/Go-Types-and-Interfaces).

## Фрагмент 5: select с nil-каналом
```go
func main() {
    a := make(chan int, 1)
    var b chan int
    a <- 1
    for i := 0; i < 2; i++ {
        select {
        case v := <-a:
            fmt.Println("a", v)
        case v := <-b:
            fmt.Println("b", v)
        default:
            fmt.Println("default")
        }
    }
}
```
Вывод:
```text
a 1
default
```
На первой итерации канал `a` содержит значение и готов, а получение из `nil`-канала `b` никогда не готово, поэтому выбор детерминирован. На второй итерации буфер пуст, готовых веток нет, выполняется `default`. Если убрать `default`, вторая итерация заблокируется навсегда, и рантайм завершит программу сообщением `fatal error: all goroutines are asleep - deadlock!`, потому что других горутин нет.

## Фрагмент 6: закрытый канал
```go
func main() {
    ch := make(chan int, 2)
    ch <- 1
    ch <- 2
    close(ch)

    v, ok := <-ch
    fmt.Println(v, ok)
    for v := range ch {
        fmt.Println(v)
    }
    v, ok = <-ch
    fmt.Println(v, ok)
}
```
Вывод:
```text
1 true
2
0 false
```
Закрытие не удаляет накопленные в буфере значения: первое получение возвращает `1` и `ok == true`, цикл `range` дочитывает остаток (`2`) и завершается. После опустошения закрытого канала получение возвращает нулевое значение и `ok == false`, без блокировки и паники. Отправка в закрытый канал вызвала бы панику.

## Фрагмент 7: карта
```go
func main() {
    m := map[string]int{"a": 1}
    m["b"]++
    v, ok := m["z"]
    fmt.Println(len(m), v, ok)
    fmt.Println(m)

    var nm map[string]int
    fmt.Println(nm["x"], len(nm))
    nm["x"] = 1
}
```
Вывод (последняя строка идёт в поток ошибок, за ней следует трассировка стека, код завершения равен 2):
```text
2 0 false
map[a:1 b:1]
0 0
panic: assignment to entry in nil map
```
Выражение `m["b"]++` работает на отсутствующем ключе, потому что чтение даёт нулевое значение, а запись создаёт элемент. Чтение отсутствующего ключа возвращает `0, false`. Функция `fmt.Println` печатает карту с ключами в отсортированном порядке, поэтому строка `map[a:1 b:1]` детерминирована, хотя обход `range` по карте имеет случайный порядок. Чтение и `len` у `nil`-карты допустимы, запись паникует.

## Фрагмент 8: затенение err
```go
func fetch() (string, error) { return "remote", errors.New("boom") }

func load() (string, error) {
    var err error
    data := "init"
    if data == "init" {
        data, err := fetch()
        if err != nil {
            fmt.Println("fetch failed:", err)
        }
        _ = data
    }
    return data, err
}

func main() {
    d, err := load()
    fmt.Printf("%q %v\n", d, err)
}
```
Вывод:
```text
fetch failed: boom
"init" <nil>
```
Внутри блока `if` оператор `:=` объявляет новые `data` и `err`, потому что в этой области видимости их ещё нет. Внешние переменные не меняются, и функция возвращает исходное значение `"init"` и `nil`, то есть ошибка потеряна. Компилятор молчит, так как внутренние переменные использованы. Исправление состоит в `=` вместо `:=` или в объявлении без затенения; линтер `shadow` ловит такой код.

## Источники
- [Спецификация языка Go](https://go.dev/ref/spec)
- [Go 1.22 Release Notes](https://go.dev/doc/go1.22)
- [Go Slices: usage and internals](https://go.dev/blog/slices-intro)
- [Defer, Panic, and Recover](https://go.dev/blog/defer-panic-and-recover)
- [Пакет container/list](https://pkg.go.dev/container/list)
- [Пакет errgroup](https://pkg.go.dev/golang.org/x/sync/errgroup)
- [Пакет rate](https://pkg.go.dev/golang.org/x/time/rate)
