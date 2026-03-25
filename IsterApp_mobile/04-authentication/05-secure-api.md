# Защита API-эндпоинтов

> **Уровень:** `[С]` Средний
> **Время изучения:** ~50 минут
> **Пререквизиты:** [JWT-токены](03-jwt-tokens.md), [Access и Refresh токены](04-access-refresh-tokens.md)

---

## Что вы узнаете

- Как разделить публичные и защищённые endpoints
- Как FastAPI проверяет JWT-токен в каждом запросе (HTTPBearer)
- Как работает dependency `get_current_user` --- сердце защиты API
- Как устроена цепочка зависимостей (Dependency Injection) для авторизации
- Разница между 401 Unauthorized и 403 Forbidden
- Что такое CORS и зачем он нужен
- Основы rate limiting --- ограничение запросов
- HTTPS и заголовки безопасности
- Полный разбор защиты endpoints в IsterApp

---

## Простыми словами: VIP-зона с охраной

Представьте ночной клуб с несколькими зонами:

```
+----------------------------------------------------------+
|                    НОЧНОЙ КЛУБ                            |
|                                                          |
|  +------------------+    +-----------------------------+ |
|  | ВХОД (публичный) |    | ТАНЦПОЛ (для всех гостей)  | |
|  |                  |    |                             | |
|  | - Посмотреть     |    | - Нужен билет (access      | |
|  |   расписание     |    |   token)                   | |
|  | - Узнать цены    |    | - Охранник проверяет на    | |
|  | - Зарегистриро-  |    |   входе                    | |
|  |   ваться         |    |                             | |
|  +------------------+    +-----------------------------+ |
|                                                          |
|  +-----------------------------+                         |
|  | VIP-ЗОНА (только для VIP)   |                         |
|  |                             |                         |
|  | - Нужен VIP-билет           |                         |
|  |   (access token + role)     |                         |
|  | - Два уровня проверки       |                         |
|  +-----------------------------+                         |
+----------------------------------------------------------+

В API это выглядит так:

ПУБЛИЧНЫЕ endpoints (без токена):
  POST /auth/register    --- регистрация
  POST /auth/login       --- вход
  GET  /health           --- проверка здоровья

ЗАЩИЩЁННЫЕ endpoints (нужен access-токен):
  GET  /medications      --- мои лекарства
  POST /medications      --- добавить лекарство
  GET  /schedules        --- мои расписания
  POST /intakes          --- записать приём
```

---

## Публичные vs защищённые endpoints

### В IsterApp

```
ПУБЛИЧНЫЕ (доступны без токена):
+------+-------------------------+----------------------------+
| GET  | /health                 | Проверка работы сервера    |
| POST | /api/v1/auth/register   | Регистрация                |
| POST | /api/v1/auth/login      | Вход (получение токенов)   |
| POST | /api/v1/auth/refresh    | Обновление токенов         |
+------+-------------------------+----------------------------+

ЗАЩИЩЁННЫЕ (требуют access-токен):
+--------+-------------------------------+------------------------+
| GET    | /api/v1/medications           | Список лекарств        |
| POST   | /api/v1/medications           | Создать лекарство      |
| GET    | /api/v1/medications/{id}      | Конкретное лекарство   |
| PUT    | /api/v1/medications/{id}      | Обновить лекарство     |
| DELETE | /api/v1/medications/{id}      | Удалить лекарство      |
| GET    | /api/v1/schedules             | Расписания             |
| POST   | /api/v1/schedules             | Создать расписание     |
| GET    | /api/v1/intakes               | История приёмов        |
| POST   | /api/v1/intakes               | Записать приём         |
| POST   | /api/v1/auth/logout           | Выход                  |
+--------+-------------------------------+------------------------+
```

### Почему register и login публичные?

```
Подумайте: чтобы получить токен, нужно залогиниться.
Чтобы залогиниться, нужен... токен? Нет!

Это "проблема курицы и яйца":
- Для защищённых endpoint-ов нужен токен
- Токен выдаётся при логине
- Значит, логин должен быть ПУБЛИЧНЫМ

register и login --- это "входная дверь".
Все остальные endpoints --- за "охраной".
```

---

## HTTPBearer: извлечение токена из запроса

Когда клиент отправляет запрос к защищённому endpoint-у, он помещает
JWT-токен в заголовок `Authorization`:

```
GET /api/v1/medications HTTP/1.1
Host: localhost:8000
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
                ^^^^^^ ^^^^^^^^^^^^^^^^^^^^^^^^
                Схема   JWT-токен
```

