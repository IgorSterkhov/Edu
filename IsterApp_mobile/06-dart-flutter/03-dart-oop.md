# Объектно-ориентированное программирование в Dart

## Что вы узнаете

- Что такое ООП и почему оно лежит в основе Flutter
- Классы и объекты -- чертёж и здание
- Конструкторы: обычный, именованный, factory
- Инкапсуляция: приватные поля через _underscore
- Геттеры и сеттеры -- контролируемый доступ к данным
- Наследование (extends) -- создание иерархий классов
- Абстрактные классы и интерфейсы (abstract, implements)
- Миксины (mixin, with) -- "множественное наследование"
- Extension methods -- расширение существующих классов без их изменения
- Generics (<T>) -- обобщённые типы для универсального кода
- Sealed classes (Dart 3) -- исчерпывающие иерархии
- Pattern matching (Dart 3) -- мощная деконструкция данных
- Как ООП используется в IsterApp: модели, провайдеры, сервисы

---

## Простыми словами

### Аналогия: чертёж (класс) и здание (объект)

Представьте, что вы архитектор. Вы нарисовали **чертёж** дома: 3 этажа,
5 комнат, 2 санузла, балкон. По этому одному чертежу можно построить
**сколько угодно домов** -- они будут одинаковой планировки, но каждый
будет отдельным зданием по своему адресу.

```
  ЧЕРТЁЖ (КЛАСС)                ЗДАНИЯ (ОБЪЕКТЫ)
  +------------------+          +------------------+
  | class House       |   --->  | House дом1       |
  |                  |   |      | адрес: Ленина 1  |
  | Свойства:        |   |      | цвет: белый      |
  |   - адрес        |   |      +------------------+
  |   - цвет         |   |
  |   - этажность    |   --->  +------------------+
  |                  |   |      | House дом2       |
  | Методы:          |   |      | адрес: Мира 5    |
  |   - открытьДверь |   |      | цвет: синий      |
  |   - включитьСвет |   |      +------------------+
  +------------------+   |
                         --->  +------------------+
                                | House дом3       |
                                | адрес: Пушкина 3 |
                                | цвет: красный    |
                                +------------------+
```

- **Класс** -- это чертёж (шаблон). Описывает, какие данные и поведение
  будут у объектов.
- **Объект** (экземпляр) -- это конкретная "постройка" по чертежу.
  У каждого объекта свои данные, но общее поведение.
- **Свойства** (поля) -- данные объекта (адрес, цвет).
- **Методы** -- действия, которые объект умеет выполнять (открыть дверь).

### Почему ООП важно для Flutter

В Flutter **всё** -- это объекты. Каждый виджет -- объект. Каждая тема --
объект. Каждый цвет, каждое событие, каждая анимация -- объект. Без
понимания ООП невозможно писать Flutter-приложения.

---

## Классы и объекты

### Базовый класс

```dart
// Объявление класса
class Medication {
  // Поля (свойства)
  String name;
  String dosage;
  bool isActive;

  // Конструктор
  Medication(this.name, this.dosage, this.isActive);

  // Метод
  String describe() {
    return '$name ($dosage) - ${isActive ? "активен" : "неактивен"}';
  }
}

void main() {
  // Создание объектов (экземпляров)
  var vitaminD = Medication('Витамин D', '1000 МЕ', true);
  var omega3 = Medication('Омега-3', '500 мг', true);

  print(vitaminD.describe()); // Витамин D (1000 МЕ) - активен
  print(omega3.name);         // Омега-3

  // Изменение свойств
  vitaminD.isActive = false;
  print(vitaminD.describe()); // Витамин D (1000 МЕ) - неактивен
}
```

### Неизменяемые классы (immutable)

В Flutter и Dart приветствуется паттерн **неизменяемых объектов** --
все поля final, объект нельзя изменить после создания.

```dart
class Medication {
  final int id;           // final -- нельзя изменить после создания
  final String name;
  final String? dosage;   // ? -- может быть null
  final bool isActive;

  // const конструктор -- объект можно создать как компайл-тайм константу
  const Medication({
    required this.id,
    required this.name,
    this.dosage,
    required this.isActive,
  });

  // Вместо изменения -- создаём копию с изменёнными полями
  Medication copyWith({
    int? id,
    String? name,
    String? dosage,
    bool? isActive,
  }) {
    return Medication(
      id: id ?? this.id,
      name: name ?? this.name,
      dosage: dosage ?? this.dosage,
      isActive: isActive ?? this.isActive,
    );
  }
}

void main() {
  const med = Medication(id: 1, name: 'Витамин D', isActive: true);

  // med.name = 'Другое';  // ОШИБКА! final поле

  // Создаём копию с изменениями
  final deactivated = med.copyWith(isActive: false);
  print(deactivated.isActive); // false
  print(med.isActive);         // true (оригинал не изменился!)
}
```

