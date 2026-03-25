# Паттерны проектирования

## Что вы узнаете

- Что такое паттерны проектирования и зачем они нужны
- Три категории паттернов: порождающие, структурные, поведенческие
- Порождающие: Factory Method, Singleton, Builder
- Структурные: Repository, Adapter, Facade
- Поведенческие: Observer, Strategy, State, Command
- Как каждый паттерн решает конкретную проблему
- Где каждый паттерн используется в IsterApp (backend и mobile)
- Как не перестараться с паттернами

---

## Простыми словами

### Аналогия: проверенные рецепты

Представьте, что вы решили приготовить борщ. У вас два варианта:

1. **Экспериментировать с нуля**: "А что, если я сначала добавлю свёклу,
   потом варю три часа... или нет, может, сначала капусту?" Результат
   непредсказуем. Может получиться вкусно, а может -- несъедобно.

2. **Использовать проверенный рецепт**: "Бабушка всегда делала так:
   сначала бульон, потом свёклу отдельно, потом картошку..." Результат
   предсказуем и проверен поколениями.

Паттерны проектирования -- это **рецепты** для программирования. Это типовые
решения типовых проблем, которые встречаются снова и снова. Их не нужно
изобретать заново -- достаточно узнать и применить.

```
  ПРОБЛЕМА                        ПАТТЕРН (рецепт)
  +--------------------------+    +---------------------------+
  | "Как создать объект,     | -> | Factory Method            |
  |  не привязываясь к       |    | (фабричный метод)         |
  |  конкретному классу?"    |    |                           |
  +--------------------------+    +---------------------------+
  | "Как гарантировать, что  | -> | Singleton                 |
  |  объект существует в     |    | (одиночка)                |
  |  единственном экземпляре?"|    |                           |
  +--------------------------+    +---------------------------+
  | "Как реагировать на      | -> | Observer                  |
  |  изменения в одном       |    | (наблюдатель)             |
  |  месте из многих?"       |    |                           |
  +--------------------------+    +---------------------------+
```

### Историческая справка

Паттерны проектирования были систематизированы в 1994 году в книге
"Design Patterns: Elements of Reusable Object-Oriented Software"
(авторы: Gamma, Helm, Johnson, Vlissides -- их называют "Банда четырёх",
Gang of Four, или просто GoF). Книга описала 23 паттерна, которые стали
стандартом индустрии.

Но паттерны существовали и до этой книги -- программисты использовали их
интуитивно. Книга просто дала им **имена** и **формальные описания**.
Теперь вместо "сделай так, чтобы один объект уведомлял другие об изменениях"
можно сказать "используй Observer" -- и все поймут.

---

## Как это работает: три категории

```
  ПАТТЕРНЫ ПРОЕКТИРОВАНИЯ
  |
  +-- Порождающие (Creational)
  |   Как создавать объекты?
  |   Factory Method, Singleton, Builder
  |
  +-- Структурные (Structural)
  |   Как компоновать объекты в структуры?
  |   Repository, Adapter, Facade
  |
  +-- Поведенческие (Behavioral)
      Как объекты взаимодействуют?
      Observer, Strategy, State, Command
```

Разберём каждый паттерн по формуле: **Проблема -> Решение -> Код -> IsterApp**.

---

## Порождающие паттерны

### Factory Method -- фабричный метод

**Проблема**: нужно создавать объекты, но заранее неизвестно, объект какого
конкретного класса потребуется. Или процесс создания сложный и не хочется
размазывать его по всему коду.

**Аналогия**: автомобильный завод. Вы говорите "мне нужна машина", а завод
решает, как именно её собрать. Вам не нужно знать, какие болты и сколько
роботов задействовано.

```
  Без фабрики:                      С фабрикой:

  Код:                              Код:
  "Дай мне объект"                  "Дай мне объект"
       |                                 |
       v                                 v
  Вручную создаёшь,                 +----------+
  парсишь, проверяешь,              | Фабрика  |  <-- знает КАК создавать
  инициализируешь...                +----------+
                                         |
  (Дублирование в 10 местах)             v
                                    Готовый объект
                                    (создание в одном месте)
```

**Пример в Dart (Flutter IsterApp)**:

