# Лабораторная работа 1
## Постановка задачи
Вариант 38: Фитнес-трекер и планировщик тренировок
*Сущности:*
    Упражнения (наименование, группа мышц, тип),
    Тренировки (дата, продолжительность),
    Пользователи (ID, ФИО, цель).

*Процессы:* (Отношения)
Пользователи выполняют тренировки, состоящие из нескольких упражнений с определенным количеством подходов и повторений.

*Выходные документы:*
- Для заданного пользователя выдать прогресс по рабочему весу в определенном упражнении за последний месяц, отсортированный по дате.
- Выдать статистику по наиболее часто прорабатываемым группам мышц за указанный период, отсортированную по убыванию частоты.


## Базовые сущности
- Пользователь(ID, ФИО, цель)
- Упражнение(ID, наименование, группа_мышц, тип)
- Тренировка(ID, пользователь_ID, дата, продолжительность)
- Выполненное_упражнение(ID, тренировка_ID, упражнение_ID, подходы, повторения, вес_кг)

## Процессы(Отношения)
- [Пользователь] --(выполняет)--> [Тренировка]  (1:N)
- [Тренировка] --(включает)--> [Выполненное_упражнение] (1:N)
- [Упражнение] --(используется в)--> [Выполненное_упражнение] (1:N)

[Выполненное_упражнение] содержит атрибуты:
- подходы
- повторения
- вес_кг

## Логическая модель :
СУЩНОСТИ:
1. Пользователь (User)
- user_id (PK, Primary Key) - Уникальный идентификатор пользователя.
- full_name (VARCHAR) - Фамилия Имя Отчество.
- goal (TEXT) - Цель занятий (например, "похудение", "набор массы", "поддержание формы").
2. Упражнение (Exercise)
- exercise_id (PK) - Уникальный идентификатор упражнения.
- name (VARCHAR) - Наименование упражнения (например, "Жим штанги лежа", "Присед со штангой").
- muscle_group (VARCHAR) - Группа мышц (например, "Грудь", "Ноги", "Спина").
- type (VARCHAR) - Тип упражнения (например, "Силовое", "Кардио", "Функциональное").
3. Тренировка (Workout)
- workout_id (PK) - Уникальный идентификатор тренировки.
- user_id (FK, Foreign Key) -> Пользователь(user_id) - Ссылка на пользователя.
- date (DATE) - Дата проведения тренировки.
- duration_minutes (INTEGER) - Продолжительность тренировки в минутах.
4. Выполненное_упражнение (Completed_Exercise)
- completed_exercise_id (PK) - Уникальный идентификатор записи о выполненном упражнении.
- workout_id (FK) -> Тренировка(workout_id) - Ссылка на тренировку.
- exercise_id (FK) -> Упражнение(exercise_id) - Ссылка на упражнение.
- sets (INTEGER) - Количество выполненных подходов.
- reps (INTEGER) - Количество повторений в каждом подходе.
- weight_kg (DECIMAL) - Рабочий вес в килограммах для этого упражнения в данной тренировке.

СВЯЗИ:

1)Пользователь (1) -----< Тренировка (N)
- Один пользователь может иметь много тренировок.
- Одна тренировка принадлежит только одному пользователю.

2)Тренировка (1) -----< Выполненное_упражнение (N)
- В одной тренировке может быть выполнено несколько упражнений.
- Одно выполненное упражнение принадлежит только одной тренировке.

3)Упражнение (1) -----< Выполненное_упражнение (N)
- Одно упражнение (например, "Присед") может быть выполнено в многих тренировках разными пользователями.
- Одна запись в Выполненное_упражнение ссылается на одно конкретное упражнение.

## Физическая модель


