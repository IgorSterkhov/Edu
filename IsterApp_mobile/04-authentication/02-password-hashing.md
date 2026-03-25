# Хеширование паролей

> **Уровень:** `[С]` Средний
> **Время изучения:** ~50 минут
> **Пререквизиты:** [Основы аутентификации](01-auth-basics.md)

---

## Что вы узнаете

- Почему хранить пароли в открытом виде --- катастрофа
- Что такое хеш-функция и какими свойствами она обладает
- Почему MD5 и SHA не подходят для паролей
- Что такое rainbow tables и как от них защищает соль (salt)
- Почему bcrypt --- правильный выбор для хеширования паролей
- Как работает passlib и CryptContext в Python
- Как реализовано хеширование паролей в IsterApp

---

## Простыми словами: мясорубка

Представьте мясорубку. Вы кладёте внутрь кусок мяса, крутите ручку --- и получаете фарш.

```
   Кусок мяса        Мясорубка           Фарш
  +----------+     +----------+     +----------+
  |  МЯСО    | --> | |||||||||| --> |  :::::::  |
  |          |     |  ////////|     |  :::::::  |
  +----------+     +----------+     +----------+

  (исходные данные)  (хеш-функция)   (хеш)
```

Ключевое свойство мясорубки: **процесс необратим**. Из фарша невозможно собрать
обратно кусок мяса. Вы можете знать, что это был фарш из говядины, но восстановить
исходный кусок --- невозможно.

Хеш-функция работает точно так же:
- Вы подаёте пароль `"qwerty123"` на вход
- Получаете хеш `"$2b$12$LJ3m4ys4Fz..."` на выходе
- Из хеша восстановить `"qwerty123"` **невозможно** (математически)

Но при этом, если подать тот же самый кусок мяса в ту же мясорубку, получится точно
такой же фарш. Это свойство **детерминированности**: один и тот же вход всегда даёт
один и тот же выход.

---

## Почему нельзя хранить пароли в открытом виде

### Реальные катастрофы

```
Утечки баз данных --- это не "если", а "когда":

2012 - LinkedIn:    164 миллиона паролей
2013 - Adobe:       153 миллиона паролей
2016 - VK:           97 миллионов паролей
2019 - Facebook:    540 миллионов паролей (хранили в plain text!)
2021 - RockYou2021:  8.4 миллиарда паролей (компиляция утечек)
```

Если пароли хранились в открытом виде:

```
База данных утекла:
+--------+------------------+
| email  | password         |
+--------+------------------+
| a@b.ru | qwerty123        |  <-- Хакер сразу видит пароль
| c@d.ru | mydog_rex        |  <-- И может войти в аккаунт
| e@f.ru | 123456           |  <-- И в другие сервисы (люди
+--------+------------------+      используют одинаковые пароли)
```

Если пароли были захешированы:

```
База данных утекла:
+--------+--------------------------------------+
| email  | password_hash                        |
+--------+--------------------------------------+
| a@b.ru | $2b$12$LJ3m4ys4Fz7Q8kN9pW2x...      |  <-- Бесполезная
| c@d.ru | $2b$12$xK9mPqR5tW3nH7jL2sY1...      |      каша символов
| e@f.ru | $2b$12$nM8vR4qT6wA3dF9jK5xC...      |
+--------+--------------------------------------+
```

Хакер видит хеши, но **не может узнать пароли**. Он не может войти в аккаунты.

---

## Что такое хеш-функция

Хеш-функция --- это математическая функция, которая превращает данные произвольного
размера в строку фиксированной длины.

### Три главных свойства

