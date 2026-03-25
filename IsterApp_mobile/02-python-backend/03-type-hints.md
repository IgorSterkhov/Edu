# Типизация в Python

## Что вы узнаете

В этом уроке мы разберём:

- Зачем нужна типизация в динамическом языке
- Базовые аннотации типов: int, str, bool, float
- Коллекции: list[str], dict[str, int], Optional[str]
- Продвинутые типы: Union, Any, TypeVar
- Типизация функций
- Dataclasses -- классы данных
- Связь типизации с Pydantic (типы как валидация)
- Проверка типов с помощью mypy
- Как типизация используется в IsterApp

---

## Простыми словами

Представьте, что вы работаете на почте. К вам приходят посылки, и вам нужно
их сортировать. Без этикеток вы не знаете, что внутри -- хрупкий фарфор или
кирпичи. Приходится открывать каждую посылку, чтобы понять, как с ней обращаться.

**Типизация -- это этикетки на посылках.** Вы сразу видите: "Хрупкое!",
"Тяжёлое!", "Скоропортящееся!". Не нужно открывать -- вы знаете, что внутри.

```
Без типов (динамическая типизация):
┌─────────┐   ┌─────────┐   ┌─────────┐
│  ?????  │   │  ?????  │   │  ?????  │
│         │   │         │   │         │
└─────────┘   └─────────┘   └─────────┘
  Что это?      А это?        И это?

С типами (аннотации):
┌─────────┐   ┌─────────┐   ┌─────────┐
│ name:str│   │ age:int │   │ active: │
│ "Игорь" │   │   25    │   │  bool   │
└─────────┘   └─────────┘   └─────────┘
  Строка!       Число!       Логическое!
```

Python -- **динамически типизированный** язык. Это значит, что типы проверяются
во время выполнения, а не при компиляции. Аннотации типов в Python -- это
**подсказки** (type hints), они не влияют на выполнение программы, но делают
код понятнее и позволяют инструментам находить ошибки ДО запуска.

---

## Как это работает

### Зачем типизация в динамическом языке?

```
Без типов (обычный Python):

def create_medication(name, dosage, med_type):
    ...

Вопросы:
- name -- это str? bytes? что-то ещё?
- dosage -- это число? строка "500 мг"?
- med_type -- строка "medicine"? число? enum?
- Что функция возвращает?

Чтобы узнать, нужно ЧИТАТЬ код функции или документацию.


С типами (типизированный Python):

def create_medication(
    name: str,
    dosage: str | None,
    med_type: MedicationType
) -> Medication:
    ...

Сразу видно:
- name -- строка
- dosage -- строка или None
- med_type -- перечисление MedicationType
- Возвращает объект Medication
```

### Пирамида пользы от типов

```
                    ▲
                   ╱ ╲
                  ╱   ╲
                 ╱ mypy╲         3. Автоматическая проверка
                ╱ находит╲        типов до запуска кода
               ╱ ошибки   ╲
              ╱─────────────╲
             ╱               ╲
            ╱   IDE подсказки ╲   2. Автодополнение, навигация,
           ╱   и рефакторинг   ╲   рефакторинг в IDE
          ╱─────────────────────╲
         ╱                       ╲
        ╱   Документация кода     ╲  1. Код сам себя документирует
       ╱   (читаемость)            ╲
      ╱─────────────────────────────╲
```

---

## Примеры

### 1. Базовые аннотации типов

