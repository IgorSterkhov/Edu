# FastAPI -- современный веб-фреймворк

## Что вы узнаете

В этом уроке мы разберём:

- Почему FastAPI: скорость, автодокументация, типизация
- Установка и создание первого приложения
- Декораторы маршрутов: @app.get, @app.post, @app.put, @app.delete
- Path-параметры и Query-параметры
- Request Body и Response Model
- Автогенерация документации (Swagger UI, ReDoc)
- Middleware (промежуточные обработчики)
- CORS (Cross-Origin Resource Sharing)
- Lifespan (события запуска/остановки)
- Как устроен API в IsterApp: роуты medications, schedules, intakes

---

## Простыми словами

Представьте ресторан. У ресторана есть:

- **Меню** -- список блюд, которые можно заказать (API-документация)
- **Официант** -- принимает заказы и приносит блюда (маршруты/роуты)
- **Кухня** -- готовит блюда (бизнес-логика)
- **Правила** -- "бронирование обязательно" (middleware, авторизация)

FastAPI -- это "конструктор ресторана". Вы описываете меню (эндпоинты),
официант автоматически проверяет заказ (валидация), а меню красиво
печатается само (Swagger UI).

```
┌────────────────────────────────────────────────────┐
│                     FastAPI                         │
│                                                     │
│  Клиент             Сервер                          │
│  (Браузер/App)      (Python)                        │
│                                                     │
│    GET /medications  ──────>  @app.get("/meds")     │
│                               │                     │
│                               ├─ Валидация (auto)   │
│                               ├─ Авторизация        │
│                               ├─ Бизнес-логика      │
│                               └─ Ответ (JSON)       │
│                                     │               │
│    {"data": [...]}  <──────────────┘               │
│                                                     │
│    /docs             ──────>  Swagger UI (auto!)    │
│                                                     │
└────────────────────────────────────────────────────┘
```

**Главное преимущество FastAPI**: вы пишете обычный Python-код с типами,
а фреймворк автоматически делает всё остальное -- валидацию, документацию,
сериализацию.

---

## Как это работает

### Архитектура FastAPI-приложения

```
┌───────────────────────────────────────────────────────┐
│                     FastAPI App                        │
│                                                        │
│  ┌─────────────┐                                       │
│  │  Middleware  │  <-- CORS, логирование, авторизация  │
│  └──────┬──────┘                                       │
│         │                                              │
│  ┌──────▼──────┐                                       │
│  │   Router    │  <-- Маршрутизация запросов           │
│  │  /api/v1/   │                                       │
│  └──────┬──────┘                                       │
│         │                                              │
│  ┌──────▼──────────────────────────────────────┐       │
│  │            Эндпоинты (handlers)             │       │
│  │                                              │       │
│  │  GET  /medications     -> get_medications()  │       │
│  │  POST /medications     -> create_medication()│       │
│  │  GET  /medications/:id -> get_medication()   │       │
│  │  PUT  /medications/:id -> update_medication()│       │
│  │  DELETE /medications/:id -> delete()         │       │
│  └──────┬──────────────────────────────────────┘       │
│         │                                              │
│  ┌──────▼──────┐  ┌──────────────┐                     │
│  │  Pydantic   │  │  Depends()   │                     │
│  │  Валидация  │  │  Зависимости │                     │
│  └─────────────┘  └──────────────┘                     │
│                                                        │
├────────────────────────────────────────────────────────┤
│  Uvicorn (ASGI-сервер) -- запускает приложение        │
└────────────────────────────────────────────────────────┘
```

### Жизненный цикл HTTP-запроса

```
Клиент                    FastAPI                     PostgreSQL
  │                          │                            │
  │  POST /api/v1/medications│                            │
  │  Body: {"name": "Вит D"} │                            │
  │─────────────────────────>│                            │
  │                          │                            │
  │                   1. Middleware (CORS)                 │
  │                   2. Маршрутизация                    │
  │                   3. Depends(get_db)                  │
  │                   4. Depends(get_current_user)        │
  │                   5. Валидация Body (Pydantic)        │
  │                   6. Выполнение функции               │
  │                          │                            │
  │                          │  INSERT INTO medications   │
  │                          │───────────────────────────>│
  │                          │                            │
  │                          │  OK, id=42                 │
  │                          │<───────────────────────────│
  │                          │                            │
  │                   7. Сериализация ответа              │
  │                          │                            │
  │  201 Created             │                            │
  │  {"id": 42, "name": ...} │                            │
  │<─────────────────────────│                            │
```

