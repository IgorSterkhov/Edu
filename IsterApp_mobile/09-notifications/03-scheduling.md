# Планирование уведомлений по расписанию

## Что вы узнаете

- Зачем нужно планирование уведомлений и какие задачи оно решает
- Что такое пакет timezone (tz) и зачем нужны часовые пояса
- Как инициализировать timezone и работать с TZDateTime
- Что такое DST (летнее/зимнее время) и почему нельзя использовать обычный DateTime
- Как работает метод zonedSchedule() -- планирование с учётом часового пояса
- Как создавать повторяющиеся уведомления: каждый день, по дням недели
- Как использовать matchDateTimeComponents для повторений
- Как управлять расписанием: список запланированных, отмена по id, отмена всех
- Какие ограничения есть на Android: exact alarms, battery optimization
- Как уведомления переживают перезагрузку устройства
- Полный сценарий IsterApp: от создания расписания до отмены

---

## Простыми словами

### Аналогия: расписание поездов

Представьте железнодорожную станцию. У каждого поезда есть **расписание**:

```
  РАСПИСАНИЕ ПОЕЗДОВ (аналогия с уведомлениями)

  +------+------------------+------------------+---------------+
  | Поезд| Время            | Направление      | Повторение    |
  +------+------------------+------------------+---------------+
  | #100 | 09:00            | Витамин D        | Ежедневно     |
  | #101 | 21:00            | Витамин D        | Ежедневно     |
  | #200 | 14:00            | Омега-3          | Пн, Ср, Пт   |
  | #300 | 08:00 (1 раз)    | Визит к врачу    | Однократно    |
  +------+------------------+------------------+---------------+

  Важные свойства расписания:
  - Каждый поезд имеет НОМЕР (id) -- по нему можно отменить
  - Время указано в МЕСТНОМ часовом поясе (не UTC!)
  - Повторение: ежедневно, по дням недели или однократно
  - Можно ОТМЕНИТЬ конкретный поезд, не трогая остальные
  - Расписание переживает "перезагрузку станции" (перезагрузку телефона)
```

Почему важен **часовой пояс**? Представьте: вы в Москве, время 09:00 MSK.
Вы запланировали уведомление на 09:00. Если система использует UTC (время
по Гринвичу), уведомление придёт в 06:00 UTC = 09:00 MSK. Но если вы
перелетели в Новосибирск (UTC+7), то 06:00 UTC = 13:00 NOVT. Ваше
"утреннее" уведомление придёт после обеда!

Пакет `timezone` решает эту проблему: он всегда показывает уведомление
в **правильное местное время**, учитывая часовой пояс устройства.

```
  БЕЗ timezone:                          С timezone:

  Москва, 09:00 MSK                     Москва, 09:00 MSK
  Уведомление: 09:00 (ОК)              Уведомление: 09:00 (ОК)
       |                                     |
  Перелёт в Новосибирск                 Перелёт в Новосибирск
       |                                     |
  Уведомление: 13:00 (НЕПРАВИЛЬНО!)    Уведомление: 09:00 (ОК!)
  (потому что 06:00 UTC = 13:00 NOVT)  (timezone пересчитал)
```

---

## Как это работает

### Зачем пакет timezone

Стандартный Dart класс `DateTime` знает только два режима:
- `DateTime.now()` -- текущее местное время (без информации о часовом поясе)
- `DateTime.now().toUtc()` -- время в UTC

Но `DateTime` **не знает**, в каком часовом поясе находится устройство,
и не умеет учитывать **DST** (Daylight Saving Time -- переход на
летнее/зимнее время).

```
  DateTime:                              TZDateTime (timezone):

  DateTime(2025, 3, 30, 9, 0)          TZDateTime(moscow, 2025, 3, 30, 9, 0)
  "30 марта 2025, 09:00"               "30 марта 2025, 09:00 MSK (UTC+3)"
  Не знает часовой пояс.               Знает часовой пояс!
  Не знает про DST.                    Знает про DST!

  Проблема DST:
  В Европе 30 марта 2025 переводят часы на летнее время.
  Час с 02:00 до 03:00 НЕ СУЩЕСТВУЕТ.
  DateTime не знает об этом.
  TZDateTime знает и корректно обрабатывает.
```

### Установка пакета timezone

```yaml
# pubspec.yaml
dependencies:
  flutter_local_notifications: ^16.3.0
  timezone: ^0.9.0
```

```bash
flutter pub get
```

### Инициализация timezone

```dart
import 'package:timezone/data/latest_all.dart' as tz;
import 'package:timezone/timezone.dart' as tz;

/// Инициализация часовых поясов.
/// Вызывается ОДИН РАЗ при запуске приложения.
void initializeTimezones() {
  // Загружает базу данных всех часовых поясов мира.
  // Эта база содержит информацию о:
  // - Смещениях относительно UTC для каждого региона
  // - Датах перехода на летнее/зимнее время (DST)
  // - Исторических изменениях часовых поясов
  tz.initializeTimeZones();

  // Теперь можно работать с любым часовым поясом:
  // tz.getLocation('Europe/Moscow')     -- Москва (UTC+3)
  // tz.getLocation('Asia/Novosibirsk')  -- Новосибирск (UTC+7)
  // tz.getLocation('America/New_York')  -- Нью-Йорк (UTC-5 / UTC-4 DST)
  // tz.getLocation('Europe/London')     -- Лондон (UTC+0 / UTC+1 DST)
}
```

### Определение локального часового пояса

Для планирования уведомлений нам нужно знать **текущий часовой пояс
устройства**. Есть несколько способов:

```dart
import 'package:timezone/timezone.dart' as tz;
import 'package:flutter_local_notifications/flutter_local_notifications.dart';

/// Получить текущий часовой пояс устройства
tz.Location getLocalTimezone() {
  // Способ 1: Использовать tz.local
  // Работает после вызова tz.initializeTimeZones()
  // Возвращает часовой пояс устройства
  return tz.local;
}

/// Создать TZDateTime для текущего момента
tz.TZDateTime now() {
  // tz.TZDateTime.now(tz.local) -- текущее время
  // с информацией о часовом поясе
  return tz.TZDateTime.now(tz.local);
}
```

### Работа с TZDateTime

```dart
import 'package:timezone/timezone.dart' as tz;

void tzDateTimeExamples() {
  // Получаем локацию (часовой пояс)
  final moscow = tz.getLocation('Europe/Moscow');

  // Создаём TZDateTime -- дату со знанием часового пояса
  final scheduledDate = tz.TZDateTime(
    moscow,         // часовой пояс
    2025, 6, 15,    // год, месяц, день
    9, 0, 0,        // часы, минуты, секунды
  );

  print(scheduledDate);
  // 2025-06-15 09:00:00.000+0300
  // "+0300" -- это смещение UTC+3 (Москва)

  // Текущее время в часовом поясе устройства
  final nowLocal = tz.TZDateTime.now(tz.local);
  print(nowLocal);
  // 2025-06-07 14:30:00.000+0300

  // Конвертация обычного DateTime в TZDateTime
  final regularDateTime = DateTime(2025, 6, 15, 9, 0);
  final tzDateTime = tz.TZDateTime.from(regularDateTime, tz.local);
  // Теперь tzDateTime "знает" свой часовой пояс
}
```

