# PostgreSQL -- мощная реляционная СУБД

## Что вы узнаете

После прочтения этой главы вы будете:

- Понимать, чем PostgreSQL отличается от MySQL и SQLite
- Уметь устанавливать и подключаться к PostgreSQL
- Знать уникальные типы данных: JSONB, ARRAY, UUID, ENUM
- Понимать транзакции и свойства ACID
- Разбираться в уровнях изоляции транзакций
- Уметь создавать представления (views), функции и триггеры
- Мониторить производительность базы данных
- Видеть, как PostgreSQL настроен в реальном проекте IsterApp

---

## Простыми словами

### PostgreSQL -- это швейцарский нож среди баз данных

Представьте, что вам нужно построить дом. У вас есть выбор:

- **SQLite** -- это молоток. Простой, лёгкий, всегда под рукой. Отлично подходит
  для мелких работ (мобильное приложение, прототип). Но дом им не построишь.

- **MySQL** -- это набор электроинструментов. Мощнее молотка, широко
  распространён, много мастеров умеют с ним работать. Но для сложных конструкций
  иногда не хватает возможностей.

- **PostgreSQL** -- это профессиональная мастерская. Есть всё: от простых
  инструментов до станков с ЧПУ. Можно построить что угодно. Чуть сложнее в
  освоении, но зато не упрёшься в потолок возможностей.

```
    Сравнение СУБД:

    Возможности
    ^
    |                              PostgreSQL
    |                         ****
    |                    ****
    |               ****     MySQL
    |          ****     ****
    |     ****     ****
    |****     ****         SQLite
    |    ****         ****
    |              ****
    +---------------------------------> Простота
```

### Почему мы выбрали PostgreSQL для IsterApp?

1. **JSONB** -- можно хранить JSON прямо в базе (пригодится для настроек)
2. **ARRAY** -- массивы как тип столбца (дни недели в расписании)
3. **Надёжность** -- ACID-гарантии из коробки
4. **Масштабируемость** -- от 1 до миллионов пользователей
5. **Бесплатность** -- открытый исходный код, никаких лицензий

---

## Как это работает

### Сравнение СУБД

```
+------------------+-------------+-------------+----------------+
| Критерий         | SQLite      | MySQL       | PostgreSQL     |
+------------------+-------------+-------------+----------------+
| Тип              | Встроенная  | Клиент-     | Клиент-        |
|                  | (файл)      | сервер      | сервер         |
+------------------+-------------+-------------+----------------+
| Хранение         | Один файл   | На сервере  | На сервере     |
+------------------+-------------+-------------+----------------+
| Многопоточность  | Ограничена  | Да          | Да             |
+------------------+-------------+-------------+----------------+
| JSONB            | Нет         | JSON (текст)| JSONB (бинарн.)|
+------------------+-------------+-------------+----------------+
| Массивы          | Нет         | Нет         | Да             |
+------------------+-------------+-------------+----------------+
| Полнотекстовый   | FTS5        | Да          | Да (tsvector)  |
| поиск            | (расширение)|             |                |
+------------------+-------------+-------------+----------------+
| Транзакции       | Базовые     | InnoDB: да  | Полные ACID    |
+------------------+-------------+-------------+----------------+
| Подходит для     | Мобильные   | Веб-        | Любые проекты  |
|                  | приложения, | приложения, | от стартапа    |
|                  | прототипы   | CMS         | до энтерпрайза |
+------------------+-------------+-------------+----------------+
```

### Архитектура PostgreSQL

```
    Клиенты (ваше приложение, psql, DBeaver)
         |          |          |
         v          v          v
    +----------------------------------+
    |     PostgreSQL сервер            |
    |                                  |
    |  +----------------------------+  |
    |  | Postmaster (главный процесс)| |
    |  +----------------------------+  |
    |       |        |        |        |
    |       v        v        v        |
    |  +--------+--------+--------+   |
    |  |Backend |Backend |Backend |   |  <-- По одному процессу
    |  |Process |Process |Process |   |      на каждое подключение
    |  +--------+--------+--------+   |
    |       |        |        |        |
    |       v        v        v        |
    |  +----------------------------+  |
    |  |     Shared Memory          |  |
    |  |  (shared_buffers, WAL)     |  |
    |  +----------------------------+  |
    |              |                   |
    +--------------|-------------------+
                   v
    +----------------------------+
    |    Файлы на диске          |
    |  /var/lib/postgresql/data  |
    +----------------------------+
```

### Установка и подключение

