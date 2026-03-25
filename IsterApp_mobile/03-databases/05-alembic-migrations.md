# Alembic -- миграции базы данных

## Что вы узнаете

После прочтения этой главы вы будете:

- Понимать, зачем нужны миграции и какие проблемы они решают
- Уметь инициализировать Alembic в проекте
- Настраивать alembic.ini и env.py
- Генерировать миграции автоматически (autogenerate)
- Выполнять команды: upgrade, downgrade, history, current
- Понимать структуру файла миграции
- Писать ручные миграции, когда автогенерация не справляется
- Делать миграции данных (data migrations)
- Применять всё это на примере IsterApp

---

## Простыми словами

### Миграции -- это git для базы данных

Представьте ситуацию. Вы разрабатываете приложение IsterApp. В базе данных уже
есть таблицы с реальными данными пользователей. И тут вам нужно:

- Добавить новый столбец `phone` в таблицу `users`
- Переименовать столбец `type` в `category`
- Добавить новую таблицу `doctors`

**Проблема:** нельзя просто "пересоздать" базу данных -- в ней уже данные!

```
    БЕЗ миграций:                      С миграциями (Alembic):

    "Надо добавить столбец"            "Надо добавить столбец"
         |                                  |
         v                                  v
    DROP TABLE users;                  alembic revision --autogenerate
    CREATE TABLE users (               --> Создан файл миграции
      ...новая структура...            --> ALTER TABLE users ADD COLUMN phone
    );                                      |
         |                                  v
         v                             alembic upgrade head
    Все данные ПОТЕРЯНЫ!              --> Столбец добавлен,
    10 000 пользователей                  данные СОХРАНЕНЫ!
    обнулились!                           10 000 пользователей
                                          на месте!
```

**Аналогия с git:**

```
    git                              Alembic
    ---                              ------
    git init                         alembic init
    git commit                       alembic revision
    git log                          alembic history
    git checkout <commit>            alembic upgrade <revision>
    git revert                       alembic downgrade

    Исходный код:                    Структура БД:
    v1 -> v2 -> v3 -> v4            001 -> 002 -> 003 -> 004
    Можно откатиться                 Можно откатиться
    к любой версии                   к любой версии
```

### Зачем нужны миграции?

1. **Версионирование** -- история всех изменений структуры БД
2. **Командная работа** -- каждый разработчик применяет одни и те же миграции
3. **Деплой** -- обновление БД на сервере одной командой
4. **Откат** -- если что-то пошло не так, можно вернуться назад
5. **Воспроизводимость** -- из пустой БД можно создать все таблицы через миграции

---

## Как это работает

### Архитектура Alembic

```
    alembic.ini           env.py              Файлы миграций
    (конфигурация)        (точка входа)       (versions/)
    +-------------+       +-------------+     +------------------+
    | DB URL      |       | Загружает   |     | 001_initial.py   |
    | Путь к      |------>| конфиг      |     |   upgrade()      |
    | миграциям   |       | Подключается|     |   downgrade()    |
    | Логирование |       | к БД        |     +------------------+
    +-------------+       | Запускает   |     | 002_add_phone.py |
                          | миграции    |---->|   upgrade()      |
                          +-------------+     |   downgrade()    |
                                              +------------------+
                                              | 003_add_doctors.py|
                                              |   upgrade()      |
                                              |   downgrade()    |
                                              +------------------+

    Таблица alembic_version в БД:
    +-------------------+
    | version_num       |
    +-------------------+
    | 002               |  <-- "Сейчас БД на версии 002"
    +-------------------+
```

### Жизненный цикл миграции

```
    1. Вы меняете модель Python:
       class User(Base):
           phone: Mapped[str | None] = mapped_column(String(20))  # НОВЫЙ столбец

    2. Генерируете миграцию:
       $ alembic revision --autogenerate -m "add phone to users"

       Alembic сравнивает:
       +------------------+     +------------------+
       | Модели Python    |     | Текущая БД       |
       | (есть phone)     | vs  | (нет phone)      |
       +------------------+     +------------------+
                |
                v
       Разница найдена! Создаю файл миграции:
       ALTER TABLE users ADD COLUMN phone VARCHAR(20)

    3. Применяете миграцию:
       $ alembic upgrade head
       --> ALTER TABLE users ADD COLUMN phone VARCHAR(20)
       --> Готово! Столбец добавлен.

    4. (Если нужно откатить):
       $ alembic downgrade -1
       --> ALTER TABLE users DROP COLUMN phone
       --> Откат выполнен.
```

---

## Примеры

### Установка и инициализация

