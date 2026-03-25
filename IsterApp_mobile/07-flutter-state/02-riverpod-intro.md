# Riverpod -- введение

## Что вы узнаете

- Что такое Riverpod и почему его название -- анаграмма слова Provider
- Как установить Riverpod в Flutter-проект
- Что такое ProviderScope и зачем он оборачивает всё приложение
- Как работает объект `ref` -- ваш ключ ко всем провайдерам
- В чём разница между `ref.watch()`, `ref.read()`, `ref.listen()` и `ref.invalidate()`
- Что такое ConsumerWidget и ConsumerStatefulWidget
- Как всё это работает в реальном коде IsterApp

---

## Простыми словами

### Аналогия: умная доставка еды

Представьте, что вы пользуетесь сервисом доставки еды. Вот как это работает:

**1. Каталог ресторанов (объявление провайдеров)**

Сервис доставки знает обо всех ресторанах. Каждый ресторан зарегистрирован
в системе и может приготовить определённую еду. Это как **объявление провайдера**:

```
  Каталог ресторанов (реестр провайдеров):
  +------------------------------------------+
  | "Пиццерия Маргарита"  --> готовит пиццу   |
  | "Суши Сакура"         --> готовит суши    |
  | "Бургер Кинг"         --> готовит бургеры |
  +------------------------------------------+
```

**2. Ваше приложение доставки (ref)**

У вас на телефоне -- приложение доставки. Через него вы можете:

- **Подписаться на обновления** (`ref.watch`): "Следи за статусом моего заказа.
  Когда статус изменится -- обнови экран." Каждый раз, когда курьер обновляет
  позицию, ваш экран автоматически перерисовывается.

- **Проверить один раз** (`ref.read`): "Какой адрес ресторана?" Вам не нужно
  получать обновления каждую секунду -- вы просто хотите узнать один факт.

- **Получать уведомления** (`ref.listen`): "Пришли мне push-уведомление, когда
  заказ будет доставлен." Вы не хотите перерисовывать экран -- вы хотите
  выполнить действие (показать уведомление).

- **Перезаказать** (`ref.invalidate`): "Забудь старый заказ. Сделай новый."
  Данные устарели -- нужно загрузить заново.

```
  ВАШ ТЕЛЕФОН (UI)             СЕРВИС ДОСТАВКИ (Riverpod)
  +------------------+         +------------------------+
  |                  |  watch   |                        |
  | Экран заказа  --------->  | Провайдер заказа       |
  | (обновляется     |         | (готовит и обновляет   |
  |  автоматически)  |         |  данные)               |
  |                  |  read    |                        |
  | Кнопка "Инфо" --------->  | Провайдер ресторана    |
  | (один раз)       |         | (статические данные)   |
  |                  |         |                        |
  | push-уведомления | listen  |                        |
  |  <-----------------------  | Провайдер статуса      |
  |                  |         |                        |
  +------------------+         +------------------------+
```

**3. Зона доставки (ProviderScope)**

Сервис доставки работает только в определённой зоне. Если вы за пределами зоны --
ничего не заказать. `ProviderScope` -- это та самая "зона": он оборачивает
всё приложение и делает провайдеры доступными.

---

## Как это работает

### Что такое Riverpod

**Riverpod** -- это библиотека для управления состоянием во Flutter. Её создал
Реми Руссле (Remi Rousselet) -- тот же разработчик, который создал пакет Provider.

Забавный факт: **Riverpod** -- это анаграмма слова **Provider**. Переставьте
буквы: P-r-o-v-i-d-e-r -> R-i-v-e-r-p-o-d. Автор хотел подчеркнуть, что
Riverpod -- это эволюция Provider, решающая его недостатки.

Ключевые отличия Riverpod от Provider:

```
  Provider (старый)              Riverpod (новый)
  ------------------             -----------------
  Привязан к BuildContext        Не зависит от BuildContext
  Ошибки в рантайме             Ошибки при компиляции
  Нельзя иметь два               Можно иметь сколько угодно
  провайдера одного типа          провайдеров одного типа
  Сложно тестировать             Легко тестировать
  Провайдеры в дереве виджетов   Провайдеры -- глобальные переменные
```

### Установка

Riverpod добавляется в проект через `pubspec.yaml`:

```yaml
# pubspec.yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.5.1    # <-- вот эта строка
```

После этого выполните:

```bash
flutter pub get
```

Существует три варианта пакета Riverpod:

```
  Пакет                  | Для чего
  -----------------------|----------------------------------
  riverpod               | Чистый Dart (без Flutter)
  flutter_riverpod       | Flutter (виджеты, UI)       <-- наш выбор
  hooks_riverpod         | Flutter + flutter_hooks
```

Для IsterApp мы используем `flutter_riverpod` -- это стандартный выбор
для Flutter-приложений.

### ProviderScope -- корневой контейнер

Первый шаг после установки -- обернуть всё приложение в `ProviderScope`:

```dart
// Файл: main.dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

import 'app.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();

  runApp(
    const ProviderScope(   // <-- оборачиваем ВСЁ приложение
      child: IsterApp(),
    ),
  );
}
```

**ProviderScope** -- это контейнер, в котором живут все провайдеры. Без него
ни один `ref.watch()` или `ref.read()` не сработает.

Думайте о ProviderScope как о **электрощитке** в доме. Сам по себе он не
производит электричество. Но без него ни одна розетка (провайдер) не будет
работать.

```
  ProviderScope (электрощиток)
  +--------------------------------------------------+
  |                                                    |
  |  storageServiceProvider  ----> StorageService      |
  |  apiServiceProvider      ----> ApiService          |
  |  authProvider            ----> AuthNotifier        |
  |  medicationsProvider     ----> List<Medication>    |
  |  todayIntakesProvider    ----> List<TodayIntake>   |
  |                                                    |
  |  +-- IsterApp (дочернее дерево виджетов) -------+  |
  |  |                                              |  |
  |  |  Все виджеты внутри могут                    |  |
  |  |  обращаться к любому провайдеру              |  |
  |  |  через ref.watch() / ref.read()              |  |
  |  |                                              |  |
  |  +----------------------------------------------+  |
  +----------------------------------------------------+
```

Важный момент: **ProviderScope может быть вложенным**. Это полезно для тестов,
когда вы хотите подменить провайдер:

```dart
// В тестах
ProviderScope(
  overrides: [
    apiServiceProvider.overrideWithValue(FakeApiService()),
  ],
  child: MyWidget(),
);
```

### Объявление провайдера

Провайдер в Riverpod -- это **глобальная переменная верхнего уровня**
(top-level variable). Это может показаться непривычным, но именно так
задумано:

```dart
// Файл: providers/providers.dart

import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../services/storage_service.dart';
import '../services/api_service.dart';

// Провайдер для StorageService -- создаётся один раз
final storageServiceProvider = Provider<StorageService>((ref) {
  return StorageService();
});

// Провайдер для ApiService -- зависит от StorageService
final apiServiceProvider = Provider<ApiService>((ref) {
  final storage = ref.read(storageServiceProvider);  // Читает другой провайдер
  return ApiService(storage);
});
```

Разберём по частям:

```dart
final storageServiceProvider = Provider<StorageService>((ref) {
  return StorageService();
});
```

- `final` -- провайдер неизменяем (сам провайдер, не его значение!)
- `storageServiceProvider` -- имя, по которому мы будем обращаться
- `Provider<StorageService>` -- тип провайдера (Provider) и тип значения (StorageService)
- `(ref)` -- объект ref, через который можно читать другие провайдеры
- `return StorageService()` -- что возвращает этот провайдер

Соглашение об именовании: имя провайдера всегда заканчивается на `Provider`:

```dart
// Правильно:
final storageServiceProvider = ...
final authProvider = ...
final medicationsProvider = ...

// Неправильно:
final storage = ...          // Непонятно что это
final authStateNotifier = ... // Не следует конвенции
```

### ref -- ваш ключ к провайдерам

`ref` (сокращение от reference -- ссылка) -- это объект, через который
вы взаимодействуете с провайдерами. Он бывает двух видов:

```
  Где используется          | Тип ref        | Что доступно
  --------------------------|----------------|----------------------------
  Внутри провайдера          | Ref            | read, watch, listen, invalidate
  Внутри виджета             | WidgetRef      | read, watch, listen, invalidate
```

Хотя типы разные, API (набор методов) практически идентичен. Давайте
разберём каждый метод.

### ref.watch() -- подписка на изменения

`ref.watch()` -- самый часто используемый метод. Он **подписывает** виджет
на провайдер. Когда значение провайдера меняется, виджет автоматически
перестраивается.

