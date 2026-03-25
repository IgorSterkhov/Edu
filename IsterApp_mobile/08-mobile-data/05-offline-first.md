# Offline-first архитектура

## Что вы узнаете

- Что такое offline-first и чем этот подход отличается от online-first
- Зачем мобильному приложению работать без интернета
- Три стратегии синхронизации: cache-first, network-first, stale-while-revalidate
- Как решать конфликты при синхронизации (кто главнее: сервер или клиент?)
- Как реализовать очередь офлайн-операций
- Как отслеживать состояние сети (connectivity)
- Зачем нужны timestamps и версионирование данных
- Паттерн Repository для объединения локальных и удалённых данных
- Как выглядит поток данных при наличии и отсутствии сети
- Как реализовать offline-first архитектуру в IsterApp

---

## Простыми словами

### Аналогия: Карта города в телефоне

Помните, как раньше работали карты в телефоне? Открываешь -- и ждёшь,
пока загрузится. В метро -- белый экран. В деревне -- ничего не работает.
В самолёте -- бесполезный кирпич.

А потом появились оффлайн-карты. Скачал карту города один раз -- и она
**всегда с тобой**. В метро, в самолёте, в подвале, на вершине горы.
Когда появляется интернет -- карта обновляется в фоне.

```
  ONLINE-FIRST (старый подход):          OFFLINE-FIRST (наш подход):

  Пользователь: "Покажи лекарства"       Пользователь: "Покажи лекарства"
       |                                        |
  Запрос к серверу...                       Читаем из Drift (5мс)
       |                                        |
  Ждём 2 секунды...                         Показываем! МГНОВЕННО!
  (или "Нет сети")                              |
       |                                   [В фоне: обновляем с сервера]
       v                                        |
  Показываем данные                         [Drift обновлён -> UI обновился]
  (или показываем ошибку)
```

### Почему это важно для IsterApp

IsterApp -- приложение для учёта приёма лекарств. Пользователь должен
отметить приём лекарства **в любой момент**:

- Утром в метро по дороге на работу (нет связи)
- На работе (Wi-Fi)
- В обед на улице (мобильный интернет)
- Вечером дома (Wi-Fi)
- На даче (еле ловит 3G)
- В самолёте (нет связи вообще)

Если приложение не работает без интернета -- пользователь забудет
отметить приём. А это может быть критично для здоровья.

```
  Что должно работать ВСЕГДА (даже без интернета):

  + Просмотр списка лекарств
  + Просмотр расписания на сегодня
  + Отметка приёма лекарства
  + Просмотр истории приёмов
  + Получение уведомлений о приёме

  Что может ждать интернета:

  ~ Синхронизация данных с сервером
  ~ Регистрация / вход в аккаунт
  ~ Загрузка фотографий лекарств
  ~ Получение обновлений от других устройств
```

---

## Три стратегии синхронизации

### Стратегия 1: Cache-first (Сначала кэш)

```
  Пользователь хочет данные
       |
       v
  Есть в кэше (Drift)?
       |
  ДА --+---> Показать данные из кэша
       |          |
       |     [В фоне: запросить у сервера]
       |          |
       |     Обновить кэш (если сервер ответил)
       |          |
       |     UI обновится автоматически (watch)
       |
  НЕТ -+---> Запросить у сервера
              |
              Сохранить в кэш
              |
              Показать данные
```

**Когда использовать:** для данных, которые редко меняются и нужны мгновенно.
Например: список лекарств, расписания.

**Плюсы:** мгновенный отклик, работает без интернета.
**Минусы:** данные могут быть устаревшими на несколько секунд.

```dart
/// Cache-first стратегия
class MedicationsRepository {
  final ApiService _api;
  final MedicationsDao _dao;

  MedicationsRepository(this._api, this._dao);

  /// Получить лекарства: сначала кэш, потом обновление с сервера
  Stream<List<Medication>> watchMedications() {
    // Начинаем фоновое обновление
    _refreshFromServer();

    // Возвращаем реактивный Stream из локальной БД
    // Когда _refreshFromServer() обновит БД, Stream выдаст новые данные
    return _dao.watchAllMedications();
  }

  Future<void> _refreshFromServer() async {
    try {
      final serverData = await _api.getMedications();
      await _dao.replaceAll(serverData);
    } catch (e) {
      // Нет сети -- ничего, покажем кэш
    }
  }
}
```

### Стратегия 2: Network-first (Сначала сеть)

```
  Пользователь хочет данные
       |
       v
  Запросить у сервера
       |
  Успех? -----+---> Показать данные
       |       |
       |  Сохранить в кэш (на будущее)
       |
  Ошибка? ----+---> Есть в кэше?
                    |
               ДА --+---> Показать данные из кэша
                    |      (с пометкой "устаревшие")
                    |
               НЕТ -+---> Показать ошибку
```

