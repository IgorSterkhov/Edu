# Виджеты -- строительные блоки Flutter

## Что вы узнаете

- Два главных вида виджетов: StatelessWidget и StatefulWidget
- Жизненный цикл StatefulWidget: createState, initState, build, dispose
- setState() -- механизм обновления интерфейса
- Базовые виджеты: Text, Icon, Image, Container, SizedBox
- Виджеты компоновки: Column, Row, Stack, Expanded, Flexible, Padding
- Списки: ListView, ListView.builder, GridView
- Формы: TextField, TextFormField, Form, валидаторы
- Кнопки: ElevatedButton, TextButton, IconButton, FilledButton
- Диалоги: AlertDialog, showDialog, showModalBottomSheet
- Обработка нажатий: InkWell и GestureDetector
- Как виджеты используются в IsterApp: AuthScreen, MedicationsScreen, AddMedicationDialog

---

## Простыми словами

### Аналогия: матрёшки

Виджеты Flutter -- это как матрёшки. Каждая большая матрёшка содержит
внутри себя матрёшку поменьше, та -- ещё меньше, и так далее.

```
  Scaffold (самая большая матрёшка)
  +-- Column (поменьше)
      +-- Text("Заголовок")                 (маленькая)
      +-- Card (средняя)
      |   +-- ListTile (поменьше)
      |       +-- Icon (маленькая)
      |       +-- Text("Витамин D") (маленькая)
      +-- FilledButton (средняя)
          +-- Text("Принял") (маленькая)
```

Каждый виджет решает **одну задачу**:
- `Text` -- показать текст
- `Icon` -- показать иконку
- `Column` -- расположить детей вертикально
- `Padding` -- добавить отступы
- `Card` -- обернуть в карточку с тенью

Сложный интерфейс -- это **композиция** простых виджетов.

### Два типа виджетов: статичные и динамические

```
  StatelessWidget                 StatefulWidget
  (без состояния)                 (с состоянием)

  Как фотография:                 Как видео:
  Один раз нарисовали --          Может меняться
  больше не меняется              с течением времени

  Примеры:                        Примеры:
  - Текст заголовка               - Форма ввода (текст меняется)
  - Иконка                        - Чекбокс (вкл/выкл)
  - Карточка с данными            - Анимация
  - Список (если данные           - Счётчик
    приходят извне)               - Экран с загрузкой
```

---

## StatelessWidget -- виджет без состояния

StatelessWidget отрисовывается **один раз** и не меняется сам по себе.
Если нужно обновить -- родитель должен создать новый экземпляр.

```dart
// Минимальный StatelessWidget
class MedicationLabel extends StatelessWidget {
  // Данные передаются через конструктор
  final String name;
  final String? dosage;

  const MedicationLabel({
    super.key,
    required this.name,
    this.dosage,
  });

  // build() вызывается Flutter для отрисовки
  @override
  Widget build(BuildContext context) {
    return Text(
      dosage != null ? '$name ($dosage)' : name,
      style: Theme.of(context).textTheme.bodyLarge,
    );
  }
}

// Использование
MedicationLabel(name: 'Витамин D', dosage: '1000 МЕ')
```

### ConsumerWidget -- StatelessWidget с Riverpod

В IsterApp используется Riverpod, поэтому вместо StatelessWidget
часто встречается **ConsumerWidget**. Он добавляет параметр `ref`
для доступа к провайдерам.

```dart
// ConsumerWidget = StatelessWidget + доступ к Riverpod
class MedicationsScreen extends ConsumerWidget {
  const MedicationsScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    //                              ^^^^^^^^
    //                              ref -- доступ к провайдерам!

    final medicationsAsync = ref.watch(medicationsProvider);
    //                       ^^^^^^^^
    //                       Подписка: если данные изменятся --
    //                       виджет перестроится автоматически

    return Scaffold(
      appBar: AppBar(title: const Text('Препараты')),
      body: medicationsAsync.when(
        data: (medications) => ListView.builder(...),
        loading: () => const Center(child: CircularProgressIndicator()),
        error: (error, _) => Center(child: Text('Ошибка: $error')),
      ),
    );
  }
}
```

---

## StatefulWidget -- виджет с состоянием

StatefulWidget может **изменять своё состояние** и перерисовываться.
Он состоит из **двух** классов: сам виджет (неизменяемый) и State (изменяемый).

```dart
class CounterWidget extends StatefulWidget {
  const CounterWidget({super.key});

  @override
  State<CounterWidget> createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  // Состояние -- данные, которые могут меняться
  int _count = 0;

  void _increment() {
    // setState() -- сообщает Flutter: "Данные изменились, перерисуй!"
    setState(() {
      _count++;
    });
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('Счёт: $_count'),
        FilledButton(
          onPressed: _increment,
          child: const Text('Добавить'),
        ),
      ],
    );
  }
}
```

