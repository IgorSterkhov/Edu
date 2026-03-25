# Введение в Python

## Что вы узнаете

В этом уроке мы разберём:

- Почему Python стал одним из самых популярных языков для backend-разработки
- Основы синтаксиса: переменные, типы данных, функции
- Структуры данных: списки, словари, множества, кортежи
- Списковые включения (list comprehensions) -- мощный инструмент Python
- Классы и основы объектно-ориентированного программирования
- Виртуальные окружения и управление зависимостями
- Как Python используется в реальном проекте IsterApp

---

## Простыми словами

Представьте, что вы строите дом. Вам нужен универсальный инструмент, который
подходит и для фундамента, и для стен, и для крыши. Python -- это как
швейцарский нож в мире программирования.

Когда человек учит английский, он начинает с простых фраз: "Hello", "My name is..."
Python устроен так же -- вы пишете почти как на английском языке:

```
if user is not None:
    print("Welcome!")
```

Сравните с другими языками, где тот же смысл выглядит гораздо сложнее. Python
был создан Гвидо ван Россумом с одной идеей: **код читают чаще, чем пишут**,
значит, читаемость -- главное.

Для backend-разработки Python стал стандартом, потому что:

- **Быстро прототипировать**: написал -- запустил -- работает
- **Огромная экосистема**: тысячи библиотек для любой задачи
- **Асинхронность**: FastAPI + asyncio обрабатывают тысячи запросов
- **Читаемость**: новый разработчик быстро разберётся в вашем коде

---

## Как это работает

### Архитектура Python-приложения

```
┌─────────────────────────────────────────────────┐
│                  Ваше приложение                 │
│                                                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐   │
│  │ main.py  │  │ models/  │  │  services/   │   │
│  │ (вход)   │──│ (данные) │──│ (логика)     │   │
│  └──────────┘  └──────────┘  └──────────────┘   │
│       │                            │             │
│       ▼                            ▼             │
│  ┌──────────┐              ┌──────────────┐      │
│  │ routers/ │              │  database.py │      │
│  │ (API)    │              │  (хранение)  │      │
│  └──────────┘              └──────────────┘      │
│                                                  │
├──────────────────────────────────────────────────┤
│  Python 3.12 + виртуальное окружение (venv)      │
├──────────────────────────────────────────────────┤
│  Операционная система (Linux / macOS / Windows)  │
└──────────────────────────────────────────────────┘
```

Python -- интерпретируемый язык. Это означает, что ваш код не компилируется
в машинный код заранее (как C++ или Java), а выполняется строчка за строчкой
интерпретатором. Это даёт гибкость, но требует внимания к производительности.

### Жизненный цикл Python-кода

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  Вы пишете   │    │ Интерпретатор│    │   Результат  │
│  код (.py)   │───>│   читает и   │───>│   работы     │
│              │    │  выполняет   │    │  программы   │
└──────────────┘    └──────────────┘    └──────────────┘
```

---

## Примеры

### 1. Переменные и типы данных

В Python не нужно объявлять тип переменной заранее. Интерпретатор сам определяет
тип по значению. Это называется **динамическая типизация**.

```python
# Строки -- текстовые данные
medication_name = "Витамин D"        # тип: str
user_email = "igor@example.com"      # тип: str

# Числа
dosage_mg = 500                      # тип: int (целое число)
temperature = 36.6                   # тип: float (дробное число)

# Логические значения
is_active = True                     # тип: bool
is_taken = False                     # тип: bool

# None -- отсутствие значения (как null в других языках)
notes = None                         # тип: NoneType

# Проверяем тип переменной
print(type(medication_name))         # <class 'str'>
print(type(dosage_mg))               # <class 'int'>
print(type(is_active))               # <class 'bool'>
```

Важная деталь: в Python **всё является объектом**. Даже число 42 -- это объект
класса `int` с методами. Это отличает Python от языков вроде C, где числа --
просто данные в памяти.

```python
# Даже у числа есть методы
number = 42
print(number.bit_length())  # 6 -- сколько бит нужно для хранения

# Строки -- тоже объекты с методами
name = "витамин d"
print(name.title())         # "Витамин D"
print(name.upper())         # "ВИТАМИН D"
print(name.replace("d", "D3"))  # "витамин D3"
```

### 2. Функции

Функция -- это именованный блок кода, который можно вызвать многократно.
В Python функции создаются ключевым словом `def`.

```python
# Простая функция
def greet(name):
    """Приветствует пользователя по имени."""
    return f"Привет, {name}!"