**Когда использовать:** для данных, которые часто меняются и важна актуальность.
Например: баланс счёта, статус заказа.

**Плюсы:** данные всегда актуальны (когда есть сеть).
**Минусы:** задержка при каждом запросе.

```dart
/// Network-first стратегия
Future<List<Medication>> getMedications() async {
  try {
    // Пробуем получить с сервера
    final serverData = await _api.getMedications();

    // Сохраняем в кэш
    await _dao.replaceAll(serverData);

    return serverData;
  } catch (e) {
    // Сервер недоступен -- отдаём из кэша
    final cached = await _dao.getAllMedications();

    if (cached.isNotEmpty) {
      return cached;  // Устаревшие, но лучше чем ничего
    }

    rethrow;  // Кэша нет -- пробрасываем ошибку
  }
}
```

### Стратегия 3: Stale-while-revalidate (Показать старое, обновить в фоне)

```
  Пользователь хочет данные
       |
       v
  +-- Параллельно: --+
  |                   |
  | 1. Показать       | 2. Запросить
  |    из кэша        |    у сервера
  |    (мгновенно)    |    (в фоне)
  |                   |
  +-------------------+
                      |
                      v
               Сервер ответил?
                      |
                 ДА --+---> Обновить кэш
                      |     UI обновится автоматически
                      |
                 НЕТ -+---> Ничего не делаем
                            (кэш всё ещё показывается)
```

**Когда использовать:** для большинства данных в мобильном приложении.
Это лучший баланс между скоростью и актуальностью.

**Это основная стратегия IsterApp.** Мы используем её для лекарств,
расписаний и истории приёмов.

```dart
/// Stale-while-revalidate -- основная стратегия IsterApp
class MedicationsRepository {
  final ApiService _api;
  final MedicationsDao _dao;

  MedicationsRepository(this._api, this._dao);

  /// Stream выдаёт данные из кэша мгновенно,
  /// а потом обновлённые данные после ответа сервера
  Stream<List<Medication>> watchMedications() {
    // 1. Запускаем фоновое обновление (fire-and-forget)
    _syncWithServer();

    // 2. Возвращаем реактивный Stream из Drift
    // Сначала выдаст кэшированные данные
    // После _syncWithServer() обновит БД -> Stream выдаст обновлённые
    return _dao.watchAllMedications();
  }

  Future<void> _syncWithServer() async {
    try {
      // Сначала отправляем локальные изменения на сервер
      await _pushLocalChanges();

      // Потом загружаем свежие данные с сервера
      await _pullFromServer();
    } catch (e) {
      // Нет сети -- ничего страшного, работаем с кэшем
    }
  }

  Future<void> _pushLocalChanges() async {
    final unsynced = await _dao.getUnsyncedMedications();
    for (final med in unsynced) {
      try {
        final serverMed = await _api.createMedication(
          CreateMedicationRequest(name: med.name, dosage: med.dosage),
        );
        await _dao.markSynced(med.id, serverMed.id);
      } catch (e) {
        // Не удалось -- попробуем в следующий раз
      }
    }
  }

  Future<void> _pullFromServer() async {
    final serverData = await _api.getMedications();
    // Обновляем локальную БД
    // watch() автоматически увидит изменения и обновит UI
    for (final med in serverData.items) {
      await _dao.upsertFromServer(med);
    }
  }
}
```

### Сравнение стратегий

```
  Стратегия               | Скорость | Актуальность | Офлайн | IsterApp
  ========================|==========|==============|========|=========
  Cache-first             | Быстро   | Может отстать| Да     | Лекарства
  Network-first           | Медленно | Актуально    | Частично| --
  Stale-while-revalidate  | Быстро   | Хорошо       | Да     | Основная
```

---

## Конфликты при синхронизации

### Проблема: кто прав?

Представьте ситуацию:
1. Пользователь изменил дозировку на телефоне (офлайн): "4000 МЕ"
2. Тот же пользователь (или врач) изменил на сервере: "6000 МЕ"
3. Телефон подключился к интернету. Что делать?

```
  Телефон: dosage = "4000 МЕ" (изменено в 10:00)
  Сервер:  dosage = "6000 МЕ" (изменено в 10:05)

  Варианты:
  A) Побеждает сервер -> "6000 МЕ" (server wins)
  B) Побеждает клиент -> "4000 МЕ" (client wins)
  C) Побеждает последний -> "6000 МЕ" (last write wins)
  D) Спрашиваем пользователя -> "Обнаружен конфликт. Какую дозировку оставить?"
```

### Стратегии разрешения конфликтов

#### 1. Server Wins (сервер побеждает)

Самая простая стратегия. При конфликте данные сервера перезаписывают локальные.

```dart
/// Server Wins -- самая простая стратегия
Future<void> syncMedication(Medication local, Medication server) async {
  // Просто перезаписываем локальные данные серверными
  await _dao.updateFromServer(server);
}
```