```
  StatefulWidget               State
  +------------------+         +------------------+
  | Неизменяемый     |         | Изменяемый       |
  | (immutable)      |         | (mutable)        |
  |                  |  имеет  |                  |
  | createState() --------->   | _count = 0       |
  |                  |         | setState(...)     |
  | Конфигурация     |         | build(context)    |
  | (какие параметры)|         | (что рисовать)   |
  +------------------+         +------------------+
```

---

## Жизненный цикл StatefulWidget

```
  createState()              Вызывается один раз при создании
       |
       v
  initState()                Инициализация: подписки, контроллеры
       |                     Вызывается ОДИН раз
       v
  didChangeDependencies()    Зависимости изменились (Theme, MediaQuery)
       |
       v
  build()        <---------+ Построить дерево виджетов
       |                   | Может вызываться МНОГОКРАТНО
       v                   |
  [Виджет на экране]       |
       |                   |
  setState() --------------+ Данные изменились -> перерисовать
       |
  didUpdateWidget()          Родитель пересоздал виджет с новыми параметрами
       |
       v
  deactivate()               Виджет временно удалён из дерева
       |
       v
  dispose()                  Виджет окончательно уничтожен
                             Освободить ресурсы: контроллеры, подписки
```

### Практический пример жизненного цикла

```dart
class AuthScreen extends ConsumerStatefulWidget {
  const AuthScreen({super.key});

  @override
  ConsumerState<AuthScreen> createState() => _AuthScreenState();
}

class _AuthScreenState extends ConsumerState<AuthScreen> {
  // Контроллеры создаются в состоянии
  final _formKey = GlobalKey<FormState>();
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();
  bool _isLogin = true;
  bool _isLoading = false;

  // initState -- для подписок и начальной инициализации
  // @override
  // void initState() {
  //   super.initState();
  //   // Загрузить сохранённый email и т.д.
  // }

  // dispose -- ОБЯЗАТЕЛЬНО освободить ресурсы!
  @override
  void dispose() {
    _emailController.dispose();   // Освобождаем контроллер
    _passwordController.dispose(); // Иначе -- утечка памяти!
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    // build() вызывается при каждом setState()
    // Должен быть ЧИСТОЙ функцией: только строить UI
    return Scaffold(
      body: Form(
        key: _formKey,
        child: Column(
          children: [
            TextFormField(controller: _emailController),
            TextFormField(controller: _passwordController),
            FilledButton(
              onPressed: _isLoading ? null : _submit,
              child: _isLoading
                  ? const CircularProgressIndicator()
                  : Text(_isLogin ? 'Войти' : 'Зарегистрироваться'),
            ),
          ],
        ),
      ),
    );
  }
}
```

---

## setState() -- обновление UI

setState() -- это способ сказать Flutter: "Данные изменились,
перестрой этот виджет".

```dart
// КАК РАБОТАЕТ setState:

// 1. Вы вызываете setState(() { _count++ })
// 2. Dart выполняет код внутри () { _count++ }
// 3. Flutter помечает виджет как "грязный" (dirty)
// 4. На следующем кадре Flutter вызывает build()
// 5. build() возвращает новое дерево виджетов
// 6. Flutter сравнивает старое и новое деревья
// 7. Обновляет ТОЛЬКО изменившиеся части экрана
```

### Правила setState

```dart
// 1. Вызывать ТОЛЬКО из State класса
class _MyState extends State<MyWidget> {
  int _count = 0;

  void _increment() {
    setState(() {
      _count++;          // Изменяем состояние ВНУТРИ setState
    });
  }
}

// 2. НЕ вызывать в build()
@override
Widget build(BuildContext context) {
  // setState(() { ... }); // ЗАПРЕЩЕНО! Бесконечный цикл!
  return Text('$_count');
}

// 3. НЕ вызывать после dispose()
Future<void> _loadData() async {
  final data = await api.getData();
  if (mounted) {          // Проверяем, что виджет жив!
    setState(() {
      _data = data;
    });
  }
}
```

---

## Базовые виджеты

### Text -- отображение текста

```dart
// Простой текст
Text('Витамин D')

// Текст со стилем
Text(
  'Витамин D',
  style: TextStyle(
    fontSize: 18,
    fontWeight: FontWeight.bold,
    color: Colors.blue,
  ),
)

// Текст из темы (рекомендуется!)
Text(
  'IsterApp',
  style: Theme.of(context).textTheme.headlineLarge,
)

// Текст с ограничениями
Text(
  'Очень длинное название препарата которое не помещается',
  overflow: TextOverflow.ellipsis, // Обрезать с ...
  maxLines: 1,                     // Максимум 1 строка
)
```

