# SOLID -- принципы объектно-ориентированного проектирования

## Что вы узнаете

- Что стоит за аббревиатурой SOLID и почему эти принципы считаются фундаментом
  профессиональной разработки
- Как каждый принцип работает: определение, аналогия, хороший и плохой код
- Single Responsibility -- почему один класс должен отвечать за одну вещь
- Open/Closed -- как добавлять функциональность, не ломая существующий код
- Liskov Substitution -- почему квадрат не является прямоугольником
- Interface Segregation -- почему много маленьких интерфейсов лучше одного большого
- Dependency Inversion -- почему модули должны зависеть от абстракций
- Как SOLID связан с Clean Architecture
- Где принципы SOLID применены в IsterApp

---

## Простыми словами

### Аналогия: правила строительства зданий

Представьте, что вы строите многоэтажный жилой дом. Есть строительные нормы
и правила (СНиПы), которые обязательны к соблюдению. Они не объясняют, как
строить конкретный дом, но задают **принципы**, без которых здание рухнет:

- Фундамент должен выдерживать нагрузку всего здания
- Несущие стены нельзя убирать при перепланировке
- Каждая коммуникация (вода, электричество, газ) идёт по своему каналу
- Пожарные выходы должны быть независимы от основных

```
  СТРОИТЕЛЬСТВО                    ПРОГРАММИРОВАНИЕ
  +--------------------------+     +-----------------------------+
  | Фундамент выдерживает    | --> | Базовые классы стабильны    |
  | всё здание               |     | и не меняются без причины  |
  +--------------------------+     +-----------------------------+
  | Несущие стены нельзя     | --> | Ключевые модули нельзя     |
  | трогать при ремонте      |     | ломать при добавлении фич  |
  +--------------------------+     +-----------------------------+
  | Каждая коммуникация      | --> | Каждый класс отвечает      |
  | в своём канале           |     | за свою область            |
  +--------------------------+     +-----------------------------+
  | Можно менять обои, не    | --> | Можно менять UI, не        |
  | трогая стены             |     | трогая бизнес-логику       |
  +--------------------------+     +-----------------------------+
```

SOLID -- это такие "СНиПы" для программирования. Пять принципов, которые
помогают строить **прочный, гибкий и поддерживаемый** код.

---

## Как это работает

### Откуда взялся SOLID

Принципы SOLID сформулировал Роберт Мартин ("Дядюшка Боб") в начале 2000-х.
Аббревиатуру SOLID предложил Майкл Фэзерс. Каждая буква -- отдельный принцип:

```
  S  -  Single Responsibility Principle   (Единственная ответственность)
  O  -  Open/Closed Principle             (Открытость/закрытость)
  L  -  Liskov Substitution Principle     (Подстановка Лисков)
  I  -  Interface Segregation Principle   (Разделение интерфейсов)
  D  -  Dependency Inversion Principle    (Инверсия зависимостей)
```

Разберём каждый принцип подробно.

---

## S -- Single Responsibility Principle

### Принцип единственной ответственности

> "У класса должна быть только одна причина для изменения."
> -- Robert C. Martin

### Аналогия: специалисты в больнице

В больнице есть хирург, терапевт, анестезиолог, медсестра. Каждый отвечает
за **свою область**. Хирург не выписывает рецепты (это дело терапевта).
Терапевт не делает операции (это дело хирурга). Если каждый будет делать всё
подряд -- начнётся хаос и ошибки.

```
  ПЛОХО: один "доктор" делает всё      ХОРОШО: каждый специалист -- своё
  +----------------------------+        +----------+  +----------+  +----------+
  |       ДОКТОР               |        | Хирург   |  | Терапевт |  | Мед-     |
  |  - делает операции         |        | - опера- |  | - диаг-  |  | сестра   |
  |  - ставит диагнозы         |        |   ции    |  |   ностика|  | - уход   |
  |  - выписывает рецепты      |        +----------+  +----------+  +----------+
  |  - делает уколы            |
  |  - моет палаты             |        Каждый отвечает за ОДНУ область
  +----------------------------+        Изменения в одной области
  Изменение в любой области             НЕ затрагивают другие
  затрагивает ВЕСЬ класс
```

### Плохой пример: GodClass

