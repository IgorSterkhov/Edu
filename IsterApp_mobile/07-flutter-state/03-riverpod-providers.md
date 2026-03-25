# Типы провайдеров в Riverpod

## Что вы узнаете

- Какие типы провайдеров существуют в Riverpod и чем они отличаются
- Когда использовать Provider, StateProvider, FutureProvider, StreamProvider и StateNotifierProvider
- Что такое NotifierProvider (Riverpod 2.0) и чем он лучше StateNotifierProvider
- Как работают модификаторы `.autoDispose` и `.family`
- Как комбинировать провайдеры (один зависит от другого)
- Как выбрать правильный тип провайдера для вашей задачи
- Как все эти типы используются в реальном коде IsterApp

---

## Простыми словами

### Аналогия: сотрудники в компании

Представьте, что провайдеры -- это сотрудники компании. У каждого своя
должность и обязанности:

```
  Provider               = Справочная. Знает факты. Спросил -- получил ответ.
                           Ответ не меняется.
                           Пример: "Какой адрес офиса?" -- "ул. Ленина, 1"

  StateProvider          = Секретарь с блокнотом. Записывает одно значение
                           и может его поменять по просьбе.
                           Пример: "Сейчас 22 градуса" -> "Поставь 24" -> "Ок, 24"

  FutureProvider         = Курьер. Вы сделали заказ -- он уехал и привёз
                           результат. Пока едет -- статус "в пути".
                           Пример: "Привези список лекарств из аптеки"

  StreamProvider         = Радио. Непрерывно передаёт данные. Вы просто
                           слушаете, и новые данные приходят сами.
                           Пример: "Обновления котировок каждую секунду"

  StateNotifierProvider  = Менеджер с бизнес-логикой. Хранит сложное
                           состояние и знает правила его изменения.
                           Пример: "Менеджер авторизации: может залогинить,
                                    разлогинить, проверить токен"
```

```
  +------------------------------------------------------------+
  |                    ОФИС ПРОВАЙДЕРОВ                          |
  |                                                              |
  |  [Справочная]   "API URL? -- http://localhost:8000"          |
  |                                                              |
  |  [Секретарь]    "Фильтр? -- 'все'" --> "'активные'" --> ... |
  |                                                              |
  |  [Курьер]       Загрузка... -> [Парацетамол, Витамин C]     |
  |                                                              |
  |  [Радио]        Сообщение1 -> Сообщение2 -> Сообщение3 ->  |
  |                                                              |
  |  [Менеджер]     login() -> checkAuth() -> logout()          |
  |                 state: loading -> user -> null               |
  +------------------------------------------------------------+
```

---

## Как это работает

### 1. Provider -- синхронное неизменяемое значение

**Provider** -- самый простой тип. Он возвращает значение, которое
**не меняется** (или меняется только при изменении зависимостей).

Идеален для:
- Сервисов (API клиент, хранилище, база данных)
- Конфигурации (URL, ключи, константы)
- Вычисляемых значений (зависящих от других провайдеров)

```dart
// Синтаксис:
final myProvider = Provider<ТипЗначения>((ref) {
  return значение;
});
```

Примеры из IsterApp:

```dart
// Сервис безопасного хранилища -- создаётся один раз
final storageServiceProvider = Provider<StorageService>((ref) {
  return StorageService();
});

// API сервис -- зависит от хранилища
final apiServiceProvider = Provider<ApiService>((ref) {
  final storage = ref.read(storageServiceProvider);
  return ApiService(storage);
});
```

Вычисляемое значение:

```dart
// Провайдер, который вычисляет количество непринятых лекарств
final pendingCountProvider = Provider<int>((ref) {
  final intakesAsync = ref.watch(todayIntakesProvider);
  return intakesAsync.when(
    data: (intakes) => intakes.where((i) => i.status == IntakeStatus.pending).length,
    loading: () => 0,
    error: (_, __) => 0,
  );
});
```

Визуально:

```
  storageServiceProvider
  +---------------------+
  | StorageService()    |  <-- создан один раз, живёт вечно
  +---------------------+
          |
          | ref.read(storageServiceProvider)
          v
  apiServiceProvider
  +---------------------+
  | ApiService(storage) |  <-- создан один раз, зависит от storage
  +---------------------+
```