**Вариант 1: Docker (рекомендуется для разработки)**

```bash
# Запустить PostgreSQL в Docker-контейнере
docker run -d \
    --name postgres_dev \
    -e POSTGRES_USER=isterapp \
    -e POSTGRES_PASSWORD=isterapp_secret \
    -e POSTGRES_DB=isterapp \
    -p 5432:5432 \
    postgres:16-alpine

# Подключиться через psql
docker exec -it postgres_dev psql -U isterapp
```

**Вариант 2: Установка на систему**

```bash
# Ubuntu/Debian
sudo apt update && sudo apt install postgresql postgresql-client

# macOS (через Homebrew)
brew install postgresql@16

# Windows: скачать установщик с postgresql.org
```

**Подключение через psql (командная строка):**

```bash
# Формат: psql -h хост -p порт -U пользователь -d база_данных
psql -h localhost -p 5432 -U isterapp -d isterapp

# Или через connection string (URI):
psql "postgresql://isterapp:isterapp_secret@localhost:5432/isterapp"
```

**Полезные команды psql:**

```
\l              -- список баз данных
\dt             -- список таблиц
\d users        -- структура таблицы users
\di             -- список индексов
\df             -- список функций
\conninfo       -- информация о подключении
\timing         -- включить измерение времени запросов
\q              -- выход
```

**GUI-клиенты:**
- **DBeaver** -- бесплатный, универсальный (рекомендуется)
- **pgAdmin** -- официальный клиент PostgreSQL
- **DataGrip** -- от JetBrains (платный, но мощный)
- **TablePlus** -- красивый и простой (macOS/Windows)

---

## Примеры

### Уникальные типы данных PostgreSQL

#### SERIAL и BIGSERIAL -- автоинкремент

```sql
-- SERIAL: автоматически увеличивающееся целое число (1, 2, 3...)
CREATE TABLE users (
    id SERIAL PRIMARY KEY  -- PostgreSQL сам создаёт последовательность
);

-- Эквивалент:
CREATE SEQUENCE users_id_seq;
CREATE TABLE users (
    id INTEGER PRIMARY KEY DEFAULT nextval('users_id_seq')
);

-- BIGSERIAL: для таблиц с очень большим количеством записей
-- (более 2 миллиардов -- INTEGER не хватит)
CREATE TABLE events (
    id BIGSERIAL PRIMARY KEY
);
```

#### UUID -- универсальный уникальный идентификатор

```sql
-- UUID: 128-битный идентификатор, уникальный во всей вселенной
-- Пример: '550e8400-e29b-41d4-a716-446655440000'
-- Зачем? Безопасно генерировать на клиенте, не раскрывает количество записей

-- Включаем расширение для генерации UUID
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE api_keys (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id INTEGER REFERENCES users(id),
    key_name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

-- При INSERT id сгенерируется автоматически:
INSERT INTO api_keys (user_id, key_name) VALUES (1, 'Mobile App');
-- id = 'a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11' (автоматически)
```

#### JSONB -- JSON в бинарном формате

```sql
-- JSONB: хранит JSON эффективно, поддерживает индексы и запросы
-- Когда использовать: для данных с переменной структурой

CREATE TABLE user_settings (
    user_id INTEGER PRIMARY KEY REFERENCES users(id),
    settings JSONB NOT NULL DEFAULT '{}'
);

-- Вставить настройки
INSERT INTO user_settings (user_id, settings) VALUES (1, '{
    "theme": "dark",
    "notifications": {
        "push": true,
        "email": false,
        "remind_before_minutes": 15
    },
    "language": "ru"
}');

-- Запросы к JSONB:
-- Получить значение по ключу (-> возвращает JSON, ->> возвращает текст)
SELECT settings->>'theme' FROM user_settings WHERE user_id = 1;
-- Результат: 'dark'

-- Вложенные объекты
SELECT settings->'notifications'->>'push' FROM user_settings WHERE user_id = 1;
-- Результат: 'true'

-- Фильтрация по содержимому JSONB
SELECT * FROM user_settings
WHERE settings @> '{"theme": "dark"}';  -- содержит ли JSON этот фрагмент?

-- Обновить один ключ (не перезаписывая весь JSON)
UPDATE user_settings
SET settings = jsonb_set(settings, '{notifications,remind_before_minutes}', '30')
WHERE user_id = 1;

-- Индекс для быстрого поиска по JSONB
CREATE INDEX idx_settings_gin ON user_settings USING gin(settings);
```

