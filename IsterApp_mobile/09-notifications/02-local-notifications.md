# Локальные push-уведомления в Flutter

## Что вы узнаете

- Что такое пакет flutter_local_notifications и зачем он нужен
- Как установить пакет и настроить его для Android и iOS
- Какие разрешения и настройки нужны в AndroidManifest.xml
- Как правильно инициализировать FlutterLocalNotificationsPlugin
- Как показать немедленное уведомление методом show()
- Как настроить каналы уведомлений: channelId, importance, priority
- Как обработать нажатие на уведомление через payload и callback
- Как отменить уведомления: cancel() и cancelAll()
- Как группировать уведомления на Android
- Как использовать кастомные звуки и иконки
- Как собрать полноценный NotificationService для IsterApp

---

## Простыми словами

### Аналогия: встроенный будильник в телефоне

Представьте, что ваш телефон -- это квартира, а операционная система (Android
или iOS) -- это управляющая компания. В каждой квартире есть **встроенный
будильник** (система уведомлений). Но он управляется не вами напрямую, а
через **правила управляющей компании**.

```
  ВАШЕ ПРИЛОЖЕНИЕ (жилец квартиры)
  +----------------------------------+
  |                                  |
  |  "Хочу уведомление в 9:00       |
  |   с текстом 'Витамин D'"        |
  |                                  |
  +----------------------------------+
         |
         | (Подаёт заявку через пакет flutter_local_notifications)
         v
  FLUTTER_LOCAL_NOTIFICATIONS (посредник / управдом)
  +----------------------------------+
  |                                  |
  |  Переводит вашу просьбу          |
  |  на язык операционной системы:   |
  |                                  |
  |  Android: AlarmManager + канал   |
  |  iOS: UNUserNotificationCenter   |
  |                                  |
  +----------------------------------+
         |
         v
  ОПЕРАЦИОННАЯ СИСТЕМА (управляющая компания)
  +----------------------------------+
  |                                  |
  |  Принимает заявку.               |
  |  В 9:00 показывает уведомление.  |
  |  Даже если приложение закрыто.   |
  |                                  |
  +----------------------------------+
```

Почему нужен **посредник** (пакет flutter_local_notifications)?

- Android и iOS используют **совершенно разные API** для уведомлений
- Без посредника вам пришлось бы писать **два разных кода** -- один для
  Android (Java/Kotlin), другой для iOS (Swift/Objective-C)
- Пакет **flutter_local_notifications** -- это единый интерфейс, который
  "переводит" ваши команды на Dart в нативные вызовы для каждой платформы

Это как переводчик-синхронист: вы говорите по-русски (Dart), а он переводит
на японский (Android) или французский (iOS) в реальном времени.

---

## Как это работает

### Архитектура пакета flutter_local_notifications

```
  Ваш Dart-код
       |
       v
  +----------------------------------------------+
  |  FlutterLocalNotificationsPlugin             |
  |  (единая точка входа)                        |
  |                                              |
  |  Методы:                                     |
  |  - initialize()      -- настроить плагин     |
  |  - show()            -- показать сейчас      |
  |  - zonedSchedule()   -- запланировать        |
  |  - cancel()          -- отменить по id       |
  |  - cancelAll()       -- отменить все          |
  |  - pendingNotificationRequests() -- список   |
  +------+-------------------+-------------------+
         |                   |
         v                   v
  +----------------+  +------------------+
  | Android Plugin |  | iOS Plugin       |
  | (Java/Kotlin)  |  | (Swift/ObjC)     |
  |                |  |                  |
  | AlarmManager   |  | UNUserNotif.     |
  | NotifManager   |  | Center           |
  | Channels       |  | Permissions      |
  +----------------+  +------------------+
         |                   |
         v                   v
  +----------------+  +------------------+
  | Android OS     |  | iOS              |
  | Показывает     |  | Показывает       |
  | уведомление    |  | уведомление      |
  +----------------+  +------------------+
```

### Жизненный цикл уведомления

```
  1. СОЗДАНИЕ
     Ваш код вызывает show() или zonedSchedule()
          |
  2. РЕГИСТРАЦИЯ
     Плагин передаёт уведомление операционной системе
          |
  3. ОЖИДАНИЕ (для запланированных)
     Система ждёт наступления указанного времени
          |
  4. ПОКАЗ
     Система показывает уведомление пользователю
     (баннер, звук, вибрация -- в зависимости от настроек)
          |
  5. ВЗАИМОДЕЙСТВИЕ
     Пользователь нажимает на уведомление
          |
  6. ОБРАБОТКА
     Приложение получает callback с payload
     и выполняет действие (например, навигация)
```

---

## Установка и настройка

### Шаг 1: Добавляем зависимость

```yaml
# pubspec.yaml
dependencies:
  flutter_local_notifications: ^16.3.0
```

```bash
flutter pub get
```

### Шаг 2: Настройка Android (AndroidManifest.xml)

Для Android нужно добавить несколько разрешений и компонентов в манифест.
Каждый элемент имеет свою цель:

```xml
<!-- android/app/src/main/AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- Разрешение на показ уведомлений (Android 13+) -->
    <!-- Без этого на Android 13+ уведомления не покажутся -->
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>

    <!-- Разрешение на точные будильники -->
    <!-- Нужно для zonedSchedule() -- планирования уведомлений -->
    <!-- Без этого система может показать уведомление с задержкой -->
    <uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM"/>

    <!-- Разрешение на вибрацию -->
    <uses-permission android:name="android.permission.VIBRATE"/>

    <!-- Разрешение на запуск при загрузке устройства -->
    <!-- Нужно, чтобы запланированные уведомления пережили перезагрузку -->
    <uses-permission
        android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>

    <application ...>

        <!-- BroadcastReceiver для перезагрузки устройства -->
        <!-- Когда телефон перезагружается, все запланированные -->
        <!-- уведомления теряются. Этот receiver восстанавливает их. -->
        <receiver
            android:exported="false"
            android:name="com.dexterous.flutterlocalnotifications.ScheduledNotificationBootReceiver">
            <intent-filter>
                <action android:name="android.intent.action.BOOT_COMPLETED"/>
                <action android:name="android.intent.action.MY_PACKAGE_REPLACED"/>
                <action
                    android:name="android.intent.action.QUICKBOOT_POWERON"/>
            </intent-filter>
        </receiver>

        <!-- Receiver для показа запланированных уведомлений -->
        <receiver
            android:exported="false"
            android:name="com.dexterous.flutterlocalnotifications.ScheduledNotificationReceiver"/>

        <activity ...>
            <!-- Ваши activity -->
        </activity>

    </application>
</manifest>
```

