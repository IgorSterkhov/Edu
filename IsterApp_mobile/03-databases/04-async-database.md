# Асинхронная работа с базой данных

## Что вы узнаете

После прочтения этой главы вы будете:

- Понимать, зачем нужна асинхронность при работе с БД
- Знать, как работает asyncpg -- асинхронный драйвер PostgreSQL
- Уметь настраивать AsyncSession и create_async_engine
- Правильно использовать async_sessionmaker
- Понимать паттерн "async with session"
- Видеть различия между sync и async запросами
- Знать подводные камни: lazy loading, detached instances
- Применять всё это на примере IsterApp

---

## Простыми словами

### Зачем async для БД?

Представьте ресторан. Официант (ваш сервер) принимает заказы от посетителей
(HTTP-запросы). Каждый заказ требует похода на кухню (запрос к базе данных).

**Синхронный подход:**

```
    Официант 1 (синхронный):

    Посетитель А: "Салат, пожалуйста"
    Официант:     Иду на кухню... жду... жду... 5 минут...
                  Готово! Несу салат.

    Посетитель Б: (ждёт 5 минут, пока официант обслуживает А)
                  "Я тут уже 5 минут сижу!!!"

    Посетитель В: (ждёт 10 минут)
                  "Ухожу!"
```

**Асинхронный подход:**

```
    Официант 1 (асинхронный):

    Посетитель А: "Салат, пожалуйста"
    Официант:     Заказ отправлен на кухню!

    Посетитель Б: "Суп, пожалуйста"
    Официант:     Заказ отправлен на кухню!

    Посетитель В: "Стейк, пожалуйста"
    Официант:     Заказ отправлен на кухню!

    *Кухня*:      Салат готов!
    Официант:     Несу салат посетителю А.

    *Кухня*:      Суп готов!
    Официант:     Несу суп посетителю Б.
```

**Ключевая идея:** пока один запрос ждёт ответа от базы данных (I/O операция),
сервер может обрабатывать другие запросы. Это особенно важно для веб-приложений,
где много одновременных пользователей.

```
    Синхронный сервер:                 Асинхронный сервер:

    Запрос 1  ████████░░░░████         Запрос 1  ████░░░░████
    Запрос 2       ░░░░░░░░████████    Запрос 2  ░░████░░░░████
    Запрос 3            ░░░░░░░░████   Запрос 3  ░░░░████░░████

    ████ = работа CPU                  Время: ~~~8 единиц~~~
    ░░░░ = ожидание БД                 (параллельное ожидание!)
    Время: ~~~20 единиц~~~
    (последовательное ожидание)
```

### Что такое asyncpg?

asyncpg -- это асинхронный драйвер для PostgreSQL, написанный на Cython
(компилируется в C). Он в 2-3 раза быстрее обычного psycopg2.

```
    Ваш Python-код
         |
         v
    SQLAlchemy (ORM)
         |
         v
    asyncpg (драйвер)         <-- Вот этот уровень
         |                         Отправляет запросы
         v                         асинхронно (без блокировки)
    PostgreSQL (сервер)
```

---

## Как это работает

### Синхронный vs Асинхронный стек

```
    СИНХРОННЫЙ стек:                    АСИНХРОННЫЙ стек:
    (блокирующий)                       (неблокирующий)

    +------------------+                +------------------+
    | Flask / Django   |                | FastAPI          |
    +------------------+                +------------------+
    | SQLAlchemy       |                | SQLAlchemy       |
    | (sync Session)   |                | (AsyncSession)   |
    +------------------+                +------------------+
    | psycopg2         |                | asyncpg          |
    | (sync driver)    |                | (async driver)   |
    +------------------+                +------------------+
    | PostgreSQL       |                | PostgreSQL       |
    +------------------+                +------------------+

    Потоки: 1 поток = 1 запрос          Event loop: 1 поток = тысячи запросов
    10 одновременных запросов?           10 000 одновременных запросов?
    Нужно 10 потоков.                    Нужен 1 event loop.
```

### Путь запроса от FastAPI до PostgreSQL

