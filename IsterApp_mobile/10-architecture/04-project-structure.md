# Структура проекта IsterApp

## Что вы узнаете

- Зачем нужна продуманная структура проекта и что бывает без неё
- Два подхода к организации кода: by-type и by-feature
- Когда какой подход лучше и можно ли их комбинировать
- Полная структура backend IsterApp с объяснением каждого файла и папки
- Полная структура mobile IsterApp с объяснением каждого файла и папки
- Как добавить новую фичу: пошаговый алгоритм для backend и mobile
- Правила именования файлов и классов (conventions)
- Как структура проекта связана с Clean Architecture и SOLID

---

## Простыми словами

### Аналогия: планировка квартиры

Представьте две квартиры. В первой -- хаос: одежда на кухне, кастрюли
в спальне, книги в ванной. Формально, всё есть. Но найти что-то -- кошмар.

Во второй -- порядок: кухня для готовки, спальня для сна, кабинет для
работы, ванная для водных процедур. Каждая комната -- для своей цели.
Гость (новый разработчик) сразу понимает, где что искать.

```
  ПЛОХАЯ квартира (хаос):           ХОРОШАЯ квартира (порядок):

  +---------------------------+     +--------+--------+---------+
  |  Кастрюля  Книга  Носок  |     | Кухня  |Спальня | Кабинет |
  |  Ноутбук  Вилка  Подушка |     |--------|--------|---------|
  |  Шампунь  Тарелка Ручка  |     |Кастрюли|Кровать |Ноутбук  |
  |  Всё в одной куче...     |     |Тарелки |Подушки |Книги    |
  +---------------------------+     |Вилки   |Одежда  |Ручки    |
                                    +--------+--------+---------+
  "Где тарелки?"                    "Где тарелки?"
  "Э-э-э... где-то здесь..."       "На кухне, верхний шкаф!"
```

Структура проекта -- это **планировка вашей кодовой квартиры**. Она определяет,
куда класть новый файл, где искать нужный класс, как ориентироваться
в проекте, даже если вы видите его впервые.

---

## Проблема: жизнь без структуры

### Когда всё в одной папке

```
  project/
  ├── main.py
  ├── app.py
  ├── user.py            -- модель? сервис? роутер? непонятно
  ├── medication.py       -- то же самое
  ├── auth.py
  ├── database.py
  ├── helpers.py          -- что здесь? всё подряд
  ├── utils.py            -- то же самое, но другое
  ├── config.py
  ├── test_user.py
  ├── test_medication.py
  ├── schemas.py          -- ВСЕ схемы в одном файле?
  ├── routes.py           -- ВСЕ роуты в одном файле?
  └── ... ещё 40 файлов в корне
```

Проблемы:

- **Невозможно найти нужный файл**: "Где схема для лекарства? В schemas.py?
  В medication.py? В helpers.py?"
- **Конфликты в команде**: два разработчика одновременно редактируют routes.py,
  потому что ВСЕ роуты в одном файле
- **Непонятно, куда положить новый файл**: "Создаю сервис уведомлений.
  Куда его? В корень? В helpers? В utils?"
- **Нет масштабируемости**: при 100 файлах в корне -- невозможно ориентироваться

---

## Как это работает: два подхода

### Подход 1: By-Type (по типу)

Файлы группируются по **техническому типу**: все модели в одной папке,
все сервисы в другой, все роутеры в третьей.

```
  project/
  ├── models/           -- ВСЕ модели
  │   ├── user.py
  │   ├── medication.py
  │   └── schedule.py
  ├── services/         -- ВСЕ сервисы
  │   ├── auth_service.py
  │   ├── medication_service.py
  │   └── schedule_service.py
  ├── routers/          -- ВСЕ роутеры
  │   ├── auth_router.py
  │   ├── medication_router.py
  │   └── schedule_router.py
  └── schemas/          -- ВСЕ схемы
      ├── user_schemas.py
      ├── medication_schemas.py
      └── schedule_schemas.py
```

**Плюсы**:
- Просто и понятно для маленьких проектов
- Легко найти "все модели" или "все роутеры"
- Хорошо работает при 5-15 файлах на тип

**Минусы**:
- При добавлении фичи нужно менять 4+ папки (модель + схема + сервис + роутер)
- Плохо масштабируется: 50 моделей в одной папке -- хаос
- Связанные файлы разбросаны по разным папкам

### Подход 2: By-Feature (по фиче)

Файлы группируются по **бизнес-области**: всё, что связано с авторизацией --
в одной папке, всё про лекарства -- в другой.

