# Безопасное хранение данных

## Что вы узнаете

- Какие уровни хранения данных существуют в мобильном приложении
- Почему обычное хранилище не подходит для токенов и паролей
- Как работает шифрование на Android (EncryptedSharedPreferences, Keystore)
  и iOS (Keychain Services)
- Как использовать flutter_secure_storage для безопасного хранения
- Как создать паттерн StorageService -- обёртку над хранилищем
- Что хранить безопасно, а что -- не нужно
- Как интегрировать безопасное хранилище с ApiService и JWT-авторизацией
- Типичные ошибки при работе с чувствительными данными

---

## Простыми словами

### Аналогия: Сейф vs ящик стола

Представьте, что вы работаете в офисе. У вас есть разные вещи, которые нужно
где-то хранить:

```
  ЧТО ХРАНИТЬ              | ГДЕ ХРАНИТЬ         | АНАЛОГИЯ В КОДЕ
  ========================= | =================== | =======================
  Ручка, блокнот            | На столе             | Переменные в памяти
  (нужны прямо сейчас)      | (пока вы на работе)  | (пока приложение открыто)
  --------------------------|----------------------|------------------------
  Справочник, календарь     | Ящик стола           | SharedPreferences
  (не секретно, но нужно    | (не закрывается      | (файл на диске,
   чтобы сохранилось)       |  на ключ)            |  без шифрования)
  --------------------------|----------------------|------------------------
  Паспорт, банковские       | СЕЙФ                 | flutter_secure_storage
  карты, ключи от дома      | (с кодовым замком,   | (зашифрованное хранилище
  (КРИТИЧНО!)               |  под охраной)        |  ОС)
  --------------------------|----------------------|------------------------
  Архив документов,         | Шкаф с папками       | Drift / SQLite
  отчёты, таблицы           | (организованно,      | (структурированная
  (много, структурировано)  |  по полочкам)        |  база данных)
```

Теперь вопрос: куда вы положите **пароль от банковского счёта**?

- На стол? Нет -- любой проходящий увидит.
- В ящик стола? Нет -- ящик не закрывается на ключ.
- В сейф? **ДА!** Только в сейф.

Точно так же JWT-токен -- это "ключ от вашего аккаунта". Если злоумышленник
получит токен, он сможет действовать от вашего имени. Поэтому токен
хранится ТОЛЬКО в зашифрованном хранилище.

### Почему это важно?

```
  Что будет, если хранить токен в SharedPreferences:

  1. Пользователь устанавливает ваше приложение
  2. Входит в аккаунт, получает JWT-токен
  3. Токен сохраняется в SharedPreferences (файл XML на диске)
  4. На телефоне есть вредоносное приложение (или root-доступ)
  5. Вредоносное приложение читает файл SharedPreferences
  6. Злоумышленник получает JWT-токен
  7. Злоумышленник может:
     - Читать все лекарства пользователя
     - Изменять расписание приёмов
     - Удалять данные
     - Выдавать себя за пользователя

  Что будет, если хранить токен в flutter_secure_storage:

  1-3. То же самое
  4. На телефоне есть вредоносное приложение
  5. Вредоносное приложение пытается прочитать данные
  6. ОС: "Доступ запрещён. Данные зашифрованы ключом из Keystore."
  7. Злоумышленник получает... НИЧЕГО.
```

---

## Уровни хранения данных в мобильном приложении

### Уровень 1: Память (переменные)

```dart
// Данные живут, пока приложение запущено
class AppState {
  String? currentUserName;
  List<Medication> medications = [];
}

// Закрыл приложение -> всё исчезло
// Перезагрузил телефон -> всё исчезло
```

**Подходит для:** текущее состояние UI, временные данные, кэш в памяти.
**НЕ подходит для:** всего, что должно сохраняться между запусками.

### Уровень 2: SharedPreferences

