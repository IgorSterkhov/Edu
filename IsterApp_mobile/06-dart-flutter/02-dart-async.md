# Асинхронное программирование в Dart

## Что вы узнаете

- Почему асинхронность -- краеугольный камень мобильной разработки
- Как работает однопоточная модель Dart и Event Loop
- Future<T> -- обещание результата в будущем
- async/await -- элегантный синтаксис для асинхронного кода
- then(), catchError(), whenComplete() -- колбэк-стиль
- Обработка ошибок: try/catch в async-функциях
- Future.wait() -- параллельное выполнение нескольких операций
- Future.delayed() -- задержка выполнения
- Stream<T> -- поток данных (подписка на события)
- StreamController и StreamBuilder -- управление потоками
- async* и yield -- генераторы потоков
- Isolates -- настоящая многопоточность для тяжёлых вычислений
- Как асинхронность используется в IsterApp: загрузка данных, API-запросы

---

## Простыми словами

### Аналогия: заказ в кофейне

Представьте, что вы пришли в кофейню.

**Синхронный подход** (очередь стоит):
```
  ВЫ: "Мне латте"
  БАРИСТА: [готовит 5 минут...]
  ВЫ: [стоите и ждёте, ничего не делаете]
  БАРИСТА: "Ваш латте!"
  ВЫ: [теперь можете продолжить свои дела]
```

**Асинхронный подход** (как в реальной кофейне):
```
  ВЫ: "Мне латте"
  БАРИСТА: "Ваш номерок: 42. Ожидайте."
  ВЫ: [садитесь, читаете книгу, отвечаете на сообщения]
  БАРИСТА: "Номер 42! Ваш латте готов!"
  ВЫ: [забираете кофе]
```

В асинхронном подходе вы **не блокируетесь**. Вы получаете "обещание"
(Future), что результат будет готов позже, и продолжаете заниматься
другими делами.

```
  СИНХРОННЫЙ                    АСИНХРОННЫЙ
  +---+                         +---+
  | 1 | Запрос к API            | 1 | Запрос к API (отправили)
  +---+                         +---+
  | . | Ждём...                 | 2 | Рисуем анимацию загрузки
  | . | Ждём...                 | 3 | Обрабатываем нажатие кнопки
  | . | UI заморожен!           | 4 | Показываем другой экран
  +---+                         +---+
  | 2 | Получили ответ          | 5 | Получили ответ от API!
  +---+                         +---+
  | 3 | Показываем данные       | 6 | Показываем данные
  +---+                         +---+

  Пользователь злится!          Пользователь доволен!
```

### Почему это критично для мобильных приложений?

Мобильное приложение должно отрисовывать экран **60 раз в секунду**
(60 FPS). Если основной поток занят ожиданием ответа от сервера --
интерфейс "зависает". Кнопки не нажимаются, анимации останавливаются,
пользователь думает, что приложение сломалось.

---

## Однопоточность Dart и Event Loop

### Dart -- однопоточный?!

Да, Dart выполняет ваш код в **одном потоке**. Но это не значит, что он
медленный. Dart использует **Event Loop** -- бесконечный цикл, который
обрабатывает события по очереди.

```
  +----------------------------------------------------------+
  |                    Event Loop                             |
  |                                                          |
  |   Microtask Queue          Event Queue                   |
  |   +--+--+--+--+           +--+--+--+--+--+             |
  |   |  |  |  |  |           |  |  |  |  |  |             |
  |   +--+--+--+--+           +--+--+--+--+--+             |
  |        |                         |                       |
  |        v                         v                       |
  |   +-----------------------------------------+           |
  |   |     Обработчик событий                  |           |
  |   |                                         |           |
  |   |  1. Выполнить все microtasks             |           |
  |   |  2. Взять следующий event из очереди     |           |
  |   |  3. Выполнить его                        |           |
  |   |  4. Повторить с шага 1                   |           |
  |   +-----------------------------------------+           |
  |                                                          |
  +----------------------------------------------------------+
```

### Как это работает на практике

```
  main() запускается
       |
       v
  Event Loop начинает работу
       |
       +---> Обработать все microtasks (если есть)
       |
       +---> Взять следующее событие:
       |     - Нажатие кнопки? -> вызвать обработчик
       |     - Ответ от сервера? -> вызвать callback
       |     - Таймер сработал? -> вызвать функцию
       |     - Кадр анимации? -> перерисовать UI
       |
       +---> Снова проверить microtasks
       |
       +---> Следующее событие...
       |
       v
  (бесконечный цикл, пока приложение работает)
```