---

## Примеры

### 1. Первое приложение -- Hello World

```python
# Установка:
# pip install fastapi uvicorn

# Файл: main.py

from fastapi import FastAPI

# Создаём экземпляр приложения
app = FastAPI(
    title="My First API",          # Название в документации
    description="Learning FastAPI", # Описание
    version="0.1.0",               # Версия
)


# Декоратор @app.get создаёт маршрут для GET-запроса
@app.get("/")
async def root():
    """Главная страница.

    Docstring автоматически становится описанием
    в Swagger-документации.
    """
    return {"message": "Привет, мир!"}


@app.get("/health")
async def health_check():
    """Проверка здоровья сервера."""
    return {"status": "healthy"}
```

```bash
# Запуск сервера:
uvicorn main:app --reload

# main   -- имя файла (main.py)
# app    -- имя переменной FastAPI
# --reload -- авто-перезагрузка при изменении кода

# Результат:
# INFO:     Uvicorn running on http://127.0.0.1:8000
# INFO:     Started reloader process

# Теперь откройте в браузере:
# http://127.0.0.1:8000        -- {"message": "Привет, мир!"}
# http://127.0.0.1:8000/docs   -- Swagger UI (интерактивная документация!)
# http://127.0.0.1:8000/redoc  -- ReDoc (альтернативная документация)
```

### 2. Декораторы маршрутов -- CRUD операции

```python
from fastapi import FastAPI, HTTPException, status

app = FastAPI()

# Имитация базы данных (в реальности -- PostgreSQL)
medications_db = {
    1: {"id": 1, "name": "Витамин D", "dosage": "500 мг", "is_active": True},
    2: {"id": 2, "name": "Омега-3", "dosage": "1000 мг", "is_active": True},
}
next_id = 3


# ═══════════════════════════════════════════════
# GET -- получение данных (чтение)
# ═══════════════════════════════════════════════

@app.get("/medications")
async def get_medications():
    """Получить список всех лекарств."""
    return {"data": list(medications_db.values())}


# ═══════════════════════════════════════════════
# POST -- создание данных
# ═══════════════════════════════════════════════

@app.post("/medications", status_code=status.HTTP_201_CREATED)
async def create_medication(name: str, dosage: str):
    """Создать новое лекарство."""
    global next_id
    medication = {
        "id": next_id,
        "name": name,
        "dosage": dosage,
        "is_active": True,
    }
    medications_db[next_id] = medication
    next_id += 1
    return medication


# ═══════════════════════════════════════════════
# PUT -- полное обновление данных
# ═══════════════════════════════════════════════

@app.put("/medications/{medication_id}")
async def update_medication(medication_id: int, name: str, dosage: str):
    """Обновить лекарство."""
    if medication_id not in medications_db:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Лекарство не найдено",
        )
    medications_db[medication_id].update({"name": name, "dosage": dosage})
    return medications_db[medication_id]


# ═══════════════════════════════════════════════
# DELETE -- удаление данных
# ═══════════════════════════════════════════════

@app.delete("/medications/{medication_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_medication(medication_id: int):
    """Удалить лекарство."""
    if medication_id not in medications_db:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Лекарство не найдено",
        )
    del medications_db[medication_id]
    # 204 No Content -- тело ответа пустое
```

### 3. Path-параметры и Query-параметры