```
1. ДЕТЕРМИНИРОВАННОСТЬ
   Один и тот же вход --> всегда один и тот же выход

   hash("привет") --> "a1b2c3d4..."  (всегда!)
   hash("привет") --> "a1b2c3d4..."  (каждый раз!)
   hash("привет") --> "a1b2c3d4..."  (гарантированно!)


2. НЕОБРАТИМОСТЬ (односторонность)
   Из выхода НЕВОЗМОЖНО получить вход

   "a1b2c3d4..." --> ??? (невозможно узнать, что было "привет")

   Это не шифрование! У шифрования есть ключ для расшифровки.
   У хеш-функции ключа нет. Данные "уничтожены".


3. ЛАВИННЫЙ ЭФФЕКТ
   Малейшее изменение входа --> полностью другой выход

   hash("привет")  --> "a1b2c3d4e5f6..."
   hash("Привет")  --> "9z8y7x6w5v4u..."  (одна буква --- совсем другой хеш!)
   hash("привеТ")  --> "f3g4h5i6j7k8..."  (ещё одна буква --- опять другой!)
```

### Наглядно на Python

```python
import hashlib

# Свойство 1: детерминированность
print(hashlib.sha256(b"hello").hexdigest())
# "2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824"

print(hashlib.sha256(b"hello").hexdigest())
# "2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824"
# Тот же результат!

# Свойство 3: лавинный эффект
print(hashlib.sha256(b"hello").hexdigest())
# "2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824"

print(hashlib.sha256(b"hellp").hexdigest())  # 'o' -> 'p'
# "8060eab25e8e9c7b36e80bdeeb1f569e05d43c800d34c46ee08e5b1b9acb1faf"
# Совершенно другой хеш! Изменилась одна буква --- хеш изменился полностью.
```

---

## Почему MD5 и SHA НЕ подходят для паролей

"Подождите, но MD5 и SHA --- это ведь хеш-функции? Они необратимы. Почему нельзя
хешировать пароли с их помощью?"

Отличный вопрос. Дело в **скорости**.

### Проблема: они слишком быстрые

MD5 и SHA были разработаны для **проверки целостности файлов**. Их задача ---
обработать гигабайты данных как можно быстрее.

```
Скорость хеширования на современном компьютере (примерно):

MD5:     10 000 000 000 хешей в секунду (10 миллиардов!)
SHA-256:  3 000 000 000 хешей в секунду (3 миллиарда!)
bcrypt:            5 000 хешей в секунду (5 тысяч!)

Разница: в 2 000 000 раз (два миллиона!)
```

Это значит, что при утечке базы данных хакер может перебрать ВСЕ возможные пароли
за разумное время:

```
Перебор всех 8-символьных паролей (a-z, 0-9):
   Всего комбинаций: 36^8 = 2 821 109 907 456

   С MD5:    ~282 секунды (меньше 5 минут!)
   С SHA-256: ~940 секунд (около 16 минут)
   С bcrypt:  ~564 221 981 секунд (~18 лет!)
```

### Вывод

MD5 и SHA --- прекрасные хеш-функции для своих задач (проверка целостности файлов,
цифровые подписи). Но для паролей они **слишком быстрые** --- хакер может перебрать
миллиарды вариантов за секунды.

---

## Rainbow tables --- предвычисленные атаки

Есть ещё более хитрая атака. Зачем каждый раз вычислять хеши, если можно вычислить
их **заранее**?

### Как работает rainbow table

```
Шаг 1: Хакер ЗАРАНЕЕ создаёт таблицу (один раз, до атаки)

+------------------+------------------------------------------+
| Пароль           | MD5-хеш                                  |
+------------------+------------------------------------------+
| 123456           | e10adc3949ba59abbe56e057f20f883e          |
| password         | 5f4dcc3b5aa765d61d8327deb882cf99          |
| qwerty           | d8578edf8458ce06fbc5bb76a58c5ca4          |
| 12345678         | 25d55ad283aa400af464c76d713c07ad          |
| abc123           | e99a18c428cb38d5f260853678922e03          |
| ...              | ...                                       |
+------------------+------------------------------------------+
(миллиарды записей, занимают сотни гигабайт)


Шаг 2: Хакер получает утёкшую базу данных

+--------+------------------------------------------+
| email  | password_hash (MD5)                      |
+--------+------------------------------------------+
| a@b.ru | e10adc3949ba59abbe56e057f20f883e          |
+--------+------------------------------------------+


Шаг 3: Поиск по таблице (мгновенно!)

Ищем "e10adc3949ba59abbe56e057f20f883e" в rainbow table...
Найдено! Пароль: "123456"

Время: доли секунды (простой поиск по таблице)
```

