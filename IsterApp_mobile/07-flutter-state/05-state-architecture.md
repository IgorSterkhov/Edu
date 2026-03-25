# Архитектура управления состоянием

## Что вы узнаете

- Как организовать слои приложения: UI, Providers, Services, Data Sources
- Почему разделение ответственности делает код надёжным и тестируемым
- Что такое однонаправленный поток данных (unidirectional data flow)
- Как работает инвалидация и обновление кэша в Riverpod
- Как оптимизировать производительность с помощью `select()`
- Как тестировать провайдеры с помощью ProviderContainer
- Какие анти-паттерны нужно избегать
- Лучшие практики: один провайдер -- одна ответственность
- Как устроена полная архитектура IsterApp

---

## Простыми словами

### Аналогия: нервная система человека

Подумайте о человеческом теле. Когда вы касаетесь горячей сковородки, что
происходит?

```
  1. ПАЛЕЦ (датчик)         -- обнаружил "горячо!"
  2. НЕРВЫ (проводники)     -- передали сигнал в мозг
  3. МОЗГ (центр обработки) -- решил: "отдёрнуть руку!"
  4. НЕРВЫ (проводники)     -- передали команду мышцам
  5. РУКА (исполнитель)     -- отдёрнулась
```

Теперь переведём на язык приложения:

```
  ПАЛЕЦ (датчик)           = Data Source (API, база данных)
  НЕРВЫ (проводники)       = Providers (передают данные между слоями)
  МОЗГ (центр обработки)   = Services + StateNotifiers (бизнес-логика)
  РУКА (исполнитель)       = UI (виджеты, экраны)
```

Ключевой принцип: **палец не командует рукой напрямую**. Сигнал идёт через
нервную систему и мозг. Точно так же в приложении: виджет (экран) не обращается
к API напрямую. Данные идут через слои.

```
  Человеческое тело              Приложение IsterApp

  +----------+                   +------------------+
  | Глаза    |  <-- видят    <-- | UI (виджеты)     |  <-- показывает
  | Уши      |                   | DashboardScreen   |
  +----------+                   +------------------+
       ^                                ^
       |                                | ref.watch()
       |                                |
  +----------+                   +------------------+
  | Нервная  |  <-- передаёт <-- | Providers         |  <-- передаёт
  | система  |                   | todayIntakesProvider|
  +----------+                   +------------------+
       ^                                ^
       |                                | ref.read()
       |                                |
  +----------+                   +------------------+
  | Мозг     |  <-- решает   <-- | Services          |  <-- обрабатывает
  |          |                   | ApiService         |
  +----------+                   +------------------+
       ^                                ^
       |                                | HTTP
       |                                |
  +----------+                   +------------------+
  | Органы   |  <-- данные    <-- | Data Sources      |  <-- данные
  | чувств   |                   | Backend API       |
  +----------+                   +------------------+
```

Зачем такое разделение? Потому что если "мозг" (бизнес-логика) живёт
отдельно от "глаз" (UI), то:
- Можно заменить "глаза" (сменить UI) без изменения логики
- Можно протестировать "мозг" отдельно от всего тела
- Каждая часть отвечает за своё дело

---

## Как это работает

### Слои приложения

Правильно организованное Flutter-приложение состоит из **четырёх слоёв**:

```
  +=====================================================+
  |                     UI LAYER                         |
  |  Виджеты, экраны, диалоги                           |
  |  DashboardScreen, AuthScreen, MedicationsScreen      |
  |  Только ОТОБРАЖЕНИЕ. Никакой логики.                |
  +=====================================================+
                          |
                   ref.watch() / ref.read()
                          |
  +=====================================================+
  |                  PROVIDER LAYER                      |
  |  Провайдеры Riverpod                                |
  |  authProvider, medicationsProvider, todayIntakes...   |
  |  СВЯЗЫВАЕТ UI и сервисы. Кэширует данные.           |
  +=====================================================+
                          |
                   ref.read(serviceProvider)
                          |
  +=====================================================+
  |                  SERVICE LAYER                       |
  |  Бизнес-логика и сервисы                            |
  |  ApiService, StorageService, AuthNotifier            |
  |  ОБРАБАТЫВАЕТ данные. Знает правила.                |
  +=====================================================+
                          |
                   HTTP / SQL / File I/O
                          |
  +=====================================================+
  |                DATA SOURCE LAYER                     |
  |  Источники данных                                   |
  |  Backend API, SQLite (Drift), SharedPreferences      |
  |  ХРАНИТ и ПРЕДОСТАВЛЯЕТ сырые данные.               |
  +=====================================================+
```

Каждый слой знает **только о слое ниже**. UI не знает про API. Провайдеры
не знают про виджеты. Сервисы не знают про Riverpod.

### Разделение ответственности

Каждый слой отвечает за одну задачу:

```
  Слой          | Отвечает за                    | НЕ отвечает за
  --------------|-------------------------------|---------------------
  UI            | Отображение данных             | Загрузку данных
                | Обработку жестов              | HTTP запросы
                | Навигацию                      | Бизнес-логику
  --------------|-------------------------------|---------------------
  Providers     | Кэширование данных            | Рисование виджетов
                | Связывание слоёв              | SQL запросы
                | Реактивные обновления         | Валидацию форм
  --------------|-------------------------------|---------------------
  Services      | Бизнес-логику                 | Отображение
                | Трансформацию данных          | Навигацию
                | Авторизацию                   | Вёрстку
  --------------|-------------------------------|---------------------
  Data Sources  | HTTP запросы                  | Кэширование
                | SQL запросы                   | Бизнес-правила
                | Чтение файлов                 | UI логику
```

### Однонаправленный поток данных (Unidirectional Data Flow)

В правильной архитектуре данные текут **в одном направлении**:

```
  Действие пользователя       Обновление данных        Обновление UI
  (нажал кнопку)              (запрос к серверу)        (перестроение виджетов)

  +------+     +----------+     +---------+     +----------+     +------+
  |  UI  | --> | Provider | --> | Service | --> | Provider | --> |  UI  |
  | (tap)|     | (read)   |     | (API)   |     | (notify) |     | (new)|
  +------+     +----------+     +---------+     +----------+     +------+

  Пользователь                                              Пользователь
  нажал                                                     видит
  "Принял"                                                  галочку
```

Давайте проследим конкретный поток в IsterApp -- отметка приёма лекарства:

```
  1. Пользователь нажимает "Принял"
     _IntakeCard -> onPressed

  2. UI вызывает действие через провайдер
     ref.read(markIntakeProvider)
     markIntake(scheduleId, IntakeStatus.taken)

  3. Провайдер делегирует сервису
     api.recordIntake(IntakeCreate(...))

  4. Сервис отправляет HTTP запрос
     POST /api/v1/intakes {schedule_id: 5, status: "taken"}

  5. Сервер обрабатывает и отвечает
     200 OK

  6. Провайдер инвалидирует кэш
     ref.invalidate(todayIntakesProvider)

  7. todayIntakesProvider перезагружается
     GET /api/v1/intakes/today

  8. Новые данные пришли
     AsyncValue.data([...обновлённый список...])

  9. DashboardScreen перестраивается
     ref.watch(todayIntakesProvider) -> новые данные -> новый UI
```

Обратите внимание: UI **не говорит** другому виджету "обновись". Он меняет
состояние, а Riverpod сам уведомляет всех подписчиков. Это и есть
однонаправленный поток.

### Инвалидация и обновление кэша

Инвалидация -- ключевой механизм обновления данных в Riverpod. Когда вы
вызываете `ref.invalidate(provider)`, происходит следующее:

```
  ref.invalidate(medicationsProvider)
         |
         v
  1. Текущие данные УДАЛЯЮТСЯ из кэша
  2. Провайдер помечается как "устаревший"
  3. Если есть активные слушатели (ref.watch) --
     провайдер ПЕРЕЗАГРУЖАЕТСЯ немедленно
  4. Если слушателей нет --
     провайдер загрузится при следующем обращении
```

В IsterApp инвалидация используется в двух местах:

```dart
// 1. После мутации данных (создание/удаление/обновление)
final createMedicationProvider = Provider<Future<Medication> Function(MedicationCreate)>(
  (ref) {
    return (data) async {
      final api = ref.read(apiServiceProvider);
      final medication = await api.createMedication(data);
      ref.invalidate(medicationsProvider);  // <-- Список устарел!
      return medication;
    };
  },
);

// 2. Pull-to-refresh (ручное обновление пользователем)
RefreshIndicator(
  onRefresh: () async {
    ref.invalidate(todayIntakesProvider);  // <-- Перезагрузить!
  },
  child: ...,
),
```

Цепочка инвалидации может быть каскадной:

```
  ref.invalidate(medicationsProvider)
         |
         | (если filteredMedicationsProvider зависит от medicationsProvider
         |  через ref.watch -- он тоже обновится автоматически)
         |
         v
  filteredMedicationsProvider тоже перезагрузится
```

### Оптимизация: select() для частичной подписки

По умолчанию `ref.watch()` перестраивает виджет при **любом** изменении
провайдера. Но иногда вам нужна только часть данных.

`select()` позволяет подписаться на **конкретное свойство**. Виджет
перестроится только если это свойство изменилось:

```dart
// БЕЗ select: перестроится при любом изменении пользователя
final authState = ref.watch(authProvider);

// С select: перестроится ТОЛЬКО если email изменился
final email = ref.watch(authProvider.select((state) {
  return state.value?.email;
}));
```

Пример: счётчик непринятых приёмов в AppBar