---

## Конструкторы

### Обычный конструктор

```dart
class User {
  final String email;
  final String password;

  // Полная форма
  User(String email, String password)
      : this.email = email,
        this.password = password;

  // Сокращённая форма (this.параметр) -- идиоматический Dart
  // User(this.email, this.password);
}
```

### Именованные конструкторы

```dart
class Medication {
  final String name;
  final String type;
  final String? dosage;

  // Основной конструктор
  Medication({
    required this.name,
    required this.type,
    this.dosage,
  });

  // Именованный конструктор -- для создания лекарства
  Medication.medicine(String name, {String? dosage})
      : this.name = name,
        this.type = 'medicine',
        this.dosage = dosage;

  // Именованный конструктор -- для создания витамина
  Medication.vitamin(String name, {String? dosage})
      : this.name = name,
        this.type = 'vitamin',
        this.dosage = dosage;

  // Именованный конструктор -- для создания БАДа
  Medication.supplement(String name, {String? dosage})
      : this.name = name,
        this.type = 'supplement',
        this.dosage = dosage;
}

void main() {
  var med1 = Medication(name: 'Аспирин', type: 'medicine');
  var med2 = Medication.vitamin('Витамин D', dosage: '1000 МЕ');
  var med3 = Medication.supplement('Омега-3');
}
```

### Factory конструктор

Factory конструктор **не обязан** создавать новый объект. Он может:
- Вернуть существующий объект (кэширование)
- Вернуть объект подкласса
- Преобразовать данные перед созданием

```dart
class Medication {
  final int id;
  final String name;
  final MedicationType type;
  final String? dosage;

  const Medication({
    required this.id,
    required this.name,
    required this.type,
    this.dosage,
  });

  // Factory конструктор для создания из JSON
  // Не просто передаёт параметры, а ПРЕОБРАЗУЕТ данные
  factory Medication.fromJson(Map<String, dynamic> json) {
    return Medication(
      id: json['id'] as int,
      name: json['name'] as String,
      type: MedicationType.values.firstWhere(
        (t) => t.name == json['type'],
        orElse: () => MedicationType.medicine, // Значение по умолчанию
      ),
      dosage: json['dosage'] as String?,
    );
  }
}
```

```
  Обычный конструктор:
  new Medication(...)  -->  [Новый объект] (ВСЕГДА новый)

  Factory конструктор:
  Medication.fromJson(...)  -->  [Объект] (может быть новый,
                                          может быть существующий,
                                          может быть подкласс)
```

---

## Инкапсуляция: приватные поля (_underscore)

В Dart приватность определяется на уровне **библиотеки** (файла).
Поле или метод, начинающийся с `_`, доступен только внутри того же файла.

```dart
class StorageService {
  // Приватные константы -- доступны только внутри этого файла
  static const _accessTokenKey = 'access_token';
  static const _refreshTokenKey = 'refresh_token';

  // Приватное поле
  final FlutterSecureStorage _storage;

  StorageService() : _storage = const FlutterSecureStorage();

  // Публичный метод -- доступен отовсюду
  Future<void> saveTokens({
    required String accessToken,
    required String refreshToken,
  }) async {
    // Используем приватное поле _storage
    await _storage.write(key: _accessTokenKey, value: accessToken);
    await _storage.write(key: _refreshTokenKey, value: refreshToken);
  }

  // Публичный метод
  Future<String?> getAccessToken() async {
    return _storage.read(key: _accessTokenKey);
  }
}

// В другом файле:
// var service = StorageService();
// service.saveTokens(...);          // OK -- публичный метод
// service._storage;                 // ОШИБКА -- приватное поле!
// service._accessTokenKey;          // ОШИБКА -- приватная константа!
```

---

## Геттеры и сеттеры

Геттеры и сеттеры позволяют контролировать доступ к данным и
добавлять логику при чтении/записи.

```dart
class Schedule {
  final int id;
  final List<int> daysOfWeek;
  final String time;
  final bool isActive;

  const Schedule({
    required this.id,
    required this.daysOfWeek,
    required this.time,
    required this.isActive,
  });

  // Геттер -- вычисляемое свойство (не хранится, вычисляется каждый раз)
  String get daysDisplayText {
    if (daysOfWeek.length == 7) return 'Каждый день';

    const dayNames = ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс'];
    return daysOfWeek.map((d) => dayNames[d]).join(', ');
  }

  // Ещё один геттер
  bool get isDaily => daysOfWeek.length == 7;

  // Геттер со стрелочной функцией
  bool get isWeekdaysOnly =>
      daysOfWeek.length == 5 &&
      daysOfWeek.every((d) => d < 5);
}

void main() {
  final schedule = Schedule(
    id: 1,
    daysOfWeek: [0, 1, 2, 3, 4],
    time: '08:00',
    isActive: true,
  );

  // Геттеры вызываются как обычные свойства (без скобок!)
  print(schedule.daysDisplayText); // 'Пн, Вт, Ср, Чт, Пт'
  print(schedule.isDaily);         // false
  print(schedule.isWeekdaysOnly);  // true
}
```

