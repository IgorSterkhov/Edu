# Pydantic -- валидация данных

## Что вы узнаете

В этом уроке мы разберём:

- Зачем нужна валидация и что делает Pydantic
- BaseModel -- основной класс для создания схем
- Поля и их типы: обязательные, необязательные, с значениями по умолчанию
- Валидаторы: field_validator и model_validator
- Конфигурация модели (model_config)
- Вложенные модели
- Сериализация: model_dump() и model_dump_json()
- Pydantic v2 vs v1 -- что изменилось
- Реальные схемы IsterApp: UserCreate, MedicationCreate, TokenResponse

---

## Простыми словами

### Аналогия: таможенный контроль

Представьте аэропорт. Вы прилетели из другой страны (клиент отправил данные).
Прежде чем вас пропустят в город (сервер примет данные), вы проходите
**таможенный контроль**:

1. **Паспорт** -- кто вы? (проверка типов: это строка? число?)
2. **Виза** -- вам можно сюда? (валидация: email правильный? пароль достаточно длинный?)
3. **Декларация** -- что везёте? (преобразование: строка "42" -> число 42)
4. **Рентген багажа** -- нет ли запрещённого? (кастомные валидаторы)

```
                   PYDANTIC
                 ┌───────────┐
Клиент ─────────>│ Таможня   │──────────> Сервер
(JSON данные)    │           │            (Python объекты)
                 │ 1. Типы?  │
{"name": "...",  │ 2. Формат?│            name: str = "..."
 "email": "..."} │ 3. Валидно?│           email: EmailStr = "..."
                 │ 4. ОК!    │
                 └───────────┘
                      │
                 Если ошибка:
                 422 Unprocessable Entity
                 {"detail": "email невалидный"}
```

**Pydantic** -- это библиотека, которая автоматически проверяет данные
при создании объекта. Если данные невалидны -- выбрасывается понятная ошибка.
В FastAPI Pydantic встроен: каждый Request Body и Response автоматически
проверяется.

---

## Как это работает

### Жизненный цикл данных в FastAPI + Pydantic

```
Клиент отправляет JSON
         │
         ▼
┌─────────────────┐
│ FastAPI получает │
│ сырые данные     │
│ (bytes/str)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Pydantic:        │
│                   │
│ 1. Парсинг JSON  │  "500" -> число? строка? зависит от схемы
│ 2. Приведение    │  число 500 -> str "500" (если поле: str)
│    типов         │
│ 3. Валидация     │  email -> проверка формата
│    полей         │
│ 4. Кастомные     │  "08:00" -> проверка HH:MM
│    валидаторы    │
│ 5. Создание      │  -> Python-объект с атрибутами
│    объекта       │
└────────┬────────┘
         │
    ┌────┴────┐
    │         │
  Успех    Ошибка
    │         │
    ▼         ▼
 Python    422 ответ
 объект    с описанием
           ошибок
```

### Pydantic vs ручная валидация

```python
# ═══════════════════════════════════════════════
# БЕЗ Pydantic -- ручная проверка каждого поля
# ═══════════════════════════════════════════════

def create_medication_manual(data: dict) -> dict:
    """Валидация вручную -- много кода, легко забыть проверку."""
    errors = []

    if "name" not in data:
        errors.append("Поле 'name' обязательно")
    elif not isinstance(data["name"], str):
        errors.append("Поле 'name' должно быть строкой")
    elif len(data["name"]) == 0:
        errors.append("Поле 'name' не должно быть пустым")

    if "dosage" in data and data["dosage"] is not None:
        if not isinstance(data["dosage"], str):
            errors.append("Поле 'dosage' должно быть строкой")

    med_type = data.get("type", "medicine")
    if med_type not in ("medicine", "supplement", "vitamin"):
        errors.append("Поле 'type' должно быть одним из: medicine, supplement, vitamin")

    if errors:
        raise ValueError(errors)

    return data  # 20 строк кода только на проверку!


# ═══════════════════════════════════════════════
# С Pydantic -- то же самое в 5 строках
# ═══════════════════════════════════════════════

from pydantic import BaseModel
from enum import Enum

class MedicationType(str, Enum):
    MEDICINE = "medicine"
    SUPPLEMENT = "supplement"
    VITAMIN = "vitamin"

class MedicationCreate(BaseModel):
    name: str                                      # Обязательное
    type: MedicationType = MedicationType.MEDICINE  # С значением по умолчанию
    dosage: str | None = None                      # Необязательное

# Pydantic сделает все те же проверки АВТОМАТИЧЕСКИ!
```