### Icon -- иконка

```dart
// Стандартная иконка
Icon(Icons.medication)

// С размером и цветом
Icon(
  Icons.medication_outlined,
  size: 80,
  color: Theme.of(context).colorScheme.primary,
)
```

### Container -- универсальная обёртка

```dart
Container(
  width: 200,
  height: 100,
  padding: const EdgeInsets.all(16),
  margin: const EdgeInsets.symmetric(vertical: 8),
  decoration: BoxDecoration(
    color: Colors.white,
    borderRadius: BorderRadius.circular(12),
    boxShadow: [
      BoxShadow(
        color: Colors.black.withOpacity(0.1),
        blurRadius: 8,
        offset: const Offset(0, 2),
      ),
    ],
  ),
  child: const Text('Контент'),
)
```

### SizedBox -- пустое пространство (отступ)

```dart
Column(
  children: [
    Text('Первый'),
    const SizedBox(height: 16),  // Вертикальный отступ 16 пикселей
    Text('Второй'),
    const SizedBox(height: 8),   // Вертикальный отступ 8 пикселей
    Text('Третий'),
  ],
)
```

---

## Виджеты компоновки

### Column -- вертикальная компоновка

```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,     // По вертикали
  crossAxisAlignment: CrossAxisAlignment.stretch,   // По горизонтали
  children: [
    Text('Строка 1'),
    Text('Строка 2'),
    Text('Строка 3'),
  ],
)
```

```
  Column (mainAxisAlignment: center)
  +----------------------------------+
  |                                  |
  |         [Строка 1]               |
  |         [Строка 2]               |
  |         [Строка 3]               |
  |                                  |
  +----------------------------------+
       mainAxis = вертикаль (|)
       crossAxis = горизонталь (-)
```

### Row -- горизонтальная компоновка

```dart
Row(
  mainAxisAlignment: MainAxisAlignment.spaceBetween,
  children: [
    Icon(Icons.medication),
    Text('Витамин D'),
    Text('1000 МЕ'),
  ],
)
```

```
  Row (mainAxisAlignment: spaceBetween)
  +----------------------------------+
  | [Icon]    [Витамин D]  [1000 МЕ] |
  +----------------------------------+
       mainAxis = горизонталь (-)
       crossAxis = вертикаль (|)
```

### Stack -- наложение виджетов

```dart
Stack(
  children: [
    // Нижний слой -- фоновое изображение
    Image.asset('assets/background.png'),
    // Верхний слой -- текст поверх
    Positioned(
      bottom: 16,
      left: 16,
      child: Text('Поверх изображения'),
    ),
  ],
)
```

```
  Stack:
  +----------------------------------+
  |  [Фоновое изображение]          |
  |                                  |
  |                                  |
  |  [Текст поверх] <-- Positioned   |
  +----------------------------------+
```

### Expanded и Flexible -- занять доступное пространство

```dart
Row(
  children: [
    // Expanded -- занять ВСЁ оставшееся пространство
    Expanded(
      child: Text(
        'Длинное название препарата',
        overflow: TextOverflow.ellipsis,
      ),
    ),
    const SizedBox(width: 8),
    // Фиксированный размер
    Text('1000 МЕ'),
  ],
)
```

```
  Row с Expanded:
  +----------------------------------+
  | [Длинное назва... ] [8px] [1000] |
  | |<--- Expanded --->|     |fixed| |
  +----------------------------------+
```

### Padding -- отступы

```dart
// Padding -- виджет-обёртка для отступов
Padding(
  padding: const EdgeInsets.all(16),           // Со всех сторон
  child: Text('С отступами'),
)

Padding(
  padding: const EdgeInsets.symmetric(
    horizontal: 24,  // Слева и справа
    vertical: 12,    // Сверху и снизу
  ),
  child: Text('С отступами'),
)

Padding(
  padding: const EdgeInsets.only(
    top: 16,
    left: 24,
  ),
  child: Text('С конкретными отступами'),
)
```

---

## Списки: ListView и GridView

### ListView.builder -- эффективный список

ListView.builder создаёт элементы **по требованию** (lazy). Если список
содержит 10000 элементов, Flutter создаёт виджеты только для тех,
которые видны на экране.

```dart
ListView.builder(
  padding: const EdgeInsets.all(16),
  itemCount: medications.length,     // Сколько элементов
  itemBuilder: (context, index) {    // Как строить каждый элемент
    final medication = medications[index];
    return _MedicationCard(medication: medication);
  },
)
```

```
  ListView.builder:
  +----------------------------------+
  |  [Card 0] ----+                  |  Видимая область:
  |  [Card 1]     |                  |  только эти виджеты
  |  [Card 2]     | На экране        |  создаются в памяти
  |  [Card 3]     |                  |
  |  [Card 4] ----+                  |
  +----------------------------------+
     [Card 5]  -- не создан (вне экрана)
     [Card 6]  -- не создан
     ...
     [Card 99] -- не создан
```