### Масштаб угрозы

Rainbow tables для MD5 и SHA-1 доступны бесплатно в интернете. Размер таблиц:
- Все 8-символьные пароли (a-z, 0-9) в MD5: ~600 ГБ
- Все 6-символьные пароли (все символы) в MD5: ~50 ГБ

---

## Salt (соль) --- защита от rainbow tables

Решение элегантно просто: добавляем к каждому паролю **уникальную случайную строку**
перед хешированием.

```
БЕЗ соли:
   hash("123456") --> "e10adc3949ba..."  (одинаково для всех!)
   hash("123456") --> "e10adc3949ba..."

С солью:
   salt_1 = "a7f3b2"  (уникальная для каждого пользователя)
   salt_2 = "k9m4n1"

   hash("a7f3b2" + "123456") --> "7c92f4e1d8a2..."  (уникальный хеш!)
   hash("k9m4n1" + "123456") --> "3b51a7f9c0e6..."  (другой хеш!)
```

Теперь, даже если два пользователя установили одинаковый пароль `"123456"`, их хеши
будут **совершенно разными**. Rainbow table бесполезна --- ведь она не учитывает соль.

```
+--------+--------+------------------------------------------+
| email  | salt   | password_hash                            |
+--------+--------+------------------------------------------+
| a@b.ru | a7f3b2 | 7c92f4e1d8a2...                          |
| c@d.ru | k9m4n1 | 3b51a7f9c0e6...                          |
+--------+--------+------------------------------------------+

Хакеру пришлось бы создавать отдельную rainbow table
для КАЖДОЙ соли. Это делает атаку непрактичной.
```

### Как хранится соль?

Соль не секретна! Она хранится рядом с хешем (или прямо внутри хеша, как в bcrypt).
Её задача --- не быть секретной, а быть уникальной для каждого пользователя.

```
Соль НЕ нужно прятать.
Соль нужно делать УНИКАЛЬНОЙ для каждого пользователя.
Соль нужно генерировать СЛУЧАЙНО.
```

---

## bcrypt --- правильный алгоритм для паролей

bcrypt --- это специализированный алгоритм хеширования паролей, разработанный в 1999
году. Он объединяет всё, что нужно:

### Три ключевых свойства bcrypt

```
1. МЕДЛЕННЫЙ (по дизайну!)
   В отличие от MD5/SHA, bcrypt намеренно работает медленно.
   Это делает перебор паролей непрактичным.

2. ВСТРОЕННАЯ СОЛЬ
   bcrypt автоматически генерирует уникальную соль
   для каждого пароля. Не нужно управлять солью вручную.

3. АДАПТИВНЫЙ (work factor / rounds)
   Можно увеличивать сложность по мере роста
   вычислительных мощностей компьютеров.
```

### Анатомия bcrypt-хеша

```
$2b$12$LJ3m4ys4Fz7Q8kN9pW2xOeRtYuIoPaSdFgHjKlZxCvBnMqWeRtYu
 |  |  |                |                                    |
 |  |  |                |                                    |
 |  |  |                +--- Соль (22 символа, Base64) ------+
 |  |  |                     +--- Хеш (31 символ, Base64) ---+
 |  |  |
 |  |  +--- Work factor (раунды): 12 означает 2^12 = 4096 итераций
 |  |
 |  +--- Версия алгоритма: 2b (текущая)
 |
 +--- Маркер алгоритма bcrypt


Расшифровка:
  $2b$   --- "Это bcrypt версии 2b"
  12     --- "Используется 2^12 = 4096 итераций (раундов)"
  LJ3m4ys4Fz7Q8kN9pW2xOe --- "Вот соль (22 символа)"
  RtYuIoPaSdFgHjKlZxCvBnMqWeRtYu --- "А вот хеш (31 символ)"
```

