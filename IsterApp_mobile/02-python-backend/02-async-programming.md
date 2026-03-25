# Асинхронное программирование в Python

## Что вы узнаете

В этом уроке мы разберём:

- Чем синхронный код отличается от асинхронного
- Что такое Event Loop и как он работает
- Синтаксис async/await
- Корутины (coroutines) -- что это и зачем
- Инструменты asyncio: gather, create_task
- Когда использовать асинхронность (I/O-bound vs CPU-bound)
- Как async используется в IsterApp: эндпоинты FastAPI, работа с БД

---

## Простыми словами

### Аналогия: повар на кухне

Представьте повара в ресторане, который готовит три блюда.

**Синхронный повар** (плохой):
1. Ставит суп на плиту, стоит и ЖДЁТ 20 минут, пока закипит
2. Только потом начинает резать салат (10 минут)
3. Только потом ставит хлеб в духовку (15 минут)
4. **Итого: 45 минут**

**Асинхронный повар** (хороший):
1. Ставит суп на плиту
2. Пока суп греется, режет салат
3. Пока салат настаивается, ставит хлеб в духовку
4. Проверяет суп -- готов! Подаёт
5. **Итого: ~20 минут** (время самого долгого блюда)

```
Синхронный повар:
├── Суп ████████████████████ (20 мин)
│                            ├── Салат ██████████ (10 мин)
│                                                ├── Хлеб ███████████████ (15 мин)
│                                                                        │ = 45 мин

Асинхронный повар:
├── Суп ████████████████████ (20 мин)
├── Салат ██████████          (параллельно)
├── Хлеб ███████████████      (параллельно)
│                            │ = 20 мин (время самого долгого)
```

Повар -- это **один поток**. Он не клонируется (это не многопоточность).
Он просто умело переключается между задачами, используя время ожидания.

Именно так работает asyncio в Python -- один поток, который переключается
между задачами во время операций ожидания (сеть, диск, база данных).

---

## Как это работает

### Синхронный vs Асинхронный код

```
┌─────────────────────────────────────────────────────────┐
│                   СИНХРОННЫЙ КОД                        │
│                                                         │
│  Запрос 1 ──────────────────────> Ответ 1               │
│                                          Запрос 2 ────> │ Ответ 2
│                                                                  │
│  Каждый запрос ЖДЁТ завершения предыдущего              │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                  АСИНХРОННЫЙ КОД                        │
│                                                         │
│  Запрос 1 ──────┐                                       │
│  Запрос 2 ──┐   │   (оба отправлены, ждём)              │
│             │   │                                       │
│             └───│──> Ответ 2                            │
│                 └──> Ответ 1                            │
│                                                         │
│  Запросы отправляются НЕ ДОЖИДАЯСЬ друг друга           │
└─────────────────────────────────────────────────────────┘
```

### Event Loop -- сердце асинхронности

Event Loop (цикл событий) -- это диспетчер, который управляет задачами.
Он постоянно проверяет: "Кто из задач готов продолжить работу?"

```
┌──────────────────────────────────────────────────┐
│                  EVENT LOOP                       │
│                                                   │
│    ┌─────────────────────────────────────┐        │
│    │  Очередь задач                      │        │
│    │                                     │        │
│    │  [Задача A: запрос к БД]      ожидание│       │
│    │  [Задача B: HTTP-запрос]      ожидание│       │
│    │  [Задача C: чтение файла]     готова  │       │
│    │                                     │        │
│    └─────────────────────────────────────┘        │
│                     │                             │
│                     ▼                             │
│              Выполняет задачу C                   │
│              (она готова!)                        │
│                     │                             │
│                     ▼                             │
│              Проверяет A и B...                   │
│              A готова! Выполняет A                │
│                     │                             │
│                     ▼                             │
│              Проверяет B...                       │
│              B готова! Выполняет B                │
│                     │                             │
│                     ▼                             │
│              Все задачи завершены!                │
└──────────────────────────────────────────────────┘
```

Ключевой момент: Event Loop выполняет код **в одном потоке**. Он НЕ запускает
параллельные потоки. Он просто переключается между задачами в те моменты,
когда задача ждёт ввода-вывода (I/O).

---

## Примеры

### 1. Синхронный код vs Асинхронный код

