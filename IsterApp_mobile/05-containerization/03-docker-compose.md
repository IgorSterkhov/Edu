# Docker Compose -- оркестрация контейнеров

## Что вы узнаете

В этом уроке вы разберётесь:

- Зачем нужен Docker Compose и какие проблемы он решает
- Как устроен файл docker-compose.yml
- Все ключевые директивы: services, build, image, ports, volumes, environment
- Как контейнеры общаются между собой через сети
- Порядок запуска и healthcheck
- Команды для управления: up, down, build, logs, exec
- Профили для разных конфигураций (dev, test, prod)
- Как устроен docker-compose.yml проекта IsterApp

К концу урока вы сможете описать многоконтейнерное приложение в одном файле
и управлять им одной командой.

---

## Простыми словами

### Аналогия: дирижёр оркестра

Представьте симфонический оркестр. В нём десятки музыкантов: скрипки, виолончели,
флейты, трубы, ударные. Каждый -- профессионал своего инструмента.

Но без **дирижёра** это просто группа людей, играющих каждый своё. Дирижёр
координирует: кто начинает первым, кто вступает потом, какой темп, какая
громкость. У дирижёра есть **партитура** -- документ, где расписано всё.

```
Без дирижёра (без Docker Compose):

  Терминал 1:                  Терминал 2:
  docker run -d \              docker run -d \
    --name db \                  --name api \
    -p 5432:5432 \               -p 8000:8000 \
    -e POSTGRES_USER=... \       -e DATABASE_URL=... \
    -e POSTGRES_PASSWORD=... \   --link db \
    -v pgdata:/var/lib/...  \    -v .:/app \
    postgres:16-alpine           isterapp-api

  Нужно помнить все параметры!
  Нужно запускать в правильном порядке!
  Нужно вручную создавать сети!

С дирижёром (с Docker Compose):

  docker-compose up

  Готово. Одна команда -- всё работает.
```

**Docker Compose -- это дирижёр ваших контейнеров.** А файл
`docker-compose.yml` -- это партитура.

### Зачем Docker Compose

Реальные приложения состоят из нескольких компонентов:

```
Типичное веб-приложение:

  ┌──────────┐     ┌──────────┐     ┌──────────┐
  │  Frontend│     │  Backend │     │ Database │
  │  (React) │────>│ (FastAPI)│────>│(Postgres)│
  └──────────┘     └──────────┘     └──────────┘
       │                │                │
     Порт 3000       Порт 8000       Порт 5432
```

Без Docker Compose для каждого компонента нужно:
1. Написать длинную команду `docker run` с десятками параметров
2. Запустить в правильном порядке (сначала БД, потом API)
3. Настроить сеть, чтобы контейнеры видели друг друга
4. Помнить, как остановить и удалить всё

Docker Compose решает все эти проблемы: один файл YAML описывает всё,
одна команда запускает всё.

---

## Как это работает

### Структура docker-compose.yml

Файл docker-compose.yml описывает три основных вещи:

```
docker-compose.yml
        │
        ├── services     — контейнеры (что запускать)
        │   ├── api      — первый сервис
        │   └── db       — второй сервис
        │
        ├── volumes      — тома (где хранить данные)
        │   └── postgres_data
        │
        └── networks     — сети (как контейнеры общаются)
            └── (создаётся автоматически)
```

### Минимальный пример

```yaml
# docker-compose.yml

version: '3.8'          # Версия формата файла

services:               # Секция сервисов (контейнеров)
  web:                  # Имя сервиса (вы выбираете сами)
    image: nginx:alpine # Какой образ использовать
    ports:
      - "80:80"         # Проброс портов (хост:контейнер)
```

Запуск:
```bash
docker-compose up       # Запустить (в переднем плане)
docker-compose up -d    # Запустить в фоне (detached)
docker-compose down     # Остановить и удалить
```

---

## Директивы docker-compose.yml

### services -- определение сервисов

Каждый сервис -- это контейнер. Имя сервиса вы выбираете сами.

