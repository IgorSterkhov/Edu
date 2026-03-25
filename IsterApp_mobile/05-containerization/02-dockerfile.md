# Dockerfile -- инструкция для сборки образа

## Что вы узнаете

В этом уроке вы разберётесь:

- Что такое Dockerfile и зачем он нужен
- Все основные инструкции: FROM, WORKDIR, COPY, RUN, CMD, ENTRYPOINT и др.
- Разница между CMD и ENTRYPOINT
- Как работает .dockerignore
- Что такое multi-stage builds и зачем они нужны
- Лучшие практики написания Dockerfile
- Как устроен Dockerfile проекта IsterApp

К концу урока вы сможете написать Dockerfile для любого Python-приложения
и понимать, почему он написан именно так.

---

## Простыми словами

### Аналогия: рецепт блюда

Представьте, что вы хотите приготовить борщ. У вас есть **рецепт** --
пошаговая инструкция:

```
1. Возьмите кастрюлю на 5 литров          (FROM -- базовая "посуда")
2. Перейдите на кухню                     (WORKDIR -- рабочее место)
3. Положите в кастрюлю мясо и воду        (COPY -- добавить ингредиенты)
4. Варите 1 час                           (RUN -- выполнить действие)
5. Добавьте овощи                         (COPY -- ещё ингредиенты)
6. Варите 30 минут                        (RUN -- ещё действие)
7. При подаче добавьте сметану            (CMD -- финальное действие)
```

**Dockerfile -- это рецепт для Docker.** Пошаговая инструкция, по которой
Docker собирает образ: какую базу взять, что установить, что скопировать,
как запустить.

Имея рецепт, любой повар (любой компьютер) приготовит одно и то же блюдо
(создаст одинаковый образ).

---

## Как это работает

### Процесс сборки образа

Когда вы выполняете `docker build`, Docker читает Dockerfile и выполняет
инструкции **по порядку, сверху вниз**. Каждая инструкция создаёт новый
**слой** образа.

```
Dockerfile                        Образ (Image)

FROM python:3.12-slim     ──►    ┌────────────────────────┐
                                  │ Слой 1: python:3.12    │
                                  │ (базовый образ)        │
WORKDIR /app              ──►    ├────────────────────────┤
                                  │ Слой 2: mkdir /app     │
                                  │ (создать директорию)   │
COPY requirements.txt .   ──►    ├────────────────────────┤
                                  │ Слой 3: requirements   │
                                  │ (файл зависимостей)    │
RUN pip install -r ...    ──►    ├────────────────────────┤
                                  │ Слой 4: библиотеки     │
                                  │ (FastAPI, SQLAlchemy)  │
COPY . .                  ──►    ├────────────────────────┤
                                  │ Слой 5: код приложения │
                                  │ (app/, alembic/ и т.д.)│
CMD ["uvicorn", ...]      ──►    ├────────────────────────┤
                                  │ Метаданные: команда    │
                                  │ запуска                │
                                  └────────────────────────┘
```

**Ключевой принцип:** каждый слой кэшируется. Если инструкция и её контекст
не изменились -- Docker берёт слой из кэша, не выполняя инструкцию повторно.
Это делает повторные сборки **очень быстрыми**.

---

## Основные инструкции Dockerfile

### FROM -- базовый образ

`FROM` -- это первая инструкция в любом Dockerfile. Она задаёт **базовый образ**,
на основе которого строится ваш.

```dockerfile
# Полный образ Python (содержит компиляторы, dev-библиотеки)
# Размер: ~900 MB
FROM python:3.12

# Slim-версия (минимум, но есть apt-get)
# Размер: ~150 MB -- чаще всего используется!
FROM python:3.12-slim

# Alpine-версия (на базе Alpine Linux, ещё компактнее)
# Размер: ~50 MB, но могут быть проблемы с совместимостью
FROM python:3.12-alpine

# Конкретная версия (фиксация для воспроизводимости)
FROM python:3.12.1-slim-bookworm
```

**Как выбрать базовый образ:**

```
Нужна максимальная совместимость?  ──► python:3.12
Обычное приложение (90% случаев)?  ──► python:3.12-slim
Минимальный размер, готовы к проблемам? ──► python:3.12-alpine
```