```python
# ═══════════════════════════════════════════════
# Простые типы
# ═══════════════════════════════════════════════

# Переменные с аннотациями типов
medication_name: str = "Витамин D"
dosage_amount: int = 500
temperature: float = 36.6
is_active: bool = True

# None -- специальный тип
notes: None = None

# Аннотация без присвоения (объявление типа переменной)
user_id: int  # Будет присвоено позже


# ═══════════════════════════════════════════════
# Типизация функций
# ═══════════════════════════════════════════════

# Аргументы и возвращаемое значение
def format_dosage(amount: int, unit: str = "мг") -> str:
    """
    amount: int -- принимает целое число
    unit: str -- принимает строку (по умолчанию "мг")
    -> str -- возвращает строку
    """
    return f"{amount} {unit}"


# Функция, которая ничего не возвращает
def log_intake(medication_name: str, time: str) -> None:
    """-> None означает, что функция не возвращает значение."""
    print(f"[{time}] Принято: {medication_name}")


# Функция с несколькими типами возврата
def find_medication(name: str) -> dict | None:
    """Возвращает dict если нашли, None если нет."""
    medications = {"Витамин D": {"dosage": "500 мг"}}
    return medications.get(name)
```

### 2. Коллекции

```python
# ═══════════════════════════════════════════════
# Современный синтаксис (Python 3.10+)
# ═══════════════════════════════════════════════

# list -- список элементов одного типа
medication_names: list[str] = ["Витамин D", "Омега-3", "Магний"]
dosages: list[int] = [500, 1000, 400]

# dict -- словарь с типами ключа и значения
medication_info: dict[str, str] = {
    "name": "Витамин D",
    "dosage": "500 мг",
}

# dict с разными типами значений
settings: dict[str, int | str | bool] = {
    "timeout": 30,
    "host": "localhost",
    "debug": True,
}

# set -- множество уникальных элементов
active_days: set[int] = {0, 1, 2, 3, 4}

# tuple -- кортеж фиксированной длины
# Каждый элемент может быть своего типа
coordinates: tuple[float, float] = (55.7558, 37.6173)
medication_record: tuple[str, int, bool] = ("Витамин D", 500, True)

# tuple произвольной длины
medication_ids: tuple[int, ...] = (1, 2, 3, 4, 5)


# ═══════════════════════════════════════════════
# Старый синтаксис (Python 3.6-3.9) -- с импортами
# ═══════════════════════════════════════════════

from typing import List, Dict, Set, Tuple

# Тот же смысл, другая запись
medication_names: List[str] = ["Витамин D", "Омега-3"]
medication_info: Dict[str, str] = {"name": "Витамин D"}
active_days: Set[int] = {0, 1, 2, 3, 4}
coordinates: Tuple[float, float] = (55.7558, 37.6173)

# В новом Python (3.10+) используйте встроенные типы (list, dict, set, tuple)
# Импорты из typing нужны только для Python 3.6-3.9
```

### 3. Optional, Union и специальные типы

```python
from typing import Any


# ═══════════════════════════════════════════════
# Optional -- значение может быть None
# ═══════════════════════════════════════════════

# Два эквивалентных способа записи:
from typing import Optional

# Старый стиль (Python 3.6+)
dosage: Optional[str] = None     # str или None

# Новый стиль (Python 3.10+) -- рекомендуется
dosage: str | None = None        # str или None

# Разница между str и str | None:
def get_medication_name(med_id: int) -> str:
    """Всегда возвращает строку. Гарантия!"""
    return "Витамин D"

def find_medication_name(med_id: int) -> str | None:
    """Может вернуть строку, а может None. Проверяй!"""
    if med_id == 1:
        return "Витамин D"
    return None

# Вызывающий код должен проверить на None:
name = find_medication_name(99)
if name is not None:
    print(name.upper())  # Безопасно: мы знаем, что это str
# print(name.upper())  # Опасно! name может быть None


# ═══════════════════════════════════════════════
# Union -- одно из нескольких значений
# ═══════════════════════════════════════════════

# Старый стиль
from typing import Union
result: Union[str, int] = "hello"
result: Union[str, int] = 42

# Новый стиль (Python 3.10+)
result: str | int = "hello"
result: str | int = 42

# Пример: ID может быть числом или строкой UUID
def get_item(item_id: int | str) -> dict:
    if isinstance(item_id, int):
        return {"id": item_id}
    else:
        return {"uuid": item_id}


# ═══════════════════════════════════════════════
# Any -- любой тип (отключает проверку типов)
# ═══════════════════════════════════════════════

def log_anything(data: Any) -> None:
    """Принимает что угодно. Используйте осторожно!"""
    print(data)

# Any -- это "аварийный выход". Старайтесь избегать его,
# потому что он отключает все проверки типов.
```