```yaml
services:
  api:        # ← имя сервиса (ваш выбор)
    ...

  db:         # ← ещё один сервис
    ...

  redis:      # ← третий сервис
    ...
```

Имя сервиса используется для:
- Обращения к контейнеру по имени в сети (`db`, `api`, `redis`)
- Команд Docker Compose (`docker-compose logs api`)
- Имени контейнера по умолчанию (`проект_api_1`)

### build vs image

Два способа указать, что запускать:

```yaml
services:
  # Способ 1: Готовый образ из Docker Hub
  db:
    image: postgres:16-alpine

  # Способ 2: Собрать из Dockerfile
  api:
    build: .                    # Путь к директории с Dockerfile
    # Или более подробно:
    build:
      context: .                # Контекст сборки
      dockerfile: Dockerfile    # Имя Dockerfile (если не стандартное)
      args:                     # Аргументы сборки (ARG в Dockerfile)
        PYTHON_VERSION: "3.12"
```

```
image: postgres:16-alpine
  → Docker скачает готовый образ PostgreSQL

build: .
  → Docker соберёт образ из Dockerfile в текущей директории
```

### ports -- проброс портов

Порты позволяют получить доступ к сервису **извне** Docker.

```yaml
services:
  api:
    ports:
      - "8000:8000"     # хост:контейнер
      #   ^^^^  ^^^^
      #   │     │
      #   │     └── Порт ВНУТРИ контейнера
      #   └──────── Порт на ВАШЕМ компьютере

      - "8001:8000"     # Можно использовать другой порт на хосте!
      # localhost:8001 → контейнер:8000

  db:
    ports:
      - "5432:5432"     # PostgreSQL доступен с хост-машины
```

```
Ваш компьютер (хост):              Контейнеры:

  localhost:8000 ──────────────────► api:8000 (FastAPI)
  localhost:5432 ──────────────────► db:5432  (PostgreSQL)
```

**Важно:** если не указать `ports`, сервис будет доступен **только** другим
контейнерам в той же сети, но не с хост-машины. Иногда это то, что нужно
(например, для БД, к которой обращается только backend).

### volumes -- монтирование томов

Тома решают две задачи:

1. **Сохранение данных** -- данные БД не теряются при удалении контейнера
2. **Разработка** -- изменения кода сразу видны в контейнере (hot-reload)

```yaml
services:
  api:
    volumes:
      # Bind mount: директория хоста → директория контейнера
      - .:/app
      # Текущая директория (.) монтируется как /app в контейнере
      # Изменили файл на хосте → файл обновился в контейнере
      # Это даёт HOT-RELOAD при разработке!

  db:
    volumes:
      # Named volume: именованный том
      - postgres_data:/var/lib/postgresql/data
      # Данные PostgreSQL хранятся в именованном томе
      # Том сохраняется даже при docker-compose down

volumes:
  # Объявление именованных томов
  postgres_data:
    # Docker сам управляет этим томом
```

```
Bind mount (для кода):              Named volume (для данных):

Ваш компьютер:                      Docker управляет:
  /home/user/project/               /var/lib/docker/volumes/
  ├── app/                              postgres_data/
  │   ├── main.py ◄──── синхронизация ────►  data/
  │   └── models.py                          ...
  └── ...

  Вы редактируете код                 Docker сохраняет данные
  в своём редакторе,                  между перезапусками,
  контейнер видит изменения          вы не трогаете эти файлы
```

**Типы томов:**

| Тип | Синтаксис | Использование |
|-----|-----------|---------------|
| Bind mount | `./path:/container/path` | Код, конфиги (разработка) |
| Named volume | `volume_name:/container/path` | Данные БД, кэши |
| Anonymous volume | `/container/path` | Временные данные |

### environment -- переменные окружения

Переменные окружения -- основной способ конфигурации контейнеров.

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      # Способ 1: ключ-значение
      POSTGRES_USER: isterapp
      POSTGRES_PASSWORD: isterapp_secret
      POSTGRES_DB: isterapp

  api:
    build: .
    environment:
      # Способ 2: список (как в docker run -e)
      - DATABASE_URL=postgresql+asyncpg://isterapp:isterapp_secret@db:5432/isterapp
      - SECRET_KEY=your-super-secret-key
      - DEBUG=true