Для IsterApp мы используем `python:3.12-slim` -- оптимальный баланс
между размером и совместимостью.

### WORKDIR -- рабочая директория

`WORKDIR` задаёт директорию, в которой будут выполняться последующие команды.
Если директория не существует, Docker создаст её автоматически.

```dockerfile
# Устанавливаем рабочую директорию
WORKDIR /app

# Теперь все команды выполняются в /app:
# COPY requirements.txt .    →  копирует в /app/requirements.txt
# RUN pip install ...        →  выполняется в /app
# CMD ["uvicorn", ...]       →  запускается из /app
```

**Почему не использовать `RUN cd /app`?** Потому что каждый `RUN` выполняется
в новом процессе, и `cd` не сохраняется между командами. `WORKDIR` сохраняется.

```dockerfile
# НЕПРАВИЛЬНО:
RUN cd /app           # cd действует только внутри этого RUN
RUN pip install ...   # выполняется в / (корне), а не в /app!

# ПРАВИЛЬНО:
WORKDIR /app          # все последующие команды в /app
RUN pip install ...   # выполняется в /app
```

### COPY -- копирование файлов

`COPY` копирует файлы с вашего компьютера внутрь образа.

```dockerfile
# Копировать файл в текущую рабочую директорию
COPY requirements.txt .

# Копировать файл с переименованием
COPY requirements.txt /app/deps.txt

# Копировать директорию
COPY app/ /app/app/

# Копировать всё из текущей директории
COPY . .

# Копировать с изменением владельца файлов
COPY --chown=appuser:appuser . .
```

**Важно:** COPY копирует файлы из **контекста сборки** (build context) --
директории, которую вы указываете в команде `docker build`.

```bash
# Контекст сборки -- текущая директория (.)
docker build -t myapp .
#                      ^ -- это контекст сборки

# Docker отправит ВСЕ файлы из этой директории демону Docker
# Поэтому .dockerignore так важен!
```

**COPY vs ADD:** Существует также инструкция `ADD`, которая умеет распаковывать
архивы и скачивать файлы по URL. Но рекомендуется использовать `COPY` --
она проще и предсказуемее. `ADD` нужен только для распаковки tar-архивов.

### RUN -- выполнение команд

`RUN` выполняет команду во время **сборки** образа. Результат сохраняется
как новый слой.

```dockerfile
# Установка системных пакетов
RUN apt-get update && apt-get install -y \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*
#   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
#   Очистка кэша apt -- уменьшает размер образа

# Установка Python-зависимостей
RUN pip install --no-cache-dir -r requirements.txt
#               ^^^^^^^^^^^^^^^
#               Не сохранять кэш pip -- уменьшает размер

# Создание пользователя
RUN useradd --create-home appuser
```

**Объединяйте связанные команды через `&&`:**

```dockerfile
# ПЛОХО: каждый RUN создаёт новый слой
RUN apt-get update
RUN apt-get install -y gcc
RUN rm -rf /var/lib/apt/lists/*
# = 3 слоя, причём первые два содержат кэш apt

# ХОРОШО: один RUN = один слой, кэш удалён в том же слое
RUN apt-get update && apt-get install -y gcc \
    && rm -rf /var/lib/apt/lists/*
# = 1 слой, чистый
```

### CMD vs ENTRYPOINT -- запуск приложения

Обе инструкции определяют, что запускается при старте контейнера.
Но работают по-разному.

#### CMD -- команда по умолчанию

`CMD` задаёт команду, которая запускается при `docker run`, если пользователь
не указал свою.

```dockerfile
# Форма exec (рекомендуется) -- запускает процесс напрямую
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]

# Форма shell -- запускает через /bin/sh -c
CMD uvicorn app.main:app --host 0.0.0.0 --port 8000
```

```bash
# CMD можно переопределить при запуске:
docker run myapp                           # запустит uvicorn (CMD)
docker run myapp python -c "print('Hi')"   # запустит python вместо CMD
```

#### ENTRYPOINT -- точка входа

`ENTRYPOINT` задаёт команду, которую **нельзя** просто так переопределить.
Аргументы из `docker run` **добавляются** к ENTRYPOINT.