#### ARRAY -- массивы

```sql
-- ARRAY: хранит список значений в одном столбце
-- В IsterApp используется для дней недели в расписании

CREATE TABLE schedules (
    id SERIAL PRIMARY KEY,
    medication_id INTEGER REFERENCES medications(id),
    time TIME NOT NULL,
    -- INTEGER[]: массив целых чисел
    -- [0,1,2,3,4,5,6] = все дни недели (0 = понедельник)
    days_of_week INTEGER[] DEFAULT '{0,1,2,3,4,5,6}'
);

-- Вставить расписание на будни (пн-пт = 0,1,2,3,4)
INSERT INTO schedules (medication_id, time, days_of_week)
VALUES (1, '08:30', '{0,1,2,3,4}');

-- Проверить, содержит ли массив конкретное значение
-- ANY: "любой элемент массива равен..."
SELECT * FROM schedules WHERE 0 = ANY(days_of_week);  -- понедельник

-- Все расписания, включающие выходные
SELECT * FROM schedules
WHERE days_of_week && ARRAY[5, 6];  -- && = пересечение массивов

-- Длина массива
SELECT medication_id, array_length(days_of_week, 1) AS days_count
FROM schedules;

-- Добавить день в массив
UPDATE schedules
SET days_of_week = array_append(days_of_week, 6)  -- добавить воскресенье
WHERE id = 1;
```

#### ENUM -- перечисления

```sql
-- ENUM: фиксированный набор допустимых значений
-- Альтернатива строковому столбцу с CHECK-ограничением

CREATE TYPE medication_type AS ENUM ('medicine', 'supplement', 'vitamin');
CREATE TYPE intake_status AS ENUM ('pending', 'taken', 'skipped', 'missed');

CREATE TABLE medications_v2 (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    type medication_type NOT NULL DEFAULT 'medicine'
);

-- Попытка вставить невалидное значение вызовет ошибку:
INSERT INTO medications_v2 (name, type) VALUES ('Тест', 'unknown');
-- ERROR: invalid input value for enum medication_type: "unknown"

-- Примечание: в IsterApp мы используем VARCHAR с валидацией на уровне
-- приложения (через Python Enum), а не PostgreSQL ENUM.
-- Причина: ENUM в PostgreSQL сложно изменять (добавлять/удалять значения).
```

### Схемы (schemas)

Схемы -- это "папки" внутри базы данных для организации таблиц.

```
    База данных "isterapp"
    |
    +-- Схема "public" (по умолчанию)
    |   +-- users
    |   +-- medications
    |   +-- schedules
    |   +-- intakes
    |
    +-- Схема "analytics"
    |   +-- daily_stats
    |   +-- user_activity
    |
    +-- Схема "audit"
        +-- change_log
        +-- login_history
```

```sql
-- Создать схему
CREATE SCHEMA analytics;

-- Создать таблицу в схеме
CREATE TABLE analytics.daily_stats (
    date DATE PRIMARY KEY,
    active_users INTEGER,
    total_intakes INTEGER,
    adherence_rate NUMERIC(5, 2)
);

-- Обращение к таблице: схема.таблица
SELECT * FROM analytics.daily_stats;

-- По умолчанию все таблицы создаются в схеме "public"
-- Поэтому SELECT * FROM users то же самое что SELECT * FROM public.users
```

### Транзакции: BEGIN, COMMIT, ROLLBACK

Транзакция -- это группа операций, которая выполняется "всё или ничего".

**Аналогия: банковский перевод**

```
    Перевод 1000 руб. со счёта А на счёт Б:

    Шаг 1: Списать 1000 с А      А: 5000 -> 4000
    Шаг 2: Зачислить 1000 на Б    Б: 3000 -> 4000

    Что если после шага 1 сервер упал?
    Без транзакции: А потерял 1000, Б не получил. Деньги "исчезли"!
    С транзакцией: Обе операции отменяются. А: 5000, Б: 3000.
```

```sql
-- Пример транзакции: перенести лекарство от одного пользователя к другому
-- (например, при объединении аккаунтов)

BEGIN;  -- Начинаем транзакцию

-- Шаг 1: Обновить владельца лекарства
UPDATE medications SET user_id = 2 WHERE id = 5 AND user_id = 1;

-- Шаг 2: Записать в лог
INSERT INTO audit.change_log (action, details)
VALUES ('transfer_medication', 'med_id=5, from_user=1, to_user=2');

-- Если оба шага прошли успешно:
COMMIT;  -- Зафиксировать изменения

-- Если что-то пошло не так:
-- ROLLBACK;  -- Отменить ВСЕ изменения с момента BEGIN
```

