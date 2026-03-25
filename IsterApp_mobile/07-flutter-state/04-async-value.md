# AsyncValue -- паттерн для асинхронных данных

## Что вы узнаете

- Почему асинхронные данные -- это не просто "данные или null"
- Что такое AsyncValue и какие три состояния он хранит
- Как использовать метод `.when()` для обработки всех состояний
- Чем отличаются `.when()`, `.whenOrNull()` и `.maybeWhen()`
- Какие полезные свойства есть у AsyncValue: `.value`, `.hasValue`, `.isLoading`
- Как использовать AsyncValue внутри StateNotifier
- Что такое оптимистичное обновление и как его реализовать
- Как всё это выглядит в реальном коде IsterApp

---

## Простыми словами

### Аналогия: светофор

Вспомните обычный светофор на перекрёстке. У него три сигнала:

```
         Светофор                AsyncValue
  +------------------+    +--------------------+
  |                  |    |                    |
  |   ( КРАСНЫЙ )    |    |  AsyncValue.error  |
  |   Стоп! Ошибка.  |    |  Что-то пошло не   |
  |                  |    |  так               |
  +------------------+    +--------------------+
  |                  |    |                    |
  |   ( ЖЁЛТЫЙ )     |    |  AsyncValue.loading|
  |   Подожди.       |    |  Загрузка...       |
  |   Загрузка.      |    |                    |
  +------------------+    +--------------------+
  |                  |    |                    |
  |   ( ЗЕЛЁНЫЙ )    |    |  AsyncValue.data   |
  |   Поехали!       |    |  Данные получены!  |
  |   Данные готовы.  |    |                    |
  +------------------+    +--------------------+
```

Водитель (ваш виджет) смотрит на светофор и **решает, что делать**:
- Красный (error) -- остановиться, показать сообщение об ошибке
- Жёлтый (loading) -- подождать, показать индикатор загрузки
- Зелёный (data) -- ехать, показать данные

Ваш виджет не может "наполовину показать данные". Он всегда находится
в одном из трёх состояний. AsyncValue гарантирует, что вы **не забудете**
обработать ни одно из них.

### Аналогия 2: доставка посылки

Вы заказали посылку. Трекинг-номер показывает:

```
  Состояние              В приложении                В AsyncValue
  --------               ---------------             ---------------
  "В обработке..."       Индикатор загрузки          AsyncValue.loading()
  "Доставлено!"          Список лекарств             AsyncValue.data([...])
  "Потеряно :("          Сообщение об ошибке         AsyncValue.error(e, st)
```

Без трекинга вы бы не знали, что происходит с посылкой. Без AsyncValue
вы не знаете, что происходит с вашими данными.

---

## Как это работает

### Проблема: три состояния асинхронных данных

Когда вы загружаете данные из интернета, возможны три сценария:

1. **Загрузка** -- запрос отправлен, ответ ещё не получен
2. **Успех** -- данные получены
3. **Ошибка** -- что-то пошло не так (нет интернета, сервер не отвечает)

Без AsyncValue приходится управлять этим вручную:

```dart
// БЕЗ AsyncValue -- ручное управление тремя переменными
class _MyScreenState extends State<MyScreen> {
  List<Medication>? medications;  // null -- "ещё не загружено"
  bool isLoading = true;          // отдельный флаг загрузки
  String? error;                  // отдельная ошибка

  void _load() async {
    setState(() {
      isLoading = true;
      error = null;
    });
    try {
      final data = await api.getMedications();
      setState(() {
        medications = data;
        isLoading = false;
      });
    } catch (e) {
      setState(() {
        error = e.toString();
        isLoading = false;
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    // Приходится проверять все комбинации вручную
    if (isLoading) return CircularProgressIndicator();
    if (error != null) return Text('Ошибка: $error');
    if (medications == null) return Text('Нет данных');  // Ещё один случай!
    return ListView(children: medications!.map(...).toList());
  }
}
```