```dockerfile
ENTRYPOINT ["python"]
CMD ["-c", "print('default')"]
```

```bash
docker run myapp                  # python -c "print('default')"
docker run myapp -c "print('Hi')" # python -c "print('Hi')"
docker run myapp script.py        # python script.py
```

#### Когда что использовать

```
┌─────────────────────────────────────────────────────────┐
│  Обычное приложение (API, сервис)  →  Используй CMD     │
│  Утилита/инструмент (python, psql) →  Используй         │
│                                       ENTRYPOINT + CMD  │
└─────────────────────────────────────────────────────────┘
```

Для IsterApp мы используем только `CMD` -- это проще и покрывает наши потребности.

#### Важно: exec-форма vs shell-форма

```dockerfile
# Exec-форма (РЕКОМЕНДУЕТСЯ):
CMD ["uvicorn", "app.main:app"]
# Процесс uvicorn запускается с PID 1
# Получает сигналы SIGTERM при docker stop
# Корректно завершается

# Shell-форма (ИЗБЕГАЙТЕ для CMD/ENTRYPOINT):
CMD uvicorn app.main:app
# Запускается как: /bin/sh -c "uvicorn app.main:app"
# PID 1 = sh, а не uvicorn
# uvicorn может не получить SIGTERM при docker stop
# Контейнер может "зависать" при остановке
```

### EXPOSE -- объявление порта

`EXPOSE` **документирует**, какой порт слушает приложение. Это **не пробрасывает**
порт -- для этого нужен `-p` при запуске.

```dockerfile
# Объявляем, что приложение слушает порт 8000
EXPOSE 8000
```

```bash
# EXPOSE сам по себе ничего не делает!
# Нужен -p для проброса:
docker run -p 8000:8000 myapp
#           ^^^^  ^^^^
#           хост  контейнер (тот, что в EXPOSE)
```

Зачем тогда EXPOSE? Он служит **документацией** для тех, кто использует ваш
образ, и используется некоторыми инструментами автоматически.

### ENV -- переменные окружения

`ENV` задаёт переменные окружения, которые будут доступны и при сборке,
и при запуске контейнера.

```dockerfile
# Одна переменная
ENV PYTHONUNBUFFERED=1

# Несколько переменных
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    APP_ENV=production
```

```
PYTHONUNBUFFERED=1        — Python не буферизирует вывод
                            (логи сразу видны в docker logs)

PYTHONDONTWRITEBYTECODE=1 — Python не создаёт .pyc файлы
                            (не засоряем контейнер)
```

**ENV vs ARG:**

```dockerfile
# ENV -- доступна при сборке И при запуске контейнера
ENV APP_ENV=production

# ARG -- доступна ТОЛЬКО при сборке, не видна в запущенном контейнере
ARG PYTHON_VERSION=3.12
FROM python:${PYTHON_VERSION}-slim
```

```bash
# Передача ARG при сборке:
docker build --build-arg PYTHON_VERSION=3.11 .

# Переопределение ENV при запуске:
docker run -e APP_ENV=development myapp
```

### VOLUME -- точки монтирования

`VOLUME` объявляет директорию внутри контейнера как том для хранения данных.

```dockerfile
# Объявляем том для данных
VOLUME /app/data

# При запуске контейнера Docker автоматически
# создаст анонимный том для этой директории
```

На практике чаще используют именованные тома в `docker-compose.yml`,
а не `VOLUME` в Dockerfile. Мы подробно рассмотрим тома в следующем уроке.

---

## .dockerignore -- что не копировать

Файл `.dockerignore` работает как `.gitignore` -- указывает, какие файлы
**не копировать** в образ при инструкции `COPY`.

**Зачем это нужно:**

1. **Безопасность** -- не копировать секреты (.env, ключи)
2. **Размер** -- не копировать ненужные файлы (node_modules, .git)
3. **Скорость сборки** -- меньше файлов в контексте = быстрее отправка демону
4. **Корректность** -- не перезаписывать файлы, установленные при RUN

