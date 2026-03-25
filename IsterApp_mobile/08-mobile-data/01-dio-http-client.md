# Dio -- HTTP клиент для Flutter

## Что вы узнаете

- Зачем нужен HTTP-клиент и почему Dio лучше стандартного пакета `http`
- Как создать и настроить экземпляр Dio с базовым URL и опциями
- Как выполнять GET, POST, PUT, DELETE запросы к серверу
- Как правильно передавать данные: query parameters, request body, FormData
- Как обрабатывать ответы сервера и ошибки
- Что такое Interceptors и зачем они нужны
- Как реализовать JWT-авторизацию через interceptor
- Как автоматически обновлять токен при 401 ошибке
- Как отменять запросы через Cancel Tokens
- Как Dio используется в реальном проекте IsterApp

---

## Простыми словами

### Аналогия: Курьерская служба

Представьте, что ваше приложение -- это офис, а сервер -- это склад с товарами
в другом конце города. Вам нужно постоянно отправлять заказы на склад и получать
товары обратно. Для этого вам нужна **курьерская служба**.

```
  ВАШ ОФИС                КУРЬЕРСКАЯ СЛУЖБА           СКЛАД
  (Flutter)               (Dio)                       (Backend)
  +-----------+           +-----------------+          +----------+
  |           |  заказ    |                 |  заказ   |          |
  |  "Мне     | -------> | 1. Принимает    | -------> | Находит  |
  |   список  |          |    заказ        |          | товары   |
  |   лекарств"|         | 2. Упаковывает  |          | на       |
  |           |          |    правильно    |          | складе   |
  |           |  товар   | 3. Доставляет   |  товар   |          |
  |  Получает | <------- |    обратно      | <------- | Отдаёт   |
  |  данные   |          | 4. Отчитывается |          |          |
  +-----------+          +-----------------+          +----------+
```

Почему именно **курьерская служба**, а не просто курьер?

- **Обычный курьер** (пакет `http`) -- просто берёт посылку и несёт. Если что-то
  пошло не так -- разводит руками. Без документов, без отслеживания, без гарантий.

- **Курьерская служба** (Dio) -- это целая организация:
  - **Контроль качества на входе** -- проверяет заказ перед отправкой (interceptors)
  - **Отслеживание** -- вы видите, где сейчас посылка (логирование)
  - **Пропуск на склад** -- автоматически показывает документы (JWT токен)
  - **Повторная доставка** -- если склад был закрыт, попробует ещё раз (retry)
  - **Отмена заказа** -- можно отменить, пока курьер в пути (cancel token)
  - **Тайм-ауты** -- если курьер застрял в пробке, не ждём вечно (timeouts)

---

## Зачем Dio вместо стандартного http

В Flutter есть встроенный пакет `http`. Он работает, но он... простой. Слишком
простой для серьёзного приложения. Вот сравнение:

```
  Возможность                 | http    | Dio
  ----------------------------|---------|--------
  GET/POST запросы            |   да    |  да
  Interceptors (перехватчики) |   нет   |  да
  Автоматический retry        |   нет   |  да
  Cancel token (отмена)       |   нет   |  да
  Загрузка файлов с прогрессом|   нет   |  да
  FormData                    |   нет   |  да
  Трансформация данных        |   нет   |  да
  Глобальная конфигурация     |   нет   |  да
  Подробная обработка ошибок  |  слабая | мощная
```

Для нашего IsterApp нам нужны:
- **Interceptors** -- чтобы автоматически добавлять JWT-токен к каждому запросу
- **Обработка 401** -- чтобы автоматически обновлять токен и повторять запрос
- **Таймауты** -- чтобы пользователь не ждал вечно при плохом интернете
- **Cancel tokens** -- чтобы отменять запросы при переходе между экранами

Вердикт: для приложения с авторизацией и работой с API -- **Dio обязателен**.

---

## Как это работает

### Архитектура Dio

```
  Ваш код (вызов запроса)
       |
       v
  +------------------------------------------+
  |              Dio Instance                 |
  |                                           |
  |  +-------------------------------------+  |
  |  |         BaseOptions                  |  |
  |  |  - baseUrl: "http://localhost:8000"  |  |
  |  |  - connectTimeout: 10s              |  |
  |  |  - receiveTimeout: 15s              |  |
  |  |  - headers: {"Content-Type": ...}   |  |
  |  +-------------------------------------+  |
  |                                           |
  |  +-------------------------------------+  |
  |  |      Interceptors (цепочка)          |  |
  |  |                                      |  |
  |  |  Запрос -->  [Auth]  -->  [Log]  --> |--+---> Сервер
  |  |  Ответ <--  [Auth]  <--  [Log]  <-- |--+---< Сервер
  |  |  Ошибка <-- [Auth]  <-- [Log]  <--  |  |
  |  +-------------------------------------+  |
  +------------------------------------------+
```