### 4. TypeVar -- обобщённые типы (Generics)

```python
from typing import TypeVar

# TypeVar создаёт "переменную типа" -- тип определяется при вызове
T = TypeVar("T")

def first_element(items: list[T]) -> T:
    """Возвращает первый элемент списка.

    Если передать list[str], вернёт str.
    Если передать list[int], вернёт int.
    """
    return items[0]

# При вызове T подставляется автоматически:
name = first_element(["Витамин D", "Омега-3"])  # T = str, результат: str
count = first_element([1, 2, 3])                 # T = int, результат: int


# TypeVar с ограничениями -- T может быть только определёнными типами
Number = TypeVar("Number", int, float)

def double(value: Number) -> Number:
    """Удваивает число. Работает и с int, и с float."""
    return value * 2

result1 = double(5)     # int -> int = 10
result2 = double(3.14)  # float -> float = 6.28
# double("hello")       # mypy ошибка: str не входит в Number
```

### 5. Типизация сложных структур

```python
from typing import Callable, Iterator, Generator
from collections.abc import AsyncGenerator


# ═══════════════════════════════════════════════
# Callable -- тип для функций
# ═══════════════════════════════════════════════

# Callable[[аргументы], возвращаемый_тип]
def apply_filter(
    medications: list[dict],
    filter_fn: Callable[[dict], bool]   # Функция: dict -> bool
) -> list[dict]:
    """Применяет фильтр к списку лекарств."""
    return [m for m in medications if filter_fn(m)]

# Использование:
active_meds = apply_filter(
    medications,
    lambda m: m["is_active"]  # Это Callable[[dict], bool]
)


# ═══════════════════════════════════════════════
# Генераторы
# ═══════════════════════════════════════════════

def medication_ids() -> Generator[int, None, None]:
    """Генератор ID лекарств."""
    yield 1
    yield 2
    yield 3

# Для async генераторов (как get_db в IsterApp):
async def get_db() -> AsyncGenerator[AsyncSession, None]:
    """Асинхронный генератор сессий БД."""
    async with async_session_maker() as session:
        try:
            yield session
        finally:
            await session.close()


# ═══════════════════════════════════════════════
# Вложенные типы
# ═══════════════════════════════════════════════

# Список словарей
medications: list[dict[str, str | int | bool]] = [
    {"name": "Витамин D", "dosage": 500, "active": True},
    {"name": "Омега-3", "dosage": 1000, "active": True},
]

# Словарь со списками
schedule: dict[str, list[str]] = {
    "monday": ["08:00", "20:00"],
    "tuesday": ["08:00"],
}

# Совет: если вложенность глубокая -- создайте отдельный тип
MedicationDict = dict[str, str | int | bool]
MedicationList = list[MedicationDict]

medications: MedicationList = [...]  # Гораздо читаемее!
```

### 6. Dataclasses -- классы данных