print(greet("Игорь"))  # "Привет, Игорь!"


# Функция с значениями по умолчанию
def format_dosage(amount, unit="мг"):
    """Форматирует дозировку с единицей измерения.

    Args:
        amount: числовое значение дозировки
        unit: единица измерения (по умолчанию "мг")

    Returns:
        Отформатированная строка дозировки
    """
    return f"{amount} {unit}"

print(format_dosage(500))           # "500 мг"
print(format_dosage(2, "таблетки")) # "2 таблетки"


# Функция может возвращать несколько значений (кортеж)
def parse_time(time_str):
    """Разбирает строку времени в часы и минуты.

    Args:
        time_str: строка в формате "HH:MM"

    Returns:
        Кортеж (часы, минуты)
    """
    parts = time_str.split(":")
    hours = int(parts[0])
    minutes = int(parts[1])
    return hours, minutes

h, m = parse_time("08:30")
print(f"Часы: {h}, минуты: {m}")  # "Часы: 8, минуты: 30"


# Лямбда-функции -- анонимные однострочные функции
square = lambda x: x ** 2
print(square(5))  # 25

# Часто используются для сортировки
medications = [
    {"name": "Витамин D", "dosage": 500},
    {"name": "Омега-3", "dosage": 1000},
    {"name": "Магний", "dosage": 400},
]
# Сортируем по дозировке
sorted_meds = sorted(medications, key=lambda m: m["dosage"])
```

### 3. Структуры данных

Python имеет четыре основных встроенных коллекции. Каждая решает свою задачу.

```python
# ═══════════════════════════════════════════════
# LIST (список) -- упорядоченная изменяемая коллекция
# ═══════════════════════════════════════════════

# Список лекарств пользователя
medications = ["Витамин D", "Омега-3", "Магний"]

# Добавление элемента
medications.append("Цинк")
print(medications)  # ['Витамин D', 'Омега-3', 'Магний', 'Цинк']

# Доступ по индексу (нумерация с 0)
first = medications[0]    # "Витамин D"
last = medications[-1]    # "Цинк" (с конца)

# Срезы (slicing) -- мощная возможность Python
first_two = medications[0:2]   # ['Витамин D', 'Омега-3']
without_first = medications[1:]  # ['Омега-3', 'Магний', 'Цинк']

# Проверка наличия элемента
if "Магний" in medications:
    print("Магний в списке!")

# Длина списка
print(len(medications))  # 4

# Удаление
medications.remove("Цинк")  # удаляет по значению


# ═══════════════════════════════════════════════
# DICT (словарь) -- коллекция пар ключ-значение
# ═══════════════════════════════════════════════

# Информация о лекарстве
medication = {
    "name": "Витамин D",
    "type": "vitamin",
    "dosage": "500 мг",
    "is_active": True,
    "notes": None,
}

# Доступ по ключу
print(medication["name"])            # "Витамин D"
print(medication.get("notes", ""))   # "" (безопасный доступ с значением по умолчанию)

# Добавление / изменение
medication["frequency"] = "daily"

# Перебор словаря
for key, value in medication.items():
    print(f"  {key}: {value}")

# Проверка наличия ключа
if "dosage" in medication:
    print(f"Дозировка: {medication['dosage']}")


# ═══════════════════════════════════════════════
# SET (множество) -- неупорядоченная коллекция уникальных элементов
# ═══════════════════════════════════════════════

# Дни недели для приёма (без дубликатов)
days_of_week = {0, 1, 2, 3, 4, 5, 6}   # все дни
workdays = {0, 1, 2, 3, 4}               # будни

# Операции с множествами
weekend = days_of_week - workdays         # {5, 6} -- разность
common = days_of_week & workdays          # {0, 1, 2, 3, 4} -- пересечение

# Множества автоматически убирают дубликаты
duplicated = [0, 1, 2, 2, 3, 3, 3]
unique_days = sorted(set(duplicated))     # [0, 1, 2, 3]


# ═══════════════════════════════════════════════
# TUPLE (кортеж) -- неизменяемый упорядоченный набор
# ═══════════════════════════════════════════════

# Координаты аптеки (нет смысла менять)
pharmacy_location = (55.7558, 37.6173)

