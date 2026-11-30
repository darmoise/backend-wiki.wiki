# Архитектура хранения
MVCC реализован через undo segments, таким образом при изменении строки сохраняется "старое значение" в undo, а сама строка обновляется на месте, при необходимости можно восстановить старую версию из undo. В таблице хранится только текущее значение, а undo содержит «откаты» к прошлым версиям. Пока есть активные запросы/транзакции, начатые до изменения строки, undo для этой строки нужно хранить. Как только все транзакции, которым могла понадобиться старая версия, завершились, undo-сегмент можно переписать под новые изменения.

# Изоляция транзакций
## READ COMMITTED (по умолчанию)
* каждый запрос видит снимок базы на момент начала запроса;
* следующий запрос в той же транзакции может увидеть новые коммиты;
* полностью предотвращены dirty reads;
* возможны non-repeatable read и phantom read.

## SERIALIZABLE
* работает как snapshot isolation: вся транзакция видит снимок базы на момент её старта;
* нет non-repeatable read;
* phantom read ведёт себя иначе: Oracle бросает ошибку (ORA-08177: can't serialize access for this transaction), если транзакции конфликтуют.
* реализовано через SCN (System Change Number).


# Основные объекты схемы
Объект схемы | Описание | Назначение / Комментарии
-- | -- | --
TABLE | Таблица с данными | Основной объект хранения данных
VIEW | Логическое представление SQL-запроса | Упрощение доступа, безопасность, инкапсуляция логики
MATERIALIZED VIEW | Представление с сохранёнными данными | Ускорение отчётов, агрегаций, периодическое обновление
SEQUENCE | Счётчик для генерации уникальных чисел | Часто используется для id
INDEX | Структура ускоренного поиска | Улучшает производительность WHERE, JOIN, ORDER BY
SYNONYM | Псевдоним для другого объекта | Упрощение доступа, особенно к объектам в других схемах
CONSTRAINT | Ограничение целостности данных | NOT NULL, CHECK, UNIQUE, PRIMARY KEY, FOREIGN KEY
CHECK | Частный случай ограничения — проверка логического условия | Например: salary > 0
TRIGGER | Код, автоматически вызываемый при событии | Аудит, логирование, валидация
PROCEDURE | Именованный блок PL/SQL без возврата значения | Выполнение логики/действий (INSERT/UPDATE и др.)
FUNCTION | Именованный блок PL/SQL с возвратом значения | Можно использовать в SQL-выражениях
PACKAGE | Группа процедур, функций, переменных и типов | Организация кода, инкапсуляция, переиспользование
TYPE | Пользовательский тип данных | Для объектно-ориентированных структур и коллекций
TABLESPACE | Логический контейнер хранения физических файлов данных | Позволяет разделять данные по дискам, схемам, нагрузке
DATABASE LINK | Ссылка на удалённую БД | Используется для запросов к другим базам через @link_name

# Concurrency
Ситуация | PostgreSQL | Oracle
-- | -- | --
Читатель vs Писатель | Не блокируют (новые версии в heap) | Не блокируют (undo восстанавливает старое)
Писатель vs Писатель | Row-level lock, вторая ждёт | Row-level lock, вторая ждёт
Очистка старых версий | VACUUM / autovacuum | Автоочистка undo
Проблемы | bloat, если нет vacuum | snapshot too old (недостаточно undo)

# Индексы
* B-Tree Index (default) — классический, сбалансированное дерево;
* Bitmap Index — уникальная фича Oracle, отлично для аналитики, колонок с малым числом значений (например, пол, статус). Не подходит для OLTP, т.к. обновления дорогие (изменение одного значения может затронуть много битов);
* Function-based Index — индекс по выражению (CREATE INDEX idx ON users(UPPER(name)));
* Reverse Key Index — разворачивает ключ задом наперёд, помогает убрать конкуренцию при вставке последовательных значений (например, sequence id), все новые значения попадают в правый край индекса, в результате все процессы пишут в один и тот же блок индекса -> конкуренция;
* Clustered Index (Index-organized table, IOT) — таблица хранится сразу в виде B-Tree по ключу;
* Partitioned Index — индексы могут быть секционированы вместе с таблицей, чтобы разбить таблицу на несколько секций.

# Последовательности и автоинкремент
Для генерации уникальных значений используются отдельные объекты — SEQUENCE. Это независимый счётчик, который можно дергать через NEXTVAL и CURRVAL. 
Например:
```sql
CREATE SEQUENCE user_seq START WITH 1 INCREMENT BY 1;
INSERT INTO users(id, name) VALUES (user_seq.NEXTVAL, 'Alice');
```

С версии 12c Oracle добавил поддержку IDENTITY columns (SQL-standard). 
Теперь можно определить автоинкремент прямо при создании таблицы, без явного вызова NEXTVAL:
```sql
CREATE TABLE users (
  id NUMBER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name VARCHAR2(100)
);
```

# Join'ы
Тип JOIN | Что делает
-- | -- 
INNER JOIN | Берёт только совпадающие строки из обеих таблиц
LEFT OUTER JOIN | Все строки из левой, + совпавшие из правой
RIGHT OUTER JOIN | Все строки из правой, + совпавшие из левой
FULL OUTER JOIN | Все строки из обеих, где нет совпадений — NULL
CROSS JOIN | Декартово произведение (каждая строка с каждой)
SELF JOIN | Таблица соединяется сама с собой
NATURAL JOIN | Авто-поиск общих колонок

# Работа с датами
Функция / операция | Пример | Результат / назначение
-- | -- | --
SYSDATE | SELECT SYSDATE FROM dual; | Текущая дата и время (по серверу)
SYSTIMESTAMP | SELECT SYSTIMESTAMP FROM dual; | Текущая дата/время с наносекундами и таймзоной
ADD_MONTHS(d, n) | ADD_MONTHS(SYSDATE, 2) | Дата через 2 месяца
MONTHS_BETWEEN(d1, d2) | MONTHS_BETWEEN(DATE '2025-08-22', DATE '2025-07-22') | Разница в месяцах
NEXT_DAY(d, 'MONDAY') | NEXT_DAY(SYSDATE, 'MONDAY') | Ближайший понедельник после даты
LAST_DAY(d) | LAST_DAY(SYSDATE) | Последний день месяца
TRUNC(d) | TRUNC(SYSDATE) | Отбрасывает время (оставляет только дату)
TRUNC(d, 'MM') | TRUNC(SYSDATE, 'MM') | Первый день месяца
TRUNC(d, 'YYYY') | TRUNC(SYSDATE, 'YYYY') | Первый день года
EXTRACT(part FROM d) | EXTRACT(YEAR FROM SYSDATE) | Извлекает компонент даты (год, месяц, день, час…)
INTERVAL YEAR TO MONTH | Интервал в годах и месяцах
INTERVAL DAY TO SECOND | Интервал в днях, часах, минутах, секундах и долях секунды
Арифметика с числами | SYSDATE + 7 | Дата через 7 дней
Арифметика с интервалами | SYSTIMESTAMP + INTERVAL '3' HOUR | Время через 3 часа

# Типы данных
Категория | Тип данных | Описание / Особенности
-- | -- | --
Числовые | NUMBER(p,s) | Универсальный числовой тип, p — точность (макс. 38), s — масштаб (кол-во знаков после запятой). Примеры: NUMBER(5) = до 99999, NUMBER(8,2) = до 999999.99
  | INTEGER | Синоним NUMBER(38,0)
  | FLOAT(p) | Число с плавающей точкой (бинарная точность p, макс. 126)
  | BINARY_FLOAT | 32-битное число с плавающей точкой (IEEE 754)
  | BINARY_DOUBLE | 64-битное число с плавающей точкой (IEEE 754)
Символьные | CHAR(n) | Фиксированная длина, дополняется пробелами до n
  | VARCHAR2(n) | Переменной длины, максимум 4000 символов (в таблицах). Основной строковый тип
  | NCHAR(n) | Юникод-строка фиксированной длины (нац. набор символов)
  | NVARCHAR2(n) | Юникод-строка переменной длины
Дата и время | DATE | Дата + время (точность до секунд)
Логические | Отсутствует | Отдельного BOOLEAN в таблицах нет (только в PL/SQL). Обычно моделируют CHAR(1) или NUMBER(1)
Большие объекты (LOB) | CLOB | Текст до 4 ГБ
  | NCLOB | Юникод-текст до 4 ГБ
  | BLOB | Двоичные данные до 4 ГБ
  | BFILE | Ссылка на внешний файл в файловой системе (только чтение)
Прочие | RAW(n) | Двоичные данные фиксированной длины (макс. 2000 байт)
  | LONG | Устаревший текстовый тип (до 2 ГБ, но почти не используется)
  | LONG RAW | Устаревший двоичный тип (до 2 ГБ, замещён BLOB)
  | ROWID | Уникальный физический идентификатор строки в таблице
  | UROWID | Расширенный ROWID для объектов, хранящихся не в обычных heap-таблицах

# SQL и DML (Data Manipulation Language)
## `MERGE INTO`
Позволяет в одной команде одновременно:
* обновить запись, если она уже есть;
* вставить новую, если её нет.

**Пример:**
```sql
MERGE INTO employees e
USING (SELECT 100 AS id, 'Alice' AS name FROM dual) src
ON (e.id = src.id)
WHEN MATCHED THEN
  UPDATE SET e.name = src.name
WHEN NOT MATCHED THEN
  INSERT (id, name) VALUES (src.id, src.name);
```

## `WITH` (Common Table Expression, CTE)
Позволяет создать временные подзапросы, которые можно переиспользовать.

**Пример:**
```sql
WITH top_depts AS (
  SELECT department_id FROM departments WHERE location_id = 1700
)
SELECT * FROM employees WHERE department_id IN (SELECT department_id FROM top_depts);
```

## `MODEL` clause
Позволяет делать **многомерные вычисления прямо в SQL** — как будто это Excel-таблица.
Редко спрашивают на собесах, но иногда упоминают как уникальную фичу Oracle.

**Пример:**
```sql
SELECT region, year, sales
FROM sales_data
MODEL
  -- PARTITION BY разбивает данные на независимые "модели" по региону.
  -- Каждая группа обрабатывается отдельно.
  PARTITION BY (region)
  
  -- DIMENSION BY задаёт "оси" — в данном случае измерением является год.
  -- То есть данные будут восприниматься как многомерная таблица (матрица),
  -- где каждая строка — это конкретный region + year.
  DIMENSION BY (year)
  
  -- MEASURES — указывает колонку таблицы, с которыми будет работать модель.
  -- Например, числовые данные, которые можно рассчитать.
  MEASURES (sales)

  -- RULES — собственно, бизнес-логика: как вычислять новые значения.
  -- Здесь мы создаём прогноз на 2025 год, увеличив продажи 2024 года на 10%.
  RULES (
    sales[2025] = sales[2024] * 1.10
  );
```

## `CONNECT BY ... START WITH`: иерархические запросы
Позволяет строить дерево (`parent_id -> id`) внутри таблицы. Уникальная фича Oracle.

**Есть таблица:**
id | name | parent_id
-- | -- | --
1 | Electronics | (NULL)
2 | Phones | 1
3 | Laptops | 1
4 | Smartphones | 2
5 | Feature Phones | 2
6 | Ultrabooks | 3
7 | Gaming Laptops | 3
8 | Accessories | 1
9 | Chargers | 8

**Пример запроса:**
```sql
SELECT id, name, LEVEL -- LEVEL это глубина узла: 1 - только верхний, 2 - непосредственные дети корня, 3 - внутри корня и т.д.
FROM categories
START WITH parent_id IS NULL
CONNECT BY PRIOR id = parent_id; -- PRIOR указывает, что что это связь родитель -> потомок
```

### `PIVOT` / `UNPIVOT`: поворот таблиц
Есть данные по вертикали (строки), их можно превратить в горизонтальные колонки, сгруппированные по какому-то признаку.

Допустим, у тебя есть таблица продаж по месяцам:
year | month | sales
-- | -- | --
2024 | JAN | 100
2024 | FEB | 120
2024 | MAR | 130

Можем получить:
year | JAN | FEB | MAR
-- | -- | -- | --
2024 | 100 | 120 | 130

**Пример 1:**
```sql
SELECT * FROM (
  SELECT department_id, job_id, salary FROM employees
)
PIVOT (
  AVG(salary) FOR job_id IN ('SA_REP', 'AD_VP')
);
```

**Пример 2:**
```sql
SELECT * FROM (
  SELECT employee_id, q1, q2, q3 FROM sales
)
UNPIVOT (
  amount FOR quarter IN (q1 AS 'Q1', q2 AS 'Q2', q3 AS 'Q3')
);
```

## `ROWNUM` vs `ROW_NUMBER()`
|             | `ROWNUM`                          | `ROW_NUMBER()`                            |
| ----------- | --------------------------------- | ----------------------------------------- |
| Что это     | Псевдостолбец                     | Аналитическая функция                     |
| Поведение   | Присваивается до сортировки при получении строк в порядке их получения      | Присваивается после сортировки            |
| Ограничения | Нельзя сказать `WHERE ROWNUM > 1` | Можно использовать с `OVER(ORDER BY ...)` |

**Пример:**
```sql
SELECT * FROM (
  SELECT e.*, ROW_NUMBER() OVER (ORDER BY salary DESC) AS rn
  FROM employees e
)
WHERE rn <= 3;
```

# Procedural Language / SQL (PL/SQL)
Процедурное расширение SQL в Oracle, очень похоже на язык программирования (есть переменные, циклы, условия, обработка ошибок).

**Анонимный блок (одноразовый исполняемый блок):**
```sql
DECLARE
  v_name VARCHAR2(50); -- аргумент 1
  v_salary NUMBER := 1000; -- аргумент 2 
BEGIN
  SELECT first_name INTO v_name
  FROM employees
  WHERE employee_id = 100;

  v_salary := v_salary * 1.2;

  DBMS_OUTPUT.PUT_LINE('Name: ' || v_name || ', Salary: ' || v_salary); -- вывод в консоль
END;
```

**Условиям и циклы:**
```sql
BEGIN
  FOR i IN 1..5 LOOP
    DBMS_OUTPUT.PUT_LINE('Iteration ' || i);
  END LOOP;

  IF SYSDATE < TO_DATE('2025-01-01','YYYY-MM-DD') THEN
    DBMS_OUTPUT.PUT_LINE('Before 2025');
  ELSE
    DBMS_OUTPUT.PUT_LINE('After 2025');
  END IF;
END;
```

**Процедуры и функции:**
```sql
CREATE OR REPLACE PROCEDURE greet_employee(p_id NUMBER) IS
  v_name VARCHAR2(50);
BEGIN
  SELECT first_name INTO v_name FROM employees WHERE employee_id = p_id;
  DBMS_OUTPUT.PUT_LINE('Hello, ' || v_name);
END;

CREATE OR REPLACE FUNCTION get_salary(p_id NUMBER) RETURN NUMBER IS
  v_salary NUMBER;
BEGIN
  SELECT salary INTO v_salary FROM employees WHERE employee_id = p_id;
  RETURN v_salary;
END;
```

Вызов процедуры из Java через JDBC (`CallableStatement`, `{call proc(?, ?)}`): см. JDBC.md.

**Исключения:**
```sql
BEGIN
  UPDATE employees
  SET salary = salary * 1.1
  WHERE employee_id = 9999;

  IF SQL%ROWCOUNT = 0 THEN
    RAISE_APPLICATION_ERROR(-20001, 'Employee not found');
  END IF;
EXCEPTION
  WHEN OTHERS THEN
    DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
```