### Сеттер с валидацией

```dart
class MedicationDraft {
  String _name = '';
  String? _dosage;

  // Геттер
  String get name => _name;

  // Сеттер с валидацией
  set name(String value) {
    if (value.trim().isEmpty) {
      throw ArgumentError('Название не может быть пустым');
    }
    _name = value.trim();
  }

  String? get dosage => _dosage;

  set dosage(String? value) {
    _dosage = value?.trim().isEmpty == true ? null : value?.trim();
  }
}
```

---

## Наследование (extends)

Наследование позволяет создавать новый класс на основе существующего,
добавляя или переопределяя функциональность.

```dart
// Базовый (родительский) класс
class Notification {
  final String title;
  final String body;
  final DateTime scheduledAt;

  const Notification({
    required this.title,
    required this.body,
    required this.scheduledAt,
  });

  void send() {
    print('[$title] $body');
  }
}

// Дочерний класс -- наследует от Notification
class MedicationNotification extends Notification {
  final String medicationName;
  final String dosage;

  const MedicationNotification({
    required this.medicationName,
    required this.dosage,
    required super.scheduledAt, // super -- передаём в родительский класс
  }) : super(
          title: 'Время приёма',
          body: 'Пора принять $medicationName ($dosage)',
        );

  // Переопределяем метод родителя
  @override
  void send() {
    print('[ЛЕКАРСТВО] $medicationName: $dosage в ${scheduledAt.hour}:${scheduledAt.minute}');
  }
}

// Ещё один дочерний класс
class ReminderNotification extends Notification {
  final int minutesBefore;

  const ReminderNotification({
    required String medicationName,
    required this.minutesBefore,
    required super.scheduledAt,
  }) : super(
          title: 'Напоминание',
          body: '$medicationName через $minutesBefore минут',
        );
}

void main() {
  var notifications = <Notification>[
    MedicationNotification(
      medicationName: 'Витамин D',
      dosage: '1000 МЕ',
      scheduledAt: DateTime.now(),
    ),
    ReminderNotification(
      medicationName: 'Омега-3',
      minutesBefore: 15,
      scheduledAt: DateTime.now(),
    ),
  ];

  // Полиморфизм: один метод -- разное поведение
  for (var n in notifications) {
    n.send(); // Вызовется переопределённый метод у каждого
  }
}
```

```
  Notification (базовый)
       |
       +--- MedicationNotification (наследник)
       |
       +--- ReminderNotification (наследник)

  Каждый наследник:
  - Получает все поля и методы родителя
  - Может добавить свои поля и методы
  - Может переопределить (@override) методы родителя
```

---

## Абстрактные классы и интерфейсы

### Абстрактный класс

Абстрактный класс **нельзя** создать напрямую (нельзя написать
`new AbstractClass()`). Он задаёт "контракт" -- какие методы
ОБЯЗАНЫ реализовать наследники.

```dart
// abstract -- нельзя создать экземпляр
abstract class DataSource {
  // Абстрактный метод -- без реализации, только сигнатура
  Future<List<Medication>> getMedications();
  Future<void> saveMedication(Medication med);
  Future<void> deleteMedication(int id);

  // Обычный метод -- с реализацией (наследники получают бесплатно)
  Future<Medication?> findById(int id) async {
    final meds = await getMedications();
    return meds.where((m) => m.id == id).firstOrNull;
  }
}

// Реализация для API
class ApiDataSource extends DataSource {
  final ApiService _api;

  ApiDataSource(this._api);

  @override
  Future<List<Medication>> getMedications() => _api.getMedications();

  @override
  Future<void> saveMedication(Medication med) => _api.createMedication(
    MedicationCreate(name: med.name, type: med.type),
  );

  @override
  Future<void> deleteMedication(int id) => _api.deleteMedication(id);
}

// Реализация для локальной БД
class LocalDataSource extends DataSource {
  final Database _db;

  LocalDataSource(this._db);

  @override
  Future<List<Medication>> getMedications() async {
    return _db.select(_db.medications).get();
  }

  @override
  Future<void> saveMedication(Medication med) async {
    await _db.into(_db.medications).insert(med.toCompanion());
  }

  @override
  Future<void> deleteMedication(int id) async {
    await (_db.delete(_db.medications)..where((m) => m.id.equals(id))).go();
  }
}
```