FastAPI предоставляет класс `HTTPBearer` для автоматического извлечения токена:

```python
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials

# Создаём экземпляр HTTPBearer
security = HTTPBearer()

# Как это работает:
#
# 1. HTTPBearer смотрит на заголовок Authorization
# 2. Проверяет, что схема --- "Bearer"
# 3. Извлекает токен (строку после "Bearer ")
# 4. Если заголовка нет --- автоматически возвращает 403
#
# Результат: HTTPAuthorizationCredentials
#   .scheme = "Bearer"
#   .credentials = "eyJhbGciOiJIUzI1NiIs..."
```

### Что происходит, если токена нет?

```
Запрос БЕЗ заголовка Authorization:

GET /api/v1/medications HTTP/1.1
Host: localhost:8000
(нет Authorization)

Ответ от HTTPBearer автоматически:
403 Forbidden
{"detail": "Not authenticated"}

Клиенту даже не нужно дойти до нашей логики!
HTTPBearer отсекает запросы без токена на раннем этапе.
```

---

## get_current_user: сердце защиты API

Это самая важная функция в системе авторизации IsterApp. Она проверяет токен
и возвращает объект пользователя.

### Пошаговый разбор

```python
# backend/app/routers/deps.py

from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.models.user import User
from app.services.auth import AuthService

# Шаг 0: Создаём экземпляр HTTPBearer (один раз)
security = HTTPBearer()


async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: AsyncSession = Depends(get_db),
) -> User:
    """
    Получает текущего аутентифицированного пользователя из JWT-токена.

    Эта функция вызывается автоматически для каждого защищённого endpoint-а.
    Если что-то не так --- выбрасывает HTTPException (401).
    """

    # ================================================================
    # Шаг 1: Извлекаем токен из заголовка
    # ================================================================
    # HTTPBearer уже извлёк токен из "Authorization: Bearer eyJ..."
    # Если заголовка не было --- мы сюда даже не попадём (403)
    token = credentials.credentials
    # token = "eyJhbGciOiJIUzI1NiIs..."

    # ================================================================
    # Шаг 2: Создаём сервис аутентификации
    # ================================================================
    auth_service = AuthService(db)

    # ================================================================
    # Шаг 3: Декодируем и проверяем токен
    # ================================================================
    payload = auth_service.decode_token(token)
    # Внутри decode_token:
    #   - Проверяется подпись (SECRET_KEY)
    #   - Проверяется срок жизни (exp)
    #   - Если что-то не так --- возвращается None

    if not payload:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or expired token",
        )

    # ================================================================
    # Шаг 4: Проверяем тип токена
    # ================================================================
    # Только access-токены допускаются для доступа к API!
    # Refresh-токены --- только для endpoint-а /auth/refresh
    if payload.get("type") != "access":
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid token type",
        )

    # ================================================================
    # Шаг 5: Извлекаем ID пользователя
    # ================================================================
    user_id = int(payload.get("sub"))
    # payload["sub"] = "42" (строка!) -> int("42") = 42

    # ================================================================
    # Шаг 6: Находим пользователя в базе данных
    # ================================================================
    user = await auth_service.get_user_by_id(user_id)

    if not user:
        # Пользователь мог быть удалён после выпуска токена
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="User not found",
        )

    # ================================================================
    # Шаг 7: Возвращаем объект пользователя
    # ================================================================
    return user
    # Теперь в endpoint-е доступен current_user: User
    # со всеми полями: id, email, created_at, medications...
```

### Визуализация цепочки проверок

```
Входящий запрос: GET /api/v1/medications
Authorization: Bearer eyJhbG...

        |
        v
+-------------------+
| HTTPBearer        |     Нет заголовка?
| Извлечь токен из  | --> 403 Forbidden
| Authorization     |
+-------------------+
        |
        | token = "eyJhbG..."
        v
+-------------------+
| decode_token()    |     Подпись невалидна?
| Проверить подпись | --> Токен истёк?
| и срок жизни      |     --> return None
+-------------------+         |
        |                     v
        | payload =      +-------------------+
        | {...}          | 401 Unauthorized  |
        v                | "Invalid token"   |
+-------------------+    +-------------------+
| Проверить тип     |
| type == "access"? |     type != "access"?
|                   | --> 401 Unauthorized
+-------------------+     "Invalid token type"
        |
        | user_id = 42
        v
+-------------------+
| get_user_by_id()  |     Не найден?
| Найти в БД       | --> 401 Unauthorized
+-------------------+     "User not found"
        |
        | user = User(id=42, ...)
        v
+-------------------+
| УСПЕХ!            |
| Передаём user     |
| в endpoint        |
+-------------------+
        |
        v
   @router.get("/medications")
   async def get_medications(
       current_user: User = Depends(get_current_user)
   ):
       # current_user.id == 42
       # Возвращаем лекарства ЭТОГО пользователя
```