### ListView -- для небольших списков

```dart
// ListView без builder -- создаёт ВСЕ элементы сразу
// Используйте только для коротких списков (< 20 элементов)
ListView(
  children: [
    ListTile(title: Text('Элемент 1')),
    ListTile(title: Text('Элемент 2')),
    ListTile(title: Text('Элемент 3')),
  ],
)
```

### RefreshIndicator -- потяни для обновления

```dart
RefreshIndicator(
  onRefresh: () async {
    // Перезагрузить данные
    ref.invalidate(medicationsProvider);
  },
  child: ListView.builder(
    itemCount: items.length,
    itemBuilder: (context, index) => ItemCard(item: items[index]),
  ),
)
```

### GridView -- сетка

```dart
GridView.builder(
  gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
    crossAxisCount: 2,        // 2 колонки
    crossAxisSpacing: 8,      // Расстояние между колонками
    mainAxisSpacing: 8,       // Расстояние между строками
  ),
  itemCount: items.length,
  itemBuilder: (context, index) => Card(child: Text('${items[index]}')),
)
```

---

## Формы: TextField, TextFormField, Form

### TextFormField -- поле ввода с валидацией

```dart
TextFormField(
  controller: _emailController,       // Контроллер для получения текста
  keyboardType: TextInputType.emailAddress, // Тип клавиатуры
  decoration: const InputDecoration(
    labelText: 'Email',                // Подпись
    prefixIcon: Icon(Icons.email_outlined), // Иконка слева
    hintText: 'user@example.com',      // Подсказка
  ),
  validator: (value) {                 // Валидатор
    if (value == null || value.isEmpty) {
      return 'Введите email';          // Сообщение об ошибке
    }
    if (!value.contains('@')) {
      return 'Некорректный email';
    }
    return null;                        // null = валидация пройдена
  },
)
```

### Form -- группа полей с единой валидацией

```dart
class _MyFormState extends State<MyForm> {
  // GlobalKey<FormState> -- ключ для доступа к состоянию формы
  final _formKey = GlobalKey<FormState>();
  final _nameController = TextEditingController();
  final _dosageController = TextEditingController();

  @override
  void dispose() {
    _nameController.dispose();     // Освободить!
    _dosageController.dispose();   // Освободить!
    super.dispose();
  }

  void _submit() {
    // validate() вызывает ВСЕ валидаторы всех полей формы
    if (!_formKey.currentState!.validate()) return;
    //                          ^^^^^^^^^^
    // Если хоть один валидатор вернул строку (ошибку) -- false

    // Все поля валидны -- обрабатываем данные
    print('Название: ${_nameController.text}');
    print('Дозировка: ${_dosageController.text}');
  }

  @override
  Widget build(BuildContext context) {
    return Form(
      key: _formKey,              // Привязываем ключ
      child: Column(
        children: [
          TextFormField(
            controller: _nameController,
            decoration: const InputDecoration(labelText: 'Название *'),
            validator: (value) {
              if (value == null || value.trim().isEmpty) {
                return 'Введите название';
              }
              return null;
            },
          ),
          const SizedBox(height: 16),
          TextFormField(
            controller: _dosageController,
            decoration: const InputDecoration(labelText: 'Дозировка'),
          ),
          const SizedBox(height: 24),
          FilledButton(
            onPressed: _submit,
            child: const Text('Сохранить'),
          ),
        ],
      ),
    );
  }
}
```

### DropdownButtonFormField -- выпадающий список

```dart
DropdownButtonFormField<MedicationType>(
  value: _type,                          // Текущее значение
  decoration: const InputDecoration(
    labelText: 'Тип',
  ),
  items: MedicationType.values.map((type) {
    return DropdownMenuItem(
      value: type,
      child: Text(type.displayName),     // Человекочитаемое название
    );
  }).toList(),
  onChanged: (value) {
    if (value != null) {
      setState(() => _type = value);
    }
  },
)
```

---

## Кнопки

### Виды кнопок в Material Design 3

```dart
// FilledButton -- основная кнопка (самая заметная)
FilledButton(
  onPressed: _submit,
  child: const Text('Добавить'),
)

// ElevatedButton -- приподнятая кнопка (с тенью)
ElevatedButton(
  onPressed: _save,
  child: const Text('Сохранить'),
)

// TextButton -- текстовая кнопка (наименее заметная)
TextButton(
  onPressed: () => Navigator.pop(context),
  child: const Text('Отмена'),
)

// OutlinedButton -- кнопка с рамкой
OutlinedButton(
  onPressed: _reset,
  child: const Text('Сбросить'),
)

// IconButton -- кнопка-иконка
IconButton(
  icon: const Icon(Icons.logout),
  tooltip: 'Выйти',
  onPressed: _logout,
)

// FloatingActionButton -- плавающая кнопка действия
FloatingActionButton(
  onPressed: _add,
  child: const Icon(Icons.add),
)
```