### Интерфейсы (implements)

В Dart **каждый класс** автоматически является интерфейсом.
`implements` означает: "я обещаю реализовать ВСЕ методы этого класса".

```dart
// Класс как интерфейс
class Serializable {
  Map<String, dynamic> toJson() => {};
}

class Identifiable {
  int get id => 0;
}

// implements -- реализуем ВСЕ методы ОБОИХ интерфейсов
class Medication implements Serializable, Identifiable {
  @override
  final int id;
  final String name;

  Medication({required this.id, required this.name});

  @override
  Map<String, dynamic> toJson() => {'id': id, 'name': name};
}
```

### Разница extends vs implements

```
  extends (наследование):
  - Наследуем реализацию (код) от родителя
  - Можно переопределять отдельные методы
  - Только ОДИН родитель

  implements (интерфейс):
  - Обязаны реализовать ВСЕ методы заново
  - Не наследуем никакой код
  - Можно реализовать НЕСКОЛЬКО интерфейсов
```

---

## Миксины (mixin, with)

Миксин -- способ **добавить функциональность** в класс без наследования.
Dart не поддерживает множественное наследование, но миксины решают ту же
задачу безопаснее.

```dart
// Миксин -- набор методов, который можно "подмешать" в любой класс
mixin Loggable {
  void log(String message) {
    print('[LOG ${DateTime.now()}] $message');
  }
}

mixin Cacheable {
  final Map<String, dynamic> _cache = {};

  void cacheData(String key, dynamic value) {
    _cache[key] = value;
  }

  dynamic getCached(String key) => _cache[key];

  void clearCache() => _cache.clear();
}

mixin Validatable {
  bool validateEmail(String email) {
    return email.contains('@') && email.contains('.');
  }

  bool validatePassword(String password) {
    return password.length >= 6;
  }
}

// Используем миксины через with
class AuthService with Loggable, Validatable {
  Future<void> login(String email, String password) async {
    // Метод из Loggable
    log('Попытка входа: $email');

    // Метод из Validatable
    if (!validateEmail(email)) {
      throw Exception('Некорректный email');
    }
    if (!validatePassword(password)) {
      throw Exception('Пароль слишком короткий');
    }

    log('Вход успешен: $email');
  }
}

class MedicationRepository with Loggable, Cacheable {
  Future<List<Medication>> getMedications() async {
    // Метод из Cacheable
    final cached = getCached('medications');
    if (cached != null) {
      log('Данные из кэша'); // Метод из Loggable
      return cached as List<Medication>;
    }

    log('Загрузка с сервера');
    final meds = await _fetchFromApi();
    cacheData('medications', meds);
    return meds;
  }
}
```

```
  +----------+     +----------+     +------------+
  | Loggable |     | Cacheable|     | Validatable|
  | mixin    |     | mixin    |     | mixin      |
  +----+-----+     +----+-----+     +-----+------+
       |                |                  |
       +---with---+     +---with---+       +---with---+
                  |                |                   |
            +-----+-----+  +------+------+  +---------+
            |AuthService |  |MedicationRepo| |AuthService|
            +-----------+  +-------------+  +-----------+
```

### mixin on -- ограничение, к кому можно подмешать

```dart
// Этот миксин можно подмешать ТОЛЬКО к StatefulWidget'ам
mixin AutoDisposeMixin on State {
  final List<StreamSubscription> _subscriptions = [];

  void addSubscription(StreamSubscription sub) {
    _subscriptions.add(sub);
  }

  @override
  void dispose() {
    for (var sub in _subscriptions) {
      sub.cancel();
    }
    super.dispose();
  }
}
```

---

## Extension methods

Extension methods позволяют добавлять методы к **существующим** классам,
не изменяя их исходный код.

```dart
// Расширяем String
extension StringExtensions on String {
  // Проверка email
  bool get isValidEmail => contains('@') && contains('.');

  // Первая буква заглавная
  String get capitalize {
    if (isEmpty) return this;
    return '${this[0].toUpperCase()}${substring(1)}';
  }

  // Обрезать до N символов с многоточием
  String truncate(int maxLength) {
    if (length <= maxLength) return this;
    return '${substring(0, maxLength)}...';
  }
}

// Расширяем DateTime
extension DateTimeExtensions on DateTime {
  // "Сегодня", "Вчера" или дата
  String get relativeDay {
    final now = DateTime.now();
    final today = DateTime(now.year, now.month, now.day);
    final date = DateTime(year, month, day);

    if (date == today) return 'Сегодня';
    if (date == today.subtract(const Duration(days: 1))) return 'Вчера';
    return '$day.$month.$year';
  }

  // Форматирование времени: 08:30
  String get timeString =>
      '${hour.toString().padLeft(2, '0')}:${minute.toString().padLeft(2, '0')}';
}

// Расширяем List<Medication>
extension MedicationListExtensions on List<Medication> {
  List<Medication> get active => where((m) => m.isActive).toList();
  List<Medication> get vitamins =>
      where((m) => m.type == MedicationType.vitamin).toList();
  int get totalCount => length;
}

void main() {
  // Используем как родные методы!
  print('test@email.com'.isValidEmail);  // true
  print('витамин'.capitalize);            // 'Витамин'
  print('Длинное название препарата'.truncate(10)); // 'Длинное на...'

  print(DateTime.now().relativeDay);     // 'Сегодня'
  print(DateTime.now().timeString);      // '14:30'
}
```