```sql
-- Пример с обработкой ошибок
BEGIN;

-- Попытка удалить пользователя и все его данные
DELETE FROM intakes WHERE schedule_id IN (
    SELECT s.id FROM schedules s
    JOIN medications m ON m.id = s.medication_id
    WHERE m.user_id = 1
);
DELETE FROM schedules WHERE medication_id IN (
    SELECT id FROM medications WHERE user_id = 1
);
DELETE FROM medications WHERE user_id = 1;
DELETE FROM users WHERE id = 1;

-- Проверяем: действительно ли всё удалилось корректно?
-- Если нет:
ROLLBACK;  -- Отмена! Ничего не удалено.

-- Если да:
COMMIT;    -- Подтверждаем. Всё удалено атомарно.
```

### ACID -- четыре столпа надёжности

```
    A - Atomicity (Атомарность)
    "Всё или ничего"
    +--------+     +--------+
    | Шаг 1  |---->| Шаг 2  |----> Успех: оба сохранены
    +--------+     +--------+
         |              |
         v              v
    Ошибка на любом шаге: ОБА отменяются

    C - Consistency (Согласованность)
    "Данные всегда в корректном состоянии"
    Нельзя: user_id = 999, если пользователя 999 не существует
    Нельзя: два пользователя с одинаковым email

    I - Isolation (Изолированность)
    "Параллельные транзакции не мешают друг другу"
    Транзакция А                    Транзакция Б
    UPDATE balance = 4000     |     SELECT balance
                              |     Видит 5000 (старое значение!)
    COMMIT                    |     Теперь видит 4000

    D - Durability (Долговечность)
    "После COMMIT данные не потеряются"
    Даже если сервер выключится через секунду после COMMIT,
    данные уже записаны на диск (через WAL -- Write-Ahead Log)
```

### Уровни изоляции транзакций

```
+-----------------------+----------------+------------------+--------------+
| Уровень               | Грязное чтение | Неповторяемое    | Фантомное    |
|                       |                | чтение           | чтение       |
+-----------------------+----------------+------------------+--------------+
| READ UNCOMMITTED      | Возможно       | Возможно         | Возможно     |
| READ COMMITTED        | Нет            | Возможно         | Возможно     |
| REPEATABLE READ       | Нет            | Нет              | Возможно*    |
| SERIALIZABLE          | Нет            | Нет              | Нет          |
+-----------------------+----------------+------------------+--------------+
  * В PostgreSQL REPEATABLE READ также защищает от фантомного чтения
```

**Что это значит простыми словами:**

```sql
-- Грязное чтение (dirty read):
-- Видим данные, которые другая транзакция ещё НЕ ЗАФИКСИРОВАЛА
-- PostgreSQL: НЕВОЗМОЖНО (даже на READ UNCOMMITTED)

-- Неповторяемое чтение (non-repeatable read):
-- Читаем строку дважды в одной транзакции и получаем разные результаты
-- (кто-то изменил строку между нашими чтениями)

-- Фантомное чтение (phantom read):
-- Выполняем один и тот же SELECT дважды и получаем разное количество строк
-- (кто-то добавил/удалил строки между нашими запросами)

-- Установить уровень изоляции:
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
-- ... ваши запросы ...
COMMIT;

-- PostgreSQL по умолчанию: READ COMMITTED
-- Этого достаточно для большинства приложений, включая IsterApp
```

### Представления (views)

Представление -- это сохранённый запрос с именем. Как "виртуальная таблица".

```sql
-- Создаём представление: расписание на сегодня для всех пользователей
CREATE VIEW today_schedule AS
SELECT
    u.id AS user_id,
    u.email,
    m.name AS medication,
    m.dosage,
    s.time AS scheduled_time,
    COALESCE(i.status, 'pending') AS status
FROM users u
JOIN medications m ON m.user_id = u.id
JOIN schedules s ON s.medication_id = m.id
LEFT JOIN intakes i ON i.schedule_id = s.id
    AND i.scheduled_for::date = CURRENT_DATE
WHERE m.is_active = TRUE
  AND s.is_active = TRUE
  AND EXTRACT(DOW FROM CURRENT_DATE) = ANY(s.days_of_week);

-- Теперь можно использовать как обычную таблицу:
SELECT * FROM today_schedule WHERE user_id = 1;

-- Материализованное представление (хранит результат на диске):
-- Быстрее для чтения, но нужно обновлять вручную
CREATE MATERIALIZED VIEW adherence_stats AS
SELECT
    m.user_id,
    m.name AS medication,
    COUNT(i.id) AS total_intakes,
    COUNT(CASE WHEN i.status = 'taken' THEN 1 END) AS taken,
    ROUND(
        100.0 * COUNT(CASE WHEN i.status = 'taken' THEN 1 END)
        / NULLIF(COUNT(i.id), 0), 1
    ) AS adherence_percent
FROM medications m
JOIN schedules s ON s.medication_id = m.id
LEFT JOIN intakes i ON i.schedule_id = s.id
GROUP BY m.user_id, m.name;

-- Обновить материализованное представление:
REFRESH MATERIALIZED VIEW adherence_stats;
```