### 2. StateProvider -- простое мутабельное значение

**StateProvider** хранит **одно значение**, которое можно менять извне.
Подходит для простых случаев: фильтр, выбранная вкладка, тема, счётчик.

```dart
// Синтаксис:
final myProvider = StateProvider<ТипЗначения>((ref) {
  return начальноеЗначение;
});
```

Примеры:

```dart
// Фильтр типа лекарств
final medicationFilterProvider = StateProvider<MedicationType?>((ref) {
  return null;  // null = показать все
});

// Выбранная тема
final themeModeProvider = StateProvider<ThemeMode>((ref) {
  return ThemeMode.system;
});

// Поисковый запрос
final searchQueryProvider = StateProvider<String>((ref) {
  return '';
});
```

Как менять значение:

```dart
// Способ 1: Прямое присвоение через .notifier
ref.read(medicationFilterProvider.notifier).state = MedicationType.medicine;

// Способ 2: Обновление на основе предыдущего значения
ref.read(counterProvider.notifier).update((current) => current + 1);
```

Пример использования в виджете:

```dart
class MedicationFilterChips extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // watch -- подписка на текущий фильтр
    final currentFilter = ref.watch(medicationFilterProvider);

    return Row(
      children: [
        FilterChip(
          label: Text('Все'),
          selected: currentFilter == null,
          onSelected: (_) {
            // read -- изменение фильтра
            ref.read(medicationFilterProvider.notifier).state = null;
          },
        ),
        FilterChip(
          label: Text('Лекарства'),
          selected: currentFilter == MedicationType.medicine,
          onSelected: (_) {
            ref.read(medicationFilterProvider.notifier).state =
                MedicationType.medicine;
          },
        ),
        FilterChip(
          label: Text('БАДы'),
          selected: currentFilter == MedicationType.supplement,
          onSelected: (_) {
            ref.read(medicationFilterProvider.notifier).state =
                MedicationType.supplement;
          },
        ),
      ],
    );
  }
}
```

### 3. FutureProvider -- асинхронные данные

**FutureProvider** загружает данные **асинхронно** (через Future). Возвращает
`AsyncValue<T>` -- специальный тип, который может быть в состоянии загрузки,
данных или ошибки.

```dart
// Синтаксис:
final myProvider = FutureProvider<ТипЗначения>((ref) async {
  return await загрузитьДанные();
});
```

Примеры из IsterApp:

```dart
// Загрузка списка лекарств
final medicationsProvider = FutureProvider.autoDispose<List<Medication>>(
  (ref) async {
    final api = ref.read(apiServiceProvider);
    return api.getMedications(isActive: true);
  },
);

// Загрузка сегодняшних приёмов
final todayIntakesProvider = FutureProvider.autoDispose<List<TodayIntake>>(
  (ref) async {
    final api = ref.read(apiServiceProvider);
    return api.getTodayIntakes();
  },
);
```

В виджете FutureProvider используется через `.when()`:

```dart
class MedicationsScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final medicationsAsync = ref.watch(medicationsProvider);

    return medicationsAsync.when(
      data: (medications) {
        // Данные загружены -- показываем список
        return ListView.builder(
          itemCount: medications.length,
          itemBuilder: (_, index) => Text(medications[index].name),
        );
      },
      loading: () {
        // Идёт загрузка -- показываем индикатор
        return const Center(child: CircularProgressIndicator());
      },
      error: (error, stackTrace) {
        // Ошибка -- показываем сообщение
        return Center(child: Text('Ошибка: $error'));
      },
    );
  }
}
```

Визуально жизненный цикл FutureProvider:

```
  medicationsProvider создан
         |
         v
  +-------------------+
  | AsyncValue.loading |  <-- Future ещё не завершён
  +-------------------+
         |
         | await api.getMedications()
         |
    +----+----+
    |         |
    v         v
  Успех     Ошибка
    |         |
    v         v
  +--------+  +-------------------+
  | .data   |  | .error             |
  | [...]   |  | "Connection refused"|
  +--------+  +-------------------+
```

### 4. StreamProvider -- потоковые данные

**StreamProvider** подписывается на **поток** (Stream) -- данные, которые
приходят непрерывно. Как радио: вы слушаете, и новые данные приходят сами.