### Отключённая кнопка

```dart
// onPressed: null -- кнопка становится серой и некликабельной
FilledButton(
  onPressed: _isLoading ? null : _submit,
  //         ^^^^^^^^^^^^^^^^
  //         Если загрузка -- null (отключена)
  //         Если нет -- _submit (активна)
  child: _isLoading
      ? const SizedBox(
          height: 20,
          width: 20,
          child: CircularProgressIndicator(strokeWidth: 2),
        )
      : const Text('Войти'),
)
```

---

## Диалоги

### AlertDialog

```dart
// Показать диалог подтверждения
final confirmed = await showDialog<bool>(
  context: context,
  builder: (context) => AlertDialog(
    title: const Text('Удалить препарат?'),
    content: Text('${medication.name} будет удалён'),
    actions: [
      TextButton(
        onPressed: () => Navigator.pop(context, false), // Нет
        child: const Text('Отмена'),
      ),
      FilledButton(
        onPressed: () => Navigator.pop(context, true),  // Да
        child: const Text('Удалить'),
      ),
    ],
  ),
);

if (confirmed == true) {
  // Пользователь подтвердил удаление
  await deleteMedication(medication.id);
}
```

### Диалог с формой (AddMedicationDialog)

```dart
// showDialog с формой внутри
final result = await showDialog<MedicationCreate>(
  context: context,
  builder: (_) => const AddMedicationDialog(),
);
// result содержит MedicationCreate или null (если закрыли без сохранения)
if (result != null) {
  await createMedication(result);
}
```

### showModalBottomSheet -- нижняя панель

```dart
showModalBottomSheet(
  context: context,
  isScrollControlled: true,   // Позволяет занять > 50% экрана
  builder: (context) => Padding(
    padding: EdgeInsets.only(
      bottom: MediaQuery.of(context).viewInsets.bottom, // Над клавиатурой
    ),
    child: Container(
      padding: const EdgeInsets.all(16),
      child: Column(
        mainAxisSize: MainAxisSize.min,  // Минимальный размер
        children: [
          const Text('Действия'),
          ListTile(
            leading: const Icon(Icons.edit),
            title: const Text('Редактировать'),
            onTap: () { Navigator.pop(context); },
          ),
          ListTile(
            leading: const Icon(Icons.delete, color: Colors.red),
            title: const Text('Удалить', style: TextStyle(color: Colors.red)),
            onTap: () { Navigator.pop(context); },
          ),
        ],
      ),
    ),
  ),
);
```

### SnackBar -- уведомление внизу экрана

```dart
ScaffoldMessenger.of(context).showSnackBar(
  SnackBar(
    content: Text('Ошибка: $e'),
    action: SnackBarAction(
      label: 'Повторить',
      onPressed: _retry,
    ),
    duration: const Duration(seconds: 4),
  ),
);
```

---

## Обработка нажатий: InkWell и GestureDetector

### InkWell -- нажатие с ripple-эффектом

```dart
InkWell(
  onTap: () {
    print('Нажали!');
  },
  borderRadius: BorderRadius.circular(12),
  child: Padding(
    padding: const EdgeInsets.all(16),
    child: Text('Нажми меня'),
  ),
)
```

### GestureDetector -- любые жесты

```dart
GestureDetector(
  onTap: () => print('Тап'),
  onDoubleTap: () => print('Двойной тап'),
  onLongPress: () => print('Долгое нажатие'),
  onHorizontalDragEnd: (details) => print('Свайп'),
  child: Container(
    width: 100,
    height: 100,
    color: Colors.blue,
    child: const Center(child: Text('Жесты')),
  ),
)
```

---

## Пример из IsterApp

### AuthScreen -- ConsumerStatefulWidget с формой

Файл: `mobile/lib/features/auth/presentation/screens/auth_screen.dart`