```python
import time

# ═══════════════════════════════════════════════
# СИНХРОННЫЙ подход -- каждый запрос ждёт предыдущий
# ═══════════════════════════════════════════════

def fetch_medication_sync(medication_id: int) -> dict:
    """Имитация запроса к базе данных (синхронно)."""
    print(f"  Запрос лекарства {medication_id}...")
    time.sleep(1)  # Имитация задержки БД (1 секунда)
    return {"id": medication_id, "name": f"Лекарство {medication_id}"}


def get_all_medications_sync():
    """Получить три лекарства синхронно."""
    start = time.time()

    # Каждый запрос ждёт завершения предыдущего
    med1 = fetch_medication_sync(1)
    med2 = fetch_medication_sync(2)
    med3 = fetch_medication_sync(3)

    elapsed = time.time() - start
    print(f"Синхронно: {elapsed:.1f} сек")  # ~3 секунды!
    return [med1, med2, med3]


# ═══════════════════════════════════════════════
# АСИНХРОННЫЙ подход -- запросы выполняются параллельно
# ═══════════════════════════════════════════════

import asyncio

async def fetch_medication_async(medication_id: int) -> dict:
    """Имитация запроса к базе данных (асинхронно)."""
    print(f"  Запрос лекарства {medication_id}...")
    await asyncio.sleep(1)  # Имитация задержки -- НЕ блокирует поток
    return {"id": medication_id, "name": f"Лекарство {medication_id}"}


async def get_all_medications_async():
    """Получить три лекарства асинхронно."""
    start = time.time()

    # Все три запроса выполняются ОДНОВРЕМЕННО
    med1, med2, med3 = await asyncio.gather(
        fetch_medication_async(1),
        fetch_medication_async(2),
        fetch_medication_async(3),
    )

    elapsed = time.time() - start
    print(f"Асинхронно: {elapsed:.1f} сек")  # ~1 секунда!
    return [med1, med2, med3]


# Запуск
get_all_medications_sync()    # 3 секунды
asyncio.run(get_all_medications_async())  # 1 секунда
```

**Результат:**
```
Синхронно:
  Запрос лекарства 1...    (ждём 1 сек)
  Запрос лекарства 2...    (ждём 1 сек)
  Запрос лекарства 3...    (ждём 1 сек)
  Синхронно: 3.0 сек

Асинхронно:
  Запрос лекарства 1...    (все запущены одновременно)
  Запрос лекарства 2...
  Запрос лекарства 3...
  Асинхронно: 1.0 сек       (ждём только самый долгий)
```

### 2. async/await -- базовый синтаксис

```python
import asyncio


# async def -- объявляет КОРУТИНУ (coroutine)
# Корутина -- это функция, которая может "засыпать" и "просыпаться"
async def greet(name: str) -> str:
    """Асинхронная функция приветствия."""
    # await -- "подожди результат, но не блокируй поток"
    # Пока мы ждём, Event Loop может выполнять другие задачи
    await asyncio.sleep(0.5)  # Имитация задержки
    return f"Привет, {name}!"


# Корутину нельзя вызвать как обычную функцию!
result = greet("Игорь")
print(type(result))  # <class 'coroutine'> -- это НЕ строка!

# Правильный запуск корутины:
async def main():
    result = await greet("Игорь")  # Теперь result -- строка "Привет, Игорь!"
    print(result)

asyncio.run(main())  # Запускает Event Loop и выполняет main()
```

Важные правила:
- `async def` создаёт корутину, а не обычную функцию
- `await` можно использовать **только внутри** `async def`
- Корутина **не выполняется**, пока её не вызовут с `await` или не запустят через Event Loop

### 3. Корутины -- что происходит внутри

```python
async def prepare_medication_report(user_id: int):
    """Подготовка отчёта -- наглядная демонстрация корутин."""
    print("1. Начинаем подготовку отчёта")

    # await -- здесь корутина "засыпает" и отдаёт управление Event Loop
    medications = await fetch_medications(user_id)
    print(f"2. Получили {len(medications)} лекарств")

    # Ещё один await -- опять засыпаем
    schedules = await fetch_schedules(user_id)
    print(f"3. Получили {len(schedules)} расписаний")

    # Обработка данных -- обычный синхронный код
    # (Event Loop НЕ переключается на другие задачи здесь)
    report = compile_report(medications, schedules)
    print("4. Отчёт скомпилирован")

    return report
```