```dart
class MyAppBar extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Подписываемся только на КОЛИЧЕСТВО, не на весь список
    final pendingCount = ref.watch(todayIntakesProvider.select((state) {
      return state.whenOrNull(
        data: (intakes) => intakes.where(
          (i) => i.status == IntakeStatus.pending
        ).length,
      ) ?? 0;
    }));

    return AppBar(
      title: Text('Сегодня'),
      actions: [
        Badge(
          label: Text('$pendingCount'),
          child: Icon(Icons.notifications),
        ),
      ],
    );
    // Этот виджет перестроится ТОЛЬКО когда изменится количество
    // непринятых приёмов, а не при каждом изменении списка
  }
}
```

Визуально:

```
  todayIntakesProvider изменился:
  [Парацетамол(pending), Витамин(taken)] -> [Парацетамол(taken), Витамин(taken)]

  БЕЗ select:
  - Весь виджет перестраивается (даже если показывает только count)

  С select (watching pendingCount):
  - pendingCount: 1 -> 0 (изменился!) -> виджет перестраивается
  - Если бы count не изменился -> виджет НЕ перестраивается
```

### Тестирование провайдеров

Одно из главных преимуществ Riverpod -- **лёгкость тестирования**.
Для тестов используется `ProviderContainer`:

```dart
// Тест провайдера без Flutter (чистый Dart)
import 'package:flutter_test/flutter_test.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

void main() {
  test('medicationsProvider загружает список лекарств', () async {
    // 1. Создаём контейнер с подменённым API
    final container = ProviderContainer(
      overrides: [
        apiServiceProvider.overrideWithValue(FakeApiService()),
      ],
    );

    // 2. Читаем провайдер
    final medications = await container.read(medicationsProvider.future);

    // 3. Проверяем результат
    expect(medications, hasLength(3));
    expect(medications[0].name, 'Парацетамол');

    // 4. Очищаем
    container.dispose();
  });
}

// Фейковый API сервис для тестов
class FakeApiService implements ApiService {
  @override
  Future<List<Medication>> getMedications({bool? isActive}) async {
    return [
      Medication(id: 1, name: 'Парацетамол', type: MedicationType.medicine,
                 isActive: true, createdAt: DateTime.now()),
      Medication(id: 2, name: 'Витамин C', type: MedicationType.vitamin,
                 isActive: true, createdAt: DateTime.now()),
      Medication(id: 3, name: 'Омега-3', type: MedicationType.supplement,
                 isActive: true, createdAt: DateTime.now()),
    ];
  }

  // ... остальные методы
}
```

Тестирование виджета с провайдерами:

```dart
testWidgets('DashboardScreen показывает список приёмов', (tester) async {
  await tester.pumpWidget(
    ProviderScope(
      overrides: [
        // Подменяем провайдер на конкретные данные
        todayIntakesProvider.overrideWith((ref) async {
          return [
            TodayIntake(
              scheduleId: 1,
              medicationName: 'Парацетамол',
              scheduledTime: '10:00',
              status: IntakeStatus.pending,
            ),
          ];
        }),
      ],
      child: const MaterialApp(home: DashboardScreen()),
    ),
  );

  // Ждём загрузки
  await tester.pumpAndSettle();

  // Проверяем, что лекарство отображается
  expect(find.text('Парацетамол'), findsOneWidget);
  expect(find.text('10:00'), findsOneWidget);
  expect(find.text('Принял'), findsOneWidget);
});
```

Тестирование StateNotifier:

```dart
test('AuthNotifier.login() устанавливает пользователя', () async {
  final container = ProviderContainer(
    overrides: [
      storageServiceProvider.overrideWithValue(FakeStorageService()),
      apiServiceProvider.overrideWithValue(FakeApiService()),
    ],
  );

  final notifier = container.read(authProvider.notifier);

  // До входа
  expect(container.read(authProvider).value, isNull);

  // Входим
  await notifier.login('test@example.com', 'password123');

  // После входа
  expect(container.read(authProvider).value, isNotNull);

  container.dispose();
});

test('AuthNotifier.login() обрабатывает ошибку', () async {
  final container = ProviderContainer(
    overrides: [
      storageServiceProvider.overrideWithValue(FakeStorageService()),
      apiServiceProvider.overrideWithValue(
        FailingApiService(),  // Этот API всегда возвращает ошибку
      ),
    ],
  );

  final notifier = container.read(authProvider.notifier);
  await notifier.login('test@example.com', 'wrong');

  // Должна быть ошибка
  expect(container.read(authProvider).hasError, isTrue);

  container.dispose();
});
```

---

## Анти-паттерны

### Анти-паттерн 1: Бизнес-логика в виджетах

