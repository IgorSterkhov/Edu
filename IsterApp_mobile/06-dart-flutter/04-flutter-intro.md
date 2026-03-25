# Flutter -- кроссплатформенный UI фреймворк

## Что вы узнаете

- Что такое Flutter и чем он принципиально отличается от других фреймворков
- Архитектура Flutter: Framework, Engine (Skia/Impeller), Platform
- Философия "Всё -- виджет" (Everything is a Widget)
- Дерево виджетов (Widget Tree) -- основа Flutter-приложения
- Hot Reload и Hot Restart -- мгновенная обратная связь при разработке
- Структура Flutter-проекта: lib/, pubspec.yaml, android/, ios/
- main() и runApp() -- точка входа в приложение
- MaterialApp -- корневой виджет приложения
- Scaffold, AppBar, Body -- каркас экрана
- Навигация: Navigator, Routes -- переходы между экранами
- BuildContext -- контекст виджета в дереве
- Как структурирован проект IsterApp: main.dart, app.dart, features/

---

## Простыми словами

### Аналогия: конструктор LEGO

Представьте, что вы собираете модель из LEGO. У вас есть набор стандартных
деталей: кирпичики, пластины, арки, колёса. Из них вы собираете что-то
уникальное -- дом, машину, корабль.

Flutter работает точно так же:

```
  LEGO                          FLUTTER
  +------------------------+   +------------------------+
  | Кирпичик 2x4           |   | Container              |
  | Кирпичик 1x2           |   | Text                   |
  | Пластина 4x8           |   | Column, Row            |
  | Арка                    |   | Card                   |
  | Колесо                  |   | IconButton             |
  | Минифигурка             |   | CircleAvatar           |
  | Дверь                   |   | Drawer                 |
  | Окно                    |   | Dialog                 |
  +------------------------+   +------------------------+
         |                              |
         v                              v
  Собираете модель              Собираете интерфейс
  из деталей                    из виджетов
```

Но есть важное отличие: в LEGO детали физические, а в Flutter -- **каждый
виджет может содержать внутри себя другие виджеты**. Это как матрёшка:
виджеты вкладываются друг в друга, образуя дерево.

### Почему Flutter, а не другие фреймворки?

```
  +-------------------+------------------+------------------+
  |                   | React Native     | Flutter          |
  +-------------------+------------------+------------------+
  | Язык              | JavaScript       | Dart             |
  | Рисование UI      | Нативные         | Свой движок      |
  |                   | компоненты ОС    | (Skia/Impeller)  |
  | Мост к платформе  | JavaScript Bridge| Прямая компиляция|
  | Производительность| Хорошая          | Отличная         |
  | Внешний вид       | Как нативное     | Одинаковый       |
  |                   | приложение ОС    | на всех          |
  |                   |                  | платформах       |
  | Hot Reload        | Да               | Да (быстрее)     |
  +-------------------+------------------+------------------+
```

**React Native** использует нативные компоненты платформы через JavaScript
мост. Кнопка на Android выглядит как Android-кнопка, на iOS -- как
iOS-кнопка.

**Flutter** рисует **каждый пиксель самостоятельно** через движок Skia
(или Impeller). Это значит: один и тот же интерфейс на всех платформах,
полный контроль над каждым пикселем, никаких "мостов".

```
  React Native:
  JS код --> [Bridge] --> Нативные виджеты ОС --> Экран
                |
                v
          (Узкое место: мост между JS и нативным кодом)

  Flutter:
  Dart код --> [Skia/Impeller Engine] --> Экран
                |
                v
          (Рисует напрямую, без посредников!)
```

---

## Архитектура Flutter

### Три уровня