---

## Примеры

### 1. BaseModel -- основной класс

```python
from pydantic import BaseModel


class Medication(BaseModel):
    """Базовый пример Pydantic-модели.

    Каждое поле определяет:
    - Имя (name, dosage, is_active)
    - Тип (str, str | None, bool)
    - Значение по умолчанию (опционально)
    """
    name: str                   # Обязательное поле (нет значения по умолчанию)
    dosage: str | None = None   # Необязательное (по умолчанию None)
    is_active: bool = True      # С значением по умолчанию


# ─── Создание объектов ────────────────────────────

# Все обязательные поля указаны -- OK
med1 = Medication(name="Витамин D")
print(med1.name)        # "Витамин D"
print(med1.dosage)      # None (по умолчанию)
print(med1.is_active)   # True (по умолчанию)

# Все поля указаны
med2 = Medication(name="Омега-3", dosage="1000 мг", is_active=True)

# Создание из словаря
data = {"name": "Магний", "dosage": "400 мг"}
med3 = Medication(**data)       # Распаковка словаря
med4 = Medication.model_validate(data)  # Через метод (рекомендуется)


# ─── Автоматическое приведение типов ──────────────

# Pydantic умно преобразует совместимые типы
med5 = Medication(name="Витамин C", is_active="true")
print(med5.is_active)    # True (строка "true" -> bool True)
print(type(med5.is_active))  # <class 'bool'>

med6 = Medication(name="Цинк", is_active=1)
print(med6.is_active)    # True (число 1 -> bool True)


# ─── Ошибки валидации ─────────────────────────────

from pydantic import ValidationError

try:
    # Забыли обязательное поле name
    bad_med = Medication(dosage="500 мг")
except ValidationError as e:
    print(e)
    # 1 validation error for Medication
    # name
    #   Field required [type=missing, input_value={'dosage': '500 мг'}, ...]

try:
    # Неправильный тип: name должно быть строкой
    bad_med = Medication(name=["not", "a", "string"])
except ValidationError as e:
    print(e)
    # 1 validation error for Medication
    # name
    #   Input should be a valid string [type=string_type, ...]
```

### 2. Типы полей -- полный обзор

```python
from datetime import datetime, date, time
from enum import Enum
from pydantic import BaseModel, EmailStr, Field


class MedicationType(str, Enum):
    """Enum как тип поля -- принимает только перечисленные значения."""
    MEDICINE = "medicine"
    SUPPLEMENT = "supplement"
    VITAMIN = "vitamin"


class MedicationFull(BaseModel):
    """Модель со всеми основными типами полей."""

    # ── Простые типы ──
    name: str                            # Строка (обязательное)
    dosage_mg: int                       # Целое число
    weight_kg: float                     # Дробное число
    is_prescription: bool                # Логическое значение

    # ── Enum тип ──
    med_type: MedicationType             # Только "medicine", "supplement", "vitamin"

    # ── Необязательные поля (Optional) ──
    notes: str | None = None             # Строка или None
    expires_at: date | None = None       # Дата или None

    # ── С ограничениями через Field() ──
    quantity: int = Field(
        default=1,
        ge=1,                            # >= 1 (greater or equal)
        le=1000,                         # <= 1000 (less or equal)
        description="Количество в упаковке",
    )
    medication_name: str = Field(
        ...,                             # ... = обязательное поле
        min_length=1,                    # Минимум 1 символ
        max_length=255,                  # Максимум 255 символов
        examples=["Витамин D3"],         # Примеры для документации
    )

    # ── Списки ──
    tags: list[str] = []                 # Список строк
    days_of_week: list[int] = [0, 1, 2, 3, 4, 5, 6]  # Список чисел

    # ── Даты и время ──
    created_at: datetime = Field(default_factory=datetime.utcnow)
    scheduled_time: time | None = None


# ─── Примеры создания ─────────────────────────────

# Минимальный набор (только обязательные поля)
med = MedicationFull(
    name="Витамин D3",
    medication_name="Витамин D3",
    dosage_mg=500,
    weight_kg=0.05,
    is_prescription=False,
    med_type="vitamin",
)

# Полный набор
med_full = MedicationFull(
    name="Ибупрофен",
    medication_name="Ибупрофен",
    dosage_mg=200,
    weight_kg=0.3,
    is_prescription=True,
    med_type="medicine",
    notes="Принимать после еды",
    quantity=20,
    tags=["обезболивающее", "противовоспалительное"],
    days_of_week=[0, 2, 4],
)
```

