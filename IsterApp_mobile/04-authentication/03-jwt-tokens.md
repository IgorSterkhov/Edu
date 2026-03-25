# JWT --- JSON Web Tokens

> **Уровень:** `[С]` Средний
> **Время изучения:** ~60 минут
> **Пререквизиты:** [Основы аутентификации](01-auth-basics.md), [Хеширование паролей](02-password-hashing.md)

---

## Что вы узнаете

- Что такое JWT и какую проблему он решает
- Как устроен JWT: три части, три точки, один токен
- Как работает подпись --- почему токен нельзя подделать
- Пошагово: создание и проверка JWT
- Стандартные и пользовательские claims
- Как работает время жизни токена
- Преимущества и недостатки JWT
- Почему payload --- это НЕ шифрование (критически важно!)
- Как python-jose работает с JWT
- Как реализованы JWT-токены в IsterApp

Это **ключевая тема** всего раздела. JWT --- сердце аутентификации в IsterApp и
в большинстве современных приложений. Разберём максимально подробно.

---

## Простыми словами: паспорт гражданина

Представьте обычный паспорт:

```
+-------------------------------------------+
|          РОССИЙСКАЯ ФЕДЕРАЦИЯ              |
|               ПАСПОРТ                      |
|                                           |
|  Фамилия: Петров                          |   <-- Данные (payload)
|  Имя: Иван                               |
|  Отчество: Сергеевич                      |
|  Дата рождения: 15.03.1990               |
|  Дата выдачи: 01.06.2020                 |   <-- Когда выдан (iat)
|  Действителен до: 01.06.2040             |   <-- Срок жизни (exp)
|                                           |
|  [Фото]                                  |
|                                           |
|  Подпись: ~~~~~~~~~~~~                    |   <-- Подпись (signature)
|  Печать: [УФМС]                          |
+-------------------------------------------+
```

Как паспорт помогает подтвердить личность?

1. **Содержит данные** --- кто вы, когда родились и т.д.
2. **Заверен печатью** --- подделать печать ФМС практически невозможно
3. **Можно проверить** --- любой пограничник может убедиться в подлинности
4. **Имеет срок действия** --- через 20 лет нужно получить новый
5. **Не нужен звонок в ФМС** --- паспорт сам по себе достаточен (stateless!)

JWT работает по тому же принципу:

```
Паспорт                          JWT-токен
-----------------------------------------------------
Данные (ФИО, дата рождения)  --> Payload (user_id, email)
Печать ФМС                  --> Цифровая подпись (HMAC-SHA256)
Срок действия                --> Поле exp (expiration)
Пограничник проверяет        --> Сервер проверяет подпись
Не нужен звонок в ФМС       --> Не нужна база сессий (stateless)
```

---

## Что такое JWT и зачем он нужен

**JWT (JSON Web Token)** --- это компактный, self-contained (самодостаточный) способ
безопасной передачи информации между сторонами в виде JSON-объекта.

### Проблема, которую решает JWT

Вспомним из [первого файла](01-auth-basics.md): после логина серверу нужно как-то
"запомнить" пользователя. Есть два способа:

```
Способ 1: Сессии (stateful)
   Сервер хранит информацию о каждом пользователе
   в Redis/базе данных. Нужно общее хранилище.

Способ 2: JWT-токены (stateless)
   Вся информация закодирована ВНУТРИ токена.
   Сервер просто проверяет подпись. Хранилище не нужно.
```

JWT выбирают, когда:
- Есть мобильные клиенты (cookie неудобны)
- Нужна простая масштабируемость (несколько серверов)
- Нужна кросс-доменная авторизация (микросервисы)

---

## Структура JWT: три части, три точки

JWT-токен --- это строка, состоящая из **трёх частей**, разделённых **точками**:

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI0MiIsImV4cCI6MTcwOTEyMzQ1Nn0.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
|___________________________________|.|___________________________________|.|_______________________________________|
            HEADER                              PAYLOAD                              SIGNATURE
          (заголовок)                     (полезная нагрузка)                         (подпись)
```

Каждая часть --- это JSON, закодированный в **Base64URL** (вариант Base64, безопасный
для использования в URL).

Давайте разберём каждую часть подробно.

---

### Часть 1: Header (заголовок)

Header содержит метаинформацию о токене: какой алгоритм подписи используется и что
это за тип токена.

```
Закодированный (Base64URL):
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9

Декодированный (JSON):
{
  "alg": "HS256",    // Алгоритм подписи: HMAC с SHA-256
  "typ": "JWT"       // Тип токена: JWT
}
```

```python
# Как это работает в Python:
import base64
import json

header_encoded = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9"