Схема взаимосвязи:

```
  DateTime                    TZDateTime
  +------------------+        +---------------------------+
  | 2025-06-15 09:00 |        | 2025-06-15 09:00          |
  |                  |        | Location: Europe/Moscow   |
  | Не знает часовой |        | Offset: +03:00            |
  | пояс             |        | DST: нет                  |
  +------------------+        +---------------------------+
         |                              |
         | Нельзя точно                 | Можно точно
         | сказать "когда"              | определить момент
         | в UTC                        | в UTC: 06:00 UTC
```

---

## zonedSchedule() -- планирование с учётом часового пояса

Это основной метод для планирования уведомлений в будущем. Он "ставит
будильник" на конкретное время с учётом часового пояса.

### Базовый вызов

```dart
import 'package:flutter_local_notifications/flutter_local_notifications.dart';
import 'package:timezone/timezone.dart' as tz;

/// Запланировать уведомление на конкретное время
Future<void> scheduleNotification({
  required int id,
  required String title,
  required String body,
  required tz.TZDateTime scheduledTime,
  String? payload,
}) async {
  await _plugin.zonedSchedule(
    // id -- уникальный идентификатор.
    // По этому id можно отменить уведомление: cancel(id)
    // Если запланировать с тем же id -- предыдущее будет заменено.
    id,

    // title -- заголовок уведомления
    title,

    // body -- текст уведомления
    body,

    // scheduledTime -- КОГДА показать уведомление.
    // Обязательно TZDateTime, а не обычный DateTime!
    scheduledTime,

    // notificationDetails -- настройки для каждой платформы
    const NotificationDetails(
      android: AndroidNotificationDetails(
        'medication_reminders',
        'Напоминания о приёме',
        channelDescription: 'Уведомления о приёме лекарств',
        importance: Importance.high,
        priority: Priority.high,
      ),
      iOS: DarwinNotificationDetails(
        presentAlert: true,
        presentBadge: true,
        presentSound: true,
      ),
    ),

    // Как интерпретировать время на iOS.
    // .wallClockTime -- "настенные часы": если пользователь
    // перевёл часы, уведомление придёт по новому времени.
    uiLocalNotificationDateInterpretation:
        UILocalNotificationDateInterpretation.wallClockTime,

    // payload -- данные для обработки нажатия
    payload: payload,
  );
}
```

### Пример: запланировать уведомление на сегодня в 21:00

```dart
Future<void> scheduleTonight() async {
  // Вычисляем "ближайшее 21:00"
  final now = tz.TZDateTime.now(tz.local);
  var scheduledTime = tz.TZDateTime(
    tz.local,
    now.year,
    now.month,
    now.day,
    21, 0, // 21:00
  );

  // Если 21:00 уже прошло сегодня -- планируем на завтра
  if (scheduledTime.isBefore(now)) {
    scheduledTime = scheduledTime.add(const Duration(days: 1));
  }

  await scheduleNotification(
    id: 101,
    title: 'Пора принять Витамин D',
    body: '2000 МЕ -- вечерняя доза',
    scheduledTime: scheduledTime,
    payload: '{"medication_id": 42, "schedule_id": 7}',
  );

  print('Уведомление запланировано на: $scheduledTime');
  // Уведомление запланировано на: 2025-06-15 21:00:00.000+0300
}
```

Визуально:

```
  Ваш код: scheduleTonight()
       |
       v
  zonedSchedule(id: 101, time: 2025-06-15 21:00 +0300)
       |
       v
  +------------------------------------------+
  | Операционная система                     |
  |                                          |
  | AlarmManager (Android):                  |
  | "Поставь будильник на 21:00 местного     |
  |  времени. Когда сработает -- покажи      |
  |  уведомление #101."                      |
  +------------------------------------------+
       |
       | ... проходит время ...
       | ... 21:00 ...
       |
       v
  +------------------------------------------+
  |  ДЗЗЗЗ! Уведомление на экране!           |
  |                                          |
  |  +------------------------------------+  |
  |  | [icon]  IsterApp            21:00  |  |
  |  |                                    |  |
  |  |  Пора принять Витамин D            |  |
  |  |  2000 МЕ -- вечерняя доза         |  |
  |  +------------------------------------+  |
  +------------------------------------------+
```

---

## Повторяющиеся уведомления

### matchDateTimeComponents -- магия повторений

Параметр `matchDateTimeComponents` превращает одноразовое уведомление в
**повторяющееся**. Он говорит системе: "Показывай это уведомление каждый
раз, когда текущее время совпадает с указанными компонентами."

```
  DateTimeComponents.time
  ─────────────────────────
  Совпадение по: ЧАСАМ и МИНУТАМ
  Результат: уведомление КАЖДЫЙ ДЕНЬ в это время

  Пример: scheduledTime = 2025-06-15 09:00
  Уведомления придут:
  - 15 июня 09:00 ✓
  - 16 июня 09:00 ✓
  - 17 июня 09:00 ✓
  - ... и так каждый день

  DateTimeComponents.dayOfWeekAndTime
  ─────────────────────────────────────
  Совпадение по: ДЕНЬ НЕДЕЛИ + ЧАСЫ + МИНУТЫ
  Результат: уведомление В ОПРЕДЕЛЁННЫЕ ДНИ НЕДЕЛИ

  Пример: scheduledTime = 2025-06-16 14:00 (понедельник)
  Уведомления придут:
  - Пн 16 июня 14:00 ✓
  - Пн 23 июня 14:00 ✓
  - Пн 30 июня 14:00 ✓
  - ... каждый понедельник в 14:00

  DateTimeComponents.dateAndTime
  ───────────────────────────────
  Совпадение по: ЧИСЛО МЕСЯЦА + ЧАСЫ + МИНУТЫ
  Результат: уведомление В ОПРЕДЕЛЁННЫЙ ДЕНЬ КАЖДОГО МЕСЯЦА

  Пример: scheduledTime = 2025-06-15 09:00
  Уведомления придут:
  - 15 июня 09:00 ✓
  - 15 июля 09:00 ✓
  - 15 августа 09:00 ✓
  - ... 15-го числа каждого месяца
```

### Ежедневное уведомление

Самый частый сценарий для IsterApp: "Принимай Витамин D каждый день в 9:00".

