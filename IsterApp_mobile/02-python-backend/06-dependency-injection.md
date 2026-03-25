# Dependency Injection (DI) в FastAPI

## Что вы узнаете

В этом уроке мы разберём:

- Что такое Dependency Injection и зачем оно нужно
- Функция Depends() в FastAPI
- Цепочки зависимостей (зависимость внутри зависимости)
- Зависимости с yield (ресурсы, которые нужно закрыть после использования)
- Глобальные зависимости (для всех маршрутов)
- DI для тестирования (подмена зависимостей в тестах)
- Реальные примеры из IsterApp: get_db и get_current_user

---

## Простыми словами

### Аналогия: доставка ингредиентов на кухню

Представьте шеф-повара в ресторане. Ему нужны ингредиенты для приготовления блюда.

**Без Dependency Injection (плохо):**
Повар сам идёт на рынок, выбирает продукты, договаривается о цене, несёт на кухню.
Он тратит время и знает слишком много о том, откуда берутся продукты.

**С Dependency Injection (хорошо):**
Повар говорит: "Мне нужны помидоры, 2 кг". Поставщик (система DI) привозит помидоры
прямо на кухню. Повар не знает и не заботится, с какого рынка они -- он просто готовит.

```
Без DI:                               С DI:

┌──────────┐                          ┌──────────┐
│  Повар   │                          │  Повар   │
│          │                          │          │
│ 1. Пойти │                          │ 1. Сказать│
│    на    │                          │   "нужны │
│    рынок │                          │    помидоры"│
│ 2. Купить│                          │          │
│ 3. Нести │                          │ 2. Получить│
│ 4. Готов.│                          │    помидоры│
│          │                          │ 3. Готовить│
└──────────┘                          └──────────┘
      │                                     ▲
      ▼                                     │
┌──────────┐                          ┌──────────┐
│  Рынок   │                          │ Поставщик│
│  (DB,    │                          │  (DI)    │
│  Auth,   │                          │          │
│  Config) │                          │ Достаёт  │
└──────────┘                          │ из рынка │
                                      │ и привозит│
                                      └──────────┘
```

В FastAPI "повар" -- это ваш эндпоинт, а "поставщик" -- это `Depends()`.
Эндпоинт говорит: "Мне нужна сессия БД" -- и FastAPI предоставляет её.

---

## Как это работает

### Архитектура DI в FastAPI

```
HTTP-запрос приходит в FastAPI
         │
         ▼
┌─────────────────────────────────────────┐
│        Система Dependency Injection      │
│                                          │
│  1. Анализирует параметры эндпоинта     │
│  2. Находит зависимости (Depends)       │
│  3. Разрешает цепочки зависимостей      │
│  4. Создаёт/получает объекты            │
│  5. Передаёт в эндпоинт                │
│                                          │
│  ┌─────────────┐   ┌──────────────────┐  │
│  │ get_db()    │   │ get_current_user │  │
│  │             │   │                  │  │
│  │ yield       │   │ Depends(security)│  │
│  │ session     │   │ Depends(get_db)  │  │
│  └──────┬──────┘   └────────┬─────────┘  │
│         │                   │            │
│         ▼                   ▼            │
│  ┌──────────────────────────────────┐    │
│  │       Эндпоинт (handler)         │    │
│  │                                   │    │
│  │  async def get_medications(      │    │
│  │      db: AsyncSession = Depends(get_db),        │
│  │      current_user: User = Depends(get_current_user),│
│  │  ):                               │    │
│  └──────────────────────────────────┘    │
│                                          │
│  6. После ответа: закрывает ресурсы     │
│     (yield-зависимости)                 │
└─────────────────────────────────────────┘
         │
         ▼
HTTP-ответ клиенту
```

### Что такое зависимость

Зависимость -- это функция, которая:
1. Получает что-то (данные, ресурс, объект)
2. Может зависеть от других зависимостей
3. Передаёт результат в эндпоинт