```python
# ПЛОХО: один класс делает ВСЁ -- это "God Class" (Бог-класс)
class UserManager:
    """Этот класс -- пример того, как НЕ надо делать.
    Он отвечает за всё, что связано с пользователями... и не только."""

    def register_user(self, email, password):
        """Регистрация -- ответственность AuthService"""
        hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt())
        user = User(email=email, password=hashed)
        self.db.add(user)
        self.db.commit()
        return user

    def login_user(self, email, password):
        """Авторизация -- тоже AuthService"""
        user = self.db.query(User).filter(User.email == email).first()
        if bcrypt.checkpw(password.encode(), user.password):
            return self._create_token(user)

    def _create_token(self, user):
        """Создание JWT -- отдельная ответственность (TokenService)"""
        return jwt.encode({"user_id": user.id}, SECRET_KEY)

    def send_welcome_email(self, user):
        """Отправка email -- EmailService"""
        smtp = smtplib.SMTP("smtp.gmail.com", 587)
        smtp.send_message(msg)

    def get_user_medications(self, user_id):
        """Лекарства -- MedicationService, причём тут юзеры?"""
        return self.db.query(Medication).filter(
            Medication.user_id == user_id
        ).all()

    def generate_report(self, user_id):
        """Отчёты -- ReportService"""
        medications = self.get_user_medications(user_id)
        # ... генерация PDF

    def export_to_csv(self, user_id):
        """Экспорт -- ExportService"""
        # ... 50 строк работы с CSV
```

У этого класса **шесть причин для изменения**:

1. Изменилась логика регистрации
2. Изменился формат JWT-токена
3. Сменился почтовый сервис
4. Изменился запрос лекарств
5. Новый формат отчётов
6. Новый формат экспорта

Любое из этих изменений заставит переписывать `UserManager`.

### Хороший пример: разделение ответственности

```python
# ХОРОШО: каждый класс -- одна ответственность

class AuthService:
    """Только авторизация и регистрация."""

    def __init__(self, db: Session, token_service: TokenService):
        self.db = db
        self.token_service = token_service

    def register(self, email: str, password: str) -> User:
        hashed = hash_password(password)
        user = User(email=email, password=hashed)
        self.db.add(user)
        self.db.commit()
        return user

    def login(self, email: str, password: str) -> str:
        user = self.db.query(User).filter(User.email == email).first()
        if not user or not verify_password(password, user.password):
            raise AuthError("Неверные учётные данные")
        return self.token_service.create_token(user)


class TokenService:
    """Только работа с JWT-токенами."""

    def create_token(self, user: User) -> str:
        payload = {"user_id": user.id, "exp": datetime.utcnow() + timedelta(hours=24)}
        return jwt.encode(payload, SECRET_KEY, algorithm="HS256")

    def decode_token(self, token: str) -> dict:
        return jwt.decode(token, SECRET_KEY, algorithms=["HS256"])


class MedicationService:
    """Только работа с лекарствами."""

    def __init__(self, db: Session):
        self.db = db

    def get_user_medications(self, user_id: int) -> list[Medication]:
        return self.db.query(Medication).filter(
            Medication.user_id == user_id
        ).all()

    def create_medication(self, user_id: int, data: MedicationCreate):
        medication = Medication(**data.dict(), user_id=user_id)
        self.db.add(medication)
        self.db.commit()
        return medication
```

### SRP в IsterApp

В backend IsterApp каждый сервис отвечает за свою область:

```
  backend/app/services/
  ├── auth_service.py         -- авторизация и регистрация
  ├── medication_service.py   -- CRUD лекарств
  ├── schedule_service.py     -- расписание приёма
  └── intake_service.py       -- запись фактов приёма
```

Во Flutter каждый Provider управляет своей частью состояния:

```
  mobile/lib/features/
  ├── auth/providers/           -- состояние авторизации
  ├── medications/providers/    -- состояние списка лекарств
  └── dashboard/providers/      -- состояние главного экрана
```

---

## O -- Open/Closed Principle

### Принцип открытости/закрытости

> "Программные сущности должны быть открыты для расширения,
> но закрыты для модификации."
> -- Bertrand Meyer

### Аналогия: розетка и электроприборы

Розетка в стене -- это **интерфейс**. Она не знает, что в неё воткнут:
чайник, пылесос, телефонную зарядку или ноутбук. Но любой прибор с подходящей
вилкой **работает**.

Вы не **модифицируете** розетку каждый раз, когда покупаете новый прибор.
Розетка **закрыта для модификации**. Но она **открыта для расширения** --
любой новый прибор может к ней подключиться.