```dart
// mobile/lib/models/medication.dart

class Medication {
  final int id;
  final String name;
  final String? dosage;
  final String? form;
  final DateTime createdAt;

  Medication({
    required this.id,
    required this.name,
    this.dosage,
    this.form,
    required this.createdAt,
  });

  // FACTORY METHOD -- фабричный метод
  // Инкапсулирует логику создания объекта из JSON
  factory Medication.fromJson(Map<String, dynamic> json) {
    return Medication(
      id: json['id'] as int,
      name: json['name'] as String,
      dosage: json['dosage'] as String?,
      form: json['form'] as String?,
      createdAt: DateTime.parse(json['created_at'] as String),
    );
  }

  // Ещё один фабричный метод -- создание из локальной БД (Drift)
  factory Medication.fromDrift(MedicationEntry entry) {
    return Medication(
      id: entry.id,
      name: entry.name,
      dosage: entry.dosage,
      form: entry.form,
      createdAt: entry.createdAt,
    );
  }

  // Обратное преобразование -- тоже фабричный подход
  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'name': name,
      'dosage': dosage,
      'form': form,
      'created_at': createdAt.toIso8601String(),
    };
  }
}
```

**Пример в Python (Backend IsterApp)**:

```python
# backend/app/schemas/medication.py

class MedicationCreate(BaseModel):
    """Фабрика для создания лекарства из запроса клиента."""
    name: str
    dosage: str | None = None
    form: str | None = None

class MedicationResponse(BaseModel):
    """Фабрика для формирования ответа клиенту."""
    id: int
    name: str
    dosage: str | None
    form: str | None
    created_at: datetime

    class Config:
        from_attributes = True  # Автоматическое создание из SQLAlchemy модели

# Использование:
# medication_obj = Medication(**data.dict())   -- создание из схемы
# response = MedicationResponse.from_orm(med)  -- создание ответа из модели
```

**Где в IsterApp**: `fromJson` / `toJson` в моделях Dart, Pydantic-схемы
с `from_attributes` в backend.

---

### Singleton -- одиночка

**Проблема**: некоторые объекты должны существовать в единственном экземпляре.
Если создать два подключения к базе данных, два HTTP-клиента или два логгера --
получим хаос и утечки ресурсов.

**Аналогия**: президент страны. В одной стране один действующий президент.
Когда вы говорите "обратиться к президенту" -- все понимают, о ком речь.
Не нужно уточнять "к какому именно президенту".

```
  Без Singleton:                    С Singleton:

  Код A: new Database()             Код A: Database.instance
  Код B: new Database()  --> 3 соединения!  Код B: Database.instance  --> 1 соединение
  Код C: new Database()             Код C: Database.instance

  Утечка ресурсов!                  Экономия ресурсов!
```

**Пример в Python (Backend IsterApp)**:

```python
# backend/app/database.py

from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, declarative_base

# Engine -- SINGLETON. Создаётся один раз при запуске приложения.
# Все запросы используют один и тот же engine.
engine = create_engine(
    "postgresql://user:password@localhost/isterapp",
    pool_size=10,          # Пул из 10 соединений
    max_overflow=20,       # Максимум 20 дополнительных
)

# SessionLocal -- ФАБРИКА сессий (не Singleton, а Factory!)
# Каждый запрос получает свою сессию, но все сессии
# используют один engine
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

Base = declarative_base()


def get_db():
    """Генератор сессий для Dependency Injection в FastAPI.
    Каждый запрос получает свою сессию, но все сессии
    подключаются к одной базе через один engine."""
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

**Пример в Dart (Flutter IsterApp)**:

```dart
// mobile/lib/services/api_service.dart

// В Riverpod Singleton реализуется через Provider
// Provider гарантирует единственный экземпляр

final dioProvider = Provider<Dio>((ref) {
  // Создаётся ОДИН РАЗ. Все, кто используют dioProvider,
  // получат один и тот же экземпляр Dio.
  final dio = Dio(BaseOptions(
    baseUrl: 'http://localhost:8000',
    connectTimeout: Duration(seconds: 10),
    receiveTimeout: Duration(seconds: 10),
  ));

  // Добавляем interceptor для JWT-токена
  dio.interceptors.add(AuthInterceptor(ref));

  return dio;
});

