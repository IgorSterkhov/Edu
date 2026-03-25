# Material Design 3 -- система дизайна

## Что вы узнаете

- Что такое Material Design и его эволюция (MD1, MD2, MD3)
- Как включить Material 3 в Flutter: useMaterial3
- ThemeData -- единая настройка внешнего вида всего приложения
- ColorScheme -- цветовая система MD3 (primary, secondary, surface, error)
- Dynamic Color -- адаптация цветов под обои пользователя
- Typography -- система типографики (TextTheme)
- Компоненты MD3: Cards, Chips, NavigationBar, FAB, SearchBar
- Тёмная тема -- как создавать и переключать
- Адаптивный дизайн: MediaQuery, LayoutBuilder
- Иконки: Material Icons, Cupertino Icons
- Анимации: AnimatedContainer, Hero, неявные анимации
- Как настроена тема в IsterApp: app_theme.dart, цветовая схема

---

## Простыми словами

### Аналогия: фирменный стиль компании

Представьте, что вы открываете сеть кофеен. Вам нужен **фирменный стиль**
(брендбук): какие цвета использовать, какой шрифт, как выглядят вывески,
меню, чашки, форма сотрудников. Этот брендбук гарантирует, что все кофейни
сети выглядят **единообразно** и **профессионально**.

Material Design -- это "брендбук" от Google для мобильных и веб-приложений.
Он описывает:

```
  Фирменный стиль кофейни          Material Design
  +--------------------------+     +--------------------------+
  | Цвета: зелёный, белый    |     | ColorScheme: primary,    |
  |                          |     | secondary, surface       |
  +--------------------------+     +--------------------------+
  | Шрифт: Helvetica         |     | Typography: TextTheme    |
  +--------------------------+     +--------------------------+
  | Логотип: на чашках,      |     | Иконки: Material Icons   |
  | вывесках, пакетах        |     |                          |
  +--------------------------+     +--------------------------+
  | Форма стаканов:          |     | Формы: скруглённые углы, |
  | круглые, с логотипом     |     | elevation, border radius |
  +--------------------------+     +--------------------------+
  | Интерьер: дерево, тёплый |     | Темы: светлая, тёмная    |
  | свет, мягкие кресла      |     | Dynamic Color            |
  +--------------------------+     +--------------------------+
```

Когда вы следуете Material Design, ваше приложение автоматически выглядит
**современно**, **согласованно** и **понятно** пользователю.

---

## Эволюция Material Design

### MD1, MD2, MD3 -- три поколения

```
  Material Design 1 (2014)        Material Design 2 (2018)
  +------------------------+      +------------------------+
  | Яркие цвета            |      | Белые поверхности      |
  | Глубокие тени           |      | Мягкие тени            |
  | Плоский дизайн + тени  |      | Bottom navigation      |
  | Hamburger menu          |      | Rounded shapes         |
  | Строгие правила         |      | Более гибкие правила   |
  +------------------------+      +------------------------+

  Material Design 3 / Material You (2021)
  +----------------------------------------------+
  | Dynamic Color (цвета из обоев пользователя!) |
  | Более скруглённые формы                      |
  | Новая типографика                            |
  | Tonal color system (оттенки одного цвета)    |
  | Более выразительные компоненты               |
  | Персонализация                               |
  +----------------------------------------------+
```

Material Design 3 (Material You) -- это текущий стандарт. Главная идея:
**персонализация**. Приложение подстраивается под пользователя, используя
цвета его обоев как основу цветовой схемы.

---

## Material 3 в Flutter

### Включение Material 3

```dart
MaterialApp(
  theme: ThemeData(
    useMaterial3: true,  // Включить Material Design 3
    // С Flutter 3.16+ это значение по умолчанию
  ),
)
```

### Что меняется при useMaterial3: true

```
  +---------------------------+---------------------------+
  | Material 2 (старый)       | Material 3 (новый)        |
  +---------------------------+---------------------------+
  | Острые углы кнопок        | Скруглённые углы (20px)   |
  | ElevatedButton с тенью    | FilledButton без тени     |
  | BottomNavigationBar       | NavigationBar             |
  | AppBar с elevation        | AppBar без elevation      |
  | Простые цвета             | ColorScheme.fromSeed()    |
  | Фиксированные цвета      | Dynamic Color             |
  +---------------------------+---------------------------+
```

---

## ThemeData -- настройка темы приложения

ThemeData -- это **единый центр управления** внешним видом всего
приложения. Вместо того чтобы задавать цвета и стили в каждом виджете,
вы описываете их один раз в теме.