**Плюсы:** просто, предсказуемо.
**Минусы:** локальные изменения могут потеряться.

#### 2. Last Write Wins (побеждает последнее изменение)

Сравниваем timestamps -- кто изменил позже, тот и прав.

```dart
/// Last Write Wins -- побеждает последнее изменение
Future<void> syncMedication(Medication local, Medication server) async {
  if (server.updatedAt.isAfter(local.updatedAt)) {
    // Сервер свежее -- берём серверные данные
    await _dao.updateFromServer(server);
  } else {
    // Локальные данные свежее -- отправляем на сервер
    await _api.updateMedication(server.id, local.toUpdateRequest());
  }
}
```

**Плюсы:** более справедливо.
**Минусы:** нужны точные timestamps, возможна потеря данных.

#### 3. Выбор IsterApp: Server Wins + Offline Queue

Для IsterApp мы выбираем комбинированный подход:

```
  Стратегия IsterApp:

  1. Все изменения записываются в очередь (offline queue)
  2. При появлении сети -- очередь отправляется на сервер
  3. Сервер -- источник истины (server is the source of truth)
  4. После синхронизации -- перезагружаем данные с сервера
  5. Конфликты маловероятны (один пользователь, одно устройство)
```

Для приложения учёта лекарств, где обычно один пользователь с одним
устройством, конфликты -- редкость. Поэтому сложные стратегии
разрешения конфликтов не нужны.

---

## Очередь офлайн-операций (Offline Queue)

Когда пользователь что-то делает без интернета, операция попадает
в очередь. При появлении сети очередь обрабатывается.

### Как это выглядит

```
  10:00 (нет сети)  Пользователь отметил приём Витамина D
                    -> Сохранено в Drift
                    -> Добавлено в очередь: {action: "create_intake", data: {...}}

  10:15 (нет сети)  Пользователь изменил дозировку Омега-3
                    -> Обновлено в Drift
                    -> Добавлено в очередь: {action: "update_medication", data: {...}}

  10:30 (нет сети)  Пользователь создал новое лекарство
                    -> Сохранено в Drift
                    -> Добавлено в очередь: {action: "create_medication", data: {...}}

  11:00 (есть сеть!)  Обработка очереди:
                    -> POST /intakes      (приём витамина D)     OK!
                    -> PUT /medications/5 (дозировка Омега-3)    OK!
                    -> POST /medications  (новое лекарство)      OK!
                    -> Очередь пуста. Синхронизация завершена!
```

### Таблица очереди в Drift

```dart
/// Таблица для хранения офлайн-операций
class OfflineQueue extends Table {
  // ID операции
  IntColumn get id => integer().autoIncrement()();

  // Тип операции: "create_medication", "update_medication",
  // "delete_medication", "create_intake"
  TextColumn get action => text()();

  // Данные операции в формате JSON
  TextColumn get payload => text()();

  // Когда операция была создана (для порядка выполнения)
  DateTimeColumn get createdAt => dateTime().withDefault(currentDateAndTime)();

  // Сколько попыток выполнения было
  IntColumn get retryCount => integer().withDefault(const Constant(0))();

  // Последняя ошибка (если была)
  TextColumn get lastError => text().nullable()();
}
```

### DAO для очереди

```dart
@DriftAccessor(tables: [OfflineQueue])
class OfflineQueueDao extends DatabaseAccessor<AppDatabase>
    with _$OfflineQueueDaoMixin {

  OfflineQueueDao(super.db);

  /// Добавить операцию в очередь
  Future<void> enqueue(String action, Map<String, dynamic> payload) {
    return into(offlineQueue).insert(
      OfflineQueueCompanion.insert(
        action: action,
        payload: jsonEncode(payload),
      ),
    );
  }

  /// Получить все операции в порядке создания
  Future<List<OfflineQueueData>> getPendingOperations() {
    return (select(offlineQueue)
          ..orderBy([(q) => OrderingTerm.asc(q.createdAt)]))
        .get();
  }

  /// Удалить операцию после успешного выполнения
  Future<void> remove(int id) {
    return (delete(offlineQueue)..where((q) => q.id.equals(id))).go();
  }

  /// Обновить счётчик попыток и ошибку
  Future<void> markFailed(int id, String error) {
    return (update(offlineQueue)..where((q) => q.id.equals(id)))
        .write(OfflineQueueCompanion(
          retryCount: offlineQueue.retryCount + const Constant(1),
          lastError: Value(error),
        ));
  }

  /// Есть ли операции в очереди?
  Future<bool> hasPendingOperations() async {
    final count = countAll();
    final query = selectOnly(offlineQueue)..addColumns([count]);
    final result = await query.getSingle();
    return (result.read(count) ?? 0) > 0;
  }
}
```