final apiServiceProvider = Provider<ApiService>((ref) {
  // Тоже ОДИН экземпляр на всё приложение
  final dio = ref.read(dioProvider);
  return ApiService(dio);
});
```

**Где в IsterApp**: `engine` в backend (одно подключение к БД),
`Dio` и `ApiService` во Flutter (один HTTP-клиент на всё приложение).

---

### Builder -- строитель

**Проблема**: нужно создать сложный объект с множеством параметров,
причём часть из них опциональна. Конструктор с 15 параметрами -- кошмар.

**Аналогия**: заказ пиццы. Вы не говорите "дайте мне объект Пицца
с параметрами (тесто=тонкое, соус=томатный, сыр=моцарелла, ...)".
Вы **последовательно выбираете**: "тонкое тесто... томатный соус...
моцарелла... добавить грибы... убрать оливки".

```
  Без Builder:                      С Builder:

  Pizza(                            PizzaBuilder()
    dough="thin",                     .dough("thin")
    sauce="tomato",                   .sauce("tomato")
    cheese="mozzarella",              .cheese("mozzarella")
    topping1="mushrooms",             .add_topping("mushrooms")
    topping2="olives",                .add_topping("olives")
    topping3=None,                    .build()
    topping4=None,
    size="large",                   Читаемо! Понятно!
    crust="stuffed",                Опциональные параметры
  )                                 просто не вызываются
  Нечитаемо! Что значит None?
```

**Пример в Python (Backend IsterApp)** -- SQLAlchemy Query Builder:

```python
# backend/app/services/medication_service.py

class MedicationService:
    def search_medications(
        self,
        user_id: int,
        name: str | None = None,
        form: str | None = None,
        sort_by: str = "name",
        limit: int = 20,
    ) -> list[Medication]:
        """Построение сложного запроса шаг за шагом -- паттерн Builder."""

        # Начинаем с базового запроса
        query = self.db.query(Medication)

        # Добавляем условия по цепочке (chaining)
        query = query.filter(Medication.user_id == user_id)

        if name:
            query = query.filter(Medication.name.ilike(f"%{name}%"))

        if form:
            query = query.filter(Medication.form == form)

        # Сортировка
        if sort_by == "name":
            query = query.order_by(Medication.name)
        elif sort_by == "created":
            query = query.order_by(Medication.created_at.desc())

        # Лимит
        query = query.limit(limit)

        # Выполняем построенный запрос
        return query.all()
```

**Пример в Dart (Flutter IsterApp)** -- построение виджетов:

```dart
// Dart не использует классический Builder, но принцип тот же:
// каскадный оператор (..) позволяет строить объект по шагам

// Пример: построение сложного Dio-запроса
final response = await dio.get(
  '/api/medications',
  queryParameters: {
    if (searchQuery != null) 'search': searchQuery,
    if (form != null) 'form': form,
    'limit': limit,
    'offset': offset,
  },
  options: Options(
    headers: {'Authorization': 'Bearer $token'},
    responseType: ResponseType.json,
  ),
);
```

**Где в IsterApp**: SQLAlchemy query chaining в backend, построение
Dio-запросов с опциональными параметрами во Flutter.

---

## Структурные паттерны

### Repository -- хранилище

**Проблема**: бизнес-логика не должна знать, откуда берутся данные.
Может быть из API, из локальной БД, из кэша. Если бизнес-логика
напрямую обращается к базе данных -- при смене хранилища придётся
переписывать всю логику.

**Аналогия**: библиотека. Вы приходите и говорите: "Мне нужна книга
'Война и мир'". Библиотекарь (Repository) находит её -- на полке,
в хранилище, или заказывает из другой библиотеки. Вам всё равно,
откуда она взялась.

```
  Бизнес-логика                    Repository                    Хранилище
  +---------------+                +-------------+               +---------+
  | "Дай мне      |  -- запрос --> | Знает, где  | -- запрос --> | БД      |
  |  список       |                | искать и    |              | API     |
  |  лекарств"    |  <-- данные -- | как достать | <-- данные - | Кэш    |
  +---------------+                +-------------+               +---------+

  Бизнес-логика не знает          Repository инкапсулирует
  про БД, API, кэш                всю работу с хранилищем
```

**Пример в Dart (Flutter IsterApp)**:

```dart
// mobile/lib/services/medication_repository.dart

abstract class MedicationRepository {
  /// Абстракция -- контракт. Бизнес-логика зависит от ЭТОГО,
  /// а не от конкретной реализации.
  Future<List<Medication>> getAll();
  Future<Medication> getById(int id);
  Future<Medication> create(MedicationCreate data);
  Future<void> delete(int id);
}


class ApiMedicationRepository implements MedicationRepository {
  /// Реализация через API -- для онлайн-режима.
  final ApiService _api;

  ApiMedicationRepository(this._api);

  @override
  Future<List<Medication>> getAll() async {
    return _api.getMedications();
  }

  @override
  Future<Medication> getById(int id) async {
    return _api.getMedication(id);
  }

  @override
  Future<Medication> create(MedicationCreate data) async {
    return _api.createMedication(data);
  }

  @override
  Future<void> delete(int id) async {
    return _api.deleteMedication(id);
  }
}


