# REST архитектура

## Что вы узнаете

- Что такое REST и почему это стандарт для Web API
- Шесть принципов REST-архитектуры
- Как правильно проектировать URL-адреса (эндпоинты)
- Связь CRUD-операций и HTTP-методов
- Чем REST отличается от GraphQL и gRPC
- Как версионировать API
- Как REST реализован в API проекта IsterApp

---

## Простыми словами

### Аналогия: Библиотека с каталогом

Представьте большую библиотеку. В ней тысячи книг, журналов, газет.
Без системы организации найти нужную книгу невозможно. Поэтому в
библиотеке есть **каталог** -- система правил, по которой всё
организовано.

```
  БИБЛИОТЕКА (сервер с данными)
  +---------------------------------------------------+
  |                                                   |
  |  Каталог (REST API):                              |
  |                                                   |
  |  /книги              -- все книги                 |
  |  /книги/42           -- книга с номером 42        |
  |  /книги/42/отзывы    -- отзывы на книгу 42        |
  |  /авторы             -- все авторы                |
  |  /авторы/7/книги     -- книги автора 7            |
  |                                                   |
  |  Действия:                                        |
  |  ПОСМОТРЕТЬ (GET)    -- прочитать каталог         |
  |  ДОБАВИТЬ  (POST)    -- принести новую книгу      |
  |  ОБНОВИТЬ  (PUT)     -- заменить информацию       |
  |  УБРАТЬ    (DELETE)  -- списать книгу             |
  |                                                   |
  +---------------------------------------------------+
```

REST -- это как **правила организации** этого каталога:
- Каждая вещь (ресурс) имеет свой **уникальный адрес**
- Действия с вещами стандартизированы (посмотреть, добавить, обновить, убрать)
- Каталог организован **единообразно** -- если вы знаете, как найти книгу,
  вы знаете, как найти журнал

---

## Что такое REST

**REST** (Representational State Transfer) -- архитектурный стиль для
построения Web API. Это не протокол, не библиотека, не стандарт --
это **набор принципов**, по которым проектируется API.

REST был описан Роем Филдингом в 2000 году в его докторской диссертации.
С тех пор REST стал де-факто стандартом для Web API.

```
  REST -- это НЕ:                    REST -- это:
  +----------------------------+     +----------------------------+
  | Конкретная технология      |     | Набор принципов и правил   |
  | Библиотека или фреймворк   |     | Архитектурный стиль        |
  | Протокол                   |     | Подход к проектированию    |
  | Язык программирования      |     | Философия построения API   |
  +----------------------------+     +----------------------------+
```

API, которое следует принципам REST, называется **RESTful API**.

---

## Шесть принципов REST

Рой Филдинг описал шесть ограничений (принципов), которым должно
соответствовать RESTful API.

### 1. Клиент-сервер (Client-Server)

Клиент и сервер -- **отдельные** и **независимые** компоненты.

```
  +----------+          +----------+
  | Клиент   |  <---->  | Сервер   |
  |          |   HTTP   |          |
  | Flutter  |          | FastAPI  |
  | App      |          | Backend  |
  +----------+          +----------+

  Клиент не знает, как устроен сервер.
  Сервер не знает, как устроен клиент.
  Они общаются через API.
```

**Выгода:** клиент и сервер могут развиваться **независимо**. Можно
переписать бэкенд с Python на Go, и если API останется прежним,
мобильное приложение не заметит разницы.

В IsterApp: Flutter-приложение (клиент) и FastAPI-бэкенд (сервер)
разрабатываются независимо, общаются через REST API.

### 2. Отсутствие состояния (Stateless)

Сервер **не хранит** информацию о предыдущих запросах клиента.
Каждый запрос содержит **всю** необходимую информацию.

