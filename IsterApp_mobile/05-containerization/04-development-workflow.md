# Рабочий процесс разработки с Docker

## Что вы узнаете

В этом уроке вы разберётесь:

- Как выглядит полный цикл разработки с Docker
- Как работает hot-reload через тома
- Как отлаживать приложение в контейнере
- Как работать с базой данных и миграциями
- Как запускать тесты в Docker
- Как решать типичные проблемы
- Как Docker используется в CI/CD
- Полный workflow проекта IsterApp от клонирования до остановки

К концу урока вы будете уверенно работать с Docker в ежедневной разработке
и знать, что делать, когда что-то идёт не так.

---

## Простыми словами

### Аналогия: мастерская с готовыми инструментами

Представьте двух столяров.

**Столяр без мастерской:** каждое утро ищет инструменты по дому, покупает
недостающие, ждёт доставку, настраивает станок, и только потом начинает работать.
На подготовку уходит половина дня.

**Столяр с мастерской:** приходит, включает свет -- все инструменты на местах,
станок настроен, материалы готовы. Сразу садится и работает.

```
Без Docker:                         С Docker:

1. Установить Python 3.12           1. git clone
2. Создать venv                     2. docker-compose up
3. pip install                      3. Пишем код
4. Установить PostgreSQL
5. Создать БД
6. Настроить .env
7. Запустить миграции
8. Наконец-то пишем код...

   ~30-60 минут подготовки             ~2 минуты (сборка образа)
   И "у меня не работает" у коллег     Одинаково работает у всех
```

**Docker -- это мастерская, которая путешествует с проектом.** Клонировал
репозиторий -- мастерская уже настроена. `docker-compose up` -- включил свет
и работаешь.

---

## Как это работает

### Полный цикл разработки

```
┌──────────────────────────────────────────────────────────────┐
│                    Рабочий день с Docker                      │
│                                                              │
│  Утро:                                                       │
│  ┌─────────────┐                                             │
│  │ git pull     │ ← Получить изменения от коллег             │
│  └──────┬──────┘                                             │
│         │                                                    │
│  ┌──────┴─────────────────┐                                  │
│  │ docker-compose up -d   │ ← Запустить окружение            │
│  │ (--build если нужно)   │                                  │
│  └──────┬─────────────────┘                                  │
│         │                                                    │
│  Работа:                                                     │
│  ┌──────┴──────┐     ┌─────────────────┐                     │
│  │ Пишем код   │────>│ Hot-reload       │ ← Код автоматически│
│  │ в IDE       │     │ (uvicorn --reload│   перезагружается  │
│  └──────┬──────┘     └─────────────────┘                     │
│         │                                                    │
│  ┌──────┴──────────────────────────┐                         │
│  │ docker-compose exec api pytest  │ ← Тесты                │
│  └──────┬──────────────────────────┘                         │
│         │                                                    │
│  ┌──────┴───────────────────────────────┐                    │
│  │ docker-compose exec api alembic ...  │ ← Миграции        │
│  └──────┬───────────────────────────────┘                    │
│         │                                                    │
│  Вечер:                                                      │
│  ┌──────┴──────────┐                                         │
│  │ git commit/push  │ ← Сохранить изменения                 │
│  └──────┬──────────┘                                         │
│         │                                                    │
│  ┌──────┴─────────────────┐                                  │
│  │ docker-compose down    │ ← Остановить окружение           │
│  └────────────────────────┘   (или оставить работать)        │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

---

## Локальная разработка с Docker

### Hot-reload через volumes

**Hot-reload** -- это автоматическая перезагрузка приложения при изменении
исходного кода. С Docker это работает через **bind mount**.

```yaml
# docker-compose.yml
services:
  api:
    build: .
    volumes:
      - .:/app        # ← Ключ к hot-reload!
    command: uvicorn app.main:app --host 0.0.0.0 --reload
    #                                             ^^^^^^^^
    #                                             uvicorn следит за файлами
```

```
Как это работает:

  Ваш компьютер (хост):             Контейнер:

  backend/                          /app/
  ├── app/                          ├── app/
  │   ├── main.py ◄── bind ──────► │   ├── main.py
  │   └── models/     mount        │   └── models/
  └── ...                          └── ...

  1. Вы редактируете main.py в VS Code (на хосте)
  2. Bind mount синхронизирует изменения в /app/main.py (в контейнере)
  3. uvicorn --reload замечает изменение файла
  4. uvicorn перезапускает приложение
  5. Вы обновляете страницу -- видите результат!

  Всё происходит за 1-2 секунды.