```dart
// ConsumerStatefulWidget = StatefulWidget + Riverpod
class AuthScreen extends ConsumerStatefulWidget {
  const AuthScreen({super.key});

  @override
  ConsumerState<AuthScreen> createState() => _AuthScreenState();
}

class _AuthScreenState extends ConsumerState<AuthScreen> {
  // ===== Состояние формы =====
  final _formKey = GlobalKey<FormState>();     // Ключ для валидации
  final _emailController = TextEditingController();
  final _passwordController = TextEditingController();
  bool _isLogin = true;    // Переключатель: логин / регистрация
  bool _isLoading = false; // Индикатор загрузки

  // ===== dispose -- освобождаем контроллеры =====
  @override
  void dispose() {
    _emailController.dispose();
    _passwordController.dispose();
    super.dispose();
  }

  // ===== Обработка отправки формы =====
  Future<void> _submit() async {
    // 1. Валидация всех полей
    if (!_formKey.currentState!.validate()) return;

    // 2. Показываем загрузку
    setState(() => _isLoading = true);

    try {
      // 3. Вызываем провайдер авторизации
      final notifier = ref.read(authProvider.notifier);
      if (_isLogin) {
        await notifier.login(
          _emailController.text.trim(),
          _passwordController.text,
        );
      } else {
        await notifier.register(
          _emailController.text.trim(),
          _passwordController.text,
        );
      }
    } catch (e) {
      // 4. Показываем ошибку
      if (mounted) {
        ScaffoldMessenger.of(context).showSnackBar(
          SnackBar(content: Text('Ошибка: $e')),
        );
      }
    } finally {
      // 5. Скрываем загрузку
      if (mounted) {
        setState(() => _isLoading = false);
      }
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: SafeArea(                    // Учитывает вырезы экрана
        child: Center(
          child: SingleChildScrollView(  // Прокрутка при маленьком экране
            padding: const EdgeInsets.all(24),
            child: Form(
              key: _formKey,
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                crossAxisAlignment: CrossAxisAlignment.stretch,
                children: [
                  // Иконка приложения
                  Icon(
                    Icons.medication_outlined,
                    size: 80,
                    color: Theme.of(context).colorScheme.primary,
                  ),
                  const SizedBox(height: 16),

                  // Название приложения
                  Text(
                    'IsterApp',
                    style: Theme.of(context).textTheme.headlineLarge,
                    textAlign: TextAlign.center,
                  ),
                  const SizedBox(height: 8),

                  // Подзаголовок
                  Text(
                    'Учёт лекарств и БАДов',
                    style: Theme.of(context).textTheme.bodyLarge?.copyWith(
                      color: Theme.of(context).colorScheme.onSurfaceVariant,
                    ),
                    textAlign: TextAlign.center,
                  ),
                  const SizedBox(height: 48),

                  // Поле Email с валидатором
                  TextFormField(
                    controller: _emailController,
                    keyboardType: TextInputType.emailAddress,
                    decoration: const InputDecoration(
                      labelText: 'Email',
                      prefixIcon: Icon(Icons.email_outlined),
                    ),
                    validator: (value) {
                      if (value == null || value.isEmpty) return 'Введите email';
                      if (!value.contains('@')) return 'Некорректный email';
                      return null;
                    },
                  ),
                  const SizedBox(height: 16),

                  // Поле пароля с валидатором
                  TextFormField(
                    controller: _passwordController,
                    obscureText: true,         // Скрывать текст (пароль)
                    decoration: const InputDecoration(
                      labelText: 'Пароль',
                      prefixIcon: Icon(Icons.lock_outlined),
                    ),
                    validator: (value) {
                      if (value == null || value.isEmpty) return 'Введите пароль';
                      if (value.length < 6) return 'Минимум 6 символов';
                      return null;
                    },
                  ),
                  const SizedBox(height: 24),

                  // Главная кнопка (отключается при загрузке)
                  FilledButton(
                    onPressed: _isLoading ? null : _submit,
                    child: _isLoading
                        ? const SizedBox(
                            height: 20, width: 20,
                            child: CircularProgressIndicator(strokeWidth: 2),
                          )
                        : Text(_isLogin ? 'Войти' : 'Зарегистрироваться'),
                  ),
                  const SizedBox(height: 16),

                  // Переключатель логин/регистрация
                  TextButton(
                    onPressed: _isLoading
                        ? null
                        : () => setState(() => _isLogin = !_isLogin),
                    child: Text(
                      _isLogin
                          ? 'Нет аккаунта? Зарегистрироваться'
                          : 'Уже есть аккаунт? Войти',
                    ),
                  ),
                ],
              ),
            ),
          ),
        ),
      ),
    );
  }
}
```

### MedicationsScreen -- ListView.builder с карточками

