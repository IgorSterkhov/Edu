# Drift -- локальная база данных (SQLite ORM для Flutter)

## Что вы узнаете

- Зачем мобильному приложению нужна локальная база данных
- Что такое SQLite и почему он есть в каждом телефоне
- Что такое Drift (бывший Moor) и почему это лучший SQLite ORM для Flutter
- Как определять таблицы, типы столбцов, первичные ключи
- Как объявить базу данных через @DriftDatabase
- Как организовать запросы через DAOs (Data Access Objects)
- Как выполнять CRUD операции: вставка, чтение, обновление, удаление
- Как строить запросы: where, orderBy, limit, join
- Как использовать реактивные запросы (watch) для автообновления UI
- Как выполнять миграции при обновлении схемы
- Как настроить кодогенерацию через build_runner
- Как Drift используется в IsterApp для офлайн-кэша

---

## Простыми словами

### Аналогия: Блокнот, который всегда с собой

Представьте, что вы ведёте дневник приёма лекарств. У вас есть два варианта:

**Вариант 1: Онлайн-таблица (Google Sheets)**
- Нужен интернет, чтобы посмотреть или записать
- В метро? Не работает.
- Самолёт? Не работает.
- Плохой интернет на даче? Работает через раз.
- Зато: данные на сервере, доступны с любого устройства

**Вариант 2: Бумажный блокнот**
- Всегда с собой, работает без интернета
- Записываете в любой момент
- Но: данные только у вас, не синхронизируются

**Вариант 3: Блокнот + синхронизация (Drift + API)**
- Записываете в блокнот (Drift/SQLite) -- мгновенно, без интернета
- Когда появляется интернет -- данные синхронизируются с сервером
- Лучшее из двух миров!

```
  БЕЗ локальной БД:                  С локальной БД (Drift):

  Пользователь                        Пользователь
       |                                   |
  "Покажи лекарства"                  "Покажи лекарства"
       |                                   |
       v                                   v
  [Запрос к серверу]                  [Читаем из Drift]
       |                                   |
  Ждём... 2 секунды...                Мгновенно! 5 мс!
  (или ошибка сети)                        |
       |                                   v
       v                              Показываем данные
  Показываем данные                        |
                                      [В фоне обновляем с сервера]
```

---

## SQLite -- встроенная БД в каждом телефоне

SQLite -- это **самая распространённая база данных в мире**. Серьёзно.
Она встроена в каждый Android-телефон, каждый iPhone, каждый браузер,
каждый Mac и Windows. Везде.

Почему SQLite так популярен:
- **Не нужен сервер** -- работает прямо в приложении
- **Один файл** -- вся база данных в одном файле на диске
- **Быстрый** -- чтение из локальной БД быстрее сетевого запроса в 100-1000 раз
- **Надёжный** -- используется в авиации, банковской сфере, ОС
- **Бесплатный** -- public domain (даже не MIT, а полностью свободный)

### Почему не пишем SQL напрямую?

Можно работать с SQLite через сырые SQL-запросы:

```dart
// Сырой SQL -- работает, но ОПАСНО и НЕУДОБНО
final db = await openDatabase('ister.db');
final results = await db.rawQuery(
  'SELECT * FROM medications WHERE category = ? AND user_id = ?',
  ['vitamin', userId],
);
// results -- List<Map<String, dynamic>>
// Нет типизации, нет подсказок IDE, легко сделать опечатку в SQL
```

**Drift** -- это ORM (Object-Relational Mapping), который позволяет работать
с базой данных **на Dart**, а не на SQL. Код проверяется компилятором,
IDE подсказывает поля, ошибки ловятся ДО запуска.

---

## Drift (бывший Moor) -- type-safe ORM для SQLite

### Что Drift даёт

```
  Без Drift (сырой SQL):           С Drift (type-safe ORM):

  "SELECT * FROM medications"       database.medications.select()
  Строка. Компилятор не проверит.   Dart-код. Компилятор проверит.

  "WHERE categori = 'vitamin'"      ..where((m) => m.category.equals('vitamin'))
  Опечатка! Узнаете в runtime.      Ошибка компиляции, если поля нет!

  Map<String, dynamic>              Medication(id: 1, name: "...")
  Нет типизации.                    Полная типизация, автодополнение.

  Ручные миграции SQL.              Автоматические миграции Drift.
```

### Установка