class LocalMedicationRepository implements MedicationRepository {
  /// Реализация через Drift (SQLite) -- для офлайн-режима.
  final AppDatabase _db;

  LocalMedicationRepository(this._db);

  @override
  Future<List<Medication>> getAll() async {
    final entries = await _db.select(_db.medications).get();
    return entries.map((e) => Medication.fromDrift(e)).toList();
  }

  @override
  Future<Medication> getById(int id) async {
    final entry = await (_db.select(_db.medications)
      ..where((t) => t.id.equals(id))).getSingle();
    return Medication.fromDrift(entry);
  }

  // ... остальные методы
}
```

**Где в IsterApp**: ApiService во Flutter -- по сути Repository, который
абстрагирует работу с backend API. В будущем добавится LocalRepository
для офлайн-режима.

---

### Adapter -- адаптер

**Проблема**: у вас есть класс с одним интерфейсом, но вам нужен другой.
Нельзя (или не хочется) менять существующий класс.

**Аналогия**: переходник для розетки. Вы привезли британский чайник
в Россию. Вилка не подходит к розетке. Вы покупаете **адаптер** (переходник),
который превращает британскую вилку в российскую. Чайник не менялся.
Розетка не менялась. Адаптер -- мост между ними.

```
  Без адаптера:                    С адаптером:

  [Brit. вилка] --> [RU розетка]   [Brit. вилка] --> [Адаптер] --> [RU розетка]
  НЕ ПОДХОДИТ!                     РАБОТАЕТ!
```

**Пример в Dart (Flutter IsterApp)**:

```dart
// ApiService -- это АДАПТЕР.
// Он адаптирует низкоуровневый интерфейс Dio (HTTP-запросы, headers,
// JSON-парсинг) в высокоуровневый интерфейс приложения
// (getMedications(), login(), и т.д.)

class ApiService {
  final Dio _dio;  // Низкоуровневый HTTP-клиент

  ApiService(this._dio);

  // Адаптация: вместо "сделай GET-запрос на /api/medications с заголовками
  // и распарси JSON-массив" -- просто "дай список лекарств"
  Future<List<Medication>> getMedications() async {
    final response = await _dio.get('/api/medications');
    return (response.data as List)
        .map((json) => Medication.fromJson(json))
        .toList();
  }

  // Адаптация: вместо "POST на /api/auth/login с телом {"email": ...,
  // "password": ...}, достань токен из ответа" -- просто "залогинься"
  Future<String> login(String email, String password) async {
    final response = await _dio.post('/api/auth/login', data: {
      'email': email,
      'password': password,
    });
    return response.data['access_token'] as String;
  }
}
```

Без адаптера каждый экран работал бы напрямую с Dio -- повторяя
парсинг JSON, обработку ошибок, формирование заголовков.

**Где в IsterApp**: `ApiService` адаптирует `Dio` для приложения,
Pydantic-схемы адаптируют JSON для бизнес-логики в backend.

---

### Facade -- фасад

**Проблема**: подсистема содержит десятки классов и сотни методов.
Клиенту нужен простой интерфейс для типичных операций, без необходимости
разбираться во внутренностях.

**Аналогия**: пульт "умного дома". Одна кнопка "Доброе утро" запускает
цепочку: включить свет, открыть шторы, включить кофемашину, поставить
музыку. Вы не нажимаете 4 пульта по очереди -- фасад скрывает сложность.

```
  Без фасада:                      С фасадом:

  Пользователь:                    Пользователь:
  1. light.turnOn()                1. smartHome.goodMorning()
  2. curtains.open()                     |
  3. coffee.brew("espresso")             +-- light.turnOn()
  4. music.play("jazz")                  +-- curtains.open()
                                         +-- coffee.brew("espresso")
  4 действия, нужно знать               +-- music.play("jazz")
  про каждый компонент
                                   1 действие, простой интерфейс
```

**Пример в Python (Backend IsterApp)**:

```python
# backend/app/services/intake_service.py

class IntakeService:
    """ФАСАД для операции 'записать приём лекарства'.
    Скрывает сложность координации нескольких подсистем."""

    def __init__(self, db: Session):
        self.db = db
        self.medication_service = MedicationService(db)
        self.schedule_service = ScheduleService(db)
        self.notification_service = NotificationService()

    def record_intake(self, user_id: int, medication_id: int) -> IntakeLog:
        """Одно действие снаружи -- много шагов внутри."""

        # Шаг 1: проверить, что лекарство существует и принадлежит юзеру
        medication = self.medication_service.get_user_medication(
            user_id, medication_id
        )
        if not medication:
            raise HTTPException(404, "Лекарство не найдено")

        # Шаг 2: записать факт приёма
        intake = IntakeLog(
            user_id=user_id,
            medication_id=medication_id,
            taken_at=datetime.utcnow(),
        )
        self.db.add(intake)

        # Шаг 3: обновить расписание (отметить, что приём выполнен)
        self.schedule_service.mark_completed(medication_id)

        # Шаг 4: запланировать следующее уведомление
        next_schedule = self.schedule_service.get_next(medication_id)
        if next_schedule:
            self.notification_service.schedule_reminder(
                user_id, medication, next_schedule
            )

        self.db.commit()
        return intake