```
  НЕПРАВИЛЬНО (с состоянием):
  Запрос 1: "Логин: Анна"      --> Сервер запоминает: "Это Анна"
  Запрос 2: "Дай лекарства"    --> Сервер: "Анна просит лекарства"

  ПРАВИЛЬНО (без состояния -- stateless):
  Запрос 1: "Логин: anna@mail.ru, пароль: ***" --> Сервер: "Вот токен: eyJ..."
  Запрос 2: "Дай лекарства, вот мой токен: eyJ..." --> Сервер: "Проверяю
             токен... ОК, это Анна. Вот лекарства."
```

**Выгода:** сервер можно масштабировать -- добавлять новые экземпляры.
Любой экземпляр сервера обработает любой запрос, потому что вся
информация есть в самом запросе.

В IsterApp: каждый запрос содержит JWT-токен в заголовке Authorization.
Сервер не помнит, кто логинился -- он просто проверяет токен.

### 3. Кэширование (Cacheable)

Ответы сервера должны явно указывать, можно ли их **кэшировать**
(сохранять и использовать повторно).

```
  Без кэширования:
  Запрос 1: GET /medications --> Ответ: [список лекарств]  (0.5 сек)
  Запрос 2: GET /medications --> Ответ: [тот же список]    (0.5 сек)
  Запрос 3: GET /medications --> Ответ: [тот же список]    (0.5 сек)

  С кэшированием:
  Запрос 1: GET /medications --> Ответ: [список] + "Кэшируй на 60 сек"
  Запрос 2: GET /medications --> Берём из кэша                (0 сек)
  Запрос 3: GET /medications --> Берём из кэша                (0 сек)
```

**Выгода:** уменьшается нагрузка на сервер, ускоряется работа приложения.

Заголовки для кэширования:
```
  Cache-Control: max-age=60        -- кэшировать 60 секунд
  Cache-Control: no-cache          -- не кэшировать
  ETag: "abc123"                   -- версия ресурса для проверки
```

### 4. Единообразный интерфейс (Uniform Interface)

Это самый важный принцип REST. API должно быть **предсказуемым**
и **единообразным**.

Четыре составляющие:

**a) Идентификация ресурсов** -- каждый ресурс имеет уникальный URL:
```
  /api/v1/medications        -- коллекция лекарств
  /api/v1/medications/1      -- конкретное лекарство (id=1)
  /api/v1/users/42           -- конкретный пользователь (id=42)
```

**b) Манипуляция через представления** -- клиент работает с представлением
ресурса (JSON), а не с самим ресурсом в базе данных.

**c) Самоописывающие сообщения** -- каждое сообщение содержит достаточно
информации для его обработки:
```
  Content-Type: application/json   -- "Данные в формате JSON"
  Authorization: Bearer eyJ...     -- "Я авторизован"
```

**d) HATEOAS** (Hypermedia as the Engine of Application State) --
ответ содержит ссылки на связанные ресурсы:
```json
{
  "id": 1,
  "name": "Витамин D",
  "links": {
    "self": "/api/v1/medications/1",
    "schedules": "/api/v1/medications/1/schedules",
    "intakes": "/api/v1/medications/1/intakes"
  }
}
```

На практике HATEOAS редко реализуется полностью, но принцип полезен.

### 5. Многоуровневая система (Layered System)

Между клиентом и сервером могут быть **промежуточные слои**: балансировщики
нагрузки, кэши, прокси-серверы. Клиент не знает, с каким слоем он общается.

```
  Клиент --> [Nginx] --> [Балансировщик] --> [FastAPI сервер 1]
                                         --> [FastAPI сервер 2]
                                         --> [FastAPI сервер 3]

  Клиент думает, что общается с одним сервером.
  На самом деле запросы распределяются между тремя серверами.
```

### 6. Код по требованию (Code-on-Demand) -- необязательный

Сервер может отправлять клиенту исполняемый код (например, JavaScript).
Это единственный **необязательный** принцип REST, и в мобильных API
он практически не используется.

### Сводка принципов

