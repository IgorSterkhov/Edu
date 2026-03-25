# Интеграция мобильного приложения с Backend API

## Что вы узнаете

- Как спланировать интеграцию мобильного приложения с серверным API
- Что такое API contract и зачем он нужен
- Как организовать сервисный слой (ApiService) как единую точку доступа
- Как маппить JSON в Dart-модели и обратно (fromJson / toJson)
- Как использовать json_serializable и freezed для автогенерации кода
- Как обрабатывать разные типы ответов: успех, валидация, ошибки сервера
- Как реализовать пагинацию, поиск и фильтрацию
- Как загружать файлы на сервер
- Как реализовать retry-стратегию при сбоях сети
- Как это всё работает в реальном проекте IsterApp

---

## Простыми словами

### Аналогия: Переговоры между двумя офисами

Представьте, что ваше мобильное приложение -- это офис продаж в Москве,
а бэкенд -- это головной офис в Петербурге. Им нужно постоянно обмениваться
информацией: заказами, отчётами, документами.

```
  ОФИС ПРОДАЖ (Flutter)              ГОЛОВНОЙ ОФИС (FastAPI)
  +--------------------+             +--------------------+
  |                    |             |                    |
  | Менеджеры          |  документы  | Бухгалтерия        |
  | (экраны)           | <========> | База данных         |
  |                    |  по почте  | Логика              |
  | Секретарь          |             |                    |
  | (ApiService)       |             | Секретарь           |
  |                    |             | (FastAPI роуты)     |
  +--------------------+             +--------------------+
```

Чтобы офисы могли нормально работать, им нужно договориться:

1. **Формат документов** -- все документы в формате JSON (а не PDF, Excel или
   записки на салфетке). Это API contract.

2. **Адреса отделов** -- бухгалтерия по адресу `/api/v1/medications`,
   отдел кадров по `/api/v1/users`. Это endpoints.

3. **Типы запросов** -- "Пришлите отчёт" (GET), "Примите заявку" (POST),
   "Исправьте документ" (PUT), "Уничтожьте документ" (DELETE).

4. **Что делать при ошибках** -- "Документ заполнен неправильно" (422),
   "У вас нет допуска" (401), "Такого отдела нет" (404).

5. **Секретарь** -- в каждом офисе есть секретарь, который принимает все
   входящие и исходящие документы. В Flutter это **ApiService** -- единственный
   человек, через которого проходит вся переписка с головным офисом.

Менеджер не звонит напрямую в бухгалтерию другого города. Он даёт документ
секретарю, а секретарь уже знает, куда отправить, в каком формате, и что
делать, если пришёл отказ.

---

## Планирование интеграции

### Шаг 1: Изучите API документацию

Прежде чем писать код, нужно понять, с чем вы работаете. FastAPI автоматически
генерирует документацию (Swagger UI):

```
  http://localhost:8000/docs     <-- интерактивная документация
  http://localhost:8000/redoc    <-- альтернативный формат
```

Из документации вы узнаете:
- Какие endpoints доступны (URL + HTTP метод)
- Какие параметры принимает каждый endpoint
- Какой формат ответа (JSON-схема)
- Какие ошибки возможны

### Шаг 2: Определите API contract

API contract -- это "договор" между фронтендом и бэкендом. Например:

```
  Endpoint: GET /api/v1/medications
  Описание: Получить список лекарств текущего пользователя

  Query Parameters:
    - limit (int, default=20) -- количество записей
    - offset (int, default=0) -- смещение
    - category (string, optional) -- фильтр по категории
    - search (string, optional) -- поиск по названию

  Headers:
    - Authorization: Bearer <access_token>

  Response 200:
    [
      {
        "id": 1,
        "name": "Витамин D3",
        "dosage": "2000 МЕ",
        "category": "vitamin",
        "instructions": "Принимать утром после еды",
        "quantity_in_package": 60,
        "created_at": "2025-01-15T10:30:00Z"
      }
    ]

  Response 401: {"detail": "Not authenticated"}
  Response 500: {"detail": "Internal server error"}
```

### Шаг 3: Создайте Dart-модели

На основе JSON-схемы создаются Dart-классы. Они описывают структуру данных,
с которыми работает приложение.

### Шаг 4: Реализуйте сервисный слой

ApiService -- класс, который инкапсулирует все запросы к API.

### Шаг 5: Подключите к UI через Riverpod

Провайдеры связывают ApiService с виджетами.

```
  Архитектура слоёв:

  +------------------------------------------+
  |            UI (Виджеты)                  |
  |  MedicationsScreen, IntakeScreen, ...    |
  +------------------------------------------+
       |                        ^
       | вызывает               | данные
       v                        |
  +------------------------------------------+
  |         State Management (Riverpod)      |
  |  medicationsProvider, intakesProvider     |
  +------------------------------------------+
       |                        ^
       | вызывает               | модели
       v                        |
  +------------------------------------------+
  |           Сервисный слой                 |
  |  ApiService (Dio внутри)                 |
  +------------------------------------------+
       |                        ^
       | HTTP запросы           | JSON
       v                        |
  +------------------------------------------+
  |           Backend (FastAPI)              |
  |  http://localhost:8000/api/v1            |
  +------------------------------------------+
```