---

## Generics (<T>) -- обобщённые типы

Generics позволяют писать код, который работает с **разными типами**,
сохраняя при этом типобезопасность.

```dart
// Без generics -- нужно писать отдельный класс для каждого типа
class IntBox {
  final int value;
  IntBox(this.value);
}
class StringBox {
  final String value;
  StringBox(this.value);
}

// С generics -- один класс для всех типов!
class Box<T> {
  final T value;
  Box(this.value);
}

void main() {
  var intBox = Box<int>(42);
  var stringBox = Box<String>('Витамин D');
  var medBox = Box<Medication>(Medication(id: 1, name: 'Витамин D'));

  print(intBox.value);      // 42 (тип int)
  print(stringBox.value);   // 'Витамин D' (тип String)
}
```

### Generic-классы в практике

```dart
// Обёртка для результата API-запроса
class ApiResponse<T> {
  final T? data;
  final String? error;
  final bool isSuccess;

  const ApiResponse.success(this.data)
      : error = null,
        isSuccess = true;

  const ApiResponse.failure(this.error)
      : data = null,
        isSuccess = false;
}

// Использование
Future<ApiResponse<List<Medication>>> fetchMedications() async {
  try {
    final meds = await api.getMedications();
    return ApiResponse.success(meds);
  } catch (e) {
    return ApiResponse.failure(e.toString());
  }
}

// Тип конкретизируется при использовании
void main() async {
  final result = await fetchMedications();
  if (result.isSuccess) {
    print('Загружено: ${result.data!.length} препаратов');
  } else {
    print('Ошибка: ${result.error}');
  }
}
```

### Generic-функции

```dart
// Generic-функция -- тип определяется при вызове
T firstOrDefault<T>(List<T> items, T defaultValue) {
  return items.isNotEmpty ? items.first : defaultValue;
}

// Ограничение типа (extends)
// T может быть только num или его потомком (int, double)
T findMax<T extends Comparable<T>>(List<T> items) {
  return items.reduce((a, b) => a.compareTo(b) > 0 ? a : b);
}

void main() {
  var first = firstOrDefault<String>(['Витамин D', 'Омега-3'], 'Нет данных');
  print(first); // 'Витамин D'

  var empty = firstOrDefault<int>([], 0);
  print(empty); // 0

  var max = findMax([3, 1, 4, 1, 5, 9]);
  print(max); // 9
}
```

---

## Sealed classes (Dart 3)

Sealed-класс ограничивает, **кто может его наследовать**. Все наследники
должны быть в том же файле. Это позволяет компилятору проверить, что
вы обработали **все** варианты.

```dart
// sealed -- только в этом файле можно создать наследников
sealed class AuthState {}

class AuthInitial extends AuthState {}

class AuthLoading extends AuthState {}

class AuthAuthenticated extends AuthState {
  final User user;
  AuthAuthenticated(this.user);
}

class AuthError extends AuthState {
  final String message;
  AuthError(this.message);
}

// Компилятор ЗНАЕТ все возможные варианты
// и проверит, что вы обработали каждый
String describeState(AuthState state) {
  return switch (state) {
    AuthInitial()        => 'Начальное состояние',
    AuthLoading()        => 'Загрузка...',
    AuthAuthenticated(user: var u) => 'Вошёл как ${u.email}',
    AuthError(message: var m)      => 'Ошибка: $m',
    // Если забудем один вариант -- компилятор даст ошибку!
  };
}
```

```
  sealed class AuthState
       |
       +-- AuthInitial        (начальное)
       |
       +-- AuthLoading        (загрузка)
       |
       +-- AuthAuthenticated  (авторизован)
       |
       +-- AuthError          (ошибка)

  Компилятор гарантирует:
  switch обработает ВСЕ 4 варианта
```

---

## Pattern matching (Dart 3)

Pattern matching -- мощный инструмент для деконструкции и проверки данных.

