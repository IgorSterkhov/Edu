# Основы SQL

## Что вы узнаете

После прочтения этой главы вы будете:

- Понимать, что такое реляционная база данных и зачем она нужна
- Знать основные типы данных SQL
- Уметь создавать таблицы с ключами и ограничениями
- Писать запросы: SELECT, INSERT, UPDATE, DELETE
- Объединять данные из нескольких таблиц через JOIN
- Использовать агрегатные функции для аналитики
- Понимать, зачем нужны индексы и как они ускоряют запросы
- Видеть, как всё это применяется в реальном проекте IsterApp

---

## Простыми словами

### База данных -- это Excel с суперспособностями

Представьте, что у вас есть Excel-файл. В нём несколько листов: "Пользователи",
"Лекарства", "Расписания", "Приёмы". На каждом листе -- таблица со столбцами и
строками.

```
+--------------------------------------------------+
|  Excel-файл "IsterApp"                           |
|                                                  |
|  Лист "Пользователи"     Лист "Лекарства"       |
|  +---------+---------+   +---------+-----------+ |
|  | id      | email   |   | id      | название  | |
|  +---------+---------+   +---------+-----------+ |
|  | 1       | a@b.com |   | 1       | Витамин D | |
|  | 2       | c@d.com |   | 2       | Омега-3   | |
|  +---------+---------+   +---------+-----------+ |
+--------------------------------------------------+
```

Теперь представьте, что этот Excel:
- **Не даёт вставить** email без символа `@` (ограничения)
- **Автоматически нумерует** строки (первичный ключ)
- **Не позволяет удалить** пользователя, если у него есть лекарства (внешний ключ)
- **Мгновенно находит** запись среди миллионов строк (индексы)
- **Может обрабатывать** тысячи запросов одновременно (многопоточность)

Вот это и есть реляционная база данных. А SQL -- это язык, на котором вы с ней
общаетесь. Вместо того чтобы кликать мышкой, вы пишете команды.

### Почему именно SQL?

SQL (Structured Query Language) появился в 1970-х годах и до сих пор остаётся
стандартом. Почему?

- **Декларативный**: вы говорите ЧТО хотите, а не КАК это сделать
- **Универсальный**: работает в PostgreSQL, MySQL, SQLite, Oracle, MS SQL
- **Мощный**: одной строкой можно обработать миллионы записей
- **Проверен временем**: более 50 лет в продакшене по всему миру

---

## Как это работает

### Структура реляционной базы данных

```
                  БАЗА ДАННЫХ (Database)
                         |
         +---------------+---------------+
         |               |               |
      ТАБЛИЦА         ТАБЛИЦА         ТАБЛИЦА
      (Table)         (Table)         (Table)
    "users"       "medications"    "schedules"
         |               |               |
    +----+----+     +----+----+     +----+----+
    |         |     |         |     |         |
  СТОЛБЦЫ  СТРОКИ СТОЛБЦЫ  СТРОКИ СТОЛБЦЫ  СТРОКИ
  (Columns)(Rows) (Columns)(Rows) (Columns)(Rows)
```

**Основные понятия:**

| Термин       | Excel-аналогия    | Описание                         |
|-------------|-------------------|----------------------------------|
| Database    | Файл .xlsx        | Контейнер для всех таблиц        |
| Table       | Лист              | Набор данных одного типа         |
| Column      | Столбец           | Атрибут (email, имя, дата)       |
| Row         | Строка            | Одна запись                      |
| Primary Key | Номер строки      | Уникальный идентификатор записи  |
| Foreign Key | Ссылка на др. лист| Связь между таблицами            |

### Типы данных

Каждый столбец имеет тип -- какие данные в нём хранятся:

```
+--------------+---------------------+---------------------------+
| Тип          | Что хранит          | Пример                    |
+--------------+---------------------+---------------------------+
| INTEGER      | Целые числа         | 1, 42, -10                |
| VARCHAR(n)   | Строка до n символов| 'Витамин D', 'a@b.com'   |
| TEXT         | Длинный текст       | Описание лекарства        |
| BOOLEAN      | Да/Нет              | TRUE, FALSE               |
| TIMESTAMP    | Дата и время        | 2025-01-15 14:30:00       |
| UUID         | Уникальный ID       | 550e8400-e29b-41d4-a716.. |
| SERIAL       | Автоинкремент       | 1, 2, 3, 4, 5...         |
| TIME         | Только время        | 08:30:00                  |
| DATE         | Только дата         | 2025-01-15                |
+--------------+---------------------+---------------------------+
```

**Как выбрать тип?** Простое правило:
- Числа --> `INTEGER` (или `BIGINT` для очень больших)
- Короткие строки (имя, email) --> `VARCHAR(255)`
- Длинные тексты (описание, заметки) --> `TEXT`
- Да/Нет --> `BOOLEAN`
- Дата и время --> `TIMESTAMP`
- Автоматический ID --> `SERIAL` (PostgreSQL сам увеличивает)

---

## Примеры

### CREATE TABLE -- создание таблиц

```sql
-- Создаём таблицу пользователей
-- Каждая строка -- один пользователь в нашей системе
CREATE TABLE users (
    -- SERIAL = автоматически увеличивающееся число: 1, 2, 3...
    -- PRIMARY KEY = этот столбец уникально идентифицирует каждую строку
    id SERIAL PRIMARY KEY,

    -- VARCHAR(255) = строка до 255 символов
    -- UNIQUE = два пользователя не могут иметь одинаковый email
    -- NOT NULL = поле обязательно для заполнения
    email VARCHAR(255) UNIQUE NOT NULL,

    -- Хеш пароля (никогда не храним пароли в открытом виде!)
    password_hash VARCHAR(255) NOT NULL,

    -- TIMESTAMP = дата + время
    -- DEFAULT NOW() = если не указано, подставится текущее время
    created_at TIMESTAMP DEFAULT NOW()
);
```

**Что здесь происходит?** Мы описываем структуру таблицы: какие столбцы, какого
типа, какие ограничения. Это как создать новый лист в Excel и подписать заголовки
столбцов, но с правилами валидации.

### PRIMARY KEY и FOREIGN KEY

```
   PRIMARY KEY                   FOREIGN KEY
   (уникальный ID)              (ссылка на другую таблицу)

   users                         medications
   +----+-----------+            +----+---------+-----------+
   | id | email     |            | id | user_id | name      |
   +----+-----------+            +----+---------+-----------+
   | 1  | a@b.com   |  <------  | 1  | 1       | Витамин D |
   | 2  | c@d.com   |  <------  | 2  | 1       | Омега-3   |
   +----+-----------+     |     | 3  | 2       | Магний    |
                          +---- +----+---------+-----------+
                                       ^
                                       |
                           user_id ссылается на users.id
```

```sql
-- Таблица лекарств -- связана с пользователем через FOREIGN KEY
CREATE TABLE medications (
    id SERIAL PRIMARY KEY,

    -- FOREIGN KEY: этот столбец ссылается на id в таблице users
    -- ON DELETE CASCADE: если удалить пользователя, его лекарства тоже удалятся
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,

    name VARCHAR(255) NOT NULL,
    type VARCHAR(50) DEFAULT 'medicine',
    dosage VARCHAR(100),          -- nullable: можно не указывать дозировку
    notes TEXT,                    -- nullable: заметки необязательны
    is_active BOOLEAN DEFAULT TRUE,
    created_at TIMESTAMP DEFAULT NOW()
);
```

**Зачем FOREIGN KEY?** Он гарантирует целостность данных. Невозможно создать
лекарство для пользователя, которого нет в базе. Это как если бы Excel не давал
написать номер отдела, которого нет в справочнике отделов.

### SELECT -- выборка данных

SELECT -- самая частая операция. Вы будете писать её в 80% случаев.

```sql
-- Простейший SELECT: получить все записи из таблицы
-- * означает "все столбцы"
SELECT * FROM users;

-- Результат:
-- +----+-------------+------------------+---------------------+
-- | id | email       | password_hash    | created_at          |
-- +----+-------------+------------------+---------------------+
-- | 1  | a@b.com     | $2b$12$abc...    | 2025-01-15 10:00:00 |
-- | 2  | c@d.com     | $2b$12$def...    | 2025-01-16 14:30:00 |
-- +----+-------------+------------------+---------------------+
```