Пояснение к каждому receiver:

```
  ScheduledNotificationBootReceiver:
  +------------------------------------------------------------------+
  |  Телефон перезагрузился                                          |
  |       |                                                          |
  |       v                                                          |
  |  Android: "Все запланированные alarm'ы сброшены"                 |
  |       |                                                          |
  |       v                                                          |
  |  BootReceiver: "Я восстановлю запланированные уведомления!"     |
  |       |                                                          |
  |       v                                                          |
  |  Уведомления снова запланированы в AlarmManager                  |
  +------------------------------------------------------------------+

  ScheduledNotificationReceiver:
  +------------------------------------------------------------------+
  |  AlarmManager: "Наступило время 09:00!"                          |
  |       |                                                          |
  |       v                                                          |
  |  ScheduledNotificationReceiver: "Показываю уведомление!"        |
  |       |                                                          |
  |       v                                                          |
  |  Уведомление появляется на экране пользователя                   |
  +------------------------------------------------------------------+
```

### Шаг 3: Настройка иконки для Android

На Android уведомлению нужна **small icon** -- маленькая монохромная иконка,
которая появляется в статус-баре. Её нужно подготовить заранее.

```
  Иконка уведомления (small icon):
  - Формат: PNG
  - Цвет: ТОЛЬКО белый + прозрачный фон (монохромная)
  - Размеры: несколько вариантов для разных плотностей экрана

  android/app/src/main/res/
  ├── drawable-mdpi/
  │   └── app_icon.png          (24x24 px)
  ├── drawable-hdpi/
  │   └── app_icon.png          (36x36 px)
  ├── drawable-xhdpi/
  │   └── app_icon.png          (48x48 px)
  ├── drawable-xxhdpi/
  │   └── app_icon.png          (72x72 px)
  └── drawable-xxxhdpi/
      └── app_icon.png          (96x96 px)
```

**Важно:** если small icon будет цветной, Android покажет её как белый
квадрат. Это очень частая ошибка у новичков.

### Шаг 4: Настройка iOS (AppDelegate.swift)

Для iOS настройка минимальна, но нужно запросить разрешения:

```swift
// ios/Runner/AppDelegate.swift
import UIKit
import Flutter

@main
@objc class AppDelegate: FlutterAppDelegate {
  override func application(
    _ application: UIApplication,
    didFinishLaunchingWithOptions launchOptions:
        [UIApplication.LaunchOptionsKey: Any]?
  ) -> Bool {
    // Запрос разрешений для iOS 10+
    if #available(iOS 10.0, *) {
      UNUserNotificationCenter.current().delegate = self as?
          UNUserNotificationCenterDelegate
    }

    GeneratedPluginRegistrant.register(with: self)
    return super.application(application,
        didFinishLaunchingWithOptions: launchOptions)
  }
}
```

---

## Инициализация плагина

Это самый важный этап -- правильная инициализация определяет, как будут
работать все уведомления в приложении.

```dart
import 'package:flutter_local_notifications/flutter_local_notifications.dart';

/// Сервис для работы с локальными уведомлениями
class NotificationService {
  // Единственный экземпляр плагина.
  // Создаём один раз, используем везде в приложении.
  final FlutterLocalNotificationsPlugin _plugin =
      FlutterLocalNotificationsPlugin();

  /// Инициализация плагина. Вызывается ОДИН РАЗ при запуске приложения.
  Future<void> initialize() async {
    // --- Настройки для Android ---
    // '@mipmap/ic_launcher' -- иконка приложения по умолчанию.
    // Можно заменить на свою: '@drawable/app_icon'
    const androidSettings = AndroidInitializationSettings(
      '@mipmap/ic_launcher',
    );

    // --- Настройки для iOS ---
    const iosSettings = DarwinInitializationSettings(
      // Запрашивать ли разрешения при инициализации?
      // false -- мы запросим позже, в нужный момент
      requestAlertPermission: false,
      requestBadgePermission: false,
      requestSoundPermission: false,
    );

    // --- Объединяем настройки всех платформ ---
    const initSettings = InitializationSettings(
      android: androidSettings,
      iOS: iosSettings,
    );

    // --- Инициализируем плагин ---
    await _plugin.initialize(
      initSettings,
      // Callback при нажатии на уведомление
      // Вызывается когда приложение в foreground или background
      onDidReceiveNotificationResponse: _onNotificationTapped,
    );
  }

  /// Обработка нажатия на уведомление
  void _onNotificationTapped(NotificationResponse response) {
    // response.payload содержит данные, которые мы передали
    // при создании уведомления
    final payload = response.payload;

    if (payload != null && payload.isNotEmpty) {
      // Парсим payload и выполняем навигацию
      // (подробнее -- ниже в разделе "Обработка нажатия")
      _handlePayload(payload);
    }
  }

  void _handlePayload(String payload) {
    // Разбираем payload и переходим на нужный экран
    // Детали реализации зависят от навигации в приложении
  }
}
```

Схема инициализации:

```
  main() запускается
       |
       v
  NotificationService.initialize()
       |
       +-- AndroidInitializationSettings
       |   (иконка для Android)
       |
       +-- DarwinInitializationSettings
       |   (настройки iOS)
       |
       +-- InitializationSettings
       |   (объединение)
       |
       +-- plugin.initialize(settings, callback)
       |   (регистрация в системе)
       |
       v
  Плагин готов к работе!
  Теперь можно вызывать show(), zonedSchedule(), cancel()...
```

### Где вызывать initialize()

Инициализацию нужно вызывать **один раз** при запуске приложения, **до**
того, как потребуется показать уведомление:

```dart
// main.dart
void main() async {
  // Убеждаемся, что Flutter инициализирован
  // (нужно для вызова нативных плагинов до runApp)
  WidgetsFlutterBinding.ensureInitialized();

  // Инициализируем уведомления
  final notificationService = NotificationService();
  await notificationService.initialize();

  // Проверяем: не было ли приложение запущено нажатием на уведомление?
  await notificationService.checkLaunchNotification();

  // Запускаем приложение
  runApp(
    ProviderScope(
      child: IsterApp(),
    ),
  );
}
```

---

## Показ немедленного уведомления: show()

Метод `show()` показывает уведомление **прямо сейчас**. Это самый простой
способ показать уведомление.

```dart
/// Показать уведомление немедленно
Future<void> showNotification({
  required int id,
  required String title,
  required String body,
  String? payload,
}) async {
  // --- Настройки для Android ---
  const androidDetails = AndroidNotificationDetails(
    // channelId -- уникальный идентификатор канала.
    // Все уведомления с одним channelId будут в одной группе
    // в настройках телефона.
    'medication_reminders',

    // channelName -- название канала, видимое пользователю
    // в настройках телефона: Настройки -> Приложения -> IsterApp
    'Напоминания о приёме',

    // channelDescription -- описание канала
    channelDescription:
        'Уведомления о времени приёма лекарств и БАДов',

    // importance -- насколько важно уведомление
    // Importance.high = heads-up баннер (выезжает сверху экрана)
    importance: Importance.high,

    // priority -- приоритет обработки системой
    // Priority.high = обрабатывается первым
    priority: Priority.high,

    // Показывать ли время в уведомлении
    showWhen: true,

    // Иконка в статус-баре (маленькая, монохромная)
    // Если не указать -- используется иконка из initialize()
    // icon: '@drawable/notification_icon',

    // Включить вибрацию
    enableVibration: true,

    // Паттерн вибрации: [задержка, вибрация, пауза, вибрация]
    // В миллисекундах
    vibrationPattern: Int64List.fromList([0, 500, 200, 500]),
  );

  // --- Настройки для iOS ---
  const iosDetails = DarwinNotificationDetails(
    // Показать баннер-уведомление
    presentAlert: true,
    // Обновить badge (число) на иконке приложения
    presentBadge: true,
    // Воспроизвести звук
    presentSound: true,
  );

  // --- Объединяем настройки ---
  const details = NotificationDetails(
    android: androidDetails,
    iOS: iosDetails,
  );

  // --- Показываем уведомление ---
  await _plugin.show(
    id,        // уникальный id уведомления
    title,     // заголовок
    body,      // текст
    details,   // платформо-специфичные настройки
    payload: payload,  // данные для обработки нажатия
  );
}
```

Визуально это выглядит так:

```
  Ваш код:
  showNotification(
    id: 42,
    title: "Пора принять лекарство",
    body: "Витамин D 2000 МЕ",
    payload: '{"medication_id": 42}',
  );
       |
       v
  +------------------------------------------+
  |  FlutterLocalNotificationsPlugin.show()  |
  |                                          |
  |  Android:                                |
  |  - Создаёт Notification через канал      |
  |    "medication_reminders"                |
  |  - NotificationManager.notify(42, notif) |
  |                                          |
  |  iOS:                                    |
  |  - Создаёт UNMutableNotificationContent  |
  |  - UNNotificationCenter.add(request)     |
  +------------------------------------------+
       |
       v
  +------------------------------------------+
  |  На экране пользователя:                 |
  |                                          |
  |  +------------------------------------+  |
  |  | [icon]  IsterApp            09:00  |  |
  |  |                                    |  |
  |  |  Пора принять лекарство            |  |
  |  |  Витамин D 2000 МЕ                |  |
  |  +------------------------------------+  |
  +------------------------------------------+
```

### Важно: про id уведомления

```
  id -- это ЦЕЛОЕ ЧИСЛО, которое уникально идентифицирует уведомление.

  Если вы вызовете show() с id, который уже используется -- старое
  уведомление будет ЗАМЕНЕНО новым:

  show(id: 42, title: "Витамин D");   // Уведомление #42 создано
  show(id: 42, title: "Омега-3");     // Уведомление #42 ЗАМЕНЕНО!
  // Пользователь видит только "Омега-3"

  show(id: 42, title: "Витамин D");   // Уведомление #42
  show(id: 43, title: "Омега-3");     // Уведомление #43
  // Пользователь видит ОБА уведомления
```

---

## Обработка нажатия на уведомление

Когда пользователь нажимает на уведомление, приложение должно среагировать.
Есть три сценария в зависимости от состояния приложения:

```
  Сценарий 1: Приложение на экране (FOREGROUND)
  +------------------------------------------------------------------+
  |  Пользователь видит приложение                                   |
  |       |                                                          |
  |  Уведомление появляется как heads-up баннер                      |
  |       |                                                          |
  |  Пользователь нажимает на баннер                                 |
  |       |                                                          |
  |  Вызывается: onDidReceiveNotificationResponse(response)         |
  |  response.payload = '{"medication_id": 42}'                     |
  |       |                                                          |
  |  Приложение: Navigator.push(MedicationDetailScreen(id: 42))     |
  +------------------------------------------------------------------+

  Сценарий 2: Приложение свёрнуто (BACKGROUND)
  +------------------------------------------------------------------+
  |  Приложение в фоне (пользователь в другом приложении)            |
  |       |                                                          |
  |  Уведомление в шторке                                            |
  |       |                                                          |
  |  Пользователь нажимает на уведомление                            |
  |       |                                                          |
  |  Приложение выходит на передний план                              |
  |       |                                                          |
  |  Вызывается: onDidReceiveNotificationResponse(response)         |
  +------------------------------------------------------------------+

  Сценарий 3: Приложение закрыто (TERMINATED)
  +------------------------------------------------------------------+
  |  Приложение НЕ запущено                                          |
  |       |                                                          |
  |  Уведомление в шторке                                            |
  |       |                                                          |
  |  Пользователь нажимает на уведомление                            |
  |       |                                                          |
  |  Приложение ЗАПУСКАЕТСЯ                                          |
  |       |                                                          |
  |  onDidReceiveNotificationResponse НЕ ВЫЗЫВАЕТСЯ!                |
  |       |                                                          |
  |  Нужно проверить: getNotificationAppLaunchDetails()             |
  +------------------------------------------------------------------+
```

### Обработка всех трёх сценариев

```dart
class NotificationService {
  final FlutterLocalNotificationsPlugin _plugin =
      FlutterLocalNotificationsPlugin();

  // Callback для навигации. Устанавливается из UI-слоя.
  // Мы не можем делать Navigator.push из сервиса напрямую,
  // потому что у нас нет BuildContext.
  void Function(String payload)? onNotificationTapped;

  Future<void> initialize() async {
    const initSettings = InitializationSettings(
      android: AndroidInitializationSettings('@mipmap/ic_launcher'),
      iOS: DarwinInitializationSettings(),
    );

    await _plugin.initialize(
      initSettings,
      // Сценарии 1 и 2: приложение открыто или свёрнуто
      onDidReceiveNotificationResponse: (response) {
        final payload = response.payload;
        if (payload != null && payload.isNotEmpty) {
          onNotificationTapped?.call(payload);
        }
      },
    );
  }

  /// Сценарий 3: приложение было закрыто
  /// Вызывается при запуске приложения в main()
  Future<void> checkLaunchNotification() async {
    final launchDetails =
        await _plugin.getNotificationAppLaunchDetails();

    // Проверяем: было ли приложение запущено через уведомление?
    if (launchDetails != null &&
        launchDetails.didNotificationLaunchApp) {
      final payload =
          launchDetails.notificationResponse?.payload;
      if (payload != null && payload.isNotEmpty) {
        // Приложение запущено через уведомление!
        // Сохраняем payload и обрабатываем после полной инициализации
        _pendingPayload = payload;
      }
    }
  }

  String? _pendingPayload;

  /// Вызывается после полной инициализации навигации
  void processPendingNotification() {
    if (_pendingPayload != null) {
      onNotificationTapped?.call(_pendingPayload!);
      _pendingPayload = null;
    }
  }
}
```

### Разбор payload и навигация

```dart
import 'dart:convert';

/// Обрабатывает payload уведомления и выполняет навигацию
void handleNotificationPayload(
    String payload, BuildContext context) {
  // Парсим JSON из payload
  final data = jsonDecode(payload) as Map<String, dynamic>;
  final type = data['type'] as String?;

  switch (type) {
    case 'medication_reminder':
      // Уведомление о приёме лекарства
      final medicationId = data['medication_id'] as int;
      Navigator.of(context).push(
        MaterialPageRoute(
          builder: (_) => MedicationDetailScreen(id: medicationId),
        ),
      );
      break;

    case 'stock_alert':
      // Предупреждение о запасах
      final medicationId = data['medication_id'] as int;
      Navigator.of(context).push(
        MaterialPageRoute(
          builder: (_) => MedicationDetailScreen(
            id: medicationId,
            initialTab: 'stock',
          ),
        ),
      );
      break;

    default:
      // Неизвестный тип -- открываем главный экран
      Navigator.of(context).pushAndRemoveUntil(
        MaterialPageRoute(builder: (_) => const DashboardScreen()),
        (route) => false,
      );
  }
}
```

---

## Отмена уведомлений

Пользователь может удалить расписание или изменить время приёма. В этом
случае нужно отменить запланированные уведомления.

```dart
/// Отменить конкретное уведомление по id
Future<void> cancelNotification(int id) async {
  await _plugin.cancel(id);
  // Уведомление с этим id больше не появится
  // Если оно уже показано в шторке -- будет удалено из шторки
}

/// Отменить ВСЕ уведомления приложения
Future<void> cancelAllNotifications() async {
  await _plugin.cancelAll();
  // Все уведомления IsterApp удалены:
  // - запланированные не сработают
  // - показанные исчезнут из шторки
}

/// Получить список запланированных (ещё не показанных) уведомлений
Future<List<PendingNotificationRequest>>
    getPendingNotifications() async {
  return await _plugin.pendingNotificationRequests();
  // Возвращает список: id, title, body, payload
  // Полезно для отладки: "какие уведомления сейчас запланированы?"
}
```

Когда использовать отмену:

```
  Сценарий                           | Действие
  -----------------------------------|-------------------------------------
  Пользователь удалил лекарство      | cancelNotification(medicationId)
  Пользователь изменил время приёма  | cancel(oldId) + schedule(newId, ...)
  Пользователь вышел из аккаунта     | cancelAllNotifications()
  Пользователь отключил напоминания  | cancelAllNotifications()
```

---

## Группировка уведомлений

Если у пользователя несколько лекарств на одно время (9:00 -- Витамин D,
Омега-3, Магний), шторка заполнится уведомлениями. Группировка объединяет
их в одну компактную группу.