Проблемы такого подхода:

```
  Проблема                             Последствие
  --------                             -----------
  Три отдельные переменные             Легко рассинхронизировать
  Нетипобезопасно                      isLoading=true И error!=null одновременно?
  Легко забыть состояние               А что если medications==null и !isLoading?
  Нет принудительной обработки         Компилятор не подскажет, что забыли case
```

### AsyncValue<T> -- элегантное решение

AsyncValue объединяет все три состояния в **один типобезопасный объект**:

```dart
// AsyncValue<T> -- это sealed class с тремя вариантами:

AsyncValue.loading()           // Загрузка
AsyncValue.data(value)         // Данные получены, вот они
AsyncValue.error(error, stackTrace)  // Ошибка

// T -- это тип ваших данных
// Пример: AsyncValue<List<Medication>>
//   .loading()                          -- загружаем список
//   .data([med1, med2, med3])           -- вот список
//   .error(SocketException(), stack)    -- не удалось загрузить
```

Невозможно быть одновременно в двух состояниях. Нельзя "забыть" третье
состояние -- компилятор напомнит.

### Метод .when() -- обработка всех состояний

`.when()` -- главный метод AsyncValue. Он заставляет вас обработать **все три**
состояния:

```dart
final medicationsAsync = ref.watch(medicationsProvider);

// .when() требует ТРИ обработчика -- ни больше, ни меньше
return medicationsAsync.when(
  // Состояние 1: данные получены
  data: (medications) {
    return ListView.builder(
      itemCount: medications.length,
      itemBuilder: (_, i) => Text(medications[i].name),
    );
  },

  // Состояние 2: загрузка
  loading: () {
    return const Center(child: CircularProgressIndicator());
  },

  // Состояние 3: ошибка
  error: (error, stackTrace) {
    return Center(child: Text('Ошибка: $error'));
  },
);
```

Визуально это работает как switch:

```
  medicationsAsync содержит:        .when() возвращает:

  AsyncValue.loading()        -->   CircularProgressIndicator()
  AsyncValue.data([med1...])  -->   ListView(children: [med1...])
  AsyncValue.error("timeout") -->   Text("Ошибка: timeout")
```

Если вы забудете одно из состояний -- **код не скомпилируется**:

```dart
// ОШИБКА КОМПИЛЯЦИИ: пропущен обработчик error
medicationsAsync.when(
  data: (meds) => ListView(...),
  loading: () => CircularProgressIndicator(),
  // error: ???  <-- компилятор скажет: "Missing named parameter 'error'"
);
```

### .whenOrNull() -- частичная обработка

Иногда вам не нужны все три обработчика. `.whenOrNull()` делает все параметры
опциональными и возвращает `null` для необработанных состояний:

```dart
// Нам интересны только данные, остальное -- null
final medications = medicationsAsync.whenOrNull(
  data: (meds) => meds,
);
// medications будет null если loading или error
```

Полезно в комбинации с оператором `??`:

```dart
final count = medicationsAsync.whenOrNull(
  data: (meds) => meds.length,
) ?? 0;
// Если загрузка или ошибка -- count = 0
```

### .maybeWhen() -- обработка с дефолтом

`.maybeWhen()` похож на `.whenOrNull()`, но требует `orElse` -- обработчик
по умолчанию:

```dart
// Для data -- свой обработчик, для всего остального -- orElse
final widget = medicationsAsync.maybeWhen(
  data: (meds) => ListView(children: meds.map(...).toList()),
  orElse: () => const Center(child: CircularProgressIndicator()),
);
// Если loading ИЛИ error -- покажет CircularProgressIndicator
```

Сравнение трёх методов:

```
  Метод           | Все параметры    | Возврат       | Когда использовать
                  | обязательны?      |               |
  ----------------|------------------|---------------|----------------------------
  .when()         | Да               | Widget        | Основной метод для UI
  .whenOrNull()   | Нет              | Widget?       | Извлечение данных
  .maybeWhen()    | Нет (есть orElse)| Widget        | Когда нужен default
```