```sql
-- Выбрать конкретные столбцы
SELECT id, email FROM users;

-- WHERE -- фильтрация (только активные лекарства пользователя 1)
SELECT name, dosage
FROM medications
WHERE user_id = 1
  AND is_active = TRUE;

-- ORDER BY -- сортировка (сначала новые)
SELECT name, created_at
FROM medications
WHERE user_id = 1
ORDER BY created_at DESC;

-- LIMIT и OFFSET -- пагинация (первые 10 записей)
SELECT * FROM medications
ORDER BY created_at DESC
LIMIT 10 OFFSET 0;   -- Страница 1: записи 1-10

SELECT * FROM medications
ORDER BY created_at DESC
LIMIT 10 OFFSET 10;  -- Страница 2: записи 11-20
```

**Порядок выполнения SQL (важно!):**

```
Как мы ПИШЕМ:              Как SQL ВЫПОЛНЯЕТ:
1. SELECT                  1. FROM        -- откуда берём данные
2. FROM                    2. WHERE       -- фильтруем строки
3. WHERE                   3. GROUP BY    -- группируем
4. GROUP BY                4. HAVING      -- фильтруем группы
5. HAVING                  5. SELECT      -- выбираем столбцы
6. ORDER BY                6. ORDER BY    -- сортируем
7. LIMIT                   7. LIMIT       -- ограничиваем количество
```

### INSERT -- добавление записей

```sql
-- Добавить одного пользователя
INSERT INTO users (email, password_hash)
VALUES ('ivan@example.com', '$2b$12$hashvalue');
-- id и created_at заполнятся автоматически (SERIAL и DEFAULT NOW())

-- Добавить несколько лекарств за раз
INSERT INTO medications (user_id, name, type, dosage)
VALUES
    (1, 'Витамин D3', 'vitamin', '2000 МЕ'),
    (1, 'Омега-3',    'supplement', '1000 мг'),
    (1, 'Магний B6',  'supplement', '2 таблетки');

-- INSERT с возвратом данных (PostgreSQL)
INSERT INTO medications (user_id, name, type)
VALUES (1, 'Витамин C', 'vitamin')
RETURNING id, name, created_at;
-- Возвращает: id=4, name='Витамин C', created_at='2025-01-20 12:00:00'
```

### UPDATE -- обновление записей

```sql
-- Обновить дозировку конкретного лекарства
UPDATE medications
SET dosage = '4000 МЕ',
    notes = 'Увеличена дозировка по рекомендации врача'
WHERE id = 1;

-- ВАЖНО: всегда используйте WHERE!
-- Без WHERE обновятся ВСЕ записи в таблице:
UPDATE medications SET is_active = FALSE;  -- ОПАСНО: деактивирует ВСЁ!

-- Безопасный вариант: обновить только для конкретного пользователя
UPDATE medications
SET is_active = FALSE
WHERE user_id = 1 AND name = 'Омега-3';
```

### DELETE -- удаление записей

```sql
-- Удалить конкретную запись
DELETE FROM medications WHERE id = 3;

-- ВАЖНО: без WHERE удалятся ВСЕ записи!
DELETE FROM medications;  -- ОПАСНО: удалит все лекарства!

-- На практике часто используют "мягкое удаление" (soft delete):
-- Вместо удаления помечаем запись как неактивную
UPDATE medications SET is_active = FALSE WHERE id = 3;
-- Запись остаётся в БД, но приложение её "не видит"
```

### JOIN -- объединение таблиц

JOIN -- это "суперспособность" SQL. Он позволяет собрать данные из нескольких
таблиц в один результат.

```
    INNER JOIN -- только совпадения

    users                   medications
    +----+---------+        +----+---------+-----------+
    | 1  | Иван    |---+--->| 1  | 1       | Витамин D |
    | 2  | Мария   |-+ +--->| 2  | 1       | Омега-3   |
    | 3  | Петр    | +----->| 3  | 2       | Магний    |
    +----+---------+        +----+---------+-----------+
           ^
           |
     Петр не попадёт в INNER JOIN,
     потому что у него нет лекарств
```