```dart
// ПЛОХО: виджет сам делает HTTP запрос, парсит данные, управляет состоянием
class MedicationsScreen extends StatefulWidget {
  @override
  State<MedicationsScreen> createState() => _State();
}

class _State extends State<MedicationsScreen> {
  List<Medication> meds = [];

  void _load() async {
    final response = await Dio().get('/medications',
      options: Options(headers: {'Authorization': 'Bearer $token'}),
    );
    setState(() {
      meds = (response.data as List)
          .map((j) => Medication.fromJson(j))
          .toList();
    });
  }

  void _delete(int id) async {
    await Dio().delete('/medications/$id',
      options: Options(headers: {'Authorization': 'Bearer $token'}),
    );
    setState(() {
      meds.removeWhere((m) => m.id == id);
    });
  }
}

// ХОРОШО: виджет только отображает и делегирует
class MedicationsScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final medsAsync = ref.watch(medicationsProvider);
    return medsAsync.when(
      data: (meds) => ListView(...),
      loading: () => CircularProgressIndicator(),
      error: (e, _) => Text('$e'),
    );
  }
}
```

### Анти-паттерн 2: Слишком много setState

```dart
// ПЛОХО: огромный StatefulWidget с кучей переменных
class _DashboardState extends State<Dashboard> {
  List<Medication> medications = [];
  List<TodayIntake> intakes = [];
  bool isMedsLoading = true;
  bool isIntakesLoading = true;
  String? medsError;
  String? intakesError;
  User? user;
  bool isUserLoading = true;
  ThemeMode theme = ThemeMode.system;
  int selectedTab = 0;
  // ... и так далее -- 15+ переменных

  @override
  void initState() {
    super.initState();
    _loadMedications();
    _loadIntakes();
    _loadUser();
  }
  // ... 200 строк логики загрузки и обновления
}

// ХОРОШО: каждый фрагмент состояния в своём провайдере
// В виджете -- минимум кода
class DashboardScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final intakes = ref.watch(todayIntakesProvider);
    return intakes.when(...);
  }
}
```

### Анти-паттерн 3: Провайдер-бог (God Provider)

```dart
// ПЛОХО: один провайдер управляет всем
class AppStateNotifier extends StateNotifier<AppState> {
  AppStateNotifier() : super(AppState.initial());

  void login(...) { ... }
  void logout() { ... }
  void loadMedications() { ... }
  void createMedication(...) { ... }
  void deleteMedication(...) { ... }
  void loadIntakes() { ... }
  void markIntake(...) { ... }
  void changeTheme(...) { ... }
  void updateProfile(...) { ... }
  // 500+ строк...
}

// ХОРОШО: каждый провайдер -- одна ответственность
final authProvider = StateNotifierProvider<AuthNotifier, ...>(...);
final medicationsProvider = FutureProvider.autoDispose<...>(...);
final todayIntakesProvider = FutureProvider.autoDispose<...>(...);
final createMedicationProvider = Provider<...>(...);
final markIntakeProvider = Provider<...>(...);
```

### Анти-паттерн 4: Циклические зависимости

```dart
// ПЛОХО: провайдер A зависит от B, B зависит от A
final providerA = Provider<int>((ref) {
  return ref.watch(providerB) + 1;  // Зависит от B
});

final providerB = Provider<int>((ref) {
  return ref.watch(providerA) + 1;  // Зависит от A -- ЦИКЛ!
});
// Riverpod обнаружит это и выбросит StackOverflowError

// ХОРОШО: однонаправленные зависимости
// A -> B -> C (без обратных ссылок)
final providerC = Provider<int>((ref) => 1);
final providerB = Provider<int>((ref) => ref.watch(providerC) + 1);
final providerA = Provider<int>((ref) => ref.watch(providerB) + 1);
```

### Анти-паттерн 5: Мутация состояния вместо создания нового

```dart
// ПЛОХО: мутируем существующий список
class CartNotifier extends StateNotifier<List<CartItem>> {
  CartNotifier() : super([]);

  void addItem(CartItem item) {
    state.add(item);  // Мутация! Riverpod не заметит изменения!
    // state -- тот же объект, Riverpod не увидит разницу
  }
}

// ХОРОШО: создаём новый список
class CartNotifier extends StateNotifier<List<CartItem>> {
  CartNotifier() : super([]);

  void addItem(CartItem item) {
    state = [...state, item];  // Новый список! Riverpod заметит.
  }
}
```

---

## Лучшие практики

### Практика 1: Один провайдер -- одна ответственность

Каждый провайдер должен отвечать за **одну вещь**:

```dart
// Хорошая организация:
final authProvider = ...;          // Только авторизация
final medicationsProvider = ...;   // Только список лекарств
final todayIntakesProvider = ...;  // Только сегодняшние приёмы
final createMedicationProvider = ...; // Только создание лекарства
final markIntakeProvider = ...;    // Только отметка приёма
```

### Практика 2: Организация файлов по фичам

