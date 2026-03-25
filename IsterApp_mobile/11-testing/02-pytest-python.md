# pytest -- тестирование Python backend

## Что вы узнаете

- Как установить pytest и запустить первые тесты
- Как организовать тесты в проекте: структура директорий, conftest.py
- Что такое fixtures и зачем они нужны (scope, yield, conftest)
- Параметризация тестов: один тест -- десять сценариев
- Как тестировать исключения и пограничные случаи
- Маркеры: skip, xfail, slow -- управление запуском тестов
- Тестирование FastAPI: TestClient, подмена зависимостей, тестовая БД
- Мокирование: Mock, MagicMock, patch, AsyncMock
- Реальные примеры из IsterApp: тесты регистрации, авторизации, лекарств
- Измерение покрытия кода с pytest-cov

---

## Простыми словами

### Аналогия: чек-лист пилота перед взлётом

Перед каждым полётом пилот обязан пройти чек-лист. Не важно, летает он
20 лет или это первый рейс -- чек-лист обязателен. Каждый пункт проверяется:

```
  +-------------------------------------------------+
  |           ЧЕК-ЛИСТ ПЕРЕД ВЗЛЁТОМ               |
  +-------------------------------------------------+
  | [x] Топливо .............. достаточно           |
  | [x] Двигатели ............ запущены             |
  | [x] Закрылки ............. в положении взлёта   |
  | [x] Приборы .............. работают             |
  | [x] Связь с диспетчером .. установлена          |
  | [x] Пассажиры ............ пристёгнуты          |
  +-------------------------------------------------+
  Результат: ВСЕ ПРОВЕРКИ ПРОЙДЕНЫ -- разрешён взлёт
```

pytest -- это ваш "чек-лист перед взлётом" для кода. Каждый тест --
один пункт проверки. Запускаете `pytest` -- и видите:

```
  tests/test_auth.py ........... PASSED
  tests/test_medications.py .... PASSED
  tests/test_schedules.py ...... PASSED

  Результат: ALL PASSED -- можно деплоить
```

Как пилот не полетит без чек-листа, так и код не должен уходить
в продакшен без пройденных тестов.

---

## Установка и первый запуск

### Установка

```bash
# Установка pytest и полезных плагинов
pip install pytest              # Основной фреймворк
pip install pytest-asyncio      # Для async/await тестов (FastAPI)
pip install pytest-cov          # Измерение покрытия кода
pip install pytest-mock         # Удобное мокирование
pip install httpx               # HTTP-клиент для тестов FastAPI
```

В IsterApp зависимости уже прописаны в `requirements.txt`:

```
# backend/requirements.txt (секция dev)
pytest==8.3.4
pytest-asyncio==0.24.0
pytest-cov==6.0.0
pytest-mock==3.14.0
httpx==0.28.1
```

### Первый тест

Создадим простейший тест, чтобы убедиться, что всё работает:

```python
# backend/tests/test_sanity.py

def test_one_plus_one():
    """Самый простой тест -- проверяем, что 1 + 1 = 2."""
    assert 1 + 1 == 2

def test_string_upper():
    """Строка переводится в верхний регистр."""
    assert "витамин d".upper() == "ВИТАМИН D"

def test_list_contains():
    """Список содержит элемент."""
    medications = ["Витамин D", "Омега-3", "Магний"]
    assert "Омега-3" in medications
```

### Запуск

```bash
# Запуск всех тестов
cd backend && pytest

# Подробный вывод (-v = verbose)
pytest -v

# Запуск конкретного файла
pytest tests/test_sanity.py

# Запуск конкретного теста по имени (-k = keyword)
pytest -k "test_one_plus_one"

# Запуск с показом print() выводов (-s)
pytest -s

# Остановиться при первой ошибке (-x)
pytest -x

# Показать последние N упавших тестов (--lf = last failed)
pytest --lf
```

### Что увидим

```
  $ pytest -v

  tests/test_sanity.py::test_one_plus_one PASSED
  tests/test_sanity.py::test_string_upper PASSED
  tests/test_sanity.py::test_list_contains PASSED

  ===================== 3 passed in 0.02s =====================
```

Каждая точка или `PASSED` -- один пройденный тест. Если тест падает:

```
  tests/test_sanity.py::test_one_plus_one FAILED

  >   assert 1 + 1 == 3
  E   assert 2 == 3

  FAILED tests/test_sanity.py::test_one_plus_one - assert 2 == 3
  ===================== 1 failed in 0.02s =====================
```

pytest показывает **точную строку** и **точные значения** -- это очень
удобно для поиска ошибок.

---

## Правила именования

pytest обнаруживает тесты автоматически по соглашению:

```
  +-----------------------+-------------------------------------------+
  | Что                   | Правило                                   |
  +-----------------------+-------------------------------------------+
  | Файл теста            | Начинается с test_ (test_auth.py)         |
  | Функция теста         | Начинается с test_ (test_login_success)   |
  | Класс тестов          | Начинается с Test  (TestAuthService)      |
  | Директория тестов     | tests/ (по конвенции)                     |
  +-----------------------+-------------------------------------------+
```