Ключевое правило: **никогда не блокируй Event Loop**. Любая длительная
операция должна быть асинхронной.

---

## Future<T> -- обещание результата

### Что такое Future

**Future** -- это объект, который представляет результат асинхронной
операции. Он "обещает", что когда-нибудь вернёт значение типа T
(или ошибку).

```
  Future<String> -- обещание, что будет String
  Future<int>    -- обещание, что будет int
  Future<void>   -- обещание, что операция завершится (без значения)
  Future<List<Medication>> -- обещание списка лекарств
```

### Состояния Future

```
  +------------------+
  | Future создан    |
  | (Uncompleted)    |
  +--------+---------+
           |
           | Операция выполняется...
           |
     +-----+------+
     |             |
     v             v
  +--------+   +--------+
  | Успех  |   | Ошибка |
  | (data) |   | (error)|
  +--------+   +--------+
```

Future может завершиться только **один раз** -- либо с данными, либо с ошибкой.

---

## async/await -- синтаксический сахар

### Базовый пример

```dart
// Без async/await -- сложно читать
Future<String> loadMedicationOld() {
  return http.get(Uri.parse('$baseUrl/medications'))
    .then((response) {
      if (response.statusCode == 200) {
        return response.body;
      } else {
        throw Exception('Ошибка загрузки');
      }
    });
}

// С async/await -- читается как синхронный код!
Future<String> loadMedication() async {
  final response = await http.get(Uri.parse('$baseUrl/medications'));
  //                     ^^^^^
  //    "Подожди результат, но не блокируй поток"

  if (response.statusCode == 200) {
    return response.body;
  } else {
    throw Exception('Ошибка загрузки');
  }
}
```

### Правила async/await

```dart
// 1. Функция с await ОБЯЗАНА быть помечена async
Future<void> fetchData() async {
  var data = await loadSomething(); // OK
}

// 2. async-функция ВСЕГДА возвращает Future
// Даже если вы возвращаете String, тип функции -- Future<String>
Future<String> getName() async {
  return 'Витамин D'; // Dart автоматически оборачивает в Future
}

// 3. await можно использовать ТОЛЬКО внутри async-функции
void main() async { // main тоже может быть async!
  var name = await getName();
  print(name); // 'Витамин D'
}
```

### Последовательное выполнение

```dart
Future<void> loadDashboard() async {
  print('Начинаем загрузку...');

  // Запросы выполняются ПОСЛЕДОВАТЕЛЬНО (один за другим)
  final user = await loadUser();          // 1. Загрузить пользователя
  print('Пользователь загружен');

  final medications = await loadMedications(); // 2. Загрузить лекарства
  print('Лекарства загружены');

  final intakes = await loadTodayIntakes();    // 3. Загрузить приёмы
  print('Приёмы загружены');

  print('Всё готово!');
}
```

```
  Время ----->
  |--- loadUser() ---|--- loadMedications() ---|--- loadIntakes() ---|
  0s                 1s                        2s                    3s

  Общее время: 3 секунды (сумма всех запросов)
```

---

## then(), catchError(), whenComplete()

Это альтернативный (колбэк) стиль работы с Future. Менее читаемый,
но иногда полезный.

```dart
void main() {
  // then -- что делать при успехе
  loadMedications()
    .then((medications) {
      print('Загружено ${medications.length} препаратов');
    })
    // catchError -- что делать при ошибке
    .catchError((error) {
      print('Ошибка: $error');
    })
    // whenComplete -- выполнится в любом случае (как finally)
    .whenComplete(() {
      print('Загрузка завершена');
    });
}
```

### Сравнение стилей

```dart
// Стиль 1: then/catchError (колбэки)
fetchUser()
  .then((user) => fetchMedications(user.id))
  .then((meds) => displayMedications(meds))
  .catchError((e) => showError(e));

// Стиль 2: async/await (рекомендуется!)
try {
  final user = await fetchUser();
  final meds = await fetchMedications(user.id);
  displayMedications(meds);
} catch (e) {
  showError(e);
}
```

Стиль async/await почти всегда предпочтительнее: он читается сверху вниз,
как обычный код.

---

## Обработка ошибок в async-функциях

### try/catch/finally