# Распаковка кортежа
latitude, longitude = pharmacy_location
print(f"Широта: {latitude}")  # 55.7558

# Кортеж нельзя изменить -- это его главное свойство
# pharmacy_location[0] = 60.0  # TypeError!

# Кортежи используются для возврата нескольких значений из функций
# и как ключи словарей (списки нельзя использовать как ключи)
schedule_key = ("Витамин D", "08:00")  # можно использовать как ключ dict
```

### 4. Списковые включения (List Comprehensions)

Одна из самых элегантных возможностей Python. Позволяет создавать списки
в одну строку.

```python
# Обычный цикл
active_names = []
for med in medications_list:
    if med["is_active"]:
        active_names.append(med["name"])

# То же самое через list comprehension -- одна строка вместо четырёх
active_names = [med["name"] for med in medications_list if med["is_active"]]

# Синтаксис:
# [ВЫРАЖЕНИЕ  for ЭЛЕМЕНТ in КОЛЛЕКЦИЯ  if УСЛОВИЕ]
#  ^^^^^^^^^^     ^^^^^^^^^^^^^^^^^^^^^^    ^^^^^^^^^
#  что берём      откуда берём              фильтр (необязательно)

# Примеры из реальной жизни:

# 1. Получить ID всех лекарств
medication_ids = [m["id"] for m in medications_list]

# 2. Отформатировать время расписания
times = ["08:00", "14:00", "21:00"]
formatted = [f"Приём в {t}" for t in times]
# ['Приём в 08:00', 'Приём в 14:00', 'Приём в 21:00']

# 3. Фильтрация: оставить только утренние приёмы
morning_times = [t for t in times if int(t.split(":")[0]) < 12]
# ['08:00']

# 4. Словарное включение (dict comprehension)
medications_by_id = {m["id"]: m["name"] for m in medications_list}
# {1: 'Витамин D', 2: 'Омега-3', 3: 'Магний'}

# 5. Множественное включение (set comprehension)
unique_types = {m["type"] for m in medications_list}
# {'vitamin', 'supplement', 'medicine'}
```

### 5. Классы и ООП

Класс -- это чертёж для создания объектов. Если переменная -- это ящик с данными,
то класс -- это фабрика, которая производит ящики определённого типа.

```python
class Medication:
    """Класс для представления лекарства.

    Класс объединяет данные (атрибуты) и поведение (методы)
    в единую сущность.
    """

    # Атрибут класса -- общий для всех экземпляров
    max_name_length = 255

    def __init__(self, name: str, dosage: str, med_type: str = "medicine"):
        """Конструктор -- вызывается при создании объекта.

        self -- ссылка на создаваемый экземпляр (аналог this в других языках).
        """
        # Атрибуты экземпляра -- у каждого объекта свои
        self.name = name
        self.dosage = dosage
        self.med_type = med_type
        self.is_active = True

    def deactivate(self):
        """Деактивирует лекарство (мягкое удаление)."""
        self.is_active = False

    def format_info(self) -> str:
        """Возвращает отформатированную информацию."""
        status = "активно" if self.is_active else "неактивно"
        return f"{self.name} ({self.dosage}) -- {status}"

    def __repr__(self) -> str:
        """Строковое представление для отладки."""
        return f"Medication(name='{self.name}', dosage='{self.dosage}')"


# Создание объектов (экземпляров класса)
vitamin_d = Medication("Витамин D", "500 мг", "vitamin")
omega = Medication("Омега-3", "1000 мг", "supplement")

# Использование методов
print(vitamin_d.format_info())  # "Витамин D (500 мг) -- активно"
vitamin_d.deactivate()
print(vitamin_d.format_info())  # "Витамин D (500 мг) -- неактивно"


# ─── Наследование ───────────────────────────────────────

class Supplement(Medication):
    """Наследник -- расширяет базовый класс.

    БАД (биологически активная добавка) -- это тоже лекарство,
    но с дополнительными свойствами.
    """

    def __init__(self, name: str, dosage: str, ingredients: list[str]):
        # Вызываем конструктор родителя
        super().__init__(name, dosage, med_type="supplement")
        self.ingredients = ingredients

    def format_info(self) -> str:
        """Переопределяем метод родителя (полиморфизм)."""
        base_info = super().format_info()
        ingredients_str = ", ".join(self.ingredients)
        return f"{base_info}\n  Состав: {ingredients_str}"