```python
# Зависимость -- это обычная функция (или async-функция)

async def get_db() -> AsyncSession:
    """Зависимость: предоставляет сессию базы данных."""
    async with async_session_maker() as session:
        yield session

# Depends() -- говорит FastAPI: "Вызови эту функцию и передай результат"
@app.get("/medications")
async def get_medications(
    db: AsyncSession = Depends(get_db),  # FastAPI вызывает get_db() и передаёт session
):
    ...
```

---

## Примеры

### 1. Простейшая зависимость

```python
from fastapi import FastAPI, Depends

app = FastAPI()


# ═══════════════════════════════════════════════
# Зависимость -- обычная функция
# ═══════════════════════════════════════════════

def get_settings() -> dict:
    """Зависимость: возвращает настройки приложения."""
    return {
        "app_name": "IsterApp",
        "version": "1.0.0",
        "debug": False,
    }


@app.get("/info")
async def get_info(settings: dict = Depends(get_settings)):
    """Эндпоинт получает настройки через DI.

    FastAPI:
    1. Видит Depends(get_settings)
    2. Вызывает get_settings()
    3. Результат передаёт в параметр settings
    """
    return {"app": settings["app_name"], "version": settings["version"]}


# ═══════════════════════════════════════════════
# Зависимость с параметрами из запроса
# ═══════════════════════════════════════════════

from fastapi import Query

def pagination(
    skip: int = Query(0, ge=0, description="Пропустить N записей"),
    limit: int = Query(20, ge=1, le=100, description="Записей на страницу"),
) -> dict:
    """Зависимость для пагинации.

    Извлекает skip и limit из query-параметров запроса.
    Возвращает словарь, который можно использовать в любом эндпоинте.
    """
    return {"skip": skip, "limit": limit}


@app.get("/medications")
async def get_medications(pagination: dict = Depends(pagination)):
    """GET /medications?skip=0&limit=10"""
    return {
        "data": [],
        "pagination": pagination,
    }

@app.get("/schedules")
async def get_schedules(pagination: dict = Depends(pagination)):
    """Та же пагинация переиспользуется в другом эндпоинте."""
    return {
        "data": [],
        "pagination": pagination,
    }
```

### 2. Зависимости с yield -- управление ресурсами

```python
from collections.abc import AsyncGenerator
from sqlalchemy.ext.asyncio import AsyncSession


async def get_db() -> AsyncGenerator[AsyncSession, None]:
    """Зависимость с yield -- предоставляет сессию БД.

    yield -- ключевое слово, которое делает функцию генератором.

    Код ДО yield -- инициализация (открытие сессии).
    yield session -- передаёт сессию в эндпоинт.
    Код ПОСЛЕ yield -- очистка (закрытие сессии).

    Это гарантирует, что сессия ВСЕГДА будет закрыта,
    даже если в эндпоинте произойдёт ошибка.
    """
    async with async_session_maker() as session:
        try:
            yield session       # <-- Эндпоинт работает с session
        finally:
            await session.close()  # <-- Всегда выполняется после эндпоинта


# Визуализация жизненного цикла:
#
# Запрос приходит
#     │
#     ▼
# get_db():
#   session = async_session_maker()  ── ОТКРЫТИЕ
#     │
#     ▼
#   yield session ─────────────────── ПЕРЕДАЧА В ЭНДПОИНТ
#     │
#     ▼
# Эндпоинт работает с session
# (await session.execute(query))
#     │
#     ▼
# Эндпоинт завершился (или ошибка!)
#     │
#     ▼
# get_db() продолжается после yield:
#   finally:
#     await session.close() ───────── ЗАКРЫТИЕ (ВСЕГДА!)
```

Сравнение: с yield и без yield:

```python
# ═══════════════════════════════════════════════
# БЕЗ yield -- нет гарантии закрытия ресурса
# ═══════════════════════════════════════════════

async def get_db_bad() -> AsyncSession:
    """ПЛОХО: если эндпоинт упадёт, сессия НЕ закроется!"""
    session = async_session_maker()
    return session
    # Кто закроет session? Никто!


# ═══════════════════════════════════════════════
# С yield -- ресурс ВСЕГДА закрывается
# ═══════════════════════════════════════════════

async def get_db_good() -> AsyncGenerator[AsyncSession, None]:
    """ХОРОШО: finally гарантирует закрытие."""
    async with async_session_maker() as session:
        try:
            yield session
        finally:
            await session.close()  # Даже при ошибке!
```

### 3. Цепочки зависимостей

Зависимость может зависеть от другой зависимости. FastAPI автоматически
разрешает всю цепочку.

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from sqlalchemy.ext.asyncio import AsyncSession


security = HTTPBearer()


# ── Уровень 1: Сессия БД ─────────────────────

async def get_db() -> AsyncGenerator[AsyncSession, None]:
    """Первый уровень: подключение к БД."""
    async with async_session_maker() as session:
        try:
            yield session
        finally:
            await session.close()


# ── Уровень 2: Текущий пользователь ──────────
# Зависит от: get_db и security (Bearer token)

async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: AsyncSession = Depends(get_db),    # <-- Зависимость от get_db!
) -> User:
    """Второй уровень: авторизация.

    FastAPI АВТОМАТИЧЕСКИ:
    1. Извлекает Bearer token из заголовка Authorization
    2. Вызывает get_db() для получения сессии
    3. Передаёт оба результата в эту функцию
    """
    token = credentials.credentials
    auth_service = AuthService(db)

    payload = auth_service.decode_token(token)
    if not payload:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or expired token",
        )

    user_id = int(payload.get("sub"))
    user = await auth_service.get_user_by_id(user_id)

    if not user:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="User not found",
        )

    return user


# ── Уровень 3: Эндпоинт ──────────────────────
# Зависит от: get_db и get_current_user