```
  +----------------------------------------------------------+
  |                    ВАШ КОД (Dart)                        |
  |  Виджеты, бизнес-логика, навигация, состояние            |
  +----------------------------------------------------------+
                          |
  +----------------------------------------------------------+
  |              FRAMEWORK (Dart)                            |
  |                                                          |
  |  Material / Cupertino     <-- Готовые компоненты UI      |
  |  Widgets                  <-- Базовые виджеты            |
  |  Rendering                <-- Система отрисовки          |
  |  Animation                <-- Анимации                   |
  |  Painting                 <-- Рисование                  |
  |  Gestures                 <-- Обработка жестов           |
  |  Foundation               <-- Базовые утилиты            |
  +----------------------------------------------------------+
                          |
  +----------------------------------------------------------+
  |              ENGINE (C/C++)                              |
  |                                                          |
  |  Skia / Impeller          <-- Графический движок         |
  |  Dart Runtime             <-- Виртуальная машина Dart    |
  |  Text Layout              <-- Отрисовка текста           |
  |  Platform Channels        <-- Связь с нативным кодом     |
  +----------------------------------------------------------+
                          |
  +----------------------------------------------------------+
  |              EMBEDDER (Platform-specific)                |
  |                                                          |
  |  Android (Java/Kotlin)    <-- Запуск на Android          |
  |  iOS (Objective-C/Swift)  <-- Запуск на iOS              |
  |  Windows / macOS / Linux  <-- Десктоп                    |
  |  Web (HTML/Canvas)        <-- Браузер                    |
  +----------------------------------------------------------+
```

### Что это значит для вас

1. Вы пишете код на **Dart** (верхний уровень)
2. Используете готовые **виджеты** из Framework (Material Design)
3. Flutter **сам** отрисовывает интерфейс через Engine
4. Embedder **запускает** приложение на нужной платформе

Вы не думаете о том, как пиксели появляются на экране. Вы описываете
**что** должно быть на экране, а Flutter решает **как** это нарисовать.

---

## "Всё -- виджет" (Everything is a Widget)

Это главная философия Flutter. Всё, что вы видите (и не видите) на экране --
это виджет:

```
  Scaffold                    <-- Каркас экрана         (виджет)
  +-- AppBar                  <-- Верхняя панель        (виджет)
  |   +-- Text("Сегодня")    <-- Текст заголовка       (виджет)
  |   +-- IconButton          <-- Кнопка "Выйти"       (виджет)
  |       +-- Icon            <-- Иконка                (виджет)
  +-- Body
  |   +-- ListView            <-- Список                (виджет)
  |       +-- Card            <-- Карточка              (виджет)
  |           +-- ListTile    <-- Элемент списка        (виджет)
  |               +-- Text    <-- Текст                 (виджет)
  |               +-- Icon    <-- Иконка                (виджет)
  +-- FAB                     <-- Плавающая кнопка      (виджет)
      +-- Icon(Icons.add)     <-- Иконка "+"            (виджет)
```

Но виджетами являются не только **видимые** элементы:

```
  Padding       <-- Отступы              (невидимый виджет)
  Center        <-- Центрирование        (невидимый виджет)
  SizedBox      <-- Размер               (невидимый виджет)
  GestureDetector <-- Обработка жестов   (невидимый виджет)
  Theme         <-- Тема оформления      (невидимый виджет)
  MediaQuery    <-- Размер экрана        (невидимый виджет)
  Provider      <-- Управление данными   (невидимый виджет)
```

### Виджеты -- это описание UI, а не сам UI

Важнейший момент: виджет -- это **инструкция** для Flutter, а не реальный
элемент на экране. Виджеты **неизменяемые** (immutable) и **легковесные**.
Flutter может создавать и уничтожать тысячи виджетов за секунду.

```
  Виджет (описание)           Элемент (реальный)         Рендер-объект
  "Нарисуй красный           "Я управляю                "Я занимаю
   квадрат 100x100"           этим квадратом"             100x100 пикселей
                                                          и я красный"
  Widget Tree       --->     Element Tree       --->    Render Tree
  (что нарисовать)           (управление)               (как нарисовать)
```

---

## Дерево виджетов (Widget Tree)

Каждое Flutter-приложение -- это **дерево** виджетов. Корень дерева --
MaterialApp (или CupertinoApp). Каждый виджет может содержать дочерние
виджеты.