```

Роутер вызывает один метод `record_intake()`, а фасад координирует
четыре подсистемы. Роутер не знает про уведомления, расписания,
проверки -- он просто просит "запиши приём".

**Где в IsterApp**: `IntakeService` как фасад для записи приёма,
`ApiService` во Flutter как фасад для всех API-вызовов.

---

## Поведенческие паттерны

### Observer -- наблюдатель

**Проблема**: когда данные изменяются в одном месте, нужно обновить
несколько других мест (экранов, виджетов, компонентов). Если каждый
компонент сам проверяет "а не изменились ли данные?" -- это неэффективно
и ненадёжно.

**Аналогия**: подписка на YouTube-канал. Вы подписались -- и каждый раз,
когда выходит новое видео, вы получаете уведомление. Вам не нужно каждый
день заходить на канал и проверять "а не вышло ли что-то новое?".

```
  Без Observer:                     С Observer:

  Виджет A: "Данные изменились?"    Хранилище: "Данные изменились!"
  Виджет B: "Данные изменились?"         |
  Виджет C: "Данные изменились?"         +---> Виджет A: "Обновляюсь!"
  (постоянно спрашивают)                 +---> Виджет B: "Обновляюсь!"
                                         +---> Виджет C: "Обновляюсь!"
  Неэффективно, можно                   (получают уведомление)
  пропустить изменения
                                    Эффективно, мгновенно
```

**Пример в Dart (Flutter IsterApp)** -- Riverpod watch:

```dart
// Riverpod -- реализация паттерна Observer

// Это "канал" (Subject) -- источник данных
final medicationsProvider = StateNotifierProvider<
    MedicationsNotifier, AsyncValue<List<Medication>>>((ref) {
  return MedicationsNotifier(ref.read(apiServiceProvider));
});

class MedicationsNotifier extends StateNotifier<AsyncValue<List<Medication>>> {
  final ApiService _api;

  MedicationsNotifier(this._api) : super(const AsyncValue.loading());

  Future<void> load() async {
    state = const AsyncValue.loading();
    try {
      final list = await _api.getMedications();
      state = AsyncValue.data(list);  // <-- УВЕДОМЛЕНИЕ всем подписчикам!
    } catch (e, s) {
      state = AsyncValue.error(e, s);
    }
  }

  Future<void> add(MedicationCreate data) async {
    await _api.createMedication(data);
    await load();  // Перезагрузка данных --> уведомление подписчиков
  }
}


// Это "подписчик" (Observer) -- реагирует на изменения
class MedicationsScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // ref.watch -- ПОДПИСКА на изменения
    // Когда state в medicationsProvider изменится,
    // этот виджет автоматически перестроится
    final medications = ref.watch(medicationsProvider);

    return medications.when(
      loading: () => Center(child: CircularProgressIndicator()),
      error: (e, _) => Center(child: Text('Ошибка: $e')),
      data: (list) => ListView.builder(
        itemCount: list.length,
        itemBuilder: (_, i) => MedicationTile(medication: list[i]),
      ),
    );
  }
}


// Другой "подписчик" -- счётчик на Dashboard
class DashboardScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Тот же источник данных, другая подписка
    final medications = ref.watch(medicationsProvider);

    return medications.when(
      loading: () => Text('...'),
      error: (_, __) => Text('?'),
      data: (list) => Text('Лекарств: ${list.length}'),
    );
  }
}
```

Когда пользователь добавляет лекарство, `MedicationsNotifier` обновляет
`state`. Оба экрана -- `MedicationsScreen` и `DashboardScreen` -- автоматически
перестраиваются. Никто никого не "дёргает" -- Observer делает это сам.

**Где в IsterApp**: `ref.watch()` в каждом ConsumerWidget -- это Observer.
В backend: WebSocket-соединения для реального времени (будущая фича).

---

### Strategy -- стратегия

**Проблема**: есть несколько способов выполнить одну задачу, и нужно
переключаться между ними. Например: синхронизация данных может быть
"сначала кэш" (для скорости) или "сначала сеть" (для актуальности).

**Аналогия**: маршрут до работы. Можно ехать на машине (быстро, но пробки),
на метро (стабильно, но долго), на велосипеде (полезно, но зависит от погоды).
Цель одна -- добраться до работы. Способ -- разный.

```
  +------------------+
  | Навигатор        |
  | (использует      |
  |  стратегию)      |      +-- [На машине]    -- быстро
  +--------+---------+      |
           |                +-- [На метро]     -- стабильно
           +--> Стратегия --+
                            +-- [На велосипеде] -- полезно
