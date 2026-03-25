# SQLAlchemy -- ORM для Python

## Что вы узнаете

После прочтения этой главы вы будете:

- Понимать, что такое ORM и зачем он нужен
- Знать разницу между SQLAlchemy Core и ORM
- Уметь объявлять модели через Declarative Base
- Настраивать связи между моделями (one-to-many, many-to-many)
- Писать запросы на Python вместо SQL
- Выполнять CRUD-операции через ORM
- Создавать миксины и базовые классы для моделей
- Понимать, как всё это реализовано в IsterApp

---

## Простыми словами

### ORM -- это переводчик между Python и SQL

Представьте, что вы приехали в Японию, но не знаете японского. У вас есть два
варианта:

1. **Выучить японский** (писать SQL вручную) -- мощно, но долго и есть риск
   ошибок.
2. **Нанять переводчика** (использовать ORM) -- вы говорите на своём языке
   (Python), переводчик (SQLAlchemy) формулирует это на японском (SQL), а ответ
   переводит обратно на ваш язык.

```
    Вы (Python)              Переводчик (ORM)           БД (SQL)
    +---------+              +--------------+            +----------+
    |         |  "Найди все  |              |  SELECT *  |          |
    | Python  |  лекарства"  | SQLAlchemy   |  FROM meds |PostgreSQL|
    |  код    |  ----------> |              | ---------> |          |
    |         |              |  Переводит   |            |          |
    |         | [Medication, |  Python <->  | [{id: 1,   |          |
    |         |  Medication] |  SQL         |   name:..}]|          |
    |         |  <---------- |              | <--------- |          |
    +---------+              +--------------+            +----------+
```

**Без ORM (чистый SQL):**
```python
# Нужно писать SQL вручную, парсить результат, следить за безопасностью
result = await conn.execute("SELECT * FROM medications WHERE user_id = %s", (user_id,))
rows = result.fetchall()
medications = [{"id": row[0], "name": row[1], ...} for row in rows]
```

**С ORM (SQLAlchemy):**
```python
# Пишем на Python, получаем Python-объекты
result = await session.execute(select(Medication).where(Medication.user_id == user_id))
medications = result.scalars().all()
# medications[0].name -> "Витамин D"  -- уже объект с атрибутами!
```

---

## Как это работает

### SQLAlchemy Core vs ORM

SQLAlchemy -- это две библиотеки в одной:

```
    SQLAlchemy
    +-----------------------------------------------+
    |                                               |
    |   ORM (Object-Relational Mapper)              |
    |   Высокий уровень: классы Python = таблицы    |
    |   Session, relationship, lazy loading         |
    |                                               |
    |   +---------------------------------------+   |
    |   |                                       |   |
    |   |   Core (SQL Expression Language)      |   |
    |   |   Средний уровень: Python-конструктор |   |
    |   |   запросов. select(), insert(), join()|   |
    |   |                                       |   |
    |   |   +---------------------------+       |   |
    |   |   |                           |       |   |
    |   |   |   Engine + DBAPI          |       |   |
    |   |   |   Низкий уровень:         |       |   |
    |   |   |   подключение к БД        |       |   |
    |   |   |                           |       |   |
    |   |   +---------------------------+       |   |
    |   +---------------------------------------+   |
    +-----------------------------------------------+
```

- **Core** -- конструктор SQL-запросов. Вы по-прежнему думаете в терминах таблиц
  и столбцов, но пишете на Python.
- **ORM** -- маппинг классов на таблицы. Вы думаете в терминах объектов Python.

В IsterApp мы используем **ORM** для описания моделей и **Core** (`select()`)
для запросов. Это современный подход SQLAlchemy 2.0.

### Declarative Base -- фундамент моделей

```python
from sqlalchemy.orm import DeclarativeBase


class Base(DeclarativeBase):
    """Базовый класс для всех моделей.

    Все модели наследуются от этого класса.
    SQLAlchemy использует его для:
    - Хранения метаданных (информации о всех таблицах)
    - Автоматического создания таблиц
    - Связывания моделей с движком БД
    """
    pass
```

**Зачем нужен Base?**

```
    Base (DeclarativeBase)
    |
    +-- User            --> таблица "users"
    +-- Medication      --> таблица "medications"
    +-- Schedule        --> таблица "schedules"
    +-- Intake          --> таблица "intakes"

    Base.metadata содержит информацию обо ВСЕХ таблицах.
    Alembic использует metadata для генерации миграций.
```