```dart
/// Запланировать ежедневное уведомление в указанное время
Future<void> scheduleDailyReminder({
  required int id,
  required String medicationName,
  required String dosage,
  required int hour,
  required int minute,
  required int medicationId,
}) async {
  // Вычисляем ближайшее наступление указанного времени
  final scheduledTime = _nextInstanceOfTime(hour, minute);

  await _plugin.zonedSchedule(
    id,
    'Пора принять $medicationName',
    dosage,
    scheduledTime,
    const NotificationDetails(
      android: AndroidNotificationDetails(
        'medication_reminders',
        'Напоминания о приёме',
        channelDescription: 'Уведомления о приёме лекарств',
        importance: Importance.high,
        priority: Priority.high,
      ),
      iOS: DarwinNotificationDetails(
        presentAlert: true,
        presentBadge: true,
        presentSound: true,
      ),
    ),
    uiLocalNotificationDateInterpretation:
        UILocalNotificationDateInterpretation.wallClockTime,
    // matchDateTimeComponents.time -- ЕЖЕДНЕВНО в это время
    matchDateTimeComponents: DateTimeComponents.time,
    payload: jsonEncode({
      'type': 'medication_reminder',
      'medication_id': medicationId,
    }),
  );
}

/// Вычислить ближайшее наступление указанного времени
tz.TZDateTime _nextInstanceOfTime(int hour, int minute) {
  final now = tz.TZDateTime.now(tz.local);

  // Создаём сегодняшнюю дату с указанным временем
  var scheduledDate = tz.TZDateTime(
    tz.local,
    now.year,
    now.month,
    now.day,
    hour,
    minute,
  );

  // Если указанное время уже прошло сегодня -- берём завтра
  if (scheduledDate.isBefore(now)) {
    scheduledDate = scheduledDate.add(const Duration(days: 1));
  }

  return scheduledDate;
}
```

Визуальная схема:

```
  scheduleDailyReminder(
    hour: 9, minute: 0,
    matchDateTimeComponents: DateTimeComponents.time
  )

  Текущее время: 15 июня, 14:30

  Вычисленное время:
  _nextInstanceOfTime(9, 0)
  -> 15 июня 09:00 -- уже прошло!
  -> 16 июня 09:00 -- берём это

  Система получает:
  "Покажи уведомление 16 июня в 09:00
   и ПОВТОРЯЙ КАЖДЫЙ ДЕНЬ в 09:00"

  Результат:
  16 июня 09:00 -- ДЗЗЗЗ!
  17 июня 09:00 -- ДЗЗЗЗ!
  18 июня 09:00 -- ДЗЗЗЗ!
  ... (пока не отменим)
```

### Уведомление по дням недели

Иногда лекарство принимают не каждый день. Например, "Омега-3 по
понедельникам, средам и пятницам в 14:00".

```dart
/// Запланировать уведомление на определённый день недели
///
/// [dayOfWeek] -- день недели: 1 = понедельник, 7 = воскресенье
Future<void> scheduleWeeklyReminder({
  required int id,
  required String medicationName,
  required String dosage,
  required int hour,
  required int minute,
  required int dayOfWeek,
  required int medicationId,
}) async {
  final scheduledTime = _nextInstanceOfDayAndTime(
    dayOfWeek, hour, minute,
  );

  await _plugin.zonedSchedule(
    id,
    'Пора принять $medicationName',
    dosage,
    scheduledTime,
    const NotificationDetails(
      android: AndroidNotificationDetails(
        'medication_reminders',
        'Напоминания о приёме',
        channelDescription: 'Уведомления о приёме лекарств',
        importance: Importance.high,
        priority: Priority.high,
      ),
      iOS: DarwinNotificationDetails(
        presentAlert: true,
        presentBadge: true,
        presentSound: true,
      ),
    ),
    uiLocalNotificationDateInterpretation:
        UILocalNotificationDateInterpretation.wallClockTime,
    // dayOfWeekAndTime -- в этот день недели + время
    matchDateTimeComponents: DateTimeComponents.dayOfWeekAndTime,
    payload: jsonEncode({
      'type': 'medication_reminder',
      'medication_id': medicationId,
    }),
  );
}

/// Вычислить ближайшее наступление указанного дня недели и времени
///
/// Пример: dayOfWeek=1 (Пн), hour=14, minute=0
/// Если сейчас среда -- вернёт следующий понедельник 14:00
tz.TZDateTime _nextInstanceOfDayAndTime(
  int dayOfWeek, int hour, int minute,
) {
  var scheduledDate = _nextInstanceOfTime(hour, minute);

  // Сдвигаем дату до нужного дня недели
  // scheduledDate.weekday: 1=Пн, 2=Вт, ..., 7=Вс
  while (scheduledDate.weekday != dayOfWeek) {
    scheduledDate = scheduledDate.add(const Duration(days: 1));
  }

  return scheduledDate;
}
```

Для расписания "Пн, Ср, Пт в 14:00" нужно создать **три** уведомления:

```dart
/// Пример: Омега-3 по Пн, Ср, Пт в 14:00
void scheduleOmega3() {
  final days = [
    DateTime.monday,     // 1
    DateTime.wednesday,  // 3
    DateTime.friday,     // 5
  ];

  for (var i = 0; i < days.length; i++) {
    scheduleWeeklyReminder(
      // Уникальный id: medicationId * 100 + индекс дня
      // Омега-3 (id=43): 4300, 4301, 4302
      id: 43 * 100 + i,
      medicationName: 'Омега-3',
      dosage: '1000 мг',
      hour: 14,
      minute: 0,
      dayOfWeek: days[i],
      medicationId: 43,
    );
  }
  // Результат: 3 запланированных уведомления
  // #4300: каждый Пн в 14:00
  // #4301: каждую Ср в 14:00
  // #4302: каждую Пт в 14:00
}
```

### periodicallyShow() -- простое повторение

Помимо `zonedSchedule()` с `matchDateTimeComponents`, есть более простой
метод для повторяющихся уведомлений:

```dart
/// Показывать уведомление с фиксированным интервалом
Future<void> showPeriodic() async {
  await _plugin.periodicallyShow(
    42,
    'Напоминание',
    'Не забудьте выпить воду',
    // Интервал повторения (фиксированный набор):
    RepeatInterval.everyMinute,  // каждую минуту (для тестирования)
    // RepeatInterval.hourly,     // каждый час
    // RepeatInterval.daily,      // каждый день
    // RepeatInterval.weekly,     // каждую неделю
    const NotificationDetails(
      android: AndroidNotificationDetails(
        'water_reminders',
        'Напоминания о воде',
      ),
    ),
  );
}
```

**Ограничение**: `periodicallyShow()` НЕ позволяет задать точное время.
Он просто повторяет уведомление с интервалом от момента вызова. Для
IsterApp этот метод **не подходит** -- нам нужно точное время ("в 9:00"),
а не "каждые 24 часа от текущего момента".

```
  periodicallyShow (RepeatInterval.daily):
  Вызван в 14:37 -> уведомления в 14:37 каждый день

  zonedSchedule (matchDateTimeComponents: time):
  Время: 09:00 -> уведомления ТОЧНО в 09:00 каждый день

  Для лекарств нужно ТОЧНОЕ время -> используем zonedSchedule
```

