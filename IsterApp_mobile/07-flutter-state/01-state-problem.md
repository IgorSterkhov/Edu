# Проблема управления состоянием

## Что вы узнаете

- Что такое "состояние" в мобильном приложении и почему оно -- центральная проблема разработки
- Как Flutter строит интерфейс как функцию от состояния: UI = f(state)
- В чём разница между локальным состоянием (setState) и глобальным (shared state)
- Что такое prop drilling и почему он превращает код в спагетти
- Какие решения для управления состоянием существуют во Flutter
- Почему для IsterApp выбран именно Riverpod
- Как выглядит код без state management -- и почему так делать не стоит

---

## Простыми словами

### Аналогия: доска объявлений в офисе

Представьте, что вы работаете в офисе. У вас есть **доска объявлений** в коридоре.
На ней висит расписание совещаний, список дежурных, объявления от руководства.

Каждый сотрудник **видит одну и ту же доску**. Когда кто-то меняет расписание --
все остальные сразу видят обновление. Просто, правда?

А теперь представьте, что офис разросся. Этажей стало пять. На каждом этаже --
своя доска. Когда руководство меняет расписание совещаний, нужно обойти все
пять этажей и обновить каждую доску вручную.

```
  ЭТАЖ 5:  [Доска 5]  <-- "Совещание в 10:00"  (устаревшая информация!)
  ЭТАЖ 4:  [Доска 4]  <-- "Совещание в 10:00"  (устаревшая информация!)
  ЭТАЖ 3:  [Доска 3]  <-- "Совещание в 11:00"  (обновили!)
  ЭТАЖ 2:  [Доска 2]  <-- "Совещание в 10:00"  (устаревшая информация!)
  ЭТАЖ 1:  [Доска 1]  <-- "Совещание в 11:00"  (обновили!)
```

Проблемы начинаются:

- **Рассинхронизация**: одни этажи обновлены, другие нет
- **Дублирование**: одна и та же информация живёт в пяти копиях
- **Кто обновляет?**: непонятно, чья это ответственность
- **Гонка обновлений**: два человека одновременно меняют разные доски

А теперь представьте **умную систему**: одна центральная электронная доска,
а на каждом этаже -- экран, который автоматически показывает актуальные данные.
Обновил в одном месте -- обновилось везде.

```
                     +-------------------+
                     | Центральная база  |
                     | (единый источник  |
                     |  правды)          |
                     +--------+----------+
                              |
              +---------------+---------------+
              |               |               |
         +----+----+    +----+----+    +----+----+
         |Экран    |    |Экран    |    |Экран    |
         |этаж 1   |    |этаж 2   |    |этаж 3   |
         +---------+    +---------+    +---------+
         "11:00"        "11:00"        "11:00"
```

Вот это и есть суть **управления состоянием** (state management) в приложениях.
Центральная база -- это хранилище состояния. Экраны на этажах -- это виджеты
в вашем приложении. А "умная система" -- это фреймворк вроде Riverpod.

---

## Как это работает

### Что такое "состояние" в приложении

**Состояние** (state) -- это любые данные, которые могут меняться со временем
и влияют на то, что видит пользователь.

В приложении IsterApp примеры состояния:

| Состояние                    | Тип данных           | Где используется          |
|------------------------------|----------------------|---------------------------|
| Авторизован ли пользователь  | `User?`              | Выбор экрана (auth/home)  |
| Список лекарств              | `List<Medication>`   | Экран "Препараты"         |
| Сегодняшние приёмы           | `List<TodayIntake>`  | Главный экран (Dashboard) |
| Идёт ли загрузка             | `bool` / `AsyncValue`| Индикаторы загрузки       |
| Произошла ли ошибка          | `String?` / `Error`  | Сообщения об ошибках      |
| Переключатель "Вход/Регистрация" | `bool`           | Экран авторизации         |

Обратите внимание: состояние бывает **разного масштаба**. Переключатель
"Вход/Регистрация" нужен только на одном экране. А информация об авторизации --
по всему приложению.

### UI как функция состояния: UI = f(state)

Это, пожалуй, самая важная идея во Flutter. Запомните формулу:

```
UI = f(state)
```