### Функции и триггеры

```sql
-- Функция: автоматически обновлять updated_at при изменении записи
CREATE OR REPLACE FUNCTION update_modified_column()
RETURNS TRIGGER AS $$
BEGIN
    -- NEW = новая версия строки (после UPDATE)
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Триггер: вызывать функцию перед каждым UPDATE
CREATE TRIGGER set_updated_at
    BEFORE UPDATE ON medications
    FOR EACH ROW
    EXECUTE FUNCTION update_modified_column();

-- Теперь при любом UPDATE medications поле updated_at обновится автоматически:
UPDATE medications SET dosage = '3000 МЕ' WHERE id = 1;
-- updated_at = NOW() -- автоматически!
```

```sql
-- Функция: подсчёт статистики приёмов для пользователя
CREATE OR REPLACE FUNCTION get_user_stats(p_user_id INTEGER)
RETURNS TABLE (
    medication_name VARCHAR,
    total_scheduled BIGINT,
    total_taken BIGINT,
    adherence NUMERIC
) AS $$
BEGIN
    RETURN QUERY
    SELECT
        m.name,
        COUNT(i.id),
        COUNT(CASE WHEN i.status = 'taken' THEN 1 END),
        ROUND(
            100.0 * COUNT(CASE WHEN i.status = 'taken' THEN 1 END)
            / NULLIF(COUNT(i.id), 0), 1
        )
    FROM medications m
    JOIN schedules s ON s.medication_id = m.id
    LEFT JOIN intakes i ON i.schedule_id = s.id
    WHERE m.user_id = p_user_id AND m.is_active = TRUE
    GROUP BY m.name;
END;
$$ LANGUAGE plpgsql;

-- Вызов функции:
SELECT * FROM get_user_stats(1);
```

### Мониторинг и pg_stat

```sql
-- Текущие активные запросы (кто и что сейчас делает)
SELECT
    pid,                          -- ID процесса
    usename,                      -- пользователь
    state,                        -- состояние (active, idle, idle in transaction)
    query_start,                  -- когда начался запрос
    NOW() - query_start AS duration, -- сколько выполняется
    LEFT(query, 100) AS query     -- текст запроса (первые 100 символов)
FROM pg_stat_activity
WHERE state = 'active'
ORDER BY query_start;

-- Статистика по таблицам (сколько чтений, вставок, обновлений)
SELECT
    relname AS table_name,
    seq_scan,                     -- полные сканирования (плохо, если много)
    idx_scan,                     -- сканирования по индексу (хорошо)
    n_tup_ins AS inserts,
    n_tup_upd AS updates,
    n_tup_del AS deletes,
    n_live_tup AS live_rows,      -- количество "живых" строк
    n_dead_tup AS dead_rows       -- "мёртвые" строки (нужен VACUUM)
FROM pg_stat_user_tables
ORDER BY seq_scan DESC;

-- Размер таблиц и индексов
SELECT
    tablename,
    pg_size_pretty(pg_total_relation_size(tablename::regclass)) AS total_size,
    pg_size_pretty(pg_relation_size(tablename::regclass)) AS table_size,
    pg_size_pretty(
        pg_total_relation_size(tablename::regclass)
        - pg_relation_size(tablename::regclass)
    ) AS index_size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(tablename::regclass) DESC;

-- Неиспользуемые индексы (кандидаты на удаление)
SELECT
    indexrelname AS index_name,
    relname AS table_name,
    idx_scan AS times_used,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;

-- EXPLAIN: план выполнения запроса (как PostgreSQL будет его выполнять)
EXPLAIN ANALYZE
SELECT m.name, s.time
FROM medications m
JOIN schedules s ON s.medication_id = m.id
WHERE m.user_id = 1 AND m.is_active = TRUE;

-- Пример вывода EXPLAIN:
-- Hash Join  (cost=1.04..2.08 rows=1 width=36) (actual time=0.045..0.047 rows=2)
--   Hash Cond: (s.medication_id = m.id)
--   ->  Seq Scan on schedules s  (cost=0.00..1.00 rows=1 width=12)
--   ->  Hash  (cost=1.03..1.03 rows=1 width=28)
--         ->  Seq Scan on medications m  (cost=0.00..1.03 rows=1 width=28)
--               Filter: ((user_id = 1) AND (is_active = true))
-- Planning Time: 0.150 ms
-- Execution Time: 0.070 ms
```