```sql
-- Создание таблицы Пользователь

CREATE TABLE User (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(255) NOT NULL,
    goal TEXT
);

-- Создание таблицы Упражнение
CREATE TABLE Exercise (
    exercise_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    muscle_group VARCHAR(100) NOT NULL,
    type VARCHAR(100) NOT NULL
);

-- Создание таблицы Тренировка
CREATE TABLE Workout (
    workout_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT NOT NULL,
    date DATE NOT NULL,
    duration_minutes INT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES User(user_id) ON DELETE CASCADE
);

-- Создание таблицы Выполненное_упражнение
CREATE TABLE Completed_Exercise (
    completed_exercise_id INT AUTO_INCREMENT PRIMARY KEY,
    workout_id INT NOT NULL,
    exercise_id INT NOT NULL,
    sets INT NOT NULL CHECK (sets > 0),
    reps INT NOT NULL CHECK (reps > 0),
    weight_kg DECIMAL(8, 2) CHECK (weight_kg >= 0), -- Вес может быть 0 для кардио/собственного веса
    FOREIGN KEY (workout_id) REFERENCES Workout(workout_id) ON DELETE CASCADE,
    FOREIGN KEY (exercise_id) REFERENCES Exercise(exercise_id)
);

-- Создание индексов для ускорения запросов
CREATE INDEX idx_workout_date ON Workout(date);
CREATE INDEX idx_completed_exercise_workout_id ON Completed_Exercise(workout_id);
CREATE INDEX idx_completed_exercise_exercise_id ON Completed_Exercise(exercise_id);
```

## Проверка нормальных форм

Проверка:
```text
** 1. Первая нормальная форма (1NF)

Требования: Все атрибуты атомарны, нет повторяющихся групп.

- User: ✅ user_id, full_name, goal - атомарны

- Exercise: ✅ exercise_id, name, muscle_group, type - атомарны

- Workout: ✅ workout_id, user_id, date, duration_minutes - атомарны

- Completed_Exercise: ✅ completed_exercise_id, workout_id, exercise_id, sets, reps, weight_kg - атомарны

** 2. Вторая нормальная форма (2NF)

Требования: Выполнена 1NF + все неключевые атрибуты полностью зависят от всего первичного ключа.

Анализ по таблицам:

- User (PK: user_id)

full_name ✅ зависит от всего PK

goal ✅ зависит от всего PK

- Exercise (PK: exercise_id)

name ✅ зависит от всего PK

muscle_group ✅ зависит от всего PK

type ✅ зависит от всего PK

- Workout (PK: workout_id)

user_id ✅ зависит от всего PK

date ✅ зависит от всего PK

duration_minutes ✅ зависит от всего PK

- Completed_Exercise (PK: completed_exercise_id)

workout_id ✅ зависит от всего PK

exercise_id ✅ зависит от всего PK

sets ✅ зависит от всего PK

reps ✅ зависит от всего PK

weight_kg ✅ зависит от всего PK

** 3. Третья нормальная форма (3NF)

Требования: Выполнена 2NF + нет транзитивных зависимостей (неключевые атрибуты не зависят от других неключевых атрибутов).

Проверка транзитивных зависимостей:

- User: Нет транзитивных зависимостей

full_name → goal ❌ (ФИО не определяет цель)

- Exercise:

name → muscle_group? ❌ (разные упражнения могут быть на одну группу мышц)

name → type? ❌ (одно упражнение не определяет тип)

muscle_group → type? ❌ (группа мышц не определяет тип упражнения)

- Workout:

user_id → date? ❌ (пользователь не определяет дату тренировки)

user_id → duration_minutes? ❌

- Completed_Exercise:

exercise_id → weight_kg? ❌ (упражнение не определяет вес)

workout_id → sets? ❌ (тренировка не определяет подходы)

Вывод: ✅ Все таблицы соответствуют 3NF

** 4. Нормальная форма Бойса-Кодда (BCNF)

Требования: Более строгая версия 3NF - каждая детерминанта является потенциальным ключом.

Поиск детерминантов:

Exercise таблица:

name → exercise_id? ❌ (не уникально - могут быть "Приседания со штангой" и "Приседания с гантелями")

name → muscle_group? ❌

name → type? ❌

User таблица:

full_name → user_id? ❌ (полные тезки)

Вывод: ✅ Все таблицы соответствуют BCNF, так как нет нетривиальных детерминантов, которые не были бы потенциальными ключами.
```

## Примеры запросов для "Выходных документов"

Подготовка тестовых данных