```
  MaterialApp
  |
  +-- IsterApp (ConsumerWidget)
      |
      +-- MaterialApp
          |
          +-- Scaffold
              |
              +-- AppBar
              |   |
              |   +-- Text("Сегодня")
              |   |
              |   +-- Row
              |       |
              |       +-- IconButton (Препараты)
              |       |
              |       +-- IconButton (Выйти)
              |
              +-- Body
              |   |
              |   +-- RefreshIndicator
              |       |
              |       +-- ListView.builder
              |           |
              |           +-- Card (для каждого приёма)
              |               |
              |               +-- ListTile
              |                   |
              |                   +-- CircleAvatar
              |                   +-- Text (название)
              |                   +-- Text (время)
              |                   +-- FilledButton("Принял")
              |
              +-- (нет FloatingActionButton на дашборде)
```

### Перестроение дерева

Когда состояние меняется (например, пользователь нажал "Принял"),
Flutter **перестраивает** часть дерева. Но не всё дерево! Только ту ветку,
которая зависит от изменённого состояния.

```
  ДО нажатия:                    ПОСЛЕ нажатия:

  Card                           Card
  +-- ListTile                   +-- ListTile
      +-- CircleAvatar (серый)       +-- CircleAvatar (зелёный)  <-- ИЗМЕНЕНО
      +-- Text("Витамин D")         +-- Text("Витамин D")       (перечёркнут)
      +-- Text("08:00")             +-- Text("08:00")
      +-- FilledButton("Принял")    +-- Icon(check)              <-- ИЗМЕНЕНО
```

---

## Hot Reload и Hot Restart

### Hot Reload -- мгновенное обновление (< 1 секунды)

```
  ВЫ: Меняете цвет кнопки с синего на красный
  ВЫ: Сохраняете файл (Ctrl+S)
  FLUTTER: Перекомпилирует ТОЛЬКО изменённый код
  FLUTTER: Обновляет UI БЕЗ потери состояния

  Результат:
  - Кнопка стала красной
  - Данные в формах сохранились
  - Позиция прокрутки сохранилась
  - Текущий экран остался тем же

  Время: ~300мс
```

### Hot Restart -- полный перезапуск (2-3 секунды)

```
  ВЫ: Добавляете новое поле в класс
  ВЫ: Нажимаете Hot Restart (Shift+R в терминале)
  FLUTTER: Перекомпилирует ВСЁ
  FLUTTER: Запускает приложение С НУЛЯ

  Результат:
  - Все изменения применены
  - Состояние СБРОШЕНО
  - Приложение начинает с начального экрана

  Время: ~2-3 секунды
```

### Когда что использовать

```
  +----------------------------+------------------+------------------+
  | Изменение                  | Hot Reload       | Hot Restart      |
  +----------------------------+------------------+------------------+
  | Цвет, размер, текст       | Да               | Не нужен         |
  | Добавить виджет            | Да               | Не нужен         |
  | Изменить логику build()    | Да               | Не нужен         |
  | Добавить поле в State      | Нет, нужен       | Да               |
  | Изменить initState()       | Нет, нужен       | Да               |
  | Изменить main()            | Нет, нужен       | Да               |
  | Добавить зависимость       | Нет              | Перезапуск       |
  +----------------------------+------------------+------------------+
```

---

## Структура Flutter-проекта

```
  mobile/                          <-- Корень Flutter-проекта
  |
  +-- lib/                         <-- ВАШ КОД (основная папка)
  |   +-- main.dart                <-- Точка входа
  |   +-- app.dart                 <-- Корневой виджет
  |   +-- core/                    <-- Общие утилиты
  |   |   +-- theme/
  |   |   |   +-- app_theme.dart   <-- Настройка темы
  |   |   +-- config/
  |   |       +-- api_config.dart  <-- Конфигурация API
  |   +-- models/                  <-- Модели данных
  |   |   +-- user.dart
  |   |   +-- medication.dart
  |   |   +-- schedule.dart
  |   |   +-- intake.dart
  |   +-- services/                <-- Сервисы (API, хранилище)
  |   |   +-- api_service.dart
  |   |   +-- storage_service.dart
  |   +-- providers/               <-- Глобальные провайдеры
  |   |   +-- providers.dart
  |   +-- features/                <-- Фичи (экраны + логика)
  |       +-- auth/                <-- Авторизация
  |       |   +-- providers/
  |       |   +-- presentation/
  |       |       +-- screens/
  |       +-- dashboard/           <-- Дашборд
  |       |   +-- providers/
  |       |   +-- presentation/
  |       |       +-- screens/
  |       +-- medications/         <-- Препараты
  |           +-- providers/
  |           +-- presentation/
  |               +-- screens/
  |               +-- widgets/
  |
  +-- pubspec.yaml                 <-- Зависимости и метаданные
  +-- android/                     <-- Нативный код Android
  +-- ios/                         <-- Нативный код iOS
  +-- test/                        <-- Тесты
  +-- web/                         <-- Web-версия
  +-- build/                       <-- Скомпилированные файлы
```