```dart
// Из medications_screen.dart
class _MedicationCard extends ConsumerWidget {
  final Medication medication;

  const _MedicationCard({required this.medication});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return Card(
      margin: const EdgeInsets.only(bottom: 12),
      child: ListTile(
        // Иконка слева в круге
        leading: CircleAvatar(
          child: Icon(_getIconForType(medication.type)),
        ),
        // Название
        title: Text(medication.name),
        // Тип + дозировка
        subtitle: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text(medication.type.displayName),
            if (medication.dosage != null)    // Условный виджет!
              Text(
                medication.dosage!,
                style: Theme.of(context).textTheme.bodySmall,
              ),
          ],
        ),
        // Меню справа
        trailing: PopupMenuButton(
          itemBuilder: (_) => [
            const PopupMenuItem(
              value: 'delete',
              child: Row(
                children: [
                  Icon(Icons.delete_outline, color: Colors.red),
                  SizedBox(width: 8),
                  Text('Удалить', style: TextStyle(color: Colors.red)),
                ],
              ),
            ),
          ],
          onSelected: (value) async {
            if (value == 'delete') {
              // Показать диалог подтверждения
              final confirmed = await showDialog<bool>(
                context: context,
                builder: (context) => AlertDialog(
                  title: const Text('Удалить препарат?'),
                  content: Text('${medication.name} будет удалён'),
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
                final delete = ref.read(deleteMedicationProvider);
                await delete(medication.id);
              }
            }
          },
        ),
      ),
    );
  }

  // Выбор иконки по типу -- switch expression
  IconData _getIconForType(MedicationType type) {
    switch (type) {
      case MedicationType.medicine:
        return Icons.medication;
      case MedicationType.supplement:
        return Icons.spa;
      case MedicationType.vitamin:
        return Icons.wb_sunny;
    }
  }
}
```

---

## Частые ошибки

### Ошибка 1: Не освобождать контроллеры в dispose()

```dart
// НЕПРАВИЛЬНО -- утечка памяти!
class _MyState extends State<MyWidget> {
  final controller = TextEditingController();
  // dispose() не переопределён -> контроллер не освобождён!
}

// ПРАВИЛЬНО
class _MyState extends State<MyWidget> {
  final controller = TextEditingController();

  @override
  void dispose() {
    controller.dispose(); // Освобождаем ресурсы!
    super.dispose();
  }
}
```

### Ошибка 2: Бесконечный Column внутри ListView

```dart
// НЕПРАВИЛЬНО -- Column пытается занять бесконечную высоту
ListView(
  children: [
    Column(children: [...]), // ОШИБКА: unbounded height
  ],
)

// ПРАВИЛЬНО -- используйте shrinkWrap или mainAxisSize.min
ListView(
  children: [
    Column(
      mainAxisSize: MainAxisSize.min, // Занять минимум
      children: [...],
    ),
  ],
)
```

### Ошибка 3: Забыть key для элементов списка

```dart
// НЕПРАВИЛЬНО -- Flutter может перепутать элементы при перестроении
ListView.builder(
  itemCount: items.length,
  itemBuilder: (_, i) => MedicationCard(medication: items[i]),
)

// ПРАВИЛЬНО -- key помогает Flutter идентифицировать элементы
ListView.builder(
  itemCount: items.length,
  itemBuilder: (_, i) => MedicationCard(
    key: ValueKey(items[i].id), // Уникальный ключ
    medication: items[i],
  ),
)
```

### Ошибка 4: setState для глобального состояния

```dart
// НЕПРАВИЛЬНО -- setState для данных, которые нужны в нескольких экранах
setState(() {
  _medications = newMedications; // Это состояние экрана, а не приложения
});

// ПРАВИЛЬНО -- используйте state management (Riverpod)
ref.invalidate(medicationsProvider); // Данные обновятся везде
```

### Ошибка 5: Тяжёлые операции в build()

```dart
// НЕПРАВИЛЬНО -- фильтрация при каждом перестроении
@override
Widget build(BuildContext context) {
  final filtered = medications
      .where((m) => m.isActive)
      .toList()
    ..sort((a, b) => a.name.compareTo(b.name));
  // build() вызывается ЧАСТО, а сортировка -- дорогая операция
}

// ПРАВИЛЬНО -- вычислять заранее или кэшировать
// В initState или при получении данных:
late List<Medication> _filtered;

void _updateFiltered(List<Medication> meds) {
  _filtered = meds.where((m) => m.isActive).toList()
    ..sort((a, b) => a.name.compareTo(b.name));
}
```

---

## Практика

### Задание 1: StatelessWidget

Создайте виджет `MedicationCard`, который отображает:
- Иконку типа (лекарство/БАД/витамин)
- Название препарата
- Дозировку (если указана)
- Статус (активен/неактивен)

<details>
<summary>Решение</summary>