---

## Dependency Injection: как FastAPI подключает защиту

### Что такое Depends()

`Depends()` --- это механизм **внедрения зависимостей** (Dependency Injection) в FastAPI.
Он позволяет автоматически вызывать функции перед выполнением endpoint-а.

```python
# Простой пример: endpoint БЕЗ защиты
@router.get("/public")
async def public_endpoint():
    return {"message": "Доступно всем"}

# Endpoint С ЗАЩИТОЙ через Depends
@router.get("/protected")
async def protected_endpoint(
    current_user: User = Depends(get_current_user)
    #                     ^^^^^^^^^^^^^^^^^^^^^^^
    #                     FastAPI автоматически вызовет
    #                     get_current_user() перед тем,
    #                     как выполнить protected_endpoint()
):
    return {"message": f"Привет, {current_user.email}!"}
```

### Цепочка зависимостей

В IsterApp зависимости образуют **цепочку**:

```
get_medications()
    |
    +-- current_user: User = Depends(get_current_user)
    |       |
    |       +-- credentials = Depends(security)   # HTTPBearer
    |       |       |
    |       |       +-- Извлекает токен из заголовка
    |       |
    |       +-- db: AsyncSession = Depends(get_db)
    |               |
    |               +-- Создаёт подключение к PostgreSQL
    |
    +-- db: AsyncSession = Depends(get_db)
            |
            +-- Создаёт подключение к PostgreSQL


FastAPI разрешает всю цепочку автоматически!

Порядок выполнения:
1. HTTPBearer извлекает токен из заголовка
2. get_db создаёт подключение к БД
3. get_current_user проверяет токен и находит пользователя
4. get_medications выполняется с current_user и db
```

### Как это выглядит в реальном endpoint-е IsterApp

```python
# backend/app/routers/medications.py

@router.get("", response_model=MedicationListResponse)
async def get_medications(
    is_active: bool | None = Query(None),           # Опциональный фильтр
    db: AsyncSession = Depends(get_db),             # Подключение к БД
    current_user: User = Depends(get_current_user), # ЗАЩИТА!
) -> MedicationListResponse:
    """Получить все лекарства текущего пользователя."""

    # Важно: мы запрашиваем лекарства КОНКРЕТНОГО пользователя
    # current_user.id гарантирует, что пользователь А
    # не увидит лекарства пользователя Б
    service = MedicationService(db)
    medications = await service.get_all(current_user.id, is_active)
    #                                  ^^^^^^^^^^^^^^
    #                                  Фильтруем по user_id!

    return MedicationListResponse(
        data=[MedicationResponse.model_validate(m) for m in medications],
        meta={"total": len(medications)},
    )
```

### Защита на уровне данных

Обратите внимание: даже если пользователь как-то узнал ID чужого лекарства,
он не сможет получить к нему доступ:

```python
# backend/app/routers/medications.py

@router.get("/{medication_id}", response_model=MedicationResponse)
async def get_medication(
    medication_id: int,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
) -> MedicationResponse:
    """Получить лекарство по ID."""
    service = MedicationService(db)

    # Ищем лекарство, принадлежащее ТЕКУЩЕМУ пользователю
    medication = await service.get_by_id(medication_id, current_user.id)
    #                                    ^^^^^^^^^^^^^^  ^^^^^^^^^^^^^^
    #                                    ID лекарства    ID пользователя
    #
    # SQL: SELECT * FROM medications
    #      WHERE id = 5 AND user_id = 42
    #
    # Даже если пользователь 42 попросит лекарство с id=5,
    # которое принадлежит пользователю 99 --- получит 404.

    if not medication:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Medication not found",
        )

    return MedicationResponse.model_validate(medication)
```

```
Пользователь А (id=42):
  GET /medications/5 --> 200 OK (его лекарство)
  GET /medications/8 --> 404 Not Found (лекарство пользователя Б)

Пользователь Б (id=99):
  GET /medications/8 --> 200 OK (его лекарство)
  GET /medications/5 --> 404 Not Found (лекарство пользователя А)

Каждый видит только СВОИ данные.
```

---

## Обработка ошибок: 401 vs 403

Два кода ответа, которые часто путают:

```
+----------------------------+----------------------------+
|     401 Unauthorized       |     403 Forbidden          |
+----------------------------+----------------------------+
|                            |                            |
|  "Мы не знаем, кто вы"    |  "Мы знаем, кто вы, но    |
|                            |   вам сюда нельзя"        |
|                            |                            |
|  - Нет токена              |  - Токен валиден           |
|  - Токен невалиден         |  - Пользователь найден     |
|  - Токен истёк             |  - Но нет прав!            |
|                            |                            |
|  Действие пользователя:   |  Действие пользователя:   |
|  Залогиниться              |  Обратиться к админу       |
|                            |                            |
+----------------------------+----------------------------+

Примеры:

401: Гость пытается посмотреть /medications
     (не залогинен, нет токена)

403: Обычный пользователь пытается зайти в /admin/users
     (залогинен, но не администратор)
```

### Как реализованы в IsterApp

```python
# 401 --- Не аутентифицирован
# (нет токена, невалидный токен, токен истёк)
raise HTTPException(
    status_code=status.HTTP_401_UNAUTHORIZED,
    detail="Invalid or expired token",
)

# 403 --- Не авторизован (нет прав)
# (В текущей версии IsterApp нет ролей, но для будущего:)
raise HTTPException(
    status_code=status.HTTP_403_FORBIDDEN,
    detail="Not enough permissions",
)
```

### Реализация ролевой авторизации (для будущего)

Если в IsterApp добавятся роли (admin, user), защиту можно расширить:

```python
# Пример: зависимость для проверки роли администратора

async def get_current_admin(
    current_user: User = Depends(get_current_user),
) -> User:
    """Проверяет, что текущий пользователь --- администратор."""
    if not current_user.is_admin:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Admin access required",
        )
    return current_user

# Использование:
@router.get("/admin/users")
async def list_all_users(
    admin: User = Depends(get_current_admin),  # Только для админов!
    db: AsyncSession = Depends(get_db),
):
    # Если пользователь не админ --- он сюда не попадёт (403)
    ...
```

---

## OAuth2PasswordBearer vs HTTPBearer

FastAPI предоставляет два способа извлечения токена. В IsterApp используется HTTPBearer,
но полезно знать оба:

```python
# Вариант 1: HTTPBearer (используется в IsterApp)
from fastapi.security import HTTPBearer

security = HTTPBearer()
# Ожидает заголовок: Authorization: Bearer <token>
# Возвращает: HTTPAuthorizationCredentials
#   .scheme = "Bearer"
#   .credentials = "<token>"
# Если заголовка нет: 403 Forbidden

# Вариант 2: OAuth2PasswordBearer
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/api/v1/auth/login")
# Ожидает заголовок: Authorization: Bearer <token>
# Возвращает: строку <token> (сразу, без обёртки)
# Если заголовка нет: 401 Unauthorized
# Бонус: добавляет кнопку "Authorize" в Swagger UI (/docs)
```

### Отличия

```
+-----------------------------+------------------+---------------------+
|    Характеристика           | HTTPBearer       | OAuth2PasswordBearer|
+-----------------------------+------------------+---------------------+
| Что возвращает              | Объект с         | Просто строку       |
|                             | .credentials     | (токен)             |
+-----------------------------+------------------+---------------------+
| Код при отсутствии токена   | 403 Forbidden    | 401 Unauthorized    |
+-----------------------------+------------------+---------------------+
| Swagger UI интеграция       | Базовая          | Полная (кнопка      |
|                             |                  | Authorize + форма)  |
+-----------------------------+------------------+---------------------+
| Подходит для                | Любых API        | OAuth2 совместимых  |
+-----------------------------+------------------+---------------------+
```

---

## CORS --- Cross-Origin Resource Sharing

### Что это и зачем

CORS --- это механизм безопасности браузера, который контролирует, какие веб-сайты
могут обращаться к вашему API.

```
Без CORS:
  Любой сайт в интернете может отправлять запросы к вашему API
  от имени пользователя (используя его cookie/токены).

  hacker-site.com --> ваш API --> данные пользователя
                                  (утечка!)

С CORS:
  Только разрешённые сайты могут обращаться к API.

  hacker-site.com --> ваш API --> ЗАБЛОКИРОВАНО (не в списке!)
  your-app.com    --> ваш API --> OK (разрешено!)
```

### Как настроен CORS в IsterApp

