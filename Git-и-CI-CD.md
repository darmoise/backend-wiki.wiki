# Git Flow
В GitFlow используются долгоживущие и временные ветки.

## Долгоживущие ветки
Они существуют постоянно и поддерживают стабильность проекта:

* main – стабильная версия продукта, готовая к деплою.
* develop – основная ветка разработки, содержит последние изменения.

## Временные ветки
Создаются для конкретных задач и удаляются после выполнения:

* feature/* – новая функциональность (ответвляется от develop).
* release/* – подготовка к релизу (ветвится от develop, вливается в main).
* hotfix/* – срочные исправления багов в проде (ветвится от main и вливается в main + develop).
* bugfix/* – исправления ошибок в develop до релиза.

# Git
## Разница между git pull и git fetch
git fetch - загружает изменения из удаленного репозитория, но не сливает их в текущую ветку. Чтобы применить изменения, нужно вручную выполнить git merge;
git pull - делает fetch, а затем автоматически мержит изменения в текущую ветку

## git merge vs git rebase
Оба инструмента интегрируют изменения из одной ветки в другую, но делают это по-разному.

- **merge** создаёт merge commit, история не переписывается:
```
D---E---F---G  main
         \   \
          A---B  feature → merge commit
```
- **rebase** — переносит коммиты поверх другой ветки, история **переписывается** (новые SHA):
```
D---E---F---G  main
                \
                 A'---B'  feature (пересозданные коммиты)
```

При `merge` конфликты разрешаются один раз, а при `rebase` на каждом переносимом коммите, затем `git rebase --continue`.

| | merge | rebase |
|---|---|---|
| Влить feature в main | ✅ | ❌ |
| Обновить feature до актуального main | ❌ | ✅ |
| Почистить историю перед MR | — | ✅ `rebase -i` |
| Ветка, которую используют другие | ✅ | ❌ опасно |

Не стоит делать rebase ветки, которая уже запушена и которую используют коллеги, так как переписанные SHA сломают их историю.

**Интерактивный rebase:**
```bash
git rebase -i HEAD~3  # почистить последние 3 коммита перед MR
```
Основные команды: `pick` (оставить), `squash` (слить с предыдущим), `reword` (переименовать), `drop` (удалить).

### `git stash`
Временно убирает незакоммиченные изменения из working tree, чтобы переключить контекст без промежуточного коммита. Полезен, когда срочно нужно переключиться на другую ветку или быстро подтянуть изменения, не коммитя сырой код.

Команды:
```bash
git stash -- "спрятать" изменения
git stash list - посмотреть список stash
git stash apply -- вернуть последний stash
git stash pop -- вернуть и удалить stash
```

### `git cherry-pick`
Применяет конкретный коммит в текущую ветку, используется, когда нужно перенести не всю ветку, а только один багфикс, например из `develop` в `release`.

### `git reflog`
История перемещений `HEAD`. Помогает восстановиться после неудачного `reset`, `rebase` или случайного удаления ветки.

# GitLab CI/CD
## Основные понятия
**Pipeline** — весь `.gitlab-ci.yml` целиком. Запускается при пуше в ветку, открытии MR, по расписанию или вручную. Если происходит push в разные ветки одновременно, то запускаются два независимых pipeline, каждый идет своим путем: build -> test -> docker. Если происходит пуш в одну и ту же ветку, то, в зависимости от значения поля `interruptible`, запускается также два независимых pipeline, либо более ранний пайп останавливается. Важно: для деплоя `interruptible` не используют - вместо этого ставят `resource_group` (именованный замок: пока один джоб выполняется, остальные с тем же названием `resource_group` стоят в очереди), чтобы два пайплайна не деплоили одновременно: второй встаёт в очередь и ждёт завершения первого.

**Stage** — фаза пайплайна. Джобы внутри одной стадии выполняются **параллельно**, стадии между собой — **последовательно**.

**Job** — минимальная единица работы. Это конкретное **действие которое ты запускаешь**: собрать код, прогнать тесты, собрать Docker-образ, задеплоить. Привязывается к стадии, содержит команды (`script`).

Типичные джобы в Java/Spring Boot проекте:
- `lint` — проверка стиля кода (checkstyle, detekt)
- `build` — компиляция (`gradle build -x test`)
- `test` — запуск тестов (`gradle test`)
- `docker-build` — сборка и пуш Docker-образа
- `deploy` — деплой через Helm в Kubernetes

**Важно:** Postgres, MongoDB, или другие сервисы (`services`) — контейнеры, которые GitLab поднимает рядом с джобом на время его выполнения. Джоб к ним подключается, использует и уходит. Аналогия: джоб — это ты, `services` — это розетка в стене. Ты пришёл, воткнул вилку, поработал, ушёл (т.е. розетка не твоя задача).

**Runner** — агент, который физически выполняет джобы. Бывает:
- `shared` — общий для всего GitLab-инстанса;
- `specific` — привязан к проекту/группе (например, pod в Kubernetes).
**Artifacts** — файлы, которые джоб сохраняет и передаёт следующим стадиям;
**Environment** — именованное окружение деплоя (dev, staging, prod). GitLab трекает историю деплоев в каждое окружение.

## Пример джобы
```yaml
test-job:                              # название джоба — произвольное, главное понятное
  stage: test                          # к какой стадии относится
  
  interruptible: true                  # Если установлен в true, то запущенная джобы 
                                       # должна быть остановлена, если запущен более новый пайплайн
                                       # если кто-то запушил изменения в ту же ветку

  image: gradle:8-jdk21                # в каком Docker-образе запускать команды
                                       # (runner скачает образ и запустит внутри него)
   
  needs: [build-job]                   # НЕ ждать завершения всей стадии build —
                                       # стартовать сразу как build-job готов.
                                       # Ускоряет пайплайн при большом количестве джобов.

  variables:                           # переменные окружения только для этого джоба
    SPRING_PROFILES_ACTIVE: test       # переопределяют глобальные variables

  services:                            # контейнеры, которые поднимаются РЯДОМ с джобом
    - name: postgres:15                # это НЕ джоб — это инфраструктура на время теста
      alias: db                        # по этому имени твой код достучится до Postgres
  
  before_script:                       # выполняется ДО script
    - echo "Preparing..."              # обычно: установка зависимостей, логин, настройка

  script:                              # основные команды джоба
    - gradle test                      # если хоть одна команда упала — джоб = failed
    - gradle jacocoTestReport          # следующие команды после упавшей НЕ выполняются

  after_script:                        # выполняется ВСЕГДА — даже если script упал
    - echo "Cleanup..."                # удобно для очистки ресурсов, отправки уведомлений

  artifacts:                           # что сохранить после джоба
    when: always                       # сохранять даже если тесты упали (чтобы видеть отчёт)
    reports:
      junit: build/test-results/**/*.xml   # GitLab отобразит результаты тестов прямо в UI MR
    paths:
      - build/reports/jacoco/          # сохраняем отчёт покрытия
    expire_in: 3 days                  # через 3 дня артефакты удалятся

  rules:                               # условия — когда запускать этот джоб
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'   # только при открытии MR
      changes:                         # и только если изменились эти файлы
        - service-postgres/**/*

  allow_failure: false                 # если джоб упал — весь пайплайн останавливается
                                       # allow_failure: true — пайплайн продолжится, но джоб помечен жёлтым

  timeout: 10 minutes                  # если джоб завис — убить через 10 минут

  tags:
    - docker                           # использовать только runner с тегом "docker"
                                       # удобно когда у тебя разные runner'ы для разных задач