```sql
-- INNER JOIN: только пользователи, у которых ЕСТЬ лекарства
SELECT
    u.email,
    m.name AS medication_name,
    m.dosage
FROM users u
INNER JOIN medications m ON m.user_id = u.id;

-- Результат:
-- +-----------+-----------------+---------+
-- | email     | medication_name | dosage  |
-- +-----------+-----------------+---------+
-- | a@b.com   | Витамин D       | 2000 МЕ |
-- | a@b.com   | Омега-3         | 1000 мг |
-- | c@d.com   | Магний          | 400 мг  |
-- +-----------+-----------------+---------+
-- Обратите внимание: Петр (id=3) отсутствует -- у него нет лекарств
```

```sql
-- LEFT JOIN: все пользователи, даже без лекарств
SELECT
    u.email,
    m.name AS medication_name
FROM users u
LEFT JOIN medications m ON m.user_id = u.id;

-- Результат:
-- +-----------+-----------------+
-- | email     | medication_name |
-- +-----------+-----------------+
-- | a@b.com   | Витамин D       |
-- | a@b.com   | Омега-3         |
-- | c@d.com   | Магний          |
-- | petr@x.com| NULL            |  <-- Петр есть, но лекарств нет
-- +-----------+-----------------+
```

**Виды JOIN:**

```
INNER JOIN          LEFT JOIN          RIGHT JOIN         FULL JOIN
Только общее       Все из левой       Все из правой      Все из обеих
                   + общее            + общее

  +---+---+        +---+---+          +---+---+          +---+---+
  |   |XXX|        |XXX|XXX|          |   |XXX|          |XXX|XXX|
  |   |XXX|        |XXX|XXX|          |   |XXX|          |XXX|XXX|
  +---+---+        +---+---+          +---+---+          +---+---+

  A     B          A     B            A     B            A     B
```

```sql
-- Многотабличный JOIN: получить полную картину приёма
-- "Какие лекарства, по какому расписанию, с каким статусом приёма"
SELECT
    u.email,
    m.name AS medication,
    s.time AS scheduled_time,
    i.status,
    i.taken_at
FROM users u
JOIN medications m ON m.user_id = u.id
JOIN schedules s ON s.medication_id = m.id
LEFT JOIN intakes i ON i.schedule_id = s.id;
-- LEFT JOIN для intakes, потому что приём может ещё не состояться
```

### Агрегатные функции

Агрегатные функции обрабатывают группы строк и возвращают одно значение.

```sql
-- COUNT: сколько лекарств у каждого пользователя?
SELECT
    u.email,
    COUNT(m.id) AS medications_count
FROM users u
LEFT JOIN medications m ON m.user_id = u.id
GROUP BY u.email;

-- Результат:
-- +-----------+-------------------+
-- | email     | medications_count |
-- +-----------+-------------------+
-- | a@b.com   | 3                 |
-- | c@d.com   | 1                 |
-- | petr@x.com| 0                 |
-- +-----------+-------------------+

-- HAVING: только те, у кого больше 2 лекарств
SELECT
    u.email,
    COUNT(m.id) AS medications_count
FROM users u
LEFT JOIN medications m ON m.user_id = u.id
GROUP BY u.email
HAVING COUNT(m.id) > 2;

-- SUM, AVG: статистика по приёмам за месяц
SELECT
    m.name,
    COUNT(i.id) AS total_intakes,
    COUNT(CASE WHEN i.status = 'taken' THEN 1 END) AS taken_count,
    COUNT(CASE WHEN i.status = 'missed' THEN 1 END) AS missed_count
FROM medications m
JOIN schedules s ON s.medication_id = m.id
LEFT JOIN intakes i ON i.schedule_id = s.id
WHERE m.user_id = 1
  AND i.scheduled_for >= '2025-01-01'
  AND i.scheduled_for < '2025-02-01'
GROUP BY m.name;
```