@app.get("/medications")
async def get_medications(
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    """Третий уровень: бизнес-логика.

    FastAPI разрешает ЦЕПОЧКУ зависимостей:
    1. get_db() -> session
    2. security() -> credentials (из заголовка)
    3. get_current_user(credentials, session) -> user
    4. get_medications(session, user) -> результат
    """
    service = MedicationService(db)
    return await service.get_all(current_user.id)
```

Визуализация цепочки:

```
Запрос: GET /medications
Authorization: Bearer eyJhbGc...

FastAPI строит дерево зависимостей:

get_medications()
├── db = Depends(get_db)
│   └── async_session_maker() -> session
│
└── current_user = Depends(get_current_user)
    ├── credentials = Depends(security)
    │   └── Извлекает Bearer token из заголовка
    │
    └── db = Depends(get_db)
        └── ОДНА И ТА ЖЕ сессия! (FastAPI кэширует в рамках запроса)

Порядок выполнения:
1. get_db() -> session (создаётся ОДИН раз)
2. security() -> credentials
3. get_current_user(credentials, session) -> user
4. get_medications(session, user) -> выполнение
5. get_db() cleanup -> session.close()
```

**Важно:** если одна и та же зависимость (`get_db`) используется несколько раз
в цепочке, FastAPI вызывает её **ОДИН раз** и переиспользует результат.
Это называется **кэширование зависимостей** (по умолчанию `use_cache=True`).

### 4. Зависимость-класс

```python
from fastapi import Depends, Query


class PaginationParams:
    """Зависимость в виде класса.

    Класс с __init__ может быть зависимостью.
    FastAPI вызовет __init__ с параметрами из запроса.
    """

    def __init__(
        self,
        skip: int = Query(0, ge=0, description="Пропустить N записей"),
        limit: int = Query(20, ge=1, le=100, description="Записей на страницу"),
    ):
        self.skip = skip
        self.limit = limit


@app.get("/medications")
async def get_medications(
    pagination: PaginationParams = Depends(PaginationParams),
    # или короче: pagination: PaginationParams = Depends()
    # FastAPI поймёт тип из аннотации
):
    """Класс как зависимость -- удобнее для сложных параметров."""
    return {
        "skip": pagination.skip,
        "limit": pagination.limit,
    }
```

### 5. Глобальные зависимости

```python
from fastapi import FastAPI, Depends, APIRouter


# ═══════════════════════════════════════════════
# Глобальная зависимость -- для ВСЕХ эндпоинтов
# ═══════════════════════════════════════════════

async def verify_api_key(api_key: str = Header(...)):
    """Проверяет API-ключ в каждом запросе."""
    if api_key != "secret-api-key":
        raise HTTPException(status_code=403, detail="Invalid API key")

# Все эндпоинты приложения потребуют api_key
app = FastAPI(dependencies=[Depends(verify_api_key)])


# ═══════════════════════════════════════════════
# Зависимость на уровне роутера -- для группы эндпоинтов
# ═══════════════════════════════════════════════

# Все эндпоинты этого роутера требуют авторизации
router = APIRouter(
    dependencies=[Depends(get_current_user)],  # Все маршруты защищены
)

@router.get("/medications")
async def get_medications():
    """get_current_user уже проверен -- не нужно указывать в Depends."""
    pass

@router.get("/schedules")
async def get_schedules():
    """Тоже защищён -- зависимость на уровне роутера."""
    pass


# ═══════════════════════════════════════════════
# Зависимость на уровне конкретного эндпоинта
# ═══════════════════════════════════════════════

@app.get(
    "/admin/stats",
    dependencies=[Depends(verify_admin_role)],  # Только для этого эндпоинта
)
async def admin_stats():
    pass
```

### 6. DI для тестирования -- подмена зависимостей

Одно из главных преимуществ DI -- возможность подменить зависимость в тестах.
Вместо реальной базы данных -- тестовая. Вместо реального сервиса -- заглушка.

```python
# ═══════════════════════════════════════════════
# Продакшен-код
# ═══════════════════════════════════════════════

# app/database.py
async def get_db() -> AsyncGenerator[AsyncSession, None]:
    """Реальная БД -- PostgreSQL."""
    async with async_session_maker() as session:
        yield session

# app/routers/medications.py
@router.get("/medications")
async def get_medications(db: AsyncSession = Depends(get_db)):
    ...


# ═══════════════════════════════════════════════
# Тестовый код -- подменяем зависимости
# ═══════════════════════════════════════════════

import pytest
from httpx import AsyncClient, ASGITransport
from app.main import app
from app.database import get_db


# Тестовая база данных (SQLite в памяти)
test_engine = create_async_engine("sqlite+aiosqlite:///:memory:")
test_session_maker = async_sessionmaker(test_engine, class_=AsyncSession)


async def override_get_db():
    """Тестовая зависимость -- SQLite вместо PostgreSQL."""
    async with test_session_maker() as session:
        yield session


async def override_get_current_user():
    """Тестовая зависимость -- всегда возвращает тестового пользователя."""
    return User(id=1, email="test@example.com", password_hash="fake")


# ПОДМЕНЯЕМ зависимости в приложении
app.dependency_overrides[get_db] = override_get_db
app.dependency_overrides[get_current_user] = override_get_current_user


@pytest.mark.asyncio
async def test_get_medications():
    """Тест с подменёнными зависимостями.

    Вместо PostgreSQL -- SQLite в памяти.
    Вместо JWT-авторизации -- тестовый пользователь.
    """
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as client:
        response = await client.get("/api/v1/medications")
        assert response.status_code == 200
        data = response.json()
        assert "data" in data


# После тестов -- убираем подмены
app.dependency_overrides.clear()
```

```
Продакшен:                         Тесты:

get_medications()                  get_medications()
│                                  │
├── Depends(get_db)                ├── Depends(get_db)
│   └── PostgreSQL                 │   └── SQLite (подменено!)
│                                  │
└── Depends(get_current_user)      └── Depends(get_current_user)
    └── JWT-токен                      └── Фейковый юзер (подменено!)
```

### 7. Фабрика зависимостей -- параметризованные зависимости

```python
from fastapi import Depends, HTTPException, status


def require_role(required_role: str):
    """Фабрика зависимостей -- создаёт зависимость с параметром.

    Это функция, которая ВОЗВРАЩАЕТ зависимость.
    Позволяет создавать зависимости с разными параметрами.
    """
    async def role_checker(current_user: User = Depends(get_current_user)):
        if current_user.role != required_role:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Requires role: {required_role}",
            )
        return current_user
    return role_checker