### 3. Валидаторы -- field_validator и model_validator

```python
from pydantic import BaseModel, field_validator, model_validator


class ScheduleCreate(BaseModel):
    """Схема с кастомными валидаторами.

    field_validator -- проверяет ОДНО поле
    model_validator -- проверяет НЕСКОЛЬКО полей (всю модель)
    """

    medication_id: int
    time: str                            # Формат "HH:MM"
    days_of_week: list[int] = [0, 1, 2, 3, 4, 5, 6]

    # ── field_validator: проверка одного поля ──────

    @field_validator("time")
    @classmethod
    def validate_time(cls, v: str) -> str:
        """Проверяет, что время в формате HH:MM.

        cls -- класс (не экземпляр), потому что валидатор вызывается
        ДО создания объекта.
        v -- значение поля.
        Возвращает значение (можно изменить) или выбрасывает ValueError.
        """
        parts = v.split(":")
        if len(parts) != 2:
            raise ValueError("Время должно быть в формате HH:MM")

        try:
            hour, minute = int(parts[0]), int(parts[1])
        except ValueError:
            raise ValueError("Часы и минуты должны быть числами")

        if not (0 <= hour <= 23):
            raise ValueError(f"Часы должны быть 0-23, получено: {hour}")
        if not (0 <= minute <= 59):
            raise ValueError(f"Минуты должны быть 0-59, получено: {minute}")

        # Нормализуем: "8:5" -> "08:05"
        return f"{hour:02d}:{minute:02d}"


    @field_validator("days_of_week")
    @classmethod
    def validate_days(cls, v: list[int]) -> list[int]:
        """Проверяет и нормализует дни недели."""
        for day in v:
            if day < 0 or day > 6:
                raise ValueError(
                    f"День недели должен быть 0 (Пн) - 6 (Вс), получено: {day}"
                )
        # Убираем дубликаты и сортируем
        return sorted(set(v))


# ─── Примеры работы валидаторов ───────────────────

# Валидный объект
schedule = ScheduleCreate(medication_id=1, time="08:30")
print(schedule.time)           # "08:30"
print(schedule.days_of_week)   # [0, 1, 2, 3, 4, 5, 6]

# Автоматическая нормализация
schedule2 = ScheduleCreate(medication_id=1, time="8:5", days_of_week=[3, 1, 3, 1])
print(schedule2.time)          # "08:05" (нормализовано!)
print(schedule2.days_of_week)  # [1, 3] (без дубликатов, отсортировано!)

# Ошибка валидации
try:
    bad = ScheduleCreate(medication_id=1, time="25:00")
except Exception as e:
    print(e)  # "Часы должны быть 0-23, получено: 25"


# ═══════════════════════════════════════════════
# model_validator -- проверка нескольких полей вместе
# ═══════════════════════════════════════════════

class DateRange(BaseModel):
    """Диапазон дат для фильтрации истории приёмов."""
    date_from: date | None = None
    date_to: date | None = None

    @model_validator(mode="after")
    def validate_date_range(self) -> "DateRange":
        """Проверяет, что date_from <= date_to.

        mode="after" -- валидатор вызывается ПОСЛЕ создания объекта,
        то есть self уже содержит все поля.
        """
        if self.date_from and self.date_to:
            if self.date_from > self.date_to:
                raise ValueError(
                    f"date_from ({self.date_from}) должна быть <= "
                    f"date_to ({self.date_to})"
                )
        return self


from datetime import date

# OK
range1 = DateRange(date_from=date(2024, 1, 1), date_to=date(2024, 12, 31))

# Ошибка
try:
    range2 = DateRange(date_from=date(2024, 12, 31), date_to=date(2024, 1, 1))
except Exception as e:
    print(e)  # "date_from (2024-12-31) должна быть <= date_to (2024-01-01)"
```