# Используем наследника
fish_oil = Supplement(
    "Омега-3",
    "1000 мг",
    ["EPA", "DHA", "витамин E"]
)
print(fish_oil.format_info())
# Омега-3 (1000 мг) -- активно
#   Состав: EPA, DHA, витамин E

# Проверка наследования
print(isinstance(fish_oil, Medication))   # True
print(isinstance(fish_oil, Supplement))   # True
```

### 6. Виртуальные окружения и pip

Виртуальное окружение -- это изолированная копия Python со своим набором
библиотек. Зачем? Представьте: один проект требует библиотеку версии 1.0,
а другой -- версии 2.0. Без изоляции они будут конфликтовать.

```
Без виртуальных окружений (проблема):

┌─────────────────────────────────────┐
│        Системный Python             │
│                                     │
│  fastapi==0.100   (Проект A хочет)  │
│  fastapi==0.109   (Проект B хочет)  │ <-- КОНФЛИКТ!
│                                     │
└─────────────────────────────────────┘


С виртуальными окружениями (решение):

┌──────────────────┐  ┌──────────────────┐
│   Проект A       │  │   Проект B       │
│   (venv_a/)      │  │   (venv_b/)      │
│                  │  │                  │
│ fastapi==0.100   │  │ fastapi==0.109   │
│ sqlalchemy==1.4  │  │ sqlalchemy==2.0  │
└──────────────────┘  └──────────────────┘
       │                      │
       ▼                      ▼
┌─────────────────────────────────────┐
│        Системный Python 3.12        │
└─────────────────────────────────────┘
```

```bash
# Создание виртуального окружения
python -m venv venv

# Активация (Windows)
venv\Scripts\activate

# Активация (macOS / Linux)
source venv/bin/activate

# После активации в терминале появится (venv):
# (venv) $ python --version
# Python 3.12.1

# Установка библиотеки
pip install fastapi

# Установка конкретной версии
pip install fastapi==0.109.0

# Установка всех зависимостей проекта из файла
pip install -r requirements.txt

# Просмотр установленных библиотек
pip list

# Сохранение текущих зависимостей в файл
pip freeze > requirements.txt

# Деактивация окружения
deactivate
```

### 7. requirements.txt -- манифест зависимостей

Файл `requirements.txt` -- это список всех библиотек, нужных проекту.
Любой разработчик может воспроизвести окружение одной командой.

```
# Структура: имя_пакета==версия (или >=, ~=, и т.д.)

# Веб-фреймворк
fastapi==0.109.0
uvicorn[standard]==0.27.0

# База данных
sqlalchemy[asyncio]==2.0.25
asyncpg==0.29.0

# Валидация
pydantic==2.5.3

# Аутентификация
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
```

**Зачем фиксировать версии?** Без фиксации (`fastapi` вместо `fastapi==0.109.0`)
pip установит последнюю версию. Через полгода выйдет новая версия с изменениями,
и ваш код может сломаться. Фиксация гарантирует воспроизводимость.

---

## Пример из IsterApp

IsterApp -- это приложение для учёта лекарств и БАДов. Давайте посмотрим,
как Python используется в реальном backend-проекте.

### Структура backend-части

```
backend/
├── app/
│   ├── __init__.py          # Пустой файл, делает папку пакетом Python
│   ├── main.py              # Точка входа -- создание FastAPI приложения
│   ├── config.py            # Настройки (из переменных окружения)
│   ├── database.py          # Подключение к PostgreSQL
│   │
│   ├── models/              # Модели данных (ORM)
│   │   ├── user.py          # Пользователь
│   │   ├── medication.py    # Лекарство/БАД
│   │   ├── schedule.py      # Расписание приёма
│   │   └── intake.py        # Запись о приёме
│   │
│   ├── schemas/             # Pydantic-схемы (валидация)
│   │   ├── user.py          # UserCreate, UserResponse, Token
│   │   ├── medication.py    # MedicationCreate, MedicationResponse
│   │   ├── schedule.py      # ScheduleCreate, ScheduleResponse
│   │   └── intake.py        # IntakeCreate, IntakeResponse
│   │
│   ├── routers/             # Маршруты API
│   │   ├── deps.py          # Зависимости (get_current_user)
│   │   ├── auth.py          # /api/v1/auth/*
│   │   ├── medications.py   # /api/v1/medications/*
│   │   ├── schedules.py     # /api/v1/schedules/*
│   │   └── intakes.py       # /api/v1/intakes/*
│   │
│   └── services/            # Бизнес-логика
│       ├── auth.py          # Авторизация, JWT-токены
│       ├── medication.py    # CRUD для лекарств
│       ├── schedule.py      # CRUD для расписаний
│       └── intake.py        # CRUD для записей приёма
│
├── alembic/                 # Миграции базы данных
├── requirements.txt         # Зависимости
├── Dockerfile               # Образ Docker
└── docker-compose.yml       # Оркестрация контейнеров
```

### Модель Medication -- как Python-класс описывает данные

Вот реальный код модели лекарства из IsterApp. Обратите внимание, как
класс Python превращается в таблицу базы данных:

```python
# backend/app/models/medication.py