# Использование -- разные роли для разных эндпоинтов:

@app.get("/admin/users", dependencies=[Depends(require_role("admin"))])
async def admin_users():
    """Только для администраторов."""
    pass

@app.get("/doctor/patients", dependencies=[Depends(require_role("doctor"))])
async def doctor_patients():
    """Только для врачей."""
    pass


# ─── Ещё пример: ограничение частоты запросов ────

from datetime import datetime, timedelta

request_timestamps: dict[int, list[datetime]] = {}

def rate_limiter(max_requests: int, window_seconds: int):
    """Фабрика: ограничитель частоты запросов."""
    async def limiter(current_user: User = Depends(get_current_user)):
        user_id = current_user.id
        now = datetime.utcnow()
        window_start = now - timedelta(seconds=window_seconds)

        # Получаем историю запросов пользователя
        timestamps = request_timestamps.get(user_id, [])
        # Оставляем только запросы в текущем окне
        timestamps = [t for t in timestamps if t > window_start]

        if len(timestamps) >= max_requests:
            raise HTTPException(
                status_code=status.HTTP_429_TOO_MANY_REQUESTS,
                detail=f"Rate limit: max {max_requests} requests per {window_seconds}s",
            )

        timestamps.append(now)
        request_timestamps[user_id] = timestamps
        return current_user

    return limiter


@app.post(
    "/intakes",
    dependencies=[Depends(rate_limiter(max_requests=60, window_seconds=60))],
)
async def create_intake():
    """Максимум 60 запросов в минуту."""
    pass
```

---

## Пример из IsterApp

### get_db -- сессия базы данных

Это самая важная зависимость в IsterApp. Каждый эндпоинт, работающий с данными,
получает сессию БД через DI:

```python
# backend/app/database.py

from collections.abc import AsyncGenerator
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from sqlalchemy.orm import DeclarativeBase
from app.config import settings

# Создаём подключение к PostgreSQL (один раз при старте приложения)
engine = create_async_engine(
    settings.database_url,    # "postgresql+asyncpg://..."
    echo=settings.debug,      # SQL-логирование в debug-режиме
)

# Фабрика сессий (создаёт новую сессию для каждого запроса)
async_session_maker = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,    # Объекты остаются доступны после commit
)


class Base(DeclarativeBase):
    """Базовый класс для ORM-моделей."""
    pass


async def get_db() -> AsyncGenerator[AsyncSession, None]:
    """Зависимость: предоставляет асинхронную сессию БД.

    Жизненный цикл:
    1. Запрос приходит -> создаётся сессия
    2. Эндпоинт использует сессию (SELECT, INSERT, UPDATE...)
    3. Запрос завершается -> сессия закрывается

    yield гарантирует закрытие даже при ошибке.
    """
    async with async_session_maker() as session:
        try:
            yield session         # Эндпоинт получает session
        finally:
            await session.close()  # Всегда закрываем!
```

### get_current_user -- авторизация через DI

```python
# backend/app/routers/deps.py

from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.models.user import User
from app.services.auth import AuthService

# HTTPBearer -- извлекает Bearer token из заголовка Authorization
security = HTTPBearer()