```bash
# Установка
pip install alembic

# Инициализация в проекте (создаёт структуру файлов)
cd backend
alembic init alembic

# Что создаётся:
# backend/
#   alembic.ini          -- конфигурационный файл
#   alembic/
#     env.py             -- точка входа (настройка подключения)
#     script.py.mako     -- шаблон файла миграции
#     versions/          -- папка для файлов миграций
#       (пусто)
```

### Конфигурация alembic.ini

```ini
# backend/alembic.ini

[alembic]
# Путь к папке с миграциями
script_location = alembic

# Шаблон имени файла миграции:
# 001_initial.py, 002_add_phone.py, etc.
file_template = %%(rev)s_%%(slug)s

# Connection string к БД
# Мы переопределяем его в env.py из переменных окружения!
sqlalchemy.url = postgresql+asyncpg://isterapp:isterapp_secret@localhost:5432/isterapp

[loggers]
keys = root,sqlalchemy,alembic

[handlers]
keys = console

[formatters]
keys = generic

[logger_root]
level = WARN
handlers = console

[logger_sqlalchemy]
level = WARN
handlers =
qualname = sqlalchemy.engine

[logger_alembic]
level = INFO
handlers =
qualname = alembic

[handler_console]
class = StreamHandler
args = (sys.stderr,)
level = NOTSET
formatter = generic

[formatter_generic]
format = %(levelname)-5.5s [%(name)s] %(message)s
datefmt = %H:%M:%S
```

### Конфигурация env.py (async)

Это ключевой файл -- он связывает Alembic с вашим приложением:

```python
# backend/alembic/env.py

import asyncio
from logging.config import fileConfig

from sqlalchemy import pool
from sqlalchemy.engine import Connection
from sqlalchemy.ext.asyncio import async_engine_from_config

from alembic import context

# Импортируем настройки приложения
from app.config import settings
# Импортируем Base (содержит метаданные всех таблиц)
from app.database import Base
# ВАЖНО: импортируем ВСЕ модели, чтобы Alembic их "увидел"!
from app.models import User, Medication, Schedule, Intake

# ============================================
# Шаг 1: Конфигурация
# ============================================
config = context.config

# Настроить логирование из alembic.ini
if config.config_file_name is not None:
    fileConfig(config.config_file_name)

# metadata = информация обо всех таблицах
# Alembic использует её для сравнения "что в моделях" vs "что в БД"
target_metadata = Base.metadata

# Подставляем URL из настроек приложения (а не из alembic.ini)
config.set_main_option("sqlalchemy.url", settings.database_url)


# ============================================
# Шаг 2: Offline-режим (без подключения к БД)
# ============================================
def run_migrations_offline() -> None:
    """Генерация SQL-скрипта без подключения к БД.

    Команда: alembic upgrade head --sql
    Результат: SQL-файл, который можно выполнить вручную.
    Полезно для DBA, который хочет проверить SQL перед выполнением.
    """
    url = config.get_main_option("sqlalchemy.url")
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )

    with context.begin_transaction():
        context.run_migrations()


# ============================================
# Шаг 3: Online-режим (с подключением к БД)
# ============================================
def do_run_migrations(connection: Connection) -> None:
    """Выполнить миграции через синхронное подключение.

    Alembic работает синхронно, поэтому используем
    connection.run_sync() для адаптации.
    """
    context.configure(
        connection=connection,
        target_metadata=target_metadata
    )

    with context.begin_transaction():
        context.run_migrations()


async def run_async_migrations() -> None:
    """Создать async engine и выполнить миграции."""
    connectable = async_engine_from_config(
        config.get_section(config.config_ini_section, {}),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,  # Для миграций не нужен пул
    )

    # Открываем async-подключение и передаём его в sync-обёртку
    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)

    await connectable.dispose()


def run_migrations_online() -> None:
    """Точка входа для online-режима.

    asyncio.run() запускает async-миграции в event loop.
    """
    asyncio.run(run_async_migrations())


# ============================================
# Шаг 4: Выбор режима
# ============================================
if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

**Почему нужен asyncio.run()?**

```
    Alembic (синхронный)              SQLAlchemy (асинхронный)
    +-------------------+             +-------------------+
    | alembic upgrade   |             | AsyncSession      |
    | (sync код)        |  -------->  | asyncpg           |
    +-------------------+  asyncio.   | (async код)       |
                           run()      +-------------------+

    Alembic написан синхронно, но наш движок асинхронный.
    asyncio.run() создаёт event loop, чтобы запустить async код.
    connection.run_sync() оборачивает async-подключение в sync-интерфейс.
```

### Autogenerate -- автоматическая генерация миграций

```bash
# Шаг 1: Вы добавили новое поле в модель Python
# (в файле backend/app/models/user.py)