```
  project/
  ├── auth/              -- ВСЁ про авторизацию
  │   ├── models.py
  │   ├── schemas.py
  │   ├── service.py
  │   ├── router.py
  │   └── tests.py
  ├── medications/       -- ВСЁ про лекарства
  │   ├── models.py
  │   ├── schemas.py
  │   ├── service.py
  │   ├── router.py
  │   └── tests.py
  └── schedules/         -- ВСЁ про расписания
      ├── models.py
      ├── schemas.py
      ├── service.py
      ├── router.py
      └── tests.py
```

**Плюсы**:
- Всё связанное -- рядом (высокая связность, low coupling)
- Легко добавить новую фичу (создал папку -- положил всё внутрь)
- Легко удалить фичу (удалил папку -- готово)
- Хорошо масштабируется

**Минусы**:
- Сложнее для маленьких проектов (избыточная структура)
- Общие компоненты нужно выносить отдельно (куда положить общую модель User?)

### Гибридный подход (используется в IsterApp)

IsterApp комбинирует оба подхода:

- **Backend**: by-type с элементами by-feature (папки models/, services/,
  routers/ содержат файлы, организованные по фичам)
- **Mobile**: by-feature (папки auth/, medications/, dashboard/ содержат
  всё для каждой фичи)

```
  Backend (by-type):               Mobile (by-feature):

  models/                          features/
  ├── user.py                      ├── auth/
  ├── medication.py                │   ├── presentation/
  └── schedule.py                  │   └── providers/
                                   ├── medications/
  services/                        │   ├── presentation/
  ├── auth_service.py              │   └── providers/
  ├── medication_service.py        └── dashboard/
  └── schedule_service.py              ├── presentation/
                                       └── providers/
```

Почему так? Backend в IsterApp пока невелик (5-10 эндпоинтов), и by-type
для него оптимален. Mobile сложнее (много экранов, виджетов, провайдеров),
и by-feature помогает не запутаться.

---

## Структура backend IsterApp

### Полная карта файлов

```
  backend/
  │
  ├── app/                          # Основной код приложения
  │   ├── __init__.py               # Пакет Python
  │   ├── main.py                   # Точка входа: создание FastAPI app
  │   ├── config.py                 # Конфигурация из переменных окружения
  │   ├── database.py               # Подключение к PostgreSQL, сессии
  │   │
  │   ├── models/                   # SQLAlchemy модели (Domain)
  │   │   ├── __init__.py
  │   │   ├── user.py               # Модель User
  │   │   ├── medication.py         # Модель Medication
  │   │   └── schedule.py           # Модель Schedule
  │   │
  │   ├── schemas/                  # Pydantic схемы (Interface Adapters)
  │   │   ├── __init__.py
  │   │   ├── user.py               # UserCreate, UserResponse, Token
  │   │   ├── medication.py         # MedicationCreate, MedicationResponse
  │   │   └── schedule.py           # ScheduleCreate, ScheduleResponse
  │   │
  │   ├── routers/                  # API endpoints (Interface Adapters)
  │   │   ├── __init__.py
  │   │   ├── auth.py               # POST /login, POST /register
  │   │   ├── medications.py        # CRUD /medications
  │   │   └── schedules.py          # CRUD /schedules
  │   │
  │   ├── services/                 # Бизнес-логика (Application)
  │   │   ├── __init__.py
  │   │   ├── auth_service.py       # Регистрация, авторизация
  │   │   ├── medication_service.py # Логика работы с лекарствами
  │   │   └── schedule_service.py   # Логика расписания приёма
  │   │
  │   └── auth/                     # JWT и безопасность
  │       ├── __init__.py
  │       ├── jwt_handler.py        # Создание и проверка JWT-токенов
  │       └── dependencies.py       # get_current_user и другие Depends
  │
  ├── alembic/                      # Миграции базы данных
  │   ├── versions/                 # Файлы миграций
  │   │   ├── 001_create_users.py
  │   │   ├── 002_create_medications.py
  │   │   └── 003_create_schedules.py
  │   ├── env.py                    # Настройка Alembic
  │   └── alembic.ini               # Конфигурация Alembic
  │
  ├── tests/                        # Тесты
  │   ├── __init__.py
  │   ├── conftest.py               # Фикстуры: тестовая БД, клиент
  │   ├── test_auth.py              # Тесты авторизации
  │   ├── test_medications.py       # Тесты лекарств
  │   └── test_schedules.py         # Тесты расписания
  │
  ├── Dockerfile                    # Образ для контейнеризации
  ├── docker-compose.yml            # Оркестрация: app + PostgreSQL
  ├── requirements.txt              # Зависимости Python
  ├── .env                          # Переменные окружения (НЕ в git!)
  └── .env.example                  # Пример переменных окружения
```

### Объяснение каждого слоя

**main.py -- точка входа**:

```python
# backend/app/main.py
# Здесь ТОЛЬКО создание приложения и подключение роутеров.
# Никакой бизнес-логики!

from fastapi import FastAPI
from app.routers import auth, medications, schedules

app = FastAPI(
    title="IsterApp API",
    description="API для учёта лекарств и БАДов",
    version="0.1.0",
)

# Подключение роутеров -- каждый отвечает за свой раздел API
app.include_router(auth.router, prefix="/api/auth", tags=["auth"])
app.include_router(medications.router, prefix="/api/medications", tags=["medications"])
app.include_router(schedules.router, prefix="/api/schedules", tags=["schedules"])

@app.get("/health")
def health_check():
    return {"status": "ok"}
```

**config.py -- конфигурация**:

```python
# backend/app/config.py
# Все настройки из переменных окружения -- в одном месте.

from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    database_url: str = "postgresql://user:password@localhost/isterapp"
    secret_key: str = "change-me-in-production"
    access_token_expire_minutes: int = 60 * 24  # 24 часа
    debug: bool = False

    class Config:
        env_file = ".env"

settings = Settings()
```

**database.py -- подключение к БД**:

```python
# backend/app/database.py
# Создание engine (Singleton) и фабрики сессий.

from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, declarative_base
from app.config import settings

engine = create_engine(settings.database_url)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

def get_db():
    """Генератор сессий для Dependency Injection."""
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

**models/ -- сущности (Domain)**:

```python
# backend/app/models/medication.py
# Модель -- описание сущности. ЧТО такое лекарство в нашей системе.

from sqlalchemy import Column, Integer, String, ForeignKey, DateTime
from sqlalchemy.orm import relationship
from datetime import datetime
from app.database import Base

class Medication(Base):
    __tablename__ = "medications"

    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(200), nullable=False)
    dosage = Column(String(100))       # "500мг", "2 таблетки"
    form = Column(String(50))          # "таблетки", "капсулы", "капли"
    notes = Column(String(500))        # Заметки пользователя
    user_id = Column(Integer, ForeignKey("users.id"), nullable=False)
    created_at = Column(DateTime, default=datetime.utcnow)

    # Связи
    owner = relationship("User", back_populates="medications")
    schedules = relationship("Schedule", back_populates="medication")
```

**schemas/ -- формат данных (Interface Adapters)**:

```python
# backend/app/schemas/medication.py
# Схемы определяют, ЧТО приходит от клиента и ЧТО мы отдаём.

from pydantic import BaseModel
from datetime import datetime

class MedicationCreate(BaseModel):
    """Что присылает клиент при создании."""
    name: str
    dosage: str | None = None
    form: str | None = None
    notes: str | None = None

class MedicationUpdate(BaseModel):
    """Что присылает клиент при обновлении (все поля опциональны)."""
    name: str | None = None
    dosage: str | None = None
    form: str | None = None
    notes: str | None = None

class MedicationResponse(BaseModel):
    """Что мы отдаём клиенту."""
    id: int
    name: str
    dosage: str | None
    form: str | None
    notes: str | None
    created_at: datetime

    class Config:
        from_attributes = True
```

**routers/ -- API endpoints (Interface Adapters)**:

```python
# backend/app/routers/medications.py
# Роутер -- точка входа HTTP-запроса. Только маршрутизация, без логики.

from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session
from app.database import get_db
from app.auth.dependencies import get_current_user
from app.schemas.medication import MedicationCreate, MedicationResponse
from app.services.medication_service import MedicationService
from app.models.user import User

router = APIRouter()

