# Архитектура сервиса заметок (Notes Service)

## Уровень 1: Контекст (System Context)

```mermaid
C4Context
    title Контекст системы "Сервис заметок"
    
    Person(user, "Пользователь", "Создает и управляет заметками")
    System(notes_system, "Сервис заметок", "Позволяет создавать, читать, редактировать и удалять заметки")
    System_Ext(notify_system, "Сервис уведомлений", "Отправляет уведомления о событиях")

    Rel(user, notes_system, "Использует через API (HTTPS)")
    Rel(notes_system, notify_system, "Отправляет события (например, о новой заметке)")
```

```mermaid
C4Container
    title Контейнеры системы "Сервис заметок"

    Person(user, "Пользователь", "Работает с заметками")

    Container(gateway, "API Gateway", "Nginx", "Единая точка входа, маршрутизация, rate limit")
    Container(api1, "API (Реплика 1)", ".NET 8", "Обработка CRUD-запросов к заметкам")
    Container(api2, "API (Реплика 2)", ".NET 8", "Обработка CRUD-запросов к заметкам")
    ContainerDb(db, "База данных", "PostgreSQL", "Хранение заметок")
    ContainerDb(redis, "Кэш / Очередь", "Redis", "Временное хранилище (кэш)")

    Rel(user, gateway, "HTTP-запросы (порт 8080)")
    Rel(gateway, api1, "Балансировка нагрузки (Round Robin)")
    Rel(gateway, api2, "Балансировка нагрузки (Round Robin)")
    Rel(api1, db, "SQL-запросы")
    Rel(api2, db, "SQL-запросы")
    Rel(api1, redis, "Чтение/запись кэша")
    Rel(api2, redis, "Чтение/запись кэша")



C4Component
    title Компоненты контейнера API

    Container_Boundary(api_boundary, "API") {
        Component(router, "Маршрутизатор", "ASP.NET Core", "Обрабатывает входящие HTTP-запросы и направляет их в нужные обработчики")
        Component(notes_controller, "Контроллер заметок", "C#", "Реализует CRUD-логику для сущности Note")        Component(db_context, "Репозиторий БД", "Npgsql", "Выполняет SQL-запросы к PostgreSQL")
    }

    ContainerDb(db, "PostgreSQL", "База данных")
    ContainerDb(redis, "Redis", "Кэш")

    Rel(router, notes_controller, "Перенаправляет запросы")
    Rel(notes_controller, db_context, "Использует для доступа к данным")
    Rel(db_context, db, "SQL-запросы")
    Rel(notes_controller, redis, "Чтение/запись кэша")


## 5. Путь запроса
```mermaid
sequenceDiagram
    actor S as Пользователь
    participant G as Gateway (nginx)
    participant A as Notes API
    participant R as Redis
    participant P as PostgreSQL
    S->>G: GET /api/notes
    G->>A: GET /notes
    A->>R: есть ли notes:all?
    R-->>A: нет (MISS)
    A->>P: SELECT * FROM notes
    P-->>A: строки
    A->>R: SET notes:all (TTL 30 с)
    A-->>G: 200 JSON
    G-->>S: 200 JSON + X-Upstream


## 6. Роли компонентов
| Компонент | Технология | Роль |
|---|---|---|
| API Gateway | nginx | единая точка входа :8080, маршрут /api/* → API, лимит 5 запросов/с, балансировка между репликами |
| Notes API | .NET 8, 2 реплики | CRUD заметок, образ из Docker Hub |
| PostgreSQL | postgres:16 | хранение заметок, volume db_data |
| Redis | redis:7-alpine | кэш списка заметок |

## 7. Почему Redis
Список заметок читают чаще, чем меняют. Кэш в памяти отвечает быстрее базы и снимает с неё нагрузку. Очередь не нужна: долгих фоновых задач нет; файлового хранилища тоже нет — файлов сервис не хранит.

## 8. Безопасность
- снаружи открыт только порт 8080 у Gateway; API, PostgreSQL и Redis — во внутренней сети backend;
- пароль базы в .env, а .env — в .gitignore;
- лимит запросов на Gateway отвечает 429 при перегрузке.