### Раунды (work factor) --- настройка сложности

```
Раунды определяют, сколько итераций алгоритма выполняется.
Чем больше раундов --- тем медленнее хеширование.

+--------+----------+-------------------+
| rounds | Итерации | Время (примерно)  |
+--------+----------+-------------------+
|   10   |   1 024  |   ~100 мс         |
|   11   |   2 048  |   ~200 мс         |
|   12   |   4 096  |   ~400 мс         |  <-- рекомендуется в 2024
|   13   |   8 192  |   ~800 мс         |
|   14   |  16 384  |   ~1.6 сек        |
|   15   |  32 768  |   ~3.2 сек        |
+--------+----------+-------------------+

Рекомендация: 12 раундов --- хороший баланс между
безопасностью и пользовательским опытом.
Логин занимает ~400 мс --- незаметно для пользователя,
но катастрофически медленно для перебора.
```

Каждый дополнительный раунд **удваивает** время. Через несколько лет, когда компьютеры
станут быстрее, можно просто увеличить число раундов --- и алгоритм снова будет
достаточно медленным.

---

## passlib --- библиотека для Python

passlib --- это Python-библиотека, которая предоставляет удобный интерфейс для работы
с различными алгоритмами хеширования паролей. В IsterApp мы используем passlib с
bcrypt.

### Установка

```bash
pip install passlib[bcrypt]
# Или через requirements.txt:
# passlib==1.7.4
# bcrypt==4.1.2
```

### CryptContext --- главный инструмент

```python
from passlib.context import CryptContext

# Создаём контекст для работы с паролями
# schemes --- список алгоритмов (bcrypt --- основной)
# deprecated="auto" --- автоматически помечает устаревшие алгоритмы
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
```

CryptContext --- это "умная обёртка", которая:
1. Знает, какой алгоритм использовать для НОВЫХ паролей
2. Умеет проверять СТАРЫЕ пароли, даже если алгоритм изменился
3. Автоматически добавляет соль
4. Управляет раундами

### Хеширование пароля

```python
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

# Хешируем пароль
password = "my_secure_password"
hashed = pwd_context.hash(password)

print(hashed)
# "$2b$12$LJ3m4ys4Fz7Q8kN9pW2xOeRtYuIoPaSdFgHjKlZxCvBnMqWeRtYu"
#
# Обратите внимание:
# - Каждый вызов hash() даёт ДРУГОЙ результат (разная соль!)
# - Это нормально и правильно

hashed_again = pwd_context.hash(password)
print(hashed_again)
# "$2b$12$xK9mPqR5tW3nH7jL2sY1abCdEfGhIjKlMnOpQrStUvWxYzAbCdEf"
#
# Другой хеш! Но оба --- валидные хеши одного и того же пароля.
```

### Проверка пароля

```python
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

# Хеш из базы данных
stored_hash = "$2b$12$LJ3m4ys4Fz7Q8kN9pW2xOeRtYuIoPaSdFgHjKlZxCvBnMqWeRtYu"

# Проверяем правильный пароль
result = pwd_context.verify("my_secure_password", stored_hash)
print(result)  # True --- пароль верный!

# Проверяем неправильный пароль
result = pwd_context.verify("wrong_password", stored_hash)
print(result)  # False --- пароль неверный!
```

### Как verify работает изнутри

```
pwd_context.verify("my_password", "$2b$12$LJ3m4ys4Fz...")

Шаг 1: Извлекает соль из хеша
        Соль: "LJ3m4ys4Fz7Q8kN9pW2xOe"

Шаг 2: Хеширует введённый пароль с ЭТОЙ ЖЕ солью
        bcrypt("my_password" + "LJ3m4ys4Fz7Q8kN9pW2xOe") = "???..."

Шаг 3: Сравнивает результат с хешем из базы данных
        Если совпали --> True (пароль верный)
        Если не совпали --> False (пароль неверный)

Важно: пароль НЕ извлекается из хеша!
Вместо этого хеширование повторяется и результат сравнивается.
```