```dart
class AppTheme {
  // Базовый цвет -- из него генерируется вся палитра
  static const _primaryColor = Color(0xFF6750A4);

  static ThemeData get lightTheme {
    return ThemeData(
      useMaterial3: true,

      // ===== Цветовая схема =====
      colorScheme: ColorScheme.fromSeed(
        seedColor: _primaryColor,      // Из одного цвета -- вся палитра!
        brightness: Brightness.light,  // Светлая тема
      ),

      // ===== AppBar =====
      appBarTheme: const AppBarTheme(
        centerTitle: true,             // Заголовок по центру
        elevation: 0,                  // Без тени
      ),

      // ===== Карточки =====
      cardTheme: CardTheme(
        elevation: 2,
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(12),
        ),
      ),

      // ===== Поля ввода =====
      inputDecorationTheme: InputDecorationTheme(
        filled: true,                  // Заливка фона
        border: OutlineInputBorder(
          borderRadius: BorderRadius.circular(12),
        ),
      ),

      // ===== Кнопки =====
      elevatedButtonTheme: ElevatedButtonThemeData(
        style: ElevatedButton.styleFrom(
          padding: const EdgeInsets.symmetric(horizontal: 24, vertical: 12),
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(12),
          ),
        ),
      ),
    );
  }
}
```

### Как тема применяется

```
  ThemeData (определяется ОДИН раз)
       |
       v
  MaterialApp(theme: AppTheme.lightTheme)
       |
       +---> Scaffold автоматически берёт backgroundColor из темы
       |
       +---> AppBar автоматически берёт цвет и стиль из appBarTheme
       |
       +---> Text автоматически берёт шрифт из textTheme
       |
       +---> Card автоматически берёт скругление из cardTheme
       |
       +---> TextFormField автоматически берёт стиль из inputDecorationTheme
       |
       +---> FilledButton автоматически берёт цвет из colorScheme
```

Вы задаёте тему один раз -- и все виджеты подхватывают её автоматически.
Никакого дублирования стилей.

---

## ColorScheme -- цветовая система MD3

### Что такое ColorScheme