```python
from dataclasses import dataclass, field
from datetime import datetime


# dataclass автоматически создаёт __init__, __repr__, __eq__
@dataclass
class MedicationInfo:
    """Информация о лекарстве.

    Без dataclass пришлось бы вручную писать __init__,
    где каждое поле присваивается через self.name = name.
    Dataclass делает это автоматически.
    """
    name: str
    dosage: str
    med_type: str = "medicine"            # Значение по умолчанию
    is_active: bool = True                 # Значение по умолчанию
    tags: list[str] = field(default_factory=list)  # Мутабельное значение


# Использование -- __init__ создан автоматически
med = MedicationInfo(name="Витамин D", dosage="500 мг", med_type="vitamin")
print(med)
# MedicationInfo(name='Витамин D', dosage='500 мг', med_type='vitamin',
#                is_active=True, tags=[])

# Сравнение -- __eq__ создан автоматически
med2 = MedicationInfo(name="Витамин D", dosage="500 мг", med_type="vitamin")
print(med == med2)  # True


# ─── Неизменяемый dataclass ─────────────────────

@dataclass(frozen=True)
class TokenPayload:
    """Содержимое JWT-токена (нельзя изменить после создания)."""
    sub: int          # ID пользователя
    exp: datetime     # Время истечения
    token_type: str   # "access" или "refresh"

payload = TokenPayload(sub=1, exp=datetime.utcnow(), token_type="access")
# payload.sub = 2  # FrozenInstanceError! Нельзя изменить!


# ─── Dataclass с валидацией ─────────────────────

@dataclass
class ScheduleInfo:
    """Расписание приёма с валидацией.

    __post_init__ вызывается сразу после __init__
    """
    time: str
    days_of_week: list[int]

    def __post_init__(self):
        """Проверяем данные после создания."""
        # Проверяем формат времени
        parts = self.time.split(":")
        if len(parts) != 2:
            raise ValueError(f"Неверный формат времени: {self.time}")

        hour, minute = int(parts[0]), int(parts[1])
        if not (0 <= hour <= 23 and 0 <= minute <= 59):
            raise ValueError(f"Неверное время: {self.time}")

        # Проверяем дни недели
        for day in self.days_of_week:
            if day < 0 or day > 6:
                raise ValueError(f"День недели должен быть 0-6, получено: {day}")

schedule = ScheduleInfo("08:30", [0, 1, 2, 3, 4])    # OK
# schedule = ScheduleInfo("25:00", [0])               # ValueError!
# schedule = ScheduleInfo("08:00", [7])               # ValueError!
```

### 7. От dataclass к Pydantic -- типы как валидация

```python
# Dataclass -- хорош для внутренних структур данных
# Pydantic -- идеален для ВНЕШНИХ данных (API, конфиги, формы)

# Разница:
# - dataclass: валидация вручную в __post_init__
# - Pydantic: валидация автоматическая при создании объекта

from pydantic import BaseModel, EmailStr

class UserCreate(BaseModel):
    """Pydantic автоматически валидирует типы при создании.

    Если передать неправильный тип -- получим понятную ошибку,
    а не крэш в середине работы программы.
    """
    email: EmailStr       # Автоматическая проверка формата email
    password: str         # Должна быть строка

# Автоматическая валидация:
user = UserCreate(email="igor@example.com", password="secret123")  # OK

# Автоматическое приведение типов:
user = UserCreate(email="igor@example.com", password=12345)
print(user.password)  # "12345" -- число автоматически стало строкой!

# Ошибка валидации -- понятное сообщение:
try:
    user = UserCreate(email="not-an-email", password="secret")
except Exception as e:
    print(e)
    # value is not a valid email address: An email address must have an @-sign.
```

```
Когда что использовать:

┌─────────────────────────┬───────────────────────────────┐
│       dataclass         │         Pydantic              │
├─────────────────────────┼───────────────────────────────┤
│ Внутренние структуры    │ Входные данные (API, формы)   │
│ Нет авто-валидации      │ Автоматическая валидация      │
│ Быстрее (нет overhead)  │ Чуть медленнее (валидация)    │
│ Стандартная библиотека  │ Нужна установка (pip install) │
│ Нет сериализации в JSON │ model_dump(), model_dump_json()│
└─────────────────────────┴───────────────────────────────┘
```

### 8. mypy -- статическая проверка типов