```

**Чтение из .env файла:**

```yaml
services:
  api:
    build: .
    env_file:
      - .env           # Читать переменные из файла .env
```

Файл `.env`:
```
DATABASE_URL=postgresql+asyncpg://isterapp:isterapp_secret@db:5432/isterapp
SECRET_KEY=change-me-in-production
DEBUG=true
```

**Что лучше?** Для разработки -- `environment` прямо в docker-compose.yml
(всё видно в одном файле). Для продакшена -- `env_file` с .env
(секреты не хранятся в коде, .env добавлен в .gitignore).

### depends_on -- порядок запуска

`depends_on` указывает, что один сервис зависит от другого.

```yaml
services:
  db:
    image: postgres:16-alpine

  api:
    build: .
    depends_on:
      - db              # api запустится ПОСЛЕ db
```

**Но есть подвох!** `depends_on` гарантирует только то, что контейнер db
**запущен**, а не то, что PostgreSQL **готов принимать соединения**.

```
Что происходит:

  1. docker-compose up
  2. Запускается контейнер db
  3. PostgreSQL внутри db начинает инициализацию (5-10 секунд)
  4. Запускается контейнер api (db уже "запущен"!)
  5. api пытается подключиться к db
  6. ОШИБКА! PostgreSQL ещё не готов!
```

Решение -- `healthcheck` (см. ниже).

### networks -- сети для коммуникации

Docker Compose **автоматически** создаёт сеть для всех сервисов.
Контейнеры могут обращаться друг к другу **по имени сервиса**.

```yaml
services:
  api:
    build: .
    environment:
      # Обращаемся к БД по имени сервиса "db"
      DATABASE_URL: postgresql://user:pass@db:5432/mydb
      #                                    ^^
      #                                    Имя сервиса = хост в сети!

  db:
    image: postgres:16-alpine
```

```
Автоматическая сеть Docker Compose:

┌─────────────────────────────────────────────┐
│            myproject_default (сеть)          │
│                                             │
│  ┌──────────────┐     ┌──────────────┐     │
│  │     api      │────>│      db      │     │
│  │              │     │              │     │
│  │ db:5432      │     │ 5432         │     │
│  │ (DNS-имя)    │     │ (порт)       │     │
│  └──────────────┘     └──────────────┘     │
│                                             │
└─────────────────────────────────────────────┘

api может обратиться к db по имени "db"
db может обратиться к api по имени "api"
```

**Вам не нужно создавать сети вручную** для большинства случаев.
Docker Compose делает это автоматически.

Если всё же нужна кастомная сеть:

```yaml
services:
  api:
    networks:
      - backend_net

  db:
    networks:
      - backend_net

  frontend:
    networks:
      - frontend_net

networks:
  backend_net:     # api и db видят друг друга
  frontend_net:    # frontend изолирован от db
```

### healthcheck -- проверка здоровья

`healthcheck` определяет, как Docker проверяет, **действительно ли** сервис
готов к работе.

```yaml
services:
  db:
    image: postgres:16-alpine
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U isterapp"]
      #      ^^^^^^^^^^^   ^^^^^^^^^^^^^^^^^^^^^^^
      #      Формат        Команда проверки
      #      команды       (pg_isready -- утилита PostgreSQL)
      interval: 5s         # Проверять каждые 5 секунд
      timeout: 5s          # Таймаут одной проверки
      retries: 5           # Сколько попыток перед статусом "unhealthy"
      start_period: 10s    # Время на инициализацию перед первой проверкой

  api:
    build: .
    depends_on:
      db:
        condition: service_healthy   # Ждать, пока db станет healthy!
```

```
Что происходит с healthcheck:

  1. docker-compose up
  2. Запускается контейнер db
  3. Docker ждёт start_period (10 сек)
  4. Docker выполняет pg_isready каждые 5 сек
  5. pg_isready возвращает успех → db = "healthy"
  6. ТЕПЕРЬ запускается контейнер api
  7. api подключается к db → УСПЕХ!