```
  +----------------------------+----------+---------------------------+
  | Принцип                    | Обязат.  | Пример в IsterApp         |
  +----------------------------+----------+---------------------------+
  | Клиент-сервер              | Да       | Flutter <-> FastAPI       |
  | Stateless                  | Да       | JWT-токен в каждом запросе|
  | Кэширование                | Да       | Cache-Control заголовки   |
  | Единообразный интерфейс    | Да       | /api/v1/medications       |
  | Многоуровневая система     | Да       | Nginx + FastAPI + DB      |
  | Код по требованию          | Нет      | Не используется           |
  +----------------------------+----------+---------------------------+
```

---

## Ресурсы и URL: правила именования

В REST всё -- это **ресурс**. Пользователь -- ресурс. Лекарство -- ресурс.
Расписание приёма -- ресурс. Каждый ресурс имеет уникальный URL.

### Правила хороших URL

**Правило 1: Существительные, а не глаголы**

```
  ПЛОХО:                          ХОРОШО:
  /getMedications                 /medications
  /createMedication               /medications (+ метод POST)
  /deleteMedication/1             /medications/1 (+ метод DELETE)
  /updateUser                     /users (+ метод PUT)
```

Действие определяется HTTP-методом, а не URL.

**Правило 2: Множественное число**

```
  ПЛОХО:                          ХОРОШО:
  /medication                     /medications
  /user                           /users
  /schedule                       /schedules
```

Коллекция ресурсов -- множественное число. Конкретный ресурс -- добавляем ID.

**Правило 3: Строчные буквы и дефисы**

```
  ПЛОХО:                          ХОРОШО:
  /Medications                    /medications
  /userProfile                    /user-profile
  /intake_records                 /intake-records
```

**Правило 4: Вложенные ресурсы для связей**

```
  /medications/1/schedules        -- расписания для лекарства 1
  /users/42/medications           -- лекарства пользователя 42
  /schedules/5/intakes            -- записи приёма по расписанию 5
```

**Правило 5: Версионирование через URL**

```
  /api/v1/medications             -- версия 1 API
  /api/v2/medications             -- версия 2 API
```

### Структура URL в IsterApp

```
  https://api.isterapp.ru/api/v1/medications/1
  ^^^^^   ^^^^^^^^^^^^^^^^ ^^^ ^^ ^^^^^^^^^^^ ^
    |           |            |  |       |       |
    |           |            |  |       |       +-- ID ресурса
    |           |            |  |       +-- Тип ресурса
    |           |            |  +-- Версия API
    |           |            +-- Префикс API
    |           +-- Домен (хост)
    +-- Протокол (HTTPS)
```

### Полная карта URL IsterApp

```
  /api/v1/
  |
  +-- auth/
  |   +-- POST   /login           Авторизация
  |   +-- POST   /register        Регистрация
  |   +-- POST   /refresh         Обновление токена
  |
  +-- users/
  |   +-- GET    /me              Профиль текущего пользователя
  |   +-- PUT    /me              Обновить профиль
  |
  +-- medications/
  |   +-- GET    /                Все лекарства пользователя
  |   +-- POST   /                Создать лекарство
  |   +-- GET    /{id}            Одно лекарство
  |   +-- PUT    /{id}            Обновить лекарство
  |   +-- DELETE /{id}            Удалить лекарство
  |   +-- GET    /{id}/schedules  Расписания лекарства
  |
  +-- schedules/
  |   +-- GET    /                Все расписания
  |   +-- POST   /                Создать расписание
  |   +-- GET    /{id}            Одно расписание
  |   +-- PUT    /{id}            Обновить расписание
  |   +-- DELETE /{id}            Удалить расписание
  |
  +-- intakes/
      +-- GET    /                История приёмов
      +-- POST   /                Записать приём
      +-- GET    /today           Приёмы за сегодня
```

---

## CRUD операции и HTTP методы

**CRUD** -- четыре базовые операции с данными:

```
  +----------+----------+-------------------+--------------------------+
  | CRUD     | HTTP     | SQL               | Пример URL               |
  +----------+----------+-------------------+--------------------------+
  | Create   | POST     | INSERT            | POST /medications        |
  | Read     | GET      | SELECT            | GET  /medications        |
  | Update   | PUT/PATCH| UPDATE            | PUT  /medications/1      |
  | Delete   | DELETE   | DELETE             | DELETE /medications/1    |
  +----------+----------+-------------------+--------------------------+
```

### Create -- создание (POST)

```
  Запрос:
  POST /api/v1/medications
  Content-Type: application/json

  {
    "name": "Витамин D3",
    "dosage": "1000 МЕ",
    "notes": "Принимать с жирной пищей"
  }

  Ответ:
  201 Created
  {
    "id": 15,
    "name": "Витамин D3",
    "dosage": "1000 МЕ",
    "notes": "Принимать с жирной пищей",
    "created_at": "2025-01-15T10:30:00Z"
  }
```

### Read -- чтение (GET)

```
  Список (коллекция):
  GET /api/v1/medications
  --> 200 OK
  --> [{"id": 1, ...}, {"id": 2, ...}, {"id": 3, ...}]

  Один ресурс:
  GET /api/v1/medications/1
  --> 200 OK
  --> {"id": 1, "name": "Витамин D3", ...}
```

### Update -- обновление (PUT / PATCH)

```
  Полное обновление (PUT):
  PUT /api/v1/medications/1
  {"name": "Витамин D3", "dosage": "2000 МЕ", "notes": "Новая дозировка"}
  --> 200 OK

  Частичное обновление (PATCH):
  PATCH /api/v1/medications/1
  {"dosage": "2000 МЕ"}
  --> 200 OK
```

### Delete -- удаление (DELETE)

```
  DELETE /api/v1/medications/1
  --> 204 No Content
```

---

## Фильтрация, сортировка и пагинация

Реальные API нуждаются в дополнительных возможностях: фильтрации данных,
сортировке, разбиению на страницы. В REST это делается через **параметры
запроса** (query parameters).

### Фильтрация

```
  GET /api/v1/medications?active=true
  --> Только активные лекарства

  GET /api/v1/intakes?date=2025-01-15
  --> Приёмы за конкретную дату

  GET /api/v1/medications?search=витамин
  --> Поиск по названию
```

### Сортировка

```
  GET /api/v1/medications?sort=name
  --> Сортировка по названию (A-Z)

  GET /api/v1/medications?sort=-created_at
  --> Сортировка по дате создания (новые первые, "-" = обратный порядок)
```

### Пагинация (постраничная выдача)

```
  GET /api/v1/medications?page=1&per_page=10
  --> Первые 10 лекарств

  GET /api/v1/medications?page=2&per_page=10
  --> Лекарства с 11 по 20

  Ответ:
  {
    "items": [...],
    "total": 45,
    "page": 1,
    "per_page": 10,
    "pages": 5
  }
```

---

## REST vs другие подходы

### REST vs GraphQL

```
  +-------------------+-----------------------------------+
  |       REST        |           GraphQL                 |
  +-------------------+-----------------------------------+
  | Несколько URL     | Один URL (/graphql)               |
  | Фиксированный    | Клиент сам выбирает,              |
  | формат ответа     | какие поля получить               |
  | Просто реализовать| Сложнее, но гибче                 |
  | HTTP-методы       | Только POST (обычно)              |
  | Много маленьких   | Один большой запрос               |
  | запросов           | вместо нескольких                |
  +-------------------+-----------------------------------+
```

REST-запрос:
```
  GET /api/v1/medications/1
  --> Возвращает ВСЕ поля лекарства

  GET /api/v1/medications/1/schedules
  --> Отдельный запрос для расписаний
```

GraphQL-запрос:
```
  POST /graphql
  {
    medication(id: 1) {
      name
      dosage
      schedules {
        time
        days
      }
    }
  }
  --> Возвращает только запрошенные поля за ОДИН запрос
```

