# Dart -- основы языка

## Что вы узнаете

- Что такое Dart и почему Google создал его специально для Flutter
- Как установить Dart и запустить первую программу (DartPad, dart run)
- Переменные: var, final, const, dynamic -- в чём разница
- Типы данных: int, double, String, bool, List, Map, Set
- Null Safety -- революция Dart 2.12+, которая уничтожает целый класс ошибок
- Функции: позиционные, именованные, опциональные параметры
- Стрелочные функции (=>) -- компактная запись
- Условия, циклы, строковая интерполяция
- Коллекции и их мощные методы: where, map, fold, any, every
- Spread оператор, Enum, Typedef -- инструменты профессионала
- Как базовые конструкции Dart используются в реальном коде IsterApp

---

## Простыми словами

### Аналогия: языки программирования -- как иностранные языки

Представьте, что вы решили переехать в другую страну. Вам нужно выучить
местный язык. У каждого языка свои правила грамматики, свой словарный запас,
свои идиомы. Но если вы уже знаете один иностранный язык -- второй учить
намного легче, потому что базовые концепции похожи.

Dart -- это как "эсперанто" мира программирования. Google собрал лучшие идеи
из Java, JavaScript, C# и Kotlin, убрал лишнее и создал язык, который:

- Легко читается (как Java/C#)
- Быстро компилируется (как Go)
- Поддерживает null safety (как Kotlin)
- Отлично подходит для UI (как JSX, но строже)

```
  Другие языки           Dart
  +-----------+         +-----------+
  | Java      | ------> | Строгая   |
  | C#        |         | типизация |
  +-----------+         +-----------+
  | Kotlin    | ------> | Null      |
  |           |         | Safety    |
  +-----------+         +-----------+
  | JavaScript| ------> | Async/    |
  | TypeScript|         | Await     |
  +-----------+         +-----------+
  | C++       | ------> | AOT       |
  |           |         | компиляция|
  +-----------+         +-----------+
```

Dart -- "родной" язык Flutter. Они разрабатывались вместе, поэтому
идеально подходят друг другу. Как рука и перчатка.

---

## Что такое Dart

**Dart** -- язык программирования, созданный Google в 2011 году.
Изначально задуман как замена JavaScript, но по-настоящему "выстрелил"
в 2018 году вместе с Flutter.

### Ключевые особенности Dart

| Особенность              | Что это значит                                    |
|--------------------------|---------------------------------------------------|
| Строгая типизация        | Компилятор проверяет типы и ловит ошибки до запуска|
| Null Safety              | Защита от null на уровне языка                    |
| AOT + JIT компиляция     | Быстрый запуск + мгновенный Hot Reload            |
| Однопоточность + Isolates| Простая async-модель + настоящая параллельность    |
| Объектно-ориентированный | Классы, наследование, миксины                     |
| Кроссплатформенный       | Один код для Android, iOS, Web, Desktop           |

### Два режима компиляции

```
  Разработка (Development)           Продакшен (Release)
  +------------------------+        +------------------------+
  | JIT (Just-In-Time)     |        | AOT (Ahead-Of-Time)    |
  |                        |        |                        |
  | Код компилируется      |        | Код компилируется      |
  | "на лету" во время     |        | ЗАРАНЕЕ в машинный     |
  | выполнения             |        | код                    |
  |                        |        |                        |
  | + Hot Reload работает  |        | + Максимальная         |
  | + Быстрая итерация     |        |   производительность   |
  | - Медленнее в рантайме |        | - Нет Hot Reload       |
  +------------------------+        +------------------------+
```

JIT -- это как переводчик-синхронист (переводит на ходу).
AOT -- это как заранее переведённая книга (читается быстрее).

---

## Установка и запуск

### Способ 1: DartPad (онлайн, без установки)

Самый простой способ попробовать Dart -- открыть https://dartpad.dev/
в браузере. Никакой установки не требуется.

### Способ 2: Через Flutter SDK

Если вы установили Flutter, Dart уже входит в комплект:

```bash
# Проверить версию Dart
dart --version

# Создать проект
dart create my_project

# Запустить файл
dart run bin/my_project.dart
```

### Способ 3: Отдельная установка Dart SDK

```bash
# Windows (через Chocolatey)
choco install dart-sdk

# macOS (через Homebrew)
brew tap dart-lang/dart
brew install dart
```

### Первая программа

```dart
// Файл: hello.dart

// main() -- точка входа в любую Dart-программу.
// Без неё программа не запустится.
void main() {
  print('Привет, Dart!');       // Вывод в консоль
  print('Я учу Dart для Flutter!');
}
```

```bash
# Запуск
dart run hello.dart
# Вывод:
# Привет, Dart!
# Я учу Dart для Flutter!
```

---

## Переменные: var, final, const, dynamic

Переменная -- это именованная "коробка" для хранения данных.

### var -- пусть компилятор сам определит тип

```dart
void main() {
  var name = 'Витамин D';     // Dart понимает: это String
  var dosage = 1000;           // Dart понимает: это int
  var isActive = true;         // Dart понимает: это bool

  name = 'Омега-3';           // OK -- можно менять значение
  // name = 42;               // ОШИБКА! Тип уже определён как String
}
```

### Явное указание типа

```dart
void main() {
  String name = 'Витамин D';  // Явно указали: это строка
  int dosage = 1000;           // Явно указали: это целое число
  double price = 499.99;      // Явно указали: это дробное число
  bool isActive = true;        // Явно указали: это логическое значение
}
```

### final -- присвоить можно только один раз

```dart
void main() {
  final name = 'IsterApp';    // Значение задаётся при выполнении
  // name = 'Other';          // ОШИБКА! final нельзя перезаписать

  final now = DateTime.now();  // OK -- значение вычисляется в рантайме
}
```

### const -- константа времени компиляции

```dart
void main() {
  const pi = 3.14159;         // Значение известно ДО запуска
  const appName = 'IsterApp';

  // const now = DateTime.now(); // ОШИБКА! DateTime.now() нельзя
  //                              // вычислить при компиляции
}
```

### dynamic -- отключить проверку типов

```dart
void main() {
  dynamic anything = 'строка';
  anything = 42;               // OK -- dynamic принимает любой тип
  anything = true;             // OK
  anything = [1, 2, 3];       // OK

  // Используйте dynamic ТОЛЬКО когда это действительно необходимо.
  // Вы теряете все преимущества типизации.
}
```

### Сравнение: когда что использовать

```
  +----------+------------------+-------------------+------------------+
  |          | Можно менять     | Тип известен      | Когда            |
  |          | значение?        | при компиляции?   | использовать     |
  +----------+------------------+-------------------+------------------+
  | var      | Да               | Определяется      | Обычные          |
  |          |                  | автоматически     | переменные       |
  +----------+------------------+-------------------+------------------+
  | final    | Нет (один раз)   | Можно в рантайме  | Неизменяемые     |
  |          |                  |                   | значения         |
  +----------+------------------+-------------------+------------------+
  | const    | Нет              | Обязательно при   | Настоящие        |
  |          |                  | компиляции        | константы        |
  +----------+------------------+-------------------+------------------+
  | dynamic  | Да               | Нет проверки      | Крайний случай   |
  |          |                  | типов             | (JSON, interop)  |
  +----------+------------------+-------------------+------------------+
```

---

## Типы данных

### Числа: int и double

```dart
void main() {
  int count = 10;              // Целое число
  int negative = -5;
  int hex = 0xFF;              // Шестнадцатеричное (255)

  double price = 499.99;      // Дробное число
  double scientific = 1.5e3;  // 1500.0

  // Автоматическое преобразование
  num anything = 42;           // num -- родитель int и double
  anything = 3.14;             // OK

  // Полезные методы
  print(42.isEven);            // true -- чётное?
  print(42.isOdd);             // false -- нечётное?
  print(3.14.round());         // 3 -- округление
  print(3.14.ceil());          // 4 -- округление вверх
  print(3.14.floor());         // 3 -- округление вниз
  print(42.toString());        // '42' -- в строку
}
```

### Строки: String

```dart
void main() {
  // Одинарные или двойные кавычки -- без разницы
  String single = 'Привет';
  String double_ = "Привет";

  // Многострочные строки
  String multiline = '''
    Это многострочная
    строка в Dart
  ''';

  // Строковая интерполяция -- ВАЖНЕЙШАЯ фича Dart
  var name = 'Витамин D';
  var dosage = 1000;

  // Простая переменная -- $variable
  print('Препарат: $name');

  // Выражение -- ${expression}
  print('Дозировка: ${dosage}МЕ');
  print('Двойная доза: ${dosage * 2}МЕ');
  print('Длина имени: ${name.length} символов');

  // Полезные методы строк
  print('HELLO'.toLowerCase());       // 'hello'
  print('hello'.toUpperCase());       // 'HELLO'
  print('  hello  '.trim());          // 'hello'
  print('hello'.contains('ell'));     // true
  print('hello world'.split(' '));    // ['hello', 'world']
  print('hello'.startsWith('hel'));   // true
  print('hello'.replaceAll('l', 'r')); // 'herro'
  print('hello'.substring(1, 3));     // 'el'
  print('hello'.padLeft(10, '*'));    // '*****hello'
}
```

### Логический тип: bool

```dart
void main() {
  bool isActive = true;
  bool isExpired = false;

  // Логические операции
  print(!isActive);                 // false (НЕ)
  print(isActive && isExpired);     // false (И)
  print(isActive || isExpired);     // true  (ИЛИ)
}
```

---

## Null Safety -- революция Dart 2.12+

### Проблема "миллиарда долларов"

До Null Safety любая переменная могла быть null. Это приводило к
ошибкам в рантайме, которые было трудно отловить:

```
  БЕЗ Null Safety (старый Dart):

  String name = null;       // Компилятор молчит
  print(name.length);       // БАМ! NullPointerException в рантайме
```

### Решение: типы бывают nullable и non-nullable

```dart
void main() {
  // Non-nullable -- НЕ МОЖЕТ быть null (по умолчанию)
  String name = 'Витамин D';
  // name = null;            // ОШИБКА КОМПИЛЯЦИИ!

  // Nullable -- МОЖЕТ быть null (ставим ? после типа)
  String? dosage = '1000 МЕ';
  dosage = null;              // OK -- мы явно разрешили null
}
```

### Оператор ! (bang) -- "я гарантирую, что не null"

```dart
void main() {
  String? maybeName = getName(); // Может вернуть null

  // print(maybeName.length);   // ОШИБКА! maybeName может быть null

  // Вариант 1: проверка на null
  if (maybeName != null) {
    print(maybeName.length);    // OK -- Dart знает, что здесь не null
  }

  // Вариант 2: оператор ! -- "я уверен, что не null"
  print(maybeName!.length);     // Если null -- будет исключение!
  // Используйте ! ТОЛЬКО когда на 100% уверены
}
```

### Оператор ?? -- значение по умолчанию

```dart
void main() {
  String? dosage = null;

  // Если dosage == null, используем 'Не указано'
  String displayDosage = dosage ?? 'Не указано';
  print(displayDosage); // 'Не указано'
}
```

### Оператор ?. -- безопасный вызов

```dart
void main() {
  String? name = null;

  // Вместо ошибки -- просто вернёт null
  int? length = name?.length;
  print(length); // null (без ошибки!)

  // Можно комбинировать с ??
  int safeLength = name?.length ?? 0;
  print(safeLength); // 0
}
```

### late -- отложенная инициализация

```dart
class MedicationScreen {
  // late говорит: "Я инициализирую позже, до первого использования"
  late final TextEditingController _nameController;

  void initState() {
    _nameController = TextEditingController();
  }
}
```

### required -- обязательный именованный параметр

```dart
// Без required -- параметр необязательный
void greet({String? name}) {
  print('Привет, ${name ?? "незнакомец"}!');
}

// С required -- параметр обязательный
void createMedication({required String name, required String type}) {
  print('Создаю: $name ($type)');
}

void main() {
  greet();                          // OK: "Привет, незнакомец!"
  greet(name: 'Игорь');            // OK: "Привет, Игорь!"

  // createMedication();            // ОШИБКА! name и type обязательны
  createMedication(name: 'Витамин D', type: 'vitamin'); // OK
}
```

---

## Функции

### Базовый синтаксис

```dart
// ТипВозврата имяФункции(параметры) { тело }
int add(int a, int b) {
  return a + b;
}

// void -- функция ничего не возвращает
void sayHello(String name) {
  print('Привет, $name!');
}

void main() {
  var result = add(2, 3);    // 5
  sayHello('Dart');           // Привет, Dart!
}
```

### Позиционные параметры

```dart
// Обязательные позиционные -- передаются по порядку
String formatMedication(String name, String dosage) {
  return '$name ($dosage)';
}

// Опциональные позиционные -- в квадратных скобках
String greet(String name, [String? title]) {
  if (title != null) {
    return 'Здравствуйте, $title $name!';
  }
  return 'Привет, $name!';
}

void main() {
  print(formatMedication('Витамин D', '1000 МЕ'));
  print(greet('Игорь'));               // Привет, Игорь!
  print(greet('Игорь', 'доктор'));     // Здравствуйте, доктор Игорь!
}
```

### Именованные параметры

```dart
// Именованные параметры -- в фигурных скобках
// Порядок не важен, но нужно указывать имя при вызове
void createMedication({
  required String name,       // required -- обязательный
  required String type,
  String? dosage,             // nullable -- необязательный
  String? notes,
  bool isActive = true,       // значение по умолчанию
}) {
  print('Создаю $name ($type), дозировка: ${dosage ?? "не указана"}');
}

void main() {
  createMedication(
    name: 'Витамин D',
    type: 'vitamin',
    dosage: '1000 МЕ',
    // notes не передаём -- он необязательный
    // isActive не передаём -- по умолчанию true
  );
}
```

### Стрелочные функции (=>)

```dart
// Если функция содержит только одно выражение --
// можно использовать стрелочную запись

// Обычная запись
int add(int a, int b) {
  return a + b;
}

// Стрелочная запись (эквивалент)
int addArrow(int a, int b) => a + b;

// Ещё примеры
bool isAdult(int age) => age >= 18;
String greet(String name) => 'Привет, $name!';
void logMessage(String msg) => print('[LOG] $msg');

void main() {
  print(addArrow(2, 3));       // 5
  print(isAdult(20));          // true
  print(greet('Dart'));        // Привет, Dart!
}
```

### Функции как объекты первого класса

```dart
void main() {
  // Функцию можно сохранить в переменную
  var multiply = (int a, int b) => a * b;
  print(multiply(3, 4));  // 12

  // Функцию можно передать как аргумент
  var numbers = [1, 2, 3, 4, 5];
  var doubled = numbers.map((n) => n * 2);
  print(doubled.toList()); // [2, 4, 6, 8, 10]
}
```

---

## Условия и циклы

### if / else if / else

```dart
void main() {
  var status = 'taken';

  if (status == 'taken') {
    print('Лекарство принято');
  } else if (status == 'skipped') {
    print('Лекарство пропущено');
  } else {
    print('Статус неизвестен');
  }

  // Тернарный оператор -- для простых условий
  var message = status == 'taken' ? 'Принято' : 'Не принято';
  print(message);
}
```

### switch / case

```dart
void main() {
  var medicationType = 'vitamin';

  switch (medicationType) {
    case 'medicine':
      print('Лекарство');
      break;
    case 'supplement':
      print('БАД');
      break;
    case 'vitamin':
      print('Витамин');
      break;
    default:
      print('Неизвестный тип');
  }
}
```

### Циклы

```dart
void main() {
  // for -- классический
  for (var i = 0; i < 5; i++) {
    print('Итерация $i');
  }

  // for-in -- перебор коллекции
  var medications = ['Витамин D', 'Омега-3', 'Магний'];
  for (var med in medications) {
    print('Препарат: $med');
  }

  // while
  var count = 3;
  while (count > 0) {
    print('Осталось: $count');
    count--;
  }

  // do-while -- выполнится хотя бы 1 раз
  var attempts = 0;
  do {
    print('Попытка ${attempts + 1}');
    attempts++;
  } while (attempts < 3);

  // forEach -- функциональный стиль
  medications.forEach((med) => print('-> $med'));
}
```

---

## Коллекции: List, Map, Set

### List -- упорядоченный список (массив)

```dart
void main() {
  // Создание
  var medications = <String>['Витамин D', 'Омега-3', 'Магний'];
  List<int> doses = [1000, 500, 400];

  // Доступ по индексу (с 0)
  print(medications[0]);       // 'Витамин D'
  print(medications.first);    // 'Витамин D'
  print(medications.last);     // 'Магний'
  print(medications.length);   // 3

  // Добавление и удаление
  medications.add('Цинк');
  medications.insert(1, 'Железо');        // На позицию 1
  medications.remove('Омега-3');          // По значению
  medications.removeAt(0);               // По индексу

  // Проверки
  print(medications.contains('Магний')); // true
  print(medications.isEmpty);            // false
  print(medications.isNotEmpty);         // true

  // Неизменяемый список
  final fixed = List.unmodifiable(['a', 'b', 'c']);
  // fixed.add('d');  // ОШИБКА в рантайме!
}
```

### Map -- словарь (ключ-значение)

```dart
void main() {
  // Создание
  var medication = <String, dynamic>{
    'name': 'Витамин D',
    'dosage': '1000 МЕ',
    'isActive': true,
  };

  // Доступ
  print(medication['name']);      // 'Витамин D'
  print(medication['price']);     // null (ключа нет)

  // Добавление и изменение
  medication['price'] = 499.99;
  medication['name'] = 'Витамин D3';

  // Удаление
  medication.remove('price');

  // Перебор
  medication.forEach((key, value) {
    print('$key: $value');
  });

  // Полезные свойства
  print(medication.keys);         // (name, dosage, isActive)
  print(medication.values);       // (Витамин D3, 1000 МЕ, true)
  print(medication.containsKey('name')); // true
}
```

### Set -- множество (уникальные элементы)

```dart
void main() {
  // Set не содержит дубликатов
  var daysOfWeek = <int>{0, 1, 2, 3, 4, 5, 6};

  // Попытка добавить дубликат -- просто проигнорируется
  daysOfWeek.add(0); // Ничего не произойдёт, 0 уже есть

  // Операции над множествами
  var weekdays = {0, 1, 2, 3, 4};
  var weekend = {5, 6};

  print(weekdays.union(weekend));           // {0, 1, 2, 3, 4, 5, 6}
  print(weekdays.intersection({3, 4, 5})); // {3, 4}
  print(weekdays.difference({3, 4, 5}));   // {0, 1, 2}
}
```

### Мощные методы коллекций

```dart
void main() {
  var doses = [1000, 500, 400, 2000, 250];

  // where -- фильтрация (аналог filter в JS)
  var large = doses.where((d) => d >= 500);
  print(large.toList()); // [1000, 500, 2000]

  // map -- преобразование каждого элемента
  var labels = doses.map((d) => '${d}МЕ');
  print(labels.toList()); // ['1000МЕ', '500МЕ', '400МЕ', '2000МЕ', '250МЕ']

  // fold -- свёртка (аккумулирование)
  var total = doses.fold(0, (sum, d) => sum + d);
  print(total); // 4150

  // reduce -- похоже на fold, но без начального значения
  var max = doses.reduce((a, b) => a > b ? a : b);
  print(max); // 2000

  // any -- хотя бы один удовлетворяет условию?
  print(doses.any((d) => d > 1500)); // true

  // every -- все удовлетворяют условию?
  print(doses.every((d) => d > 0));  // true

  // sort -- сортировка (изменяет список!)
  doses.sort();
  print(doses); // [250, 400, 500, 1000, 2000]

  // firstWhere -- первый элемент по условию
  var first500plus = doses.firstWhere((d) => d >= 500);
  print(first500plus); // 500
}
```

---

## Spread оператор (...)

```dart
void main() {
  var vitamins = ['Витамин D', 'Витамин C'];
  var supplements = ['Омега-3', 'Магний'];

  // Spread -- "развернуть" список в другой список
  var all = [...vitamins, ...supplements];
  print(all); // ['Витамин D', 'Витамин C', 'Омега-3', 'Магний']

  // Spread с условием (if)
  var showArchived = false;
  var archived = ['Старый препарат'];

  var medications = [
    ...vitamins,
    ...supplements,
    if (showArchived) ...archived, // Добавится только если showArchived == true
  ];
  print(medications); // ['Витамин D', 'Витамин C', 'Омега-3', 'Магний']

  // Null-aware spread (...?)
  List<String>? maybeList = null;
  var safe = [...vitamins, ...?maybeList]; // Не упадёт, если null
  print(safe); // ['Витамин D', 'Витамин C']
}
```

---

## Enum -- перечисления

```dart
// Простой enum
enum MedicationType {
  medicine,
  supplement,
  vitamin,
}

// Enhanced enum (Dart 2.17+) -- с полями и методами!
enum IntakeStatus {
  pending('Ожидает'),
  taken('Принято'),
  skipped('Пропущено'),
  missed('Пропущено');

  // Поле
  final String displayName;

  // Конструктор
  const IntakeStatus(this.displayName);

  // Метод
  bool get isCompleted => this == taken || this == skipped;
}

void main() {
  var type = MedicationType.vitamin;
  print(type.name);        // 'vitamin'
  print(type.index);       // 2

  // Перебор всех значений
  for (var t in MedicationType.values) {
    print(t.name);
  }

  // Enhanced enum
  var status = IntakeStatus.taken;
  print(status.displayName);  // 'Принято'
  print(status.isCompleted);  // true
}
```

---

## Typedef и Function Types

```dart
// Typedef задаёт псевдоним для типа функции
typedef IntakeCallback = Future<void> Function(int scheduleId, IntakeStatus status);

// Использование
void setupCallbacks(IntakeCallback onIntake) {
  // onIntake -- функция определённой сигнатуры
}

// Можно использовать и для других типов
typedef JsonMap = Map<String, dynamic>;

JsonMap toJson(String name, int dosage) {
  return {'name': name, 'dosage': dosage};
}

// Inline Function Types (без typedef)
void processItems(List<String> items, bool Function(String) filter) {
  for (var item in items) {
    if (filter(item)) {
      print('Подходит: $item');
    }
  }
}

void main() {
  processItems(
    ['Витамин D', 'Омега-3', 'Магний'],
    (item) => item.startsWith('В'),    // Фильтр: начинается с 'В'
  );
  // Вывод: Подходит: Витамин D
}
```

---

## Пример из IsterApp

Давайте посмотрим, как базовые конструкции Dart используются в реальном коде
мобильного приложения IsterApp.

### Модель Medication -- все основы Dart в одном файле

Файл: `mobile/lib/models/medication.dart`

```dart
// ===== Enum с геттером -- Enhanced Enum =====
// Каждый тип препарата имеет человекочитаемое название
enum MedicationType {
  medicine,
  supplement,
  vitamin;

  // Геттер displayName -- стрелочная функция в switch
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

// ===== Класс с final-полями, именованными параметрами, Null Safety =====
class Medication {
  final int id;                  // final -- нельзя изменить после создания
  final String name;             // required String -- обязательно, не null
  final MedicationType type;     // enum в качестве типа
  final String? dosage;          // String? -- может быть null
  final String? notes;           // String? -- может быть null
  final bool isActive;
  final DateTime createdAt;

  // ===== Именованные параметры с required и значениями по умолчанию =====
  const Medication({
    required this.id,            // required -- обязательный
    required this.name,
    required this.type,
    this.dosage,                 // Без required -- необязательный (null)
    this.notes,
    required this.isActive,
    required this.createdAt,
  });

  // ===== Фабричный конструктор -- fromJson =====
  // Преобразует Map<String, dynamic> (JSON) в объект Medication
  factory Medication.fromJson(Map<String, dynamic> json) {
    return Medication(
      id: json['id'] as int,                 // Приведение типов (as)
      name: json['name'] as String,
      type: MedicationType.values.firstWhere( // firstWhere на enum
        (t) => t.name == json['type'],        // Стрелочная функция
        orElse: () => MedicationType.medicine, // Значение по умолчанию
      ),
      dosage: json['dosage'] as String?,      // Nullable приведение
      notes: json['notes'] as String?,
      isActive: json['is_active'] as bool,
      createdAt: DateTime.parse(json['created_at'] as String),
    );
  }

  // ===== Метод toJson -- Map литерал с условным добавлением =====
  Map<String, dynamic> toJson() {
    return {
      'name': name,
      'type': type.name,        // .name даёт строковое представление enum
      'dosage': dosage,
      'notes': notes,
    };
  }
}

// ===== Отдельный класс для создания -- без id и createdAt =====
class MedicationCreate {
  final String name;
  final MedicationType type;
  final String? dosage;
  final String? notes;

  const MedicationCreate({
    required this.name,
    required this.type,
    this.dosage,
    this.notes,
  });

  Map<String, dynamic> toJson() {
    return {
      'name': name,
      'type': type.name,
      // Условное добавление в Map -- элегантная фича Dart!
      // Ключ добавляется только если значение не null
      if (dosage != null) 'dosage': dosage,
      if (notes != null) 'notes': notes,
    };
  }
}
```

### Строковая интерполяция в экранах

```dart
// Из dashboard_screen.dart -- строковая интерполяция
Text('Ошибка: $error'),

// Из medications_screen.dart -- интерполяция в контексте диалога
Text('${medication.name} будет удалён'),
```

### Коллекции в Schedule

```dart
// Из models/schedule.dart
// List<int> -- список дней недели, метод map для вывода
String get daysDisplayText {
  if (daysOfWeek.length == 7) return 'Каждый день';

  const dayNames = ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс'];
  return daysOfWeek.map((d) => dayNames[d]).join(', ');
  //                  ^                       ^
  //                  map: число -> название   join: ['Пн','Ср'] -> 'Пн, Ср'
}
```

### Список лекарств -- map и toList

```dart
// Из api_service.dart
// Преобразование JSON-списка в List<Medication>
Future<List<Medication>> getMedications({bool? isActive}) async {
  final response = await _dio.get('/medications', queryParameters: {
    if (isActive != null) 'is_active': isActive,  // Условный параметр
  });
  final data = response.data['data'] as List;     // as List -- приведение
  return data.map((e) => Medication.fromJson(e)).toList();
  //         ^      ^                             ^
  //         map    стрелочная функция             toList: Iterable -> List
}
```

---

## Частые ошибки

### Ошибка 1: Путать final и const

```dart
// НЕПРАВИЛЬНО: const для значений, вычисляемых в рантайме
// const now = DateTime.now(); // ОШИБКА КОМПИЛЯЦИИ!

// ПРАВИЛЬНО: final для рантайм-значений
final now = DateTime.now();

// ПРАВИЛЬНО: const для значений, известных при компиляции
const pi = 3.14159;
const appName = 'IsterApp';
```

### Ошибка 2: Забывать про Null Safety

```dart
// НЕПРАВИЛЬНО: использовать ! без проверки
String? name = getName();
print(name!.length);  // Может упасть с исключением!

// ПРАВИЛЬНО: проверять или использовать ??
print(name?.length ?? 0);
// или
if (name != null) {
  print(name.length);
}
```

### Ошибка 3: Изменять список во время итерации

```dart
var items = [1, 2, 3, 4, 5];

// НЕПРАВИЛЬНО -- ConcurrentModificationError
// for (var item in items) {
//   if (item > 3) items.remove(item);
// }

// ПРАВИЛЬНО -- создаём новый список
items = items.where((item) => item <= 3).toList();
```

### Ошибка 4: Не использовать строковую интерполяцию

```dart
var name = 'Витамин D';
var dosage = 1000;

// ПЛОХО -- конкатенация
var label = 'Препарат: ' + name + ' (' + dosage.toString() + ' МЕ)';

// ХОРОШО -- интерполяция
var label2 = 'Препарат: $name ($dosage МЕ)';
```

### Ошибка 5: Использовать dynamic вместо нормальных типов

```dart
// ПЛОХО -- теряем всю пользу типизации
dynamic name = 'Витамин D';
dynamic dosage = 1000;

// ХОРОШО -- компилятор помогает находить ошибки
String name2 = 'Витамин D';
int dosage2 = 1000;
```

---

## Практика

### Задание 1: Переменные и типы

Создайте переменные для хранения информации о лекарстве:
- Название (String, обязательное)
- Тип (enum MedicationType)
- Дозировка (String?, может быть null)
- Активное ли (bool, по умолчанию true)
- Дата создания (DateTime)
- Список дней приёма (List<int>)

Выведите информацию в читаемом формате через строковую интерполяцию.

<details>
<summary>Решение</summary>

```dart
enum MedicationType { medicine, supplement, vitamin }

void main() {
  final name = 'Витамин D';
  final type = MedicationType.vitamin;
  final String? dosage = '1000 МЕ';
  final isActive = true;
  final createdAt = DateTime.now();
  final daysOfWeek = [0, 1, 2, 3, 4, 5, 6];

  const dayNames = ['Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб', 'Вс'];
  final daysText = daysOfWeek.length == 7
      ? 'Каждый день'
      : daysOfWeek.map((d) => dayNames[d]).join(', ');

  print('Препарат: $name');
  print('Тип: ${type.name}');
  print('Дозировка: ${dosage ?? "Не указана"}');
  print('Статус: ${isActive ? "Активен" : "Неактивен"}');
  print('Создан: ${createdAt.day}.${createdAt.month}.${createdAt.year}');
  print('Приём: $daysText');
}
```

</details>

### Задание 2: Коллекции и методы

Дан список препаратов с дозировками. Используйте методы коллекций для:
1. Найти все препараты с дозировкой > 500
2. Преобразовать в список строк "Название: ДозировкаМЕ"
3. Подсчитать суммарную дозировку
4. Проверить, есть ли препарат с дозировкой > 2000
5. Отсортировать по дозировке

<details>
<summary>Решение</summary>

```dart
void main() {
  var meds = [
    {'name': 'Витамин D', 'dosage': 1000},
    {'name': 'Омега-3', 'dosage': 500},
    {'name': 'Магний', 'dosage': 400},
    {'name': 'Витамин C', 'dosage': 2000},
    {'name': 'Цинк', 'dosage': 25},
  ];

  // 1. Фильтрация
  var large = meds.where((m) => (m['dosage'] as int) > 500);
  print('Дозировка > 500: ${large.map((m) => m['name']).toList()}');

  // 2. Преобразование в строки
  var labels = meds.map((m) => '${m['name']}: ${m['dosage']}МЕ');
  print('Метки: ${labels.toList()}');

  // 3. Суммарная дозировка
  var total = meds.fold<int>(0, (sum, m) => sum + (m['dosage'] as int));
  print('Всего: $total МЕ');

  // 4. Есть ли > 2000?
  var hasHuge = meds.any((m) => (m['dosage'] as int) > 2000);
  print('Есть > 2000: $hasHuge');

  // 5. Сортировка
  meds.sort((a, b) => (a['dosage'] as int).compareTo(b['dosage'] as int));
  print('Отсортировано: ${meds.map((m) => '${m['name']}(${m['dosage']})').toList()}');
}
```

</details>

### Задание 3: Null Safety

Напишите функцию `formatMedication`, которая принимает:
- `name` (String, обязательный)
- `dosage` (String?, необязательный)
- `notes` (String?, необязательный)

И возвращает отформатированную строку. Если dosage или notes равны null --
не включайте их в результат.

<details>
<summary>Решение</summary>

```dart
String formatMedication({
  required String name,
  String? dosage,
  String? notes,
}) {
  var parts = [name];
  if (dosage != null) parts.add('Дозировка: $dosage');
  if (notes != null) parts.add('Заметки: $notes');
  return parts.join(' | ');
}

void main() {
  print(formatMedication(name: 'Витамин D', dosage: '1000 МЕ'));
  // Витамин D | Дозировка: 1000 МЕ

  print(formatMedication(name: 'Магний'));
  // Магний

  print(formatMedication(
    name: 'Омега-3',
    dosage: '500 мг',
    notes: 'Принимать с едой',
  ));
  // Омега-3 | Дозировка: 500 мг | Заметки: Принимать с едой
}
```

</details>

### Задание 4: Enum и switch

Создайте enum `IntakeStatus` с вариантами: pending, taken, skipped, missed.
Добавьте:
- Геттер `displayName` с русскими названиями
- Геттер `emoji` с подходящим символом
- Метод `isCompleted` (true для taken и skipped)

<details>
<summary>Решение</summary>

```dart
enum IntakeStatus {
  pending,
  taken,
  skipped,
  missed;

  String get displayName {
    switch (this) {
      case IntakeStatus.pending:
        return 'Ожидает';
      case IntakeStatus.taken:
        return 'Принято';
      case IntakeStatus.skipped:
        return 'Пропущено';
      case IntakeStatus.missed:
        return 'Пропущено (авто)';
    }
  }

  String get emoji {
    switch (this) {
      case IntakeStatus.pending:
        return '[?]';
      case IntakeStatus.taken:
        return '[+]';
      case IntakeStatus.skipped:
        return '[-]';
      case IntakeStatus.missed:
        return '[!]';
    }
  }

  bool get isCompleted => this == taken || this == skipped;
}

void main() {
  for (var status in IntakeStatus.values) {
    print('${status.emoji} ${status.displayName} '
        '(завершён: ${status.isCompleted})');
  }
}
```

</details>

---

## Что дальше

Теперь вы знаете основы языка Dart: переменные, типы, функции, коллекции
и Null Safety. Это фундамент, на котором строится всё остальное. Следующий
важный шаг -- понять асинхронное программирование, без которого невозможно
работать с сетью, базами данных и файлами.

- [02 - Асинхронное программирование](./02-dart-async.md) -- Future, async/await,
  Stream и Event Loop
- [03 - ООП в Dart](./03-dart-oop.md) -- классы, наследование, миксины,
  generics, sealed classes
- [04 - Flutter: введение](./04-flutter-intro.md) -- как устроен Flutter
  и почему "всё -- виджет"
- [05 - Виджеты Flutter](./05-widgets.md) -- строительные блоки интерфейса
- [06 - Material Design 3](./06-material-design.md) -- система дизайна
  и оформление приложения

---

*Следующая тема: [Асинхронное программирование в Dart](./02-dart-async.md)*