```
  mobile/lib/
  +-- providers/
  |   +-- providers.dart              # Корневые (сервисы)
  |
  +-- features/
  |   +-- auth/
  |   |   +-- providers/
  |   |   |   +-- auth_provider.dart  # authProvider, AuthNotifier
  |   |   +-- presentation/
  |   |       +-- screens/
  |   |           +-- auth_screen.dart
  |   |
  |   +-- medications/
  |   |   +-- providers/
  |   |   |   +-- medications_provider.dart  # medicationsProvider, create, delete
  |   |   +-- presentation/
  |   |       +-- screens/
  |   |       |   +-- medications_screen.dart
  |   |       +-- widgets/
  |   |           +-- add_medication_dialog.dart
  |   |
  |   +-- dashboard/
  |       +-- providers/
  |       |   +-- dashboard_provider.dart  # todayIntakesProvider, markIntake
  |       +-- presentation/
  |           +-- screens/
  |               +-- dashboard_screen.dart
```

Каждая фича -- самодостаточный модуль со своими провайдерами и экранами.

### Практика 3: Провайдеры для действий возвращают функции

В IsterApp используется элегантный паттерн: Provider, возвращающий функцию,
для одноразовых действий:

```dart
// Вместо отдельного StateNotifier для CRUD-операций
// используем Provider, который возвращает функцию

final createMedicationProvider = Provider<Future<Medication> Function(MedicationCreate)>(
  (ref) {
    return (data) async {
      final api = ref.read(apiServiceProvider);
      final medication = await api.createMedication(data);
      ref.invalidate(medicationsProvider);
      return medication;
    };
  },
);

// Использование:
onPressed: () async {
  final create = ref.read(createMedicationProvider);
  await create(MedicationCreate(name: 'Омега-3', type: MedicationType.supplement));
}
```

Преимущества:
- Не нужен отдельный StateNotifier для каждого действия
- Автоматическая инвалидация кэша
- Простое использование в UI

### Практика 4: autoDispose для экранных данных

```dart
// Данные экрана -- autoDispose (освобождаются при уходе)
final medicationsProvider = FutureProvider.autoDispose<List<Medication>>(...);
final todayIntakesProvider = FutureProvider.autoDispose<List<TodayIntake>>(...);

// Сервисы -- без autoDispose (живут всегда)
final storageServiceProvider = Provider<StorageService>(...);
final apiServiceProvider = Provider<ApiService>(...);

// Авторизация -- без autoDispose (нужна всегда)
final authProvider = StateNotifierProvider<AuthNotifier, AsyncValue<User?>>(...);
```

### Практика 5: Комбинирование для вычисляемых данных

```dart
// Вычисляемый провайдер: статистика на основе приёмов
final intakeStatsProvider = Provider.autoDispose<IntakeStats>((ref) {
  final intakesAsync = ref.watch(todayIntakesProvider);

  return intakesAsync.when(
    data: (intakes) {
      final total = intakes.length;
      final taken = intakes.where((i) => i.status == IntakeStatus.taken).length;
      final pending = intakes.where((i) => i.status == IntakeStatus.pending).length;

      return IntakeStats(
        total: total,
        taken: taken,
        pending: pending,
        completionPercent: total > 0 ? (taken / total * 100).round() : 0,
      );
    },
    loading: () => IntakeStats.empty(),
    error: (_, __) => IntakeStats.empty(),
  );
});
```

---

## Пример из IsterApp

### Полная архитектура

Давайте соберём всё вместе и посмотрим на полную архитектуру IsterApp:

```
  +=======================================================+
  |                        UI LAYER                        |
  |                                                         |
  |  main.dart                                              |
  |    +-- ProviderScope                                    |
  |        +-- IsterApp (ConsumerWidget)                    |
  |            ref.watch(authProvider)                       |
  |            |                                            |
  |            +-- AuthScreen (ConsumerStatefulWidget)       |
  |            |   ref.read(authProvider.notifier)           |
  |            |   setState для локальных _isLogin,          |
  |            |   _isLoading, _emailController              |
  |            |                                            |
  |            +-- DashboardScreen (ConsumerWidget)          |
  |                ref.watch(todayIntakesProvider)           |
  |                ref.read(authProvider.notifier).logout()  |
  |                ref.invalidate(todayIntakesProvider)      |
  |                |                                        |
  |                +-- _IntakeCard (ConsumerWidget)          |
  |                |   ref.read(markIntakeProvider)          |
  |                |                                        |
  |                +-- MedicationsScreen (ConsumerWidget)    |
  |                    ref.watch(medicationsProvider)        |
  |                    ref.read(createMedicationProvider)    |
  |                    ref.read(deleteMedicationProvider)    |
  |                    ref.invalidate(medicationsProvider)   |
  +=======================================================+
                              |
  +=======================================================+
  |                    PROVIDER LAYER                      |
  |                                                         |
  |  providers/providers.dart (корневые):                   |
  |    storageServiceProvider  --> StorageService            |
  |    apiServiceProvider      --> ApiService(storage)       |
  |                                                         |
  |  features/auth/providers/:                              |
  |    authProvider --> AuthNotifier(ref)                    |
  |      state: AsyncValue<User?>                           |
  |      methods: login, register, logout, _checkAuth       |
  |                                                         |
  |  features/medications/providers/:                       |
  |    medicationsProvider     --> api.getMedications()      |
  |    createMedicationProvider --> (data) => api.create()   |
  |    deleteMedicationProvider --> (id) => api.delete()     |
  |                                                         |
  |  features/dashboard/providers/:                         |
  |    todayIntakesProvider --> api.getTodayIntakes()        |
  |    markIntakeProvider   --> (id, status) => api.record() |
  +=======================================================+
                              |
  +=======================================================+
  |                    SERVICE LAYER                       |
  |                                                         |
  |  services/api_service.dart:                             |
  |    ApiService(StorageService)                           |
  |    - login(email, password)                             |
  |    - register(email, password)                          |
  |    - logout()                                           |
  |    - getMedications(isActive?)                           |
  |    - createMedication(data)                             |
  |    - deleteMedication(id)                               |
  |    - getTodayIntakes()                                  |
  |    - recordIntake(data)                                 |
  |                                                         |
  |  services/storage_service.dart:                         |
  |    StorageService                                       |
  |    - saveTokens(access, refresh)                        |
  |    - getAccessToken()                                   |
  |    - hasTokens()                                        |
  |    - clearTokens()                                      |
  +=======================================================+
                              |
  +=======================================================+
  |                  DATA SOURCE LAYER                     |
  |                                                         |
  |  Backend API (FastAPI):                                 |
  |    POST /api/v1/auth/login                              |
  |    POST /api/v1/auth/register                           |
  |    GET  /api/v1/medications                             |
  |    POST /api/v1/medications                             |
  |    DELETE /api/v1/medications/{id}                       |
  |    GET  /api/v1/intakes/today                           |
  |    POST /api/v1/intakes                                 |
  |                                                         |
  |  flutter_secure_storage:                                |
  |    Хранение JWT токенов                                 |
  +=======================================================+
```

### Граф зависимостей провайдеров

```
  flutter_secure_storage
         |
  storageServiceProvider (Provider)
         |
  apiServiceProvider (Provider)
         |
    +----+--------+----------+
    |              |          |
    v              v          v
  authProvider   medications  todayIntakes
  (StateNotifier  Provider   Provider
   Provider)       |          |
                   |          |
              +----+----+    +----+
              |         |    |    |
              v         v    v    v
           create    delete  markIntake
           Provider  Provider Provider
```

### Поток данных: от запуска до отображения

```
  Запуск приложения:

  1. main.dart: ProviderScope создан
  2. IsterApp: ref.watch(authProvider) -- authProvider создаётся
  3. AuthNotifier constructor:
     - state = AsyncValue.loading()
     - _checkAuth() запущен
  4. IsterApp.build(): authState.when(loading: ...) -> CircularProgressIndicator
  5. _checkAuth() завершился:
     - storage.hasTokens() == true
     - state = AsyncValue.data(user)
  6. IsterApp.build() перевызван (watch!):
     - authState.when(data: (user) => user != null -> DashboardScreen)
  7. DashboardScreen: ref.watch(todayIntakesProvider) -- провайдер создаётся
  8. todayIntakesProvider:
     - api.getTodayIntakes() запущен
     - AsyncValue.loading() -> CircularProgressIndicator
  9. Данные получены:
     - AsyncValue.data([intake1, intake2])
  10. DashboardScreen.build() перевызван:
      - intakesAsync.when(data: (intakes) -> ListView)
  11. Пользователь видит список приёмов
```

---

## Частые ошибки

### Ошибка 1: Прямой доступ к сервисам из UI

```dart
// ПЛОХО: виджет напрямую использует ApiService
class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final api = ref.read(apiServiceProvider);  // Получил сервис
    // api.getMedications() -- вызвал напрямую -- нет кэша, нет AsyncValue!
  }
}

// ХОРОШО: виджет использует провайдер, который использует сервис
class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final medsAsync = ref.watch(medicationsProvider);  // Через провайдер
    // Есть кэш, AsyncValue, автоматические обновления!
  }
}
```

### Ошибка 2: Хранение навигации в провайдере

```dart
// ПЛОХО: провайдер управляет навигацией
class AuthNotifier extends StateNotifier<AsyncValue<User?>> {
  final BuildContext context;  // Нельзя! Провайдер не должен знать о UI

  void login(...) async {
    // ...
    Navigator.of(context).pushReplacement(...);  // Нет!
  }
}

// ХОРОШО: навигация управляется реактивно через состояние
// В app.dart:
authState.when(
  data: (user) => user != null ? DashboardScreen() : AuthScreen(),
  // Навигация происходит автоматически при изменении состояния
);
```