### Свойства AsyncValue

AsyncValue предоставляет удобные свойства для быстрых проверок:

```dart
final medsAsync = ref.watch(medicationsProvider);

// Проверки состояния
medsAsync.isLoading;    // true, если загрузка
medsAsync.hasValue;     // true, если есть данные (даже во время перезагрузки!)
medsAsync.hasError;     // true, если произошла ошибка

// Получение значений
medsAsync.value;        // T? -- данные или null
medsAsync.error;        // Object? -- ошибка или null
medsAsync.stackTrace;   // StackTrace? -- stack trace ошибки

// Безопасное получение значения
medsAsync.valueOrNull;  // T? -- данные или null (не бросает исключение)
medsAsync.requireValue;  // T -- данные (бросает исключение если нет данных!)
```

Полезный паттерн -- использовать `.value` с fallback:

```dart
// Получить количество лекарств (0 если загрузка или ошибка)
final count = medsAsync.value?.length ?? 0;

// Проверить, есть ли хоть одно лекарство
final hasMeds = medsAsync.value?.isNotEmpty ?? false;
```

### .whenData() -- трансформация только данных

`.whenData()` позволяет преобразовать данные, не затрагивая состояния
loading и error:

```dart
// Исходный провайдер возвращает AsyncValue<List<Medication>>
final medsAsync = ref.watch(medicationsProvider);

// Трансформируем: AsyncValue<List<Medication>> -> AsyncValue<int>
final countAsync = medsAsync.whenData((meds) => meds.length);

// countAsync -- это AsyncValue<int>
// Если loading -- остаётся loading
// Если error -- остаётся error
// Если data([med1, med2, med3]) -- становится data(3)
```

Визуально:

```
  medsAsync                 .whenData((m) => m.length)     countAsync

  loading()           -->                                  loading()
  data([m1, m2, m3])  -->   [m1, m2, m3].length = 3  -->  data(3)
  error("timeout")    -->                                  error("timeout")
```

---

## Примеры

### Пример 1: Базовое использование .when()

```dart
class MedicationsScreen extends ConsumerWidget {
  const MedicationsScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // ref.watch возвращает AsyncValue<List<Medication>>
    final medicationsAsync = ref.watch(medicationsProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('Препараты')),
      body: medicationsAsync.when(
        // ДАННЫЕ: показываем список
        data: (medications) {
          if (medications.isEmpty) {
            return const Center(
              child: Text('Нет препаратов. Нажмите + чтобы добавить.'),
            );
          }
          return ListView.builder(
            itemCount: medications.length,
            itemBuilder: (context, index) {
              final med = medications[index];
              return ListTile(
                title: Text(med.name),
                subtitle: Text(med.type.displayName),
              );
            },
          );
        },

        // ЗАГРУЗКА: показываем индикатор
        loading: () => const Center(
          child: CircularProgressIndicator(),
        ),

        // ОШИБКА: показываем сообщение и кнопку повтора
        error: (error, stackTrace) => Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              const Icon(Icons.error_outline, size: 64, color: Colors.red),
              const SizedBox(height: 16),
              Text('Ошибка: $error'),
              const SizedBox(height: 16),
              FilledButton(
                onPressed: () => ref.invalidate(medicationsProvider),
                child: const Text('Повторить'),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

### Пример 2: AsyncValue в StateNotifier

AuthNotifier в IsterApp использует `AsyncValue<User?>` как тип состояния.
Это значит, что состояние авторизации может быть: загрузка, пользователь
(или null), ошибка.

```dart
class AuthNotifier extends StateNotifier<AsyncValue<User?>> {
  final Ref _ref;