# Шаг 2: Генерируете миграцию
alembic revision --autogenerate -m "add phone to users"
# Alembic сравнит модели Python с текущей структурой БД
# и создаст файл миграции с нужными ALTER TABLE

# Шаг 3: Проверяете сгенерированный файл!
# ВСЕГДА проверяйте! Автогенерация может ошибаться.

# Шаг 4: Применяете миграцию
alembic upgrade head
```

**Что autogenerate умеет:**
- Добавлять/удалять таблицы
- Добавлять/удалять столбцы
- Менять типы столбцов
- Добавлять/удалять индексы и ограничения
- Добавлять/удалять внешние ключи

**Что autogenerate НЕ умеет:**
- Переименовывать таблицы/столбцы (видит как "удалить + создать")
- Менять данные в таблицах
- Создавать триггеры и функции PostgreSQL
- Менять порядок столбцов

### Команды Alembic

```bash
# ============================================
# Создание миграций
# ============================================

# Автоматическая генерация (сравнивает модели с БД)
alembic revision --autogenerate -m "описание изменений"

# Пустая миграция (для ручного заполнения)
alembic revision -m "описание изменений"


# ============================================
# Применение миграций
# ============================================

# Применить все миграции до последней версии
alembic upgrade head

# Применить одну миграцию вперёд
alembic upgrade +1

# Применить до конкретной ревизии
alembic upgrade 002


# ============================================
# Откат миграций
# ============================================

# Откатить одну миграцию назад
alembic downgrade -1

# Откатить до конкретной ревизии
alembic downgrade 001

# Откатить ВСЕ миграции (до пустой БД)
alembic downgrade base


# ============================================
# Информация
# ============================================

# Текущая версия БД
alembic current
# Пример: 002 (head)

# История всех миграций
alembic history
# Пример:
# 001 -> 002 (head), add phone to users
# <base> -> 001, initial migration

# Подробная история
alembic history --verbose

# Проверить: нужны ли миграции?
alembic check
# Если модели и БД синхронизированы: "No new upgrade operations detected."
# Если есть расхождения: "New upgrade operations detected."


# ============================================
# Генерация SQL (без выполнения)
# ============================================

# Показать SQL для обновления до head
alembic upgrade head --sql

# SQL для отката
alembic downgrade -1 --sql
```

### Структура файла миграции

```python
# backend/alembic/versions/001_initial.py

"""Initial migration

Revision ID: 001
Revises:                   # Предыдущая ревизия (None для первой)
Create Date: 2024-01-15

Каждый файл миграции содержит две функции:
- upgrade(): что делать при обновлении (вперёд)
- downgrade(): что делать при откате (назад)
"""
from typing import Sequence, Union

from alembic import op
import sqlalchemy as sa
from sqlalchemy.dialects import postgresql

# Метаданные миграции
revision: str = '001'
down_revision: Union[str, None] = None  # Первая миграция (нет предыдущей)
branch_labels: Union[str, Sequence[str], None] = None
depends_on: Union[str, Sequence[str], None] = None


def upgrade() -> None:
    """Обновление: создаём все таблицы IsterApp.

    Эта функция вызывается при: alembic upgrade head
    Каждая операция op.xxx() транслируется в SQL-команду.
    """

    # ---------- Таблица users ----------
    op.create_table(
        'users',
        sa.Column('id', sa.Integer(), nullable=False),
        sa.Column('email', sa.String(length=255), nullable=False),
        sa.Column('password_hash', sa.String(length=255), nullable=False),
        sa.Column('created_at', sa.DateTime(), nullable=False),
        sa.PrimaryKeyConstraint('id'),
    )
    # SQL: CREATE TABLE users (
    #          id SERIAL PRIMARY KEY,
    #          email VARCHAR(255) NOT NULL,
    #          password_hash VARCHAR(255) NOT NULL,
    #          created_at TIMESTAMP NOT NULL
    #      )

    op.create_index(
        op.f('ix_users_email'),  # Имя индекса
        'users',                  # Таблица
        ['email'],                # Столбцы
        unique=True               # Уникальный индекс
    )
    # SQL: CREATE UNIQUE INDEX ix_users_email ON users(email)

    # ---------- Таблица medications ----------
    op.create_table(
        'medications',
        sa.Column('id', sa.Integer(), nullable=False),
        sa.Column('user_id', sa.Integer(), nullable=False),
        sa.Column('name', sa.String(length=255), nullable=False),
        sa.Column('type', sa.String(length=50), nullable=False),
        sa.Column('dosage', sa.String(length=100), nullable=True),
        sa.Column('notes', sa.Text(), nullable=True),
        sa.Column('is_active', sa.Boolean(), nullable=False),
        sa.Column('created_at', sa.DateTime(), nullable=False),
        sa.ForeignKeyConstraint(
            ['user_id'],          # Локальный столбец
            ['users.id'],         # Ссылка на users.id
            ondelete='CASCADE'    # Каскадное удаление
        ),
        sa.PrimaryKeyConstraint('id'),
    )

    # ---------- Таблица schedules ----------
    op.create_table(
        'schedules',
        sa.Column('id', sa.Integer(), nullable=False),
        sa.Column('medication_id', sa.Integer(), nullable=False),
        sa.Column('time', sa.Time(), nullable=False),
        sa.Column('days_of_week', postgresql.ARRAY(sa.Integer()), nullable=False),
        sa.Column('is_active', sa.Boolean(), nullable=False),
        sa.ForeignKeyConstraint(
            ['medication_id'], ['medications.id'], ondelete='CASCADE'
        ),
        sa.PrimaryKeyConstraint('id'),
    )

    # ---------- Таблица intakes ----------
    op.create_table(
        'intakes',
        sa.Column('id', sa.Integer(), nullable=False),
        sa.Column('schedule_id', sa.Integer(), nullable=False),
        sa.Column('status', sa.String(length=20), nullable=False),
        sa.Column('taken_at', sa.DateTime(), nullable=True),
        sa.Column('scheduled_for', sa.DateTime(), nullable=False),
        sa.ForeignKeyConstraint(
            ['schedule_id'], ['schedules.id'], ondelete='CASCADE'
        ),
        sa.PrimaryKeyConstraint('id'),
    )