---

## Управление расписанием

### Получить список запланированных уведомлений

```dart
/// Получить все запланированные уведомления
Future<void> printScheduledNotifications() async {
  final pending = await _plugin.pendingNotificationRequests();

  print('=== Запланированные уведомления (${pending.length}) ===');
  for (final request in pending) {
    print('  id: ${request.id}');
    print('  title: ${request.title}');
    print('  body: ${request.body}');
    print('  payload: ${request.payload}');
    print('  ---');
  }
}

// Пример вывода:
// === Запланированные уведомления (4) ===
//   id: 700
//   title: Пора принять Витамин D
//   body: 2000 МЕ -- утренняя доза
//   payload: {"medication_id": 42, "schedule_id": 7}
//   ---
//   id: 701
//   title: Пора принять Витамин D
//   body: 2000 МЕ -- вечерняя доза
//   payload: {"medication_id": 42, "schedule_id": 7}
//   ---
//   id: 4300
//   title: Пора принять Омега-3
//   body: 1000 мг
//   payload: {"medication_id": 43, "schedule_id": 8}
//   ---
//   ...
```

### Отмена по id

```dart
/// Отменить конкретное уведомление
Future<void> cancelNotification(int id) async {
  await _plugin.cancel(id);
  // Уведомление #id больше не придёт
  // Если оно повторяющееся -- все будущие повторения тоже отменяются
}

/// Отменить все уведомления для конкретного лекарства
///
/// Использует схему id: medicationId * 100 + index
Future<void> cancelMedicationNotifications(int medicationId) async {
  // Допустим, у лекарства максимум 10 временных слотов
  for (var i = 0; i < 10; i++) {
    await _plugin.cancel(medicationId * 100 + i);
  }
}
```

### Отмена всех уведомлений

```dart
/// Отменить ВСЕ уведомления приложения
Future<void> cancelAllNotifications() async {
  await _plugin.cancelAll();
  // Используется при:
  // - Выходе из аккаунта
  // - Полной очистке расписаний
  // - Отключении уведомлений в настройках приложения
}
```

### Обновление расписания

Когда пользователь меняет время приёма (например, с 9:00 на 10:00),
нужно **сначала отменить** старое уведомление, а потом **создать новое**:

```dart
/// Обновить время уведомления
Future<void> updateSchedule({
  required int id,
  required String title,
  required String body,
  required int newHour,
  required int newMinute,
  String? payload,
}) async {
  // Шаг 1: отменяем старое уведомление с этим id
  await _plugin.cancel(id);

  // Шаг 2: планируем новое с тем же id, но новым временем
  final newTime = _nextInstanceOfTime(newHour, newMinute);

  await _plugin.zonedSchedule(
    id,       // тот же id
    title,
    body,
    newTime,  // новое время
    const NotificationDetails(
      android: AndroidNotificationDetails(
        'medication_reminders',
        'Напоминания о приёме',
        importance: Importance.high,
        priority: Priority.high,
      ),
      iOS: DarwinNotificationDetails(
        presentAlert: true,
        presentBadge: true,
        presentSound: true,
      ),
    ),
    uiLocalNotificationDateInterpretation:
        UILocalNotificationDateInterpretation.wallClockTime,
    matchDateTimeComponents: DateTimeComponents.time,
    payload: payload,
  );
}
```

---

## Ограничения и подводные камни

### Android: Exact Alarms

Начиная с Android 12 (API 31), для **точного** планирования уведомлений
нужно разрешение `SCHEDULE_EXACT_ALARM`. Без него система может показать
уведомление с задержкой (из-за Doze mode и оптимизации батареи).

```
  С SCHEDULE_EXACT_ALARM:            Без разрешения:

  Запланировано на 09:00             Запланировано на 09:00
       |                                  |
  09:00:00 -- ДЗЗЗЗ!                09:00 -- система "спит"
  (точно вовремя)                   09:07 -- система проснулась
                                    09:07 -- ДЗЗЗЗ!
                                    (опоздание на 7 минут!)
```

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.SCHEDULE_EXACT_ALARM"/>
```

На Android 13+ (API 33) пользователь может **отозвать** это разрешение
в настройках. Проверяйте его наличие:

```dart
/// Проверить, разрешены ли exact alarms
Future<bool> checkExactAlarmPermission() async {
  final androidPlugin = _plugin
      .resolvePlatformSpecificImplementation<
          AndroidFlutterLocalNotificationsPlugin>();

  if (androidPlugin == null) return true; // Не Android

  // Проверяем, разрешены ли точные будильники
  final granted =
      await androidPlugin.requestExactAlarmsPermission();
  return granted ?? false;
}
```

### Battery Optimization (оптимизация батареи)

Android агрессивно экономит батарею. Если приложение находится в списке
оптимизируемых, уведомления могут приходить с задержкой или не приходить
вовсе.

```
  ╔═══════════════════════════════════════════════════╗
  ║  ОПТИМИЗАЦИЯ БАТАРЕИ                             ║
  ╠═══════════════════════════════════════════════════╣
  ║                                                   ║
  ║  Doze Mode (Android 6.0+):                        ║
  ║  Когда экран выключен, система периодически        ║
  ║  "засыпает" и откладывает все задачи,             ║
  ║  включая уведомления.                              ║
  ║                                                   ║
  ║  App Standby:                                      ║
  ║  Если приложение не используется долго,             ║
  ║  его уведомления могут задерживаться.               ║
  ║                                                   ║
  ║  Производители (Samsung, Xiaomi, Huawei):          ║
  ║  Добавляют СВОЮ оптимизацию поверх стандартной!    ║
  ║  На некоторых устройствах уведомления могут         ║
  ║  не приходить вовсе, если приложение "убито"       ║
  ║  системой.                                         ║
  ║                                                   ║
  ║  Решение:                                          ║
  ║  Попросить пользователя отключить оптимизацию     ║
  ║  батареи для IsterApp в настройках телефона.       ║
  ║                                                   ║
  ║  Настройки -> Батарея -> IsterApp ->               ║
  ║  "Не оптимизировать"                               ║
  ╚═══════════════════════════════════════════════════╝
```

### Перезагрузка устройства (Boot Receiver)

При перезагрузке телефона все запланированные alarm'ы **сбрасываются**.
Но если вы правильно настроили `ScheduledNotificationBootReceiver`
в AndroidManifest.xml (из предыдущего файла), пакет flutter_local_notifications
**автоматически** восстановит запланированные уведомления.

```
  Телефон включён:
  Уведомления: #700 (09:00), #701 (21:00), #4300 (14:00 Пн)
       |
  Телефон перезагружается
       |
  BootReceiver получает BOOT_COMPLETED
       |
  Восстанавливает все запланированные уведомления:
  #700 (09:00) ✓
  #701 (21:00) ✓
  #4300 (14:00 Пн) ✓
       |
  Всё работает как прежде!
