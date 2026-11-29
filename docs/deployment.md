# Развёртывание и разработка

Практическое руководство: локальный запуск, Docker, переменные окружения, миграции, seed, тесты, CI, production-чек-лист и диагностика проблем.

- [Требования](#требования)
- [Быстрый запуск в Docker](#быстрый-запуск-в-docker)
- [Что происходит при старте](#что-происходит-при-старте)
- [Конфигурация](#конфигурация)
- [Локальная разработка](#локальная-разработка)
- [База данных и миграции](#база-данных-и-миграции)
- [Демо-данные (seed)](#демо-данные-seed)
- [Тесты](#тесты)
- [CI](#ci)
- [Production-чек-лист](#production-чек-лист)
- [Резервное копирование](#резервное-копирование)
- [Обновление](#обновление)
- [Диагностика](#диагностика)

---

## Требования

### Для запуска в Docker

- Docker Engine 24+ или Docker Desktop с Docker Compose v2.
- Свободные порты:
  - `8080` — сайт;
  - `8000` — API напрямую (можно не публиковать);
  - `5433` — PostgreSQL с хоста (можно изменить через `DB_HOST_PORT`).
- Около 1–2 ГБ свободного места под образы и данные.

### Для локальной разработки без Docker

- Python 3.12;
- Node.js 20+ и npm;
- PostgreSQL 16 (или контейнер `db` из compose);
- `pg_trgm` — расширение создаётся миграцией; в Docker-образе PostgreSQL пользователь имеет на это права.

---

## Быстрый запуск в Docker

```bash
git clone https://github.com/ZlyGracz/Sputnik-Samara.git
cd Sputnik-Samara
docker compose up --build
```

Фоновый режим:

```bash
docker compose up --build -d
docker compose ps
```

После запуска:

| Сервис | Адрес |
|---|---|
| Сайт | http://localhost:8080 |
| Swagger UI | http://localhost:8080/docs |
| ReDoc | http://localhost:8080/redoc |
| OpenAPI JSON | http://localhost:8080/openapi.json |
| API напрямую | http://localhost:8000/api |
| Healthcheck | http://localhost:8080/api/health |
| PostgreSQL | `localhost:5433`, БД `sputnik`, пользователь `sputnik` |

Остановка:

```bash
# Сохранить данные
docker compose down

# Удалить контейнеры, базу и загруженные медиа
docker compose down -v
```

---

## Что происходит при старте

```text
docker compose up --build
│
├── db (postgres:16-alpine)
│   └── healthcheck: pg_isready
│
├── backend (python:3.12-slim)
│   ├── ждёт healthy db
│   ├── alembic upgrade head
│   ├── python -m seed.run
│   └── uvicorn app.main:app --host 0.0.0.0 --port 8000
│       └── healthcheck: GET /api/health
│
└── frontend (node:20-alpine → nginx:1.27-alpine)
    ├── ждёт healthy backend
    ├── npm run build
    └── nginx :80 → хост :8080
```

Особенности:

- Миграции и seed выполняются **при каждом старте** backend, но seed идемпотентен.
- Если `SEED_ON_START=false`, seed пропускается.
- Nginx проксирует `/api/*`, `/docs`, `/redoc`, `/openapi.json` в backend.
- SPA отдаётся с fallback на `index.html`.
- `client_max_body_size 12m` в Nginx оставляет запас под аудио до 10 МБ.

---

## Конфигурация

Файл `.env` **не обязателен**: в `docker-compose.yml` у всех переменных есть значения по умолчанию.

```bash
cp .env.example .env        # Linux / macOS
Copy-Item .env.example .env # Windows PowerShell
```

### Переменные Docker Compose

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `POSTGRES_DB` | `sputnik` | Имя базы |
| `POSTGRES_USER` | `sputnik` | Пользователь БД |
| `POSTGRES_PASSWORD` | `sputnik_dev_password` | Пароль БД |
| `DB_HOST_PORT` | `5433` | Порт БД на хосте |
| `JWT_SECRET` | `dev-only-change-me` | Секрет подписи JWT |
| `SEED_ON_START` | `true` | Создавать демо-данные |

> Пароль БД не должен содержать спецсимволов, ломающих URL подключения, если вы не экранируете их вручную.

### Переменные backend

Backend читает настройки через `pydantic-settings` (`backend/app/core/config.py`).

| Переменная | По умолчанию | Назначение |
|---|---|---|
| `DATABASE_URL` | `postgresql+psycopg://sputnik:sputnik_dev_password@localhost:5432/sputnik` | Строка подключения SQLAlchemy |
| `JWT_SECRET` | `dev-only-change-me` | Секрет HS256 |
| `JWT_ALGORITHM` | `HS256` | Алгоритм подписи |
| `JWT_EXPIRE_MINUTES` | `1440` | Срок жизни токена (24 часа) |
| `MEDIA_DIR` | `./media` | Каталог бинарных файлов |
| `CORS_ORIGINS` | `http://localhost:5173,http://localhost:8080` | Разрешённые origins через запятую |
| `SEED_ON_START` | `true` | Флаг для `python -m seed.run` |

В Docker Compose переменные `DATABASE_URL`, `MEDIA_DIR`, `CORS_ORIGINS` и `SEED_ON_START` задаются явно. Если нужен другой домен frontend, измените `CORS_ORIGINS` в `docker-compose.yml` (сейчас там `localhost:8080,localhost:5173`).

---

## Локальная разработка

### 1. Поднять PostgreSQL

```bash
docker compose up -d db
```

База будет доступна на `localhost:5433`.

### 2. Backend

```bash
cd backend
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# Linux / macOS
source .venv/bin/activate

pip install -r requirements-dev.txt
```

Укажите подключение к контейнерной БД (порт `5433`, а не `5432`):

```powershell
# Windows PowerShell
$env:DATABASE_URL = "postgresql+psycopg://sputnik:sputnik_dev_password@localhost:5433/sputnik"
```

```bash
# Linux / macOS
export DATABASE_URL="postgresql+psycopg://sputnik:sputnik_dev_password@localhost:5433/sputnik"
```

Примените миграции и демо-данные:

```bash
alembic upgrade head
python -m seed.run
```

Запустите API с автоперезагрузкой:

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Swagger: http://localhost:8000/docs

### 3. Frontend

```bash
cd frontend
npm ci
npm run dev
```

Vite поднимется на http://localhost:5173 и проксирует `/api` на `http://localhost:8000`.

Другой адрес backend:

```powershell
$env:VITE_API_TARGET = "http://localhost:8000"
npm run dev
```

### 4. Mock-сервер по OpenAPI

Для работы над frontend без backend:

```bash
cd frontend
npm run mock
```

Во втором терминале:

```powershell
$env:VITE_API_TARGET = "http://127.0.0.1:4010"
npm run dev
```

Prism поднимает mock на порту `4010`. Это удобно для проверки контракта, но mock не реализует реальную бизнес-логику.

---

## База данных и миграции

Схема управляется Alembic. Модели — источник истины для autogenerate, миграции — для применения изменений.

### Применить миграции

```bash
cd backend
alembic upgrade head
```

В Docker это происходит автоматически при старте backend.

### Создать миграцию

```bash
cd backend
alembic revision --autogenerate -m "add something"
alembic upgrade head
```

### Проверить расхождение моделей и миграций

```bash
alembic check
```

### Откатить последнюю миграцию

```bash
alembic downgrade -1
```

### Подключиться к БД

```bash
docker compose exec db psql -U sputnik -d sputnik
```

С хоста: `localhost:5433`, база `sputnik`, пользователь `sputnik`, пароль из `.env` (по умолчанию `sputnik_dev_password`).

### Создать тестовую БД

```bash
docker compose exec db createdb -U sputnik sputnik_test
```

### Особенности схемы

- При миграции создаётся расширение `pg_trgm` — оно нужно для GIN-индексов поиска.
- Уникальность email — индекс по `lower(email)`.
- У вопроса не более одного правильного варианта — частичный уникальный индекс.
- Порядок вопросов — `DEFERRABLE INITIALLY DEFERRED`, чтобы менять позиции в одной транзакции.
- Подробности: [backend/docs/db-schema.md](../backend/docs/db-schema.md).

---

## Демо-данные (seed)

Seed запускается командой:

```bash
cd backend
python -m seed.run
```

В Docker — автоматически при старте backend, если `SEED_ON_START=true`.

### Что создаётся

| Email | Пароль | Роль |
|---|---|---|
| `admin@example.com` | `Admin123!` | `admin` |
| `creator@example.com` | `Creator123!` | `creator` |
| `user@example.com` | `User123!` | `user` |

Демо-курс **«История России»**:

- автор — `creator@example.com`;
- опубликован;
- 10 вопросов, у каждого 4 варианта;
- 3 вопроса с изображениями;
- 2 вопроса со звуком.

### Идемпотентность

- Пользователи ищутся по email и не дублируются.
- Медиа получают детерминированные UUID через `uuid5` и вставляются с `ON CONFLICT DO NOTHING`.
- Курс проверяется по паре «автор + название».
- Повторный запуск не меняет существующие данные.

### Свои медиа для демо

Seed генерирует PNG/WAV-заглушки, если нет настоящих файлов. Чтобы заменить:

1. Положите файл в `backend/seed/assets/<ключ>.<png|jpg|jpeg|wav|mp3|ogg>`.
2. Ключи: `cover`, `monument`, `satellite`, `bell`, `salvo`.
3. Пересоздайте базу или обновите файл в томе `media_data` и строку в `media`.

Проще всего для чистой демонстрации:

```bash
docker compose down -v
docker compose up --build
```

### Отключить seed

```env
SEED_ON_START=false
```

или:

```bash
docker compose exec -e SEED_ON_START=false backend python -m seed.run
```

> В production seed лучше отключить: демо-аккаунты с известными паролями не должны существовать на публичном стенде.

---

## Тесты

Backend-тесты интеграционные: поднимают схему через Alembic и работают с реальным PostgreSQL.

### Подготовка

```bash
docker compose up -d db
docker compose exec db createdb -U sputnik sputnik_test
```

### Запуск

```bash
cd backend
pip install -r requirements-dev.txt
pytest
```

По умолчанию используется:

```text
postgresql+psycopg://sputnik:sputnik_dev_password@localhost:5433/sputnik_test
```

Переопределение:

```powershell
$env:TEST_DATABASE_URL = "postgresql+psycopg://sputnik:sputnik_dev_password@localhost:5433/sputnik_test"
pytest
```

```bash
export TEST_DATABASE_URL="postgresql+psycopg://sputnik:sputnik_dev_password@localhost:5433/sputnik_test"
pytest
```

> Тесты очищают таблицы `users`, `media`, `courses`, `questions`, `answer_options`, `attempts`, `attempt_answers`. **Не запускайте их против рабочей базы.**

### Что покрыто

- регистрация, вход, `/auth/me`, уникальность email;
- админские роли, блокировка, запрет менять себя;
- видимость опубликованных курсов и черновиков;
- публикация только с вопросами;
- валидация вопросов, медиа и позиций;
- полный сценарий попытки, изоляция, повторный ответ, идемпотентное завершение;
- статистика;
- сохранение ответов студентов при `PUT` вопроса;
- единый строковый формат ошибок.

### Frontend

```bash
cd frontend
npm ci
npm run build
```

`npm run build` включает `tsc --noEmit`, поэтому проверяет типы.

---

## CI

GitHub Actions: `.github/workflows/ci.yml`.

| Job | Что делает |
|---|---|
| **Backend check** | Устанавливает зависимости, проверяет синтаксис `app`, `migrations`, `seed`, тестирует magic-byte валидатор |
| **Frontend build** | `npm ci` (или `npm install`) и `npm run build` |
| **Docker Compose smoke test** | `docker compose config -q`, `docker compose up -d --build`, ожидание `/api/health` через Nginx |

Smoke test завершается ошибкой, если healthcheck не прошёл за 60 секунд, и печатает логи контейнеров.

---

## Production-чек-лист

### Обязательно

- [ ] Задать сильный `JWT_SECRET` (не `dev-only-change-me`).
- [ ] Задать сильный `POSTGRES_PASSWORD`.
- [ ] Отключить seed: `SEED_ON_START=false`.
- [ ] Удалить или сменить пароли демо-аккаунтов, если база уже создана.
- [ ] Не публиковать порты `8000` и `5433` наружу.
- [ ] Поставить TLS-терминацию перед Nginx (HTTPS).
- [ ] Указать реальный домен в `CORS_ORIGINS`.
- [ ] Проверить, что `pg_trgm` доступен в целевой PostgreSQL.
- [ ] Сделать резервную копию перед первой миграцией.

### Инфраструктура

- [ ] Ограничить ресурсы контейнеров (CPU/память).
- [ ] Настроить сбор логов и мониторинг `/api/health`.
- [ ] Настроить резервное копирование `pg_data` и `media_data`.
- [ ] Ограничить размер и срок хранения загружаемых файлов.
- [ ] Добавить rate limiting на `/api/auth/login` и `/api/auth/register`.
- [ ] Настроить алерты на `5xx`, `503` и ошибки миграций.
- [ ] Зафиксировать версии базовых образов и обновлять их планово.
- [ ] Проверить, что Nginx `client_max_body_size` не меньше лимитов медиа.

### Масштабирование

Текущая схема рассчитана на один backend и локальный том:

- медиа лежит на `media_data`, поэтому несколько backend-реплик не увидят файлы друг друга без общего хранилища;
- для горизонтального масштабирования вынесите медиа в S3-совместимое хранилище и CDN;
- PostgreSQL можно заменить на managed-сервис, сохранив `DATABASE_URL`;
- при росте нагрузки рассмотрите асинхронный backend, пул воркеров и кэширование каталога.

### Безопасность

- [ ] Не коммитить `.env` с секретами.
- [ ] Использовать разные секреты для dev/stage/prod.
- [ ] Ограничить доступ к `/docs` и `/redoc`, если API не публичный.
- [ ] Проверить, что публичные медиа не содержат конфиденциальных данных.
- [ ] Включить аудит административных действий на уровне инфраструктуры.

---

## Резервное копирование

### PostgreSQL

```bash
# Дамп в кастомном формате
docker compose exec -T db pg_dump -U sputnik -d sputnik -Fc > sputnik.dump

# Восстановление
docker compose exec -T db pg_restore -U sputnik -d sputnik --clean --if-exists < sputnik.dump
```

### Медиа

Том называется `sputnik_media_data` (имя проекта `sputnik` + имя тома `media_data`).

```bash
docker run --rm \
  -v sputnik_media_data:/data \
  -v "$(pwd)":/backup \
  alpine tar czf /backup/media.tar.gz -C /data .
```

Windows PowerShell:

```powershell
docker run --rm `
  -v sputnik_media_data:/data `
  -v "${PWD}:/backup" `
  alpine tar czf /backup/media.tar.gz -C /data .
```

Восстановление:

```bash
docker run --rm \
  -v sputnik_media_data:/data \
  -v "$(pwd)":/backup \
  alpine sh -c "cd /data && tar xzf /backup/media.tar.gz"
```

> Медиа и БД нужно резервировать согласованно: строка `media` ссылается на файл в томе. Если файл потерян, `GET /api/media/{id}` вернёт `404`.

---

## Обновление

```bash
git pull
docker compose up --build -d
```

Backend при старте применит новые миграции и (если включён) seed.

Рекомендуемый порядок для production:

1. Сделать backup БД и медиа.
2. Собрать новые образы.
3. Применить миграции.
4. Запустить новый backend.
5. Проверить `/api/health` и ключевые сценарии.
6. При необходимости откатить миграции и образ.

Полная пересборка без кэша:

```bash
docker compose build --no-cache
docker compose up -d
```

---

## Диагностика

### Контейнеры не стартуют

```bash
docker compose ps
docker compose logs -f db
docker compose logs -f backend
docker compose logs -f frontend
```

Типичные причины:

| Симптом | Причина | Решение |
|---|---|---|
| `port is already allocated` | Занят `8080`, `8000` или `5433` | Освободить порт или изменить маппинг |
| backend unhealthy | БД не готова, миграция упала, неверный пароль | Смотреть `docker compose logs backend` |
| `password authentication failed` | Старый том с другими креденшелами | `docker compose down -v` для dev или обновить пароль |
| `relation ... does not exist` | Миграции не применились | `docker compose exec backend alembic upgrade head` |
| `extension "pg_trgm" is not available` | Нет прав или расширения в managed PostgreSQL | Включить расширение на стороне БД |
| frontend 404 на внутреннем маршруте | Nginx не отдаёт `index.html` | Проверить `try_files $uri /index.html` |
| CORS-ошибка | Origin не в `CORS_ORIGINS` | Добавить домен и перезапустить backend |

### API отвечает 502/504

Nginx не может достучаться до backend:

```bash
docker compose ps
docker compose logs backend
docker compose exec frontend wget -qO- http://backend:8000/api/health
```

### Загрузка файла возвращает 413

- Проверьте лимит backend: изображение 5 МБ, аудио 10 МБ.
- Проверьте `client_max_body_size` в `frontend/nginx.conf` (сейчас `12m`).
- При запросе напрямую на `:8000` Nginx не участвует.

### Загрузка файла возвращает 415

Тип определяется по magic bytes. Переименование `.txt` в `.png` не поможет. Допустимы JPEG, PNG, WebP, MP3, OGG, WAV.

### Медиа не отображается

- Проверьте, что файл существует в томе `media_data`.
- Проверьте строку в таблице `media` (`storage_path`).
- Если файл заменили вручную под тем же UUID, браузер может держать старую версию из-за `immutable`-кэша. Загрузите файл заново или очистите кэш.

### Тесты падают с ошибкой подключения

```bash
docker compose up -d db
docker compose exec db createdb -U sputnik sputnik_test
```

Убедитесь, что `TEST_DATABASE_URL` указывает на `localhost:5433`, а не `5432`.

### Сброс локального окружения

```bash
docker compose down -v
docker compose up --build
```

Команда удаляет базу и медиа. Используйте только в development.

### Полезные команды

```bash
# Перезапустить только backend
docker compose restart backend

# Выполнить команду внутри backend
docker compose exec backend sh

# Применить миграции вручную
docker compose exec backend alembic upgrade head

# Запустить seed вручную
docker compose exec backend python -m seed.run

# Проверить health
curl -i http://localhost:8080/api/health
```