```dart
class MedicationCard extends StatelessWidget {
  final String name;
  final String type;
  final String? dosage;
  final bool isActive;

  const MedicationCard({
    super.key,
    required this.name,
    required this.type,
    this.dosage,
    required this.isActive,
  });

  @override
  Widget build(BuildContext context) {
    return Card(
      child: ListTile(
        leading: CircleAvatar(
          backgroundColor: isActive ? Colors.green[50] : Colors.grey[200],
          child: Icon(
            type == 'vitamin' ? Icons.wb_sunny
                : type == 'supplement' ? Icons.spa
                : Icons.medication,
            color: isActive ? Colors.green : Colors.grey,
          ),
        ),
        title: Text(
          name,
          style: TextStyle(
            decoration: isActive ? null : TextDecoration.lineThrough,
          ),
        ),
        subtitle: dosage != null ? Text(dosage!) : null,
        trailing: Icon(
          isActive ? Icons.check_circle : Icons.cancel,
          color: isActive ? Colors.green : Colors.red,
        ),
      ),
    );
  }
}
```

</details>

### Задание 2: StatefulWidget с формой

Создайте виджет `AddNoteDialog` (AlertDialog) с полями:
- Заголовок (обязательный, мин. 3 символа)
- Текст заметки (необязательный, макс. 200 символов)
- Кнопки "Отмена" и "Сохранить"

При нажатии "Сохранить" -- валидировать и вернуть данные через pop().

<details>
<summary>Решение</summary>

```dart
class AddNoteDialog extends StatefulWidget {
  const AddNoteDialog({super.key});

  @override
  State<AddNoteDialog> createState() => _AddNoteDialogState();
}

class _AddNoteDialogState extends State<AddNoteDialog> {
  final _formKey = GlobalKey<FormState>();
  final _titleController = TextEditingController();
  final _bodyController = TextEditingController();

  @override
  void dispose() {
    _titleController.dispose();
    _bodyController.dispose();
    super.dispose();
  }

  void _submit() {
    if (!_formKey.currentState!.validate()) return;
    Navigator.of(context).pop({
      'title': _titleController.text.trim(),
      'body': _bodyController.text.trim(),
    });
  }

  @override
  Widget build(BuildContext context) {
    return AlertDialog(
      title: const Text('Новая заметка'),
      content: Form(
        key: _formKey,
        child: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            TextFormField(
              controller: _titleController,
              decoration: const InputDecoration(labelText: 'Заголовок *'),
              validator: (v) {
                if (v == null || v.trim().length < 3) {
                  return 'Минимум 3 символа';
                }
                return null;
              },
            ),
            const SizedBox(height: 16),
            TextFormField(
              controller: _bodyController,
              decoration: const InputDecoration(labelText: 'Текст'),
              maxLines: 3,
              maxLength: 200,
            ),
          ],
        ),
      ),
      actions: [
        TextButton(
          onPressed: () => Navigator.pop(context),
          child: const Text('Отмена'),
        ),
        FilledButton(
          onPressed: _submit,
          child: const Text('Сохранить'),
        ),
      ],
    );
  }
}
```

</details>

### Задание 3: ListView.builder

Создайте экран со списком приёмов на сегодня. Каждый элемент --
карточка с названием лекарства, временем и кнопкой "Принял".
При нажатии кнопки -- карточка меняет вид (зачёркнутый текст,
зелёная галочка вместо кнопки).

<details>
<summary>Решение</summary>

```dart
class IntakeListScreen extends StatefulWidget {
  const IntakeListScreen({super.key});

  @override
  State<IntakeListScreen> createState() => _IntakeListScreenState();
}

class _IntakeListScreenState extends State<IntakeListScreen> {
  final _intakes = [
    {'name': 'Витамин D', 'time': '08:00', 'taken': false},
    {'name': 'Омега-3', 'time': '12:00', 'taken': false},
    {'name': 'Магний', 'time': '20:00', 'taken': false},
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text('Сегодня')),
      body: ListView.builder(
        padding: const EdgeInsets.all(16),
        itemCount: _intakes.length,
        itemBuilder: (context, index) {
          final intake = _intakes[index];
          final taken = intake['taken'] as bool;

          return Card(
            margin: const EdgeInsets.only(bottom: 12),
            child: ListTile(
              title: Text(
                intake['name'] as String,
                style: TextStyle(
                  decoration: taken ? TextDecoration.lineThrough : null,
                ),
              ),
              subtitle: Text(intake['time'] as String),
              trailing: taken
                  ? const Icon(Icons.check_circle, color: Colors.green)
                  : FilledButton(
                      onPressed: () {
                        setState(() {
                          _intakes[index] = {...intake, 'taken': true};
                        });
                      },
                      child: const Text('Принял'),
                    ),
            ),
          );
        },
      ),
    );
  }
}
```

</details>

---

## Что дальше

Вы освоили основные виджеты Flutter: от простого Text до сложных форм
с валидацией и диалогов. Последний шаг -- научиться оформлять приложение
профессионально с помощью Material Design 3.

- [06 - Material Design 3](./06-material-design.md) -- система дизайна,
  темы, цветовые схемы, компоненты MD3

---

*Следующая тема: [Material Design 3](./06-material-design.md)*