```python
from fastapi import FastAPI, Query, Path

app = FastAPI()


# ═══════════════════════════════════════════════
# Path-параметры -- часть URL-пути
# ═══════════════════════════════════════════════

@app.get("/medications/{medication_id}")
async def get_medication(
    medication_id: int = Path(
        ...,                            # ... означает обязательный
        title="ID лекарства",
        description="Уникальный идентификатор",
        ge=1,                           # >= 1 (greater or equal)
    )
):
    """Получить лекарство по ID.

    URL: /medications/42
    medication_id будет равен 42 (автоматически преобразован в int)
    """
    return {"id": medication_id}


# Несколько path-параметров
@app.get("/users/{user_id}/medications/{medication_id}")
async def get_user_medication(user_id: int, medication_id: int):
    """URL: /users/1/medications/42"""
    return {"user_id": user_id, "medication_id": medication_id}


# ═══════════════════════════════════════════════
# Query-параметры -- после ? в URL
# ═══════════════════════════════════════════════

@app.get("/medications")
async def get_medications(
    # Необязательный параметр с значением по умолчанию
    is_active: bool | None = Query(
        None,
        description="Фильтр по активности",
    ),
    # Параметры пагинации
    skip: int = Query(
        0,
        ge=0,
        description="Сколько записей пропустить",
    ),
    limit: int = Query(
        20,
        ge=1,
        le=100,
        description="Максимум записей (1-100)",
    ),
    # Поиск по имени
    search: str | None = Query(
        None,
        min_length=2,
        max_length=50,
        description="Поиск по названию",
    ),
):
    """Получить список лекарств с фильтрацией.

    URL: /medications?is_active=true&skip=0&limit=10&search=витамин

    FastAPI автоматически:
    1. Преобразует "true" -> True (bool)
    2. Преобразует "0" -> 0 (int)
    3. Проверяет ограничения (ge, le, min_length, max_length)
    4. Возвращает 422 с описанием ошибки, если что-то не так
    """
    return {
        "is_active": is_active,
        "skip": skip,
        "limit": limit,
        "search": search,
    }
```

```
Разница между Path и Query:

  GET /medications/42?is_active=true&limit=10
      ───────────────  ──────────────────────
         Path: /42        Query: ?key=value

  Path-параметры -- ОБЯЗАТЕЛЬНЫЕ, часть URL
  Query-параметры -- НЕОБЯЗАТЕЛЬНЫЕ, после ?
```

### 4. Request Body и Response Model

```python
from fastapi import FastAPI, status
from pydantic import BaseModel, ConfigDict
from datetime import datetime
from enum import Enum

app = FastAPI()


# ═══════════════════════════════════════════════
# Pydantic-модели для Request и Response
# ═══════════════════════════════════════════════

class MedicationType(str, Enum):
    MEDICINE = "medicine"
    SUPPLEMENT = "supplement"
    VITAMIN = "vitamin"


# Модель для входных данных (тело запроса)
class MedicationCreate(BaseModel):
    name: str
    type: MedicationType = MedicationType.MEDICINE
    dosage: str | None = None
    notes: str | None = None


# Модель для ответа (что возвращаем клиенту)
class MedicationResponse(BaseModel):
    id: int
    name: str
    type: MedicationType
    dosage: str | None
    notes: str | None
    is_active: bool
    created_at: datetime

    model_config = ConfigDict(from_attributes=True)


# ═══════════════════════════════════════════════
# Эндпоинт с Request Body и Response Model
# ═══════════════════════════════════════════════

@app.post(
    "/medications",
    response_model=MedicationResponse,       # Схема ответа
    status_code=status.HTTP_201_CREATED,     # Код ответа
    summary="Создать лекарство",             # Краткое описание
    description="Создаёт новое лекарство для текущего пользователя",
)
async def create_medication(
    data: MedicationCreate,   # FastAPI автоматически:
                                # 1. Читает JSON из тела запроса
                                # 2. Валидирует по схеме MedicationCreate
                                # 3. Возвращает 422 при ошибке валидации
) -> MedicationResponse:
    """
    Что происходит при запросе:

    POST /medications
    Content-Type: application/json

    {
        "name": "Витамин D",
        "type": "vitamin",
        "dosage": "500 мг"
    }

    FastAPI:
    1. Парсит JSON -> dict
    2. Создаёт MedicationCreate(name="Витамин D", type="vitamin", ...)
    3. Если поле "type" = "invalid" -> 422 Unprocessable Entity
    4. Передаёт объект data в функцию
    """
    # Имитация создания в БД
    medication = MedicationResponse(
        id=1,
        name=data.name,
        type=data.type,
        dosage=data.dosage,
        notes=data.notes,
        is_active=True,
        created_at=datetime.utcnow(),
    )
    return medication


# response_model фильтрует ответ!
# Даже если объект содержит лишние поля (например, password_hash),
# FastAPI вернёт только поля, описанные в MedicationResponse.
```

### 5. Автогенерация документации