```
    1. HTTP-запрос приходит в FastAPI
       |
    2. FastAPI вызывает async endpoint
       |
    3. Dependency get_db() создаёт AsyncSession
       |
    4. Сервис вызывает await session.execute(query)
       |
    5. SQLAlchemy формирует SQL-строку
       |
    6. asyncpg отправляет SQL в PostgreSQL (НЕБЛОКИРУЮЩЕЕ I/O)
       |  <-- Здесь event loop переключается на другие задачи!
       |
    7. PostgreSQL выполняет запрос и возвращает результат
       |
    8. asyncpg получает ответ, будит ожидающую корутину
       |
    9. SQLAlchemy маппит результат на Python-объекты
       |
    10. FastAPI возвращает JSON-ответ клиенту
```

### Event Loop -- сердце асинхронности

```
    Event Loop (цикл событий):

    while True:
        +--------------------------------------------+
        |  Есть готовые задачи?                       |
        |  +----------+  +----------+  +----------+  |
        |  | Запрос 1 |  | Запрос 2 |  | Запрос 3 |  |
        |  | (ждёт БД)|  | (готов!) |  | (ждёт БД)|  |
        |  +----------+  +----------+  +----------+  |
        |                     |                       |
        |        Выполнить Запрос 2!                  |
        +--------------------------------------------+
              |
              v
        Запрос 2 выполняется, остальные ждут I/O
              |
              v
        +--------------------------------------------+
        |  Запрос 1: БД ответила! Теперь он готов!    |
        |  Выполнить Запрос 1!                        |
        +--------------------------------------------+
```

---

## Примеры

### create_async_engine -- создание асинхронного движка

```python
from sqlalchemy.ext.asyncio import create_async_engine

# Движок (engine) -- это "фабрика подключений" к базе данных
# Создаётся ОДИН РАЗ при старте приложения

engine = create_async_engine(
    # Connection string: протокол+драйвер://пользователь:пароль@хост:порт/база
    "postgresql+asyncpg://isterapp:isterapp_secret@localhost:5432/isterapp",
    #            ^^^^^^^
    #            |
    #            Драйвер asyncpg! Без него будет синхронное подключение.

    # Параметры пула подключений:
    pool_size=20,       # Постоянных подключений в пуле (по умолчанию 5)
    max_overflow=10,    # Доп. подключений при пиковой нагрузке
    pool_timeout=30,    # Сколько ждать свободного подключения (сек)
    pool_recycle=3600,  # Пересоздавать подключения каждый час
    pool_pre_ping=True, # Проверять подключение перед использованием

    # Отладка:
    echo=True,          # Печатать все SQL-запросы в консоль
                        # В продакшене: False!
)
```

**Пул подключений -- зачем нужен?**

```
    БЕЗ пула:                          С пулом:
    Каждый запрос = новое подключение   Подключения переиспользуются

    Запрос 1 --> [CONNECT] --> БД       Запрос 1 --> [POOL] --> БД
    Запрос 2 --> [CONNECT] --> БД       Запрос 2 --> [POOL] --> БД
    Запрос 3 --> [CONNECT] --> БД       Запрос 3 --> [POOL] --> БД

    Время подключения: ~50мс каждый раз Время: ~1мс (берём из пула)
    PostgreSQL: "Не могу обработать     PostgreSQL: "20 подключений,
    10000 одновременных подключений!"    легко справляюсь!"
```

### async_sessionmaker -- фабрика сессий

```python
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker

# Фабрика сессий -- создаёт AsyncSession для каждого запроса
# Создаётся ОДИН РАЗ при старте приложения

async_session_maker = async_sessionmaker(
    engine,                    # Какой движок использовать
    class_=AsyncSession,       # Тип сессии: AsyncSession (не обычный Session!)
    expire_on_commit=False,    # Объекты остаются доступны после commit()
)

# Использование:
async with async_session_maker() as session:
    # session -- это AsyncSession
    # Автоматически закрывается при выходе из блока
    result = await session.execute(select(User))
    users = result.scalars().all()
```

**expire_on_commit -- важный параметр:**

```python
# expire_on_commit=True (по умолчанию):
async with async_session_maker() as session:
    user = await session.get(User, 1)
    print(user.email)       # "ivan@example.com" -- OK
    await session.commit()
    print(user.email)       # ОШИБКА! Объект "протух" (expired)
    # SQLAlchemy хочет перезагрузить из БД, но сессия уже в новом состоянии

# expire_on_commit=False (как в IsterApp):
async with async_session_maker() as session:
    user = await session.get(User, 1)
    print(user.email)       # "ivan@example.com" -- OK
    await session.commit()
    print(user.email)       # "ivan@example.com" -- всё ещё OK!
    # Объект сохраняет данные, которые были на момент последней загрузки
```