### Настройка раундов

```python
from passlib.context import CryptContext

# Устанавливаем 13 раундов (вместо 12 по умолчанию)
pwd_context = CryptContext(
    schemes=["bcrypt"],
    deprecated="auto",
    bcrypt__rounds=13,  # 2^13 = 8192 итерации
)

# Хеш будет начинаться с $2b$13$ (вместо $2b$12$)
hashed = pwd_context.hash("password")
print(hashed)  # "$2b$13$..."
```

---

## Процесс: от регистрации до логина

### Регистрация: пароль превращается в хеш

```
Пользователь                  Сервер                      БД
     |                           |                         |
     |  POST /register            |                         |
     |  email: ivan@mail.ru      |                         |
     |  password: qwerty123      |                         |
     |  -----------------------> |                         |
     |                           |                         |
     |                    1. Получает пароль "qwerty123"    |
     |                           |                         |
     |                    2. Генерирует соль               |
     |                       (автоматически в bcrypt)      |
     |                           |                         |
     |                    3. Вычисляет хеш:                |
     |                       bcrypt("qwerty123" + соль)    |
     |                       = "$2b$12$xK9m..."            |
     |                           |                         |
     |                    4. Сохраняет в БД:               |
     |                           | ----------------------> |
     |                           |   email: ivan@mail.ru   |
     |                           |   hash: "$2b$12$xK9m.."|
     |                           |                         |
     |   201 Created             |                         |
     |   {"id": 1, "email":      |                         |
     |    "ivan@mail.ru"}        |                         |
     |  <----------------------- |                         |
     |                           |                         |
     |   Пароль "qwerty123"      |                         |
     |   НИГДЕ не сохранён!      |                         |
     |   Только хеш.             |                         |
```

### Логин: хеш сравнивается

```
Пользователь                  Сервер                      БД
     |                           |                         |
     |  POST /login              |                         |
     |  email: ivan@mail.ru      |                         |
     |  password: qwerty123      |                         |
     |  -----------------------> |                         |
     |                           |                         |
     |                    1. Ищет пользователя по email    |
     |                           | ----------------------> |
     |                           |   SELECT * FROM users   |
     |                           |   WHERE email =          |
     |                           |   'ivan@mail.ru'        |
     |                           | <---------------------- |
     |                           |   hash: "$2b$12$xK9m.."|
     |                           |                         |
     |                    2. Проверяет пароль:              |
     |                       verify("qwerty123",           |
     |                              "$2b$12$xK9m...")      |
     |                       --> True (совпадает!)         |
     |                           |                         |
     |                    3. Создаёт JWT-токен              |
     |                           |                         |
     |   200 OK                  |                         |
     |   {"access_token": "eyJ...",                        |
     |    "refresh_token": "eyJ..."}                       |
     |  <----------------------- |                         |
```

---

## Пример из IsterApp

### Модель пользователя

```python
# backend/app/models/user.py

class User(Base):
    """Модель пользователя."""

    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)
    password_hash: Mapped[str] = mapped_column(String(255))
    #              ^^^^^^^^^^^^
    #              Обратите внимание: поле называется password_HASH, не password!
    #              Мы храним ТОЛЬКО хеш, никогда --- открытый пароль.
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow)
```

### Сервис аутентификации

