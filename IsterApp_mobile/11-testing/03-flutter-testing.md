# Тестирование Flutter приложений

## Что вы узнаете

- Три типа тестов во Flutter: unit, widget, integration
- Как запускать тесты: flutter test, flutter test --coverage
- Unit tests: test(), group(), expect(), матчеры
- Как тестировать Riverpod: ProviderContainer, overrides
- Widget tests: testWidgets(), WidgetTester, finders, actions
- Golden tests: сравнение UI пиксель в пиксель
- Integration tests: полные сценарии на устройстве
- Мокирование с mockito: @GenerateMocks, when(), verify()
- Мокирование Dio для тестов ApiService
- Реальные примеры из IsterApp: AuthNotifier, AuthScreen, MedicationsScreen

---

## Простыми словами

### Аналогия: краш-тест манекен

На автомобильных заводах новые машины проверяют в краш-тестах. Но вместо
реальных людей в машину сажают **манекены** -- они имитируют человека,
но им не больно. Датчики на манекене показывают, что произошло бы
с человеком при столкновении.

```
  +-------------------------+
  |  КРАШ-ТЕСТ              |
  |                         |
  |  Манекен = WidgetTester |  Имитирует пользователя
  |  Машина  = Widget       |  Тестируемый UI-компонент
  |  Стена   = Test case    |  Сценарий (что может пойти не так)
  |  Датчики = expect()     |  Проверки результата
  |                         |
  |  Манекен "нажимает"     |  tester.tap()
  |  кнопки, "вводит"       |  tester.enterText()
  |  текст, "скроллит"      |  tester.drag()
  |  экран.                 |
  |                         |
  |  Датчики проверяют:     |
  |  - Текст на экране?     |  find.text('Войти')
  |  - Кнопка есть?         |  find.byType(FilledButton)
  |  - Ошибка показана?     |  find.text('Ошибка')
  +-------------------------+
```

Widget-тесты во Flutter работают так же: виртуальный "манекен"
(WidgetTester) взаимодействует с UI-компонентами без реального устройства,
без реального сервера и без реального пользователя. Быстро, безопасно
и автоматизированно.

---

## Три типа тестов во Flutter

Flutter предоставляет три уровня тестирования, которые соответствуют
пирамиде тестирования:

```
                    /\
                   /  \
                  / Int.\           Integration tests
                 / tests \          Реальное устройство/эмулятор
                /----------\        flutter drive / integration_test
               /            \
              / Widget tests \      Widget tests
             /                \     Тестовый рендеринг виджетов
            /-------------------\   flutter test
           /                     \
          /     Unit tests        \  Unit tests
         /                         \ Чистый Dart, без Flutter
        /                           \flutter test
       /-----------------------------\
```

```
  +-----------------+----------+-----------+------------------+
  | Тип             | Скорость | Сложность | Что тестирует    |
  +-----------------+----------+-----------+------------------+
  | Unit test       | Быстро   | Просто    | Dart-логика      |
  |                 | (~мс)    |           | (модели, логика) |
  +-----------------+----------+-----------+------------------+
  | Widget test     | Быстро   | Средне    | UI-компоненты    |
  |                 | (~100мс) |           | (экраны, формы)  |
  +-----------------+----------+-----------+------------------+
  | Integration test| Медленно | Сложно    | Всё приложение   |
  |                 | (~мин)   |           | на устройстве    |
  +-----------------+----------+-----------+------------------+
```

### Запуск тестов

```bash
# Все тесты
cd mobile && flutter test

# Конкретный файл
flutter test test/unit/medication_test.dart

# С покрытием кода
flutter test --coverage

# Подробный вывод
flutter test --reporter expanded

# Integration tests (на устройстве/эмуляторе)
flutter test integration_test/
```

---

## Unit tests: тестирование Dart-кода

Unit-тесты проверяют **чистый Dart-код** в изоляции: модели, утилиты,
бизнес-логику. Им не нужен Flutter-фреймворк.

### Структура проекта с тестами

```
  mobile/
  +-- lib/
  |   +-- models/
  |   |   +-- medication.dart
  |   |   +-- user.dart
  |   +-- services/
  |   |   +-- api_service.dart
  |   +-- features/
  |       +-- auth/
  |           +-- providers/
  |               +-- auth_provider.dart
  +-- test/                         <-- Все тесты здесь
  |   +-- unit/                     <-- Unit-тесты
  |   |   +-- models/
  |   |   |   +-- medication_test.dart
  |   |   |   +-- user_test.dart
  |   |   +-- providers/
  |   |       +-- auth_provider_test.dart
  |   +-- widget/                   <-- Widget-тесты
  |   |   +-- auth_screen_test.dart
  |   |   +-- medications_screen_test.dart
  |   +-- helpers/                  <-- Вспомогательные файлы
  |       +-- mocks.dart
  |       +-- test_data.dart
  +-- integration_test/             <-- Integration-тесты
      +-- app_test.dart
```

### test() и group() -- организация тестов