### Паттерн: async with session

```python
# ---------- Вариант 1: контекстный менеджер ----------
# Рекомендуется для скриптов и тестов

async def main():
    async with async_session_maker() as session:
        # session открыта
        result = await session.execute(select(User))
        users = result.scalars().all()
        # ...работаем с данными...
    # session автоматически закрыта (даже если была ошибка!)


# ---------- Вариант 2: FastAPI Dependency ----------
# Рекомендуется для веб-приложений (как в IsterApp)

async def get_db() -> AsyncGenerator[AsyncSession, None]:
    """Dependency для получения асинхронной сессии БД.

    FastAPI вызывает эту функцию для каждого запроса:
    1. Создаёт сессию
    2. Передаёт её в endpoint через Depends()
    3. После завершения endpoint -- закрывает сессию

    yield делает из функции генератор:
    - До yield: setup (создание сессии)
    - yield: передача сессии в endpoint
    - После yield: teardown (закрытие сессии)
    """
    async with async_session_maker() as session:
        try:
            yield session           # Передаём сессию в endpoint
        finally:
            await session.close()   # Гарантированно закрываем


# Использование в endpoint:
from fastapi import Depends

@router.get("/medications")
async def get_medications(
    db: AsyncSession = Depends(get_db),  # FastAPI внедряет сессию
    current_user: User = Depends(get_current_user),
):
    service = MedicationService(db)
    medications = await service.get_all(current_user.id)
    return medications
```

**Жизненный цикл сессии в FastAPI:**

```
    HTTP-запрос
         |
         v
    get_db() --> async_session_maker() --> AsyncSession создана
         |
         v
    yield session --> endpoint получает session
         |
         v
    endpoint работает:
      - await session.execute(...)
      - await session.commit()
      - return response
         |
         v
    finally: await session.close()  --> подключение возвращено в пул
         |
         v
    HTTP-ответ отправлен
```

### Различия sync vs async запросов

```python
# ==========================================
#  СИНХРОННЫЙ код (Flask, Django)
# ==========================================

from sqlalchemy.orm import Session
from sqlalchemy import create_engine

engine = create_engine("postgresql://...")
with Session(engine) as session:
    # Всё синхронно -- поток блокируется на каждом вызове
    user = session.get(User, 1)                  # Блокирует поток!
    medications = session.query(Medication).filter(
        Medication.user_id == user.id
    ).all()                                       # Блокирует поток!

    session.commit()                              # Блокирует поток!


# ==========================================
#  АСИНХРОННЫЙ код (FastAPI, IsterApp)
# ==========================================

from sqlalchemy.ext.asyncio import AsyncSession, create_async_engine

engine = create_async_engine("postgresql+asyncpg://...")
async with async_session_maker() as session:
    # Всё асинхронно -- event loop свободен между await-ами
    user = await session.get(User, 1)             # Не блокирует!
    result = await session.execute(
        select(Medication).where(Medication.user_id == user.id)
    )
    medications = result.scalars().all()           # Не блокирует!

    await session.commit()                         # Не блокирует!
```

**Главное отличие -- ключевые слова:**

```
Синхронный                          Асинхронный
-----------                         -----------
session.get(User, 1)                await session.get(User, 1)
session.execute(query)              await session.execute(query)
session.commit()                    await session.commit()
session.close()                     await session.close()
session.refresh(obj)                await session.refresh(obj)
session.delete(obj)                 await session.delete(obj)

create_engine(url)                  create_async_engine(url)
sessionmaker(engine)                async_sessionmaker(engine)
Session                             AsyncSession
```

### Агрегация и сложные запросы