```dart
import 'package:shared_preferences/shared_preferences.dart';

// Простое хранилище ключ-значение
// Данные сохраняются на диск в виде XML-файла (Android)
// или plist-файла (iOS)

final prefs = await SharedPreferences.getInstance();

// Сохранить
await prefs.setString('theme', 'dark');
await prefs.setBool('notifications_enabled', true);
await prefs.setInt('items_per_page', 20);

// Прочитать
final theme = prefs.getString('theme');  // 'dark'
final notifications = prefs.getBool('notifications_enabled');  // true

// Удалить
await prefs.remove('theme');
```

**Подходит для:** настройки приложения, флаги (показали ли onboarding?),
предпочтения пользователя.

**НЕ подходит для:** токены, пароли, любые секретные данные.

**Почему небезопасно:** данные хранятся в обычном файле без шифрования.
На Android: `/data/data/<package>/shared_prefs/`. На rooted-устройствах
любое приложение может прочитать этот файл.

### Уровень 3: flutter_secure_storage

```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

// Зашифрованное хранилище ключ-значение
// Использует нативные механизмы безопасности ОС

const storage = FlutterSecureStorage();

// Сохранить (данные шифруются автоматически)
await storage.write(key: 'access_token', value: 'eyJhbGciOiJI...');

// Прочитать (данные расшифровываются автоматически)
final token = await storage.read(key: 'access_token');

// Удалить
await storage.delete(key: 'access_token');
```

**Подходит для:** JWT-токены, refresh-токены, ключи шифрования, PIN-коды.

**Почему безопасно:** использует аппаратное шифрование ОС (подробнее ниже).

### Уровень 4: Локальная БД (Drift / SQLite)

```dart
// Структурированное хранилище для больших объёмов данных
// Подробнее -- в следующей главе

// Подходит для: списки лекарств, история приёмов, расписания
// НЕ подходит для: токены, секреты (данные не зашифрованы по умолчанию)
```

### Сводная таблица

```
  Хранилище          | Шифрование | Сохраняется | Объём      | Для чего
  ===================|============|=============|============|==================
  Переменные         | нет        | нет         | любой      | Текущее состояние
  SharedPreferences  | нет        | да          | маленький  | Настройки
  flutter_secure_    | ДА (ОС)   | да          | маленький  | Токены, секреты
    storage          |            |             |            |
  Drift / SQLite     | нет*       | да          | большой    | Данные приложения
  ===================|============|=============|============|==================

  * SQLite можно зашифровать через sqlcipher, но это отдельная тема
```

---

## Как работает шифрование под капотом

### Android: EncryptedSharedPreferences + Keystore

```
  Ваш код: storage.write(key: 'token', value: 'eyJ...')
       |
       v
  +------------------------------------------+
  |  flutter_secure_storage (плагин)         |
  |                                           |
  |  1. Берёт мастер-ключ из Android Keystore |
  |  2. Шифрует значение с помощью AES-256    |
  |  3. Сохраняет зашифрованное значение     |
  |     в EncryptedSharedPreferences         |
  +------------------------------------------+
       |
       v
  +------------------------------------------+
  |  Android Keystore (аппаратный)           |
  |                                           |
  |  Мастер-ключ хранится в защищённом       |
  |  аппаратном модуле (TEE/StrongBox).      |
  |  Даже root-доступ не позволяет           |
  |  извлечь ключ.                           |
  +------------------------------------------+
       |
       v
  +------------------------------------------+
  |  EncryptedSharedPreferences              |
  |                                           |
  |  Файл на диске, но данные зашифрованы:   |
  |  key: "token"                             |
  |  value: "aGVsbG8gd29ybGQ=" (бессмыслица) |
  +------------------------------------------+
```

Важный момент: мастер-ключ шифрования **никогда не покидает** защищённый
аппаратный модуль. Даже если злоумышленник получит root-доступ к телефону,
он увидит только зашифрованные данные, а расшифровать их не сможет.

### iOS: Keychain Services

