# API

REST API «Спутника» — основной интерфейс между frontend и backend. Контракт описан в [openapi.yaml](openapi.yaml) (OpenAPI 3.0.3).

- [Базовые адреса](#базовые-адреса)
- [Соглашения](#соглашения)
- [Аутентификация](#аутентификация)
- [Сводка эндпоинтов](#сводка-эндпоинтов)
- [Пользователи](#пользователи)
- [Курсы](#курсы)
- [Вопросы](#вопросы)
- [Медиа](#медиа)
- [Прохождение курса](#прохождение-курса)
- [Статистика](#статистика)
- [Ошибки](#ошибки)
- [Примеры для PowerShell](#примеры-для-powershell)

---

## Базовые адреса

| Окружение | Base URL | Примечание |
|---|---|---|
| Через Nginx (Docker) | `http://localhost:8080` | Рекомендуется: SPA и API на одном origin |
| Backend напрямую | `http://localhost:8000` | Удобно для отладки |
| Swagger UI | `http://localhost:8080/docs` | Интерактивная документация |
| ReDoc | `http://localhost:8080/redoc` | Альтернативный просмотр |
| OpenAPI JSON | `http://localhost:8080/openapi.json` | Машиночитаемый контракт |

Все пути ниже указаны относительно base URL и начинаются с `/api`.

---

## Соглашения

| Параметр | Правило |
|---|---|
| Формат тела | JSON (UTF-8), кроме загрузки файлов — `multipart/form-data` |
| Авторизация | `Authorization: Bearer <access_token>` |
| Срок жизни JWT | 24 часа |
| Идентификаторы сущностей | Целые числа |
| Идентификаторы медиа | UUID |
| Даты | ISO 8601, UTC, например `2026-11-25T12:00:00Z` |
| Пагинация | `limit` (1–100, по умолчанию 20) и `offset` (от 0) |
| Ответ-страница | `{"items": [...], "total": N, "limit": 20, "offset": 0}` |
| Ошибка | `{"detail": "текст на русском"}` |
| Регистр email | Не важен: email приводится к нижнему регистру |

Публичные эндпоинты (без токена): `GET /api/health`, `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/courses`, `GET /api/courses/{id}`, `GET /api/media/{id}`.

---

## Аутентификация

### Регистрация

```http
POST /api/auth/register
Content-Type: application/json
```

```json
{
  "email": "student@example.com",
  "password": "Str0ngPass!",
  "full_name": "Иван Петров"
}
```

Правила:

- `email` — валидный email, максимум 255 символов;
- `password` — от 8 до 72 символов;
- `full_name` — от 2 до 120 символов.

Ответ `201 Created`:

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs...",
  "token_type": "bearer",
  "user": {
    "id": 4,
    "email": "student@example.com",
    "full_name": "Иван Петров",
    "role": "user",
    "is_active": true,
    "created_at": "2026-11-25T12:00:00Z"
  }
}
```

> Самостоятельная регистрация **всегда** создаёт пользователя с ролью `user`. Поле `role` в теле запроса игнорируется. Повысить роль может только администратор.

Ошибки:

- `409` — пользователь с таким email уже существует (регистр не важен);
- `422` — ошибка валидации.

### Вход

```http
POST /api/auth/login
Content-Type: application/json
```

```json
{
  "email": "user@example.com",
  "password": "User123!"
}
```

Ответ `200 OK` — такой же, как у регистрации.

Ошибки:

- `401` — неверный email или пароль;
- `403` — пользователь заблокирован;
- `422` — ошибка валидации.

### Текущий пользователь

```http
GET /api/auth/me
Authorization: Bearer <token>
```

Ответ `200 OK`:

```json
{
  "id": 3,
  "email": "user@example.com",
  "full_name": "Студент",
  "role": "user",
  "is_active": true,
  "created_at": "2026-11-25T12:00:00Z"
}
```

Токен можно получить и сохранить так:

```bash
TOKEN=$(curl -s -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"user@example.com","password":"User123!"}' \
  | jq -r '.access_token')
```

---

## Сводка эндпоинтов

| Метод | Путь | Доступ | Назначение |
|---|---|---|---|
| `GET` | `/api/health` | Публичный | Проверка API и подключения к БД |
| `POST` | `/api/auth/register` | Публичный | Регистрация |
| `POST` | `/api/auth/login` | Публичный | Вход |
| `GET` | `/api/auth/me` | Авторизованные | Текущий пользователь |
| `GET` | `/api/users` | `admin` | Список пользователей |
| `GET` | `/api/users/{user_id}` | `admin` | Пользователь по id |
| `PATCH` | `/api/users/{user_id}` | `admin` | Роль или блокировка |
| `GET` | `/api/courses` | Публичный | Каталог опубликованных курсов |
| `POST` | `/api/courses` | `creator`, `admin` | Создать курс |
| `GET` | `/api/courses/my` | `creator`, `admin` | Свои курсы, включая черновики |
| `GET` | `/api/courses/{course_id}` | Публичный / владелец | Курс по id |
| `PATCH` | `/api/courses/{course_id}` | Владелец, `admin` | Изменить курс |
| `DELETE` | `/api/courses/{course_id}` | Владелец, `admin` | Удалить курс |
| `GET` | `/api/courses/{course_id}/questions` | Владелец, `admin` | Вопросы с правильными ответами |
| `POST` | `/api/courses/{course_id}/questions` | Владелец, `admin` | Добавить вопрос |
| `PUT` | `/api/questions/{question_id}` | Владелец, `admin` | Заменить вопрос целиком |
| `DELETE` | `/api/questions/{question_id}` | Владелец, `admin` | Удалить вопрос |
| `GET` | `/api/courses/{course_id}/stats` | Владелец, `admin` | Статистика курса |
| `POST` | `/api/courses/{course_id}/attempts` | Авторизованные | Начать или продолжить прохождение |
| `GET` | `/api/attempts/my` | Авторизованные | История своих попыток |
| `GET` | `/api/attempts/{attempt_id}` | Владелец попытки | Попытка с вопросами |
| `POST` | `/api/attempts/{attempt_id}/answers` | Владелец попытки | Ответить на вопрос |
| `POST` | `/api/attempts/{attempt_id}/finish` | Владелец попытки | Завершить попытку |
| `POST` | `/api/media` | `creator`, `admin` | Загрузить фото или аудио |
| `GET` | `/api/media/{media_id}` | Публичный | Получить файл |

---

## Пользователи

### Список пользователей

```http
GET /api/users?search=иван&role=creator&limit=20&offset=0
Authorization: Bearer <admin_token>
```

| Параметр | Тип | Описание |
|---|---|---|
| `search` | string | Подстрока в email или имени, без учёта регистра |
| `role` | `user` \| `creator` \| `admin` | Фильтр по роли |
| `limit` | int | 1–100, по умолчанию 20 |
| `offset` | int | Пропустить N записей |

Ответ:

```json
{
  "items": [
    {
      "id": 2,
      "email": "creator@example.com",
      "full_name": "Создатель курсов",
      "role": "creator",
      "is_active": true,
      "created_at": "2026-11-25T12:00:00Z"
    }
  ],
  "total": 1,
  "limit": 20,
  "offset": 0
}
```

Символы `%` и `_` в поиске экранируются и не работают как wildcard.

### Пользователь по id

```http
GET /api/users/2
Authorization: Bearer <admin_token>
```

### Выдать роль или заблокировать

```http
PATCH /api/users/2
Authorization: Bearer <admin_token>
Content-Type: application/json
```

```json
{"role": "creator"}
```

```json
{"is_active": false}
```

```json
{"role": "admin", "is_active": true}
```

Правила:

- нужно передать хотя бы одно непустое поле; `{}` или `{"role": null, "is_active": null}` дают `422`;
- администратор не может сменить собственную роль или заблокировать себя — `409`;
- изменения действуют сразу, без перелогина пользователя;
- заблокированный пользователь получает `401` на защищённых запросах и `403` при попытке входа.

---

## Курсы

### Каталог

```http
GET /api/courses?search=история&limit=12&offset=0
```

Публичный эндпоинт. Возвращает только опубликованные курсы, новые первыми.

| Параметр | Тип | Описание |
|---|---|---|
| `search` | string | Поиск по названию и описанию |
| `limit` | int | 1–100, по умолчанию 20 |
| `offset` | int | Пропустить N записей |

Ответ:

```json
{
  "items": [
    {
      "id": 1,
      "title": "История России",
      "description": "Демо-курс: 10 вопросов о ключевых событиях...",
      "cover_media_id": "5d0b6f6e-6c1a-4c55-9d0e-5a1f4b7e0a11",
      "cover_url": "/api/media/5d0b6f6e-6c1a-4c55-9d0e-5a1f4b7e0a11",
      "is_published": true,
      "author": {"id": 2, "full_name": "Создатель курсов"},
      "questions_count": 10,
      "created_at": "2026-11-25T12:00:00Z",
      "updated_at": "2026-11-25T12:00:00Z"
    }
  ],
  "total": 1,
  "limit": 12,
  "offset": 0
}
```

### Создать курс

```http
POST /api/courses
Authorization: Bearer <creator_token>
Content-Type: application/json
```

```json
{
  "title": "История России",
  "description": "Ключевые события и личности",
  "cover_media_id": null
}
```

Обязательно только `title` (3–200 символов). Курс создаётся **неопубликованным**, автор — текущий пользователь.

### Мои курсы

```http
GET /api/courses/my?limit=20&offset=0
Authorization: Bearer <creator_token>
```

Возвращает курсы текущего автора, включая черновики.

### Курс по id

```http
GET /api/courses/1
```

- опубликованный курс виден всем, токен не обязателен;
- черновик виден только автору и `admin`;
- остальным — `404`.

### Изменить курс

```http
PATCH /api/courses/1
Authorization: Bearer <creator_token>
Content-Type: application/json
```

```json
{
  "title": "История России: расширенный курс",
  "description": "Новое описание",
  "cover_media_id": "3f2b8c1e-9d4a-4c55-8a1e-2b7f6c0d9e11",
  "is_published": true
}
```

Правила:

- нужно передать хотя бы одно поле;
- `title`, `description`, `is_published` не могут быть `null`;
- `cover_media_id: null` убирает обложку;
- обложка должна быть изображением, иначе `422`;
- нельзя опубликовать курс без вопросов — `409`;
- чужой опубликованный курс — `403`, чужой черновик — `404`.

### Удалить курс

```http
DELETE /api/courses/1
Authorization: Bearer <creator_token>
```

Ответ `204 No Content`. Каскадно удаляются вопросы, варианты, попытки и ответы.

---

## Вопросы

### Вопросы курса

```http
GET /api/courses/1/questions
Authorization: Bearer <creator_token>
```

Доступно владельцу курса и `admin`. Возвращает вопросы по порядку **вместе с правильными ответами**. Студент получает вопросы только через попытку.

### Добавить вопрос

```http
POST /api/courses/1/questions
Authorization: Bearer <creator_token>
Content-Type: application/json
```

```json
{
  "text": "Кто крестил Русь в 988 году?",
  "image_media_id": null,
  "audio_media_id": null,
  "position": 1,
  "options": [
    {"text": "Ярослав Мудрый", "is_correct": false},
    {"text": "Владимир Святославич", "is_correct": true},
    {"text": "Олег Вещий", "is_correct": false},
    {"text": "Александр Невский", "is_correct": false}
  ]
}
```

Правила:

- `text` — 1–1000 символов;
- `options` — **ровно 4** варианта;
- **ровно один** вариант с `is_correct: true`;
- текст варианта — 1–300 символов;
- `image_media_id` должен ссылаться на изображение, `audio_media_id` — на аудио;
- `position` необязателен: без него вопрос добавляется в конец;
- после вставки позиции пересчитываются без пропусков (`1..n`).

### Заменить вопрос

```http
PUT /api/questions/11
Authorization: Bearer <creator_token>
Content-Type: application/json
```

Тело — такое же, как при создании. Заменяются текст, медиа и все 4 варианта; при указании `position` меняется и порядок вопроса. Варианты обновляются **на месте** по позиции, поэтому идентификаторы сохраняются, а ответы студентов не удаляются каскадом.

### Удалить вопрос

```http
DELETE /api/questions/11
Authorization: Bearer <creator_token>
```

Ответ `204 No Content`. Оставшиеся вопросы перенумеровываются.

---

## Медиа

### Загрузить файл

```http
POST /api/media
Authorization: Bearer <creator_token>
Content-Type: multipart/form-data
```

```bash
curl -X POST http://localhost:8080/api/media \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@cover.png"
```

Ответ `201 Created`:

```json
{
  "id": "3f2b8c1e-9d4a-4c55-8a1e-2b7f6c0d9e11",
  "kind": "image",
  "content_type": "image/png",
  "size_bytes": 245760,
  "url": "/api/media/3f2b8c1e-9d4a-4c55-8a1e-2b7f6c0d9e11"
}
```

Ограничения:

| Тип | Форматы | Максимум |
|---|---|---|
| Изображение | JPEG, PNG, WebP | 5 МБ |
| Аудио | MP3, OGG, WAV | 10 МБ |

Тип определяется по первым байтам файла, а не по расширению. Неподдерживаемый файл — `415`, превышение размера — `413`.

### Получить файл

```http
GET /api/media/3f2b8c1e-9d4a-4c55-8a1e-2b7f6c0d9e11
```

Публичный эндпоинт. Возвращает бинарный файл с `Cache-Control: public, max-age=31536000, immutable`. Это сделано для работы `<img>` и `<audio>`, которые не передают `Authorization`. Защита — непредсказуемый UUID.

---

## Прохождение курса

### Начать или продолжить

```http
POST /api/courses/1/attempts
Authorization: Bearer <user_token>
```

Ответ `201 Created`:

```json
{
  "id": 7,
  "course_id": 1,
  "course_title": "История России",
  "status": "in_progress",
  "started_at": "2026-11-25T12:00:00Z",
  "finished_at": null,
  "total_questions": 10,
  "answered_count": 0,
  "score": null,
  "percent": null,
  "questions": [
    {
      "id": 1,
      "position": 1,
      "text": "Кто крестил Русь в 988 году?",
      "image_url": null,
      "audio_url": null,
      "options": [
        {"id": 1, "text": "Ярослав Мудрый"},
        {"id": 2, "text": "Владимир Святославич"},
        {"id": 3, "text": "Олег Вещий"},
        {"id": 4, "text": "Александр Невский"}
      ],
      "selected_option_id": null,
      "is_correct": null,
      "correct_option_id": null
    }
  ]
}
```

Особенности:

- курс должен быть опубликован, иначе `404` (даже владельцу);
- если у пользователя уже есть незавершённая попытка по этому курсу, возвращается она — прогресс не теряется;
- правильные ответы скрыты до ответа на конкретный вопрос;
- пустой курс (без вопросов) — `409`.

### История попыток

```http
GET /api/attempts/my?course_id=1&limit=20&offset=0
Authorization: Bearer <user_token>
```

Возвращает только попытки текущего пользователя, новые первыми. `course_id` необязателен.

### Попытка по id

```http
GET /api/attempts/7
Authorization: Bearer <user_token>
```

Чужая попытка — `404` (включая администратора: он видит только свои попытки).

### Ответить на вопрос

```http
POST /api/attempts/7/answers
Authorization: Bearer <user_token>
Content-Type: application/json
```

```json
{
  "question_id": 1,
  "option_id": 2
}
```

Ответ `201 Created`:

```json
{
  "question_id": 1,
  "selected_option_id": 2,
  "is_correct": true,
  "correct_option_id": 2
}
```

Правила:

- один ответ на вопрос в попытке; повторный — `409`;
- после завершения попытки ответы не принимаются — `409`;
- вопрос и вариант должны относиться к курсу попытки, иначе `422`;
- после ответа правильный вариант раскрывается в `GET /api/attempts/{id}`.

### Завершить попытку

```http
POST /api/attempts/7/finish
Authorization: Bearer <user_token>
```

Ответ `200 OK` — та же структура `AttemptDetail`, но:

- `status` = `finished`;
- `finished_at` заполнен;
- `score` — число правильных ответов;
- `percent` — процент с округлением до 0,1;
- неотвеченные вопросы считаются неверными;
- повторный вызов идемпотентен и возвращает тот же результат.

---

## Статистика

```http
GET /api/courses/1/stats
Authorization: Bearer <creator_token>
```

Доступно владельцу курса и `admin`.

```json
{
  "course_id": 1,
  "attempts_count": 3,
  "finished_count": 2,
  "average_percent": 75.0,
  "questions": [
    {
      "question_id": 1,
      "text": "Кто крестил Русь в 988 году?",
      "answers_count": 2,
      "correct_rate": 1.0
    },
    {
      "question_id": 2,
      "text": "В каком году произошла Куликовская битва?",
      "answers_count": 2,
      "correct_rate": 0.5
    }
  ]
}
```

| Поле | Смысл |
|---|---|
| `attempts_count` | Все попытки, включая незавершённые |
| `finished_count` | Только завершённые |
| `average_percent` | Средний процент по завершённым попыткам |
| `answers_count` | Сколько раз отвечали на вопрос |
| `correct_rate` | Доля правильных ответов, от 0 до 1 |

---

## Ошибки

Единый формат:

```json
{"detail": "Недостаточно прав"}
```

| Код | Пример сообщения | Причина |
|---|---|---|
| `400` | — | В текущем API не используется |
| `401` | `Недействительный токен` | Нет токена, истёк, подпись неверна, пользователь заблокирован |
| `403` | `Недостаточно прав` | Роль не позволяет действие |
| `404` | `Курс не найден` | Объект отсутствует или скрыт правилами изоляции |
| `409` | `На этот вопрос уже дан ответ` | Конфликт состояния |
| `413` | `Файл слишком большой (максимум 10 МБ)` | Превышен лимит медиа |
| `415` | `Неподдерживаемый тип файла...` | Файл не является JPEG/PNG/WebP/MP3/OGG/WAV |
| `422` | `options: Ровно один вариант должен быть правильным` | Ошибка валидации |
| `500` | `Внутренняя ошибка сервера` | Необработанное исключение |
| `503` | `База данных недоступна` | `/api/health` не смог подключиться к БД |

### Особенность валидации

Фактический ответ `422` содержит **строку**, а не массив:

```json
{"detail": "email: некорректный email; пароль: минимум символов: 8"}
```

`docs/openapi.yaml` в компоненте `ValidationError` пока описывает стандартный массив FastAPI. Источник истины для фактического формата — `backend/app/core/errors.py`. При генерации клиентов учитывайте строковый `detail`.

---

## Примеры для PowerShell

```powershell
$base = "http://localhost:8080"

# Вход
$login = Invoke-RestMethod -Method Post -Uri "$base/api/auth/login" `
  -ContentType "application/json" `
  -Body (@{ email = "user@example.com"; password = "User123!" } | ConvertTo-Json)

$headers = @{ Authorization = "Bearer $($login.access_token)" }

# Каталог
Invoke-RestMethod -Uri "$base/api/courses" | ConvertTo-Json -Depth 5

# Начать прохождение
$attempt = Invoke-RestMethod -Method Post -Uri "$base/api/courses/1/attempts" -Headers $headers

# Ответить на первый вопрос
$answer = Invoke-RestMethod -Method Post -Uri "$base/api/attempts/$($attempt.id)/answers" `
  -Headers $headers -ContentType "application/json" `
  -Body (@{ question_id = $attempt.questions[0].id; option_id = $attempt.questions[0].options[1].id } | ConvertTo-Json)

# Завершить
Invoke-RestMethod -Method Post -Uri "$base/api/attempts/$($attempt.id)/finish" -Headers $headers
```

---

## Полезные замечания

- **Токен и роль.** JWT содержит только `sub` и `exp`; роль всегда читается из БД. Смена роли применяется сразу.
- **Черновики.** `404` на чужой черновик — намеренная маскировка, а не отсутствие курса.
- **Повторное прохождение.** После завершения попытки новый вызов `POST /api/courses/{id}/attempts` создаёт новую попытку.
- **Редактирование вопроса.** `PUT` сохраняет идентификаторы вариантов и ответы студентов; не пересоздавайте варианты вручную.
- **Медиа.** Ссылка `/api/media/{uuid}` публична. Не используйте её как единственную защиту конфиденциальных файлов.
- **Контракт.** Для генерации клиента используйте [openapi.yaml](openapi.yaml) и `npm run gen:api` во frontend.