from datetime import datetime
from enum import Enum

from sqlalchemy import String, DateTime, ForeignKey, Boolean, Text
from sqlalchemy.orm import Mapped, mapped_column, relationship

from app.database import Base


# Enum -- перечисление возможных типов
# str в родителях позволяет использовать значения как строки
class MedicationType(str, Enum):
    """Типы лекарственных средств."""
    MEDICINE = "medicine"       # Лекарство
    SUPPLEMENT = "supplement"   # БАД
    VITAMIN = "vitamin"         # Витамин


class Medication(Base):
    """Модель лекарства/БАДа.

    Наследуется от Base (DeclarativeBase из SQLAlchemy).
    Каждый атрибут с Mapped[] становится колонкой в таблице PostgreSQL.
    """

    __tablename__ = "medications"  # Имя таблицы в базе данных

    # Колонки таблицы
    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(
        ForeignKey("users.id", ondelete="CASCADE")  # Связь с таблицей users
    )
    name: Mapped[str] = mapped_column(String(255))
    type: Mapped[str] = mapped_column(
        String(50), default=MedicationType.MEDICINE.value
    )
    dosage: Mapped[str | None] = mapped_column(String(100), nullable=True)
    notes: Mapped[str | None] = mapped_column(Text, nullable=True)
    is_active: Mapped[bool] = mapped_column(Boolean, default=True)
    created_at: Mapped[datetime] = mapped_column(
        DateTime, default=datetime.utcnow
    )

    # Связи между таблицами (relationships)
    user: Mapped["User"] = relationship(back_populates="medications")
    schedules: Mapped[list["Schedule"]] = relationship(
        back_populates="medication",
        cascade="all, delete-orphan"   # Удаляем расписания при удалении лекарства
    )
```

Здесь видно всё, что мы изучили:
- **Классы и наследование**: `Medication(Base)` наследуется от базового класса
- **Типы данных**: `str`, `int`, `bool`, `datetime`
- **Enum**: перечисление `MedicationType`
- **Аннотации типов**: `Mapped[str]`, `Mapped[int]`
- **Значения по умолчанию**: `default=True`, `default=MedicationType.MEDICINE.value`
- **Списки**: `Mapped[list["Schedule"]]`

### Сервис MedicationService -- бизнес-логика

Сервисный слой содержит логику работы с данными. Вот как выглядит реальный
сервис из IsterApp:

```python
# backend/app/services/medication.py

from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from app.models.medication import Medication
from app.schemas.medication import MedicationCreate, MedicationUpdate


class MedicationService:
    """Сервис для операций с лекарствами.

    Принимает сессию базы данных через конструктор.
    Все методы -- асинхронные, потому что работа с БД -- это I/O-операция.
    """

    def __init__(self, db: AsyncSession):
        self.db = db

    async def get_all(
        self,
        user_id: int,
        is_active: bool | None = None
    ) -> list[Medication]:
        """Получить все лекарства пользователя.

        Обратите внимание:
        - select(Medication) -- SQL-запрос SELECT * FROM medications
        - .where() -- фильтрация (WHERE user_id = ...)
        - .order_by() -- сортировка (ORDER BY created_at DESC)
        """
        query = select(Medication).where(Medication.user_id == user_id)
        if is_active is not None:
            query = query.where(Medication.is_active == is_active)
        query = query.order_by(Medication.created_at.desc())
        result = await self.db.execute(query)
        return list(result.scalars().all())

    async def create(self, data: MedicationCreate, user_id: int) -> Medication:
        """Создать новое лекарство.

        data.model_dump() -- метод Pydantic, преобразующий модель в словарь.
        ** -- распаковка словаря в именованные аргументы.
        """
        medication = Medication(
            **data.model_dump(),   # name="Витамин D", type="vitamin", ...
            user_id=user_id,
        )
        self.db.add(medication)
        await self.db.commit()
        await self.db.refresh(medication)
        return medication