```python
# ХОРОШИЕ имена -- описывают, ЧТО проверяют
def test_register_with_valid_email_returns_201(): ...
def test_register_with_duplicate_email_returns_400(): ...
def test_login_with_wrong_password_returns_401(): ...
def test_get_medications_requires_auth(): ...

# ПЛОХИЕ имена -- непонятно, что проверяют
def test_1(): ...
def test_register(): ...    # Что именно проверяем?
def test_it_works(): ...    # Что "it"? Что значит "works"?
```

---

## Структура тестов в проекте

### Организация файлов

```
  backend/
  +-- app/
  |   +-- services/
  |   |   +-- auth.py
  |   |   +-- medication.py
  |   +-- routers/
  |   |   +-- auth.py
  |   |   +-- medications.py
  |   +-- schemas/
  |   +-- models/
  +-- tests/                      <-- Все тесты здесь
  |   +-- __init__.py
  |   +-- conftest.py             <-- Общие fixtures
  |   +-- unit/                   <-- Юнит-тесты
  |   |   +-- __init__.py
  |   |   +-- test_auth_service.py
  |   |   +-- test_medication_service.py
  |   |   +-- test_validators.py
  |   +-- integration/            <-- Интеграционные тесты
  |   |   +-- __init__.py
  |   |   +-- conftest.py         <-- Fixtures для интеграционных тестов
  |   |   +-- test_auth_api.py
  |   |   +-- test_medications_api.py
  |   +-- e2e/                    <-- E2E тесты
  |       +-- __init__.py
  |       +-- test_full_scenario.py
  +-- pytest.ini                  <-- Конфигурация pytest
```

### Конфигурация pytest

```ini
# backend/pytest.ini
[pytest]
testpaths = tests
asyncio_mode = auto
markers =
    slow: marks tests as slow (deselect with '-m "not slow"')
    integration: marks tests as integration tests
```

Или через `pyproject.toml`:

```toml
# backend/pyproject.toml
[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"
markers = [
    "slow: marks tests as slow",
    "integration: marks tests as integration tests",
]
```

---

## Fixtures -- подготовка данных для тестов

Fixtures -- это фундамент pytest. Они подготавливают данные и окружение
для тестов.

### Зачем нужны fixtures

Без fixtures код дублируется:

```python
# БЕЗ fixtures -- много повторов
def test_get_medications():
    user = create_test_user()      # Повтор!
    token = create_test_token()    # Повтор!
    # ... тест ...

def test_create_medication():
    user = create_test_user()      # Тот же код!
    token = create_test_token()    # Тот же код!
    # ... тест ...
```

С fixtures -- чисто и понятно:

```python
# С fixtures -- DRY (Don't Repeat Yourself)
def test_get_medications(auth_headers):
    # auth_headers -- это fixture, подготовленный автоматически
    response = client.get("/medications", headers=auth_headers)
    assert response.status_code == 200

def test_create_medication(auth_headers):
    # Тот же fixture, pytest создаст его автоматически
    response = client.post("/medications", json={...}, headers=auth_headers)
    assert response.status_code == 201
```

### Базовый синтаксис

```python
import pytest

@pytest.fixture
def sample_medication_data():
    """Fixture: данные для создания лекарства."""
    return {
        "name": "Витамин D",
        "type": "vitamin",
        "dosage": "1000 МЕ",
        "notes": "Принимать утром после еды",
    }

def test_create_medication(sample_medication_data):
    """Тест использует fixture как аргумент."""
    # sample_medication_data = {"name": "Витамин D", ...}
    assert sample_medication_data["name"] == "Витамин D"
    assert sample_medication_data["type"] == "vitamin"
```

Обратите внимание: fixture -- это просто **имя параметра** в функции теста.
pytest видит это имя, находит fixture с таким именем и вызывает его.

### Scope: область действия fixture

```python
# scope="function" (по умолчанию) -- создаётся заново для КАЖДОГО теста
@pytest.fixture(scope="function")
def test_user():
    return create_user(email="test@example.com")

# scope="module" -- создаётся ОДИН РАЗ на файл с тестами
@pytest.fixture(scope="module")
def db_connection():
    conn = create_connection()
    return conn

# scope="session" -- создаётся ОДИН РАЗ на весь запуск pytest
@pytest.fixture(scope="session")
def database_engine():
    engine = create_async_engine(TEST_DATABASE_URL)
    return engine
```

```
  Scope      | Когда создаётся      | Когда уничтожается
  -----------|----------------------|---------------------
  function   | Перед каждым тестом   | После каждого теста
  class      | Перед каждым классом  | После каждого класса
  module     | Перед каждым файлом   | После каждого файла
  session    | Один раз при запуске  | После всех тестов
```

### Yield fixtures: setup + teardown

Часто нужно не только создать что-то ДО теста, но и очистить ПОСЛЕ:

```python
@pytest.fixture
def test_user(db_session):
    """
    Setup: создаём пользователя.
    Teardown: удаляем после теста.
    """
    # ===== SETUP (до теста) =====
    user = User(email="test@example.com", password_hash="hashed")
    db_session.add(user)
    db_session.commit()

    yield user  # <-- Тест выполняется ЗДЕСЬ

    # ===== TEARDOWN (после теста) =====
    db_session.delete(user)
    db_session.commit()
```

Визуально:

```
  1. pytest вызывает fixture
  2. Выполняется код ДО yield (setup)
  3. yield возвращает значение тесту
  4. Тест выполняется с полученным значением
  5. После теста выполняется код ПОСЛЕ yield (teardown)

  +------------------+
  |  SETUP           |  <-- Создаём пользователя
  |  user = User()   |
  +--------+---------+
           |
           | yield user
           v
  +------------------+
  |  ТЕСТ            |  <-- Тест использует user
  |  assert user...  |
  +--------+---------+
           |
           v
  +------------------+
  |  TEARDOWN        |  <-- Удаляем пользователя
  |  db.delete(user) |
  +------------------+
```

### conftest.py -- общие fixtures

`conftest.py` -- специальный файл, который pytest загружает автоматически.
Fixtures из conftest.py доступны всем тестам в той же директории и ниже.

```python
# backend/tests/conftest.py
# Fixtures здесь доступны ВСЕМ тестам

import pytest
from app.services.auth import AuthService


@pytest.fixture
def auth_service():
    """AuthService без реальной БД (для юнит-тестов)."""
    return AuthService(db=None)


@pytest.fixture
def valid_user_data():
    """Валидные данные для регистрации."""
    return {
        "email": "test@isterapp.com",
        "password": "strong_password_123",
    }


@pytest.fixture
def sample_medications():
    """Список тестовых лекарств."""
    return [
        {"name": "Витамин D", "type": "vitamin", "dosage": "1000 МЕ"},
        {"name": "Омега-3", "type": "supplement", "dosage": "500 мг"},
        {"name": "Магний B6", "type": "supplement", "dosage": "1 таблетка"},
    ]
```

```python
# backend/tests/integration/conftest.py
# Fixtures здесь доступны только интеграционным тестам

import pytest
from httpx import AsyncClient, ASGITransport
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker, AsyncSession

from app.main import app
from app.database import Base, get_db


TEST_DATABASE_URL = "sqlite+aiosqlite:///./test.db"


@pytest.fixture(scope="session")
def test_engine():
    """Тестовый движок БД (SQLite in-memory)."""
    engine = create_async_engine(
        "sqlite+aiosqlite://",  # In-memory SQLite
        echo=False,
    )
    return engine


@pytest.fixture(autouse=True)
async def setup_database(test_engine):
    """Создаём таблицы перед тестами, удаляем после."""
    async with test_engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield
    async with test_engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)


@pytest.fixture
async def db_session(test_engine):
    """Тестовая сессия БД."""
    session_maker = async_sessionmaker(test_engine, class_=AsyncSession)
    async with session_maker() as session:
        yield session


@pytest.fixture
async def async_client(db_session):
    """HTTP-клиент для тестирования API."""
    async def override_get_db():
        yield db_session

    app.dependency_overrides[get_db] = override_get_db

    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as client:
        yield client

    app.dependency_overrides.clear()
```

---

## Параметризация: один тест -- много случаев

Вместо того чтобы писать 5 одинаковых тестов с разными данными,
используйте `@pytest.mark.parametrize`:

```python
import pytest

@pytest.mark.parametrize("email,is_valid", [
    ("user@example.com", True),       # Обычный email
    ("admin@isterapp.ru", True),       # Российский домен
    ("test@sub.domain.com", True),     # Поддомен
    ("invalid-email", False),           # Нет @
    ("@no-local-part.com", False),     # Нет имени
    ("spaces in@email.com", False),    # Пробелы
    ("", False),                        # Пустая строка
])
def test_email_validation(email, is_valid):
    """Проверяем валидацию email с разными входными данными."""
    result = validate_email(email)
    assert result == is_valid, f"Email '{email}' должен быть {'валидным' if is_valid else 'невалидным'}"
```

pytest запустит этот тест **7 раз** -- по одному для каждого набора параметров:

```
  test_email_validation[user@example.com-True] PASSED
  test_email_validation[admin@isterapp.ru-True] PASSED
  test_email_validation[test@sub.domain.com-True] PASSED
  test_email_validation[invalid-email-False] PASSED
  test_email_validation[@no-local-part.com-False] PASSED
  test_email_validation[spaces in@email.com-False] PASSED
  test_email_validation[-False] PASSED
```

### Параметризация для IsterApp

```python
@pytest.mark.parametrize("medication_type", [
    "medicine",
    "supplement",
    "vitamin",
])
async def test_create_medication_with_different_types(
    async_client, auth_headers, medication_type
):
    """Проверяем создание лекарства каждого типа."""
    response = await async_client.post(
        "/medications",
        json={
            "name": f"Тест {medication_type}",
            "type": medication_type,
            "dosage": "100 мг",
        },
        headers=auth_headers,
    )
    assert response.status_code == 201
    assert response.json()["type"] == medication_type


@pytest.mark.parametrize("password,expected_status", [
    ("short", 422),                    # Слишком короткий
    ("valid_password_123", 201),       # Нормальный пароль
    ("a" * 200, 201),                 # Длинный, но валидный
])
async def test_register_password_validation(
    async_client, password, expected_status
):
    """Проверяем валидацию пароля при регистрации."""
    response = await async_client.post("/auth/register", json={
        "email": f"test_{password[:5]}@example.com",
        "password": password,
    })
    assert response.status_code == expected_status
```

---

## Тестирование исключений