```
  Ваш код: storage.write(key: 'token', value: 'eyJ...')
       |
       v
  +------------------------------------------+
  |  flutter_secure_storage (плагин)         |
  |                                           |
  |  Вызывает нативный API Keychain Services |
  +------------------------------------------+
       |
       v
  +------------------------------------------+
  |  iOS Keychain                             |
  |                                           |
  |  - Защищённое хранилище на уровне ОС     |
  |  - Данные зашифрованы аппаратным ключом  |
  |  - Привязаны к конкретному приложению    |
  |  - Доступны только после разблокировки   |
  |    устройства (настраивается)            |
  |  - Могут пережить удаление приложения    |
  +------------------------------------------+
```

iOS Keychain -- это хранилище на уровне операционной системы. Оно используется
для хранения паролей Safari, данных Apple Pay и других критичных данных.
Когда вы используете flutter_secure_storage на iOS, ваши данные хранятся
рядом с паролями Safari -- в том же защищённом хранилище.

---

## Установка и настройка flutter_secure_storage

### Добавляем зависимость

```yaml
# pubspec.yaml
dependencies:
  flutter_secure_storage: ^9.0.0
```

```bash
flutter pub get
```

### Настройка Android

В файле `android/app/build.gradle` убедитесь, что `minSdkVersion >= 18`:

```groovy
android {
    defaultConfig {
        minSdkVersion 23  // рекомендуется 23+ для EncryptedSharedPreferences
    }
}
```

### Настройка iOS

В файле `ios/Podfile` убедитесь, что платформа >= 12.0:

```ruby
platform :ios, '12.0'
```

### Базовое использование

```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

// Создаём экземпляр (можно настроить опции)
const storage = FlutterSecureStorage(
  aOptions: AndroidOptions(
    encryptedSharedPreferences: true,  // Используем EncryptedSharedPreferences
  ),
  iOptions: IOSOptions(
    accessibility: KeychainAccessibility.first_unlock,
    // first_unlock -- данные доступны после первой разблокировки телефона
    // Это означает: даже если телефон заблокирован, данные доступны
    // (но не после перезагрузки до первого ввода пароля)
  ),
);

// ---- ЗАПИСЬ ----
// Сохраняем значение по ключу
await storage.write(key: 'access_token', value: 'eyJhbGciOiJIUzI1NiIs...');
await storage.write(key: 'refresh_token', value: 'dGhpcyBpcyBhIHJlZnJl...');
await storage.write(key: 'user_id', value: '42');

// ---- ЧТЕНИЕ ----
// Читаем значение по ключу (null если не найдено)
final accessToken = await storage.read(key: 'access_token');
// accessToken: 'eyJhbGciOiJIUzI1NiIs...' или null

// ---- ПРОВЕРКА НАЛИЧИЯ ----
final hasToken = await storage.containsKey(key: 'access_token');
// hasToken: true или false

// ---- УДАЛЕНИЕ ----
// Удалить одно значение
await storage.delete(key: 'access_token');

// Удалить ВСЁ (например, при выходе из аккаунта)
await storage.deleteAll();

// ---- ЧТЕНИЕ ВСЕГО ----
// Получить все ключи и значения (полезно для дебага)
final allValues = await storage.readAll();
// {'access_token': 'eyJ...', 'refresh_token': 'dGhp...', 'user_id': '42'}
```

### Важные особенности API

```dart
// 1. Все операции АСИНХРОННЫЕ (используют await)
//    Потому что шифрование/расшифровка занимают время
final token = await storage.read(key: 'access_token'); // НЕ синхронно!

// 2. Все значения -- СТРОКИ
//    Если нужно хранить число или bool, конвертируйте
await storage.write(key: 'user_id', value: '42');
final userId = int.parse(await storage.read(key: 'user_id') ?? '0');

// 3. write() перезаписывает существующее значение
await storage.write(key: 'token', value: 'old_token');
await storage.write(key: 'token', value: 'new_token');
final token = await storage.read(key: 'token'); // 'new_token'

// 4. read() возвращает null, если ключ не найден
final missing = await storage.read(key: 'nonexistent'); // null
```

---

## Паттерн StorageService

Хотя flutter_secure_storage можно использовать напрямую, лучше создать
обёртку -- **StorageService**. Зачем?