```dart
// Синтаксис:
final myProvider = StreamProvider<ТипЗначения>((ref) {
  return потокДанных;
});
```

Примеры использования:

```dart
// WebSocket: обновления в реальном времени
final liveIntakesProvider = StreamProvider<List<TodayIntake>>((ref) {
  final api = ref.read(apiServiceProvider);
  return api.watchTodayIntakes();  // Возвращает Stream
});

// Firebase Firestore: реактивные данные
final userProvider = StreamProvider<User>((ref) {
  return FirebaseFirestore.instance
      .collection('users')
      .doc(userId)
      .snapshots()
      .map((doc) => User.fromJson(doc.data()!));
});

// Таймер: обновление каждую минуту
final clockProvider = StreamProvider<DateTime>((ref) {
  return Stream.periodic(
    const Duration(minutes: 1),
    (_) => DateTime.now(),
  );
});
```

В IsterApp пока нет StreamProvider, но он может пригодиться для уведомлений
в реальном времени или отслеживания статуса подключения.

Использование в виджете идентично FutureProvider:

```dart
final clockAsync = ref.watch(clockProvider);
clockAsync.when(
  data: (time) => Text('Сейчас: ${time.hour}:${time.minute}'),
  loading: () => Text('...'),
  error: (e, _) => Text('Ошибка'),
);
```

### 5. StateNotifierProvider -- сложное состояние с логикой

**StateNotifierProvider** -- самый мощный тип. Он связывает **StateNotifier**
(класс с бизнес-логикой) с Riverpod. Используется, когда состояние сложное
и есть несколько способов его изменить.

```dart
// Синтаксис:
final myProvider = StateNotifierProvider<МойNotifier, ТипСостояния>((ref) {
  return МойNotifier(ref);
});

class МойNotifier extends StateNotifier<ТипСостояния> {
  МойNotifier(this._ref) : super(начальноеСостояние);

  final Ref _ref;

  void метод1() {
    state = новоеСостояние;  // Изменение состояния
  }

  Future<void> метод2() async {
    // Асинхронная логика
  }
}
```

Пример из IsterApp -- авторизация:

```dart
// Провайдер авторизации
final authProvider = StateNotifierProvider<AuthNotifier, AsyncValue<User?>>(
  (ref) {
    return AuthNotifier(ref);
  },
);

// Нотифаер -- класс с бизнес-логикой авторизации
class AuthNotifier extends StateNotifier<AsyncValue<User?>> {
  final Ref _ref;

  // Начальное состояние: loading (проверяем токен)
  AuthNotifier(this._ref) : super(const AsyncValue.loading()) {
    _checkAuth();
  }

  // Проверка существующей авторизации при запуске
  Future<void> _checkAuth() async {
    final storage = _ref.read(storageServiceProvider);
    final hasTokens = await storage.hasTokens();
    state = AsyncValue.data(hasTokens ? const _PlaceholderUser() : null);
  }

  // Вход
  Future<void> login(String email, String password) async {
    state = const AsyncValue.loading();        // 1. Показываем загрузку
    try {
      final api = _ref.read(apiServiceProvider);
      await api.login(email, password);         // 2. Отправляем запрос
      state = const AsyncValue.data(_PlaceholderUser());  // 3. Успех!
    } catch (e, st) {
      state = AsyncValue.error(e, st);          // 3. Ошибка!
    }
  }

  // Регистрация
  Future<void> register(String email, String password) async {
    state = const AsyncValue.loading();
    try {
      final api = _ref.read(apiServiceProvider);
      await api.register(email, password);
      await api.login(email, password);         // Сразу входим
      state = const AsyncValue.data(_PlaceholderUser());
    } catch (e, st) {
      state = AsyncValue.error(e, st);
    }
  }

  // Выход
  Future<void> logout() async {
    try {
      final api = _ref.read(apiServiceProvider);
      await api.logout();
    } finally {
      state = const AsyncValue.data(null);      // user = null = не авторизован
    }
  }
}
```

Использование в виджете:

```dart
class IsterApp extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Получаем ЗНАЧЕНИЕ (состояние)
    final authState = ref.watch(authProvider);

    return MaterialApp(
      home: authState.when(
        data: (user) => user != null ? DashboardScreen() : AuthScreen(),
        loading: () => LoadingScreen(),
        error: (_, __) => AuthScreen(),
      ),
    );
  }
}

class AuthScreen extends ConsumerStatefulWidget {
  // ...
  Future<void> _submit() async {
    // Получаем NOTIFIER (объект с методами)
    final notifier = ref.read(authProvider.notifier);
    await notifier.login(email, password);
  }
}
```