def downgrade() -> None:
    """Откат: удаляем все таблицы в обратном порядке.

    Эта функция вызывается при: alembic downgrade -1
    ВАЖНО: порядок удаления обратный!
    Нельзя удалить users до medications (внешний ключ не даст).
    """
    op.drop_table('intakes')      # Сначала зависимые
    op.drop_table('schedules')
    op.drop_table('medications')
    op.drop_index(op.f('ix_users_email'), table_name='users')
    op.drop_table('users')         # Потом независимые
```

### Ручные миграции

Когда автогенерация не справляется, миграцию нужно написать вручную.

#### Переименование столбца

```python
"""Rename type to category in medications

Revision ID: 004
Revises: 003
"""
from alembic import op


def upgrade() -> None:
    # Autogenerate ВИДИТ это как: DROP COLUMN type + ADD COLUMN category
    # Но нам нужно именно ПЕРЕИМЕНОВАНИЕ (чтобы сохранить данные!)
    op.alter_column(
        'medications',      # Таблица
        'type',             # Старое имя столбца
        new_column_name='category'  # Новое имя столбца
    )
    # SQL: ALTER TABLE medications RENAME COLUMN type TO category


def downgrade() -> None:
    op.alter_column(
        'medications',
        'category',
        new_column_name='type'
    )
```

#### Добавление столбца с значением по умолчанию

```python
"""Add phone column to users

Revision ID: 002
Revises: 001
"""
from alembic import op
import sqlalchemy as sa


def upgrade() -> None:
    # Добавить столбец phone (nullable, чтобы существующие записи не сломались)
    op.add_column(
        'users',
        sa.Column('phone', sa.String(20), nullable=True)
    )
    # SQL: ALTER TABLE users ADD COLUMN phone VARCHAR(20)

    # Создать индекс для быстрого поиска по телефону
    op.create_index('idx_users_phone', 'users', ['phone'], unique=True)


def downgrade() -> None:
    op.drop_index('idx_users_phone', table_name='users')
    op.drop_column('users', 'phone')
```

#### Добавление NOT NULL столбца в таблицу с данными

```python
"""Add role column to users (NOT NULL)

Revision ID: 005
Revises: 004

Проблема: нельзя просто добавить NOT NULL столбец в таблицу с данными --
существующие строки не будут иметь значения для нового столбца.

Решение: три шага.
"""
from alembic import op
import sqlalchemy as sa


def upgrade() -> None:
    # Шаг 1: Добавить столбец как NULLABLE
    op.add_column(
        'users',
        sa.Column('role', sa.String(20), nullable=True)
    )

    # Шаг 2: Заполнить значением по умолчанию для существующих записей
    op.execute("UPDATE users SET role = 'user' WHERE role IS NULL")

    # Шаг 3: Сделать NOT NULL
    op.alter_column('users', 'role', nullable=False)


def downgrade() -> None:
    op.drop_column('users', 'role')
```

### Миграции данных (data migrations)

Иногда нужно не только менять структуру, но и преобразовывать данные:

```python
"""Split name into first_name and last_name

Revision ID: 006
Revises: 005

До: users.name = "Иван Петров"
После: users.first_name = "Иван", users.last_name = "Петров"
"""
from alembic import op
import sqlalchemy as sa