```

**Важно:** для этого в AndroidManifest.xml должен быть:
```xml
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED"/>
<receiver android:name="com.dexterous.flutterlocalnotifications.ScheduledNotificationBootReceiver"
    android:exported="false">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED"/>
    </intent-filter>
</receiver>
```

### Ограничение количества уведомлений

Android имеет ограничение на количество запланированных alarm'ов.
Типичный лимит -- **500** exact alarms на приложение. Для IsterApp
это обычно достаточно (даже при 50 лекарствах по 10 временных слотов),
но стоит помнить об этом.

```
  Рассчитаем для IsterApp:
  - 10 лекарств по 3 приёма в день = 30 уведомлений
  - Ежедневные + по дням недели = ~50 уведомлений
  - Запас: 500 - 50 = 450 свободных слотов
  - Проблем не ожидается!

  Но если бы мы планировали на год вперёд
  (без matchDateTimeComponents):
  - 30 уведомлений * 365 дней = 10 950 уведомлений
  - ПРЕВЫШЕНИЕ ЛИМИТА!
  - Поэтому matchDateTimeComponents -- это спасение:
    система сама повторяет уведомление, и нужен
    только ОДИН alarm.
```

---

## Пример из IsterApp: полный сценарий

Давайте пройдём весь путь от создания расписания до отмены. Это реальный
сценарий, который будет в IsterApp.

### Сценарий: "Витамин D в 9:00 и 21:00 каждый день"

```
  Шаг 1: Пользователь создаёт расписание
  +--------------------------------------------------+
  |  Новое расписание                                |
  |                                                  |
  |  Лекарство: [Витамин D ▼]                       |
  |  Дозировка: 2000 МЕ                             |
  |  Инструкции: после еды                           |
  |                                                  |
  |  Время приёма:                                   |
  |  [ 09:00 ]  [+]                                  |
  |  [ 21:00 ]  [+]                                  |
  |                                                  |
  |  Повторение: [Каждый день ▼]                     |
  |                                                  |
  |  [Сохранить расписание]                          |
  +--------------------------------------------------+
```

### Код: ScheduleNotificationService

```dart
import 'dart:convert';
import 'package:flutter_local_notifications/flutter_local_notifications.dart';
import 'package:timezone/timezone.dart' as tz;

/// Сервис для управления расписанием уведомлений в IsterApp.
///
/// Связывает бизнес-логику расписаний с системой уведомлений.
/// Один schedule (расписание) может содержать несколько time slots
/// (временных слотов), каждый из которых -- отдельное уведомление.
class ScheduleNotificationService {
  final FlutterLocalNotificationsPlugin _plugin;

  ScheduleNotificationService(this._plugin);

  // Настройки уведомлений (общие для всех расписаний)
  static const _androidDetails = AndroidNotificationDetails(
    'medication_reminders',
    'Напоминания о приёме',
    channelDescription: 'Уведомления о приёме лекарств и БАДов',
    importance: Importance.high,
    priority: Priority.high,
    showWhen: true,
    enableVibration: true,
  );

  static const _iosDetails = DarwinNotificationDetails(
    presentAlert: true,
    presentBadge: true,
    presentSound: true,
  );

  static const _details = NotificationDetails(
    android: _androidDetails,
    iOS: _iosDetails,
  );

  // ==============================================================
  //  СОЗДАНИЕ РАСПИСАНИЯ
  // ==============================================================

  /// Создать ежедневное расписание с несколькими временными слотами.
  ///
  /// Пример: "Витамин D в 9:00 и 21:00 каждый день"
  /// - scheduleId = 7
  /// - medicationId = 42
  /// - times = [(9, 0), (21, 0)]
  ///
  /// Создаёт 2 уведомления с id: 700 и 701
  Future<void> createDailySchedule({
    required int scheduleId,
    required int medicationId,
    required String medicationName,
    required String dosage,
    String? instructions,
    required List<({int hour, int minute})> times,
  }) async {
    for (var i = 0; i < times.length; i++) {
      final time = times[i];

      // Генерируем уникальный id для уведомления
      // Схема: scheduleId * 100 + индекс временного слота
      final notificationId = scheduleId * 100 + i;

      // Формируем текст
      final body = instructions != null
          ? '$dosage -- $instructions'
          : dosage;

      // Вычисляем ближайшее наступление времени
      final scheduledTime = _nextInstanceOfTime(
        time.hour, time.minute,
      );

      // Формируем payload для deep linking
      final payload = jsonEncode({
        'type': 'medication_reminder',
        'medication_id': medicationId,
        'schedule_id': scheduleId,
        'scheduled_time':
            '${time.hour.toString().padLeft(2, '0')}:'
            '${time.minute.toString().padLeft(2, '0')}',
      });

      // Планируем ежедневное уведомление
      await _plugin.zonedSchedule(
        notificationId,
        'Пора принять $medicationName',
        body,
        scheduledTime,
        _details,
        uiLocalNotificationDateInterpretation:
            UILocalNotificationDateInterpretation.wallClockTime,
        matchDateTimeComponents: DateTimeComponents.time,
        payload: payload,
      );
    }
  }

  /// Создать расписание по дням недели.
  ///
  /// Пример: "Омега-3 в 14:00 по Пн, Ср, Пт"
  /// - scheduleId = 8
  /// - medicationId = 43
  /// - dayTimes = [(1, 14, 0), (3, 14, 0), (5, 14, 0)]
  ///
  /// Создаёт 3 уведомления с id: 800, 801, 802
  Future<void> createWeeklySchedule({
    required int scheduleId,
    required int medicationId,
    required String medicationName,
    required String dosage,
    String? instructions,
    required List<({int dayOfWeek, int hour, int minute})> dayTimes,
  }) async {
    for (var i = 0; i < dayTimes.length; i++) {
      final dt = dayTimes[i];
      final notificationId = scheduleId * 100 + i;

      final body = instructions != null
          ? '$dosage -- $instructions'
          : dosage;

      final scheduledTime = _nextInstanceOfDayAndTime(
        dt.dayOfWeek, dt.hour, dt.minute,
      );

      final payload = jsonEncode({
        'type': 'medication_reminder',
        'medication_id': medicationId,
        'schedule_id': scheduleId,
        'day_of_week': dt.dayOfWeek,
        'scheduled_time':
            '${dt.hour.toString().padLeft(2, '0')}:'
            '${dt.minute.toString().padLeft(2, '0')}',
      });

      await _plugin.zonedSchedule(
        notificationId,
        'Пора принять $medicationName',
        body,
        scheduledTime,
        _details,
        uiLocalNotificationDateInterpretation:
            UILocalNotificationDateInterpretation.wallClockTime,
        matchDateTimeComponents:
            DateTimeComponents.dayOfWeekAndTime,
        payload: payload,
      );
    }
  }