ColorScheme -- это набор **семантических цветов**. Вместо конкретных
значений (#FF0000) вы используете **роли** цветов (primary, error, surface).

```
  +------------------+---------------------------------------+
  | Роль             | Для чего используется                  |
  +------------------+---------------------------------------+
  | primary          | Главный цвет (кнопки, ссылки, акценты)|
  | onPrimary        | Текст/иконки НА primary фоне          |
  | primaryContainer | Фон контейнеров с primary акцентом    |
  | onPrimaryContainer| Текст НА primaryContainer             |
  +------------------+---------------------------------------+
  | secondary        | Второстепенный акцент                  |
  | onSecondary      | Текст НА secondary                     |
  +------------------+---------------------------------------+
  | surface          | Фон поверхностей (карточки, диалоги)   |
  | onSurface        | Основной текст                         |
  | surfaceContainerHighest | Фон приподнятых элементов       |
  | onSurfaceVariant | Второстепенный текст                   |
  +------------------+---------------------------------------+
  | error            | Цвет ошибок (красный)                  |
  | onError          | Текст на фоне ошибки                   |
  +------------------+---------------------------------------+
  | outline          | Рамки, разделители                     |
  +------------------+---------------------------------------+
```

### ColorScheme.fromSeed -- генерация из одного цвета

```dart
// Из ОДНОГО seed-цвета генерируются ВСЕ цвета схемы!
colorScheme: ColorScheme.fromSeed(
  seedColor: const Color(0xFF6750A4),  // Фиолетовый
  brightness: Brightness.light,
)

// Flutter автоматически создаёт:
// primary:            глубокий фиолетовый
// primaryContainer:   светлый фиолетовый
// secondary:          приглушённый фиолетовый
// surface:            почти белый с лёгким фиолетовым оттенком
// error:              красный
// ... и ещё ~25 цветов!
```

```
  Seed Color: #6750A4 (фиолетовый)
       |
       v
  Алгоритм Material Color Utilities
       |
       +---> primary:          #6750A4
       +---> primaryContainer: #EADDFF
       +---> secondary:        #625B71
       +---> surface:          #FFFBFE
       +---> error:            #B3261E
       +---> ...ещё 20+ цветов
```

### Использование ColorScheme в виджетах

```dart
@override
Widget build(BuildContext context) {
  // Получаем цветовую схему из темы
  final colorScheme = Theme.of(context).colorScheme;

  return Container(
    color: colorScheme.surface,             // Фон
    child: Column(
      children: [
        Text(
          'Заголовок',
          style: TextStyle(color: colorScheme.onSurface), // Текст на фоне
        ),
        Text(
          'Подзаголовок',
          style: TextStyle(color: colorScheme.onSurfaceVariant), // Менее яркий
        ),
        CircleAvatar(
          backgroundColor: colorScheme.primaryContainer,
          child: Icon(
            Icons.check,
            color: colorScheme.onPrimaryContainer,
          ),
        ),
      ],
    ),
  );
}
```

---

## Dynamic Color -- адаптация под пользователя

На Android 12+ Flutter может использовать **цвета обоев пользователя**
как seed-цвет. Ваше приложение автоматически подстраивается под стиль
пользователя.

```dart
// С пакетом dynamic_color
import 'package:dynamic_color/dynamic_color.dart';

class IsterApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return DynamicColorBuilder(
      builder: (lightDynamic, darkDynamic) {
        return MaterialApp(
          theme: ThemeData(
            useMaterial3: true,
            colorScheme: lightDynamic ?? ColorScheme.fromSeed(
              seedColor: const Color(0xFF6750A4), // Fallback
            ),
          ),
          darkTheme: ThemeData(
            useMaterial3: true,
            colorScheme: darkDynamic ?? ColorScheme.fromSeed(
              seedColor: const Color(0xFF6750A4),
              brightness: Brightness.dark,
            ),
          ),
        );
      },
    );
  }
}
```

```
  Пользователь 1:                 Пользователь 2:
  Обои: зелёный лес               Обои: закат (оранжевый)

  +-------------------+           +-------------------+
  | IsterApp          |           | IsterApp          |
  | [зелёные кнопки]  |           | [оранжевые кнопки]|
  | [зелёные акценты] |           | [оранж. акценты]  |
  +-------------------+           +-------------------+

  Одно и то же приложение, но цвета подстроились!
```

---

## Typography -- типографика

### TextTheme -- система текстовых стилей

MD3 определяет фиксированный набор текстовых стилей. Вместо
произвольных fontSize: 18, fontWeight: bold вы используете
**семантические** названия.

```
  +------------------------+----------+---------+
  | Стиль                  | Размер   | Где      |
  +------------------------+----------+---------+
  | displayLarge           | 57sp     | Большие заголовки |
  | displayMedium          | 45sp     |                   |
  | displaySmall           | 36sp     |                   |
  +------------------------+----------+---------+
  | headlineLarge          | 32sp     | Заголовки секций  |
  | headlineMedium         | 28sp     |                   |
  | headlineSmall          | 24sp     |                   |
  +------------------------+----------+---------+
  | titleLarge             | 22sp     | Заголовки AppBar  |
  | titleMedium            | 16sp     | Подзаголовки      |
  | titleSmall             | 14sp     |                   |
  +------------------------+----------+---------+
  | bodyLarge              | 16sp     | Основной текст    |
  | bodyMedium             | 14sp     | Описания          |
  | bodySmall              | 12sp     | Подписи           |
  +------------------------+----------+---------+
  | labelLarge             | 14sp     | Кнопки            |
  | labelMedium            | 12sp     | Табы              |
  | labelSmall             | 11sp     | Мелкий текст      |
  +------------------------+----------+---------+
```

### Использование

```dart
// НЕПРАВИЛЬНО -- "магические числа"
Text('Заголовок', style: TextStyle(fontSize: 24, fontWeight: FontWeight.w600))

// ПРАВИЛЬНО -- стили из темы
Text('Заголовок', style: Theme.of(context).textTheme.headlineSmall)

// С модификацией
Text(
  'Учёт лекарств и БАДов',
  style: Theme.of(context).textTheme.bodyLarge?.copyWith(
    color: Theme.of(context).colorScheme.onSurfaceVariant,
  ),
)
```

### Кастомизация типографики

```dart
ThemeData(
  textTheme: const TextTheme(
    headlineLarge: TextStyle(
      fontFamily: 'Roboto',
      fontWeight: FontWeight.w700,
      letterSpacing: -0.5,
    ),
    bodyLarge: TextStyle(
      fontFamily: 'Roboto',
      height: 1.5,          // Межстрочный интервал
    ),
  ),
)
```

---

## Компоненты Material Design 3

### Cards -- карточки

```dart
// Базовая карточка
Card(
  child: Padding(
    padding: const EdgeInsets.all(16),
    child: Text('Содержимое карточки'),
  ),
)

// Заполненная карточка (MD3)
Card.filled(
  child: ListTile(
    title: Text('Витамин D'),
    subtitle: Text('1000 МЕ'),
  ),
)

// Карточка с рамкой (MD3)
Card.outlined(
  child: ListTile(
    title: Text('Омега-3'),
    subtitle: Text('500 мг'),
  ),
)
```

### Chips -- фишки (метки, фильтры)

```dart
// FilterChip -- фильтр (множественный выбор)
FilterChip(
  label: const Text('Витамины'),
  selected: _showVitamins,
  onSelected: (value) => setState(() => _showVitamins = value),
)

// ChoiceChip -- выбор (один из нескольких)
ChoiceChip(
  label: const Text('Лекарства'),
  selected: _selectedType == 'medicine',
  onSelected: (value) => setState(() => _selectedType = 'medicine'),
)

// InputChip -- ввод (можно удалить)
InputChip(
  label: const Text('Утро'),
  onDeleted: () => _removeTime('morning'),
)

// ActionChip -- действие
ActionChip(
  avatar: const Icon(Icons.add),
  label: const Text('Добавить время'),
  onPressed: _addTime,
)
```

### NavigationBar -- нижняя навигация (MD3)

```dart
// NavigationBar заменяет BottomNavigationBar в MD3
Scaffold(
  body: _screens[_currentIndex],
  bottomNavigationBar: NavigationBar(
    selectedIndex: _currentIndex,
    onDestinationSelected: (index) {
      setState(() => _currentIndex = index);
    },
    destinations: const [
      NavigationDestination(
        icon: Icon(Icons.today_outlined),
        selectedIcon: Icon(Icons.today),
        label: 'Сегодня',
      ),
      NavigationDestination(
        icon: Icon(Icons.medication_outlined),
        selectedIcon: Icon(Icons.medication),
        label: 'Препараты',
      ),
      NavigationDestination(
        icon: Icon(Icons.schedule_outlined),
        selectedIcon: Icon(Icons.schedule),
        label: 'Расписание',
      ),
      NavigationDestination(
        icon: Icon(Icons.person_outlined),
        selectedIcon: Icon(Icons.person),
        label: 'Профиль',
      ),
    ],
  ),
)
```

### FloatingActionButton -- плавающая кнопка действия

```dart
// Стандартный FAB
FloatingActionButton(
  onPressed: _addMedication,
  child: const Icon(Icons.add),
)

// Расширенный FAB с текстом
FloatingActionButton.extended(
  onPressed: _addMedication,
  icon: const Icon(Icons.add),
  label: const Text('Добавить препарат'),
)

// Маленький FAB
FloatingActionButton.small(
  onPressed: _addQuick,
  child: const Icon(Icons.add),
)
```

### SearchBar -- строка поиска (MD3)

```dart
SearchAnchor(
  builder: (context, controller) {
    return SearchBar(
      controller: controller,
      hintText: 'Поиск препаратов...',
      leading: const Icon(Icons.search),
      onTap: () => controller.openView(),
      onChanged: (_) => controller.openView(),
    );
  },
  suggestionsBuilder: (context, controller) {
    final query = controller.text.toLowerCase();
    return medications
        .where((m) => m.name.toLowerCase().contains(query))
        .map((m) => ListTile(
              title: Text(m.name),
              onTap: () {
                controller.closeView(m.name);
                _navigateToMedication(m);
              },
            ));
  },
)
```

---

## Тёмная тема

### Создание тёмной темы

```dart
class AppTheme {
  static const _primaryColor = Color(0xFF6750A4);

  static ThemeData get lightTheme {
    return ThemeData(
      useMaterial3: true,
      colorScheme: ColorScheme.fromSeed(
        seedColor: _primaryColor,
        brightness: Brightness.light,   // СВЕТЛАЯ
      ),
      // ... остальные настройки
    );
  }

  static ThemeData get darkTheme {
    return ThemeData(
      useMaterial3: true,
      colorScheme: ColorScheme.fromSeed(
        seedColor: _primaryColor,
        brightness: Brightness.dark,    // ТЁМНАЯ
      ),
      // ... те же настройки (скругления, отступы)
    );
  }
}
```

### Подключение обеих тем

```dart
MaterialApp(
  theme: AppTheme.lightTheme,       // Светлая тема
  darkTheme: AppTheme.darkTheme,    // Тёмная тема
  themeMode: ThemeMode.system,      // Следовать за системой
  //
  // ThemeMode.system -- автоматически (по настройкам ОС)
  // ThemeMode.light  -- всегда светлая
  // ThemeMode.dark   -- всегда тёмная
)
```

```
  Светлая тема                    Тёмная тема
  +---------------------+        +---------------------+
  | Белый фон           |        | Тёмный фон          |
  | Тёмный текст        |        | Светлый текст       |
  | Фиолетовые акценты  |        | Светло-фиол. акценты|
  |                     |        |                     |
  | [Витамин D]         |        | [Витамин D]         |
  | [Омега-3]           |        | [Омега-3]           |
  | [Магний]            |        | [Магний]            |
  |                     |        |                     |
  |        [+ FAB]      |        |        [+ FAB]      |
  +---------------------+        +---------------------+
```

### Адаптация виджетов к теме

```dart
// НЕПРАВИЛЬНО -- жёстко заданные цвета (не адаптируются к тёмной теме)
Container(
  color: Colors.white,
  child: Text('Текст', style: TextStyle(color: Colors.black)),
)

// ПРАВИЛЬНО -- цвета из ColorScheme (автоматически адаптируются)
Container(
  color: Theme.of(context).colorScheme.surface,
  child: Text(
    'Текст',
    style: TextStyle(color: Theme.of(context).colorScheme.onSurface),
  ),
)
```

---

## Адаптивный дизайн

### MediaQuery -- информация об экране

```dart
@override
Widget build(BuildContext context) {
  final size = MediaQuery.of(context).size;
  final padding = MediaQuery.of(context).padding; // Safe area
  final brightness = MediaQuery.of(context).platformBrightness;

  print('Ширина: ${size.width}');
  print('Высота: ${size.height}');
  print('Верхний отступ (status bar): ${padding.top}');
  print('Нижний отступ (navigation bar): ${padding.bottom}');
  print('Тема системы: $brightness'); // Brightness.light или .dark

  // Адаптивная сетка
  final isTablet = size.width > 600;

  return isTablet
      ? _buildTabletLayout()
      : _buildPhoneLayout();
}
```

### LayoutBuilder -- адаптация по доступному пространству

```dart
LayoutBuilder(
  builder: (context, constraints) {
    // constraints.maxWidth -- доступная ширина
    if (constraints.maxWidth > 600) {
      // Планшет: 2 колонки
      return Row(
        children: [
          Expanded(child: MedicationList()),
          Expanded(child: MedicationDetail()),
        ],
      );
    } else {
      // Телефон: 1 колонка
      return MedicationList();
    }
  },
)
```

### SafeArea -- учёт вырезов экрана

```dart
// SafeArea автоматически добавляет отступы для:
// - Status bar (верх)
// - Navigation bar (низ)
// - Вырезы экрана (notch, punch-hole)
// - Закруглённые углы экрана

Scaffold(
  body: SafeArea(
    child: Column(
      children: [
        // Контент гарантированно не перекрывается системными элементами
      ],
    ),
  ),
)
```

---

## Иконки

### Material Icons -- встроенные иконки

```dart
// Стандартные (filled)
Icon(Icons.medication)
Icon(Icons.home)
Icon(Icons.settings)

// Outlined (контурные)
Icon(Icons.medication_outlined)
Icon(Icons.home_outlined)
Icon(Icons.settings_outlined)

// Rounded (скруглённые)
Icon(Icons.medication_rounded)
```

### Выбор иконки по контексту

```dart
// В IsterApp -- иконки для типов препаратов
IconData _getIconForType(MedicationType type) {
  switch (type) {
    case MedicationType.medicine:
      return Icons.medication;       // Таблетка
    case MedicationType.supplement:
      return Icons.spa;              // Листик
    case MedicationType.vitamin:
      return Icons.wb_sunny;         // Солнышко
  }
}

// Иконки состояния приёма
Icon(isTaken ? Icons.check : Icons.access_time)
Icon(isTaken ? Icons.check_circle : Icons.radio_button_unchecked)
```

---

## Анимации

### AnimatedContainer -- неявная анимация

```dart
// AnimatedContainer автоматически анимирует изменения свойств
AnimatedContainer(
  duration: const Duration(milliseconds: 300),
  curve: Curves.easeInOut,

  width: _isExpanded ? 200 : 100,
  height: _isExpanded ? 100 : 50,
  color: _isActive ? Colors.green : Colors.grey,
  decoration: BoxDecoration(
    borderRadius: BorderRadius.circular(_isExpanded ? 20 : 8),
  ),

  child: const Center(child: Text('Нажми')),
)

// При setState(() => _isExpanded = true)
// контейнер ПЛАВНО анимируется к новым размерам и цвету
```

### AnimatedSwitcher -- анимация смены виджетов

```dart
AnimatedSwitcher(
  duration: const Duration(milliseconds: 300),
  child: _isLoading
      ? const CircularProgressIndicator(key: ValueKey('loading'))
      : Text('Данные загружены', key: ValueKey('data')),
  // key ОБЯЗАТЕЛЕН -- по нему AnimatedSwitcher понимает,
  // что виджет изменился
)
```

### Hero -- анимация перехода между экранами

```dart
// Экран 1: список
Hero(
  tag: 'medication_${medication.id}',  // Уникальный тег
  child: CircleAvatar(
    child: Icon(Icons.medication),
  ),
)

// Экран 2: детали
Hero(
  tag: 'medication_${medication.id}',  // Тот же тег!
  child: CircleAvatar(
    radius: 60,
    child: Icon(Icons.medication, size: 48),
  ),
)

// При навигации CircleAvatar ПЛАВНО "перелетает" с одного экрана на другой
```

### Другие полезные неявные анимации

```dart
// Анимированная непрозрачность
AnimatedOpacity(
  duration: const Duration(milliseconds: 500),
  opacity: _isVisible ? 1.0 : 0.0,
  child: Text('Появляюсь и исчезаю'),
)

// Анимированное выравнивание
AnimatedAlign(
  duration: const Duration(milliseconds: 300),
  alignment: _isLeft ? Alignment.centerLeft : Alignment.centerRight,
  child: const Icon(Icons.arrow_forward),
)

// Анимированный отступ
AnimatedPadding(
  duration: const Duration(milliseconds: 200),
  padding: EdgeInsets.only(left: _isIndented ? 40 : 0),
  child: Text('С отступом'),
)
```

---

## Пример из IsterApp

### app_theme.dart -- полная настройка темы

Файл: `mobile/lib/core/theme/app_theme.dart`

```dart
import 'package:flutter/material.dart';

class AppTheme {
  // Seed-цвет: фиолетовый (Material Design 3 purple)
  // Из него генерируется вся цветовая палитра
  static const _primaryColor = Color(0xFF6750A4);
  static const _secondaryColor = Color(0xFF625B71);

  // ===== Светлая тема =====
  static ThemeData get lightTheme {
    return ThemeData(
      useMaterial3: true,

      // ColorScheme.fromSeed -- ОДНА строка создаёт 25+ цветов!
      colorScheme: ColorScheme.fromSeed(
        seedColor: _primaryColor,
        brightness: Brightness.light,
      ),

      // AppBar: заголовок по центру, без тени
      appBarTheme: const AppBarTheme(
        centerTitle: true,
        elevation: 0,
      ),

      // Карточки: лёгкая тень, скруглённые углы
      cardTheme: CardTheme(
        elevation: 2,
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(12),
        ),
      ),

      // Поля ввода: с заливкой, скруглённые рамки
      inputDecorationTheme: InputDecorationTheme(
        filled: true,
        border: OutlineInputBorder(
          borderRadius: BorderRadius.circular(12),
        ),
      ),

      // Кнопки: горизонтальные отступы, скруглённые углы
      elevatedButtonTheme: ElevatedButtonThemeData(
        style: ElevatedButton.styleFrom(
          padding: const EdgeInsets.symmetric(
            horizontal: 24,
            vertical: 12,
          ),
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(12),
          ),
        ),
      ),
    );
  }

  // ===== Тёмная тема =====
  // Те же настройки формы (скругления, отступы),
  // но brightness: Brightness.dark -- другие цвета
  static ThemeData get darkTheme {
    return ThemeData(
      useMaterial3: true,
      colorScheme: ColorScheme.fromSeed(
        seedColor: _primaryColor,
        brightness: Brightness.dark,    // Тёмная палитра!
      ),

      // Те же настройки компонентов (скругления идентичны)
      appBarTheme: const AppBarTheme(
        centerTitle: true,
        elevation: 0,
      ),
      cardTheme: CardTheme(
        elevation: 2,
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(12),
        ),
      ),
      inputDecorationTheme: InputDecorationTheme(
        filled: true,
        border: OutlineInputBorder(
          borderRadius: BorderRadius.circular(12),
        ),
      ),
      elevatedButtonTheme: ElevatedButtonThemeData(
        style: ElevatedButton.styleFrom(
          padding: const EdgeInsets.symmetric(
            horizontal: 24,
            vertical: 12,
          ),
          shape: RoundedRectangleBorder(
            borderRadius: BorderRadius.circular(12),
          ),
        ),
      ),
    );
  }
}
```

### Использование темы в виджетах IsterApp

```dart
// auth_screen.dart -- иконка цвета primary из темы
Icon(
  Icons.medication_outlined,
  size: 80,
  color: Theme.of(context).colorScheme.primary,
)

// auth_screen.dart -- текстовый стиль из TextTheme
Text(
  'IsterApp',
  style: Theme.of(context).textTheme.headlineLarge,
  textAlign: TextAlign.center,
)

// auth_screen.dart -- подзаголовок с onSurfaceVariant
Text(
  'Учёт лекарств и БАДов',
  style: Theme.of(context).textTheme.bodyLarge?.copyWith(
    color: Theme.of(context).colorScheme.onSurfaceVariant,
  ),
)

// dashboard_screen.dart -- цвета состояния приёма
CircleAvatar(
  backgroundColor: isTaken
      ? colorScheme.primaryContainer      // Зелёный оттенок для "принято"
      : colorScheme.surfaceContainerHighest, // Серый для "ожидает"
  child: Icon(
    isTaken ? Icons.check : Icons.access_time,
    color: isTaken
        ? colorScheme.onPrimaryContainer
        : colorScheme.onSurfaceVariant,
  ),
)

// medications_screen.dart -- bodySmall для мелкого текста
Text(
  medication.dosage!,
  style: Theme.of(context).textTheme.bodySmall,
)
```

### Подключение тем в app.dart

```dart
class IsterApp extends ConsumerWidget {
  const IsterApp({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return MaterialApp(
      title: 'IsterApp',
      debugShowCheckedModeBanner: false,

      // Подключаем обе темы из AppTheme
      theme: AppTheme.lightTheme,       // Для светлого режима
      darkTheme: AppTheme.darkTheme,    // Для тёмного режима
      themeMode: ThemeMode.system,      // Следуем за настройками ОС

      home: /* ... */,
    );
  }
}
```

---

## Частые ошибки

### Ошибка 1: Жёстко заданные цвета вместо темы

```dart
// НЕПРАВИЛЬНО -- не адаптируется к тёмной теме
Container(color: Colors.white)
Text('Текст', style: TextStyle(color: Colors.black))
Icon(Icons.home, color: Color(0xFF6750A4))

// ПРАВИЛЬНО -- цвета из темы
Container(color: Theme.of(context).colorScheme.surface)
Text('Текст', style: TextStyle(color: Theme.of(context).colorScheme.onSurface))
Icon(Icons.home, color: Theme.of(context).colorScheme.primary)
```

### Ошибка 2: "Магические числа" для размеров текста

```dart
// НЕПРАВИЛЬНО -- нет единообразия, трудно менять
Text('Заголовок', style: TextStyle(fontSize: 24))
Text('Подпись', style: TextStyle(fontSize: 12))

// ПРАВИЛЬНО -- стили из TextTheme
Text('Заголовок', style: Theme.of(context).textTheme.headlineSmall)
Text('Подпись', style: Theme.of(context).textTheme.bodySmall)
```

### Ошибка 3: Дублирование стилей виджетов

```dart
// НЕПРАВИЛЬНО -- один и тот же стиль в каждой кнопке
ElevatedButton(
  style: ElevatedButton.styleFrom(
    padding: EdgeInsets.symmetric(horizontal: 24, vertical: 12),
    shape: RoundedRectangleBorder(borderRadius: BorderRadius.circular(12)),
  ),
  onPressed: _save,
  child: Text('Сохранить'),
)

// ПРАВИЛЬНО -- стиль задан в теме один раз, кнопка его наследует
ElevatedButton(
  onPressed: _save,
  child: const Text('Сохранить'),
  // Стиль автоматически из elevatedButtonTheme!
)
```

### Ошибка 4: Использовать MD2-компоненты в MD3-приложении

```dart
// УСТАРЕВШЕЕ -- MD2 компонент
BottomNavigationBar(...)

// СОВРЕМЕННОЕ -- MD3 компонент
NavigationBar(...)

// УСТАРЕВШЕЕ -- MD2
ElevatedButton(...) // Используйте, когда нужна тень

// СОВРЕМЕННОЕ -- MD3 (основная кнопка)
FilledButton(...)
```

### Ошибка 5: Не тестировать тёмную тему

Всегда проверяйте приложение в обоих режимах. Частая проблема --
текст становится невидимым (белый на белом или чёрный на чёрном).

```dart
// Переключите тему для тестирования:
themeMode: ThemeMode.dark, // Принудительно тёмная

// Или используйте девелоперские настройки Android:
// Settings -> Developer Options -> Dark theme
```

---

## Практика

### Задание 1: Кастомная цветовая схема

Создайте AppTheme с seed-цветом #1B5E20 (тёмно-зелёный). Настройте:
- Светлую и тёмную темы
- Скруглённые карточки (borderRadius: 16)
- Заполненные поля ввода
- AppBar без тени с центрированным заголовком

<details>
<summary>Решение</summary>

```dart
class AppTheme {
  static const _seedColor = Color(0xFF1B5E20);

  static ThemeData get lightTheme => ThemeData(
    useMaterial3: true,
    colorScheme: ColorScheme.fromSeed(
      seedColor: _seedColor,
      brightness: Brightness.light,
    ),
    appBarTheme: const AppBarTheme(
      centerTitle: true,
      elevation: 0,
    ),
    cardTheme: CardTheme(
      elevation: 1,
      shape: RoundedRectangleBorder(
        borderRadius: BorderRadius.circular(16),
      ),
    ),
    inputDecorationTheme: InputDecorationTheme(
      filled: true,
      border: OutlineInputBorder(
        borderRadius: BorderRadius.circular(16),
      ),
    ),
  );

  static ThemeData get darkTheme => ThemeData(
    useMaterial3: true,
    colorScheme: ColorScheme.fromSeed(
      seedColor: _seedColor,
      brightness: Brightness.dark,
    ),
    appBarTheme: const AppBarTheme(
      centerTitle: true,
      elevation: 0,
    ),
    cardTheme: CardTheme(
      elevation: 1,
      shape: RoundedRectangleBorder(
        borderRadius: BorderRadius.circular(16),
      ),
    ),
    inputDecorationTheme: InputDecorationTheme(
      filled: true,
      border: OutlineInputBorder(
        borderRadius: BorderRadius.circular(16),
      ),
    ),
  );
}
```

</details>

### Задание 2: Адаптивный список

Создайте экран, который показывает:
- На телефоне (< 600px) -- ListView (одна колонка)
- На планшете (>= 600px) -- GridView (две колонки)

Используйте LayoutBuilder для определения доступной ширины.

<details>
<summary>Решение</summary>

```dart
class AdaptiveMedicationList extends StatelessWidget {
  final List<Medication> medications;

  const AdaptiveMedicationList({super.key, required this.medications});

  @override
  Widget build(BuildContext context) {
    return LayoutBuilder(
      builder: (context, constraints) {
        if (constraints.maxWidth >= 600) {
          // Планшет: сетка
          return GridView.builder(
            padding: const EdgeInsets.all(16),
            gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
              crossAxisCount: 2,
              crossAxisSpacing: 12,
              mainAxisSpacing: 12,
              childAspectRatio: 3,
            ),
            itemCount: medications.length,
            itemBuilder: (context, index) {
              return Card(
                child: ListTile(
                  title: Text(medications[index].name),
                  subtitle: Text(medications[index].type.displayName),
                ),
              );
            },
          );
        } else {
          // Телефон: список
          return ListView.builder(
            padding: const EdgeInsets.all(16),
            itemCount: medications.length,
            itemBuilder: (context, index) {
              return Card(
                margin: const EdgeInsets.only(bottom: 12),
                child: ListTile(
                  title: Text(medications[index].name),
                  subtitle: Text(medications[index].type.displayName),
                ),
              );
            },
          );
        }
      },
    );
  }
}
```

</details>

### Задание 3: Анимированная карточка приёма

Создайте карточку приёма, которая при нажатии "Принял" плавно:
- Меняет цвет фона (серый -> зелёный)
- Меняет иконку (часы -> галочка)
- Зачёркивает текст

Используйте AnimatedContainer и AnimatedSwitcher.

<details>
<summary>Решение</summary>

```dart
class AnimatedIntakeCard extends StatefulWidget {
  final String name;
  final String time;

  const AnimatedIntakeCard({
    super.key,
    required this.name,
    required this.time,
  });

  @override
  State<AnimatedIntakeCard> createState() => _AnimatedIntakeCardState();
}

class _AnimatedIntakeCardState extends State<AnimatedIntakeCard> {
  bool _isTaken = false;

  @override
  Widget build(BuildContext context) {
    final colorScheme = Theme.of(context).colorScheme;

    return AnimatedContainer(
      duration: const Duration(milliseconds: 300),
      curve: Curves.easeInOut,
      margin: const EdgeInsets.only(bottom: 12),
      decoration: BoxDecoration(
        color: _isTaken
            ? colorScheme.primaryContainer
            : colorScheme.surfaceContainerHighest,
        borderRadius: BorderRadius.circular(12),
      ),
      child: ListTile(
        leading: AnimatedSwitcher(
          duration: const Duration(milliseconds: 300),
          child: _isTaken
              ? Icon(Icons.check_circle, color: Colors.green,
                  key: const ValueKey('done'))
              : Icon(Icons.access_time,
                  color: colorScheme.onSurfaceVariant,
                  key: const ValueKey('pending')),
        ),
        title: Text(
          widget.name,
          style: TextStyle(
            decoration: _isTaken ? TextDecoration.lineThrough : null,
          ),
        ),
        subtitle: Text(widget.time),
        trailing: _isTaken
            ? null
            : FilledButton(
                onPressed: () => setState(() => _isTaken = true),
                child: const Text('Принял'),
              ),
      ),
    );
  }
}
```

</details>

---

## Что дальше

Вы прошли весь раздел "Dart и Flutter" -- от основ языка до Material
Design 3. Теперь у вас есть фундамент для создания красивых,
функциональных мобильных приложений. Следующие темы углубят ваши знания:

- [07 - State Management с Riverpod](../07-flutter-state/01-riverpod-intro.md) --
  управление состоянием приложения
- [08 - Работа с данными](../08-mobile-data/01-dio-http.md) --
  HTTP-клиент Dio, локальная БД Drift, синхронизация
- [09 - Уведомления](../09-notifications/01-local-notifications.md) --
  локальные push-уведомления о приёме лекарств
- [10 - Архитектура](../10-architecture/01-clean-architecture.md) --
  чистая архитектура, паттерны проектирования

---

*Это последняя тема раздела "Dart и Flutter". Продолжайте с раздела [State Management](../07-flutter-state/01-riverpod-intro.md).*