### pubspec.yaml -- "паспорт" проекта

```yaml
name: ister_app
description: Приложение для учёта лекарств и БАДов
version: 1.0.0+1

environment:
  sdk: '>=3.0.0 <4.0.0'

dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.4.0       # State management
  dio: ^5.3.0                     # HTTP клиент
  flutter_secure_storage: ^9.0.0  # Безопасное хранилище
  drift: ^2.13.0                  # Локальная БД

dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^3.0.0           # Правила линтера
```

---

## main() и runApp() -- точка входа

Файл: `mobile/lib/main.dart`

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

import 'app.dart';

// main() -- точка входа в ЛЮБУЮ Dart-программу
void main() {
  // Гарантируем, что Flutter-движок инициализирован
  // Необходимо, если вы вызываете нативный код ДО runApp()
  WidgetsFlutterBinding.ensureInitialized();

  // runApp() -- запускает Flutter-приложение
  // Принимает ОДИН виджет -- корень дерева виджетов
  runApp(
    // ProviderScope -- обёртка Riverpod (state management)
    // Должна быть на самом верху дерева
    const ProviderScope(
      child: IsterApp(),  // Наш корневой виджет
    ),
  );
}
```

```
  Что происходит при запуске:

  1. main() вызывается
  2. WidgetsFlutterBinding.ensureInitialized()
     -> Flutter-движок готов к работе
  3. runApp(ProviderScope(child: IsterApp()))
     -> Создаётся дерево виджетов:
        ProviderScope
        +-- IsterApp
            +-- MaterialApp
                +-- AuthScreen или DashboardScreen
  4. Flutter рисует первый кадр
  5. Event Loop начинает обрабатывать события