### Индексы -- оглавление книги

Индекс -- это как оглавление в книге. Без него база данных читает ВСЕ строки
(полный перебор). С индексом -- сразу находит нужную страницу.

```
    БЕЗ индекса (Full Table Scan):

    "Найти пользователя с email = 'ivan@example.com'"

    +----+------------------+
    | 1  | anna@x.com       |  <-- проверить... нет
    | 2  | boris@x.com      |  <-- проверить... нет
    | 3  | carl@x.com       |  <-- проверить... нет
    | .. | ...              |  <-- ...проверяем каждую строку...
    | 999| ivan@example.com |  <-- НАШЛИ! (проверили 999 строк)
    +----+------------------+

    С индексом (Index Scan):

    ИНДЕКС (B-tree):          ТАБЛИЦА:
         [i]
        /   \                 | 999 | ivan@example.com |
      [c]   [m]
      / \   / \              Индекс сразу указал на строку 999
    [a] [d][j] [z]           (проверили ~10 "узлов" вместо 999 строк)
```

```sql
-- Создать индекс на столбец email
CREATE INDEX idx_users_email ON users(email);

-- Составной индекс (по двум столбцам сразу)
CREATE INDEX idx_medications_user_active
ON medications(user_id, is_active);
-- Ускорит запросы типа: WHERE user_id = 1 AND is_active = TRUE

-- Уникальный индекс (гарантирует уникальность + ускоряет поиск)
CREATE UNIQUE INDEX idx_users_email_unique ON users(email);
```

**Когда создавать индексы:**
- На столбцах, по которым часто ищете (WHERE)
- На столбцах для JOIN (FOREIGN KEY)
- На столбцах для сортировки (ORDER BY)

**Когда НЕ нужны индексы:**
- На таблицах с малым количеством строк (< 1000)
- На столбцах с малым разнообразием (BOOLEAN -- только 2 значения)
- Если таблица часто обновляется (индексы замедляют INSERT/UPDATE)

---

## Пример из IsterApp

В нашем проекте IsterApp (приложение для учёта лекарств и БАДов) используется
PostgreSQL. Вот как выглядит структура базы данных:

### Схема таблиц IsterApp

```
    +------------+       +---------------+       +-------------+       +----------+
    |   users    |       | medications   |       | schedules   |       | intakes  |
    +------------+       +---------------+       +-------------+       +----------+
    | id (PK)    |<--+   | id (PK)       |<--+   | id (PK)     |<--+  | id (PK)  |
    | email      |   +---| user_id (FK)  |   +---| med_id (FK) |   +--| sched_id |
    | pass_hash  |       | name          |       | time        |      | status   |
    | created_at |       | type          |       | days_of_week|      | taken_at |
    +------------+       | dosage        |       | is_active   |      | sched_for|
                         | notes         |       +-------------+      +----------+
                         | is_active     |
                         | created_at    |
                         +---------------+

    users 1 ---> * medications 1 ---> * schedules 1 ---> * intakes
    (один ко многим)     (один ко многим)     (один ко многим)
```

### SQL для создания таблиц IsterApp

Вот реальный SQL, который создаёт все таблицы проекта. Это то, что
делает первая миграция Alembic (файл `backend/alembic/versions/001_initial.py`):