```python
# backend/app/services/auth.py

from passlib.context import CryptContext

# Создаём контекст для работы с bcrypt
# Это глобальный объект --- создаётся один раз при запуске
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")


class AuthService:
    """Сервис аутентификации."""

    def __init__(self, db: AsyncSession):
        self.db = db

    def verify_password(self, plain_password: str, hashed_password: str) -> bool:
        """
        Проверяет пароль против хеша.

        Args:
            plain_password: Пароль в открытом виде (от пользователя)
            hashed_password: Хеш из базы данных

        Returns:
            True если пароль верный, False если нет
        """
        return pwd_context.verify(plain_password, hashed_password)

    def get_password_hash(self, password: str) -> str:
        """
        Хеширует пароль.

        Args:
            password: Пароль в открытом виде

        Returns:
            bcrypt-хеш пароля (строка вида "$2b$12$...")
        """
        return pwd_context.hash(password)

    async def register(self, data: UserCreate) -> User:
        """
        Регистрация нового пользователя.

        Обратите внимание: пароль хешируется ПЕРЕД сохранением в БД.
        В базу попадает только хеш, не пароль.
        """
        user = User(
            email=data.email,
            password_hash=self.get_password_hash(data.password),
            #              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
            #              Пароль хешируется здесь! В БД идёт только хеш.
        )
        self.db.add(user)
        await self.db.commit()
        await self.db.refresh(user)
        return user

    async def authenticate(self, email: str, password: str) -> User | None:
        """
        Аутентификация пользователя по email и паролю.

        Шаг 1: Находим пользователя по email
        Шаг 2: Проверяем пароль против хеша из БД
        """
        # Шаг 1: ищем пользователя
        user = await self.get_user_by_email(email)
        if not user:
            return None  # Пользователь не найден

        # Шаг 2: проверяем пароль
        if not self.verify_password(password, user.password_hash):
            return None  # Пароль неверный

        return user  # Всё OK --- пользователь аутентифицирован
```

### Схема данных (Pydantic)

```python
# backend/app/schemas/user.py

class UserCreate(BaseModel):
    """Схема для регистрации пользователя."""
    email: EmailStr        # Валидация email (автоматически!)
    password: str          # Пароль приходит в открытом виде (по HTTPS!)

class UserResponse(BaseModel):
    """Схема для ответа --- данные пользователя."""
    id: int
    email: str
    created_at: datetime
    # Обратите внимание: пароля и хеша здесь НЕТ!
    # Мы никогда не отправляем хеш обратно клиенту.
```

### Endpoint регистрации

```python
# backend/app/routers/auth.py

@router.post("/register", response_model=UserResponse, status_code=status.HTTP_201_CREATED)
async def register(
    data: UserCreate,          # Pydantic валидирует email и password
    db: AsyncSession = Depends(get_db),
) -> UserResponse:
    """Регистрация нового пользователя."""
    auth_service = AuthService(db)

    # Проверяем, не занят ли email
    existing = await auth_service.get_user_by_email(data.email)
    if existing:
        raise HTTPException(
            status_code=status.HTTP_400_BAD_REQUEST,
            detail="Email already registered",
        )

    # Регистрируем (пароль хешируется внутри AuthService.register)
    user = await auth_service.register(data)

    # Возвращаем UserResponse --- БЕЗ пароля и хеша!
    return UserResponse.model_validate(user)
```

---

## Частые ошибки

### 1. Хранить пароли в открытом виде

```python
# КАТАСТРОФА!
user = User(email="ivan@mail.ru", password="qwerty123")

# При утечке базы все пароли будут скомпрометированы мгновенно.
```

### 2. Использовать MD5 или SHA для паролей

```python
import hashlib

# ПЛОХО --- MD5 слишком быстрый!
hashed = hashlib.md5(b"password123").hexdigest()
# "482c811da5d5b4bc6d497ffa98491e38"

# ПЛОХО --- SHA-256 тоже слишком быстрый!
hashed = hashlib.sha256(b"password123").hexdigest()
# "ef92b778bafe771e89245b89ecbc08a44a4e166c06659911881f383d4473e94f"

# ПРАВИЛЬНО --- bcrypt!
from passlib.context import CryptContext
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
hashed = pwd_context.hash("password123")
# "$2b$12$..."
```

### 3. Забыть про соль (при ручной реализации)