```

---

## MaterialApp -- корневой виджет

Файл: `mobile/lib/app.dart`

```dart
class IsterApp extends ConsumerWidget {
  const IsterApp({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Следим за состоянием авторизации
    final authState = ref.watch(authProvider);

    return MaterialApp(
      // ===== Основные настройки =====
      title: 'IsterApp',                    // Название приложения
      debugShowCheckedModeBanner: false,     // Убрать красную ленту DEBUG

      // ===== Темы оформления =====
      theme: AppTheme.lightTheme,            // Светлая тема
      darkTheme: AppTheme.darkTheme,         // Тёмная тема
      themeMode: ThemeMode.system,           // Следовать за системой

      // ===== Начальный экран =====
      // authState.when -- обработка всех состояний AsyncValue
      home: authState.when(
        // Данные загружены -- проверяем авторизацию
        data: (user) => user != null
          ? const DashboardScreen()   // Авторизован -> Дашборд
          : const AuthScreen(),       // Не авторизован -> Логин

        // Загрузка -- показываем индикатор
        loading: () => const Scaffold(
          body: Center(child: CircularProgressIndicator()),
        ),

        // Ошибка -- показываем экран логина
        error: (_, __) => const AuthScreen(),
      ),
    );
  }
}
```

### Что делает MaterialApp

```
  MaterialApp настраивает:
  +------------------------------------------+
  | 1. Навигацию (Navigator)                 |
  | 2. Тему (Theme)                          |
  | 3. Локализацию (Localizations)           |
  | 4. MediaQuery (размер экрана, ориентация)|
  | 5. Жесты (обработка back button и т.д.)  |
  +------------------------------------------+
         |
         v
  Scaffold -- каркас конкретного экрана
```

---

## Scaffold, AppBar, Body

**Scaffold** -- "каркас" экрана. Предоставляет стандартную структуру
Material Design экрана.

```dart
Scaffold(
  // Верхняя панель
  appBar: AppBar(
    title: const Text('Сегодня'),
    actions: [                           // Кнопки справа в AppBar
      IconButton(
        icon: const Icon(Icons.medication_outlined),
        tooltip: 'Препараты',
        onPressed: () { /* навигация */ },
      ),
      IconButton(
        icon: const Icon(Icons.logout),
        tooltip: 'Выйти',
        onPressed: () { /* выход */ },
      ),
    ],
  ),

  // Основное содержимое
  body: ListView.builder(
    itemCount: items.length,
    itemBuilder: (context, index) => ItemCard(item: items[index]),
  ),

  // Плавающая кнопка действия
  floatingActionButton: FloatingActionButton(
    onPressed: () { /* добавить */ },
    child: const Icon(Icons.add),
  ),

  // Нижняя навигационная панель (опционально)
  // bottomNavigationBar: NavigationBar(...),

  // Боковое меню (опционально)
  // drawer: Drawer(...),
)
```

```
  +------------------------------------+
  | AppBar                             |
  |  [<-]  Заголовок      [btn] [btn]  |
  +------------------------------------+
  |                                    |
  |  Body (основное содержимое)        |
  |                                    |
  |  +------------------------------+  |
  |  | Card                         |  |
  |  +------------------------------+  |
  |                                    |
  |  +------------------------------+  |
  |  | Card                         |  |
  |  +------------------------------+  |
  |                                    |
  |  +------------------------------+  |
  |  | Card                         |  |
  |  +------------------------------+  |
  |                                    |
  |                           [FAB]    |
  +------------------------------------+
  | BottomNavigationBar (опционально)  |
  +------------------------------------+
```

---

## Навигация: Navigator и Routes

### Императивная навигация (Navigator.push/pop)

```dart
// Перейти на новый экран (добавить в стек)
Navigator.of(context).push(
  MaterialPageRoute(
    builder: (_) => const MedicationsScreen(),
  ),
);

// Вернуться назад (убрать из стека)
Navigator.of(context).pop();

// Вернуться назад с результатом
Navigator.of(context).pop(result);
```

### Как это работает: стек экранов

```
  Navigator -- это СТЕК экранов:

  push(Medications)     push(AddDialog)     pop()               pop()

  +------------+       +------------+       +------------+      +--------+
  |            |       | AddDialog  |       |            |      |        |
  +------------+       +------------+       +------------+      |Dashboard|
  |Medications |       |Medications |       |Medications |      |        |
  +------------+       +------------+       +------------+      +--------+
  | Dashboard  |       | Dashboard  |       | Dashboard  |
  +------------+       +------------+       +------------+
```

### Навигация в IsterApp

```dart
// Из DashboardScreen -- переход к списку препаратов
IconButton(
  icon: const Icon(Icons.medication_outlined),
  tooltip: 'Препараты',
  onPressed: () {
    Navigator.of(context).push(
      MaterialPageRoute(
        builder: (_) => const MedicationsScreen(),
      ),
    );
  },
),

// Из MedicationsScreen -- открытие диалога добавления
floatingActionButton: FloatingActionButton(
  onPressed: () async {
    // showDialog возвращает Future с результатом
    final result = await showDialog<MedicationCreate>(
      context: context,
      builder: (_) => const AddMedicationDialog(),
    );
    // result будет null, если диалог закрыли без результата
    if (result != null) {
      final create = ref.read(createMedicationProvider);
      await create(result);
    }
  },
  child: const Icon(Icons.add),
),

// Из AddMedicationDialog -- закрытие с результатом
Navigator.of(context).pop(medication); // Передаём данные назад
```

### Именованные маршруты (Named Routes)

```dart
// Определение маршрутов в MaterialApp
MaterialApp(
  routes: {
    '/': (_) => const DashboardScreen(),
    '/medications': (_) => const MedicationsScreen(),
    '/auth': (_) => const AuthScreen(),
  },
);

// Навигация по имени
Navigator.of(context).pushNamed('/medications');

// С аргументами
Navigator.of(context).pushNamed(
  '/medication-detail',
  arguments: medication,
);
```

---

## BuildContext -- контекст виджета

**BuildContext** -- это "адрес" виджета в дереве. Через него виджет может:
- Найти тему: `Theme.of(context)`
- Найти размер экрана: `MediaQuery.of(context)`
- Показать Snackbar: `ScaffoldMessenger.of(context)`
- Навигировать: `Navigator.of(context)`

```dart
@override
Widget build(BuildContext context) {
  // context -- "я здесь в дереве виджетов"

  // Получить текущую тему
  final theme = Theme.of(context);
  final colorScheme = theme.colorScheme;

  // Получить размер экрана
  final screenWidth = MediaQuery.of(context).size.width;

  // Получить текстовые стили из темы
  final headlineStyle = theme.textTheme.headlineLarge;

  return Scaffold(
    body: Center(
      child: Text(
        'IsterApp',
        style: headlineStyle?.copyWith(
          color: colorScheme.primary,
        ),
      ),
    ),
  );
}
```

```
  Дерево виджетов:

  MaterialApp  (ThemeData живёт здесь)
  |
  +-- Scaffold  (ScaffoldMessenger живёт здесь)
      |
      +-- Column
          |
          +-- Text  <-- context этого Text "видит" всё выше:
                        Theme, Scaffold, MediaQuery и т.д.
```

### context.mounted -- проверка после await

```dart
Future<void> _submit() async {
  try {
    await api.login(email, password);
  } catch (e) {
    // После await виджет мог быть уничтожен!
    // Проверяем, что context ещё валидный
    if (mounted) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Ошибка: $e')),
      );
    }
  }
}
```

---

## Пример из IsterApp

### Полная картина запуска приложения

```
  1. main.dart
     |
     +-- WidgetsFlutterBinding.ensureInitialized()
     +-- runApp(ProviderScope(child: IsterApp()))
         |
  2. app.dart -- IsterApp (ConsumerWidget)
     |
     +-- ref.watch(authProvider)   // Подписка на состояние авторизации
     +-- MaterialApp(
     |     theme: AppTheme.lightTheme,
     |     darkTheme: AppTheme.darkTheme,
     |     themeMode: ThemeMode.system,
     |     home: ... // зависит от authState
     |   )
     |
  3. authState.when(
       data: (user) =>
         user != null ? DashboardScreen : AuthScreen,
       loading: () => CircularProgressIndicator,
       error: (_, __) => AuthScreen,
     )
     |
  4. Если авторизован:
     DashboardScreen
     +-- AppBar("Сегодня")
     |   +-- IconButton(Препараты) --> Navigator.push(MedicationsScreen)
     |   +-- IconButton(Выйти) --> authProvider.logout()
     +-- ListView.builder (карточки приёмов)
         +-- _IntakeCard для каждого приёма

  5. Если НЕ авторизован:
     AuthScreen
     +-- Form
         +-- TextFormField (email)
         +-- TextFormField (пароль)
         +-- FilledButton (Войти / Зарегистрироваться)
```

### Структура feature-модуля

В IsterApp используется **feature-based** структура. Каждая фича --
самостоятельный модуль со своими провайдерами, экранами и виджетами.

```
  features/
  |
  +-- auth/                    <-- Фича: Авторизация
  |   +-- providers/
  |   |   +-- auth_provider.dart    (StateNotifier + AsyncValue)
  |   +-- presentation/
  |       +-- screens/
  |           +-- auth_screen.dart  (ConsumerStatefulWidget)
  |
  +-- dashboard/               <-- Фича: Главный экран
  |   +-- providers/
  |   |   +-- dashboard_provider.dart (FutureProvider для приёмов)
  |   +-- presentation/
  |       +-- screens/
  |           +-- dashboard_screen.dart (ConsumerWidget)
  |
  +-- medications/             <-- Фича: Список препаратов
      +-- providers/
      |   +-- medications_provider.dart (FutureProvider + действия)
      +-- presentation/
          +-- screens/
          |   +-- medications_screen.dart (ConsumerWidget)
          +-- widgets/
              +-- add_medication_dialog.dart (StatefulWidget)
```

### Провайдеры -- глобальные сервисы

Файл: `mobile/lib/providers/providers.dart`

```dart
// Провайдеры для сервисов, используемых во всём приложении
// Provider -- создаёт один экземпляр сервиса