### Маппинг типов Python на SQL

SQLAlchemy 2.0 использует аннотации типов Python (`Mapped[тип]`) для
определения столбцов:

```
+----------------------+-------------------+-----------------------+
| Python тип           | SQL тип           | Пример значения       |
+----------------------+-------------------+-----------------------+
| Mapped[int]          | INTEGER NOT NULL  | 42                    |
| Mapped[int | None]   | INTEGER NULL      | 42 или None           |
| Mapped[str]          | VARCHAR NOT NULL  | "Витамин D"           |
| Mapped[str | None]   | VARCHAR NULL      | "Заметка" или None    |
| Mapped[bool]         | BOOLEAN NOT NULL  | True                  |
| Mapped[datetime]     | DATETIME NOT NULL | datetime(2025, 1, 15) |
| Mapped[float]        | FLOAT NOT NULL    | 3.14                  |
+----------------------+-------------------+-----------------------+

Обратите внимание:
- Mapped[str]       = NOT NULL (обязательное поле)
- Mapped[str | None] = NULLABLE  (необязательное поле)
```

---

## Примеры

### Объявление модели

```python
from datetime import datetime
from sqlalchemy import String, DateTime
from sqlalchemy.orm import Mapped, mapped_column, relationship
from app.database import Base


class User(Base):
    """Модель пользователя.

    Каждый экземпляр этого класса = одна строка в таблице users.
    """

    # __tablename__ определяет имя таблицы в БД
    __tablename__ = "users"

    # ---------- Столбцы ----------

    # primary_key=True: это первичный ключ (уникальный ID)
    # Mapped[int]: тип Python -- целое число
    # SQLAlchemy автоматически сделает его SERIAL (автоинкремент)
    id: Mapped[int] = mapped_column(primary_key=True)

    # String(255): VARCHAR(255) в SQL
    # unique=True: два пользователя не могут иметь одинаковый email
    # index=True: создать индекс для быстрого поиска по email
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)

    # Хеш пароля -- обязательное поле
    password_hash: Mapped[str] = mapped_column(String(255))

    # default=datetime.utcnow: если не указано, подставится текущее время
    # Обратите внимание: передаём ФУНКЦИЮ (без скобок!), а не результат
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow)

    # ---------- Связи (relationships) ----------

    # relationship: связь с моделью Medication
    # back_populates="user": обратная связь (Medication.user -> User)
    # cascade="all, delete-orphan": при удалении User удалятся все его Medications
    medications: Mapped[list["Medication"]] = relationship(
        back_populates="user",
        cascade="all, delete-orphan"
    )
```

**Разбор по частям:**

```
    Python класс User             SQL таблица users
    +-------------------+         +-------------------+
    | id: Mapped[int]   |  --->   | id SERIAL PK      |
    | email: Mapped[str]|  --->   | email VARCHAR(255) |
    | password_hash     |  --->   | password_hash      |
    | created_at        |  --->   | created_at TIMESTAMP|
    | medications (rel) |  --->   | (нет столбца -- это|
    |                   |         |  виртуальная связь) |
    +-------------------+         +-------------------+
```

### Связи между моделями (Relationships)

#### One-to-Many (Один ко многим)

Один пользователь -- много лекарств. Один медикамент -- много расписаний.

```
    User 1 -----> * Medication 1 -----> * Schedule
    "У пользователя    "У лекарства
     много лекарств"    много расписаний"
```

```python
# ---------- Сторона "один" (User) ----------
class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)

    # Связь: User -> [Medication, Medication, ...]
    # Mapped[list["Medication"]] -- список объектов Medication
    medications: Mapped[list["Medication"]] = relationship(
        back_populates="user",          # Обратная связь: Medication.user
        cascade="all, delete-orphan"    # Удалить User -> удалить все его Medications
    )


# ---------- Сторона "много" (Medication) ----------
class Medication(Base):
    __tablename__ = "medications"

    id: Mapped[int] = mapped_column(primary_key=True)

    # FOREIGN KEY: ссылка на users.id
    # ondelete="CASCADE": при удалении пользователя -- удалить лекарство
    user_id: Mapped[int] = mapped_column(
        ForeignKey("users.id", ondelete="CASCADE")
    )

    name: Mapped[str] = mapped_column(String(255))

    # Обратная связь: Medication.user -> объект User
    # Mapped["User"] -- один объект (не список!)
    user: Mapped["User"] = relationship(back_populates="medications")

    # Связь дальше по цепочке: Medication -> [Schedule, Schedule, ...]
    schedules: Mapped[list["Schedule"]] = relationship(
        back_populates="medication",
        cascade="all, delete-orphan"
    )
```