```python
# backend/app/main.py

from fastapi.middleware.cors import CORSMiddleware

app = FastAPI(title="IsterApp API")

# Настройка CORS
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],          # В production: ["https://your-app.com"]
    allow_credentials=True,       # Разрешить отправку cookie/авторизации
    allow_methods=["*"],          # Разрешить все HTTP-методы
    allow_headers=["*"],          # Разрешить все заголовки
)

# ВАЖНО: allow_origins=["*"] --- это для разработки!
# В production ОБЯЗАТЕЛЬНО укажите конкретные домены:
#
# allow_origins=[
#     "https://isterapp.com",
#     "https://app.isterapp.com",
# ]
```

### Как работает CORS (упрощённо)

```
Браузер (your-app.com)              Сервер (api.isterapp.com)
       |                                     |
       |  OPTIONS /api/v1/medications         |  <-- "Предварительный" запрос
       |  Origin: https://your-app.com        |      (preflight request)
       |  ---------------------------------> |
       |                                     |
       |  Access-Control-Allow-Origin:        |
       |    https://your-app.com              |  <-- "Да, этот сайт разрешён"
       |  Access-Control-Allow-Methods:       |
       |    GET, POST, PUT, DELETE            |
       |  <--------------------------------- |
       |                                     |
       |  GET /api/v1/medications             |  <-- Основной запрос
       |  Origin: https://your-app.com        |
       |  Authorization: Bearer eyJ...        |
       |  ---------------------------------> |
       |                                     |
       |  200 OK                              |
       |  <--------------------------------- |
```

### Почему мобильному приложению CORS не нужен?

```
CORS --- это ограничение БРАУЗЕРА, не сервера.

Браузер:  отправляет Origin, проверяет Access-Control-Allow-Origin
Мобилка:  не отправляет Origin, не проверяет CORS
curl:     не отправляет Origin, не проверяет CORS
Postman:  не отправляет Origin, не проверяет CORS

CORS защищает от атак через БРАУЗЕР (когда вредоносный
сайт пытается обратиться к вашему API).

Мобильное приложение IsterApp не затронуто CORS ---
оно напрямую общается с API, минуя браузер.
```

---

## Rate Limiting --- ограничение частоты запросов

### Зачем нужен

```
Без rate limiting:
  Хакер может отправить 1 000 000 запросов в секунду
  на endpoint /auth/login, перебирая пароли.

С rate limiting:
  Максимум 5 попыток логина в минуту.
  После 5-й --- 429 Too Many Requests.

  Перебор 8-символьного пароля (a-z, 0-9):
    Без ограничения: ~282 секунды
    С 5 попытками/мин: ~1 079 155 лет (!)
```

### Пример реализации для FastAPI

```python
# Концептуальный пример (не из IsterApp, но полезно знать)

from fastapi import Request, HTTPException
from collections import defaultdict
from datetime import datetime, timedelta

# Простейший rate limiter (в памяти)
# В production используйте Redis!
request_counts: dict[str, list[datetime]] = defaultdict(list)

async def rate_limit(request: Request, limit: int = 5, window: int = 60):
    """
    Ограничивает количество запросов.

    Args:
        limit: максимум запросов
        window: за сколько секунд (окно)
    """
    client_ip = request.client.host
    now = datetime.utcnow()
    window_start = now - timedelta(seconds=window)

    # Убираем старые записи
    request_counts[client_ip] = [
        t for t in request_counts[client_ip] if t > window_start
    ]

    # Проверяем лимит
    if len(request_counts[client_ip]) >= limit:
        raise HTTPException(
            status_code=429,
            detail=f"Too many requests. Max {limit} per {window} seconds."
        )

    # Записываем текущий запрос
    request_counts[client_ip].append(now)


# Использование:
@router.post("/login")
async def login(request: Request, data: UserCreate):
    await rate_limit(request, limit=5, window=60)  # 5 попыток в минуту
    # ... логика логина ...
```

---

## HTTPS --- шифрование трафика

### Почему HTTPS обязателен

```
HTTP (без шифрования):

Клиент ---[Authorization: Bearer eyJ...]---> Сервер
                    |
              [Хакер видит токен!]
              [Может украсть и использовать]


HTTPS (с шифрованием):

Клиент ---[a7f3b2c1d4e5f6a7b8c9...]---> Сервер
                    |
              [Хакер видит мусор]
              [Не может расшифровать]
```

### Что шифрует HTTPS

```
HTTPS шифрует ВСЁ:
+-------------------------------------------+
|  URL (path, query params)                 |  Зашифровано!
|  Заголовки (Authorization, Cookie)         |  Зашифровано!
|  Тело запроса (пароли, данные)            |  Зашифровано!
|  Тело ответа (JSON, файлы)               |  Зашифровано!
+-------------------------------------------+

HTTPS НЕ шифрует:
+-------------------------------------------+
|  IP-адрес сервера                         |  Видно (нужно для маршрутизации)
|  Доменное имя (SNI)                       |  Видно (нужно для маршрутизации)
|  Факт соединения                          |  Видно
+-------------------------------------------+
```