```
  +--------+
  |РОЗЕТКА |  <--- Закрыта для модификации (не меняется)
  |  [ ]   |  <--- Открыта для расширения (любой прибор)
  +--------+
      |
  +---+---+---+---+---+
  |   |   |   |   |   |
  v   v   v   v   v   v
  Чайник  Ноут  Телефон   <--- Новые приборы не требуют
                               переделки розетки
```

### Плохой пример: модификация при каждом изменении

```python
# ПЛОХО: каждый новый тип уведомления требует ИЗМЕНЕНИЯ существующего кода

class NotificationService:
    def send_notification(self, user, message, notification_type):
        if notification_type == "email":
            # Отправка email
            smtp = smtplib.SMTP("smtp.gmail.com")
            smtp.send_message(...)

        elif notification_type == "push":
            # Отправка push-уведомления
            firebase.send(user.device_token, message)

        elif notification_type == "sms":
            # Добавили SMS -- ПРИШЛОСЬ МЕНЯТЬ существующий класс!
            twilio.send_sms(user.phone, message)

        elif notification_type == "telegram":
            # Ещё один тип -- ОПЯТЬ меняем класс!
            telegram_bot.send(user.telegram_id, message)

        # Каждый новый тип = изменение этого метода
        # Риск сломать существующую логику растёт с каждым elif
```

### Хороший пример: расширение без модификации

```python
# ХОРОШО: новый тип уведомления = новый класс, БЕЗ изменения существующих

from abc import ABC, abstractmethod

class NotificationSender(ABC):
    """Абстракция -- 'розетка'. Закрыта для модификации."""

    @abstractmethod
    def send(self, user, message: str) -> bool:
        pass


class EmailSender(NotificationSender):
    """Конкретная реализация -- 'чайник'. Новый прибор."""

    def send(self, user, message: str) -> bool:
        smtp = smtplib.SMTP("smtp.gmail.com")
        smtp.send_message(...)
        return True


class PushSender(NotificationSender):
    """Ещё один 'прибор' -- push-уведомления."""

    def send(self, user, message: str) -> bool:
        firebase.send(user.device_token, message)
        return True


class SmsSender(NotificationSender):
    """Новый тип! Просто создаём новый класс -- ничего не меняем."""

    def send(self, user, message: str) -> bool:
        twilio.send_sms(user.phone, message)
        return True


class NotificationService:
    """Сервис работает с абстракцией. Не нужно менять при добавлении
    нового типа уведомлений."""

    def __init__(self, senders: list[NotificationSender]):
        self.senders = senders

    def notify(self, user, message: str):
        for sender in self.senders:
            sender.send(user, message)
```

Теперь, чтобы добавить Telegram-уведомления, нужно:

1. Создать `TelegramSender(NotificationSender)` -- новый файл
2. Добавить его в список senders при инициализации

**Ни один существующий класс не изменяется!**

### OCP в IsterApp

В IsterApp принцип открытости/закрытости проявляется в маршрутизации.
Каждый роутер -- это "плагин", который подключается к приложению:

```python
# Добавление нового модуля = создание нового роутера
# Существующие роутеры НЕ меняются

# backend/app/main.py
app.include_router(auth_router.router, prefix="/api/auth")
app.include_router(medication_router.router, prefix="/api/medications")
# Новая фича? Просто добавляем строку:
# app.include_router(schedule_router.router, prefix="/api/schedules")
```

---

## L -- Liskov Substitution Principle

### Принцип подстановки Лисков

> "Объекты подкласса должны быть заменяемы объектами базового класса
> без нарушения корректности программы."
> -- Barbara Liskov

### Аналогия: водитель и автомобили

Вы умеете водить машину. Это значит, что вы можете сесть за руль **любого**
автомобиля -- седана, внедорожника, минивэна -- и поехать. У всех есть руль,
педали газа и тормоза, коробка передач.

Но представьте, что вы садитесь в машину, где педаль газа **тормозит**, а
педаль тормоза **ускоряет**. Формально, это тоже "автомобиль". Но подстановка
этого "автомобиля" вместо нормального **сломает вашу программу вождения**.

```
  НОРМАЛЬНЫЕ МАШИНЫ (подстановка работает):

  Водитель  -->  [Седан]       Педаль газа = газ, тормоз = тормоз  ОК
  Водитель  -->  [Внедорожник] Педаль газа = газ, тормоз = тормоз  ОК
  Водитель  -->  [Минивэн]     Педаль газа = газ, тормоз = тормоз  ОК

  НАРУШЕНИЕ LSP (подстановка ломает):

  Водитель  -->  [Безумная машина] Газ = тормоз, тормоз = газ  АВАРИЯ!
```

