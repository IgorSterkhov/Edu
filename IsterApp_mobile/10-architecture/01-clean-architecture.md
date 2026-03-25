# Clean Architecture -- чистая архитектура

## Что вы узнаете

- Зачем нужна архитектура и что происходит, когда её нет
- Что такое Clean Architecture и кто её придумал
- Какие слои существуют и за что каждый отвечает
- Как работает ключевое правило зависимостей
- Почему зависимости направлены только ВНУТРЬ, а не наружу
- Как Clean Architecture реализована в backend IsterApp (FastAPI)
- Как Clean Architecture реализована в mobile IsterApp (Flutter)
- Как правильно разделять ответственность между слоями

---

## Простыми словами

### Аналогия: управление городом

Представьте, что вы -- мэр города. Вы принимаете решения: построить школу,
открыть парк, запустить новый маршрут автобуса. Но вы **не знаете** (и не
должны знать), как именно устроена канализация, какие трубы лежат под землёй,
какой бетон используют строители.

```
  +----------------------------------------------------------+
  |                       ГОРОД                              |
  |                                                          |
  |  +--------------------------------------------------+   |
  |  |              МЭР (бизнес-решения)                |   |
  |  |  "Построить школу в районе Северный"             |   |
  |  +--------------------------------------------------+   |
  |                         |                                |
  |                         v                                |
  |  +--------------------------------------------------+   |
  |  |         ДЕПАРТАМЕНТЫ (координация)               |   |
  |  |  Образования, Строительства, Транспорта          |   |
  |  |  Переводят решения мэра в конкретные задачи      |   |
  |  +--------------------------------------------------+   |
  |                         |                                |
  |                         v                                |
  |  +--------------------------------------------------+   |
  |  |         ПОДРЯДЧИКИ (реализация)                  |   |
  |  |  Строители, Сантехники, Электрики               |   |
  |  |  Делают конкретную работу                        |   |
  |  +--------------------------------------------------+   |
  |                         |                                |
  |                         v                                |
  |  +--------------------------------------------------+   |
  |  |         ИНФРАСТРУКТУРА (инструменты)             |   |
  |  |  Бетон, Трубы, Провода, Кирпичи                 |   |
  |  |  Материалы и технологии                          |   |
  |  +--------------------------------------------------+   |
  |                                                          |
  +----------------------------------------------------------+
```

Ключевые наблюдения:

- Мэр **не зависит** от конкретных подрядчиков. Можно заменить одну бригаду
  строителей на другую -- решение "построить школу" не изменится.
- Подрядчики **не зависят** от конкретных материалов. Можно заменить поставщика
  бетона -- процесс строительства останется тем же.
- Но если мэр решил **не строить школу** -- все нижние слои останавливают работу.

Точно так же работает Clean Architecture в программировании. Бизнес-логика
(решения мэра) не зависит от базы данных (конкретных труб), фреймворка
(конкретных строителей) или интерфейса (фасада здания). Можно заменить
PostgreSQL на MongoDB, FastAPI на Django, Flutter на React Native -- а бизнес-
логика останется прежней.

---

## Проблема: жизнь без архитектуры

### Спагетти-код

Когда проект маленький, кажется, что архитектура не нужна. "Зачем усложнять?
Я просто напишу всё в одном файле." И на 100 строках это работает. Но потом
проект растёт:

```
  Месяц 1: "Всё просто и понятно!"

    main.py (100 строк) -- всё в одном файле

  Месяц 3: "Ну, немного запутанно, но разберёмся..."

    main.py (800 строк) -- API, логика, запросы к БД, всё вперемешку

  Месяц 6: "Не трогайте этот файл, он может всё сломать!"

    main.py (3000 строк) -- никто не понимает, что происходит
                         -- изменение в одном месте ломает другое
                         -- тесты писать невозможно
                         -- новый разработчик плачет
```

Вот реальный пример "спагетти-кода" -- всё свалено в один обработчик:

```python
# ПЛОХО: всё в одном месте -- API, валидация, логика, БД
@app.post("/medications")
async def create_medication(request: Request):
    # Парсим тело запроса вручную
    body = await request.json()

    # Валидация прямо здесь
    if not body.get("name"):
        return {"error": "Name required"}
    if len(body["name"]) > 100:
        return {"error": "Name too long"}

    # Работа с БД прямо в обработчике
    conn = psycopg2.connect("postgresql://localhost/isterapp")
    cursor = conn.cursor()

    # Проверка дубликатов -- бизнес-логика прямо здесь
    cursor.execute(
        "SELECT id FROM medications WHERE name = %s AND user_id = %s",
        (body["name"], body["user_id"])
    )
    if cursor.fetchone():
        conn.close()
        return {"error": "Medication already exists"}

    # Создание записи
    cursor.execute(
        "INSERT INTO medications (name, dosage, user_id) VALUES (%s, %s, %s)",
        (body["name"], body["dosage"], body["user_id"])
    )
    conn.commit()

    # Отправка уведомления -- ещё и это здесь
    send_push_notification(body["user_id"], f"Добавлено: {body['name']}")

    conn.close()
    return {"status": "ok"}
```

Что здесь не так? **Всё смешано**:

- Обработка HTTP-запроса (задача роутера)
- Валидация данных (задача схемы)
- Бизнес-логика проверки дубликатов (задача сервиса)
- SQL-запросы к базе данных (задача репозитория/ORM)
- Отправка уведомлений (задача отдельного сервиса)

Если завтра нужно заменить PostgreSQL на MongoDB -- придётся **переписывать
обработчик**. Если нужно тот же функционал использовать в CLI -- невозможно,
он намертво привязан к HTTP.

---

## Как это работает: Clean Architecture

### История создания

