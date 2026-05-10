В примерах используются следующие **обозначения**:

1. Имена сервисов: `account-api`, `transaction-service`, `auth-service`;
2. Окружения: `dev` и `stage`;
3. Домен для примеров: `darmoise.local`;
4. Namespace для окружения: `dev` и `stage`.

Команды в тексте записаны через переменные окружения: это позволяет копировать команды “как есть” и подставлять свои значения один раз:

```bash
export NS_DEV=dev
export NS_STAGE=stage
export APP=easychat

# текущий namespace для команд в тексте
export NS="$NS_DEV"   # для stage: export NS="$NS_STAGE"
```

Важно: домен `.local` не подходит для публичного выпуска сертификатов Let's Encrypt (подтверждение владения доменом должно быть доступно снаружи).
Для `.local` обычно используют self-signed (самоподписанные) сертификаты, `mkcert` или внутреннюю CA.

Ниже описан типовой поток изменений в таком контуре:
1. Jenkins делает checkout (получение кода из Git в рабочую директорию агента Jenkins);
2. Jenkins собирает приложение и Docker image (контейнерный образ) и публикует его в registry (реестр образов);
3. Jenkins запускает деплой, передавая image tag (тег образа, то есть “версию образа”);
4. Kubernetes применяет манифесты (Deployment/StatefulSet, Service, Ingress, ConfigMap, Secret);
5. Ingress Controller принимает HTTP(S) трафик и маршрутизирует его в нужный Service;
6. TLS настраивается либо self-signed/внутренней CA (для `.local`), либо cert-manager + Let's Encrypt (для публичного домена);
7. Метрики собираются Prometheus и отображаются в Grafana (если стек наблюдаемости установлен).

# Репозитории и директории
## Репозиторий приложения
В репозитории приложения обычно находятся:
- `Jenkinsfile`: pipeline сборки + деплоя в `dev`;
- `ops/Dockerfile`: сборка контейнерного образа;
- `pom.xml`: версия приложения (используется при формировании image tag).

## Репозиторий инфраструктуры

В инфраструктурном репозитории удобно держать всё, что относится к Kubernetes/Helm/Secrets/деплою.
Типовая структура выглядит так:

```text
infra/
├─ README.md
├─ helm/                                      # локальные Helm charts сервисов и зависимостей
│  ├─ account-api/                            # Helm chart приложения easychat
│  │  ├─ Chart.yaml
│  │  ├─ values.yaml
│  │  └─ templates/
│  │     ├─ deployment.yaml
│  │     ├─ service.yaml
│  │     ├─ ingress.yaml
│  │     └─ config-map.yaml
│  │
│  ├─ postgres/                               # локальный Helm chart PostgreSQL
│  │  ├─ Chart.yaml
│  │  ├─ values.yaml
│  │  └─ templates/
│  │     ├─ service.yaml
│  │     └─ statefulset.yaml
│  │
│  └─ cluster-issuers/                        # кластерные cert-manager ClusterIssuer
│     ├─ Chart.yaml
│     ├─ values.yaml
│     └─ templates/
│        └─ cluster-issuers.yaml
│
├─ environments/                              # values-файлы окружений dev/stage
│  ├─ dev/
│  │  ├─ account-api.values.yaml
│  │  ├─ postgres.values.yaml
│  │  └─ traefik.values.yaml
│  │
│  └─ stage/
│     ├─ account-api.values.yaml
│     ├─ account-api.image.values.yaml.gotmpl
│     ├─ postgres.values.yaml
│     └─ traefik.values.yaml
│
├─ helmfile.dev.yaml                          # релизы окружения dev
├─ helmfile.stage.yaml                        # релизы окружения stage
├─ helmfile.cluster.yaml.gotmpl               # кластерные зависимости "один раз на кластер"
│
├─ ansible/                                   # автоматизация, в том числе Secrets через Ansible Vault
│  ├─ inventories/
│  │  ├─ dev/
│  │  │  └─ hosts.ini
│  │  └─ stage/
│  │     └─ hosts.ini
│  │
│  ├─ group_vars/
│  │  ├─ dev/
│  │  │  ├─ vault.template.yml
│  │  │  └─ vault.yml
│  │  └─ stage/
│  │     ├─ vault.template.yml
│  │     └─ vault.yml
│  │
│  └─ playbooks/
│     └─ apply-secrets.yml
│
├─ secrets/                                   # Kubernetes Secret-манифесты и шаблоны
│  ├─ dev/
│  │  ├─ account-api.secret.template.yaml
│  │  └─ postgres.secret.template.yaml
│  │
│  └─ stage/
│     ├─ account-api.secret.template.yaml
│     └─ postgres.secret.template.yaml
│
├─ scripts/                                   # повторяемые команды diff/deploy/apply-secrets
│  ├─ diff-dev.sh
│  ├─ deploy-dev.sh
│  ├─ diff-stage.sh
│  ├─ deploy-stage.sh
│  └─ apply-secrets.sh
│
├─ jenkins/                                   # отдельные pipeline, например promote-stage
│  └─ Jenkinsfile.promote-stage
│
└─ docs/                                      # инженерные заметки
   ├─ helmfile-dev.md
   ├─ helmfile-stage.md
   └─ ansible-vault-secrets.md
```

Смысл разбиения:

- `helm/` и `environments/`: “что разворачиваем” и “какими параметрами”;
- `helmfile.*`: “какие релизы и в каких окружениях”;
- `ansible/`: воспроизводимые операции вокруг Kubernetes (в этом подходе: доставка/обновление Secrets);
- `scripts/`: тонкий слой удобства: чтобы не помнить длинные команды и не путать окружения;
- `jenkins/`: pipeline, который логичнее хранить рядом с инфраструктурой (например, promote/deploy в `stage`).

# Роли инструментов
## Jenkinsfile
Jenkinsfile описывает pipeline (стадии и шаги), который запускается в Jenkins.

**_Обычно в нём:_**
- сборка (tests/package);
- сборка контейнерного образа;
- публикация образа в registry;
- запуск деплоя (через `helmfile apply`, реже: прямой `kubectl apply`).

## Ansible
Ansible инструмент автоматизации (воспроизводимые операции на основе inventory и playbooks).
В таком контуре Ansible полезен как “практичный мост” между secret-хранилищем (Ansible Vault) и Kubernetes Secrets.

# Helm и Helmfile
Каталог `helm/` содержит локальные Helm charts (пакеты Helm) для сервисов и инфраструктурных компонентов. В общем потоке деплоя именно отсюда берутся шаблоны Kubernetes ресурсов, которые потом параметризуются значениями из `environments/`. Список релизов и привязка к окружению задаются в `helmfile.*`, после чего выполняется применение в кластер.
```text
helm/
├─ account-api/
│  ├─ templates/
│  │  ├─ config-map.yaml
│  │  ├─ deployment.yaml
│  │  ├─ ingress.yaml
│  │  └─ service.yaml
│  ├─ Chart.yaml
│  └─ values.yaml
├─ cluster-issuers/
│  ├─ templates/
│  │  └─ cluster-issuers.yaml
│  ├─ Chart.yaml
│  └─ values.yaml
└─ postgres/
   ├─ templates/
   │  ├─ service.yaml
   │  └─ statefulset.yaml
   ├─ Chart.yaml
   └─ values.yaml
```