### Классический антипример: квадрат и прямоугольник

Математически, квадрат -- частный случай прямоугольника. Но в коде эта
подстановка ломается:

```python
# ПЛОХО: квадрат нарушает контракт прямоугольника

class Rectangle:
    def __init__(self, width, height):
        self._width = width
        self._height = height

    @property
    def width(self):
        return self._width

    @width.setter
    def width(self, value):
        self._width = value       # Меняем только ширину

    @property
    def height(self):
        return self._height

    @height.setter
    def height(self, value):
        self._height = value      # Меняем только высоту

    def area(self):
        return self._width * self._height


class Square(Rectangle):
    """Квадрат 'наследует' прямоугольник. Но нарушает его контракт!"""

    @Rectangle.width.setter
    def width(self, value):
        self._width = value
        self._height = value    # Вынужден менять ОБЕ стороны!

    @Rectangle.height.setter
    def height(self, value):
        self._width = value     # Вынужден менять ОБЕ стороны!
        self._height = value


# Код, который работает с прямоугольником:
def test_area(rect: Rectangle):
    rect.width = 5
    rect.height = 3
    # Для прямоугольника ожидаем 5 * 3 = 15
    assert rect.area() == 15   # ДЛЯ КВАДРАТА -- ОШИБКА! area() = 3*3 = 9
```

Квадрат нарушает **контракт** прямоугольника: после `rect.width = 5; rect.height = 3`
мы ожидаем, что width останется 5. У квадрата это не так.

### Хороший пример: правильная иерархия

```python
# ХОРОШО: общий интерфейс без нарушения контракта

from abc import ABC, abstractmethod

class Shape(ABC):
    """Абстрактная фигура. Контракт: у каждой фигуры есть площадь."""

    @abstractmethod
    def area(self) -> float:
        pass

class Rectangle(Shape):
    def __init__(self, width: float, height: float):
        self.width = width
        self.height = height

    def area(self) -> float:
        return self.width * self.height

class Square(Shape):
    """Квадрат -- НЕ наследует Rectangle. У него свой контракт."""

    def __init__(self, side: float):
        self.side = side

    def area(self) -> float:
        return self.side * self.side


# Теперь подстановка работает корректно
def print_area(shape: Shape):
    print(f"Площадь: {shape.area()}")

print_area(Rectangle(5, 3))  # Площадь: 15
print_area(Square(4))         # Площадь: 16
```

### LSP в IsterApp

В IsterApp принцип Лисков проявляется в работе с состояниями во Flutter.
`AsyncValue` из Riverpod -- это базовый тип, у которого есть три подтипа:

```dart
// AsyncValue -- базовый тип
// AsyncLoading, AsyncData, AsyncError -- подтипы
// Любой из них можно использовать там, где ожидается AsyncValue

final medicationsProvider = FutureProvider<List<Medication>>((ref) async {
  // Возвращает AsyncValue<List<Medication>>
  // Может быть Loading, Data или Error -- и код, использующий
  // medicationsProvider, корректно обработает ЛЮБОЙ из них
  final api = ref.read(apiServiceProvider);
  return api.getMedications();
});

// Код, работающий с AsyncValue, не ломается от конкретного подтипа
medications.when(
  loading: () => CircularProgressIndicator(),  // AsyncLoading
  data: (list) => MedicationsList(list),       // AsyncData
  error: (err, _) => ErrorWidget(err),         // AsyncError
);
```

---

## I -- Interface Segregation Principle

### Принцип разделения интерфейсов

> "Клиенты не должны зависеть от интерфейсов, которые они не используют."
> -- Robert C. Martin

### Аналогия: пульты управления

Представьте универсальный пульт с 200 кнопками: для телевизора, кондиционера,
музыкального центра, освещения. Вы хотите просто переключить канал, но
приходится искать нужную кнопку среди 200 других.

Лучше иметь **отдельный пульт для каждого устройства**: маленький, понятный,
с только нужными кнопками.