# Декодируем Base64 (добавляем padding "==" для корректности)
header_json = base64.urlsafe_b64decode(header_encoded + "==")
header = json.loads(header_json)

print(header)
# {"alg": "HS256", "typ": "JWT"}
```

Основные алгоритмы подписи:
```
+----------+--------------------------------------------------+
| Алгоритм | Описание                                         |
+----------+--------------------------------------------------+
| HS256    | HMAC + SHA-256 (симметричный, один секретный ключ)|
| HS384    | HMAC + SHA-384                                   |
| HS512    | HMAC + SHA-512                                   |
| RS256    | RSA + SHA-256 (асимметричный, пара ключей)       |
| ES256    | ECDSA + SHA-256 (эллиптические кривые)           |
+----------+--------------------------------------------------+

IsterApp использует HS256 --- самый распространённый и простой.
Один секретный ключ на сервере --- и подписывает, и проверяет.
```

---

### Часть 2: Payload (полезная нагрузка)

Payload содержит **claims** (утверждения) --- данные о пользователе и токене.

```
Закодированный (Base64URL):
eyJzdWIiOiI0MiIsImV4cCI6MTcwOTEyMzQ1NiwidHlwZSI6ImFjY2VzcyJ9

Декодированный (JSON):
{
  "sub": "42",             // Subject --- ID пользователя
  "exp": 1709123456,       // Expiration --- когда истекает (Unix timestamp)
  "type": "access"         // Пользовательское поле --- тип токена
}
```

### КРИТИЧЕСКИ ВАЖНО: Payload --- это НЕ шифрование!

```
+------------------------------------------------------------------+
|                        ВНИМАНИЕ!                                  |
+------------------------------------------------------------------+
|                                                                  |
|  Payload закодирован в Base64, а НЕ зашифрован!                  |
|                                                                  |
|  Base64 --- это КОДИРОВАНИЕ, не ШИФРОВАНИЕ.                      |
|  Любой может декодировать payload и прочитать данные!             |
|                                                                  |
|  НИКОГДА не помещайте в payload:                                 |
|  - Пароли                                                        |
|  - Номера банковских карт                                        |
|  - Персональные данные (ИНН, СНИЛС, паспортные данные)           |
|  - Любую конфиденциальную информацию                             |
|                                                                  |
|  В payload можно класть только то, что вы готовы показать         |
|  всему миру: user_id, роль, срок действия.                       |
|                                                                  |
+------------------------------------------------------------------+
```

```python
# Любой может декодировать payload JWT-токена:
import base64
import json

token = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI0MiIsImV4cCI6MTcwOTEyMzQ1Nn0.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"

# Берём вторую часть (payload)
payload_encoded = token.split(".")[1]

# Декодируем --- вот и все "секретные" данные
payload_json = base64.urlsafe_b64decode(payload_encoded + "==")
payload = json.loads(payload_json)

print(payload)
# {"sub": "42", "exp": 1709123456}
#
# Видите? Никакой магии. Payload доступен ВСЕМ.
# Подпись защищает от ИЗМЕНЕНИЯ, но не от ЧТЕНИЯ.
```

### Стандартные claims (зарезервированные)

JWT определяет набор стандартных claims. Они необязательны, но рекомендуются:

```
+-------+-------------------+------------------------------------------+
| Claim | Название          | Описание                                  |
+-------+-------------------+------------------------------------------+
| sub   | Subject           | О ком этот токен (обычно user_id)         |
| exp   | Expiration Time   | Когда токен истечёт (Unix timestamp)      |
| iat   | Issued At         | Когда токен был создан (Unix timestamp)   |
| nbf   | Not Before        | Токен невалиден ДО этого времени          |
| iss   | Issuer            | Кто выпустил токен (например, URL сервера)|
| aud   | Audience          | Для кого предназначен токен               |
| jti   | JWT ID            | Уникальный идентификатор токена           |
+-------+-------------------+------------------------------------------+
```

### Пользовательские claims

Помимо стандартных, вы можете добавлять свои claims:

```json
{
  "sub": "42",
  "exp": 1709123456,
  "iat": 1709122556,
  "type": "access",           // Тип токена (наш кастомный claim)
  "role": "admin",            // Роль пользователя
  "email": "ivan@mail.ru"     // Email (но помните --- payload читается!)
}
```

В IsterApp мы добавляем кастомный claim `"type"`, чтобы различать access и refresh
токены (подробнее в [04-access-refresh-tokens.md](04-access-refresh-tokens.md)).

---

### Часть 3: Signature (подпись)

Подпись --- это то, что делает JWT **защищённым от подделки**. Без подписи любой мог бы
создать поддельный токен с чужим user_id.

### Как создаётся подпись

```
Signature = HMAC-SHA256(
    base64url(header) + "." + base64url(payload),
    SECRET_KEY
)