### 4. Конфигурация модели (model_config)

```python
from pydantic import BaseModel, ConfigDict


class MedicationResponse(BaseModel):
    """Модель ответа с конфигурацией.

    model_config определяет поведение модели.
    """

    id: int
    name: str
    dosage: str | None
    is_active: bool

    model_config = ConfigDict(
        # from_attributes=True -- позволяет создавать модель из ORM-объектов
        # Без этого: MedicationResponse(id=1, name="...", ...)
        # С этим:    MedicationResponse.model_validate(orm_object)
        from_attributes=True,

        # str_strip_whitespace=True -- убирает пробелы по краям строк
        # "  Витамин D  " -> "Витамин D"
        str_strip_whitespace=True,

        # Дополнительные настройки:
        # frozen=True,           # Сделать объект неизменяемым (как frozen dataclass)
        # extra="forbid",        # Запретить лишние поля (по умолчанию игнорируются)
        # str_min_length=1,      # Минимальная длина для всех строк
        # populate_by_name=True, # Разрешить использовать и alias, и имя поля
    )


# ─── from_attributes в действии ───────────────────

# Допустим, у нас есть ORM-объект SQLAlchemy
class MedicationORM:
    """Имитация ORM-объекта (SQLAlchemy)."""
    def __init__(self):
        self.id = 42
        self.name = "Витамин D"
        self.dosage = "500 мг"
        self.is_active = True

orm_obj = MedicationORM()

# Без from_attributes -- пришлось бы вручную:
# response = MedicationResponse(id=orm_obj.id, name=orm_obj.name, ...)

# С from_attributes -- одна строка:
response = MedicationResponse.model_validate(orm_obj)
print(response)
# MedicationResponse(id=42, name='Витамин D', dosage='500 мг', is_active=True)
```

### 5. Вложенные модели

```python
from datetime import datetime
from pydantic import BaseModel, ConfigDict


class ScheduleInfo(BaseModel):
    """Вложенная модель -- информация о расписании."""
    time: str
    days_of_week: list[int]
    is_active: bool


class MedicationWithSchedules(BaseModel):
    """Модель с вложенными моделями.

    Pydantic автоматически валидирует вложенные объекты!
    """
    id: int
    name: str
    dosage: str | None
    # Список вложенных моделей
    schedules: list[ScheduleInfo] = []

    model_config = ConfigDict(from_attributes=True)


# Создание с вложенными данными
med = MedicationWithSchedules(
    id=1,
    name="Витамин D",
    dosage="500 мг",
    schedules=[
        ScheduleInfo(time="08:00", days_of_week=[0, 1, 2, 3, 4], is_active=True),
        ScheduleInfo(time="20:00", days_of_week=[0, 1, 2, 3, 4, 5, 6], is_active=True),
    ],
)

# Из JSON (словаря)
data = {
    "id": 2,
    "name": "Омега-3",
    "dosage": "1000 мг",
    "schedules": [
        {"time": "09:00", "days_of_week": [0, 2, 4], "is_active": True},
    ],
}
med2 = MedicationWithSchedules.model_validate(data)

# Ошибка во вложенной модели -- Pydantic покажет путь:
try:
    bad = MedicationWithSchedules(
        id=3,
        name="Магний",
        dosage=None,
        schedules=[
            {"time": "08:00", "days_of_week": "invalid", "is_active": True},
            # days_of_week должен быть списком, а не строкой
        ],
    )
except Exception as e:
    print(e)
    # schedules.0.days_of_week
    #   Input should be a valid list [...]
    # Pydantic точно показывает: ошибка в schedules[0].days_of_week
```