---

## Пример из IsterApp

### Docker Compose конфигурация

Вот как PostgreSQL настроен в IsterApp (файл `backend/docker-compose.yml`):

```yaml
version: '3.8'

services:
  # ---------- База данных ----------
  db:
    image: postgres:16-alpine    # Официальный образ PostgreSQL 16
                                  # alpine = минимальный размер (~80MB)
    container_name: isterapp_db
    environment:
      POSTGRES_USER: isterapp          # Имя пользователя БД
      POSTGRES_PASSWORD: isterapp_secret  # Пароль (в продакшене -- через секреты!)
      POSTGRES_DB: isterapp            # Имя базы данных
    volumes:
      - postgres_data:/var/lib/postgresql/data  # Данные сохраняются между перезапусками
    ports:
      - "5432:5432"              # Порт доступен снаружи (для разработки)
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U isterapp"]  # Проверка готовности
      interval: 5s               # Каждые 5 секунд
      timeout: 5s
      retries: 5                 # 5 попыток, потом -- unhealthy

  # ---------- API сервер ----------
  api:
    build: .
    container_name: isterapp_api
    environment:
      # Connection string для asyncpg:
      # postgresql+asyncpg://пользователь:пароль@хост:порт/база
      DATABASE_URL: postgresql+asyncpg://isterapp:isterapp_secret@db:5432/isterapp
      SECRET_KEY: your-super-secret-key-change-in-production
      DEBUG: "true"
    volumes:
      - .:/app                   # Код монтируется для hot-reload
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy  # API не запустится, пока БД не готова

volumes:
  postgres_data:                 # Именованный том для данных PostgreSQL
```

### Connection String (строка подключения)

```
postgresql+asyncpg://isterapp:isterapp_secret@db:5432/isterapp
|          |         |        |               |  |    |
|          |         |        |               |  |    +-- имя базы данных
|          |         |        |               |  +------- порт
|          |         |        |               +---------- хост (имя сервиса в Docker)
|          |         |        +-------------------------- пароль
|          |         +----------------------------------- пользователь
|          +--------------------------------------------- драйвер (asyncpg)
+-------------------------------------------------------- диалект (postgresql)
```

В файле `backend/app/config.py` это выглядит так:

```python
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    """Application settings."""

    # Строка подключения к БД
    # В Docker: db -- это имя сервиса PostgreSQL
    # Локально: замените db на localhost
    database_url: str = "postgresql+asyncpg://isterapp:isterapp_secret@localhost:5432/isterapp"

    # ...остальные настройки...

    class Config:
        env_file = ".env"  # Переменные окружения загружаются из файла .env


settings = Settings()
```

### Особенности PostgreSQL в IsterApp

```sql
-- 1. ARRAY для дней недели (уникальная фича PostgreSQL)
-- В таблице schedules: days_of_week INTEGER[]
-- Это позволяет хранить [0,1,2,3,4] (будни) в одном столбце
-- Без массивов пришлось бы создавать отдельную таблицу schedule_days

-- 2. CASCADE удаление
-- Удалил пользователя -> автоматически удалились его лекарства,
-- расписания и записи о приёмах. Цепочка:
-- users -> medications -> schedules -> intakes

-- 3. Индекс на email для быстрого входа
-- CREATE UNIQUE INDEX ix_users_email ON users(email);
-- Используется при каждом логине (поиск пользователя по email)

-- 4. healthcheck в Docker
-- pg_isready проверяет, что PostgreSQL готов принимать подключения
-- API не стартует, пока БД не ответит "ready"
```

---

## Частые ошибки

### 1. Забыли volumes в Docker

