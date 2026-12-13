# Task Tracker

[![Java CI](https://github.com/GeTQuer/task-tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/GeTQuer/task-tracker/actions/workflows/ci.yml)
![Java 21](https://img.shields.io/badge/Java-21-ED8B00)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F)
![PostgreSQL 15](https://img.shields.io/badge/PostgreSQL-15-4169E1)

Веб-приложение для работы с задачами отдела. Сотрудники ведут свои задачи и обсуждают их в комментариях, менеджеры распределяют работу и запрашивают отчёты. При назначении задачи исполнитель получает персональное уведомление со ссылкой на неё.

[Запуск](#запуск) · [Архитектура](#архитектура) · [API](#api) · [Отчёты](#отчёты) · [Тесты](#тесты) · [Мониторинг](#мониторинг)

![Список задач](https://github.com/user-attachments/assets/3cc4ab90-7ed8-4613-90fb-9783b47ee455)

<details>
<summary>Ещё два скриншота — вход и длинный список задач</summary>

![Форма входа](https://github.com/user-attachments/assets/be90ca98-8378-4180-972d-2b4a24c694d0)

![Список задач с пагинацией](https://github.com/user-attachments/assets/609b364f-84eb-4821-9a13-d8dd6a110822)

</details>

## Запуск

Для запуска всего приложения нужен Docker с Compose. Оба Java-сервиса собираются в контейнерах. Команды ниже рассчитаны на PowerShell.

### 1. Получить проект

```powershell
git clone https://github.com/GeTQuer/task-tracker.git
Set-Location task-tracker
```

### 2. Создать локальный файл окружения

Сохраните следующий шаблон в файле `.env` рядом с [docker-compose.yml](docker-compose.yml). Замените значения в угловых скобках. Не добавляйте заполненный файл в Git.

```dotenv
DB_NAME=tasktracker
DB_USERNAME=tasktracker
DB_PASSWORD=<пароль основной базы>
DB_PORT=5432

NOTIFICATION_DB_NAME=notifications
NOTIFICATION_DB_USERNAME=notifications
NOTIFICATION_DB_PASSWORD=<пароль базы уведомлений>

ADMIN_USERNAME=admin
ADMIN_PASSWORD_HASH='<BCrypt-хеш пароля администратора>'
JWT_SECRET=<длинный случайный ключ>
CORS_ALLOWED_ORIGINS=http://localhost:8080,http://127.0.0.1:8080

GEMINI_API_KEY=<ключ Gemini для разбивки задачи на подзадачи>
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=<пароль Grafana>
```

**Пароль администратора.** Чтобы получить BCrypt-хеш локально, запустите команду ниже и дважды введите пароль. Docker при необходимости скачает образ Apache HTTP Server.

```powershell
docker run --rm -it httpd:2.4-alpine htpasswd -nBC 10 admin
```

Скопируйте часть строки после `admin:` в `ADMIN_PASSWORD_HASH`. Сохраните одинарные кавычки вокруг хеша, чтобы Compose не подставлял переменные вместо фрагментов с `$`. При входе используйте исходный пароль. [Миграция V3](backend/src/main/resources/db/migration/V3__create_initial_admin.sql) создаёт администратора один раз. Изменение `.env` после применения миграции не обновляет пароль в базе.

**Ключ JWT.** Сгенерируйте случайное значение и вставьте его в `JWT_SECRET`. Compose передаёт один ключ обоим сервисам.

```powershell
$bytes = New-Object byte[] 64
$rng = [System.Security.Cryptography.RandomNumberGenerator]::Create()
try { $rng.GetBytes($bytes) } finally { $rng.Dispose() }
[Convert]::ToBase64String($bytes)
```

### 3. Собрать и запустить

```powershell
docker compose config --quiet
docker compose up --build -d
docker compose ps
```

Дождитесь запуска обоих сервисов. Откройте [страницу входа](http://localhost:8080/login) и проверьте доступность [основного API](http://localhost:8080/actuator/health) и [сервиса уведомлений](http://localhost:8081/actuator/health).

Если приложение не отвечает, посмотрите журнал запуска:

```powershell
docker compose logs --tail 100 app notification-service
```

Для остановки выполните `docker compose down`. Именованные тома с данными сохранятся.

> Если на компьютере уже запущен PayCore, проверьте порты 8080, 8081, 9092, 5432 и 6379. Изменение `DB_PORT` затрагивает только внешний порт основной базы Task Tracker.

### 4. Проверить назначение задачи

1. Создайте учётную запись сотрудника на [странице регистрации](http://localhost:8080/register).
2. В отдельном профиле браузера войдите под администратором и назначьте сотруднику задачу.
3. Откройте список задач от имени сотрудника. Дождитесь обновления счётчика уведомлений.
4. Нажмите на уведомление. Интерфейс перейдёт к связанной задаче, а сервис сохранит время прочтения. Обновите страницу и проверьте счётчик.

## Архитектура

```mermaid
flowchart LR
    UI[Браузер] -->|Задачи и отчёты| API[Task Tracker API]
    API --> DB[(PostgreSQL)]
    API -->|События из Outbox| K[Kafka · task-events]
    K --> NS[Notification Service]
    NS --> NDB[(PostgreSQL уведомлений)]
    UI -->|Уведомления| NS
    API --> R[(Redis)]
    API --> AI[Gemini API]
```

| Компонент | Назначение |
| --- | --- |
| [backend](backend/) | Java 21, Spring Boot, Spring Security, Spring Data JPA и Hibernate. Управляет задачами, пользователями, комментариями и отчётами. Отдаёт интерфейс на HTML, Bootstrap и JavaScript. |
| [notification-service](notification-service/) | Читает события из Kafka, сохраняет персональные уведомления в собственной PostgreSQL и предоставляет REST API. |
| [Миграции ядра](backend/src/main/resources/db/migration/) и [уведомлений](notification-service/src/main/resources/db/migration/) | Flyway управляет схемами независимо. Идентификаторы задач и пользователей в базе уведомлений служат логическими ссылками между сервисами. |
| Redis и Spring AI | Кэшируют ответы на повторные запросы разбивки задачи на подзадачи и обеспечивают интеграцию с Gemini. |
| [Мониторинг](monitoring/) | Actuator и Micrometer предоставляют метрики, Prometheus собирает их, Grafana отображает. |

### Доступ и конкурентное редактирование

| Роль | Область доступа |
| --- | --- |
| `USER` | Собственные задачи |
| `MANAGER` | Задачи сотрудников своего отдела и отчёты по отделу |
| `ADMIN` | Задачи всех отделов и управление ролями |

Spring Security проверяет JWT и роль. [TaskAccessPolicy](backend/src/main/java/com/getquer/tasktracker/security/TaskAccessPolicy.java) проверяет права пользователя на конкретную задачу. Имя пользователя берётся из контекста аутентификации.

- **Параллельное редактирование.** Версия сущности `@Version` позволяет обнаружить конфликт при обновлении или удалении. При `409 Conflict` клиенту следует получить актуальную задачу перед повторным изменением.
- **Пагинация.** [TaskService](backend/src/main/java/com/getquer/tasktracker/service/TaskService.java) сначала получает страницу идентификаторов, затем загружает задачи вместе с пользователями через `JOIN FETCH`. Отдельный запрос на каждого исполнителя не требуется.

### Доставка уведомлений

1. При назначении задачи [синхронный обработчик](backend/src/main/java/com/getquer/tasktracker/listener/TaskAssignedOutboxListener.java) записывает событие в `outbox_events` в транзакции изменения задачи.
2. [OutboxPublisher](backend/src/main/java/com/getquer/tasktracker/service/OutboxPublisher.java) выбирает до 50 неопубликованных событий в порядке создания. Для каждого события он дожидается подтверждения Kafka и выставляет `published_at`.
3. [Потребитель](notification-service/src/main/java/com/getquer/notification/TaskAssignedEventConsumer.java) читает `task-events`. Повторная доставка учитывается по `event_id`, для которого в [таблице notifications](notification-service/src/main/resources/db/migration/V1__create_notifications.sql) задано ограничение уникальности.
4. Браузер периодически запрашивает новые уведомления. При открытии уведомления сервис записывает `read_at`.

Если Kafka приняла сообщение, а транзакция сохранения отметки о публикации откатилась, событие может прийти повторно. Поэтому получатель проверяет идентификатор события.

## API

Основной сервис доступен на `http://localhost:8080`. Полные модели запросов и ответов приведены в [Swagger UI](http://localhost:8080/swagger-ui/index.html) и [OpenAPI JSON](http://localhost:8080/v3/api-docs). Для защищённых запросов передавайте заголовок `Authorization: Bearer <JWT>`.

| Метод | Путь | Действие |
| --- | --- | --- |
| POST | `/api/auth/register`, `/api/auth/login` | Регистрация и вход |
| GET | `/api/users/me`, `/api/users/assignable` | Текущий пользователь и доступные исполнители |
| POST | `/api/tasks` | Создать задачу |
| GET | `/api/tasks/my`, `/api/tasks/department`, `/api/tasks/all` | Получить свои задачи, задачи отдела или все задачи |
| GET, PUT, DELETE | `/api/tasks/{id}` | Прочитать, изменить или удалить свою задачу |
| GET, POST | `/api/tasks/{taskId}/comments` | Прочитать или добавить комментарии |
| POST | `/api/v1/ai/analyze-task` | Предложить подзадачи с помощью Gemini |

### Персональные уведомления

Для запросов к `http://localhost:8081` используйте тот же JWT. Сервис возвращает уведомления вошедшего пользователя.

| Метод | Путь | Действие |
| --- | --- | --- |
| GET | `/api/notifications?page=0&size=20` | Получить страницу уведомлений |
| GET | `/api/notifications/unread-count` | Получить количество непрочитанных |
| PATCH | `/api/notifications/{id}/read` | Отметить одно уведомление прочитанным |
| PATCH | `/api/notifications/read-all` | Отметить все прочитанными |

## Отчёты

Менеджер может запросить JSON-отчёт по сотрудникам своего отдела через API. Отдельного экрана для отчётов пока нет.

1. Вызовите `POST /api/users/reports` с JWT менеджера и телом запроса ниже. В ответе `202 Accepted` сохраните `jobId`.
2. Проверяйте состояние через `GET /api/users/reports/{jobId}`.
3. После перехода в `COMPLETED` получите JSON через `GET /api/users/reports/{jobId}/result`. До готовности этот метод возвращает `409 Conflict`.

```json
{
  "from": "2026-10-01",
  "toExclusive": "2026-11-01"
}
```

В примере учитываются задачи, созданные в октябре. Начальная дата включается в период, конечная исключается. Статусы определяются на момент формирования отчёта. Просрочка может пересекаться с другими категориями. Доступ к результату сохраняется у автора задания, пока он относится к тому же отделу.

### Повторы и восстановление

После фиксации транзакции создания задания Spring-событие запускает обработку в ограниченном пуле `taskEventsExecutor`. При захвате задания используется блокировка строки. Идентификатор `attemptId` защищает результат от записи устаревшим обработчиком.

| Ситуация | Поведение по умолчанию |
| --- | --- |
| Временная ошибка БД, для которой предусмотрен повтор | `RETRY_PENDING`. Следующая попытка возможна через 30 секунд. Всего до пяти попыток. |
| Задание осталось в `PENDING` или `PROCESSING` | Раз в минуту планировщик ищет задания старше 10 минут по времени создания или начала обработки. Старый `attemptId` отзывается, счётчик попыток сохраняется. |
| Неустранимая ошибка или исчерпание попыток | Задание получает статус `FAILED`. |

Порог зависания задаёт `reports.recovery.stalled-timeout` (по умолчанию `PT10M`). Интервалы опроса задают `reports.retry.fixed-delay-ms` и `reports.recovery.fixed-delay-ms`.

[Реализация ReportService](backend/src/main/java/com/getquer/tasktracker/service/ReportService.java) · [Миграции и поля повторных попыток](backend/src/main/resources/db/migration/V8__add_report_job_retry_fields.sql)

## Тесты

Для локального запуска без сборки контейнеров потребуется JDK 21. Выполните команды из корня проекта. По умолчанию тестовые конфигурации обоих модулей используют H2 в режиме совместимости с PostgreSQL.

```powershell
Push-Location backend
try { .\mvnw.cmd clean verify } finally { Pop-Location }

Push-Location notification-service
try { .\mvnw.cmd clean verify } finally { Pop-Location }
```

На Linux и macOS выполните `sh mvnw clean verify` в каждом модуле.

[GitHub Actions](.github/workflows/ci.yml) запускает сборку для push и pull request в ветки `master` и `main`. Для основного приложения workflow поднимает PostgreSQL 15 и активирует профиль `ci`. Сервис уведомлений проходит отдельный этап `clean verify`.

| Сценарий | Где посмотреть |
| --- | --- |
| Формирование отчёта после фиксации транзакции | [ReportAsyncIntegrationTest](backend/src/test/java/com/getquer/tasktracker/ReportAsyncIntegrationTest.java) |
| Повторные попытки и восстановление заданий | [ReportRetryIntegrationTest](backend/src/test/java/com/getquer/tasktracker/ReportRetryIntegrationTest.java) |
| Логика задач, комментариев и пользователей | [Тесты backend](backend/src/test/java/com/getquer/tasktracker/) |
| Чтение событий и обработка уведомлений | [Тесты notification-service](notification-service/src/test/java/com/getquer/notification/) |

## Мониторинг

| Компонент | Состояние | Метрики |
| --- | --- | --- |
| Task Tracker | [Health](http://localhost:8080/actuator/health) | [Prometheus](http://localhost:8080/actuator/prometheus) |
| Notification Service | [Health](http://localhost:8081/actuator/health) | [Prometheus](http://localhost:8081/actuator/prometheus) |

[Prometheus](http://localhost:9090/targets) опрашивает оба сервиса каждые 15 секунд по [конфигурации проекта](monitoring/prometheus.yml). Чтобы проверить доступность обоих источников, выполните запрос в Prometheus:

```promql
up{job=~"task-tracker|notification-service"}
```

Ожидаются два ряда со значением `1`. Для визуализации откройте [Grafana](http://localhost:3000), войдите с учётными данными из `.env` и добавьте источник данных Prometheus с адресом `http://prometheus:9090` внутри сети Compose.