Пошагово:

1. Берём закодированный header:
   "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9"

2. Берём закодированный payload:
   "eyJzdWIiOiI0MiIsImV4cCI6MTcwOTEyMzQ1Nn0"

3. Соединяем точкой:
   "eyJhbGci...kpXVCJ9.eyJzdWIi...Q1Nn0"

4. Подписываем секретным ключом (HMAC-SHA256):
   HMAC-SHA256("eyJhbGci...kpXVCJ9.eyJzdWIi...Q1Nn0", "my-secret-key")
   = "SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c"

5. Итоговый JWT:
   "eyJhbGci...kpXVCJ9.eyJzdWIi...Q1Nn0.SflKxwRJ...ssw5c"
    ^-- header --^       ^-- payload --^   ^-- signature --^
```

### Визуализация процесса подписи

```
+------------------+     +------------------+
|     HEADER       |     |     PAYLOAD      |
| {"alg":"HS256",  |     | {"sub":"42",     |
|  "typ":"JWT"}    |     |  "exp":17091...} |
+--------+---------+     +--------+---------+
         |                        |
         v                        v
   Base64URL encode         Base64URL encode
         |                        |
         v                        v
   "eyJhbGci..."            "eyJzdWIi..."
         |                        |
         +----------+-------------+
                    |
                    v
        "eyJhbGci....eyJzdWIi..."
                    |
                    v
         +-------------------+
         |   HMAC-SHA256     |
         |                   |
         |  Вход: строка     |
         |  Ключ: SECRET_KEY |
         +-------------------+
                    |
                    v
         "SflKxwRJSMeKKF2QT..."
                    |
                    v
            SIGNATURE (подпись)
                    |
                    v
  Итоговый JWT-токен:
  "eyJhbGci...eyJzdWIi...SflKxwR..."
```

### Почему подпись нельзя подделать

```
Хакер хочет создать поддельный токен с user_id = 1 (администратор).

Шаг 1: Хакер создаёт payload: {"sub": "1", "exp": 9999999999}
Шаг 2: Кодирует в Base64: "eyJzdWIiOiIxIi..."
Шаг 3: ??? --- нужно создать подпись!

Для подписи нужен SECRET_KEY, который есть ТОЛЬКО на сервере.
Без SECRET_KEY хакер не может создать правильную подпись.

Если хакер подставит любую случайную подпись:
- Сервер вычислит правильную подпись из header + payload + SECRET_KEY
- Сравнит с подписью из токена
- Они НЕ совпадут --> 401 Unauthorized

Единственный способ подделать токен --- узнать SECRET_KEY.
Вот почему SECRET_KEY должен быть длинным, случайным и СЕКРЕТНЫМ.
```

---

## Пошаговый разбор: создание JWT

Давайте создадим JWT-токен **вручную** --- шаг за шагом --- чтобы полностью
понять механизм.

```python
import base64
import json
import hmac
import hashlib

# ============================================================
# Шаг 0: Готовим данные
# ============================================================
SECRET_KEY = "my-super-secret-key"

header = {"alg": "HS256", "typ": "JWT"}
payload = {"sub": "42", "exp": 1709123456, "type": "access"}


# ============================================================
# Шаг 1: Кодируем header в Base64URL
# ============================================================
header_json = json.dumps(header, separators=(",", ":")).encode()
# b'{"alg":"HS256","typ":"JWT"}'

header_b64 = base64.urlsafe_b64encode(header_json).rstrip(b"=").decode()
# "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9"

print(f"Header (Base64URL): {header_b64}")


# ============================================================
# Шаг 2: Кодируем payload в Base64URL
# ============================================================
payload_json = json.dumps(payload, separators=(",", ":")).encode()
# b'{"sub":"42","exp":1709123456,"type":"access"}'

payload_b64 = base64.urlsafe_b64encode(payload_json).rstrip(b"=").decode()
# "eyJzdWIiOiI0MiIsImV4cCI6MTcwOTEyMzQ1NiwidHlwZSI6ImFjY2VzcyJ9"

print(f"Payload (Base64URL): {payload_b64}")


# ============================================================
# Шаг 3: Создаём строку для подписи
# ============================================================
signing_input = f"{header_b64}.{payload_b64}"
# "eyJhbGci...JWT9.eyJzdWIi...Y2VzcyJ9"

print(f"Signing input: {signing_input}")


# ============================================================
# Шаг 4: Вычисляем подпись (HMAC-SHA256)
# ============================================================
signature_bytes = hmac.new(
    SECRET_KEY.encode(),       # Секретный ключ
    signing_input.encode(),    # Данные для подписи
    hashlib.sha256             # Алгоритм хеширования
).digest()