Ключевая идея: вы создаёте **один экземпляр Dio**, настраиваете его один раз,
а потом используете везде в приложении. Все запросы проходят через одну и ту же
цепочку interceptors.

### Жизненный цикл запроса

```
  1. Ваш код вызывает dio.get("/medications")
       |
  2. Запрос проходит через interceptors (onRequest)
       |  - AuthInterceptor добавляет токен
       |  - LogInterceptor печатает в консоль
       |
  3. Запрос уходит на сервер
       |
  4. Сервер отвечает (или ошибка сети)
       |
  5a. Успех: ответ проходит через interceptors (onResponse)
       |  - LogInterceptor печатает ответ
       |  - Данные возвращаются в ваш код
       |
  5b. Ошибка: проходит через interceptors (onError)
       |  - AuthInterceptor ловит 401 -> refresh -> retry
       |  - Если не удалось -- ошибка возвращается в ваш код
```

---

## Установка и базовая настройка

### Добавляем зависимость

```yaml
# pubspec.yaml
dependencies:
  dio: ^5.4.0
```

```bash
flutter pub get
```

### Создание экземпляра Dio

```dart
import 'package:dio/dio.dart';

// Самый простой способ -- создать Dio с базовыми настройками
final dio = Dio(
  BaseOptions(
    // Базовый URL -- все запросы будут относительно него
    // Вместо dio.get("http://localhost:8000/api/v1/medications")
    // можно писать просто dio.get("/medications")
    baseUrl: 'http://localhost:8000/api/v1',

    // Таймаут подключения -- сколько ждать установки соединения
    // Если за 10 секунд не подключились -- ошибка
    connectTimeout: const Duration(seconds: 10),

    // Таймаут получения данных -- сколько ждать ответа от сервера
    // Сервер может думать долго, но 15 секунд -- это максимум
    receiveTimeout: const Duration(seconds: 15),

    // Заголовки по умолчанию для всех запросов
    headers: {
      'Content-Type': 'application/json',
      'Accept': 'application/json',
    },
  ),
);
```

**Важно:** `baseUrl` задаётся один раз. Потом во всех запросах вы пишете
только путь: `/medications`, `/auth/login`, `/intakes`. Dio сам добавит
`http://localhost:8000/api/v1` перед путём.

---

## GET-запросы: получаем данные

GET -- самый частый тип запроса. Мы **просим** у сервера данные.

```dart
// Простой GET запрос -- получить список лекарств
Future<void> getMedications() async {
  try {
    // dio.get() отправляет GET запрос
    // Полный URL будет: http://localhost:8000/api/v1/medications
    final response = await dio.get('/medications');

    // response.statusCode -- код ответа (200 = OK)
    print('Статус: ${response.statusCode}');

    // response.data -- тело ответа (Dio автоматически парсит JSON)
    // Если сервер вернул JSON, data будет Map или List
    print('Данные: ${response.data}');

    // response.headers -- заголовки ответа
    print('Заголовки: ${response.headers}');

  } on DioException catch (e) {
    // Если что-то пошло не так -- ловим ошибку Dio
    print('Ошибка: ${e.message}');
  }
}
```

### Query parameters (параметры запроса)

Query parameters -- это данные, которые передаются в URL после знака `?`.
Например: `/medications?category=vitamin&limit=10`

```dart
// GET с query parameters -- фильтрация и пагинация
Future<void> getMedicationsFiltered() async {
  final response = await dio.get(
    '/medications',
    queryParameters: {
      'category': 'vitamin',   // фильтр по категории
      'limit': 10,             // сколько записей вернуть
      'offset': 0,             // с какой записи начать
      'search': 'витамин С',   // поиск по названию
    },
  );

  // Dio сам сформирует URL:
  // /medications?category=vitamin&limit=10&offset=0&search=витамин+С

  final medications = response.data as List;
  print('Найдено лекарств: ${medications.length}');
}
```

### Получение одной записи по ID

```dart
// GET одного лекарства по ID
Future<void> getMedicationById(int id) async {
  // ID подставляется прямо в путь
  final response = await dio.get('/medications/$id');

  // URL будет: /medications/42
  final medication = response.data;
  print('Название: ${medication['name']}');
  print('Дозировка: ${medication['dosage']}');
}
```