### Обработчик очереди (Sync Engine)

```dart
import 'dart:convert';

/// Движок синхронизации -- обрабатывает офлайн-очередь
class SyncEngine {
  final ApiService _api;
  final OfflineQueueDao _queueDao;
  final MedicationsDao _medicationsDao;
  final IntakesDao _intakesDao;

  static const _maxRetries = 5;

  SyncEngine(this._api, this._queueDao, this._medicationsDao, this._intakesDao);

  /// Обработать все операции в очереди
  /// Вызывается при появлении интернета
  Future<SyncResult> processQueue() async {
    final operations = await _queueDao.getPendingOperations();
    int succeeded = 0;
    int failed = 0;

    for (final op in operations) {
      // Пропускаем операции с превышенным лимитом попыток
      if (op.retryCount >= _maxRetries) {
        failed++;
        continue;
      }

      try {
        await _processOperation(op);
        await _queueDao.remove(op.id);
        succeeded++;
      } catch (e) {
        await _queueDao.markFailed(op.id, e.toString());
        failed++;
      }
    }

    return SyncResult(succeeded: succeeded, failed: failed);
  }

  /// Обработать одну операцию
  Future<void> _processOperation(OfflineQueueData op) async {
    final payload = jsonDecode(op.payload) as Map<String, dynamic>;

    switch (op.action) {
      case 'create_medication':
        final serverMed = await _api.createMedication(
          CreateMedicationRequest.fromJson(payload),
        );
        // Обновляем локальную запись: ставим serverId
        final localId = payload['local_id'] as int;
        await _medicationsDao.markSynced(localId, serverMed.id);
        break;

      case 'update_medication':
        final serverId = payload['server_id'] as int;
        await _api.updateMedication(
          serverId,
          UpdateMedicationRequest.fromJson(payload['data']),
        );
        break;

      case 'delete_medication':
        final serverId = payload['server_id'] as int;
        await _api.deleteMedication(serverId);
        break;

      case 'create_intake':
        final serverIntake = await _api.recordIntake(
          RecordIntakeRequest.fromJson(payload),
        );
        final localId = payload['local_id'] as int;
        await _intakesDao.markSynced(localId, serverIntake.id);
        break;

      default:
        throw Exception('Неизвестная операция: ${op.action}');
    }
  }
}

/// Результат синхронизации
class SyncResult {
  final int succeeded;
  final int failed;

  const SyncResult({required this.succeeded, required this.failed});

  bool get hasErrors => failed > 0;
  int get total => succeeded + failed;

  @override
  String toString() => 'Sync: $succeeded OK, $failed failed';
}
```

---

## Отслеживание состояния сети (Connectivity)

Чтобы знать, когда запускать синхронизацию, нужно отслеживать сеть.

### Пакет connectivity_plus

```yaml
# pubspec.yaml
dependencies:
  connectivity_plus: ^5.0.0
```

```dart
import 'package:connectivity_plus/connectivity_plus.dart';

/// Сервис для отслеживания состояния сети
class ConnectivityService {
  final Connectivity _connectivity = Connectivity();

  /// Текущее состояние сети
  Future<bool> get isOnline async {
    final result = await _connectivity.checkConnectivity();
    return !result.contains(ConnectivityResult.none);
  }

  /// Stream изменений состояния сети
  /// Выдаёт true когда сеть появляется, false когда пропадает
  Stream<bool> get onConnectivityChanged {
    return _connectivity.onConnectivityChanged.map((results) {
      return !results.contains(ConnectivityResult.none);
    });
  }
}
```

### Автоматическая синхронизация при появлении сети

```dart
/// Менеджер синхронизации -- запускает sync при появлении интернета
class SyncManager {
  final SyncEngine _syncEngine;
  final ConnectivityService _connectivity;

  StreamSubscription? _subscription;
  bool _isSyncing = false;

  SyncManager(this._syncEngine, this._connectivity);

  /// Запустить наблюдение за сетью
  void startWatching() {
    _subscription = _connectivity.onConnectivityChanged.listen(
      (isOnline) async {
        if (isOnline && !_isSyncing) {
          await sync();
        }
      },
    );
  }

  /// Запустить синхронизацию
  Future<SyncResult> sync() async {
    if (_isSyncing) {
      return const SyncResult(succeeded: 0, failed: 0);
    }

    _isSyncing = true;
    try {
      final result = await _syncEngine.processQueue();
      print('Синхронизация: $result');
      return result;
    } finally {
      _isSyncing = false;
    }
  }

  /// Остановить наблюдение
  void dispose() {
    _subscription?.cancel();
  }
}
```

---

## Timestamps и версионирование данных

Для правильной синхронизации каждая запись должна иметь метки времени:

```dart
class Medications extends Table {
  IntColumn get id => integer().autoIncrement()();
  IntColumn get serverId => integer().nullable()();

  // ... другие поля ...

  // Когда запись создана
  DateTimeColumn get createdAt => dateTime().withDefault(currentDateAndTime)();

  // Когда запись последний раз изменена
  // При каждом изменении обновляем это поле
  DateTimeColumn get updatedAt => dateTime().nullable()();

  // Нужно ли синхронизировать
  BoolColumn get needsSync => boolean().withDefault(const Constant(false))();

  // Помечена ли на удаление (soft delete)
  // Мы не удаляем сразу -- сначала помечаем, потом синхронизируем
  BoolColumn get isDeleted => boolean().withDefault(const Constant(false))();
}
```

### Soft Delete (мягкое удаление)

Почему мы не удаляем записи сразу:

```
  Проблема с обычным удалением:

  1. Пользователь удаляет лекарство (офлайн)
  2. Запись удалена из Drift
  3. Нет интернета -- удаление не отправлено на сервер
  4. При следующей синхронизации:
     - Сервер отправляет список лекарств
     - Удалённое лекарство приходит обратно!
     - Оно снова появляется у пользователя!

  Решение: Soft Delete

  1. Пользователь удаляет лекарство (офлайн)
  2. Запись помечена: isDeleted = true, needsSync = true
  3. UI не показывает записи с isDeleted = true
  4. При синхронизации:
     - Отправляем DELETE /medications/{id} на сервер
     - Сервер удаляет запись
     - Мы удаляем из Drift (физически)
  5. Никаких "воскрешений"!
```

```dart
/// Получить лекарства (без удалённых)
Stream<List<Medication>> watchActiveMedications() {
  return (select(medications)
        ..where((m) => m.isDeleted.equals(false))
        ..orderBy([(m) => OrderingTerm.asc(m.name)]))
      .watch();
}

/// Мягкое удаление
Future<void> softDelete(int id) async {
  await (update(medications)..where((m) => m.id.equals(id)))
      .write(const MedicationsCompanion(
        isDeleted: Value(true),
        needsSync: Value(true),
        updatedAt: Value(DateTime.now()),
      ));
}
```

---

## Архитектура Repository Pattern

Repository -- это паттерн, который скрывает источник данных от остального
приложения. Виджеты и state management не знают, откуда пришли данные --
с сервера или из локальной БД.

### ASCII-диаграмма архитектуры

```
  +----------------------------------------------------------+
  |                     UI LAYER                              |
  |  MedicationsScreen    IntakeScreen    ScheduleScreen      |
  +----------------------------------------------------------+
       |                     |                 |
       v                     v                 v
  +----------------------------------------------------------+
  |                 STATE MANAGEMENT (Riverpod)               |
  |  medicationsProvider  intakesProvider  schedulesProvider   |
  +----------------------------------------------------------+
       |                     |                 |
       v                     v                 v
  +----------------------------------------------------------+
  |                  REPOSITORY LAYER                         |
  |  MedicationsRepository  IntakesRepository  SchedulesRepo  |
  |                                                           |
  |  Решает: откуда взять данные?                             |
  |  - Из кэша (Drift)?                                      |
  |  - С сервера (API)?                                       |
  |  - Из обоих?                                              |
  +----------------------------------------------------------+
       |                           |
       v                           v
  +--------------------------+  +--------------------------+
  |    LOCAL DATA SOURCE     |  |   REMOTE DATA SOURCE     |
  |                          |  |                          |
  |  Drift (SQLite)          |  |  ApiService (Dio)        |
  |  - MedicationsDao        |  |  - getMedications()      |
  |  - IntakesDao            |  |  - createMedication()    |
  |  - OfflineQueueDao       |  |  - recordIntake()        |
  +--------------------------+  +--------------------------+
       |                           |
       v                           v
  +--------------------------+  +--------------------------+
  |  ister_app.db (файл)     |  |  FastAPI Backend         |
  |  (всегда доступен)       |  |  (нужен интернет)        |
  +--------------------------+  +--------------------------+
```

### Online flow vs Offline flow

```
  ONLINE FLOW (есть интернет):

  Пользователь отмечает приём
       |
  Repository.recordIntake()
       |
  +-- Параллельно: --+
  |                   |
  | 1. Сохранить      | 2. Отправить
  |    в Drift        |    на сервер
  |    (локально)     |    (API)
  |                   |
  +-------------------+
       |                   |
       v                   v
  Drift: OK              API: 201 Created
       |                   |
       +--- Обновить serverId в Drift
       |
  watch() -> UI обновился


  OFFLINE FLOW (нет интернета):

  Пользователь отмечает приём
       |
  Repository.recordIntake()
       |
  +-- Последовательно: --+
  |                       |
  | 1. Сохранить          |
  |    в Drift            |
  |    (needsSync: true)  |
  |                       |
  | 2. Добавить в         |
  |    OfflineQueue       |
  |                       |
  +--- API? Нет сети. ---+
       |   Пропускаем.
       v
  watch() -> UI обновился (из Drift)
       |
  ... позже, когда появится сеть ...
       |
  SyncManager.sync()
       |
  OfflineQueue -> API
       |
  Обновляем serverId в Drift
       |
  watch() -> UI обновился (с serverId)
```