1. **Единая точка доступа** -- все операции с хранилищем в одном месте
2. **Типизация** -- методы с понятными именами вместо строковых ключей
3. **Логирование** -- можно добавить логи без изменения всего кода
4. **Тестируемость** -- легко подменить на мок для тестов
5. **Миграция** -- если решите сменить хранилище, меняете только один класс

```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

/// Сервис для безопасного хранения данных приложения.
///
/// Единственное место, где происходит чтение/запись в зашифрованное
/// хранилище. Все остальные части приложения работают через этот сервис.
class StorageService {
  // Константы для ключей хранилища
  // Хранятся в одном месте -- исключаются опечатки
  static const _keyAccessToken = 'access_token';
  static const _keyRefreshToken = 'refresh_token';
  static const _keyUserId = 'user_id';
  static const _keyUserEmail = 'user_email';
  static const _keyOnboardingCompleted = 'onboarding_completed';

  final FlutterSecureStorage _storage;

  StorageService({FlutterSecureStorage? storage})
      : _storage = storage ??
            const FlutterSecureStorage(
              aOptions: AndroidOptions(
                encryptedSharedPreferences: true,
              ),
              iOptions: IOSOptions(
                accessibility: KeychainAccessibility.first_unlock,
              ),
            );

  // ===========================================
  //             ТОКЕНЫ АВТОРИЗАЦИИ
  // ===========================================

  /// Получить access token (для запросов к API)
  Future<String?> getAccessToken() async {
    return await _storage.read(key: _keyAccessToken);
  }

  /// Сохранить access token
  Future<void> saveAccessToken(String token) async {
    await _storage.write(key: _keyAccessToken, value: token);
  }

  /// Получить refresh token (для обновления access token)
  Future<String?> getRefreshToken() async {
    return await _storage.read(key: _keyRefreshToken);
  }

  /// Сохранить refresh token
  Future<void> saveRefreshToken(String token) async {
    await _storage.write(key: _keyRefreshToken, value: token);
  }

  /// Сохранить оба токена сразу (после логина)
  Future<void> saveTokens({
    required String accessToken,
    required String refreshToken,
  }) async {
    await Future.wait([
      saveAccessToken(accessToken),
      saveRefreshToken(refreshToken),
    ]);
  }

  /// Удалить все токены (при выходе из аккаунта)
  Future<void> deleteTokens() async {
    await Future.wait([
      _storage.delete(key: _keyAccessToken),
      _storage.delete(key: _keyRefreshToken),
    ]);
  }

  /// Проверить, есть ли сохранённые токены (авторизован ли пользователь?)
  Future<bool> hasTokens() async {
    final token = await getAccessToken();
    return token != null && token.isNotEmpty;
  }

  // ===========================================
  //          ДАННЫЕ ПОЛЬЗОВАТЕЛЯ
  // ===========================================

  /// Сохранить ID пользователя
  Future<void> saveUserId(int id) async {
    await _storage.write(key: _keyUserId, value: id.toString());
  }

  /// Получить ID пользователя
  Future<int?> getUserId() async {
    final value = await _storage.read(key: _keyUserId);
    return value != null ? int.tryParse(value) : null;
  }

  /// Сохранить email пользователя
  Future<void> saveUserEmail(String email) async {
    await _storage.write(key: _keyUserEmail, value: email);
  }

  /// Получить email пользователя
  Future<String?> getUserEmail() async {
    return await _storage.read(key: _keyUserEmail);
  }

  // ===========================================
  //           ОБЩИЕ ОПЕРАЦИИ
  // ===========================================

  /// Полная очистка хранилища (выход из аккаунта, сброс приложения)
  Future<void> clearAll() async {
    await _storage.deleteAll();
  }

  /// Проверить, было ли завершено онбординг
  Future<bool> isOnboardingCompleted() async {
    final value = await _storage.read(key: _keyOnboardingCompleted);
    return value == 'true';
  }

  /// Отметить онбординг как завершённый
  Future<void> setOnboardingCompleted() async {
    await _storage.write(key: _keyOnboardingCompleted, value: 'true');
  }
}
```