### В IsterApp

В production HTTPS настраивается через обратный прокси (nginx, Traefik) или облачного
провайдера (AWS ALB, Cloudflare). Docker-контейнер с FastAPI работает на HTTP
внутри, а HTTPS терминируется на прокси.

```
Клиент  --HTTPS-->  [nginx/Traefik]  --HTTP-->  [FastAPI в Docker]
                    ^
                    Здесь HTTPS терминируется
                    (TLS-сертификат от Let's Encrypt)
```

---

## Заголовки безопасности

Помимо CORS, сервер может отправлять заголовки, которые улучшают безопасность:

```python
# Пример middleware для заголовков безопасности в FastAPI

from fastapi import FastAPI, Request
from starlette.middleware.base import BaseHTTPMiddleware

class SecurityHeadersMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next):
        response = await call_next(request)

        # Защита от clickjacking (встраивание в iframe)
        response.headers["X-Frame-Options"] = "DENY"

        # Защита от XSS (браузер блокирует подозрительные скрипты)
        response.headers["X-Content-Type-Options"] = "nosniff"

        # Строгий HTTPS (браузер не будет использовать HTTP)
        response.headers["Strict-Transport-Security"] = (
            "max-age=31536000; includeSubDomains"
        )

        # Минимизация информации в Referer
        response.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"

        return response

# app.add_middleware(SecurityHeadersMiddleware)
```

---

## Полный пример: защищённый CRUD в IsterApp

Давайте посмотрим, как все кусочки соединяются в полную картину:

```python
# backend/app/routers/medications.py --- полный файл

from fastapi import APIRouter, Depends, HTTPException, status, Query
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.models.user import User
from app.routers.deps import get_current_user  # <-- ЗАЩИТА
from app.schemas.medication import (
    MedicationCreate, MedicationUpdate,
    MedicationResponse, MedicationListResponse,
)
from app.services.medication import MedicationService

router = APIRouter()


# ============================================================
# GET /medications --- список лекарств (ЗАЩИЩЁН)
# ============================================================
@router.get("", response_model=MedicationListResponse)
async def get_medications(
    is_active: bool | None = Query(None),
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),  # <-- ЗАЩИТА
) -> MedicationListResponse:
    service = MedicationService(db)
    medications = await service.get_all(current_user.id, is_active)
    return MedicationListResponse(
        data=[MedicationResponse.model_validate(m) for m in medications],
        meta={"total": len(medications)},
    )


# ============================================================
# POST /medications --- создать лекарство (ЗАЩИЩЁН)
# ============================================================
@router.post("", response_model=MedicationResponse, status_code=status.HTTP_201_CREATED)
async def create_medication(
    data: MedicationCreate,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),  # <-- ЗАЩИТА
) -> MedicationResponse:
    service = MedicationService(db)
    medication = await service.create(data, current_user.id)
    #                                       ^^^^^^^^^^^^^^
    #                                       Лекарство привязывается
    #                                       к текущему пользователю
    return MedicationResponse.model_validate(medication)


# ============================================================
# GET /medications/{id} --- одно лекарство (ЗАЩИЩЁН)
# ============================================================
@router.get("/{medication_id}", response_model=MedicationResponse)
async def get_medication(
    medication_id: int,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),  # <-- ЗАЩИТА
) -> MedicationResponse:
    service = MedicationService(db)
    medication = await service.get_by_id(medication_id, current_user.id)
    if not medication:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Medication not found",
        )
    return MedicationResponse.model_validate(medication)


# ============================================================
# PUT /medications/{id} --- обновить (ЗАЩИЩЁН)
# ============================================================
@router.put("/{medication_id}", response_model=MedicationResponse)
async def update_medication(
    medication_id: int,
    data: MedicationUpdate,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),  # <-- ЗАЩИТА
) -> MedicationResponse:
    service = MedicationService(db)
    medication = await service.get_by_id(medication_id, current_user.id)
    if not medication:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Medication not found",
        )
    medication = await service.update(medication, data)
    return MedicationResponse.model_validate(medication)


# ============================================================
# DELETE /medications/{id} --- удалить (ЗАЩИЩЁН)
# ============================================================
@router.delete("/{medication_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_medication(
    medication_id: int,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),  # <-- ЗАЩИТА
) -> None:
    service = MedicationService(db)
    medication = await service.get_by_id(medication_id, current_user.id)
    if not medication:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Medication not found",
        )
    await service.delete(medication)

# Обратите внимание на паттерн:
# КАЖДЫЙ endpoint имеет Depends(get_current_user)
# КАЖДЫЙ запрос к данным фильтруется по current_user.id
# Это ДВОЙНАЯ ЗАЩИТА:
#   1. На уровне аутентификации (есть ли валидный токен?)
#   2. На уровне данных (принадлежит ли ресурс этому пользователю?)
```