### REST vs gRPC

```
  +-------------------+-----------------------------------+
  |       REST        |           gRPC                    |
  +-------------------+-----------------------------------+
  | Текстовый (JSON)  | Бинарный (Protocol Buffers)       |
  | Читаем человеком  | Не читаем, но быстрее             |
  | HTTP/1.1 или 2    | HTTP/2                            |
  | Широкая поддержка | Лучше для межсервисного общения   |
  | Идеален для       | Идеален для                       |
  | публичных API     | внутренних микросервисов          |
  +-------------------+-----------------------------------+
```

### Почему IsterApp использует REST

1. **Простота** -- REST понятен, легко реализуется, хорошо документируется
2. **Экосистема** -- FastAPI отлично поддерживает REST, автогенерация
   документации через Swagger/OpenAPI
3. **Масштаб проекта** -- для приложения учёта лекарств REST более чем
   достаточен, GraphQL и gRPC были бы избыточны
4. **Мобильное приложение** -- REST отлично работает с Flutter/Dart

---

## Версионирование API

Когда API развивается, старые клиенты (приложения) могут сломаться
от изменений. Поэтому API **версионируют**.

### Способы версионирования

**1. Через URL (самый популярный):**
```
  /api/v1/medications
  /api/v2/medications
```

**2. Через заголовок:**
```
  GET /api/medications
  Accept: application/vnd.isterapp.v1+json
```

**3. Через параметр запроса:**
```
  GET /api/medications?version=1
```

### Почему это важно

```
  Ситуация без версионирования:

  Версия 1 API:  GET /medications --> {"name": "...", "dose": "..."}
  Версия 2 API:  GET /medications --> {"name": "...", "dosage": "...", "unit": "..."}
                                                       ^^^^^^^^^
                                                 Поле переименовано!

  Результат: все старые приложения, которые ищут поле "dose", СЛОМАЮТСЯ.

  Ситуация с версионированием:

  /api/v1/medications --> {"name": "...", "dose": "..."}        (старый формат)
  /api/v2/medications --> {"name": "...", "dosage": "...", "unit": "..."}  (новый формат)

  Старые приложения продолжают работать с v1.
  Новые приложения используют v2.
  Все счастливы!
```

В IsterApp API версионируется через URL: `/api/v1/...`

---

## Пример из IsterApp

### Полный жизненный цикл лекарства через REST API

```
  1. СОЗДАНИЕ лекарства

  POST /api/v1/medications
  {
    "name": "Витамин D3",
    "dosage": "1000 МЕ",
    "notes": "Принимать утром"
  }
  --> 201 Created
  --> {"id": 1, "name": "Витамин D3", "dosage": "1000 МЕ", ...}


  2. ПОЛУЧЕНИЕ списка лекарств

  GET /api/v1/medications
  --> 200 OK
  --> [{"id": 1, "name": "Витамин D3", ...}]


  3. ПОЛУЧЕНИЕ одного лекарства

  GET /api/v1/medications/1
  --> 200 OK
  --> {"id": 1, "name": "Витамин D3", "dosage": "1000 МЕ", ...}


  4. ОБНОВЛЕНИЕ дозировки

  PATCH /api/v1/medications/1
  {"dosage": "2000 МЕ"}
  --> 200 OK
  --> {"id": 1, "name": "Витамин D3", "dosage": "2000 МЕ", ...}


  5. СОЗДАНИЕ расписания приёма

  POST /api/v1/schedules
  {
    "medication_id": 1,
    "time": "08:00",
    "days": ["mon", "tue", "wed", "thu", "fri", "sat", "sun"]
  }
  --> 201 Created


  6. ЗАПИСЬ приёма лекарства

  POST /api/v1/intakes
  {
    "schedule_id": 1,
    "taken_at": "2025-01-15T08:05:00Z",
    "status": "taken"
  }
  --> 201 Created


  7. УДАЛЕНИЕ лекарства (когда курс окончен)

  DELETE /api/v1/medications/1
  --> 204 No Content
```