**Как это работает в коде:**

```python
# Получить пользователя и все его лекарства
user = await session.get(User, 1)

# Благодаря relationship, можно обращаться к лекарствам как к атрибуту:
for med in user.medications:
    print(f"{med.name}: {med.dosage}")

# И наоборот: от лекарства к пользователю
medication = await session.get(Medication, 5)
print(f"Принадлежит: {medication.user.email}")
```

#### Полная цепочка связей IsterApp

```python
# Цепочка: User -> Medication -> Schedule -> Intake

class Schedule(Base):
    __tablename__ = "schedules"

    id: Mapped[int] = mapped_column(primary_key=True)
    medication_id: Mapped[int] = mapped_column(
        ForeignKey("medications.id", ondelete="CASCADE")
    )
    time: Mapped[str] = mapped_column(Time)
    days_of_week: Mapped[list[int]] = mapped_column(
        ARRAY(INTEGER),
        default=[0, 1, 2, 3, 4, 5, 6]  # Все дни недели
    )
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)

    # Связи
    medication: Mapped["Medication"] = relationship(back_populates="schedules")
    intakes: Mapped[list["Intake"]] = relationship(
        back_populates="schedule",
        cascade="all, delete-orphan"
    )


class Intake(Base):
    __tablename__ = "intakes"

    id: Mapped[int] = mapped_column(primary_key=True)
    schedule_id: Mapped[int] = mapped_column(
        ForeignKey("schedules.id", ondelete="CASCADE")
    )
    status: Mapped[str] = mapped_column(String(20), default="pending")
    taken_at: Mapped[datetime | None] = mapped_column(DateTime, nullable=True)
    scheduled_for: Mapped[datetime] = mapped_column(DateTime)

    # Связь
    schedule: Mapped["Schedule"] = relationship(back_populates="intakes")
```

### Session -- сессии и Unit of Work

Session -- это "рабочая область", в которой вы выполняете операции с БД. Она
отслеживает все изменения и отправляет их в базу при `commit()`.

```
    Ваш код                   Session                    БД
    +---------+               +----------+               +-----+
    |         | session.add() |          |               |     |
    | Создать |  -----------> | Отслежи- |               |     |
    | объект  |               | вает     |               |     |
    |         | session.add() | изменения|               |     |
    | Изменить|  -----------> | (Unit of |               |     |
    | объект  |               | Work)    |               |     |
    |         |               |          | session.      |     |
    |         | commit()      |          | flush()       |     |
    |         |  -----------> | Отправ-  | INSERT/UPDATE |     |
    |         |               | ляет всё | ----------->  |     |
    |         |               | разом    |               |     |
    +---------+               +----------+               +-----+

    commit() = flush() + закрытие транзакции
    flush()  = отправить SQL в БД, но не фиксировать транзакцию
```

**Паттерн Unit of Work:**

```python
async with async_session_maker() as session:
    # 1. Читаем данные
    user = await session.get(User, 1)

    # 2. Изменяем объекты (ещё НЕ отправлено в БД!)
    user.email = "newemail@example.com"

    new_med = Medication(user_id=1, name="Витамин C")
    session.add(new_med)  # Ещё НЕ отправлено в БД!

    # 3. Фиксируем ВСЕ изменения разом
    await session.commit()  # Теперь отправлено: UPDATE users + INSERT medications
    # Если commit упал -- ОБА изменения откатываются (транзакция!)
```

### Запросы: select(), filter(), join()

SQLAlchemy 2.0 использует функцию `select()` для построения запросов:

```python
from sqlalchemy import select

# ---------- Базовый SELECT ----------
# SQL: SELECT * FROM medications
stmt = select(Medication)
result = await session.execute(stmt)
all_meds = result.scalars().all()  # Список объектов Medication

# ---------- WHERE ----------
# SQL: SELECT * FROM medications WHERE user_id = 1 AND is_active = TRUE
stmt = select(Medication).where(
    Medication.user_id == 1,       # == вместо = (Python-операторы)
    Medication.is_active == True    # Запятая = AND
)
result = await session.execute(stmt)
active_meds = result.scalars().all()

# ---------- OR ----------
from sqlalchemy import or_

# SQL: WHERE type = 'vitamin' OR type = 'supplement'
stmt = select(Medication).where(
    or_(
        Medication.type == "vitamin",
        Medication.type == "supplement"
    )
)

# ---------- LIKE (поиск по подстроке) ----------
# SQL: WHERE name ILIKE '%витамин%' (регистронезависимый)
stmt = select(Medication).where(
    Medication.name.ilike("%витамин%")
)

# ---------- IN ----------
# SQL: WHERE type IN ('vitamin', 'supplement')
stmt = select(Medication).where(
    Medication.type.in_(["vitamin", "supplement"])
)

# ---------- ORDER BY ----------
# SQL: ORDER BY created_at DESC
stmt = select(Medication).order_by(Medication.created_at.desc())

# ---------- LIMIT и OFFSET ----------
# SQL: LIMIT 10 OFFSET 20
stmt = select(Medication).limit(10).offset(20)

# ---------- Конкретные столбцы ----------
# SQL: SELECT name, dosage FROM medications
stmt = select(Medication.name, Medication.dosage)
result = await session.execute(stmt)
rows = result.all()  # Список кортежей: [('Витамин D', '2000 МЕ'), ...]
```

### JOIN

```python
from sqlalchemy.orm import joinedload

# ---------- Простой JOIN ----------
# SQL: SELECT m.*, s.* FROM medications m
#      JOIN schedules s ON s.medication_id = m.id
#      WHERE m.user_id = 1
stmt = (
    select(Schedule)
    .join(Medication)                          # JOIN по ForeignKey (автоматически!)
    .where(Medication.user_id == 1)
)
result = await session.execute(stmt)
schedules = result.scalars().all()

# ---------- Eager Loading (загрузка связей сразу) ----------
# Проблема: без options() связанные объекты не загружаются
# schedule.medication вызовет ошибку (lazy loading в async запрещён)

# Решение: joinedload() -- загрузить связь сразу, одним запросом
stmt = (
    select(Schedule)
    .join(Medication)
    .where(Medication.user_id == 1)
    .options(joinedload(Schedule.medication))  # Загрузить medication сразу!
)
result = await session.execute(stmt)
schedules = result.scalars().all()

# Теперь можно обращаться к связанному объекту:
for s in schedules:
    print(f"{s.medication.name} в {s.time}")  # Работает!

# ---------- Многоуровневый joinedload ----------
# Загрузить Schedule + Medication + User за один запрос
stmt = (
    select(Intake)
    .options(
        joinedload(Intake.schedule)                        # Intake -> Schedule
            .joinedload(Schedule.medication)                # Schedule -> Medication
    )
)
```

### CRUD операции через ORM

```python
# ==================== CREATE ====================

# Создание нового объекта
medication = Medication(
    user_id=1,
    name="Витамин D3",
    type="vitamin",
    dosage="2000 МЕ",
    notes="Принимать утром после еды"
)

# Добавляем в сессию (ещё не в БД!)
session.add(medication)

# Фиксируем -- теперь в БД
await session.commit()

# Обновляем объект из БД (получаем id, который присвоила БД)
await session.refresh(medication)
print(f"Создано лекарство: id={medication.id}")


# ==================== READ ====================

# Получить по ID
medication = await session.get(Medication, 5)

# Получить один или None
result = await session.execute(
    select(Medication).where(
        Medication.id == 5,
        Medication.user_id == 1
    )
)
medication = result.scalar_one_or_none()  # Medication или None

# Получить список
result = await session.execute(
    select(Medication)
    .where(Medication.user_id == 1, Medication.is_active == True)
    .order_by(Medication.created_at.desc())
)
medications = list(result.scalars().all())


# ==================== UPDATE ====================

# Вариант 1: Изменить атрибуты объекта
medication = await session.get(Medication, 5)
medication.dosage = "4000 МЕ"
medication.notes = "Увеличена дозировка"
await session.commit()

# Вариант 2: Обновить через словарь
update_data = {"dosage": "4000 МЕ", "notes": "Увеличена дозировка"}
for field, value in update_data.items():
    setattr(medication, field, value)
await session.commit()


# ==================== DELETE ====================

# Жёсткое удаление (строка удаляется из БД)
medication = await session.get(Medication, 5)
await session.delete(medication)
await session.commit()

# Мягкое удаление (помечаем как неактивное -- предпочтительно)
medication = await session.get(Medication, 5)
medication.is_active = False
await session.commit()
```