async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: AsyncSession = Depends(get_db),
) -> User:
    """Зависимость: получает текущего авторизованного пользователя.

    Цепочка зависимостей:
    1. security -> извлекает "Bearer eyJhbGc..." из заголовка
    2. get_db -> предоставляет сессию PostgreSQL
    3. get_current_user -> декодирует JWT, ищет пользователя в БД

    Если токен невалидный или пользователь не найден --
    выбрасывает HTTPException 401.
    Если всё OK -- возвращает объект User.

    Любой эндпоинт с Depends(get_current_user) автоматически
    требует авторизации!
    """
    token = credentials.credentials
    auth_service = AuthService(db)

    # 1. Декодируем JWT-токен
    payload = auth_service.decode_token(token)
    if not payload:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or expired token",
        )

    # 2. Проверяем тип токена (access, не refresh)
    if payload.get("type") != "access":
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid token type",
        )

    # 3. Ищем пользователя в БД
    user_id = int(payload.get("sub"))
    user = await auth_service.get_user_by_id(user_id)

    if not user:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="User not found",
        )

    return user  # Возвращаем User -- эндпоинт получит его через Depends
```

### Как зависимости используются в роутерах

```python
# backend/app/routers/medications.py

from fastapi import APIRouter, Depends, HTTPException, status, Query
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.models.user import User
from app.routers.deps import get_current_user
from app.schemas.medication import (
    MedicationCreate, MedicationUpdate,
    MedicationResponse, MedicationListResponse,
)
from app.services.medication import MedicationService

router = APIRouter()


@router.get("", response_model=MedicationListResponse)
async def get_medications(
    # ── Query-параметр (обычный параметр FastAPI) ──
    is_active: bool | None = Query(None),

    # ── Зависимость: сессия БД ──
    db: AsyncSession = Depends(get_db),

    # ── Зависимость: текущий пользователь ──
    # Если нет токена или токен невалидный -> 401
    current_user: User = Depends(get_current_user),
) -> MedicationListResponse:
    """Получить все лекарства пользователя.

    Что происходит при вызове:

    GET /api/v1/medications?is_active=true
    Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...

    FastAPI:
    1. Парсит is_active из query -> True
    2. Вызывает get_db() -> session
    3. Извлекает Bearer token -> credentials
    4. Вызывает get_current_user(credentials, session) -> user
    5. Вызывает get_medications(is_active=True, db=session, current_user=user)
    6. После ответа: закрывает session (yield cleanup)
    """
    service = MedicationService(db)
    medications = await service.get_all(current_user.id, is_active)
    return MedicationListResponse(
        data=[MedicationResponse.model_validate(m) for m in medications],
        meta={"total": len(medications)},
    )


@router.post("", response_model=MedicationResponse, status_code=status.HTTP_201_CREATED)
async def create_medication(
    data: MedicationCreate,                         # Request Body (Pydantic)
    db: AsyncSession = Depends(get_db),             # DI: сессия БД
    current_user: User = Depends(get_current_user), # DI: авторизация
) -> MedicationResponse:
    """Создать новое лекарство.

    POST /api/v1/medications
    Authorization: Bearer eyJhbGc...
    Content-Type: application/json
    {"name": "Витамин D", "type": "vitamin", "dosage": "500 мг"}

    Три источника данных в одном эндпоинте:
    - data -- из тела запроса (JSON)
    - db -- из DI (get_db)
    - current_user -- из DI (get_current_user)
    """
    service = MedicationService(db)
    medication = await service.create(data, current_user.id)
    return MedicationResponse.model_validate(medication)