def upgrade() -> None:
    # Шаг 1: Добавить новые столбцы
    op.add_column('users', sa.Column('first_name', sa.String(100), nullable=True))
    op.add_column('users', sa.Column('last_name', sa.String(100), nullable=True))

    # Шаг 2: Перенести данные
    # Разбиваем "Иван Петров" на first_name="Иван" и last_name="Петров"
    op.execute("""
        UPDATE users
        SET first_name = split_part(name, ' ', 1),
            last_name = split_part(name, ' ', 2)
        WHERE name IS NOT NULL
    """)

    # Шаг 3: Сделать NOT NULL (после заполнения данных)
    op.alter_column('users', 'first_name', nullable=False,
                    server_default='')
    op.alter_column('users', 'last_name', nullable=False,
                    server_default='')

    # Шаг 4: Удалить старый столбец
    op.drop_column('users', 'name')


def downgrade() -> None:
    # Обратная операция: объединить first_name + last_name в name
    op.add_column('users', sa.Column('name', sa.String(255), nullable=True))

    op.execute("""
        UPDATE users
        SET name = first_name || ' ' || last_name
    """)

    op.alter_column('users', 'name', nullable=False)
    op.drop_column('users', 'last_name')
    op.drop_column('users', 'first_name')
```

### Миграция с использованием ORM-моделей

Иногда для миграции данных удобно использовать ORM:

```python
"""Normalize medication types

Revision ID: 007
Revises: 006

Проблема: в БД есть записи с type='витамин', 'Vitamin', 'VITAMIN'
Нужно: нормализовать все в 'vitamin'
"""
from alembic import op
import sqlalchemy as sa
from sqlalchemy.orm import Session


def upgrade() -> None:
    # Используем raw SQL для миграции данных
    # (безопаснее, чем импортировать модели -- модели могут измениться!)
    op.execute("""
        UPDATE medications SET type = 'vitamin'
        WHERE LOWER(type) IN ('витамин', 'vitamin', 'vitamins')
    """)
    op.execute("""
        UPDATE medications SET type = 'supplement'
        WHERE LOWER(type) IN ('бад', 'supplement', 'supplements', 'добавка')
    """)
    op.execute("""
        UPDATE medications SET type = 'medicine'
        WHERE LOWER(type) IN ('лекарство', 'medicine', 'medicines', 'препарат')
    """)


def downgrade() -> None:
    # Обратная нормализация невозможна (мы не знаем оригинальные значения)
    # Оставляем как есть -- это сознательное решение
    pass
```

---

## Пример из IsterApp

### Первая миграция IsterApp

Файл `backend/alembic/versions/001_initial.py` -- создание всех таблиц проекта.
Эта миграция создаёт базовую структуру IsterApp:

```
    001_initial.py создаёт:

    +------------+       +---------------+       +-------------+       +----------+
    |   users    |       | medications   |       | schedules   |       | intakes  |
    +------------+       +---------------+       +-------------+       +----------+
    | id (PK)    |<--+   | id (PK)       |<--+   | id (PK)     |<--+  | id (PK)  |
    | email (UQ) |   +---| user_id (FK)  |   +---| med_id (FK) |   +--| sched_id |
    | pass_hash  |       | name          |       | time        |      | status   |
    | created_at |       | type          |       | days_of_week|      | taken_at |
    +------------+       | dosage        |       | is_active   |      | sched_for|
                         | notes         |       +-------------+      +----------+
                         | is_active     |
                         | created_at    |
                         +---------------+
```

### env.py IsterApp (async)

Ключевая особенность -- поддержка async через `asyncio.run()`:

```python
# backend/alembic/env.py

import asyncio
from logging.config import fileConfig
from sqlalchemy import pool
from sqlalchemy.engine import Connection
from sqlalchemy.ext.asyncio import async_engine_from_config
from alembic import context
from app.config import settings
from app.database import Base

# ВАЖНО: импортируем ВСЕ модели!
# Без этого Alembic не "увидит" таблицы и не сможет сгенерировать миграции.
from app.models import User, Medication, Schedule, Intake
#                      ^^^^  ^^^^^^^^^^  ^^^^^^^^  ^^^^^^
#                      Если забыть хоть одну модель,
#                      autogenerate не увидит её таблицу!

config = context.config

if config.config_file_name is not None:
    fileConfig(config.config_file_name)

target_metadata = Base.metadata

# Подставляем URL из настроек приложения
config.set_main_option("sqlalchemy.url", settings.database_url)


# Offline-режим
def run_migrations_offline() -> None:
    url = config.get_main_option("sqlalchemy.url")
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )
    with context.begin_transaction():
        context.run_migrations()