```sql
-- ============================================
-- Таблица пользователей
-- ============================================
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);
-- Уникальный индекс на email: два пользователя не могут
-- иметь одинаковый email, плюс ускоряет поиск по email
CREATE UNIQUE INDEX ix_users_email ON users(email);


-- ============================================
-- Таблица лекарств и БАДов
-- ============================================
CREATE TABLE medications (
    id SERIAL PRIMARY KEY,
    -- Ссылка на пользователя-владельца
    -- CASCADE: удалили пользователя -- удалились его лекарства
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    name VARCHAR(255) NOT NULL,
    -- type: 'medicine', 'supplement', 'vitamin'
    type VARCHAR(50) NOT NULL DEFAULT 'medicine',
    dosage VARCHAR(100),          -- "2000 МЕ", "1 таблетка"
    notes TEXT,                    -- свободные заметки
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);


-- ============================================
-- Расписание приёма
-- ============================================
CREATE TABLE schedules (
    id SERIAL PRIMARY KEY,
    medication_id INTEGER NOT NULL
        REFERENCES medications(id) ON DELETE CASCADE,
    -- TIME: только время, без даты (08:30, 14:00, 21:00)
    time TIME NOT NULL,
    -- ARRAY: массив целых чисел -- дни недели
    -- [0,1,2,3,4,5,6] = пн-вс (0=понедельник)
    days_of_week INTEGER[] NOT NULL DEFAULT '{0,1,2,3,4,5,6}',
    is_active BOOLEAN NOT NULL DEFAULT TRUE
);


-- ============================================
-- Записи о приёмах (факт приёма лекарства)
-- ============================================
CREATE TABLE intakes (
    id SERIAL PRIMARY KEY,
    schedule_id INTEGER NOT NULL
        REFERENCES schedules(id) ON DELETE CASCADE,
    -- status: 'pending', 'taken', 'skipped', 'missed'
    status VARCHAR(20) NOT NULL DEFAULT 'pending',
    -- Когда фактически принято (NULL если ещё не принято)
    taken_at TIMESTAMP,
    -- На когда было запланировано
    scheduled_for TIMESTAMP NOT NULL
);
```

### Типичные запросы IsterApp

```sql
-- 1. Все активные лекарства пользователя (отсортированные по дате добавления)
SELECT id, name, type, dosage, notes
FROM medications
WHERE user_id = 1 AND is_active = TRUE
ORDER BY created_at DESC;

-- 2. Расписание на сегодня (понедельник = 0)
SELECT
    m.name AS medication,
    m.dosage,
    s.time AS scheduled_time
FROM schedules s
JOIN medications m ON m.id = s.medication_id
WHERE m.user_id = 1
  AND m.is_active = TRUE
  AND s.is_active = TRUE
  AND 0 = ANY(s.days_of_week)    -- 0 = понедельник
ORDER BY s.time;

-- 3. Статистика приёмов за последнюю неделю
SELECT
    m.name,
    COUNT(i.id) AS total,
    COUNT(CASE WHEN i.status = 'taken' THEN 1 END) AS taken,
    COUNT(CASE WHEN i.status = 'missed' THEN 1 END) AS missed,
    ROUND(
        100.0 * COUNT(CASE WHEN i.status = 'taken' THEN 1 END) / NULLIF(COUNT(i.id), 0),
        1
    ) AS adherence_percent
FROM medications m
JOIN schedules s ON s.medication_id = m.id
LEFT JOIN intakes i ON i.schedule_id = s.id
    AND i.scheduled_for >= NOW() - INTERVAL '7 days'
WHERE m.user_id = 1
GROUP BY m.name
ORDER BY adherence_percent;

-- 4. Пользователи, которые пропустили приём сегодня
SELECT DISTINCT u.email, m.name
FROM users u
JOIN medications m ON m.user_id = u.id
JOIN schedules s ON s.medication_id = m.id
LEFT JOIN intakes i ON i.schedule_id = s.id
    AND i.scheduled_for::date = CURRENT_DATE
WHERE i.status = 'missed'
   OR (i.id IS NULL AND s.time < CURRENT_TIME);
```

---

## Частые ошибки

### 1. UPDATE/DELETE без WHERE

```sql
-- НЕПРАВИЛЬНО: обновит ВСЕ записи в таблице!
UPDATE medications SET is_active = FALSE;

-- ПРАВИЛЬНО: указывайте WHERE
UPDATE medications SET is_active = FALSE WHERE id = 5;
```

**Совет:** в продакшене всегда сначала делайте SELECT с тем же WHERE,
чтобы убедиться, что затронете нужные строки:

```sql
-- Сначала проверяем
SELECT * FROM medications WHERE user_id = 1 AND name = 'Омега-3';
-- Убедились, что это нужная запись? Тогда обновляем
UPDATE medications SET dosage = '2000 мг' WHERE user_id = 1 AND name = 'Омега-3';
```

### 2. Забыли NOT NULL