```yaml
# НЕПРАВИЛЬНО: данные теряются при перезапуске контейнера!
services:
  db:
    image: postgres:16-alpine
    # Нет volumes -- при docker-compose down данные исчезнут!

# ПРАВИЛЬНО:
services:
  db:
    image: postgres:16-alpine
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### 2. Пароль в коде

```python
# НЕПРАВИЛЬНО: пароль прямо в коде (попадёт в git!)
database_url = "postgresql://admin:SuperSecret123@localhost/mydb"

# ПРАВИЛЬНО: через переменные окружения
import os
database_url = os.environ["DATABASE_URL"]

# Или через .env файл (добавить в .gitignore!)
# .env:
# DATABASE_URL=postgresql://admin:SuperSecret123@localhost/mydb
```

### 3. Не используют EXPLAIN для медленных запросов

```sql
-- Запрос работает медленно? Сначала посмотрите план выполнения:
EXPLAIN ANALYZE
SELECT * FROM intakes
WHERE scheduled_for > '2025-01-01'
ORDER BY scheduled_for;

-- Если видите "Seq Scan" на большой таблице -- нужен индекс!
CREATE INDEX idx_intakes_scheduled_for ON intakes(scheduled_for);
```

### 4. Слишком много подключений

```python
# НЕПРАВИЛЬНО: новое подключение на каждый запрос
async def get_data():
    engine = create_async_engine(DATABASE_URL)  # Каждый раз новое!
    async with engine.connect() as conn:
        ...

# ПРАВИЛЬНО: один engine на всё приложение (connection pool)
engine = create_async_engine(
    DATABASE_URL,
    pool_size=20,       # Максимум 20 подключений в пуле
    max_overflow=10,    # +10 временных при пиковой нагрузке
)
```

### 5. Не используют транзакции для связанных операций

```sql
-- НЕПРАВИЛЬНО: три независимых запроса
-- Если второй упадёт, первый уже выполнен, третий не выполнится
INSERT INTO medications (user_id, name) VALUES (1, 'Тест');
INSERT INTO schedules (medication_id, time) VALUES (currval('medications_id_seq'), '08:00');
INSERT INTO intakes (schedule_id, scheduled_for) VALUES (currval('schedules_id_seq'), NOW());

-- ПРАВИЛЬНО: всё в одной транзакции
BEGIN;
INSERT INTO medications (user_id, name) VALUES (1, 'Тест');
INSERT INTO schedules (medication_id, time) VALUES (currval('medications_id_seq'), '08:00');
INSERT INTO intakes (schedule_id, scheduled_for) VALUES (currval('schedules_id_seq'), NOW());
COMMIT;
```

### 6. Хранение паролей в открытом виде

```sql
-- НЕПРАВИЛЬНО (НИКОГДА так не делайте!):
INSERT INTO users (email, password_hash) VALUES ('user@x.com', 'mypassword123');

-- ПРАВИЛЬНО: хеширование на стороне приложения
-- В IsterApp используется bcrypt (passlib):
-- password_hash = '$2b$12$LJ3m4ys2Kn...' (невозможно восстановить пароль)
```

---

## Практика

### Задание 1: Установка и подключение (уровень: начинающий)

1. Запустите PostgreSQL через Docker:
   ```bash
   docker run -d --name pg_practice \
       -e POSTGRES_USER=student \
       -e POSTGRES_PASSWORD=practice123 \
       -e POSTGRES_DB=practice \
       -p 5433:5432 \
       postgres:16-alpine
   ```
2. Подключитесь через psql и выполните `\l` (список баз)
3. Создайте таблицу `notes` с полями: id, title, content, created_at
4. Вставьте 3 записи и сделайте SELECT

<details>
<summary>Решение</summary>

```bash
docker exec -it pg_practice psql -U student -d practice
```

```sql
CREATE TABLE notes (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    content TEXT,
    created_at TIMESTAMP DEFAULT NOW()
);

INSERT INTO notes (title, content) VALUES
    ('Первая заметка', 'Привет, PostgreSQL!'),
    ('Покупки', 'Молоко, хлеб, масло'),
    ('Идея', 'Написать приложение для учёта лекарств');

SELECT * FROM notes ORDER BY created_at DESC;
```

</details>

### Задание 2: JSONB (уровень: средний)

Создайте таблицу `medication_details` с полем `info JSONB`. Сохраните в нём:
- Противопоказания (массив строк)
- Побочные эффекты (массив строк)
- Способ приёма (строка)

Напишите запрос, который найдёт лекарства с конкретным противопоказанием.

<details>
<summary>Решение</summary>

```sql
CREATE TABLE medication_details (
    medication_id INTEGER PRIMARY KEY REFERENCES medications(id),
    info JSONB NOT NULL DEFAULT '{}'
);