Но обычно важны три вещи:
- `helm/` (charts сервисов и зависимостей);
- `environments/` (values по окружениям);
- `helmfile.*` (список релизов и их привязка к окружениям, например, `dev`, `stage`, `cluster`).

Helm обычно используют для двух вещей:
1. **Шаблонизация манифестов.**
   Helm берёт шаблоны из `templates/*.yaml` и значения из `values.yaml` (и/или values для окружений) и на выходе генерирует обычные Kubernetes-манифесты: `Deployment`, `Service`, `Ingress` и т.д.
2. **Установка и обновление компонентов как пакетов.**
   Helm работает как пакетный менеджер для k8s, ставит и обновляет chart’ы из Helm-репозиториев (HTTP) или OCI-реестров, поддерживает зависимости (`dependencies`), версии и управление релизами (install/upgrade/rollback).

Если сервисный chart зависит от другого chart (например, общий “sidecar” или библиотечный chart), зависимости описываются в `dependencies`, ниже пример `helm/account-api/Chart.yaml`:
```yaml
apiVersion: v2
name: account-api
version: 0.1.0
description: Generic Helm chart for account-api Spring Boot services
type: application
appVersion: "0.0.1"

dependencies:
  - name: some-dependency
    version: 1.2.3
    repository: https://example.com/helm-charts
```

Дальше зависимости подтягиваются командой:
```bash
helm dependency update helm/eastchat-service
```

## Chart сервиса (values и шаблоны)
Ниже представлен файл `helm/account-api/values.yaml` с каркасом chart’а, содержащий `Deployment + Service + Ingress + ConfigMap`, с опциями для `imagePullSecrets`, `probes`, `resources`, `envFrom` и `secretRef`:
```yaml
app:
  name: account-api

replicaCount: 1

image:
  repository: nginx
  tag: alpine
  pullPolicy: IfNotPresent

imagePullSecrets:
  - name: ghcr-credentials

service:
  type: ClusterIP
  port: 8080
  targetPort: 8080

container:
  port: 8080

configMapName: ""

env: {}

secret:
  enabled: false
  name: ""

ingress:
  enabled: true
  className: traefik
  host: account-api.dev.darmoise.local
  path: /
  pathType: Prefix
  annotations: {}
  tls:
    enabled: false
    secretName: ""

probes:
  enabled: false
  readiness:
    path: /actuator/health/readiness
    initialDelaySeconds: 20
    periodSeconds: 10
    failureThreshold: 6
  liveness:
    path: /actuator/health/liveness
    initialDelaySeconds: 60
    periodSeconds: 20
    failureThreshold: 3

resources:
  requests:
    cpu: 100m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 768Mi

revisionHistoryLimit: 3
```

### Deployment
В файле `helm/account-api/templates/deployment.yaml` представлен `Deployment`, который:
- подставляет образ `image.repository:image.tag`;
- подключает `imagePullSecrets` для приватного реестра (GHCR);
- включает probes при `probes.enabled=true`;
- забирает конфиг из ConfigMap и секреты из Secret через `envFrom`.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Values.app.name }}
  labels:
    app: {{ .Values.app.name }}