---

## Маппинг JSON в Dart-модели

### Проблема: работа с Map<String, dynamic>

Без моделей данные приходят как `Map<String, dynamic>` -- мешанина без типизации:

```dart
// Так работать БОЛЬНО:
final response = await dio.get('/medications');
final data = response.data[0]; // dynamic -- что внутри?

// Опечатка в ключе -- узнаете только в runtime
final name = data['nmae']; // null, а не ошибка компиляции!

// Нет подсказок от IDE
// Нет автодополнения
// Нет проверки типов
```

### Решение: Dart-модели с fromJson / toJson

```dart
/// Модель лекарства -- строго типизированная
class Medication {
  final int id;
  final String name;
  final String dosage;
  final String? category;         // nullable -- может отсутствовать
  final String? instructions;
  final int? quantityInPackage;
  final DateTime createdAt;

  const Medication({
    required this.id,
    required this.name,
    required this.dosage,
    this.category,
    this.instructions,
    this.quantityInPackage,
    required this.createdAt,
  });

  /// Создаёт объект из JSON (Map)
  /// Вызывается при получении данных с сервера
  factory Medication.fromJson(Map<String, dynamic> json) {
    return Medication(
      id: json['id'] as int,
      name: json['name'] as String,
      dosage: json['dosage'] as String,
      category: json['category'] as String?,
      instructions: json['instructions'] as String?,
      quantityInPackage: json['quantity_in_package'] as int?,
      createdAt: DateTime.parse(json['created_at'] as String),
    );
  }

  /// Преобразует объект в JSON (Map)
  /// Вызывается при отправке данных на сервер
  Map<String, dynamic> toJson() {
    return {
      'id': id,
      'name': name,
      'dosage': dosage,
      'category': category,
      'instructions': instructions,
      'quantity_in_package': quantityInPackage,
      'created_at': createdAt.toIso8601String(),
    };
  }

  @override
  String toString() => 'Medication(id: $id, name: $name, dosage: $dosage)';
}
```

Теперь работать с данными -- одно удовольствие:

```dart
// Получаем JSON с сервера
final response = await dio.get('/medications');
final rawList = response.data as List<dynamic>;

// Превращаем JSON в типизированные объекты
final medications = rawList
    .map((json) => Medication.fromJson(json as Map<String, dynamic>))
    .toList();

// Теперь IDE подсказывает поля, компилятор проверяет типы
for (final med in medications) {
  print(med.name);       // String -- точно строка
  print(med.dosage);     // String -- точно строка
  print(med.createdAt);  // DateTime -- можно сравнивать, форматировать
}
```

### Модели для создания и обновления

Часто для создания и чтения используют разные модели. При создании у нас
нет `id` и `created_at` -- их назначает сервер:

```dart
/// Данные для создания нового лекарства
/// (без id и created_at -- их создаст сервер)
class CreateMedicationRequest {
  final String name;
  final String dosage;
  final String? category;
  final String? instructions;
  final int? quantityInPackage;

  const CreateMedicationRequest({
    required this.name,
    required this.dosage,
    this.category,
    this.instructions,
    this.quantityInPackage,
  });

  Map<String, dynamic> toJson() {
    return {
      'name': name,
      'dosage': dosage,
      if (category != null) 'category': category,
      if (instructions != null) 'instructions': instructions,
      if (quantityInPackage != null) 'quantity_in_package': quantityInPackage,
    };
  }
}

/// Данные для обновления лекарства (все поля опциональны)
class UpdateMedicationRequest {
  final String? name;
  final String? dosage;
  final String? category;
  final String? instructions;
  final int? quantityInPackage;

  const UpdateMedicationRequest({
    this.name,
    this.dosage,
    this.category,
    this.instructions,
    this.quantityInPackage,
  });

  Map<String, dynamic> toJson() {
    return {
      if (name != null) 'name': name,
      if (dosage != null) 'dosage': dosage,
      if (category != null) 'category': category,
      if (instructions != null) 'instructions': instructions,
      if (quantityInPackage != null) 'quantity_in_package': quantityInPackage,
    };
  }
}
```

---

## Автогенерация кода: json_serializable и freezed

Писать `fromJson` / `toJson` вручную для каждой модели -- утомительно
и чревато ошибками. Есть два популярных подхода к автогенерации.

### Подход 1: json_serializable

```yaml
# pubspec.yaml
dependencies:
  json_annotation: ^4.8.1

dev_dependencies:
  build_runner: ^2.4.0
  json_serializable: ^6.7.0
```