```sql
-- НЕПРАВИЛЬНО: email может быть NULL (пустым)
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255)        -- Ой, забыли NOT NULL!
);

-- ПРАВИЛЬНО:
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL
);
```

### 3. Неправильный тип данных

```sql
-- НЕПРАВИЛЬНО: хранить цену как строку
CREATE TABLE products (
    price VARCHAR(20)    -- '19.99' -- строка, нельзя складывать!
);

-- ПРАВИЛЬНО:
CREATE TABLE products (
    price NUMERIC(10, 2) -- 19.99 -- число, можно считать SUM, AVG
);
```

### 4. N+1 проблема (много маленьких запросов вместо одного)

```sql
-- НЕПРАВИЛЬНО: 1 запрос на пользователя + N запросов на его лекарства
SELECT * FROM users;
-- Потом для КАЖДОГО пользователя:
SELECT * FROM medications WHERE user_id = 1;
SELECT * FROM medications WHERE user_id = 2;
SELECT * FROM medications WHERE user_id = 3;
-- ... и так далее (N дополнительных запросов!)

-- ПРАВИЛЬНО: один запрос с JOIN
SELECT u.email, m.name, m.dosage
FROM users u
LEFT JOIN medications m ON m.user_id = u.id;
```

### 5. SELECT * в продакшене

```sql
-- НЕПРАВИЛЬНО: тащим все столбцы, включая ненужные
SELECT * FROM users;  -- password_hash тоже достанем? Опасно!

-- ПРАВИЛЬНО: только нужные столбцы
SELECT id, email, created_at FROM users;
```

### 6. Строковое сравнение дат

```sql
-- НЕПРАВИЛЬНО: сравнение строк, а не дат
SELECT * FROM intakes WHERE scheduled_for > '2025-01-15';
-- Может работать, но ненадёжно: '2025-2-1' > '2025-12-31' (строковое сравнение!)

-- ПРАВИЛЬНО: использовать типы дат
SELECT * FROM intakes
WHERE scheduled_for > TIMESTAMP '2025-01-15 00:00:00';
-- Или:
SELECT * FROM intakes
WHERE scheduled_for::date = CURRENT_DATE;
```

---

## Практика

### Задание 1: Создание таблиц (уровень: начинающий)

Создайте таблицу `doctors` со следующими столбцами:
- `id` -- автоинкрементный первичный ключ
- `name` -- имя врача (обязательное, до 255 символов)
- `specialization` -- специализация (до 100 символов)
- `phone` -- телефон (до 20 символов, уникальный)
- `created_at` -- дата создания записи (по умолчанию -- текущее время)

Затем добавьте столбец `doctor_id` в таблицу `medications` как внешний ключ.

<details>
<summary>Решение</summary>

```sql
CREATE TABLE doctors (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    specialization VARCHAR(100),
    phone VARCHAR(20) UNIQUE,
    created_at TIMESTAMP DEFAULT NOW()
);

ALTER TABLE medications
ADD COLUMN doctor_id INTEGER REFERENCES doctors(id);
```

</details>

### Задание 2: Запросы SELECT (уровень: начинающий)

Напишите запросы для IsterApp:

1. Получить все витамины (type = 'vitamin') пользователя с id = 1
2. Получить лекарства, добавленные за последний месяц
3. Получить количество лекарств каждого типа

<details>
<summary>Решение</summary>

```sql
-- 1. Витамины пользователя
SELECT name, dosage
FROM medications
WHERE user_id = 1 AND type = 'vitamin' AND is_active = TRUE;

-- 2. Лекарства за последний месяц
SELECT name, type, created_at
FROM medications
WHERE created_at >= NOW() - INTERVAL '1 month'
ORDER BY created_at DESC;

-- 3. Количество по типам
SELECT type, COUNT(*) AS count
FROM medications
WHERE is_active = TRUE
GROUP BY type
ORDER BY count DESC;
```

</details>

### Задание 3: JOIN и агрегация (уровень: средний)

1. Напишите запрос, который покажет для каждого пользователя: email, количество
   активных лекарств и количество расписаний.