signature_b64 = base64.urlsafe_b64encode(signature_bytes).rstrip(b"=").decode()
print(f"Signature (Base64URL): {signature_b64}")


# ============================================================
# Шаг 5: Собираем JWT-токен
# ============================================================
jwt_token = f"{header_b64}.{payload_b64}.{signature_b64}"
print(f"\nГотовый JWT-токен:\n{jwt_token}")

# Результат:
# eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
# eyJzdWIiOiI0MiIsImV4cCI6MTcwOTEyMzQ1NiwidHlwZSI6ImFjY2VzcyJ9.
# <подпись>
```

---

## Пошаговый разбор: проверка JWT

Когда сервер получает JWT-токен, он выполняет проверку:

```python
import base64
import json
import hmac
import hashlib
from datetime import datetime

SECRET_KEY = "my-super-secret-key"


def verify_jwt(token: str) -> dict | None:
    """
    Проверяет JWT-токен и возвращает payload.
    Возвращает None, если токен невалиден.
    """

    # ========================================================
    # Шаг 1: Разделяем токен на три части
    # ========================================================
    parts = token.split(".")
    if len(parts) != 3:
        print("Ошибка: токен должен состоять из 3 частей")
        return None

    header_b64, payload_b64, signature_b64 = parts


    # ========================================================
    # Шаг 2: Проверяем подпись
    # ========================================================

    # Вычисляем ОЖИДАЕМУЮ подпись
    signing_input = f"{header_b64}.{payload_b64}"
    expected_signature = hmac.new(
        SECRET_KEY.encode(),
        signing_input.encode(),
        hashlib.sha256
    ).digest()
    expected_signature_b64 = base64.urlsafe_b64encode(
        expected_signature
    ).rstrip(b"=").decode()

    # Сравниваем с подписью из токена
    if not hmac.compare_digest(expected_signature_b64, signature_b64):
        print("Ошибка: подпись не совпадает! Токен подделан или повреждён.")
        return None

    print("Подпись верна!")


    # ========================================================
    # Шаг 3: Декодируем payload
    # ========================================================
    payload_json = base64.urlsafe_b64decode(payload_b64 + "==")
    payload = json.loads(payload_json)


    # ========================================================
    # Шаг 4: Проверяем срок жизни (exp)
    # ========================================================
    if "exp" in payload:
        exp_timestamp = payload["exp"]
        now_timestamp = datetime.utcnow().timestamp()

        if now_timestamp > exp_timestamp:
            print("Ошибка: токен истёк!")
            return None

        print(f"Токен действителен до: {datetime.fromtimestamp(exp_timestamp)}")


    # ========================================================
    # Шаг 5: Возвращаем данные из payload
    # ========================================================
    print(f"Payload: {payload}")
    return payload
```

```
Алгоритм проверки JWT (визуально):

Получен токен: "xxxxx.yyyyy.zzzzz"
                  |       |       |
                  v       v       v
               header  payload  signature
                  |       |       |
                  +---+---+       |
                      |           |
                      v           |
         HMAC-SHA256(header.payload, SECRET_KEY)
                      |           |
                      v           v
               expected_sig    actual_sig
                      |           |
                      +-----+-----+
                            |
                            v
                     Совпадают?
                    /           \
                  ДА             НЕТ
                  |               |
                  v               v
          Декодируем         401 Unauthorized
          payload            (подделка!)
                  |
                  v
          Проверяем exp
         /              \
    Не истёк          Истёк
        |               |
        v               v
   Возвращаем      401 Unauthorized
   user данные     (токен протух)
```

---

## Декодирование JWT: jwt.io

Есть замечательный сайт **jwt.io**, где можно визуально разобрать любой JWT-токен:

```
Шаг 1: Откройте https://jwt.io
Шаг 2: Вставьте JWT-токен в поле "Encoded"
Шаг 3: Справа увидите декодированные header и payload
Шаг 4: Внизу введите secret key для проверки подписи

Это отличный инструмент для отладки! Но помните:
НИКОГДА не вставляйте production-токены на сторонние сайты.
Для отладки используйте только тестовые токены.
```

---

## Время жизни токена (exp) --- почему это важно

### Без exp --- бессмертный токен

Если не указать `exp`, токен будет действовать **вечно**. Это опасно:

```
Сценарий: токен без срока жизни

1. Пользователь логинится, получает токен
2. Через год меняет пароль
3. Старый токен ВСЁ ЕЩЁ РАБОТАЕТ!
4. Если хакер перехватил токен --- у него вечный доступ