```dart
class DashboardScreen extends ConsumerWidget {
  const DashboardScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // ref.watch подписывает этот виджет на todayIntakesProvider
    // Когда данные изменятся -- build() вызовется снова
    final intakesAsync = ref.watch(todayIntakesProvider);

    return Scaffold(
      body: intakesAsync.when(
        data: (intakes) => ListView(...),
        loading: () => CircularProgressIndicator(),
        error: (error, _) => Text('Ошибка: $error'),
      ),
    );
  }
}
```

Визуально это работает так:

```
  todayIntakesProvider
  +-------------------+
  | [Парацетамол 8:00]|          DashboardScreen
  | [Витамин C 12:00] | -------> build() вызван
  +-------------------+          показывает 2 приёма
         |
         | (пользователь отметил приём)
         v
  +-------------------+
  | [Парацетамол DONE]|          DashboardScreen
  | [Витамин C 12:00] | -------> build() вызван СНОВА
  +-------------------+          автоматически обновился!
```

**Правило**: `ref.watch()` используется **только** внутри метода `build()`.
Никогда не вызывайте его в обработчиках событий (onPressed, onTap и т.д.).

### ref.read() -- одноразовое чтение

`ref.read()` читает текущее значение провайдера **один раз**, без подписки.
Виджет НЕ будет перестраиваться при изменении значения.

```dart
// Кнопка "Выйти" -- нажимается один раз, подписка не нужна
IconButton(
  icon: const Icon(Icons.logout),
  onPressed: () async {
    // ref.read -- потому что это обработчик нажатия,
    // а не построение UI
    await ref.read(authProvider.notifier).logout();
  },
),
```

Ещё пример -- отметка приёма лекарства:

```dart
FilledButton(
  onPressed: () async {
    // Читаем функцию один раз и вызываем
    final markIntake = ref.read(markIntakeProvider);
    await markIntake(intake.scheduleId, IntakeStatus.taken);
  },
  child: const Text('Принял'),
),
```

**Правило**: `ref.read()` используется в **обработчиках событий** (onPressed,
onTap, onSubmitted) и в initState. Никогда не используйте его в `build()` --
используйте `ref.watch()`.

Почему? Потому что `ref.read()` не подпишет виджет на изменения. Если данные
обновятся, виджет не узнает об этом:

```dart
// ПЛОХО: ref.read() в build -- виджет не обновится при изменении
@override
Widget build(BuildContext context, WidgetRef ref) {
  final intakes = ref.read(todayIntakesProvider);  // НЕТ! Подписки нет!
  // ...
}

// ХОРОШО: ref.watch() в build -- виджет обновится
@override
Widget build(BuildContext context, WidgetRef ref) {
  final intakes = ref.watch(todayIntakesProvider);  // ДА! Подписка есть!
  // ...
}
```

### ref.listen() -- слушатель для побочных эффектов

`ref.listen()` подписывается на провайдер, но **не перестраивает виджет**.
Вместо этого вызывается callback-функция, в которой вы можете выполнить
побочный эффект: показать SnackBar, перейти на другой экран, запустить анимацию.

```dart
@override
Widget build(BuildContext context, WidgetRef ref) {
  // Слушаем изменения авторизации для показа сообщения
  ref.listen<AsyncValue<User?>>(authProvider, (previous, next) {
    // previous -- предыдущее значение
    // next -- новое значение

    if (next.hasError) {
      // Показываем SnackBar при ошибке авторизации
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Ошибка: ${next.error}')),
      );
    }
  });

  // Основной UI
  return Scaffold(...);
}
```

Разница между watch и listen:

```
  ref.watch()                        ref.listen()
  -----------                        ------------
  Перестраивает виджет               Вызывает callback
  Для построения UI                  Для побочных эффектов
  Результат используется в build()   Результат не нужен для build()

  Пример:                           Пример:
  "Покажи список лекарств"          "Покажи SnackBar при ошибке"
  "Покажи имя пользователя"         "Перейди на другой экран"
```

### ref.invalidate() -- инвалидация (перезагрузка)

`ref.invalidate()` говорит провайдеру: "Твои данные устарели. Перезагрузись."

```dart
// Кнопка "Обновить" / pull-to-refresh
RefreshIndicator(
  onRefresh: () async {
    ref.invalidate(todayIntakesProvider);  // Перезагрузить приёмы
  },
  child: ...,
),
```

В IsterApp инвалидация используется после действий, которые меняют данные
на сервере:

```dart
// После создания нового лекарства -- инвалидируем список
final createMedicationProvider = Provider<Future<Medication> Function(MedicationCreate)>(
  (ref) {
    return (data) async {
      final api = ref.read(apiServiceProvider);
      final medication = await api.createMedication(data);
      ref.invalidate(medicationsProvider);  // <-- список устарел, перезагрузи!
      return medication;
    };
  },
);
```

Визуально:

```
  medicationsProvider
  +-------------------+
  | [Парацетамол]     |  <-- текущие данные (кэш)
  | [Витамин C]       |
  +-------------------+
         |
    ref.invalidate(medicationsProvider)
         |
         v
  medicationsProvider
  +-------------------+
  | Загрузка...       |  <-- перезапрашивает данные у API
  +-------------------+
         |
         v
  +-------------------+
  | [Парацетамол]     |  <-- новые данные с сервера
  | [Витамин C]       |
  | [Омега-3]         |  <-- вот и новое лекарство!
  +-------------------+
```

### ConsumerWidget -- виджет с доступом к ref

Обычный StatelessWidget не имеет доступа к `ref`. Чтобы получить его,
нужно использовать **ConsumerWidget**:

```dart
// Обычный StatelessWidget -- НЕТ доступа к провайдерам
class MyWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {   // <-- только context
    // ref не доступен!
    return Text('Привет');
  }
}

// ConsumerWidget -- ЕСТЬ доступ к провайдерам
class MyWidget extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {  // <-- context И ref
    final data = ref.watch(myProvider);  // Доступен!
    return Text('Данные: $data');
  }
}
```

Отличие минимально: замените `StatelessWidget` на `ConsumerWidget` и добавьте
`WidgetRef ref` в параметры `build()`.

### ConsumerStatefulWidget -- когда нужен lifecycle

Если виджету нужны lifecycle-методы (`initState`, `dispose`), контроллеры
(`TextEditingController`, `AnimationController`), используйте
**ConsumerStatefulWidget**:

```dart
class AuthScreen extends ConsumerStatefulWidget {
  const AuthScreen({super.key});

  @override
  ConsumerState<AuthScreen> createState() => _AuthScreenState();
}

class _AuthScreenState extends ConsumerState<AuthScreen> {
  // Контроллеры -- локальное состояние
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();
  bool _isLogin = true;

  @override
  void dispose() {
    _emailController.dispose();
    _passwordController.dispose();
    super.dispose();
  }

  Future<void> _submit() async {
    // ref доступен через наследование (без параметра!)
    final notifier = ref.read(authProvider.notifier);
    if (_isLogin) {
      await notifier.login(
        _emailController.text.trim(),
        _passwordController.text,
      );
    }
  }

  @override
  Widget build(BuildContext context) {
    // ref тоже доступен в build
    return Scaffold(
      body: Form(
        child: Column(
          children: [
            TextFormField(controller: _emailController),
            TextFormField(controller: _passwordController),
            FilledButton(
              onPressed: _submit,
              child: Text(_isLogin ? 'Войти' : 'Зарегистрироваться'),
            ),
          ],
        ),
      ),
    );
  }
}
```

Важное отличие: в `ConsumerStatefulWidget` `ref` доступен **везде в State** --
в `initState()`, в обработчиках, в `build()` -- без передачи параметра.

### Когда что использовать -- шпаргалка

```
  Нужен State?     Нужен ref?       Используйте
  (initState,      (провайдеры)
   controllers)
  -----------      ----------       --------------------
  Нет              Нет              StatelessWidget
  Нет              Да               ConsumerWidget
  Да               Нет              StatefulWidget
  Да               Да               ConsumerStatefulWidget
```

---

## Примеры

### Пример 1: Простейший провайдер и ConsumerWidget

Создадим провайдер, который возвращает приветствие, и виджет, который его
показывает:

```dart
// Шаг 1: Объявляем провайдер
final greetingProvider = Provider<String>((ref) {
  return 'Добро пожаловать в IsterApp!';
});

// Шаг 2: Используем в виджете
class WelcomeScreen extends ConsumerWidget {
  const WelcomeScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Шаг 3: Читаем значение провайдера
    final greeting = ref.watch(greetingProvider);

    return Scaffold(
      body: Center(
        child: Text(greeting),  // "Добро пожаловать в IsterApp!"
      ),
    );
  }
}
```

### Пример 2: Провайдер, зависящий от другого

Провайдеры могут читать другие провайдеры. Это называется **композиция**:

```dart
// Провайдер 1: текущее время
final currentTimeProvider = Provider<DateTime>((ref) {
  return DateTime.now();
});

// Провайдер 2: приветствие, зависящее от времени
final timeGreetingProvider = Provider<String>((ref) {
  // Читаем значение другого провайдера
  final now = ref.watch(currentTimeProvider);

  if (now.hour < 12) return 'Доброе утро!';
  if (now.hour < 18) return 'Добрый день!';
  return 'Добрый вечер!';
});
```

В IsterApp именно так работает цепочка `storageServiceProvider` -> `apiServiceProvider`:

```dart
// StorageService создаётся независимо
final storageServiceProvider = Provider<StorageService>((ref) {
  return StorageService();
});

// ApiService ЗАВИСИТ от StorageService
final apiServiceProvider = Provider<ApiService>((ref) {
  final storage = ref.read(storageServiceProvider);  // Читает зависимость
  return ApiService(storage);                         // Передаёт в конструктор
});
```

### Пример 3: watch vs read на практике

```dart
class DashboardScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // WATCH: в build() -- подписываемся на изменения
    // Когда приёмы обновятся, build() вызовется снова
    final intakesAsync = ref.watch(todayIntakesProvider);

    return Scaffold(
      appBar: AppBar(
        actions: [
          IconButton(
            icon: const Icon(Icons.logout),
            onPressed: () async {
              // READ: в обработчике -- одноразовое действие
              // Нам не нужно подписываться на authProvider,
              // мы просто хотим вызвать logout()
              await ref.read(authProvider.notifier).logout();
            },
          ),
        ],
      ),
      body: RefreshIndicator(
        onRefresh: () async {
          // INVALIDATE: в обработчике -- перезагрузка данных
          ref.invalidate(todayIntakesProvider);
        },
        child: intakesAsync.when(
          data: (intakes) => ListView.builder(
            itemCount: intakes.length,
            itemBuilder: (context, index) => _IntakeCard(intake: intakes[index]),
          ),
          loading: () => const Center(child: CircularProgressIndicator()),
          error: (error, _) => Center(child: Text('Ошибка: $error')),
        ),
      ),
    );
  }
}
```

---

## Пример из IsterApp

Давайте проследим полный путь данных в IsterApp -- от запуска приложения
до отображения экрана.

### Шаг 1: main.dart -- ProviderScope

```dart
void main() {
  WidgetsFlutterBinding.ensureInitialized();
  runApp(
    const ProviderScope(   // ProviderScope -- контейнер для провайдеров
      child: IsterApp(),   // Всё приложение -- внутри
    ),
  );
}
```

### Шаг 2: app.dart -- ConsumerWidget с watch

```dart
class IsterApp extends ConsumerWidget {
  const IsterApp({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // watch -- подписка на состояние авторизации
    final authState = ref.watch(authProvider);

    return MaterialApp(
      home: authState.when(
        data: (user) => user != null
          ? const DashboardScreen()
          : const AuthScreen(),
        loading: () => const Scaffold(
          body: Center(child: CircularProgressIndicator()),
        ),
        error: (_, __) => const AuthScreen(),
      ),
    );
  }
}
```

### Шаг 3: DashboardScreen -- watch + read + invalidate

```dart
class DashboardScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // WATCH: подписка на приёмы (перестроит виджет при изменении)
    final intakesAsync = ref.watch(todayIntakesProvider);

    return Scaffold(
      appBar: AppBar(
        title: const Text('Сегодня'),
        actions: [
          IconButton(
            icon: const Icon(Icons.logout),
            onPressed: () async {
              // READ: вызов действия (не подписка)
              await ref.read(authProvider.notifier).logout();
            },
          ),
        ],
      ),
      body: RefreshIndicator(
        onRefresh: () async {
          // INVALIDATE: перезагрузка данных
          ref.invalidate(todayIntakesProvider);
        },
        child: intakesAsync.when(
          data: (intakes) => ListView.builder(...),
          loading: () => CircularProgressIndicator(),
          error: (error, _) => Text('Ошибка: $error'),
        ),
      ),
    );
  }
}
```

### Шаг 4: _IntakeCard -- вложенный ConsumerWidget