### Почему мы обернули flutter_secure_storage?

Сравните два подхода:

```dart
// БЕЗ StorageService -- хрупкий код с магическими строками
class AuthInterceptor extends Interceptor {
  final FlutterSecureStorage _storage;

  @override
  void onRequest(RequestOptions options, handler) async {
    // Что если опечатка в ключе? "acces_token" вместо "access_token"?
    // Компилятор не поможет!
    final token = await _storage.read(key: 'access_token');
    // ...
  }
}

class LoginScreen extends ConsumerWidget {
  void _onLogin() async {
    // Те же магические строки. Если поменять ключ -- искать по всему проекту.
    await _storage.write(key: 'access_token', value: tokens.accessToken);
    await _storage.write(key: 'refresh_token', value: tokens.refreshToken);
  }
}

class ProfileScreen extends ConsumerWidget {
  void _onLogout() async {
    // А здесь вообще забыли удалить refresh_token!
    await _storage.delete(key: 'access_token');
  }
}

// С StorageService -- надёжный, типизированный код
class AuthInterceptor extends Interceptor {
  final StorageService _storage;

  @override
  void onRequest(RequestOptions options, handler) async {
    // IDE подсказывает метод, компилятор проверяет
    final token = await _storage.getAccessToken();
  }
}

class LoginScreen extends ConsumerWidget {
  void _onLogin() async {
    // Один метод сохраняет оба токена
    await _storage.saveTokens(
      accessToken: tokens.accessToken,
      refreshToken: tokens.refreshToken,
    );
  }
}

class ProfileScreen extends ConsumerWidget {
  void _onLogout() async {
    // Один метод удаляет все токены (невозможно забыть один)
    await _storage.deleteTokens();
  }
}
```

---

## Интеграция с Riverpod

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

/// Provider для StorageService -- доступен во всём приложении
final storageServiceProvider = Provider<StorageService>((ref) {
  return StorageService();
});

/// Provider для проверки авторизации
/// Используется для определения начального экрана (логин или главная)
final isAuthenticatedProvider = FutureProvider<bool>((ref) async {
  final storage = ref.watch(storageServiceProvider);
  return await storage.hasTokens();
});
```

### Использование в AuthInterceptor

```dart
/// Interceptor, использующий StorageService для JWT
class AuthInterceptor extends Interceptor {
  final StorageService _storage;

  AuthInterceptor(this._storage);

  @override
  void onRequest(
    RequestOptions options,
    RequestInterceptorHandler handler,
  ) async {
    // Получаем токен через типизированный метод
    final token = await _storage.getAccessToken();

    if (token != null) {
      options.headers['Authorization'] = 'Bearer $token';
    }

    handler.next(options);
  }

  @override
  void onError(
    DioException err,
    ErrorInterceptorHandler handler,
  ) async {
    if (err.response?.statusCode == 401) {
      final refreshed = await _tryRefreshToken();
      if (refreshed) {
        // Повторяем запрос с новым токеном
        final newToken = await _storage.getAccessToken();
        err.requestOptions.headers['Authorization'] = 'Bearer $newToken';

        final retryDio = Dio();
        final response = await retryDio.request(
          err.requestOptions.baseUrl + err.requestOptions.path,
          data: err.requestOptions.data,
          queryParameters: err.requestOptions.queryParameters,
          options: Options(
            method: err.requestOptions.method,
            headers: err.requestOptions.headers,
          ),
        );

        handler.resolve(response);
        return;
      } else {
        // Refresh не удался -- очищаем токены
        await _storage.clearAll();
      }
    }

    handler.next(err);
  }