Используйте `pytest.raises` для проверки, что код выбрасывает
ожидаемое исключение:

```python
import pytest

def test_decode_invalid_token(auth_service):
    """Декодирование невалидного токена возвращает None."""
    result = auth_service.decode_token("invalid.jwt.token")
    assert result is None


def test_medication_name_required():
    """Имя лекарства обязательно -- Pydantic выбросит ошибку."""
    from pydantic import ValidationError
    from app.schemas.medication import MedicationCreate

    with pytest.raises(ValidationError) as exc_info:
        MedicationCreate(name=None, type="vitamin")

    # Можно проверить детали ошибки
    assert "name" in str(exc_info.value)


def test_division_by_zero():
    """Деление на ноль вызывает ZeroDivisionError."""
    with pytest.raises(ZeroDivisionError):
        1 / 0


def test_access_denied_returns_401(async_client):
    """Запрос без токена возвращает 401."""
    response = await async_client.get("/medications")
    assert response.status_code == 401
```

---

## Маркеры: управление запуском тестов

Маркеры позволяют **помечать** тесты и запускать их избирательно:

```python
import pytest

@pytest.mark.slow
def test_full_database_migration():
    """Долгий тест -- помечаем как slow."""
    # Этот тест выполняется 30 секунд
    ...

@pytest.mark.skip(reason="Ждём исправления бага #42")
def test_broken_feature():
    """Пропускаем до исправления бага."""
    ...

@pytest.mark.xfail(reason="Известная проблема, будет исправлена в v2")
def test_known_bug():
    """Ожидаемо падающий тест (не считается ошибкой)."""
    ...

@pytest.mark.integration
async def test_api_endpoint():
    """Маркер для интеграционных тестов."""
    ...
```

Запуск с маркерами:

```bash
# Запустить только быстрые тесты (исключить slow)
pytest -m "not slow"

# Запустить только интеграционные
pytest -m integration

# Запустить всё, кроме интеграционных
pytest -m "not integration"

# Комбинации
pytest -m "not slow and not integration"
```

---

## Тестирование FastAPI

Теперь самое важное -- как тестировать наш FastAPI бэкенд.

### TestClient и AsyncClient

FastAPI использует ASGI, поэтому для async-эндпоинтов нужен `AsyncClient`
из httpx:

```python
# backend/tests/integration/conftest.py

import pytest
from httpx import AsyncClient, ASGITransport
from app.main import app


@pytest.fixture
async def async_client():
    """Асинхронный HTTP-клиент для тестирования API."""
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as client:
        yield client
```

### Подмена зависимостей: dependency_overrides

FastAPI позволяет подменять зависимости в тестах. Это ключевая возможность
для изоляции тестов от реальной БД:

```python
from app.database import get_db
from app.main import app

# Подменяем get_db на тестовую версию
async def override_get_db():
    """Тестовая БД вместо реальной PostgreSQL."""
    async with test_session_maker() as session:
        yield session

app.dependency_overrides[get_db] = override_get_db

# Теперь ВСЕ эндпоинты будут использовать тестовую БД
# вместо реальной PostgreSQL
```

Визуально:

```
  ОБЫЧНЫЙ РЕЖИМ:
  Router --> get_db --> PostgreSQL (реальная)

  ТЕСТОВЫЙ РЕЖИМ:
  Router --> get_db --> SQLite in-memory (тестовая)
                ^
                |
         dependency_overrides подменяет get_db
```

### Тестовая БД: SQLite in-memory

Для интеграционных тестов используем SQLite в памяти -- это быстро
и не требует реальной PostgreSQL:

```python
# backend/tests/integration/conftest.py

import pytest
from sqlalchemy.ext.asyncio import (
    create_async_engine,
    async_sessionmaker,
    AsyncSession,
)
from app.database import Base, get_db
from app.main import app


@pytest.fixture(scope="session")
def test_engine():
    """Создаём движок SQLite in-memory один раз на сессию."""
    return create_async_engine("sqlite+aiosqlite://", echo=False)


@pytest.fixture(autouse=True)
async def create_tables(test_engine):
    """Перед каждым тестом: создаём таблицы. После: удаляем."""
    async with test_engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)
    yield
    async with test_engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)


@pytest.fixture
async def db_session(test_engine):
    """Тестовая сессия БД."""
    maker = async_sessionmaker(test_engine, class_=AsyncSession)
    async with maker() as session:
        yield session


@pytest.fixture
async def async_client(db_session):
    """HTTP-клиент с подменённой зависимостью БД."""
    async def override_get_db():
        yield db_session

    app.dependency_overrides[get_db] = override_get_db
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as client:
        yield client
    app.dependency_overrides.clear()
```

---

## Мокирование: Mock, patch, AsyncMock

### Зачем мокировать

Юнит-тесты должны быть **изолированными**. Если мы тестируем `AuthService`,
нам не нужна реальная БД -- мы подменяем её моком:

```
  РЕАЛЬНОСТЬ:                    В ТЕСТЕ:
  AuthService --> PostgreSQL     AuthService --> Mock (притворяется БД)
                                                 |
                                   Мгновенно возвращает
                                   подготовленный результат
```

### unittest.mock