### Switch expressions

```dart
// Старый стиль (switch statement)
String getIcon(MedicationType type) {
  switch (type) {
    case MedicationType.medicine:
      return 'pill';
    case MedicationType.supplement:
      return 'leaf';
    case MedicationType.vitamin:
      return 'sun';
  }
}

// Новый стиль (switch expression, Dart 3)
String getIconNew(MedicationType type) => switch (type) {
  MedicationType.medicine   => 'pill',
  MedicationType.supplement => 'leaf',
  MedicationType.vitamin    => 'sun',
};
```

### Деконструкция объектов

```dart
// Деконструкция записей (records)
var (name, dosage) = ('Витамин D', '1000 МЕ');
print(name);   // 'Витамин D'
print(dosage); // '1000 МЕ'

// Деконструкция в switch
void processResponse(Map<String, dynamic> json) {
  switch (json) {
    case {'status': 'success', 'data': List data}:
      print('Успех! Получено ${data.length} элементов');
    case {'status': 'error', 'message': String msg}:
      print('Ошибка: $msg');
    default:
      print('Неизвестный формат ответа');
  }
}
```

### if-case -- условная деконструкция

```dart
void main() {
  var json = {'name': 'Витамин D', 'dosage': '1000 МЕ', 'type': 'vitamin'};

  // if-case: если json соответствует паттерну -- выполнить код
  if (json case {'name': String name, 'type': 'vitamin'}) {
    print('Найден витамин: $name');
  }

  // Guard clause (when)
  if (json case {'name': String name} when name.length > 5) {
    print('Длинное название: $name');
  }
}
```

---

## Пример из IsterApp

### Модель User -- базовый класс с factory и implements

Файл: `mobile/lib/models/user.dart`

```dart
class User {
  final int id;
  final String email;
  final DateTime createdAt;

  // const конструктор с именованными параметрами
  const User({
    required this.id,
    required this.email,
    required this.createdAt,
  });

  // Factory конструктор для десериализации JSON
  factory User.fromJson(Map<String, dynamic> json) {
    return User(
      id: json['id'] as int,
      email: json['email'] as String,
      createdAt: DateTime.parse(json['created_at'] as String),
    );
  }

  // Метод сериализации
  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'email': email,
      'created_at': createdAt.toIso8601String(),
    };
  }
}
```

### _PlaceholderUser -- implements User

Файл: `mobile/lib/features/auth/providers/auth_provider.dart`

```dart
// implements User -- реализуем ВСЕ свойства и методы User
// Это "заглушка" для состояния "пользователь авторизован,
// но мы ещё не загрузили его данные"
class _PlaceholderUser implements User {
  const _PlaceholderUser();

  @override
  int get id => 0;              // Геттер вместо поля

  @override
  String get email => '';       // Геттер вместо поля

  @override
  DateTime get createdAt => DateTime.now();

  @override
  Map<String, dynamic> toJson() => {};
}
```

### AuthNotifier -- extends StateNotifier

```dart
// AuthNotifier НАСЛЕДУЕТ от StateNotifier
// StateNotifier<AsyncValue<User?>> означает:
// - Управляет состоянием типа AsyncValue<User?>
// - AsyncValue -- это sealed class с вариантами: loading, data, error
// - User? -- пользователь или null (не авторизован)
class AuthNotifier extends StateNotifier<AsyncValue<User?>> {
  final Ref _ref;   // Приватное поле для доступа к другим провайдерам

  // Вызываем конструктор родителя (super) с начальным состоянием
  AuthNotifier(this._ref) : super(const AsyncValue.loading()) {
    _checkAuth();
  }

  // Приватный метод -- недоступен снаружи
  Future<void> _checkAuth() async { ... }

  // Публичные методы -- API класса
  Future<void> login(String email, String password) async {
    state = const AsyncValue.loading();        // Меняем состояние
    try {
      final api = _ref.read(apiServiceProvider);
      await api.login(email, password);
      state = const AsyncValue.data(_PlaceholderUser());
    } catch (e, st) {
      state = AsyncValue.error(e, st);         // Ошибка в состоянии
    }
  }

  Future<void> logout() async {
    try {
      final api = _ref.read(apiServiceProvider);
      await api.logout();
    } finally {
      state = const AsyncValue.data(null);     // Всегда сбрасываем
    }
  }
}
```

### Модель Medication с MedicationType enum

```dart
// Enum с геттером -- идиоматический Dart
enum MedicationType {
  medicine,
  supplement,
  vitamin;

  // Геттер displayName -- используется в UI для показа типа
  String get displayName {
    switch (this) {
      case MedicationType.medicine:
        return 'Лекарство';
      case MedicationType.supplement:
        return 'БАД';
      case MedicationType.vitamin:
        return 'Витамин';
    }
  }
}

// В UI (medications_screen.dart):
Text(medication.type.displayName)  // 'Витамин', 'Лекарство' или 'БАД'
```