```

### Workflow: редактирование кода

```bash
# 1. Запускаем окружение
docker-compose up -d

# 2. Открываем проект в IDE (VS Code, PyCharm)
#    Редактируем файлы на ХОСТЕ -- в своём обычном редакторе!
#    Bind mount автоматически синхронизирует файлы в контейнер

# 3. Проверяем результат
#    http://localhost:8000/docs -- Swagger UI
#    или curl http://localhost:8000/api/health

# 4. Смотрим логи (если что-то не так)
docker-compose logs -f api
```

**Важно:** вы редактируете код **на хосте** в своём любимом IDE, а Docker
обеспечивает одинаковое окружение для запуска. Не нужно заходить в контейнер
для редактирования!

---

## Отладка приложения в контейнере

### Просмотр логов

Логи -- ваш главный инструмент для понимания того, что происходит внутри
контейнеров.

```bash
# Логи всех сервисов
docker-compose logs

# Логи конкретного сервиса в реальном времени
docker-compose logs -f api
# -f = follow (как tail -f)
# Ctrl+C для выхода (контейнер НЕ остановится!)

# Логи с временными метками
docker-compose logs -f --timestamps api

# Последние N строк
docker-compose logs --tail 50 api

# Логи нескольких сервисов
docker-compose logs -f api db

# Логи за последние 5 минут
docker-compose logs --since 5m api
```

**Типичный вывод логов FastAPI:**

```
isterapp_api | INFO:     Uvicorn running on http://0.0.0.0:8000
isterapp_api | INFO:     Started reloader process [1] using WatchFiles
isterapp_api | INFO:     Started server process [8]
isterapp_api | INFO:     Waiting for application startup.
isterapp_api | INFO:     Application startup complete.
isterapp_api | INFO:     192.168.65.1:54321 - "GET /docs HTTP/1.1" 200 OK
isterapp_api | INFO:     192.168.65.1:54321 - "GET /api/health HTTP/1.1" 200 OK
```

### Вход в контейнер

Иногда нужно "заглянуть внутрь" контейнера -- проверить файлы, переменные
окружения, установленные пакеты.

```bash
# Открыть bash в работающем контейнере api
docker-compose exec api bash
# Теперь вы "внутри" контейнера:

root@a1b2c3d4:/app# ls
# app  alembic  alembic.ini  requirements.txt  Dockerfile  ...

root@a1b2c3d4:/app# python --version
# Python 3.12.x

root@a1b2c3d4:/app# pip list
# Package           Version
# fastapi           0.109.0
# uvicorn           0.27.0
# sqlalchemy        2.0.25
# ...

root@a1b2c3d4:/app# env | grep DATABASE
# DATABASE_URL=postgresql+asyncpg://isterapp:isterapp_secret@db:5432/isterapp

root@a1b2c3d4:/app# exit
# Возвращаемся на хост
```

```bash
# Выполнить одну команду без входа в контейнер
docker-compose exec api python -c "import fastapi; print(fastapi.__version__)"
# 0.109.0

# Проверить сетевую доступность другого контейнера
docker-compose exec api ping db
# PING db (172.18.0.2) 56(84) bytes of data.
# 64 bytes from isterapp_db.backend_default (172.18.0.2): ...

# Проверить, что порт БД доступен
docker-compose exec api python -c "
import socket
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
result = sock.connect_ex(('db', 5432))
print('DB доступна!' if result == 0 else 'DB недоступна!')
sock.close()
"
# DB доступна!
```

### Отладка с помощью Python debugger

Для отладки с breakpoint() (pdb) нужно запустить контейнер в интерактивном
режиме:

```yaml
# docker-compose.yml
services:
  api:
    build: .
    stdin_open: true    # ← Для интерактивной отладки
    tty: true           # ← Для интерактивной отладки
    ports:
      - "8000:8000"
    volumes:
      - .:/app
```

```python
# app/main.py
@app.get("/debug")
async def debug_endpoint():
    x = 42
    breakpoint()        # ← Точка останова
    return {"x": x}