Что это значит? Интерфейс -- это **результат** применения функции `f` к текущему
состоянию. Когда состояние меняется -- Flutter автоматически пересчитывает, каким
должен быть интерфейс, и обновляет экран.

```
  Состояние:                          Интерфейс:
  +---------------------+            +---------------------+
  | user: null           |  -------> | Экран авторизации   |
  | isLoading: false     |    f()    | [Email] [Пароль]    |
  +---------------------+            | [Войти]             |
                                     +---------------------+

  Состояние:                          Интерфейс:
  +---------------------+            +---------------------+
  | user: null           |  -------> | Экран авторизации   |
  | isLoading: true      |    f()    | [Email] [Пароль]    |
  +---------------------+            | [Загрузка...]       |
                                     +---------------------+

  Состояние:                          Интерфейс:
  +---------------------+            +---------------------+
  | user: {id: 1,        |  -------> | Главный экран       |
  |   email: "a@b.com"} |    f()    | Сегодняшние приёмы  |
  | isLoading: false     |           | [Парацетамол 10:00] |
  +---------------------+            +---------------------+
```

Вы **не** говорите Flutter: "убери кнопку Войти и покажи список приёмов".
Вы меняете состояние, и Flutter **сам** перестраивает интерфейс.

Это принцип **декларативного UI**:
- **Императивный** (как было раньше): "Скрой этот элемент. Покажи тот. Измени текст."
- **Декларативный** (Flutter): "Вот текущее состояние. Вот как должен выглядеть UI для этого состояния."

### Локальное состояние: setState

Для простых случаев Flutter предоставляет встроенный механизм -- `setState`:

```dart
class CounterWidget extends StatefulWidget {
  @override
  State<CounterWidget> createState() => _CounterWidgetState();
}

class _CounterWidgetState extends State<CounterWidget> {
  int count = 0;  // <-- локальное состояние

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Text('Счётчик: $count'),
        ElevatedButton(
          onPressed: () {
            setState(() {    // <-- обновляем состояние
              count++;       //     Flutter перестроит виджет
            });
          },
          child: Text('Увеличить'),
        ),
      ],
    );
  }
}
```

`setState` отлично работает для **локального** состояния -- того, что нужно
только внутри одного виджета. Переключатель "Вход/Регистрация" на экране
авторизации -- хороший пример:

```dart
// Из auth_screen.dart в IsterApp
class _AuthScreenState extends ConsumerState<AuthScreen> {
  bool _isLogin = true;  // <-- локальное состояние

  // ...

  TextButton(
    onPressed: () => setState(() => _isLogin = !_isLogin),
    child: Text(
      _isLogin
        ? 'Нет аккаунта? Зарегистрироваться'
        : 'Уже есть аккаунт? Войти',
    ),
  ),
}
```

Переключатель _isLogin никому больше не нужен. Только этот экран решает,
показывать форму входа или регистрации. Для этого `setState` -- идеальный выбор.

### Глобальное (разделяемое) состояние

Но что делать с данными, которые нужны **нескольким** виджетам на **разных**
экранах?

Пример: авторизация пользователя.

```
  +------ IsterApp (корневой виджет) ------+
  |                                         |
  |  Нужно знать:                           |
  |  авторизован ли пользователь?           |
  |                                         |
  |  +--- AuthScreen ---+  +--- Dashboard ---+
  |  | Показать форму   |  | Показать приёмы |
  |  | входа             |  | Кнопка "Выйти" |
  |  +------------------+  +----------------+
  |                         |               |
  |                    +--- MedicationsScreen ---+
  |                    | Загрузить лекарства     |
  |                    | пользователя             |
  |                    +-------------------------+
  +--------------------------------------------+
```

Об авторизации должны знать:
- Корневой виджет IsterApp -- чтобы показать нужный экран
- DashboardScreen -- чтобы показать кнопку "Выйти"
- MedicationsScreen -- чтобы загрузить лекарства текущего пользователя

Это **разделяемое состояние** (shared state). И здесь `setState` бессилен.

### Проблема prop drilling

Без state management разделяемое состояние приходится **передавать через
конструкторы виджетов** по всему дереву. Это называется **prop drilling**
(буквально: "просверливание свойств через слои").