```dart
import 'package:json_annotation/json_annotation.dart';

// Этот файл будет сгенерирован автоматически
part 'medication.g.dart';

/// Модель лекарства с автогенерацией JSON-маппинга
@JsonSerializable()
class Medication {
  final int id;
  final String name;
  final String dosage;
  final String? category;
  final String? instructions;

  // Аннотация говорит: в JSON это поле называется "quantity_in_package"
  // а в Dart -- quantityInPackage (camelCase)
  @JsonKey(name: 'quantity_in_package')
  final int? quantityInPackage;

  @JsonKey(name: 'created_at')
  final DateTime createdAt;

  const Medication({
    required this.id,
    required this.name,
    required this.dosage,
    this.category,
    this.instructions,
    this.quantityInPackage,
    required this.createdAt,
  });

  // Эти методы реализуются в сгенерированном файле medication.g.dart
  factory Medication.fromJson(Map<String, dynamic> json) =>
      _$MedicationFromJson(json);

  Map<String, dynamic> toJson() => _$MedicationToJson(this);
}
```

Запускаем генерацию кода:

```bash
# Однократная генерация
flutter pub run build_runner build

# Или в режиме наблюдения (автоматически при изменениях)
flutter pub run build_runner watch
```

После этого появится файл `medication.g.dart` с реализацией `fromJson` и `toJson`.

### Подход 2: freezed (рекомендуемый)

freezed -- более мощный инструмент. Он генерирует не только JSON-маппинг,
но и `copyWith`, `==`, `hashCode`, `toString`, а также поддерживает
union-типы (sealed classes).

```yaml
# pubspec.yaml
dependencies:
  freezed_annotation: ^2.4.1
  json_annotation: ^4.8.1

dev_dependencies:
  build_runner: ^2.4.0
  freezed: ^2.4.5
  json_serializable: ^6.7.0
```

```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'medication.freezed.dart';
part 'medication.g.dart';

/// Модель лекарства с freezed -- максимум возможностей
@freezed
class Medication with _$Medication {
  const factory Medication({
    required int id,
    required String name,
    required String dosage,
    String? category,
    String? instructions,
    @JsonKey(name: 'quantity_in_package') int? quantityInPackage,
    @JsonKey(name: 'created_at') required DateTime createdAt,
  }) = _Medication;

  factory Medication.fromJson(Map<String, dynamic> json) =>
      _$MedicationFromJson(json);
}
```

Что вы получаете бесплатно:

```dart
final med = Medication(
  id: 1,
  name: 'Витамин D3',
  dosage: '2000 МЕ',
  createdAt: DateTime.now(),
);

// copyWith -- создаёт копию с изменёнными полями
// (Без freezed пришлось бы писать руками)
final updated = med.copyWith(dosage: '4000 МЕ');
print(updated.dosage); // "4000 МЕ"
print(updated.name);   // "Витамин D3" -- остальные поля не изменились

// Сравнение по значению (а не по ссылке)
final med2 = Medication(id: 1, name: 'Витамин D3', dosage: '2000 МЕ',
    createdAt: med.createdAt);
print(med == med2); // true (без freezed было бы false!)

// toString -- читаемый вывод
print(med); // Medication(id: 1, name: Витамин D3, dosage: 2000 МЕ, ...)
```

### freezed для запросов создания/обновления

```dart
@freezed
class CreateMedicationRequest with _$CreateMedicationRequest {
  const factory CreateMedicationRequest({
    required String name,
    required String dosage,
    String? category,
    String? instructions,
    @JsonKey(name: 'quantity_in_package') int? quantityInPackage,
  }) = _CreateMedicationRequest;

  factory CreateMedicationRequest.fromJson(Map<String, dynamic> json) =>
      _$CreateMedicationRequestFromJson(json);
}
```

---

## Сервисный слой: типизированный ApiService

Теперь обновим ApiService, чтобы он работал с типизированными моделями:

```dart
import 'package:dio/dio.dart';

/// Типизированный сервис для работы с API IsterApp
///
/// Все методы принимают и возвращают Dart-модели,
/// а не сырой JSON. Это единственное место, где происходит
/// маппинг JSON <-> Dart.
class ApiService {
  final Dio _dio;

  ApiService(this._dio);

  // ==========================================
  //                АВТОРИЗАЦИЯ
  // ==========================================

  /// Вход в систему. Возвращает пару токенов.
  Future<AuthTokens> login(String email, String password) async {
    final response = await _dio.post(
      '/auth/login',
      data: {'email': email, 'password': password},
    );
    return AuthTokens.fromJson(response.data);
  }

  /// Регистрация нового пользователя
  Future<AuthTokens> register(RegisterRequest request) async {
    final response = await _dio.post(
      '/auth/register',
      data: request.toJson(),
    );
    return AuthTokens.fromJson(response.data);
  }

  // ==========================================
  //               ЛЕКАРСТВА
  // ==========================================

  /// Получить список лекарств с пагинацией и фильтрацией
  Future<PaginatedResponse<Medication>> getMedications({
    int limit = 20,
    int offset = 0,
    String? category,
    String? search,
  }) async {
    final response = await _dio.get(
      '/medications',
      queryParameters: {
        'limit': limit,
        'offset': offset,
        if (category != null) 'category': category,
        if (search != null) 'search': search,
      },
    );

    // Сервер возвращает: {"items": [...], "total": 42}
    return PaginatedResponse.fromJson(
      response.data,
      (json) => Medication.fromJson(json as Map<String, dynamic>),
    );
  }

  /// Получить лекарство по ID
  Future<Medication> getMedication(int id) async {
    final response = await _dio.get('/medications/$id');
    return Medication.fromJson(response.data);
  }

  /// Создать новое лекарство
  Future<Medication> createMedication(CreateMedicationRequest request) async {
    final response = await _dio.post(
      '/medications',
      data: request.toJson(),
    );
    return Medication.fromJson(response.data);
  }

  /// Обновить лекарство
  Future<Medication> updateMedication(
    int id,
    UpdateMedicationRequest request,
  ) async {
    final response = await _dio.put(
      '/medications/$id',
      data: request.toJson(),
    );
    return Medication.fromJson(response.data);
  }

  /// Удалить лекарство
  Future<void> deleteMedication(int id) async {
    await _dio.delete('/medications/$id');
  }

  // ==========================================
  //                 ПРИЁМЫ
  // ==========================================

  /// Получить приёмы на сегодня
  Future<List<Intake>> getTodayIntakes() async {
    final today = DateTime.now().toIso8601String().split('T')[0];
    final response = await _dio.get(
      '/intakes',
      queryParameters: {'date': today},
    );

    final rawList = response.data as List<dynamic>;
    return rawList
        .map((json) => Intake.fromJson(json as Map<String, dynamic>))
        .toList();
  }

  /// Отметить приём лекарства
  Future<Intake> recordIntake(RecordIntakeRequest request) async {
    final response = await _dio.post(
      '/intakes',
      data: request.toJson(),
    );
    return Intake.fromJson(response.data);
  }

  /// Получить историю приёмов за период
  Future<PaginatedResponse<Intake>> getIntakeHistory({
    required DateTime from,
    required DateTime to,
    int limit = 50,
    int offset = 0,
  }) async {
    final response = await _dio.get(
      '/intakes/history',
      queryParameters: {
        'from': from.toIso8601String().split('T')[0],
        'to': to.toIso8601String().split('T')[0],
        'limit': limit,
        'offset': offset,
      },
    );

    return PaginatedResponse.fromJson(
      response.data,
      (json) => Intake.fromJson(json as Map<String, dynamic>),
    );
  }
}
```

---

## Обработка ответов сервера

### Успешные ответы

```
  Код   | Значение        | Когда используется
  ------|-----------------|------------------------------------
  200   | OK              | GET, PUT -- данные получены/обновлены
  201   | Created         | POST -- новый ресурс создан
  204   | No Content      | DELETE -- ресурс удалён (тело пустое)
```

### Ошибки валидации (422)

FastAPI возвращает подробные ошибки валидации:

```json
{
  "detail": [
    {
      "loc": ["body", "name"],
      "msg": "field required",
      "type": "value_error.missing"
    },
    {
      "loc": ["body", "dosage"],
      "msg": "ensure this value has at least 1 character",
      "type": "value_error"
    }
  ]
}
```

Разбираем эти ошибки в Dart:

```dart
/// Модель ошибки валидации от FastAPI
class ValidationError {
  final List<String> location;  // где ошибка (["body", "name"])
  final String message;          // что не так
  final String type;             // тип ошибки

  ValidationError({
    required this.location,
    required this.message,
    required this.type,
  });

  factory ValidationError.fromJson(Map<String, dynamic> json) {
    return ValidationError(
      location: (json['loc'] as List).map((e) => e.toString()).toList(),
      message: json['msg'] as String,
      type: json['type'] as String,
    );
  }

  /// Имя поля, в котором ошибка (последний элемент location)
  String get fieldName => location.last;
}

/// Парсинг ошибок валидации из ответа FastAPI
List<ValidationError> parseValidationErrors(dynamic responseData) {
  if (responseData is Map && responseData.containsKey('detail')) {
    final detail = responseData['detail'];
    if (detail is List) {
      return detail
          .map((e) => ValidationError.fromJson(e as Map<String, dynamic>))
          .toList();
    }
  }
  return [];
}
```

### Обёртка для результатов API

Чтобы не разбрасывать try-catch по всему коду, создадим обёртку:

```dart
/// Результат API вызова: либо данные, либо ошибка
/// Это паттерн "Result type" -- очень популярный в Flutter
sealed class ApiResult<T> {
  const ApiResult();
}

class ApiSuccess<T> extends ApiResult<T> {
  final T data;
  const ApiSuccess(this.data);
}

class ApiError<T> extends ApiResult<T> {
  final String message;
  final int? statusCode;
  final List<ValidationError> validationErrors;

  const ApiError({
    required this.message,
    this.statusCode,
    this.validationErrors = const [],
  });
}

// С freezed это было бы элегантнее:
// @freezed
// sealed class ApiResult<T> with _$ApiResult<T> {
//   const factory ApiResult.success(T data) = ApiSuccess;
//   const factory ApiResult.error({
//     required String message,
//     int? statusCode,
//     @Default([]) List<ValidationError> validationErrors,
//   }) = ApiError;
// }
```