Вывод: ВСЕГДА устанавливайте exp!
```

### С exp --- токен "протухает"

```
Время: 10:00   Пользователь логинится
                Получает токен с exp = 10:15 (+15 минут)

Время: 10:05   Запрос с токеном --> OK (токен жив)
Время: 10:10   Запрос с токеном --> OK (токен жив)
Время: 10:14   Запрос с токеном --> OK (ещё успел!)
Время: 10:16   Запрос с токеном --> 401 Unauthorized (истёк!)

Даже если хакер перехватил токен в 10:05,
он сможет использовать его максимум 10 минут.
```

### exp --- это Unix timestamp

```python
from datetime import datetime, timedelta

# Unix timestamp --- количество секунд с 1 января 1970 года
now = datetime.utcnow()
print(now.timestamp())  # 1709122556.123456

# Через 15 минут
expire = now + timedelta(minutes=15)
print(expire.timestamp())  # 1709123456.123456

# В payload JWT:
payload = {
    "sub": "42",
    "exp": int(expire.timestamp()),  # 1709123456
    "iat": int(now.timestamp()),     # 1709122556
}
```

---

## Преимущества и недостатки JWT

### Преимущества

```
1. STATELESS (без состояния)
   Сервер не хранит сессии. Любой из N серверов может
   проверить токен. Отлично для горизонтального масштабирования.

   +----------+   +----------+   +----------+
   | Сервер 1 |   | Сервер 2 |   | Сервер 3 |
   | SECRET:X |   | SECRET:X |   | SECRET:X |
   +----------+   +----------+   +----------+
        |              |              |
   Все могут проверить JWT (одинаковый SECRET)

2. САМОДОСТАТОЧНЫЙ (self-contained)
   Токен содержит все данные. Не нужен запрос в БД
   для каждой проверки. Быстро!

3. КРОСС-ДОМЕННЫЙ
   Один JWT работает для разных сервисов.
   API-сервер, файловый сервер, WebSocket-сервер ---
   все могут проверить один и тот же токен.

4. УНИВЕРСАЛЬНЫЙ
   Работает одинаково для:
   - Веб-браузера
   - Мобильного приложения
   - Другого сервера (machine-to-machine)
   - IoT-устройства
```

### Недостатки

```
1. НЕЛЬЗЯ ОТОЗВАТЬ
   Если токен выпущен --- он действителен до exp.
   Даже если пользователь сменил пароль или был заблокирован.
   (Решение: короткоживущие access-токены + refresh-токены)

2. РАЗМЕР
   JWT (~500-1000 байт) больше, чем session ID (~32 байта).
   Для каждого HTTP-запроса это дополнительные данные.
   (На практике это обычно не проблема)

3. УТЕЧКА SECRET_KEY
   Если секретный ключ скомпрометирован --- ВСЕ токены
   можно подделать. Нужно срочно менять ключ.
   (Решение: хранить ключ в переменных окружения, не в коде)

4. PAYLOAD НЕ ЗАШИФРОВАН
   Данные в payload видны всем. Нельзя хранить секреты.
   (Решение: хранить в payload минимум --- только user_id)
```

---

## python-jose: работа с JWT в Python

**python-jose** --- это Python-библиотека для создания и проверки JWT-токенов.
Это рекомендуемая библиотека для FastAPI-приложений.

### Установка

```bash
pip install python-jose[cryptography]
# Или через requirements.txt:
# python-jose==3.3.0
```

### Создание токена

```python
from datetime import datetime, timedelta
from jose import jwt

# Секретный ключ (в реальности --- из переменных окружения!)
SECRET_KEY = "your-super-secret-key-change-in-production"
ALGORITHM = "HS256"

# Данные для токена
payload = {
    "sub": "42",                                           # ID пользователя
    "exp": datetime.utcnow() + timedelta(minutes=15),     # Истекает через 15 мин
    "iat": datetime.utcnow(),                              # Время создания
    "type": "access",                                      # Тип токена
}

# Создаём токен --- одна строка!
token = jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)

print(token)
# "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI0Mi..."
```

### Проверка (декодирование) токена

```python
from jose import jwt, JWTError

SECRET_KEY = "your-super-secret-key-change-in-production"
ALGORITHM = "HS256"

token = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI0Mi..."

try:
    # Декодируем и проверяем токен
    # jwt.decode автоматически:
    #   1. Проверяет подпись (используя SECRET_KEY)
    #   2. Проверяет exp (если есть) --- не истёк ли
    #   3. Проверяет nbf (если есть) --- не рано ли
    payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])

    print(payload)
    # {"sub": "42", "exp": 1709123456, "type": "access"}

    user_id = int(payload["sub"])
    print(f"User ID: {user_id}")  # 42