# Применение миграций через sync-обёртку
def do_run_migrations(connection: Connection) -> None:
    context.configure(connection=connection, target_metadata=target_metadata)
    with context.begin_transaction():
        context.run_migrations()


# Async-миграции
async def run_async_migrations() -> None:
    connectable = async_engine_from_config(
        config.get_section(config.config_ini_section, {}),
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )
    async with connectable.connect() as connection:
        await connection.run_sync(do_run_migrations)
    await connectable.dispose()


# Online-режим
def run_migrations_online() -> None:
    asyncio.run(run_async_migrations())


if context.is_offline_mode():
    run_migrations_offline()
else:
    run_migrations_online()
```

### Пример: добавление нового функционала

Допустим, мы хотим добавить таблицу `doctors` и связать с `medications`:

```bash
# Шаг 1: Создаём модель в Python
# backend/app/models/doctor.py
```

```python
# Новый файл: backend/app/models/doctor.py
from datetime import datetime
from sqlalchemy import String, DateTime
from sqlalchemy.orm import Mapped, mapped_column, relationship
from app.database import Base


class Doctor(Base):
    __tablename__ = "doctors"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(255))
    specialization: Mapped[str | None] = mapped_column(String(100), nullable=True)
    phone: Mapped[str | None] = mapped_column(String(20), unique=True, nullable=True)
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow)

    medications: Mapped[list["Medication"]] = relationship(back_populates="doctor")
```

```python
# Обновляем модель Medication: добавляем doctor_id
# backend/app/models/medication.py

class Medication(Base):
    # ...существующие поля...
    doctor_id: Mapped[int | None] = mapped_column(
        ForeignKey("doctors.id"), nullable=True
    )
    doctor: Mapped["Doctor | None"] = relationship(back_populates="medications")
```

```python
# Обновляем __init__.py: импортируем новую модель
# backend/app/models/__init__.py
from app.models.doctor import Doctor  # НОВЫЙ ИМПОРТ
```

```python
# Обновляем env.py: импортируем Doctor
# backend/alembic/env.py
from app.models import User, Medication, Schedule, Intake
from app.models.doctor import Doctor  # НОВЫЙ ИМПОРТ
```

```bash
# Шаг 2: Генерируем миграцию
alembic revision --autogenerate -m "add doctors table"

# Шаг 3: Проверяем сгенерированный файл!
# alembic/versions/002_add_doctors_table.py
```

```python
# Сгенерированный файл (проверяем и правим если нужно):
"""add doctors table

Revision ID: 002
Revises: 001
"""
from alembic import op
import sqlalchemy as sa


def upgrade() -> None:
    # Alembic автоматически определил, что нужно:
    # 1. Создать таблицу doctors
    op.create_table(
        'doctors',
        sa.Column('id', sa.Integer(), nullable=False),
        sa.Column('name', sa.String(255), nullable=False),
        sa.Column('specialization', sa.String(100), nullable=True),
        sa.Column('phone', sa.String(20), nullable=True),
        sa.Column('created_at', sa.DateTime(), nullable=False),
        sa.PrimaryKeyConstraint('id'),
        sa.UniqueConstraint('phone'),
    )

    # 2. Добавить столбец doctor_id в medications
    op.add_column(
        'medications',
        sa.Column('doctor_id', sa.Integer(), nullable=True)
    )
    op.create_foreign_key(
        'fk_medications_doctor_id',
        'medications', 'doctors',
        ['doctor_id'], ['id']
    )


def downgrade() -> None:
    op.drop_constraint('fk_medications_doctor_id', 'medications', type_='foreignkey')
    op.drop_column('medications', 'doctor_id')
    op.drop_table('doctors')
```

```bash
# Шаг 4: Применяем миграцию
alembic upgrade head
# INFO  [alembic.runtime.migration] Running upgrade 001 -> 002, add doctors table

# Готово! Новая таблица создана, столбец добавлен.
```

---

## Частые ошибки

### 1. Забыли импортировать модель в env.py

```python
# НЕПРАВИЛЬНО: модель Doctor не импортирована
from app.models import User, Medication, Schedule, Intake
# alembic revision --autogenerate --> "No changes detected"
# Alembic не видит таблицу doctors!

# ПРАВИЛЬНО: импортируем ВСЕ модели
from app.models import User, Medication, Schedule, Intake
from app.models.doctor import Doctor  # Не забываем!
```

### 2. Не проверили autogenerate

```python
# Autogenerate может ошибаться!
# Пример: вы переименовали столбец type -> category

# Autogenerate создаст:
def upgrade():
    op.drop_column('medications', 'type')      # УДАЛЯЕТ столбец!
    op.add_column('medications',
        sa.Column('category', sa.String(50)))   # СОЗДАЁТ новый!
    # Данные в столбце type ПОТЕРЯНЫ!