```python
# mypy проверяет типы ДО запуска кода
# Установка: pip install mypy
# Запуск: mypy your_file.py

# Пример файла с ошибками типов:

def get_medication_dosage(name: str) -> int:
    """Возвращает дозировку в мг."""
    dosages = {"Витамин D": 500, "Омега-3": 1000}
    return dosages.get(name)  # mypy ошибка!
    # error: Incompatible return value type (got "int | None", expected "int")
    # .get() может вернуть None, а мы обещали вернуть int!

# Исправление 1: изменить тип возврата
def get_medication_dosage(name: str) -> int | None:
    dosages = {"Витамин D": 500, "Омега-3": 1000}
    return dosages.get(name)  # OK

# Исправление 2: обработать None
def get_medication_dosage(name: str) -> int:
    dosages = {"Витамин D": 500, "Омега-3": 1000}
    result = dosages.get(name)
    if result is None:
        raise KeyError(f"Лекарство '{name}' не найдено")
    return result  # OK, mypy знает, что здесь result -- int
```

```bash
# Запуск mypy
$ mypy backend/app/

# Пример вывода:
# app/services/medication.py:15: error: Argument 1 to "get_all" has
#   incompatible type "str"; expected "int"
# app/routers/auth.py:22: error: Return value expected but got None
# Found 2 errors in 2 files
```

---

## Пример из IsterApp

### Модели SQLAlchemy с типами Mapped[]

В IsterApp все модели базы данных используют типизированный синтаксис
SQLAlchemy 2.0 с `Mapped[]`:

```python
# backend/app/models/medication.py

from datetime import datetime
from enum import Enum
from sqlalchemy import String, DateTime, ForeignKey, Boolean, Text
from sqlalchemy.orm import Mapped, mapped_column, relationship
from app.database import Base


class MedicationType(str, Enum):
    """Перечисление типов лекарств.

    str в наследовании означает, что значения enum -- строки.
    Это важно для сериализации в JSON.
    """
    MEDICINE = "medicine"
    SUPPLEMENT = "supplement"
    VITAMIN = "vitamin"


class Medication(Base):
    __tablename__ = "medications"

    # Mapped[int] -- сообщает и Python, и SQLAlchemy, что это число
    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"))
    name: Mapped[str] = mapped_column(String(255))

    # Mapped[str | None] -- значение может быть NULL в БД
    dosage: Mapped[str | None] = mapped_column(String(100), nullable=True)
    notes: Mapped[str | None] = mapped_column(Text, nullable=True)

    # Mapped[bool] -- логическое значение
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)

    # Mapped[datetime] -- дата и время
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow)

    # Mapped[list["Schedule"]] -- связь "один ко многим"
    # У одного лекарства может быть несколько расписаний
    schedules: Mapped[list["Schedule"]] = relationship(
        back_populates="medication", cascade="all, delete-orphan"
    )
```

### Pydantic-схемы с типами

Схемы определяют формат данных, которые принимает и возвращает API:

```python
# backend/app/schemas/medication.py

from datetime import datetime
from pydantic import BaseModel, ConfigDict
from app.models.medication import MedicationType


class MedicationBase(BaseModel):
    """Базовая схема -- общие поля для создания и ответа.

    Типы полей определяют:
    1. Что ожидается на входе (валидация)
    2. Что будет в ответе (сериализация)
    3. Как выглядит документация Swagger
    """
    name: str                                      # Обязательное поле
    type: MedicationType = MedicationType.MEDICINE  # С значением по умолчанию
    dosage: str | None = None                      # Необязательное поле
    notes: str | None = None                       # Необязательное поле


class MedicationCreate(MedicationBase):
    """Схема для СОЗДАНИЯ лекарства.

    Наследует все поля от MedicationBase.
    При POST-запросе FastAPI автоматически валидирует тело запроса
    по этой схеме.
    """
    pass  # Ничего не добавляем -- достаточно полей родителя


class MedicationUpdate(BaseModel):
    """Схема для ОБНОВЛЕНИЯ лекарства.

    Все поля -- Optional (str | None), потому что при обновлении
    можно передать только те поля, которые нужно изменить.
    """
    name: str | None = None
    type: MedicationType | None = None
    dosage: str | None = None
    notes: str | None = None
    is_active: bool | None = None


class MedicationResponse(MedicationBase):
    """Схема ОТВЕТА -- что возвращается клиенту.

    Наследует поля MedicationBase + добавляет id, is_active, created_at.
    """
    id: int
    is_active: bool
    created_at: datetime

    # from_attributes=True позволяет создать схему из ORM-объекта:
    # MedicationResponse.model_validate(medication_orm_object)
    model_config = ConfigDict(from_attributes=True)


class MedicationListResponse(BaseModel):
    """Схема для списка лекарств с метаданными."""
    data: list[MedicationResponse]  # Список лекарств
    meta: dict                       # {"total": 5}
```