```

### Настройки проекта -- config.py

Конфигурация читается из переменных окружения. Это позволяет менять настройки
без изменения кода:

```python
# backend/app/config.py

from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    """Настройки приложения.

    Каждое поле класса -- это настройка. Pydantic автоматически
    прочитает соответствующую переменную окружения (DATABASE_URL,
    SECRET_KEY и т.д.) или использует значение по умолчанию.
    """

    # База данных
    database_url: str = "postgresql+asyncpg://isterapp:secret@localhost:5432/isterapp"

    # JWT-авторизация
    secret_key: str = "your-super-secret-key-change-in-production"
    algorithm: str = "HS256"
    access_token_expire_minutes: int = 15
    refresh_token_expire_days: int = 7

    # Приложение
    debug: bool = False
    api_v1_prefix: str = "/api/v1"

    class Config:
        env_file = ".env"           # Читать из файла .env
        case_sensitive = False       # DATABASE_URL = database_url


# Создаём один экземпляр настроек для всего приложения (синглтон)
settings = Settings()
```

### Зависимости проекта -- requirements.txt

Вот реальный файл зависимостей IsterApp:

```
# FastAPI -- веб-фреймворк
fastapi==0.109.0
uvicorn[standard]==0.27.0       # ASGI-сервер для запуска FastAPI
python-multipart==0.0.6         # Для обработки форм

# Database -- работа с базой данных
sqlalchemy[asyncio]==2.0.25     # ORM с поддержкой async
asyncpg==0.29.0                 # Драйвер PostgreSQL для asyncio
alembic==1.13.1                 # Миграции базы данных

# Authentication -- авторизация
python-jose[cryptography]==3.3.0  # JWT-токены
passlib[bcrypt]==1.7.4            # Хеширование паролей

# Validation -- валидация данных
pydantic==2.5.3                 # Базовая валидация
pydantic-settings==2.1.0       # Настройки из окружения
email-validator==2.1.0          # Валидация email

# Testing -- тестирование
pytest==7.4.4                   # Фреймворк тестирования
pytest-asyncio==0.23.3          # Поддержка async в тестах
httpx==0.26.0                   # HTTP-клиент для тестов
```

Каждая библиотека решает конкретную задачу. Это ключевой принцип Python-экосистемы:
**не изобретай велосипед** -- используй проверенные решения сообщества.

---

## Частые ошибки

### 1. Изменяемые объекты как аргументы по умолчанию

```python
# НЕПРАВИЛЬНО -- список создаётся один раз и разделяется между вызовами
def add_medication(name, medications=[]):
    medications.append(name)
    return medications

print(add_medication("Витамин D"))  # ['Витамин D']
print(add_medication("Омега-3"))    # ['Витамин D', 'Омега-3'] -- сюрприз!

# ПРАВИЛЬНО -- используем None и создаём новый список внутри
def add_medication(name, medications=None):
    if medications is None:
        medications = []
    medications.append(name)
    return medications
```

### 2. Путаница между `==` и `is`

```python
# == сравнивает значения
# is сравнивает идентичность (один ли это объект в памяти)

a = [1, 2, 3]
b = [1, 2, 3]
print(a == b)   # True  -- значения одинаковые
print(a is b)   # False -- это разные объекты в памяти

# Для None всегда используйте is:
value = None
if value is None:      # ПРАВИЛЬНО
    print("пусто")
if value == None:      # Работает, но это плохой стиль
    print("пусто")
```

### 3. Забыли активировать виртуальное окружение

```bash
# Вы установили библиотеку, но Python её не видит?
# Скорее всего, вы не активировали venv.

# Проверка: посмотрите, какой Python используется
which python        # Linux/macOS
where python        # Windows

# Если путь ведёт НЕ в папку venv -- окружение не активировано
```

### 4. Изменение словаря при итерации

```python
# НЕПРАВИЛЬНО -- нельзя менять словарь, пока перебираем его
medications = {"Витамин D": True, "Омега-3": False, "Магний": True}
for name, active in medications.items():
    if not active:
        del medications[name]  # RuntimeError!