```python
from fastapi import FastAPI

app = FastAPI(
    title="IsterApp API",
    description="""
    API для учёта лекарств и БАДов.

    ## Возможности

    * **Лекарства** -- добавление, редактирование, удаление
    * **Расписания** -- планирование приёма
    * **Записи приёма** -- фиксация факта приёма

    ## Авторизация

    Используется JWT (Bearer token).
    """,
    version="1.0.0",
    docs_url="/docs",           # URL для Swagger UI
    redoc_url="/redoc",         # URL для ReDoc
    openapi_url="/openapi.json", # URL для OpenAPI-спецификации
)
```

```
После запуска:

http://localhost:8000/docs      -- Swagger UI
┌──────────────────────────────────────────────┐
│  IsterApp API                         v1.0.0 │
│                                              │
│  ▼ auth                                      │
│    POST /api/v1/auth/register                │
│    POST /api/v1/auth/login                   │
│    POST /api/v1/auth/refresh                 │
│                                              │
│  ▼ medications                               │
│    GET  /api/v1/medications      (список)    │
│    POST /api/v1/medications      (создать)   │
│    GET  /api/v1/medications/{id} (получить)  │
│    PUT  /api/v1/medications/{id} (обновить)  │
│    DELETE /api/v1/medications/{id} (удалить) │
│                                              │
│  Каждый эндпоинт можно "Try it out" --       │
│  отправить реальный запрос прямо из браузера │
└──────────────────────────────────────────────┘
```

### 6. Middleware -- промежуточные обработчики

```python
import time
from fastapi import FastAPI, Request

app = FastAPI()


# Middleware -- код, который выполняется ДО и ПОСЛЕ каждого запроса
@app.middleware("http")
async def add_process_time_header(request: Request, call_next):
    """Измеряет время обработки каждого запроса.

    Порядок выполнения:
    1. Клиент отправляет запрос
    2. Middleware ПЕРЕД (код до call_next)
    3. Обработка эндпоинта
    4. Middleware ПОСЛЕ (код после call_next)
    5. Ответ клиенту
    """
    start_time = time.time()

    # call_next -- передаёт запрос следующему обработчику
    response = await call_next(request)

    # Добавляем заголовок с временем обработки
    process_time = time.time() - start_time
    response.headers["X-Process-Time"] = str(round(process_time, 4))

    return response


# Логирование запросов
@app.middleware("http")
async def log_requests(request: Request, call_next):
    """Логирует каждый входящий запрос."""
    print(f"[{request.method}] {request.url}")
    response = await call_next(request)
    print(f"  -> Статус: {response.status_code}")
    return response
```

```
Порядок middleware (стек):

Запрос ──> Middleware 1 (логирование)
                │
                ▼
           Middleware 2 (время)
                │
                ▼
           Middleware 3 (CORS)
                │
                ▼
           Эндпоинт (обработка)
                │
                ▼
           Middleware 3 (CORS headers)
                │
                ▼
           Middleware 2 (X-Process-Time)
                │
                ▼
           Middleware 1 (лог ответа)
                │
Ответ <────────┘
```

### 7. CORS -- Cross-Origin Resource Sharing

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

# CORS нужен, когда фронтенд (Flutter Web, React) и бэкенд
# работают на РАЗНЫХ доменах/портах.
# Без CORS браузер заблокирует запросы с фронтенда.

app.add_middleware(
    CORSMiddleware,
    # Какие домены могут отправлять запросы
    allow_origins=[
        "http://localhost:3000",    # Flutter Web (разработка)
        "https://isterapp.com",     # Продакшен
    ],
    # allow_origins=["*"]  -- разрешить ВСЕ домены (только для разработки!)

    allow_credentials=True,          # Разрешить cookies и авторизацию
    allow_methods=["*"],             # Разрешить все HTTP-методы
    allow_headers=["*"],             # Разрешить все заголовки
)
```

```
Без CORS:

Flutter Web (localhost:3000) ──> FastAPI (localhost:8000)
                                        │
                              Браузер: "ЗАБЛОКИРОВАНО!
                              Разные домены!"

С CORS:

Flutter Web (localhost:3000) ──> FastAPI (localhost:8000)
                                        │
                              Браузер: "FastAPI разрешил
                              запросы с localhost:3000. OK!"
```

### 8. Router -- группировка маршрутов

```python
from fastapi import APIRouter, FastAPI