### Безопасные вызовы API

```dart
/// Оборачивает вызов API в try-catch и возвращает ApiResult
Future<ApiResult<T>> safeApiCall<T>(Future<T> Function() apiCall) async {
  try {
    final result = await apiCall();
    return ApiSuccess(result);
  } on DioException catch (e) {
    // Ошибки сети и HTTP
    if (e.type == DioExceptionType.badResponse) {
      final statusCode = e.response?.statusCode;

      // Ошибки валидации от FastAPI
      if (statusCode == 422) {
        final errors = parseValidationErrors(e.response?.data);
        return ApiError(
          message: 'Проверьте введённые данные',
          statusCode: statusCode,
          validationErrors: errors,
        );
      }

      // Другие HTTP ошибки
      final detail = e.response?.data is Map
          ? e.response?.data['detail'] ?? 'Неизвестная ошибка'
          : 'Ошибка сервера';

      return ApiError(
        message: detail.toString(),
        statusCode: statusCode,
      );
    }

    // Ошибки сети
    if (e.type == DioExceptionType.connectionError ||
        e.type == DioExceptionType.connectionTimeout) {
      return const ApiError(message: 'Нет подключения к серверу');
    }

    return ApiError(message: e.message ?? 'Неизвестная ошибка');
  } catch (e) {
    // Любые другие ошибки (парсинг, логика и т.д.)
    return ApiError(message: 'Произошла непредвиденная ошибка');
  }
}
```

Использование:

```dart
// Вместо try-catch в каждом месте:
final result = await safeApiCall(() => apiService.getMedications());

switch (result) {
  case ApiSuccess(:final data):
    // Показываем список лекарств
    state = MedicationsLoaded(data.items);

  case ApiError(:final message, :final validationErrors):
    if (validationErrors.isNotEmpty) {
      // Показываем ошибки валидации у полей формы
      state = MedicationsValidationError(validationErrors);
    } else {
      // Показываем общую ошибку
      state = MedicationsError(message);
    }
}
```

---

## Пагинация

Когда данных много (сотни лекарств, тысячи записей приёмов), сервер
не отдаёт всё сразу. Он отдаёт порциями -- это называется **пагинация**.

### Offset / Limit пагинация

Самый простой вариант. Используется в IsterApp.

```
  Запрос 1: GET /medications?limit=20&offset=0   -> записи 1-20
  Запрос 2: GET /medications?limit=20&offset=20  -> записи 21-40
  Запрос 3: GET /medications?limit=20&offset=40  -> записи 41-60
```

```dart
/// Ответ с пагинацией
class PaginatedResponse<T> {
  final List<T> items;   // данные текущей страницы
  final int total;       // сколько всего записей
  final int limit;       // сколько запросили
  final int offset;      // с какой начали

  const PaginatedResponse({
    required this.items,
    required this.total,
    required this.limit,
    required this.offset,
  });

  /// Есть ли ещё записи после текущей страницы?
  bool get hasMore => offset + items.length < total;

  /// Offset для следующей страницы
  int get nextOffset => offset + limit;

  /// Создаёт из JSON. Принимает функцию для парсинга элементов.
  factory PaginatedResponse.fromJson(
    Map<String, dynamic> json,
    T Function(Object? json) fromJsonT,
  ) {
    return PaginatedResponse(
      items: (json['items'] as List).map(fromJsonT).toList(),
      total: json['total'] as int,
      limit: json['limit'] as int? ?? 20,
      offset: json['offset'] as int? ?? 0,
    );
  }
}
```

### Бесконечная прокрутка (Infinite Scroll)

```dart
/// Notifier для списка лекарств с подгрузкой
class MedicationsNotifier extends StateNotifier<MedicationsState> {
  final ApiService _api;
  static const _pageSize = 20;

  MedicationsNotifier(this._api) : super(const MedicationsState()) {
    loadFirst();
  }

  /// Загрузить первую страницу
  Future<void> loadFirst() async {
    state = state.copyWith(isLoading: true, error: null);

    final result = await safeApiCall(
      () => _api.getMedications(limit: _pageSize, offset: 0),
    );

    switch (result) {
      case ApiSuccess(:final data):
        state = state.copyWith(
          medications: data.items,
          hasMore: data.hasMore,
          isLoading: false,
          currentOffset: data.items.length,
        );
      case ApiError(:final message):
        state = state.copyWith(isLoading: false, error: message);
    }
  }

  /// Загрузить следующую страницу (вызывается при скролле вниз)
  Future<void> loadMore() async {
    // Не загружаем, если уже загружаем или нечего загружать
    if (state.isLoadingMore || !state.hasMore) return;

    state = state.copyWith(isLoadingMore: true);

    final result = await safeApiCall(
      () => _api.getMedications(
        limit: _pageSize,
        offset: state.currentOffset,
      ),
    );

    switch (result) {
      case ApiSuccess(:final data):
        state = state.copyWith(
          // Добавляем новые записи к существующим
          medications: [...state.medications, ...data.items],
          hasMore: data.hasMore,
          isLoadingMore: false,
          currentOffset: state.currentOffset + data.items.length,
        );
      case ApiError(:final message):
        state = state.copyWith(isLoadingMore: false, error: message);
    }
  }
}
```