# Нужно вручную исправить на:
def upgrade():
    op.alter_column('medications', 'type',
        new_column_name='category')              # ПЕРЕИМЕНОВЫВАЕТ!
    # Данные СОХРАНЕНЫ!
```

**Правило: ВСЕГДА проверяйте файл миграции перед применением!**

### 3. Применили миграцию с ошибкой

```bash
# Миграция упала на полпути (например, ошибка в SQL):
alembic upgrade head
# ERROR: column "phone" of relation "users" already exists

# Что делать:
# 1. Исправить файл миграции
# 2. Попробовать откатить: alembic downgrade -1
# 3. Если откат тоже падает: вручную исправить БД через psql
# 4. Применить снова: alembic upgrade head
```

### 4. Забыли downgrade()

```python
# НЕПРАВИЛЬНО: пустой downgrade
def downgrade() -> None:
    pass  # "Потом напишу..."
    # Через 2 месяца: alembic downgrade -1 --> ничего не происходит!
    # БД осталась с новыми столбцами, но alembic_version откатился!

# ПРАВИЛЬНО: всегда пишите downgrade
def downgrade() -> None:
    op.drop_column('users', 'phone')
    op.drop_table('doctors')
```

### 5. Конфликт миграций в команде

```
    Разработчик А:                   Разработчик Б:
    002_add_phone.py                 002_add_avatar.py
    (down_revision = 001)            (down_revision = 001)
         |                                |
         +--- Конфликт! Две миграции --+
              с одним и тем же
              down_revision = 001
```

```bash
# Решение: merge (объединение голов)
alembic merge heads -m "merge phone and avatar migrations"
# Создаёт файл 003_merge.py, который зависит от обеих миграций

# Или: один из разработчиков меняет down_revision
# 002_add_avatar.py: down_revision = '002_add_phone'
```

### 6. Добавление NOT NULL без значения по умолчанию

```python
# НЕПРАВИЛЬНО: существующие строки не имеют значения для нового столбца
def upgrade():
    op.add_column('users',
        sa.Column('role', sa.String(20), nullable=False))
    # ERROR: column "role" contains null values!

# ПРАВИЛЬНО: три шага
def upgrade():
    # 1. Добавить как nullable
    op.add_column('users',
        sa.Column('role', sa.String(20), nullable=True))
    # 2. Заполнить значением
    op.execute("UPDATE users SET role = 'user' WHERE role IS NULL")
    # 3. Сделать NOT NULL
    op.alter_column('users', 'role', nullable=False)
```

---

## Практика

### Задание 1: Первая миграция (уровень: начинающий)

1. Создайте модель `Note` (id, user_id, title, content, created_at)
2. Добавьте импорт в env.py
3. Сгенерируйте миграцию через autogenerate
4. Проверьте файл миграции
5. Примените миграцию

<details>
<summary>Решение</summary>

```python
# 1. Модель
class Note(Base):
    __tablename__ = "notes"

    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id", ondelete="CASCADE"))
    title: Mapped[str] = mapped_column(String(255))
    content: Mapped[str | None] = mapped_column(Text, nullable=True)
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow)

    user: Mapped["User"] = relationship()
```

```bash
# 2-3. Генерация миграции
alembic revision --autogenerate -m "add notes table"

# 4. Проверяем файл (открываем в редакторе)

# 5. Применяем
alembic upgrade head
```

</details>

### Задание 2: Миграция с данными (уровень: средний)

В таблице `medications` столбец `type` хранит строки: 'medicine', 'supplement',
'vitamin'. Вам нужно:
1. Добавить столбец `priority` (INTEGER, NOT NULL, DEFAULT 0)
2. Установить priority = 3 для 'medicine', 2 для 'supplement', 1 для 'vitamin'

<details>
<summary>Решение</summary>

```python
def upgrade() -> None:
    # Шаг 1: Добавить столбец с DEFAULT
    op.add_column('medications',
        sa.Column('priority', sa.Integer(), nullable=False, server_default='0'))

    # Шаг 2: Обновить данные
    op.execute("UPDATE medications SET priority = 3 WHERE type = 'medicine'")
    op.execute("UPDATE medications SET priority = 2 WHERE type = 'supplement'")
    op.execute("UPDATE medications SET priority = 1 WHERE type = 'vitamin'")

    # Шаг 3: Убрать server_default (он был нужен только для миграции)
    op.alter_column('medications', 'priority', server_default=None)


def downgrade() -> None:
    op.drop_column('medications', 'priority')