```dart
// test/unit/models/medication_test.dart

import 'package:flutter_test/flutter_test.dart';
import 'package:ister_app/models/medication.dart';

void main() {
  // group() объединяет связанные тесты
  group('Medication', () {

    group('fromJson', () {
      test('правильно парсит полные данные', () {
        // Arrange
        final json = {
          'id': 1,
          'name': 'Витамин D',
          'type': 'vitamin',
          'dosage': '1000 МЕ',
          'notes': 'Принимать утром',
          'is_active': true,
          'created_at': '2025-01-15T10:30:00',
        };

        // Act
        final medication = Medication.fromJson(json);

        // Assert
        expect(medication.id, equals(1));
        expect(medication.name, equals('Витамин D'));
        expect(medication.type, equals(MedicationType.vitamin));
        expect(medication.dosage, equals('1000 МЕ'));
        expect(medication.notes, equals('Принимать утром'));
        expect(medication.isActive, isTrue);
      });

      test('обрабатывает null-поля', () {
        final json = {
          'id': 2,
          'name': 'Аспирин',
          'type': 'medicine',
          'dosage': null,
          'notes': null,
          'is_active': true,
          'created_at': '2025-01-15T10:30:00',
        };

        final medication = Medication.fromJson(json);

        expect(medication.dosage, isNull);
        expect(medication.notes, isNull);
      });

      test('использует medicine как тип по умолчанию для неизвестных значений', () {
        final json = {
          'id': 3,
          'name': 'Неизвестный',
          'type': 'unknown_type',
          'dosage': null,
          'notes': null,
          'is_active': true,
          'created_at': '2025-01-15T10:30:00',
        };

        final medication = Medication.fromJson(json);

        // orElse в fromJson возвращает medicine
        expect(medication.type, equals(MedicationType.medicine));
      });
    });

    group('toJson', () {
      test('правильно сериализует данные', () {
        final medication = Medication(
          id: 1,
          name: 'Омега-3',
          type: MedicationType.supplement,
          dosage: '500 мг',
          notes: null,
          isActive: true,
          createdAt: DateTime(2025, 1, 15),
        );

        final json = medication.toJson();

        expect(json['name'], equals('Омега-3'));
        expect(json['type'], equals('supplement'));
        expect(json['dosage'], equals('500 мг'));
        // id, isActive, createdAt не включены в toJson (для создания)
        expect(json.containsKey('id'), isFalse);
      });
    });
  });

  group('MedicationType', () {
    test('displayName возвращает русское название', () {
      expect(MedicationType.medicine.displayName, equals('Лекарство'));
      expect(MedicationType.supplement.displayName, equals('БАД'));
      expect(MedicationType.vitamin.displayName, equals('Витамин'));
    });
  });
}
```

### expect() и матчеры

```dart
// Основные матчеры (matchers) Flutter
expect(value, equals(42));            // Равно
expect(value, isNull);                // Null
expect(value, isNotNull);             // Не null
expect(value, isTrue);                // True
expect(value, isFalse);               // False
expect(value, isA<String>());         // Проверка типа
expect(list, contains('item'));       // Список содержит
expect(list, hasLength(3));           // Длина списка
expect(value, greaterThan(10));       // Больше
expect(value, lessThanOrEqualTo(5));  // Меньше или равно
expect(string, startsWith('Витамин'));// Начинается с
expect(string, contains('мг'));       // Содержит подстроку
expect(list, isEmpty);                // Пустой
expect(list, isNotEmpty);             // Не пустой

// Проверка исключений
expect(() => riskyFunction(), throwsException);
expect(() => riskyFunction(), throwsA(isA<FormatException>()));
expect(
  () => Medication.fromJson({}),
  throwsA(isA<TypeError>()),
);
```

### setUp() и tearDown()

```dart
void main() {
  late List<Medication> testMedications;

  // Выполняется ПЕРЕД КАЖДЫМ тестом
  setUp(() {
    testMedications = [
      Medication(
        id: 1, name: 'Витамин D', type: MedicationType.vitamin,
        dosage: '1000 МЕ', isActive: true,
        createdAt: DateTime(2025, 1, 15),
      ),
      Medication(
        id: 2, name: 'Омега-3', type: MedicationType.supplement,
        dosage: '500 мг', isActive: true,
        createdAt: DateTime(2025, 1, 15),
      ),
    ];
  });

  // Выполняется ПОСЛЕ КАЖДОГО теста
  tearDown(() {
    testMedications.clear();
  });

  test('список содержит 2 лекарства', () {
    expect(testMedications, hasLength(2));
  });

  test('первое лекарство -- витамин', () {
    expect(testMedications.first.type, equals(MedicationType.vitamin));
  });
}
```

---

## Тестирование Riverpod

IsterApp использует Riverpod для state management. Вот как его тестировать.

### ProviderContainer для юнит-тестов

`ProviderContainer` -- это "контейнер" провайдеров для тестов.
Он заменяет `ProviderScope` из виджетов:

```dart
// test/unit/providers/medications_provider_test.dart

import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mockito/mockito.dart';
import 'package:mockito/annotations.dart';
import 'package:ister_app/services/api_service.dart';
import 'package:ister_app/models/medication.dart';
import 'package:ister_app/providers/providers.dart';
import 'package:ister_app/features/medications/providers/medications_provider.dart';

// Генерируем мок (подробнее об этом ниже)
@GenerateMocks([ApiService])
import 'medications_provider_test.mocks.dart';

void main() {
  group('medicationsProvider', () {
    late MockApiService mockApi;
    late ProviderContainer container;

    setUp(() {
      mockApi = MockApiService();

      // Создаём контейнер с подменой ApiService на мок
      container = ProviderContainer(
        overrides: [
          apiServiceProvider.overrideWithValue(mockApi),
        ],
      );
    });

    tearDown(() {
      container.dispose();
    });

    test('возвращает список лекарств от API', () async {
      // Arrange: настраиваем мок
      final fakeMedications = [
        Medication(
          id: 1, name: 'Витамин D', type: MedicationType.vitamin,
          dosage: '1000 МЕ', isActive: true,
          createdAt: DateTime(2025, 1, 15),
        ),
        Medication(
          id: 2, name: 'Омега-3', type: MedicationType.supplement,
          dosage: '500 мг', isActive: true,
          createdAt: DateTime(2025, 1, 15),
        ),
      ];

      when(mockApi.getMedications(isActive: true))
          .thenAnswer((_) async => fakeMedications);

      // Act: читаем провайдер
      final result = await container.read(medicationsProvider.future);

      // Assert
      expect(result, hasLength(2));
      expect(result[0].name, equals('Витамин D'));
      expect(result[1].name, equals('Омега-3'));

      // Проверяем, что API был вызван
      verify(mockApi.getMedications(isActive: true)).called(1);
    });

    test('пробрасывает ошибку от API', () async {
      // Arrange: мок выбрасывает ошибку
      when(mockApi.getMedications(isActive: true))
          .thenThrow(Exception('Network error'));

      // Act & Assert
      expect(
        () => container.read(medicationsProvider.future),
        throwsA(isA<Exception>()),
      );
    });
  });
}
```