```yaml
# pubspec.yaml
dependencies:
  drift: ^2.15.0
  sqlite3_flutter_libs: ^0.5.0   # SQLite библиотека для Flutter
  path_provider: ^2.1.0          # Путь к директории приложения
  path: ^1.8.0                   # Работа с путями файлов

dev_dependencies:
  drift_dev: ^2.15.0             # Генератор кода
  build_runner: ^2.4.0           # Запуск генерации
```

```bash
flutter pub get
```

---

## Определение таблиц

В Drift таблицы определяются как Dart-классы, наследующие `Table`.
Каждый столбец -- это getter, возвращающий тип столбца.

### Таблица лекарств

```dart
import 'package:drift/drift.dart';

/// Таблица лекарств в локальной БД
///
/// В Drift имя класса таблицы в единственном числе (Medication),
/// а Drift автоматически создаст имя таблицы "medications" (множественное).
class Medications extends Table {
  // ---- Столбцы ----

  // ID -- автоинкрементный первичный ключ
  // autoIncrement() автоматически назначает уникальный ID
  IntColumn get id => integer().autoIncrement()();

  // ID на сервере (может быть null, если создано офлайн и ещё не синхронизировано)
  IntColumn get serverId => integer().nullable()();

  // Название лекарства (обязательное поле)
  TextColumn get name => text().withLength(min: 1, max: 200)();

  // Дозировка
  TextColumn get dosage => text().withLength(min: 1, max: 100)();

  // Категория (опциональная)
  TextColumn get category => text().nullable()();

  // Инструкция по приёму (опциональная, может быть длинной)
  TextColumn get instructions => text().nullable()();

  // Количество в упаковке
  IntColumn get quantityInPackage => integer().nullable()();

  // Дата создания записи
  DateTimeColumn get createdAt => dateTime().withDefault(currentDateAndTime)();

  // Дата последнего обновления
  DateTimeColumn get updatedAt => dateTime().nullable()();

  // Флаг: нужно ли синхронизировать с сервером
  BoolColumn get needsSync => boolean().withDefault(const Constant(false))();
}
```

### Разберём синтаксис определения столбцов

```dart
// Синтаксис: ТипColumn get имяПоля => тип().модификаторы()();
//                                                            ^^ ДВОЙНЫЕ СКОБКИ!
// Первые () -- завершают цепочку модификаторов
// Вторые () -- вызывают build() для создания столбца

// ---- Типы столбцов ----

IntColumn get id => integer()();                    // целое число
TextColumn get name => text()();                    // строка
BoolColumn get isActive => boolean()();             // true/false
DateTimeColumn get createdAt => dateTime()();       // дата и время
RealColumn get price => real()();                   // дробное число (double)
BlobColumn get photo => blob()();                   // бинарные данные

// ---- Модификаторы ----

// autoIncrement -- автоматически увеличивающийся ID
IntColumn get id => integer().autoIncrement()();

// nullable -- поле может быть null
TextColumn get category => text().nullable()();

// withDefault -- значение по умолчанию
BoolColumn get isActive => boolean().withDefault(const Constant(true))();
DateTimeColumn get createdAt => dateTime().withDefault(currentDateAndTime)();

// withLength -- ограничение длины строки
TextColumn get name => text().withLength(min: 1, max: 200)();

// named -- явное имя столбца в SQL (если отличается от Dart-имени)
IntColumn get serverId => integer().named('server_id').nullable()();

// unique -- значение уникально в таблице
TextColumn get email => text().unique()();

// references -- внешний ключ (ссылка на другую таблицу)
IntColumn get medicationId => integer().references(Medications, #id)();
```

### Таблица приёмов лекарств

```dart
/// Таблица записей о приёме лекарств
class Intakes extends Table {
  IntColumn get id => integer().autoIncrement()();

  // Внешний ключ -- ссылка на таблицу Medications
  // references() создаёт связь между таблицами
  IntColumn get medicationId => integer().references(Medications, #id)();

  // ID записи на сервере (null если создана офлайн)
  IntColumn get serverId => integer().nullable()();

  // Когда был приём
  DateTimeColumn get takenAt => dateTime()();

  // Заметка (опционально)
  TextColumn get note => text().nullable()();

  // Какая дозировка была принята
  TextColumn get dosageTaken => text().nullable()();

  // Синхронизация
  BoolColumn get needsSync => boolean().withDefault(const Constant(false))();
}
```

### Таблица расписаний