---

## POST-запросы: создаём данные

POST -- отправляем данные на сервер для создания чего-то нового.

```dart
// POST запрос -- создать новое лекарство
Future<void> createMedication() async {
  try {
    final response = await dio.post(
      '/medications',
      // data -- тело запроса. Dio автоматически сериализует Map в JSON
      data: {
        'name': 'Витамин D3',
        'dosage': '2000 МЕ',
        'category': 'vitamin',
        'instructions': 'Принимать утром после еды',
        'quantity_in_package': 60,
      },
    );

    // При успешном создании сервер обычно возвращает 201 (Created)
    if (response.statusCode == 201) {
      print('Лекарство создано!');
      print('ID: ${response.data['id']}');
    }

  } on DioException catch (e) {
    // 422 -- ошибка валидации (неправильные данные)
    if (e.response?.statusCode == 422) {
      print('Ошибка валидации: ${e.response?.data}');
    }
  }
}
```

---

## PUT-запросы: обновляем данные

PUT -- заменяем существующие данные на сервере.

```dart
// PUT запрос -- обновить лекарство
Future<void> updateMedication(int id) async {
  final response = await dio.put(
    '/medications/$id',
    data: {
      'name': 'Витамин D3',
      'dosage': '4000 МЕ',           // увеличили дозировку
      'instructions': 'Принимать утром с жирной пищей',
    },
  );

  if (response.statusCode == 200) {
    print('Лекарство обновлено!');
  }
}
```

### PATCH -- частичное обновление

Иногда нужно обновить только одно поле, а не отправлять весь объект.

```dart
// PATCH -- обновить только дозировку
Future<void> updateDosage(int id, String newDosage) async {
  final response = await dio.patch(
    '/medications/$id',
    data: {
      'dosage': newDosage,  // отправляем только то, что изменилось
    },
  );
}
```

---

## DELETE-запросы: удаляем данные

```dart
// DELETE запрос -- удалить лекарство
Future<void> deleteMedication(int id) async {
  final response = await dio.delete('/medications/$id');

  // Сервер обычно возвращает 204 (No Content) при удалении
  if (response.statusCode == 204) {
    print('Лекарство удалено');
  }
}
```

---

## Response: разбираем ответ сервера

Каждый ответ от Dio -- это объект `Response`. Вот что в нём есть:

```dart
Future<void> examineResponse() async {
  final response = await dio.get('/medications');

  // ---- Код ответа ----
  // 200 = OK, 201 = Created, 204 = No Content
  // 400 = Bad Request, 401 = Unauthorized, 404 = Not Found, 500 = Server Error
  print(response.statusCode);    // 200

  // ---- Тело ответа ----
  // Dio автоматически парсит JSON в Map/List
  print(response.data);          // [{id: 1, name: "Витамин D3", ...}, ...]
  print(response.data is List);  // true

  // ---- Заголовки ответа ----
  print(response.headers.value('content-type'));  // application/json

  // ---- Информация о запросе ----
  // Какой запрос привёл к этому ответу (полезно для дебага)
  print(response.requestOptions.uri);    // http://localhost:8000/api/v1/medications
  print(response.requestOptions.method); // GET

  // ---- Статус-сообщение ----
  print(response.statusMessage);  // "OK"
}
```

### Типизированные ответы

По умолчанию `response.data` имеет тип `dynamic`. Это неудобно и небезопасно.
Лучше сразу приводить к нужному типу:

```dart
// Получаем список -- data будет List<dynamic>
final response = await dio.get('/medications');
final List<dynamic> rawList = response.data;

// Каждый элемент -- Map<String, dynamic>
for (final item in rawList) {
  final map = item as Map<String, dynamic>;
  print(map['name']);
}

// Получаем один объект -- data будет Map<String, dynamic>
final single = await dio.get('/medications/1');
final medication = single.data as Map<String, dynamic>;
print(medication['name']); // "Витамин D3"
```

---

## Обработка ошибок: DioException

Когда что-то идёт не так, Dio бросает `DioException`. Это мощный объект,
который содержит всю информацию об ошибке.