### Типизация сервисов

```python
# backend/app/services/medication.py

from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession
from app.models.medication import Medication
from app.schemas.medication import MedicationCreate, MedicationUpdate


class MedicationService:
    """Сервис для операций с лекарствами.

    Благодаря типизации:
    - IDE подсказывает методы объекта db (AsyncSession)
    - mypy проверяет, что мы возвращаем правильный тип
    - Другие разработчики сразу видят контракт метода
    """

    def __init__(self, db: AsyncSession):
        self.db = db  # IDE знает, что db -- это AsyncSession

    async def get_all(
        self,
        user_id: int,                    # Принимает целое число
        is_active: bool | None = None    # Необязательный фильтр
    ) -> list[Medication]:               # Возвращает список ORM-объектов
        query = select(Medication).where(Medication.user_id == user_id)
        if is_active is not None:
            query = query.where(Medication.is_active == is_active)
        result = await self.db.execute(query)
        return list(result.scalars().all())

    async def create(
        self,
        data: MedicationCreate,   # Принимает Pydantic-схему
        user_id: int
    ) -> Medication:               # Возвращает ORM-объект
        medication = Medication(
            **data.model_dump(),   # Преобразуем Pydantic -> dict -> kwargs
            user_id=user_id,
        )
        self.db.add(medication)
        await self.db.commit()
        await self.db.refresh(medication)
        return medication
```

### Типизация зависимостей (deps.py)

```python
# backend/app/routers/deps.py

from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from sqlalchemy.ext.asyncio import AsyncSession

from app.database import get_db
from app.models.user import User
from app.services.auth import AuthService


security = HTTPBearer()


async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: AsyncSession = Depends(get_db),
) -> User:    # Гарантируем: если функция вернулась -- это User, не None
    """Получить текущего пользователя из JWT.

    Тип возврата -> User (не User | None!) означает:
    если пользователь не найден -- функция выбросит исключение,
    а не вернёт None. Вызывающий код может быть уверен,
    что получит валидный объект User.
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

    return user  # Гарантированно User, не None
```

---

## Частые ошибки

### 1. Путаница между типом и значением

```python
# НЕПРАВИЛЬНО -- str() создаёт пустую строку, а не аннотацию
name: str() = "hello"  # TypeError!

# ПРАВИЛЬНО -- str без скобок -- это тип
name: str = "hello"
```

### 2. Изменяемые значения по умолчанию в аннотациях

```python
# НЕПРАВИЛЬНО -- список будет общим для всех экземпляров
@dataclass
class Schedule:
    days: list[int] = [0, 1, 2, 3, 4]  # Опасно!

# ПРАВИЛЬНО -- используйте field(default_factory=...)
from dataclasses import dataclass, field

@dataclass
class Schedule:
    days: list[int] = field(default_factory=lambda: [0, 1, 2, 3, 4])
```

### 3. Забыли Optional для аргументов с None

```python
# НЕПРАВИЛЬНО -- mypy предупредит
def get_dosage(name: str, default: str = None) -> str:
    # Argument "default" has incompatible default value "None"
    pass

# ПРАВИЛЬНО -- явно указываем, что может быть None
def get_dosage(name: str, default: str | None = None) -> str | None:
    pass
```

### 4. Циклические импорты из-за типов

