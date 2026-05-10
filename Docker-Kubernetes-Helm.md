# Docker
## Основные концепции
- **Image (образ)** представляет собой read-only шаблон файловой системы, состоящий из слоёв (layers). Каждая инструкция в Dockerfile создаёт новый слой. Слои кэшируются и переиспользуются.
- **Container (контейнер)** представляет собой запущенный экземпляр образа. Состоит из read-only слоёв образа и одного **writable-слоя** поверх них (Union FS: overlay2). Все изменения (файлы, данные БД) пишутся в writable-слой. При удалении контейнера (`docker rm`) writable-слой **удаляется вместе с ним**.
- **Registry** представляет собой хранилище образов (Docker Hub, GitLab Container Registry, Nexus).

## Multi-stage build
**Проблема:** без multi-stage финальный образ содержит Gradle/Maven, все зависимости сборки, исходники, кэш загрузок (1.5-2 ГБ), хотя для запуска нужны только JRE и jar.

Multi-stage решает это через два этапа в одном Dockerfile:
```dockerfile
# === Stage 1: сборка ===
FROM gradle:8-jdk21 AS builder
WORKDIR /app
COPY . .
RUN gradle bootJar --no-daemon

# === Stage 2: runtime ===
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /app/build/libs/*.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Ключевая строка:** `COPY --from=builder`, из первого этапа берётся только готовый jar, всё остальное **не попадает** в финальный образ. Результат: ~200 МБ вместо 1.5 ГБ. Дополнительный бонус: меньше поверхность атаки (нет компилятора, исходников, инструментов сборки в production).

## Кэширование слоёв
Каждая инструкция в Dockerfile создаёт слой, Docker кэширует слои, но если один слой изменился, **все последующие** пересобираются.

**Проблема:**
```dockerfile
COPY . .                          # копирует ВСЁ: и build-файлы, и исходники
RUN gradle bootJar --no-daemon    # скачивает зависимости + компилирует
```
Поменял одну строку в Java-классе: `COPY . .` изменился, Docker пересобирает `gradle bootJar`, который заново скачивает все зависимости (+3-5 минут на CI).

**Решением является** разделить зависимости (меняются редко) и исходники (меняются часто):
```dockerfile
FROM gradle:8-jdk21 AS builder
WORKDIR /app

# Слой 1: только файлы сборки (меняются редко)
COPY build.gradle.kts settings.gradle.kts ./
COPY gradle ./gradle
RUN gradle dependencies --no-daemon   # скачивает зависимости, кэшируется