```python
from sqlalchemy import select, func, case, and_
from datetime import datetime, timedelta


async def get_weekly_stats(db: AsyncSession, user_id: int):
    """Статистика приёмов за последнюю неделю.

    SQL эквивалент:
    SELECT
        m.name,
        COUNT(i.id) AS total,
        COUNT(CASE WHEN i.status = 'taken' THEN 1 END) AS taken,
        COUNT(CASE WHEN i.status = 'missed' THEN 1 END) AS missed
    FROM medications m
    JOIN schedules s ON s.medication_id = m.id
    LEFT JOIN intakes i ON i.schedule_id = s.id
        AND i.scheduled_for >= NOW() - INTERVAL '7 days'
    WHERE m.user_id = :user_id AND m.is_active = TRUE
    GROUP BY m.name
    ORDER BY m.name
    """
    week_ago = datetime.utcnow() - timedelta(days=7)

    stmt = (
        select(
            Medication.name,
            func.count(Intake.id).label("total"),
            func.count(
                case((Intake.status == "taken", 1))
            ).label("taken"),
            func.count(
                case((Intake.status == "missed", 1))
            ).label("missed"),
        )
        .join(Schedule, Schedule.medication_id == Medication.id)
        .outerjoin(
            Intake,
            and_(
                Intake.schedule_id == Schedule.id,
                Intake.scheduled_for >= week_ago,
            )
        )
        .where(
            Medication.user_id == user_id,
            Medication.is_active == True,
        )
        .group_by(Medication.name)
        .order_by(Medication.name)
    )

    result = await db.execute(stmt)
    return result.all()
    # [('Витамин D', 7, 6, 1), ('Омега-3', 7, 7, 0)]
```

### Транзакции в async

```python
# ---------- Вариант 1: Автоматические транзакции ----------
# session.commit() фиксирует, session.rollback() откатывает

async with async_session_maker() as session:
    try:
        # Создаём лекарство
        medication = Medication(user_id=1, name="Витамин D")
        session.add(medication)
        await session.flush()  # Получаем medication.id

        # Создаём расписание
        schedule = Schedule(
            medication_id=medication.id,
            time=time(8, 0),
            days_of_week=[0, 1, 2, 3, 4, 5, 6]
        )
        session.add(schedule)

        # Всё успешно -- фиксируем
        await session.commit()

    except Exception:
        # Ошибка -- откатываем ВСЕ изменения
        await session.rollback()
        raise


# ---------- Вариант 2: Явная транзакция с begin() ----------
async with async_session_maker() as session:
    async with session.begin():
        # Всё внутри блока -- одна транзакция
        medication = Medication(user_id=1, name="Витамин D")
        session.add(medication)

        schedule = Schedule(medication_id=medication.id, time=time(8, 0))
        session.add(schedule)

    # При выходе из блока: автоматический commit()
    # При исключении: автоматический rollback()


# ---------- Вариант 3: Вложенные транзакции (SAVEPOINT) ----------
async with async_session_maker() as session:
    # Внешняя транзакция
    medication = Medication(user_id=1, name="Витамин D")
    session.add(medication)

    try:
        # Вложенная транзакция (SAVEPOINT)
        async with session.begin_nested():
            # Попробуем добавить расписание
            schedule = Schedule(
                medication_id=999,  # Несуществующий id!
                time=time(8, 0)
            )
            session.add(schedule)
    except Exception:
        # Откатили только вложенную транзакцию
        # Medication всё ещё будет создан!
        pass

    await session.commit()  # Medication создан, Schedule -- нет
```

---

## Пример из IsterApp

### database.py -- настройка подключения

Вот реальный файл `backend/app/database.py`:

```python
from collections.abc import AsyncGenerator

from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from sqlalchemy.orm import DeclarativeBase

from app.config import settings

# ============================================
# Шаг 1: Создаём асинхронный движок
# ============================================
engine = create_async_engine(
    settings.database_url,
    # "postgresql+asyncpg://isterapp:isterapp_secret@db:5432/isterapp"
    #
    # Разбор URL:
    # postgresql  -- диалект (какая СУБД)
    # asyncpg     -- драйвер (асинхронный!)
    # isterapp    -- пользователь БД
    # isterapp_secret -- пароль
    # db          -- хост (имя Docker-сервиса)
    # 5432        -- порт PostgreSQL
    # isterapp    -- имя базы данных

    echo=settings.debug,
    # echo=True: печатает ВСЕ SQL-запросы в консоль
    # Пример вывода:
    # INFO sqlalchemy.engine.Engine SELECT users.id, users.email
    #   FROM users WHERE users.id = $1
    # INFO sqlalchemy.engine.Engine [generated in 0.00015s] (1,)
)

# ============================================
# Шаг 2: Создаём фабрику сессий
# ============================================
async_session_maker = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,
    # Почему expire_on_commit=False?
    # После commit() мы часто возвращаем объект в ответе API.
    # С expire_on_commit=True доступ к атрибутам объекта вызовет ошибку,
    # потому что SQLAlchemy захочет перезагрузить данные из БД,
    # а в async-режиме lazy loading запрещён.
)


# ============================================
# Шаг 3: Базовый класс для моделей
# ============================================
class Base(DeclarativeBase):
    """Базовый класс для всех моделей.

    Все модели (User, Medication, Schedule, Intake) наследуются от Base.
    Base.metadata содержит информацию обо всех таблицах -- это использует
    Alembic для автогенерации миграций.
    """
    pass


# ============================================
# Шаг 4: Dependency для FastAPI
# ============================================
async def get_db() -> AsyncGenerator[AsyncSession, None]:
    """Dependency для получения асинхронной сессии БД.

    Использование в endpoint:
        @router.get("/medications")
        async def get_meds(db: AsyncSession = Depends(get_db)):
            ...

    Жизненный цикл:
    1. FastAPI вызывает get_db() перед обработкой запроса
    2. Создаётся AsyncSession
    3. Session передаётся в endpoint через yield
    4. После завершения endpoint -- session закрывается (finally)
    5. Подключение возвращается в пул
    """
    async with async_session_maker() as session:
        try:
            yield session
        finally:
            await session.close()
```