  // Начальное состояние: loading (проверяем, есть ли сохранённый токен)
  AuthNotifier(this._ref) : super(const AsyncValue.loading()) {
    _checkAuth();
  }

  Future<void> _checkAuth() async {
    final storage = _ref.read(storageServiceProvider);
    final hasTokens = await storage.hasTokens();

    // Переходим в состояние data:
    // - user != null -> авторизован
    // - user == null -> не авторизован
    state = AsyncValue.data(hasTokens ? const _PlaceholderUser() : null);
  }

  Future<void> login(String email, String password) async {
    // Шаг 1: переходим в loading
    state = const AsyncValue.loading();

    try {
      final api = _ref.read(apiServiceProvider);
      await api.login(email, password);

      // Шаг 2а: успех -> data(user)
      state = const AsyncValue.data(_PlaceholderUser());
    } catch (e, st) {
      // Шаг 2б: ошибка -> error
      state = AsyncValue.error(e, st);
    }
  }

  Future<void> logout() async {
    try {
      final api = _ref.read(apiServiceProvider);
      await api.logout();
    } finally {
      // Всегда: data(null) = не авторизован
      state = const AsyncValue.data(null);
    }
  }
}
```

Переходы состояний:

```
  Запуск приложения:
  loading -> data(user)    [токен найден]
  loading -> data(null)    [токена нет]

  Логин:
  data(null) -> loading -> data(user)    [успех]
  data(null) -> loading -> error("...")  [ошибка]

  Логаут:
  data(user) -> data(null)