# Слой 2: исходники (меняются часто)
COPY src ./src
RUN gradle bootJar --no-daemon        # только компиляция, зависимости уже в кэше

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=builder /app/build/libs/*.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**Принцип:** то, что меняется реже, копируется первым, тот же подход для **npm** (`package.json` перед `src/`), **pip** (`requirements.txt` перед кодом).
Также важен `.dockerignore` для исключения `.git`, `build/`, `.idea`, `node_modules/`.

## Networking
Три основных режима:

| Режим | Суть | Когда использовать |
|---|---|---|
| **bridge** (по умолчанию) | Изолированная виртуальная сеть, контейнеры общаются через DNS по имени | Стандартный вариант, большинство случаев |
| **host** | Контейнер использует сетевой стек хоста напрямую, без NAT | Максимальная производительность сети |
| **overlay** | Сеть между несколькими Docker-хостами | Docker Swarm, мультихостовые конфигурации |

```bash
# Создать сеть
docker network create my-net

# Запустить контейнеры в одной сети
docker run --network my-net --name postgres postgres:16
docker run --network my-net --name app my-app
```

Внутри сети Docker поднимает встроенный DNS (контейнеры обращаются друг к другу **по имени**):
```yaml
spring:
  datasource:
    url: jdbc:postgresql://postgres:5432/mydb  # имя контейнера вместо IP
```

`-p 8080:8080` (port mapping) публикует порт контейнера на хосте; нужен только для доступа **снаружи** Docker (браузер, Postman). 
Для связи между контейнерами в одной сети port mapping не нужен.

## Volumes
При удалении контейнера writable-слой удаляется вместе с данными (Volumes решают эту проблему: данные хранятся отдельно от контейнера):
```bash
# Named volume: управляется Docker
docker volume create pg-data
docker run -v pg-data:/var/lib/postgresql/data --name postgres postgres:16

# Удалили и пересоздали контейнер — данные на месте
docker rm -f postgres
docker run -v pg-data:/var/lib/postgresql/data --name postgres postgres:16
```

```bash
# Bind mount: монтирование директории хоста
docker run -v /home/user/pgdata:/var/lib/postgresql/data postgres:16
```

| | Named volume | Bind mount |
|---|---|---|
| Управление | Docker (`docker volume ls/rm`) | Вручную, обычная директория на хосте |
| Путь на хосте | Docker решает сам | Указывается явно |
| Использование | Production (БД, данные) | Разработка (монтирование исходников) |

# Kubernetes
## Зачем Kubernetes, если есть Docker
Docker решает задачу "упаковать и запустить один контейнер", но в production возникают вопросы, которые Docker сам не решает: кто перезапустит упавшее приложение, кто распределит 5 инстансов по серверам, кто добавит реплик при росте нагрузки, как выкатить новую версию без даунтайма, как 20 микросервисов находят друг друга.

Kubernetes следит за тем, чтобы всё работало так, как описано в конфигурации (и без ручного вмешательства):
- указано "3 инстанса order-service" -> K8s запустит ровно 3;
- один упал -> K8s автоматически поднимет новый, чтобы снова было 3. 
- сервер целиком вышел из строя -> K8s перенесёт контейнеры на другой сервер. 

## Ключевые объекты
### Pod
Минимальная единица в Kubernetes. Обычно один Pod содержит один контейнер (редко несколько тесно связанных, например sidecar для логирования). 
Pod получает свой IP-адрес, но он эфемерный: при пересоздании IP меняется.

### Deployment
Управляет Pod'ами: сколько реплик запустить, какой образ использовать, как обновлять. 
На практике Pod'ы напрямую почти никогда не создают, всегда через Deployment.

**_Пример:_**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 3
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: registry.example.com/order-service:1.2.0
          ports:
            - containerPort: 8080
          resources:
            requests:              # гарантированный минимум
              cpu: "250m"          # 0.25 ядра
              memory: "512Mi"
            limits:                # максимум (превысит — убьёт OOMKiller)
              cpu: "500m"
              memory: "1Gi"
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: "prod"
            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: db-credentials
                  key: password
```

### Service
Решает проблему эфемерных IP, он предоставляет стабильное DNS-имя и балансирует трафик между Pod'ами. Другой микросервис обращается по `http://order-service:80`, как в Docker-сети по имени контейнера.

**_Пример:_**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service       # DNS: order-service.default.svc.cluster.local
spec:
  selector:
    app: order-service      # направляет трафик на Pod'ы с этим label
  ports:
    - port: 80              # порт Service
      targetPort: 8080      # порт контейнера
```

### ConfigMap и Secret
Конфигурация и секреты, вынесенные из образа.

**_Пример:_**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: order-config
data:
  SPRING_DATASOURCE_URL: "jdbc:postgresql://postgres:5432/orders"
  SERVER_PORT: "8080"
---
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  password: cGFzc3dvcmQxMjM=    # base64-encoded (не шифрование!)
```

ConfigMap для несекретных данных, Secret для паролей/токенов. Secret хранится в base64, но K8s может шифровать их at rest в etcd.

## Liveness и Readiness Probes
K8s проверяет состояние контейнера через probes:
- **Liveness**: "жив ли контейнер?" Если не отвечает, K8s **перезапускает** Pod (пример: приложение зависло в deadlock)
- **Readiness**: "готов ли принимать трафик?" Если нет, K8s **убирает** Pod из Service, не направляет трафик (пример: приложение стартует, грузит кэш)

**_Пример:_**
```yaml
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
```

Spring Boot Actuator из коробки предоставляет эти эндпоинты (`management.endpoint.health.probes.enabled=true`).

## Rolling Update
При обновлении образа Deployment по умолчанию делает **rolling update**: 
- поднимает новый Pod;
- ждёт пока readiness probe пройдёт;
- гасит старый. 

Делает он это постепенно, по одному -=> даунтайма нет.

**_Пример:_**
```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # сколько новых Pod'ов сверх нормы
      maxUnavailable: 0    # ни один Pod не выводится, пока новый не готов
```

## HPA (Horizontal Pod Autoscaler)
Автоматическое масштабирование по метрикам:
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: order-service-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70    # CPU > 70% — добавить Pod
```

# Helm
Это **пакетный менеджер и шаблонизатор** для Kubernetes. 

**Проблема:** для одного сервиса нужно несколько YAML-файлов (Deployment, Service, ConfigMap, Secret, HPA, Ingress). Для 10 сервисов это десятки файлов с повторяющейся структурой.

Без Helm для трёх окружений нужно три комплекта YAML, где 90% содержимого дублируется. С Helm: один шаблон и три файла values.

## Helm vs application.yml

| | application.yml | Helm values |
|---|---|---|
| Кто читает | Spring Boot (приложение) | Kubernetes (оркестратор) |
| Что настраивает | Поведение приложения (порт, datasource, логирование) | Инфраструктуру (реплики, ресурсы, образ, probes) |
| Где лежит | Внутри jar | Рядом с Helm-чартом в репозитории |

**_Аналогия:_** `application.yml` представляет собой **рецепт блюда** (ингредиенты, температура, время). Helm values представляют собой **план ресторана** (сколько поваров, на каких кухнях, какое оборудование). Повар (Spring Boot) не знает, сколько ещё поваров работает рядом. Менеджер (K8s + Helm) не знает рецепт, но знает, сколько поваров нужно и что делать, если один заболел.

## Структура
```
order-service-chart/
  Chart.yaml           # метаданные (имя, версия)
  values.yaml          # параметры по умолчанию
  templates/
    deployment.yaml    # шаблон с {{ .Values.xxx }}
    service.yaml
    configmap.yaml
```

`values.yaml`:
```yaml
replicaCount: 3
image:
  repository: registry.example.com/order-service
  tag: "1.2.0"
resources:
  requests:
    cpu: "250m"
    memory: "512Mi"
  limits:
    cpu: "500m"
    memory: "1Gi"
env:
  SPRING_PROFILES_ACTIVE: "prod"
```

Шаблон `templates/deployment.yaml` использует эти значения:
```yaml
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

При этом Helm может генерировать переменные окружения из values:
```yaml
# templates/deployment.yaml
env:
  - name: SPRING_PROFILES_ACTIVE
    value: {{ .Values.env.SPRING_PROFILES_ACTIVE }}
```

## Команды
```bash
# Установить
helm install order-service ./order-service-chart

# Обновить (изменить версию образа)
helm upgrade order-service ./order-service-chart --set image.tag=1.3.0

# Разные окружения через файлы values
helm upgrade order-service ./order-service-chart -f values-prod.yaml

# Откатить на предыдущую версию
helm rollback order-service 1

# Список установленных релизов
helm list
```

## Типичный деплой в GitLab CI/CD
```yaml
deploy:
  stage: deploy
  script:
    - helm upgrade --install order-service ./chart
        --set image.tag=$CI_COMMIT_SHORT_SHA
        -f values-${ENVIRONMENT}.yaml
```

Один chart переиспользуется для dev, staging, prod, меняются только values.