```dart
Future<void> login(String email, String password) async {
  try {
    // Пытаемся выполнить
    final response = await api.login(email, password);
    print('Успешный вход!');
  } on DioException catch (e) {
    // Ловим конкретный тип ошибки
    if (e.response?.statusCode == 401) {
      print('Неверный email или пароль');
    } else if (e.response?.statusCode == 500) {
      print('Ошибка сервера. Попробуйте позже');
    } else {
      print('Ошибка сети: ${e.message}');
    }
  } on FormatException catch (e) {
    // Ловим другой тип ошибки
    print('Ошибка формата данных: $e');
  } catch (e, stackTrace) {
    // Ловим все остальные ошибки
    print('Неизвестная ошибка: $e');
    print('Stack trace: $stackTrace');
  } finally {
    // Выполнится ВСЕГДА (и при успехе, и при ошибке)
    print('Запрос завершён');
  }
}
```

### Паттерн: загрузка с обработкой состояний

```dart
// Типичный паттерн из мобильных приложений
Future<void> loadData() async {
  setState(() => _isLoading = true);  // Показать индикатор

  try {
    final data = await api.getData();
    setState(() => _data = data);      // Показать данные
  } catch (e) {
    setState(() => _error = e.toString()); // Показать ошибку
  } finally {
    setState(() => _isLoading = false); // Скрыть индикатор
  }
}
```

---

## Future.wait() -- параллельное выполнение

### Проблема последовательных запросов

Если запросы **не зависят** друг от друга, зачем ждать каждый по очереди?

```dart
// МЕДЛЕННО: 3 секунды (последовательно)
Future<void> loadDashboardSlow() async {
  final user = await loadUser();          // 1 секунда
  final medications = await loadMedications(); // 1 секунда
  final intakes = await loadIntakes();         // 1 секунда
  // Итого: 3 секунды
}

// БЫСТРО: 1 секунда (параллельно)
Future<void> loadDashboardFast() async {
  final results = await Future.wait([
    loadUser(),          // Все три запроса
    loadMedications(),   // стартуют
    loadIntakes(),       // ОДНОВРЕМЕННО!
  ]);
  // Итого: ~1 секунда (время самого долгого запроса)

  final user = results[0] as User;
  final medications = results[1] as List<Medication>;
  final intakes = results[2] as List<TodayIntake>;
}
```

```
  Последовательно:
  |--- loadUser ---|--- loadMeds ---|--- loadIntakes ---|
  0s              1s               2s                   3s

  Параллельно (Future.wait):
  |--- loadUser ---|
  |--- loadMeds ---|
  |--- loadIntakes ---|
  0s              1s

  Экономия: 2 секунды!
```

### Future.wait с обработкой ошибок

```dart
Future<void> loadAll() async {
  try {
    final results = await Future.wait(
      [loadUser(), loadMedications(), loadIntakes()],
      eagerError: true, // Прервать при первой ошибке
    );
  } catch (e) {
    print('Одна из операций не удалась: $e');
  }
}
```

---

## Future.delayed() -- задержка

```dart
void main() async {
  print('Начало');

  // Подождать 2 секунды
  await Future.delayed(const Duration(seconds: 2));
  print('Прошло 2 секунды');

  // Вернуть значение после задержки
  final result = await Future.delayed(
    const Duration(seconds: 1),
    () => 'Готово!', // Функция, выполняемая после задержки
  );
  print(result); // 'Готово!'
}
```

### Практическое применение: retry с задержкой

```dart
// Повторить запрос с экспоненциальной задержкой
Future<T> retryWithBackoff<T>(
  Future<T> Function() operation, {
  int maxRetries = 3,
}) async {
  for (var i = 0; i < maxRetries; i++) {
    try {
      return await operation();
    } catch (e) {
      if (i == maxRetries - 1) rethrow; // Последняя попытка -- пробросить ошибку

      final delay = Duration(seconds: 1 << i); // 1, 2, 4 секунды
      print('Попытка ${i + 1} не удалась. Повтор через ${delay.inSeconds}с...');
      await Future.delayed(delay);
    }
  }
  throw Exception('Все попытки исчерпаны');
}
```

---

## Stream<T> -- поток данных

### Чем Stream отличается от Future

```
  Future<T>:   Одно значение в будущем
               "Принеси мне одну чашку кофе"

  Stream<T>:   Много значений с течением времени
               "Приноси мне кофе каждый час"
```