except JWTError as e:
    # Сюда попадаем, если:
    #   - Подпись невалидна (токен подделан)
    #   - Токен истёк (exp прошёл)
    #   - Формат токена неправильный
    print(f"Ошибка JWT: {e}")
```

### Обратите внимание на `algorithms=[ALGORITHM]`

```python
# ПРАВИЛЬНО --- передаём список допустимых алгоритмов
payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])

# ОПАСНО --- без указания алгоритмов (не делайте так!)
# Некоторые библиотеки допускают атаку "algorithm confusion",
# когда хакер меняет алгоритм в header на "none"
```

---

## Пример из IsterApp: создание и верификация токенов

Вот реальный код из проекта IsterApp.

### Конфигурация

```python
# backend/app/config.py

class Settings(BaseSettings):
    # Секретный ключ --- должен быть изменён в production!
    # В production берётся из переменной окружения SECRET_KEY
    secret_key: str = "your-super-secret-key-change-in-production"

    # Алгоритм подписи
    algorithm: str = "HS256"

    # Время жизни токенов
    access_token_expire_minutes: int = 15   # Access: 15 минут
    refresh_token_expire_days: int = 7      # Refresh: 7 дней
```

### Сервис аутентификации --- создание токенов

```python
# backend/app/services/auth.py

from datetime import datetime, timedelta
from jose import jwt, JWTError
from app.config import settings


class AuthService:
    """Сервис аутентификации."""

    def create_access_token(self, user_id: int) -> str:
        """
        Создаёт access-токен (JWT) для пользователя.

        Этот токен:
        - Живёт 15 минут
        - Содержит user_id в поле "sub"
        - Содержит тип "access" (чтобы отличать от refresh)
        - Подписан секретным ключом сервера
        """
        # Когда токен истечёт
        expire = datetime.utcnow() + timedelta(
            minutes=settings.access_token_expire_minutes  # 15 минут
        )

        # Данные токена (payload)
        to_encode = {
            "sub": str(user_id),   # ID пользователя (всегда строка в JWT)
            "exp": expire,         # Время истечения
            "type": "access",      # Тип токена
        }

        # Создаём JWT --- header + payload + signature
        return jwt.encode(
            to_encode,             # Payload
            settings.secret_key,   # Секретный ключ для подписи
            algorithm=settings.algorithm,  # HS256
        )

    def create_refresh_token(self, user_id: int) -> str:
        """
        Создаёт refresh-токен (JWT) для пользователя.

        Этот токен:
        - Живёт 7 дней
        - Используется ТОЛЬКО для получения нового access-токена
        - НЕ используется для доступа к API
        """
        expire = datetime.utcnow() + timedelta(
            days=settings.refresh_token_expire_days  # 7 дней
        )

        to_encode = {
            "sub": str(user_id),
            "exp": expire,
            "type": "refresh",     # Тип: refresh (не access!)
        }

        return jwt.encode(to_encode, settings.secret_key, algorithm=settings.algorithm)

    def create_tokens(self, user_id: int) -> Token:
        """Создаёт пару токенов: access + refresh."""
        return Token(
            access_token=self.create_access_token(user_id),
            refresh_token=self.create_refresh_token(user_id),
        )
```

### Сервис аутентификации --- проверка токенов

```python
# backend/app/services/auth.py (продолжение)

    def decode_token(self, token: str) -> dict | None:
        """
        Декодирует и проверяет JWT-токен.

        Что проверяется автоматически (библиотекой python-jose):
        1. Подпись --- токен подписан нашим SECRET_KEY?
        2. Срок жизни --- поле exp не прошло?
        3. Формат --- это валидный JWT?

        Returns:
            Словарь с данными из payload, или None если токен невалиден.
        """
        try:
            payload = jwt.decode(
                token,                              # JWT-токен
                settings.secret_key,                # Наш секретный ключ
                algorithms=[settings.algorithm],    # ["HS256"]
            )
            return payload

        except JWTError:
            # Любая ошибка JWT: невалидная подпись, истёк, неправильный формат
            return None
```

### Как это используется в endpoint-е логина

```python
# backend/app/routers/auth.py

@router.post("/login", response_model=Token)
async def login(data: UserCreate, db: AsyncSession = Depends(get_db)) -> Token:
    """
    Полный процесс логина:

    1. Получаем email и пароль от клиента
    2. Ищем пользователя по email в БД
    3. Проверяем пароль (bcrypt.verify)
    4. Если всё OK --- создаём JWT-токены
    5. Возвращаем токены клиенту
    """
    auth_service = AuthService(db)

    # Шаг 2-3: authenticate проверяет email + пароль
    user = await auth_service.authenticate(data.email, data.password)
    if not user:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid credentials",
        )

    # Шаг 4-5: создаём и возвращаем токены
    return auth_service.create_tokens(user.id)

    # Ответ клиенту:
    # {
    #   "access_token": "eyJhbGciOiJIUzI1NiIs...",
    #   "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
    #   "token_type": "bearer"
    # }
