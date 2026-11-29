<div align="center">

<img src="../frontend/public/mascot.png" width="160" alt="Спутник — маскот платформы" />

# Спутник Самарского университета

**Платформа онлайн-курсов с текстовыми, фото- и аудиовопросами**

[![CI](https://github.com/ZlyGracz/Sputnik-Samara/actions/workflows/ci.yml/badge.svg)](https://github.com/ZlyGracz/Sputnik-Samara/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-ready-2496ED?logo=docker&logoColor=white)

[Быстрый старт](#быстрый-старт) · [Возможности](#возможности) · [Архитектура](#архитектура) · [API](#api-за-30-секунд) · [Документация](#документация)

</div>

---

## О проекте

**«Спутник Самарского университета»** — full-stack платформа для создания и прохождения онлайн-курсов. Студенты проверяют знания в интерактивных тестах, создатели курсов собирают вопросы с фотографиями и аудио, а администраторы управляют ролями и доступом пользователей.

Проект построен по принципу **API-first**: backend предоставляет документированный REST API, frontend — отдельное React SPA. Вся система поднимается локально одной командой через Docker Compose.

> В поставке уже есть демонстрационный курс **«История России»**: 10 вопросов, 3 из них с изображениями и 2 со звуком. Каждый вопрос содержит ровно 4 варианта ответа, один из которых правильный.

### Почему «Спутник»

- **Полный сценарий обучения** — от регистрации и каталога до результата и повторного прохождения.
- **Медиавопросы** — можно прикреплять фото и аудио к вопросам и обложке курса.
- **Три роли** — студент, создатель курсов и администратор с разными правами.
- **Честная статистика** — результаты фиксируются на момент завершения попытки и не меняются задним числом.
- **Готовность к запуску** — Docker, миграции, seed-данные, healthcheck, CI и тесты уже в репозитории.

---

## Возможности

| Роль | Возможности |
|---|---|
| **Студент** | Регистрация и вход по JWT · каталог опубликованных курсов · поиск по названию и описанию · прохождение с продолжением незавершённой попытки · мгновенная проверка ответа · история результатов · повторное прохождение |
| **Создатель курсов** | Личный кабинет и черновики · обложка курса · вопросы с фото и аудио · ровно 4 варианта, один правильный · управление порядком вопросов через API · публикация · статистика прохождения |
| **Администратор** | Список пользователей с поиском · фильтр по роли · выдача ролей `creator` и `admin` · блокировка и разблокировка · защита от блокировки самого себя · управление любыми курсами |

**Технические особенности**

- REST API с контрактом OpenAPI 3.0 и интерактивной документацией Swagger UI / ReDoc.
- Ролевая модель доступа (RBAC) с проверкой роли и статуса пользователя на каждом запросе.
- Изоляция данных: чужие попытки и черновики недоступны.
- Валидация медиа по сигнатуре файла (magic bytes), а не по расширению.
- Ограничения целостности на уровне PostgreSQL: внешние ключи, CHECK-ограничения, частичные уникальные индексы.
- GIN-индексы `pg_trgm` для быстрого поиска по подстроке.
- Идемпотентный seed демо-данных и автоматические миграции при старте.

### Матрица доступа

| Действие | Гость | `user` | `creator` | `admin` |
|---|:---:|:---:|:---:|:---:|
| Регистрация, вход, каталог опубликованных курсов | да | да | да | да |
| Прохождение курсов и история своих попыток | нет | да | да | да |
| Создание курсов, вопросов и загрузка медиа | нет | нет | да | да |
| Редактирование, публикация и удаление курсов | нет | нет | только свои | любые |
| Просмотр правильных ответов и статистики курса | нет | нет | только свои | любые |
| Список пользователей, смена ролей, блокировка | нет | нет | нет | да |

**Изоляция данных:**

- Пользователь видит только свои попытки; чужая попытка возвращает `404` даже для администратора.
- Черновик курса виден только автору и администратору, остальным — `404`.
- Правильный вариант ответа не отправляется студенту до ответа на конкретный вопрос.
- Смена роли и блокировка (`is_active = false`) применяются сразу, без перелогина.

---

## Стек

| Слой | Технологии |
|---|---|
| **Frontend** | React 18, TypeScript 5.6, React Router 6, Vite 6, нативный CSS |
| **Backend** | Python 3.12, FastAPI, Pydantic v2, SQLAlchemy 2, Alembic, PyJWT, bcrypt |
| **База данных** | PostgreSQL 16, `pg_trgm`, GIN-индексы, CHECK-ограничения |
| **Инфраструктура** | Docker, Docker Compose, Nginx 1.27, named volumes |
| **Тестирование и CI** | pytest, httpx, GitHub Actions |

---

## Архитектура

```mermaid
flowchart LR
    Browser["Браузер<br/>React SPA"] -->|":8080"| Nginx["Nginx<br/>статика + reverse proxy"]
    Nginx -->|"/api, /docs, /redoc"| API["FastAPI<br/>REST API :8000"]
    API --> DB[("PostgreSQL 16<br/>pg_data")]
    API --> Media[("media_data<br/>фото и аудио")]
    API -.-> Startup["Alembic + seed<br/>при старте контейнера"]
```

**Как устроен запрос:**

1. Nginx отдаёт собранное React-приложение и проксирует запросы `/api/*` в FastAPI.
2. Backend проверяет JWT, загружает пользователя из БД и применяет правила RBAC.
3. SQLAlchemy работает с PostgreSQL; метаданные медиа хранятся в таблице `media`, сами файлы — в томе `media_data`.
4. Ответ возвращается в формате JSON; ошибки имеют единый вид `{"detail": "текст"}`.

Подробнее: [архитектура](architecture.md) · [схема БД](../backend/docs/db-schema.md) · [OpenAPI-контракт](openapi.yaml).

---

## Быстрый старт

### Требования

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) с Docker Compose v2.
- Свободные порты `8080`, `8000` и `5433` (порт `5433` нужен только для доступа к БД с хоста).

Никаких локальных Python/Node.js зависимостей для запуска не требуется.

### Запуск

```bash
git clone https://github.com/ZlyGracz/Sputnik-Samara.git
cd Sputnik-Samara
docker compose up --build
```

При первом запуске Docker соберёт образы, применит миграции, создаст демо-данные и запустит сервисы.

| Что | Адрес |
|---|---|
| Сайт | http://localhost:8080 |
| Swagger UI | http://localhost:8080/docs |
| ReDoc | http://localhost:8080/redoc |
| OpenAPI JSON | http://localhost:8080/openapi.json |
| Healthcheck | http://localhost:8080/api/health |
| API напрямую | http://localhost:8000/api |
| PostgreSQL с хоста | `localhost:5433`, база `sputnik`, пользователь `sputnik`, пароль `sputnik_dev_password` |

### Остановка и сброс

```bash
# Остановить контейнеры, сохранить данные
docker compose down

# Остановить и удалить базу и загруженные медиа
docker compose down -v
```

### Настройка 

Все параметры имеют значения по умолчанию для разработки. Чтобы изменить их:

```bash
cp .env.example .env        # Linux / macOS
Copy-Item .env.example .env # Windows PowerShell
```

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `POSTGRES_DB` | `sputnik` | Имя базы данных |
| `POSTGRES_USER` | `sputnik` | Пользователь PostgreSQL |
| `POSTGRES_PASSWORD` | `sputnik_dev_password` | Пароль PostgreSQL |
| `DB_HOST_PORT` | `5433` | Порт БД на хосте |
| `JWT_SECRET` | `dev-only-change-me` | Секрет подписи JWT |
| `SEED_ON_START` | `true` | Создавать демо-данные при старте |

> Для production обязательно задайте собственные `JWT_SECRET` и `POSTGRES_PASSWORD`, отключите seed и закройте порты БД/API от внешнего мира. Подробнее — в [руководстве по развёртыванию](deployment.md#production-чек-лист).

### Локальный запуск без Docker

Нужны **Python 3.12+**, **Node.js 20+** и запущенный **PostgreSQL 16** (проще всего поднять только БД из Compose).

```bash
# 1. База данных
docker compose up -d db

# 2. Backend на порту 8000
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt

export DATABASE_URL="postgresql+psycopg://sputnik:sputnik_dev_password@localhost:5433/sputnik"
alembic upgrade head
python -m seed.run
uvicorn app.main:app --reload --port 8000

# 3. Frontend на порту 5173 (в отдельном терминале)
cd frontend
npm install
npm run dev
```

Frontend откроется на `http://localhost:5173` — этот origin заранее разрешён в `CORS_ORIGINS` на бэкенде.

---

## Демо-доступ

После первого запуска доступны тестовые учётные записи:

| Роль | Email | Пароль | Что доступно |
|---|---|---|---|
| Администратор | `admin@example.com` | `Admin123!` | Пользователи, роли, блокировки, все курсы |
| Создатель курсов | `creator@example.com` | `Creator123!` | Свои курсы, вопросы, медиа, статистика |
| Студент | `user@example.com` | `User123!` | Каталог, прохождение, история результатов |

> Это **только демонстрационные** учётные записи. Не используйте их в production и не оставляйте включённым seed на публичном стенде.

Демо-курс «История России» создан от имени `creator@example.com` и уже опубликован.

> Медиа демо-курса по умолчанию — сгенерированные PNG/WAV-заглушки. Чтобы подставить настоящие файлы, положите их в `backend/seed/assets/<ключ>.<png|jpg|wav|mp3|ogg>` (ключи: `cover`, `monument`, `satellite`, `bell`, `salvo`) и пересоздайте тома: `docker compose down -v && docker compose up --build`.

---

## API 

Полная документация с примерами для всех ролей — в [docs/api.md](api.md). Интерактивно — в Swagger UI: http://localhost:8080/docs.

### Вход и получение токена

```bash
curl -s -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"User123!"}'
```

Ответ:

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "bearer",
  "user": {
    "id": 3,
    "email": "user@example.com",
    "full_name": "Студент",
    "role": "user",
    "is_active": true,
    "created_at": "2026-11-25T12:00:00Z"
  }
}
```

Сохраните токен в переменную (нужен `jq`):

```bash
TOKEN=$(curl -s -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"User123!"}' \
  | jq -r '.access_token')
```

### Регистрация

```bash
curl -X POST http://localhost:8080/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"student@example.com","password":"Str0ngPass!","full_name":"Иван Петров"}'
```

### Профиль текущего пользователя

```bash
curl http://localhost:8080/api/auth/me \
  -H "Authorization: Bearer $TOKEN"
```

### Каталог курсов

```bash
curl http://localhost:8080/api/courses
```

Поддерживаются параметры `search`, `limit` и `offset`.

### Начать прохождение

```bash
curl -X POST http://localhost:8080/api/courses/1/attempts \
  -H "Authorization: Bearer $TOKEN"
```

### Ответить на вопрос

```bash
curl -X POST http://localhost:8080/api/attempts/1/answers \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"question_id":1,"option_id":2}'
```

### Завершить попытку

```bash
curl -X POST http://localhost:8080/api/attempts/1/finish \
  -H "Authorization: Bearer $TOKEN"
```

### История своих попыток

```bash
curl http://localhost:8080/api/attempts/my \
  -H "Authorization: Bearer $TOKEN"
```

### Загрузить и получить медиафайл

```bash
# Загрузка (в ответе придут id и относительный url вида /api/media/{uuid})
curl -X POST http://localhost:8080/api/media \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@./example.jpg"

# Публичное скачивание по UUID, без токена
curl -o downloaded.jpg http://localhost:8080/api/media/<media_id>
```

### Создать курс и добавить вопрос

```bash
# Черновик курса
curl -X POST http://localhost:8080/api/courses \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"title":"Основы Linux","description":"Команды терминала и права доступа"}'

# Вопрос с четырьмя вариантами (ровно один правильный)
curl -X POST http://localhost:8080/api/courses/2/questions \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Какая команда показывает текущую директорию?",
    "options": [
      {"text": "cd", "is_correct": false},
      {"text": "pwd", "is_correct": true},
      {"text": "ls", "is_correct": false},
      {"text": "mkdir", "is_correct": false}
    ]
  }'

# Публикация курса
curl -X PATCH http://localhost:8080/api/courses/2 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"is_published":true}'
```

### Статистика курса

```bash
# creator — свои курсы, admin — любые
curl http://localhost:8080/api/courses/1/stats \
  -H "Authorization: Bearer $TOKEN"
```

### Управление пользователями

```bash
# Список пользователей с фильтром по роли
curl "http://localhost:8080/api/users?role=user&limit=20&offset=0" \
  -H "Authorization: Bearer $ADMIN_TOKEN"

# Выдать роль creator или заблокировать аккаунт
curl -X PATCH http://localhost:8080/api/users/3 \
  -H "Authorization: Bearer $ADMIN_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"role":"creator","is_active":true}'
```

---

## Медиафайлы

- **Загрузка** — `POST /api/media`, роли `creator` и `admin`, файл передаётся в `multipart/form-data` под ключом `file`.
- **Форматы и лимиты:** JPEG, PNG, WebP — до **5 МБ**; MP3, OGG, WAV — до **10 МБ**.
- **Проверка** — по сигнатуре файла (magic bytes), а не по расширению. Неподдерживаемый тип — `415`, превышение лимита — `413`.
- **Выдача** — `GET /api/media/{media_id}` публичная, без токена (нужна для тегов `<img>` и `<audio>`), возвращает файл с корректным `Content-Type`; ссылка в API имеет вид `/api/media/{uuid}`.

---

## Структура проекта

```text
Sputnik-Samara/
├── backend/
│   ├── app/
│   │   ├── core/          # настройки, БД, JWT, RBAC, единый формат ошибок
│   │   ├── models/        # SQLAlchemy-модели: users, courses, questions, attempts, media
│   │   ├── routers/       # auth, users, courses, questions, attempts
│   │   ├── media/         # загрузка, magic-byte валидация и выдача файлов
│   │   ├── main.py        # сборка FastAPI-приложения
│   │   └── schemas.py     # Pydantic-схемы API
│   ├── migrations/        # Alembic-миграции
│   ├── seed/              # демо-пользователи, курс и медиа-заглушки
│   ├── tests/             # интеграционные тесты на реальном PostgreSQL
│   ├── docs/              # схема БД и справочные SQL-запросы
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── api/           # типизированный клиент REST API
│   │   ├── components/    # Layout, ProtectedRoute, Mascot
│   │   ├── context/       # AuthContext
│   │   └── pages/         # каталог, прохождение, кабинет создателя, админка
│   ├── public/            # статические ресурсы и маскот
│   ├── nginx.conf         # SPA + проксирование API
│   └── Dockerfile
├── docs/                  # OpenAPI, schema.sql и эта документация
├── docker-compose.yml
├── .env.example
└── .github/workflows/ci.yml
```

---

## Тестирование и CI

Backend-тесты — интеграционные: они поднимают схему через Alembic и работают с настоящим PostgreSQL.

```bash
# 1. Поднять только базу
docker compose up -d db

# 2. Один раз создать тестовую базу
docker compose exec db createdb -U sputnik sputnik_test

# 3. Установить зависимости и запустить тесты
cd backend
pip install -r requirements-dev.txt
pytest
```

По умолчанию тесты используют:

```text
postgresql+psycopg://sputnik:sputnik_dev_password@localhost:5433/sputnik_test
```

Переопределить можно через `TEST_DATABASE_URL`.

Проверка frontend:

```bash
cd frontend
npm ci
npm run build
```

GitHub Actions (`.github/workflows/ci.yml`) выполняет три задачи:

1. **Backend check** — синтаксис Python и проверка magic-byte валидатора.
2. **Frontend build** — сборка TypeScript + Vite.
3. **Docker Compose smoke test** — запуск всех сервисов и проверка `/api/health` через Nginx.

---

## Документация

| Документ | О чём |
|---|---|
| [README.md](README.md) | Обзор проекта, быстрый старт, демо-доступ |
| [architecture.md](architecture.md) | Архитектура, компоненты, RBAC, потоки данных, решения |
| [api.md](api.md) | Справочник API и примеры запросов для всех ролей |
| [deployment.md](deployment.md) | Docker, окружение, миграции, тесты, production-чек-лист |
| [user-guide.md](user-guide.md) | Пользовательские сценарии для студента, создателя и админа |
| [openapi.yaml](openapi.yaml) | Машиночитаемый контракт OpenAPI 3.0 |
| [schema.sql](schema.sql) | Справочный SQL-дамп схемы |
| [backend/docs/db-schema.md](../backend/docs/db-schema.md) | Подробная схема БД, ограничения и индексы |
| [backend/docs/db-queries.sql](../backend/docs/db-queries.sql) | SQL-запросы результатов и статистики |

---

## Безопасность

- **Пароли** хранятся только в виде bcrypt-хэша; в API никогда не возвращаются.
- **JWT** живёт 24 часа. Роль и признак активности читаются из БД на каждом запросе, поэтому выдача роли или блокировка действуют сразу, без перелогина.
- **RBAC** реализован на уровне зависимостей FastAPI; frontend скрывает недоступные разделы, но окончательное решение всегда за backend.
- **Изоляция данных**: чужая попытка возвращает `404`, чужой черновик — `404`, попытка изменить чужой опубликованный курс — `403`.
- **Медиа**: тип определяется по первым байтам файла; изображения — до 5 МБ, аудио — до 10 МБ; путь на диске строится по UUID, обход каталога исключён.
- **Публичная выдача медиа** сделана намеренно: теги `<img>` и `<audio>` не передают `Authorization`. Защита — непредсказуемый UUID.
- **Демо-секреты** (`JWT_SECRET`, пароль БД, тестовые аккаунты) предназначены только для локальной разработки.

---

## Известные ограничения

- Нет подтверждения email, восстановления пароля и refresh-токенов.
- Нет отзыва JWT по списку: блокировка пользователя действует через проверку `is_active` в БД.
- Медиа хранится на локальном Docker-томе, без S3/CDN.
- Нет rate limiting и отдельного аудита действий администратора.
- Frontend покрыт сборкой и типами, но без end-to-end тестов.
- Курс нельзя опубликовать без вопросов; после публикации его можно отредактировать, при этом результаты уже завершённых попыток не пересчитываются.

---

<div align="center">

Сделано для студентов Самарского университета.

**Готов к запуску?** `docker compose up --build`

</div>