### Dependency Injection в FastAPI

```python
# ---------- backend/app/routers/medications.py ----------

from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.models.user import User
from app.routers.deps import get_current_user
from app.services.medication import MedicationService

router = APIRouter()


@router.post("", status_code=status.HTTP_201_CREATED)
async def create_medication(
    data: MedicationCreate,
    #                                   FastAPI автоматически:
    db: AsyncSession = Depends(get_db),            # 1. Создаёт сессию
    current_user: User = Depends(get_current_user), # 2. Проверяет JWT
):
    """Создать новое лекарство.

    Путь запроса:
    1. FastAPI получает POST /medications
    2. Depends(get_db) создаёт AsyncSession
    3. Depends(get_current_user) проверяет JWT-токен, загружает User
    4. MedicationService получает session
    5. service.create() делает INSERT через session
    6. session.commit() фиксирует в БД
    7. FastAPI возвращает JSON-ответ
    8. session.close() возвращает подключение в пул
    """
    service = MedicationService(db)
    medication = await service.create(data, current_user.id)
    return MedicationResponse.model_validate(medication)
```

### Конфигурация в config.py

```python
# ---------- backend/app/config.py ----------

from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    """Настройки приложения.

    Значения загружаются из переменных окружения или .env файла.
    Приоритет:
    1. Переменные окружения (env vars)
    2. Файл .env
    3. Значения по умолчанию (указаны ниже)
    """

    # Database
    database_url: str = "postgresql+asyncpg://isterapp:isterapp_secret@localhost:5432/isterapp"
    # Важно: в Docker меняется через env var DATABASE_URL
    # В docker-compose.yml:
    #   DATABASE_URL: postgresql+asyncpg://isterapp:isterapp_secret@db:5432/isterapp
    #                                                                ^^
    #                                                    "db" = имя сервиса Docker

    debug: bool = False  # True = печатать SQL в консоль

    class Config:
        env_file = ".env"        # Загружать из .env файла
        case_sensitive = False   # DATABASE_URL == database_url
```

---

## Частые ошибки

### 1. Lazy loading в async

Самая частая ошибка новичков в async SQLAlchemy:

```python
# НЕПРАВИЛЬНО: MissingGreenlet error!
async with async_session_maker() as session:
    result = await session.execute(select(Medication).where(Medication.id == 1))
    medication = result.scalar_one()

    # Попытка обратиться к связанному объекту без предварительной загрузки:
    print(medication.user.email)  # ОШИБКА!
    # sqlalchemy.exc.MissingGreenlet:
    # greenlet_spawn has not been called; can't call await_only() here.
    #
    # Почему? SQLAlchemy хочет выполнить SELECT * FROM users WHERE id = ...
    # Но в async-режиме нельзя делать синхронные SQL-запросы!

# ПРАВИЛЬНО: загружаем связь заранее через joinedload()
async with async_session_maker() as session:
    result = await session.execute(
        select(Medication)
        .where(Medication.id == 1)
        .options(joinedload(Medication.user))  # JOIN users!
    )
    medication = result.scalar_one()
    print(medication.user.email)  # Работает!
```

**Стратегии загрузки связей:**