```dart
Future<void> handleErrors() async {
  try {
    final response = await dio.get('/medications');
    // Работаем с данными...
  } on DioException catch (e) {
    // Тип ошибки определяет, что именно пошло не так
    switch (e.type) {
      case DioExceptionType.connectionTimeout:
        // Не удалось подключиться к серверу за отведённое время
        // Причина: сервер не отвечает, нет интернета
        print('Не удалось подключиться к серверу');
        break;

      case DioExceptionType.receiveTimeout:
        // Подключились, но сервер слишком долго отвечает
        // Причина: тяжёлый запрос, сервер перегружен
        print('Сервер слишком долго отвечает');
        break;

      case DioExceptionType.sendTimeout:
        // Не удалось отправить данные (редко)
        print('Не удалось отправить запрос');
        break;

      case DioExceptionType.badResponse:
        // Сервер ответил, но с ошибкой (4xx, 5xx)
        final statusCode = e.response?.statusCode;
        final body = e.response?.data;

        switch (statusCode) {
          case 400:
            print('Неверный запрос: $body');
            break;
          case 401:
            print('Не авторизован. Нужно войти заново.');
            break;
          case 403:
            print('Доступ запрещён');
            break;
          case 404:
            print('Не найдено');
            break;
          case 422:
            print('Ошибка валидации: $body');
            break;
          case 500:
            print('Ошибка сервера');
            break;
          default:
            print('HTTP ошибка $statusCode');
        }
        break;

      case DioExceptionType.cancel:
        // Запрос был отменён (вы сами его отменили через CancelToken)
        print('Запрос отменён');
        break;

      case DioExceptionType.connectionError:
        // Нет соединения с сервером (нет интернета)
        print('Нет подключения к интернету');
        break;

      case DioExceptionType.badCertificate:
        // Проблема с SSL-сертификатом
        print('Проблема с сертификатом безопасности');
        break;

      case DioExceptionType.unknown:
        // Что-то непонятное
        print('Неизвестная ошибка: ${e.message}');
        break;
    }
  }
}
```

### Человеко-читаемые ошибки

В реальном приложении мы не показываем пользователю "DioExceptionType.badResponse".
Мы переводим ошибки в понятные сообщения:

```dart
/// Преобразует DioException в понятное сообщение для пользователя
String getErrorMessage(DioException e) {
  switch (e.type) {
    case DioExceptionType.connectionTimeout:
    case DioExceptionType.receiveTimeout:
    case DioExceptionType.sendTimeout:
      return 'Сервер не отвечает. Проверьте интернет и попробуйте позже.';

    case DioExceptionType.connectionError:
      return 'Нет подключения к интернету.';

    case DioExceptionType.cancel:
      return 'Запрос отменён.';

    case DioExceptionType.badResponse:
      final statusCode = e.response?.statusCode;
      if (statusCode == 401) return 'Сессия истекла. Войдите снова.';
      if (statusCode == 404) return 'Данные не найдены.';
      if (statusCode == 422) return 'Проверьте введённые данные.';
      if (statusCode != null && statusCode >= 500) {
        return 'Ошибка сервера. Попробуйте позже.';
      }
      return 'Произошла ошибка. Попробуйте ещё раз.';

    default:
      return 'Произошла непредвиденная ошибка.';
  }
}
```

---

## Interceptors -- перехватчики

Interceptors -- это, пожалуй, самая мощная фича Dio. Это "фильтры", через
которые проходит **каждый** запрос и ответ. Представьте КПП на дороге:

```
  Ваш запрос
       |
       v
  +-- Interceptor 1 (Auth) ----+
  |  - Добавляет JWT токен      |
  |  - Проверяет, не истёк ли   |
  +----------------------------+
       |
       v
  +-- Interceptor 2 (Log) -----+
  |  - Печатает запрос в лог    |
  +----------------------------+
       |
       v
  ======= Сервер =========
       |
       v
  +-- Interceptor 2 (Log) -----+
  |  - Печатает ответ в лог     |
  +----------------------------+
       |
       v
  +-- Interceptor 1 (Auth) ----+
  |  - Если 401 -> refresh token |
  |  - Повторяет запрос          |
  +----------------------------+
       |
       v
  Ваш код получает ответ
```

### LogInterceptor -- встроенное логирование

Dio уже имеет готовый interceptor для логирования:

```dart
final dio = Dio(BaseOptions(baseUrl: 'http://localhost:8000/api/v1'));

// Добавляем LogInterceptor -- он будет печатать все запросы и ответы
dio.interceptors.add(
  LogInterceptor(
    request: true,          // логировать запрос
    requestHeader: true,    // логировать заголовки запроса
    requestBody: true,      // логировать тело запроса
    responseHeader: false,  // заголовки ответа обычно не нужны
    responseBody: true,     // логировать тело ответа
    error: true,            // логировать ошибки
    logPrint: (text) => print(text), // куда печатать
  ),
);

// Теперь в консоли вы увидите что-то вроде:
// *** Request ***
// uri: http://localhost:8000/api/v1/medications
// method: GET
// headers: {Authorization: Bearer eyJ...}
//
// *** Response ***
// statusCode: 200
// data: [{id: 1, name: "Витамин D3", ...}]
```

