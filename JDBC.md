# JDBC (Java Database Connectivity)
JDBC представляет собой стандартный Java API для работы с реляционной базой данных через драйвер. Основная цепочка объектов состоит из `Connection`, `Statement`, `PreparedStatement` или `CallableStatement` и `ResultSet`. `JdbcTemplate` и Hibernate построены поверх JDBC.

## Три интерфейса: Statement, PreparedStatement, CallableStatement
| Тип | Получение | Назначение и параметры | Важные ограничения |
|---|---|---|---|
| `Statement` | `connection.createStatement()` | SQL передаётся строкой в `executeQuery(sql)`, `executeUpdate(sql)` или `execute(sql)`; JDBC bind placeholders (параметры запроса) нет | Конкатенация непроверенного пользовательского ввода в SQL опасна (SQL injection); сам `Statement` не «всегда небезопасен» для константного SQL |
| `PreparedStatement` | `connection.prepareStatement("SELECT ... WHERE id = ?")` | Bind placeholders `?`, `setLong(1, id)`, `setString(2, name)`; многократное исполнение с разными значениями; `executeQuery()` и `executeUpdate()` без SQL-строки в аргументе | Значения привязываются как данные, а не как новые SQL tokens (элементы синтаксиса SQL), и это не просто «подставить кавычки». `?` не предназначен для динамических имён таблиц и колонок и для структуры SQL |
| `CallableStatement` | `connection.prepareCall("{call procedure_name(?, ?)}")` | Вызов stored procedures и functions; `IN` через `setXxx`, `OUT` через `registerOutParameter`, `IN OUT` и через `setXxx`, и через `registerOutParameter`; результат через `getXxx` после `execute()` | Название Callable означает вызов routine (хранимой подпрограммы) в БД, а не Java callback; синтаксис, возврат значений и типы могут зависеть от СУБД и драйвера |

Иерархия интерфейсов: `Statement` ← `PreparedStatement` ← `CallableStatement` (каждый интерфейс расширяет предыдущий).

## Примеры
```java
// Statement: подходит для константного SQL; не конкатенировать сюда пользовательский ввод.
try (Statement st = connection.createStatement();
     ResultSet rs = st.executeQuery("SELECT id FROM employees")) {
    while (rs.next()) { System.out.println(rs.getLong(1)); }
}

// PreparedStatement: позиции параметров нумеруются с единицы.
try (PreparedStatement ps = connection.prepareStatement(
        "SELECT id FROM employees WHERE department_id = ? AND status = ?")) {
    ps.setLong(1, departmentId);
    ps.setString(2, "ACTIVE");
    try (ResultSet rs = ps.executeQuery()) {
        while (rs.next()) { System.out.println(rs.getLong("id")); }
    }
}

// CallableStatement: условная хранимая подпрограмма (routine) Oracle PL/SQL с IN и OUT.
// Процедура: calculate_bonus(p_employee_id IN NUMBER, p_bonus OUT NUMBER).
try (CallableStatement cs = connection.prepareCall("{call calculate_bonus(?, ?)}")) {
    cs.setLong(1, employeeId);
    cs.registerOutParameter(2, java.sql.Types.NUMERIC);
    cs.execute();
    java.math.BigDecimal bonus = cs.getBigDecimal(2);
}
```

Пример с `CallableStatement` условный: синтаксис и OUT-параметры зависят от СУБД и драйвера.

## SQL injection и bind-параметры
`PreparedStatement` в стандартном сценарии разделяет структуру SQL и значения параметров: параметры передаются отдельно от текста SQL, поэтому ввод не может изменить структуру запроса. Конкретный механизм зависит от драйвера: параметры могут передаваться на сервер отдельно либо подставляться на стороне клиента с экранированием.

Нельзя строить SQL через `"... WHERE name='" + userInput + "'"`. Для динамических идентификаторов (поле в `ORDER BY`, имя таблицы) выбирают значение из allowlist (заранее заданного списка допустимых значений) и безопасно строят идентификатор, а не ставят `?` вместо имени колонки. Это не оправдывает передачу целого фрагмента SQL как bind-значения.

Общая теория SQL injection: Database-Systems.md, раздел SQL injection.