Визуально:

```
  AuthNotifier (бизнес-логика)        authProvider (состояние)
  +----------------------------+      +------------------------+
  | login(email, password)     | ---> | AsyncValue.loading()   |
  |   state = loading          |      +------------------------+
  |   await api.login(...)     |               |
  |   state = data(user)       | ---> +------------------------+
  +----------------------------+      | AsyncValue.data(User)  |
  | logout()                   |      +------------------------+
  |   await api.logout()       |               |
  |   state = data(null)       | ---> +------------------------+
  +----------------------------+      | AsyncValue.data(null)  |
                                      +------------------------+
                                               |
                                      (все виджеты с watch
                                       перестраиваются)
```

### 6. NotifierProvider (Riverpod 2.0) -- новый стиль

Начиная с Riverpod 2.0, появился **NotifierProvider** -- улучшенная версия
StateNotifierProvider. Основное отличие: `ref` доступен через свойство класса,
а не через конструктор.

```dart
// Старый стиль (StateNotifierProvider) -- работает, но устаревает
class AuthNotifier extends StateNotifier<AsyncValue<User?>> {
  final Ref _ref;                    // ref передаётся в конструктор
  AuthNotifier(this._ref) : super(const AsyncValue.loading());
}

// Новый стиль (Riverpod 2.0) -- рекомендуемый
class AuthNotifier extends Notifier<AsyncValue<User?>> {
  @override
  AsyncValue<User?> build() {        // build() вместо конструктора
    _checkAuth();
    return const AsyncValue.loading();
  }

  // ref доступен как свойство класса (не нужен конструктор)
  Future<void> login(String email, String password) async {
    state = const AsyncValue.loading();
    try {
      final api = ref.read(apiServiceProvider);  // ref -- уже доступен!
      await api.login(email, password);
      state = const AsyncValue.data(user);
    } catch (e, st) {
      state = AsyncValue.error(e, st);
    }
  }
}

// Объявление провайдера -- немного другой синтаксис
final authProvider = NotifierProvider<AuthNotifier, AsyncValue<User?>>(
  AuthNotifier.new,
);
```

В IsterApp используется классический стиль (StateNotifierProvider), но
при рефакторинге рекомендуется переходить на NotifierProvider.

Также существуют:
- `AsyncNotifierProvider` -- для асинхронной инициализации
- `StreamNotifierProvider` -- для потоковых данных

### Модификатор .autoDispose -- автоматическая очистка

Модификатор `.autoDispose` говорит провайдеру: "Когда ни один виджет тебя
не слушает -- очистись и освободи ресурсы."

```dart
// БЕЗ autoDispose: данные кэшируются навсегда
final medicationsProvider = FutureProvider<List<Medication>>((ref) async {
  return api.getMedications();
  // Загрузится один раз и будет жить в памяти до конца приложения
});

// С autoDispose: данные очищаются когда экран закрыт
final medicationsProvider = FutureProvider.autoDispose<List<Medication>>((ref) async {
  return api.getMedications();
  // Когда пользователь уйдёт с экрана -- данные освободятся
  // Когда вернётся -- загрузятся заново
});
```

Когда использовать autoDispose:

```
  Ситуация                              | autoDispose?
  --------------------------------------|-------------
  Данные экрана (список лекарств)       | Да
  Данные формы (поиск, фильтр)          | Да
  Глобальный сервис (API, storage)      | Нет
  Авторизация (нужна всегда)            | Нет
  WebSocket подключение                 | Да
```

В IsterApp:

```dart
// autoDispose: список лекарств очистится при уходе с экрана
final medicationsProvider = FutureProvider.autoDispose<List<Medication>>(...);

// autoDispose: сегодняшние приёмы очистятся при уходе с экрана
final todayIntakesProvider = FutureProvider.autoDispose<List<TodayIntake>>(...);

// БЕЗ autoDispose: сервисы живут всё время работы приложения
final storageServiceProvider = Provider<StorageService>(...);
final apiServiceProvider = Provider<ApiService>(...);
```