```
  БЕЗ группировки:                     С группировкой:

  +---------------------------+        +---------------------------+
  | IsterApp         09:00    |        | IsterApp    3 напоминания |
  | Пора принять Витамин D    |        +---------------------------+
  +---------------------------+          |
  | IsterApp         09:00    |          | (при раскрытии)
  | Пора принять Омега-3      |          v
  +---------------------------+        +---------------------------+
  | IsterApp         09:00    |        | Пора принять Витамин D    |
  | Пора принять Магний       |        | Пора принять Омега-3      |
  +---------------------------+        | Пора принять Магний       |
                                       +---------------------------+
```

```dart
/// Показать уведомление с группировкой (Android)
Future<void> showGroupedNotification({
  required int id,
  required String title,
  required String body,
  String? payload,
}) async {
  // Настройки с указанием группы
  const androidDetails = AndroidNotificationDetails(
    'medication_reminders',
    'Напоминания о приёме',
    channelDescription: 'Уведомления о времени приёма лекарств',
    importance: Importance.high,
    priority: Priority.high,
    // groupKey -- все уведомления с одним ключом группируются вместе
    groupKey: 'com.isterapp.medication_reminders',
  );

  const details = NotificationDetails(android: androidDetails);

  await _plugin.show(id, title, body, details, payload: payload);

  // Показываем "сводное" уведомление группы (summary)
  // Оно появляется, когда в группе больше одного уведомления
  const summaryAndroidDetails = AndroidNotificationDetails(
    'medication_reminders',
    'Напоминания о приёме',
    channelDescription: 'Уведомления о времени приёма лекарств',
    importance: Importance.high,
    priority: Priority.high,
    groupKey: 'com.isterapp.medication_reminders',
    // Это summary-уведомление группы
    setAsGroupSummary: true,
    // InboxStyle -- показывает список строк
    styleInformation: InboxStyleInformation(
      ['Витамин D', 'Омега-3', 'Магний'],
      contentTitle: '3 напоминания',
      summaryText: 'IsterApp',
    ),
  );

  const summaryDetails = NotificationDetails(
    android: summaryAndroidDetails,
  );

  // id для summary должен быть отдельным и постоянным
  await _plugin.show(0, 'Напоминания', '', summaryDetails);
}
```

---

## Кастомные звуки

Стандартный звук уведомления -- это скучно. Для напоминания о лекарствах
можно использовать свой приятный звук.

### Подготовка звукового файла

```
  Android:
  Формат: .wav, .mp3, .ogg
  Расположение: android/app/src/main/res/raw/pill_reminder.mp3

  android/app/src/main/res/
  └── raw/
      └── pill_reminder.mp3     <-- ваш звуковой файл

  iOS:
  Формат: .aiff, .caf, .wav
  Расположение: ios/Runner/pill_reminder.aiff
  (добавить в Xcode: Runner -> Add Files to "Runner")
```

### Использование кастомного звука

```dart
const androidDetails = AndroidNotificationDetails(
  'medication_reminders',
  'Напоминания о приёме',
  channelDescription: 'Уведомления о времени приёма лекарств',
  importance: Importance.high,
  priority: Priority.high,
  // Указываем кастомный звук
  // Имя файла БЕЗ расширения!
  sound: RawResourceAndroidNotificationSound('pill_reminder'),
  // Разрешаем воспроизведение звука
  playSound: true,
);

const iosDetails = DarwinNotificationDetails(
  // На iOS указываем имя файла С расширением
  sound: 'pill_reminder.aiff',
  presentSound: true,
);
```

**Важно для Android:** звук привязывается к **каналу** при его создании.
Если вы создали канал со стандартным звуком, а потом изменили код на
кастомный звук -- **он не поменяется**! Нужно либо удалить приложение,
либо создать новый канал с другим channelId.

```
  ЛОВУШКА:

  Версия 1.0: канал "medication_reminders" создан со стандартным звуком
  Версия 1.1: в коде указали sound: 'pill_reminder' для того же канала

  Результат: звук НЕ ИЗМЕНИТСЯ!

  Android ЗАПОМИНАЕТ настройки канала при первом создании
  и ИГНОРИРУЕТ изменения в коде.

  Решение: создать новый канал с другим id:
  "medication_reminders_v2"
```

---

## Запрос разрешений

На Android 13+ и iOS нужно явно запросить разрешение у пользователя.

```dart
/// Запрос разрешений на уведомления
Future<bool> requestPermissions() async {
  // --- Android 13+ ---
  final androidPlugin = _plugin
      .resolvePlatformSpecificImplementation<
          AndroidFlutterLocalNotificationsPlugin>();

  if (androidPlugin != null) {
    // Запрашиваем разрешение POST_NOTIFICATIONS
    final granted =
        await androidPlugin.requestNotificationsPermission();
    if (granted != true) {
      // Пользователь отказал. Можно показать объяснение,
      // зачем нужны уведомления, и попросить включить
      // в настройках телефона.
      return false;
    }
  }

  // --- iOS ---
  final iosPlugin = _plugin
      .resolvePlatformSpecificImplementation<
          IOSFlutterLocalNotificationsPlugin>();

  if (iosPlugin != null) {
    final granted = await iosPlugin.requestPermissions(
      alert: true,   // показывать баннер
      badge: true,   // обновлять badge
      sound: true,   // воспроизводить звук
    );
    if (granted != true) {
      return false;
    }
  }

  return true;
}
```

### Когда запрашивать разрешения (UX)

```
  ПЛОХО:                                ХОРОШО:

  Первый запуск приложения              Пользователь создаёт
       |                                расписание приёма
       v                                     |
  "Разрешить уведомления?"              "Чтобы напоминать о
  Пользователь:                         приёме Витамин D в
  "Зачем? Я только вошёл"              9:00, нам нужно разрешение
  -> [Нет]                              на уведомления."
                                        -> [Да, разрешить!]
  Результат: уведомления
  отключены навсегда.                   Результат: пользователь
                                        понимает зачем и соглашается.
```

---

## Пример из IsterApp: полноценный NotificationService

Собираем всё вместе в готовый сервис для IsterApp:

```dart
import 'dart:convert';
import 'dart:typed_data';

import 'package:flutter_local_notifications/flutter_local_notifications.dart';

/// Полноценный сервис уведомлений для IsterApp.
///
/// Отвечает за:
/// - Инициализацию плагина уведомлений
/// - Показ немедленных уведомлений
/// - Обработку нажатий на уведомления
/// - Запрос разрешений
/// - Отмену уведомлений
class NotificationService {
  // Экземпляр плагина -- единственный на всё приложение
  final FlutterLocalNotificationsPlugin _plugin =
      FlutterLocalNotificationsPlugin();

  // Callback для навигации при нажатии на уведомление.
  // Устанавливается из UI-слоя (например, в корневом виджете).
  void Function(String payload)? onNotificationTapped;

  // Payload от уведомления, если приложение было запущено через него
  String? _pendingPayload;

  // --- Настройки каналов ---

  // Канал для напоминаний о приёме лекарств
  static const _medicationChannel = AndroidNotificationDetails(
    'medication_reminders',           // channelId
    'Напоминания о приёме',          // channelName
    channelDescription:
        'Уведомления о времени приёма лекарств и БАДов',
    importance: Importance.high,
    priority: Priority.high,
    enableVibration: true,
    vibrationPattern: Int64List.fromList([0, 500, 200, 500]),
    showWhen: true,
    // Можно добавить кастомный звук:
    // sound: RawResourceAndroidNotificationSound('pill_reminder'),
  );

  static const _iosDetails = DarwinNotificationDetails(
    presentAlert: true,
    presentBadge: true,
    presentSound: true,
  );

  static const _notificationDetails = NotificationDetails(
    android: _medicationChannel,
    iOS: _iosDetails,
  );

  // ============================================================
  //  ИНИЦИАЛИЗАЦИЯ
  // ============================================================

  /// Инициализация сервиса. Вызывается один раз в main().
  Future<void> initialize() async {
    // Настройки Android: иконка для уведомлений
    const androidSettings = AndroidInitializationSettings(
      '@mipmap/ic_launcher',
    );

    // Настройки iOS: НЕ запрашиваем разрешения при инициализации
    const iosSettings = DarwinInitializationSettings(
      requestAlertPermission: false,
      requestBadgePermission: false,
      requestSoundPermission: false,
    );

    const initSettings = InitializationSettings(
      android: androidSettings,
      iOS: iosSettings,
    );

    await _plugin.initialize(
      initSettings,
      onDidReceiveNotificationResponse: _onNotificationResponse,
    );
  }

  /// Проверяем, было ли приложение запущено нажатием на уведомление
  Future<void> checkLaunchNotification() async {
    final details = await _plugin.getNotificationAppLaunchDetails();

    if (details != null && details.didNotificationLaunchApp) {
      _pendingPayload = details.notificationResponse?.payload;
    }
  }

  /// Обрабатываем отложенное уведомление после инициализации навигации
  void processPendingNotification() {
    if (_pendingPayload != null) {
      onNotificationTapped?.call(_pendingPayload!);
      _pendingPayload = null;
    }
  }

  // ============================================================
  //  ПОКАЗ УВЕДОМЛЕНИЙ
  // ============================================================

  /// Показать уведомление о приёме лекарства
  ///
  /// [id] -- уникальный id уведомления
  /// [medicationName] -- название лекарства ("Витамин D")
  /// [dosage] -- дозировка ("2000 МЕ")
  /// [instructions] -- инструкции ("после еды")
  /// [medicationId] -- id лекарства для deep linking
  Future<void> showMedicationReminder({
    required int id,
    required String medicationName,
    required String dosage,
    String? instructions,
    required int medicationId,
    int? scheduleId,
  }) async {
    // Формируем текст уведомления
    final body = instructions != null
        ? '$dosage -- $instructions'
        : dosage;

    // Формируем payload для deep linking
    final payload = jsonEncode({
      'type': 'medication_reminder',
      'medication_id': medicationId,
      'schedule_id': scheduleId,
    });

    await _plugin.show(
      id,
      'Пора принять $medicationName',
      body,
      _notificationDetails,
      payload: payload,
    );
  }

  // ============================================================
  //  РАЗРЕШЕНИЯ
  // ============================================================

  /// Запросить разрешения на уведомления.
  /// Возвращает true, если разрешение получено.
  Future<bool> requestPermissions() async {
    // Android 13+
    final androidPlugin = _plugin
        .resolvePlatformSpecificImplementation<
            AndroidFlutterLocalNotificationsPlugin>();

    if (androidPlugin != null) {
      final granted =
          await androidPlugin.requestNotificationsPermission();
      if (granted != true) return false;
    }

    // iOS
    final iosPlugin = _plugin
        .resolvePlatformSpecificImplementation<
            IOSFlutterLocalNotificationsPlugin>();

    if (iosPlugin != null) {
      final granted = await iosPlugin.requestPermissions(
        alert: true,
        badge: true,
        sound: true,
      );
      if (granted != true) return false;
    }

    return true;
  }

  // ============================================================
  //  ОТМЕНА
  // ============================================================

  /// Отменить уведомление по id
  Future<void> cancel(int id) async {
    await _plugin.cancel(id);
  }

  /// Отменить все уведомления приложения
  Future<void> cancelAll() async {
    await _plugin.cancelAll();
  }

  /// Получить список запланированных уведомлений (для отладки)
  Future<List<PendingNotificationRequest>>
      getPending() async {
    return _plugin.pendingNotificationRequests();
  }

  // ============================================================
  //  PRIVATE
  // ============================================================

  /// Обработка нажатия на уведомление (foreground + background)
  void _onNotificationResponse(NotificationResponse response) {
    final payload = response.payload;
    if (payload != null && payload.isNotEmpty) {
      onNotificationTapped?.call(payload);
    }
  }
}
```

### Использование с Riverpod

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';