## Производительность и prepare на стороне сервера
Подготовка запроса может уменьшить накладные расходы (overhead) на разбор и планирование при повторных исполнениях и облегчить пакетную отправку запросов (batch operations), но не гарантирует ускорение каждого запроса. Реальное server-side prepare (подготовка запроса на стороне сервера), кэширование и повторное использование плана выполнения зависят от драйвера и СУБД. Для pgJDBC релевантны `prepareThreshold` и statement cache (кэш подготовленных запросов), а PostgreSQL может выбирать custom или generic plan (план под конкретные значения параметров или универсальный план). Нельзя утверждать, что любой вызов `connection.prepareStatement` сразу создаёт серверный prepared plan или обязательно ускоряет запрос.

## Пул соединений
В приложении `Connection` обычно берётся из пула (например HikariCP), и `close()` у такого соединения возвращает его в пул, а не закрывает физически. Поэтому `Connection`, `PreparedStatement` и `ResultSet` закрывают через try-with-resources: иначе соединение не вернётся в пул и со временем пул будет исчерпан.
Параметры, размер, диагностику и PgBouncer см. в Spring-Data.md, раздел «HikariCP».

## Транзакции в JDBC
`Connection` по умолчанию обычно работает в режиме `autoCommit=true`: каждый SQL-запрос завершает свою транзакцию при выполнении по правилам JDBC. Чтобы выполнить несколько SQL в одной JDBC-транзакции, вызывают `setAutoCommit(false)`, затем `commit()` или `rollback()` и корректно закрывают соединение или возвращают его в пул. `Connection.autoCommit` не стоит путать с Kafka consumer `enable.auto.commit` и с публикацией Kafka producer.

## Вызов функций и процедур PostgreSQL через JDBC
Для PostgreSQL различаются функции и процедуры:
1. функции удобно вызывать параметризованным `SELECT f(?)` через `PreparedStatement`, результат читается из `ResultSet`;
2. процедуры вызываются командой `CALL p(?)`; процедуры и `CALL` доступны на сервере PostgreSQL 11 и новее;
3. `CallableStatement` с синтаксисом `{call ...}` в pgJDBC переводится в SQL согласно параметру `escapeSyntaxCallMode`: по умолчанию `select` (подходит для функций), для процедур нужен режим `call` или `callIfNoReturn`, иначе будет ошибка вида «is a procedure»;
4. OUT-параметры процедур поддерживаются только на PostgreSQL 14 и новее; в версиях 11-13 процедура возвращает значения только через `INOUT`-параметры.

Для `CallableStatement` параметры `IN` задаются через `setXxx`, параметры `OUT` регистрируются через `registerOutParameter`, затем вызываются `execute()` и `getXxx`.

```java
// Функция PostgreSQL: обычный параметризованный SELECT.
try (PreparedStatement ps = connection.prepareStatement("SELECT get_employee_salary(?)")) {
    ps.setLong(1, employeeId);
    try (ResultSet rs = ps.executeQuery()) {
        if (rs.next()) { System.out.println(rs.getBigDecimal(1)); }
    }
}

// Процедура PostgreSQL 14+ с OUT-параметром: calculate_bonus(p_employee_id bigint, OUT p_bonus numeric).
// Нужен escapeSyntaxCallMode=call (или callIfNoReturn) в настройках соединения.
// Для PostgreSQL 11-13 объявить параметр как INOUT (setXxx и registerOutParameter)
// либо использовать функцию с RETURNS или OUT и вызывать её через SELECT.
try (CallableStatement cs = connection.prepareCall("{call calculate_bonus(?, ?)}")) {
    cs.setLong(1, employeeId);
    cs.registerOutParameter(2, java.sql.Types.NUMERIC);
    cs.execute();
    java.math.BigDecimal bonus = cs.getBigDecimal(2);
}
```

Точное поведение pgJDBC для OUT и INOUT параметров и для `{call}` нужно сверять со страницей документации «Calling Stored Functions and Procedures» для используемой версии драйвера.

PL/pgSQL в PostgreSQL и PL/SQL в Oracle не тождественны: см. PostgreSQL.md, раздел 7.9 «PL/pgSQL: функции и процедуры», и Oracle-DB.md (процедуры и функции PL/SQL).

Связка с транзакциями: при `autoCommit=false` драйвер уже открыл транзакцию, поэтому `COMMIT` внутри процедуры PostgreSQL даст ошибку «invalid transaction termination» (подробнее в PostgreSQL.md, раздел 7.9).

# Источники
1. https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/CallableStatement.html
2. https://jdbc.postgresql.org/documentation/server-prepare/
3. https://jdbc.postgresql.org/documentation/callproc