Дополнительно, с autoDispose можно использовать `ref.keepAlive()`:

```dart
final medicationsProvider = FutureProvider.autoDispose<List<Medication>>((ref) async {
  // Сохранить данные в кэше на 5 минут после ухода с экрана
  final link = ref.keepAlive();

  // Через 5 минут разрешить очистку
  final timer = Timer(const Duration(minutes: 5), () {
    link.close();
  });

  ref.onDispose(() => timer.cancel());

  final api = ref.read(apiServiceProvider);
  return api.getMedications(isActive: true);
});
```

### Модификатор .family -- параметризованные провайдеры

`.family` позволяет создавать **параметризованные** провайдеры -- провайдеры,
которые принимают аргумент.

```dart
// Без family: один провайдер для всех лекарств
final medicationsProvider = FutureProvider.autoDispose<List<Medication>>(...);

// С family: отдельный провайдер для каждого ID лекарства
final medicationByIdProvider = FutureProvider.autoDispose
    .family<Medication, int>((ref, id) async {
  final api = ref.read(apiServiceProvider);
  return api.getMedication(id);
});
```

Использование в виджете:

```dart
class MedicationDetailScreen extends ConsumerWidget {
  final int medicationId;
  const MedicationDetailScreen({required this.medicationId});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Передаём ID как параметр
    final medicationAsync = ref.watch(medicationByIdProvider(medicationId));

    return medicationAsync.when(
      data: (med) => Text(med.name),
      loading: () => CircularProgressIndicator(),
      error: (e, _) => Text('Ошибка: $e'),
    );
  }
}
```

Другие примеры использования family:

```dart
// История приёмов за определённый период
final intakeHistoryProvider = FutureProvider.autoDispose
    .family<List<Intake>, DateRange>((ref, range) async {
  final api = ref.read(apiServiceProvider);
  return api.getIntakeHistory(from: range.start, to: range.end);
});

// Расписание для конкретного лекарства
final scheduleProvider = FutureProvider.autoDispose
    .family<List<Schedule>, int>((ref, medicationId) async {
  final api = ref.read(apiServiceProvider);
  return api.getSchedules(medicationId: medicationId);
});
```

Визуально:

```
  medicationByIdProvider(1)  -->  Medication(id: 1, name: "Парацетамол")
  medicationByIdProvider(2)  -->  Medication(id: 2, name: "Витамин C")
  medicationByIdProvider(3)  -->  Medication(id: 3, name: "Омега-3")

  Каждый вызов с разным ID -- это ОТДЕЛЬНЫЙ провайдер
  со своим состоянием (loading/data/error)
```

### Комбинирование провайдеров

Провайдеры могут зависеть друг от друга. Это мощная техника:

```dart
// Провайдер 1: фильтр по типу
final filterProvider = StateProvider<MedicationType?>((ref) => null);

// Провайдер 2: все лекарства
final medicationsProvider = FutureProvider.autoDispose<List<Medication>>(
  (ref) async {
    final api = ref.read(apiServiceProvider);
    return api.getMedications(isActive: true);
  },
);

// Провайдер 3: ОТФИЛЬТРОВАННЫЕ лекарства (комбинирует 1 и 2)
final filteredMedicationsProvider = Provider.autoDispose<AsyncValue<List<Medication>>>(
  (ref) {
    final filter = ref.watch(filterProvider);        // Зависит от фильтра
    final medsAsync = ref.watch(medicationsProvider); // Зависит от списка

    return medsAsync.whenData((medications) {
      if (filter == null) return medications;          // Нет фильтра -- все
      return medications.where((m) => m.type == filter).toList();
    });
  },
);
```

Цепочка зависимостей в IsterApp:

```
  storageServiceProvider
         |
         v
  apiServiceProvider -------+--------+
         |                  |        |
         v                  v        v
  authProvider    medicationsProvider  todayIntakesProvider
                        |                    |
                        v                    v
              createMedicationProvider  markIntakeProvider
              deleteMedicationProvider
```

---

## Таблица: какой провайдер для какой задачи