```python
import hashlib

# ПЛОХО --- без соли все одинаковые пароли дают одинаковый хеш
hash1 = hashlib.sha256(b"password").hexdigest()
hash2 = hashlib.sha256(b"password").hexdigest()
print(hash1 == hash2)  # True --- уязвимо для rainbow tables!

# ПРАВИЛЬНО --- bcrypt автоматически добавляет уникальную соль
from passlib.context import CryptContext
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
hash1 = pwd_context.hash("password")
hash2 = pwd_context.hash("password")
print(hash1 == hash2)  # False --- разные хеши! (разная соль)
# Но оба хеша валидны для пароля "password"
print(pwd_context.verify("password", hash1))  # True
print(pwd_context.verify("password", hash2))  # True
```

### 4. Сравнивать хеши напрямую (вместо verify)

```python
from passlib.context import CryptContext
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

stored_hash = pwd_context.hash("password123")

# ПЛОХО --- сравнивать хеши напрямую
new_hash = pwd_context.hash("password123")
if stored_hash == new_hash:  # ВСЕГДА False! (разные соли!)
    print("Пароль верный")

# ПРАВИЛЬНО --- использовать verify
if pwd_context.verify("password123", stored_hash):  # True!
    print("Пароль верный")
```

### 5. Передавать пароль в URL

```
ПЛОХО:  POST /login?password=qwerty123
        (пароль виден в логах, истории, Referer)

ХОРОШО: POST /login
        Body: {"email": "...", "password": "qwerty123"}
        (пароль в теле запроса, через HTTPS)
```

### 6. Логировать пароли

```python
# КАТАСТРОФА! Пароль попадёт в лог-файлы!
logger.info(f"User login attempt: email={email}, password={password}")

# ПРАВИЛЬНО --- логировать только email
logger.info(f"User login attempt: email={email}")
```

### 7. Отправлять хеш клиенту

```python
# ПЛОХО --- хеш не должен покидать сервер
return {"user_id": 1, "email": "...", "password_hash": "$2b$12$..."}

# ПРАВИЛЬНО --- используйте отдельную схему ответа БЕЗ хеша
# В IsterApp: UserResponse не содержит password_hash
return UserResponse(id=1, email="...", created_at=datetime.now())
```

---

## Практика

### Задание 1: Определите проблемы

Найдите все проблемы безопасности в этом коде:

```python
import hashlib

users_db = {}

def register(username, password):
    password_hash = hashlib.md5(password.encode()).hexdigest()
    users_db[username] = password_hash
    print(f"User {username} registered with password {password}")

def login(username, password):
    stored_hash = users_db.get(username)
    password_hash = hashlib.md5(password.encode()).hexdigest()
    return stored_hash == password_hash
```

<details>
<summary>Ответ</summary>

Проблемы:
1. **MD5** --- слишком быстрый алгоритм для паролей, уязвим для перебора
2. **Нет соли** --- одинаковые пароли дадут одинаковые хеши, уязвимо для rainbow tables
3. **Логирование пароля** --- `print(f"... password {password}")` выводит пароль в открытом виде
4. **Хранение в памяти** --- `users_db = {}` пропадёт при перезапуске
5. **Прямое сравнение хешей** --- при использовании bcrypt это бы не работало (из-за соли)

Исправленная версия:
```python
from passlib.context import CryptContext
import logging

logger = logging.getLogger(__name__)
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def register(username, password):
    password_hash = pwd_context.hash(password)
    # Сохранить в базу данных (не в словарь!)
    save_to_database(username, password_hash)
    logger.info(f"User {username} registered")  # БЕЗ пароля!

def login(username, password):
    stored_hash = get_from_database(username)
    return pwd_context.verify(password, stored_hash)
```

</details>

### Задание 2: Анализ bcrypt-хеша

Дан хеш: `$2b$12$eImiTXuWVxfM37uY4JANjQ4P3Zg8l1fP0g1VGqWtE5aKfRjTZKxa`

Ответьте на вопросы:
1. Какой алгоритм использован?
2. Сколько раундов?
3. Можно ли извлечь пароль из этого хеша?
4. Можно ли определить, какой пароль был захеширован?
5. Что произойдёт, если захешировать тот же пароль ещё раз?