### 6. Сериализация -- model_dump() и model_dump_json()

```python
from datetime import datetime
from pydantic import BaseModel, ConfigDict


class MedicationResponse(BaseModel):
    id: int
    name: str
    dosage: str | None
    is_active: bool
    created_at: datetime

    model_config = ConfigDict(from_attributes=True)


med = MedicationResponse(
    id=1,
    name="Витамин D",
    dosage="500 мг",
    is_active=True,
    created_at=datetime(2024, 1, 15, 8, 30, 0),
)


# ── model_dump() -- преобразование в словарь ──────

data = med.model_dump()
print(data)
# {
#     'id': 1,
#     'name': 'Витамин D',
#     'dosage': '500 мг',
#     'is_active': True,
#     'created_at': datetime(2024, 1, 15, 8, 30)
# }

# Исключить поля
data_without_id = med.model_dump(exclude={"id", "created_at"})
# {'name': 'Витамин D', 'dosage': '500 мг', 'is_active': True}

# Включить только определённые поля
data_only_name = med.model_dump(include={"name", "dosage"})
# {'name': 'Витамин D', 'dosage': '500 мг'}

# Исключить None-значения
med_with_none = MedicationResponse(
    id=2, name="Магний", dosage=None, is_active=True,
    created_at=datetime.utcnow(),
)
data_no_none = med_with_none.model_dump(exclude_none=True)
# {'id': 2, 'name': 'Магний', 'is_active': True, 'created_at': ...}
# dosage отсутствует, потому что он None

# Только заданные значения (exclude_unset)
# Полезно для PATCH/PUT: обновить только те поля, которые клиент передал
class MedicationUpdate(BaseModel):
    name: str | None = None
    dosage: str | None = None
    is_active: bool | None = None

update = MedicationUpdate(name="Новое имя")
print(update.model_dump(exclude_unset=True))
# {'name': 'Новое имя'}
# dosage и is_active НЕ включены, потому что их не передавали


# ── model_dump_json() -- преобразование в JSON-строку ──

json_str = med.model_dump_json()
print(json_str)
# '{"id":1,"name":"Витамин D","dosage":"500 мг","is_active":true,
#   "created_at":"2024-01-15T08:30:00"}'

# С красивым форматированием
json_pretty = med.model_dump_json(indent=2)
```

### 7. Pydantic v2 vs v1 -- что изменилось

```python
# ═══════════════════════════════════════════════
# IsterApp использует Pydantic v2 (pydantic==2.5.3)
# Вот основные отличия от v1:
# ═══════════════════════════════════════════════

# ┌───────────────────────┬──────────────────────────────┐
# │    Pydantic v1         │    Pydantic v2               │
# ├───────────────────────┼──────────────────────────────┤
# │ class Config:          │ model_config = ConfigDict()  │
# │   orm_mode = True      │   from_attributes=True       │
# │                        │                              │
# │ .dict()                │ .model_dump()                │
# │ .json()                │ .model_dump_json()           │
# │ .parse_obj(data)       │ .model_validate(data)        │
# │                        │                              │
# │ @validator("field")    │ @field_validator("field")    │
# │ @root_validator        │ @model_validator             │
# │                        │                              │
# │ Field(regex="...")     │ Field(pattern="...")         │
# └───────────────────────┴──────────────────────────────┘

# Пример миграции v1 -> v2:

# ── Pydantic v1 (старый стиль) ──
# class MedicationResponse(BaseModel):
#     id: int
#     name: str
#
#     class Config:
#         orm_mode = True
#
# med = MedicationResponse.parse_obj(orm_object)
# data = med.dict()
# json = med.json()

# ── Pydantic v2 (IsterApp) ──
from pydantic import BaseModel, ConfigDict

class MedicationResponse(BaseModel):
    id: int
    name: str

    model_config = ConfigDict(from_attributes=True)

med = MedicationResponse.model_validate(orm_object)
data = med.model_dump()
json_str = med.model_dump_json()
```