### Кастомный Interceptor для JWT авторизации

Это самый важный interceptor в нашем приложении. Он автоматически добавляет
JWT токен к каждому запросу:

```dart
import 'package:dio/dio.dart';

/// Interceptor, который добавляет JWT токен к каждому запросу
class AuthInterceptor extends Interceptor {
  // Ссылка на хранилище токенов (подробнее -- в главе про Secure Storage)
  final StorageService _storage;

  AuthInterceptor(this._storage);

  @override
  void onRequest(
    RequestOptions options,
    RequestInterceptorHandler handler,
  ) async {
    // Читаем токен из безопасного хранилища
    final token = await _storage.getAccessToken();

    if (token != null) {
      // Добавляем заголовок Authorization с Bearer-токеном
      // Сервер увидит: Authorization: Bearer eyJhbGciOiJI...
      options.headers['Authorization'] = 'Bearer $token';
    }

    // Передаём запрос дальше по цепочке
    handler.next(options);
  }

  @override
  void onResponse(
    Response response,
    ResponseInterceptorHandler handler,
  ) {
    // С ответами ничего особого не делаем, просто передаём дальше
    handler.next(response);
  }

  @override
  void onError(
    DioException err,
    ErrorInterceptorHandler handler,
  ) async {
    // Если сервер вернул 401 (Unauthorized) -- значит токен истёк
    if (err.response?.statusCode == 401) {
      // Пытаемся обновить токен (подробнее ниже)
      final refreshed = await _tryRefreshToken();

      if (refreshed) {
        // Токен обновлён! Повторяем оригинальный запрос
        final retryResponse = await _retryRequest(err.requestOptions);
        handler.resolve(retryResponse);
        return;
      }
    }

    // Если не 401 или refresh не удался -- передаём ошибку дальше
    handler.next(err);
  }

  /// Попытка обновить access_token через refresh_token
  Future<bool> _tryRefreshToken() async {
    try {
      final refreshToken = await _storage.getRefreshToken();
      if (refreshToken == null) return false;

      // ВАЖНО: создаём ОТДЕЛЬНЫЙ Dio для refresh-запроса,
      // чтобы не попасть в бесконечный цикл interceptors!
      final refreshDio = Dio(BaseOptions(
        baseUrl: 'http://localhost:8000/api/v1',
      ));

      final response = await refreshDio.post(
        '/auth/refresh',
        data: {'refresh_token': refreshToken},
      );

      // Сохраняем новые токены
      await _storage.saveAccessToken(response.data['access_token']);
      await _storage.saveRefreshToken(response.data['refresh_token']);

      return true;
    } catch (e) {
      // Refresh не удался -- пользователю нужно войти заново
      await _storage.deleteAllTokens();
      return false;
    }
  }

  /// Повторить оригинальный запрос с новым токеном
  Future<Response> _retryRequest(RequestOptions requestOptions) async {
    final token = await _storage.getAccessToken();

    // Обновляем заголовок с новым токеном
    requestOptions.headers['Authorization'] = 'Bearer $token';

    // Создаём новый Dio без interceptors для повтора
    final retryDio = Dio(BaseOptions(
      baseUrl: requestOptions.baseUrl,
    ));

    return retryDio.request(
      requestOptions.path,
      data: requestOptions.data,
      queryParameters: requestOptions.queryParameters,
      options: Options(
        method: requestOptions.method,
        headers: requestOptions.headers,
      ),
    );
  }
}
```

Как это работает на практике:

```
  1. Приложение: dio.get("/medications")
  2. AuthInterceptor.onRequest: добавляет "Authorization: Bearer <старый_токен>"
  3. Сервер: "Токен истёк!" -> 401 Unauthorized
  4. AuthInterceptor.onError: ловит 401
  5. AuthInterceptor: POST /auth/refresh с refresh_token
  6. Сервер: "Вот новый access_token"
  7. AuthInterceptor: сохраняет новый токен
  8. AuthInterceptor: повторяет GET /medications с новым токеном
  9. Сервер: "Вот ваши лекарства!" -> 200 OK
  10. Ваш код получает данные, КАК БУДТО ОШИБКИ НЕ БЫЛО
```

Пользователь даже не заметит, что токен обновился. Магия!