  Future<bool> _tryRefreshToken() async {
    final refreshToken = await _storage.getRefreshToken();
    if (refreshToken == null) return false;

    try {
      final dio = Dio(BaseOptions(
        baseUrl: 'http://localhost:8000/api/v1',
      ));

      final response = await dio.post(
        '/auth/refresh',
        data: {'refresh_token': refreshToken},
      );

      // Сохраняем новые токены
      await _storage.saveTokens(
        accessToken: response.data['access_token'],
        refreshToken: response.data['refresh_token'],
      );

      return true;
    } catch (e) {
      return false;
    }
  }
}
```

---

## Полный поток авторизации в IsterApp

```
  ВХОД В ПРИЛОЖЕНИЕ (Login)
  ========================

  1. Пользователь вводит email и пароль
       |
  2. ApiService.login(email, password)
       |
  3. Dio отправляет POST /auth/login
       |
  4. Сервер проверяет данные и возвращает:
     {
       "access_token": "eyJhbGciOiJI...",
       "refresh_token": "dGhpcyBpcyBh...",
       "token_type": "bearer"
     }
       |
  5. StorageService.saveTokens(accessToken, refreshToken)
       |  -> access_token зашифрован и сохранён
       |  -> refresh_token зашифрован и сохранён
       |
  6. Переход на главный экран


  ОБЫЧНЫЙ ЗАПРОС К API
  ====================

  1. ApiService.getMedications()
       |
  2. AuthInterceptor.onRequest:
       |  -> StorageService.getAccessToken()
       |  -> Расшифровка токена
       |  -> Добавление заголовка Authorization
       |
  3. Запрос уходит на сервер с токеном
       |
  4. Ответ возвращается в приложение


  ОБНОВЛЕНИЕ ТОКЕНА (когда access_token истёк)
  ============================================

  1. Запрос GET /medications с просроченным токеном
       |
  2. Сервер: 401 Unauthorized
       |
  3. AuthInterceptor.onError:
       |  -> StorageService.getRefreshToken()
       |  -> POST /auth/refresh с refresh_token
       |  -> Сервер возвращает новые токены
       |  -> StorageService.saveTokens(новые токены)
       |  -> Повтор оригинального запроса
       |
  4. Пользователь получает данные (не заметив обновления)


  ВЫХОД ИЗ АККАУНТА (Logout)
  ===========================

  1. Пользователь нажимает "Выйти"
       |
  2. StorageService.clearAll()
       |  -> Удаляет access_token
       |  -> Удаляет refresh_token
       |  -> Удаляет user_id, user_email
       |
  3. Переход на экран входа
```

### Код потока авторизации

```dart
/// Notifier для управления авторизацией
class AuthNotifier extends StateNotifier<AuthState> {
  final ApiService _api;
  final StorageService _storage;

  AuthNotifier(this._api, this._storage) : super(const AuthState.initial()) {
    _checkAuth();
  }

  /// Проверяем при старте -- есть ли сохранённые токены?
  Future<void> _checkAuth() async {
    final hasTokens = await _storage.hasTokens();
    if (hasTokens) {
      state = const AuthState.authenticated();
    } else {
      state = const AuthState.unauthenticated();
    }
  }

  /// Вход в систему
  Future<void> login(String email, String password) async {
    state = const AuthState.loading();

    try {
      // 1. Отправляем данные на сервер
      final tokens = await _api.login(email, password);

      // 2. Сохраняем токены в безопасное хранилище
      await _storage.saveTokens(
        accessToken: tokens.accessToken,
        refreshToken: tokens.refreshToken,
      );

      // 3. Сохраняем данные пользователя
      await _storage.saveUserEmail(email);

      // 4. Обновляем состояние
      state = const AuthState.authenticated();

    } on DioException catch (e) {
      if (e.response?.statusCode == 401) {
        state = const AuthState.error('Неверный email или пароль');
      } else {
        state = const AuthState.error('Ошибка подключения к серверу');
      }
    }
  }

  /// Выход из системы
  Future<void> logout() async {
    // Очищаем ВСЁ безопасное хранилище
    await _storage.clearAll();

    state = const AuthState.unauthenticated();
  }