```
Без .dockerignore:                С .dockerignore:

COPY . .                          COPY . .

Копирует:                         Копирует:
  app/                ✓ нужно       app/               ✓
  requirements.txt    ✓ нужно       requirements.txt   ✓
  .git/               ✗ 100 MB!     alembic/           ✓
  __pycache__/        ✗ мусор       Dockerfile         ✓
  .env                ✗ СЕКРЕТЫ!
  venv/               ✗ 500 MB!   Пропускает:
  .venv/              ✗ 500 MB!     .git/              ✗ ок
  node_modules/       ✗ 1 GB!       __pycache__/       ✗ ок
                                    .env               ✗ ок
                                    venv/              ✗ ок
```

### Пример .dockerignore для Python-проекта

```
# Системы контроля версий
.git
.gitignore

# Python
__pycache__
*.pyc
*.pyo
*.egg-info
dist
build

# Виртуальные окружения
venv
.venv
env

# IDE
.vscode
.idea
*.swp
*.swo

# Переменные окружения (СЕКРЕТЫ!)
.env
.env.*

# Docker (не нужен внутри образа)
Dockerfile
docker-compose.yml
docker-compose*.yml
.dockerignore

# Тесты (опционально, если не запускаете тесты в контейнере)
# tests/
# pytest.ini

# Документация
*.md
docs/
LICENSE
```

---

## Multi-stage builds -- многоэтапная сборка

### Проблема: "толстые" образы

При обычной сборке в образ попадает всё: компиляторы, dev-зависимости,
промежуточные файлы. Это увеличивает размер.

```dockerfile
# Обычный Dockerfile -- всё в одном слое
FROM python:3.12

# Устанавливаем компилятор для сборки библиотек
RUN apt-get update && apt-get install -y gcc libpq-dev

# Устанавливаем зависимости
COPY requirements.txt .
RUN pip install -r requirements.txt

# Копируем код
COPY . .

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0"]

# Итого: ~900 MB
# gcc и dev-библиотеки остаются в образе, хотя при запуске не нужны!
```

### Решение: multi-stage build

Идея: используем несколько этапов (stages). В первом этапе компилируем,
во втором -- берём только готовый результат.

```dockerfile
# ===== ЭТАП 1: Сборка (builder) =====
FROM python:3.12-slim AS builder

# Устанавливаем компилятор (нужен только для сборки)
RUN apt-get update && apt-get install -y \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*

# Устанавливаем зависимости в отдельную директорию
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt
#               ^^^^^^
#               Устанавливает в ~/.local/

# ===== ЭТАП 2: Финальный образ (runtime) =====
FROM python:3.12-slim AS runtime

# Копируем ТОЛЬКО установленные библиотеки из этапа builder
COPY --from=builder /root/.local /root/.local

# Убеждаемся, что библиотеки доступны
ENV PATH=/root/.local/bin:$PATH

WORKDIR /app
COPY . .

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]

# Итого: ~200 MB вместо ~900 MB!
# gcc и dev-библиотеки остались в builder и НЕ попали в финальный образ
```

**Как это работает:**

```
Этап 1 (builder):                Этап 2 (runtime):
┌────────────────────┐           ┌────────────────────┐
│ python:3.12-slim   │           │ python:3.12-slim   │
│ + gcc              │           │                    │
│ + libpq-dev        │    COPY   │ + библиотеки       │
│ + библиотеки       │ ────────► │   (из builder)     │
│   (установленные)  │ --from=   │ + код приложения   │
│                    │  builder  │                    │
│ ~600 MB            │           │ ~200 MB            │
│ (выбрасывается!)   │           │ (финальный образ!) │
└────────────────────┘           └────────────────────┘
```

Этап builder используется только для сборки и **не попадает в финальный образ**.

---

## Best practices: лучшие практики

### 1. Порядок инструкций для кэширования

Docker кэширует слои сверху вниз. Если слой изменился -- все слои ниже
пересобираются. Поэтому размещайте **редко меняющиеся** инструкции наверху,
а **часто меняющиеся** -- внизу.

```dockerfile
# ХОРОШО: зависимости редко меняются, код -- часто

FROM python:3.12-slim
WORKDIR /app

# Сначала копируем ТОЛЬКО файл зависимостей
COPY requirements.txt .

# Устанавливаем зависимости (кэшируется, пока requirements.txt не изменился)
RUN pip install --no-cache-dir -r requirements.txt

# Потом копируем код (меняется часто)
COPY . .

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```dockerfile
# ПЛОХО: код и зависимости копируются вместе

