# gRPC
gRPC представляет собой фреймворк для удалённого вызова процедур (RPC) разработанный Google. В отличие от REST использует HTTP/2 и Protobuf что даёт значительный прирост производительности.

## Отличия от REST

| | REST | gRPC |
|---|---|---|
| Протокол | HTTP/1.1 | HTTP/2 |
| Формат данных | JSON (текст) | Protobuf (бинарный) |
| Контракт | Опциональный (OpenAPI) | Обязательный (.proto файл) |
| Стриминг | ❌ | ✅ |
| Читаемость | Человекочитаемый | Бинарный, нужны инструменты |

HTTP/2 даёт мультиплексирование (несколько запросов в одном соединении одновременно, без очереди). Protobuf в среднем в 3-10 раз компактнее JSON.

## Protobuf — формат данных
`.proto` файл описывает контракт — структуры данных и методы сервиса. Из него автоматически генерируется код на любом языке.

```protobuf
syntax = "proto3";

package events;

option java_package = "com.example.grpc";
option java_outer_classname = "EventProto";

// Сервис
service EventService {
    rpc GetEvent (GetEventRequest) returns (EventResponse);
}

// Структура данных
message GetEventRequest {
    string event_id = 1;  // цифры это номера полей в бинарном формате
    string user_id  = 2;
}

message EventResponse {
    string event_id   = 1;
    string event_type = 2;
    int64  amount     = 3;
}
```

Важные моменты про `.proto`:
- Цифры `= 1`, `= 2`, `= 3` представляют собой номера полей в бинарном формате. По ним Protobuf сериализует данные — менять их нельзя (сломается обратная совместимость).
- При добавлении нового поля с новым номером (например `= 4`) старые клиенты просто проигнорируют его. Обратная совместимость сохраняется.
- В Protobuf отсутствует `null`. Незаполненное поле принимает значение по умолчанию: String = "", int = 0, bool = false.

## Четыре типа взаимодействия
### Unary (запрос-ответ)
Работает как обычный REST. Один запрос, один ответ:
```protobuf
rpc GetEvent (GetEventRequest) returns (EventResponse);
```

**Подходит для большинства случаев:** получить данные, создать сущность, обновить.

### Server Streaming (сервер стримит ответы)
Клиент отправляет один запрос, сервер возвращает поток ответов:

```protobuf
rpc ListEvents (ListEventsRequest) returns (stream EventResponse);
```

**Подходит для:** получение большого списка данных, подписка на обновления, экспорт данных.

### Client Streaming (клиент стримит данные)
Клиент стримит данные, сервер возвращает один ответ в конце:

```protobuf
rpc CreateEvents (stream CreateEventRequest) returns (CreateEventsResponse);
```

Подходит для: загрузка файлов, батчевая запись данных.

### Bidirectional Streaming (оба стримят одновременно)

```protobuf
rpc Chat (stream ChatMessage) returns (stream ChatMessage);
```

Подходит для: чат, real-time игры, live-мониторинг.

## Когда gRPC, когда REST

**gRPC стоит выбирать когда:**
- взаимодействие происходит между внутренними микросервисами (service-to-service) где важна скорость и экономия трафика;
- геобходим стриминг (real-time обновления, большие объёмы данных);
- все сервисы под контролем одной команды — можно синхронизировать `.proto` файлы.

**REST стоит выбирать когда:**
- публичное API для внешних клиентов (мобильные приложения, сторонние разработчики): JSON читаемый, легко дебажить, не нужны специальные инструменты;
- нужна простота интеграции (REST поддерживается везде из коробки).

**_Классическая схема в проде:_**
```
Мобильный клиент / Браузер
        ↓ REST (JSON)
    API Gateway
        ↓ gRPC (Protobuf)
Микросервис А -> Микросервис Б -> Микросервис В
```

Внешний мир общается по REST, внутри кластера всё по gRPC.