### Тестирование StateNotifier (AuthNotifier)

```dart
// test/unit/providers/auth_provider_test.dart

import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mockito/mockito.dart';
import 'package:mockito/annotations.dart';
import 'package:ister_app/services/api_service.dart';
import 'package:ister_app/services/storage_service.dart';
import 'package:ister_app/features/auth/providers/auth_provider.dart';
import 'package:ister_app/providers/providers.dart';

@GenerateMocks([ApiService, StorageService])
import 'auth_provider_test.mocks.dart';

void main() {
  group('AuthNotifier', () {
    late MockApiService mockApi;
    late MockStorageService mockStorage;
    late ProviderContainer container;

    setUp(() {
      mockApi = MockApiService();
      mockStorage = MockStorageService();

      // Настраиваем мок storage (начальная проверка auth)
      when(mockStorage.hasTokens()).thenAnswer((_) async => false);

      container = ProviderContainer(
        overrides: [
          apiServiceProvider.overrideWithValue(mockApi),
          storageServiceProvider.overrideWithValue(mockStorage),
        ],
      );
    });

    tearDown(() {
      container.dispose();
    });

    test('login вызывает API и устанавливает состояние', () async {
      // Arrange
      when(mockApi.login('user@test.com', 'password123'))
          .thenAnswer((_) async {});

      // Act
      final notifier = container.read(authProvider.notifier);
      await notifier.login('user@test.com', 'password123');

      // Assert: состояние -- авторизован (user не null)
      final state = container.read(authProvider);
      expect(state.value, isNotNull);

      // API был вызван с правильными аргументами
      verify(mockApi.login('user@test.com', 'password123')).called(1);
    });

    test('login устанавливает ошибку при неверных данных', () async {
      // Arrange: API выбрасывает ошибку
      when(mockApi.login(any, any))
          .thenThrow(Exception('Invalid credentials'));

      // Act
      final notifier = container.read(authProvider.notifier);
      await notifier.login('user@test.com', 'wrong_pass');

      // Assert: состояние -- ошибка
      final state = container.read(authProvider);
      expect(state.hasError, isTrue);
    });

    test('logout вызывает API и сбрасывает состояние', () async {
      // Arrange: сначала логинимся
      when(mockApi.login(any, any)).thenAnswer((_) async {});
      when(mockApi.logout()).thenAnswer((_) async {});

      final notifier = container.read(authProvider.notifier);
      await notifier.login('user@test.com', 'pass');

      // Act: выходим
      await notifier.logout();

      // Assert: состояние -- не авторизован (user = null)
      final state = container.read(authProvider);
      expect(state.value, isNull);
      verify(mockApi.logout()).called(1);
    });
  });
}
```

---

## Widget tests: тестирование UI

Widget-тесты -- уникальная сила Flutter. Они рендерят виджеты
в тестовой среде без реального устройства и проверяют UI.

### Базовый синтаксис

```dart
import 'package:flutter/material.dart';
import 'package:flutter_test/flutter_test.dart';

void main() {
  testWidgets('описание теста', (WidgetTester tester) async {
    // 1. Рендерим виджет
    await tester.pumpWidget(
      const MaterialApp(
        home: Scaffold(
          body: Text('Привет, IsterApp!'),
        ),
      ),
    );

    // 2. Ищем элементы на экране
    expect(find.text('Привет, IsterApp!'), findsOneWidget);

    // 3. Взаимодействуем
    // await tester.tap(find.byType(ElevatedButton));

    // 4. Обновляем UI
    // await tester.pump();

    // 5. Проверяем результат
    // expect(find.text('Нажата!'), findsOneWidget);
  });
}
```

### WidgetTester: pump, pumpWidget, pumpAndSettle

Это самое важное для понимания widget-тестов:

```dart
// pumpWidget -- первоначальный рендер виджета
await tester.pumpWidget(MyWidget());

// pump -- перерисовка на один кадр (16мс)
// Используйте после действий, которые меняют state
await tester.pump();

// pump с длительностью -- перемотка времени
await tester.pump(const Duration(seconds: 1));

// pumpAndSettle -- ждёт, пока ВСЕ анимации завершатся
// Используйте после навигации, анимированных переходов
await tester.pumpAndSettle();
```

```
  pumpWidget()
  +---> Первоначальный рендеринг виджета
  |
  tester.tap(button)
  +---> Нажатие не перерисовывает UI!
  |
  tester.pump()
  +---> Теперь UI перерисован с новым состоянием
  |
  tester.pumpAndSettle()
  +---> Ждём завершения ВСЕХ анимаций
  |     (повторяет pump() до стабильности)
  |
  expect(find.text('Результат'), findsOneWidget)
  +---> Проверяем, что UI выглядит как ожидалось
```

### Finders: поиск элементов

```dart
// По тексту
find.text('Войти')                 // Точный текст
find.textContaining('Витамин')     // Содержит подстроку

// По типу виджета
find.byType(TextFormField)         // Все TextFormField
find.byType(FilledButton)          // Все FilledButton
find.byType(CircularProgressIndicator)

// По ключу (Key)
find.byKey(const Key('email_field'))

// По иконке
find.byIcon(Icons.medication)

// Комбинированный поиск
find.descendant(
  of: find.byType(ListTile),      // Внутри ListTile
  matching: find.text('Витамин D'), // Ищем текст
)

// По виджету с условием
find.byWidgetPredicate(
  (widget) => widget is Text && widget.data!.contains('мг'),
)
```

### Матчеры для виджетов

```dart
expect(find.text('Войти'), findsOneWidget);     // Ровно один
expect(find.text('Удалено'), findsNothing);      // Ни одного
expect(find.byType(ListTile), findsNWidgets(3)); // Ровно N
expect(find.byType(Card), findsAtLeast(1));      // Хотя бы один
expect(find.text('Ошибка'), findsWidgets);       // Один или более
```