2. Найдите лекарство с наибольшим количеством пропущенных приёмов (status = 'missed').

<details>
<summary>Решение</summary>

```sql
-- 1. Статистика по пользователям
SELECT
    u.email,
    COUNT(DISTINCT m.id) AS medications_count,
    COUNT(DISTINCT s.id) AS schedules_count
FROM users u
LEFT JOIN medications m ON m.user_id = u.id AND m.is_active = TRUE
LEFT JOIN schedules s ON s.medication_id = m.id AND s.is_active = TRUE
GROUP BY u.email;

-- 2. Лекарство с наибольшим количеством пропусков
SELECT
    m.name,
    COUNT(i.id) AS missed_count
FROM medications m
JOIN schedules s ON s.medication_id = m.id
JOIN intakes i ON i.schedule_id = s.id
WHERE i.status = 'missed'
GROUP BY m.name
ORDER BY missed_count DESC
LIMIT 1;
```

</details>

### Задание 4: Проектирование схемы (уровень: продвинутый)

Добавьте в IsterApp функциональность "Аптечка": пользователь может отслеживать
остатки лекарств (сколько таблеток осталось в упаковке). Спроектируйте таблицу
`inventory` и напишите запрос, который покажет лекарства, которые скоро
закончатся (менее 7 дней запаса при текущем расписании приёма).

<details>
<summary>Подсказка</summary>

Вам понадобится:
- Таблица `inventory` с полями: medication_id, quantity, pills_per_intake
- Подсчёт количества приёмов в неделю из таблицы schedules
- Деление остатка на приёмы в день для расчёта "дней запаса"

</details>

<details>
<summary>Решение</summary>

```sql
-- Создаём таблицу остатков
CREATE TABLE inventory (
    id SERIAL PRIMARY KEY,
    medication_id INTEGER NOT NULL
        REFERENCES medications(id) ON DELETE CASCADE,
    quantity INTEGER NOT NULL DEFAULT 0,        -- сколько осталось
    pills_per_intake INTEGER NOT NULL DEFAULT 1, -- таблеток за приём
    updated_at TIMESTAMP DEFAULT NOW()
);

-- Запрос: лекарства, которые закончатся менее чем за 7 дней
SELECT
    m.name,
    inv.quantity AS pills_left,
    -- Считаем приёмов в неделю (кол-во дней * кол-во расписаний)
    SUM(array_length(s.days_of_week, 1)) AS intakes_per_week,
    -- Дней запаса
    ROUND(
        inv.quantity::numeric / NULLIF(
            SUM(array_length(s.days_of_week, 1)) * inv.pills_per_intake / 7.0,
            0
        ),
        1
    ) AS days_remaining
FROM inventory inv
JOIN medications m ON m.id = inv.medication_id
JOIN schedules s ON s.medication_id = m.id AND s.is_active = TRUE
WHERE m.is_active = TRUE
GROUP BY m.name, inv.quantity, inv.pills_per_intake
HAVING inv.quantity::numeric / NULLIF(
    SUM(array_length(s.days_of_week, 1)) * inv.pills_per_intake / 7.0,
    0
) < 7
ORDER BY days_remaining;
```

</details>

---

## Что дальше

Теперь, когда вы знаете основы SQL, переходите к следующим темам:

1. **[PostgreSQL -- мощная СУБД](./02-postgresql.md)** -- уникальные возможности
   PostgreSQL: JSONB, массивы, транзакции, ACID
2. **[SQLAlchemy ORM](./03-sqlalchemy-orm.md)** -- как писать SQL на Python
   (спойлер: намного удобнее)
3. **[Асинхронная работа с БД](./04-async-database.md)** -- как не блокировать
   сервер при запросах к базе
4. **[Alembic -- миграции](./05-alembic-migrations.md)** -- версионирование
   структуры базы данных

**Полезные ресурсы:**
- [PostgreSQL Tutorial](https://www.postgresqltutorial.com/) -- интерактивные уроки
- [SQL Zoo](https://sqlzoo.net/) -- тренажёр SQL-запросов
- [Use The Index, Luke](https://use-the-index-luke.com/) -- всё об индексах