---

## Частые ошибки

### 1. Забыть добавить Depends(get_current_user)

```python
# ОПАСНО! Endpoint доступен ВСЕМ (даже без токена)
@router.get("/medications")
async def get_medications(db: AsyncSession = Depends(get_db)):
    medications = await service.get_all()  # ЧЬИ лекарства?!
    return medications

# ПРАВИЛЬНО --- добавляем зависимость
@router.get("/medications")
async def get_medications(
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),  # ЗАЩИТА!
):
    medications = await service.get_all(current_user.id)
    return medications
```

### 2. Не фильтровать данные по user_id

```python
# ОПАСНО! Любой авторизованный пользователь видит ВСЕ лекарства
@router.get("/medications/{id}")
async def get_medication(
    medication_id: int,
    current_user: User = Depends(get_current_user),
):
    medication = await service.get_by_id(medication_id)  # Без user_id!
    return medication
    # Пользователь А может посмотреть лекарства пользователя Б!

# ПРАВИЛЬНО --- фильтруем по user_id
@router.get("/medications/{id}")
async def get_medication(
    medication_id: int,
    current_user: User = Depends(get_current_user),
):
    medication = await service.get_by_id(medication_id, current_user.id)
    #                                                   ^^^^^^^^^^^^^^
    if not medication:
        raise HTTPException(status_code=404, detail="Not found")
    return medication
```

### 3. Использовать allow_origins=["*"] в production

```python
# ПЛОХО в production --- любой сайт может обращаться к API
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # ОПАСНО!
)

# ПРАВИЛЬНО в production --- только ваши домены
app.add_middleware(
    CORSMiddleware,
    allow_origins=[
        "https://isterapp.com",
        "https://app.isterapp.com",
    ],
)
```

### 4. Возвращать подробности ошибок в production

```python
# ПЛОХО --- слишком много информации для хакера
raise HTTPException(
    status_code=401,
    detail="User with id=42 not found in database 'isterapp' table 'users'"
)

# ПРАВИЛЬНО --- минимум информации
raise HTTPException(
    status_code=401,
    detail="Invalid or expired token"  # Общее сообщение
)
```

### 5. Не ограничивать попытки логина

```python
# ПЛОХО --- хакер может перебирать пароли бесконечно
@router.post("/login")
async def login(data: UserCreate):
    user = await auth_service.authenticate(data.email, data.password)
    if not user:
        raise HTTPException(status_code=401, detail="Invalid credentials")
    return auth_service.create_tokens(user.id)

# ЛУЧШЕ --- добавить rate limiting
@router.post("/login")
async def login(request: Request, data: UserCreate):
    await rate_limit(request, limit=5, window=60)  # 5 попыток/мин
    user = await auth_service.authenticate(data.email, data.password)
    # ...
```

---

## Практика

### Задание 1: Определите уязвимость

Найдите проблемы безопасности в каждом фрагменте кода:

```python
# Фрагмент 1
@router.delete("/users/{user_id}")
async def delete_user(
    user_id: int,
    db: AsyncSession = Depends(get_db),
):
    await db.execute(delete(User).where(User.id == user_id))
    await db.commit()
```

```python
# Фрагмент 2
@router.get("/medications")
async def get_medications(
    current_user: User = Depends(get_current_user),
    db: AsyncSession = Depends(get_db),
):
    result = await db.execute(select(Medication))
    return result.scalars().all()
```

<details>
<summary>Ответы</summary>

**Фрагмент 1 --- 2 проблемы:**
1. Нет `Depends(get_current_user)` --- endpoint доступен всем без авторизации
2. Любой может удалить любого пользователя --- нет проверки прав (нужна роль admin)

**Фрагмент 2 --- 1 проблема:**
Есть `get_current_user`, но нет фильтрации по `user_id`!
`select(Medication)` возвращает ВСЕ лекарства ВСЕХ пользователей.
Должно быть: `select(Medication).where(Medication.user_id == current_user.id)`

</details>

### Задание 2: Спроектируйте защиту

У вас есть API для блога с endpoint-ами:

```
GET    /posts          --- все посты (публичный)
GET    /posts/{id}     --- один пост (публичный)
POST   /posts          --- создать пост (авторизованный)
PUT    /posts/{id}     --- обновить пост (только автор!)
DELETE /posts/{id}     --- удалить пост (автор или админ)
GET    /admin/users    --- список пользователей (только админ)
```

Для каждого endpoint-а определите:
1. Какие зависимости (Depends) нужны
2. Какие проверки нужно выполнить
3. Какой HTTP-код вернуть при ошибке

<details>
<summary>Решение</summary>

```python
# GET /posts --- публичный, без защиты
@router.get("/posts")
async def get_posts(db = Depends(get_db)):
    # Никаких проверок --- доступно всем

# GET /posts/{id} --- публичный
@router.get("/posts/{id}")
async def get_post(id: int, db = Depends(get_db)):
    post = await get_post_by_id(id)
    if not post: raise HTTPException(404)  # Не найден

# POST /posts --- нужна авторизация
@router.post("/posts")
async def create_post(
    data: PostCreate,
    db = Depends(get_db),
    current_user = Depends(get_current_user),  # 401 если нет токена
):
    await create(data, user_id=current_user.id)

# PUT /posts/{id} --- только автор
@router.put("/posts/{id}")
async def update_post(
    id: int, data: PostUpdate,
    db = Depends(get_db),
    current_user = Depends(get_current_user),  # 401 если нет токена
):
    post = await get_post_by_id(id)
    if not post: raise HTTPException(404)
    if post.author_id != current_user.id:
        raise HTTPException(403)  # 403 Forbidden --- не автор!
    await update(post, data)

# DELETE /posts/{id} --- автор или админ
@router.delete("/posts/{id}")
async def delete_post(
    id: int,
    db = Depends(get_db),
    current_user = Depends(get_current_user),  # 401
):
    post = await get_post_by_id(id)
    if not post: raise HTTPException(404)
    if post.author_id != current_user.id and not current_user.is_admin:
        raise HTTPException(403)  # Не автор и не админ
    await delete(post)

# GET /admin/users --- только админ
@router.get("/admin/users")
async def list_users(
    admin = Depends(get_current_admin),  # 401/403
    db = Depends(get_db),
):
    return await get_all_users()
```

</details>

---

## Ключевые выводы

```
+-------------------------------------------------------------+
|                     ЗАПОМНИТЕ                                 |
+-------------------------------------------------------------+
|                                                             |
|  1. Depends(get_current_user) --- добавляйте                |
|     к КАЖДОМУ защищённому endpoint-у                        |
|                                                             |
|  2. Двойная защита:                                         |
|     - Аутентификация (валидный токен?)                      |
|     - Фильтрация данных (current_user.id)                   |
|                                                             |
|  3. HTTPBearer извлекает токен из Authorization header       |
|                                                             |
|  4. 401 = не аутентифицирован (нет/плохой токен)            |
|     403 = не авторизован (нет прав)                         |
|                                                             |
|  5. CORS --- для браузеров, не для мобилок                   |
|     В production: конкретные домены, НЕ "*"                 |
|                                                             |
|  6. HTTPS обязателен. Rate limiting --- рекомендуется.       |
|     Заголовки безопасности --- хорошая практика.             |
|                                                             |
|  7. Минимум информации в ошибках для клиента.                |
|     Подробности --- только в серверных логах.                |
|                                                             |
+-------------------------------------------------------------+
```

---

## Что дальше

Поздравляем! Вы прошли весь раздел "Аутентификация и безопасность".

Теперь вы понимаете:
- Как работает аутентификация и авторизация ([01](01-auth-basics.md))
- Как безопасно хранить пароли ([02](02-password-hashing.md))
- Как устроен JWT-токен ([03](03-jwt-tokens.md))
- Зачем нужны access и refresh токены ([04](04-access-refresh-tokens.md))
- Как защитить API-эндпоинты ([05](05-secure-api.md) --- вы здесь!)

### Рекомендуемые следующие темы:

- **[../05-containerization/](../05-containerization/)** --- Контейнеризация.
  Как упаковать FastAPI + PostgreSQL в Docker и запустить одной командой.

- **[../08-mobile-data/](../08-mobile-data/)** --- Работа с данными в мобильном
  приложении. Как Flutter-клиент хранит токены и общается с API.

- **[../11-testing/](../11-testing/)** --- Тестирование. Как написать тесты для
  endpoints аутентификации.

---

*Предыдущая тема: [Access и Refresh токены](04-access-refresh-tokens.md)*