Визуализация выполнения:

```
Время:   0ms     100ms    200ms    300ms    400ms
         │        │        │        │        │
Задача:  ┌──┐    ┌──┐     ┌──┐    ┌─┐
         │1 │    │2 │     │3 │    │4│
         └┬─┘    └┬─┘     └┬─┘    └┬┘
          │       │        │       │
          ▼       ▼        ▼       ▼
          await   await    await   return
          (БД)    (БД)     (БД)

   Между "await" Event Loop выполняет другие задачи!
```

### 4. asyncio.gather -- параллельные задачи

```python
import asyncio


async def fetch_user(user_id: int) -> dict:
    """Получить данные пользователя из БД."""
    await asyncio.sleep(0.3)
    return {"id": user_id, "email": "igor@example.com"}


async def fetch_medications(user_id: int) -> list:
    """Получить лекарства пользователя из БД."""
    await asyncio.sleep(0.5)
    return [
        {"id": 1, "name": "Витамин D"},
        {"id": 2, "name": "Омега-3"},
    ]


async def fetch_schedules(user_id: int) -> list:
    """Получить расписания из БД."""
    await asyncio.sleep(0.4)
    return [
        {"id": 1, "time": "08:00"},
        {"id": 2, "time": "20:00"},
    ]


# ─── Последовательное выполнение (медленно) ───

async def get_dashboard_sequential(user_id: int):
    """Последовательные запросы: 0.3 + 0.5 + 0.4 = 1.2 сек."""
    user = await fetch_user(user_id)
    medications = await fetch_medications(user_id)
    schedules = await fetch_schedules(user_id)
    return {"user": user, "medications": medications, "schedules": schedules}


# ─── Параллельное выполнение с gather (быстро) ───

async def get_dashboard_parallel(user_id: int):
    """Параллельные запросы: max(0.3, 0.5, 0.4) = 0.5 сек."""
    user, medications, schedules = await asyncio.gather(
        fetch_user(user_id),
        fetch_medications(user_id),
        fetch_schedules(user_id),
    )
    return {"user": user, "medications": medications, "schedules": schedules}
```

```
Последовательно:
├── fetch_user ███ (0.3с)
│                  ├── fetch_medications █████ (0.5с)
│                                              ├── fetch_schedules ████ (0.4с)
│                                                                       │ = 1.2с

Параллельно (gather):
├── fetch_user ███         (0.3с)
├── fetch_medications █████ (0.5с)  <-- самый долгий определяет общее время
├── fetch_schedules ████   (0.4с)
│                    │ = 0.5с
```

### 5. asyncio.create_task -- фоновые задачи

```python
import asyncio


async def send_notification(user_id: int, message: str):
    """Отправка push-уведомления (не критично, можно в фоне)."""
    await asyncio.sleep(2)  # Имитация отправки
    print(f"Уведомление отправлено пользователю {user_id}: {message}")


async def record_intake(schedule_id: int, user_id: int):
    """Записать приём лекарства."""

    # create_task -- запускает корутину в ФОНЕ
    # Мы НЕ ждём завершения уведомления!
    notification_task = asyncio.create_task(
        send_notification(user_id, "Приём записан!")
    )

    # Основная логика выполняется сразу
    print(f"Записываем приём для расписания {schedule_id}")
    await asyncio.sleep(0.1)  # Имитация записи в БД
    print("Приём записан!")

    # Уведомление отправится позже, когда задача завершится
    # Если нужно дождаться -- используйте await notification_task
    return {"status": "ok"}


async def main():
    result = await record_intake(1, 42)
    print(f"Результат: {result}")
    # Даём время фоновой задаче завершиться
    await asyncio.sleep(3)

asyncio.run(main())
```

**Вывод:**
```
Записываем приём для расписания 1
Приём записан!
Результат: {'status': 'ok'}
Уведомление отправлено пользователю 42: Приём записан!  (через 2 секунды)
```

### 6. I/O-bound vs CPU-bound -- когда async полезен

Это критически важное различие, которое многие путают.