// Provider для NotificationService
final notificationServiceProvider = Provider<NotificationService>((ref) {
  return NotificationService();
});

// Использование в виджете
class ScheduleScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return ElevatedButton(
      onPressed: () async {
        final notifService = ref.read(notificationServiceProvider);

        // Запрашиваем разрешения перед первым уведомлением
        final granted = await notifService.requestPermissions();
        if (!granted) {
          // Показываем диалог: "Без разрешения мы не сможем
          // напоминать о приёме лекарств"
          return;
        }

        // Показываем тестовое уведомление
        await notifService.showMedicationReminder(
          id: 42,
          medicationName: 'Витамин D',
          dosage: '2000 МЕ',
          instructions: 'после еды',
          medicationId: 42,
        );
      },
      child: const Text('Создать напоминание'),
    );
  }
}
```

---

## Частые ошибки

### 1. Не вызывают WidgetsFlutterBinding.ensureInitialized()

```dart
// НЕПРАВИЛЬНО:
void main() async {
  final service = NotificationService();
  await service.initialize();  // КРАШ! Flutter ещё не инициализирован!
  runApp(MyApp());
}

// ПРАВИЛЬНО:
void main() async {
  WidgetsFlutterBinding.ensureInitialized();  // <-- ЭТО ОБЯЗАТЕЛЬНО
  final service = NotificationService();
  await service.initialize();
  runApp(MyApp());
}
```

Почему: `initialize()` вызывает нативный код (Java/Swift) через Platform
Channel. Без `ensureInitialized()` этот канал ещё не готов.

### 2. Забывают про TERMINATED состояние

```dart
// НЕПРАВИЛЬНО: обрабатывают только foreground/background
await _plugin.initialize(
  initSettings,
  onDidReceiveNotificationResponse: (response) {
    // Это НЕ вызывается, если приложение было закрыто!
    handlePayload(response.payload);
  },
);

// ПРАВИЛЬНО: обрабатывают и TERMINATED
await _plugin.initialize(initSettings,
    onDidReceiveNotificationResponse: _handleResponse);

// Дополнительно при запуске:
final details = await _plugin.getNotificationAppLaunchDetails();
if (details?.didNotificationLaunchApp == true) {
  // Приложение запущено через уведомление -- обрабатываем!
  handlePayload(details!.notificationResponse?.payload);
}
```

### 3. Меняют настройки канала после создания

```dart
// ВЕРСИЯ 1 (первый запуск):
const AndroidNotificationDetails(
  'reminders',           // channelId
  'Напоминания',         // channelName
  importance: Importance.defaultImportance,  // стандартная
);

// ВЕРСИЯ 2 (обновление): ИЗМЕНИЛИ importance
const AndroidNotificationDetails(
  'reminders',           // тот же channelId!
  'Напоминания',
  importance: Importance.high,  // хотим heads-up баннер
);

// РЕЗУЛЬТАТ: importance НЕ ИЗМЕНИТСЯ!
// Android запоминает настройки канала при первом создании.

// РЕШЕНИЕ: новый channelId
const AndroidNotificationDetails(
  'reminders_v2',        // НОВЫЙ channelId!
  'Напоминания',
  importance: Importance.high,  // теперь работает
);
```

### 4. Не обрабатывают отказ в разрешениях

```dart
// НЕПРАВИЛЬНО: молча игнорируем отказ
await notificationService.requestPermissions();
// Пользователь нажал "Нет", но мы всё равно пытаемся
// показать уведомление. Оно просто не покажется.
await notificationService.showMedicationReminder(...);
// Пользователь не понимает, почему нет напоминаний.

// ПРАВИЛЬНО: объясняем и направляем в настройки
final granted = await notificationService.requestPermissions();
if (!granted) {
  showDialog(
    context: context,
    builder: (_) => AlertDialog(
      title: Text('Уведомления отключены'),
      content: Text(
        'Без уведомлений мы не сможем напоминать о приёме '
        'лекарств. Включите уведомления в настройках телефона.',
      ),
      actions: [
        TextButton(
          onPressed: () => openAppSettings(),
          child: Text('Открыть настройки'),
        ),
      ],
    ),
  );
}
```

### 5. Используют цветную small icon на Android

```
  НЕПРАВИЛЬНО:
  Используют обычную цветную иконку приложения как small icon.
  Результат: в статус-баре вместо красивой иконки -- белый квадрат.

  ПРАВИЛЬНО:
  Small icon должна быть МОНОХРОМНОЙ:
  - Белые пиксели -- видимая часть
  - Прозрачные пиксели -- невидимая часть
  - Никаких цветов, градиентов, фотографий

  +--------+                 +--------+
  | Цветная| --> статус-бар: | Белый  |   <-- ПЛОХО
  | иконка |                 | квадрат|
  +--------+                 +--------+

  +--------+                 +--------+
  | Моно-  | --> статус-бар: | Краси- |   <-- ХОРОШО
  | хромная|                 | вая    |
  +--------+                 +--------+
```

### 6. Создают NotificationService каждый раз заново

```dart
// НЕПРАВИЛЬНО: каждый виджет создаёт новый экземпляр
class Screen1 extends StatelessWidget {
  void notify() {
    final service = NotificationService(); // Новый экземпляр!
    service.initialize(); // Повторная инициализация!
    service.showMedicationReminder(...);
  }
}

// ПРАВИЛЬНО: один экземпляр через Riverpod (или другой DI)
final notificationServiceProvider = Provider<NotificationService>(
  (ref) => NotificationService(),
);