```

---

## Частые ошибки

### 1. Хранить секреты в payload

```python
# ОПАСНО! Payload может прочитать ЛЮБОЙ!
payload = {
    "sub": "42",
    "email": "ivan@mail.ru",
    "password": "qwerty123",       # НИКОГДА!
    "credit_card": "4111111111",   # НИКОГДА!
    "secret_data": "..."           # НИКОГДА!
}

# ПРАВИЛЬНО --- минимум данных
payload = {
    "sub": "42",     # Только ID пользователя
    "exp": 123456,   # Срок жизни
    "type": "access" # Тип токена
}
# Всё остальное при необходимости запрашиваем из БД по user_id
```

### 2. Хардкодить SECRET_KEY в коде

```python
# ПЛОХО --- ключ виден в исходном коде и в git-истории!
SECRET_KEY = "my-super-secret-key"

# ПРАВИЛЬНО --- из переменных окружения
import os
SECRET_KEY = os.environ.get("SECRET_KEY")

# Или через pydantic-settings (как в IsterApp):
class Settings(BaseSettings):
    secret_key: str = "default-for-dev-only"
    class Config:
        env_file = ".env"  # В .env файле: SECRET_KEY=random-very-long-string
```

### 3. Не проверять тип токена

```python
# ПЛОХО --- принимаем любой токен
payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
user_id = payload["sub"]

# ОПАСНОСТЬ: refresh-токен будет принят как access-токен!
# Хакер может использовать долгоживущий refresh-токен для доступа к API.

# ПРАВИЛЬНО --- проверяем тип
payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
if payload.get("type") != "access":
    raise HTTPException(status_code=401, detail="Invalid token type")
user_id = payload["sub"]
```

### 4. Не устанавливать exp

```python
# ПЛОХО --- токен живёт вечно!
payload = {"sub": "42"}
token = jwt.encode(payload, SECRET_KEY, algorithm="HS256")

# ПРАВИЛЬНО --- всегда устанавливайте exp
payload = {
    "sub": "42",
    "exp": datetime.utcnow() + timedelta(minutes=15),
}
token = jwt.encode(payload, SECRET_KEY, algorithm="HS256")
```

### 5. Использовать слабый SECRET_KEY

```python
# ПЛОХО --- слишком простой ключ (можно подобрать)
SECRET_KEY = "secret"
SECRET_KEY = "12345"
SECRET_KEY = "password"

# ПРАВИЛЬНО --- длинный случайный ключ
# Генерация: python -c "import secrets; print(secrets.token_hex(32))"
SECRET_KEY = "a3f8b2c1d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0"
```

### 6. Путать кодирование и шифрование

```
Base64 --- это КОДИРОВАНИЕ (encoding)
   Может декодировать ЛЮБОЙ
   НЕ является защитой данных
   JWT payload: base64url-ЗАКОДИРОВАН

AES --- это ШИФРОВАНИЕ (encryption)
   Декодировать может только тот, у кого есть ключ
   Является защитой данных
   JWT payload: НЕ зашифрован!

JWT подпись ЗАЩИЩАЕТ ОТ ИЗМЕНЕНИЯ (integrity)
JWT подпись НЕ ЗАЩИЩАЕТ ОТ ЧТЕНИЯ (confidentiality)
```

---

## Практика

### Задание 1: Разберите JWT вручную

Дан JWT-токен:
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMCIsImV4cCI6MTkwMDAwMDAwMCwidHlwZSI6ImFjY2VzcyJ9.XXXXX
```

Декодируйте header и payload вручную (с помощью Python или jwt.io) и ответьте:
1. Какой алгоритм подписи?
2. Какой ID пользователя?
3. Когда истекает токен (переведите Unix timestamp в дату)?
4. Какой тип токена?

<details>
<summary>Ответ</summary>

```python
import base64, json

# Header
h = base64.urlsafe_b64decode("eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9==")
print(json.loads(h))
# {"alg": "HS256", "typ": "JWT"}

# Payload
p = base64.urlsafe_b64decode("eyJzdWIiOiIxMCIsImV4cCI6MTkwMDAwMDAwMCwidHlwZSI6ImFjY2VzcyJ9==")
print(json.loads(p))
# {"sub": "10", "exp": 1900000000, "type": "access"}

from datetime import datetime
print(datetime.fromtimestamp(1900000000))
# 2030-03-17 (примерно)
```