```

### Пример 3: Обработка в корневом виджете

```dart
class IsterApp extends ConsumerWidget {
  const IsterApp({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final authState = ref.watch(authProvider);

    return MaterialApp(
      title: 'IsterApp',
      theme: AppTheme.lightTheme,
      darkTheme: AppTheme.darkTheme,

      // .when() определяет, какой экран показать
      home: authState.when(
        data: (user) => user != null
          ? const DashboardScreen()   // Авторизован!
          : const AuthScreen(),        // Не авторизован

        loading: () => const Scaffold(
          body: Center(child: CircularProgressIndicator()),
        ),

        error: (_, __) => const AuthScreen(),  // При ошибке -- на авторизацию
      ),
    );
  }
}
```

### Пример 4: Комбинирование двух AsyncValue

Иногда нужно дождаться загрузки нескольких провайдеров. Можно вложить
`.when()` друг в друга, но это некрасиво. Вот способы:

```dart
// Способ 1: Вложенные when (работает, но громоздко)
@override
Widget build(BuildContext context, WidgetRef ref) {
  final medsAsync = ref.watch(medicationsProvider);
  final intakesAsync = ref.watch(todayIntakesProvider);

  return medsAsync.when(
    loading: () => CircularProgressIndicator(),
    error: (e, _) => Text('Ошибка лекарств: $e'),
    data: (meds) => intakesAsync.when(
      loading: () => CircularProgressIndicator(),
      error: (e, _) => Text('Ошибка приёмов: $e'),
      data: (intakes) {
        // Оба загружены!
        return MyWidget(medications: meds, intakes: intakes);
      },
    ),
  );
}

// Способ 2: Проверка через свойства (чище)
@override
Widget build(BuildContext context, WidgetRef ref) {
  final medsAsync = ref.watch(medicationsProvider);
  final intakesAsync = ref.watch(todayIntakesProvider);

  // Если хоть один загружается -- показываем загрузку
  if (medsAsync.isLoading || intakesAsync.isLoading) {
    return const Center(child: CircularProgressIndicator());
  }

  // Если есть ошибка
  if (medsAsync.hasError) return Text('Ошибка: ${medsAsync.error}');
  if (intakesAsync.hasError) return Text('Ошибка: ${intakesAsync.error}');

  // Оба загружены
  final meds = medsAsync.requireValue;
  final intakes = intakesAsync.requireValue;
  return MyWidget(medications: meds, intakes: intakes);
}

// Способ 3: Комбинирующий провайдер (лучший)
final dashboardDataProvider = FutureProvider.autoDispose<DashboardData>(
  (ref) async {
    // Загружаем параллельно
    final results = await Future.wait([
      ref.watch(medicationsProvider.future),
      ref.watch(todayIntakesProvider.future),
    ]);
    return DashboardData(
      medications: results[0] as List<Medication>,
      intakes: results[1] as List<TodayIntake>,
    );
  },
);
```

### Пример 5: Оптимистичное обновление

**Оптимистичное обновление** -- это паттерн, когда UI обновляется **сразу**
(до ответа сервера), предполагая, что запрос будет успешным. Если запрос
провалится -- откатываем изменения.

Зачем? Чтобы интерфейс был отзывчивым. Пользователь нажал "Принял" -- галочка
появилась мгновенно, не нужно ждать ответа сервера.

```dart
// БЕЗ оптимистичного обновления (текущий подход в IsterApp):
// 1. Нажал "Принял"
// 2. Отправил запрос на сервер (ждём...)
// 3. ref.invalidate(todayIntakesProvider) -- перезагрузка списка
// 4. Список обновился

// С оптимистичным обновлением:
// 1. Нажал "Принял"
// 2. Сразу обновили UI (галочка появилась)
// 3. Отправили запрос на сервер (в фоне)
// 4. Если ошибка -- откатили UI обратно

final markIntakeOptimisticProvider =
    Provider<Future<void> Function(int, IntakeStatus)>((ref) {
  return (scheduleId, status) async {
    // 1. Сохраняем текущее состояние (для отката)
    final previousState = ref.read(todayIntakesProvider);

    // 2. Оптимистично обновляем UI
    //    (это упрощённый пример -- в реальности нужен StateNotifier)

    try {
      // 3. Отправляем запрос на сервер
      final api = ref.read(apiServiceProvider);
      await api.recordIntake(
        IntakeCreate(scheduleId: scheduleId, status: status),
      );
      // 4. Перезагружаем для синхронизации с сервером
      ref.invalidate(todayIntakesProvider);
    } catch (e) {
      // 5. Ошибка -- откатываем (перезагружаем данные с сервера)
      ref.invalidate(todayIntakesProvider);
      rethrow;
    }
  };
});
```

Временная диаграмма:

```
  Без оптимизма:
  Нажатие --> [Ожидание сервера 200-1000мс] --> UI обновился
  Пользователь видит задержку!

  С оптимизмом:
  Нажатие --> UI обновился мгновенно
              [Сервер обрабатывает в фоне]
              Если ошибка --> откат
  Пользователь не видит задержку!
```

---

## Пример из IsterApp

Давайте проследим AsyncValue через весь цикл жизни экрана Dashboard в IsterApp.

### Шаг 1: Провайдер создаётся

```dart
// dashboard_provider.dart
final todayIntakesProvider = FutureProvider.autoDispose<List<TodayIntake>>(
  (ref) async {
    final api = ref.read(apiServiceProvider);
    return api.getTodayIntakes();
    // Возвращает AsyncValue<List<TodayIntake>>
    // Пока Future не завершён -> AsyncValue.loading()
    // Когда завершится -> AsyncValue.data([...]) или AsyncValue.error(...)
  },
);
```

### Шаг 2: Виджет подписывается

```dart
// dashboard_screen.dart
class DashboardScreen extends ConsumerWidget {
  const DashboardScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // ref.watch возвращает AsyncValue<List<TodayIntake>>
    final intakesAsync = ref.watch(todayIntakesProvider);