```python
from unittest.mock import Mock, MagicMock, patch, AsyncMock
import pytest

# Mock -- объект, который притворяется чем угодно
mock_db = Mock()
mock_db.query.return_value = [{"id": 1, "name": "Витамин D"}]

# Вызываем -- получаем подготовленный ответ
result = mock_db.query()
assert result == [{"id": 1, "name": "Витамин D"}]

# Mock запоминает, как его вызывали
mock_db.query.assert_called_once()
```

### AsyncMock для async-кода

Наш FastAPI бэкенд использует async/await, поэтому нужен `AsyncMock`:

```python
from unittest.mock import AsyncMock

# AsyncMock для асинхронных методов
mock_db_session = AsyncMock()
mock_db_session.execute.return_value = Mock(
    scalar_one_or_none=Mock(return_value=fake_user)
)

# Теперь можно использовать с await
result = await mock_db_session.execute(some_query)
```

### patch -- подмена в контексте

`patch` временно подменяет объект на мок:

```python
from unittest.mock import patch, AsyncMock
from app.services.auth import AuthService


async def test_register_hashes_password():
    """Проверяем, что при регистрации пароль хешируется."""

    # Создаём мок для БД
    mock_db = AsyncMock()
    mock_db.add = Mock()
    mock_db.commit = AsyncMock()
    mock_db.refresh = AsyncMock()

    service = AuthService(db=mock_db)

    from app.schemas.user import UserCreate
    data = UserCreate(email="new@example.com", password="plain_password")

    user = await service.register(data)

    # Проверяем, что пароль НЕ хранится в открытом виде
    assert user.password_hash != "plain_password"
    # Проверяем, что db.add был вызван
    mock_db.add.assert_called_once()
    # Проверяем, что db.commit был вызван
    mock_db.commit.assert_awaited_once()
```

### pytest-mock (удобная обёртка)

```python
def test_create_token(mocker):
    """pytest-mock предоставляет fixture 'mocker'."""

    # mocker.patch -- удобнее, чем unittest.mock.patch
    mock_jwt = mocker.patch("app.services.auth.jwt.encode")
    mock_jwt.return_value = "fake_jwt_token"

    service = AuthService(db=None)
    token = service.create_access_token(user_id=42)

    assert token == "fake_jwt_token"
    mock_jwt.assert_called_once()
```

---

## Пример из IsterApp: полные тесты

Теперь соберём всё вместе и напишем реальные тесты для IsterApp.

### Тест 1: Регистрация пользователя (POST /auth/register)

```python
# backend/tests/integration/test_auth_api.py

import pytest
from httpx import AsyncClient


class TestRegistration:
    """Тесты регистрации пользователя."""

    async def test_register_success(self, async_client: AsyncClient):
        """
        Scenario: Успешная регистрация нового пользователя.
        Given: Пользователь с таким email не существует.
        When: Отправляем POST /auth/register с валидными данными.
        Then: Получаем 201 и данные пользователя.
        """
        # Arrange
        user_data = {
            "email": "newuser@isterapp.com",
            "password": "secure_password_123",
        }

        # Act
        response = await async_client.post("/auth/register", json=user_data)

        # Assert
        assert response.status_code == 201
        data = response.json()
        assert data["email"] == "newuser@isterapp.com"
        assert "id" in data
        assert "created_at" in data
        # Пароль НЕ должен быть в ответе!
        assert "password" not in data
        assert "password_hash" not in data

    async def test_register_duplicate_email(self, async_client: AsyncClient):
        """
        Scenario: Регистрация с уже занятым email.
        Given: Пользователь с email уже существует.
        When: Отправляем POST /auth/register с тем же email.
        Then: Получаем 400 с описанием ошибки.
        """
        # Arrange: регистрируем первого пользователя
        user_data = {
            "email": "duplicate@isterapp.com",
            "password": "password_123",
        }
        await async_client.post("/auth/register", json=user_data)

        # Act: пытаемся зарегистрировать второго с тем же email
        response = await async_client.post("/auth/register", json=user_data)

        # Assert
        assert response.status_code == 400
        assert "already registered" in response.json()["detail"].lower()

    @pytest.mark.parametrize("invalid_data,expected_detail", [
        ({"email": "not-an-email", "password": "123456"}, "email"),
        ({"email": "", "password": "123456"}, "email"),
        ({"password": "123456"}, "email"),               # Нет поля email
        ({"email": "valid@test.com"}, "password"),        # Нет поля password
    ])
    async def test_register_validation(
        self, async_client: AsyncClient, invalid_data, expected_detail
    ):
        """
        Scenario: Регистрация с невалидными данными.
        When: Отправляем некорректные данные.
        Then: Получаем 422 (Unprocessable Entity).
        """
        response = await async_client.post("/auth/register", json=invalid_data)
        assert response.status_code == 422
```

### Тест 2: Авторизация (POST /auth/login)