```

```bash
# Подключиться к контейнеру для отладки
docker attach isterapp_api
# Теперь при вызове /debug откроется pdb
# (pdb) print(x)
# 42
# (pdb) continue
# Ctrl+P, Ctrl+Q для отключения (контейнер продолжит работать)
```

---

## Работа с базой данных из контейнера

### Подключение к PostgreSQL

```bash
# Открыть psql в контейнере БД
docker-compose exec db psql -U isterapp -d isterapp

# Теперь вы в psql:
isterapp=# \dt
#              List of relations
#  Schema | Name        | Type  | Owner
# --------+-------------+-------+---------
#  public | medications | table | isterapp
#  public | users       | table | isterapp

isterapp=# SELECT * FROM users;
#  id | email            | hashed_password | ...
# ----+------------------+-----------------+-----
#   1 | test@example.com | $2b$12$...      | ...

isterapp=# \q
# Выход из psql
```

**Полезные команды psql:**

```
\dt          — список таблиц
\d tablename — структура таблицы
\du          — список пользователей
\l           — список баз данных
\q           — выход
```

### Миграции с Alembic

Alembic управляет схемой базы данных. В Docker все команды Alembic выполняются
через `docker-compose exec`.

```bash
# Создать новую миграцию
docker-compose exec api alembic revision --autogenerate -m "add medications table"
# Alembic сравнит модели SQLAlchemy с текущей схемой БД
# и создаст файл миграции в alembic/versions/

# Применить миграции
docker-compose exec api alembic upgrade head
# Применяет все непримененные миграции

# Откатить последнюю миграцию
docker-compose exec api alembic downgrade -1

# Посмотреть текущую версию
docker-compose exec api alembic current

# Посмотреть историю миграций
docker-compose exec api alembic history
```

```
Процесс создания миграции:

1. Вы изменяете модель SQLAlchemy (app/models/medication.py)
2. docker-compose exec api alembic revision --autogenerate -m "..."
3. Alembic создаёт файл миграции (alembic/versions/xxxx_add_....py)
4. Вы проверяете файл миграции (на хосте в IDE)
5. docker-compose exec api alembic upgrade head
6. Миграция применена!

Файл миграции создаётся В КОНТЕЙНЕРЕ, но благодаря bind mount
он сразу доступен на хосте для просмотра и коммита в git.
```

### Сброс базы данных

Иногда нужно полностью пересоздать БД (например, при конфликте миграций).

```bash
# Способ 1: Удалить том с данными
docker-compose down -v
# -v = удалить тома. ВНИМАНИЕ: все данные будут потеряны!

docker-compose up -d
# PostgreSQL создаст базу заново

# Применить миграции
docker-compose exec api alembic upgrade head


# Способ 2: Пересоздать базу без удаления тома
docker-compose exec db psql -U isterapp -c "
  DROP DATABASE IF EXISTS isterapp;
  CREATE DATABASE isterapp OWNER isterapp;
"

docker-compose restart api
docker-compose exec api alembic upgrade head


# Способ 3: Очистить таблицы без пересоздания БД
docker-compose exec db psql -U isterapp -d isterapp -c "
  DO \$\$ DECLARE
    r RECORD;
  BEGIN
    FOR r IN (SELECT tablename FROM pg_tables WHERE schemaname = 'public') LOOP
      EXECUTE 'DROP TABLE IF EXISTS ' || quote_ident(r.tablename) || ' CASCADE';
    END LOOP;
  END \$\$;
"
```

### Резервное копирование и восстановление

```bash
# Создать бэкап БД
docker-compose exec db pg_dump -U isterapp isterapp > backup.sql