```
  Future:
  Запрос ---------> [Значение]        (один раз)

  Stream:
  Подписка ---> [Значение1] -> [Значение2] -> [Значение3] -> ... -> [Конец]
```

### Аналогия: лента новостей

Future -- это как письмо: отправили запрос, получили один ответ.
Stream -- это как подписка на YouTube: вы подписались, и новые видео
приходят автоматически, одно за другим.

### Создание и прослушивание Stream

```dart
// Создание Stream из итерируемого
Stream<int> countStream(int max) async* {
  for (var i = 1; i <= max; i++) {
    await Future.delayed(const Duration(seconds: 1));
    yield i;  // yield -- "отдать" значение в поток
  }
}

void main() async {
  // Прослушивание с await for
  await for (var count in countStream(5)) {
    print('Счёт: $count');
  }
  // Вывод (по одному в секунду):
  // Счёт: 1
  // Счёт: 2
  // Счёт: 3
  // Счёт: 4
  // Счёт: 5

  // Прослушивание через listen
  countStream(3).listen(
    (data) => print('Получено: $data'),   // onData
    onError: (e) => print('Ошибка: $e'),  // onError
    onDone: () => print('Поток завершён'), // onDone
  );
}
```

---

## StreamController -- управление потоком

```dart
import 'dart:async';

void main() {
  // StreamController -- "пульт управления" потоком
  final controller = StreamController<String>();

  // Подписываемся на поток
  controller.stream.listen(
    (data) => print('Получено: $data'),
    onDone: () => print('Поток закрыт'),
  );

  // Добавляем данные в поток
  controller.add('Витамин D принят');
  controller.add('Омега-3 принята');
  controller.add('Магний принят');

  // Закрываем поток (не забудьте!)
  controller.close();

  // Вывод:
  // Получено: Витамин D принят
  // Получено: Омега-3 принята
  // Получено: Магний принят
  // Поток закрыт
}
```

### Broadcast Stream -- несколько слушателей

```dart
void main() {
  // Обычный StreamController -- только 1 слушатель
  // Broadcast -- несколько слушателей

  final controller = StreamController<String>.broadcast();

  // Слушатель 1 -- UI
  controller.stream.listen((data) => print('[UI] $data'));

  // Слушатель 2 -- Логирование
  controller.stream.listen((data) => print('[LOG] $data'));

  controller.add('Препарат принят');
  // Вывод:
  // [UI] Препарат принят
  // [LOG] Препарат принят

  controller.close();
}
```

---

## async* и yield -- генераторы потоков

```dart
// async* -- асинхронный генератор (возвращает Stream)
Stream<String> medicationReminders() async* {
  final medications = ['Витамин D', 'Омега-3', 'Магний'];

  for (var med in medications) {
    await Future.delayed(const Duration(seconds: 2));
    yield 'Пора принять: $med';  // yield отдаёт значение в Stream
  }
}

// sync* -- синхронный генератор (возвращает Iterable)
Iterable<int> range(int start, int end) sync* {
  for (var i = start; i <= end; i++) {
    yield i;
  }
}

void main() async {
  // Использование async* генератора
  await for (var reminder in medicationReminders()) {
    print(reminder);
  }

  // Использование sync* генератора
  for (var num in range(1, 5)) {
    print(num);
  }
}
```

### yield* -- делегирование другому потоку

```dart
Stream<int> innerStream() async* {
  yield 1;
  yield 2;
  yield 3;
}

Stream<int> outerStream() async* {
  yield 0;
  yield* innerStream(); // Делегируем все значения из innerStream
  yield 4;
}

void main() async {
  await for (var value in outerStream()) {
    print(value); // 0, 1, 2, 3, 4
  }
}
```

---

## Трансформация потоков

```dart
void main() async {
  final numbers = Stream.fromIterable([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]);

  // map -- преобразовать каждый элемент
  final doubled = numbers.map((n) => n * 2);

  // where -- отфильтровать
  final evenNumbers = Stream.fromIterable([1, 2, 3, 4, 5])
      .where((n) => n.isEven);

  // take -- взять первые N элементов
  final firstThree = Stream.fromIterable([1, 2, 3, 4, 5]).take(3);

  // distinct -- убрать дубликаты подряд
  final unique = Stream.fromIterable([1, 1, 2, 2, 3, 3]).distinct();

  // Комбинирование операций (цепочка)
  await Stream.fromIterable([1, 2, 3, 4, 5, 6, 7, 8, 9, 10])
      .where((n) => n.isEven)     // Только чётные: 2, 4, 6, 8, 10
      .map((n) => n * 10)         // Умножаем на 10: 20, 40, 60, 80, 100
      .take(3)                    // Берём 3: 20, 40, 60
      .forEach((n) => print(n));  // Выводим каждый
}
```