## Интеграция со Spring Boot
### Зависимости (build.gradle.kts)
```kotlin
plugins {
    id("com.google.protobuf") version "0.9.4"
}

dependencies {
    implementation("net.devh:grpc-spring-boot-starter:2.15.0")
    implementation("io.grpc:grpc-protobuf:1.60.0")
    implementation("io.grpc:grpc-stub:1.60.0")
}

protobuf {
    protoc {
        artifact = "com.google.protobuf:protoc:3.25.0"
    }
    plugins {
        id("grpc") {
            artifact = "io.grpc:protoc-gen-grpc-java:1.60.0"
        }
    }
    generateProtoTasks {
        all().forEach { it.plugins { id("grpc") } }
    }
}
```

### .proto файл
Размещается в `src/main/proto/`. После сборки плагин автоматически генерирует Java/Kotlin классы.

```protobuf
syntax = "proto3";

package events;

option java_package = "com.example.grpc";
option java_outer_classname = "EventProto";

service EventService {
    rpc GetEvent (GetEventRequest) returns (EventResponse);
    rpc ListEvents (ListEventsRequest) returns (stream EventResponse);
}

message GetEventRequest {
    string event_id = 1;
}

message ListEventsRequest {
    string user_id = 1;
}

message EventResponse {
    string event_id   = 1;
    string event_type = 2;
    int64  amount     = 3;
}
```

### Реализация сервера
```kotlin
@GrpcService  // вместо @Service (регистрирует как gRPC сервис)
class EventGrpcService(
    private val eventRepository: EventRepository
) : EventServiceGrpc.EventServiceImplBase() {  // наследуется от сгенерированного класса

    // Unary
    override fun getEvent(
        request: GetEventRequest,
        responseObserver: StreamObserver<EventResponse>
    ) {
        val event = eventRepository.findById(request.eventId)

        val response = EventResponse.newBuilder()
            .setEventId(event.id)
            .setEventType(event.type)
            .setAmount(event.amount)
            .build()

        responseObserver.onNext(response)
        responseObserver.onCompleted()
    }

    // Server Streaming
    override fun listEvents(
        request: ListEventsRequest,
        responseObserver: StreamObserver<EventResponse>
    ) {
        eventRepository.findByUserId(request.userId).forEach { event ->
            responseObserver.onNext(
                EventResponse.newBuilder()
                    .setEventId(event.id)
                    .setEventType(event.type)
                    .build()
            )
        }
        responseObserver.onCompleted()
    }
}
```

### Клиент в другом сервисе
```kotlin
@Component
class EventClient {

    @GrpcClient("event-service")  // имя сервиса из конфига
    private lateinit var stub: EventServiceGrpc.EventServiceBlockingStub

    fun getEvent(eventId: String): EventResponse {
        return stub.getEvent(
            GetEventRequest.newBuilder()
                .setEventId(eventId)
                .build()
        )
    }
}
```

```yaml
# application.yml
grpc:
  client:
    event-service:
      address: static://localhost:9090
      negotiation-type: plaintext  # без TLS для dev
  server:
    port: 9090
```

### Типы Stub
`BlockingStub` блокирует поток до получения ответа (синхронный вызов). Для реактивного кода следует использовать `FutureStub` или `AsyncStub`.

```kotlin
// Синхронный (блокирует поток)
EventServiceGrpc.EventServiceBlockingStub

// Асинхронный (через callback)
EventServiceGrpc.EventServiceStub

// Через Future
EventServiceGrpc.EventServiceFutureStub
```

### Обработка ошибок
В gRPC ошибки передаются через `Status` коды (аналог HTTP статусов):

```kotlin
responseObserver.onError(
    Status.NOT_FOUND
        .withDescription("Event not found: $eventId")
        .asRuntimeException()
)
```

| gRPC Status | HTTP аналог |
|---|---|
| OK | 200 |
| NOT_FOUND | 404 |
| INVALID_ARGUMENT | 400 |
| UNAUTHENTICATED | 401 |
| PERMISSION_DENIED | 403 |
| INTERNAL | 500 |