# Восстановить из бэкапа
docker-compose exec -T db psql -U isterapp -d isterapp < backup.sql
# -T = без TTY (нужно для перенаправления ввода)
```

---

## Пересборка образа при изменении зависимостей

Bind mount синхронизирует **код**, но не **зависимости**. Если вы добавили
библиотеку в requirements.txt, нужно пересобрать образ.

```
Что синхронизируется автоматически (bind mount):
  ✓ app/main.py      — изменения кода
  ✓ app/models/*.py   — новые модели
  ✓ alembic/          — миграции

Что НЕ синхронизируется (установлено при сборке):
  ✗ requirements.txt → pip install
  ✗ Dockerfile       → системные пакеты
```

```bash
# Сценарий: вы добавили httpx в requirements.txt

# Способ 1: Пересобрать и перезапустить
docker-compose up --build
# Docker увидит, что requirements.txt изменился
# Выполнит pip install заново (слои выше -- из кэша)

# Способ 2: Установить в работающий контейнер (временно, для теста)
docker-compose exec api pip install httpx
# ВНИМАНИЕ: при следующем docker-compose up пакет пропадёт!
# Это только для быстрого теста, не забудьте добавить в requirements.txt
# и пересобрать образ
```

```
Когда нужна пересборка (--build):

  Изменили requirements.txt     → docker-compose up --build
  Изменили Dockerfile           → docker-compose up --build
  Изменили .dockerignore        → docker-compose up --build
  Изменили app/*.py             → НЕ НУЖНО (bind mount + reload)
  Изменили docker-compose.yml   → docker-compose up (без --build)
```

---

## Тестирование в Docker

### Запуск тестов

```bash
# Запустить все тесты
docker-compose exec api pytest

# Тесты с подробным выводом
docker-compose exec api pytest -v

# Конкретный файл
docker-compose exec api pytest tests/test_auth.py

# Конкретный тест
docker-compose exec api pytest tests/test_auth.py::test_login

# С покрытием кода
docker-compose exec api pytest --cov=app --cov-report=term-missing
```

### Отдельный контейнер для тестов

Чтобы тесты не влияли на основную БД, можно создать отдельный
набор сервисов:

```yaml
# docker-compose.yml
services:
  api:
    build: .
    volumes:
      - .:/app
    environment:
      DATABASE_URL: postgresql+asyncpg://isterapp:secret@db:5432/isterapp
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: isterapp
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: isterapp
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U isterapp"]
      interval: 5s
      timeout: 5s
      retries: 5

  # Тестовая БД -- отдельный экземпляр PostgreSQL
  test_db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: isterapp_test
      POSTGRES_PASSWORD: test_secret
      POSTGRES_DB: isterapp_test
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U isterapp_test"]
      interval: 5s
      timeout: 5s
      retries: 5
    profiles:
      - test                # Запускается только с профилем test

  # Контейнер для тестов
  test_runner:
    build: .
    volumes:
      - .:/app
    environment:
      DATABASE_URL: postgresql+asyncpg://isterapp_test:test_secret@test_db:5432/isterapp_test
    command: pytest -v
    depends_on:
      test_db:
        condition: service_healthy
    profiles:
      - test                # Запускается только с профилем test

volumes:
  postgres_data:
```

```bash
# Запуск основного приложения (без тестов)
docker-compose up -d

# Запуск тестов (в отдельной БД)
docker-compose --profile test run test_runner
# Создаст test_db + test_runner, выполнит pytest, остановится

# Очистка тестовых контейнеров
docker-compose --profile test down
```

---

## Docker для CI/CD (кратко)

Docker решает ту же проблему "works on my machine" и в CI/CD-пайплайнах.
CI-сервер (GitHub Actions, GitLab CI) запускает те же контейнеры, что и
разработчик -- гарантированно одинаковое окружение.

### Пример GitHub Actions

```yaml
# .github/workflows/test.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:16-alpine
        env:
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: test
        ports:
          - 5432:5432
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4

      - name: Build and test
        run: |
          cd backend
          docker-compose -f docker-compose.test.yml up --build --abort-on-container-exit
```

### Пример GitLab CI

```yaml
# .gitlab-ci.yml
test:
  image: docker:latest
  services:
    - docker:dind
  script:
    - cd backend
    - docker-compose up --build --abort-on-container-exit
```

Основная идея: CI-сервер использует те же Docker-образы и docker-compose
файлы, что и разработчики. Если тесты проходят локально -- они пройдут и в CI.

---

## Типичные проблемы и решения

### Проблема 1: Порт занят

```
Error: Bind for 0.0.0.0:5432 failed: port is already allocated
```

```bash
# Найти, что занимает порт

# На Linux/macOS:
lsof -i :5432
# COMMAND  PID     USER   FD   TYPE  DEVICE SIZE/OFF NODE NAME
# postgres 1234    user   ...

# На Windows (PowerShell):
netstat -ano | findstr :5432

# Решение 1: Остановить процесс, занимающий порт
# Linux: sudo kill 1234
# Windows: taskkill /PID 1234 /F

# Решение 2: Изменить порт в docker-compose.yml
ports:
  - "5433:5432"     # Используем 5433 на хосте
# Не забудьте обновить DATABASE_URL, если подключаетесь с хоста!
```

### Проблема 2: Файлы не обновляются (hot-reload не работает)

```
Изменил код, но ничего не происходит!
```

```bash
# 1. Проверьте, что volume примонтирован
docker-compose exec api ls -la /app/app/main.py
# Совпадает ли с вашим локальным файлом?

# 2. Проверьте логи -- есть ли сообщение о перезагрузке?
docker-compose logs -f api
# INFO:     Detected change in '/app/app/main.py'. Reloading...

# 3. Если на Windows -- убедитесь, что проект в WSL2
# Bind mounts с /mnt/c/... работают очень медленно!
# Переместите проект в /home/user/...

# 4. Если используете Docker Desktop -- проверьте настройки
# Settings → Resources → File sharing
# Директория проекта должна быть в списке

# 5. Принудительный перезапуск контейнера
docker-compose restart api
```

### Проблема 3: Контейнер не может подключиться к БД

```
sqlalchemy.exc.OperationalError: connection refused
```

```bash
# 1. Проверьте, что БД запущена и healthy
docker-compose ps
# NAME          STATUS          PORTS
# isterapp_db   Up (healthy)    0.0.0.0:5432->5432/tcp
#                  ^^^^^^^^^
#                  Должен быть "healthy"!

# 2. Если STATUS = "starting" -- БД ещё инициализируется, подождите

# 3. Проверьте, что api может "дотянуться" до db
docker-compose exec api ping -c 3 db
# PING db (172.18.0.2) ...

# 4. Проверьте DATABASE_URL
docker-compose exec api env | grep DATABASE_URL
# Хост должен быть "db", НЕ "localhost"!

# 5. Проверьте, что пользователь и БД существуют
docker-compose exec db psql -U isterapp -d isterapp -c "SELECT 1"
# Если ошибка -- пересоздайте контейнер:
docker-compose down -v
docker-compose up -d
```

### Проблема 4: Образ не пересобирается

```
Добавил пакет в requirements.txt, но ImportError!
```

```bash
# docker-compose up использует старый образ по умолчанию!

# Решение: добавьте --build
docker-compose up --build

# Или пересоберите отдельно:
docker-compose build api
docker-compose up -d

# Для чистой сборки (без кэша):
docker-compose build --no-cache api
```

### Проблема 5: "No space left on device"

```bash
# Docker занял весь диск!

# Посмотреть, сколько занято
docker system df

# TYPE          TOTAL    ACTIVE   SIZE      RECLAIMABLE
# Images        15       3        5.2GB     4.1GB (78%)
# Containers    5        2        120MB     80MB (66%)
# Local Volumes 8        2        1.5GB     900MB (60%)
# Build Cache   50       0        2.3GB     2.3GB

# Очистить неиспользуемое
docker system prune
# Удалит: остановленные контейнеры, неиспользуемые сети, висячие образы

# Более агрессивная очистка
docker system prune -a
# Удалит ВСЕ неиспользуемые образы (не только висячие)

# Очистить только тома
docker volume prune

# Очистить кэш сборки
docker builder prune
```

### Проблема 6: "Контейнер зависает при остановке"

```bash
# docker-compose down "зависает" на 10 секунд

# Причина: приложение не обрабатывает SIGTERM
# Docker ждёт 10 сек, потом убивает процесс (SIGKILL)

# Решение 1: Убедитесь, что CMD в exec-форме
# ПЛОХО:  CMD uvicorn app.main:app
# ХОРОШО: CMD ["uvicorn", "app.main:app"]

# Решение 2: Уменьшить таймаут
docker-compose down -t 3
# Ждать только 3 секунды вместо 10
```

### Проблема 7: Конфликт миграций

```
alembic.util.exc.CommandError: Can't locate revision
```

```bash
# Полный сброс миграций:

# 1. Удалить данные БД
docker-compose down -v

# 2. Запустить заново
docker-compose up -d

# 3. Применить миграции с нуля
docker-compose exec api alembic upgrade head
```

---

## Пример из IsterApp

### Полный workflow: от клонирования до остановки

Вот полный рабочий процесс для нового разработчика IsterApp.

#### Шаг 1: Клонирование и первый запуск

```bash
# Клонируем репозиторий
git clone https://github.com/your-username/IsterApp.git
cd IsterApp/backend

# Запускаем ПЕРВЫЙ раз (с пересборкой)
docker-compose up --build
```

```
Что произойдёт:

  1. Docker скачает образ postgres:16-alpine
     (если нет локально, ~80 MB)

  2. Docker соберёт образ для api из Dockerfile:
     - Скачает python:3.12-slim (~150 MB)
     - Установит gcc
     - Установит Python-зависимости (pip install)
     - Скопирует код

  3. Docker создаст сеть backend_default

  4. Docker запустит контейнер isterapp_db
     - PostgreSQL инициализируется
     - Создаст БД "isterapp"
     - Healthcheck ждёт готовности

  5. Docker запустит контейнер isterapp_api
     - uvicorn стартует с --reload
     - Подключается к PostgreSQL

  6. В терминале вы увидите логи обоих контейнеров

  Время: 2-5 минут (первый раз), 10-15 секунд (повторно)
```

```
Ожидаемый вывод:

  Creating network "backend_default" with the default driver
  Creating volume "backend_postgres_data" with default driver
  Creating isterapp_db ... done
  Creating isterapp_api ... done
  isterapp_db  | PostgreSQL init process complete; ready for start up.
  isterapp_db  | LOG:  database system is ready to accept connections
  isterapp_api | INFO:     Uvicorn running on http://0.0.0.0:8000
  isterapp_api | INFO:     Started reloader process [1]
  isterapp_api | INFO:     Application startup complete.
```

#### Шаг 2: Проверка работоспособности

```bash
# В другом терминале (или Ctrl+C и docker-compose up -d)

# Проверяем статус
docker-compose ps
# NAME            STATUS          PORTS
# isterapp_api    Up              0.0.0.0:8000->8000/tcp
# isterapp_db     Up (healthy)    0.0.0.0:5432->5432/tcp

# Проверяем API
curl http://localhost:8000/docs
# Или откройте в браузере: http://localhost:8000/docs
# Вы увидите Swagger UI с документацией API

# Проверяем БД
docker-compose exec db psql -U isterapp -d isterapp -c "\dt"
# Список таблиц (пустой, если миграции не применены)
```

#### Шаг 3: Применение миграций

```bash
# Применить все миграции
docker-compose exec api alembic upgrade head

# Проверить, что таблицы создались
docker-compose exec db psql -U isterapp -d isterapp -c "\dt"
# Schema | Name        | Type  | Owner
# public | users       | table | isterapp
# public | medications | table | isterapp
# public | schedules   | table | isterapp
```

#### Шаг 4: Разработка

```bash
# Следим за логами API
docker-compose logs -f api

# В IDE (VS Code) открываем backend/
# Редактируем, например, app/routers/medications.py
# Сохраняем файл

# В логах видим:
# INFO:     Detected change in '/app/app/routers/medications.py'. Reloading...
# INFO:     Application startup complete.

# Проверяем результат в Swagger UI или через curl
```

#### Шаг 5: Работа с новой моделью

```bash
# 1. Создаём/изменяем модель в IDE
#    (файл: app/models/supplement.py)

# 2. Создаём миграцию
docker-compose exec api alembic revision --autogenerate -m "add supplements table"

# 3. Проверяем файл миграции в IDE
#    (файл: alembic/versions/xxxx_add_supplements_table.py)

# 4. Применяем миграцию
docker-compose exec api alembic upgrade head

# 5. Проверяем
docker-compose exec db psql -U isterapp -d isterapp -c "\dt"
# Новая таблица supplements появилась!
```

#### Шаг 6: Запуск тестов

```bash
# Запуск всех тестов
docker-compose exec api pytest

# С подробным выводом
docker-compose exec api pytest -v

# Конкретный тест
docker-compose exec api pytest tests/test_medications.py -v

# С покрытием
docker-compose exec api pytest --cov=app
```

#### Шаг 7: Фиксация изменений

```bash
# Git-операции выполняются на ХОСТЕ (не в контейнере!)
git add .
git commit -m "feat: add supplements model and endpoints"
git push
```

#### Шаг 8: Завершение работы

```bash
# Вариант 1: Остановить контейнеры (данные сохраняются)
docker-compose down
# При следующем docker-compose up данные БД на месте

# Вариант 2: Остановить и удалить данные (чистый старт)
docker-compose down -v
# При следующем docker-compose up БД создастся заново

# Вариант 3: Оставить работать (если нужно)
# Просто закрываете терминал
# Контейнеры продолжат работать в фоне
```

### Шпаргалка команд для IsterApp

```
┌──────────────────────────────────────────────────────────┐
│                 Шпаргалка IsterApp                        │
│                                                          │
│  Запуск:                                                 │
│    docker-compose up -d           Запустить в фоне       │
│    docker-compose up --build      Пересобрать и запустить│
│                                                          │
│  Статус:                                                 │
│    docker-compose ps              Список контейнеров     │
│    docker-compose logs -f api     Логи API               │
│    docker-compose logs -f db      Логи БД                │
│                                                          │
│  БД:                                                     │
│    docker-compose exec db psql -U isterapp -d isterapp   │
│                                   Подключиться к БД      │
│                                                          │
│  Миграции:                                               │
│    docker-compose exec api alembic upgrade head           │
│                                   Применить миграции     │
│    docker-compose exec api alembic revision               │
│      --autogenerate -m "описание"                        │
│                                   Создать миграцию       │
│                                                          │
│  Тесты:                                                  │
│    docker-compose exec api pytest                        │
│                                   Запустить тесты        │
│                                                          │
│  Отладка:                                                │
│    docker-compose exec api bash   Зайти в контейнер      │
│    docker-compose exec api env    Переменные окружения   │
│                                                          │
│  Остановка:                                              │
│    docker-compose down            Остановить (данные OK) │
│    docker-compose down -v         Остановить + удалить   │
│                                   данные БД              │
│                                                          │
│  Пересборка:                                             │
│    docker-compose build api       Пересобрать образ API  │
│    docker-compose build --no-cache                       │
│                                   Чистая сборка          │
│                                                          │
│  Очистка:                                                │
│    docker system prune            Удалить мусор          │
│    docker system df               Сколько места занято   │
└──────────────────────────────────────────────────────────┘
```

---

## Частые ошибки

### 1. Редактирование кода внутри контейнера

```bash
# ПЛОХО: заходите в контейнер и редактируете файлы
docker-compose exec api bash
nano app/main.py
# Изменения потеряются при пересоздании контейнера!
# Изменения не попадут в git!

# ПРАВИЛЬНО: редактируйте на хосте, в своём IDE
# Bind mount автоматически синхронизирует изменения
```

### 2. Установка пакетов внутри контейнера

```bash
# ПЛОХО: pip install внутри контейнера
docker-compose exec api pip install requests
# Пакет исчезнет при пересоздании контейнера!

# ПРАВИЛЬНО:
# 1. Добавьте пакет в requirements.txt (на хосте)
# 2. Пересоберите образ:
docker-compose up --build
```

### 3. Забыли --build после изменения зависимостей

```bash
# ПРОБЛЕМА:
# Добавили httpx в requirements.txt
# docker-compose up
# ImportError: No module named 'httpx'

# РЕШЕНИЕ:
docker-compose up --build
```

### 4. docker-compose down -v по ошибке

```bash
# ОСТОРОЖНО:
docker-compose down -v
# ВСЕ данные PostgreSQL удалены!
# Пользователи, лекарства, расписания -- всё потеряно!

# Если данные важны -- делайте бэкап ПЕРЕД down -v:
docker-compose exec db pg_dump -U isterapp isterapp > backup.sql
docker-compose down -v
docker-compose up -d
docker-compose exec -T db psql -U isterapp -d isterapp < backup.sql
```

### 5. Git-конфликты в файлах миграций

```
Два разработчика создали миграции одновременно:

  Алексей: 001_add_medications.py
  Мария:   001_add_supplements.py

  Git merge → конфликт в Alembic history
```

```bash
# Решение:
# 1. Один разработчик объединяет (merge) ветки
# 2. Создаёт "merge migration":
docker-compose exec api alembic merge heads -m "merge migrations"
# 3. Применяет:
docker-compose exec api alembic upgrade head
```

---

## Практика

### Задание 1: Первый запуск IsterApp

1. Клонируйте репозиторий IsterApp
2. Перейдите в `backend/`
3. Запустите `docker-compose up --build`
4. Откройте http://localhost:8000/docs
5. Проверьте `docker-compose ps`
6. Посмотрите логи: `docker-compose logs -f api`
7. Остановите: `docker-compose down`

### Задание 2: Hot-reload

1. Запустите `docker-compose up -d`
2. Откройте `backend/app/main.py` в IDE
3. Добавьте новый endpoint:
   ```python
   @app.get("/hello")
   def hello():
       return {"message": "Hello from hot-reload!"}
   ```
4. Проверьте http://localhost:8000/hello (без перезапуска!)
5. Посмотрите логи: `docker-compose logs --tail 5 api`
   (должно быть сообщение о перезагрузке)

### Задание 3: Работа с БД

1. Подключитесь к БД: `docker-compose exec db psql -U isterapp -d isterapp`
2. Создайте таблицу:
   ```sql
   CREATE TABLE test_meds (
     id SERIAL PRIMARY KEY,
     name VARCHAR(100) NOT NULL,
     dosage VARCHAR(50)
   );
   INSERT INTO test_meds (name, dosage) VALUES ('Витамин D', '1000 МЕ');
   ```
3. Проверьте: `SELECT * FROM test_meds;`
4. Остановите: `docker-compose down`
5. Запустите снова: `docker-compose up -d`
6. Проверьте: данные на месте?
7. Остановите с -v: `docker-compose down -v`
8. Запустите: `docker-compose up -d`
9. Проверьте: данные есть?

### Задание 4: Отладка проблемы

Смоделируем типичную проблему:

1. Запустите `docker-compose up -d`
2. Измените DATABASE_URL в docker-compose.yml на неправильный:
   `DATABASE_URL: postgresql+asyncpg://wrong:wrong@db:5432/wrong`
3. Перезапустите: `docker-compose up -d`
4. Проверьте логи: `docker-compose logs -f api`
5. Как вы определили ошибку по логам?
6. Исправьте DATABASE_URL и перезапустите
7. Убедитесь, что всё работает

### Задание 5: Полный цикл

Выполните полный рабочий цикл:

1. `docker-compose up -d --build` -- запуск
2. Добавьте endpoint `/api/version` в main.py
3. Проверьте через curl или браузер
4. Подключитесь к БД, создайте таблицу
5. Запустите тесты: `docker-compose exec api pytest`
6. Посмотрите статус: `docker-compose ps`
7. Посмотрите потребление ресурсов: `docker stats`
8. `docker-compose down` -- остановка

---

## Что дальше

Поздравляю! Вы прошли весь раздел "Контейнеризация". Теперь вы умеете:

- Понимать, что такое Docker и зачем он нужен
- Писать Dockerfile для Python-приложений
- Описывать многоконтейнерные приложения в docker-compose.yml
- Эффективно работать с Docker в ежедневной разработке

### Обзор пройденного

| Урок | Файл | Что узнали |
|------|------|------------|
| Введение в Docker | `../05-containerization/01-docker-intro.md` | Образы, контейнеры, реестры, основные команды |
| Dockerfile | `../05-containerization/02-dockerfile.md` | Инструкции, слои, кэширование, multi-stage |
| Docker Compose | `../05-containerization/03-docker-compose.md` | Оркестрация, сети, тома, healthcheck |
| Рабочий процесс | `../05-containerization/04-development-workflow.md` | Hot-reload, отладка, миграции, тесты |

### Куда двигаться дальше

- **Оркестрация в облаке** -- Kubernetes, Docker Swarm (для деплоя на серверы)
- **CI/CD** -- GitHub Actions, GitLab CI (автоматизация тестов и деплоя)
- **Docker security** -- сканирование образов, secrets management
- **Мониторинг** -- Prometheus, Grafana (наблюдение за контейнерами)

Для проекта IsterApp вы теперь можете полностью работать с backend
через Docker, не устанавливая Python и PostgreSQL локально.

---

**Финальный совет:** Docker -- это инструмент, который быстро становится
привычкой. Первую неделю вы будете заглядывать в документацию на каждый шаг.
Через месяц `docker-compose up` и `docker-compose exec` будут набираться
автоматически. Через три месяца вы не сможете представить разработку без Docker.
Практикуйтесь каждый день -- и контейнеризация станет вашей второй натурой.