FROM python:3.12-slim
WORKDIR /app

# Копируем ВСЁ сразу
COPY . .

# При любом изменении кода pip install выполнится заново!
RUN pip install --no-cache-dir -r requirements.txt

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```
Сценарий: вы изменили один файл app/main.py

ХОРОШО (раздельное копирование):
  Слой 1: FROM python:3.12-slim     → из кэша ✓
  Слой 2: COPY requirements.txt     → из кэша ✓ (файл не менялся)
  Слой 3: RUN pip install           → из кэша ✓ (requirements.txt не менялся)
  Слой 4: COPY . .                  → ПЕРЕСБОРКА (файл изменился)
  Время: 2 секунды

ПЛОХО (всё вместе):
  Слой 1: FROM python:3.12-slim     → из кэша ✓
  Слой 2: COPY . .                  → ПЕРЕСБОРКА (файл изменился)
  Слой 3: RUN pip install           → ПЕРЕСБОРКА (предыдущий слой изменился)
  Время: 60 секунд (pip install заново!)
```

### 2. Один процесс на контейнер

Каждый контейнер должен запускать **один** процесс: веб-сервер, базу данных
или воркер. Не запускайте FastAPI и PostgreSQL в одном контейнере.

```
ПЛОХО:                             ХОРОШО:
┌───────────────────┐              ┌──────────┐  ┌──────────┐
│  Один контейнер   │              │ API      │  │   DB     │
│  ┌─────┐ ┌─────┐ │              │ (FastAPI)│  │(Postgres)│
│  │ API │ │ DB  │ │              └──────────┘  └──────────┘
│  └─────┘ └─────┘ │
│  Сложно масштаб.  │              Можно масштабировать
│  Сложно обновлять │              и обновлять независимо
└───────────────────┘
```

### 3. Non-root пользователь

По умолчанию контейнер запускается от root. Это небезопасно -- если
атакующий проникнет в контейнер, он получит root-доступ.

```dockerfile
FROM python:3.12-slim

WORKDIR /app

# Создаём пользователя без root-привилегий
RUN useradd --create-home --shell /bin/bash appuser

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Меняем владельца файлов
RUN chown -R appuser:appuser /app

# Переключаемся на непривилегированного пользователя
USER appuser

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 4. Минимизация количества слоёв

```dockerfile
# ПЛОХО: 3 слоя для установки пакетов
RUN apt-get update
RUN apt-get install -y gcc
RUN apt-get install -y libpq-dev