---

## Isolates -- настоящая многопоточность

### Когда нужны Isolates

Event Loop отлично справляется с I/O-операциями (сеть, файлы, БД).
Но если нужны **тяжёлые вычисления** (обработка изображений, криптография,
парсинг больших файлов) -- они заблокируют Event Loop и UI зависнет.

Для этого в Dart есть **Isolates** -- отдельные потоки выполнения с
собственной памятью.

```
  +---------------------+      +---------------------+
  |   Main Isolate      |      |   Worker Isolate    |
  |                     |      |                     |
  | - UI                |      | - Тяжёлые           |
  | - Event Loop        | <==> |   вычисления        |
  | - Обработка событий | Сооб-| - Обработка данных  |
  |                     | щения|                     |
  | Своя память         |      | Своя память         |
  +---------------------+      +---------------------+
```

### compute() -- простой способ

```dart
import 'package:flutter/foundation.dart';

// Функция должна быть верхнеуровневой (не метод класса)
List<Medication> parseMedications(String jsonString) {
  final list = json.decode(jsonString) as List;
  return list.map((e) => Medication.fromJson(e)).toList();
}

Future<void> loadMedications() async {
  final response = await dio.get('/medications');
  final jsonString = response.data.toString();

  // compute запустит parseMedications в отдельном Isolate
  final medications = await compute(parseMedications, jsonString);
  print('Загружено ${medications.length} препаратов');
}
```

### Isolate.run() -- Dart 2.19+

```dart
Future<void> heavyTask() async {
  final result = await Isolate.run(() {
    // Этот код выполняется в отдельном Isolate
    var sum = 0;
    for (var i = 0; i < 1000000000; i++) {
      sum += i;
    }
    return sum;
  });
  print('Результат: $result');
}
```

### Когда использовать что

```
  +--------------------+------------------------------------------+
  | Инструмент         | Когда использовать                       |
  +--------------------+------------------------------------------+
  | async/await        | I/O операции: сеть, файлы, БД            |
  | Future.wait        | Несколько независимых I/O операций        |
  | Stream             | Потоки событий, подписки, реактивность    |
  | Isolate / compute  | CPU-интенсивные вычисления (парсинг,     |
  |                    | криптография, обработка изображений)      |
  +--------------------+------------------------------------------+
```

---

## Пример из IsterApp

### API Service -- async/await и обработка ошибок

Файл: `mobile/lib/services/api_service.dart`