```sql

-- Заполняем таблицы тестовыми данными
INSERT INTO User (user_id, full_name, goal) VALUES
(1, 'Иванов Алексей Петрович', 'Набор мышечной массы'),
(2, 'Смирнова Мария Сергеевна', 'Похудение'),
(3, 'Петров Дмитрий Иванович', 'Поддержание формы');

INSERT INTO Exercise (exercise_id, name, muscle_group, type) VALUES
(1, 'Жим штанги лежа', 'Грудь', 'Силовое'),
(2, 'Приседания со штангой', 'Ноги', 'Силовое'),
(3, 'Становая тяга', 'Спина', 'Силовое'),
(4, 'Подтягивания', 'Спина', 'Силовое'),
(5, 'Жим гантелей сидя', 'Плечи', 'Силовое'),
(6, 'Сгибания рук со штангой', 'Бицепс', 'Силовое'),
(7, 'Бег на дорожке', 'Ноги', 'Кардио');

INSERT INTO Workout (workout_id, user_id, date, duration_minutes) VALUES
(1, 1, '2024-01-10', 75),
(2, 1, '2024-01-15', 80),
(3, 1, '2024-01-22', 70),
(4, 1, '2024-01-29', 85),
(5, 2, '2024-01-12', 60),
(6, 2, '2024-01-19', 65),
(7, 3, '2024-01-08', 90);

INSERT INTO Completed_Exercise (workout_id, exercise_id, sets, reps, weight_kg) VALUES
-- Прогресс Иванова Алексея в жиме лежа
(1, 1, 4, 8, 60.0),
(2, 1, 4, 8, 62.5),
(3, 1, 4, 8, 65.0),
(4, 1, 4, 8, 67.5),

-- Другие упражнения Иванова
(1, 2, 4, 6, 80.0),
(1, 6, 3, 10, 20.0),
(2, 3, 4, 6, 90.0),
(2, 5, 3, 10, 18.0),
(3, 2, 4, 6, 82.5),
(3, 4, 3, 8, 0.0), -- Собственный вес
(4, 3, 4, 6, 92.5),
(4, 5, 3, 10, 20.0),

-- Тренировки Смирновой Марии
(5, 7, 1, 1, 0.0), -- Кардио
(5, 1, 3, 12, 30.0),
(6, 2, 3, 15, 40.0),
(6, 4, 3, 10, 0.0),

-- Тренировки Петрова Дмитрия
(7, 1, 4, 10, 50.0),
(7, 2, 4, 8, 70.0),
(7, 3, 4, 8, 80.0);
```

## Запрос 1: Прогресс по рабочему весу для заданного пользователя и упражнения

```sql

SELECT
    u.full_name AS 'Пользователь',
    e.name AS 'Упражнение',
    w.date AS 'Дата тренировки',
    ce.sets AS 'Подходы',
    ce.reps AS 'Повторения',
    ce.weight_kg AS 'Вес (кг)',
    ROUND(ce.sets * ce.reps * ce.weight_kg, 2) AS 'Общий тоннаж'
FROM Completed_Exercise ce
JOIN Workout w ON ce.workout_id = w.workout_id
JOIN Exercise e ON ce.exercise_id = e.exercise_id
JOIN User u ON w.user_id = u.user_id
WHERE u.user_id = 1  -- Иванов Алексей
    AND e.name = 'Жим штанги лежа'
    AND w.date >= '2024-01-01'
    AND w.date <= '2024-01-31'
ORDER BY w.date ASC;

```
```text
Пользователь         | Упражнение        | Дата       | Подходы | Повторения | Вес (кг) | Общий тоннаж
Иванов Алексей П.    | Жим штанги лежа   | 2024-01-10 |    4    |     8      |   60.0   |   1920.00
Иванов Алексей П.    | Жим штанги лежа   | 2024-01-15 |    4    |     8      |   62.5   |   2000.00
Иванов Алексей П.    | Жим штанги лежа   | 2024-01-22 |    4    |     8      |   65.0   |   2080.00
Иванов Алексей П.    | Жим штанги лежа   | 2024-01-29 |    4    |     8      |   67.5   |   2160.00
```

## Вариант 2: С анализом прогресса