# APIRouter -- как мини-приложение FastAPI
# Каждый модуль имеет свой роутер

# ═══ Роутер для лекарств ═══
medications_router = APIRouter()

@medications_router.get("")
async def get_medications():
    return {"data": []}

@medications_router.post("")
async def create_medication():
    return {"id": 1}


# ═══ Роутер для расписаний ═══
schedules_router = APIRouter()

@schedules_router.get("")
async def get_schedules():
    return {"data": []}


# ═══ Главное приложение ═══
app = FastAPI()

# Подключаем роутеры с префиксами
app.include_router(
    medications_router,
    prefix="/api/v1/medications",  # Все маршруты получат этот префикс
    tags=["medications"],          # Группировка в документации
)

app.include_router(
    schedules_router,
    prefix="/api/v1/schedules",
    tags=["schedules"],
)

# Результат:
# GET  /api/v1/medications     -> get_medications()
# POST /api/v1/medications     -> create_medication()
# GET  /api/v1/schedules       -> get_schedules()
```

### 9. Lifespan -- события запуска и остановки

```python
from contextlib import asynccontextmanager
from fastapi import FastAPI


@asynccontextmanager
async def lifespan(app: FastAPI):
    """Код, выполняемый при запуске и остановке приложения.

    Код ДО yield -- выполняется при ЗАПУСКЕ (startup).
    Код ПОСЛЕ yield -- выполняется при ОСТАНОВКЕ (shutdown).
    """
    # ── STARTUP ──
    print("Приложение запускается...")
    # Можно инициализировать подключения к БД, кэш, и т.д.

    yield  # Приложение работает

    # ── SHUTDOWN ──
    print("Приложение останавливается...")
    # Закрываем подключения, сохраняем состояние


app = FastAPI(lifespan=lifespan)
```

---

## Пример из IsterApp

### Главный файл -- main.py

```python
# backend/app/main.py

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from app.config import settings
from app.routers import auth, medications, schedules, intakes

# Создаём приложение FastAPI
app = FastAPI(
    title="IsterApp API",
    description="API for medication and supplement tracking",
    version="1.0.0",
    docs_url="/docs",       # Swagger UI
    redoc_url="/redoc",     # ReDoc
)

# CORS -- разрешаем запросы от Flutter-приложения
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],     # В продакшене: конкретные домены
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Подключаем роутеры -- каждый модуль отвечает за свою область
app.include_router(
    auth.router,
    prefix=f"{settings.api_v1_prefix}/auth",        # /api/v1/auth
    tags=["auth"],
)
app.include_router(
    medications.router,
    prefix=f"{settings.api_v1_prefix}/medications",  # /api/v1/medications
    tags=["medications"],
)
app.include_router(
    schedules.router,
    prefix=f"{settings.api_v1_prefix}/schedules",    # /api/v1/schedules
    tags=["schedules"],
)
app.include_router(
    intakes.router,
    prefix=f"{settings.api_v1_prefix}/intakes",      # /api/v1/intakes
    tags=["intakes"],
)


@app.get("/health")
async def health_check():
    """Проверка здоровья сервера."""
    return {"status": "healthy"}