### FastAPI-реализация REST-эндпоинтов

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session
from typing import List

router = APIRouter(prefix="/api/v1/medications", tags=["medications"])


# CREATE -- POST /api/v1/medications
@router.post("/", response_model=MedicationResponse, status_code=201)
async def create_medication(
    medication: MedicationCreate,       # Данные из тела запроса
    db: Session = Depends(get_db),
    user: User = Depends(get_current_user)
):
    """Создать новое лекарство."""
    db_medication = Medication(
        **medication.dict(),
        user_id=user.id
    )
    db.add(db_medication)
    db.commit()
    db.refresh(db_medication)
    return db_medication


# READ (список) -- GET /api/v1/medications
@router.get("/", response_model=List[MedicationResponse])
async def get_medications(
    db: Session = Depends(get_db),
    user: User = Depends(get_current_user)
):
    """Получить все лекарства текущего пользователя."""
    return db.query(Medication).filter(
        Medication.user_id == user.id
    ).all()


# READ (один) -- GET /api/v1/medications/{id}
@router.get("/{medication_id}", response_model=MedicationResponse)
async def get_medication(
    medication_id: int,
    db: Session = Depends(get_db),
    user: User = Depends(get_current_user)
):
    """Получить одно лекарство по ID."""
    medication = db.query(Medication).filter(
        Medication.id == medication_id,
        Medication.user_id == user.id
    ).first()

    if not medication:
        raise HTTPException(status_code=404, detail="Лекарство не найдено")

    return medication


# UPDATE -- PUT /api/v1/medications/{id}
@router.put("/{medication_id}", response_model=MedicationResponse)
async def update_medication(
    medication_id: int,
    medication_data: MedicationUpdate,
    db: Session = Depends(get_db),
    user: User = Depends(get_current_user)
):
    """Обновить лекарство."""
    medication = db.query(Medication).filter(
        Medication.id == medication_id,
        Medication.user_id == user.id
    ).first()

    if not medication:
        raise HTTPException(status_code=404, detail="Лекарство не найдено")

    for key, value in medication_data.dict(exclude_unset=True).items():
        setattr(medication, key, value)

    db.commit()
    db.refresh(medication)
    return medication


# DELETE -- DELETE /api/v1/medications/{id}
@router.delete("/{medication_id}", status_code=204)
async def delete_medication(
    medication_id: int,
    db: Session = Depends(get_db),
    user: User = Depends(get_current_user)
):
    """Удалить лекарство."""
    medication = db.query(Medication).filter(
        Medication.id == medication_id,
        Medication.user_id == user.id
    ).first()

    if not medication:
        raise HTTPException(status_code=404, detail="Лекарство не найдено")

    db.delete(medication)
    db.commit()
```

---

## Частые ошибки

### Ошибка 1: Глаголы в URL

```
  ПЛОХО:                              ХОРОШО:
  POST /api/v1/createMedication       POST /api/v1/medications
  GET  /api/v1/getMedications         GET  /api/v1/medications
  POST /api/v1/deleteMedication/1     DELETE /api/v1/medications/1
```

Действие определяется HTTP-методом, а не URL. URL описывает **ресурс**
(существительное), а метод -- **действие** (глагол).

### Ошибка 2: Единственное число для коллекций

```
  ПЛОХО:                              ХОРОШО:
  /api/v1/medication                  /api/v1/medications
  /api/v1/user                        /api/v1/users
```

### Ошибка 3: Использование GET для изменения данных

```
  ОПАСНО:  GET /api/v1/medications/1/delete
  ХОРОШО:  DELETE /api/v1/medications/1