### Действия: tap, enterText, drag

```dart
// Нажатие
await tester.tap(find.text('Войти'));
await tester.tap(find.byType(FloatingActionButton));
await tester.tap(find.byIcon(Icons.add));

// Ввод текста
await tester.enterText(find.byType(TextFormField).first, 'user@test.com');
await tester.enterText(
  find.byKey(const Key('password_field')),
  'my_password',
);

// Скроллинг / Drag
await tester.drag(find.byType(ListView), const Offset(0, -300));

// Длинное нажатие
await tester.longPress(find.text('Удалить'));

// Свайп
await tester.fling(find.byType(Dismissible), const Offset(-300, 0), 1000);
```

---

## Пример из IsterApp: тестирование AuthScreen

```dart
// test/widget/auth_screen_test.dart

import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mockito/mockito.dart';
import 'package:mockito/annotations.dart';
import 'package:ister_app/services/api_service.dart';
import 'package:ister_app/services/storage_service.dart';
import 'package:ister_app/providers/providers.dart';
import 'package:ister_app/features/auth/presentation/screens/auth_screen.dart';

@GenerateMocks([ApiService, StorageService])
import 'auth_screen_test.mocks.dart';

void main() {
  late MockApiService mockApi;
  late MockStorageService mockStorage;

  setUp(() {
    mockApi = MockApiService();
    mockStorage = MockStorageService();
    when(mockStorage.hasTokens()).thenAnswer((_) async => false);
  });

  /// Вспомогательная функция: оборачивает AuthScreen
  /// в MaterialApp + ProviderScope с моками
  Widget createAuthScreen() {
    return ProviderScope(
      overrides: [
        apiServiceProvider.overrideWithValue(mockApi),
        storageServiceProvider.overrideWithValue(mockStorage),
      ],
      child: const MaterialApp(
        home: AuthScreen(),
      ),
    );
  }

  group('AuthScreen', () {

    testWidgets('отображает заголовок и поля формы', (tester) async {
      // Arrange & Act: рендерим экран
      await tester.pumpWidget(createAuthScreen());
      await tester.pumpAndSettle();

      // Assert: проверяем, что основные элементы на месте
      expect(find.text('IsterApp'), findsOneWidget);
      expect(find.text('Учёт лекарств и БАДов'), findsOneWidget);

      // Поля ввода
      expect(find.byType(TextFormField), findsNWidgets(2)); // email + password

      // Кнопка "Войти" (режим логина по умолчанию)
      expect(find.text('Войти'), findsOneWidget);

      // Ссылка на регистрацию
      expect(find.text('Нет аккаунта? Зарегистрироваться'), findsOneWidget);
    });

    testWidgets('переключается между режимами Вход/Регистрация', (tester) async {
      await tester.pumpWidget(createAuthScreen());
      await tester.pumpAndSettle();

      // Изначально -- режим "Войти"
      expect(find.text('Войти'), findsOneWidget);
      expect(find.text('Нет аккаунта? Зарегистрироваться'), findsOneWidget);

      // Нажимаем "Зарегистрироваться"
      await tester.tap(find.text('Нет аккаунта? Зарегистрироваться'));
      await tester.pump();

      // Теперь -- режим "Регистрация"
      expect(find.text('Зарегистрироваться'), findsOneWidget);
      expect(find.text('Уже есть аккаунт? Войти'), findsOneWidget);
    });

    testWidgets('показывает ошибку валидации при пустых полях', (tester) async {
      await tester.pumpWidget(createAuthScreen());
      await tester.pumpAndSettle();

      // Нажимаем "Войти" без заполнения полей
      await tester.tap(find.text('Войти'));
      await tester.pump();

      // Должны появиться ошибки валидации
      expect(find.text('Введите email'), findsOneWidget);
      expect(find.text('Введите пароль'), findsOneWidget);
    });

    testWidgets('показывает ошибку для некорректного email', (tester) async {
      await tester.pumpWidget(createAuthScreen());
      await tester.pumpAndSettle();

      // Вводим некорректный email
      await tester.enterText(
        find.byType(TextFormField).first,
        'not-an-email',
      );
      await tester.enterText(
        find.byType(TextFormField).last,
        'password123',
      );

      // Нажимаем "Войти"
      await tester.tap(find.text('Войти'));
      await tester.pump();

      // Ошибка валидации email
      expect(find.text('Некорректный email'), findsOneWidget);
    });

    testWidgets('показывает ошибку для короткого пароля', (tester) async {
      await tester.pumpWidget(createAuthScreen());
      await tester.pumpAndSettle();

      // Вводим email и короткий пароль
      await tester.enterText(
        find.byType(TextFormField).first,
        'user@test.com',
      );
      await tester.enterText(
        find.byType(TextFormField).last,
        '123',  // < 6 символов
      );

      await tester.tap(find.text('Войти'));
      await tester.pump();

      expect(find.text('Минимум 6 символов'), findsOneWidget);
    });

    testWidgets('вызывает login при корректных данных', (tester) async {
      // Arrange: настраиваем мок API
      when(mockApi.login('user@test.com', 'password123'))
          .thenAnswer((_) async {});

      await tester.pumpWidget(createAuthScreen());
      await tester.pumpAndSettle();

      // Act: заполняем форму
      await tester.enterText(
        find.byType(TextFormField).first,
        'user@test.com',
      );
      await tester.enterText(
        find.byType(TextFormField).last,
        'password123',
      );

      // Нажимаем "Войти"
      await tester.tap(find.text('Войти'));
      await tester.pumpAndSettle();

      // Assert: API был вызван с правильными данными
      verify(mockApi.login('user@test.com', 'password123')).called(1);
    });

    testWidgets('показывает CircularProgressIndicator во время загрузки',
        (tester) async {
      // Arrange: API "думает" долго
      when(mockApi.login(any, any)).thenAnswer(
        (_) => Future.delayed(const Duration(seconds: 2)),
      );

      await tester.pumpWidget(createAuthScreen());
      await tester.pumpAndSettle();

      // Заполняем форму
      await tester.enterText(find.byType(TextFormField).first, 'user@test.com');
      await tester.enterText(find.byType(TextFormField).last, 'password123');

      // Нажимаем "Войти"
      await tester.tap(find.text('Войти'));
      await tester.pump(); // Один кадр -- loading начался

      // Проверяем индикатор загрузки
      expect(find.byType(CircularProgressIndicator), findsOneWidget);
    });
  });
}
```