### Cursor-based пагинация (для справки)

Более надёжный вариант -- вместо offset используется "курсор" (обычно ID
последнего элемента). Не зависит от добавления/удаления записей между
запросами. Но наш FastAPI бэкенд использует offset/limit, так что
cursor-based пагинацию мы просто упоминаем для общего развития.

```
  Запрос 1: GET /medications?limit=20                -> записи, cursor="abc123"
  Запрос 2: GET /medications?limit=20&cursor=abc123  -> следующие записи
```

---

## Поиск и фильтрация

```dart
/// Получить лекарства с фильтрацией
///
/// Все параметры опциональны -- если не указаны, возвращаются все записи
Future<PaginatedResponse<Medication>> getMedications({
  int limit = 20,
  int offset = 0,
  String? category,   // "vitamin", "supplement", "medicine"
  String? search,     // поиск по названию
  String? sortBy,     // "name", "created_at"
  String? sortOrder,  // "asc", "desc"
}) async {
  final response = await _dio.get(
    '/medications',
    queryParameters: {
      'limit': limit,
      'offset': offset,
      // Добавляем только непустые параметры
      if (category != null) 'category': category,
      if (search != null && search.isNotEmpty) 'search': search,
      if (sortBy != null) 'sort_by': sortBy,
      if (sortOrder != null) 'sort_order': sortOrder,
    },
  );

  return PaginatedResponse.fromJson(
    response.data,
    (json) => Medication.fromJson(json as Map<String, dynamic>),
  );
}

// Использование:

// Все витамины, отсортированные по имени
final vitamins = await api.getMedications(
  category: 'vitamin',
  sortBy: 'name',
  sortOrder: 'asc',
);

// Поиск по названию
final searchResult = await api.getMedications(
  search: 'омега',
);
```

---

## Загрузка файлов

Загрузка фотографий лекарств через multipart/form-data:

```dart
import 'dart:io';
import 'package:dio/dio.dart';

/// Загрузить фото лекарства
Future<String> uploadMedicationPhoto(
  int medicationId,
  File photoFile,
) async {
  // Проверяем размер файла (не больше 5 МБ)
  final fileSize = await photoFile.length();
  if (fileSize > 5 * 1024 * 1024) {
    throw Exception('Файл слишком большой. Максимум 5 МБ.');
  }

  // Создаём FormData с файлом
  final formData = FormData.fromMap({
    'file': await MultipartFile.fromFile(
      photoFile.path,
      filename: 'medication_$medicationId.jpg',
      // contentType: MediaType('image', 'jpeg'), // если нужно указать тип
    ),
  });

  final response = await _dio.post(
    '/medications/$medicationId/photo',
    data: formData,
    options: Options(
      // Для загрузки файлов Content-Type устанавливается автоматически
      // (multipart/form-data с boundary)
      receiveTimeout: const Duration(seconds: 60),
    ),
    // Отслеживание прогресса загрузки
    onSendProgress: (sent, total) {
      final percent = (sent / total * 100).toStringAsFixed(0);
      print('Загрузка: $percent%');
      // В реальном приложении обновляем UI через state management
    },
  );

  // Сервер возвращает URL загруженного фото
  return response.data['photo_url'] as String;
}
```

---

## Retry-стратегия при сбоях сети

Интернет бывает нестабильным. Хороший клиент должен уметь повторять
запросы при временных сбоях:

```dart
import 'package:dio/dio.dart';

/// Interceptor для автоматического повтора запросов при сбоях сети
class RetryInterceptor extends Interceptor {
  final Dio _dio;
  final int maxRetries;
  final Duration initialDelay;

  RetryInterceptor({
    required Dio dio,
    this.maxRetries = 3,
    this.initialDelay = const Duration(seconds: 1),
  }) : _dio = dio;

  @override
  void onError(DioException err, ErrorInterceptorHandler handler) async {
    // Повторяем только при ошибках сети (не при 4xx/5xx)
    if (!_shouldRetry(err)) {
      handler.next(err);
      return;
    }

    // Получаем текущую попытку из extras
    final attempt = (err.requestOptions.extra['retry_attempt'] as int?) ?? 0;

    if (attempt >= maxRetries) {
      // Исчерпали все попытки
      print('[Retry] Все $maxRetries попыток исчерпаны для '
          '${err.requestOptions.uri}');
      handler.next(err);
      return;
    }

    // Exponential backoff: 1с, 2с, 4с, 8с...
    final delay = initialDelay * (1 << attempt);
    print('[Retry] Попытка ${attempt + 1}/$maxRetries через '
        '${delay.inSeconds}с для ${err.requestOptions.uri}');

    await Future.delayed(delay);

    try {
      // Увеличиваем счётчик попыток
      err.requestOptions.extra['retry_attempt'] = attempt + 1;

      // Повторяем запрос
      final response = await _dio.request(
        err.requestOptions.path,
        data: err.requestOptions.data,
        queryParameters: err.requestOptions.queryParameters,
        options: Options(
          method: err.requestOptions.method,
          headers: err.requestOptions.headers,
          extra: err.requestOptions.extra,
        ),
      );

      handler.resolve(response);
    } on DioException catch (retryError) {
      handler.next(retryError);
    }
  }

  /// Определяет, нужно ли повторять запрос
  bool _shouldRetry(DioException err) {
    return err.type == DioExceptionType.connectionTimeout ||
        err.type == DioExceptionType.receiveTimeout ||
        err.type == DioExceptionType.connectionError ||
        // Retry при 502, 503, 504 (временные проблемы сервера)
        (err.response?.statusCode != null &&
            [502, 503, 504].contains(err.response!.statusCode));
  }
}
```

Подключаем:

```dart
final dio = Dio(BaseOptions(baseUrl: 'http://localhost:8000/api/v1'));
dio.interceptors.add(RetryInterceptor(dio: dio, maxRetries: 3));
```

---

## Пример из IsterApp: полный сервисный слой

### Диаграмма взаимодействия

```
  +-----------------------------------------------+
  |              MedicationsScreen                 |
  |  (виджет -- только отображение)                |
  +-----------------------------------------------+
       |  ref.watch(medicationsProvider)
       v
  +-----------------------------------------------+
  |         MedicationsNotifier (Riverpod)        |
  |  (управляет состоянием, вызывает ApiService)  |
  +-----------------------------------------------+
       |  apiService.getMedications()
       v
  +-----------------------------------------------+
  |              ApiService                        |
  |  (маппинг JSON <-> модели, вызывает Dio)      |
  +-----------------------------------------------+
       |  dio.get("/medications")
       v
  +-----------------------------------------------+
  |              Dio + Interceptors                |
  |  AuthInterceptor -> RetryInterceptor -> Log   |
  +-----------------------------------------------+
       |  HTTP GET
       v
  +-----------------------------------------------+
  |       FastAPI Backend                          |
  |  http://localhost:8000/api/v1/medications      |
  +-----------------------------------------------+
```

### Модели данных

```dart
// models/medication.dart
@freezed
class Medication with _$Medication {
  const factory Medication({
    required int id,
    required String name,
    required String dosage,
    String? category,
    String? instructions,
    @JsonKey(name: 'quantity_in_package') int? quantityInPackage,
    @JsonKey(name: 'created_at') required DateTime createdAt,
  }) = _Medication;

  factory Medication.fromJson(Map<String, dynamic> json) =>
      _$MedicationFromJson(json);
}

// models/intake.dart
@freezed
class Intake with _$Intake {
  const factory Intake({
    required int id,
    @JsonKey(name: 'medication_id') required int medicationId,
    @JsonKey(name: 'medication_name') required String medicationName,
    @JsonKey(name: 'taken_at') required DateTime takenAt,
    String? note,
    @JsonKey(name: 'dosage_taken') String? dosageTaken,
  }) = _Intake;

  factory Intake.fromJson(Map<String, dynamic> json) =>
      _$IntakeFromJson(json);
}

// models/auth_tokens.dart
@freezed
class AuthTokens with _$AuthTokens {
  const factory AuthTokens({
    @JsonKey(name: 'access_token') required String accessToken,
    @JsonKey(name: 'refresh_token') required String refreshToken,
    @JsonKey(name: 'token_type') required String tokenType,
  }) = _AuthTokens;

  factory AuthTokens.fromJson(Map<String, dynamic> json) =>
      _$AuthTokensFromJson(json);
}
```

### Riverpod Providers

```dart
// providers/api_providers.dart

/// Provider для Dio (настроенный экземпляр)
final dioProvider = Provider<Dio>((ref) {
  final storage = ref.watch(storageServiceProvider);

  final dio = Dio(BaseOptions(
    baseUrl: 'http://localhost:8000/api/v1',
    connectTimeout: const Duration(seconds: 10),
    receiveTimeout: const Duration(seconds: 15),
    headers: {'Content-Type': 'application/json'},
  ));

  dio.interceptors.addAll([
    AuthInterceptor(storage),
    RetryInterceptor(dio: dio),
  ]);

  return dio;
});

/// Provider для ApiService
final apiServiceProvider = Provider<ApiService>((ref) {
  final dio = ref.watch(dioProvider);
  return ApiService(dio);
});

/// Provider для списка лекарств
final medicationsProvider = StateNotifierProvider<
    MedicationsNotifier, MedicationsState>((ref) {
  final api = ref.watch(apiServiceProvider);
  return MedicationsNotifier(api);
});

/// Provider для сегодняшних приёмов
final todayIntakesProvider = FutureProvider<List<Intake>>((ref) async {
  final api = ref.watch(apiServiceProvider);
  return api.getTodayIntakes();
});
```