```dart
class ApiService {
  final Dio _dio;
  final StorageService _storage;

  // Конструктор настраивает Dio с interceptors
  ApiService(this._storage)
      : _dio = Dio(BaseOptions(
          baseUrl: ApiConfig.baseUrl,
          connectTimeout: ApiConfig.connectTimeout,  // Duration -- таймаут
          receiveTimeout: ApiConfig.receiveTimeout,
          headers: {'Content-Type': 'application/json'},
        )) {
    // Interceptor -- перехватчик запросов (асинхронный!)
    _dio.interceptors.add(InterceptorsWrapper(
      // ===== Перед каждым запросом -- добавить токен =====
      onRequest: (options, handler) async {
        // await -- ждём токен из безопасного хранилища
        final token = await _storage.getAccessToken();
        if (token != null) {
          options.headers['Authorization'] = 'Bearer $token';
        }
        handler.next(options);  // Продолжить запрос
      },

      // ===== При ошибке 401 -- попробовать обновить токен =====
      onError: (error, handler) async {
        if (error.response?.statusCode == 401) {
          final refreshed = await _refreshToken(); // async операция
          if (refreshed) {
            // Повторяем оригинальный запрос с новым токеном
            final options = error.requestOptions;
            final token = await _storage.getAccessToken();
            options.headers['Authorization'] = 'Bearer $token';
            try {
              final response = await _dio.fetch(options);
              handler.resolve(response); // Успех!
              return;
            } catch (e) {
              handler.next(error); // Не удалось -- пробрасываем ошибку
              return;
            }
          }
        }
        handler.next(error); // Пробрасываем другие ошибки
      },
    ));
  }

  // ===== Обновление токена -- цепочка async операций =====
  Future<bool> _refreshToken() async {
    try {
      final refreshToken = await _storage.getRefreshToken();
      if (refreshToken == null) return false;

      final response = await _dio.post(
        '/auth/refresh',
        data: {'refresh_token': refreshToken},
      );

      // Сохраняем новые токены (тоже async!)
      await _storage.saveTokens(
        accessToken: response.data['access_token'],
        refreshToken: response.data['refresh_token'],
      );
      return true;
    } catch (_) {
      await _storage.clearTokens();
      return false;
    }
  }

  // ===== Загрузка лекарств -- Future<List<Medication>> =====
  Future<List<Medication>> getMedications({bool? isActive}) async {
    // await -- ждём ответ от сервера
    final response = await _dio.get('/medications', queryParameters: {
      if (isActive != null) 'is_active': isActive,
    });
    // Синхронное преобразование данных после await
    final data = response.data['data'] as List;
    return data.map((e) => Medication.fromJson(e)).toList();
  }

  // ===== Логин -- await + сохранение токенов =====
  Future<void> login(String email, String password) async {
    final response = await _dio.post('/auth/login', data: {
      'email': email,
      'password': password,
    });
    // await -- сохраняем токены в безопасное хранилище
    await _storage.saveTokens(
      accessToken: response.data['access_token'],
      refreshToken: response.data['refresh_token'],
    );
  }

  // ===== Выход -- try/finally для гарантированной очистки =====
  Future<void> logout() async {
    try {
      await _dio.post('/auth/logout');
    } finally {
      // finally -- токены очистятся ВСЕГДА, даже если запрос упал
      await _storage.clearTokens();
    }
  }
}
```

### Auth Provider -- StateNotifier с async

Файл: `mobile/lib/features/auth/providers/auth_provider.dart`

```dart
class AuthNotifier extends StateNotifier<AsyncValue<User?>> {
  final Ref _ref;

  // При создании -- сразу проверяем авторизацию (async)
  AuthNotifier(this._ref) : super(const AsyncValue.loading()) {
    _checkAuth(); // Запускаем async операцию без await
                  // (fire and forget, но результат обновит state)
  }

  Future<void> _checkAuth() async {
    final storage = _ref.read(storageServiceProvider);
    final hasTokens = await storage.hasTokens(); // async -- проверка хранилища
    state = AsyncValue.data(hasTokens ? const _PlaceholderUser() : null);
  }

  // ===== Логин с управлением состоянием =====
  Future<void> login(String email, String password) async {
    state = const AsyncValue.loading();  // 1. Показать загрузку
    try {
      final api = _ref.read(apiServiceProvider);
      await api.login(email, password);  // 2. Выполнить async операцию
      state = const AsyncValue.data(_PlaceholderUser()); // 3. Успех!
    } catch (e, st) {
      state = AsyncValue.error(e, st);   // 3. Ошибка!
    }
  }
}
```

### Auth Screen -- async в обработчике кнопки

Файл: `mobile/lib/features/auth/presentation/screens/auth_screen.dart`

```dart
// Обработчик кнопки "Войти" -- async
Future<void> _submit() async {
  if (!_formKey.currentState!.validate()) return;

  setState(() => _isLoading = true);     // Показать спиннер

  try {
    final notifier = ref.read(authProvider.notifier);
    if (_isLogin) {
      await notifier.login(              // async операция
        _emailController.text.trim(),
        _passwordController.text,
      );
    } else {
      await notifier.register(           // async операция
        _emailController.text.trim(),
        _passwordController.text,
      );
    }
  } catch (e) {
    if (mounted) {                        // Проверяем, что виджет ещё жив!
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Ошибка: $e')),
      );
    }
  } finally {
    if (mounted) {                        // Проверяем mounted и в finally
      setState(() => _isLoading = false); // Скрыть спиннер
    }
  }
}
```

### Medications Provider -- FutureProvider

Файл: `mobile/lib/features/medications/providers/medications_provider.dart`