```python
# models/user.py
from app.models.medication import Medication  # Циклический импорт!

class User(Base):
    medications: Mapped[list[Medication]]  # Ошибка!

# ПРАВИЛЬНО -- используйте строку (forward reference)
class User(Base):
    medications: Mapped[list["Medication"]]  # Строка вместо класса

# Python разрешит строку "Medication" позже, когда все модели загрузятся
```

### 5. Игнорирование предупреждений mypy

```python
# Не используйте type: ignore без причины!

result = some_function()  # type: ignore  # ПЛОХО -- прячет реальную ошибку

# Если ДЕЙСТВИТЕЛЬНО нужно -- добавьте комментарий с причиной
result = some_function()  # type: ignore[return-value]  # Библиотека без типов
```

---

## Практика

### Задание 1: Типизация функций (уровень: начинающий)

Добавьте аннотации типов ко всем функциям:

```python
def calculate_total_dosage(medications, unit):
    """Вычисляет суммарную дозировку.

    medications: список словарей с ключом "dosage" (int)
    unit: строка с единицей измерения
    Возвращает: строка "1500 мг"
    """
    total = sum(m["dosage"] for m in medications)
    return f"{total} {unit}"


def filter_by_type(medications, med_type):
    """Фильтрует лекарства по типу.

    medications: список словарей
    med_type: строка с типом или None (все типы)
    Возвращает: отфильтрованный список
    """
    if med_type is None:
        return medications
    return [m for m in medications if m["type"] == med_type]


def find_medication(medications, name):
    """Ищет лекарство по имени.

    medications: список словарей
    name: строка
    Возвращает: словарь или None
    """
    for m in medications:
        if m["name"] == name:
            return m
    return None
```

### Задание 2: Dataclass для расписания (уровень: средний)

Создайте типизированные dataclasses для системы расписаний:

```python
from dataclasses import dataclass, field
from datetime import time

@dataclass
class ScheduleEntry:
    """Одна запись расписания.
    Поля: medication_name (str), time (time), days (list[int]),
          is_active (bool, default True)
    """
    # Ваш код

@dataclass
class DailySchedule:
    """Расписание на день.
    Поля: date (str в формате YYYY-MM-DD), entries (list[ScheduleEntry])
    Методы:
      - active_entries() -> list[ScheduleEntry]  # только активные
      - next_entry(current_time: time) -> ScheduleEntry | None  # следующий приём
    """
    # Ваш код
```

### Задание 3: Строгая типизация с mypy (уровень: продвинутый)

Перепишите следующий код так, чтобы `mypy --strict` не выдавал ошибок:

```python
def process_medications(data):
    results = []
    for item in data:
        if item.get("active"):
            results.append({
                "name": item["name"],
                "dosage": item.get("dosage", "не указано"),
            })
    return results

def get_summary(medications):
    total = len(medications)
    active = len([m for m in medications if m.get("active")])
    return {"total": total, "active": active, "inactive": total - active}
```

Подсказка: определите TypedDict для структуры словаря.

---

## Что дальше

Типизация -- это фундамент для FastAPI и Pydantic. Без понимания типов
невозможно эффективно работать с этими инструментами.

Следующие шаги:

1. **[FastAPI](04-fastapi-framework.md)** -- как фреймворк использует типы
   для автоматической валидации и документации
2. **[Pydantic](05-pydantic-validation.md)** -- валидация данных на основе типов
3. **[Dependency Injection](06-dependency-injection.md)** -- как типы помогают
   в системе зависимостей FastAPI

### Полезные ресурсы

- [PEP 484 -- Type Hints](https://peps.python.org/pep-0484/) -- стандарт типизации
- [mypy documentation](https://mypy.readthedocs.io/) -- статический анализатор типов
- [typing module](https://docs.python.org/3/library/typing.html) -- модуль типов
- [Pydantic docs](https://docs.pydantic.dev/latest/) -- валидация на типах

---

*Следующий урок: [FastAPI -- современный веб-фреймворк](04-fastapi-framework.md)*