@router.get("/", response_model=list[MedicationResponse])
def get_medications(
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    """Получить все лекарства текущего пользователя."""
    service = MedicationService(db)
    return service.get_user_medications(current_user.id)

@router.post("/", response_model=MedicationResponse, status_code=201)
def create_medication(
    data: MedicationCreate,
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    """Создать новое лекарство."""
    service = MedicationService(db)
    return service.create_medication(current_user.id, data)
```

**services/ -- бизнес-логика (Application)**:

```python
# backend/app/services/medication_service.py
# Сервис -- вся бизнес-логика. Проверки, валидация, оркестрация.

from sqlalchemy.orm import Session
from fastapi import HTTPException
from app.models.medication import Medication
from app.schemas.medication import MedicationCreate

class MedicationService:
    def __init__(self, db: Session):
        self.db = db

    def get_user_medications(self, user_id: int) -> list[Medication]:
        return self.db.query(Medication).filter(
            Medication.user_id == user_id
        ).order_by(Medication.name).all()

    def create_medication(self, user_id: int, data: MedicationCreate) -> Medication:
        # Бизнес-правило: проверка дубликатов
        existing = self.db.query(Medication).filter(
            Medication.name == data.name,
            Medication.user_id == user_id,
        ).first()
        if existing:
            raise HTTPException(400, "Лекарство с таким названием уже есть")

        medication = Medication(**data.dict(), user_id=user_id)
        self.db.add(medication)
        self.db.commit()
        self.db.refresh(medication)
        return medication
```

### Поток данных в backend

```
  HTTP-запрос
       |
       v
  main.py (FastAPI) --> routers/medications.py (маршрутизация)
                            |
                            v
                        services/medication_service.py (бизнес-логика)
                            |
                            v
                        models/medication.py (сущность)
                            |
                            v
                        database.py --> PostgreSQL (хранение)
                            |
                            v
                        schemas/medication.py (формирование ответа)
                            |
                            v
                        HTTP-ответ
```

---

## Структура mobile IsterApp

### Полная карта файлов

```
  mobile/
  │
  ├── lib/                               # Основной код приложения
  │   ├── main.dart                      # Точка входа: runApp()
  │   ├── app.dart                       # Корневой виджет: MaterialApp + роутинг
  │   │
  │   ├── core/                          # Общие вещи для всего приложения
  │   │   ├── config/
  │   │   │   ├── app_config.dart        # URL API, таймауты, константы
  │   │   │   └── routes.dart            # Определение маршрутов
  │   │   ├── theme/
  │   │   │   ├── app_theme.dart         # Тема приложения (цвета, шрифты)
  │   │   │   └── app_colors.dart        # Палитра цветов
  │   │   └── utils/
  │   │       ├── date_utils.dart        # Форматирование дат
  │   │       └── validators.dart        # Валидация email, пароля
  │   │
  │   ├── models/                        # Модели данных (Domain)
  │   │   ├── user.dart                  # Модель User
  │   │   ├── medication.dart            # Модель Medication
  │   │   ├── schedule.dart              # Модель Schedule
  │   │   └── intake_log.dart            # Модель IntakeLog
  │   │
  │   ├── services/                      # Сервисы (Infrastructure)
  │   │   ├── api_service.dart           # HTTP-клиент (Dio) для backend API
  │   │   ├── auth_service.dart          # Работа с JWT-токенами
  │   │   ├── storage_service.dart       # Локальное хранилище (SharedPreferences)
  │   │   └── notification_service.dart  # Локальные push-уведомления
  │   │
  │   ├── providers/                     # Корневые провайдеры (общие)
  │   │   ├── api_provider.dart          # Provider для Dio и ApiService
  │   │   ├── auth_provider.dart         # Provider для состояния авторизации
  │   │   └── connectivity_provider.dart # Provider для статуса сети
  │   │
  │   ├── features/                      # Фичи (by-feature структура)
  │   │   │
  │   │   ├── auth/                      # Авторизация
  │   │   │   ├── presentation/
  │   │   │   │   ├── login_screen.dart      # Экран входа
  │   │   │   │   ├── register_screen.dart   # Экран регистрации
  │   │   │   │   └── widgets/
  │   │   │   │       ├── login_form.dart     # Форма входа
  │   │   │   │       └── register_form.dart  # Форма регистрации
  │   │   │   └── providers/
  │   │   │       └── auth_notifier.dart     # Состояние авторизации
  │   │   │
  │   │   ├── dashboard/                 # Главный экран
  │   │   │   ├── presentation/
  │   │   │   │   ├── dashboard_screen.dart  # Дашборд с виджетами
  │   │   │   │   └── widgets/
  │   │   │   │       ├── today_schedule.dart # Приёмы на сегодня
  │   │   │   │       ├── quick_actions.dart  # Быстрые действия
  │   │   │   │       └── stats_card.dart     # Карточка статистики
  │   │   │   └── providers/
  │   │   │       └── dashboard_provider.dart # Данные дашборда
  │   │   │
  │   │   └── medications/               # Лекарства
  │   │       ├── presentation/
  │   │       │   ├── medications_screen.dart     # Список лекарств
  │   │       │   ├── medication_detail_screen.dart # Детали лекарства
  │   │       │   ├── add_medication_screen.dart   # Добавление лекарства
  │   │       │   └── widgets/
  │   │       │       ├── medication_card.dart     # Карточка лекарства
  │   │       │       ├── medication_form.dart     # Форма создания/редактирования
  │   │       │       └── dosage_picker.dart       # Выбор дозировки
  │   │       └── providers/
  │   │           ├── medications_provider.dart    # Список лекарств
  │   │           └── medication_detail_provider.dart # Детали одного лекарства
  │   │
  │   └── shared/                        # Общие виджеты
  │       ├── widgets/
  │       │   ├── loading_widget.dart     # Индикатор загрузки
  │       │   ├── error_widget.dart       # Виджет ошибки
  │       │   └── empty_state_widget.dart # Пустое состояние
  │       └── extensions/
  │           ├── context_extensions.dart  # Расширения для BuildContext
  │           └── string_extensions.dart   # Расширения для String
  │
  ├── test/                              # Тесты
  │   ├── models/
  │   │   └── medication_test.dart
  │   ├── services/
  │   │   └── api_service_test.dart
  │   └── features/
  │       ├── auth/
  │       │   └── auth_notifier_test.dart
  │       └── medications/
  │           └── medications_provider_test.dart
  │
  ├── pubspec.yaml                       # Зависимости Flutter
  ├── analysis_options.yaml              # Правила линтера
  └── .env                               # Переменные окружения (НЕ в git!)
```

### Объяснение ключевых частей

**main.dart -- точка входа**:

```dart
// mobile/lib/main.dart
// Минимум кода. Только инициализация и запуск.

import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'app.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();

  // Инициализация сервисов (уведомления, хранилище)
  // await NotificationService.initialize();

  runApp(
    // ProviderScope -- контейнер для всех Riverpod-провайдеров
    const ProviderScope(child: IsterApp()),
  );
}
```

**app.dart -- корневой виджет**:

```dart
// mobile/lib/app.dart
// Настройка темы, маршрутизации, общих параметров приложения.

import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'core/theme/app_theme.dart';
import 'core/config/routes.dart';

class IsterApp extends ConsumerWidget {
  const IsterApp({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return MaterialApp(
      title: 'IsterApp',
      theme: AppTheme.light,
      darkTheme: AppTheme.dark,
      themeMode: ThemeMode.system,
      initialRoute: AppRoutes.splash,
      onGenerateRoute: AppRoutes.generateRoute,
      debugShowCheckedModeBanner: false,
    );
  }
}
```

**features/ -- сердце мобильного приложения**:

Каждая фича -- это **самодостаточный модуль** с двумя подпапками:

```
  feature/
  ├── presentation/        # ЧТО видит пользователь
  │   ├── *_screen.dart    # Экраны (целые страницы)
  │   └── widgets/         # Виджеты (части экрана)
  └── providers/           # КАК управляются данные
      └── *_provider.dart  # Riverpod провайдеры
```

Пример фичи "Лекарства":

```dart
// mobile/lib/features/medications/presentation/medications_screen.dart
// Экран списка лекарств. ТОЛЬКО отображение -- никакой логики.

class MedicationsScreen extends ConsumerWidget {
  const MedicationsScreen({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final medications = ref.watch(medicationsProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('Мои лекарства')),
      body: medications.when(
        loading: () => const LoadingWidget(),
        error: (e, _) => ErrorDisplayWidget(error: e),
        data: (list) => list.isEmpty
            ? const EmptyStateWidget(message: 'Пока нет лекарств')
            : ListView.builder(
                itemCount: list.length,
                itemBuilder: (_, i) => MedicationCard(medication: list[i]),
              ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () => Navigator.pushNamed(context, AppRoutes.addMedication),
        child: const Icon(Icons.add),
      ),
    );
  }
}
```

```dart
// mobile/lib/features/medications/providers/medications_provider.dart
// Provider управляет данными. Знает ЧТО загрузить, но не КАК показать.

final medicationsProvider = StateNotifierProvider<
    MedicationsNotifier, AsyncValue<List<Medication>>>((ref) {
  final api = ref.read(apiServiceProvider);
  return MedicationsNotifier(api)..load();
});

class MedicationsNotifier extends StateNotifier<AsyncValue<List<Medication>>> {
  final ApiService _api;

  MedicationsNotifier(this._api) : super(const AsyncValue.loading());

  Future<void> load() async {
    state = const AsyncValue.loading();
    try {
      final medications = await _api.getMedications();
      state = AsyncValue.data(medications);
    } catch (e, s) {
      state = AsyncValue.error(e, s);
    }
  }

  Future<void> add(MedicationCreate data) async {
    try {
      await _api.createMedication(data);
      await load();  // Перезагрузка списка
    } catch (e, s) {
      state = AsyncValue.error(e, s);
    }
  }

  Future<void> remove(int id) async {
    try {
      await _api.deleteMedication(id);
      await load();
    } catch (e, s) {
      state = AsyncValue.error(e, s);
    }
  }
}
```

### Поток данных в mobile

```
  Пользователь нажимает кнопку
       |
       v
  presentation/medications_screen.dart (обработка нажатия)
       |
       v
  providers/medications_provider.dart (вызов метода add/load/remove)
       |
       v
  services/api_service.dart (HTTP-запрос к backend)
       |
       v
  models/medication.dart (парсинг ответа: fromJson)
       |
       v
  providers/ обновляет state --> presentation/ перерисовывает UI
```

---

## Как добавить новую фичу: пошаговый алгоритм

### Пример: добавляем фичу "Расписание приёма"

#### Backend (5 шагов):

```
  Шаг 1: Модель (Domain)
  Создать: backend/app/models/schedule.py

  Шаг 2: Схемы (Interface Adapters)
  Создать: backend/app/schemas/schedule.py

  Шаг 3: Сервис (Application)
  Создать: backend/app/services/schedule_service.py

  Шаг 4: Роутер (Interface Adapters)
  Создать: backend/app/routers/schedules.py

  Шаг 5: Подключить роутер
  Добавить в backend/app/main.py:
  app.include_router(schedules.router, prefix="/api/schedules")
```

Пошагово:

```python
# Шаг 1: backend/app/models/schedule.py
class Schedule(Base):
    __tablename__ = "schedules"
    id = Column(Integer, primary_key=True, index=True)
    medication_id = Column(Integer, ForeignKey("medications.id"))
    time = Column(Time, nullable=False)      # Время приёма: 08:00, 14:00
    days_of_week = Column(String(20))        # "mon,wed,fri"
    medication = relationship("Medication", back_populates="schedules")

# Шаг 2: backend/app/schemas/schedule.py
class ScheduleCreate(BaseModel):
    medication_id: int
    time: time
    days_of_week: str

class ScheduleResponse(BaseModel):
    id: int
    medication_id: int
    time: time
    days_of_week: str
    class Config:
        from_attributes = True

# Шаг 3: backend/app/services/schedule_service.py
class ScheduleService:
    def __init__(self, db: Session):
        self.db = db

    def create_schedule(self, user_id: int, data: ScheduleCreate):
        # Проверяем, что лекарство принадлежит пользователю
        medication = self.db.query(Medication).filter(
            Medication.id == data.medication_id,
            Medication.user_id == user_id,
        ).first()
        if not medication:
            raise HTTPException(404, "Лекарство не найдено")
        schedule = Schedule(**data.dict())
        self.db.add(schedule)
        self.db.commit()
        return schedule

# Шаг 4: backend/app/routers/schedules.py
router = APIRouter()

@router.post("/", response_model=ScheduleResponse, status_code=201)
def create_schedule(
    data: ScheduleCreate,
    db: Session = Depends(get_db),
    current_user: User = Depends(get_current_user),
):
    service = ScheduleService(db)
    return service.create_schedule(current_user.id, data)

# Шаг 5: backend/app/main.py -- добавить одну строку
app.include_router(schedules.router, prefix="/api/schedules", tags=["schedules"])
```

#### Mobile (4 шага):

```
  Шаг 1: Модель
  Создать: mobile/lib/models/schedule.dart

  Шаг 2: Метод в ApiService
  Добавить в: mobile/lib/services/api_service.dart

  Шаг 3: Фича (presentation + providers)
  Создать: mobile/lib/features/schedules/
           ├── presentation/
           │   ├── schedules_screen.dart
           │   └── widgets/schedule_card.dart
           └── providers/
               └── schedules_provider.dart

  Шаг 4: Маршрут
  Добавить в: mobile/lib/core/config/routes.dart
```

Пошагово:

```dart
// Шаг 1: mobile/lib/models/schedule.dart
class Schedule {
  final int id;
  final int medicationId;
  final String time;        // "08:00"
  final String daysOfWeek;  // "mon,wed,fri"

  Schedule({required this.id, required this.medicationId,
            required this.time, required this.daysOfWeek});

  factory Schedule.fromJson(Map<String, dynamic> json) => Schedule(
    id: json['id'],
    medicationId: json['medication_id'],
    time: json['time'],
    daysOfWeek: json['days_of_week'],
  );
}

// Шаг 2: добавить в ApiService
// mobile/lib/services/api_service.dart
Future<List<Schedule>> getSchedules() async {
  final response = await _dio.get('/api/schedules');
  return (response.data as List)
      .map((json) => Schedule.fromJson(json))
      .toList();
}

// Шаг 3: mobile/lib/features/schedules/providers/schedules_provider.dart
final schedulesProvider = FutureProvider<List<Schedule>>((ref) async {
  final api = ref.read(apiServiceProvider);
  return api.getSchedules();
});

// Шаг 3: mobile/lib/features/schedules/presentation/schedules_screen.dart
class SchedulesScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final schedules = ref.watch(schedulesProvider);
    return Scaffold(
      appBar: AppBar(title: Text('Расписание')),
      body: schedules.when(
        loading: () => LoadingWidget(),
        error: (e, _) => ErrorDisplayWidget(error: e),
        data: (list) => ListView.builder(
          itemCount: list.length,
          itemBuilder: (_, i) => ScheduleCard(schedule: list[i]),
        ),
      ),
    );
  }
}

// Шаг 4: добавить в routes.dart
static const schedules = '/schedules';
case schedules:
  return MaterialPageRoute(builder: (_) => SchedulesScreen());
```

---

## Правила именования (Conventions)

### Python (Backend)

```
  Файлы:          snake_case          medication_service.py
  Классы:         PascalCase          MedicationService
  Функции:        snake_case          get_user_medications()
  Переменные:     snake_case          current_user
  Константы:      UPPER_SNAKE_CASE    SECRET_KEY
  Модули:         snake_case          medication_router
```

```python
  # Модель:     существительное (Medication, User, Schedule)
  # Схема:      существительное + действие (MedicationCreate, MedicationResponse)
  # Сервис:     существительное + Service (MedicationService, AuthService)
  # Роутер:     существительное + router (medication_router, auth_router)
  # Тест:       test_ + что_тестируем (test_create_medication, test_login)
```

### Dart (Mobile)

```
  Файлы:          snake_case          medication_card.dart
  Классы:         PascalCase          MedicationCard
  Функции:        camelCase           getMedications()
  Переменные:     camelCase           currentUser
  Константы:      camelCase           defaultTimeout
  Провайдеры:     camelCase + Provider  medicationsProvider
```

```dart
  // Модель:      существительное (Medication, User, Schedule)
  // Экран:       существительное + Screen (MedicationsScreen, LoginScreen)
  // Виджет:      существительное + описание (MedicationCard, LoginForm)
  // Provider:    существительное + Provider (medicationsProvider)
  // Notifier:    существительное + Notifier (MedicationsNotifier, AuthNotifier)
```

### Общие правила

1. **Один файл -- один основной класс**. Файл `medication_service.py`
   содержит класс `MedicationService`. Не нужно складывать 5 классов в один файл.

2. **Имя файла отражает содержимое**. Увидев `medication_card.dart`, сразу
   понятно, что внутри -- виджет карточки лекарства.

3. **Папка отражает слой**. `models/` -- Domain. `services/` -- Application/
   Infrastructure. `routers/` -- Presentation. `features/` -- всё по фичам.

4. **Тесты зеркалят структуру**. Тест для `services/medication_service.py`
   лежит в `tests/test_medication_service.py` (или `tests/services/`).

---

## Связь структуры с Clean Architecture

Структура проекта -- это **физическое воплощение** архитектуры. Глядя на
папки, можно сразу понять, какие слои есть в приложении:

```
  Clean Architecture                Backend структура       Mobile структура
  +-----------------------+         +------------------+    +------------------+
  | Domain (Entities)     |  --->   | models/          |    | models/          |
  +-----------------------+         +------------------+    +------------------+
  | Application           |  --->   | services/        |    | providers/       |
  | (Use Cases)           |         |                  |    | features/*/      |
  +-----------------------+         +------------------+    |   providers/     |
  | Interface Adapters    |  --->   | routers/         |    +------------------+
  | (Presentation)        |         | schemas/         |    | features/*/      |
  +-----------------------+         +------------------+    |   presentation/  |
  | Infrastructure        |  --->   | database.py      |    +------------------+
  | (Frameworks & Drivers)|         | main.py          |    | services/        |
  |                       |         | Dockerfile       |    | core/            |
  +-----------------------+         +------------------+    +------------------+
```

Правило: **если файл лежит не в той папке -- это знак, что архитектура
нарушена**. Модель в папке `routers/`? Что-то пошло не так. SQL-запрос
в файле экрана? Нужен рефакторинг.

---

## Частые ошибки

### Ошибка 1: папка utils/ или helpers/ как свалка

```
  # ПЛОХО: всё, что "непонятно куда" -- в utils
  utils/
  ├── helpers.py           # 2000 строк всего подряд
  ├── misc.py              # ещё 500 строк "разного"
  ├── common.py            # и ещё...
  └── stuff.py             # серьёзно?
```

Если файл в `utils/` растёт больше 100-150 строк -- пора разделять.
Форматирование дат -> `core/utils/date_utils.dart`. Валидация ->
`core/utils/validators.dart`. Каждый файл -- конкретная утилита.

### Ошибка 2: слишком глубокая вложенность

```
  # ПЛОХО: 7 уровней вложенности
  features/medications/presentation/screens/list/widgets/card/title.dart

  # ХОРОШО: 3-4 уровня максимум
  features/medications/presentation/widgets/medication_card.dart
```

Правило: если путь к файлу не помещается в голове -- структура слишком глубокая.

### Ошибка 3: циклические зависимости между фичами

```
  # ПЛОХО: фичи зависят друг от друга напрямую
  features/medications/  --> импортирует из --> features/schedules/
  features/schedules/    --> импортирует из --> features/medications/

  # ХОРОШО: общее выносится в shared/ или models/
  features/medications/  --> импортирует из --> models/
  features/schedules/    --> импортирует из --> models/
```

Если две фичи зависят друг от друга -- значит, общая часть должна быть
вынесена на уровень выше (в `models/`, `services/` или `shared/`).

### Ошибка 4: забыть про тесты в структуре

```
  # ПЛОХО: тесты как второсортные граждане, все в одной папке
  tests/
  ├── test1.py
  ├── test2.py
  └── test3.py

  # ХОРОШО: структура тестов зеркалит структуру кода
  tests/
  ├── test_auth_service.py          # Зеркалит services/auth_service.py
  ├── test_medication_service.py    # Зеркалит services/medication_service.py
  └── test_medications_router.py    # Зеркалит routers/medications.py
```

---

## Практика

### Задание 1: Определите проблему

Что не так со следующей структурой?

```
  mobile/lib/
  ├── screens/
  │   ├── login_screen.dart
  │   ├── medications_screen.dart
  │   └── dashboard_screen.dart
  ├── api.dart                       # ВСЕ API-вызовы (800 строк)
  ├── models.dart                    # ВСЕ модели (400 строк)
  └── utils.dart                     # "Разное" (600 строк)
```

<details>
<summary>Ответ</summary>

Проблемы:
1. `api.dart` -- один файл на 800 строк для всех API-вызовов. Нужно разделить
   по областям: `api_service.dart`, `auth_service.dart`.
2. `models.dart` -- все модели в одном файле. Нужно по одному файлу на модель:
   `user.dart`, `medication.dart`, `schedule.dart`.
3. `utils.dart` -- свалка на 600 строк. Нужно разделить по назначению.
4. Нет `providers/` -- непонятно, как управляется состояние.
5. Нет `features/` -- всё в одном уровне, не масштабируется.
6. Нет `core/` -- тема, конфигурация и утилиты не организованы.
</details>

### Задание 2: Спроектируйте структуру

Вам нужно добавить фичу "Аналитика" (просмотр статистики приёма лекарств).
Спроектируйте структуру файлов для backend и mobile.

<details>
<summary>Решение</summary>

Backend:
```
backend/app/
├── models/analytics.py          # Модель AnalyticsEntry (если нужна)
├── schemas/analytics.py         # AnalyticsResponse, AnalyticsFilter
├── services/analytics_service.py # Подсчёт статистики, агрегация
└── routers/analytics.py         # GET /api/analytics
```

Mobile:
```
mobile/lib/features/analytics/
├── presentation/
│   ├── analytics_screen.dart       # Экран аналитики
│   └── widgets/
│       ├── intake_chart.dart       # График приёмов
│       ├── streak_card.dart        # Карточка "серия дней"
│       └── adherence_rate.dart     # Процент выполнения
└── providers/
    └── analytics_provider.dart     # Загрузка и кэширование данных
```
</details>

### Задание 3: Куда положить файл?

Определите, в какую папку положить каждый из этих файлов:

1. Класс `ScheduleReminder` -- отвечает за отправку push-уведомлений
   о приёме лекарства
2. Виджет `DosagePicker` -- выпадающий список для выбора дозировки
3. Функция `formatDate(DateTime date)` -- форматирует дату в "12 янв 2025"
4. Класс `IntakeLog` -- модель записи о приёме лекарства
5. Endpoint `GET /api/medications/{id}/schedules`

<details>
<summary>Ответы</summary>

1. `mobile/lib/services/notification_service.dart` -- это Infrastructure-сервис
2. `mobile/lib/features/medications/presentation/widgets/dosage_picker.dart` --
   виджет конкретной фичи
3. `mobile/lib/core/utils/date_utils.dart` -- общая утилита
4. `mobile/lib/models/intake_log.dart` -- доменная модель
5. `backend/app/routers/schedules.py` -- эндпоинт в роутере расписаний
</details>

---

## Что дальше

Вы прошли весь раздел "Архитектура и паттерны проектирования"! Вот что
вы теперь знаете:

1. **Clean Architecture** -- как разделить код на слои с правильным
   направлением зависимостей.

2. **SOLID** -- как проектировать отдельные компоненты, чтобы они были
   гибкими, тестируемыми и поддерживаемыми.

3. **Паттерны проектирования** -- проверенные решения типовых проблем:
   Factory, Singleton, Repository, Observer, Strategy и другие.

4. **Структура проекта** -- как организовать файлы и папки, чтобы
   архитектура была "видна" в файловой системе.

Следующие шаги в изучении:

- **Раздел "Тестирование"** -- как писать тесты, которые проверяют
  правильность архитектуры (unit-тесты для сервисов, интеграционные
  тесты для роутеров, widget-тесты для экранов).

- **Практика** -- откройте код IsterApp и попробуйте проследить путь
  запроса через все слои. Найдите паттерны в существующем коде. Попробуйте
  добавить новую фичу по алгоритму из этой главы.

- **Code Review** -- начните обращать внимание на структуру в чужом коде.
  Где нарушены слои? Где файлы лежат не в тех папках? Где можно улучшить
  организацию?

Помните: хорошая структура -- это не цель, а **средство**. Она помогает
команде быстрее находить нужный код, безопаснее вносить изменения и
уверенно масштабировать проект. Как хорошая планировка квартиры: вы не
думаете о ней каждый день, но она делает жизнь удобнее.