```

**Пример в Dart (Flutter IsterApp)** -- стратегии синхронизации:

```dart
// Абстракция стратегии
abstract class SyncStrategy {
  Future<List<Medication>> getMedications();
}


// Стратегия 1: сначала кэш (для быстрого старта)
class CacheFirstStrategy implements SyncStrategy {
  final LocalRepository _local;
  final ApiService _api;

  CacheFirstStrategy(this._local, this._api);

  @override
  Future<List<Medication>> getMedications() async {
    // Сначала берём из кэша -- мгновенно
    final cached = await _local.getMedications();
    if (cached.isNotEmpty) {
      // Параллельно обновляем из сети (но не ждём)
      _api.getMedications().then((fresh) => _local.saveAll(fresh));
      return cached;
    }
    // Кэш пуст -- идём в сеть
    final fresh = await _api.getMedications();
    await _local.saveAll(fresh);
    return fresh;
  }
}


// Стратегия 2: сначала сеть (для актуальности)
class NetworkFirstStrategy implements SyncStrategy {
  final LocalRepository _local;
  final ApiService _api;

  NetworkFirstStrategy(this._local, this._api);

  @override
  Future<List<Medication>> getMedications() async {
    try {
      // Сначала идём в сеть -- актуальные данные
      final fresh = await _api.getMedications();
      await _local.saveAll(fresh);  // Обновляем кэш
      return fresh;
    } catch (e) {
      // Сеть недоступна -- fallback на кэш
      return _local.getMedications();
    }
  }
}


// Стратегия 3: только офлайн
class OfflineOnlyStrategy implements SyncStrategy {
  final LocalRepository _local;

  OfflineOnlyStrategy(this._local);

  @override
  Future<List<Medication>> getMedications() async {
    return _local.getMedications();
  }
}


// Использование: Provider выбирает стратегию
final syncStrategyProvider = Provider<SyncStrategy>((ref) {
  final connectivity = ref.watch(connectivityProvider);
  final local = ref.read(localRepositoryProvider);
  final api = ref.read(apiServiceProvider);

  if (connectivity == ConnectivityStatus.offline) {
    return OfflineOnlyStrategy(local);
  }
  // По умолчанию -- cache-first для скорости
  return CacheFirstStrategy(local, api);
});
```

**Где в IsterApp**: стратегии синхронизации (cache-first vs network-first),
стратегии сортировки списка лекарств.

---

### State -- состояние

**Проблема**: объект ведёт себя по-разному в зависимости от состояния.
Если использовать if/else для каждого состояния -- код превращается
в лапшу.

**Аналогия**: светофор. В состоянии "красный" -- машины стоят. В состоянии
"зелёный" -- едут. Поведение **полностью меняется** в зависимости от
состояния, но сам объект (светофор) остаётся прежним.

**Пример в Dart (Flutter IsterApp)** -- AsyncValue:

```dart
// AsyncValue из Riverpod -- паттерн State в чистом виде
// Три состояния, три варианта поведения UI

final medicationsProvider = FutureProvider<List<Medication>>((ref) async {
  final api = ref.read(apiServiceProvider);
  return api.getMedications();
});

class MedicationsScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final state = ref.watch(medicationsProvider);

    // Каждое состояние -- своё поведение UI
    return state.when(
      // Состояние LOADING: показываем индикатор
      loading: () => Scaffold(
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              CircularProgressIndicator(),
              SizedBox(height: 16),
              Text('Загрузка лекарств...'),
            ],
          ),
        ),
      ),

      // Состояние ERROR: показываем ошибку и кнопку "повторить"
      error: (error, stack) => Scaffold(
        body: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Icon(Icons.error_outline, size: 64, color: Colors.red),
              SizedBox(height: 16),
              Text('Ошибка: $error'),
              ElevatedButton(
                onPressed: () => ref.refresh(medicationsProvider),
                child: Text('Повторить'),
              ),
            ],
          ),
        ),
      ),

      // Состояние DATA: показываем список
      data: (medications) => Scaffold(
        body: medications.isEmpty
            ? Center(child: Text('Пока нет лекарств'))
            : ListView.builder(
                itemCount: medications.length,
                itemBuilder: (_, i) => MedicationTile(
                  medication: medications[i],
                ),
              ),
      ),
    );
  }
}
```

**Где в IsterApp**: `AsyncValue` (loading/data/error) повсюду во Flutter,
состояния авторизации (authenticated/unauthenticated/loading) в AuthNotifier.

---

### Command -- команда

**Проблема**: нужно ставить операции в очередь, откладывать выполнение
или повторять при ошибке. Особенно актуально для офлайн-режима: пользователь
выполняет действия без сети, а они должны "доехать" до сервера при
восстановлении соединения.

**Аналогия**: список дел (todo-list). Вы записываете задачи: "купить
молоко", "позвонить маме", "оплатить счёт". Потом выполняете их по
очереди, когда есть возможность. Задача не исчезает, пока не выполнена.

```
  ОФЛАЙН:                          ОНЛАЙН:

  Пользователь:                    Очередь команд:
  1. Добавил лекарство             1. CreateMedication("Витамин D")
  2. Записал приём                 2. RecordIntake(med_id=5)
  3. Удалил лекарство              3. DeleteMedication(med_id=3)
                                        |
  Сохранено в ОЧЕРЕДИ                   v
  (локально)                       Отправляем на сервер по очереди
                                   при восстановлении сети
```

**Пример в Dart (Flutter IsterApp)**:

```dart
// Базовый класс команды
abstract class SyncCommand {
  String get type;
  Map<String, dynamic> toJson();
  Future<void> execute(ApiService api);
}


// Конкретная команда: создать лекарство
class CreateMedicationCommand extends SyncCommand {
  final String name;
  final String? dosage;

  CreateMedicationCommand({required this.name, this.dosage});

  @override
  String get type => 'create_medication';

  @override
  Map<String, dynamic> toJson() => {'name': name, 'dosage': dosage};

  @override
  Future<void> execute(ApiService api) async {
    await api.createMedication(MedicationCreate(name: name, dosage: dosage));
  }
}


// Конкретная команда: записать приём
class RecordIntakeCommand extends SyncCommand {
  final int medicationId;
  final DateTime takenAt;

  RecordIntakeCommand({required this.medicationId, required this.takenAt});

  @override
  String get type => 'record_intake';

  @override
  Map<String, dynamic> toJson() => {
    'medication_id': medicationId,
    'taken_at': takenAt.toIso8601String(),
  };

  @override
  Future<void> execute(ApiService api) async {
    await api.recordIntake(medicationId, takenAt);
  }
}


// Очередь команд (Command Queue)
class SyncQueue {
  final List<SyncCommand> _pending = [];
  final LocalStorage _storage;

  SyncQueue(this._storage);

  void add(SyncCommand command) {
    _pending.add(command);
    _storage.savePendingCommands(_pending);  // Сохраняем на случай закрытия
  }

  Future<void> processAll(ApiService api) async {
    while (_pending.isNotEmpty) {
      final command = _pending.first;
      try {
        await command.execute(api);
        _pending.removeAt(0);
        _storage.savePendingCommands(_pending);
      } catch (e) {
        break;  // Если ошибка -- остановить, попробовать позже
      }
    }
  }
}
```

**Где в IsterApp**: очередь офлайн-операций для синхронизации с сервером
при восстановлении интернета (планируемая фича).

---

## Частые ошибки

### Ошибка 1: паттерны ради паттернов

```python
# ПЛОХО: зачем Singleton для простого словаря?
class ConfigSingleton:
    _instance = None

    def __new__(cls):
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

    def get(self, key):
        return self._data.get(key)

# ХОРОШО: просто словарь. Не нужен Singleton для конфига.
config = {"db_url": "...", "secret_key": "..."}
```

Применяйте паттерн, когда есть **реальная проблема**, а не "потому что
это красиво" или "потому что мы проходили это на собеседовании".

### Ошибка 2: неправильный выбор паттерна

```python
# ПЛОХО: Observer для одноразового действия
class ButtonClickObserver:
    def __init__(self):
        self.observers = []

    def subscribe(self, callback):
        self.observers.append(callback)

    def click(self):
        for obs in self.observers:
            obs()