---

## Пример из IsterApp: тестирование MedicationsScreen

```dart
// test/widget/medications_screen_test.dart

import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:flutter_test/flutter_test.dart';
import 'package:mockito/mockito.dart';
import 'package:mockito/annotations.dart';
import 'package:ister_app/services/api_service.dart';
import 'package:ister_app/models/medication.dart';
import 'package:ister_app/providers/providers.dart';
import 'package:ister_app/features/medications/presentation/screens/medications_screen.dart';

@GenerateMocks([ApiService])
import 'medications_screen_test.mocks.dart';

void main() {
  late MockApiService mockApi;

  // Тестовые данные
  final testMedications = [
    Medication(
      id: 1, name: 'Витамин D', type: MedicationType.vitamin,
      dosage: '1000 МЕ', notes: 'Утром', isActive: true,
      createdAt: DateTime(2025, 1, 15),
    ),
    Medication(
      id: 2, name: 'Омега-3', type: MedicationType.supplement,
      dosage: '500 мг', notes: null, isActive: true,
      createdAt: DateTime(2025, 1, 10),
    ),
    Medication(
      id: 3, name: 'Магний B6', type: MedicationType.supplement,
      dosage: '1 таблетка', notes: null, isActive: true,
      createdAt: DateTime(2025, 1, 5),
    ),
  ];

  setUp(() {
    mockApi = MockApiService();
  });

  Widget createMedicationsScreen() {
    return ProviderScope(
      overrides: [
        apiServiceProvider.overrideWithValue(mockApi),
      ],
      child: const MaterialApp(
        home: MedicationsScreen(),
      ),
    );
  }

  group('MedicationsScreen', () {

    testWidgets('показывает список лекарств', (tester) async {
      // Arrange
      when(mockApi.getMedications(isActive: true))
          .thenAnswer((_) async => testMedications);

      // Act
      await tester.pumpWidget(createMedicationsScreen());
      await tester.pumpAndSettle();

      // Assert: все три лекарства на экране
      expect(find.text('Витамин D'), findsOneWidget);
      expect(find.text('Омега-3'), findsOneWidget);
      expect(find.text('Магний B6'), findsOneWidget);

      // Заголовок
      expect(find.text('Препараты'), findsOneWidget);

      // FAB для добавления
      expect(find.byType(FloatingActionButton), findsOneWidget);
    });

    testWidgets('показывает дозировку лекарств', (tester) async {
      when(mockApi.getMedications(isActive: true))
          .thenAnswer((_) async => testMedications);

      await tester.pumpWidget(createMedicationsScreen());
      await tester.pumpAndSettle();

      expect(find.text('1000 МЕ'), findsOneWidget);
      expect(find.text('500 мг'), findsOneWidget);
      expect(find.text('1 таблетка'), findsOneWidget);
    });

    testWidgets('показывает типы лекарств', (tester) async {
      when(mockApi.getMedications(isActive: true))
          .thenAnswer((_) async => testMedications);

      await tester.pumpWidget(createMedicationsScreen());
      await tester.pumpAndSettle();

      expect(find.text('Витамин'), findsOneWidget); // displayName
      expect(find.text('БАД'), findsNWidgets(2));    // Два supplement
    });

    testWidgets('показывает пустое состояние', (tester) async {
      // Arrange: пустой список лекарств
      when(mockApi.getMedications(isActive: true))
          .thenAnswer((_) async => []);

      // Act
      await tester.pumpWidget(createMedicationsScreen());
      await tester.pumpAndSettle();

      // Assert: сообщение о пустом списке
      expect(find.text('Нет препаратов'), findsOneWidget);
      expect(find.text('Нажмите + чтобы добавить'), findsOneWidget);
    });

    testWidgets('показывает индикатор загрузки', (tester) async {
      // Arrange: API "думает"
      when(mockApi.getMedications(isActive: true))
          .thenAnswer((_) => Future.delayed(const Duration(seconds: 5), () => []));

      // Act
      await tester.pumpWidget(createMedicationsScreen());
      await tester.pump(); // Один кадр -- loading

      // Assert
      expect(find.byType(CircularProgressIndicator), findsOneWidget);
    });

    testWidgets('показывает ошибку при сбое API', (tester) async {
      // Arrange: API возвращает ошибку
      when(mockApi.getMedications(isActive: true))
          .thenThrow(Exception('Network error'));

      // Act
      await tester.pumpWidget(createMedicationsScreen());
      await tester.pumpAndSettle();

      // Assert: ошибка на экране
      expect(find.byIcon(Icons.error_outline), findsOneWidget);
      expect(find.text('Повторить'), findsOneWidget);
    });

    testWidgets('кнопка "Повторить" перезагружает данные', (tester) async {
      // Первый вызов -- ошибка
      when(mockApi.getMedications(isActive: true))
          .thenThrow(Exception('Network error'));

      await tester.pumpWidget(createMedicationsScreen());
      await tester.pumpAndSettle();

      // Теперь API работает
      when(mockApi.getMedications(isActive: true))
          .thenAnswer((_) async => testMedications);

      // Нажимаем "Повторить"
      await tester.tap(find.text('Повторить'));
      await tester.pumpAndSettle();

      // Данные загружены
      expect(find.text('Витамин D'), findsOneWidget);
    });
  });
}
```

---

## Golden tests: снимки UI