  // ==============================================================
  //  ОТМЕНА РАСПИСАНИЯ
  // ==============================================================

  /// Отменить все уведомления для расписания.
  ///
  /// [scheduleId] -- id расписания
  /// [timeSlotCount] -- сколько временных слотов было в расписании
  Future<void> cancelSchedule(
    int scheduleId, {
    int timeSlotCount = 10,
  }) async {
    for (var i = 0; i < timeSlotCount; i++) {
      await _plugin.cancel(scheduleId * 100 + i);
    }
  }

  /// Отменить ВСЕ уведомления (выход из аккаунта)
  Future<void> cancelAll() async {
    await _plugin.cancelAll();
  }

  // ==============================================================
  //  ОБНОВЛЕНИЕ РАСПИСАНИЯ
  // ==============================================================

  /// Обновить расписание: отменить старое, создать новое.
  ///
  /// Пример: пользователь изменил время с 9:00 на 10:00
  Future<void> updateDailySchedule({
    required int scheduleId,
    required int medicationId,
    required String medicationName,
    required String dosage,
    String? instructions,
    required List<({int hour, int minute})> newTimes,
    int oldTimeSlotCount = 10,
  }) async {
    // Шаг 1: отменяем старые уведомления
    await cancelSchedule(scheduleId,
        timeSlotCount: oldTimeSlotCount);

    // Шаг 2: создаём новые
    await createDailySchedule(
      scheduleId: scheduleId,
      medicationId: medicationId,
      medicationName: medicationName,
      dosage: dosage,
      instructions: instructions,
      times: newTimes,
    );
  }

  // ==============================================================
  //  ОТЛАДКА
  // ==============================================================

  /// Получить все запланированные уведомления для отладки
  Future<List<PendingNotificationRequest>> getPending() async {
    return _plugin.pendingNotificationRequests();
  }

  /// Напечатать все запланированные уведомления
  Future<void> debugPrint() async {
    final pending = await getPending();
    print('=== Запланировано уведомлений: ${pending.length} ===');
    for (final p in pending) {
      print('  #${p.id}: ${p.title} | ${p.body}');
    }
    print('=' * 50);
  }

  // ==============================================================
  //  ВСПОМОГАТЕЛЬНЫЕ МЕТОДЫ
  // ==============================================================

  tz.TZDateTime _nextInstanceOfTime(int hour, int minute) {
    final now = tz.TZDateTime.now(tz.local);
    var scheduled = tz.TZDateTime(
      tz.local, now.year, now.month, now.day, hour, minute,
    );
    if (scheduled.isBefore(now)) {
      scheduled = scheduled.add(const Duration(days: 1));
    }
    return scheduled;
  }

  tz.TZDateTime _nextInstanceOfDayAndTime(
    int dayOfWeek, int hour, int minute,
  ) {
    var scheduled = _nextInstanceOfTime(hour, minute);
    while (scheduled.weekday != dayOfWeek) {
      scheduled = scheduled.add(const Duration(days: 1));
    }
    return scheduled;
  }
}
```

### Использование: полный сценарий

```dart
// Инициализация (в main.dart)
void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // 1. Инициализируем часовые пояса
  tz.initializeTimeZones();

  // 2. Инициализируем уведомления
  final plugin = FlutterLocalNotificationsPlugin();
  // ... (initialize как в предыдущем файле)

  // 3. Создаём сервис расписаний
  final scheduleService = ScheduleNotificationService(plugin);

  runApp(ProviderScope(child: IsterApp()));
}

// --- Пользователь создаёт расписание ---

// "Витамин D в 9:00 и 21:00 каждый день"
await scheduleService.createDailySchedule(
  scheduleId: 7,
  medicationId: 42,
  medicationName: 'Витамин D',
  dosage: '2000 МЕ',
  instructions: 'после еды',
  times: [
    (hour: 9, minute: 0),   // утренняя доза
    (hour: 21, minute: 0),  // вечерняя доза
  ],
);
// Создано 2 уведомления: #700 (09:00) и #701 (21:00)

// "Омега-3 в 14:00 по Пн, Ср, Пт"
await scheduleService.createWeeklySchedule(
  scheduleId: 8,
  medicationId: 43,
  medicationName: 'Омега-3',
  dosage: '1000 мг',
  instructions: 'во время еды',
  dayTimes: [
    (dayOfWeek: DateTime.monday, hour: 14, minute: 0),
    (dayOfWeek: DateTime.wednesday, hour: 14, minute: 0),
    (dayOfWeek: DateTime.friday, hour: 14, minute: 0),
  ],
);
// Создано 3 уведомления: #800 (Пн), #801 (Ср), #802 (Пт)

// --- Проверяем, что создано ---
await scheduleService.debugPrint();
// === Запланировано уведомлений: 5 ===
//   #700: Пора принять Витамин D | 2000 МЕ -- после еды
//   #701: Пора принять Витамин D | 2000 МЕ -- после еды
//   #800: Пора принять Омега-3 | 1000 мг -- во время еды
//   #801: Пора принять Омега-3 | 1000 мг -- во время еды
//   #802: Пора принять Омега-3 | 1000 мг -- во время еды
// ==================================================

// --- Пользователь меняет время Витамина D ---
// Было: 9:00 и 21:00
// Стало: 10:00 и 22:00
await scheduleService.updateDailySchedule(
  scheduleId: 7,
  medicationId: 42,
  medicationName: 'Витамин D',
  dosage: '2000 МЕ',
  instructions: 'после еды',
  newTimes: [
    (hour: 10, minute: 0),
    (hour: 22, minute: 0),
  ],
);
// Старые #700, #701 отменены
// Новые #700 (10:00), #701 (22:00) запланированы

// --- Пользователь удаляет расписание Омега-3 ---
await scheduleService.cancelSchedule(8);
// Уведомления #800, #801, #802 отменены