# Это ПЕРЕБОР! Для одноразового действия достаточно обычного callback.
# Observer нужен, когда МНОГО подписчиков получают РЕГУЛЯРНЫЕ обновления.
```

### Ошибка 3: смешение паттернов

```dart
// ПЛОХО: Repository, который ещё и кэширует, и логирует, и уведомляет
class MedicationRepository {
  Future<List<Medication>> getAll() async {
    log('Getting medications...');           // Логирование -- не дело Repository
    final cached = await _cache.get('meds'); // Кэширование -- отдельный паттерн
    if (cached != null) return cached;
    final data = await _api.get('/meds');
    _cache.set('meds', data);
    _analytics.track('medications_loaded');   // Аналитика -- тоже не сюда
    return data;
  }
}

// ХОРОШО: каждый паттерн -- своя ответственность
// Repository -- только доступ к данным
// CachingDecorator -- кэширование (паттерн Decorator)
// Logger -- логирование (отдельный сервис)
```

---

## Практика

### Задание 1: Определите паттерн

Какой паттерн используется в каждом фрагменте?

```dart
// Фрагмент A
class Medication {
  factory Medication.fromJson(Map<String, dynamic> json) {
    return Medication(id: json['id'], name: json['name']);
  }
}
```

```python
# Фрагмент B
engine = create_engine("postgresql://localhost/db")
# Используется везде: engine.execute(...)
```

```dart
// Фрагмент C
final state = ref.watch(medicationsProvider);
state.when(
  loading: () => CircularProgressIndicator(),
  data: (list) => MedicationsList(list),
  error: (e, _) => ErrorWidget(e),
);
```

```dart
// Фрагмент D
class ApiService {
  final Dio _dio;
  Future<List<Medication>> getMedications() async {
    final response = await _dio.get('/api/medications');
    return (response.data as List).map((j) => Medication.fromJson(j)).toList();
  }
}
```

<details>
<summary>Ответы</summary>

- Фрагмент A: **Factory Method** -- фабричный метод `fromJson` создаёт объект
- Фрагмент B: **Singleton** -- один engine на всё приложение
- Фрагмент C: **State** (+ **Observer**) -- три состояния, `watch` = подписка
- Фрагмент D: **Adapter** (+ **Facade**) -- адаптирует Dio для приложения
</details>

### Задание 2: Реализуйте Strategy

Напишите две стратегии сортировки лекарств: по имени и по дате создания.

```dart
// Ваша задача: создать абстракцию SortStrategy и две реализации
// SortByName и SortByDate

abstract class SortStrategy {
  List<Medication> sort(List<Medication> medications);
}

// ... ваш код здесь
```

<details>
<summary>Решение</summary>

```dart
class SortByName implements SortStrategy {
  @override
  List<Medication> sort(List<Medication> medications) {
    return List.from(medications)
      ..sort((a, b) => a.name.compareTo(b.name));
  }
}

class SortByDate implements SortStrategy {
  @override
  List<Medication> sort(List<Medication> medications) {
    return List.from(medications)
      ..sort((a, b) => b.createdAt.compareTo(a.createdAt));
  }
}
```
</details>

### Задание 3: Найдите ошибку

Что не так с этим "Singleton"?

```dart
class DatabaseService {
  static DatabaseService? _instance;
  late final Database _db;

  DatabaseService._() {
    _db = Database();  // Тяжёлая инициализация
  }

  static DatabaseService get instance {
    _instance ??= DatabaseService._();
    return _instance!;
  }

  // Проблема: что если вызвать из двух isolate одновременно?
}
```

<details>
<summary>Ответ</summary>

В многопоточной среде (или при использовании isolates) два потока могут
одновременно проверить `_instance == null`, и оба создадут экземпляр.
В Dart с одним isolate это не проблема, но в Python или Java нужна
синхронизация (lock). Для Flutter лучше использовать Provider, который
гарантирует единственный экземпляр.
</details>

---

## Что дальше

Теперь, когда вы знаете основные паттерны, следующие шаги:

1. **Структура проекта** (следующая глава) -- как физически организовать
   файлы и папки, чтобы паттерны были "видны" в структуре каталогов.

2. **Применение на практике** -- начните замечать паттерны в существующем
   коде IsterApp. Каждый `fromJson` -- Factory. Каждый `ref.watch` -- Observer.
   Каждый Provider -- часть Singleton + Observer.

3. **Комбинирование паттернов** -- в реальных проектах паттерны
   комбинируются. Repository + Strategy = разные стратегии доступа
   к данным. Observer + State = реактивный UI.

Главное правило: **паттерн -- это решение проблемы**. Если проблемы нет --
паттерн не нужен. Не превращайте код в "музей паттернов", где каждый класс
обёрнут в три абстракции. Используйте паттерны, когда они **упрощают**
код, а не усложняют.