Представьте: информация о пользователе нужна глубоко вложенному виджету.
Чтобы её туда доставить, приходится передавать через все промежуточные виджеты,
даже если они сами эту информацию не используют:

```
  MyApp                          <-- знает про user
    |
    +-- HomePage(user: user)     <-- передаёт дальше (сам не использует)
         |
         +-- ContentArea(user: user)  <-- передаёт дальше (сам не использует)
              |
              +-- Sidebar(user: user)     <-- передаёт дальше (не использует)
                   |
                   +-- UserAvatar(user: user)  <-- наконец-то использует!
```

Код при prop drilling:

```dart
// Каждый виджет вынужден принимать и передавать user,
// даже если он сам его не использует

class HomePage extends StatelessWidget {
  final User user;                    // <-- зачем мне user?
  const HomePage({required this.user});

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        ContentArea(user: user),      // <-- просто передаю дальше
        // ... другие виджеты
      ],
    );
  }
}

class ContentArea extends StatelessWidget {
  final User user;                    // <-- мне тоже не нужен...
  const ContentArea({required this.user});

  @override
  Widget build(BuildContext context) {
    return Row(
      children: [
        Sidebar(user: user),          // <-- и я просто передаю
        // ... контент
      ],
    );
  }
}

class Sidebar extends StatelessWidget {
  final User user;                    // <-- и мне...
  const Sidebar({required this.user});

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        UserAvatar(user: user),       // <-- наконец-то пригодилось
      ],
    );
  }
}

class UserAvatar extends StatelessWidget {
  final User user;                    // <-- вот кому реально нужен!
  const UserAvatar({required this.user});

  @override
  Widget build(BuildContext context) {
    return CircleAvatar(child: Text(user.email[0]));
  }
}
```

Что плохого в prop drilling:

1. **Шум в коде**: промежуточные виджеты загрязнены параметрами, которые им не нужны
2. **Хрупкость**: добавили новое поле -- нужно менять все промежуточные виджеты
3. **Сложность рефакторинга**: переместили виджет -- сломали цепочку передачи
4. **Масштабируемость**: чем глубже дерево, тем длиннее цепочка

### Проблема перестроения

Ещё одна серьёзная проблема -- **лишние перестроения** (unnecessary rebuilds).

Когда вы вызываете `setState` в виджете, Flutter перестраивает **весь этот
виджет и все его дочерние виджеты**. Даже те, которые не зависят от изменённых
данных:

```
  ParentWidget        <-- вызвал setState
     |
     +-- HeaderWidget       <-- перестроился (зря!)
     |
     +-- ContentWidget      <-- перестроился (зря!)
     |    |
     |    +-- ItemList       <-- перестроился (зря!)
     |    |
     |    +-- Counter        <-- перестроился (нужно было только ему!)
     |
     +-- FooterWidget       <-- перестроился (зря!)
```

В маленьком приложении это незаметно. Но когда у вас сотни виджетов на экране,
лишние перестроения замедляют интерфейс, расходуют батарею и создают
"дёрганый" пользовательский опыт.

---

## Примеры

### Пример 1: Код без state management (плохо)

Допустим, мы пишем приложение для учёта лекарств без state management.
Каждый экран сам загружает данные, сам хранит состояние, сам решает,
авторизован ли пользователь:

```dart
// ПЛОХОЙ КОД: каждый экран сам за себя

class DashboardScreen extends StatefulWidget {
  @override
  State<DashboardScreen> createState() => _DashboardScreenState();
}

class _DashboardScreenState extends State<DashboardScreen> {
  List<TodayIntake> intakes = [];
  bool isLoading = true;
  String? error;
  String? token;

  @override
  void initState() {
    super.initState();
    _loadData();
  }

  Future<void> _loadData() async {
    // Каждый экран сам проверяет токен
    final prefs = await SharedPreferences.getInstance();
    token = prefs.getString('token');

    if (token == null) {
      // Каждый экран сам решает, что делать без авторизации
      Navigator.pushReplacement(
        context,
        MaterialPageRoute(builder: (_) => AuthScreen()),
      );
      return;
    }

    setState(() => isLoading = true);

    try {
      // Каждый экран сам создаёт HTTP клиент
      final response = await Dio().get(
        'http://api.example.com/intakes/today',
        options: Options(headers: {'Authorization': 'Bearer $token'}),
      );
      setState(() {
        intakes = (response.data as List)
            .map((json) => TodayIntake.fromJson(json))
            .toList();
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
    if (isLoading) return Center(child: CircularProgressIndicator());
    if (error != null) return Center(child: Text('Ошибка: $error'));
    // ... отображение данных
  }
}
```