```python
# backend/tests/integration/test_auth_api.py (продолжение)

class TestLogin:
    """Тесты авторизации."""

    @pytest.fixture
    async def registered_user(self, async_client: AsyncClient):
        """Fixture: зарегистрированный пользователь."""
        user_data = {
            "email": "login_test@isterapp.com",
            "password": "my_password_123",
        }
        await async_client.post("/auth/register", json=user_data)
        return user_data

    async def test_login_success(
        self, async_client: AsyncClient, registered_user: dict
    ):
        """
        Scenario: Успешный вход.
        Given: Пользователь зарегистрирован.
        When: Отправляем правильные email и password.
        Then: Получаем access_token и refresh_token.
        """
        # Act
        response = await async_client.post(
            "/auth/login",
            json=registered_user,
        )

        # Assert
        assert response.status_code == 200
        data = response.json()
        assert "access_token" in data
        assert "refresh_token" in data
        assert data["token_type"] == "bearer"

    async def test_login_wrong_password(
        self, async_client: AsyncClient, registered_user: dict
    ):
        """
        Scenario: Вход с неверным паролем.
        Given: Пользователь зарегистрирован.
        When: Отправляем правильный email, но неверный пароль.
        Then: Получаем 401.
        """
        response = await async_client.post("/auth/login", json={
            "email": registered_user["email"],
            "password": "wrong_password",
        })

        assert response.status_code == 401
        assert "invalid credentials" in response.json()["detail"].lower()

    async def test_login_nonexistent_user(self, async_client: AsyncClient):
        """
        Scenario: Вход с несуществующим email.
        When: Отправляем email, который не зарегистрирован.
        Then: Получаем 401 (не раскрываем, что email не найден).
        """
        response = await async_client.post("/auth/login", json={
            "email": "ghost@example.com",
            "password": "some_password",
        })

        assert response.status_code == 401
```

### Тест 3: CRUD лекарств (GET/POST /medications)

```python
# backend/tests/integration/test_medications_api.py

import pytest
from httpx import AsyncClient


@pytest.fixture
async def auth_headers(async_client: AsyncClient) -> dict:
    """Fixture: заголовки авторизации для тестового пользователя."""
    # Регистрируем пользователя
    await async_client.post("/auth/register", json={
        "email": "med_test@isterapp.com",
        "password": "password_123",
    })

    # Логинимся и получаем токен
    login_response = await async_client.post("/auth/login", json={
        "email": "med_test@isterapp.com",
        "password": "password_123",
    })
    token = login_response.json()["access_token"]

    return {"Authorization": f"Bearer {token}"}


class TestMedications:
    """Тесты CRUD операций с лекарствами."""

    async def test_get_medications_empty(
        self, async_client: AsyncClient, auth_headers: dict
    ):
        """У нового пользователя список лекарств пуст."""
        response = await async_client.get("/medications", headers=auth_headers)

        assert response.status_code == 200
        data = response.json()
        assert data["data"] == []
        assert data["meta"]["total"] == 0

    async def test_create_medication(
        self, async_client: AsyncClient, auth_headers: dict
    ):
        """Создание нового лекарства."""
        response = await async_client.post(
            "/medications",
            json={
                "name": "Витамин D",
                "type": "vitamin",
                "dosage": "1000 МЕ",
                "notes": "Принимать утром",
            },
            headers=auth_headers,
        )

        assert response.status_code == 201
        data = response.json()
        assert data["name"] == "Витамин D"
        assert data["type"] == "vitamin"
        assert data["dosage"] == "1000 МЕ"
        assert data["is_active"] is True
        assert "id" in data

    async def test_get_medications_after_create(
        self, async_client: AsyncClient, auth_headers: dict
    ):
        """После создания лекарство появляется в списке."""
        # Создаём лекарство
        await async_client.post(
            "/medications",
            json={"name": "Омега-3", "type": "supplement", "dosage": "500 мг"},
            headers=auth_headers,
        )

        # Проверяем список
        response = await async_client.get("/medications", headers=auth_headers)
        data = response.json()

        assert data["meta"]["total"] >= 1
        names = [m["name"] for m in data["data"]]
        assert "Омега-3" in names

    async def test_get_medications_requires_auth(
        self, async_client: AsyncClient
    ):
        """Без авторизации -- 401."""
        response = await async_client.get("/medications")
        assert response.status_code == 401

    async def test_user_sees_only_own_medications(
        self, async_client: AsyncClient
    ):
        """Пользователь видит только СВОИ лекарства."""
        # Пользователь 1 создаёт лекарство
        await async_client.post("/auth/register", json={
            "email": "user1@test.com", "password": "pass123"
        })
        login1 = await async_client.post("/auth/login", json={
            "email": "user1@test.com", "password": "pass123"
        })
        headers1 = {"Authorization": f"Bearer {login1.json()['access_token']}"}

        await async_client.post("/medications", json={
            "name": "Лекарство Пользователя 1",
            "type": "medicine",
        }, headers=headers1)

        # Пользователь 2 не должен видеть его лекарства
        await async_client.post("/auth/register", json={
            "email": "user2@test.com", "password": "pass123"
        })
        login2 = await async_client.post("/auth/login", json={
            "email": "user2@test.com", "password": "pass123"
        })
        headers2 = {"Authorization": f"Bearer {login2.json()['access_token']}"}

        response = await async_client.get("/medications", headers=headers2)
        data = response.json()

        assert data["meta"]["total"] == 0
        assert data["data"] == []
```

### Тест 4: Юнит-тесты AuthService