INSERT INTO medication_details (medication_id, info) VALUES (1, '{
    "contraindications": ["гиперкальциемия", "почечная недостаточность"],
    "side_effects": ["тошнота", "головная боль"],
    "intake_method": "Принимать во время еды"
}');

-- Найти лекарства с противопоказанием "почечная недостаточность"
SELECT m.name, md.info->>'intake_method' AS how_to_take
FROM medication_details md
JOIN medications m ON m.id = md.medication_id
WHERE md.info->'contraindications' ? 'почечная недостаточность';
-- Оператор ? проверяет: содержит ли массив JSON указанную строку
```

</details>

### Задание 3: Транзакции (уровень: средний)

Напишите транзакцию, которая:
1. Создаёт нового пользователя
2. Добавляет ему 2 лекарства
3. Создаёт расписание для каждого лекарства
4. Если на любом шаге ошибка -- откатывает всё

<details>
<summary>Решение</summary>

```sql
BEGIN;

-- Шаг 1: Создать пользователя
INSERT INTO users (email, password_hash)
VALUES ('newuser@example.com', '$2b$12$fakehash')
RETURNING id;
-- Допустим, получили id = 5

-- Шаг 2: Добавить лекарства
INSERT INTO medications (user_id, name, type, dosage)
VALUES
    (5, 'Витамин D3', 'vitamin', '2000 МЕ'),
    (5, 'Магний B6', 'supplement', '1 таблетка')
RETURNING id;
-- Допустим, получили id = 10 и 11

-- Шаг 3: Расписание
INSERT INTO schedules (medication_id, time, days_of_week)
VALUES
    (10, '08:00', '{0,1,2,3,4,5,6}'),
    (11, '21:00', '{0,1,2,3,4,5,6}');

-- Если всё ок:
COMMIT;

-- Если была ошибка:
-- ROLLBACK;
```

</details>

### Задание 4: Мониторинг (уровень: продвинутый)

1. Включите `\timing` в psql
2. Создайте таблицу с 100 000 записей (используйте generate_series)
3. Выполните запрос с WHERE без индекса и замерьте время
4. Создайте индекс и повторите запрос
5. Сравните время и выводы EXPLAIN ANALYZE

<details>
<summary>Решение</summary>

```sql
\timing

-- Создать таблицу с 100 000 записей
CREATE TABLE big_intakes AS
SELECT
    generate_series(1, 100000) AS id,
    (random() * 100)::int AS schedule_id,
    CASE (random() * 3)::int
        WHEN 0 THEN 'pending'
        WHEN 1 THEN 'taken'
        WHEN 2 THEN 'missed'
        ELSE 'skipped'
    END AS status,
    NOW() - (random() * INTERVAL '365 days') AS scheduled_for;

-- Запрос БЕЗ индекса
EXPLAIN ANALYZE
SELECT * FROM big_intakes
WHERE scheduled_for > '2025-06-01'
  AND status = 'missed';
-- Время: ~30-50ms (Seq Scan)

-- Создать индекс
CREATE INDEX idx_big_intakes_date_status
ON big_intakes(scheduled_for, status);

-- Тот же запрос С индексом
EXPLAIN ANALYZE
SELECT * FROM big_intakes
WHERE scheduled_for > '2025-06-01'
  AND status = 'missed';
-- Время: ~1-5ms (Index Scan) -- в 10-50 раз быстрее!
```

</details>

---

## Что дальше

Теперь, когда вы знаете PostgreSQL, переходите к следующим темам:

1. **[SQLAlchemy ORM](./03-sqlalchemy-orm.md)** -- работайте с PostgreSQL из Python,
   не написав ни строчки SQL
2. **[Асинхронная работа с БД](./04-async-database.md)** -- как asyncpg делает
   работу с PostgreSQL неблокирующей
3. **[Alembic -- миграции](./05-alembic-migrations.md)** -- версионирование
   структуры базы данных

**Полезные ресурсы:**
- [PostgreSQL Official Docs](https://www.postgresql.org/docs/16/) -- официальная документация
- [pgExercises](https://pgexercises.com/) -- интерактивные упражнения
- [Postgres Weekly](https://postgresweekly.com/) -- еженедельная рассылка о PostgreSQL
- [The Art of PostgreSQL](https://theartofpostgresql.com/) -- книга о PostgreSQL