final storageServiceProvider = Provider<StorageService>((ref) {
  return StorageService();
  // StorageService -- обёртка над flutter_secure_storage
  // Хранит JWT-токены в зашифрованном хранилище ОС
});

final apiServiceProvider = Provider<ApiService>((ref) {
  final storage = ref.read(storageServiceProvider);
  return ApiService(storage);
  // ApiService -- обёртка над Dio (HTTP-клиент)
  // Автоматически добавляет токен к каждому запросу
});
```

### Навигация между экранами

```dart
// dashboard_screen.dart -- переход к списку препаратов
IconButton(
  icon: const Icon(Icons.medication_outlined),
  tooltip: 'Препараты',
  onPressed: () {
    Navigator.of(context).push(
      MaterialPageRoute(builder: (_) => const MedicationsScreen()),
    );
  },
),

// medications_screen.dart -- открытие диалога
final result = await showDialog<MedicationCreate>(
  context: context,
  builder: (_) => const AddMedicationDialog(),
);

// add_medication_dialog.dart -- возврат результата
Navigator.of(context).pop(medication); // Передаём MedicationCreate назад
```

---

## Частые ошибки

### Ошибка 1: Не использовать const

```dart
// НЕПРАВИЛЬНО -- виджет пересоздаётся при каждом build()
child: SizedBox(height: 16)

// ПРАВИЛЬНО -- const виджет создаётся ОДИН РАЗ
child: const SizedBox(height: 16)

// const позволяет Flutter пропускать перестроение неизменных поддеревьев
// Это ЗНАЧИТЕЛЬНО повышает производительность
```

### Ошибка 2: Использовать context после await

```dart
// НЕПРАВИЛЬНО -- context может быть невалидным
Future<void> save() async {
  await api.save(data);
  Navigator.of(context).pop(); // Виджет мог быть уничтожен!
}

// ПРАВИЛЬНО -- проверяем mounted
Future<void> save() async {
  await api.save(data);
  if (mounted) {
    Navigator.of(context).pop();
  }
}
```

### Ошибка 3: Слишком глубокая вложенность виджетов

```dart
// ПЛОХО -- "widget hell", невозможно читать
Scaffold(
  body: Padding(
    padding: EdgeInsets.all(16),
    child: Column(
      children: [
        Container(
          decoration: BoxDecoration(...),
          child: Padding(
            padding: EdgeInsets.all(8),
            child: Row(
              children: [
                Expanded(
                  child: Text('Слишком глубоко!'),
                ),
              ],
            ),
          ),
        ),
      ],
    ),
  ),
);

// ХОРОШО -- вынести в отдельные виджеты
Scaffold(
  body: Padding(
    padding: const EdgeInsets.all(16),
    child: Column(
      children: [
        _MedicationCard(medication: med), // Отдельный виджет!
      ],
    ),
  ),
);
```

### Ошибка 4: Забыть WidgetsFlutterBinding

```dart
// НЕПРАВИЛЬНО -- может упасть, если до runApp есть нативные вызовы
void main() {
  // SharedPreferences.getInstance(); // ОШИБКА!
  runApp(const MyApp());
}

// ПРАВИЛЬНО
void main() {
  WidgetsFlutterBinding.ensureInitialized(); // Инициализируем движок
  runApp(const MyApp());
}
```

### Ошибка 5: Бизнес-логика внутри виджетов

```dart
// ПЛОХО -- логика в build()
Widget build(BuildContext context) {
  // Фильтрация, сортировка, вычисления прямо в build -- медленно!
  final filtered = medications.where((m) => m.isActive).toList();
  filtered.sort((a, b) => a.name.compareTo(b.name));
  // ...
}

// ХОРОШО -- логика в провайдере, виджет только отображает
// В провайдере:
final activeMedicationsProvider = Provider<List<Medication>>((ref) {
  final all = ref.watch(medicationsProvider);
  return all.where((m) => m.isActive).toList()
    ..sort((a, b) => a.name.compareTo(b.name));
});