# ПРАВИЛЬНО -- создаём новый словарь
medications = {
    name: active
    for name, active in medications.items()
    if active
}
```

### 5. Отступы -- не просто стиль, а синтаксис

```python
# В Python отступы определяют структуру кода.
# Неправильный отступ -- это синтаксическая ошибка.

# НЕПРАВИЛЬНО
def greet(name):
print(f"Привет, {name}")  # IndentationError!

# ПРАВИЛЬНО (4 пробела -- стандарт PEP 8)
def greet(name):
    print(f"Привет, {name}")

# Смешивать пробелы и табуляцию НЕЛЬЗЯ
# Настройте редактор на замену Tab -> 4 пробела
```

---

## Практика

### Задание 1: Модель данных (уровень: начинающий)

Создайте класс `Schedule`, который хранит информацию о расписании приёма
лекарства: время (строка "HH:MM"), дни недели (список чисел 0-6),
активность (bool). Добавьте метод `is_today()`, который проверяет,
нужно ли принимать лекарство сегодня.

```python
from datetime import date

class Schedule:
    def __init__(self, time: str, days_of_week: list[int]):
        # Ваш код здесь
        pass

    def is_today(self) -> bool:
        """Проверяет, попадает ли сегодняшний день в расписание."""
        today_weekday = date.today().weekday()  # 0=Пн, 6=Вс
        # Ваш код здесь
        pass

# Тест
schedule = Schedule("08:00", [0, 1, 2, 3, 4])  # Будни
print(schedule.is_today())  # True или False в зависимости от дня недели
```

### Задание 2: Работа с коллекциями (уровень: средний)

Дан список лекарств. Напишите функции для:
1. Фильтрации активных лекарств
2. Группировки по типу
3. Подсчёта лекарств каждого типа

```python
medications = [
    {"id": 1, "name": "Витамин D",  "type": "vitamin",    "is_active": True},
    {"id": 2, "name": "Ибупрофен",  "type": "medicine",   "is_active": False},
    {"id": 3, "name": "Омега-3",    "type": "supplement", "is_active": True},
    {"id": 4, "name": "Магний",     "type": "supplement", "is_active": True},
    {"id": 5, "name": "Витамин C",  "type": "vitamin",    "is_active": True},
]

def get_active(meds: list[dict]) -> list[dict]:
    """Возвращает только активные лекарства. Используйте list comprehension."""
    pass

def group_by_type(meds: list[dict]) -> dict[str, list[dict]]:
    """Группирует лекарства по типу.
    Результат: {"vitamin": [...], "medicine": [...], "supplement": [...]}
    """
    pass

def count_by_type(meds: list[dict]) -> dict[str, int]:
    """Подсчитывает количество лекарств каждого типа.
    Результат: {"vitamin": 2, "medicine": 1, "supplement": 2}
    """
    pass
```

### Задание 3: Наследование (уровень: продвинутый)

Создайте иерархию классов для системы уведомлений IsterApp:

```python
class Notification:
    """Базовый класс уведомления."""
    pass

class MedicationReminder(Notification):
    """Напоминание о приёме лекарства."""
    pass

class MissedIntakeAlert(Notification):
    """Предупреждение о пропущенном приёме."""
    pass
```

Каждый класс должен иметь:
- Метод `format_message()` -- возвращает текст уведомления
- Метод `get_priority()` -- возвращает приоритет (1-5)
- Метод `__repr__()` -- для отладки

---

## Что дальше

Теперь, когда вы знакомы с основами Python, переходите к следующим темам:

1. **[Асинхронное программирование](02-async-programming.md)** -- как Python обрабатывает
   множество запросов одновременно с помощью async/await
2. **[Типизация в Python](03-type-hints.md)** -- как аннотации типов делают код
   надёжнее и понятнее
3. **[FastAPI](04-fastapi-framework.md)** -- фреймворк, на котором построен backend IsterApp

### Полезные ресурсы

- [Официальная документация Python](https://docs.python.org/3/) -- исчерпывающий справочник
- [PEP 8](https://peps.python.org/pep-0008/) -- стандарт оформления кода Python
- [Real Python](https://realpython.com/) -- практические туториалы
- [Python Tutorial](https://docs.python.org/3/tutorial/) -- официальный учебник

---

*Следующий урок: [Асинхронное программирование в Python](02-async-programming.md)*