```dart
class _IntakeCard extends ConsumerWidget {
  final TodayIntake intake;
  const _IntakeCard({required this.intake});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return Card(
      child: ListTile(
        title: Text(intake.medicationName),
        trailing: FilledButton(
          onPressed: () async {
            // READ: вызов функции отметки (одноразовое действие)
            final markIntake = ref.read(markIntakeProvider);
            await markIntake(intake.scheduleId, IntakeStatus.taken);
            // После отметки провайдер сам инвалидирует todayIntakesProvider
          },
          child: const Text('Принял'),
        ),
      ),
    );
  }
}
```

### Полная схема потока данных

```
  main.dart
  +-- ProviderScope
       |
       +-- IsterApp (ConsumerWidget)
            |
            | ref.watch(authProvider)
            |     |
            |     +-- authProvider создаётся
            |     |   AuthNotifier._checkAuth()
            |     |   -> читает storageServiceProvider
            |     |   -> проверяет токен
            |     |   -> state = AsyncValue.data(user/null)
            |     |
            |     +-- authState.when(...)
            |         |
            |         +-- user != null? -> DashboardScreen
            |         |
            |         +-- user == null? -> AuthScreen
            |
            +-- DashboardScreen (ConsumerWidget)
                 |
                 | ref.watch(todayIntakesProvider)
                 |     |
                 |     +-- todayIntakesProvider создаётся
                 |         -> читает apiServiceProvider
                 |         -> api.getTodayIntakes()
                 |         -> возвращает AsyncValue<List<TodayIntake>>
                 |
                 +-- intakesAsync.when(data:, loading:, error:)
                      |
                      +-- _IntakeCard
                           |
                           | onPressed:
                           | ref.read(markIntakeProvider)
                           |     |
                           |     +-- api.recordIntake(...)
                           |     +-- ref.invalidate(todayIntakesProvider)
                           |         -> провайдер перезагружается
                           |         -> DashboardScreen перестраивается
```

---

## Частые ошибки

### Ошибка 1: ref.watch() в обработчике события

```dart
// ПЛОХО: watch в onPressed
onPressed: () {
  final data = ref.watch(myProvider);  // НЕТ! watch -- только в build()
  doSomething(data);
},

// ХОРОШО: read в onPressed
onPressed: () {
  final data = ref.read(myProvider);   // ДА! read -- в обработчиках
  doSomething(data);
},
```

### Ошибка 2: ref.read() в build()

```dart
// ПЛОХО: read в build -- виджет не обновится при изменении
@override
Widget build(BuildContext context, WidgetRef ref) {
  final intakes = ref.read(todayIntakesProvider);  // НЕТ!
  return Text('Приёмов: ${intakes.length}');
}

// ХОРОШО: watch в build -- виджет обновится
@override
Widget build(BuildContext context, WidgetRef ref) {
  final intakes = ref.watch(todayIntakesProvider);  // ДА!
  return Text('Приёмов: ${intakes.length}');
}
```

### Ошибка 3: Забыть ProviderScope

```dart
// ПЛОХО: нет ProviderScope -- ничего не работает
void main() {
  runApp(const IsterApp());  // ProviderNotFound exception!
}

// ХОРОШО: ProviderScope оборачивает всё
void main() {
  runApp(
    const ProviderScope(
      child: IsterApp(),
    ),
  );
}
```

### Ошибка 4: Использовать StatelessWidget вместо ConsumerWidget

```dart
// ПЛОХО: StatelessWidget не имеет ref
class MyScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    // ref не доступен!
    // final data = ref.watch(myProvider);  // Ошибка компиляции
  }
}

// ХОРОШО: ConsumerWidget
class MyScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final data = ref.watch(myProvider);  // Работает!
  }
}
```

### Ошибка 5: Путать .notifier и значение

При работе с StateNotifierProvider есть два способа обращения:

```dart
// Получить ЗНАЧЕНИЕ (текущее состояние) -- для отображения в UI
final authState = ref.watch(authProvider);
// authState имеет тип AsyncValue<User?>

// Получить NOTIFIER (объект-управитель) -- для вызова методов
final authNotifier = ref.read(authProvider.notifier);
// authNotifier имеет тип AuthNotifier
// Можно вызвать: authNotifier.login(), authNotifier.logout()
```

```dart
// ПЛОХО: пытаемся вызвать метод на значении
ref.read(authProvider).login(email, password);  // ОШИБКА! У AsyncValue нет метода login

// ХОРОШО: вызываем метод на notifier
ref.read(authProvider.notifier).login(email, password);  // Правильно!
```

---

## Практика

### Задание 1: Определите метод ref