spec:
  replicas: {{ .Values.replicaCount }}
  revisionHistoryLimit: {{ .Values.revisionHistoryLimit | default 3 }}
  selector:
    matchLabels:
      app: {{ .Values.app.name }}
  template:
    metadata:
      labels:
        app: {{ .Values.app.name }}
    spec:
      {{- if .Values.imagePullSecrets }}
      imagePullSecrets:
{{ toYaml .Values.imagePullSecrets | indent 8 }}
      {{- end }}

      containers:
        - name: {{ .Values.app.name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}

          {{- with .Values.resources }}
          resources:
{{ toYaml . | indent 12 }}
          {{- end }}

          ports:
            - name: http
              containerPort: {{ .Values.container.port }}

          {{- if .Values.probes.enabled }}
          readinessProbe:
            httpGet:
              path: {{ .Values.probes.readiness.path }}
              port: {{ .Values.container.port }}
            initialDelaySeconds: {{ .Values.probes.readiness.initialDelaySeconds }}
            periodSeconds: {{ .Values.probes.readiness.periodSeconds }}
            failureThreshold: {{ .Values.probes.readiness.failureThreshold }}

          livenessProbe:
            httpGet:
              path: {{ .Values.probes.liveness.path }}
              port: {{ .Values.container.port }}
            initialDelaySeconds: {{ .Values.probes.liveness.initialDelaySeconds }}
            periodSeconds: {{ .Values.probes.liveness.periodSeconds }}
            failureThreshold: {{ .Values.probes.liveness.failureThreshold }}
          {{- end }}

          {{- if or .Values.env .Values.secret.enabled }}
          envFrom:
            {{- if .Values.env }}
            - configMapRef:
                name: {{ .Values.configMapName | default (printf "%s-config" .Values.app.name) }}
            {{- end }}

            {{- if .Values.secret.enabled }}
            - secretRef:
                name: {{ .Values.secret.name | default (printf "%s-secret" .Values.app.name) }}
                optional: false
            {{- end }}
          {{- end }}
```

### Service
В файле `helm/account-api/templates/service.yaml` представлен `Service`, который:
- даёт стабильное DNS-имя внутри кластера: `account-api.<namespace>.svc.cluster.local`;
- выбирает Pod’ы по `selector` (главное место, где часто ломается связь);
- публикует порт `service.port` и маппит его на порт контейнера `targetPort`.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Values.app.name }}
  labels:
    app: {{ .Values.app.name }}
spec:
  type: {{ .Values.service.type }}
  selector:
    app: {{ .Values.app.name }}
  ports:
    - name: http
      port: {{ .Values.service.port }}
      targetPort: {{ .Values.service.targetPort }}
```

### Ingress
Представляет собой правила маршрутизации по host/path, начинает работать только когда в кластере есть **Ingress Controller** (например, Traefik или ingress-nginx), который читает Ingress-ресурсы и настраивает проксирование.

В файле `helm/account-api/templates/ingress.yaml` представлен пример ingress:
```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ .Values.app.name }}
  {{- with .Values.ingress.annotations }}
  annotations:
    {{- toYaml . | nindent 4 }}
  {{- end }}
spec:
  ingressClassName: {{ .Values.ingress.className }}
  {{- if .Values.ingress.tls.enabled }}
  tls:
    - hosts:
        - {{ .Values.ingress.host | quote }}
      secretName: {{ .Values.ingress.tls.secretName | quote }}
  {{- end }}
  rules:
    - host: {{ .Values.ingress.host | quote }}
      http:
        paths:
          - path: {{ .Values.ingress.path }}
            pathType: {{ .Values.ingress.pathType }}
            backend:
              service:
                name: {{ .Values.app.name }}
                port:
                  number: {{ .Values.service.port }}
{{- end }}
```

**Проверки:**
```bash
kubectl -n "$NS" get ingress "$APP"
kubectl -n "$NS" describe ingress "$APP"
```

### ConfigMap
В файле `helm/account-api/templates/config-map.yaml` представлен `ConfigMap`, который включается только если в values задан `env:` (и тогда подключается через `envFrom.configMapRef`):
```yaml
{{- if .Values.env }}
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Values.configMapName | default (printf "%s-config" .Values.app.name) }}
  labels:
    app: {{ .Values.app.name }}
data:
{{- range $key, $value := .Values.env }}
  {{ $key }}: {{ $value | quote }}
{{- end }}
{{- end }}
```

Изменения ConfigMap/Secret через `envFrom` обычно требуют перезапуска Pod’ов (rollout), иначе старые Pod’ы остаются с прежними env.

## Values по окружениям (dev и stage)
Окружение задаётся отдельным файлом в `environments/<env>/...values.yaml` (например, `environments/dev/account-api.values.yaml`), это позволяет:
- держать шаблоны (chart) общими;
- держать параметры окружения отдельно (hosts, ресурсы, внешние зависимости).

**_Пример:_**
```yaml
app:
  name: account-api

image:
  repository: ghcr.io/darmoise/account-api
  tag: latest
  pullPolicy: Always

service:
  port: 8080
  targetPort: 8080

container:
  port: 8080

configMapName: account-api-config

secret:
  enabled: true
  name: account-api-secret

env:
  SPRING_APPLICATION_NAME: "account-api"
  SPRING_DATASOURCE_URL: "jdbc:postgresql://postgres:5432/postgres"
  SPRING_DATASOURCE_USERNAME: "username"
  # остальные переменные оформляются так же (ключ -> строковое значение)

ingress:
  enabled: true
  className: traefik
  host: account-api.dev.darmoise.local
  path: /
  pathType: Prefix
  annotations: {}
  tls:
    enabled: true
    secretName: account-api-dev-tls

probes:
  enabled: true
```

Stage обычно получает **тот же набор параметров**, но другой `host`, другую политику pull и другой `image.tag` (через promotion).

Пример `environments/stage/account-api.image.values.yaml.gotmpl`:

```yaml
image:
  tag: {{ requiredEnv "IMAGE_TAG" | quote }}
```

## Chart Postgres (StatefulSet + PVC)
База данных представляет stateful-компонент (типовой вариант представляет собой `StatefulSet` + `volumeClaimTemplates`, чтобы у Pod’а был свой PVC).

В файле `environments/dev/postgres.values.yaml` представлен `Values` для Postgres (обычно он небольшой):
```yaml
app:
  name: postgres

postgres:
  database: postgres
  user: username
  secretName: postgres-secret

storage:
  size: 2Gi
```

В файле `helm/postgres/templates/statefulset.yaml` представлен `StatefulSet`:
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: {{ .Values.app.name }}
spec:
  serviceName: {{ .Values.app.name }}
  replicas: 1
  selector:
    matchLabels:
      app: {{ .Values.app.name }}
  template:
    metadata:
      labels:
        app: {{ .Values.app.name }}
    spec:
      containers:
        - name: {{ .Values.app.name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - name: postgres
              containerPort: {{ .Values.service.port }}
          env:
            - name: POSTGRES_DB
              value: {{ .Values.postgres.database | quote }}
            - name: POSTGRES_USER
              value: {{ .Values.postgres.user | quote }}
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: {{ .Values.postgres.secretName }}
                  key: POSTGRES_PASSWORD
            - name: PGDATA
              value: /var/lib/postgresql/data/pgdata
          volumeMounts:
            - name: postgres-data
              mountPath: /var/lib/postgresql/data

  volumeClaimTemplates:
    - metadata:
        name: postgres-data
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: {{ .Values.storage.size }}
```

## Helmfile (сборка релизов по окружениям)
Helmfile описывает набор релизов (releases) и values, которые к ним прикладываются, это удобно, когда:
- в одном окружении нужно поднять несколько компонентов (ingress controller, база, сервисы);
- нужно иметь две конфигурации (`dev`, `stage`) с минимальными отличиями.

**_Пример файла `helmfile.dev.yaml` (dev):_**
```yaml
repositories:
  - name: traefik
    url: https://traefik.github.io/charts

helmDefaults:
  wait: true
  timeout: 600
  atomic: true
  cleanupOnFail: true
  createNamespace: true

releases:
  - name: traefik
    namespace: traefik
    chart: traefik/traefik
    version: 39.0.9
    values:
      - environments/dev/traefik.values.yaml

  - name: postgres
    namespace: easychat-dev
    chart: ./helm/postgres
    values:
      - environments/dev/postgres.values.yaml

  - name: account-api-service
    namespace: easychat-dev
    chart: ./helm/account-api
    needs:
      - traefik/traefik
      - dev/postgres
    values:
      - environments/dev/account-api.values.yaml
```

**_Пример `helmfile.stage.yaml` (stage):_**

```yaml
helmDefaults:
  wait: true
  timeout: 600
  atomic: true
  cleanupOnFail: true
  createNamespace: true

releases:
  - name: postgres
    namespace: easychat-stage
    chart: ./helm/postgres
    values:
      - environments/stage/postgres.values.yaml

  - name: account-api
    namespace: easychat-stage
    chart: ./helm/account-api
    needs:
      - stage/postgres
    values:
      - environments/stage/account-api.values.yaml
      - environments/stage/account-api.image.values.yaml.gotmpl
```

## Кластерный Helmfile
Обычно кластерные компоненты (controller, cert-manager, monitoring) ставят отдельным `helmfile.cluster.yaml` и применяют один раз на кластер:

В файле `helmfile.cluster.yaml.gotmpl` представлен пример:

```yaml
repositories:
  - name: traefik
    url: https://traefik.github.io/charts
  - name: jetstack
    url: https://charts.jetstack.io
  - name: prometheus-community
    url: https://prometheus-community.github.io/helm-charts

releases:
  - name: traefik
    namespace: kube-system
    chart: traefik/traefik
    version: 26.0.0
    values:
      - environments/cluster/traefik.values.yaml

  - name: cert-manager
    namespace: cert-manager
    chart: jetstack/cert-manager
    version: v1.14.5 
    values:
      - environments/cluster/cert-manager.values.yaml
    set:
      - name: installCRDs
        value: true

  - name: monitoring
    namespace: monitoring
    chart: prometheus-community/kube-prometheus-stack
    version: 60.0.0
    values:
      - environments/cluster/monitoring.values.yaml
```

**_Команды:_**
```bash
# применение
# один раз на кластер
helmfile -f helmfile.cluster.yaml.gotmpl diff
helmfile -f helmfile.cluster.yaml.gotmpl apply

# проверки
kubectl -n kube-system get pods -l app.kubernetes.io/name=traefik
kubectl -n cert-manager get pods
```

Файл `environments/cluster/traefik.values.yaml` содержит значения Helm chart’а Traefik, которые используются для настройки Ingress Controller в кластере:
```yaml
# В single-node часто удобнее hostPort, чтобы слушать :80/:443 напрямую на ноде
ports:
  web:
    port: 8000
    hostPort: 80
    expose:
      default: true
  websecure:
    port: 8443
    hostPort: 443
    expose:
      default: true

# На single-node избегаем зависания при обновлении из-за hostPort
deployment:
  kind: Deployment
  updateStrategy:
    type: Recreate

# Редирект HTTP -> HTTPS (важно: to=:443, иначе можно получить :8443 в Location)
additionalArguments:
  - "--entrypoints.web.http.redirections.entrypoint.to=:443"
  - "--entrypoints.web.http.redirections.entrypoint.scheme=https"
  - "--entrypoints.web.http.redirections.entrypoint.permanent=true"

providers:
  kubernetesIngress:
    publishedService:
      enabled: true

ingressClass:
  enabled: true
  isDefaultClass: true
  name: traefik
```

# Контроллер Ingress и TLS
Когда сервис нужно открыть наружу, одного `Service` обычно недостаточно, так как необходимо описать правила входящего HTTP/HTTPS-трафика, обеспечить компонент, который эти правила применит, и настроить TLS для безопасного соединения.

В Kubernetes эти задачи распределены между `Ingress`, `Ingress Controller` и механизмом управления сертификатами:
- **Ingress**: ресурс Kubernetes с правилами маршрутизации (host/path → Service).
- **Ingress Controller**: компонент кластера, который эти правила реально исполняет (Traefik, ingress-nginx и т.д.).
- **TLS**: сертификаты и их выпуск/обновление (cert-manager или вручную).

Важно понимать, что сам по себе `Ingress` только описывает правила: если в кластере нет Ingress Controller, применять эти правила будет некому, и внешний трафик до сервиса не дойдет.

## Ingress Controller
Обычно выбирают один controller на кластер, наиболее популярные это **Traefik** (часто удобен в k3s и хорошо дружит с ingress) или **ingress-nginx** (распространённый вариант, в данный момент не обновляется).

Ingress должен явно попадать в controller через `ingressClassName: traefik` (предпочтительно) или через аннотацию `kubernetes.io/ingress.class: traefik` (старый вариант, но встречается).

### Traefik как Ingress Controller
Если в кластере нет встроенного Ingress Controller, его поднимают отдельным релизом (часто в namespace `traefik`), а сервисы используют `ingress.className: traefik`.

В файле `environments/dev/traefik.values.yaml` представлен пример для `traefik`:
```yaml
service:
  type: ClusterIP

ingressClass:
  enabled: true
  isDefaultClass: false
  name: traefik

providers:
  kubernetesIngress:
    enabled: true

updateStrategy:
  type: Recreate

ports:
  web:
    hostPort: 80
    expose:
      default: true
    exposedPort: 80
    protocol: TCP

  websecure:
    hostPort: 443
    expose:
      default: true
    exposedPort: 443
    protocol: TCP

additionalArguments:
  - "--entrypoints.web.http.redirections.entrypoint.to=:443"
  - "--entrypoints.web.http.redirections.entrypoint.scheme=https"
  - "--entrypoints.web.http.redirections.entrypoint.permanent=true"
```

Ключевые моменты:
- `hostPort: 80/443` пробрасывает порты ноды напрямую в Traefik Pod (удобно на single-node кластере без внешнего load balancer).
- `updateStrategy: Recreate` помогает избежать конфликтов на single-node при обновлении Pod’а с занятыми `hostPort`.
- `additionalArguments` настраивает redirect HTTP → HTTPS на уровне entrypoint (это надёжный способ для базового редиректа в Traefik).

**Проверки:**
- `kubectl -n traefik get pods`
- `kubectl -n traefik logs -l app.kubernetes.io/name=traefik --tail=200`

## TLS
TLS в Kubernetes обычно состоит из двух частей: сам сертификат хранится в `Secret` с типом `kubernetes.io/tls`, а его выпуск и обновление могут выполняться вручную, через `cert-manager` или внешнюю систему управления сертификатами.

Для публичных доменов обычно используют `cert-manager` вместе с Let’s Encrypt.

`environments/cluster/cert-manager.values.yaml`:

```yaml
# Важно: CRD лучше ставить флагом installCRDs в helmfile (см. выше)
# Здесь: только примеры “приближённо к реальности”
prometheus:
  enabled: true
```

### ClusterIssuer как часть TLS-контура
`ClusterIssuer` представляет собой кластерный ресурс cert-manager, который описывает способ выпуска сертификатов. Практический смысл состоит в том, что правила выпуска сертификатов настраиваются один раз на кластер, а сервисные `Ingress` ресурсы только ссылаются на нужный issuer через аннотацию.

В данном infra-шаблоне для этого есть отдельный Helm chart:
```text
helm/cluster-issuers/
├─ Chart.yaml
├─ values.yaml
└─ templates/
   └─ cluster-issuers.yaml
```

Файл `helm/cluster-issuers/values.yaml` содержит минимальные параметры:
```yaml
email: ""

ingressClassName: traefik
```

Файл `helm/cluster-issuers/templates/cluster-issuers.yaml` создаёт два кластерных issuer ресурса:

1. `letsencrypt-staging`: issuer для проверки схемы выпуска сертификатов через staging-контур Let’s Encrypt;
2. `letsencrypt-prod`: issuer для выпуска рабочих сертификатов через production-контур Let’s Encrypt.

Оба issuer ресурса используют ACME HTTP-01 challenge и `ingressClassName`, который передаётся через values. Это означает, что для успешного выпуска сертификата внешний HTTP-трафик на порт `80` должен доходить до Ingress Controller.

Схематически это выглядит следующим образом:
```text
Ingress -> cert-manager annotation -> ClusterIssuer -> ACME/self-signed/CA -> TLS Secret -> Ingress TLS
```

На практике цепочка работает следующим образом:
1. `cert-manager` устанавливается как кластерный компонент;
2. Helm release `cluster-issuers` создаёт `ClusterIssuer` ресурсы в кластере;
3. сервисный `Ingress` получает аннотацию `cert-manager.io/cluster-issuer`;
4. `Ingress` содержит блок `spec.tls` с именем Kubernetes Secret для сертификата;
5. cert-manager видит `Ingress`, создаёт или обновляет `Certificate` и обращается к указанному `ClusterIssuer`;
6. `ClusterIssuer` запускает ACME challenge для публичного домена;
7. после успешной проверки cert-manager создаёт `Secret` типа `kubernetes.io/tls`;
8. Ingress Controller использует этот Secret для HTTPS.

В `helmfile.cluster.yaml.gotmpl` release для `cluster-issuers` уже описан рядом с `cert-manager`:
```yaml
releases:
  - name: cert-manager
    namespace: cert-manager
    createNamespace: true
    chart: oci://quay.io/jetstack/charts/cert-manager
    version: v1.20.2
    values:
      - crds:
          enabled: true

  - name: cluster-issuers
    namespace: cert-manager
    chart: helm/cluster-issuers
    needs:
      - cert-manager/cert-manager
    values:
      - email: {{ requiredEnv "LE_EMAIL" | quote }}
        ingressClassName: traefik
```

Значение `LE_EMAIL` должно передаваться как переменная окружения при применении кластерного Helmfile. В Git не нужно хранить реальный email, токены или другие чувствительные значения.

```bash
export LE_EMAIL="CHANGE_ME_EMAIL"
helmfile -f helmfile.cluster.yaml.gotmpl apply
```

`CHANGE_ME_EMAIL` здесь представляет собой шаблонное значение. Для реального контура нужно использовать технический email, который допустимо применять для уведомлений Let’s Encrypt.

Сервисный `Ingress` не выпускает сертификат сам. Он только содержит аннотацию и имя TLS Secret. Например, в values сервиса это выглядит так:
```yaml
ingress:
  enabled: true
  className: traefik
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
  tls:
    enabled: true
    secretName: dev-darmoise-example-com-tls
```

В шаблоне `helm/account-api/templates/ingress.yaml` эти значения попадают в `metadata.annotations` и `spec.tls`:
```yaml
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: traefik
  tls:
    - hosts:
        - dev.darmoise.example.com
      secretName: dev-darmoise-example-com-tls
```

Важно понимать, что `ClusterIssuer` отвечает за способ выпуска сертификата, а `tls.secretName` отвечает только за имя Kubernetes Secret, куда cert-manager положит готовый сертификат и приватный ключ.

### Let’s Encrypt
Let’s Encrypt не выдаёт сертификаты на `.local`, поэтому для публичного домена используются `ClusterIssuer` с HTTP-01 или DNS-01.

Ниже представлен пример HTTP-01 (Traefik):
```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
  acme:
    email: admin@example.com
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      name: letsencrypt-staging-account-key
    solvers:
      - http01:
          ingress:
            class: traefik
```

Прод-версия отличается только `server` и именем ресурсов.

Важно помнить, что порт 80 должен быть доступен снаружи для HTTP-01 (иначе Challenge не пройдёт).

В файле `templates/ingress.yaml` представлен ingress с TLS:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "app.fullname" . }}
  annotations:
    cert-manager.io/cluster-issuer: {{ .Values.ingress.tls.clusterIssuer | quote }}
spec:
  ingressClassName: traefik
  rules:
    - host: {{ .Values.ingress.host | quote }}
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: {{ include "app.fullname" . }}
                port:
                  name: http
  tls:
    - hosts:
        - {{ .Values.ingress.host | quote }}
      secretName: {{ .Values.ingress.tls.secretName | quote }}
```

В файле `environments/dev/account-api.values.yaml` представлена конфигурация Ingress для `account-api` в окружении `dev` (сервис открывается по внешнему домену, TLS включен, а сертификат выпускается через `ClusterIssuer`).

```yaml
ingress:
  enabled: true
  host: account-api.dev.example.com
  tls:
    enabled: true
    clusterIssuer: letsencrypt-prod
    secretName: account-api-dev-tls
```

## Ingress Controller vs Service Mesh

Istio представлет собой сервисную сетка (service mesh) управление трафиком **между сервисами внутри кластера** (mTLS, политики, ретраи, лимиты, наблюдаемость).

Разница состоит в том, что `Ingress Controller` представляет собой вход в кластер (north-south traffic), `Service mesh` — трафик внутри кластера (east-west traffic).

Istio может иметь свой ingress-gateway, но это отдельный слой и отдельная настройка.

# Prometheus и Grafana
Prometheus представляет собой систему сбора и хранения метрик (обычно это pull-модель, т.е. он сам регулярно ходит на endpoints сервисов и забирает метрики).

Grafana предназначена для UI запросов и визуализации (сама метрики она не собирает, соответственно, ей нужен источник данных).

## Установка

Одним из вариантов является установка через helmfile `kube-prometheus-stack` (представляет собой Prometheus Operator + Grafana + набор компонентов).

Для этого нужно:
- создать файл`environments/cluster/monitoring.values.yaml.gotmpl`:
```yaml
grafana:
  adminPassword: {{ requiredEnv "GRAFANA_ADMIN_PASSWORD" | quote }}
  service:
    type: ClusterIP

prometheus:
  prometheusSpec:
    # Чтобы Prometheus подхватывал ServiceMonitor'ы с меткой release=monitoring
    serviceMonitorSelector:
      matchLabels:
        release: monitoring
    serviceMonitorNamespaceSelector: {}
```
- применить, выполнив команду:
```bash
kubectl create namespace monitoring || true
helmfile -f helmfile.cluster.yaml.gotmpl apply
kubectl -n monitoring get pods
```
- для открытия grafana с локального компьютера пробросить порт:
```bash
# найдём сервис grafana (имя зависит от релиза)
kubectl -n monitoring get svc | grep -i grafana

# пример:
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
```

## Сбор метрик из сервисов
Для сбора метрик можно использовать Prometheus Operator + `ServiceMonitor`.

В таком случае сервис `account-api` публикует метрики на HTTP endpoint (например `/actuator/prometheus`), затем ServiceMonitor сообщает Prometheus, что нужно смапать namespace -> service -> label.

В файле `helm/account-api/templates/servicemonitor.yaml` представлен пример `ServiceMonitor`:
```yaml
{{- if .Values.monitoring.serviceMonitor.enabled }}
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: {{ include "app.fullname" . }}
  labels:
    release: monitoring
spec:
  namespaceSelector:
    matchNames:
      - {{ .Release.Namespace }}
  selector:
    matchLabels:
      app.kubernetes.io/name: {{ include "app.name" . }}
  endpoints:
    - port: http
      path: {{ .Values.monitoring.serviceMonitor.path | quote }}
      interval: {{ .Values.monitoring.serviceMonitor.interval | quote }}
{{- end }}
```

В файле `environments/dev/account-api.values.yaml` представлены values:
```yaml
monitoring:
  serviceMonitor:
    enabled: true
    path: /actuator/prometheus
    interval: 15s
```

## Grafana
Grafana представляет собой интерфейс для построения графиков, при этом сама она метрики не собирает.

Сбором и хранением метрик обычно занимается Prometheus, а Grafana только выполняет запросы к Prometheus через источник данных (data source, проверить можно через Grafana → Connections → Data sources → Prometheus) и визуализирует результат.

`kube-prometheus-stack` обычно устанавливает Prometheus и Grafana одним комплектом, в связи с чем источник данных Prometheus нередко создается автоматически.

Если источник данных уже есть, дополнительной ручной настройки Grafana обычно не требуется.

Метрика `up` появляется из самого Prometheus, который для каждой цели сбора (target, цель) публикует `up`, где `1` означает успешный сбор, а `0` означает, что цель известна, но сбор не проходит (например, неверный порт, неверный путь, таймаут, 401), является самым быстрым тестом связи Grafana → Prometheus.

Метрики вида `jvm_*`, `process_*`, `http_server_requests_*` появляются только в том случае, если Prometheus действительно производит периодический опрос (scrape) метрик конкретного сервиса.

Для Kubernetes это обычно выглядит так:
1. сервис экспортирует метрики по HTTP;
2. Prometheus находит этот endpoint через ServiceMonitor или PodMonitor (в kube-prometheus-stack), либо через аннотации на Service или Pod.

Если экспорт включен в приложении, но сбор в Prometheus не настроен, то в Grafana автодополнение по `jvm_*` и `http_*` не появится.

Ниже представлены часто используемые запросы Prometheus (PromQL) для первых панелей в Grafana:
- “жив ли сервис”:
    - `up{namespace="$NS", pod=~"account-api.*"}`
- “нагрузка (RPS)” (если есть `http_server_requests_seconds_count`):
    - `sum(rate(http_server_requests_seconds_count{namespace="$NS"}[5m]))`
- “latency p95” (если есть histogram `*_bucket`):
    - `histogram_quantile(0.95, sum(rate(http_server_requests_seconds_bucket{namespace="$NS"}[5m])) by (le))`
- “ошибки 5xx” (если есть label `status`):
    - `sum(rate(http_server_requests_seconds_count{namespace="$NS", status=~"5.."}[5m]))`

# Секреты
В Git хранится контракт ожидаемых ключей без реальных значений, это дает воспроизводимый способ применять конфигурацию в `dev` и `stage`.

При этом, в типовом контуре может одновременно присутствовать несколько мест, где встречаются секреты, и их важно не путать:
- **В Jenkins Credentials** хранятся секреты, нужные самому Jenkins (например, доступ к Git, доступ к registry, пароль Ansible Vault), Они хранятся в Jenkins и используются в pipeline;
- **В Kubernetes Secret** хранятся секреты, нужные приложению в рантайме (пароли БД, токены, ключи), они живут в Kubernetes в конкретном namespace и читаются Pod’ами;
- **В шаблонах секретов в Git** хранится описание структуры секретов (ключи, имена, ссылки из chart), но без значений;
- **В Ansible Vault** хранится зашифрованное хранилище реальных значений в Git (файл `vault.yml`), из которого затем генерируются Kubernetes Secret.

Важно помнить, что Jenkins Credentials и Kubernetes Secret решают разные задачи и не заменяют друг друга. Credentials нужны Jenkins во время сборки/деплоя (доступ к Git, registry, kubeconfig и т.п.), а Secret нужен уже приложению внутри Kubernetes (пароли, ключи, строки подключения и т.п.).

## Шаблон Secret
В файле `secrets/templates/account-api.secret.template.yaml` представлен шаблон секретов для сервиса:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: account-api-secrets
type: Opaque
stringData:
  DB_PASSWORD: ""
  JWT_SECRET: ""
  SOME_EXTERNAL_TOKEN: ""
```

Подключить secret в Helm chart можно сл. образом:
```yaml
envFrom:
  - secretRef:
      name: {{ include "app.fullname" . }}-secrets
```

Важно понимать, что в случае подключения Secret через `envFrom`, обновление Secret **не гарантирует** мгновенное обновление переменных окружения в уже запущенном Pod; на практике обычно требуется перезапуск Pod’ов (например, `kubectl rollout restart` для Deployment).

## env-файл
Secret можно применить из env-файла, в таком случае значения создаются локально и применяются в кластер, не попадая в репозиторий.

Для этого нужно сделать следующее:
1) Создать env-файл (пример для dev):
```bash
mkdir -p secrets/dev
cat > secrets/dev/${APP}.env <<'EOF'
DB_PASSWORD=replace_me
JWT_SECRET=replace_me
SOME_EXTERNAL_TOKEN=replace_me
EOF
```
2) Создать/обновить Secret в namespace dev:
```bash
kubectl -n "$NS_DEV" create secret generic "${APP}-secrets" 
  --from-env-file="secrets/generated/dev/${APP}.env"   
  --dry-run=client -o yaml | kubectl apply -f -
```

3) Перезапустить приложение, чтобы оно перечитало переменные:
```bash
kubectl -n "$NS_DEV" rollout restart deployment/"$APP"
kubectl -n "$NS_DEV" rollout status deployment/"$APP" --timeout=120s
```

**Проверки:**
```bash
kubectl -n "$NS_DEV" get secret "${APP}-secrets"
kubectl -n "$NS_DEV" describe secret "${APP}-secrets"
kubectl -n "$NS_DEV" get pods -l app.kubernetes.io/name="$APP"
```

## imagePullSecret для приватного registry (GHCR)
Секрет для скачивания Docker-образов представляет собой отдельную сущность. Он нужен Kubernetes, чтобы подтянуть приватный образ, и обычно называется, например, `ghcr-credentials`.

Создание (в namespace dev):
```bash
kubectl -n "$NS_DEV" create secret docker-registry ghcr-credentials   
  --docker-server=ghcr.io   
  --docker-username='example-user'   
  --docker-password='REPLACE_ME'   
  --docker-email='devnull@example.com'   
  --dry-run=client -o yaml | kubectl apply -f -
```

После этого chart должен ссылаться на него в `imagePullSecrets`:
```yaml
imagePullSecrets:
  - name: ghcr-credentials
```

# Ansible
Ansible может использоваться как инструмент автоматизации для воспроизводимого применения Secrets в Kubernetes:
- контракт секретов хранится открыто (шаблоны);
- реальные значения хранятся в Git в зашифрованном виде (Ansible Vault);
- playbook собирает из значений валидный Kubernetes Secret и применяет его в нужный namespace.

Структура Ansible может иметь следующий вид:
```text
ansible/
├─ inventories/
│  ├─ dev/hosts.ini
│  └─ stage/hosts.ini
├─ group_vars/
│  ├─ dev/
│  │  ├─ vault.template.yml        # хранится в открытом виде и описывает список ключей
│  │  └─ vault.yml                 # хранится в зашифрованном виде и содержит реальные значения
│  └─ stage/
│     ├─ vault.template.yml
│     └─ vault.yml                 # зашифрован Ansible Vault
├─ playbooks/
│  └─ apply-secrets.yml            # playbook, который рендерит Secret и применяет его в кластер
└─ templates/
   └─ k8s-secret.yaml.j2           # шаблон Kubernetes Secret (Jinja2), который заполняется значениями из `vault.yml`
```

## Vault
Ниже представлены основные команды:
- Создание зашифрованного файла:
```bash
ansible-vault create ansible/group_vars/dev/vault.yml
```
- Редактирование:
```bash
ansible-vault edit ansible/group_vars/dev/vault.yml
```
- Просмотр (как отладка; значения в выводе будут видны):
```bash
ansible-vault view ansible/group_vars/dev/vault.yml
```
- Ротация пароля Vault (rekey):
```bash
ansible-vault rekey ansible/group_vars/dev/vault.yml
```

В CI/CD обычно используется пароль Vault как “секретный файл” Jenkins Credentials и передаётся через `--vault-password-file`.

В файле `ansible/group_vars/dev/vault.template.yml` представлен шаблон для хранилища:

```yaml
# ключи без значений (контракт секретов для env=dev)
k8s_namespace: easychat-dev
app_name: account-api

secrets:
  DB_PASSWORD: ""
  JWT_SECRET: ""
  SOME_EXTERNAL_TOKEN: ""
```

Файл `ansible/group_vars/dev/vault.yml` (в Git, но зашифрован Ansible Vault) содержит те же ключи, но уже с реальными значениями.

В свою очередь, в файле `ansible/templates/k8s-secret.yaml.j2` хранится Kubernetes Secret (Jinja2):
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: {{ app_name }}-secrets
  namespace: {{ k8s_namespace }}
type: Opaque
stringData:
  {% for k, v in secrets.items() %}
  {{ k }}: "{{ v }}"
  {% endfor %}
```

## Применение через Playbook
Существует несколько вариантов применения secret'ов через playbook:
- Через `kubernetes.core.k8s` (требуется коллекция `kubernetes.core`).
  В качестве примера можно привести файл `ansible/playbooks/apply-secrets.yml`:
```yaml
- name: Apply Kubernetes Secrets
  hosts: localhost
  gather_facts: false

  vars:
    env: "{{ env | default('dev') }}"
    vars_file: "ansible/group_vars/{{ env }}/vault.yml"

  vars_files:
    - "{{ vars_file }}"

  tasks:
    - name: Render secret manifest
      ansible.builtin.template:
        src: ansible/templates/k8s-secret.yaml.j2
        dest: "/tmp/{{ app_name }}.{{ env }}.secret.yaml"
        mode: "0600"

    - name: Apply secret to Kubernetes
      kubernetes.core.k8s:
        state: present
        src: "/tmp/{{ app_name }}.{{ env }}.secret.yaml"
```
- При помощи`kubectl apply` через `command` (подходит как практический вариант для учебного/малого контура):
```yaml
    - name: Apply secret via kubectl (fallback)
      ansible.builtin.command:
        cmd: "kubectl apply -f /tmp/{{ app_name }}.{{ env }}.secret.yaml"
```

Для запуска playbook можно воспользоваться следующей командой:
```bash
export KUBECONFIG="${KUBECONFIG:-/etc/rancher/k3s/k3s.yaml}"

ansible-playbook -i ansible/inventories/dev/hosts.ini   ansible/playbooks/apply-secrets.yml   -e env=dev   --ask-vault-pass
```

## Playbook и Jenkins
В Jenkins можно добавить credential типа **Secret file** (файл с паролем Vault), например с ID `ansible-vault-pass`.

Далее в pipeline смонтировать этот файл в workspace и передать его в `ansible-playbook`.

**_Пример шага в pipeline:_**
```groovy
withCredentials([file(credentialsId: 'ansible-vault-pass', variable: 'VAULT_PASS_FILE')]) {
  sh '''
    export KUBECONFIG="${KUBECONFIG:-/etc/rancher/k3s/k3s.yaml}"
    ansible-playbook -i ansible/inventories/stage/hosts.ini       ansible/playbooks/apply-secrets.yml       -e env=stage       --vault-password-file "$VAULT_PASS_FILE"
  '''
}
```

**_Пример команд для проверок:_**
```bash
kubectl -n "$NS_DEV" get secret "${APP}-secrets"
kubectl -n "$NS_DEV" describe secret "${APP}-secrets"

# если Secret подключён через envFrom: требуется перезапуск Pod’ов
kubectl -n "$NS_DEV" rollout restart deployment/"$APP"
kubectl -n "$NS_DEV" rollout status deployment/"$APP" --timeout=120s
```

Дальше эти команды обычно заворачиваются в скрипты `scripts/secrets-dev.sh` и `scripts/secrets-stage.sh` (см. раздел про `scripts/`).

# Скрипты `scripts/`

Скрипты: это тонкий слой удобства поверх `helmfile`, `ansible-playbook` и `kubectl`. Идея простая: убрать из головы длинные команды и оставить только порядок действий.

## Структура

Идея простая: все “длинные команды” (helmfile/ansible/kubectl) упаковать в несколько исполняемых файлов, типовая структура:
```text
scripts/
  _common.sh
  dev-diff.sh
  dev-apply.sh
  stage-diff.sh
  stage-apply.sh
  secrets-dev.sh
  secrets-stage.sh
  verify-dev.sh
  verify-stage.sh
```

# Jenkins (пайплайны, jobs и секреты)
## Pipeline job и Multibranch Pipeline
В Jenkins есть два типовых режима, и оба полезно уметь объяснить.

1) **Pipeline job**: одна задача (job), который обычно привязан к одной ветке (например, `main`) и одному Jenkinsfile.
   Удобно для “прямолинейных” контуров: dev build+deploy, stage promotion.

2) **Multibranch Pipeline**: одна задача-агрегатор (job), который сам создаёт подпроекты на ветки и PR.
   Удобно, когда нужно автоматически собирать/тестировать feature-ветки и pull request'ы.

На практике часто делают так:

- dev/stage: отдельные Pipeline jobs (контролируемые, с параметрами и ручным запуском stage);
- тесты для PR: Multibranch Pipeline (автоматически на ветки/PR).

## Два pipeline (dev и stage)
Для микросервисного проекта удобная схема:
1. **Dev pipeline**: собрать Docker-образ из кода → push → deploy в `dev`.
2. **Stage pipeline**: деплоить уже собранный образ по параметру `IMAGE_TAG` (promotion).

Так stage не пересобирается из другого кода, а получает ровно тот образ, который уже был собран и опубликован.

## Jenkinsfile dev (сборка и деплой в dev)
- Jenkins берёт скачивает код сервиса из Git в рабочую директорию агента (checkout);
- формирует `IMAGE_TAG` (тег/версия образа) из версии проекта и/или git sha;
- собирает и пушит образ в registry;
- берёт infra-репозиторий;
- применяет `helmfile.dev.yaml` с нужным `IMAGE_TAG`;
- делает быстрые проверки.

Стоит отметить, что если `helmfile` использует `.gotmpl` и требует `IMAGE_TAG`, то `export IMAGE_TAG=...`: обязательный шаг.

```groovy
pipeline {
  agent any

  options { timestamps(); disableConcurrentBuilds() }

  environment {
    IMAGE_REPO = 'ghcr.io/darmoise/account-api'
    INFRA_REPO = 'https://github.com/darmoise/infra.git'
  }

  stages {
    stage('Код из Git') {
      steps { checkout scm }
    }

    stage('Тег образа') {
      steps {
        script {
          def version = sh(script: 'mvn -q -DforceStdout help:evaluate -Dexpression=project.version', returnStdout: true).trim()
          def sha = sh(script: 'git rev-parse --short=12 HEAD', returnStdout: true).trim()
          env.IMAGE_TAG = "${version}-${sha}".toLowerCase().replaceAll('[^a-z0-9_.-]', '-')
        }
      }
    }

    stage('Тесты') { steps { sh 'mvn test' } }
    stage('Сборка') { steps { sh 'mvn -DskipTests package' } }

    stage('Логин в registry') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'ghcr-darmoise',
          usernameVariable: 'GHCR_USER', passwordVariable: 'GHCR_TOKEN')]) {
          sh 'echo "$GHCR_TOKEN" | docker login ghcr.io -u "$GHCR_USER" --password-stdin'
        }
      }
    }

    stage('Build & push') {
      steps {
        sh '''
          docker build -f ops/Dockerfile -t "${IMAGE_REPO}:${IMAGE_TAG}" .
          docker push "${IMAGE_REPO}:${IMAGE_TAG}"
        '''
      }
    }

    stage('Infra из Git') {
      steps {
        dir('infra') {
          checkout([$class: 'GitSCM',
            branches: [[name: '*/main']],
            userRemoteConfigs: [[url: "${INFRA_REPO}", credentialsId: 'github-ssh']]
          ])
        }
      }
    }

    stage('Deploy dev') {
      steps {
        dir('infra') {
          withCredentials([file(credentialsId: 'kubeconfig-k3s', variable: 'KUBECONFIG')]) {
            sh '''
              export IMAGE_TAG="${IMAGE_TAG}"
              helmfile -f helmfile.dev.yaml apply
            '''
          }
        }
      }
    }

    stage('Проверки') {
      steps {
        dir('infra') {
          withCredentials([file(credentialsId: 'kubeconfig-k3s', variable: 'KUBECONFIG')]) {
            sh '''
              NS=dev
              kubectl -n "$NS" rollout status deploy/"$APP" --timeout=180s
              kubectl -n "$NS" get pods -o wide
            '''
          }
        }
      }
    }
  }
}
```

## Jenkinsfile promotion stage (deploy по IMAGE_TAG)
Stage-пайплайн обычно не собирает код, а только деплоит уже существующий образ.

```groovy
pipeline {
  agent any

  options { timestamps(); disableConcurrentBuilds() }

  parameters {
    string(name: 'IMAGE_TAG', defaultValue: '', description: 'Тег/версия образа, который нужно задеплоить в stage')
  }

  environment {
    IMAGE_REPO = 'ghcr.io/darmoise/account-api'
  }

  stages {
    stage('Проверка параметра') {
      steps {
        script {
          if (!params.IMAGE_TAG?.trim()) {
            error('IMAGE_TAG пустой. Нужно указать тег образа, например: 1.2.3-abcd1234')
          }
        }
      }
    }

    stage('Логин в registry') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'ghcr-darmoise',
          usernameVariable: 'GHCR_USER', passwordVariable: 'GHCR_TOKEN')]) {
          sh 'echo "$GHCR_TOKEN" | docker login ghcr.io -u "$GHCR_USER" --password-stdin'
        }
      }
    }

    stage('Проверка образа') {
      steps {
        sh 'docker manifest inspect "${IMAGE_REPO}:${IMAGE_TAG}" >/dev/null'
      }
    }

    stage('Infra из Git') {
      steps {
        checkout([$class: 'GitSCM',
          branches: [[name: '*/main']],
          userRemoteConfigs: [[url: 'https://github.com/darmoise/infra.git', credentialsId: 'github-ssh']]
        ])
      }
    }

    stage('Secrets') {
      steps {
        withCredentials([
          file(credentialsId: 'kubeconfig-k3s', variable: 'KUBECONFIG'),
          file(credentialsId: 'ansible-vault-pass', variable: 'VAULT_PASS_FILE'),
        ]) {
          sh '''
            export ANSIBLE_VAULT_PASSWORD_FILE="$VAULT_PASS_FILE"
            ansible-playbook -i ansible/inventories/stage/hosts.ini ansible/playbooks/apply-secrets.yml
          '''
        }
      }
    }

    stage('Deploy stage') {
      steps {
        withCredentials([file(credentialsId: 'kubeconfig-k3s', variable: 'KUBECONFIG')]) {
          sh '''
            export IMAGE_TAG="${IMAGE_TAG}"
            helmfile -f helmfile.stage.yaml apply
          '''
        }
      }
    }

    stage('Проверки') {
      steps {
        withCredentials([file(credentialsId: 'kubeconfig-k3s', variable: 'KUBECONFIG')]) {
          sh '''
            NS=stage
            kubectl -n "$NS" rollout status deploy/"$APP" --timeout=180s
            kubectl -n "$NS" get ingress
          '''
        }
      }
    }
  }
}
```

## Pipeline
### Через Jenkins UI
#### Pipeline job
1) **New Item** → выбрать **Pipeline** → задать имя (например, `services/account-api/dev`).
2) В разделе **Pipeline**:
    - Definition: **Pipeline script from SCM**;
    - SCM: Git;
    - Repository URL: репозиторий сервиса или infra;
    - Credentials: credential для Git (если приватный);
    - Branch specifier: `*/main`;
    - Script Path: `Jenkinsfile` или `jenkins/Jenkinsfile.promote-stage`.