```
  ПЛОХО: один огромный пульт            ХОРОШО: отдельные пульты
  +---------------------------+          +--------+ +--------+ +--------+
  | [TV] [Кондиц] [Свет]     |          |  [TV]  | |[Кондиц]| | [Свет] |
  | [Ch+] [Temp+] [Bright+]  |          | [Ch+]  | | [Temp+]| |[Bright]|
  | [Ch-] [Temp-] [Bright-]  |          | [Ch-]  | | [Temp-]| | [On]   |
  | [Vol+] [Fan]  [Color]    |          | [Vol+] | | [Fan]  | | [Off]  |
  | [Vol-] [Mode] [Scene]    |          | [Vol-] | | [Mode] | |        |
  | [Mute] [Timer] [...]     |          | [Mute] | | [Timer]| |        |
  | ... ещё 180 кнопок ...   |          +--------+ +--------+ +--------+
  +---------------------------+
  Телевизору не нужны кнопки            Каждое устройство видит
  кондиционера!                         только СВОИ кнопки
```

### Плохой пример: толстый интерфейс

```python
# ПЛОХО: один интерфейс для всего

from abc import ABC, abstractmethod

class Repository(ABC):
    """Один интерфейс для ВСЕХ хранилищ данных.
    Каждая реализация ВЫНУЖДЕНА реализовать ВСЕ методы, даже ненужные."""

    @abstractmethod
    def get_user(self, user_id: int): pass

    @abstractmethod
    def create_user(self, data): pass

    @abstractmethod
    def get_medication(self, med_id: int): pass

    @abstractmethod
    def create_medication(self, data): pass

    @abstractmethod
    def get_schedule(self, schedule_id: int): pass

    @abstractmethod
    def create_schedule(self, data): pass

    @abstractmethod
    def log_intake(self, data): pass


class UserRepository(Repository):
    """Реализует ТОЛЬКО работу с пользователями, но ВЫНУЖДЕН
    реализовать ВСЕ методы интерфейса."""

    def get_user(self, user_id):
        return self.db.query(User).get(user_id)

    def create_user(self, data):
        # ... реальная реализация

    # Эти методы НЕ нужны, но интерфейс ЗАСТАВЛЯЕТ их реализовать!
    def get_medication(self, med_id):
        raise NotImplementedError("Не моя ответственность!")

    def create_medication(self, data):
        raise NotImplementedError("Не моя ответственность!")

    def get_schedule(self, schedule_id):
        raise NotImplementedError("Не моя ответственность!")

    def create_schedule(self, data):
        raise NotImplementedError("Не моя ответственность!")

    def log_intake(self, data):
        raise NotImplementedError("Не моя ответственность!")
```

### Хороший пример: разделённые интерфейсы

```python
# ХОРОШО: каждый интерфейс -- для своей области

class UserRepository(ABC):
    """Только операции с пользователями."""

    @abstractmethod
    def get_user(self, user_id: int) -> User: pass

    @abstractmethod
    def create_user(self, data: UserCreate) -> User: pass


class MedicationRepository(ABC):
    """Только операции с лекарствами."""

    @abstractmethod
    def get_medication(self, med_id: int) -> Medication: pass

    @abstractmethod
    def create_medication(self, data: MedicationCreate) -> Medication: pass

    @abstractmethod
    def get_user_medications(self, user_id: int) -> list[Medication]: pass


class ScheduleRepository(ABC):
    """Только операции с расписаниями."""

    @abstractmethod
    def get_schedule(self, schedule_id: int) -> Schedule: pass

    @abstractmethod
    def create_schedule(self, data: ScheduleCreate) -> Schedule: pass


# Теперь каждая реализация отвечает ТОЛЬКО за своё
class SqlUserRepository(UserRepository):
    def get_user(self, user_id: int) -> User:
        return self.db.query(User).get(user_id)

    def create_user(self, data: UserCreate) -> User:
        user = User(**data.dict())
        self.db.add(user)
        self.db.commit()
        return user
    # Никаких лишних методов!
```

### ISP в IsterApp

Во Flutter IsterApp каждый Provider -- это маленький "интерфейс" к данным.
Экрану не нужно знать обо всём состоянии приложения:

```dart
// Каждый Provider -- маленький специализированный "интерфейс"

// Экрану авторизации нужен ТОЛЬКО authProvider
final authProvider = StateNotifierProvider<AuthNotifier, AuthState>((ref) {
  return AuthNotifier(ref.read(apiServiceProvider));
});

// Экрану лекарств нужен ТОЛЬКО medicationsProvider
final medicationsProvider = FutureProvider<List<Medication>>((ref) async {
  return ref.read(apiServiceProvider).getMedications();
});

// Экрану расписания нужен ТОЛЬКО scheduleProvider
final scheduleProvider = FutureProvider<List<Schedule>>((ref) async {
  return ref.read(apiServiceProvider).getSchedules();
});

// Каждый экран "видит" только СВОЙ провайдер:
class MedicationsScreen extends ConsumerWidget {
  @override
  Widget build(BuildContext context, WidgetRef ref) {
    // Этот экран знает ТОЛЬКО о лекарствах
    // Он не знает и не зависит от authProvider или scheduleProvider
    final medications = ref.watch(medicationsProvider);
    // ...
  }
}
```