### Полная карта ООП в IsterApp

```
  models/
  +-- User (class, factory, toJson)
  +-- Medication (class, enum, factory)
  +-- MedicationCreate (class, toJson)
  +-- Schedule (class, factory, getter)
  +-- ScheduleCreate (class, toJson)
  +-- TodayIntake (class, factory)
  +-- IntakeCreate (class, toJson)
  +-- IntakeStatus (enum, getter)
  +-- MedicationType (enum, getter)

  services/
  +-- ApiService (class, private fields, interceptors)
  +-- StorageService (class, encapsulation)

  providers/
  +-- AuthNotifier extends StateNotifier (inheritance)
  +-- _PlaceholderUser implements User (interface)

  screens/
  +-- AuthScreen extends ConsumerStatefulWidget (inheritance)
  +-- DashboardScreen extends ConsumerWidget (inheritance)
  +-- MedicationsScreen extends ConsumerWidget (inheritance)
```

---

## Частые ошибки

### Ошибка 1: Забыть @override

```dart
class Child extends Parent {
  // НЕПРАВИЛЬНО -- метод не помечен @override
  // Если в Parent нет такого метода -- ошибку не заметим
  void doSomething() { }

  // ПРАВИЛЬНО -- @override сообщает: "Я переопределяю метод родителя"
  @override
  void doSomething() { }
}
```

### Ошибка 2: Путать extends и implements

```dart
// extends -- НАСЛЕДУЕМ реализацию, переопределяем по необходимости
class Dog extends Animal {
  @override
  void speak() => print('Гав!'); // Остальные методы наследуются
}

// implements -- ОБЯЗАНЫ реализовать ВСЕ методы
class Robot implements Animal {
  @override
  void speak() => print('Биип!');
  @override
  void eat() => print('Заряжаюсь');   // Нужно реализовать ВСЁ
  @override
  void sleep() => print('Режим сна'); // ВСЁ!
}
```

### Ошибка 3: Мутировать объекты вместо создания копий

```dart
// НЕПРАВИЛЬНО -- изменяем объект на месте (проблемы в UI)
medication.isActive = false; // Если поле не final

// ПРАВИЛЬНО -- создаём новый объект (immutable подход)
final updated = medication.copyWith(isActive: false);
```

### Ошибка 4: Слишком глубокая иерархия наследования

```dart
// ПЛОХО -- 5 уровней наследования, сложно разобраться
class A {}
class B extends A {}
class C extends B {}
class D extends C {}
class E extends D {} // Что наследуется от A? Непонятно!

// ХОРОШО -- плоская структура с миксинами
class E with LoggableMixin, CacheableMixin, ValidatableMixin {}
```

### Ошибка 5: Не использовать factory для fromJson

```dart
// НЕПРАВИЛЬНО -- обычный конструктор не может содержать логику
// Medication(json['id'], json['name']); // Нет обработки ошибок

// ПРАВИЛЬНО -- factory может содержать любую логику
factory Medication.fromJson(Map<String, dynamic> json) {
  return Medication(
    id: json['id'] as int,
    name: json['name'] as String,
    type: MedicationType.values.firstWhere(
      (t) => t.name == json['type'],
      orElse: () => MedicationType.medicine, // Защита от невалидных данных
    ),
  );
}
```

---

## Практика

### Задание 1: Иерархия уведомлений

Создайте абстрактный класс `AppNotification` с полями title, body, createdAt
и абстрактным методом `format()`. Реализуйте три наследника:
- `IntakeReminder` -- напоминание о приёме
- `MissedIntakeAlert` -- пропущенный приём
- `SystemMessage` -- системное сообщение

<details>
<summary>Решение</summary>

```dart
abstract class AppNotification {
  final String title;
  final String body;
  final DateTime createdAt;

  const AppNotification({
    required this.title,
    required this.body,
    required this.createdAt,
  });

  String format(); // Абстрактный -- каждый наследник реализует по-своему
}

class IntakeReminder extends AppNotification {
  final String medicationName;
  final String time;

  IntakeReminder({
    required this.medicationName,
    required this.time,
  }) : super(
          title: 'Время приёма',
          body: 'Пора принять $medicationName',
          createdAt: DateTime.now(),
        );

  @override
  String format() => '[$time] $title: $medicationName';
}

class MissedIntakeAlert extends AppNotification {
  final String medicationName;

  MissedIntakeAlert({required this.medicationName})
      : super(
          title: 'Пропущен приём!',
          body: 'Вы не приняли $medicationName',
          createdAt: DateTime.now(),
        );

  @override
  String format() => '[!!! ПРОПУСК] $medicationName';
}

class SystemMessage extends AppNotification {
  SystemMessage(String message)
      : super(
          title: 'Система',
          body: message,
          createdAt: DateTime.now(),
        );

  @override
  String format() => '[Система] $body';
}

void main() {
  var notifications = <AppNotification>[
    IntakeReminder(medicationName: 'Витамин D', time: '08:00'),
    MissedIntakeAlert(medicationName: 'Омега-3'),
    SystemMessage('Обновление доступно'),
  ];

  for (var n in notifications) {
    print(n.format()); // Полиморфизм!
  }
}
```