```python
# backend/tests/unit/test_auth_service.py

import pytest
from app.services.auth import AuthService


class TestPasswordHashing:
    """Тесты хеширования паролей."""

    @pytest.fixture
    def service(self):
        return AuthService(db=None)  # БД не нужна

    def test_hash_password(self, service):
        """Хеш пароля не равен самому паролю."""
        hashed = service.get_password_hash("my_secret")
        assert hashed != "my_secret"
        assert len(hashed) > 20  # bcrypt хеш длинный

    def test_verify_correct_password(self, service):
        """Верный пароль проходит проверку."""
        hashed = service.get_password_hash("my_secret")
        assert service.verify_password("my_secret", hashed) is True

    def test_verify_wrong_password(self, service):
        """Неверный пароль НЕ проходит проверку."""
        hashed = service.get_password_hash("my_secret")
        assert service.verify_password("wrong_password", hashed) is False

    def test_different_passwords_different_hashes(self, service):
        """Разные пароли -- разные хеши."""
        hash1 = service.get_password_hash("password_1")
        hash2 = service.get_password_hash("password_2")
        assert hash1 != hash2

    def test_same_password_different_hashes(self, service):
        """Один пароль, но хеши разные (из-за соли bcrypt)."""
        hash1 = service.get_password_hash("same_password")
        hash2 = service.get_password_hash("same_password")
        assert hash1 != hash2  # Соль каждый раз разная!
        # Но оба хеша валидны для этого пароля
        assert service.verify_password("same_password", hash1)
        assert service.verify_password("same_password", hash2)


class TestJWTTokens:
    """Тесты JWT токенов."""

    @pytest.fixture
    def service(self):
        return AuthService(db=None)

    def test_create_access_token(self, service):
        """Создание access токена."""
        token = service.create_access_token(user_id=42)
        assert isinstance(token, str)
        assert len(token) > 0

    def test_decode_valid_token(self, service):
        """Декодирование валидного токена."""
        token = service.create_access_token(user_id=42)
        payload = service.decode_token(token)

        assert payload is not None
        assert payload["sub"] == "42"
        assert payload["type"] == "access"

    def test_decode_invalid_token(self, service):
        """Декодирование невалидного токена возвращает None."""
        result = service.decode_token("not.a.valid.jwt.token")
        assert result is None

    def test_access_and_refresh_tokens_differ(self, service):
        """Access и refresh токены разные."""
        access = service.create_access_token(user_id=1)
        refresh = service.create_refresh_token(user_id=1)
        assert access != refresh

    def test_refresh_token_has_refresh_type(self, service):
        """Refresh токен имеет type='refresh'."""
        token = service.create_refresh_token(user_id=1)
        payload = service.decode_token(token)
        assert payload["type"] == "refresh"
```

---

## pytest-cov: покрытие кода

### Запуск с покрытием

```bash
# Базовый отчёт в терминале
cd backend && pytest --cov=app

# Подробный отчёт с номерами непокрытых строк
pytest --cov=app --cov-report=term-missing

# HTML-отчёт (красиво, можно открыть в браузере)
pytest --cov=app --cov-report=html
# Откройте htmlcov/index.html в браузере
```

### Пример вывода

```
  $ pytest --cov=app --cov-report=term-missing

  ---------- coverage: platform linux, python 3.12.0 ----------
  Name                           Stmts   Miss  Cover   Missing
  ------------------------------------------------------------
  app/__init__.py                    0      0   100%
  app/config.py                     12      0   100%
  app/database.py                   15      2    87%   30-31
  app/main.py                       18      0   100%
  app/models/medication.py          16      0   100%
  app/models/user.py                14      0   100%
  app/routers/auth.py               28      0   100%
  app/routers/medications.py        38      5    87%   81-95
  app/services/auth.py              42      3    93%   78-80
  app/services/medication.py        35      2    94%   53-54
  ------------------------------------------------------------
  TOTAL                            218     12    94%

  ===================== 25 passed in 3.42s =====================
```

### Чтение отчёта

```
  Stmts  -- количество исполняемых строк в файле
  Miss   -- количество строк, НЕ выполненных в тестах
  Cover  -- процент покрытия = (Stmts - Miss) / Stmts * 100
  Missing -- номера непокрытых строк (чтобы знать, что дописать)
```

### Минимальный порог покрытия

Можно настроить pytest, чтобы он падал, если покрытие ниже порога:

```bash
# Падаем, если покрытие ниже 80%
pytest --cov=app --cov-fail-under=80
```

---

## Частые ошибки

### Ошибка 1: Тесты зависят от порядка запуска

```python
# ПЛОХО: test_b зависит от того, что test_a запустился первым
user_id = None

def test_a_create():
    global user_id
    user_id = create_user()

def test_b_read():
    get_user(user_id)  # Если test_a не запустился -- user_id = None!
```

Используйте fixtures для независимых тестов.

### Ошибка 2: Тесты ходят в реальную БД

```python
# ПЛОХО: тест использует реальную PostgreSQL
def test_create_user():
    db = get_real_database()  # Реальная БД!
    db.add(User(...))         # Мусорные данные в продакшене!

# ХОРОШО: тест использует тестовую БД
async def test_create_user(db_session):  # Fixture с тестовой SQLite
    ...
```

### Ошибка 3: Слишком много моков

Если тест на 80% состоит из настройки моков -- возможно, стоит
написать интеграционный тест вместо юнит-теста:

```python
# ПЛОХО: мокаем всё подряд, тест не проверяет реальное поведение
def test_create_medication(mocker):
    mock_db = mocker.Mock()
    mock_db.add = mocker.Mock()
    mock_db.commit = mocker.AsyncMock()
    mock_db.refresh = mocker.AsyncMock()
    mock_model = mocker.patch("app.models.Medication")
    # ... ещё 10 строк моков ...
    # Что именно мы тестируем?

# ХОРОШО: интеграционный тест с тестовой БД
async def test_create_medication(async_client, auth_headers):
    response = await async_client.post("/medications", json={
        "name": "Витамин D", "type": "vitamin"
    }, headers=auth_headers)
    assert response.status_code == 201
```

### Ошибка 4: Не чистить за собой

```python
# ПЛОХО: тест оставляет данные в БД
def test_something(db):
    db.add(User(email="test@test.com"))
    db.commit()
    # После теста пользователь остаётся в БД!

# ХОРОШО: yield fixture с очисткой
@pytest.fixture
def test_user(db):
    user = User(email="test@test.com")
    db.add(user)
    db.commit()
    yield user
    db.delete(user)  # Очистка
    db.commit()
```

### Ошибка 5: Забывать про async

```python
# ПЛОХО: забыли async/await
def test_register(async_client):
    # Это вернёт корутину, а не ответ!
    response = async_client.post("/auth/register", json={...})

# ХОРОШО: используем async
async def test_register(async_client):
    response = await async_client.post("/auth/register", json={...})
```

### Ошибка 6: Хардкодить URL и данные

```python
# ПЛОХО: захардкожен URL
response = client.get("http://localhost:8000/api/v1/medications")

# ХОРОШО: используем относительный путь
response = await async_client.get("/medications")
# base_url задаётся в fixture один раз
```

---

## Практика

### Задание 1: Напишите fixture

Напишите fixture `test_medication`, который создаёт лекарство через API
и возвращает его данные. Используйте `auth_headers` как зависимость.

<details>
<summary>Решение</summary>

```python
@pytest.fixture
async def test_medication(async_client: AsyncClient, auth_headers: dict) -> dict:
    """Fixture: создаёт тестовое лекарство и возвращает его данные."""
    response = await async_client.post(
        "/medications",
        json={
            "name": "Тестовый витамин",
            "type": "vitamin",
            "dosage": "500 МЕ",
        },
        headers=auth_headers,
    )
    assert response.status_code == 201
    return response.json()
```

</details>

### Задание 2: Напишите параметризованный тест

Напишите тест, который проверяет создание лекарства с разными типами
(medicine, supplement, vitamin). Используйте `@pytest.mark.parametrize`.

<details>
<summary>Решение</summary>

```python
@pytest.mark.parametrize("med_type,med_name", [
    ("medicine", "Аспирин"),
    ("supplement", "Омега-3"),
    ("vitamin", "Витамин C"),
])
async def test_create_medication_types(
    async_client, auth_headers, med_type, med_name
):
    response = await async_client.post("/medications", json={
        "name": med_name,
        "type": med_type,
    }, headers=auth_headers)

    assert response.status_code == 201
    assert response.json()["type"] == med_type
    assert response.json()["name"] == med_name
```

</details>

### Задание 3: Напишите тест для удаления лекарства

Напишите тест, который:
1. Создаёт лекарство
2. Удаляет его (DELETE /medications/{id})
3. Проверяет, что оно больше не появляется в списке

<details>
<summary>Решение</summary>

```python
async def test_delete_medication(async_client, auth_headers):
    """Тест soft-delete лекарства."""
    # Arrange: создаём лекарство
    create_response = await async_client.post("/medications", json={
        "name": "Удаляемое лекарство",
        "type": "medicine",
    }, headers=auth_headers)
    medication_id = create_response.json()["id"]

    # Act: удаляем
    delete_response = await async_client.delete(
        f"/medications/{medication_id}",
        headers=auth_headers,
    )

    # Assert: удаление успешно
    assert delete_response.status_code == 204

    # Assert: лекарства нет в активном списке
    list_response = await async_client.get(
        "/medications",
        params={"is_active": True},
        headers=auth_headers,
    )
    names = [m["name"] for m in list_response.json()["data"]]
    assert "Удаляемое лекарство" not in names
```

</details>

### Задание 4: Запустите тесты

Если у вас настроен проект IsterApp:

```bash
# 1. Запустите все тесты
cd backend && pytest -v

# 2. Запустите с покрытием
pytest --cov=app --cov-report=term-missing

# 3. Запустите только юнит-тесты
pytest tests/unit/ -v

# 4. Запустите только тесты авторизации
pytest -k "auth" -v
```

---

## Что дальше

Вы научились тестировать Python backend с помощью pytest. Теперь пора
перейти к тестированию мобильного приложения:

- [03 - Flutter testing: тестирование мобильного приложения](./03-flutter-testing.md) --
  unit tests, widget tests, integration tests, мокирование Riverpod и Dio

Также рекомендую:
- [01 - Пирамида тестирования](./01-testing-pyramid.md) -- если хотите
  вернуться к теории

---

*Следующая тема: [Flutter testing -- тестирование мобильного приложения](./03-flutter-testing.md)*