3) **Save** → **Build Now**.

#### Multibranch Pipeline
1) **New Item** → **Multibranch Pipeline** → имя (например, `services/account-api/multibranch`).
2) **Branch Sources**:
    - выбрать источник (Git / GitHub / Bitbucket - зависит от плагинов);
    - Repository URL;
    - Credentials (если приватный доступ).
3) **Build Configuration**:
    - Script Path: `Jenkinsfile` (обычно в корне репозитория).
4) **Behaviours / Discover** (названия зависят от плагинов):
    - Discover branches;
    - Discover pull requests (PR).
5) Триггеры:
    - если настроен webhook, достаточно “GitHub hook trigger for GITScm polling”;
    - если webhook нет, то включить периодическое сканирование (например, раз в 5–10 минут).

#### Credentials
- **Manage Jenkins** → **Credentials** → (System) → **Global credentials**;
- или Folder-level credentials (если jobs сгруппированы папкой и секреты должны быть ограничены).

Типы credentials, которые обычно нужны для этого контура:
- **SSH Username with private key**: доступ к Git по SSH (например, `github-ssh`);
- **Username with password**: логин в GHCR (username + token) (например, `ghcr-darmoise`);
- **Secret file**: `kubeconfig` (например, `kubeconfig-k3s`);
- **Secret file** или **Secret text**: пароль Ansible Vault (например, `ansible-vault-pass`).

