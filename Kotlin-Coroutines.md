# Kotlin Coroutines
## Thread vs Корутина

**Thread** представляет собой поток ОС, где каждый занимает ~1 МБ стека. 1000 потоков = 1 ГБ памяти только на стеки; переключение между потоками (context switch) дорогое, делает ОС.

**Корутина** это "задача", которая выполняется на потоке, но может **приостановиться** (suspend) и освободить поток, не блокируя его, один поток может выполнять тысячи корутин по очереди (100 000 корутин — норма, а 100 000 потоков — OOM).

Можно провести аналогию, где поток подобен повару на кухне, а корутина - заказу.

Таким образом, пока блюдо в духовке (ожидание ответа от БД), повар не стоит перед духовкой, а берёт следующий заказ.

А вот еогда духовка пикнула (ответ пришёл), повар возвращается к этому заказу.

В Coroutines ключевое слово `suspend`, такая функция может приостановиться, не блокируя поток:
```kotlin
suspend fun getOrder(id: Long): Order {
    val order = orderRepository.findById(id)       // suspend-точка: поток освобождается
    val user = userService.getUser(order.userId)    // ещё одна suspend-точка
    return order.copy(userName = user.name)
}
```

Но важно понимать, что `suspend` не делает функцию асинхронной сам по себе, он лишь разрешает приостановку. 
Вызывать suspend-функцию можно только из другой suspend-функции или из корутины.

## Запуск корутин
```kotlin
// launch: "запустил и забыл" (fire-and-forget), возвращает Job
val job = scope.launch {
    sendNotification(orderId)
}

// async: возвращает Deferred<T> (аналог CompletableFuture)
val order = scope.async { getOrder(id) }
val payment = scope.async { getPayment(id) }
// параллельное выполнение, ожидание результатов
val result = order.await() to payment.await()
```

## Dispatchers (на каком потоке выполнять)
```kotlin
// IO-задачи (БД, HTTP, файлы): пул из 64+ потоков
withContext(Dispatchers.IO) {
    repository.save(order)
}

// CPU-задачи (расчёты, сериализация): пул по числу ядер
withContext(Dispatchers.Default) {
    calculateStatistics(data)
}

// Основной поток (Android UI, тесты)
Dispatchers.Main
```

## Structured Concurrency
Корутины не запускаются "в пустоту", каждая привязана к **scope** (если scope отменяется, все его корутины отменяются). 
Если дочерняя корутина падает с исключением, родительский scope отменяет остальные дочерние.

```kotlin
coroutineScope {
    val a = async { fetchA() }
    val b = async { fetchB() }  // если fetchB() упадёт, fetchA() тоже отменится
    a.await() + b.await()
}
```

Это решает проблему "забытых" задач: нет утечек корутин.

## Flow (реактивный стрим)
`Flow` представляет собой аналог `Flux` из Project Reactor, но на корутинах:
```kotlin
fun getOrders(): Flow<Order> = flow {
    orderRepository.findAll().forEach { order ->
        emit(order)  // отправляет элемент подписчику
    }
}

// Использование
getOrders()
    .filter { it.status == ACTIVE }
    .map { it.toDto() }
    .collect { dto -> send(dto) }  // терминальный оператор
```

Flow **холодный** (как Flux), т.е. ничего не происходит, пока не вызван `collect`.

## Корутины vs Reactor (Project Reactor)

| | Kotlin Coroutines | Project Reactor |
|---|---|---|
| Стиль кода | Последовательный (как обычный код) | Цепочки операторов (map, flatMap) |
| Читаемость | Высокая (suspend выглядит как обычный вызов) | Ниже (callback-цепочки) |
| Стрим | `Flow` | `Mono` / `Flux` |
| Экосистема | Kotlin | Java + Kotlin |
| Spring WebFlux | Поддерживает оба | Нативный |

**_Пример:_**
```kotlin
// Reactor: цепочки
fun getOrder(id: Long): Mono<OrderDto> =
    orderRepository.findById(id)
        .flatMap { order -> userService.getUser(order.userId)
            .map { user -> toDto(order, user) }
        }

// Coroutines: последовательный стиль, но так же неблокирующий
suspend fun getOrder(id: Long): OrderDto {
    val order = orderRepository.findById(id)
    val user = userService.getUser(order.userId)
    return toDto(order, user)
}
```

Обе версии неблокирующие, но корутинный вариант читается как обычный синхронный код.