---

## D -- Dependency Inversion Principle

### Принцип инверсии зависимостей

> "Модули верхнего уровня не должны зависеть от модулей нижнего уровня.
> Оба должны зависеть от абстракций."
> -- Robert C. Martin

### Аналогия: электрическая вилка и розетка

Ваш ноутбук (модуль верхнего уровня) не зависит от конкретной розетки
(модуль нижнего уровня). Оба зависят от **стандарта** (абстракции) --
формата вилки и напряжения 220V.

```
  БЕЗ инверсии зависимостей:          С инверсией зависимостей:

  +----------+                         +----------+
  | Ноутбук  |                         | Ноутбук  |
  +----+-----+                         +----+-----+
       |                                    |
       | зависит от                         | зависит от
       | конкретной розетки                 | СТАНДАРТА (абстракции)
       v                                    v
  +----------+                         +-----------+
  | Розетка  |                         | Стандарт  |  <--- абстракция
  | в стене  |                         | (220V,    |
  +----------+                         |  евро)    |
                                       +-----+-----+
  Поменяли розетку --                        ^
  ноутбук не работает!                       | реализует стандарт
                                       +----------+
                                       | Розетка  |
                                       | в стене  |
                                       +----------+

                                       Поменяли розетку --
                                       ноутбук всё равно работает!
```

### Плохой пример: прямая зависимость от реализации

```dart
// ПЛОХО: Provider напрямую зависит от конкретной реализации Dio

import 'package:dio/dio.dart';  // Жёсткая привязка к конкретной библиотеке!

class MedicationsNotifier extends StateNotifier<AsyncValue<List<Medication>>> {
  // Зависит от КОНКРЕТНОГО Dio -- если захотим заменить
  // на http, придётся переписать весь класс
  final Dio _dio;

  MedicationsNotifier(this._dio) : super(const AsyncValue.loading());

  Future<void> loadMedications() async {
    state = const AsyncValue.loading();
    try {
      // Работаем напрямую с Dio -- знаем про headers, interceptors, etc.
      final response = await _dio.get(
        '/api/medications',
        options: Options(headers: {'Authorization': 'Bearer $token'}),
      );
      final list = (response.data as List)
          .map((json) => Medication.fromJson(json))
          .toList();
      state = AsyncValue.data(list);
    } on DioException catch (e) {  // Привязка к конкретному типу ошибки!
      state = AsyncValue.error(e, e.stackTrace);
    }
  }
}
```

### Хороший пример: зависимость от абстракции

```dart
// ХОРОШО: Provider зависит от абстракции ApiService

// Абстракция -- контракт (что сервис МОЖЕТ делать)
abstract class ApiService {
  Future<List<Medication>> getMedications();
  Future<Medication> createMedication(MedicationCreate data);
  Future<void> deleteMedication(int id);
}


// Конкретная реализация -- КАК это делается (через Dio)
class DioApiService implements ApiService {
  final Dio _dio;

  DioApiService(this._dio);

  @override
  Future<List<Medication>> getMedications() async {
    final response = await _dio.get('/api/medications');
    return (response.data as List)
        .map((json) => Medication.fromJson(json))
        .toList();
  }

  @override
  Future<Medication> createMedication(MedicationCreate data) async {
    final response = await _dio.post('/api/medications', data: data.toJson());
    return Medication.fromJson(response.data);
  }

  @override
  Future<void> deleteMedication(int id) async {
    await _dio.delete('/api/medications/$id');
  }
}


// Мок-реализация для тестов -- КАК это делается (из памяти)
class MockApiService implements ApiService {
  final List<Medication> _medications = [];

  @override
  Future<List<Medication>> getMedications() async {
    return List.from(_medications);
  }

  @override
  Future<Medication> createMedication(MedicationCreate data) async {
    final med = Medication(id: _medications.length + 1, name: data.name);
    _medications.add(med);
    return med;
  }

  @override
  Future<void> deleteMedication(int id) async {
    _medications.removeWhere((m) => m.id == id);
  }
}


// Provider зависит от АБСТРАКЦИИ -- легко подменить реализацию
class MedicationsNotifier extends StateNotifier<AsyncValue<List<Medication>>> {
  final ApiService _api;  // Абстракция! Не знает про Dio

  MedicationsNotifier(this._api) : super(const AsyncValue.loading());

  Future<void> loadMedications() async {
    state = const AsyncValue.loading();
    try {
      final list = await _api.getMedications();
      state = AsyncValue.data(list);
    } catch (e, stack) {
      state = AsyncValue.error(e, stack);
    }
  }
}
```