Что здесь не так:

```
  Проблема                         Последствие
  -------                          -----------
  Дублирование проверки авторизации   Забыли на одном экране -- дыра в безопасности
  Дублирование создания HTTP клиента  Каждый экран настраивает Dio заново
  Дублирование обработки ошибок       Разные экраны по-разному обрабатывают ошибки
  Состояние живёт в UI                Невозможно протестировать логику отдельно
  Нет единого источника правды        Данные могут рассинхронизироваться
```

### Пример 2: Тот же код с state management (хорошо)

А вот как это выглядит с Riverpod в IsterApp:

```dart
// ХОРОШИЙ КОД: разделение ответственности

// 1. Провайдер -- единый источник данных (объявлен один раз)
final todayIntakesProvider = FutureProvider.autoDispose<List<TodayIntake>>(
  (ref) async {
    final api = ref.read(apiServiceProvider);  // API клиент -- из другого провайдера
    return api.getTodayIntakes();               // Авторизация -- внутри API клиента
  },
);

// 2. UI -- просто отображает данные (не знает откуда они)
class DashboardScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final intakesAsync = ref.watch(todayIntakesProvider);

    return intakesAsync.when(
      data: (intakes) => ListView(...),      // Данные получены
      loading: () => CircularProgressIndicator(),  // Загрузка
      error: (error, _) => Text('Ошибка'),        // Ошибка
    );
  }
}
```

Разница разительна:

```
  БЕЗ state management          С Riverpod
  -----------------------        ----------
  30+ строк на экран              5-10 строк на экран
  Дублирование логики             Логика в одном месте
  Экран знает про HTTP            Экран не знает откуда данные
  Ручное управление loading       Автоматическое через AsyncValue
  Трудно тестировать              Легко тестировать
```

---

## Пример из IsterApp

Давайте посмотрим, как проблема управления состоянием решена в IsterApp.

### Навигация по авторизации

В IsterApp корневой виджет решает, какой экран показать, на основе
состояния авторизации:

```dart
// Файл: app.dart
// IsterApp -- корневой виджет приложения

class IsterApp extends ConsumerWidget {
  const IsterApp({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Подписываемся на состояние авторизации
    final authState = ref.watch(authProvider);

    return MaterialApp(
      title: 'IsterApp',
      theme: AppTheme.lightTheme,
      darkTheme: AppTheme.darkTheme,
      home: authState.when(
        // Данные получены -- смотрим, есть ли пользователь
        data: (user) => user != null
          ? const DashboardScreen()   // Авторизован -> Dashboard
          : const AuthScreen(),       // Не авторизован -> Авторизация

        // Проверяем авторизацию -- показываем загрузку
        loading: () => const Scaffold(
          body: Center(child: CircularProgressIndicator()),
        ),

        // Ошибка проверки -- показываем авторизацию
        error: (_, __) => const AuthScreen(),
      ),
    );
  }
}
```

Обратите внимание: виджет IsterApp **не знает**, как проверяется авторизация.
Он не обращается к API, не читает токены, не работает с базой данных. Он просто
**подписан** на состояние через `ref.watch(authProvider)` и реагирует на изменения.

### Кто меняет состояние

Когда пользователь нажимает "Войти" на экране авторизации, вот что происходит:

```
  Пользователь нажал "Войти"
         |
         v
  AuthScreen вызывает:
  ref.read(authProvider.notifier).login(email, password)
         |
         v
  AuthNotifier.login() выполняет:
  1. state = AsyncValue.loading()         -- "идёт загрузка"
  2. await api.login(email, password)     -- запрос к серверу
  3. state = AsyncValue.data(user)        -- "авторизован!"
         |
         v
  Все виджеты с ref.watch(authProvider) перестраиваются:
  - IsterApp видит user != null → показывает DashboardScreen
```