---

## Cancel Tokens -- отмена запросов

Зачем отменять запрос? Представьте: пользователь открыл экран поиска лекарств,
начал вводить "Витамин", приложение отправило запрос на сервер. Но пользователь
передумал и нажал "Назад". Зачем ждать ответ на запрос, который уже не нужен?

```dart
// Создаём Cancel Token
final cancelToken = CancelToken();

// Передаём его в запрос
Future<void> searchMedications(String query) async {
  try {
    final response = await dio.get(
      '/medications/search',
      queryParameters: {'q': query},
      cancelToken: cancelToken,  // <-- привязываем токен отмены
    );

    // Обрабатываем результат...
  } on DioException catch (e) {
    if (e.type == DioExceptionType.cancel) {
      // Запрос был отменён -- это нормально, не показываем ошибку
      print('Поиск отменён');
    } else {
      rethrow; // Другие ошибки пробрасываем дальше
    }
  }
}

// Отменяем запрос (например, при переходе на другой экран)
void onScreenClosed() {
  cancelToken.cancel('Пользователь ушёл с экрана');
}
```

### Практический пример: поиск с debounce

```dart
class MedicationSearchNotifier extends StateNotifier<List<Medication>> {
  final Dio _dio;
  CancelToken? _cancelToken;

  MedicationSearchNotifier(this._dio) : super([]);

  /// Вызывается при каждом изменении текста в поле поиска
  Future<void> search(String query) async {
    // Отменяем предыдущий запрос (если он ещё выполняется)
    _cancelToken?.cancel('Новый поисковый запрос');

    // Создаём новый токен для нового запроса
    _cancelToken = CancelToken();

    if (query.isEmpty) {
      state = [];
      return;
    }

    try {
      final response = await _dio.get(
        '/medications/search',
        queryParameters: {'q': query},
        cancelToken: _cancelToken,
      );

      state = (response.data as List)
          .map((json) => Medication.fromJson(json))
          .toList();

    } on DioException catch (e) {
      if (e.type != DioExceptionType.cancel) {
        // Только если это НЕ отмена -- обрабатываем ошибку
        state = [];
      }
      // Если cancel -- просто игнорируем, сейчас будет новый запрос
    }
  }
}
```

---

## Таймауты

Таймауты защищают пользователя от бесконечного ожидания:

```dart
final dio = Dio(
  BaseOptions(
    baseUrl: 'http://localhost:8000/api/v1',

    // Таймаут подключения: сколько ждать, пока установится TCP-соединение
    // Обычно 5-10 секунд достаточно
    connectTimeout: const Duration(seconds: 10),

    // Таймаут получения: сколько ждать ответа от сервера
    // Для обычных запросов 10-15 секунд, для тяжёлых -- больше
    receiveTimeout: const Duration(seconds: 15),

    // Таймаут отправки: сколько ждать при отправке данных
    // Важно для загрузки файлов
    sendTimeout: const Duration(seconds: 15),
  ),
);

// Можно переопределить таймаут для конкретного запроса
// Например, загрузка большого файла может занять больше времени
final response = await dio.post(
  '/medications/import',
  data: formData,
  options: Options(
    receiveTimeout: const Duration(seconds: 60), // минута на этот запрос
  ),
);
```

---

## Загрузка файлов: FormData

Иногда нужно отправить на сервер файл (например, фото лекарства):

```dart
Future<void> uploadMedicationPhoto(int medicationId, File photo) async {
  // FormData позволяет отправлять файлы через multipart/form-data
  final formData = FormData.fromMap({
    'photo': await MultipartFile.fromFile(
      photo.path,
      filename: 'medication_$medicationId.jpg',
    ),
    'description': 'Фото упаковки',  // Можно добавлять обычные поля
  });

  final response = await dio.post(
    '/medications/$medicationId/photo',
    data: formData,
    // Отслеживаем прогресс загрузки
    onSendProgress: (sent, total) {
      final progress = (sent / total * 100).toStringAsFixed(0);
      print('Загружено: $progress%');
    },
  );
}
```

---

## Пример из IsterApp: полноценный ApiService

Теперь соберём всё вместе. Вот как выглядит настоящий HTTP-клиент в IsterApp:

```dart
import 'package:dio/dio.dart';

/// Сервис для работы с API бэкенда IsterApp
class ApiService {
  late final Dio _dio;
  final StorageService _storage;

  ApiService(this._storage) {
    _dio = Dio(
      BaseOptions(
        baseUrl: 'http://localhost:8000/api/v1',
        connectTimeout: const Duration(seconds: 10),
        receiveTimeout: const Duration(seconds: 15),
        headers: {
          'Content-Type': 'application/json',
          'Accept': 'application/json',
        },
      ),
    );

    // Добавляем interceptors в правильном порядке:
    // 1. Auth -- добавляет токен и обрабатывает 401
    _dio.interceptors.add(AuthInterceptor(_storage));
    // 2. Log -- логирует запросы (только в debug-режиме)
    assert(() {
      _dio.interceptors.add(LogInterceptor(
        requestBody: true,
        responseBody: true,
      ));
      return true;
    }());
  }

  // ---- Авторизация ----

  /// Вход в систему
  Future<Map<String, dynamic>> login(String email, String password) async {
    final response = await _dio.post(
      '/auth/login',
      data: {
        'email': email,
        'password': password,
      },
    );
    return response.data;
  }

  /// Регистрация нового пользователя
  Future<Map<String, dynamic>> register(
    String email,
    String password,
    String name,
  ) async {
    final response = await _dio.post(
      '/auth/register',
      data: {
        'email': email,
        'password': password,
        'name': name,
      },
    );
    return response.data;
  }

  // ---- Лекарства ----

  /// Получить все лекарства пользователя
  Future<List<dynamic>> getMedications({
    int limit = 20,
    int offset = 0,
    String? category,
  }) async {
    final response = await _dio.get(
      '/medications',
      queryParameters: {
        'limit': limit,
        'offset': offset,
        if (category != null) 'category': category,
      },
    );
    return response.data as List<dynamic>;
  }

  /// Получить одно лекарство по ID
  Future<Map<String, dynamic>> getMedication(int id) async {
    final response = await _dio.get('/medications/$id');
    return response.data;
  }

  /// Создать новое лекарство
  Future<Map<String, dynamic>> createMedication(
    Map<String, dynamic> data,
  ) async {
    final response = await _dio.post('/medications', data: data);
    return response.data;
  }

  /// Обновить лекарство
  Future<Map<String, dynamic>> updateMedication(
    int id,
    Map<String, dynamic> data,
  ) async {
    final response = await _dio.put('/medications/$id', data: data);
    return response.data;
  }

  /// Удалить лекарство
  Future<void> deleteMedication(int id) async {
    await _dio.delete('/medications/$id');
  }

  // ---- Приёмы (Intakes) ----

  /// Получить приёмы на сегодня
  Future<List<dynamic>> getTodayIntakes() async {
    final today = DateTime.now().toIso8601String().split('T')[0];
    final response = await _dio.get(
      '/intakes',
      queryParameters: {'date': today},
    );
    return response.data as List<dynamic>;
  }

  /// Отметить приём лекарства
  Future<Map<String, dynamic>> recordIntake(
    int medicationId, {
    String? note,
  }) async {
    final response = await _dio.post(
      '/intakes',
      data: {
        'medication_id': medicationId,
        'taken_at': DateTime.now().toIso8601String(),
        if (note != null) 'note': note,
      },
    );
    return response.data;
  }
}
```

### Использование ApiService с Riverpod

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

// Provider для ApiService -- создаётся один раз, используется везде
final apiServiceProvider = Provider<ApiService>((ref) {
  final storage = ref.watch(storageServiceProvider);
  return ApiService(storage);
});

// Пример использования в виджете
class MedicationsScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final api = ref.watch(apiServiceProvider);

    return FutureBuilder(
      future: api.getMedications(),
      builder: (context, snapshot) {
        if (snapshot.connectionState == ConnectionState.waiting) {
          return const CircularProgressIndicator();
        }
        if (snapshot.hasError) {
          return Text('Ошибка: ${snapshot.error}');
        }
        final medications = snapshot.data!;
        return ListView.builder(
          itemCount: medications.length,
          itemBuilder: (context, index) {
            return ListTile(
              title: Text(medications[index]['name']),
              subtitle: Text(medications[index]['dosage']),
            );
          },
        );
      },
    );
  }
}
```

---

## Частые ошибки

### 1. Создание нового Dio для каждого запроса

```dart
// НЕПРАВИЛЬНО: каждый раз создаётся новый Dio без настроек и interceptors
Future<void> getMedications() async {
  final dio = Dio();  // <-- Новый экземпляр без конфигурации!
  final response = await dio.get('http://localhost:8000/api/v1/medications');
}