Теперь `MedicationsNotifier`:

- В продакшне работает с `DioApiService` (настоящий API)
- В тестах работает с `MockApiService` (моковые данные)
- При смене HTTP-клиента (Dio -> http) -- **не меняется вообще**

### DIP в IsterApp backend

В FastAPI инверсия зависимостей реализуется через `Depends()`:

```python
# backend/app/routers/medication_router.py

# Router не создаёт Session самостоятельно
# Он ПОЛУЧАЕТ её через инъекцию зависимостей
@router.get("/")
def get_medications(
    db: Session = Depends(get_db),              # Абстракция: "дай мне сессию"
    current_user: User = Depends(get_current_user)  # Абстракция: "дай мне юзера"
):
    service = MedicationService(db)
    return service.get_user_medications(current_user.id)

# get_db -- фабрика, которую можно подменить:
# - В продакшне: реальная PostgreSQL сессия
# - В тестах: SQLite сессия или мок
```

---

## Как SOLID связан с Clean Architecture

SOLID и Clean Architecture -- не конкурирующие, а **взаимодополняющие** концепции:

```
  Clean Architecture              Какие принципы SOLID помогают
  +----------------------------+  +--------------------------------+
  | Domain (Entities)          |  | SRP: каждая сущность -- одна   |
  |                            |  |      ответственность           |
  +----------------------------+  +--------------------------------+
  | Application (Use Cases)    |  | SRP: каждый сервис -- один     |
  |                            |  |      сценарий использования    |
  |                            |  | OCP: новый use case -- новый   |
  |                            |  |      класс, не меняем старые   |
  +----------------------------+  +--------------------------------+
  | Presentation (Adapters)    |  | ISP: отдельные схемы для       |
  |                            |  |      каждого endpoint          |
  |                            |  | LSP: подтипы заменяемы         |
  +----------------------------+  +--------------------------------+
  | Infrastructure             |  | DIP: зависим от абстракций,    |
  |                            |  |      не от конкретных БД/API   |
  +----------------------------+  +--------------------------------+
```

Clean Architecture говорит **КАК организовать слои**. SOLID говорит **КАК
проектировать компоненты внутри слоёв**.

---

## Частые ошибки

### Ошибка 1: SRP доведён до абсурда

```python
# СЛИШКОМ МНОГО разделения -- каждый метод в отдельном классе

class MedicationCreator:
    def create(self, data): ...

class MedicationReader:
    def get(self, id): ...

class MedicationUpdater:
    def update(self, id, data): ...

class MedicationDeleter:
    def delete(self, id): ...

# Это перебор! CRUD-операции над одной сущностью -- это ОДНА ответственность.
# Правильно: MedicationService с методами create, get, update, delete.
```

### Ошибка 2: абстракции ради абстракций

```python
# Не нужен интерфейс, если реализация ОДНА и не планируется подмена

class IMedicationService(ABC):
    @abstractmethod
    def create(self, data): pass

class MedicationService(IMedicationService):
    def create(self, data):
        # единственная реализация...

# Если MedicationService -- единственная реализация, интерфейс
# только добавляет сложность. Создавайте абстракции, когда есть
# РЕАЛЬНАЯ причина: тестирование, несколько реализаций, подмена.
```

### Ошибка 3: нарушение LSP через isinstance

```python
# ПЛОХО: проверка конкретного типа нарушает LSP

def process_notification(notification: Notification):
    if isinstance(notification, EmailNotification):
        # Специальная логика для email
        notification.set_subject("Тема")
    elif isinstance(notification, PushNotification):
        # Специальная логика для push
        notification.set_badge(1)

    notification.send()

# ХОРОШО: полиморфизм -- каждый тип знает, как себя обработать
def process_notification(notification: Notification):
    notification.prepare()  # Каждый тип реализует prepare() по-своему
    notification.send()
```

---

## Практика

### Задание 1: Найдите нарушения SOLID