```

### Полная карта зависимостей IsterApp

```
┌─────────────────────────────────────────────────────┐
│                    IsterApp API                       │
│                                                       │
│  /api/v1/auth/register                               │
│  └── db = Depends(get_db)                            │
│                                                       │
│  /api/v1/auth/login                                  │
│  └── db = Depends(get_db)                            │
│                                                       │
│  /api/v1/auth/refresh                                │
│  └── db = Depends(get_db)                            │
│                                                       │
│  /api/v1/auth/logout                                 │
│  └── current_user = Depends(get_current_user)        │
│      ├── credentials = Depends(security)             │
│      └── db = Depends(get_db)                        │
│                                                       │
│  /api/v1/medications/*                               │
│  ├── db = Depends(get_db)                            │
│  └── current_user = Depends(get_current_user)        │
│      ├── credentials = Depends(security)             │
│      └── db = Depends(get_db) [кэшировано]           │
│                                                       │
│  /api/v1/schedules/*                                 │
│  ├── db = Depends(get_db)                            │
│  └── current_user = Depends(get_current_user)        │
│      ├── credentials = Depends(security)             │
│      └── db = Depends(get_db) [кэшировано]           │
│                                                       │
│  /api/v1/intakes/*                                   │
│  ├── db = Depends(get_db)                            │
│  └── current_user = Depends(get_current_user)        │
│      ├── credentials = Depends(security)             │
│      └── db = Depends(get_db) [кэшировано]           │
│                                                       │
└─────────────────────────────────────────────────────┘
```

Обратите внимание:
- **auth/register** и **auth/login** -- публичные (нет get_current_user)
- **Все остальные** -- защищённые (требуют JWT-токен)
- **get_db** используется везде -- единый способ доступа к базе данных
- В цепочке `get_medications -> get_current_user -> get_db` сессия создаётся **один раз**

---

## Частые ошибки

### 1. Забыли Depends() -- передали функцию напрямую

```python
# НЕПРАВИЛЬНО -- get_db вызовется ОДИН раз при импорте
@app.get("/medications")
async def get_medications(db = get_db()):  # Вызвали get_db() сразу!
    pass

# ПРАВИЛЬНО -- Depends() вызывает get_db() при КАЖДОМ запросе
@app.get("/medications")
async def get_medications(db: AsyncSession = Depends(get_db)):
    pass
```

### 2. Зависимость с yield без finally

```python
# ОПАСНО -- сессия не закроется при ошибке
async def get_db_bad():
    session = async_session_maker()
    yield session
    await session.close()  # Не выполнится при ошибке!

# БЕЗОПАСНО -- finally гарантирует закрытие
async def get_db_good():
    async with async_session_maker() as session:
        try:
            yield session
        finally:
            await session.close()  # Всегда выполнится!
```

### 3. Попытка использовать yield дважды

```python
# НЕПРАВИЛЬНО -- yield в зависимости можно использовать только ОДИН раз
async def get_two_things():
    yield "first"     # OK
    yield "second"    # ОШИБКА! FastAPI не поддерживает несколько yield

# ПРАВИЛЬНО -- верните кортеж или объект
async def get_two_things():
    first = await get_first()
    second = await get_second()
    yield (first, second)  # Один yield с двумя значениями
```

### 4. Круговые зависимости

```python
# ПРОБЛЕМА -- A зависит от B, B зависит от A
async def dependency_a(b = Depends(dependency_b)):
    pass

async def dependency_b(a = Depends(dependency_a)):
    pass
# FastAPI: ошибка! Бесконечный цикл зависимостей.

# РЕШЕНИЕ -- реструктурируйте: выделите общую зависимость
async def common_dependency():
    pass

async def dependency_a(common = Depends(common_dependency)):
    pass

async def dependency_b(common = Depends(common_dependency)):
    pass
```

### 5. Подмена зависимостей не работает

```python
# НЕПРАВИЛЬНО -- подменяем ПОСЛЕ создания роутеров
# (роутеры уже "запомнили" оригинальную зависимость)
app.include_router(router)
app.dependency_overrides[get_db] = override_get_db  # Может не сработать

# ПРАВИЛЬНО -- подменяем ДО первого запроса
app.dependency_overrides[get_db] = override_get_db
# Теперь отправляем запросы -- подмена работает

# Не забудьте очистить после тестов!
app.dependency_overrides.clear()
```

---

## Практика

### Задание 1: Простая зависимость (уровень: начинающий)

Создайте зависимость для логирования запросов:

```python
from fastapi import Depends, Request


async def log_request(request: Request) -> dict:
    """Зависимость: логирует метод и URL каждого запроса.
    Возвращает dict с информацией о запросе.
    """
    # Ваш код: распечатайте request.method и request.url
    # Верните {"method": ..., "url": ..., "timestamp": ...}
    pass


@app.get("/medications")
async def get_medications(
    request_info: dict = Depends(log_request),
):
    return {"request": request_info, "data": []}
```

### Задание 2: Цепочка зависимостей (уровень: средний)

Реализуйте систему проверки прав доступа:

```python
# 1. get_current_user -- возвращает пользователя (имитация)
# 2. require_active_user -- проверяет, что пользователь активен
# 3. require_admin -- проверяет, что пользователь -- администратор
# Каждая зависимость использует предыдущую через Depends

async def get_current_user() -> dict:
    """Имитация: возвращает тестового пользователя."""
    pass

async def require_active_user(
    user: dict = Depends(get_current_user),
) -> dict:
    """Проверяет, что user["is_active"] == True."""
    pass

async def require_admin(
    user: dict = Depends(require_active_user),
) -> dict:
    """Проверяет, что user["role"] == "admin"."""
    pass
```

### Задание 3: DI для тестирования (уровень: продвинутый)

Напишите тесты для эндпоинтов IsterApp с подменёнными зависимостями:

```python
import pytest
from httpx import AsyncClient, ASGITransport
from app.main import app
from app.database import get_db
from app.routers.deps import get_current_user
from app.models.user import User


# 1. Создайте override_get_db с SQLite в памяти
# 2. Создайте override_get_current_user с тестовым пользователем
# 3. Напишите тесты:
#    - test_get_medications_empty -- GET /medications возвращает пустой список
#    - test_create_medication -- POST /medications создаёт лекарство
#    - test_get_medication_not_found -- GET /medications/999 возвращает 404

@pytest.mark.asyncio
async def test_get_medications_empty():
    """Тест: получение пустого списка лекарств."""
    # Ваш код
    pass
```

---

## Что дальше

Dependency Injection -- это клей, который связывает все части FastAPI-приложения.
Теперь вы понимаете полную картину:

```
Полная архитектура IsterApp backend:

┌──────────────────────────────────────────────────┐
│ HTTP-запрос от Flutter-приложения                  │
└──────────┬───────────────────────────────────────┘
           │
           ▼
┌──────────────────┐
│    FastAPI        │  Урок 4: Маршруты, CORS, Middleware
│    (main.py)      │
└──────────┬───────┘
           │
           ▼
┌──────────────────┐
│  Pydantic         │  Урок 5: Валидация входных данных
│  (schemas/)       │
└──────────┬───────┘
           │
           ▼
┌──────────────────┐
│  Depends()        │  Урок 6: DI -- get_db, get_current_user
│  (routers/deps)   │        (этот урок!)
└──────────┬───────┘
           │
           ▼
┌──────────────────┐
│  Services         │  Бизнес-логика (async/await)
│  (services/)      │  Урок 2: Асинхронность
└──────────┬───────┘
           │
           ▼
┌──────────────────┐
│  SQLAlchemy       │  ORM-модели с типизацией
│  (models/)        │  Урок 3: Типизация
└──────────┬───────┘
           │
           ▼
┌──────────────────┐
│  PostgreSQL       │  База данных
└──────────────────┘
```

Вы изучили все основные концепции Python-бэкенда! Следующие темы для
углубления:

- **SQLAlchemy и работа с БД** -- ORM, миграции (Alembic), сложные запросы
- **Тестирование** -- pytest, pytest-asyncio, тестирование API
- **Docker** -- контейнеризация, docker-compose
- **Безопасность** -- CORS, rate limiting, HTTPS

### Полезные ресурсы

- [FastAPI Dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/) -- официальный туториал
- [FastAPI Security](https://fastapi.tiangolo.com/tutorial/security/) -- авторизация
- [FastAPI Testing](https://fastapi.tiangolo.com/tutorial/testing/) -- тестирование
- [Dependency Injection (Wikipedia)](https://en.wikipedia.org/wiki/Dependency_injection) -- теория паттерна

---

*Это последний урок раздела "Python и серверная часть". Для продолжения обучения
вернитесь к [списку уроков](../README.md).*