```python
# ═══════════════════════════════════════════════
# I/O-bound -- задача ЖДЁТ внешний ресурс
# async ИДЕАЛЬНО подходит!
# ═══════════════════════════════════════════════

async def io_bound_examples():
    """Примеры I/O-bound задач (используйте async)."""

    # Запрос к базе данных -- ждём ответ от PostgreSQL
    result = await db.execute(select(Medication))

    # HTTP-запрос -- ждём ответ от внешнего сервиса
    response = await http_client.get("https://api.example.com/data")

    # Чтение файла -- ждём данные с диска
    data = await aiofiles.open("data.json")

    # Все эти операции: процессор ПРОСТАИВАЕТ, ждёт ответ
    # async позволяет использовать это время для других задач


# ═══════════════════════════════════════════════
# CPU-bound -- задача НАГРУЖАЕТ процессор
# async НЕ поможет!
# ═══════════════════════════════════════════════

def cpu_bound_examples():
    """Примеры CPU-bound задач (async не поможет)."""

    # Подсчёт хеша пароля -- процессор работает на полную
    hashed = bcrypt.hash("my_password")

    # Сжатие изображения -- математические вычисления
    compressed = compress_image(image_data)

    # Анализ данных -- перебор и вычисления
    report = analyze_medication_history(data)

    # Процессор ЗАНЯТ вычислениями, нет времени ожидания
    # async не даст выигрыша -- используйте multiprocessing
```

```
Когда использовать что:

┌─────────────────────┬──────────────────────┐
│      I/O-bound      │      CPU-bound       │
├─────────────────────┼──────────────────────┤
│  Запросы к БД       │  Хеширование         │
│  HTTP-запросы       │  Сжатие данных       │
│  Чтение файлов     │  Вычисления          │
│  Сетевые операции   │  Обработка изображений│
├─────────────────────┼──────────────────────┤
│  Решение: asyncio   │  Решение:            │
│  (async/await)      │  multiprocessing     │
│                     │  или threading       │
└─────────────────────┴──────────────────────┘
```

### 7. Асинхронные контекстные менеджеры

```python
# Обычный контекстный менеджер (синхронный)
with open("file.txt") as f:
    data = f.read()

# Асинхронный контекстный менеджер
# Используется для ресурсов, которые нужно асинхронно открыть и закрыть
async with async_session_maker() as session:
    # session автоматически закроется при выходе из блока
    result = await session.execute(query)

# Асинхронный for
async for message in websocket:
    await process(message)
```

---

## Пример из IsterApp

### Асинхронные эндпоинты FastAPI

FastAPI изначально спроектирован для асинхронной работы. Каждый эндпоинт
объявлен как `async def`, что позволяет обслуживать тысячи запросов
одновременно:

```python
# backend/app/routers/medications.py

from fastapi import APIRouter, Depends, HTTPException, status, Query
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.models.user import User
from app.routers.deps import get_current_user
from app.schemas.medication import (
    MedicationCreate, MedicationResponse, MedicationListResponse,
)
from app.services.medication import MedicationService

router = APIRouter()


@router.get("", response_model=MedicationListResponse)
async def get_medications(
    is_active: bool | None = Query(None),
    db: AsyncSession = Depends(get_db),            # Асинхронная сессия БД
    current_user: User = Depends(get_current_user), # Асинхронная проверка JWT
) -> MedicationListResponse:
    """Получить все лекарства текущего пользователя.

    Этот эндпоинт -- async. Пока он ждёт ответ от PostgreSQL,
    FastAPI может обрабатывать запросы других пользователей.

    Представьте: 100 пользователей одновременно запрашивают свои лекарства.
    Синхронный сервер обработал бы их по очереди (100 * 50мс = 5 секунд).
    Асинхронный -- почти одновременно (~50мс для всех).
    """
    service = MedicationService(db)
    medications = await service.get_all(current_user.id, is_active)
    return MedicationListResponse(
        data=[MedicationResponse.model_validate(m) for m in medications],
        meta={"total": len(medications)},
    )


@router.post("", response_model=MedicationResponse, status_code=status.HTTP_201_CREATED)
async def create_medication(
    data: MedicationCreate,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
) -> MedicationResponse:
    """Создать новое лекарство.

    Обратите внимание: каждый await -- это точка, где Event Loop
    может переключиться на другую задачу.

    await service.create(...)  <-- ждём PostgreSQL
    """
    service = MedicationService(db)
    medication = await service.create(data, current_user.id)
    return MedicationResponse.model_validate(medication)
```