  /// Регистрация
  Future<void> register(String email, String password, String name) async {
    state = const AuthState.loading();

    try {
      final request = RegisterRequest(
        email: email,
        password: password,
        name: name,
      );

      final tokens = await _api.register(request);

      await _storage.saveTokens(
        accessToken: tokens.accessToken,
        refreshToken: tokens.refreshToken,
      );
      await _storage.saveUserEmail(email);

      state = const AuthState.authenticated();

    } on DioException catch (e) {
      if (e.response?.statusCode == 422) {
        state = const AuthState.error('Этот email уже зарегистрирован');
      } else {
        state = const AuthState.error('Ошибка при регистрации');
      }
    }
  }
}
```

---

## Что хранить и что НЕ хранить

### Хранить в flutter_secure_storage

```
  ДА, хранить:
  + access_token -- для авторизации запросов
  + refresh_token -- для обновления access_token
  + user_id -- идентификатор пользователя
  + user_email -- для отображения и автозаполнения
  + PIN-код (если есть) -- для входа в приложение
  + Ключи шифрования -- для локальной БД
```

### НЕ хранить нигде (опасно)

```
  НЕТ, никогда:
  - Пароль пользователя в открытом виде
    (пароль отправляется на сервер, сервер хеширует и хранит хеш)
  - Номер кредитной карты
  - Данные паспорта
  - Любые данные, которые можно получить с сервера по токену
```

### Хранить в SharedPreferences (не секретные настройки)

```
  SharedPreferences:
  ~ Тема оформления (тёмная/светлая)
  ~ Язык интерфейса
  ~ Показали ли онбординг
  ~ Количество элементов на странице
  ~ Последний использованный фильтр
```

### Хранить в Drift / SQLite (структурированные данные)

```
  Drift:
  ~ Кэш лекарств (для offline-режима)
  ~ История приёмов
  ~ Расписания
  ~ Любые данные, которые нужно искать, фильтровать, сортировать
```

---

## Частые ошибки

### 1. Хранение токенов в SharedPreferences

```dart
// НЕПРАВИЛЬНО: токен лежит в открытом виде на диске!
final prefs = await SharedPreferences.getInstance();
await prefs.setString('access_token', token);

// ПРАВИЛЬНО: токен зашифрован аппаратным модулем ОС
const storage = FlutterSecureStorage();
await storage.write(key: 'access_token', value: token);
```

### 2. Хранение пароля пользователя

```dart
// НЕПРАВИЛЬНО: хранить пароль на устройстве -- НИКОГДА!
await storage.write(key: 'password', value: 'mySecret123');

// ПРАВИЛЬНО: отправить пароль на сервер, получить токен, хранить токен
final tokens = await api.login(email, password);
await storage.saveTokens(
  accessToken: tokens.accessToken,
  refreshToken: tokens.refreshToken,
);
// Пароль забыт. На устройстве его НЕТ.
```

### 3. Забывают очистить хранилище при выходе

```dart
// НЕПРАВИЛЬНО: пользователь "вышел", но токены всё ещё хранятся
Future<void> logout() async {
  state = const AuthState.unauthenticated();
  // Токены не удалены! Если кто-то получит доступ к телефону,
  // он может извлечь токены.
}

// ПРАВИЛЬНО: при выходе удаляем ВСЁ
Future<void> logout() async {
  await _storage.clearAll();  // <-- Сначала удаляем данные
  state = const AuthState.unauthenticated();
}
```

### 4. Синхронный доступ к хранилищу

```dart
// НЕПРАВИЛЬНО: flutter_secure_storage всегда асинхронный!
// Этот код даже не скомпилируется правильно
final token = storage.read(key: 'access_token');  // Это Future, не String!

// ПРАВИЛЬНО: всегда используем await
final token = await storage.read(key: 'access_token');
```

### 5. Магические строки вместо констант

```dart
// НЕПРАВИЛЬНО: строковые ключи разбросаны по всему коду
await storage.write(key: 'access_token', value: token);
// ... в другом файле ...
final token = await storage.read(key: 'acces_token');  // Опечатка!

// ПРАВИЛЬНО: используем StorageService с константами
class StorageService {
  static const _keyAccessToken = 'access_token';  // Один раз, в одном месте