### Миксины и базовые классы

Миксины позволяют добавить общие поля и поведение ко всем моделям:

```python
from datetime import datetime
from sqlalchemy import DateTime
from sqlalchemy.orm import Mapped, mapped_column, DeclarativeBase


class Base(DeclarativeBase):
    pass


class TimestampMixin:
    """Миксин: автоматические поля created_at и updated_at.

    Добавляет два столбца:
    - created_at: когда запись создана
    - updated_at: когда последний раз обновлена
    """
    created_at: Mapped[datetime] = mapped_column(
        DateTime,
        default=datetime.utcnow
    )
    updated_at: Mapped[datetime | None] = mapped_column(
        DateTime,
        default=datetime.utcnow,
        onupdate=datetime.utcnow  # Автоматически обновляется при UPDATE
    )


class SoftDeleteMixin:
    """Миксин: мягкое удаление.

    Вместо удаления строки помечает её как удалённую.
    """
    is_active: Mapped[bool] = mapped_column(default=True)
    deleted_at: Mapped[datetime | None] = mapped_column(
        DateTime, nullable=True, default=None
    )

    def soft_delete(self):
        self.is_active = False
        self.deleted_at = datetime.utcnow()


# Использование миксинов:
class Medication(TimestampMixin, SoftDeleteMixin, Base):
    __tablename__ = "medications"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(255))
    # created_at, updated_at -- из TimestampMixin
    # is_active, deleted_at  -- из SoftDeleteMixin

# Теперь:
med = Medication(name="Витамин D")
med.created_at   # 2025-01-15 10:00:00 (автоматически)
med.is_active     # True (по умолчанию)
med.soft_delete() # is_active=False, deleted_at=NOW()
```

---

## Пример из IsterApp

### Реальные модели IsterApp

Вот как выглядят модели в нашем проекте (файл `backend/app/models/`):

```python
# ---------- backend/app/database.py ----------
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from sqlalchemy.orm import DeclarativeBase
from app.config import settings

# Создаём асинхронный движок (подключение к PostgreSQL через asyncpg)
engine = create_async_engine(
    settings.database_url,   # "postgresql+asyncpg://isterapp:secret@db:5432/isterapp"
    echo=settings.debug,     # True в режиме разработки: печатает SQL в консоль
)

# Фабрика сессий: каждый запрос API получает свою сессию
async_session_maker = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,  # Объекты остаются доступны после commit()
)

class Base(DeclarativeBase):
    """Базовый класс для всех моделей."""
    pass
```

```python
# ---------- backend/app/models/medication.py ----------
from datetime import datetime
from enum import Enum
from sqlalchemy import String, DateTime, ForeignKey, Boolean, Text
from sqlalchemy.orm import Mapped, mapped_column, relationship
from app.database import Base


class MedicationType(str, Enum):
    """Типы лекарств/БАДов.

    str, Enum: наследуется от str, чтобы значения можно было
    использовать как строки ('medicine', 'supplement', 'vitamin').
    """
    MEDICINE = "medicine"       # Лекарство
    SUPPLEMENT = "supplement"   # БАД
    VITAMIN = "vitamin"         # Витамин


class Medication(Base):
    """Модель лекарства/БАДа.

    Связи:
    - user: пользователь-владелец (many-to-one)
    - schedules: расписания приёма (one-to-many)
    """
    __tablename__ = "medications"

    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(
        ForeignKey("users.id", ondelete="CASCADE")
    )
    name: Mapped[str] = mapped_column(String(255))
    type: Mapped[str] = mapped_column(
        String(50),
        default=MedicationType.MEDICINE.value  # "medicine"
    )
    dosage: Mapped[str | None] = mapped_column(String(100), nullable=True)
    notes: Mapped[str | None] = mapped_column(Text, nullable=True)
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow)

    # Связи
    user: Mapped["User"] = relationship(back_populates="medications")
    schedules: Mapped[list["Schedule"]] = relationship(
        back_populates="medication",
        cascade="all, delete-orphan"
    )
```

### Реальный сервис с CRUD

Файл `backend/app/services/medication.py` -- бизнес-логика работы с лекарствами:

```python
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from app.models.medication import Medication
from app.schemas.medication import MedicationCreate, MedicationUpdate


class MedicationService:
    """Сервис для операций с лекарствами.

    Паттерн: сервис принимает сессию БД в конструкторе.
    Каждый метод -- одна бизнес-операция.
    """

    def __init__(self, db: AsyncSession):
        self.db = db

    async def get_all(
        self, user_id: int, is_active: bool | None = None
    ) -> list[Medication]:
        """Получить все лекарства пользователя.

        SQL эквивалент:
        SELECT * FROM medications
        WHERE user_id = :user_id
        [AND is_active = :is_active]
        ORDER BY created_at DESC
        """
        query = select(Medication).where(Medication.user_id == user_id)

        # Опциональная фильтрация по активности
        if is_active is not None:
            query = query.where(Medication.is_active == is_active)

        query = query.order_by(Medication.created_at.desc())

        result = await self.db.execute(query)
        return list(result.scalars().all())

    async def get_by_id(
        self, medication_id: int, user_id: int
    ) -> Medication | None:
        """Получить лекарство по ID (с проверкой владельца).

        SQL эквивалент:
        SELECT * FROM medications
        WHERE id = :medication_id AND user_id = :user_id
        LIMIT 1
        """
        result = await self.db.execute(
            select(Medication).where(
                Medication.id == medication_id,
                Medication.user_id == user_id,  # Проверка: это лекарство этого юзера?
            )
        )
        return result.scalar_one_or_none()

    async def create(
        self, data: MedicationCreate, user_id: int
    ) -> Medication:
        """Создать новое лекарство.

        SQL эквивалент:
        INSERT INTO medications (user_id, name, type, dosage, notes)
        VALUES (:user_id, :name, :type, :dosage, :notes)
        RETURNING *
        """
        # data.model_dump() превращает Pydantic-схему в словарь:
        # {"name": "Витамин D", "type": "vitamin", "dosage": "2000 МЕ"}
        medication = Medication(
            **data.model_dump(),  # Распаковка словаря в аргументы
            user_id=user_id,
        )
        self.db.add(medication)           # Добавить в сессию
        await self.db.commit()            # Зафиксировать в БД
        await self.db.refresh(medication) # Обновить объект (получить id)
        return medication

    async def update(
        self, medication: Medication, data: MedicationUpdate
    ) -> Medication:
        """Обновить лекарство.

        SQL эквивалент:
        UPDATE medications SET name = :name, dosage = :dosage, ...
        WHERE id = :id
        """
        # exclude_unset=True: берём только поля, которые передал клиент
        # Если клиент не передал dosage, мы его не трогаем
        update_data = data.model_dump(exclude_unset=True)

        for field, value in update_data.items():
            setattr(medication, field, value)  # medication.name = "Новое имя"

        await self.db.commit()
        await self.db.refresh(medication)
        return medication

    async def delete(self, medication: Medication) -> None:
        """Мягкое удаление (soft delete).

        SQL эквивалент:
        UPDATE medications SET is_active = FALSE WHERE id = :id
        (а не DELETE FROM medications!)
        """
        medication.is_active = False
        await self.db.commit()
```

### Сложный запрос: расписание на сегодня

Файл `backend/app/services/intake.py` -- получение расписания на сегодня:

```python
async def get_today(self, user_id: int) -> list[dict]:
    """Получить расписание приёмов на сегодня.

    Этот метод делает 2 запроса:
    1. Получить все активные расписания пользователя (с JOIN)
    2. Получить уже созданные записи о приёмах за сегодня

    Затем объединяет результаты в Python.
    """
    today = date.today()
    today_weekday = today.weekday()  # 0=пн, 1=вт, ..., 6=вс

    # Запрос 1: Все активные расписания с лекарствами
    # SQL: SELECT s.*, m.* FROM schedules s
    #      JOIN medications m ON m.id = s.medication_id
    #      WHERE m.user_id = :user_id
    #        AND m.is_active = TRUE
    #        AND s.is_active = TRUE
    schedules_result = await self.db.execute(
        select(Schedule)
        .join(Medication)                        # JOIN medications
        .where(
            Medication.user_id == user_id,       # Только этого пользователя
            Medication.is_active == True,         # Только активные лекарства
            Schedule.is_active == True,           # Только активные расписания
        )
        .options(joinedload(Schedule.medication)) # Загрузить medication сразу
    )
    schedules = list(schedules_result.scalars().all())

    # Фильтр по дню недели (в Python, потому что ARRAY в async сложно)
    today_schedules = [
        s for s in schedules
        if today_weekday in s.days_of_week
    ]

    # Запрос 2: Уже существующие приёмы за сегодня
    start_of_day = datetime.combine(today, datetime.min.time())
    end_of_day = datetime.combine(today, datetime.max.time())

    intakes_result = await self.db.execute(
        select(Intake).where(
            Intake.scheduled_for >= start_of_day,
            Intake.scheduled_for <= end_of_day,
        )
    )
    existing_intakes = {
        i.schedule_id: i
        for i in intakes_result.scalars().all()
    }

    # Объединяем: расписание + факт приёма
    result = []
    for schedule in today_schedules:
        intake = existing_intakes.get(schedule.id)
        result.append({
            "schedule_id": schedule.id,
            "medication_name": schedule.medication.name,  # Из joinedload!
            "scheduled_time": schedule.time.strftime("%H:%M"),
            "status": intake.status if intake else "pending",
        })

    return sorted(result, key=lambda x: x["scheduled_time"])
```