### Асинхронная работа с базой данных

Вся работа с PostgreSQL в IsterApp асинхронна. SQLAlchemy 2.0 поддерживает
async через asyncpg:

```python
# backend/app/database.py

from collections.abc import AsyncGenerator
from sqlalchemy.ext.asyncio import (
    AsyncSession,
    async_sessionmaker,
    create_async_engine,
)
from sqlalchemy.orm import DeclarativeBase
from app.config import settings

# Создаём асинхронный движок для PostgreSQL
# postgresql+asyncpg -- драйвер для асинхронной работы
engine = create_async_engine(
    settings.database_url,   # "postgresql+asyncpg://..."
    echo=settings.debug,     # Логировать SQL-запросы в debug-режиме
)

# Фабрика сессий -- создаёт новую сессию для каждого запроса
async_session_maker = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,
)


class Base(DeclarativeBase):
    """Базовый класс для всех моделей."""
    pass


async def get_db() -> AsyncGenerator[AsyncSession, None]:
    """Зависимость FastAPI -- предоставляет сессию БД.

    yield -- делает это генератором. Код ДО yield выполняется
    при получении зависимости, код ПОСЛЕ -- при завершении запроса.

    Это гарантирует, что сессия будет закрыта даже при ошибке.
    """
    async with async_session_maker() as session:
        try:
            yield session
        finally:
            await session.close()
```

### Async в сервисном слое

```python
# backend/app/services/intake.py

from datetime import datetime, date
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy.orm import joinedload

from app.models.intake import Intake, IntakeStatus
from app.models.schedule import Schedule
from app.models.medication import Medication


class IntakeService:
    """Сервис для записей о приёме лекарств.

    Каждый метод -- async, потому что каждый обращается к базе данных.
    """

    def __init__(self, db: AsyncSession):
        self.db = db

    async def get_today(self, user_id: int) -> list[dict]:
        """Получить расписание на сегодня.

        Этот метод выполняет ДВА запроса к БД:
        1. Получить активные расписания
        2. Получить уже записанные приёмы

        Оба используют await -- пока ждём ответ от PostgreSQL,
        Event Loop обслуживает другие запросы.
        """
        today = date.today()
        today_weekday = today.weekday()

        # Первый запрос -- получаем расписания
        # await -- отдаём управление Event Loop на время запроса к БД
        schedules_result = await self.db.execute(
            select(Schedule)
            .join(Medication)
            .where(
                Medication.user_id == user_id,
                Medication.is_active == True,
                Schedule.is_active == True,
            )
            .options(joinedload(Schedule.medication))
        )
        schedules = list(schedules_result.scalars().all())

        # Фильтрация по дню недели -- синхронная операция (CPU)
        # Здесь async не нужен, это обычный Python-код
        today_schedules = [s for s in schedules if today_weekday in s.days_of_week]

        # Второй запрос -- получаем существующие записи о приёме
        start_of_day = datetime.combine(today, datetime.min.time())
        end_of_day = datetime.combine(today, datetime.max.time())

        intakes_result = await self.db.execute(
            select(Intake).where(
                Intake.scheduled_for >= start_of_day,
                Intake.scheduled_for <= end_of_day,
            )
        )
        existing_intakes = {
            i.schedule_id: i for i in intakes_result.scalars().all()
        }

        # Формируем результат -- синхронная операция
        result = []
        for schedule in today_schedules:
            intake = existing_intakes.get(schedule.id)
            result.append({
                "id": intake.id if intake else None,
                "schedule_id": schedule.id,
                "medication_name": schedule.medication.name,
                "scheduled_time": schedule.time.strftime("%H:%M"),
                "status": intake.status if intake else IntakeStatus.PENDING.value,
                "taken_at": intake.taken_at if intake else None,
            })

        return sorted(result, key=lambda x: x["scheduled_time"])
```

### Визуализация обработки запросов в IsterApp