---

## Пример из IsterApp

### Схемы пользователя -- auth

```python
# backend/app/schemas/user.py

from datetime import datetime
from pydantic import BaseModel, EmailStr, ConfigDict


class UserCreate(BaseModel):
    """Схема для регистрации пользователя.

    EmailStr -- специальный тип Pydantic, который проверяет формат email.
    Для его работы нужна библиотека email-validator.

    Пример валидного запроса:
    {"email": "igor@example.com", "password": "mysecret123"}

    Примеры невалидных запросов:
    {"email": "not-an-email", "password": "123"}
    -> ValidationError: value is not a valid email address
    """
    email: EmailStr      # Проверяет формат email автоматически
    password: str        # Пароль -- просто строка (хешируется на сервере)


class UserResponse(BaseModel):
    """Схема ответа -- что возвращается клиенту.

    Обратите внимание: поля password НЕТ!
    Клиент НИКОГДА не должен получить пароль/хеш в ответе.
    response_model в FastAPI гарантирует это.
    """
    id: int
    email: str
    created_at: datetime

    # from_attributes=True -- чтобы работало:
    # UserResponse.model_validate(user_orm_object)
    model_config = ConfigDict(from_attributes=True)


class Token(BaseModel):
    """Схема ответа с JWT-токенами.

    Возвращается после успешного login и refresh.
    """
    access_token: str
    refresh_token: str
    token_type: str = "bearer"  # Всегда "bearer" для JWT


class TokenPayload(BaseModel):
    """Содержимое JWT-токена (декодированное).

    sub -- subject (идентификатор пользователя)
    exp -- expiration (время истечения)
    type -- тип токена ("access" или "refresh")
    """
    sub: int
    exp: datetime
    type: str   # "access" или "refresh"


class RefreshTokenRequest(BaseModel):
    """Схема запроса на обновление токена."""
    refresh_token: str
```

### Схемы лекарств -- наследование схем

```python
# backend/app/schemas/medication.py

from datetime import datetime
from pydantic import BaseModel, ConfigDict
from app.models.medication import MedicationType


class MedicationBase(BaseModel):
    """Базовая схема -- общие поля.

    Паттерн: Base -> Create, Update, Response
    Базовая схема содержит общие поля.
    Наследники добавляют специфичные.
    """
    name: str
    type: MedicationType = MedicationType.MEDICINE
    dosage: str | None = None
    notes: str | None = None


class MedicationCreate(MedicationBase):
    """Для создания -- наследует все поля Base.

    POST /api/v1/medications
    {
        "name": "Витамин D",
        "type": "vitamin",
        "dosage": "500 мг"
    }
    """
    pass  # Достаточно полей родителя


class MedicationUpdate(BaseModel):
    """Для обновления -- ВСЕ поля необязательные.

    Наследуется от BaseModel (не от Base!), потому что
    все поля должны быть Optional -- клиент передаёт только
    те поля, которые хочет изменить.

    PUT /api/v1/medications/42
    {"name": "Витамин D3"}  -- меняем только name
    """
    name: str | None = None
    type: MedicationType | None = None
    dosage: str | None = None
    notes: str | None = None
    is_active: bool | None = None


class MedicationResponse(MedicationBase):
    """Ответ клиенту -- Base + системные поля.

    Добавляет id, is_active, created_at,
    которых нет при создании (они генерируются сервером).
    """
    id: int
    is_active: bool
    created_at: datetime

    model_config = ConfigDict(from_attributes=True)


class MedicationListResponse(BaseModel):
    """Обёртка для списка -- данные + метаинформация.

    {
        "data": [
            {"id": 1, "name": "Витамин D", ...},
            {"id": 2, "name": "Омега-3", ...}
        ],
        "meta": {"total": 2}
    }
    """
    data: list[MedicationResponse]
    meta: dict
```

### Схемы расписания -- с валидаторами