```
  Задача                          | Тип провайдера          | Пример
  --------------------------------|-------------------------|---------------------------
  Сервис / зависимость            | Provider                | storageServiceProvider
  Конфигурация                    | Provider                | apiConfigProvider
  Вычисляемое значение            | Provider                | pendingCountProvider
  Простой переключатель           | StateProvider            | filterProvider
  Счётчик                         | StateProvider            | pageIndexProvider
  Загрузка из API                 | FutureProvider           | medicationsProvider
  Загрузка по ID                  | FutureProvider.family    | medicationByIdProvider
  WebSocket / realtime            | StreamProvider           | liveUpdatesProvider
  Firebase Firestore              | StreamProvider           | userDocProvider
  Авторизация                     | StateNotifierProvider    | authProvider
  Корзина покупок                 | StateNotifierProvider    | cartProvider
  Форма с валидацией              | StateNotifierProvider    | formProvider
  Функция-действие                | Provider (возвращает    | createMedicationProvider
                                  |  функцию)               | markIntakeProvider
```

Правила выбора:

```
  Данные НЕ меняются из UI?
  |
  +-- Да --> Данные загружаются асинхронно?
  |          |
  |          +-- Да --> Данные приходят потоком?
  |          |          |
  |          |          +-- Да  --> StreamProvider
  |          |          +-- Нет --> FutureProvider
  |          |
  |          +-- Нет --> Provider
  |
  +-- Нет --> Логика изменения простая (одно значение)?
              |
              +-- Да  --> StateProvider
              +-- Нет --> StateNotifierProvider / NotifierProvider
```

---

## Пример из IsterApp

Давайте рассмотрим полную картину всех провайдеров в IsterApp:

### Корневые провайдеры (providers.dart)

```dart
// Provider -- сервисы, создаются один раз, живут вечно
final storageServiceProvider = Provider<StorageService>((ref) {
  return StorageService();
});

final apiServiceProvider = Provider<ApiService>((ref) {
  final storage = ref.read(storageServiceProvider);
  return ApiService(storage);
});
```

**Почему Provider?** StorageService и ApiService -- это сервисы. Они создаются
один раз при старте приложения и не меняются. Не нужен autoDispose -- они
нужны всегда.

### Провайдер авторизации (auth_provider.dart)

```dart
// StateNotifierProvider -- сложная логика с несколькими методами
final authProvider = StateNotifierProvider<AuthNotifier, AsyncValue<User?>>(
  (ref) => AuthNotifier(ref),
);
```

**Почему StateNotifierProvider?** Авторизация -- это сложная логика: проверить
токен, войти, зарегистрироваться, выйти. Нужен класс с методами. Состояние
может быть в трёх фазах (loading, data, error) -- используем AsyncValue.

### Провайдеры лекарств (medications_provider.dart)

```dart
// FutureProvider.autoDispose -- асинхронная загрузка из API
final medicationsProvider = FutureProvider.autoDispose<List<Medication>>(
  (ref) async {
    final api = ref.read(apiServiceProvider);
    return api.getMedications(isActive: true);
  },
);

// Provider -- функция-действие (создание лекарства)
final createMedicationProvider = Provider<Future<Medication> Function(MedicationCreate)>(
  (ref) {
    return (data) async {
      final api = ref.read(apiServiceProvider);
      final medication = await api.createMedication(data);
      ref.invalidate(medicationsProvider);  // Инвалидация после создания
      return medication;
    };
  },
);

// Provider -- функция-действие (удаление лекарства)
final deleteMedicationProvider = Provider<Future<void> Function(int)>(
  (ref) {
    return (id) async {
      final api = ref.read(apiServiceProvider);
      await api.deleteMedication(id);
      ref.invalidate(medicationsProvider);  // Инвалидация после удаления
    };
  },
);
```

**Почему FutureProvider.autoDispose?** Список лекарств загружается из API
(асинхронно). autoDispose означает: когда пользователь уходит с экрана --
данные освобождаются. Когда вернётся -- загрузятся заново (свежие!).

**Почему Provider для действий?** `createMedicationProvider` и
`deleteMedicationProvider` -- это не состояние. Это **функции**, которые
выполняют действие и инвалидируют кэш. Provider, возвращающий функцию --
элегантный паттерн для одноразовых действий.

### Провайдеры приёмов (dashboard_provider.dart)