</details>

### Задание 2: Extension methods

Создайте extension для List<TodayIntake> с методами:
- `takenCount` -- количество принятых
- `pendingCount` -- количество ожидающих
- `completionPercentage` -- процент выполнения
- `nextPending` -- следующий ожидающий приём (или null)

<details>
<summary>Решение</summary>

```dart
extension IntakeListExtensions on List<TodayIntake> {
  int get takenCount => where((i) => i.status == IntakeStatus.taken).length;

  int get pendingCount => where((i) => i.status == IntakeStatus.pending).length;

  double get completionPercentage {
    if (isEmpty) return 100.0;
    return (takenCount / length) * 100;
  }

  TodayIntake? get nextPending {
    final pending = where((i) => i.status == IntakeStatus.pending);
    return pending.isNotEmpty ? pending.first : null;
  }
}

void main() {
  var intakes = [
    TodayIntake(scheduleId: 1, medicationName: 'Витамин D',
        scheduledTime: '08:00', status: IntakeStatus.taken),
    TodayIntake(scheduleId: 2, medicationName: 'Омега-3',
        scheduledTime: '12:00', status: IntakeStatus.pending),
    TodayIntake(scheduleId: 3, medicationName: 'Магний',
        scheduledTime: '20:00', status: IntakeStatus.pending),
  ];

  print('Принято: ${intakes.takenCount}');               // 1
  print('Ожидает: ${intakes.pendingCount}');              // 2
  print('Выполнено: ${intakes.completionPercentage}%');   // 33.3%
  print('Следующий: ${intakes.nextPending?.medicationName}'); // Омега-3
}
```

</details>

### Задание 3: Generic Repository

Создайте generic-класс `Repository<T>` с методами:
- `getAll()` -- получить все элементы
- `getById(int id)` -- получить по ID
- `add(T item)` -- добавить
- `remove(int id)` -- удалить

Реализуйте `InMemoryRepository<T extends Identifiable>`.

<details>
<summary>Решение</summary>

```dart
abstract class Identifiable {
  int get id;
}

abstract class Repository<T extends Identifiable> {
  Future<List<T>> getAll();
  Future<T?> getById(int id);
  Future<void> add(T item);
  Future<void> remove(int id);
}

class InMemoryRepository<T extends Identifiable> extends Repository<T> {
  final List<T> _items = [];

  @override
  Future<List<T>> getAll() async => List.unmodifiable(_items);

  @override
  Future<T?> getById(int id) async {
    return _items.where((item) => item.id == id).firstOrNull;
  }

  @override
  Future<void> add(T item) async {
    _items.add(item);
  }

  @override
  Future<void> remove(int id) async {
    _items.removeWhere((item) => item.id == id);
  }
}

// Пример использования
class SimpleMedication implements Identifiable {
  @override
  final int id;
  final String name;

  SimpleMedication(this.id, this.name);
}

void main() async {
  final repo = InMemoryRepository<SimpleMedication>();
  await repo.add(SimpleMedication(1, 'Витамин D'));
  await repo.add(SimpleMedication(2, 'Омега-3'));

  final all = await repo.getAll();
  print('Всего: ${all.length}'); // 2

  final found = await repo.getById(1);
  print('Найден: ${found?.name}'); // Витамин D
}
```

</details>

---

## Что дальше

Теперь вы владеете объектно-ориентированным программированием в Dart:
классы, наследование, миксины, generics, sealed classes и pattern matching.
Это основа, на которой построен весь Flutter. Пора перейти к самому
фреймворку и понять, как из этих строительных блоков создаются
пользовательские интерфейсы.

- [04 - Flutter: введение](./04-flutter-intro.md) -- архитектура Flutter,
  дерево виджетов, Hot Reload
- [05 - Виджеты Flutter](./05-widgets.md) -- StatelessWidget, StatefulWidget,
  формы, списки
- [06 - Material Design 3](./06-material-design.md) -- система дизайна,
  темы, компоненты

---

*Следующая тема: [Flutter -- введение](./04-flutter-intro.md)*