```python
# backend/app/schemas/schedule.py

from pydantic import BaseModel, ConfigDict, field_validator


class ScheduleBase(BaseModel):
    """Базовая схема расписания с валидаторами.

    Это пример реального использования field_validator в IsterApp.
    """
    medication_id: int
    time: str                            # "HH:MM"
    days_of_week: list[int] = [0, 1, 2, 3, 4, 5, 6]

    @field_validator("days_of_week")
    @classmethod
    def validate_days(cls, v: list[int]) -> list[int]:
        """Проверяет, что дни недели корректны (0-6).

        0 = понедельник, 6 = воскресенье.
        Убирает дубликаты и сортирует.
        """
        for day in v:
            if day < 0 or day > 6:
                raise ValueError(
                    "days_of_week must be integers from 0 (Monday) to 6 (Sunday)"
                )
        return sorted(set(v))

    @field_validator("time")
    @classmethod
    def validate_time(cls, v: str) -> str:
        """Проверяет формат времени HH:MM.

        Принимает: "08:30", "8:30", "23:59"
        Отклоняет: "25:00", "12:60", "abc", "8"
        """
        parts = v.split(":")
        if len(parts) != 2:
            raise ValueError("time must be in HH:MM format")
        try:
            hour, minute = int(parts[0]), int(parts[1])
            if not (0 <= hour <= 23 and 0 <= minute <= 59):
                raise ValueError()
        except ValueError:
            raise ValueError(
                "time must be in HH:MM format with valid hour (0-23) and minute (0-59)"
            )
        return v
```

### Как схемы используются в роутерах

```python
# Цепочка: JSON -> Pydantic -> Сервис -> ORM -> Pydantic -> JSON

# 1. Клиент отправляет JSON
# POST /api/v1/medications
# {"name": "Витамин D", "type": "vitamin", "dosage": "500 мг"}

# 2. FastAPI + Pydantic валидируют JSON -> MedicationCreate
@router.post("", response_model=MedicationResponse)
async def create_medication(
    data: MedicationCreate,  # <-- Pydantic уже проверил данные!
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    service = MedicationService(db)

    # 3. Сервис создаёт ORM-объект в БД
    medication = await service.create(data, current_user.id)

    # 4. Pydantic сериализует ORM -> MedicationResponse -> JSON
    return MedicationResponse.model_validate(medication)
    #      ^^^ from_attributes=True позволяет конвертировать ORM -> Pydantic
```

```
Поток данных:

JSON (клиент)
  │
  ▼
MedicationCreate (Pydantic) -- ВАЛИДАЦИЯ
  │
  ▼
data.model_dump() -> dict -- РАСПАКОВКА
  │
  ▼
Medication(**dict, user_id=...) -- ORM ОБЪЕКТ
  │
  ▼
PostgreSQL (INSERT) -- СОХРАНЕНИЕ
  │
  ▼
Medication ORM объект -- РЕЗУЛЬТАТ ИЗ БД
  │
  ▼
MedicationResponse.model_validate(orm) -- СЕРИАЛИЗАЦИЯ
  │
  ▼
JSON (клиент) -- ОТВЕТ
```

---

## Частые ошибки

### 1. Забыли model_config для ORM

```python
# НЕПРАВИЛЬНО -- model_validate не сработает с ORM-объектом
class MedicationResponse(BaseModel):
    id: int
    name: str

med = MedicationResponse.model_validate(orm_object)
# Error: model_validate only accepts dict or model instances

# ПРАВИЛЬНО -- добавьте from_attributes
class MedicationResponse(BaseModel):
    id: int
    name: str
    model_config = ConfigDict(from_attributes=True)
```

### 2. Мутабельные значения по умолчанию

```python
# НЕПРАВИЛЬНО в обычном Python (но Pydantic ЗАЩИТИТ!)
class Schedule(BaseModel):
    days: list[int] = [0, 1, 2, 3, 4, 5, 6]
    # Pydantic создаёт КОПИЮ списка для каждого экземпляра
    # В отличие от обычных классов, здесь это БЕЗОПАСНО

# Но для ВЛОЖЕННЫХ МУТАБЕЛЬНЫХ структур лучше:
from pydantic import Field

class Schedule(BaseModel):
    days: list[int] = Field(default_factory=lambda: [0, 1, 2, 3, 4, 5, 6])
```