Ни один виджет не "командует" другим. Они все просто **реагируют** на изменение
состояния. Это и есть однонаправленный поток данных (unidirectional data flow).

---

## Обзор решений для state management

Во Flutter существует множество библиотек для управления состоянием.
Вот основные:

```
  Решение      | Сложность | Подход           | Особенность
  -------------|-----------|------------------|---------------------------
  setState     | Низкая    | Встроенный       | Только локальное состояние
  Provider     | Средняя   | InheritedWidget  | Привязан к BuildContext
  Riverpod     | Средняя   | Независимый      | Compile-safe, без Context
  Bloc/Cubit   | Высокая   | Потоки (Streams) | Формальный, предсказуемый
  GetX         | Низкая    | Реактивный       | Много "магии", спорный
  MobX         | Средняя   | Наблюдатели      | Кодогенерация, аннотации
  Redux        | Высокая   | Единый store     | Пришёл из React/JS
```

### Почему Riverpod для IsterApp

Для IsterApp был выбран **Riverpod**. Вот почему:

**1. Compile-safe (безопасность на этапе компиляции)**

В старом Provider, если вы запросили провайдер, которого нет в дереве виджетов,
вы получите ошибку **в рантайме** (при запуске). В Riverpod все провайдеры --
глобальные переменные. Если вы ошиблись в имени, **компилятор** скажет об ошибке
ещё до запуска.

```dart
// Provider (старый): ошибка в рантайме
final user = Provider.of<User>(context);  // Если User не зарегистрирован -- крах

// Riverpod: ошибка при компиляции
final user = ref.watch(authProvider);     // Если authProvider не существует --
                                          // код даже не скомпилируется
```

**2. Независим от BuildContext**

В обычном Provider вы не можете получить данные без `context`. Это значит,
что бизнес-логику невозможно вынести из виджетов. В Riverpod используется `ref`,
который работает везде:

```dart
// Провайдер может читать другие провайдеры через ref
final todayIntakesProvider = FutureProvider.autoDispose<List<TodayIntake>>(
  (ref) async {
    final api = ref.read(apiServiceProvider);  // ref -- не context!
    return api.getTodayIntakes();
  },
);
```

**3. Отличная тестируемость**

Провайдеры можно подменять в тестах без сложных моков:

```dart
// В тесте можно подменить API на фейковый
final container = ProviderContainer(
  overrides: [
    apiServiceProvider.overrideWithValue(FakeApiService()),
  ],
);
```

**4. Автоматическое управление жизненным циклом**

С `.autoDispose` провайдер автоматически очищается, когда ни один виджет его
не слушает. Не нужно думать об утечках памяти:

```dart
// Когда пользователь уходит с экрана -- данные автоматически очистятся
final medicationsProvider = FutureProvider.autoDispose<List<Medication>>(
  (ref) async { ... },
);
```

---

## Частые ошибки

### Ошибка 1: Использовать setState для всего

```dart
// ПЛОХО: глобальное состояние через setState
class _AppState extends State<App> {
  User? user;
  List<Medication> medications = [];
  List<TodayIntake> intakes = [];
  bool isLoading = false;
  // ... и так далее -- всё в одном виджете

  void login() async {
    setState(() => isLoading = true);
    user = await api.login(...);
    medications = await api.getMedications();
    intakes = await api.getTodayIntakes();
    setState(() => isLoading = false);
  }
}

// ХОРОШО: каждый фрагмент состояния -- в своём провайдере
final authProvider = StateNotifierProvider<AuthNotifier, AsyncValue<User?>>(...);
final medicationsProvider = FutureProvider.autoDispose<List<Medication>>(...);
final todayIntakesProvider = FutureProvider.autoDispose<List<TodayIntake>>(...);
```

### Ошибка 2: Путать "данные" и "состояние"

Не всё, что есть в приложении, является состоянием. Вот как отличить:

```
  Данные (не меняются в контексте виджета)     Состояние (меняется)
  ----------------------------------------     --------------------
  Название кнопки "Войти"                      Авторизован ли пользователь
  Иконка лекарства                             Список лекарств (загружается)
  URL сервера                                  Идёт ли загрузка
  Цвет темы                                    Выбранная тема (светлая/тёмная)
```