```

### Роутер medications -- полный CRUD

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
    is_active: bool | None = Query(None),          # Query-параметр (фильтр)
    db: AsyncSession = Depends(get_db),            # DI: сессия БД
    current_user: User = Depends(get_current_user), # DI: авторизованный юзер
) -> MedicationListResponse:
    """Получить все лекарства текущего пользователя.

    Что делает FastAPI:
    1. Проверяет JWT-токен (get_current_user)
    2. Создаёт сессию БД (get_db)
    3. Парсит query-параметр is_active
    4. Вызывает эту функцию
    5. Сериализует результат по MedicationListResponse
    """
    service = MedicationService(db)
    medications = await service.get_all(current_user.id, is_active)
    return MedicationListResponse(
        data=[MedicationResponse.model_validate(m) for m in medications],
        meta={"total": len(medications)},
    )


@router.post("", response_model=MedicationResponse, status_code=status.HTTP_201_CREATED)
async def create_medication(
    data: MedicationCreate,                         # Request Body (JSON)
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
) -> MedicationResponse:
    """Создать новое лекарство.

    Пример запроса:
    POST /api/v1/medications
    Authorization: Bearer <jwt-token>
    Content-Type: application/json

    {
        "name": "Витамин D",
        "type": "vitamin",
        "dosage": "500 мг"
    }
    """
    service = MedicationService(db)
    medication = await service.create(data, current_user.id)
    return MedicationResponse.model_validate(medication)


@router.get("/{medication_id}", response_model=MedicationResponse)
async def get_medication(
    medication_id: int,                              # Path-параметр
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
) -> MedicationResponse:
    """Получить лекарство по ID.

    GET /api/v1/medications/42
    medication_id = 42 (автоматически из URL)
    """
    service = MedicationService(db)
    medication = await service.get_by_id(medication_id, current_user.id)
    if not medication:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Medication not found",
        )
    return MedicationResponse.model_validate(medication)


@router.put("/{medication_id}", response_model=MedicationResponse)
async def update_medication(
    medication_id: int,                              # Path-параметр
    data: MedicationUpdate,                          # Request Body
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
) -> MedicationResponse:
    """Обновить лекарство."""
    service = MedicationService(db)
    medication = await service.get_by_id(medication_id, current_user.id)
    if not medication:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Medication not found",
        )
    medication = await service.update(medication, data)
    return MedicationResponse.model_validate(medication)


@router.delete("/{medication_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_medication(
    medication_id: int,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
) -> None:
    """Удалить лекарство (мягкое удаление -- is_active=False)."""
    service = MedicationService(db)
    medication = await service.get_by_id(medication_id, current_user.id)
    if not medication:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Medication not found",
        )
    await service.delete(medication)
```

### Роутер auth -- авторизация

```python
# backend/app/routers/auth.py

from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.schemas.user import UserCreate, UserResponse, Token, RefreshTokenRequest
from app.services.auth import AuthService

router = APIRouter()


@router.post("/register", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def register(data: UserCreate, db: AsyncSession = Depends(get_db)):
    """Регистрация нового пользователя.

    POST /api/v1/auth/register
    {"email": "igor@example.com", "password": "secret123"}

    Pydantic (EmailStr) автоматически проверит, что email валиден.
    """
    auth_service = AuthService(db)
    existing = await auth_service.get_user_by_email(data.email)
    if existing:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Email already registered",
        )
    user = await auth_service.register(data)
    return UserResponse.model_validate(user)


@router.post("/login", response_model=Token)
async def login(data: UserCreate, db: AsyncSession = Depends(get_db)):
    """Авторизация -- получение JWT-токенов.

    POST /api/v1/auth/login
    {"email": "igor@example.com", "password": "secret123"}

    Ответ: {"access_token": "...", "refresh_token": "...", "token_type": "bearer"}
    """
    auth_service = AuthService(db)
    user = await auth_service.authenticate(data.email, data.password)
    if not user:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid credentials",
        )
    return auth_service.create_tokens(user.id)
```

### Карта всех эндпоинтов IsterApp

```
IsterApp API v1.0.0
│
├── /health                          GET     Проверка здоровья
│
├── /api/v1/auth/
│   ├── /register                    POST    Регистрация
│   ├── /login                       POST    Авторизация (получение токенов)
│   ├── /refresh                     POST    Обновление токенов
│   └── /logout                      POST    Выход (клиент удаляет токены)
│
├── /api/v1/medications/
│   ├── /                            GET     Список лекарств (+ фильтр is_active)
│   ├── /                            POST    Создать лекарство
│   ├── /{medication_id}             GET     Получить по ID
│   ├── /{medication_id}             PUT     Обновить
│   └── /{medication_id}             DELETE  Удалить (мягкое)
│
├── /api/v1/schedules/
│   ├── /                            GET     Список расписаний (+ фильтр medication_id)
│   ├── /                            POST    Создать расписание
│   ├── /{schedule_id}               PUT     Обновить
│   └── /{schedule_id}               DELETE  Удалить
│
├── /api/v1/intakes/
│   ├── /today                       GET     Расписание на сегодня
│   ├── /                            GET     История приёмов (+ фильтры)
│   └── /                            POST    Записать приём
│
├── /docs                            GET     Swagger UI
└── /redoc                           GET     ReDoc
```

---

## Частые ошибки

### 1. Перепутали async def и def