Определите, какой принцип SOLID нарушен в каждом фрагменте:

```python
# Фрагмент A
class MedicationService:
    def create_medication(self, data):
        med = Medication(**data.dict())
        self.db.add(med)
        self.db.commit()
        self.send_email(f"Создано: {med.name}")  # ???
        self.update_statistics(med)                # ???
        return med
```

```python
# Фрагмент B
class Animal:
    def fly(self): pass
    def swim(self): pass
    def run(self): pass

class Dog(Animal):
    def fly(self):
        raise Exception("Собаки не летают!")  # ???
```

```python
# Фрагмент C
class ReportGenerator:
    def generate(self, data, format_type):
        if format_type == "pdf":
            return self._to_pdf(data)
        elif format_type == "csv":
            return self._to_csv(data)
        elif format_type == "excel":  # Пришлось МЕНЯТЬ класс
            return self._to_excel(data)
```

<details>
<summary>Ответы</summary>

- Фрагмент A: нарушен **SRP** -- MedicationService занимается не только
  лекарствами, но и отправкой email и обновлением статистики. Это три
  разные ответственности.

- Фрагмент B: нарушены **ISP** (интерфейс Animal заставляет Dog реализовать
  fly()) и **LSP** (Dog не может заменить Animal, если код вызывает fly()).

- Фрагмент C: нарушен **OCP** -- добавление нового формата требует изменения
  существующего класса. Нужна абстракция ReportFormatter с подклассами.
</details>

### Задание 2: Рефакторинг по SOLID

Перепишите этот код, применив принципы SOLID:

```python
class AppManager:
    def __init__(self):
        self.db = psycopg2.connect("postgresql://localhost/isterapp")

    def register_user(self, email, password):
        cursor = self.db.cursor()
        cursor.execute("INSERT INTO users ...", (email, password))
        self.db.commit()
        self.send_welcome_email(email)

    def send_welcome_email(self, email):
        smtp = smtplib.SMTP("smtp.gmail.com")
        # ... отправка

    def add_medication(self, user_id, name, dosage):
        cursor = self.db.cursor()
        cursor.execute("INSERT INTO medications ...", (user_id, name, dosage))
        self.db.commit()
```

<details>
<summary>Подсказка</summary>

Разделите на: AuthService (регистрация), MedicationService (лекарства),
EmailService (отправка писем). Каждый получает сессию БД через конструктор
(DIP). Каждый отвечает за одну область (SRP).
</details>

### Задание 3: Определите принцип

Для каждого утверждения укажите, какой принцип SOLID оно описывает:

1. "Если я заменю PostgreSQL на SQLite, бизнес-логика не должна измениться"
2. "AuthService не должен знать о лекарствах"
3. "Добавление нового типа уведомлений не должно менять существующий код"
4. "Экран лекарств не должен зависеть от провайдера авторизации"
5. "Любой подкласс Shape должен корректно вычислять площадь"

<details>
<summary>Ответы</summary>

1. **DIP** -- зависимость от абстракции, а не от конкретной БД
2. **SRP** -- каждый сервис отвечает за свою область
3. **OCP** -- открыт для расширения, закрыт для модификации
4. **ISP** -- экран зависит только от нужного ему интерфейса
5. **LSP** -- подклассы заменяемы базовым классом
</details>

---

## Что дальше

Теперь, когда вы понимаете SOLID, следующие шаги:

1. **Паттерны проектирования** (следующая глава) -- конкретные шаблоны кода,
   которые реализуют принципы SOLID на практике. Например, паттерн Strategy
   -- это прямая реализация OCP, а паттерн Repository -- реализация DIP.

2. **Структура проекта** -- как организовать файлы и папки, чтобы
   SOLID-принципы были "встроены" в структуру (один файл -- одна ответственность,
   папки по фичам -- разделение интерфейсов).

3. **Рефакторинг** -- как применять SOLID к уже существующему коду,
   постепенно улучшая архитектуру без переписывания с нуля.

SOLID -- это не абсолютные законы, а **ориентиры**. Не нужно создавать
абстракцию на каждый чих. Но когда код начинает "пахнуть" (дублирование,
хрупкость, сложность изменений) -- SOLID подскажет, как его улучшить.

Помните аналогию со строительством: СНиПы не говорят, какого цвета красить
стены. Но они говорят, что несущие стены должны выдерживать нагрузку.
SOLID не диктует, как писать каждую строку кода, но показывает, как
проектировать **прочные** программные конструкции.