### Ошибка 3: Помещать бизнес-логику в виджеты

```dart
// ПЛОХО: виджет делает HTTP запрос и парсит JSON
class MedicationsScreen extends StatefulWidget {
  @override
  State<MedicationsScreen> createState() => _MedicationsScreenState();

  void _load() async {
    final response = await Dio().get('/medications');  // HTTP в виджете!
    final meds = response.data.map(...).toList();      // Парсинг в виджете!
    setState(() => medications = meds);
  }
}

// ХОРОШО: виджет только отображает данные
class MedicationsScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final medicationsAsync = ref.watch(medicationsProvider); // Просто подписка!
    return medicationsAsync.when(data: ..., loading: ..., error: ...);
  }
}
```

### Ошибка 4: Не разделять локальное и глобальное состояние

```dart
// ПЛОХО: переключатель вход/регистрация в глобальном провайдере
final isLoginProvider = StateProvider<bool>((ref) => true);  // Зачем?!

// ХОРОШО: переключатель -- это локальное состояние экрана
class _AuthScreenState extends ConsumerState<AuthScreen> {
  bool _isLogin = true;  // Нужен только на этом экране
}
```

### Ошибка 5: Множество источников правды

```dart
// ПЛОХО: два независимых списка лекарств
class Screen1 extends StatefulWidget {
  List<Medication> medications = [];  // Свой список
}

class Screen2 extends StatefulWidget {
  List<Medication> medications = [];  // Свой список (может отличаться!)
}

// ХОРОШО: один провайдер -- один источник правды
// Оба экрана берут данные из medicationsProvider
```

---

## Практика

### Задание 1: Определите тип состояния

Для каждого элемента определите: это **локальное** (setState) или **глобальное**
(shared/provider) состояние?

1. Текущий пользователь (email, id)
2. Видимость пароля на экране входа (показать/скрыть символы)
3. Список лекарств пользователя
4. Текущая вкладка в BottomNavigationBar
5. Статус сетевого подключения (online/offline)
6. Текст в поле поиска лекарств
7. Результаты поиска лекарств
8. Анимация раскрытия карточки лекарства

<details>
<summary>Ответы</summary>

1. **Глобальное** -- нужно на многих экранах
2. **Локальное** -- нужно только на экране входа
3. **Глобальное** -- используется на нескольких экранах
4. **Локальное** (спорно -- но обычно достаточно setState)
5. **Глобальное** -- влияет на всё приложение
6. **Локальное** -- нужно только в виджете поиска
7. **Зависит**: если поиск только на одном экране -- локальное. Если результаты нужны на разных экранах -- глобальное
8. **Локальное** -- нужно только виджету карточки

</details>

### Задание 2: Найдите prop drilling

Посмотрите на этот код и определите, где происходит prop drilling.
Как бы вы его устранили?

```dart
class App extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final theme = ThemeData.light();
    final user = User(name: 'Игорь', id: 1);

    return MaterialApp(
      theme: theme,
      home: HomePage(user: user, apiUrl: 'https://api.example.com'),
    );
  }
}

class HomePage extends StatelessWidget {
  final User user;
  final String apiUrl;

  const HomePage({required this.user, required this.apiUrl});

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Header(user: user),
        MedicationList(apiUrl: apiUrl, userId: user.id),
      ],
    );
  }
}

class Header extends StatelessWidget {
  final User user;
  const Header({required this.user});

  @override
  Widget build(BuildContext context) {
    return Text('Привет, ${user.name}!');
  }
}

class MedicationList extends StatelessWidget {
  final String apiUrl;
  final int userId;

  const MedicationList({required this.apiUrl, required this.userId});
  // ...
}
```

<details>
<summary>Подсказка</summary>

`user` передаётся через `HomePage`, хотя `HomePage` сам его не использует
для собственной логики -- он просто передаёт в `Header`. `apiUrl` тоже
"проталкивается" через `HomePage` в `MedicationList`.

С Riverpod оба этих значения были бы провайдерами, и каждый виджет обращался
бы к ним напрямую через `ref.watch()`.

</details>

### Задание 3: Определите проблемы