```

GET-запросы не должны изменять данные. Поисковые роботы, кэши и прокси
могут автоматически делать GET-запросы -- и случайно удалить ваши данные!

### Ошибка 4: Возврат неправильных статус-кодов

```
  ПЛОХО:
  POST /medications --> 200 OK + {"id": 1, ...}
  (Создание ресурса должно возвращать 201 Created)

  DELETE /medications/1 --> 200 OK + {"message": "deleted"}
  (Удаление без тела ответа должно возвращать 204 No Content)

  ХОРОШО:
  POST /medications --> 201 Created + {"id": 1, ...}
  DELETE /medications/1 --> 204 No Content
```

### Ошибка 5: Слишком глубокая вложенность URL

```
  ПЛОХО:
  /api/v1/users/42/medications/1/schedules/5/intakes/3
  (Слишком глубоко! Сложно читать и поддерживать)

  ХОРОШО:
  /api/v1/intakes/3
  (Прямой доступ к ресурсу по ID)

  ИЛИ максимум два уровня вложенности:
  /api/v1/medications/1/schedules
```

### Ошибка 6: Отсутствие пагинации

```
  ПЛОХО:
  GET /api/v1/intakes --> Возвращает 10 000 записей за раз
  (Медленно, много памяти, может упасть приложение)

  ХОРОШО:
  GET /api/v1/intakes?page=1&per_page=20 --> Возвращает 20 записей
```

---

## Практика

### Задание 1: Спроектируйте URL

Вы проектируете REST API для приложения "Фитнес-трекер". Какие URL
вам нужны для работы с тренировками (workouts) и упражнениями
(exercises)?

<details>
<summary>Пример решения</summary>

```
GET    /api/v1/workouts              -- Список тренировок
POST   /api/v1/workouts              -- Создать тренировку
GET    /api/v1/workouts/{id}         -- Одна тренировка
PUT    /api/v1/workouts/{id}         -- Обновить тренировку
DELETE /api/v1/workouts/{id}         -- Удалить тренировку
GET    /api/v1/workouts/{id}/exercises -- Упражнения в тренировке

GET    /api/v1/exercises             -- Каталог упражнений
POST   /api/v1/exercises             -- Добавить упражнение в каталог
GET    /api/v1/exercises/{id}        -- Одно упражнение
```

</details>

### Задание 2: Найдите ошибки

Что неправильно в этих URL?

1. `GET /api/v1/getMedicationById/1`
2. `POST /api/v1/medication`
3. `GET /api/v1/users/42/medications/1/schedules/5/intakes`
4. `DELETE /api/v1/deleteAllMedications`

<details>
<summary>Ответы</summary>

1. Глагол в URL: должно быть `GET /api/v1/medications/1`
2. Единственное число: должно быть `POST /api/v1/medications`
3. Слишком глубокая вложенность: лучше `GET /api/v1/intakes?schedule_id=5`
4. Глагол в URL + нестандартная операция: лучше `DELETE /api/v1/medications`
   (удаление коллекции), если такое действительно нужно

</details>

### Задание 3: CRUD для нового ресурса

Добавьте в API IsterApp новый ресурс -- "Аптеки" (pharmacies).
Опишите все CRUD-эндпоинты: метод, URL, тело запроса, ответ, статус-код.

### Задание 4: Практика с реальным API

Используя Swagger UI IsterApp (http://localhost:8000/docs):
1. Создайте три лекарства (POST)
2. Получите полный список (GET)
3. Обновите дозировку одного (PATCH)
4. Удалите одно (DELETE)
5. Убедитесь, что список обновился (GET)

---

## Что дальше

Вы освоили REST -- архитектурный стиль для проектирования API.
Теперь пора разобраться с **JSON** -- форматом данных, который
используется в теле запросов и ответов REST API.

- [01 - Что такое API](./01-what-is-api.md) -- базовые понятия
- [02 - HTTP протокол](./02-http-protocol.md) -- протокол общения
- [04 - JSON формат](./04-json-format.md) -- формат данных для API
- [05 - Клиент-серверная архитектура](./05-client-server.md) -- общая
  архитектура приложения

---

*Следующая тема: [JSON формат данных](./04-json-format.md)*