```sql
SELECT
    w.date AS 'Дата',
    ce.weight_kg AS 'Вес',
    ce.sets AS 'Подходы',
    ce.reps AS 'Повторения',
    ROUND(ce.weight_kg - LAG(ce.weight_kg) OVER (ORDER BY w.date), 2) AS 'Прирост веса',
    ROUND((ce.weight_kg - LAG(ce.weight_kg) OVER (ORDER BY w.date)) / 
          LAG(ce.weight_kg) OVER (ORDER BY w.date) * 100, 2) AS 'Прирост %'
FROM Completed_Exercise ce
JOIN Workout w ON ce.workout_id = w.workout_id
JOIN Exercise e ON ce.exercise_id = e.exercise_id
WHERE w.user_id = 1
    AND e.name = 'Жим штанги лежа'
    AND w.date BETWEEN '2024-01-01' AND '2024-01-31'
ORDER BY w.date;
```
```text

Дата       | Вес  | Подходы | Повторения | Прирост веса | Прирост %
2024-01-10 | 60.0 |    4    |     8      |     NULL     |   NULL
2024-01-15 | 62.5 |    4    |     8      |     2.5      |   4.17
2024-01-22 | 65.0 |    4    |     8      |     2.5      |   4.00
2024-01-29 | 67.5 |    4    |     8      |     2.5      |   3.85
```
## Вариант 3: Универсальный запрос с параметрами

```sql
-- Для использования в приложении (замените :user_id и :exercise_name на реальные значения)
SET @user_id = 1;
SET @exercise_name = 'Жим штанги лежа';
SET @start_date = '2024-01-01';
SET @end_date = '2024-01-31';

SELECT
    w.date,
    ce.sets,
    ce.reps,
    ce.weight_kg,
    e.muscle_group AS 'Группа мышц'
FROM Completed_Exercise ce
JOIN Workout w ON ce.workout_id = w.workout_id
JOIN Exercise e ON ce.exercise_id = e.exercise_id
WHERE w.user_id = @user_id
    AND e.name = @exercise_name
    AND w.date BETWEEN @start_date AND @end_date
ORDER BY w.date ASC;
```

# Полученные диаграммы:
## ER-диаграмма

<img width="1308" height="344" alt="Untitled" src="https://github.com/user-attachments/assets/38c55076-7ed3-4c44-8d3e-e56ed13e1f49" />

## Логическая модель в виде Диаграммы классов

<img width="700" height="1386" alt="deepseek_mermaid_20251013_7782fe" src="https://github.com/user-attachments/assets/e342f155-88fd-47f0-a23d-6e222cb3159c" />

## Физическая модель БД

<img width="4336" height="3399" alt="deepseek_mermaid_20251013_4923c9" src="https://github.com/user-attachments/assets/aafcad8f-632b-423f-99e7-2ddcefa739d9" />


# Лабораторная работа 2
## Цель: Практическое развертывание базы данных и работа с SQL.
*Задачи :*
- 1)Преобразование ER-диаграммы в логическую модель
- 2)Проектирование физической модели
- 3)Создание DDL-запросов для PostgreSQL
- 4)Заполнение таблиц данными (минимум 4 строки)
- 5)Проверка при помощи Deepseek 4 и 5 нормальных форм (по желанию) 8-)
-  a.Делаете дамп вашей схемы данных (для командной строки пример - 'pg_dump -n eugeneai –insert study') в клиенте
-  b.Отдаете в ваш чат Deepseek с запросом на проверку
-  c.Добавляете результат в отчет
- 6)Выполнение содержательных SELECT-запросов с JOIN 2-3 таблиц (Выходные документы по заданию, их два!)