```dart
/// Таблица расписаний приёма лекарств
class Schedules extends Table {
  IntColumn get id => integer().autoIncrement()();
  IntColumn get serverId => integer().nullable()();

  // Какое лекарство
  IntColumn get medicationId => integer().references(Medications, #id)();

  // Время приёма (храним как строку "08:00", "14:30")
  TextColumn get timeOfDay => text()();

  // Дни недели (храним как строку "mon,wed,fri")
  TextColumn get daysOfWeek => text()();

  // Активно ли расписание
  BoolColumn get isActive => boolean().withDefault(const Constant(true))();

  DateTimeColumn get createdAt => dateTime().withDefault(currentDateAndTime)();
  BoolColumn get needsSync => boolean().withDefault(const Constant(false))();
}
```

### Первичные ключи и составные ключи

```dart
class Medications extends Table {
  // Способ 1: autoIncrement() -- автоматический первичный ключ
  IntColumn get id => integer().autoIncrement()();
  // Drift автоматически сделает id первичным ключом
}

class IntakeTags extends Table {
  IntColumn get intakeId => integer()();
  TextColumn get tag => text()();

  // Способ 2: составной первичный ключ
  // Комбинация (intakeId + tag) должна быть уникальной
  @override
  Set<Column> get primaryKey => {intakeId, tag};
}
```

---

## Объявление базы данных

### @DriftDatabase -- главный класс

```dart
import 'dart:io';
import 'package:drift/drift.dart';
import 'package:drift/native.dart';
import 'package:path_provider/path_provider.dart';
import 'package:path/path.dart' as p;

// Подключаем сгенерированный файл
part 'app_database.g.dart';

/// Главная база данных приложения IsterApp
///
/// Здесь перечислены все таблицы и DAOs.
/// Версия увеличивается при изменении схемы.
@DriftDatabase(
  tables: [
    Medications,   // Таблица лекарств
    Intakes,       // Таблица приёмов
    Schedules,     // Таблица расписаний
  ],
  daos: [
    MedicationsDao,  // DAO для работы с лекарствами
    IntakesDao,      // DAO для работы с приёмами
    SchedulesDao,    // DAO для работы с расписаниями
  ],
)
class AppDatabase extends _$AppDatabase {

  // Конструктор принимает QueryExecutor -- реализацию SQLite
  AppDatabase() : super(_openConnection());

  // Конструктор для тестов -- можно передать in-memory БД
  AppDatabase.forTesting(super.executor);

  // Версия схемы -- увеличиваем при каждом изменении таблиц
  @override
  int get schemaVersion => 1;

  // Миграции -- что делать при обновлении версии (подробнее ниже)
  @override
  MigrationStrategy get migration => MigrationStrategy(
    onCreate: (Migrator m) async {
      // При первом запуске -- создаём все таблицы
      await m.createAll();
    },
    onUpgrade: (Migrator m, int from, int to) async {
      // При обновлении версии -- выполняем миграции
      // (подробнее в разделе "Миграции")
    },
  );
}

/// Создание подключения к SQLite
LazyDatabase _openConnection() {
  return LazyDatabase(() async {
    // Получаем директорию для данных приложения
    final dbFolder = await getApplicationDocumentsDirectory();

    // Путь к файлу БД
    final file = File(p.join(dbFolder.path, 'ister_app.db'));

    // Создаём подключение к SQLite
    return NativeDatabase.createInBackground(file);
  });
}
```

### Что здесь происходит

```
  Ваш код
       |
  @DriftDatabase(tables: [...])
       |
  build_runner генерирует app_database.g.dart
       |  - Классы данных (Medication, Intake, Schedule)
       |  - Companion-классы для вставки (MedicationsCompanion)
       |  - SQL-запросы для создания таблиц
       |  - Типизированные методы доступа
       |
  AppDatabase -- готовая к использованию БД
       |
  NativeDatabase -- SQLite на диске телефона
       |
  Файл: /data/data/com.isterapp/files/ister_app.db
```

---

## DAOs -- организация запросов

DAO (Data Access Object) -- это паттерн, который группирует запросы
к одной таблице (или группе связанных таблиц) в отдельный класс.

Зачем: если все запросы свалить в один класс AppDatabase, он станет
огромным и нечитаемым. DAO позволяет разделить ответственность.

```
  AppDatabase
       |
       +-- MedicationsDao    (CRUD для лекарств)
       +-- IntakesDao        (CRUD для приёмов)
       +-- SchedulesDao      (CRUD для расписаний)
```

### MedicationsDao