```dart
// FutureProvider.autoDispose -- сегодняшние приёмы из API
final todayIntakesProvider = FutureProvider.autoDispose<List<TodayIntake>>(
  (ref) async {
    final api = ref.read(apiServiceProvider);
    return api.getTodayIntakes();
  },
);

// Provider -- функция-действие (отметка приёма)
final markIntakeProvider = Provider<Future<void> Function(int, IntakeStatus)>(
  (ref) {
    return (scheduleId, status) async {
      final api = ref.read(apiServiceProvider);
      await api.recordIntake(IntakeCreate(scheduleId: scheduleId, status: status));
      ref.invalidate(todayIntakesProvider);  // Обновить список после отметки
    };
  },
);
```

Тот же паттерн: FutureProvider для данных, Provider-с-функцией для действий.

---

## Частые ошибки

### Ошибка 1: StateProvider для сложного состояния

```dart
// ПЛОХО: слишком сложная логика для StateProvider
final authStateProvider = StateProvider<Map<String, dynamic>>((ref) => {
  'user': null,
  'isLoading': false,
  'error': null,
});

// Где-то в коде:
ref.read(authStateProvider.notifier).state = {
  'user': user,
  'isLoading': false,
  'error': null,
};
// Нет типобезопасности! Легко ошибиться в ключе.

// ХОРОШО: StateNotifierProvider для сложной логики
final authProvider = StateNotifierProvider<AuthNotifier, AsyncValue<User?>>(
  (ref) => AuthNotifier(ref),
);
```

### Ошибка 2: FutureProvider без autoDispose

```dart
// ПЛОХО: данные экрана без autoDispose -- утечка памяти
final medicationsProvider = FutureProvider<List<Medication>>((ref) async {
  return api.getMedications();
  // Данные навсегда в памяти, даже если экран закрыт!
});

// ХОРОШО: autoDispose -- данные очищаются при закрытии экрана
final medicationsProvider = FutureProvider.autoDispose<List<Medication>>((ref) async {
  return api.getMedications();
});
```

### Ошибка 3: Создание провайдера внутри виджета

```dart
// ПЛОХО: провайдер создаётся при каждом build()!
class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final myProvider = Provider<int>((ref) => 42);  // КАЖДЫЙ РАЗ НОВЫЙ!
    // ...
  }
}

// ХОРОШО: провайдер -- глобальная переменная верхнего уровня
final myProvider = Provider<int>((ref) => 42);  // Один раз, навсегда

class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final value = ref.watch(myProvider);  // Читаем существующий
    // ...
  }
}
```

### Ошибка 4: Использовать family с изменяемыми объектами

```dart
// ПЛОХО: List как ключ -- не работает (разные ссылки при каждом build)
final myProvider = FutureProvider.family<Data, List<int>>((ref, ids) async {
  // ids -- это List, и при каждом build создаётся новый объект
  // Riverpod думает, что это новый параметр, и перезагружает данные!
});

// ХОРОШО: используйте примитивы или immutable объекты
final myProvider = FutureProvider.family<Data, int>((ref, id) async {
  // int -- примитив, сравнивается по значению
});
```

### Ошибка 5: Забыть инвалидировать зависимые данные

```dart
// ПЛОХО: создали лекарство, но забыли обновить список
final createMedicationProvider = Provider<Future<Medication> Function(MedicationCreate)>(
  (ref) {
    return (data) async {
      final api = ref.read(apiServiceProvider);
      return await api.createMedication(data);
      // Список лекарств на экране не обновится!
    };
  },
);

// ХОРОШО: инвалидируем список после создания
final createMedicationProvider = Provider<Future<Medication> Function(MedicationCreate)>(
  (ref) {
    return (data) async {
      final api = ref.read(apiServiceProvider);
      final medication = await api.createMedication(data);
      ref.invalidate(medicationsProvider);  // <-- Обновить список!
      return medication;
    };
  },
);
```

---

## Практика

### Задание 1: Выберите тип провайдера

Для каждой задачи определите, какой тип провайдера подходит лучше всего:

1. Хранить текущую тему приложения (светлая/тёмная)
2. Загрузить профиль пользователя из API
3. Экземпляр SharedPreferences
4. Слушать обновления из WebSocket
5. Управлять корзиной покупок (добавить, удалить, изменить количество)
6. Хранить выбранный индекс вкладки BottomNavigationBar
7. Загрузить детали лекарства по ID