---

## Полный пример Repository для IsterApp

```dart
import 'dart:convert';

/// Repository для работы с лекарствами
/// Объединяет локальную БД и удалённый API
class MedicationsRepository {
  final ApiService _api;
  final MedicationsDao _dao;
  final OfflineQueueDao _queueDao;
  final ConnectivityService _connectivity;

  MedicationsRepository(
    this._api,
    this._dao,
    this._queueDao,
    this._connectivity,
  );

  // ===========================================
  //               ЧТЕНИЕ
  // ===========================================

  /// Реактивный список лекарств (stale-while-revalidate)
  Stream<List<Medication>> watchMedications() {
    // Фоновое обновление с сервера (fire-and-forget)
    _refreshFromServer();

    // Возвращаем Stream из Drift (мгновенные данные из кэша)
    return _dao.watchActiveMedications();
  }

  /// Получить одно лекарство
  Future<Medication?> getMedication(int id) {
    return _dao.getMedicationById(id);
  }

  // ===========================================
  //              СОЗДАНИЕ
  // ===========================================

  /// Создать новое лекарство (работает и без интернета)
  Future<Medication> createMedication(CreateMedicationRequest request) async {
    // 1. Сохраняем локально в Drift
    final localId = await _dao.insertMedication(
      MedicationsCompanion.insert(
        name: request.name,
        dosage: request.dosage,
        category: Value(request.category),
        instructions: Value(request.instructions),
        quantityInPackage: Value(request.quantityInPackage),
        needsSync: const Value(true),
      ),
    );

    // 2. Пробуем отправить на сервер
    final isOnline = await _connectivity.isOnline;

    if (isOnline) {
      try {
        final serverMed = await _api.createMedication(request);
        await _dao.markSynced(localId, serverMed.id);
      } catch (e) {
        // Не удалось -- добавляем в очередь
        await _addToQueue('create_medication', {
          'local_id': localId,
          ...request.toJson(),
        });
      }
    } else {
      // Нет сети -- в очередь
      await _addToQueue('create_medication', {
        'local_id': localId,
        ...request.toJson(),
      });
    }

    // 3. Возвращаем локально сохранённое лекарство
    return (await _dao.getMedicationById(localId))!;
  }

  // ===========================================
  //             ОБНОВЛЕНИЕ
  // ===========================================

  /// Обновить лекарство
  Future<void> updateMedication(
    int localId,
    UpdateMedicationRequest request,
  ) async {
    // 1. Обновляем локально
    await _dao.updateMedicationFields(
      localId,
      MedicationsCompanion(
        name: request.name != null ? Value(request.name!) : const Value.absent(),
        dosage: request.dosage != null ? Value(request.dosage!) : const Value.absent(),
        category: request.category != null ? Value(request.category) : const Value.absent(),
        updatedAt: Value(DateTime.now()),
        needsSync: const Value(true),
      ),
    );

    // 2. Пробуем отправить на сервер
    final medication = await _dao.getMedicationById(localId);
    if (medication?.serverId != null) {
      final isOnline = await _connectivity.isOnline;

      if (isOnline) {
        try {
          await _api.updateMedication(medication!.serverId!, request);
          await _dao.updateMedicationFields(
            localId,
            const MedicationsCompanion(needsSync: Value(false)),
          );
        } catch (e) {
          await _addToQueue('update_medication', {
            'server_id': medication!.serverId,
            'data': request.toJson(),
          });
        }
      } else {
        await _addToQueue('update_medication', {
          'server_id': medication!.serverId,
          'data': request.toJson(),
        });
      }
    }
  }

  // ===========================================
  //              УДАЛЕНИЕ
  // ===========================================

  /// Удалить лекарство (мягкое удаление)
  Future<void> deleteMedication(int localId) async {
    final medication = await _dao.getMedicationById(localId);
    if (medication == null) return;

    // 1. Мягкое удаление в Drift
    await _dao.softDelete(localId);

    // 2. Если есть serverId -- нужно удалить и на сервере
    if (medication.serverId != null) {
      final isOnline = await _connectivity.isOnline;

      if (isOnline) {
        try {
          await _api.deleteMedication(medication.serverId!);
          // Физическое удаление из Drift после подтверждения сервера
          await _dao.deleteMedication(localId);
        } catch (e) {
          await _addToQueue('delete_medication', {
            'server_id': medication.serverId,
            'local_id': localId,
          });
        }
      } else {
        await _addToQueue('delete_medication', {
          'server_id': medication.serverId,
          'local_id': localId,
        });
      }
    } else {
      // Нет serverId -- запись создана офлайн и не синхронизирована
      // Просто удаляем локально
      await _dao.deleteMedication(localId);
    }
  }

  // ===========================================
  //           СИНХРОНИЗАЦИЯ
  // ===========================================

  /// Принудительная синхронизация с сервером
  Future<void> forceSync() async {
    await _refreshFromServer();
  }

  /// Загрузить свежие данные с сервера в Drift
  Future<void> _refreshFromServer() async {
    try {
      final isOnline = await _connectivity.isOnline;
      if (!isOnline) return;

      final response = await _api.getMedications(limit: 1000);

      for (final serverMed in response.items) {
        await _dao.upsertFromServer(serverMed);
      }
    } catch (e) {
      // Не удалось -- ничего, покажем кэш
    }
  }

  /// Добавить операцию в офлайн-очередь
  Future<void> _addToQueue(String action, Map<String, dynamic> payload) async {
    await _queueDao.enqueue(action, payload);
  }
}
```