  Future<void> saveAccessToken(String token) async {
    await _storage.write(key: _keyAccessToken, value: token);
  }
}
```

### 6. Не обрабатывают ошибки чтения

```dart
// НЕПРАВИЛЬНО: если хранилище недоступно -- приложение падает
final token = await storage.read(key: 'access_token');
print(token.length);  // NullPointerException если token == null!

// ПРАВИЛЬНО: всегда проверяем на null
final token = await storage.read(key: 'access_token');
if (token != null && token.isNotEmpty) {
  // Используем токен
} else {
  // Токена нет -- перенаправляем на логин
}
```

### 7. Хранение больших данных в secure storage

```dart
// НЕПРАВИЛЬНО: secure storage для маленьких значений!
// Хранить JSON на 10 000 лекарств -- медленно и неправильно
final hugeJson = jsonEncode(allMedications);
await storage.write(key: 'medications_cache', value: hugeJson);

// ПРАВИЛЬНО: большие данные -- в Drift/SQLite
await database.medications.insertAll(allMedications);
```

---

## Практика

### Задание 1: Базовый StorageService

Создайте `StorageService` с методами:
- `saveTokens()`, `getAccessToken()`, `getRefreshToken()`, `deleteTokens()`
- `saveUserId()`, `getUserId()`
- `hasTokens()`, `clearAll()`

Используйте константы для ключей.

### Задание 2: Определите уровень хранения

Для каждого из этих данных определите, где их хранить (переменные,
SharedPreferences, flutter_secure_storage, Drift):

1. Текущий выбранный tab в навигации
2. JWT access token
3. Список лекарств пользователя
4. Тёмная тема включена/выключена
5. PIN-код для входа в приложение
6. Последняя дата синхронизации
7. Пароль пользователя
8. История приёмов за месяц
9. Refresh token
10. Показали ли пользователю обучение

### Задание 3: Поток авторизации

Реализуйте полный поток авторизации:
- Экран входа (email + пароль)
- При успехе: сохранить токены, перейти на главный экран
- При ошибке: показать сообщение
- Кнопка "Выход": очистить хранилище, вернуться на экран входа
- При запуске приложения: проверить, есть ли токены

### Задание 4: Миграция хранилища

Представьте, что в первой версии приложения токены хранились в
SharedPreferences (ошибка!). Напишите функцию миграции, которая:
- Проверяет, есть ли токены в SharedPreferences
- Если есть -- переносит их в flutter_secure_storage
- Удаляет из SharedPreferences
- Записывает флаг, что миграция выполнена

### Задание 5: Тесты для StorageService

Напишите unit-тесты:
- Тест сохранения и чтения токенов
- Тест `hasTokens()` -- возвращает true/false
- Тест `clearAll()` -- после очистки все методы возвращают null
- Тест `saveTokens()` -- сохраняет оба токена атомарно

Подсказка: создайте мок `FlutterSecureStorage` для тестов:
```dart
class MockSecureStorage extends FlutterSecureStorage {
  final Map<String, String> _data = {};

  @override
  Future<void> write({required String key, required String? value, ...}) async {
    if (value != null) _data[key] = value;
  }

  @override
  Future<String?> read({required String key, ...}) async {
    return _data[key];
  }

  @override
  Future<void> delete({required String key, ...}) async {
    _data.remove(key);
  }
}
```

---

## Что дальше

В этой главе мы разобрали, как безопасно хранить чувствительные данные
в мобильном приложении. Ключевые выводы:

- **Токены и секреты** -- только в `flutter_secure_storage`
- **Настройки** -- в `SharedPreferences`
- **Большие данные** -- в Drift / SQLite
- **Пароли** -- НЕ хранить на устройстве
- **StorageService** -- обёртка для типизации и надёжности

В следующей главе мы перейдём к **Drift -- локальной базе данных**. Мы разберём,
как хранить большие объёмы структурированных данных (лекарства, расписания,
историю приёмов) прямо на телефоне, чтобы приложение работало даже без
интернета. Drift -- это тот самый "шкаф с папками" из нашей аналогии,
где данные лежат организованно и их легко найти.