```
Пользователь A: GET /medications     Пользователь B: POST /intakes
       │                                      │
       ▼                                      ▼
  ┌─────────────┐                      ┌─────────────┐
  │  FastAPI     │                      │  FastAPI     │
  │  endpoint    │                      │  endpoint    │
  └──────┬──────┘                      └──────┬──────┘
         │                                     │
    await get_db()                        await get_db()
         │                                     │
    await get_current_user()              await get_current_user()
         │                                     │
    await service.get_all()               await service.create()
         │                                     │
         │    ┌────────────────────┐           │
         └───>│    PostgreSQL      │<──────────┘
              │                    │
              │  Оба запроса       │
              │  обрабатываются    │
              │  "параллельно"     │
              └────────────────────┘

  Event Loop переключается между A и B в точках await
```

### Как FastAPI обрабатывает 1000 одновременных пользователей

```python
# Каждый запрос -- это корутина в Event Loop

# Запрос 1: await db.execute(...)  -- засыпает, ждёт БД
# Event Loop: "Запрос 1 ждёт. Есть Запрос 2? Выполняю!"
# Запрос 2: await db.execute(...)  -- засыпает, ждёт БД
# Event Loop: "Запрос 2 ждёт. Есть Запрос 3? Выполняю!"
# ...
# Event Loop: "БД ответила на Запрос 1! Продолжаю его!"
# Запрос 1: формирует ответ, отправляет клиенту
```

---

## Частые ошибки

### 1. Вызов корутины без await

```python
# НЕПРАВИЛЬНО -- забыли await
async def get_medications():
    service = MedicationService(db)
    medications = service.get_all(user_id)  # Это корутина, а не результат!
    print(type(medications))  # <coroutine object get_all at 0x...>
    # RuntimeWarning: coroutine 'get_all' was never awaited

# ПРАВИЛЬНО
async def get_medications():
    service = MedicationService(db)
    medications = await service.get_all(user_id)  # Теперь это список!
```

### 2. Использование блокирующих операций в async-коде

```python
# НЕПРАВИЛЬНО -- time.sleep() блокирует ВЕСЬ Event Loop!
async def bad_endpoint():
    time.sleep(5)  # Все остальные запросы тоже ждут 5 секунд
    return {"status": "done"}

# ПРАВИЛЬНО -- asyncio.sleep() НЕ блокирует Event Loop
async def good_endpoint():
    await asyncio.sleep(5)  # Другие запросы обрабатываются нормально
    return {"status": "done"}

# НЕПРАВИЛЬНО -- синхронный запрос к БД в async-функции
async def bad_query():
    # requests.get() -- синхронная библиотека, блокирует Event Loop!
    response = requests.get("https://api.example.com")
    return response.json()

# ПРАВИЛЬНО -- используйте асинхронные библиотеки
async def good_query():
    async with httpx.AsyncClient() as client:
        response = await client.get("https://api.example.com")
    return response.json()
```

### 3. async/await вне async-функции

```python
# НЕПРАВИЛЬНО -- await нельзя использовать в обычной функции
def get_user():
    user = await fetch_user(1)  # SyntaxError!
    return user

# ПРАВИЛЬНО
async def get_user():
    user = await fetch_user(1)
    return user
```

### 4. Забыли дождаться фоновых задач

```python
# НЕПРАВИЛЬНО -- задача может не завершиться
async def handler():
    asyncio.create_task(send_notification())
    return {"status": "ok"}
    # Если приложение завершится, уведомление не отправится!

# ПРАВИЛЬНО -- сохраняйте ссылку на задачу
background_tasks = set()

async def handler():
    task = asyncio.create_task(send_notification())
    background_tasks.add(task)
    task.add_done_callback(background_tasks.discard)
    return {"status": "ok"}

# В FastAPI есть встроенный механизм BackgroundTasks:
from fastapi import BackgroundTasks

@router.post("/intakes")
async def create_intake(background_tasks: BackgroundTasks):
    # FastAPI гарантирует выполнение
    background_tasks.add_task(send_notification, user_id=1)
    return {"status": "ok"}
```

### 5. Попытка использовать asyncio.gather для CPU-задач

```python
# НЕ ДАСТ УСКОРЕНИЯ -- CPU-bound задачи не освобождают Event Loop
async def process_passwords():
    # bcrypt.hash -- CPU-bound, блокирует поток
    results = await asyncio.gather(
        asyncio.to_thread(bcrypt.hash, "password1"),  # в отдельном потоке
        asyncio.to_thread(bcrypt.hash, "password2"),  # в отдельном потоке
    )
    # asyncio.to_thread() -- решение для CPU-bound в async-коде
```