```

**Типичные healthcheck-команды:**

```yaml
# PostgreSQL
test: ["CMD-SHELL", "pg_isready -U username"]

# MySQL
test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]

# Redis
test: ["CMD", "redis-cli", "ping"]

# HTTP-сервис (FastAPI)
test: ["CMD-SHELL", "curl -f http://localhost:8000/health || exit 1"]

# Простая проверка TCP-порта
test: ["CMD-SHELL", "nc -z localhost 5432"]
```

---

## Команды Docker Compose

### Основные команды

```bash
# Запуск всех сервисов (в переднем плане, с логами)
docker-compose up

# Запуск в фоновом режиме
docker-compose up -d

# Запуск с пересборкой образов
docker-compose up --build

# Запуск конкретного сервиса (и его зависимостей)
docker-compose up api
# Запустит db (зависимость) и api

# Остановить и удалить контейнеры
docker-compose down

# Остановить, удалить контейнеры И тома (ОСТОРОЖНО: удалит данные БД!)
docker-compose down -v
```

### Просмотр состояния

```bash
# Список запущенных сервисов
docker-compose ps

# NAME            STATUS       PORTS
# isterapp_api    Up           0.0.0.0:8000->8000/tcp
# isterapp_db     Up (healthy) 0.0.0.0:5432->5432/tcp

# Логи всех сервисов
docker-compose logs

# Логи конкретного сервиса в реальном времени
docker-compose logs -f api
# -f = follow (следить за новыми записями)

# Логи с временными метками
docker-compose logs -f --timestamps api

# Последние 100 строк логов
docker-compose logs --tail 100 api
```

### Выполнение команд в контейнере

```bash
# Открыть bash в контейнере api
docker-compose exec api bash

# Выполнить команду в контейнере db
docker-compose exec db psql -U isterapp -d isterapp

# Запустить миграции Alembic в контейнере api
docker-compose exec api alembic upgrade head

# Запустить тесты
docker-compose exec api pytest
```

### Сборка и управление

```bash
# Пересобрать образы (без запуска)
docker-compose build

# Пересобрать конкретный сервис
docker-compose build api

# Пересобрать без кэша (чистая сборка)
docker-compose build --no-cache

# Остановить сервисы (без удаления контейнеров)
docker-compose stop

# Запустить ранее остановленные сервисы
docker-compose start

# Перезапустить сервис
docker-compose restart api

# Масштабирование (запуск нескольких экземпляров)
docker-compose up -d --scale api=3
# Запустит 3 экземпляра api
```

### Очистка

```bash
# Удалить контейнеры, сети
docker-compose down

# Удалить контейнеры, сети И тома с данными
docker-compose down -v

# Удалить контейнеры, сети, тома И образы
docker-compose down -v --rmi all
```

---

## Profiles -- разные конфигурации

Иногда нужны разные настройки для разных ситуаций: разработка, тестирование,
продакшен.

### Способ 1: Profiles (встроенные в Compose)

```yaml
services:
  api:
    build: .
    ports:
      - "8000:8000"

  db:
    image: postgres:16-alpine

  # Сервис для тестов -- запускается только с профилем "test"
  test:
    build: .
    command: pytest
    profiles:
      - test            # Не запускается по умолчанию!

  # Adminer для просмотра БД -- только для разработки
  adminer:
    image: adminer
    ports:
      - "8080:8080"
    profiles:
      - dev             # Не запускается по умолчанию!
```

```bash
# Обычный запуск (api + db)
docker-compose up

# Запуск с профилем dev (api + db + adminer)
docker-compose --profile dev up

# Запуск тестов (api + db + test)
docker-compose --profile test up

# Несколько профилей
docker-compose --profile dev --profile test up
```

### Способ 2: Несколько файлов Compose

```bash
# Базовый файл
# docker-compose.yml

# Переопределение для разработки
# docker-compose.dev.yml

# Переопределение для продакшена
# docker-compose.prod.yml
```

**docker-compose.yml** (базовый):
```yaml
services:
  api:
    build: .
    environment:
      DATABASE_URL: postgresql+asyncpg://user:pass@db:5432/mydb

  db:
    image: postgres:16-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