class Screen1 extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final service = ref.read(notificationServiceProvider);
    // Используем тот же экземпляр, который инициализирован в main()
  }
}
```

---

## Практика

### Задание 1: Базовое уведомление

Напишите функцию `showSimpleNotification(String title, String body)`,
которая показывает простое уведомление с заданным заголовком и текстом.
Используйте канал `general` с важностью `defaultImportance`.

<details>
<summary>Решение</summary>

```dart
Future<void> showSimpleNotification(
    String title, String body) async {
  const androidDetails = AndroidNotificationDetails(
    'general',
    'Общие уведомления',
    channelDescription: 'Общие уведомления приложения',
    importance: Importance.defaultImportance,
    priority: Priority.defaultPriority,
  );

  const iosDetails = DarwinNotificationDetails(
    presentAlert: true,
    presentSound: true,
  );

  const details = NotificationDetails(
    android: androidDetails,
    iOS: iosDetails,
  );

  // Генерируем уникальный id на основе текущего времени
  final id = DateTime.now().millisecondsSinceEpoch ~/ 1000;

  await _plugin.show(id, title, body, details);
}
```

</details>

### Задание 2: Deep linking

Расширьте `handleNotificationPayload()` для обработки нового типа
уведомления: `intake_confirmation`. Payload содержит:
- `medication_id` -- id лекарства
- `intake_time` -- время приёма в формате ISO 8601

При нажатии нужно открыть экран подтверждения приёма.

<details>
<summary>Решение</summary>

```dart
void handleNotificationPayload(
    String payload, BuildContext context) {
  final data = jsonDecode(payload) as Map<String, dynamic>;
  final type = data['type'] as String?;

  switch (type) {
    case 'medication_reminder':
      final medicationId = data['medication_id'] as int;
      Navigator.of(context).push(
        MaterialPageRoute(
          builder: (_) => MedicationDetailScreen(id: medicationId),
        ),
      );
      break;

    case 'intake_confirmation':
      final medicationId = data['medication_id'] as int;
      final intakeTime = DateTime.parse(
        data['intake_time'] as String,
      );
      Navigator.of(context).push(
        MaterialPageRoute(
          builder: (_) => IntakeConfirmationScreen(
            medicationId: medicationId,
            scheduledTime: intakeTime,
          ),
        ),
      );
      break;

    default:
      Navigator.of(context).pushAndRemoveUntil(
        MaterialPageRoute(
            builder: (_) => const DashboardScreen()),
        (route) => false,
      );
  }
}
```

</details>

### Задание 3: Множественные каналы

Создайте NotificationService с двумя каналами:
1. `medication_reminders` -- высокий приоритет, со звуком и вибрацией
2. `weekly_stats` -- низкий приоритет, без звука

Добавьте метод `showStatsNotification()`, который использует второй канал.

<details>
<summary>Решение</summary>

```dart
class NotificationService {
  final _plugin = FlutterLocalNotificationsPlugin();

  // Канал 1: напоминания о лекарствах
  static const _medicationDetails = AndroidNotificationDetails(
    'medication_reminders',
    'Напоминания о приёме',
    channelDescription: 'Уведомления о приёме лекарств',
    importance: Importance.high,
    priority: Priority.high,
    enableVibration: true,
    playSound: true,
  );

  // Канал 2: статистика
  static const _statsDetails = AndroidNotificationDetails(
    'weekly_stats',
    'Статистика',
    channelDescription: 'Еженедельные отчёты',
    importance: Importance.low,
    priority: Priority.low,
    enableVibration: false,
    playSound: false,
  );

  Future<void> showMedicationReminder({
    required int id,
    required String title,
    required String body,
  }) async {
    const details = NotificationDetails(
      android: _medicationDetails,
      iOS: DarwinNotificationDetails(
        presentAlert: true,
        presentBadge: true,
        presentSound: true,
      ),
    );
    await _plugin.show(id, title, body, details);
  }

  Future<void> showStatsNotification({
    required String title,
    required String body,
  }) async {
    const details = NotificationDetails(
      android: _statsDetails,
      iOS: DarwinNotificationDetails(
        presentAlert: true,
        presentBadge: false,
        presentSound: false,
      ),
    );
    // id для статистики -- фиксированный (обновляет предыдущий)
    await _plugin.show(99999, title, body, details);
  }
}
```

</details>

### Задание 4: Отладочный вывод

Напишите функцию `debugPrintPendingNotifications()`, которая получает
список всех запланированных уведомлений и красиво печатает их в консоль
в формате:

```
=== Запланированные уведомления (3) ===
  #100: "Пора принять Витамин D" -- payload: {"medication_id": 42}
  #101: "Пора принять Омега-3" -- payload: {"medication_id": 43}
  #200: "Еженедельная статистика" -- payload: {"type": "stats"}
==========================================
```

<details>
<summary>Решение</summary>

```dart
Future<void> debugPrintPendingNotifications() async {
  final pending = await _plugin.pendingNotificationRequests();

  print('=== Запланированные уведомления (${pending.length}) ===');
  for (final request in pending) {
    print('  #${request.id}: "${request.title}" '
        '-- payload: ${request.payload}');
  }
  print('=' * 50);
}
```

</details>

---

## Что дальше

В этом файле мы научились работать с локальными уведомлениями в Flutter:
от установки пакета до полноценного NotificationService. Вы теперь умеете:

- Устанавливать и настраивать flutter_local_notifications
- Инициализировать плагин с правильными настройками для Android и iOS
- Показывать уведомления с каналами, приоритетами и payload
- Обрабатывать нажатия на уведомления во всех состояниях приложения
- Отменять уведомления и группировать их
- Запрашивать разрешения в правильный момент

Но пока мы показывали уведомления только **немедленно** (метод `show()`).
Для IsterApp нам нужно **планировать** уведомления на будущее: "Витамин D
в 9:00 каждый день", "Омега-3 в 14:00 по будням". Это требует работы
с часовыми поясами и методом `zonedSchedule()`.

В следующем файле мы разберём **Планирование уведомлений по расписанию**:
пакет `timezone`, метод `zonedSchedule()`, повторяющиеся уведомления
и полный сценарий IsterApp от создания расписания до отмены.

**Следующий файл**: `03-scheduling.md` -- Планирование уведомлений по расписанию