Golden tests (snapshot tests) сравнивают рендер виджета с эталонным
изображением. Если UI изменился неожиданно -- тест падает.

```dart
testWidgets('AuthScreen выглядит как эталон', (tester) async {
  await tester.pumpWidget(createAuthScreen());
  await tester.pumpAndSettle();

  // Сравниваем с эталонным изображением
  await expectLater(
    find.byType(AuthScreen),
    matchesGoldenFile('goldens/auth_screen.png'),
  );
});
```

```bash
# Первый запуск -- создаём эталонные изображения
flutter test --update-goldens

# Последующие запуски -- сравниваем с эталоном
flutter test
```

```
  Эталон (golden)              Текущий рендер          Результат
  +------------------+        +------------------+
  |   IsterApp       |        |   IsterApp       |    PASSED
  |   [Email     ]   |   ==   |   [Email     ]   |    (идентичны)
  |   [Пароль    ]   |        |   [Пароль    ]   |
  |   [ Войти  ]     |        |   [ Войти  ]     |
  +------------------+        +------------------+

  Эталон (golden)              Текущий рендер          Результат
  +------------------+        +------------------+
  |   IsterApp       |        |   IsterApp       |    FAILED
  |   [Email     ]   |   !=   |   [Email     ]   |    (различия!)
  |   [Пароль    ]   |        |   [Пароль    ]   |
  |   [ Войти  ]     |        |   [Вход в систему]|
  +------------------+        +------------------+
```

Golden tests хороши для защиты от непреднамеренных визуальных изменений.

---

## Integration tests: полные сценарии

Integration tests запускаются на реальном устройстве или эмуляторе.
Это самый "настоящий" тип тестов, но и самый медленный.

### Настройка

```yaml
# mobile/pubspec.yaml
dev_dependencies:
  integration_test:
    sdk: flutter
  flutter_test:
    sdk: flutter
```

### Полный сценарий

```dart
// mobile/integration_test/app_test.dart

import 'package:flutter_test/flutter_test.dart';
import 'package:integration_test/integration_test.dart';
import 'package:ister_app/main.dart' as app;

void main() {
  IntegrationTestWidgetsFlutterBinding.ensureInitialized();

  group('IsterApp E2E', () {

    testWidgets('Полный сценарий: регистрация и просмотр лекарств',
        (tester) async {
      // Запускаем настоящее приложение
      app.main();
      await tester.pumpAndSettle();

      // --- Экран авторизации ---
      // Проверяем, что мы на экране логина
      expect(find.text('IsterApp'), findsOneWidget);

      // Переключаемся на регистрацию
      await tester.tap(find.text('Нет аккаунта? Зарегистрироваться'));
      await tester.pumpAndSettle();

      // Заполняем форму регистрации
      final emailField = find.byType(TextFormField).first;
      final passwordField = find.byType(TextFormField).last;

      await tester.enterText(emailField, 'e2e_test@isterapp.com');
      await tester.enterText(passwordField, 'test_password_123');

      // Нажимаем "Зарегистрироваться"
      await tester.tap(find.text('Зарегистрироваться'));
      await tester.pumpAndSettle(const Duration(seconds: 5));

      // --- Dashboard ---
      // Проверяем, что попали на главный экран
      expect(find.text('Dashboard'), findsOneWidget);

      // --- Переход к лекарствам ---
      await tester.tap(find.text('Препараты'));
      await tester.pumpAndSettle();

      // Список пуст у нового пользователя
      expect(find.text('Нет препаратов'), findsOneWidget);

      // --- Добавление лекарства ---
      await tester.tap(find.byType(FloatingActionButton));
      await tester.pumpAndSettle();

      // Заполняем диалог
      await tester.enterText(
        find.byType(TextFormField).first,
        'Витамин D',
      );
      await tester.tap(find.text('Сохранить'));
      await tester.pumpAndSettle();

      // Проверяем, что лекарство появилось
      expect(find.text('Витамин D'), findsOneWidget);
    });
  });
}
```

### Запуск integration tests

```bash
# На подключённом устройстве или запущенном эмуляторе
cd mobile && flutter test integration_test/app_test.dart

# На конкретном устройстве
flutter test integration_test/ -d <device_id>
```

---

## Мокирование с mockito

### Настройка

```yaml
# mobile/pubspec.yaml
dev_dependencies:
  mockito: ^5.4.4
  build_runner: ^2.4.13
  flutter_test:
    sdk: flutter
```

### @GenerateMocks -- автогенерация моков

```dart
// test/helpers/mocks.dart

import 'package:mockito/annotations.dart';
import 'package:ister_app/services/api_service.dart';
import 'package:ister_app/services/storage_service.dart';

@GenerateMocks([
  ApiService,
  StorageService,
])
void main() {}  // Пустой main -- файл только для генерации
```

```bash
# Генерируем моки
cd mobile && dart run build_runner build --delete-conflicting-outputs

# Появится файл: test/helpers/mocks.mocks.dart
# с классами MockApiService, MockStorageService
```

### when() -- настройка поведения мока

```dart
final mockApi = MockApiService();

// Возвращаем значение
when(mockApi.getMedications(isActive: true))
    .thenAnswer((_) async => [medication1, medication2]);

// Выбрасываем ошибку
when(mockApi.login(any, any))
    .thenThrow(Exception('Invalid credentials'));

// Вызываем callback
when(mockApi.login('user@test.com', 'pass123'))
    .thenAnswer((_) async {
      print('Мок login вызван');
    });

// Разное поведение при разных вызовах
when(mockApi.getMedications(isActive: true))
    .thenAnswer((_) async => [])       // Первый вызов -- пусто
    ..thenAnswer((_) async => [med]);  // Второй вызов -- одно лекарство
```

### verify() -- проверка вызовов