**docker-compose.dev.yml** (переопределение для разработки):
```yaml
services:
  api:
    volumes:
      - .:/app            # Hot-reload
    environment:
      DEBUG: "true"
    command: uvicorn app.main:app --host 0.0.0.0 --reload

  db:
    ports:
      - "5432:5432"       # Доступ к БД с хоста (для отладки)
```

**docker-compose.prod.yml** (переопределение для продакшена):
```yaml
services:
  api:
    command: uvicorn app.main:app --host 0.0.0.0 --workers 4
    environment:
      DEBUG: "false"
    # Нет volumes (код в образе, не монтируется)
    # Нет --reload
```

```bash
# Разработка: базовый + dev
docker-compose -f docker-compose.yml -f docker-compose.dev.yml up

# Продакшен: базовый + prod
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up

# Или через переменную окружения:
export COMPOSE_FILE=docker-compose.yml:docker-compose.dev.yml
docker-compose up
```

---

## Пример из IsterApp

### docker-compose.yml проекта IsterApp

Вот реальный docker-compose.yml из проекта IsterApp:

```yaml
version: '3.8'

services:
  db:
    image: postgres:16-alpine
    container_name: isterapp_db
    environment:
      POSTGRES_USER: isterapp
      POSTGRES_PASSWORD: isterapp_secret
      POSTGRES_DB: isterapp
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U isterapp"]
      interval: 5s
      timeout: 5s
      retries: 5

  api:
    build: .
    container_name: isterapp_api
    environment:
      DATABASE_URL: postgresql+asyncpg://isterapp:isterapp_secret@db:5432/isterapp
      SECRET_KEY: your-super-secret-key-change-in-production
      DEBUG: "true"
    volumes:
      - .:/app
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy

volumes:
  postgres_data:
```

### Подробный разбор

#### Сервис db (PostgreSQL)

```yaml
  db:
    image: postgres:16-alpine
    # Готовый образ PostgreSQL 16 на Alpine Linux
    # Alpine -- минималистичный Linux (~5 MB), образ компактный

    container_name: isterapp_db
    # Фиксированное имя контейнера
    # Без этого Docker Compose назовёт его backend_db_1

    environment:
      POSTGRES_USER: isterapp
      # Пользователь БД (PostgreSQL создаст его автоматически)

      POSTGRES_PASSWORD: isterapp_secret
      # Пароль пользователя
      # В продакшене использовать env_file или Docker secrets!

      POSTGRES_DB: isterapp
      # Имя базы данных (создаётся автоматически при первом запуске)

    volumes:
      - postgres_data:/var/lib/postgresql/data
      # Именованный том: данные БД сохраняются между перезапусками
      # /var/lib/postgresql/data -- стандартная директория PostgreSQL
      # Без этого тома данные теряются при docker-compose down!

    ports:
      - "5432:5432"
      # Проброс порта: можно подключиться к БД с хоста
      # Полезно для отладки через pgAdmin, DBeaver и т.д.

    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U isterapp"]
      # pg_isready -- утилита PostgreSQL, проверяет готовность
      interval: 5s     # Проверять каждые 5 секунд
      timeout: 5s      # Таймаут проверки
      retries: 5       # 5 попыток перед статусом "unhealthy"
```

#### Сервис api (FastAPI)