---

## Практика

### Задание 1: Последовательное vs параллельное (уровень: начинающий)

Напишите две версии функции, которая получает данные трёх лекарств по ID.
Сравните время выполнения.

```python
import asyncio


async def fetch_medication(medication_id: int) -> dict:
    """Имитация запроса к API (200мс на каждый запрос)."""
    await asyncio.sleep(0.2)
    return {"id": medication_id, "name": f"Лекарство {medication_id}"}


async def fetch_sequential(ids: list[int]) -> list[dict]:
    """Последовательное получение. Должно занять ~0.6 сек для 3 ID."""
    # Ваш код: используйте цикл с await
    pass


async def fetch_parallel(ids: list[int]) -> list[dict]:
    """Параллельное получение. Должно занять ~0.2 сек для 3 ID."""
    # Ваш код: используйте asyncio.gather
    pass


# Тест
async def main():
    ids = [1, 2, 3]
    import time

    start = time.time()
    result1 = await fetch_sequential(ids)
    print(f"Последовательно: {time.time() - start:.2f}с")

    start = time.time()
    result2 = await fetch_parallel(ids)
    print(f"Параллельно: {time.time() - start:.2f}с")

asyncio.run(main())
```

### Задание 2: Таймаут для async-операций (уровень: средний)

Реализуйте функцию, которая получает данные из "медленного" API,
но отменяет запрос, если он длится дольше заданного таймаута.

```python
import asyncio


async def slow_api_call(medication_id: int) -> dict:
    """API, который иногда отвечает медленно."""
    import random
    delay = random.uniform(0.1, 2.0)  # Случайная задержка 0.1-2.0 сек
    await asyncio.sleep(delay)
    return {"id": medication_id, "data": "..."}


async def fetch_with_timeout(medication_id: int, timeout: float) -> dict | None:
    """Получить данные с таймаутом.

    Подсказка: используйте asyncio.wait_for()

    Возвращает None, если запрос не успел выполниться.
    """
    # Ваш код здесь
    pass
```

### Задание 3: Асинхронный обработчик расписания (уровень: продвинутый)

Создайте систему, которая каждую минуту проверяет расписание приёма лекарств
и выводит напоминания:

```python
import asyncio
from datetime import datetime


async def check_schedule():
    """Проверяет, есть ли приём лекарства прямо сейчас."""
    # Имитация: возвращает список лекарств для текущего времени
    current_time = datetime.now().strftime("%H:%M")
    schedules = {
        "08:00": "Витамин D",
        "14:00": "Омега-3",
        "20:00": "Магний",
    }
    return schedules.get(current_time)


async def scheduler():
    """Фоновый планировщик. Проверяет расписание каждые 60 секунд."""
    # Ваш код: бесконечный цикл с проверкой и asyncio.sleep(60)
    pass


async def main():
    """Запуск планировщика и основного приложения параллельно."""
    # Ваш код: используйте asyncio.gather или create_task
    pass
```

---

## Что дальше

Теперь вы понимаете, как Python обрабатывает тысячи запросов одновременно,
оставаясь однопоточным. Это фундамент для понимания FastAPI.

Следующие шаги:

1. **[Типизация в Python](03-type-hints.md)** -- как аннотации типов помогают
   писать надёжный асинхронный код
2. **[FastAPI](04-fastapi-framework.md)** -- как фреймворк использует async/await
   для высокопроизводительного API
3. **[Dependency Injection](06-dependency-injection.md)** -- как `get_db()`
   предоставляет асинхронную сессию каждому запросу

### Полезные ресурсы

- [asyncio -- Asynchronous I/O](https://docs.python.org/3/library/asyncio.html) -- официальная документация
- [Real Python: Async IO in Python](https://realpython.com/async-io-python/) -- подробный туториал
- [FastAPI: Async](https://fastapi.tiangolo.com/async/) -- как FastAPI использует async
- [SQLAlchemy Async](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html) -- async ORM

---

*Следующий урок: [Типизация в Python](03-type-hints.md)*