```python
# def (синхронная) -- FastAPI запускает в отдельном потоке (медленнее)
@app.get("/sync")
def sync_endpoint():
    return {"mode": "sync"}

# async def (асинхронная) -- FastAPI запускает в Event Loop (быстрее)
@app.get("/async")
async def async_endpoint():
    return {"mode": "async"}

# Правило:
# - Если внутри есть await -- используйте async def
# - Если нет await -- можно и def, и async def
# - Если есть блокирующие вызовы (time.sleep, requests) -- используйте def
```

### 2. Забыли response_model -- утечка данных

```python
# ОПАСНО -- возвращаем ВСЁ, включая password_hash!
@app.get("/users/{user_id}")
async def get_user(user_id: int):
    return user  # password_hash тоже в ответе!

# БЕЗОПАСНО -- response_model фильтрует поля
@app.get("/users/{user_id}", response_model=UserResponse)
async def get_user(user_id: int):
    return user  # FastAPI вернёт только поля из UserResponse
```

### 3. 422 Unprocessable Entity -- ошибка валидации

```python
# Если клиент отправляет невалидные данные:
# POST /medications  {"name": 123, "type": "invalid"}

# FastAPI автоматически вернёт 422:
# {
#   "detail": [
#     {
#       "type": "string_type",
#       "loc": ["body", "name"],
#       "msg": "Input should be a valid string",
#     }
#   ]
# }

# Это НЕ ошибка вашего кода -- это защита Pydantic.
# Клиент должен исправить данные.
```

### 4. Порядок маршрутов имеет значение

```python
# ПРОБЛЕМА: /medications/today никогда не сработает!
@app.get("/medications/{medication_id}")  # Перехватит "today" как medication_id
async def get_medication(medication_id: int):
    pass

@app.get("/medications/today")  # Никогда не вызовется
async def get_today():
    pass

# РЕШЕНИЕ: статические маршруты ПЕРЕД динамическими
@app.get("/medications/today")       # Сначала конкретные
async def get_today():
    pass

@app.get("/medications/{medication_id}")  # Потом с параметрами
async def get_medication(medication_id: int):
    pass
```

---

## Практика

### Задание 1: Простой API (уровень: начинающий)

Создайте FastAPI-приложение с двумя эндпоинтами:

```python
from fastapi import FastAPI

app = FastAPI(title="Medication Notes API")

# GET /notes -- вернуть список заметок (имитация)
# POST /notes -- добавить заметку (принимает JSON с полем "text")
```

### Задание 2: CRUD с валидацией (уровень: средний)

Реализуйте полный CRUD для расписаний:

```python
# Pydantic-схемы для валидации:
# - ScheduleCreate: time (str, формат HH:MM), days_of_week (list[int])
# - ScheduleResponse: id, time, days_of_week, is_active

# Эндпоинты:
# GET    /schedules                -- список
# POST   /schedules                -- создать (валидация времени!)
# PUT    /schedules/{schedule_id}  -- обновить
# DELETE /schedules/{schedule_id}  -- удалить
```

### Задание 3: Middleware и фильтрация (уровень: продвинутый)

Добавьте к приложению:

1. Middleware для логирования времени обработки
2. Query-параметры для фильтрации (по дате, по типу)
3. Пагинацию (skip/limit)
4. Обработку ошибок с кастомными сообщениями

---

## Что дальше

FastAPI -- это фреймворк, который "склеивает" все компоненты: типизацию,
валидацию (Pydantic), асинхронность, зависимости (DI). Теперь углубимся
в каждый компонент.

Следующие шаги:

1. **[Pydantic -- валидация данных](05-pydantic-validation.md)** -- как устроены
   схемы MedicationCreate, UserCreate и другие
2. **[Dependency Injection](06-dependency-injection.md)** -- как работают
   Depends(get_db) и Depends(get_current_user)

### Полезные ресурсы

- [FastAPI Documentation](https://fastapi.tiangolo.com/) -- официальная документация (отличная!)
- [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/) -- пошаговый туториал
- [Swagger UI](https://swagger.io/tools/swagger-ui/) -- спецификация OpenAPI
- [Starlette](https://www.starlette.io/) -- ASGI-фреймворк, на котором построен FastAPI

---

*Следующий урок: [Pydantic -- валидация данных](05-pydantic-validation.md)*