```dart
// Проверяем, что метод был вызван
verify(mockApi.login('user@test.com', 'pass123')).called(1);

// Проверяем, что метод НЕ был вызван
verifyNever(mockApi.logout());

// Проверяем порядок вызовов
verifyInOrder([
  mockApi.login('user@test.com', 'pass123'),
  mockApi.getMedications(isActive: true),
]);

// Проверяем, что больше никаких вызовов не было
verifyNoMoreInteractions(mockApi);
```

### Мокирование Dio для ApiService

Если нужно тестировать сам ApiService (не через мок), можно подменить Dio:

```dart
import 'package:dio/dio.dart';
import 'package:mockito/mockito.dart';
import 'package:mockito/annotations.dart';
import 'package:ister_app/services/api_service.dart';

@GenerateMocks([Dio])
import 'api_service_test.mocks.dart';

void main() {
  group('ApiService', () {
    late MockDio mockDio;

    setUp(() {
      mockDio = MockDio();

      // Мокаем настройки Dio
      when(mockDio.options).thenReturn(BaseOptions(
        baseUrl: 'http://test',
        headers: {'Content-Type': 'application/json'},
      ));
      when(mockDio.interceptors).thenReturn(Interceptors());
    });

    test('getMedications парсит ответ правильно', () async {
      // Arrange: мокаем HTTP-ответ
      when(mockDio.get('/medications', queryParameters: anyNamed('queryParameters')))
          .thenAnswer((_) async => Response(
                data: {
                  'data': [
                    {
                      'id': 1,
                      'name': 'Витамин D',
                      'type': 'vitamin',
                      'dosage': '1000 МЕ',
                      'notes': null,
                      'is_active': true,
                      'created_at': '2025-01-15T10:30:00',
                    },
                  ],
                },
                statusCode: 200,
                requestOptions: RequestOptions(path: '/medications'),
              ));

      // Act & Assert
      // (В реальности потребуется передать mockDio в ApiService --
      //  для этого нужно добавить конструктор, принимающий Dio)
    });
  });
}
```

---

## Покрытие кода (Flutter)

### Генерация отчёта покрытия

```bash
# Запуск тестов с покрытием
cd mobile && flutter test --coverage

# Файл покрытия: coverage/lcov.info

# Преобразование в HTML (нужен lcov)
# Linux/Mac:
genhtml coverage/lcov.info -o coverage/html
# Открываем coverage/html/index.html

# Windows (через choco):
# choco install lcov
# genhtml coverage/lcov.info -o coverage/html
```

### Чтение отчёта

```
  Файл                                    | Строк | Покрыто | %
  -----------------------------------------|-------|---------|-------
  lib/models/medication.dart               |    45 |      42 | 93.3%
  lib/models/user.dart                     |    20 |      20 | 100%
  lib/features/auth/providers/auth_prov... |    38 |      30 | 78.9%
  lib/features/auth/presentation/screen... |    85 |      70 | 82.4%
  lib/features/medications/providers/... |    15 |      15 | 100%
  lib/services/api_service.dart            |    80 |      45 | 56.3%
  -----------------------------------------|-------|---------|-------
  TOTAL                                    |   283 |     222 | 78.4%
```

---

## Частые ошибки

### Ошибка 1: Забыть pump() после действия

```dart
// ПЛОХО: после tap нужен pump!
await tester.tap(find.text('Войти'));
expect(find.byType(CircularProgressIndicator), findsOneWidget);
// Тест упадёт! UI ещё не перерисован!

// ХОРОШО:
await tester.tap(find.text('Войти'));
await tester.pump();  // Перерисовка UI
expect(find.byType(CircularProgressIndicator), findsOneWidget);
```

### Ошибка 2: Не оборачивать виджет в MaterialApp

```dart
// ПЛОХО: виджет без MaterialApp
await tester.pumpWidget(const AuthScreen());
// Упадёт! Нет MediaQuery, Theme, Navigator...

// ХОРОШО: оборачиваем в MaterialApp
await tester.pumpWidget(
  const MaterialApp(home: AuthScreen()),
);
```

### Ошибка 3: Не оборачивать Riverpod-виджет в ProviderScope

```dart
// ПЛОХО: ConsumerWidget без ProviderScope
await tester.pumpWidget(
  const MaterialApp(home: MedicationsScreen()),
);
// Упадёт! Нет ProviderScope!

// ХОРОШО:
await tester.pumpWidget(
  ProviderScope(
    overrides: [apiServiceProvider.overrideWithValue(mockApi)],
    child: const MaterialApp(home: MedicationsScreen()),
  ),
);
```

### Ошибка 4: Использовать find.text() для несуществующего текста

```dart
// ПЛОХО: опечатка в тексте
expect(find.text('Войте'), findsOneWidget);  // "Войте" вместо "Войти"
// Тест упадёт, а вы будете думать, что виджет сломан

// ХОРОШО: убедитесь, что текст точно совпадает с кодом виджета
expect(find.text('Войти'), findsOneWidget);
```

### Ошибка 5: Не генерировать моки после изменения интерфейса

```dart
// Если вы добавили новый метод в ApiService:
// Future<void> newMethod() async { ... }

// Нужно перегенерировать моки!
// dart run build_runner build --delete-conflicting-outputs
```

### Ошибка 6: Тестировать реализацию виджета вместо поведения

```dart
// ПЛОХО: проверяем внутреннюю структуру виджета
expect(find.byType(Column), findsNWidgets(3));    // Хрупкий тест!
expect(find.byType(SizedBox), findsNWidgets(5));   // Любой рефакторинг сломает

// ХОРОШО: проверяем поведение с точки зрения пользователя
expect(find.text('Витамин D'), findsOneWidget);    // Пользователь видит название
expect(find.text('1000 МЕ'), findsOneWidget);      // Пользователь видит дозировку
```

---

## Практика

### Задание 1: Напишите unit-тест для MedicationCreate

Напишите тест, который проверяет `MedicationCreate.toJson()`:
- Создайте `MedicationCreate` с именем, типом и дозировкой
- Вызовите `toJson()`
- Проверьте, что JSON содержит правильные данные
- Проверьте, что `null`-поля не включены в JSON (notes)