# ХОРОШО: 1 слой + очистка кэша
RUN apt-get update && apt-get install -y \
    gcc \
    libpq-dev \
    && rm -rf /var/lib/apt/lists/*
```

### 5. Используйте конкретные теги образов

```dockerfile
# ПЛОХО: latest может измениться в любой момент
FROM python:latest

# ПРИЕМЛЕМО: мажорная + минорная версия
FROM python:3.12-slim

# ЛУЧШЕ: полная версия с фиксацией дистрибутива
FROM python:3.12.1-slim-bookworm
```

---

## Пример из IsterApp

### Dockerfile проекта IsterApp

Вот реальный Dockerfile из проекта IsterApp для backend на FastAPI:

```dockerfile
FROM python:3.12-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . .

# Run the application
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
```

### Разбор по строкам

```dockerfile
FROM python:3.12-slim
```
Базовый образ -- Python 3.12 на Debian (slim-версия). Содержит:
- Python 3.12 с pip
- Минимальный набор системных библиотек
- Размер около 150 MB

```dockerfile
WORKDIR /app
```
Все последующие команды выполняются в `/app`. Docker создаст эту директорию,
если её нет.

```dockerfile
RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*
```
Устанавливаем gcc (компилятор C). Он нужен для компиляции некоторых
Python-библиотек (например, asyncpg требует C-расширения).
`rm -rf /var/lib/apt/lists/*` -- очищаем кэш apt для уменьшения размера.

```dockerfile
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
```
**Сначала** копируем только requirements.txt и устанавливаем зависимости.
Это ключевой приём для кэширования: пока requirements.txt не изменился,
Docker берёт этот слой из кэша. Зависимости IsterApp:

- fastapi, uvicorn -- веб-фреймворк и ASGI-сервер
- sqlalchemy, asyncpg -- ORM и драйвер PostgreSQL
- alembic -- миграции базы данных
- python-jose, passlib -- JWT-аутентификация
- pydantic -- валидация данных

```dockerfile
COPY . .
```
Копируем весь код приложения. Этот слой пересобирается при каждом
изменении кода -- но предыдущие слои (зависимости) берутся из кэша.

```dockerfile
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
```
Команда запуска:
- `uvicorn` -- ASGI-сервер для FastAPI
- `app.main:app` -- путь к FastAPI-приложению (файл `app/main.py`, объект `app`)
- `--host 0.0.0.0` -- слушать на всех интерфейсах (обязательно в Docker!)
- `--port 8000` -- порт приложения
- `--reload` -- автоматический перезапуск при изменении кода (для разработки)

### Сборка образа IsterApp

```bash
# Переходим в директорию backend
cd IsterApp/backend

# Собираем образ
docker build -t isterapp-api .

# -t isterapp-api = имя (тег) образа
# .               = контекст сборки (текущая директория)

# Вывод сборки:
# Step 1/7 : FROM python:3.12-slim
#  ---> abc123
# Step 2/7 : WORKDIR /app
#  ---> def456
# Step 3/7 : RUN apt-get update ...
#  ---> ghi789        (долго при первой сборке)
# Step 4/7 : COPY requirements.txt .
#  ---> jkl012
# Step 5/7 : RUN pip install ...
#  ---> mno345        (долго при первой сборке)
# Step 6/7 : COPY . .
#  ---> pqr678
# Step 7/7 : CMD ["uvicorn", ...]
#  ---> stu901
# Successfully built stu901
# Successfully tagged isterapp-api:latest

# Запускаем контейнер
docker run -d -p 8000:8000 --name isterapp isterapp-api

# API доступен на http://localhost:8000/docs
```

### Улучшенный Dockerfile для продакшена

Если бы мы готовили IsterApp к продакшену, Dockerfile выглядел бы так:

```dockerfile
# ===== Этап 1: Установка зависимостей =====
FROM python:3.12-slim AS builder

WORKDIR /app

RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

# ===== Этап 2: Финальный образ =====
FROM python:3.12-slim AS runtime

# Создаём непривилегированного пользователя
RUN useradd --create-home --shell /bin/bash appuser

WORKDIR /app

# Копируем зависимости из builder
COPY --from=builder /root/.local /home/appuser/.local
ENV PATH=/home/appuser/.local/bin:$PATH

# Переменные окружения Python
ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

# Копируем код приложения
COPY --chown=appuser:appuser . .

# Переключаемся на непривилегированного пользователя
USER appuser

EXPOSE 8000

# В продакшене НЕ используем --reload
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", \
     "--workers", "4"]
```

Отличия от dev-версии:
- Multi-stage build (gcc не попадает в финальный образ)
- Non-root пользователь (безопасность)
- Нет `--reload` (не нужен в продакшене)
- `--workers 4` (несколько воркеров для обработки запросов)
- EXPOSE 8000 (документация)

---

## Частые ошибки

### 1. COPY перед установкой зависимостей

```dockerfile
# ОШИБКА: pip install пересобирается при КАЖДОМ изменении кода
COPY . .
RUN pip install -r requirements.txt

# ПРАВИЛЬНО: сначала зависимости, потом код
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
```

### 2. Забытый .dockerignore

```bash
# Без .dockerignore:
docker build -t myapp .
# Sending build context to Docker daemon  1.2GB
#                                          ^^^^
# Отправляет .git, venv, node_modules -- огромный контекст!

# С .dockerignore:
# Sending build context to Docker daemon  5.4MB
# Быстро и чисто
```

### 3. Shell-форма CMD

```dockerfile
# ПЛОХО: shell-форма
CMD uvicorn app.main:app --host 0.0.0.0

# При docker stop контейнер "зависает" на 10 секунд
# (sh получает SIGTERM, но не передаёт его uvicorn)

# ХОРОШО: exec-форма
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0"]
```

### 4. --host 0.0.0.0 забыт

```dockerfile
# ОШИБКА: приложение слушает только localhost внутри контейнера
CMD ["uvicorn", "app.main:app", "--port", "8000"]
# Извне контейнера не подключиться!

# ПРАВИЛЬНО: слушаем на всех интерфейсах
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### 5. Секреты в образе

```dockerfile
# ОПАСНО: .env копируется в образ
COPY . .
# Файл .env с паролями теперь часть образа!
# Любой, кто получит образ, увидит ваши секреты

# ПРАВИЛЬНО: добавьте .env в .dockerignore
# И передавайте секреты через docker run -e или docker-compose
```

### 6. Использование latest

```dockerfile
# ОПАСНО: результат непредсказуем
FROM python:latest
# Сегодня это 3.12, через месяц -- 3.13
# Ваш код может сломаться

# ПРАВИЛЬНО: фиксируйте версию
FROM python:3.12-slim
```

---

## Практика

### Задание 1: Первый Dockerfile

Создайте простое Python-приложение и Dockerfile:

**app.py:**
```python
print("Hello from Docker!")
import sys
print(f"Python version: {sys.version}")
print(f"Platform: {sys.platform}")
```

**Dockerfile:**
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY app.py .
CMD ["python", "app.py"]
```

Соберите и запустите:
```bash
docker build -t hello-docker .
docker run hello-docker
```

### Задание 2: FastAPI в Docker

Создайте минимальное FastAPI-приложение в Docker:

**main.py:**
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def root():
    return {"message": "Hello from IsterApp!"}

@app.get("/health")
def health():
    return {"status": "ok"}
```

**requirements.txt:**
```
fastapi==0.109.0
uvicorn[standard]==0.27.0
```

Напишите Dockerfile самостоятельно. Подсказки:
- Базовый образ: python:3.12-slim
- Сначала COPY requirements.txt, потом RUN pip install
- Потом COPY остальной код
- CMD для запуска uvicorn
- Не забудьте --host 0.0.0.0

### Задание 3: Оптимизация кэширования

У вас есть Dockerfile:

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["python", "main.py"]
```

Вопросы:
1. Что не так с порядком инструкций?
2. Перепишите для оптимального кэширования
3. Создайте .dockerignore

### Задание 4: Multi-stage build

Возьмите Dockerfile из задания 2 и переделайте его в multi-stage build.
Сравните размеры образов:

```bash
docker build -t myapp:single -f Dockerfile.single .
docker build -t myapp:multi -f Dockerfile.multi .
docker images | grep myapp
```

### Задание 5: Сборка образа IsterApp

Перейдите в директорию `backend/` проекта IsterApp и соберите образ:

```bash
cd IsterApp/backend
docker build -t isterapp-api .
docker images | grep isterapp
```

Вопросы:
1. Какой размер получившегося образа?
2. Сколько слоёв? (`docker history isterapp-api`)
3. Сколько времени заняла первая сборка?
4. Измените любой файл в `app/` и соберите снова -- сколько теперь?

---

## Что дальше

Вы научились создавать Docker-образы с помощью Dockerfile. Но одного контейнера
мало -- IsterApp состоит из **двух** сервисов (API + PostgreSQL), и управлять
ими по отдельности неудобно.

| Следующая тема | Файл | Что узнаете |
|---------------|------|-------------|
| **Docker Compose** | `../05-containerization/03-docker-compose.md` | Как запустить API + БД одной командой |
| **Рабочий процесс** | `../05-containerization/04-development-workflow.md` | Ежедневная разработка с Docker |

**Рекомендация:** переходите к Docker Compose -- именно там Dockerfile
раскрывается во всей красе, когда вы собираете образ автоматически
в составе многоконтейнерного проекта.

---

**Совет:** не пытайтесь запомнить все инструкции Dockerfile сразу.
В 90% случаев вы будете использовать только FROM, WORKDIR, COPY, RUN и CMD.
Остальное -- по мере необходимости. Главное -- понимать принцип слоёв
и кэширования, и тогда ваши сборки будут быстрыми и компактными.