### Ошибка 3: Не использовать overrides в тестах

```dart
// ПЛОХО: тест делает реальные HTTP запросы
test('test', () {
  final container = ProviderContainer();
  final meds = await container.read(medicationsProvider.future);
  // Тест зависит от сервера! Может упасть из-за сети.
});

// ХОРОШО: подменяем API на фейковый
test('test', () {
  final container = ProviderContainer(
    overrides: [
      apiServiceProvider.overrideWithValue(FakeApiService()),
    ],
  );
  final meds = await container.read(medicationsProvider.future);
  // Тест предсказуемый и быстрый!
});
```

---

## Практика

### Задание 1: Спроектируйте архитектуру

Вы добавляете в IsterApp новую функцию: **"Экран профиля"**. На экране
отображается:
- Имя и email пользователя
- Дата регистрации
- Общее количество лекарств
- Процент принятых лекарств за неделю
- Кнопка "Выйти"
- Кнопка "Редактировать профиль"

Спроектируйте:
1. Какие провайдеры нужны?
2. Какие типы провайдеров использовать?
3. Какие зависимости между провайдерами?
4. Какая файловая структура?

<details>
<summary>Возможный ответ</summary>

Провайдеры:

```dart
// 1. Профиль пользователя -- загрузка из API
final userProfileProvider = FutureProvider.autoDispose<UserProfile>((ref) async {
  final api = ref.read(apiServiceProvider);
  return api.getUserProfile();
});

// 2. Статистика за неделю -- загрузка из API
final weeklyStatsProvider = FutureProvider.autoDispose<WeeklyStats>((ref) async {
  final api = ref.read(apiServiceProvider);
  return api.getWeeklyStats();
});

// 3. Обновление профиля -- функция-действие
final updateProfileProvider = Provider<Future<void> Function(ProfileUpdate)>((ref) {
  return (data) async {
    final api = ref.read(apiServiceProvider);
    await api.updateProfile(data);
    ref.invalidate(userProfileProvider);  // Обновить профиль
  };
});

// 4. Количество лекарств -- вычисляемое из medicationsProvider
final totalMedicationsCountProvider = Provider.autoDispose<int>((ref) {
  final medsAsync = ref.watch(medicationsProvider);
  return medsAsync.value?.length ?? 0;
});
```

Зависимости:
```
  apiServiceProvider
    |
    +-- userProfileProvider
    +-- weeklyStatsProvider
    +-- updateProfileProvider --> invalidate(userProfileProvider)

  medicationsProvider --> totalMedicationsCountProvider
  authProvider --> (для logout)
```

Файловая структура:
```
  features/profile/
    providers/
      profile_provider.dart
    presentation/
      screens/
        profile_screen.dart
      widgets/
        stats_card.dart
        profile_form.dart
```

</details>

### Задание 2: Напишите тест для провайдера

Напишите тест для `createMedicationProvider`. Проверьте, что:
1. Лекарство создаётся через API
2. После создания `medicationsProvider` инвалидируется

<details>
<summary>Возможный ответ</summary>

```dart
class MockApiService extends ApiService {
  bool createCalled = false;
  MedicationCreate? lastCreateData;

  MockApiService() : super(FakeStorageService());

  @override
  Future<Medication> createMedication(MedicationCreate data) async {
    createCalled = true;
    lastCreateData = data;
    return Medication(
      id: 99,
      name: data.name,
      type: data.type,
      isActive: true,
      createdAt: DateTime.now(),
    );
  }

  @override
  Future<List<Medication>> getMedications({bool? isActive}) async {
    return [];
  }
}

test('createMedicationProvider создаёт лекарство и инвалидирует список', () async {
  final mockApi = MockApiService();

  final container = ProviderContainer(
    overrides: [
      apiServiceProvider.overrideWithValue(mockApi),
    ],
  );

  // Загружаем список (чтобы убедиться, что он кэширован)
  await container.read(medicationsProvider.future);

  // Создаём лекарство
  final create = container.read(createMedicationProvider);
  final result = await create(
    MedicationCreate(name: 'Тест', type: MedicationType.medicine),
  );

  // Проверяем
  expect(mockApi.createCalled, isTrue);
  expect(mockApi.lastCreateData?.name, 'Тест');
  expect(result.name, 'Тест');
  expect(result.id, 99);

  container.dispose();
});
```

</details>

### Задание 3: Рефакторинг

Вот код с плохой архитектурой. Отрефакторьте его, применив правильные паттерны:

```dart
class HistoryScreen extends StatefulWidget {
  @override
  State<HistoryScreen> createState() => _HistoryScreenState();
}

class _HistoryScreenState extends State<HistoryScreen> {
  List<Map<String, dynamic>> history = [];
  bool loading = true;
  String period = 'week';

  @override
  void initState() {
    super.initState();
    _load();
  }

  void _load() async {
    setState(() => loading = true);
    try {
      final prefs = await SharedPreferences.getInstance();
      final token = prefs.getString('token');
      final resp = await Dio().get(
        'http://localhost:8000/api/v1/intakes/history?period=$period',
        options: Options(headers: {'Authorization': 'Bearer $token'}),
      );
      setState(() {
        history = List<Map<String, dynamic>>.from(resp.data);
        loading = false;
      });
    } catch (e) {
      setState(() => loading = false);
    }
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        DropdownButton<String>(
          value: period,
          items: ['week', 'month', 'all'].map((p) =>
            DropdownMenuItem(value: p, child: Text(p))).toList(),
          onChanged: (v) {
            setState(() => period = v!);
            _load();
          },
        ),
        if (loading) CircularProgressIndicator(),
        if (!loading) ListView.builder(
          itemCount: history.length,
          itemBuilder: (_, i) => Text(history[i].toString()),
        ),
      ],
    );
  }
}
```

<details>
<summary>Возможный ответ</summary>

```dart
// 1. Провайдер для периода
final historyPeriodProvider = StateProvider<String>((ref) => 'week');

// 2. Провайдер для истории (зависит от периода)
final intakeHistoryProvider = FutureProvider.autoDispose<List<IntakeHistory>>(
  (ref) async {
    final period = ref.watch(historyPeriodProvider);
    final api = ref.read(apiServiceProvider);
    return api.getIntakeHistory(period: period);
  },
);

// 3. Виджет -- только отображение
class HistoryScreen extends ConsumerWidget {
  const HistoryScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final period = ref.watch(historyPeriodProvider);
    final historyAsync = ref.watch(intakeHistoryProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('История')),
      body: Column(
        children: [
          DropdownButton<String>(
            value: period,
            items: ['week', 'month', 'all']
                .map((p) => DropdownMenuItem(value: p, child: Text(p)))
                .toList(),
            onChanged: (v) {
              ref.read(historyPeriodProvider.notifier).state = v!;
              // Провайдер автоматически перезагрузится (watch на period)
            },
          ),
          Expanded(
            child: historyAsync.when(
              loading: () => const Center(child: CircularProgressIndicator()),
              error: (e, _) => Center(
                child: Column(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    Text('Ошибка: $e'),
                    FilledButton(
                      onPressed: () => ref.invalidate(intakeHistoryProvider),
                      child: const Text('Повторить'),
                    ),
                  ],
                ),
              ),
              data: (history) => ListView.builder(
                itemCount: history.length,
                itemBuilder: (_, i) => ListTile(
                  title: Text(history[i].medicationName),
                  subtitle: Text(history[i].date.toString()),
                  trailing: Icon(
                    history[i].status == IntakeStatus.taken
                        ? Icons.check_circle
                        : Icons.cancel,
                  ),
                ),
              ),
            ),
          ),
        ],
      ),
    );
  }
}
```

Что улучшилось:
- Нет прямых HTTP запросов в виджете
- Нет ручного управления loading/error
- Провайдер автоматически перезагружается при смене периода
- Есть обработка ошибок с кнопкой повтора
- Типобезопасность (IntakeHistory вместо Map)
- Легко тестировать (можно подменить apiServiceProvider)

</details>

---

## Что дальше

Поздравляю! Вы прошли весь раздел "Управление состоянием". Давайте подведём
итоги всех пяти файлов:

**Файл 01 -- Проблема**: Поняли, зачем нужно управление состоянием, что такое
prop drilling и лишние перестроения, почему setState недостаточно.

**Файл 02 -- Riverpod введение**: Научились устанавливать Riverpod, использовать
ProviderScope, ref.watch(), ref.read(), ref.listen(), ref.invalidate().
Разобрали ConsumerWidget и ConsumerStatefulWidget.

**Файл 03 -- Типы провайдеров**: Изучили Provider, StateProvider, FutureProvider,
StreamProvider, StateNotifierProvider. Узнали про autoDispose, family
и комбинирование провайдеров.

**Файл 04 -- AsyncValue**: Освоили паттерн для асинхронных данных --
loading/data/error. Научились использовать .when(), .whenOrNull(), .maybeWhen()
и реализовывать оптимистичное обновление.

**Файл 05 -- Архитектура**: Собрали всё вместе -- слои приложения,
однонаправленный поток данных, тестирование, анти-паттерны и лучшие практики.

Дальше рекомендуется перейти к разделу **08-mobile-data** -- работа с данными
в мобильном приложении: локальная база данных (Drift), офлайн-режим,
синхронизация с сервером.