```dart
import 'package:drift/drift.dart';

part 'medications_dao.g.dart';

/// DAO для работы с таблицей лекарств
@DriftAccessor(tables: [Medications])
class MedicationsDao extends DatabaseAccessor<AppDatabase>
    with _$MedicationsDaoMixin {

  MedicationsDao(super.db);

  // ===========================================
  //              ЧТЕНИЕ (SELECT)
  // ===========================================

  /// Получить все лекарства
  Future<List<Medication>> getAllMedications() {
    return select(medications).get();
  }

  /// Получить все лекарства (реактивно -- Stream обновляется автоматически)
  Stream<List<Medication>> watchAllMedications() {
    return select(medications).watch();
  }

  /// Получить лекарство по ID
  Future<Medication?> getMedicationById(int id) {
    return (select(medications)..where((m) => m.id.equals(id)))
        .getSingleOrNull();
  }

  /// Получить лекарства по категории
  Future<List<Medication>> getMedicationsByCategory(String category) {
    return (select(medications)
          ..where((m) => m.category.equals(category)))
        .get();
  }

  /// Поиск лекарств по названию
  Future<List<Medication>> searchMedications(String query) {
    return (select(medications)
          ..where((m) => m.name.like('%$query%')))
        .get();
  }

  /// Получить лекарства с пагинацией
  Future<List<Medication>> getMedicationsPaginated({
    required int limit,
    required int offset,
  }) {
    return (select(medications)
          ..orderBy([(m) => OrderingTerm.asc(m.name)])
          ..limit(limit, offset: offset))
        .get();
  }

  /// Получить количество лекарств
  Future<int> getMedicationsCount() async {
    final count = countAll();
    final query = selectOnly(medications)..addColumns([count]);
    final result = await query.getSingle();
    return result.read(count)!;
  }

  /// Получить лекарства, которые нужно синхронизировать
  Future<List<Medication>> getUnsyncedMedications() {
    return (select(medications)
          ..where((m) => m.needsSync.equals(true)))
        .get();
  }

  // ===========================================
  //              ВСТАВКА (INSERT)
  // ===========================================

  /// Добавить новое лекарство
  Future<int> insertMedication(MedicationsCompanion medication) {
    return into(medications).insert(medication);
  }

  /// Добавить лекарство или обновить, если уже существует (по serverId)
  Future<void> upsertMedication(MedicationsCompanion medication) {
    return into(medications).insertOnConflictUpdate(medication);
  }

  /// Добавить несколько лекарств сразу (пакетная вставка)
  Future<void> insertMedications(List<MedicationsCompanion> meds) async {
    await batch((batch) {
      batch.insertAll(medications, meds);
    });
  }

  // ===========================================
  //              ОБНОВЛЕНИЕ (UPDATE)
  // ===========================================

  /// Обновить лекарство
  Future<bool> updateMedication(MedicationsCompanion medication) {
    return update(medications).replace(medication);
  }

  /// Обновить конкретные поля лекарства
  Future<int> updateMedicationFields(int id, MedicationsCompanion data) {
    return (update(medications)..where((m) => m.id.equals(id)))
        .write(data);
  }

  /// Пометить лекарство для синхронизации
  Future<int> markForSync(int id) {
    return (update(medications)..where((m) => m.id.equals(id)))
        .write(const MedicationsCompanion(
          needsSync: Value(true),
        ));
  }

  /// Пометить как синхронизированное (после успешной отправки на сервер)
  Future<int> markSynced(int id, int serverId) {
    return (update(medications)..where((m) => m.id.equals(id)))
        .write(MedicationsCompanion(
          serverId: Value(serverId),
          needsSync: const Value(false),
        ));
  }

  // ===========================================
  //              УДАЛЕНИЕ (DELETE)
  // ===========================================

  /// Удалить лекарство по ID
  Future<int> deleteMedication(int id) {
    return (delete(medications)..where((m) => m.id.equals(id))).go();
  }

  /// Удалить все лекарства (осторожно!)
  Future<int> deleteAllMedications() {
    return delete(medications).go();
  }
}
```

### Companion-классы: что это?

Drift генерирует два типа классов для каждой таблицы:

```dart
// 1. Data class (для чтения) -- все поля обязательные
//    Генерируется из имени таблицы (Medications -> Medication)
class Medication {
  final int id;           // всегда есть значение
  final String name;      // всегда есть значение
  final String? category; // может быть null
  // ...
}

// 2. Companion class (для записи) -- все поля обёрнуты в Value<T>
//    Позволяет указать только те поля, которые нужно записать
class MedicationsCompanion {
  final Value<int> id;            // Value.absent() -- не указывать
  final Value<String> name;       // Value("Витамин") -- указать значение
  final Value<String?> category;  // Value(null) -- установить в null
  // ...
}
```