Чтобы обратиться к credentials из Jenkinsfile можно воспользоваться сл. подходами:
- secret text / username+password: через `withCredentials([...])`;
- secret file: через `withCredentials([file(...)])`, Jenkins положит файл на агент и даст путь в переменную.

### Код
#### Job DSL (seed job)
При таком подходе, в репозитории хранится один или несколько `.groovy` файлов с описанием jobs, а seed job применяет их и создаёт/обновляет jobs.

Практичная структура:
```
infra/
  jenkins/
    jobs/
      jobs.groovy
    seed/
      Jenkinsfile.seed
```

**_Пример файла `jenkins/jobs/jobs.groovy` с Pipeline jobs и Multibranch:_**
```groovy
def org = 'darmoise'
def appRepo = "https://github.com/${org}/account-api.git"
def infraRepo = "https://github.com/${org}/infra.git"

folder('services')
folder('services/account-api')

// Dev: build + deploy
pipelineJob('services/account-api/dev') {
  definition {
    cpsScm {
      scm {
        git {
          remote { url(appRepo); credentials('github-ssh') }
          branches('*/main')
        }
      }
      scriptPath('Jenkinsfile')
      lightweight(true)
    }
  }
  triggers { githubPush() }
}

// Stage: promotion
pipelineJob('services/account-api/stage') {
  parameters {
    stringParam('IMAGE_TAG', '', 'Тег/версия образа для stage, например: 1.2.3-abcd1234')
  }
  definition {
    cpsScm {
      scm {
        git {
          remote { url(infraRepo); credentials('github-ssh') }
          branches('*/main')
        }
      }
      scriptPath('jenkins/Jenkinsfile.promote-stage')
      lightweight(true)
    }
  }
}

// Multibranch: build/test на ветки и PR
multibranchPipelineJob('services/account-api/multibranch') {
  branchSources {
    branchSource {
      source {
        git {
          id('account-api-git')
          remote(appRepo)
          credentialsId('github-ssh')
          includes('main feature/* bugfix/*')
        }
      }
    }
  }
  factory {
    workflowBranchProjectFactory {
      scriptPath('Jenkinsfile')
    }
  }
  orphanedItemStrategy {
    discardOldItems {
      numToKeep(20)
    }
  }
}
```

**_Пример файла `jenkins/seed/Jenkinsfile.seed` с seed job:_**

```groovy
pipeline {
  agent any
  options { timestamps() }

  stages {
    stage('Jobs из кода') {
      steps {
        jobDsl targets: 'jenkins/jobs/jobs.groovy',
               removedJobAction: 'DELETE',
               removedViewAction: 'DELETE'
      }
    }
  }
}
```

Seed job чаще всего создаётся вручную один раз (через UI), а дальше вся конфигурация jobs живёт в Git.

#### JCasC (Jenkins Configuration as Code)
Если Jenkins разворачивается через Helm, JCasC обычно включают через values, чтобы базовая конфигурация (например, seed job и плагины) была воспроизводимой.
Детали сильно зависят от выбранного Helm chart и плагинов, поэтому JCasC удобно держать отдельным шагом “после того, как Job DSL уже работает”.