```yaml
  api:
    build: .
    # Собрать образ из Dockerfile в текущей директории
    # Docker выполнит все инструкции из Dockerfile

    container_name: isterapp_api
    # Фиксированное имя контейнера

    environment:
      DATABASE_URL: postgresql+asyncpg://isterapp:isterapp_secret@db:5432/isterapp
      #             ^^^^^^^^^^^^^^^^^    ^^^^^^^^ ^^^^^^^^^^^^^^^ ^^
      #             Драйвер              Пользов. Пароль          Хост = имя сервиса!
      #             (asyncpg для async)
      #
      # Обратите внимание: хост = "db" (имя сервиса), НЕ "localhost"!
      # Docker Compose создаёт DNS-запись для каждого сервиса

      SECRET_KEY: your-super-secret-key-change-in-production
      # Ключ для JWT-токенов

      DEBUG: "true"
      # Режим отладки

    volumes:
      - .:/app
      # Bind mount: текущая директория (backend/) → /app в контейнере
      # Изменения кода на хосте → мгновенно видны в контейнере
      # + в Dockerfile CMD включён --reload → uvicorn перезапустится
      # = HOT-RELOAD при разработке!

    ports:
      - "8000:8000"
      # API доступен на http://localhost:8000
      # Swagger UI: http://localhost:8000/docs

    depends_on:
      db:
        condition: service_healthy
      # api запустится ТОЛЬКО когда db будет в статусе healthy
      # Т.е. когда pg_isready вернёт успех
      # Без этого api может стартовать раньше, чем PostgreSQL готова
```

#### Секция volumes

```yaml
volumes:
  postgres_data:
    # Объявление именованного тома
    # Docker создаст его автоматически при первом запуске
    # Данные сохраняются в /var/lib/docker/volumes/backend_postgres_data/
    # Том НЕ удаляется при docker-compose down (только при down -v)
```

### Визуализация архитектуры IsterApp

```
┌─────────────────────────────────────────────────────────┐
│                Docker Compose Network                    │
│               (backend_default)                          │
│                                                          │
│  ┌─────────────────────┐    ┌─────────────────────────┐ │
│  │   isterapp_api      │    │    isterapp_db           │ │
│  │                     │    │                          │ │
│  │   FastAPI + uvicorn │───>│    PostgreSQL 16         │ │
│  │                     │    │                          │ │
│  │   Port: 8000        │    │    Port: 5432            │ │
│  │                     │    │                          │ │
│  │   Volume:           │    │    Volume:               │ │
│  │   .:/app (code)     │    │    postgres_data         │ │
│  │                     │    │    (named volume)        │ │
│  └──────────┬──────────┘    └──────────┬──────────────┘ │
│             │                          │                 │
└─────────────┼──────────────────────────┼─────────────────┘
              │                          │
         localhost:8000             localhost:5432
              │                          │
    ┌─────────┴─────────┐    ┌──────────┴──────────┐
    │   Браузер          │    │   DBeaver / pgAdmin  │
    │   Swagger UI       │    │   (опционально)      │
    │   Flutter app      │    │                      │
    └────────────────────┘    └─────────────────────┘
```

---

## Частые ошибки

### 1. "db" вместо "localhost" в DATABASE_URL

```yaml
# ОШИБКА: localhost не работает внутри контейнера!
DATABASE_URL: postgresql://user:pass@localhost:5432/mydb
# Контейнер api ищет PostgreSQL на СВОЁМ localhost -- там ничего нет

# ПРАВИЛЬНО: имя сервиса из docker-compose.yml
DATABASE_URL: postgresql://user:pass@db:5432/mydb
#                                    ^^
#                                    Имя сервиса = хост!
```

### 2. Потеря данных БД при docker-compose down -v

```bash
# ОСТОРОЖНО: -v удаляет тома с данными!
docker-compose down -v
# Все данные PostgreSQL УДАЛЕНЫ!

# Безопасная остановка (тома сохраняются):
docker-compose down
# Данные в postgres_data на месте
```

### 3. Забыли пересобрать образ после изменения Dockerfile

```bash
# ПРОБЛЕМА: вы изменили Dockerfile или requirements.txt
# Но docker-compose up использует старый образ!

# РЕШЕНИЕ: добавьте --build
docker-compose up --build

# Или пересоберите отдельно:
docker-compose build api
docker-compose up
```

### 4. Порт уже занят

```bash
# ОШИБКА:
# Bind for 0.0.0.0:5432 failed: port is already allocated

# Причина: на вашем компьютере уже запущен PostgreSQL (или другой контейнер)

# Решение 1: остановить локальный PostgreSQL
sudo systemctl stop postgresql

# Решение 2: изменить порт в docker-compose.yml
ports:
  - "5433:5432"    # Используем порт 5433 на хосте
```