Зачем два класса? При вставке вы не хотите указывать id (он autoIncrement).
При обновлении вы хотите изменить только одно поле, а не все:

```dart
// ВСТАВКА -- id не указываем (autoIncrement), needsSync не указываем (default)
final newId = await dao.insertMedication(
  MedicationsCompanion.insert(
    name: 'Витамин D3',
    dosage: '2000 МЕ',
    category: const Value('vitamin'),   // Value() для nullable полей
    // id -- не указываем, БД назначит сама
    // needsSync -- не указываем, будет false (default)
  ),
);

// ОБНОВЛЕНИЕ -- меняем только дозировку
await dao.updateMedicationFields(
  medicationId,
  const MedicationsCompanion(
    dosage: Value('4000 МЕ'),         // только это поле изменится
    needsSync: Value(true),           // пометить для синхронизации
    // остальные поля не трогаем (Value.absent() по умолчанию)
  ),
);
```

---

## Запросы: подробный разбор

### WHERE -- фильтрация

```dart
// Простое условие: category == 'vitamin'
(select(medications)..where((m) => m.category.equals('vitamin'))).get();

// Несколько условий (AND)
(select(medications)..where((m) =>
    m.category.equals('vitamin') & m.isActive.equals(true)
)).get();

// OR условие
(select(medications)..where((m) =>
    m.category.equals('vitamin') | m.category.equals('supplement')
)).get();

// NOT
(select(medications)..where((m) =>
    m.category.equals('vitamin').not()
)).get();

// LIKE (поиск подстроки)
(select(medications)..where((m) =>
    m.name.like('%витамин%')  // содержит "витамин"
)).get();

// Диапазон: createdAt >= date
(select(medications)..where((m) =>
    m.createdAt.isBiggerOrEqualValue(DateTime(2025, 1, 1))
)).get();

// IS NULL / IS NOT NULL
(select(medications)..where((m) =>
    m.category.isNull()
)).get();

(select(medications)..where((m) =>
    m.serverId.isNotNull()
)).get();

// IN -- одно из значений списка
(select(medications)..where((m) =>
    m.category.isIn(['vitamin', 'supplement', 'mineral'])
)).get();
```

### ORDER BY -- сортировка

```dart
// По имени (А-Я)
(select(medications)
  ..orderBy([(m) => OrderingTerm.asc(m.name)])
).get();

// По дате (новые сначала)
(select(medications)
  ..orderBy([(m) => OrderingTerm.desc(m.createdAt)])
).get();

// Сначала по категории, потом по имени
(select(medications)
  ..orderBy([
    (m) => OrderingTerm.asc(m.category),
    (m) => OrderingTerm.asc(m.name),
  ])
).get();
```

### LIMIT / OFFSET -- пагинация

```dart
// Первые 10 записей
(select(medications)..limit(10)).get();

// 10 записей начиная с 20-й (страница 3)
(select(medications)..limit(10, offset: 20)).get();
```

### JOIN -- объединение таблиц

```dart
/// Получить приёмы с информацией о лекарстве
Future<List<IntakeWithMedication>> getIntakesWithMedications() async {
  final query = select(intakes).join([
    // INNER JOIN: каждый приём связан с лекарством
    innerJoin(
      medications,
      medications.id.equalsExp(intakes.medicationId),
    ),
  ]);

  // Сортируем по дате приёма (новые сначала)
  query.orderBy([OrderingTerm.desc(intakes.takenAt)]);

  final rows = await query.get();

  return rows.map((row) {
    final intake = row.readTable(intakes);
    final medication = row.readTable(medications);
    return IntakeWithMedication(
      intake: intake,
      medication: medication,
    );
  }).toList();
}

/// Вспомогательный класс для хранения результата JOIN
class IntakeWithMedication {
  final Intake intake;
  final Medication medication;

  IntakeWithMedication({
    required this.intake,
    required this.medication,
  });
}
```

---

## Реактивные запросы: watch()

Одна из самых мощных фич Drift -- **реактивные запросы**. Метод `watch()`
возвращает `Stream`, который автоматически выдаёт новые данные при любом
изменении в таблице.