// В виджете:
Widget build(BuildContext context, WidgetRef ref) {
  final medications = ref.watch(activeMedicationsProvider);
  // Виджет просто отображает готовые данные
}
```

---

## Практика

### Задание 1: Структура проекта

Создайте на бумаге (или в текстовом файле) структуру Flutter-проекта
для приложения "Список задач" (ToDo). Определите:
- Какие модели данных нужны?
- Какие экраны?
- Какие сервисы?
- Какие провайдеры?

<details>
<summary>Решение</summary>

```
todo_app/
+-- lib/
    +-- main.dart
    +-- app.dart
    +-- core/
    |   +-- theme/
    |       +-- app_theme.dart
    +-- models/
    |   +-- task.dart          (id, title, description, isDone, createdAt)
    |   +-- task_list.dart     (id, name, tasks)
    +-- services/
    |   +-- api_service.dart
    |   +-- storage_service.dart
    +-- providers/
    |   +-- providers.dart
    +-- features/
        +-- tasks/
        |   +-- providers/
        |   |   +-- tasks_provider.dart
        |   +-- presentation/
        |       +-- screens/
        |       |   +-- tasks_screen.dart
        |       +-- widgets/
        |           +-- task_card.dart
        |           +-- add_task_dialog.dart
        +-- settings/
            +-- presentation/
                +-- screens/
                    +-- settings_screen.dart
```

</details>

### Задание 2: Widget Tree

Нарисуйте дерево виджетов для экрана добавления лекарства из IsterApp.
Экран содержит: заголовок "Новый препарат", поля ввода (название, тип,
дозировка, заметки), кнопки "Отмена" и "Добавить".

<details>
<summary>Решение</summary>

```
AlertDialog
+-- Text("Новый препарат")                    [title]
+-- Form                                       [content]
|   +-- SingleChildScrollView
|       +-- Column
|           +-- TextFormField (Название *)
|           +-- SizedBox(height: 16)
|           +-- DropdownButtonFormField (Тип)
|           +-- SizedBox(height: 16)
|           +-- TextFormField (Дозировка)
|           +-- SizedBox(height: 16)
|           +-- TextFormField (Заметки)
+-- TextButton("Отмена")                       [actions[0]]
+-- FilledButton("Добавить")                   [actions[1]]
```

</details>

### Задание 3: Навигация

Опишите словами (или кодом), как реализовать навигацию для следующего
сценария: Пользователь на DashboardScreen нажимает на карточку лекарства
-> открывается MedicationDetailScreen -> пользователь нажимает "Удалить"
-> подтверждает в диалоге -> возвращается на DashboardScreen.

<details>
<summary>Решение</summary>

```dart
// 1. На DashboardScreen -- нажатие на карточку
onTap: () async {
  final wasDeleted = await Navigator.of(context).push<bool>(
    MaterialPageRoute(
      builder: (_) => MedicationDetailScreen(medication: med),
    ),
  );
  // Если лекарство удалено -- обновить список
  if (wasDeleted == true) {
    ref.invalidate(todayIntakesProvider);
  }
},

// 2. На MedicationDetailScreen -- кнопка "Удалить"
onPressed: () async {
  final confirmed = await showDialog<bool>(
    context: context,
    builder: (context) => AlertDialog(
      title: const Text('Удалить препарат?'),
      actions: [
        TextButton(
          onPressed: () => Navigator.pop(context, false),
          child: const Text('Отмена'),
        ),
        FilledButton(
          onPressed: () => Navigator.pop(context, true),
          child: const Text('Удалить'),
        ),
      ],
    ),
  );

  if (confirmed == true) {
    await deleteMedication(medication.id);
    if (mounted) {
      Navigator.of(context).pop(true); // Возврат с результатом
    }
  }
},
```

</details>

---

## Что дальше

Теперь вы знаете, как устроен Flutter: архитектура, дерево виджетов,
навигация, структура проекта. Пора глубже разобраться в виджетах --
строительных блоках, из которых собирается каждый экран.

- [05 - Виджеты Flutter](./05-widgets.md) -- StatelessWidget, StatefulWidget,
  жизненный цикл, формы, списки
- [06 - Material Design 3](./06-material-design.md) -- система дизайна,
  темы, компоненты MD3

---

*Следующая тема: [Виджеты -- строительные блоки Flutter](./05-widgets.md)*