```dart
// FutureProvider -- Riverpod автоматически управляет состоянием Future
// (loading / data / error)
final medicationsProvider = FutureProvider.autoDispose<List<Medication>>(
  (ref) async {
    final api = ref.read(apiServiceProvider);
    return api.getMedications(isActive: true); // async вызов API
  },
);

// Провайдер для создания -- возвращает async функцию
final createMedicationProvider = Provider<Future<Medication> Function(MedicationCreate)>(
  (ref) {
    return (data) async {
      final api = ref.read(apiServiceProvider);
      final medication = await api.createMedication(data);  // async
      ref.invalidate(medicationsProvider);  // Перезагрузить список
      return medication;
    };
  },
);
```

---

## Частые ошибки

### Ошибка 1: Забыть await

```dart
// НЕПРАВИЛЬНО -- операция запускается, но не ждём результата
Future<void> save() async {
  storage.saveTokens(accessToken: token, refreshToken: refresh);
  // Код продолжится до того, как токены сохранятся!
}

// ПРАВИЛЬНО -- ждём завершения
Future<void> save() async {
  await storage.saveTokens(accessToken: token, refreshToken: refresh);
  // Теперь точно сохранились
}
```

### Ошибка 2: Не проверять mounted после await

```dart
// НЕПРАВИЛЬНО -- виджет мог быть уничтожен за время ожидания
Future<void> loadData() async {
  final data = await api.getData();
  setState(() => _data = data); // Может упасть, если виджет уничтожен!
}

// ПРАВИЛЬНО -- проверяем mounted
Future<void> loadData() async {
  final data = await api.getData();
  if (mounted) {
    setState(() => _data = data);
  }
}
```

### Ошибка 3: Последовательные запросы вместо параллельных

```dart
// МЕДЛЕННО -- запросы идут друг за другом
final users = await loadUsers();       // 1 сек
final products = await loadProducts(); // 1 сек
// Итого: 2 секунды

// БЫСТРО -- запросы идут параллельно
final results = await Future.wait([
  loadUsers(),
  loadProducts(),
]);
// Итого: ~1 секунда
```

### Ошибка 4: Не закрывать StreamController

```dart
// НЕПРАВИЛЬНО -- утечка памяти!
class MyWidget extends StatefulWidget { ... }
class _MyWidgetState extends State<MyWidget> {
  final _controller = StreamController<String>();

  // Забыли _controller.close() в dispose()!
}

// ПРАВИЛЬНО -- закрываем в dispose
class _MyWidgetState extends State<MyWidget> {
  final _controller = StreamController<String>();

  @override
  void dispose() {
    _controller.close(); // Обязательно закрываем!
    super.dispose();
  }
}
```

### Ошибка 5: Блокировать Event Loop тяжёлыми вычислениями

```dart
// НЕПРАВИЛЬНО -- UI зависнет на время вычислений
void processData() {
  for (var i = 0; i < 1000000000; i++) {
    // Тяжёлые вычисления в основном потоке
  }
}

// ПРАВИЛЬНО -- вынести в Isolate
Future<void> processData() async {
  await Isolate.run(() {
    for (var i = 0; i < 1000000000; i++) {
      // Тяжёлые вычисления в отдельном Isolate
    }
  });
}
```

---

## Практика

### Задание 1: Последовательные и параллельные запросы

Напишите две функции:
1. `loadSequential()` -- загружает пользователя, лекарства и приёмы последовательно
2. `loadParallel()` -- загружает всё параллельно

Используйте Future.delayed для имитации сетевых запросов. Замерьте время
каждого подхода с помощью Stopwatch.

<details>
<summary>Решение</summary>

```dart
Future<String> loadUser() async {
  await Future.delayed(const Duration(seconds: 1));
  return 'Пользователь Игорь';
}

Future<List<String>> loadMedications() async {
  await Future.delayed(const Duration(seconds: 1));
  return ['Витамин D', 'Омега-3'];
}

Future<List<String>> loadIntakes() async {
  await Future.delayed(const Duration(seconds: 1));
  return ['08:00 - Витамин D', '20:00 - Омега-3'];
}

Future<void> loadSequential() async {
  final sw = Stopwatch()..start();

  final user = await loadUser();
  final meds = await loadMedications();
  final intakes = await loadIntakes();

  sw.stop();
  print('Последовательно: ${sw.elapsedMilliseconds}мс');
  print('$user, ${meds.length} препаратов, ${intakes.length} приёмов');
}

Future<void> loadParallel() async {
  final sw = Stopwatch()..start();

  final results = await Future.wait([
    loadUser(),
    loadMedications(),
    loadIntakes(),
  ]);

  sw.stop();
  print('Параллельно: ${sw.elapsedMilliseconds}мс');
}

void main() async {
  await loadSequential(); // ~3000мс
  await loadParallel();   // ~1000мс
}
```