    return Scaffold(
      body: RefreshIndicator(
        onRefresh: () async {
          // Pull-to-refresh: инвалидируем провайдер
          ref.invalidate(todayIntakesProvider);
        },
        // .when() обрабатывает все три состояния
        child: intakesAsync.when(
          data: (intakes) {
            if (intakes.isEmpty) {
              return const Center(
                child: Column(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    Icon(Icons.check_circle_outline, size: 64, color: Colors.grey),
                    SizedBox(height: 16),
                    Text('На сегодня приёмов нет'),
                  ],
                ),
              );
            }
            return ListView.builder(
              itemCount: intakes.length,
              itemBuilder: (context, index) => _IntakeCard(intake: intakes[index]),
            );
          },
          loading: () => const Center(child: CircularProgressIndicator()),
          error: (error, _) => Center(
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                const Icon(Icons.error_outline, size: 64, color: Colors.red),
                const SizedBox(height: 16),
                Text('Ошибка: $error'),
                const SizedBox(height: 16),
                FilledButton(
                  onPressed: () => ref.invalidate(todayIntakesProvider),
                  child: const Text('Повторить'),
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
```

### Шаг 3: Взаимодействие пользователя

```dart
class _IntakeCard extends ConsumerWidget {
  final TodayIntake intake;
  const _IntakeCard({required this.intake});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final isTaken = intake.status == IntakeStatus.taken;

    return Card(
      child: ListTile(
        title: Text(intake.medicationName),
        subtitle: Text(intake.scheduledTime),
        trailing: isTaken
            ? const Icon(Icons.check_circle, color: Colors.green)
            : FilledButton(
                onPressed: () async {
                  // Нажали "Принял"
                  final markIntake = ref.read(markIntakeProvider);
                  await markIntake(intake.scheduleId, IntakeStatus.taken);
                  // markIntakeProvider внутри вызывает:
                  //   await api.recordIntake(...)
                  //   ref.invalidate(todayIntakesProvider)
                  // todayIntakesProvider перезагрузится
                  // DashboardScreen перестроится (watch!)
                },
                child: const Text('Принял'),
              ),
      ),
    );
  }
}
```

### Полный цикл состояний

```
  1. Открытие DashboardScreen
     todayIntakesProvider: loading
     UI: CircularProgressIndicator

  2. Данные загружены
     todayIntakesProvider: data([Парацетамол 10:00, Витамин C 12:00])
     UI: ListView с двумя карточками

  3. Нажатие "Принял" на Парацетамол
     markIntakeProvider -> api.recordIntake(...)
     markIntakeProvider -> ref.invalidate(todayIntakesProvider)

  4. Перезагрузка списка
     todayIntakesProvider: loading (кратковременно)
     UI: CircularProgressIndicator

  5. Обновлённые данные
     todayIntakesProvider: data([Парацетамол DONE, Витамин C 12:00])
     UI: ListView -- Парацетамол с галочкой

  6. Нет интернета при обновлении
     todayIntakesProvider: error(SocketException)
     UI: Сообщение "Ошибка" + кнопка "Повторить"

  7. Нажатие "Повторить"
     ref.invalidate(todayIntakesProvider)
     todayIntakesProvider: loading
     UI: CircularProgressIndicator
     (повтор с шага 2 или 6)
```

---

## Частые ошибки

### Ошибка 1: Забыть обработать все состояния

```dart
// ПЛОХО: что если loading? Что если error?
@override
Widget build(BuildContext context, WidgetRef ref) {
  final medsAsync = ref.watch(medicationsProvider);
  final meds = medsAsync.value;  // Может быть null!

  return ListView(
    children: meds?.map((m) => Text(m.name)).toList() ?? [],
    // При loading -- пустой список (пользователь думает, что нет данных)
    // При error -- пустой список (ошибка проглочена!)
  );
}

// ХОРОШО: обрабатываем все три состояния
@override
Widget build(BuildContext context, WidgetRef ref) {
  final medsAsync = ref.watch(medicationsProvider);

  return medsAsync.when(
    data: (meds) => ListView(...),
    loading: () => CircularProgressIndicator(),
    error: (e, _) => Text('Ошибка: $e'),
  );
}
```

### Ошибка 2: Использовать .requireValue без проверки

```dart
// ПЛОХО: бросит исключение если данные ещё не загружены
@override
Widget build(BuildContext context, WidgetRef ref) {
  final meds = ref.watch(medicationsProvider).requireValue;  // BOOM!
  return ListView(children: meds.map(...).toList());
}

// ХОРОШО: проверяем hasValue перед requireValue
@override
Widget build(BuildContext context, WidgetRef ref) {
  final medsAsync = ref.watch(medicationsProvider);

  if (!medsAsync.hasValue) {
    return CircularProgressIndicator();
  }

  final meds = medsAsync.requireValue;  // Безопасно -- мы проверили
  return ListView(children: meds.map(...).toList());
}
```

### Ошибка 3: Путать AsyncValue.data(null) и AsyncValue.loading()

```dart
// Это РАЗНЫЕ состояния!

AsyncValue.loading()       // Данные ещё не получены, идёт загрузка
AsyncValue.data(null)      // Данные получены, и они равны null

// В контексте авторизации IsterApp:
AsyncValue.loading()       // Проверяем, есть ли токен...
AsyncValue.data(null)      // Проверили. Токена нет. Пользователь не авторизован.
AsyncValue.data(user)      // Проверили. Пользователь авторизован.
```

### Ошибка 4: Не показывать состояние загрузки

```dart
// ПЛОХО: пустой экран во время загрузки
loading: () => const SizedBox(),  // Пользователь думает, что приложение зависло

// ХОРОШО: индикатор загрузки
loading: () => const Center(child: CircularProgressIndicator()),

// ЕЩЁ ЛУЧШЕ: скелетон-анимация (shimmer)
loading: () => const MedicationListSkeleton(),
```

### Ошибка 5: Не предоставлять возможность повтора при ошибке

```dart
// ПЛОХО: показали ошибку и всё -- пользователь в тупике
error: (error, _) => Text('Ошибка: $error'),

// ХОРОШО: показали ошибку И кнопку повтора
error: (error, _) => Column(
  mainAxisAlignment: MainAxisAlignment.center,
  children: [
    Icon(Icons.error_outline, size: 64, color: Colors.red),
    SizedBox(height: 16),
    Text('Ошибка: $error'),
    SizedBox(height: 16),
    FilledButton(
      onPressed: () => ref.invalidate(medicationsProvider),
      child: Text('Повторить'),
    ),
  ],
),
```

---

## Практика

### Задание 1: Определите состояние AsyncValue

Для каждой ситуации укажите, какое состояние AsyncValue будет:

1. Приложение только что запустилось, данные запрашиваются
2. Сервер вернул пустой список лекарств
3. Нет интернета, запрос не удался
4. Сервер вернул список из трёх лекарств
5. Пользователь вышел из аккаунта (user = null)
6. Сервер вернул ошибку 500

<details>
<summary>Ответы</summary>

1. `AsyncValue.loading()` -- данные ещё не получены
2. `AsyncValue.data([])` -- данные получены, но список пуст (это НЕ ошибка!)
3. `AsyncValue.error(SocketException(), stackTrace)` -- ошибка сети
4. `AsyncValue.data([med1, med2, med3])` -- данные получены
5. `AsyncValue.data(null)` -- данные получены, пользователь = null
6. `AsyncValue.error(DioException(statusCode: 500), stackTrace)` -- ошибка сервера

</details>

### Задание 2: Напишите .when() обработчик

Напишите виджет для экрана профиля пользователя. Провайдер:

```dart
final userProfileProvider = FutureProvider.autoDispose<UserProfile>((ref) async {
  final api = ref.read(apiServiceProvider);
  return api.getUserProfile();
});
```

Обработайте все три состояния: покажите скелетон при загрузке, данные профиля
при успехе, и сообщение с кнопкой повтора при ошибке.

<details>
<summary>Возможный ответ</summary>

```dart
class ProfileScreen extends ConsumerWidget {
  const ProfileScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final profileAsync = ref.watch(userProfileProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('Профиль')),
      body: profileAsync.when(
        loading: () => const Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              CircularProgressIndicator(),
              SizedBox(height: 16),
              Text('Загрузка профиля...'),
            ],
          ),
        ),
        data: (profile) => Padding(
          padding: const EdgeInsets.all(16),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.start,
            children: [
              CircleAvatar(
                radius: 40,
                child: Text(profile.email[0].toUpperCase()),
              ),
              const SizedBox(height: 16),
              Text('Email: ${profile.email}'),
              Text('Дата регистрации: ${profile.createdAt}'),
            ],
          ),
        ),
        error: (error, _) => Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              const Icon(Icons.person_off, size: 64, color: Colors.grey),
              const SizedBox(height: 16),
              Text('Не удалось загрузить профиль:\n$error',
                  textAlign: TextAlign.center),
              const SizedBox(height: 16),
              FilledButton(
                onPressed: () => ref.invalidate(userProfileProvider),
                child: const Text('Повторить'),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

</details>

### Задание 3: AsyncValue в StateNotifier

Создайте StateNotifier для управления списком избранных лекарств.
Используйте `AsyncValue<List<Medication>>` как тип состояния.
Реализуйте методы: `loadFavorites()`, `addToFavorites(id)`,
`removeFromFavorites(id)`.

<details>
<summary>Возможный ответ</summary>

```dart
final favoritesProvider =
    StateNotifierProvider<FavoritesNotifier, AsyncValue<List<Medication>>>(
  (ref) => FavoritesNotifier(ref),
);

class FavoritesNotifier extends StateNotifier<AsyncValue<List<Medication>>> {
  final Ref _ref;

  FavoritesNotifier(this._ref) : super(const AsyncValue.loading()) {
    loadFavorites();
  }

  Future<void> loadFavorites() async {
    state = const AsyncValue.loading();
    try {
      final api = _ref.read(apiServiceProvider);
      final favorites = await api.getFavorites();
      state = AsyncValue.data(favorites);
    } catch (e, st) {
      state = AsyncValue.error(e, st);
    }
  }

  Future<void> addToFavorites(int medicationId) async {
    try {
      final api = _ref.read(apiServiceProvider);
      await api.addFavorite(medicationId);
      await loadFavorites();  // Перезагружаем список
    } catch (e, st) {
      // Не меняем state на error -- оставляем текущий список
      // Можно показать SnackBar через ref.listen в виджете
    }
  }

  Future<void> removeFromFavorites(int medicationId) async {
    // Оптимистичное обновление
    final previousState = state;

    // Убираем из UI сразу
    state = state.whenData(
      (favorites) => favorites.where((m) => m.id != medicationId).toList(),
    );

    try {
      final api = _ref.read(apiServiceProvider);
      await api.removeFavorite(medicationId);
    } catch (e) {
      // Откатываем при ошибке
      state = previousState;
    }
  }
}
```

</details>

---

## Что дальше

В этом файле мы подробно разобрали AsyncValue -- ключевой паттерн для работы
с асинхронными данными в Riverpod:

- **AsyncValue.loading()** -- загрузка идёт
- **AsyncValue.data(value)** -- данные получены
- **AsyncValue.error(e, st)** -- произошла ошибка
- **.when()** -- обработка всех трёх состояний (основной метод)
- **.whenOrNull()** / **.maybeWhen()** -- частичная обработка
- **Оптимистичное обновление** -- мгновенный отклик UI

В следующем, финальном файле мы соберём все знания воедино и разберём
**архитектуру управления состоянием**: слои приложения, однонаправленный
поток данных, тестирование провайдеров и лучшие практики.

**Следующий файл**: `05-state-architecture.md` -- Архитектура управления состоянием