---

## Частые ошибки

### 1. Не конвертируют snake_case в camelCase

```dart
// НЕПРАВИЛЬНО: В Dart принято camelCase, в Python/JSON -- snake_case
class Medication {
  final int quantity_in_package;  // <-- не Dart-стиль
}

// ПРАВИЛЬНО: Используем @JsonKey для маппинга
class Medication {
  @JsonKey(name: 'quantity_in_package')
  final int quantityInPackage;  // <-- Dart-стиль
}
```

### 2. Не обрабатывают null в JSON

```dart
// НЕПРАВИЛЬНО: если instructions == null, приложение упадёт
factory Medication.fromJson(Map<String, dynamic> json) {
  return Medication(
    instructions: json['instructions'] as String,  // CRASH если null!
  );
}

// ПРАВИЛЬНО: используем nullable тип
factory Medication.fromJson(Map<String, dynamic> json) {
  return Medication(
    instructions: json['instructions'] as String?,  // OK, может быть null
  );
}
```

### 3. Вызывают API прямо из виджета

```dart
// НЕПРАВИЛЬНО: UI не должен знать про Dio и HTTP
class MedicationsScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return FutureBuilder(
      future: Dio().get('http://localhost:8000/api/v1/medications'),
      // ...
    );
  }
}

// ПРАВИЛЬНО: через сервисный слой и state management
class MedicationsScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final state = ref.watch(medicationsProvider);
    // ...
  }
}
```

### 4. Забывают запустить build_runner после изменения моделей

```bash
# После любого изменения в @freezed или @JsonSerializable классах:
flutter pub run build_runner build --delete-conflicting-outputs

# Или в фоновом режиме (автоматически при изменениях):
flutter pub run build_runner watch --delete-conflicting-outputs
```

### 5. Хардкодят URL в каждом запросе

```dart
// НЕПРАВИЛЬНО: URL разбросан по всему коду
await dio.get('http://localhost:8000/api/v1/medications');
await dio.post('http://localhost:8000/api/v1/intakes');

// ПРАВИЛЬНО: baseUrl в одном месте
final dio = Dio(BaseOptions(baseUrl: 'http://localhost:8000/api/v1'));
await dio.get('/medications');
await dio.post('/intakes');
```

---

## Практика

### Задание 1: Модели данных

Создайте Dart-модели для следующего JSON-ответа от сервера расписания приёмов:

```json
{
  "id": 1,
  "medication_id": 42,
  "time_of_day": "08:00",
  "days_of_week": ["mon", "wed", "fri"],
  "is_active": true,
  "created_at": "2025-01-15T10:30:00Z",
  "last_taken_at": null
}
```

Реализуйте `fromJson`, `toJson`, и модель `CreateScheduleRequest`.

### Задание 2: Пагинация с UI

Реализуйте бесконечную прокрутку для истории приёмов:
- Первая загрузка: 20 записей
- При скролле вниз: подгрузка ещё 20
- Индикатор загрузки внизу списка
- Сообщение "Записей больше нет" в конце

### Задание 3: Обработка ошибок

Создайте экран добавления лекарства с обработкой ошибок:
- При 422 -- подсветить красным поля с ошибками
- При 401 -- перенаправить на экран входа
- При отсутствии сети -- показать "Нет интернета" с кнопкой "Повторить"

### Задание 4: API contract

Напишите API contract для endpoints расписания приёмов:
- GET /schedules -- список расписаний
- POST /schedules -- создать расписание
- PUT /schedules/{id} -- обновить
- DELETE /schedules/{id} -- удалить

Для каждого: query parameters, request body, response, возможные ошибки.

### Задание 5: Тесты для ApiService

Напишите unit-тесты для `ApiService.getMedications()`:
- Тест успешного получения данных
- Тест обработки пустого списка
- Тест обработки ошибки 401
- Тест обработки ошибки сети

Подсказка: используйте `MockDio` или `dio_test` для мокирования HTTP-запросов.

---

## Что дальше

В этой главе мы разобрали, как правильно организовать взаимодействие
мобильного приложения с бэкендом: от планирования API contract до
реализации полного сервисного слоя с типизированными моделями.

Ключевые выводы:
- **Модели данных** -- всегда используйте типизированные Dart-классы
- **Сервисный слой** -- один ApiService, через который проходит вся работа с API
- **Обработка ошибок** -- паттерн Result для чистого кода
- **Пагинация** -- обязательна для списков с большим количеством данных

В следующей главе мы разберём **безопасное хранение данных** -- как и где
хранить токены авторизации, чтобы злоумышленник не мог их перехватить.
Потому что даже идеальная интеграция с API бесполезна, если токены
хранятся в открытом виде.