// --- Пользователь выходит из аккаунта ---
await scheduleService.cancelAll();
// ВСЕ уведомления отменены
```

Визуальная схема полного сценария:

```
  Пользователь: "Витамин D в 9:00 и 21:00"
       |
       v
  createDailySchedule()
       |
       +-- zonedSchedule(#700, 09:00, daily)
       +-- zonedSchedule(#701, 21:00, daily)
       |
       v
  Уведомления запланированы!
       |
       | ... каждый день ...
       |
  09:00 --> "Пора принять Витамин D" (утро)
  21:00 --> "Пора принять Витамин D" (вечер)
       |
       | ... пользователь меняет время ...
       |
  updateDailySchedule()
       |
       +-- cancel(#700)
       +-- cancel(#701)
       +-- zonedSchedule(#700, 10:00, daily)
       +-- zonedSchedule(#701, 22:00, daily)
       |
       v
  10:00 --> "Пора принять Витамин D" (утро)
  22:00 --> "Пора принять Витамин D" (вечер)
       |
       | ... пользователь удаляет расписание ...
       |
  cancelSchedule(7)
       |
       +-- cancel(#700)
       +-- cancel(#701)
       |
       v
  Уведомления о Витамине D отменены. Тишина.
```

---

## Частые ошибки

### 1. Используют DateTime вместо TZDateTime

```dart
// НЕПРАВИЛЬНО: обычный DateTime не знает часовой пояс
final time = DateTime(2025, 6, 15, 9, 0);
await plugin.zonedSchedule(
  42, 'Title', 'Body',
  time,  // ОШИБКА КОМПИЛЯЦИИ! zonedSchedule ожидает TZDateTime
  details,
  // ...
);

// ПРАВИЛЬНО: используем TZDateTime
final time = tz.TZDateTime(tz.local, 2025, 6, 15, 9, 0);
await plugin.zonedSchedule(
  42, 'Title', 'Body',
  time,  // ОК!
  details,
  // ...
);
```

### 2. Забывают вызвать tz.initializeTimeZones()

```dart
// НЕПРАВИЛЬНО: забыли инициализировать
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  // Где tz.initializeTimeZones()?!

  final time = tz.TZDateTime.now(tz.local);  // КРАШ!
  // LocationNotFoundException: No timezone database loaded
}

// ПРАВИЛЬНО: инициализируем ДО использования
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  tz.initializeTimeZones();  // <-- ОБЯЗАТЕЛЬНО!

  final time = tz.TZDateTime.now(tz.local);  // ОК
}
```

### 3. Планируют уведомление на прошедшее время

```dart
// НЕПРАВИЛЬНО: текущее время 14:30, планируем на 09:00 сегодня
final now = tz.TZDateTime.now(tz.local);  // 14:30
final time = tz.TZDateTime(
  tz.local, now.year, now.month, now.day, 9, 0,  // 09:00 (прошло!)
);
await plugin.zonedSchedule(42, 'Title', 'Body', time, ...);
// Уведомление НЕ покажется (время уже прошло)

// ПРАВИЛЬНО: проверяем и сдвигаем на следующий день
var time = tz.TZDateTime(
  tz.local, now.year, now.month, now.day, 9, 0,
);
if (time.isBefore(now)) {
  time = time.add(const Duration(days: 1));  // завтра 09:00
}
await plugin.zonedSchedule(42, 'Title', 'Body', time, ...);
```

### 4. Используют один id для разных временных слотов

```dart
// НЕПРАВИЛЬНО: оба уведомления с id=42
// Второе ЗАМЕНИТ первое!
await plugin.zonedSchedule(42, 'Утренняя доза', '9:00', time1, ...);
await plugin.zonedSchedule(42, 'Вечерняя доза', '21:00', time2, ...);
// Пользователь увидит ТОЛЬКО вечернюю дозу!

// ПРАВИЛЬНО: уникальные id для каждого временного слота
await plugin.zonedSchedule(700, 'Утренняя доза', '9:00', time1, ...);
await plugin.zonedSchedule(701, 'Вечерняя доза', '21:00', time2, ...);
// Пользователь увидит ОБА уведомления
```

### 5. Не отменяют старые уведомления при обновлении

```dart
// НЕПРАВИЛЬНО: просто создаём новые, старые остаются
Future<void> updateSchedule(int hour, int minute) async {
  // Старые уведомления #700, #701 всё ещё активны!
  // Теперь у пользователя будут приходить и старые и новые!
  await plugin.zonedSchedule(702, ..., newTime, ...);
  await plugin.zonedSchedule(703, ..., newTime2, ...);
}

// ПРАВИЛЬНО: сначала отменяем, потом создаём
Future<void> updateSchedule(int hour, int minute) async {
  // Отменяем старые
  await plugin.cancel(700);
  await plugin.cancel(701);
  // Создаём новые
  await plugin.zonedSchedule(700, ..., newTime, ...);
  await plugin.zonedSchedule(701, ..., newTime2, ...);
}
```

### 6. Не учитывают ограничения Android на exact alarms

```dart
// НЕПРАВИЛЬНО: не проверяем разрешения
await plugin.zonedSchedule(42, ...);
// На Android 12+ без SCHEDULE_EXACT_ALARM
// уведомление может прийти с задержкой

// ПРАВИЛЬНО: проверяем и запрашиваем
final androidPlugin = plugin
    .resolvePlatformSpecificImplementation<
        AndroidFlutterLocalNotificationsPlugin>();

if (androidPlugin != null) {
  final hasPermission =
      await androidPlugin.requestExactAlarmsPermission();
  if (hasPermission != true) {
    // Предупреждаем пользователя:
    // "Уведомления могут приходить с задержкой.
    //  Разрешите точные будильники в настройках."
  }
}
await plugin.zonedSchedule(42, ...);
```

### 7. Путают periodicallyShow и zonedSchedule

```dart
// НЕПРАВИЛЬНО: хотим "каждый день в 9:00", но используем
// periodicallyShow, который повторяет от момента вызова
await plugin.periodicallyShow(
  42, 'Title', 'Body',
  RepeatInterval.daily,  // Каждые 24 часа от СЕЙЧАС
  details,
);
// Если вызвали в 14:37, уведомления будут в 14:37 каждый день!

// ПРАВИЛЬНО: zonedSchedule + matchDateTimeComponents
final time = _nextInstanceOfTime(9, 0);
await plugin.zonedSchedule(
  42, 'Title', 'Body',
  time,
  details,
  matchDateTimeComponents: DateTimeComponents.time,
  // ...
);
// Уведомления будут ТОЧНО в 09:00 каждый день
```

---

## Практика

### Задание 1: Однократное уведомление

Напишите функцию `scheduleOneTimeReminder()`, которая планирует
однократное уведомление на указанную дату и время. Без повторений.
Например: "Визит к врачу 20 июня в 10:00".

<details>
<summary>Решение</summary>

```dart
Future<void> scheduleOneTimeReminder({
  required int id,
  required String title,
  required String body,
  required int year,
  required int month,
  required int day,
  required int hour,
  required int minute,
  String? payload,
}) async {
  final scheduledTime = tz.TZDateTime(
    tz.local, year, month, day, hour, minute,
  );

  // Проверяем, что время в будущем
  if (scheduledTime.isBefore(tz.TZDateTime.now(tz.local))) {
    throw ArgumentError(
      'Нельзя запланировать уведомление в прошлом: '
      '$scheduledTime',
    );
  }

  await _plugin.zonedSchedule(
    id,
    title,
    body,
    scheduledTime,
    _details,
    uiLocalNotificationDateInterpretation:
        UILocalNotificationDateInterpretation.wallClockTime,
    // БЕЗ matchDateTimeComponents -- однократное!
    payload: payload,
  );
}

// Использование:
await scheduleOneTimeReminder(
  id: 9000,
  title: 'Визит к врачу',
  body: 'Терапевт, кабинет 305',
  year: 2025,
  month: 6,
  day: 20,
  hour: 10,
  minute: 0,
  payload: '{"type": "doctor_visit", "id": 15}',
);
```

</details>

### Задание 2: Расписание с пропуском выходных

Напишите функцию, которая планирует уведомление на каждый будний день
(Пн--Пт) в указанное время. Например: "Витамин B12 в 8:30 по будням".

<details>
<summary>Решение</summary>

```dart
Future<void> scheduleWeekdayReminder({
  required int scheduleId,
  required String title,
  required String body,
  required int hour,
  required int minute,
  String? payload,
}) async {
  // Будние дни: Пн(1), Вт(2), Ср(3), Чт(4), Пт(5)
  final weekdays = [
    DateTime.monday,
    DateTime.tuesday,
    DateTime.wednesday,
    DateTime.thursday,
    DateTime.friday,
  ];

  for (var i = 0; i < weekdays.length; i++) {
    final notificationId = scheduleId * 100 + i;
    final scheduledTime = _nextInstanceOfDayAndTime(
      weekdays[i], hour, minute,
    );

    await _plugin.zonedSchedule(
      notificationId,
      title,
      body,
      scheduledTime,
      _details,
      uiLocalNotificationDateInterpretation:
          UILocalNotificationDateInterpretation.wallClockTime,
      matchDateTimeComponents:
          DateTimeComponents.dayOfWeekAndTime,
      payload: payload,
    );
  }
}

// Использование:
await scheduleWeekdayReminder(
  scheduleId: 10,
  title: 'Пора принять Витамин B12',
  body: '500 мкг',
  hour: 8,
  minute: 30,
);
// Создано 5 уведомлений: #1000 (Пн), #1001 (Вт), ..., #1004 (Пт)
```

</details>

### Задание 3: Генератор уникальных id

Предложите и реализуйте свою схему генерации уникальных id для
уведомлений. Требования:
- У каждого лекарства может быть до 5 расписаний
- У каждого расписания может быть до 7 временных слотов
- id должны быть предсказуемыми (чтобы можно было отменить по id)

<details>
<summary>Решение</summary>

```dart
/// Генератор уникальных id для уведомлений.
///
/// Схема: medicationId * 10000 + scheduleIndex * 100 + slotIndex
///
/// Пример:
/// Лекарство id=3, расписание #1, слот #2:
/// 3 * 10000 + 1 * 100 + 2 = 30102
///
/// Лекарство id=15, расписание #0, слот #6:
/// 15 * 10000 + 0 * 100 + 6 = 150006
class NotificationIdGenerator {
  static const _scheduleMultiplier = 100;
  static const _medicationMultiplier = 10000;

  /// Сгенерировать id уведомления
  static int generateId({
    required int medicationId,
    required int scheduleIndex,
    required int slotIndex,
  }) {
    assert(scheduleIndex < 100,
        'scheduleIndex должен быть < 100');
    assert(slotIndex < 100,
        'slotIndex должен быть < 100');

    return medicationId * _medicationMultiplier +
        scheduleIndex * _scheduleMultiplier +
        slotIndex;
  }

  /// Отменить все уведомления лекарства
  static Future<void> cancelAllForMedication(
    FlutterLocalNotificationsPlugin plugin,
    int medicationId, {
    int maxSchedules = 5,
    int maxSlots = 7,
  }) async {
    for (var s = 0; s < maxSchedules; s++) {
      for (var t = 0; t < maxSlots; t++) {
        await plugin.cancel(generateId(
          medicationId: medicationId,
          scheduleIndex: s,
          slotIndex: t,
        ));
      }
    }
  }

  /// Отменить все уведомления конкретного расписания
  static Future<void> cancelSchedule(
    FlutterLocalNotificationsPlugin plugin,
    int medicationId,
    int scheduleIndex, {
    int maxSlots = 7,
  }) async {
    for (var t = 0; t < maxSlots; t++) {
      await plugin.cancel(generateId(
        medicationId: medicationId,
        scheduleIndex: scheduleIndex,
        slotIndex: t,
      ));
    }
  }
}
```

</details>

### Задание 4: Тестирование расписания

Напишите функцию `testNotificationIn10Seconds()`, которая планирует
уведомление через 10 секунд от текущего момента. Это полезно для
тестирования: вместо того чтобы ждать до 9:00, можно быстро проверить,
что уведомления работают.

<details>
<summary>Решение</summary>

```dart
Future<void> testNotificationIn10Seconds() async {
  final scheduledTime = tz.TZDateTime.now(tz.local).add(
    const Duration(seconds: 10),
  );

  await _plugin.zonedSchedule(
    99999,  // тестовый id
    'Тестовое уведомление',
    'Если вы видите это -- уведомления работают!',
    scheduledTime,
    const NotificationDetails(
      android: AndroidNotificationDetails(
        'test_channel',
        'Тестовый канал',
        importance: Importance.high,
        priority: Priority.high,
      ),
      iOS: DarwinNotificationDetails(
        presentAlert: true,
        presentSound: true,
      ),
    ),
    uiLocalNotificationDateInterpretation:
        UILocalNotificationDateInterpretation.wallClockTime,
    // Без matchDateTimeComponents -- однократное!
  );

  print('Тестовое уведомление запланировано на: $scheduledTime');
  print('Ждите 10 секунд...');
}
```

</details>

---

## Что дальше

В этом файле мы разобрали **планирование уведомлений по расписанию** --
самую сложную, но и самую важную часть системы уведомлений IsterApp.
Теперь вы умеете:

- Работать с часовыми поясами через пакет `timezone`
- Планировать уведомления на конкретное время с `zonedSchedule()`
- Создавать повторяющиеся уведомления: ежедневные и по дням недели
- Управлять расписанием: обновлять, отменять, просматривать
- Обрабатывать ограничения Android: exact alarms, battery optimization
- Собирать полноценный `ScheduleNotificationService` для реального приложения

Подведём итог всех трёх файлов раздела "Уведомления":

```
  Файл 1 (01-notifications-intro.md):
  - Теория: локальные vs удалённые, каналы, разрешения
  - Понимание: ЗАЧЕМ и КОГДА

  Файл 2 (02-local-notifications.md):
  - Практика: установка, настройка, show(), обработка нажатий
  - Умение: показать уведомление СЕЙЧАС

  Файл 3 (03-scheduling.md) -- этот файл:
  - Практика: timezone, zonedSchedule(), повторения, управление
  - Умение: запланировать уведомление на БУДУЩЕЕ

  Вместе: полная система уведомлений для приложения
  учёта лекарств, работающая офлайн, с точным расписанием
  и навигацией по нажатию.
```

Вы теперь обладаете всеми знаниями, чтобы реализовать систему напоминаний
о приёме лекарств в IsterApp. Эта система будет работать офлайн, показывать
уведомления точно по расписанию, поддерживать ежедневные и еженедельные
повторения и корректно обрабатывать смену часовых поясов.