<details>
<summary>Ответы</summary>

1. `StateProvider<ThemeMode>` -- простое значение, меняется из UI
2. `FutureProvider.autoDispose<UserProfile>` -- асинхронная загрузка
3. `Provider<SharedPreferences>` -- сервис, не меняется
4. `StreamProvider<Message>` -- потоковые данные
5. `StateNotifierProvider<CartNotifier, CartState>` -- сложная логика
6. `StateProvider<int>` -- простое значение
7. `FutureProvider.autoDispose.family<Medication, int>` -- асинхронная загрузка по параметру

</details>

### Задание 2: Напишите провайдер для поиска

Создайте систему из трёх провайдеров для функции поиска лекарств:
1. `searchQueryProvider` -- хранит текст поиска
2. `allMedicationsProvider` -- загружает все лекарства из API
3. `searchResultsProvider` -- фильтрует лекарства по поисковому запросу

<details>
<summary>Возможный ответ</summary>

```dart
// 1. Текст поиска -- простое значение
final searchQueryProvider = StateProvider<String>((ref) => '');

// 2. Все лекарства -- асинхронная загрузка
final allMedicationsProvider = FutureProvider.autoDispose<List<Medication>>(
  (ref) async {
    final api = ref.read(apiServiceProvider);
    return api.getMedications();
  },
);

// 3. Результаты поиска -- комбинация двух провайдеров
final searchResultsProvider = Provider.autoDispose<AsyncValue<List<Medication>>>(
  (ref) {
    final query = ref.watch(searchQueryProvider).toLowerCase();
    final medsAsync = ref.watch(allMedicationsProvider);

    return medsAsync.whenData((medications) {
      if (query.isEmpty) return medications;
      return medications
          .where((m) => m.name.toLowerCase().contains(query))
          .toList();
    });
  },
);
```

</details>

### Задание 3: Напишите StateNotifier для корзины

Создайте StateNotifier для управления корзиной лекарств (при покупке):
- Состояние: `List<CartItem>` (CartItem имеет id, name, quantity)
- Методы: `addItem`, `removeItem`, `updateQuantity`, `clear`

<details>
<summary>Возможный ответ</summary>

```dart
class CartItem {
  final int id;
  final String name;
  final int quantity;

  const CartItem({required this.id, required this.name, this.quantity = 1});

  CartItem copyWith({int? quantity}) =>
      CartItem(id: id, name: name, quantity: quantity ?? this.quantity);
}

class CartNotifier extends StateNotifier<List<CartItem>> {
  CartNotifier() : super([]);

  void addItem(CartItem item) {
    final index = state.indexWhere((i) => i.id == item.id);
    if (index >= 0) {
      // Уже есть -- увеличиваем количество
      state = [
        ...state.sublist(0, index),
        state[index].copyWith(quantity: state[index].quantity + 1),
        ...state.sublist(index + 1),
      ];
    } else {
      // Нового добавляем
      state = [...state, item];
    }
  }

  void removeItem(int id) {
    state = state.where((i) => i.id != id).toList();
  }

  void updateQuantity(int id, int quantity) {
    state = state.map((i) {
      if (i.id == id) return i.copyWith(quantity: quantity);
      return i;
    }).toList();
  }

  void clear() {
    state = [];
  }
}

final cartProvider = StateNotifierProvider<CartNotifier, List<CartItem>>(
  (ref) => CartNotifier(),
);
```

</details>

---

## Что дальше

В этом файле мы разобрали все типы провайдеров Riverpod:

- **Provider** -- для сервисов, конфигурации и вычисляемых значений
- **StateProvider** -- для простых мутабельных значений
- **FutureProvider** -- для асинхронных данных из API
- **StreamProvider** -- для потоковых данных
- **StateNotifierProvider** -- для сложного состояния с бизнес-логикой
- **.autoDispose** -- автоматическая очистка
- **.family** -- параметризованные провайдеры

В следующем файле мы глубоко погрузимся в **AsyncValue** -- паттерн для работы
с асинхронными данными. Узнаем, как элегантно обрабатывать загрузку, данные
и ошибки с помощью `.when()`, `.whenOrNull()`, `.maybeWhen()`.

**Следующий файл**: `04-async-value.md` -- AsyncValue: паттерн для асинхронных данных