```python
from sqlalchemy.orm import joinedload, selectinload, subqueryload

# joinedload -- один запрос с JOIN (лучше для one-to-one, many-to-one)
select(Medication).options(joinedload(Medication.user))
# SQL: SELECT m.*, u.* FROM medications m JOIN users u ON u.id = m.user_id

# selectinload -- два запроса (лучше для one-to-many)
select(User).options(selectinload(User.medications))
# SQL 1: SELECT * FROM users
# SQL 2: SELECT * FROM medications WHERE user_id IN (1, 2, 3)

# Правило выбора:
# - Связь "один" (medication.user) --> joinedload
# - Связь "много" (user.medications) --> selectinload
```

### 2. Detached Instance (отсоединённый объект)

```python
# НЕПРАВИЛЬНО: использование объекта после закрытия сессии
async def get_medication_name(medication_id: int) -> str:
    async with async_session_maker() as session:
        medication = await session.get(Medication, medication_id)
    # Сессия ЗАКРЫТА!

    return medication.name  # Может вызвать ошибку!
    # Если expire_on_commit=True, атрибуты "протухли"
    # Если expire_on_commit=False, работает (как в IsterApp)

# ПРАВИЛЬНО: возвращать данные ДО закрытия сессии
async def get_medication_name(medication_id: int) -> str:
    async with async_session_maker() as session:
        medication = await session.get(Medication, medication_id)
        return medication.name  # Возвращаем ДО выхода из блока

# ИЛИ: expire_on_commit=False (как сделано в IsterApp)
```

### 3. Забыли await

```python
# НЕПРАВИЛЬНО: без await получаем coroutine, а не результат
result = session.execute(select(User))  # <coroutine object ...>
users = result.scalars().all()  # AttributeError: 'coroutine' has no attribute 'scalars'

# ПРАВИЛЬНО:
result = await session.execute(select(User))
users = result.scalars().all()

# Подсказка: если видите <coroutine object> -- забыли await!
```

### 4. N+1 проблема в async

```python
# НЕПРАВИЛЬНО: N+1 запросов (один для юзеров + N для лекарств)
async with async_session_maker() as session:
    result = await session.execute(select(User))
    users = result.scalars().all()

    for user in users:
        # КАЖДАЯ итерация = новый запрос к БД!
        meds_result = await session.execute(
            select(Medication).where(Medication.user_id == user.id)
        )
        user_meds = meds_result.scalars().all()  # 1 + N запросов!

# ПРАВИЛЬНО: один запрос с selectinload
async with async_session_maker() as session:
    result = await session.execute(
        select(User).options(selectinload(User.medications))
    )
    users = result.scalars().all()  # 2 запроса: users + medications

    for user in users:
        print(user.medications)  # Уже загружены!
```

### 5. Блокирующие операции в async

```python
# НЕПРАВИЛЬНО: синхронный вызов блокирует event loop
import time

async def slow_endpoint(db: AsyncSession = Depends(get_db)):
    time.sleep(5)  # БЛОКИРУЕТ весь event loop на 5 секунд!
    # Все другие запросы к серверу зависнут!

# ПРАВИЛЬНО: использовать asyncio.sleep или выполнять в потоке
import asyncio

async def slow_endpoint(db: AsyncSession = Depends(get_db)):
    await asyncio.sleep(5)  # Неблокирующее ожидание

    # Для блокирующих вызовов (например, CPU-интенсивных):
    result = await asyncio.to_thread(some_blocking_function, args)
```

### 6. Одна сессия на несколько запросов

```python
# НЕПРАВИЛЬНО: переиспользование сессии между HTTP-запросами
global_session = async_session_maker()  # ОДНА сессия на всё приложение!

@router.get("/medications")
async def get_meds():
    result = await global_session.execute(...)  # Конфликты между запросами!

# ПРАВИЛЬНО: новая сессия для каждого HTTP-запроса
@router.get("/medications")
async def get_meds(db: AsyncSession = Depends(get_db)):
    # db -- уникальная сессия для ЭТОГО запроса
    result = await db.execute(...)
```

---

## Практика

### Задание 1: Базовая настройка (уровень: начинающий)

Напишите файл `database.py` с нуля, который:
1. Создаёт async engine с connection string из переменной окружения
2. Создаёт async_sessionmaker с expire_on_commit=False
3. Объявляет Base (DeclarativeBase)
4. Реализует async-генератор get_db()

<details>
<summary>Решение</summary>