```

## Структура .gitlab-ci.yml

Минимальный пример для одного Spring Boot сервиса:

```yaml
stages:
  - build
  - test
  - docker
  - deploy

variables:
  APP_NAME: my-service

build-job:
  stage: build
  image: gradle:8-jdk21
  script:
    - gradle build -x test
  artifacts:
    paths:
      - build/libs/*.jar
    expire_in: 1 hour

test-job:
  stage: test
  image: gradle:8-jdk21
  script:
    - gradle test
  artifacts:
    reports:
      junit: build/test-results/**/*.xml

docker-build:
  stage: docker
  image: docker:24
  services:
    - docker:dind                      # Docker-in-Docker — чтобы внутри контейнера запускать docker build
  script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'

deploy-prod:
  stage: deploy
  environment:
    name: production
    url: https://myapp.com
  script:
    - helm upgrade --install myapp ./helm --set image.tag=$CI_COMMIT_SHORT_SHA
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
```

### Что происходит при пушах
*Ситуация:* на проекте два микросервиса в одном репозитории — один работает с Postgres, другой с MongoDB. Игорь пушит изменения в один сервис, Тимур - в другой. Пайплайны должны работать независимо и не пересобирать то, чего не трогали.
```
Игорь (feature/postgres-fix):           Тимур (feature/mongo-update):
────────────────────────────          ──────────────────────────────
lint              ✅                   lint              ✅
build-postgres    ✅                   build-mongodb     ✅
build-mongodb     ⏭ SKIP              build-postgres    ⏭ SKIP
test-postgres     ✅                   test-mongodb      ✅
test-mongodb      ⏭ SKIP              test-postgres     ⏭ SKIP
docker-*          ⏭ SKIP (не main)   docker-*          ⏭ SKIP (не main)
```

Оба пайплайна идут **параллельно и независимо**. После мёрджа обоих в `main` — соберутся образы и появится кнопка деплоя.

## Условия запуска (rules)

```yaml
rules:
  - if: '$CI_COMMIT_BRANCH == "main"'       # по ветке
  - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'  # при открытии MR
  - if: '$CI_COMMIT_TAG'                    # при создании тега
    when: manual                            # ручной запуск
  - when: never                             # иначе — не запускать
```

## Предопределённые переменные GitLab (CI_*)
| Переменная | Значение |
|---|---|
| `$CI_COMMIT_BRANCH` | Имя текущей ветки |
| `$CI_COMMIT_SHORT_SHA` | Короткий SHA коммита (используют как тег Docker-образа) |
| `$CI_REGISTRY_IMAGE` | Адрес образа в GitLab Container Registry |
| `$CI_PIPELINE_SOURCE` | Источник запуска (push, merge_request_event, schedule) |
| `$CI_ENVIRONMENT_NAME` | Имя окружения (если задан environment) |

## Секреты и переменные окружения
Чувствительные данные (пароли, токены, kubeconfig) задаются в: **GitLab UI → Settings → CI/CD → Variables**.

*Флаги:*
- **Masked** — значение скрыто в логах
- **Protected** — доступна только в protected-ветках (main, tags)
- **File** — значение записывается во временный файл, в переменной — путь к нему (удобно для kubeconfig)

## Кэширование зависимостей
```yaml
cache:
  key: "$CI_COMMIT_REF_SLUG"   # ключ кэша — по имени ветки
  paths:
    - .gradle/caches            # кэшируем зависимости Gradle между запусками
```

## Расписание (Schedule Pipeline)
Настраивается в GitLab UI → CI/CD → Schedules (cron-синтаксис).
Используется для ночных сборок, прогона интеграционных тестов, регулярных отчётов.