### 5. Файлы не обновляются в контейнере (Windows)

```yaml
# На Windows bind mounts могут работать медленно или не замечать изменения

# Решение 1: Убедитесь, что проект в WSL2 файловой системе
# Работайте в /home/user/projects/, НЕ в /mnt/c/Users/...

# Решение 2: Добавьте polling для uvicorn
# В docker-compose.yml:
command: uvicorn app.main:app --host 0.0.0.0 --reload --reload-dir /app
```

### 6. depends_on без healthcheck

```yaml
# ПРОБЛЕМА: api стартует раньше, чем БД готова
depends_on:
  - db                  # Только порядок запуска контейнеров!

# РЕШЕНИЕ: добавьте healthcheck в db и condition в api
depends_on:
  db:
    condition: service_healthy
```

### 7. Неправильный контекст build

```yaml
# ОШИБКА: Docker не находит Dockerfile
api:
  build: ./backend     # Ищет Dockerfile в ./backend/
  # Но Dockerfile в текущей директории!

# ПРАВИЛЬНО: укажите context и dockerfile
api:
  build:
    context: .
    dockerfile: Dockerfile
```

---

## Практика

### Задание 1: Первый docker-compose.yml

Создайте файл, запускающий Nginx:

```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
```

```bash
docker-compose up -d
# Откройте http://localhost:8080 в браузере
docker-compose down
```

### Задание 2: Два сервиса

Добавьте Redis к Nginx:

```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"

  cache:
    image: redis:7-alpine
    ports:
      - "6379:6379"
```

```bash
docker-compose up -d
docker-compose ps         # Оба сервиса запущены?
docker-compose logs cache # Логи Redis
docker-compose exec cache redis-cli PING
# Ответ: PONG
docker-compose down
```

### Задание 3: Запуск IsterApp

Перейдите в директорию `backend/` проекта IsterApp и запустите:

```bash
cd IsterApp/backend
docker-compose up --build
```

Задания:
1. Откройте http://localhost:8000/docs -- видите Swagger UI?
2. В другом терминале: `docker-compose ps` -- оба сервиса healthy?
3. `docker-compose logs -f api` -- что в логах?
4. `docker-compose exec db psql -U isterapp -d isterapp` -- подключились к БД?
5. `docker-compose down` -- всё остановлено?
6. `docker-compose up -d` -- запустите снова, данные на месте?

### Задание 4: Добавьте Adminer

Добавьте в docker-compose.yml сервис для веб-интерфейса к БД:

```yaml
  adminer:
    image: adminer
    ports:
      - "8080:8080"
    depends_on:
      - db
```

Запустите и откройте http://localhost:8080. Подключитесь к БД:
- System: PostgreSQL
- Server: db
- Username: isterapp
- Password: isterapp_secret
- Database: isterapp

### Задание 5: Свой docker-compose.yml с нуля

Напишите docker-compose.yml для такой архитектуры:
- Python API (build из Dockerfile)
- PostgreSQL (готовый образ)
- Redis (готовый образ)

Требования:
- API зависит от PostgreSQL и Redis
- PostgreSQL использует healthcheck
- Данные PostgreSQL сохраняются в именованном томе
- Код API монтируется через bind mount
- Все сервисы в одной сети (автоматически)

---

## Что дальше

Вы научились описывать многоконтейнерное приложение и управлять им.
Теперь пора узнать, как эффективно работать с Docker каждый день.

| Следующая тема | Файл | Что узнаете |
|---------------|------|-------------|
| **Рабочий процесс** | `../05-containerization/04-development-workflow.md` | Полный цикл разработки: от клонирования до деплоя |

**Рекомендация:** следующий урок -- самый практический. Он покажет,
как использовать Docker Compose в ежедневной работе: hot-reload, отладка,
миграции, тесты, решение типичных проблем.

---

**Совет:** держите docker-compose.yml максимально простым. Добавляйте
сложности (profiles, multiple files, custom networks) только когда
в них появится реальная потребность. Для большинства проектов на этапе
разработки достаточно одного файла с двумя-тремя сервисами.