Для каждой ситуации укажите, какой метод использовать: `watch`, `read`,
`listen` или `invalidate`.

1. Отобразить список лекарств на экране
2. Вызвать logout при нажатии кнопки
3. Показать SnackBar при ошибке авторизации
4. Обновить данные при pull-to-refresh
5. Отобразить имя пользователя в AppBar
6. Отметить приём лекарства при нажатии "Принял"
7. Перейти на другой экран когда авторизация успешна

<details>
<summary>Ответы</summary>

1. `ref.watch(medicationsProvider)` -- подписка для UI
2. `ref.read(authProvider.notifier).logout()` -- действие в обработчике
3. `ref.listen(authProvider, ...)` -- побочный эффект
4. `ref.invalidate(todayIntakesProvider)` -- перезагрузка
5. `ref.watch(authProvider)` -- подписка для UI
6. `ref.read(markIntakeProvider)` -- действие в обработчике
7. `ref.listen(authProvider, ...)` -- побочный эффект (навигация)

</details>

### Задание 2: Исправьте ошибки

Найдите и исправьте все ошибки в этом коде:

```dart
void main() {
  runApp(const MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: HomeScreen(),
    );
  }
}

class HomeScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final data = ref.read(dataProvider);

    return Scaffold(
      body: Text('$data'),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          final newData = ref.watch(otherProvider);
          print(newData);
        },
      ),
    );
  }
}
```

<details>
<summary>Ответы</summary>

Ошибки:
1. Нет `ProviderScope` в main
2. `MyApp` должен быть `ConsumerWidget` (если использует ref) или остаться StatelessWidget (если не использует)
3. `HomeScreen` наследует `StatelessWidget`, но у build() два параметра -- нужен `ConsumerWidget`
4. В build() используется `ref.read()` вместо `ref.watch()` для подписки
5. В onPressed используется `ref.watch()` вместо `ref.read()`

Исправленный код:
```dart
void main() {
  runApp(const ProviderScope(child: MyApp()));
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(home: HomeScreen());
  }
}

class HomeScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final data = ref.watch(dataProvider);

    return Scaffold(
      body: Text('$data'),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          final newData = ref.read(otherProvider);
          print(newData);
        },
      ),
    );
  }
}
```

</details>

### Задание 3: Напишите виджет с Riverpod

Создайте ConsumerWidget, который:
1. Подписывается на `medicationsProvider` через `ref.watch()`
2. Показывает CircularProgressIndicator при загрузке
3. Показывает список лекарств при получении данных
4. Показывает сообщение об ошибке при ошибке
5. Имеет кнопку обновления через `ref.invalidate()`

<details>
<summary>Возможный ответ</summary>

```dart
class MedicationsScreen extends ConsumerWidget {
  const MedicationsScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final medsAsync = ref.watch(medicationsProvider);

    return Scaffold(
      appBar: AppBar(
        title: const Text('Мои лекарства'),
        actions: [
          IconButton(
            icon: const Icon(Icons.refresh),
            onPressed: () => ref.invalidate(medicationsProvider),
          ),
        ],
      ),
      body: medsAsync.when(
        loading: () => const Center(child: CircularProgressIndicator()),
        error: (error, _) => Center(child: Text('Ошибка: $error')),
        data: (medications) => ListView.builder(
          itemCount: medications.length,
          itemBuilder: (context, index) {
            final med = medications[index];
            return ListTile(
              title: Text(med.name),
              subtitle: Text(med.type.displayName),
            );
          },
        ),
      ),
    );
  }
}
```

</details>

---

## Что дальше

В этом файле мы познакомились с основами Riverpod:

- **ProviderScope** -- контейнер, который оборачивает приложение
- **Provider** -- объявление источника данных
- **ref.watch()** -- подписка в build (перестраивает виджет)
- **ref.read()** -- одноразовое чтение в обработчиках
- **ref.listen()** -- слушатель для побочных эффектов
- **ref.invalidate()** -- перезагрузка данных
- **ConsumerWidget** / **ConsumerStatefulWidget** -- виджеты с доступом к ref

В следующем файле мы подробно разберём **все типы провайдеров** в Riverpod:
Provider, StateProvider, FutureProvider, StreamProvider, StateNotifierProvider.
Узнаем, какой тип для какой задачи подходит, и когда использовать .autoDispose
и .family.

**Следующий файл**: `03-riverpod-providers.md` -- Типы провайдеров в Riverpod