---

## Частые ошибки

### 1. Lazy loading в асинхронном режиме

```python
# НЕПРАВИЛЬНО: lazy loading запрещён в async!
medication = await session.get(Medication, 1)
print(medication.user.email)  # MissingGreenlet error!
# SQLAlchemy не может сделать синхронный запрос внутри async

# ПРАВИЛЬНО: используйте joinedload() или selectinload()
result = await session.execute(
    select(Medication)
    .where(Medication.id == 1)
    .options(joinedload(Medication.user))  # Загрузить user сразу!
)
medication = result.scalar_one()
print(medication.user.email)  # Работает!
```

### 2. Забыли await

```python
# НЕПРАВИЛЬНО: забыли await -- получим coroutine вместо результата
result = session.execute(select(Medication))  # Это coroutine, а не результат!
medications = result.scalars().all()  # AttributeError!

# ПРАВИЛЬНО:
result = await session.execute(select(Medication))
medications = result.scalars().all()
```

### 3. expire_on_commit

```python
# НЕПРАВИЛЬНО: после commit() атрибуты объекта "протухают"
async with async_session_maker() as session:
    med = Medication(name="Тест", user_id=1)
    session.add(med)
    await session.commit()
    print(med.name)  # DetachedInstanceError! (expire_on_commit=True по умолчанию)

# ПРАВИЛЬНО: вариант 1 -- expire_on_commit=False (как в IsterApp)
async_session_maker = async_sessionmaker(
    engine,
    expire_on_commit=False  # Объекты доступны после commit
)

# ПРАВИЛЬНО: вариант 2 -- refresh после commit
await session.commit()
await session.refresh(med)  # Перезагрузить из БД
print(med.name)  # Работает!
```

### 4. Неправильное сравнение с None

```python
# НЕПРАВИЛЬНО: Python-оператор is не работает в SQL!
select(Medication).where(Medication.dosage is None)  # Всегда True!

# ПРАВИЛЬНО: используйте .is_() и .is_not()
select(Medication).where(Medication.dosage.is_(None))
select(Medication).where(Medication.dosage.is_not(None))
```

### 5. Множественное создание объектов без flush

```python
# НЕПРАВИЛЬНО: создаём medication и schedule, но id ещё нет
medication = Medication(name="Тест", user_id=1)
session.add(medication)
# medication.id == None!
schedule = Schedule(medication_id=medication.id)  # None! Ошибка!

# ПРАВИЛЬНО: flush() чтобы получить id
medication = Medication(name="Тест", user_id=1)
session.add(medication)
await session.flush()  # Отправить INSERT, но не коммитить
# Теперь medication.id == 5 (присвоено БД)
schedule = Schedule(medication_id=medication.id)  # 5 -- работает!
session.add(schedule)
await session.commit()

# ИЛИ использовать relationship (SQLAlchemy сам разберётся с порядком):
medication = Medication(name="Тест", user_id=1)
schedule = Schedule(time=time(8, 0))
medication.schedules.append(schedule)  # Связать через relationship
session.add(medication)
await session.commit()  # SQLAlchemy сам вставит medication, затем schedule
```

---

## Практика

### Задание 1: Создание модели (уровень: начинающий)

Создайте модель `Doctor` со следующими полями:
- id (первичный ключ)
- name (строка, обязательное)
- specialization (строка, необязательное)
- phone (строка, уникальное)
- created_at (дата и время, автоматическое)