### Провайдеры Riverpod

```dart
/// Provider для Repository
final medicationsRepositoryProvider = Provider<MedicationsRepository>((ref) {
  return MedicationsRepository(
    ref.watch(apiServiceProvider),
    ref.watch(medicationsDaoProvider),
    ref.watch(offlineQueueDaoProvider),
    ref.watch(connectivityServiceProvider),
  );
});

/// Реактивный список лекарств для UI
final medicationsStreamProvider = StreamProvider<List<Medication>>((ref) {
  final repo = ref.watch(medicationsRepositoryProvider);
  return repo.watchMedications();
});

/// Provider для SyncManager
final syncManagerProvider = Provider<SyncManager>((ref) {
  final syncEngine = SyncEngine(
    ref.watch(apiServiceProvider),
    ref.watch(offlineQueueDaoProvider),
    ref.watch(medicationsDaoProvider),
    ref.watch(intakesDaoProvider),
  );
  final connectivity = ref.watch(connectivityServiceProvider);

  final manager = SyncManager(syncEngine, connectivity);
  manager.startWatching(); // Начинаем следить за сетью

  ref.onDispose(() => manager.dispose());

  return manager;
});
```

### Виджет

```dart
class MedicationsScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final medicationsAsync = ref.watch(medicationsStreamProvider);

    return Scaffold(
      appBar: AppBar(
        title: const Text('Мои лекарства'),
        actions: [
          // Кнопка принудительной синхронизации
          IconButton(
            icon: const Icon(Icons.sync),
            onPressed: () {
              ref.read(medicationsRepositoryProvider).forceSync();
            },
          ),
        ],
      ),
      body: medicationsAsync.when(
        loading: () => const Center(child: CircularProgressIndicator()),
        error: (e, st) => Center(child: Text('Ошибка: $e')),
        data: (medications) {
          if (medications.isEmpty) {
            return const Center(
              child: Text('Нет лекарств. Добавьте первое!'),
            );
          }

          return RefreshIndicator(
            // Pull-to-refresh -- принудительная синхронизация
            onRefresh: () {
              return ref.read(medicationsRepositoryProvider).forceSync();
            },
            child: ListView.builder(
              itemCount: medications.length,
              itemBuilder: (context, index) {
                final med = medications[index];
                return ListTile(
                  title: Text(med.name),
                  subtitle: Text(med.dosage),
                  // Иконка, если не синхронизировано
                  trailing: med.needsSync
                      ? const Icon(Icons.cloud_off, color: Colors.orange)
                      : const Icon(Icons.cloud_done, color: Colors.green),
                );
              },
            ),
          );
        },
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => _addMedication(context, ref),
        child: const Icon(Icons.add),
      ),
    );
  }

  void _addMedication(BuildContext context, WidgetRef ref) {
    // Навигация на экран добавления...
    // Создание через ref.read(medicationsRepositoryProvider).createMedication()
  }
}
```

---

## Частые ошибки

### 1. Не обрабатывают отсутствие сети

```dart
// НЕПРАВИЛЬНО: упадёт без интернета
Future<List<Medication>> getMedications() async {
  final response = await api.getMedications();  // DioException!
  return response;
}

// ПРАВИЛЬНО: сначала кэш, потом сервер
Stream<List<Medication>> watchMedications() {
  _refreshFromServer();  // fire-and-forget, ошибки поглощаем
  return dao.watchAllMedications();  // всегда работает
}
```

### 2. Забывают про очередь операций

```dart
// НЕПРАВИЛЬНО: действие потеряно, если нет сети
Future<void> recordIntake(int medicationId) async {
  await api.recordIntake(medicationId);  // Ошибка -> действие потеряно!
}

// ПРАВИЛЬНО: сохраняем локально + в очередь
Future<void> recordIntake(int medicationId) async {
  await dao.insertIntake(...);  // Всегда сохраняем локально
  await queueDao.enqueue('create_intake', {...});  // В очередь
  // Синхронизация произойдёт позже
}
```