## 1. Заполнила 4 таблицы (User, Exercise, Workout, Completed_Exercise)
![5228955016406700128](https://github.com/user-attachments/assets/ad33fe7d-7bef-4eb0-8157-a212ea1db851)
![5228955016406700130](https://github.com/user-attachments/assets/0b6974a3-9eac-4e44-a5d1-e7b88777598e)
![5228955016406700129](https://github.com/user-attachments/assets/0bdbc3b6-191c-4540-827b-6a92e435fe1e)
![5228955016406700131](https://github.com/user-attachments/assets/c4636a21-8d6a-410a-af56-46dd50ac8882)

## 2. 1-й запрос. Все тренировки пользователей с деталями.
<img width="1045" height="742" alt="image" src="https://github.com/user-attachments/assets/f4eb9e89-a236-48f7-b8d0-ee8f79484930" />

## 3. 2-й запрос. Упражнения, выполненные в каждой тренировке.
<img width="773" height="526" alt="image" src="https://github.com/user-attachments/assets/4a3fcda9-298d-400a-82e8-4c14ef64f957" />
<img width="1407" height="357" alt="image" src="https://github.com/user-attachments/assets/b884523b-f5ee-4e58-8e14-1c122bc6e19b" />

## 4. 3-й запрос. Статистика по пользователям.
<img width="911" height="452" alt="image" src="https://github.com/user-attachments/assets/0c5b1a2f-be39-4485-bcfd-100b2b413d1e" />
<img width="1494" height="256" alt="image" src="https://github.com/user-attachments/assets/2b857be8-afed-42cd-8fe5-dbfcb407cf87" />

## 5. Выходные документы. 1-й документ (по заданию): Прогресс по рабочему весу в определенном упражнении за последний месяц, отсортированный по дате.
*Прогресс рабочего веса в упражнении "Приседания со штангой" за последний месяц*
<img width="706" height="452" alt="image" src="https://github.com/user-attachments/assets/c3a067d3-c290-47d5-a9c9-66ddeae10052" />
<img width="1012" height="200" alt="image" src="https://github.com/user-attachments/assets/c748192e-f7be-46aa-ab47-996b05f5f9c6" />


## 6. Выходные документы. 2-й документ: Статистика по группам мышц.
<img width="697" height="363" alt="image" src="https://github.com/user-attachments/assets/ac58735f-1246-471e-9636-2af31ade1541" />
<img width="630" height="223" alt="image" src="https://github.com/user-attachments/assets/c7a0edad-9f94-49cc-8031-3de1fba282c5" />

# Лабораторная работа 3
## Цель: Освоение механизмов абстракции данных и программных модулей.
*Задачи :*
- Создание представлений для выходных документов
- Разработка хранимых процедур с параметрами
- Оптимизация запросов через представления

## 1. Создание представлений. "Отчет по тренировкам пользователей".
<img width="855" height="539" alt="image" src="https://github.com/user-attachments/assets/316e7650-4a1b-4d01-8cc5-7b485aa0601a" />
<img width="1161" height="313" alt="image" src="https://github.com/user-attachments/assets/814a8934-7c57-451a-b022-ddabc94fd88e" />

## 2. Представление "Прогресс по упражнениям".
<img width="740" height="761" alt="image" src="https://github.com/user-attachments/assets/1631598e-112f-4750-a033-0e4c73360d65" />
<img width="1277" height="333" alt="image" src="https://github.com/user-attachments/assets/867612b6-85f1-4e7f-b597-14f5c39475d2" />

## 3. Представление "Статистика по группам мышц".
<img width="767" height="488" alt="image" src="https://github.com/user-attachments/assets/c57b86e7-57b6-4b71-b110-7a1de18fc198" />
<img width="1143" height="276" alt="image" src="https://github.com/user-attachments/assets/7eadd760-fc02-4a36-9ea9-d64b93f57ac1" />

## 4. Создание хранимых процедур.
*1. Процедура добавления новой тренировки*
<img width="855" height="508" alt="image" src="https://github.com/user-attachments/assets/4d84a815-c32e-43a0-b257-2407e31eed86" />
<img width="392" height="126" alt="image" src="https://github.com/user-attachments/assets/ae9e2ea7-98b5-4cab-a02a-a90dd6332d50" />

*2. Процедура получения статистики за период*
<img width="789" height="756" alt="image" src="https://github.com/user-attachments/assets/d3878065-96ba-4db2-b2cc-f3e48078efa2" />
<img width="470" height="178" alt="image" src="https://github.com/user-attachments/assets/c9ee58c0-3ccb-413e-9d64-2266d94efd1e" />

*3. Процедура анализа прогресса пользователя*
<img width="788" height="761" alt="image" src="https://github.com/user-attachments/assets/785cc5e4-041e-46c0-908c-77001f68f258" />
<img width="827" height="662" alt="image" src="https://github.com/user-attachments/assets/45e8b90e-1186-4857-aea2-93f74a80f51b" />
<img width="568" height="296" alt="image" src="https://github.com/user-attachments/assets/baaaef30-e890-4d16-b310-1aeff38b1691" />

## 5. Оптимизация через представления.

<img width="866" height="524" alt="image" src="https://github.com/user-attachments/assets/85264daa-fc57-49f6-b11c-43611323a9d9" />

*Проверка созданных объектов*
<img width="819" height="342" alt="image" src="https://github.com/user-attachments/assets/62ca3e91-8533-4f88-ab91-8a9d9b0945ab" />
<img width="1128" height="290" alt="image" src="https://github.com/user-attachments/assets/f83eeac1-bddb-4e71-86ca-ba5bf507b4a1" />






