В 2012 году Роберт Мартин (Robert C. Martin, он же "Uncle Bob" -- "Дядюшка
Боб") опубликовал статью "The Clean Architecture". Он обобщил идеи нескольких
архитектурных подходов:

- **Hexagonal Architecture** (Alistair Cockburn, 2005) -- "порты и адаптеры"
- **Onion Architecture** (Jeffrey Palermo, 2008) -- "луковая архитектура"
- **Screaming Architecture** (Robert Martin) -- архитектура должна "кричать"
  о своём назначении

Все эти подходы разделяют одну ключевую идею: **разделение ответственности
через направление зависимостей**.

### Пять принципов Clean Architecture

1. **Независимость от фреймворков**. Фреймворк -- это инструмент, а не
   ограничение. Можно заменить FastAPI на Django, и бизнес-логика не изменится.

2. **Тестируемость**. Бизнес-правила можно тестировать без UI, базы данных,
   веб-сервера и любого другого внешнего элемента.

3. **Независимость от UI**. Интерфейс можно менять, не трогая бизнес-логику.
   Консольный UI, веб-UI, мобильный -- бизнес-правила остаются прежними.

4. **Независимость от базы данных**. Можно заменить PostgreSQL на SQLite,
   MongoDB или даже файловое хранилище. Бизнес-правила не привязаны к БД.

5. **Независимость от внешних агентств**. Бизнес-правила ничего не знают
   о внешнем мире -- об API платёжных систем, почтовых сервисах и т.д.

### Четыре слоя

Clean Architecture представляет код как **концентрические круги** (слои),
где каждый слой имеет свою зону ответственности:

```
  +-------------------------------------------------------+
  |                                                       |
  |  Frameworks & Drivers (Infrastructure)                |
  |  [БД, HTTP, UI фреймворк, внешние API]               |
  |                                                       |
  |    +-----------------------------------------------+  |
  |    |                                               |  |
  |    |  Interface Adapters (Presentation)            |  |
  |    |  [Контроллеры, Презентеры, Гейтвеи]          |  |
  |    |                                               |  |
  |    |    +---------------------------------------+  |  |
  |    |    |                                       |  |  |
  |    |    |  Use Cases (Application)              |  |  |
  |    |    |  [Бизнес-логика приложения]           |  |  |
  |    |    |                                       |  |  |
  |    |    |    +---------------------------+      |  |  |
  |    |    |    |                           |      |  |  |
  |    |    |    |  Entities (Domain)        |      |  |  |
  |    |    |    |  [Бизнес-сущности]        |      |  |  |
  |    |    |    |                           |      |  |  |
  |    |    |    +---------------------------+      |  |  |
  |    |    |                                       |  |  |
  |    |    +---------------------------------------+  |  |
  |    |                                               |  |
  |    +-----------------------------------------------+  |
  |                                                       |
  +-------------------------------------------------------+
```

Разберём каждый слой подробнее.

---

### Слой 1: Entities (Domain) -- центр всего

Это **сердце** приложения. Здесь живут бизнес-сущности -- самые важные
объекты, вокруг которых строится всё остальное.

В IsterApp это:

- **User** -- пользователь (имя, email, хеш пароля)
- **Medication** -- лекарство (название, дозировка, форма выпуска)
- **Schedule** -- расписание приёма (время, частота, связь с лекарством)
- **IntakeLog** -- запись о приёме (когда принял, какое лекарство)

Сущности знают **только о себе**. User не знает, что его данные хранятся
в PostgreSQL. Medication не знает, что его показывают в Flutter-виджете.

```python
# backend/app/models/medication.py
# Это ENTITY -- бизнес-сущность. Она описывает ЧТО такое лекарство,
# но не знает КАК оно хранится или показывается.

class Medication(Base):
    __tablename__ = "medications"

    id = Column(Integer, primary_key=True)
    name = Column(String(200), nullable=False)       # Название
    dosage = Column(String(100))                     # Дозировка: "500мг"
    form = Column(String(50))                        # Форма: таблетки, капсулы
    user_id = Column(Integer, ForeignKey("users.id"))

    # Бизнес-правило: лекарство принадлежит пользователю
    owner = relationship("User", back_populates="medications")
    # Бизнес-правило: у лекарства есть расписание приёма
    schedules = relationship("Schedule", back_populates="medication")
```

### Слой 2: Use Cases (Application) -- бизнес-логика

Здесь живут **сценарии использования**: конкретные действия, которые может
выполнить пользователь.

- "Добавить новое лекарство"
- "Записать факт приёма"
- "Получить список лекарств на сегодня"
- "Зарегистрировать нового пользователя"

Use Case **оркестрирует** работу сущностей. Он знает, какие шаги нужно
выполнить, но не знает **как** данные хранятся или **как** показываются.

```python
# backend/app/services/medication_service.py
# Это USE CASE -- бизнес-логика. Знает ЧТО делать, но не КАК хранить данные.

class MedicationService:
    def __init__(self, db: Session):
        self.db = db

    def create_medication(self, user_id: int, data: MedicationCreate) -> Medication:
        """Сценарий: пользователь добавляет новое лекарство."""

        # Бизнес-правило: проверить, нет ли дубликата
        existing = self.db.query(Medication).filter(
            Medication.name == data.name,
            Medication.user_id == user_id
        ).first()

        if existing:
            raise ValueError("Лекарство с таким названием уже существует")

        # Бизнес-правило: создать лекарство и привязать к пользователю
        medication = Medication(
            name=data.name,
            dosage=data.dosage,
            form=data.form,
            user_id=user_id
        )
        self.db.add(medication)
        self.db.commit()

        return medication
```

### Слой 3: Interface Adapters (Presentation) -- мост между мирами

Этот слой **переводит** данные из формата удобного для Use Cases в формат
удобный для внешнего мира (и обратно).

- **Контроллеры** (Routers в FastAPI) -- принимают HTTP-запрос и вызывают
  нужный Use Case
- **Презентеры** (Providers во Flutter) -- берут данные из Use Case и
  подготавливают их для отображения
- **Схемы** (Pydantic schemas) -- определяют формат входных и выходных данных

```python
# backend/app/schemas/medication.py
# Это INTERFACE ADAPTER -- схема. Переводит данные между внешним миром и
# внутренней логикой.

from pydantic import BaseModel

class MedicationCreate(BaseModel):
    """Что приходит от клиента при создании лекарства."""
    name: str
    dosage: str | None = None
    form: str | None = None

class MedicationResponse(BaseModel):
    """Что мы отдаём клиенту."""
    id: int
    name: str
    dosage: str | None
    form: str | None

    class Config:
        from_attributes = True  # Позволяет создавать из SQLAlchemy объекта
```

### Слой 4: Frameworks & Drivers (Infrastructure) -- внешний мир

Самый внешний слой. Сюда относится **всё техническое**:

- FastAPI (HTTP-фреймворк)
- SQLAlchemy + PostgreSQL (база данных)
- Flutter (UI-фреймворк)
- Dio (HTTP-клиент)
- Docker (контейнеризация)

Этот слой содержит **наименьшее количество кода**. Его задача -- "склеить"
всё вместе и запустить.

```python
# backend/app/main.py
# Это INFRASTRUCTURE -- точка входа. Здесь собирается приложение.

from fastapi import FastAPI
from app.routers import medication_router, auth_router
from app.database import engine, Base

# Создание таблиц
Base.metadata.create_all(bind=engine)

# Создание приложения -- это деталь инфраструктуры
app = FastAPI(title="IsterApp API")

# Подключение роутеров
app.include_router(auth_router.router, prefix="/api/auth")
app.include_router(medication_router.router, prefix="/api/medications")
```

---

## Правило зависимостей: самое важное правило

**Зависимости направлены только ВНУТРЬ.** Внешний слой зависит от внутреннего.
Внутренний слой **ничего не знает** о внешнем.

```
  Infrastructure  --->  Presentation  --->  Application  --->  Domain
  (FastAPI, DB)         (Routers)           (Services)         (Models)

  Стрелка "--->" означает "зависит от" / "знает о"

  Router знает о Service     -- ДА
  Service знает о Model      -- ДА
  Model знает о Service      -- НЕТ!
  Service знает о Router     -- НЕТ!
  Model знает о FastAPI      -- НЕТ!
```

Почему это важно? Потому что **изменения распространяются внутрь, а не наружу**.

- Заменили FastAPI на Django? Нужно переписать только роутеры. Сервисы и модели
  не затронуты.
- Заменили PostgreSQL на MongoDB? Нужно переписать слой работы с БД. Сервисы
  продолжают вызывать те же методы.
- Добавили мобильное приложение к веб-приложению? Сервисы и модели те же самые,
  меняется только слой представления.

---

## Пример из IsterApp: полный путь запроса

Проследим, как HTTP-запрос "Создать лекарство" проходит через все слои
backend IsterApp:

```
  Клиент (Flutter)
      |
      |  POST /api/medications  {"name": "Витамин D", "dosage": "1000 МЕ"}
      |
      v
  [Слой 4: Infrastructure -- FastAPI принимает HTTP-запрос]
      |
      v
  [Слой 3: Presentation -- Router парсит запрос, вызывает сервис]
      |
      v
  [Слой 2: Application -- Service выполняет бизнес-логику]
      |
      v
  [Слой 1: Domain -- Medication entity создаётся]
      |
      v
  [Слой 4: Infrastructure -- SQLAlchemy сохраняет в PostgreSQL]
      |
      v
  [Слой 3: Presentation -- Schema формирует ответ]
      |
      v
  Клиент (Flutter) получает ответ
```

А вот код каждого шага:

```python
# ШАГ 1: Router (Presentation) -- принимает запрос
# backend/app/routers/medication_router.py

from fastapi import APIRouter, Depends
from sqlalchemy.orm import Session
from app.database import get_db
from app.schemas.medication import MedicationCreate, MedicationResponse
from app.services.medication_service import MedicationService

router = APIRouter(tags=["medications"])

@router.post("/", response_model=MedicationResponse)
def create_medication(
    data: MedicationCreate,          # Pydantic автоматически валидирует
    db: Session = Depends(get_db),   # Инъекция зависимости -- сессия БД
    current_user = Depends(get_current_user)  # JWT авторизация
):
    # Router НЕ содержит бизнес-логику!
    # Он только вызывает сервис и возвращает результат
    service = MedicationService(db)
    return service.create_medication(current_user.id, data)
```

```python
# ШАГ 2: Service (Application) -- выполняет бизнес-логику
# backend/app/services/medication_service.py

class MedicationService:
    def __init__(self, db: Session):
        self.db = db

    def create_medication(self, user_id: int, data: MedicationCreate):
        # Вся бизнес-логика -- здесь
        # Проверка дубликатов
        existing = self.db.query(Medication).filter(
            Medication.name == data.name,
            Medication.user_id == user_id
        ).first()
        if existing:
            raise HTTPException(status_code=400, detail="Уже существует")

        # Создание сущности
        medication = Medication(**data.dict(), user_id=user_id)
        self.db.add(medication)
        self.db.commit()
        self.db.refresh(medication)
        return medication
```

```python
# ШАГ 3: Model (Domain) -- бизнес-сущность
# backend/app/models/medication.py

class Medication(Base):
    __tablename__ = "medications"
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(200), nullable=False)
    dosage = Column(String(100))
    form = Column(String(50))
    user_id = Column(Integer, ForeignKey("users.id"))
```

---

## Clean Architecture во Flutter (Mobile IsterApp)

Во Flutter слои выглядят так:

```
  +--------------------------------------------------+
  |  Infrastructure: Dio, SharedPreferences, Drift   |
  |                                                  |
  |  +--------------------------------------------+  |
  |  |  Presentation: Screens, Widgets            |  |
  |  |                                            |  |
  |  |  +--------------------------------------+  |  |
  |  |  |  Application: Providers (Riverpod)   |  |  |
  |  |  |                                      |  |  |
  |  |  |  +--------------------------------+  |  |  |
  |  |  |  |  Domain: Models (Dart classes)  |  |  |  |
  |  |  |  +--------------------------------+  |  |  |
  |  |  +--------------------------------------+  |  |
  |  +--------------------------------------------+  |
  +--------------------------------------------------+
```

Проследим путь: пользователь открывает экран со списком лекарств.

```dart
// ШАГ 1: Screen (Presentation) -- отображение данных
// mobile/lib/features/medications/presentation/medications_screen.dart

class MedicationsScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Экран ТОЛЬКО отображает данные
    // Он не знает, откуда они берутся (API? Кэш? База данных?)
    final medications = ref.watch(medicationsProvider);

    return medications.when(
      loading: () => CircularProgressIndicator(),
      error: (err, stack) => Text('Ошибка: $err'),
      data: (list) => ListView.builder(
        itemCount: list.length,
        itemBuilder: (context, index) => MedicationCard(
          medication: list[index],
        ),
      ),
    );
  }
}
```

```dart
// ШАГ 2: Provider (Application) -- управление данными
// mobile/lib/features/medications/providers/medications_provider.dart

final medicationsProvider = FutureProvider<List<Medication>>((ref) async {
  // Provider координирует получение данных
  // Он знает КАКИЕ данные нужны, но не КАК они хранятся
  final apiService = ref.read(apiServiceProvider);
  return apiService.getMedications();
});
```

```dart
// ШАГ 3: Service (Infrastructure) -- работа с API
// mobile/lib/services/api_service.dart

class ApiService {
  final Dio _dio;

  Future<List<Medication>> getMedications() async {
    // Сервис знает КАК получить данные (HTTP, какой URL, заголовки)
    final response = await _dio.get('/api/medications');
    return (response.data as List)
        .map((json) => Medication.fromJson(json))
        .toList();
  }
}
```

```dart
// ШАГ 4: Model (Domain) -- бизнес-сущность
// mobile/lib/models/medication.dart

class Medication {
  final int id;
  final String name;
  final String? dosage;
  final String? form;

  Medication({
    required this.id,
    required this.name,
    this.dosage,
    this.form,
  });

  // Фабричный метод для создания из JSON
  factory Medication.fromJson(Map<String, dynamic> json) {
    return Medication(
      id: json['id'],
      name: json['name'],
      dosage: json['dosage'],
      form: json['form'],
    );
  }
}
```

---

## Частые ошибки

### Ошибка 1: бизнес-логика в роутере

```python
# ПЛОХО: роутер содержит бизнес-логику
@router.post("/medications")
def create_medication(data: MedicationCreate, db: Session = Depends(get_db)):
    # Эта проверка -- бизнес-логика, ей не место в роутере!
    if db.query(Medication).filter(Medication.name == data.name).first():
        raise HTTPException(400, "Уже существует")
    medication = Medication(**data.dict())
    db.add(medication)
    db.commit()
    return medication

# ХОРОШО: роутер делегирует сервису
@router.post("/medications")
def create_medication(data: MedicationCreate, db: Session = Depends(get_db)):
    service = MedicationService(db)
    return service.create_medication(data)
```

### Ошибка 2: модель знает о фреймворке

```dart
// ПЛОХО: модель знает о Flutter виджетах
class Medication {
  final String name;

  // Модель НЕ должна знать о UI!
  Widget toWidget() {
    return Text(name, style: TextStyle(fontSize: 16));
  }
}

// ХОРОШО: модель -- чистые данные
class Medication {
  final String name;
  final String? dosage;

  // Модель содержит только данные и бизнес-логику
  String get displayName => dosage != null ? '$name ($dosage)' : name;
}
```

### Ошибка 3: сервис знает о HTTP

```python
# ПЛОХО: сервис работает с HTTP-запросом напрямую
class MedicationService:
    def create(self, request: Request):  # Зависимость от HTTP!
        body = await request.json()
        # ...

# ХОРОШО: сервис принимает чистые данные
class MedicationService:
    def create(self, data: MedicationCreate):  # Чистая Pydantic-схема
        # ...
```

### Ошибка 4: "а у нас маленький проект, зачем всё это?"

Маленькие проекты имеют свойство **расти**. IsterApp начинался как простое
приложение для учёта лекарств, но планы включают:

- Расписание приёма с уведомлениями
- Офлайн-режим с синхронизацией
- Аналитика и статистика
- Экспорт данных

Каждая новая фича добавляет сложность. Без архитектуры к пятой фиче
код превращается в неуправляемую массу. С архитектурой -- каждая фича
аккуратно ложится в свой слой.

---

## Практика

### Задание 1: Определите слой

Для каждого фрагмента кода определите, к какому слою Clean Architecture
он относится (Domain, Application, Presentation, Infrastructure):

```python
# Фрагмент A
class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True)
    email = Column(String, unique=True)

# Фрагмент B
@router.get("/users/me")
def get_current_user(token: str = Depends(oauth2_scheme)):
    return decode_token(token)

# Фрагмент C
class AuthService:
    def register(self, email: str, password: str):
        hashed = hash_password(password)
        user = User(email=email, password=hashed)
        self.db.add(user)
        return user

# Фрагмент D
app = FastAPI()
app.include_router(auth_router)
```

<details>
<summary>Ответы</summary>

- Фрагмент A: **Domain** (бизнес-сущность User)
- Фрагмент B: **Presentation** (роутер, интерфейсный адаптер)
- Фрагмент C: **Application** (Use Case -- бизнес-логика регистрации)
- Фрагмент D: **Infrastructure** (настройка фреймворка)
</details>

### Задание 2: Найдите нарушение

В этом коде нарушено правило зависимостей. Найдите и объясните, что не так:

```python
# models/medication.py
from app.routers.medication_router import router  # <--- ???

class Medication(Base):
    __tablename__ = "medications"
    name = Column(String)

    def get_api_url(self):
        return f"{router.prefix}/{self.id}"
```

<details>
<summary>Ответ</summary>

Модель (Domain) импортирует и зависит от роутера (Presentation). Это грубое
нарушение правила зависимостей -- внутренний слой зависит от внешнего.
Модель не должна знать ни о каких роутерах, URL или HTTP-деталях.
</details>

### Задание 3: Рефакторинг

Перепишите этот "спагетти-код" в стиле Clean Architecture, разделив на
роутер, сервис и схему:

```python
@app.get("/medications/{med_id}/schedule")
def get_schedule(med_id: int):
    conn = sqlite3.connect("app.db")
    cursor = conn.cursor()
    cursor.execute(
        "SELECT * FROM schedules WHERE medication_id = ?", (med_id,)
    )
    rows = cursor.fetchall()
    conn.close()
    result = []
    for row in rows:
        result.append({
            "id": row[0],
            "time": row[1],
            "medication_id": row[2]
        })
    return result
```

<details>
<summary>Подсказка</summary>

Создайте три компонента:
1. `ScheduleResponse` -- Pydantic-схема для ответа
2. `ScheduleService` -- сервис с методом `get_by_medication(med_id)`
3. Роутер, который вызывает сервис и возвращает данные
</details>

---

## Что дальше

Теперь, когда вы понимаете Clean Architecture, следующие шаги:

1. **SOLID-принципы** (следующая глава) -- правила, которые помогают
   правильно проектировать каждый отдельный компонент внутри слоёв.

2. **Паттерны проектирования** -- типовые решения для типовых проблем,
   которые часто встречаются при реализации Clean Architecture.

3. **Структура проекта** -- как физически организовать файлы и папки,
   чтобы структура кода отражала архитектуру.

Clean Architecture -- это не догма, а **руководство к действию**. В маленьком
проекте можно опустить некоторые слои (например, не создавать отдельный
репозиторий, если сервис работает с ORM напрямую). Главное -- сохранять
**направление зависимостей**: внешние слои зависят от внутренних, но не
наоборот.

Помните аналогию с городом: мэр принимает решения, не зная, как устроена
канализация. И канализация работает, не зная, кто сейчас мэр. Каждый слой
делает свою работу и не лезет в чужую.