Добавьте связь: у одного врача может быть много лекарств (добавьте поле
`doctor_id` в модель Medication).

<details>
<summary>Решение</summary>

```python
class Doctor(Base):
    __tablename__ = "doctors"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(255))
    specialization: Mapped[str | None] = mapped_column(String(100), nullable=True)
    phone: Mapped[str | None] = mapped_column(String(20), unique=True, nullable=True)
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow)

    # Связь: Doctor -> [Medication, ...]
    medications: Mapped[list["Medication"]] = relationship(back_populates="doctor")


# Добавить в Medication:
class Medication(Base):
    # ...существующие поля...
    doctor_id: Mapped[int | None] = mapped_column(
        ForeignKey("doctors.id"), nullable=True
    )
    doctor: Mapped["Doctor | None"] = relationship(back_populates="medications")
```

</details>

### Задание 2: Запросы (уровень: средний)

Напишите функции для MedicationService:

1. `search(user_id, query)` -- поиск лекарств по имени (ILIKE)
2. `get_by_type(user_id, med_type)` -- лекарства определённого типа
3. `count_by_type(user_id)` -- количество лекарств каждого типа

<details>
<summary>Решение</summary>

```python
from sqlalchemy import func

async def search(self, user_id: int, query: str) -> list[Medication]:
    result = await self.db.execute(
        select(Medication)
        .where(
            Medication.user_id == user_id,
            Medication.is_active == True,
            Medication.name.ilike(f"%{query}%")
        )
    )
    return list(result.scalars().all())

async def get_by_type(self, user_id: int, med_type: str) -> list[Medication]:
    result = await self.db.execute(
        select(Medication)
        .where(
            Medication.user_id == user_id,
            Medication.type == med_type,
            Medication.is_active == True
        )
        .order_by(Medication.name)
    )
    return list(result.scalars().all())

async def count_by_type(self, user_id: int) -> list[tuple[str, int]]:
    result = await self.db.execute(
        select(Medication.type, func.count(Medication.id))
        .where(
            Medication.user_id == user_id,
            Medication.is_active == True
        )
        .group_by(Medication.type)
    )
    return list(result.all())
    # [('vitamin', 3), ('supplement', 2), ('medicine', 1)]
```

</details>

### Задание 3: Сложный запрос с JOIN (уровень: продвинутый)

Напишите метод `get_adherence_report(user_id, days=30)`, который вернёт для
каждого лекарства: название, общее количество запланированных приёмов, количество
принятых, процент соблюдения за последние N дней. Используйте `func.count`,
`case()` и `joinedload()`.

<details>
<summary>Решение</summary>

```python
from sqlalchemy import func, case

async def get_adherence_report(self, user_id: int, days: int = 30):
    cutoff = datetime.utcnow() - timedelta(days=days)

    result = await self.db.execute(
        select(
            Medication.name,
            func.count(Intake.id).label("total"),
            func.count(
                case((Intake.status == "taken", 1))
            ).label("taken"),
        )
        .join(Schedule, Schedule.medication_id == Medication.id)
        .join(Intake, Intake.schedule_id == Schedule.id)
        .where(
            Medication.user_id == user_id,
            Medication.is_active == True,
            Intake.scheduled_for >= cutoff,
        )
        .group_by(Medication.name)
        .order_by(Medication.name)
    )
    rows = result.all()
    return [
        {
            "medication": row.name,
            "total": row.total,
            "taken": row.taken,
            "adherence": round(row.taken / row.total * 100, 1) if row.total > 0 else 0,
        }
        for row in rows
    ]
```

</details>

---

## Что дальше

Теперь, когда вы знаете SQLAlchemy ORM, переходите к следующим темам:

1. **[Асинхронная работа с БД](./04-async-database.md)** -- глубокое погружение
   в async/await с базой данных
2. **[Alembic -- миграции](./05-alembic-migrations.md)** -- как обновлять
   структуру БД без потери данных

**Полезные ресурсы:**
- [SQLAlchemy 2.0 Docs](https://docs.sqlalchemy.org/en/20/) -- официальная документация
- [SQLAlchemy 2.0 Tutorial](https://docs.sqlalchemy.org/en/20/tutorial/) -- пошаговый учебник
- [Awesome SQLAlchemy](https://github.com/dahlia/awesome-sqlalchemy) -- коллекция ресурсов