Посмотрите на код и перечислите все проблемы, связанные с управлением состоянием:

```dart
class IntakeScreen extends StatefulWidget {
  @override
  State<IntakeScreen> createState() => _IntakeScreenState();
}

class _IntakeScreenState extends State<IntakeScreen> {
  List<TodayIntake> intakes = [];
  bool isLoading = true;

  @override
  void initState() {
    super.initState();
    _load();
  }

  void _load() async {
    final prefs = await SharedPreferences.getInstance();
    final token = prefs.getString('token');
    final response = await Dio().get(
      'http://localhost:8000/api/v1/intakes/today',
      options: Options(headers: {'Authorization': 'Bearer $token'}),
    );
    setState(() {
      intakes = (response.data as List)
          .map((j) => TodayIntake.fromJson(j))
          .toList();
      isLoading = false;
    });
  }

  void _markTaken(int scheduleId) async {
    await Dio().post(
      'http://localhost:8000/api/v1/intakes',
      data: {'schedule_id': scheduleId, 'status': 'taken'},
      options: Options(headers: {
        'Authorization': 'Bearer ${await _getToken()}'
      }),
    );
    _load();  // Перезагружаем всё
  }

  Future<String?> _getToken() async {
    final prefs = await SharedPreferences.getInstance();
    return prefs.getString('token');
  }

  @override
  Widget build(BuildContext context) {
    // ... отображение
  }
}
```

<details>
<summary>Ответы</summary>

1. **HTTP логика в виджете** -- нарушение разделения ответственности
2. **Хардкод URL** -- "http://localhost:8000" жёстко прописан
3. **Дублирование чтения токена** -- _load() и _markTaken() оба читают токен
4. **Нет обработки ошибок** -- что если запрос упадёт?
5. **Нет состояния загрузки при отметке** -- пользователь может нажать дважды
6. **Перезагрузка всех данных** -- после отметки одного приёма загружаем весь список
7. **Создание нового Dio() каждый раз** -- нет единого HTTP клиента
8. **setState после async** -- виджет может быть размонтирован

</details>

### Задание 4: Спроектируйте состояние

Вы добавляете новую функцию в IsterApp: **экран истории приёмов**. Пользователь
может выбрать период (неделя/месяц/всё время) и увидеть свою статистику.

Подумайте:
1. Какие данные составляют состояние этого экрана?
2. Какие из них локальные, какие глобальные?
3. Какие провайдеры вы бы создали?

<details>
<summary>Возможный ответ</summary>

Состояние:
- `selectedPeriod` -- выбранный период (неделя/месяц/всё) -- **локальное** (или StateProvider)
- `historyIntakes` -- список приёмов за период -- **глобальное** (FutureProvider.family)
- `statistics` -- процент принятых, пропущенных -- **глобальное** (вычисляемое из historyIntakes)

Провайдеры:
```dart
final selectedPeriodProvider = StateProvider<Period>((ref) => Period.week);

final historyProvider = FutureProvider.autoDispose.family<List<Intake>, Period>(
  (ref, period) async {
    final api = ref.read(apiServiceProvider);
    return api.getIntakeHistory(period: period);
  },
);

final statsProvider = Provider.autoDispose<IntakeStats>((ref) {
  final period = ref.watch(selectedPeriodProvider);
  final history = ref.watch(historyProvider(period));
  return history.when(
    data: (intakes) => IntakeStats.calculate(intakes),
    loading: () => IntakeStats.empty(),
    error: (_, __) => IntakeStats.empty(),
  );
});
```

</details>

---

## Что дальше

В этом файле мы разобрались с **проблемой** -- зачем вообще нужно управление
состоянием. Мы увидели, что:

- Состояние -- это данные, которые меняются и влияют на UI
- `setState` подходит только для локального состояния
- Prop drilling -- это передача данных через промежуточные виджеты
- Лишние перестроения замедляют приложение
- Riverpod решает все эти проблемы

В следующем файле мы перейдём к практике и подробно разберём **Riverpod --
введение**: как установить, как создать первый провайдер, что такое
`ref.watch()`, `ref.read()` и `ref.listen()`.

**Следующий файл**: `02-riverpod-intro.md` -- Riverpod: введение