<details>
<summary>Решение</summary>

```dart
import 'package:flutter_test/flutter_test.dart';
import 'package:ister_app/models/medication.dart';

void main() {
  group('MedicationCreate.toJson', () {
    test('включает все заполненные поля', () {
      final data = MedicationCreate(
        name: 'Витамин C',
        type: MedicationType.vitamin,
        dosage: '500 мг',
        notes: 'После еды',
      );

      final json = data.toJson();

      expect(json['name'], equals('Витамин C'));
      expect(json['type'], equals('vitamin'));
      expect(json['dosage'], equals('500 мг'));
      expect(json['notes'], equals('После еды'));
    });

    test('не включает null-поля', () {
      final data = MedicationCreate(
        name: 'Аспирин',
        type: MedicationType.medicine,
      );

      final json = data.toJson();

      expect(json['name'], equals('Аспирин'));
      expect(json.containsKey('dosage'), isFalse);
      expect(json.containsKey('notes'), isFalse);
    });
  });
}
```

</details>

### Задание 2: Напишите widget-тест для пустого MedicationsScreen

Напишите тест, который проверяет:
1. Когда API возвращает пустой список, экран показывает "Нет препаратов"
2. Есть иконка medication_outlined
3. Есть текст "Нажмите + чтобы добавить"

<details>
<summary>Решение</summary>

```dart
testWidgets('MedicationsScreen показывает пустое состояние', (tester) async {
  final mockApi = MockApiService();
  when(mockApi.getMedications(isActive: true))
      .thenAnswer((_) async => []);

  await tester.pumpWidget(
    ProviderScope(
      overrides: [apiServiceProvider.overrideWithValue(mockApi)],
      child: const MaterialApp(home: MedicationsScreen()),
    ),
  );
  await tester.pumpAndSettle();

  expect(find.text('Нет препаратов'), findsOneWidget);
  expect(find.byIcon(Icons.medication_outlined), findsOneWidget);
  expect(find.text('Нажмите + чтобы добавить'), findsOneWidget);
});
```

</details>

### Задание 3: Напишите тест для валидации формы AuthScreen

Напишите тест, который:
1. Вводит email без символа `@`
2. Вводит пароль длиной 3 символа
3. Нажимает "Войти"
4. Проверяет, что появились ОБЕ ошибки валидации

<details>
<summary>Решение</summary>

```dart
testWidgets('AuthScreen показывает обе ошибки валидации', (tester) async {
  final mockApi = MockApiService();
  final mockStorage = MockStorageService();
  when(mockStorage.hasTokens()).thenAnswer((_) async => false);

  await tester.pumpWidget(
    ProviderScope(
      overrides: [
        apiServiceProvider.overrideWithValue(mockApi),
        storageServiceProvider.overrideWithValue(mockStorage),
      ],
      child: const MaterialApp(home: AuthScreen()),
    ),
  );
  await tester.pumpAndSettle();

  // Вводим невалидные данные
  await tester.enterText(find.byType(TextFormField).first, 'bad-email');
  await tester.enterText(find.byType(TextFormField).last, '123');

  // Нажимаем "Войти"
  await tester.tap(find.text('Войти'));
  await tester.pump();

  // Обе ошибки видны
  expect(find.text('Некорректный email'), findsOneWidget);
  expect(find.text('Минимум 6 символов'), findsOneWidget);

  // API НЕ должен быть вызван (валидация не прошла)
  verifyNever(mockApi.login(any, any));
});
```

</details>

### Задание 4: Запустите тесты

```bash
# 1. Все тесты
cd mobile && flutter test

# 2. С покрытием
flutter test --coverage

# 3. Конкретный файл
flutter test test/unit/models/medication_test.dart

# 4. С подробным выводом
flutter test --reporter expanded
```

### Задание 5: Спроектируйте тесты для нового экрана

Представьте, что вы добавляете экран "История приёмов" (IntakeHistoryScreen),
который показывает список приёмов лекарств за сегодня. Напишите список
тестов (только названия), которые нужны:

<details>
<summary>Решение</summary>

```dart
// Unit tests:
// - TodayIntake.fromJson парсит данные правильно
// - IntakeCreate.toJson формирует правильный JSON
// - intakesProvider возвращает данные от API
// - intakesProvider обрабатывает ошибку API

// Widget tests:
// - IntakeHistoryScreen показывает список приёмов
// - IntakeHistoryScreen показывает пустое состояние
// - IntakeHistoryScreen показывает индикатор загрузки
// - IntakeHistoryScreen показывает ошибку при сбое API
// - Кнопка "Принять" вызывает recordIntake API
// - После записи приёма список обновляется
// - Показывается время приёма для каждого элемента
```

</details>

---

## Что дальше

Вы освоили все три уровня тестирования Flutter-приложений: unit tests
для Dart-логики, widget tests для UI-компонентов и integration tests
для полных сценариев. Вместе с предыдущими главами у вас есть полная
картина тестирования IsterApp:

- [01 - Пирамида тестирования](./01-testing-pyramid.md) -- теория
  и общие принципы
- [02 - pytest: тестирование Python backend](./02-pytest-python.md) --
  тесты для FastAPI

### Рекомендуемый порядок изучения

```
  1. Пирамида тестирования (теория)     -- Понимаю, ЗАЧЕМ тестировать
         |
  2. pytest (backend)                   -- Умею тестировать Python/FastAPI
         |
  3. Flutter testing (mobile)           -- Умею тестировать Flutter/Dart
         |
  4. Практика на IsterApp               -- Пишу тесты для реального проекта
         |
  5. CI/CD                              -- Тесты запускаются автоматически
```

Начните с написания unit-тестов для моделей (`Medication`, `User`) --
это самое простое. Затем переходите к widget-тестам для экранов.
И только потом -- к integration tests.

---

*Предыдущая тема: [pytest -- тестирование Python backend](./02-pytest-python.md)*