</details>

### Задание 2: Stream напоминаний

Создайте Stream, который каждые 2 секунды выдаёт напоминание о приёме
лекарства из списка. После последнего лекарства поток должен завершиться.

<details>
<summary>Решение</summary>

```dart
Stream<String> medicationReminders(List<String> medications) async* {
  for (var i = 0; i < medications.length; i++) {
    await Future.delayed(const Duration(seconds: 2));
    yield 'Напоминание ${i + 1}/${medications.length}: '
        'Пора принять ${medications[i]}';
  }
}

void main() async {
  final meds = ['Витамин D', 'Омега-3', 'Магний B6'];

  await for (var reminder in medicationReminders(meds)) {
    print(reminder);
  }
  print('Все напоминания отправлены!');
}
```

</details>

### Задание 3: Обработка ошибок

Напишите функцию `safeFetch<T>`, которая:
1. Принимает async-функцию
2. Пытается выполнить её до 3 раз
3. Между попытками ждёт 1, 2, 4 секунды (экспоненциальная задержка)
4. Если все попытки провалились -- возвращает значение по умолчанию

<details>
<summary>Решение</summary>

```dart
Future<T> safeFetch<T>(
  Future<T> Function() fetch,
  T defaultValue, {
  int maxRetries = 3,
}) async {
  for (var attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await fetch();
    } catch (e) {
      print('Попытка $attempt/$maxRetries не удалась: $e');
      if (attempt < maxRetries) {
        final delay = Duration(seconds: 1 << (attempt - 1)); // 1, 2, 4
        print('Повтор через ${delay.inSeconds} сек...');
        await Future.delayed(delay);
      }
    }
  }
  print('Все попытки исчерпаны. Возвращаю значение по умолчанию.');
  return defaultValue;
}

// Тестирование
var callCount = 0;
Future<String> unreliableApi() async {
  callCount++;
  if (callCount < 3) {
    throw Exception('Сервер недоступен');
  }
  return 'Данные получены!';
}

void main() async {
  final result = await safeFetch(unreliableApi, 'Нет данных');
  print('Результат: $result');
}
```

</details>

### Задание 4: StreamController для чата

Создайте простую модель чата с StreamController:
1. StreamController<String> для сообщений
2. Функция sendMessage(String message)
3. Два слушателя: один выводит сообщения, другой считает их количество

<details>
<summary>Решение</summary>

```dart
import 'dart:async';

class SimpleChat {
  final _controller = StreamController<String>.broadcast();
  var _messageCount = 0;

  Stream<String> get messages => _controller.stream;

  void sendMessage(String message) {
    _controller.add(message);
  }

  void dispose() {
    _controller.close();
  }
}

void main() async {
  final chat = SimpleChat();
  var count = 0;

  // Слушатель 1: вывод сообщений
  chat.messages.listen((msg) => print('  Сообщение: $msg'));

  // Слушатель 2: подсчёт
  chat.messages.listen((msg) {
    count++;
    print('  [Счётчик: $count]');
  });

  // Отправляем сообщения
  chat.sendMessage('Привет!');
  chat.sendMessage('Как дела?');
  chat.sendMessage('Пока!');

  // Даём время на обработку
  await Future.delayed(const Duration(milliseconds: 100));
  print('Всего сообщений: $count');

  chat.dispose();
}
```

</details>

---

## Что дальше

Теперь вы понимаете асинхронное программирование в Dart: Future, async/await,
Stream и Isolates. Это фундамент для работы с сетью, базами данных и
любыми длительными операциями. Следующий шаг -- объектно-ориентированное
программирование, которое лежит в основе архитектуры Flutter-приложений.

- [03 - ООП в Dart](./03-dart-oop.md) -- классы, наследование, миксины,
  generics, sealed classes
- [04 - Flutter: введение](./04-flutter-intro.md) -- как устроен Flutter
  и почему "всё -- виджет"
- [05 - Виджеты Flutter](./05-widgets.md) -- строительные блоки интерфейса
- [06 - Material Design 3](./06-material-design.md) -- система дизайна

---

*Следующая тема: [ООП в Dart](./03-dart-oop.md)*