```
  Обычный запрос (get):        Реактивный запрос (watch):

  Вы: "Дай список лекарств"    Вы: "Следи за списком лекарств"
  Drift: [Витамин D, Омега-3]  Drift: [Витамин D, Омега-3]
  ...                           ...
  (кто-то добавил лекарство)    (кто-то добавил лекарство)
  ...                           Drift: [Витамин D, Омега-3, Магний]  <-- автоматически!
  (вы ничего не знаете)         (UI обновился сам!)
```

### Как это использовать

```dart
// В DAO
class MedicationsDao extends DatabaseAccessor<AppDatabase>
    with _$MedicationsDaoMixin {

  /// Реактивный список всех лекарств
  /// При любом INSERT/UPDATE/DELETE в таблице medications
  /// Stream выдаст обновлённый список
  Stream<List<Medication>> watchAllMedications() {
    return (select(medications)
          ..orderBy([(m) => OrderingTerm.asc(m.name)]))
        .watch();
  }

  /// Реактивное наблюдение за одним лекарством
  Stream<Medication?> watchMedication(int id) {
    return (select(medications)..where((m) => m.id.equals(id)))
        .watchSingleOrNull();
  }

  /// Реактивный подсчёт лекарств по категориям
  Stream<int> watchMedicationsCount(String category) {
    final count = countAll();
    final query = selectOnly(medications)
      ..addColumns([count])
      ..where(medications.category.equals(category));

    return query.watchSingle().map((row) => row.read(count)!);
  }
}
```

### Интеграция с Riverpod

```dart
/// Provider для реактивного списка лекарств
/// StreamProvider автоматически подписывается на Stream из Drift
final medicationsStreamProvider = StreamProvider<List<Medication>>((ref) {
  final db = ref.watch(databaseProvider);
  return db.medicationsDao.watchAllMedications();
});

// В виджете:
class MedicationsScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // asyncValue обрабатывает три состояния: loading, data, error
    final medicationsAsync = ref.watch(medicationsStreamProvider);

    return medicationsAsync.when(
      loading: () => const Center(child: CircularProgressIndicator()),
      error: (e, st) => Center(child: Text('Ошибка: $e')),
      data: (medications) {
        return ListView.builder(
          itemCount: medications.length,
          itemBuilder: (context, index) {
            final med = medications[index];
            return ListTile(
              title: Text(med.name),
              subtitle: Text(med.dosage),
              trailing: Text(med.category ?? ''),
            );
          },
        );

        // МАГИЯ: когда кто-то добавит/удалит/обновит лекарство в БД,
        // этот список АВТОМАТИЧЕСКИ перестроится без единой строки
        // дополнительного кода!
      },
    );
  }
}
```

---

## Миграции

Когда вы изменяете структуру таблиц (добавляете столбцы, новые таблицы),
нужно обновить существующую БД на устройствах пользователей. Это делается
через миграции.

```dart
@DriftDatabase(tables: [Medications, Intakes, Schedules])
class AppDatabase extends _$AppDatabase {
  AppDatabase() : super(_openConnection());

  // Увеличиваем версию при каждом изменении схемы
  // Было 1, добавили столбец -- стало 2
  @override
  int get schemaVersion => 3;

  @override
  MigrationStrategy get migration => MigrationStrategy(
    // При первой установке -- создаём все таблицы
    onCreate: (Migrator m) async {
      await m.createAll();
    },

    // При обновлении -- выполняем миграции пошагово
    onUpgrade: (Migrator m, int from, int to) async {
      // Миграция с версии 1 на версию 2:
      // Добавляем столбец "instructions" в таблицу medications
      if (from < 2) {
        await m.addColumn(medications, medications.instructions);
      }

      // Миграция с версии 2 на версию 3:
      // Добавляем таблицу Schedules
      if (from < 3) {
        await m.createTable(schedules);
      }

      // Если пользователь обновляется с версии 1 на 3,
      // выполнятся ОБЕ миграции последовательно
    },

    // Действия перед открытием БД (каждый раз)
    beforeOpen: (details) async {
      // Включаем поддержку внешних ключей (FOREIGN KEY)
      await customStatement('PRAGMA foreign_keys = ON');
    },
  );
}
```

### Как работают миграции

```
  Пользователь обновляет приложение с v1.0 на v3.0:

  Текущая БД: schemaVersion = 1
  Новый код: schemaVersion = 3

  Drift вызывает: onUpgrade(m, from: 1, to: 3)

  from < 2? ДА -> addColumn(medications, instructions)
  from < 3? ДА -> createTable(schedules)

  Результат: БД обновлена до версии 3, данные сохранены!
```

---

## Code Generation: build_runner

Drift использует кодогенерацию. После определения таблиц и DAO нужно
запустить генератор:

```bash
# Однократная генерация
flutter pub run build_runner build --delete-conflicting-outputs

# Режим наблюдения (автоматически при изменениях)
flutter pub run build_runner watch --delete-conflicting-outputs
```

Генератор создаст файлы:
- `app_database.g.dart` -- реализация БД, классы данных
- `medications_dao.g.dart` -- миксин для DAO
- и т.д.

**Важно:** файлы `.g.dart` не коммитят в git (добавьте в `.gitignore`),
они генерируются при сборке.

---

## Пример из IsterApp: офлайн-кэш

Вот как Drift будет использоваться в IsterApp для офлайн-режима:

### Структура файлов

```
  mobile/lib/
  ├── database/
  │   ├── app_database.dart       # Главный класс БД
  │   ├── tables/
  │   │   ├── medications.dart    # Таблица лекарств
  │   │   ├── intakes.dart        # Таблица приёмов
  │   │   └── schedules.dart      # Таблица расписаний
  │   └── daos/
  │       ├── medications_dao.dart
  │       ├── intakes_dao.dart
  │       └── schedules_dao.dart
  └── providers/
      └── database_providers.dart
```

### Database Provider (Riverpod)

```dart
/// Единственный экземпляр БД для всего приложения
final databaseProvider = Provider<AppDatabase>((ref) {
  final db = AppDatabase();

  // Закрываем БД при уничтожении провайдера
  ref.onDispose(() => db.close());

  return db;
});

/// DAO провайдеры -- удобный доступ к DAO
final medicationsDaoProvider = Provider<MedicationsDao>((ref) {
  return ref.watch(databaseProvider).medicationsDao;
});

final intakesDaoProvider = Provider<IntakesDao>((ref) {
  return ref.watch(databaseProvider).intakesDao;
});
```

### Сценарий: кэширование лекарств

```dart
/// Repository, который решает: взять данные из сети или из кэша
class MedicationsRepository {
  final ApiService _api;
  final MedicationsDao _dao;

  MedicationsRepository(this._api, this._dao);

  /// Получить лекарства:
  /// 1. Сразу отдаём из кэша (мгновенно)
  /// 2. В фоне обновляем с сервера
  /// 3. При обновлении watch() автоматически обновит UI
  Stream<List<Medication>> watchMedications() {
    // Запускаем фоновое обновление (не ждём результата)
    _refreshFromServer();

    // Возвращаем реактивный Stream из Drift
    return _dao.watchAllMedications();
  }

  /// Обновить кэш с сервера
  Future<void> _refreshFromServer() async {
    try {
      final serverMedications = await _api.getMedications();

      // Сохраняем в локальную БД
      final companions = serverMedications.items.map((med) =>
        MedicationsCompanion.insert(
          name: med.name,
          dosage: med.dosage,
          serverId: Value(med.id),
          category: Value(med.category),
          instructions: Value(med.instructions),
          quantityInPackage: Value(med.quantityInPackage),
        ),
      ).toList();

      await _dao.insertMedications(companions);
    } catch (e) {
      // Нет интернета? Ничего страшного -- покажем кэш
      print('Не удалось обновить с сервера: $e');
    }
  }

  /// Создать лекарство (работает и без интернета)
  Future<void> createMedication(CreateMedicationRequest request) async {
    // 1. Сразу сохраняем в локальную БД
    final localId = await _dao.insertMedication(
      MedicationsCompanion.insert(
        name: request.name,
        dosage: request.dosage,
        category: Value(request.category),
        instructions: Value(request.instructions),
        needsSync: const Value(true),  // нужно синхронизировать!
      ),
    );

    // 2. Пробуем отправить на сервер
    try {
      final serverMed = await _api.createMedication(request);

      // 3. Обновляем локальную запись: добавляем serverId, снимаем needsSync
      await _dao.markSynced(localId, serverMed.id);
    } catch (e) {
      // Нет интернета -- данные сохранены локально,
      // синхронизация произойдёт позже
      print('Создано локально, синхронизация позже');
    }
  }
}
```

---

## Частые ошибки

### 1. Забывают запустить build_runner

```
  Ошибка: "The name '_$AppDatabase' isn't a type"

  Причина: не сгенерирован файл app_database.g.dart

  Решение:
  flutter pub run build_runner build --delete-conflicting-outputs
```

### 2. Забывают part-директиву