<details>
<summary>Ответ</summary>

1. **bcrypt** версии 2b (маркер `$2b$`)
2. **12 раундов** = 2^12 = 4096 итераций (маркер `$12$`)
3. **Нет** --- хеширование необратимо по определению
4. **Нет** --- единственный способ проверить --- это хешировать предполагаемый пароль
   с той же солью и сравнить результат (что и делает `verify`)
5. Получится **другой хеш** --- потому что bcrypt автоматически генерирует новую
   случайную соль при каждом вызове `hash()`

</details>

### Задание 3: Напишите код

Напишите функцию, которая:
1. Принимает список пользователей с паролями
2. Хеширует каждый пароль
3. Проверяет, что все хеши разные (даже для одинаковых паролей)
4. Проверяет, что `verify` работает корректно для каждого пользователя

<details>
<summary>Решение</summary>

```python
from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")


def demo_hashing():
    # Список пользователей (обратите внимание: у двоих одинаковый пароль!)
    users = [
        {"email": "alice@mail.ru", "password": "secret123"},
        {"email": "bob@mail.ru",   "password": "secret123"},  # тот же пароль!
        {"email": "carol@mail.ru", "password": "another_password"},
    ]

    # 1. Хешируем пароли
    hashed_users = []
    for user in users:
        hashed = pwd_context.hash(user["password"])
        hashed_users.append({
            "email": user["email"],
            "password_hash": hashed,
            "original_password": user["password"],  # только для демо!
        })
        print(f'{user["email"]}: {hashed}')

    # 2. Все хеши разные?
    hashes = [u["password_hash"] for u in hashed_users]
    assert len(hashes) == len(set(hashes)), "Хеши должны быть уникальными!"
    print("\nВсе хеши уникальны (даже для одинаковых паролей)!")

    # 3. Verify работает?
    for user in hashed_users:
        assert pwd_context.verify(user["original_password"], user["password_hash"])
        print(f'{user["email"]}: verify OK')

    # 4. Неправильный пароль не проходит?
    for user in hashed_users:
        assert not pwd_context.verify("wrong_password", user["password_hash"])
        print(f'{user["email"]}: wrong password rejected OK')


demo_hashing()
```

</details>

---

## Ключевые выводы

```
+-------------------------------------------------------------+
|                     ЗАПОМНИТЕ                                 |
+-------------------------------------------------------------+
|                                                             |
|  1. НИКОГДА не храните пароли в открытом виде                |
|                                                             |
|  2. MD5 и SHA --- НЕ для паролей (слишком быстрые)           |
|                                                             |
|  3. bcrypt --- правильный выбор:                             |
|     - Медленный (по дизайну)                                |
|     - Встроенная соль                                       |
|     - Настраиваемая сложность (rounds)                      |
|                                                             |
|  4. passlib + CryptContext --- удобная обёртка для Python    |
|     - hash() для создания хеша                              |
|     - verify() для проверки пароля                          |
|                                                             |
|  5. Соль --- уникальная для каждого пользователя,            |
|     хранится вместе с хешем, НЕ секретна                    |
|                                                             |
|  6. Никогда не логируйте пароли и не отправляйте             |
|     хеши клиенту                                            |
|                                                             |
+-------------------------------------------------------------+
```

---

## Что дальше

Теперь вы знаете, как безопасно хранить пароли. Следующий вопрос: когда пользователь
ввёл верный пароль --- как сервер запоминает это? Как пользователь делает последующие
запросы без повторного ввода пароля?

Ответ --- **JWT-токены**, и это тема следующего файла:

- **[03-jwt-tokens.md](03-jwt-tokens.md)** --- Как устроен JWT-токен изнутри.
  Разберём каждую часть: header, payload, signature.

---

*Предыдущая тема: [Основы аутентификации](01-auth-basics.md)*
*Следующая тема: [JWT-токены](03-jwt-tokens.md)*