### 3. Путаница exclude_unset и exclude_none

```python
class MedicationUpdate(BaseModel):
    name: str | None = None
    dosage: str | None = None
    is_active: bool | None = None

# Клиент хочет УСТАНОВИТЬ dosage в None (убрать дозировку)
update = MedicationUpdate(dosage=None)

# exclude_none -- НЕПРАВИЛЬНО для обновления!
print(update.model_dump(exclude_none=True))
# {} -- потеряли информацию: клиент ХОТЕЛ установить None!

# exclude_unset -- ПРАВИЛЬНО!
print(update.model_dump(exclude_unset=True))
# {'dosage': None} -- видим, что клиент явно установил None
```

### 4. field_validator забыли @classmethod

```python
# НЕПРАВИЛЬНО -- ошибка в Pydantic v2
class Schedule(BaseModel):
    time: str

    @field_validator("time")
    def validate_time(cls, v):  # Забыли @classmethod
        ...

# ПРАВИЛЬНО
class Schedule(BaseModel):
    time: str

    @field_validator("time")
    @classmethod                    # Обязательно в Pydantic v2!
    def validate_time(cls, v: str) -> str:
        ...
```

---

## Практика

### Задание 1: Базовая схема (уровень: начинающий)

Создайте Pydantic-модели для записи о приёме лекарства:

```python
from pydantic import BaseModel

class IntakeCreate(BaseModel):
    """Запись о приёме.
    Поля: schedule_id (int), status (str из набора: taken/skipped/missed)
    """
    # Ваш код

class IntakeResponse(BaseModel):
    """Ответ.
    Поля: id, schedule_id, medication_name, status, taken_at (datetime | None)
    """
    # Ваш код
```

### Задание 2: Валидатор пароля (уровень: средний)

Добавьте валидацию пароля при регистрации:

```python
class UserCreate(BaseModel):
    email: EmailStr
    password: str

    @field_validator("password")
    @classmethod
    def validate_password(cls, v: str) -> str:
        """Пароль должен:
        - Быть не короче 8 символов
        - Содержать хотя бы одну цифру
        - Содержать хотя бы одну заглавную букву
        """
        # Ваш код
        pass
```

### Задание 3: Сложная вложенная модель (уровень: продвинутый)

Создайте модель для полного расписания дня:

```python
class DailyReport(BaseModel):
    """Дневной отчёт о приёме лекарств.
    Поля:
    - date: date
    - medications: list[MedicationDayInfo]
    - summary: DaySummary

    MedicationDayInfo:
    - medication_name: str
    - entries: list[IntakeEntry]

    IntakeEntry:
    - scheduled_time: str
    - status: str
    - taken_at: datetime | None

    DaySummary:
    - total: int
    - taken: int
    - skipped: int
    - missed: int
    - completion_rate: float (вычисляемое: taken / total * 100)

    Добавьте model_validator для вычисления completion_rate.
    """
    pass
```

---

## Что дальше

Pydantic -- это "входной фильтр" вашего API. Теперь, когда вы понимаете,
как данные валидируются и преобразуются, переходим к системе зависимостей
FastAPI.

Следующий шаг:

1. **[Dependency Injection в FastAPI](06-dependency-injection.md)** -- как работают
   `Depends(get_db)` и `Depends(get_current_user)`, как внедрять зависимости
   и тестировать код

### Полезные ресурсы

- [Pydantic Documentation](https://docs.pydantic.dev/latest/) -- официальная документация
- [Pydantic v2 Migration Guide](https://docs.pydantic.dev/latest/migration/) -- миграция с v1
- [FastAPI + Pydantic](https://fastapi.tiangolo.com/tutorial/body/) -- использование с FastAPI
- [Pydantic Field Types](https://docs.pydantic.dev/latest/concepts/fields/) -- все типы полей

---

*Следующий урок: [Dependency Injection в FastAPI](06-dependency-injection.md)*