```

</details>

### Задание 3: Сложная миграция (уровень: продвинутый)

Нужно разделить таблицу `schedules` на две:
- `schedules` -- основная информация (medication_id, is_active)
- `schedule_times` -- время приёма (schedule_id, time, days_of_week)

Один schedule может иметь несколько schedule_times (например: утро 08:00 и
вечер 20:00). Данные из старых столбцов нужно перенести в новую таблицу.

<details>
<summary>Решение</summary>

```python
def upgrade() -> None:
    # Шаг 1: Создать новую таблицу
    op.create_table(
        'schedule_times',
        sa.Column('id', sa.Integer(), nullable=False),
        sa.Column('schedule_id', sa.Integer(), nullable=False),
        sa.Column('time', sa.Time(), nullable=False),
        sa.Column('days_of_week', postgresql.ARRAY(sa.Integer()), nullable=False),
        sa.ForeignKeyConstraint(['schedule_id'], ['schedules.id'], ondelete='CASCADE'),
        sa.PrimaryKeyConstraint('id'),
    )

    # Шаг 2: Перенести данные из schedules в schedule_times
    op.execute("""
        INSERT INTO schedule_times (schedule_id, time, days_of_week)
        SELECT id, time, days_of_week FROM schedules
    """)

    # Шаг 3: Удалить старые столбцы из schedules
    op.drop_column('schedules', 'time')
    op.drop_column('schedules', 'days_of_week')


def downgrade() -> None:
    # Добавить столбцы обратно
    op.add_column('schedules',
        sa.Column('time', sa.Time(), nullable=True))
    op.add_column('schedules',
        sa.Column('days_of_week', postgresql.ARRAY(sa.Integer()), nullable=True))

    # Перенести данные обратно (берём первый time для каждого schedule)
    op.execute("""
        UPDATE schedules s SET
            time = st.time,
            days_of_week = st.days_of_week
        FROM (
            SELECT DISTINCT ON (schedule_id) schedule_id, time, days_of_week
            FROM schedule_times
            ORDER BY schedule_id, id
        ) st
        WHERE s.id = st.schedule_id
    """)

    op.alter_column('schedules', 'time', nullable=False)
    op.alter_column('schedules', 'days_of_week', nullable=False)
    op.drop_table('schedule_times')
```

</details>

### Задание 4: Best Practices (уровень: продвинутый)

Объясните, почему каждое из следующих действий -- плохая практика:

1. Одна миграция, которая добавляет 5 таблиц, меняет 3 столбца и мигрирует данные
2. Использование `op.execute("DROP TABLE users")` вместо `op.drop_table("users")`
3. Импорт ORM-моделей внутри миграции для чтения данных

<details>
<summary>Ответы</summary>

1. **Одна огромная миграция** -- если что-то упадёт на полпути, откат будет
   крайне сложным. Лучше: одна миграция = одно логическое изменение.
   Если нужно добавить таблицу doctors и связать с medications -- это 2 миграции:
   а) создание таблицы doctors, б) добавление doctor_id в medications.

2. **Raw SQL вместо операций Alembic** -- `op.drop_table()` знает о диалекте
   SQL (PostgreSQL vs MySQL vs SQLite) и генерирует правильный SQL. Raw SQL
   привязывает вас к конкретной СУБД. Кроме того, op-операции лучше логируются.

3. **Импорт ORM-моделей в миграции** -- модели меняются со временем. Миграция
   002 импортирует модель User, а через полгода в User добавят новые поля.
   При запуске миграции 002 на чистой БД новых столбцов ещё нет, и миграция
   упадёт. Используйте raw SQL или ad-hoc таблицы (`sa.table()`) внутри
   миграций.

</details>

---

## Что дальше

Поздравляем! Вы прошли весь раздел "Базы данных". Теперь вы умеете:

- Писать SQL-запросы (01-sql-basics.md)
- Работать с PostgreSQL (02-postgresql.md)
- Использовать SQLAlchemy ORM (03-sqlalchemy-orm.md)
- Писать асинхронный код для БД (04-async-database.md)
- Управлять миграциями через Alembic (05-alembic-migrations.md)

**Рекомендуемые следующие разделы:**

- **04-authentication/** -- JWT-авторизация (как защитить API)
- **05-containerization/** -- Docker и Docker Compose (как запускать всё вместе)
- **11-testing/** -- тестирование (как проверить, что код работает)

**Полезные ресурсы:**
- [Alembic Tutorial](https://alembic.sqlalchemy.org/en/latest/tutorial.html) -- официальный учебник
- [Alembic Cookbook](https://alembic.sqlalchemy.org/en/latest/cookbook.html) -- рецепты для сложных случаев
- [Real Python: Alembic](https://realpython.com/alembic-python-migrations/) -- практическое руководство