// ПРАВИЛЬНО: используем один настроенный экземпляр
class ApiService {
  final Dio _dio;  // <-- Один экземпляр, настроенный в конструкторе
  // ...
}
```

### 2. Забывают обрабатывать ошибки

```dart
// НЕПРАВИЛЬНО: приложение упадёт при любой ошибке сети
final response = await dio.get('/medications');

// ПРАВИЛЬНО: всегда оборачиваем в try-catch
try {
  final response = await dio.get('/medications');
  // ...
} on DioException catch (e) {
  // Обрабатываем ошибку
}
```

### 3. Используют один CancelToken для нескольких запросов после отмены

```dart
// НЕПРАВИЛЬНО: после cancel() токен "мёртв" навсегда
final token = CancelToken();
token.cancel();
await dio.get('/medications', cancelToken: token); // Сразу ошибка!

// ПРАВИЛЬНО: создаём новый CancelToken для каждого нового запроса
CancelToken? _token;

void search(String query) {
  _token?.cancel();           // отменяем старый
  _token = CancelToken();     // создаём новый
  dio.get('/search', cancelToken: _token);
}
```

### 4. Refresh token в том же Dio (бесконечный цикл)

```dart
// НЕПРАВИЛЬНО: refresh-запрос пойдёт через тот же interceptor,
// если вернёт 401 -- опять refresh, и так по кругу!
onError: (err, handler) async {
  if (err.response?.statusCode == 401) {
    await _dio.post('/auth/refresh');  // <-- тот же _dio с interceptors!
  }
}

// ПРАВИЛЬНО: отдельный Dio для refresh без interceptors
final refreshDio = Dio(BaseOptions(baseUrl: '...'));
await refreshDio.post('/auth/refresh');  // <-- чистый Dio
```

### 5. Не задают таймауты

```dart
// НЕПРАВИЛЬНО: пользователь ждёт вечно при проблемах с сетью
final dio = Dio(BaseOptions(baseUrl: 'http://localhost:8000/api/v1'));

// ПРАВИЛЬНО: всегда задаём разумные таймауты
final dio = Dio(BaseOptions(
  baseUrl: 'http://localhost:8000/api/v1',
  connectTimeout: const Duration(seconds: 10),
  receiveTimeout: const Duration(seconds: 15),
));
```

---

## Практика

### Задание 1: Базовые запросы

Создайте класс `UserApiService` с методами:
- `getProfile()` -- GET /users/me
- `updateProfile(String name, String email)` -- PUT /users/me
- `deleteAccount()` -- DELETE /users/me

Каждый метод должен правильно обрабатывать ошибки и возвращать данные.

### Задание 2: Поиск с отменой

Реализуйте поиск лекарств с автоматической отменой предыдущего запроса:
- При каждом новом вводе текста предыдущий запрос отменяется
- Пустой запрос сразу возвращает пустой список (без обращения к серверу)
- Ошибки cancel не показываются пользователю

### Задание 3: Кастомный Interceptor

Напишите `RetryInterceptor`, который:
- При ошибках connectionTimeout и receiveTimeout повторяет запрос
- Максимум 3 попытки
- Между попытками ждёт 1, 2, 4 секунды (exponential backoff)
- Логирует каждую попытку

### Задание 4: Interceptor для мониторинга

Напишите `MetricsInterceptor`, который:
- Замеряет время выполнения каждого запроса (от onRequest до onResponse)
- Печатает: `[GET /medications] 245ms -- 200 OK`
- При ошибках: `[POST /intakes] 5023ms -- TIMEOUT`

### Задание 5: Полный ApiService

Расширьте `ApiService` из примера выше. Добавьте:
- Метод `searchMedications(String query)` с CancelToken
- Метод `uploadPhoto(int medicationId, File file)` с прогрессом
- Метод `getIntakeHistory(DateTime from, DateTime to)` с пагинацией

---

## Что дальше

В этой главе мы разобрали Dio -- мощный HTTP-клиент, который станет основой
сетевого слоя IsterApp. Вы узнали, как:

- Создавать и настраивать Dio
- Выполнять все типы HTTP-запросов
- Обрабатывать ошибки по-человечески
- Использовать Interceptors для авторизации и логирования
- Отменять ненужные запросы

В следующей главе мы пойдём дальше: **Интеграция с Backend API**. Мы разберём,
как правильно организовать сервисный слой, как маппить JSON в Dart-модели,
как обрабатывать разные типы ответов от сервера FastAPI и как выстроить
надёжную архитектуру общения между мобильным приложением и бэкендом.

Dio -- это транспорт. А в следующей главе мы научимся правильно упаковывать
и распаковывать грузы, которые этот транспорт перевозит.