### 3. Физическое удаление вместо мягкого

```dart
// НЕПРАВИЛЬНО: запись удалена, но сервер не знает
await dao.deleteMedication(id);  // Удалено из Drift
// При следующей sync с сервера придёт обратно!

// ПРАВИЛЬНО: мягкое удаление
await dao.softDelete(id);  // isDeleted = true
// При sync отправляем DELETE на сервер, потом удаляем физически
```

### 4. Бесконечный retry без лимита

```dart
// НЕПРАВИЛЬНО: если операция невалидна, будет пробовать вечно
while (true) {
  try {
    await api.createMedication(data);
    break;
  } catch (e) {
    await Future.delayed(Duration(seconds: 1));  // И снова, и снова...
  }
}

// ПРАВИЛЬНО: максимум попыток + запись ошибки
if (op.retryCount >= maxRetries) {
  // Логируем, уведомляем пользователя, пропускаем
  return;
}
```

### 5. Не показывают статус синхронизации

```dart
// НЕПРАВИЛЬНО: пользователь не знает, что данные не синхронизированы
ListTile(
  title: Text(medication.name),
  // Пользователь думает, что всё OK, а данные не отправлены!
);

// ПРАВИЛЬНО: показываем статус
ListTile(
  title: Text(medication.name),
  trailing: medication.needsSync
      ? const Icon(Icons.cloud_off, color: Colors.orange)  // Не синхронизировано
      : const Icon(Icons.cloud_done, color: Colors.green), // Синхронизировано
);
```

---

## Практика

### Задание 1: Выбор стратегии

Для каждого типа данных определите лучшую стратегию синхронизации и обоснуйте:
1. Список лекарств пользователя
2. Расписание приёмов на сегодня
3. История приёмов за последний год
4. Профиль пользователя
5. Уведомления от системы

### Задание 2: Offline Queue

Расширьте таблицу OfflineQueue:
- Добавьте приоритет операций (приём лекарства важнее изменения названия)
- Добавьте поле для типа сущности (medication, intake, schedule)
- Реализуйте метод, который обрабатывает очередь по приоритету

### Задание 3: IntakesRepository

По аналогии с `MedicationsRepository` создайте `IntakesRepository`:
- `watchTodayIntakes()` -- реактивный список приёмов на сегодня
- `recordIntake()` -- отметить приём (работает офлайн)
- `cancelIntake()` -- отменить приём
- Синхронизация при появлении сети

### Задание 4: Индикатор синхронизации

Создайте виджет `SyncStatusIndicator`, который:
- Показывает иконку "облако с галочкой" если всё синхронизировано
- Показывает иконку "облако с крестиком" если нет сети
- Показывает спиннер во время синхронизации
- Показывает количество несинхронизированных операций (badge)

### Задание 5: Полный поток

Реализуйте полный offline-first поток для создания лекарства:
1. Пользователь заполняет форму и нажимает "Сохранить"
2. Данные сохраняются в Drift (мгновенно)
3. Список лекарств обновляется (watch)
4. Если есть сеть -- отправка на сервер
5. Если нет сети -- добавление в очередь
6. При появлении сети -- очередь обрабатывается
7. Иконка синхронизации обновляется

---

## Что дальше

Поздравляем! Вы прошли весь раздел "Работа с данными в мобильном приложении".
Давайте подведём итоги того, что мы изучили:

```
  Глава 1: Dio            -- Транспорт (как отправлять и получать данные)
  Глава 2: API интеграция -- Протокол (как правильно общаться с сервером)
  Глава 3: Secure Storage -- Сейф (как безопасно хранить секреты)
  Глава 4: Drift          -- Склад (как хранить большие объёмы данных)
  Глава 5: Offline-first  -- Архитектура (как объединить всё в единую систему)
```

Вместе эти компоненты образуют полноценный слой данных IsterApp:

```
  +-- UI --+
  |        |  "Мне нужны лекарства"
  +--------+
       |
  +-- Repository --+
  |                |  "Вот из кэша. Обновлю с сервера в фоне."
  +-- Drift -------+------ API (Dio) ------+
  |  Локальная БД  |  |  HTTP к FastAPI     |
  |  (всегда)      |  |  (когда есть сеть)  |
  +-- Secure ------+  +--------------------+
  |  Storage       |
  |  (JWT токены)  |
  +----------------+
```

Следующий раздел проекта IsterApp -- **Уведомления и напоминания**.
Мы разберём, как настроить локальные push-уведомления, чтобы приложение
напоминало пользователю о приёме лекарств в нужное время, даже если
приложение закрыто.