1. **HS256** (HMAC + SHA-256)
2. **10** (поле "sub")
3. Примерно **17 марта 2030 года** (Unix timestamp 1900000000)
4. **access** (поле "type")

</details>

### Задание 2: Что произойдёт?

Ответьте, что произойдёт в каждом случае:

1. Клиент изменил один символ в payload JWT-токена и отправил на сервер
2. Токен с `exp: 1609459200` (1 января 2021) отправлен на сервер сегодня
3. Секретный ключ на сервере изменили, а клиент отправляет старый токен
4. Клиент отправляет refresh-токен вместо access-токена для доступа к API

<details>
<summary>Ответ</summary>

1. **401 Unauthorized** --- подпись не совпадёт. Сервер пересчитает подпись
   из (header + изменённый payload + SECRET_KEY) и получит другую подпись.
2. **401 Unauthorized** --- токен истёк. python-jose автоматически проверяет exp.
3. **401 Unauthorized** --- подпись не совпадёт. Старый токен подписан старым ключом,
   а сервер проверяет новым ключом. ВСЕ старые токены станут невалидными.
4. **401 Unauthorized** (если проверяется тип) --- в IsterApp `get_current_user`
   проверяет `payload.get("type") != "access"` и отклоняет refresh-токены.

</details>

### Задание 3: Напишите код

Напишите функцию, которая создаёт JWT-токен с указанным user_id и временем жизни,
и функцию, которая проверяет токен и возвращает user_id или выбрасывает исключение.

<details>
<summary>Решение</summary>

```python
from datetime import datetime, timedelta
from jose import jwt, JWTError

SECRET_KEY = "test-secret-key-for-learning"
ALGORITHM = "HS256"


def create_token(user_id: int, expires_minutes: int = 15) -> str:
    """Создаёт JWT-токен."""
    payload = {
        "sub": str(user_id),
        "exp": datetime.utcnow() + timedelta(minutes=expires_minutes),
        "iat": datetime.utcnow(),
        "type": "access",
    }
    return jwt.encode(payload, SECRET_KEY, algorithm=ALGORITHM)


def get_user_id_from_token(token: str) -> int:
    """
    Проверяет токен и возвращает user_id.
    Выбрасывает ValueError, если токен невалиден.
    """
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])

        if payload.get("type") != "access":
            raise ValueError("Неправильный тип токена")

        user_id = int(payload["sub"])
        return user_id

    except JWTError as e:
        raise ValueError(f"Невалидный токен: {e}")


# Тестируем
token = create_token(user_id=42, expires_minutes=15)
print(f"Токен: {token[:50]}...")

user_id = get_user_id_from_token(token)
print(f"User ID: {user_id}")  # 42

# Пробуем испорченный токен
try:
    get_user_id_from_token(token + "tampered")
except ValueError as e:
    print(f"Ожидаемая ошибка: {e}")
```

</details>

---

## Ключевые выводы

```
+-------------------------------------------------------------+
|                     ЗАПОМНИТЕ                                 |
+-------------------------------------------------------------+
|                                                             |
|  1. JWT = Header.Payload.Signature (три части, две точки)   |
|                                                             |
|  2. Header --- алгоритм, Payload --- данные, Signature ---   |
|     защита от подделки                                      |
|                                                             |
|  3. Payload ЗАКОДИРОВАН (Base64), но НЕ ЗАШИФРОВАН!          |
|     Не кладите туда секреты!                                |
|                                                             |
|  4. Подпись = HMAC(header + payload, SECRET_KEY)             |
|     Без SECRET_KEY подделать невозможно                     |
|                                                             |
|  5. ВСЕГДА устанавливайте exp (время жизни)                 |
|                                                             |
|  6. SECRET_KEY --- длинный, случайный, из переменных         |
|     окружения, НИКОГДА не в коде                            |
|                                                             |
|  7. python-jose: jwt.encode() и jwt.decode() ---             |
|     всё, что нужно для работы с JWT                         |
|                                                             |
+-------------------------------------------------------------+
```

---

## Что дальше

Мы разобрали, как устроен JWT-токен. Но один токен на 15 минут --- неудобно.
Пользователь не хочет логиниться каждые 15 минут! Как решить эту проблему?

- **[04-access-refresh-tokens.md](04-access-refresh-tokens.md)** --- Access и Refresh
  токены: два токена вместо одного. Как дать пользователю удобство без потери
  безопасности.

---

*Предыдущая тема: [Хеширование паролей](02-password-hashing.md)*
*Следующая тема: [Access и Refresh токены](04-access-refresh-tokens.md)*