```dart
// НЕПРАВИЛЬНО: нет part-директивы
@DriftDatabase(tables: [Medications])
class AppDatabase extends _$AppDatabase { ... }
// Ошибка: _$AppDatabase не найден

// ПРАВИЛЬНО: добавляем part
part 'app_database.g.dart';  // <-- обязательно!

@DriftDatabase(tables: [Medications])
class AppDatabase extends _$AppDatabase { ... }
```

### 3. Двойные скобки при определении столбцов

```dart
// НЕПРАВИЛЬНО: одна пара скобок
IntColumn get id => integer().autoIncrement();  // Ошибка типов!

// ПРАВИЛЬНО: двойные скобки
IntColumn get id => integer().autoIncrement()();  // OK!
//                                            ^^ обе нужны
```

### 4. Создают новый экземпляр БД в каждом виджете

```dart
// НЕПРАВИЛЬНО: каждый раз новый файл БД, данные не общие!
class SomeWidget extends StatelessWidget {
  final db = AppDatabase();  // НЕ ДЕЛАЙТЕ ТАК!
}

// ПРАВИЛЬНО: один экземпляр через Riverpod Provider
final databaseProvider = Provider<AppDatabase>((ref) {
  final db = AppDatabase();
  ref.onDispose(() => db.close());
  return db;
});
```

### 5. Забывают увеличить schemaVersion при изменении таблиц

```dart
// НЕПРАВИЛЬНО: добавили столбец, но не обновили версию
// На устройствах пользователей таблица не изменится!
@override
int get schemaVersion => 1;  // Было 1, и осталось 1

// ПРАВИЛЬНО: увеличиваем версию + добавляем миграцию
@override
int get schemaVersion => 2;  // Увеличили!

@override
MigrationStrategy get migration => MigrationStrategy(
  onUpgrade: (m, from, to) async {
    if (from < 2) {
      await m.addColumn(medications, medications.newColumn);
    }
  },
);
```

### 6. Не закрывают БД

```dart
// НЕПРАВИЛЬНО: утечка ресурсов
final db = AppDatabase();
// ... используем ...
// забыли закрыть

// ПРАВИЛЬНО: закрываем через Riverpod
final databaseProvider = Provider<AppDatabase>((ref) {
  final db = AppDatabase();
  ref.onDispose(() => db.close());  // <-- закроется при уничтожении
  return db;
});
```

---

## Практика

### Задание 1: Определение таблиц

Создайте таблицу `Reminders` для напоминаний о приёме:
- id (autoIncrement)
- medicationId (ссылка на Medications)
- scheduledTime (DateTime)
- isCompleted (bool, по умолчанию false)
- completedAt (DateTime, nullable)
- createdAt (DateTime, по умолчанию текущее время)

### Задание 2: DAO с запросами

Создайте `RemindersDao` с методами:
- `getTodayReminders()` -- напоминания на сегодня
- `getOverdueReminders()` -- просроченные (scheduledTime < now && !isCompleted)
- `markCompleted(int id)` -- отметить как выполненное
- `watchTodayReminders()` -- реактивный Stream

### Задание 3: JOIN-запрос

Напишите запрос, который возвращает напоминания вместе с информацией
о лекарстве (название, дозировка). Используйте JOIN.

### Задание 4: Миграция

Текущая версия БД = 1. Вам нужно:
- Добавить столбец `priority` (integer, nullable) в таблицу Reminders
- Создать новую таблицу `Tags`
- Написать миграцию с версии 1 на версию 2 и с 2 на 3

### Задание 5: Тесты для DAO

Напишите тесты для `MedicationsDao`:
- Тест: вставка и чтение лекарства
- Тест: поиск по имени
- Тест: обновление полей
- Тест: удаление
- Тест: watchAllMedications() возвращает обновлённые данные после вставки

Подсказка: используйте `AppDatabase.forTesting(NativeDatabase.memory())`.

---

## Что дальше

В этой главе мы разобрали Drift -- мощный ORM для работы с SQLite в Flutter.
Теперь вы умеете:

- Определять таблицы и типы столбцов
- Организовывать запросы через DAOs
- Выполнять CRUD операции с типизацией
- Использовать реактивные запросы для автоматического обновления UI
- Управлять миграциями при обновлении схемы

В следующей, заключительной главе раздела, мы соберём всё вместе:
**Offline-first архитектура**. Мы объединим Dio (HTTP), Secure Storage (токены),
и Drift (локальная БД) в единую архитектуру, где приложение работает
сначала с локальными данными, а потом синхронизирует их с сервером.
Это будет вершина всего, что мы изучили в этом разделе.