```python
import os
from collections.abc import AsyncGenerator
from sqlalchemy.ext.asyncio import (
    AsyncSession,
    async_sessionmaker,
    create_async_engine,
)
from sqlalchemy.orm import DeclarativeBase

DATABASE_URL = os.environ.get(
    "DATABASE_URL",
    "postgresql+asyncpg://user:password@localhost:5432/mydb"
)

engine = create_async_engine(
    DATABASE_URL,
    echo=os.environ.get("DEBUG", "false").lower() == "true",
    pool_size=20,
    max_overflow=10,
)

async_session_maker = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,
)

class Base(DeclarativeBase):
    pass

async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with async_session_maker() as session:
        try:
            yield session
        finally:
            await session.close()
```

</details>

### Задание 2: CRUD-сервис (уровень: средний)

Напишите async CRUD-сервис `ScheduleService` с методами:
- `get_active_schedules(user_id)` -- все активные расписания с joinedload
- `create(data, medication_id)` -- создать расписание
- `toggle_active(schedule_id)` -- переключить is_active

<details>
<summary>Решение</summary>

```python
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy.orm import joinedload

class ScheduleService:
    def __init__(self, db: AsyncSession):
        self.db = db

    async def get_active_schedules(self, user_id: int) -> list[Schedule]:
        result = await self.db.execute(
            select(Schedule)
            .join(Medication)
            .where(
                Medication.user_id == user_id,
                Schedule.is_active == True,
            )
            .options(joinedload(Schedule.medication))
            .order_by(Schedule.time)
        )
        return list(result.scalars().all())

    async def create(self, data: ScheduleCreate, medication_id: int) -> Schedule:
        schedule = Schedule(
            medication_id=medication_id,
            time=data.time,
            days_of_week=data.days_of_week,
        )
        self.db.add(schedule)
        await self.db.commit()
        await self.db.refresh(schedule)
        return schedule

    async def toggle_active(self, schedule_id: int) -> Schedule | None:
        schedule = await self.db.get(Schedule, schedule_id)
        if schedule is None:
            return None
        schedule.is_active = not schedule.is_active
        await self.db.commit()
        await self.db.refresh(schedule)
        return schedule
```

</details>

### Задание 3: Транзакция с несколькими операциями (уровень: продвинутый)

Напишите функцию `setup_new_user(email, password_hash, medications)`, которая
в одной транзакции:
1. Создаёт пользователя
2. Добавляет ему список лекарств
3. Для каждого лекарства создаёт расписание на утро (08:00)
4. Если что-то пошло не так -- откатывает ВСЁ

<details>
<summary>Решение</summary>

```python
from datetime import time

async def setup_new_user(
    db: AsyncSession,
    email: str,
    password_hash: str,
    medications: list[dict],  # [{"name": "...", "type": "...", "dosage": "..."}]
) -> User:
    """Создаёт пользователя со всеми лекарствами и расписаниями."""
    try:
        # Шаг 1: Создать пользователя
        user = User(email=email, password_hash=password_hash)
        db.add(user)
        await db.flush()  # Получаем user.id

        # Шаг 2: Создать лекарства
        for med_data in medications:
            medication = Medication(
                user_id=user.id,
                name=med_data["name"],
                type=med_data.get("type", "medicine"),
                dosage=med_data.get("dosage"),
            )
            db.add(medication)
            await db.flush()  # Получаем medication.id

            # Шаг 3: Расписание на утро
            schedule = Schedule(
                medication_id=medication.id,
                time=time(8, 0),
                days_of_week=[0, 1, 2, 3, 4, 5, 6],
            )
            db.add(schedule)

        # Всё успешно -- фиксируем
        await db.commit()
        await db.refresh(user)
        return user

    except Exception:
        # Ошибка -- откатываем ВСЕ изменения
        await db.rollback()
        raise
```

</details>

---

## Что дальше

Теперь, когда вы понимаете асинхронную работу с БД, переходите к:

1. **[Alembic -- миграции](./05-alembic-migrations.md)** -- как обновлять
   структуру базы данных без потери данных

**Полезные ресурсы:**
- [asyncpg Documentation](https://magicstack.github.io/asyncpg/) -- документация asyncpg
- [SQLAlchemy Async](https://docs.sqlalchemy.org/en/20/orm/extensions/asyncio.html) -- async в SQLAlchemy
- [FastAPI + SQLAlchemy](https://fastapi.tiangolo.com/advanced/async-sql-databases/) -- интеграция
- [Python asyncio](https://docs.python.org/3/library/asyncio.html) -- стандартная библиотека asyncio
