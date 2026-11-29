# Архитектура

Документ описывает устройство «Спутника»: компоненты, границы ответственности, модель доступа, потоки данных и принятые инженерные решения.

- [1. Контекст и цели](#1-контекст-и-цели)
- [2. Компоненты системы](#2-компоненты-системы)
- [3. Backend](#3-backend)
- [4. Frontend](#4-frontend)
- [5. Модель доступа](#5-модель-доступа)
- [6. Модель данных](#6-модель-данных)
- [7. Ключевые сценарии](#7-ключевые-сценарии)
- [8. Обработка ошибок](#8-обработка-ошибок)
- [9. Безопасность](#9-безопасность)
- [10. Производительность и целостность](#10-производительность-и-целостность)
- [11. Инфраструктура](#11-инфраструктура)
- [12. Осознанные компромиссы](#12-осознанные-компромиссы)
- [13. Направления развития](#13-направления-развития)

---

## 1. Контекст и цели

«Спутник Самарского университета» — учебная платформа, в которой:

- **студент** выбирает опубликованный курс и проходит тест;
- **создатель курсов** собирает курс из вопросов с фото- и аудиоматериалами;
- **администратор** управляет пользователями, ролями и доступом.

Ключевые принципы:

| Принцип | Реализация |
|---|---|
| **API-first** | Backend — самостоятельное REST API; frontend общается с ним только по HTTP |
| **Явные границы** | SPA, Nginx, FastAPI, PostgreSQL и файловое хранилище — отдельные компоненты |
| **Единый контракт** | `docs/openapi.yaml` описывает все публичные операции |
| **Безопасность по умолчанию** | Проверка JWT и роли на каждом защищённом запросе, изоляция данных |
| **Воспроизводимость** | Docker Compose, Alembic-миграции и идемпотентный seed |
| **Целостность в БД** | Внешние ключи, CHECK-ограничения и уникальные индексы дублируют правила приложения |

---

## 2. Компоненты системы

```mermaid
flowchart TB
    subgraph Client["Клиент"]
        Browser["Браузер"]
    end

    subgraph Docker["Docker Compose: sputnik"]
        Nginx["frontend<br/>Nginx 1.27<br/>:80 → :8080"]
        SPA["React SPA<br/>статические файлы"]
        API["backend<br/>FastAPI + Uvicorn<br/>:8000"]
        DB[("db<br/>PostgreSQL 16<br/>pg_data")]
        Media[("media_data<br/>JPEG, PNG, WebP,<br/>MP3, OGG, WAV")]
    end

    Browser -->|"HTTP :8080"| Nginx
    Nginx -->|"статика"| SPA
    Nginx -->|"/api/*, /docs, /redoc, /openapi.json"| API
    API -->|"SQLAlchemy / psycopg"| DB
    API -->|"чтение и запись файлов"| Media
```

| Компонент | Ответственность | Расположение |
|---|---|---|
| **Nginx** | Раздача SPA, fallback на `index.html`, reverse proxy для API и документации | `frontend/nginx.conf` |
| **React SPA** | Интерфейс, маршрутизация, хранение токена, вызовы API | `frontend/src/` |
| **FastAPI** | REST API, аутентификация, RBAC, бизнес-правила, работа с медиа | `backend/app/` |
| **PostgreSQL** | Пользователи, курсы, вопросы, варианты, попытки, ответы, метаданные медиа | `backend/migrations/` |
| **media_data** | Бинарные файлы изображений и аудио | Docker volume |
| **Alembic + seed** | Миграции схемы и демо-данные при старте backend | `backend/Dockerfile` |

### Сетевые порты

| Порт | Сервис | Доступ |
|---|---|---|
| `8080` | Nginx + SPA | Публичный вход в приложение |
| `8000` | FastAPI напрямую | Удобно для отладки; в production лучше не публиковать |
| `5433` → `5432` | PostgreSQL | Только для DBeaver/pgAdmin с хоста |

---

## 3. Backend

### 3.1. Слои

```text
HTTP-запрос
   │
   ▼
FastAPI router          app/routers/*.py, app/media/router.py
   │  валидация схем    app/schemas.py
   │  зависимости       app/core/deps.py  (JWT → User → RBAC)
   ▼
Бизнес-логика           роутеры + app/routers/common.py
   │
   ▼
SQLAlchemy ORM          app/models/*.py
   │
   ▼
PostgreSQL              миграции Alembic
```

### 3.2. Модули

| Модуль | Назначение |
|---|---|
| `app/main.py` | Создание FastAPI, CORS, подключение роутеров, `/api/health` |
| `app/core/config.py` | Настройки из переменных окружения через `pydantic-settings` |
| `app/core/db.py` | Движок SQLAlchemy, фабрика сессий, `get_db`, naming convention |
| `app/core/security.py` | bcrypt-хэширование, создание и проверка JWT |
| `app/core/deps.py` | Текущий пользователь, `require_admin`, `require_creator`, правила видимости курсов |
| `app/core/errors.py` | Единый формат ошибок и русские сообщения валидации |
| `app/schemas.py` | Pydantic-схемы запросов и ответов |
| `app/models/` | ORM-модели и ограничения |
| `app/routers/auth.py` | Регистрация, вход, `/auth/me` |
| `app/routers/users.py` | Админский список пользователей, роли, блокировка |
| `app/routers/courses.py` | Каталог, CRUD курсов, статистика |
| `app/routers/questions.py` | Вопросы и варианты, перестановка позиций |
| `app/routers/attempts.py` | Старт, ответы, завершение, история |
| `app/media/router.py` | Загрузка и выдача файлов |
| `app/media/validator.py` | Определение типа по magic bytes и лимиты размера |

### 3.3. Аутентификация

1. Пользователь регистрируется или входит по email и паролю.
2. Backend сравнивает bcrypt-хэш и выпускает JWT:
   ```json
   {"sub": "3", "exp": 1790000000}
   ```
3. Клиент передаёт токен в заголовке:
   ```http
   Authorization: Bearer <access_token>
   ```
4. `get_optional_user` декодирует токен, загружает пользователя из БД и проверяет `is_active`.
5. `get_current_user` требует наличие пользователя, `require_roles(...)` — нужную роль.

**Важно:** роль и статус берутся из БД, а не из тела токена. Поэтому смена роли и блокировка применяются к уже выданному токену немедленно.

### 3.4. Правила видимости курсов

```text
Курс опубликован?
├── да  → виден всем, включая анонимных пользователей
└── нет → виден только автору и admin
          остальным → 404 (факт существования черновика не раскрывается)
```

При изменении:

| Ситуация | Ответ |
|---|---|
| Свой курс | Разрешено |
| Чужой опубликованный курс | `403 Недостаточно прав` |
| Чужой черновик | `404 Курс не найден` |
| Любой курс для admin | Разрешено |

---

## 4. Frontend

### 4.1. Маршруты

| Маршрут | Доступ | Экран |
|---|---|---|
| `/` | Все | Главная с маскотом |
| `/login` | Все | Вход |
| `/register` | Все | Регистрация |
| `/courses` | Все | Каталог опубликованных курсов |
| `/attempts` | Авторизованные | История попыток |
| `/attempts/:attemptId` | Авторизованные | Прохождение и результаты |
| `/creator` | `creator`, `admin` | Кабинет создателя |
| `/creator/courses/:courseId` | `creator`, `admin` | Редактор курса и вопросов |
| `/creator/courses/:courseId/stats` | `creator`, `admin` | Статистика курса |
| `/admin` | `admin` | Управление пользователями |

### 4.2. Состояние и API-клиент

- `AuthContext` хранит текущего пользователя и токен.
- Токен лежит в `localStorage` под ключом `sputnik_access_token`.
- При старте приложение вызывает `GET /api/auth/me`; недействительный токен удаляется.
- `src/api/client.ts` — типизированная обёртка над `fetch`:
  - автоматически добавляет `Authorization`;
  - сериализует JSON;
  - превращает ошибки API в `ApiError` с полем `status`;
  - поддерживает `FormData` для загрузки медиа.
- `ProtectedRoute` скрывает разделы по роли, но **не заменяет** серверную проверку.

### 4.3. Сборка

```text
Node 20 ── npm run build ──► dist/ ── COPY ──► Nginx 1.27
```

Nginx:

- `client_max_body_size 12m` — с запасом под аудио до 10 МБ;
- `/api/` и документация проксируются на `backend:8000`;
- остальные пути отдают `index.html`, чтобы работал клиентский роутинг.

---

## 5. Модель доступа

Роли: `user`, `creator`, `admin`.

| Действие | Аноним | `user` | `creator` | `admin` |
|---|:---:|:---:|:---:|:---:|
| Регистрация, вход, `/auth/me` | Вход/регистрация | Да | Да | Да |
| Каталог опубликованных курсов | Да | Да | Да | Да |
| Просмотр опубликованного курса | Да | Да | Да | Да |
| Просмотр своего черновика | — | — | Да | Да |
| Просмотр любого черновика | — | — | — | Да |
| Создание курса | — | — | Да | Да |
| Редактирование своего курса | — | — | Да | Да |
| Редактирование любого курса | — | — | — | Да |
| Вопросы своего курса | — | — | Да | Да |
| Вопросы любого курса | — | — | — | Да |
| Статистика своего курса | — | — | Да | Да |
| Статистика любого курса | — | — | — | Да |
| Загрузка медиа | — | — | Да | Да |
| Просмотр медиа по UUID | Да | Да | Да | Да |
| Список пользователей, роли, блокировка | — | — | — | Да |
| Прохождение курса | — | Да | Да | Да |
| Просмотр своих попыток | — | Да | Да | Да |
| Просмотр чужих попыток | — | — | — | — |

Особенности:

- Администратор **не может** сменить собственную роль или заблокировать себя (`409`).
- Администратор видит только **свои** попытки: административный доступ к курсам не распространяется на личные результаты студентов.
- Блокировка (`is_active = false`) немедленно делает токен недействительным: защищённые запросы получают `401`, вход — `403`.
- Самостоятельная регистрация всегда создаёт роль `user`; повышение — только через администратора.

---

## 6. Модель данных

```mermaid
erDiagram
    USERS ||--o{ COURSES : "автор"
    USERS ||--o{ ATTEMPTS : "проходит"
    USERS |o--o{ MEDIA : "загрузил"
    COURSES ||--o{ QUESTIONS : "содержит"
    COURSES ||--o{ ATTEMPTS : "проходят"
    QUESTIONS ||--|{ ANSWER_OPTIONS : "4 варианта"
    QUESTIONS ||--o{ ATTEMPT_ANSWERS : "отвечают"
    ATTEMPTS ||--o{ ATTEMPT_ANSWERS : "содержит"
    ANSWER_OPTIONS ||--o{ ATTEMPT_ANSWERS : "выбран"
    MEDIA |o--o{ COURSES : "обложка"
    MEDIA |o--o{ QUESTIONS : "фото / аудио"

    USERS {
        bigint id PK
        varchar email UK
        varchar password_hash
        varchar full_name
        varchar role
        boolean is_active
        timestamptz created_at
    }
    COURSES {
        bigint id PK
        bigint author_id FK
        varchar title
        text description
        uuid cover_media_id FK
        boolean is_published
        timestamptz created_at
        timestamptz updated_at
    }
    QUESTIONS {
        bigint id PK
        bigint course_id FK
        int position
        varchar text
        uuid image_media_id FK
        uuid audio_media_id FK
    }
    ANSWER_OPTIONS {
        bigint id PK
        bigint question_id FK
        smallint position
        varchar text
        boolean is_correct
    }
    ATTEMPTS {
        bigint id PK
        bigint user_id FK
        bigint course_id FK
        varchar status
        timestamptz started_at
        timestamptz finished_at
        int total_questions
        int score
    }
    ATTEMPT_ANSWERS {
        bigint id PK
        bigint attempt_id FK
        bigint question_id FK
        bigint option_id FK
        timestamptz answered_at
    }
    MEDIA {
        uuid id PK
        varchar kind
        varchar content_type
        int size_bytes
        varchar storage_path UK
        bigint uploaded_by FK
    }
```

### Ключевые инварианты

- `users.email` уникален без учёта регистра (уникальный индекс по `lower(email)`).
- У вопроса **ровно 4 варианта** и **ровно один правильный**. БД гарантирует «не больше одного» частичным уникальным индексом, «ровно один» и «ровно четыре» проверяет API.
- `questions.position` уникален в пределах курса; ограничение `DEFERRABLE INITIALLY DEFERRED`, поэтому перестановка вопросов выполняется в одной транзакции.
- `attempt_answers` содержит не более одного ответа на вопрос в попытке.
- Составной внешний ключ `(option_id, question_id)` не позволяет выбрать вариант из другого вопроса.
- `attempts` в статусе `finished` обязан иметь `finished_at` и `score`; `0 ≤ score ≤ total_questions`.
- `attempt_answers` не хранит признак правильности: он вычисляется через `answer_options.is_correct`.

Подробная схема, каскады и индексы: [backend/docs/db-schema.md](../backend/docs/db-schema.md). Справочный SQL: [schema.sql](schema.sql).

---

## 7. Ключевые сценарии

### 7.1. Вход и проверка прав

```mermaid
sequenceDiagram
    actor U as Пользователь
    participant SPA as React SPA
    participant API as FastAPI
    participant DB as PostgreSQL

    U->>SPA: email + пароль
    SPA->>API: POST /api/auth/login
    API->>DB: SELECT user WHERE lower(email) = ...
    DB-->>API: user + password_hash
    API->>API: bcrypt.checkpw()
    API-->>SPA: access_token + user
    SPA->>SPA: localStorage.setItem(token)

    SPA->>API: GET /api/courses/my (Bearer)
    API->>API: decode JWT → user_id
    API->>DB: SELECT user
    DB-->>API: роль и is_active
    API->>API: require_creator()
    API-->>SPA: данные или 403
```

### 7.2. Создание и публикация курса

```mermaid
sequenceDiagram
    actor C as Создатель
    participant API as FastAPI
    participant DB as PostgreSQL

    C->>API: POST /api/courses
    API->>DB: INSERT courses (is_published = false)
    API-->>C: черновик

    C->>API: POST /api/media (фото)
    API->>API: magic bytes + лимит 5 МБ
    API->>DB: INSERT media
    API-->>C: media.id + url

    C->>API: POST /api/courses/{id}/questions
    API->>API: ровно 4 варианта, один правильный
    API->>DB: INSERT question + 4 answer_options
    API-->>C: вопрос

    C->>API: PATCH /api/courses/{id} {"is_published": true}
    API->>DB: COUNT questions
    alt вопросов нет
        API-->>C: 409 Нельзя опубликовать курс без вопросов
    else вопросы есть
        API->>DB: UPDATE is_published = true
        API-->>C: опубликованный курс
    end
```

### 7.3. Прохождение курса

```mermaid
sequenceDiagram
    actor S as Студент
    participant API as FastAPI
    participant DB as PostgreSQL

    S->>API: POST /api/courses/{id}/attempts
    API->>DB: искать in_progress попытку
    alt незавершённая есть
        DB-->>API: существующая попытка
    else нет
        API->>DB: INSERT attempts (total_questions, status=in_progress)
    end
    API-->>S: вопросы без правильных ответов

    S->>API: POST /api/attempts/{id}/answers
    API->>DB: SELECT ... FOR UPDATE (блокировка попытки)
    API->>API: проверить курс, вопрос и вариант
    API->>DB: INSERT attempt_answer
    API-->>S: is_correct + correct_option_id

    S->>API: POST /api/attempts/{id}/finish
    API->>DB: SELECT ... FOR UPDATE
    API->>DB: подсчитать правильные ответы
    API->>DB: UPDATE score, finished_at, status=finished
    API-->>S: итог и разбор вопросов
```

Особенности:

- Старт возвращает существующую незавершённую попытку — прогресс не теряется.
- На каждый вопрос можно ответить один раз; повторный ответ — `409`.
- Правильный вариант раскрывается только после ответа на конкретный вопрос.
- Завершение идемпотентно: повторный вызов возвращает тот же результат.
- Неотвеченные вопросы считаются неверными.
- `total_questions` и `score` фиксируются в попытке, поэтому последующие правки курса не меняют уже завершённый результат.

### 7.4. Загрузка медиа

```mermaid
sequenceDiagram
    actor C as Создатель
    participant API as FastAPI
    participant FS as media_data
    participant DB as PostgreSQL

    C->>API: POST /api/media (multipart/form-data)
    API->>API: прочитать первые 64 КБ
    API->>API: определить тип по magic bytes
    alt тип не поддержан
        API-->>C: 415
    else поддержан
        API->>FS: потоковая запись <uuid>.<ext>
        alt превышен лимит
            API->>FS: удалить частичный файл
            API-->>C: 413
        else файл записан
            API->>DB: INSERT media
            API-->>C: id, kind, content_type, size_bytes, url
        end
    end

    C->>API: GET /api/media/{uuid}
    API->>FS: безопасно прочитать файл
    API-->>C: файл + Cache-Control: immutable
```

Тип определяется по содержимому, а не по имени или `Content-Type`:

| Тип | Форматы | Лимит |
|---|---|---|
| Изображение | JPEG, PNG, WebP | 5 МБ |
| Аудио | MP3, OGG, WAV | 10 МБ |

---

## 8. Обработка ошибок

Все ошибки API имеют единый вид:

```json
{"detail": "Недостаточно прав"}
```

Фактическая валидация (`422`) возвращает **строку** с человекочитаемым описанием, например:

```json
{"detail": "email: некорректный email; пароль: минимум символов: 8"}
```

> В `docs/openapi.yaml` компонент `ValidationError` всё ещё описывает массив ошибок FastAPI. Фактическое поведение задаёт `backend/app/core/errors.py`; при генерации клиентов ориентируйтесь на строковый `detail`.

| Код | Когда возникает |
|---|---|
| `200` | Успешное чтение или изменение |
| `201` | Создание сущности, регистрация, старт попытки, ответ |
| `204` | Удаление без тела ответа |
| `401` | Нет токена, токен недействителен, пользователь заблокирован |
| `403` | Роль не позволяет действие; чужой опубликованный курс |
| `404` | Объект не найден **или скрыт** правилами изоляции |
| `409` | Конфликт: дубликат email, повторный ответ, публикация без вопросов, попытка завершена |
| `413` | Файл больше лимита |
| `415` | Неподдерживаемый тип медиа |
| `422` | Ошибка валидации полей, медиа не того типа, вопрос/вариант не из курса |
| `500` | Необработанная ошибка; подробности пишутся в лог, клиенту не раскрываются |
| `503` | `/api/health` не может подключиться к БД |

---

## 9. Безопасность

| Угроза | Мера |
|---|---|
| Утечка паролей | bcrypt с солью; пароли не логируются и не возвращаются |
| Подделка токена | Подпись HS256, срок жизни 24 часа |
| Устаревшие права | Роль и `is_active` читаются из БД на каждом запросе |
| IDOR (доступ к чужим данным) | Проверка владельца попытки и автора курса; чужие объекты маскируются под `404` |
| Загрузка исполняемых файлов | Разрешены только изображения и аудио, тип проверяется по magic bytes |
| Path traversal | Имя файла — UUID + расширение; итоговый путь проверяется через `is_relative_to` |
| Огромные загрузки | Лимиты 5/10 МБ на backend и `client_max_body_size 12m` в Nginx |
| SQL-инъекции | Параметризованные запросы SQLAlchemy; `%` и `_` экранируются в поиске |
| XSS через SVG/HTML | SVG и HTML не входят в список разрешённых форматов |
| CORS | Белый список origins из `CORS_ORIGINS` |

Ограничения текущей модели:

- JWT нельзя отозвать досрочно, кроме блокировки пользователя.
- Нет rate limiting на вход и регистрацию.
- Медиа доступно любому, кто знает UUID; это осознанный компромисс ради работы `<img>`/`<audio>`.
- Нет CSRF-защиты, потому что токен передаётся в заголовке, а не в cookie.

---

## 10. Производительность и целостность

### Индексы

| Индекс | Зачем |
|---|---|
| `uq_users_email_lower` | Регистрация без дублей с разным регистром |
| `ix_users_email_trgm`, `ix_users_full_name_trgm` | Поиск в админке через `ILIKE '%...%'` |
| `ix_courses_title_trgm`, `ix_courses_description_trgm` | Поиск в каталоге |
| `ix_courses_published_created` | Каталог: только опубликованные, новые первыми |
| `ix_courses_author_id` | «Мои курсы» |
| `ix_attempts_user_started` | История попыток пользователя |
| `ix_attempts_course_id` | Статистика курса |
| `ix_attempt_answers_question_id` | Статистика по вопросам |
| `ix_users_role` | Фильтр по роли |

### Пагинация

Эндпоинты каталога, пользователей и истории попыток используют `limit` (1–100, по умолчанию 20) и `offset` (от 0). Ответ-страница содержит `items`, `total`, `limit`, `offset`. Вопросы курса и статистика возвращаются полным списком без пагинации.

### Транзакции и конкурентность

- Ответ на вопрос и завершение попытки блокируют строку `attempts` через `SELECT ... FOR UPDATE`.
- Уникальные ограничения БД защищают от гонок при регистрации и повторном ответе.
- Частичный уникальный индекс «один правильный вариант» не отложенный, поэтому при смене правильного ответа сначала снимается старый флаг, затем ставится новый.
- При обновлении вопроса варианты изменяются на месте по `position`, чтобы каскадно не удалить ответы студентов.

### Денормализация

В `attempts` намеренно хранятся `total_questions` и `score`. Это фиксирует результат на момент прохождения и защищает историю от последующих правок курса.

---

## 11. Инфраструктура

### Запуск контейнера backend

```text
docker compose up
   │
   ├─ db: healthcheck pg_isready
   ├─ backend: ждёт healthy db
   │    ├─ alembic upgrade head
   │    ├─ python -m seed.run
   │    └─ uvicorn app.main:app --host 0.0.0.0 --port 8000
   └─ frontend: ждёт healthy backend
        └─ nginx :80 → :8080
```

### Тома

| Том | Содержимое | Потеря при `docker compose down -v` |
|---|---|---|
| `pg_data` | База PostgreSQL | Да |
| `media_data` | Загруженные изображения и аудио | Да |

### Конфигурация

Настройки читаются из переменных окружения. В Docker Compose значения по умолчанию подставляются через `${VAR:-default}`, поэтому `.env` не обязателен для локального запуска.

Полный список, локальная разработка и production-чек-лист: [deployment.md](deployment.md).

---

## 12. Осознанные компромиссы

| Решение | Причина | Следствие |
|---|---|---|
| Синхронный SQLAlchemy | Простота и предсказуемость для учебного проекта | При росте нагрузки понадобится async или пул воркеров |
| JWT без refresh-токена | Меньше состояний и кода | Через 24 часа нужен повторный вход |
| Роль в БД, а не в токене | Мгновенная реакция на блокировку и смену роли | Один дополнительный запрос к БД на защищённый запрос |
| Медиа на локальном томе | Нулевая внешняя инфраструктура | Нет горизонтального масштабирования и CDN «из коробки» |
| Публичные медиа по UUID | `<img>`/`<audio>` не умеют отправлять заголовки | Ссылка является секретом; UUID нельзя перебирать |
| `404` вместо `403` для чужих черновиков | Не раскрывать существование приватных объектов | Клиенту сложнее отличить «нет объекта» от «нет прав» |
| Денормализация результата | Историческая достоверность | Нужно явно документировать поведение |
| Seed при каждом старте | Удобство демо и проверки | В production нужно `SEED_ON_START=false` |

---

## 13. Направления развития

- Refresh-токены и управляемый отзыв сессий.
- Подтверждение email и восстановление пароля.
- Rate limiting и аудит административных действий.
- Хранение медиа в S3-совместимом объектном хранилище + CDN.
- Асинхронный backend и горизонтальное масштабирование.
- Экспорт результатов в CSV/PDF.
- E2E-тесты frontend (Playwright) и контрактные тесты OpenAPI.
- Интернационализация интерфейса.
- Расширенная аналитика: распределение ответов, сложность вопросов, динамика по группам.
