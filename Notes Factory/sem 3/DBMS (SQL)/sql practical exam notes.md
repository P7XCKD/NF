# SQL Practical Exam -- Preparation Notes

**Scope:** XP 3--12 from the uploaded practical material. XP 1 and XP 2
are excluded. XP 6 has the highest coverage and should receive the most
practice time.

## 1. Priority

  Experiment   Priority   Topics
  ------------ ---------- -----------------------------------------------
  XP 3         Medium     DDL: CREATE, ALTER, RENAME, TRUNCATE, DROP
  XP 4         High       DML: INSERT, UPDATE, DELETE, SELECT
  XP 5         Medium     DCL: CREATE USER, GRANT, REVOKE
  XP 6         Highest    SELECT, operators, GROUP BY, JOIN, subqueries
  XP 7         High       Views and triggers
  XP 8         Low        Java + HTML + SQL CRUD
  XP 9         High       TCL: COMMIT, ROLLBACK, SAVEPOINT
  XP 10        High       Procedures and functions
  XP 11        Medium     Cursors
  XP 12        Medium     Shared and exclusive locks

Suggested 6-hour schedule:

  Time         Practice
  ------------ ----------
  0:00--0:30   XP 3
  0:30--1:00   XP 4
  1:00--1:30   XP 5
  1:30--3:30   XP 6
  3:30--4:15   XP 7
  4:15--4:45   XP 9
  4:45--5:15   XP 10
  5:15--5:35   XP 11
  5:35--5:50   XP 12
  5:50--6:00   XP 8

If time is short, protect the XP 6 practice block first.

------------------------------------------------------------------------

## 2. XP-wise SQL practice

### XP 3 -- DDL

``` sql
CREATE DATABASE practice_db;
USE practice_db;

CREATE TABLE City (
    city_code INT PRIMARY KEY,
    city_name VARCHAR(50),
    population INT
);

ALTER TABLE City ADD country VARCHAR(50);
ALTER TABLE City MODIFY city_name VARCHAR(100);
ALTER TABLE City RENAME COLUMN country TO nation;
RENAME TABLE City TO Cities;
TRUNCATE TABLE Cities;
DROP TABLE Cities;
```

  Command    Purpose
  ---------- --------------------------------
  CREATE     Create database/table
  ALTER      Change table structure
  RENAME     Rename table
  TRUNCATE   Delete all records, keep table
  DROP       Delete table completely

### XP 4 -- DML

``` sql
CREATE DATABASE dml_practice;
USE dml_practice;

CREATE TABLE City (
    city_code INT PRIMARY KEY,
    city_name VARCHAR(50),
    population INT
);

INSERT INTO City VALUES
(101, 'Mumbai', 21000000),
(102, 'Pune', 7000000),
(103, 'Nagpur', 3000000);

SELECT * FROM City;

UPDATE City
SET population = 7500000
WHERE city_code = 102;

DELETE FROM City
WHERE city_code = 103;

SELECT * FROM City;
```

Use `WHERE` in UPDATE and DELETE when modifying selected records.

### XP 5 -- DCL

Run as root:

``` sql
CREATE DATABASE climate_access_db;

CREATE USER 'climateuser'@'localhost'
IDENTIFIED BY 'climate123';

GRANT CREATE, ALTER, INSERT, UPDATE, DELETE, SELECT
ON climate_access_db.*
TO 'climateuser'@'localhost';

SHOW GRANTS FOR 'climateuser'@'localhost';
```

Login as the authorized user:

``` sql
USE climate_access_db;

CREATE TABLE ClimateData (
    data_id INT PRIMARY KEY,
    temperature DECIMAL(5,2)
);

INSERT INTO ClimateData VALUES (101, 38.50), (102, 41.00);
SELECT * FROM ClimateData;

UPDATE ClimateData
SET temperature = 35.00
WHERE data_id = 101;

DELETE FROM ClimateData
WHERE data_id = 102;
```

Back as root:

``` sql
REVOKE UPDATE, DELETE
ON climate_access_db.*
FROM 'climateuser'@'localhost';

SHOW GRANTS FOR 'climateuser'@'localhost';
```

`GRANT` gives permission; `REVOKE` removes permission.

### XP 6 -- SELECT, operators, joins and nested queries

**Highest priority.** The practical material identifies 25 groups. First
execute the XP 6B setup script from your practical file to create and
populate these tables:

-   `Weather_Station`
-   `Weather_Observation`
-   `Sensor`
-   `Heatwave_Event`
-   `Heatwave_Prediction`
-   `Early_Warning`

``` sql
USE Climate_Intelligence;
SHOW TABLES;
SELECT * FROM Weather_Station;
SELECT * FROM Weather_Observation;
```

#### A. Comparison operators

``` sql
SELECT * FROM Weather_Observation WHERE Temperature > 40;
SELECT * FROM Weather_Observation WHERE Temperature = 40;
SELECT * FROM Weather_Observation WHERE Temperature < 40;
SELECT * FROM Weather_Observation WHERE Temperature >= 40;
SELECT * FROM Weather_Observation WHERE Temperature != 40;
```

#### B. LIKE and NOT LIKE

``` sql
SELECT * FROM Weather_Station WHERE Station_Name LIKE 'Station%';
SELECT * FROM Weather_Station WHERE Station_Name LIKE '%Mumbai';
SELECT * FROM Weather_Station WHERE Location LIKE '%Pune%';
SELECT * FROM Weather_Station WHERE Station_Name NOT LIKE '%Mumbai%';
```

`%` means any number of characters; `_` means exactly one character.

#### C. Arithmetic operators

``` sql
SELECT ws.Station_Name, wo.Temperature,
       wo.Temperature + 2 AS Increased_Temperature
FROM Weather_Observation wo
JOIN Weather_Station ws
ON wo.Station_ID = ws.Station_ID;

SELECT Temperature, Temperature - 30 AS Difference
FROM Weather_Observation;
```

#### D. Logical operators

``` sql
SELECT * FROM Weather_Observation
WHERE Temperature > 40 AND Humidity < 40;

SELECT * FROM Weather_Observation
WHERE Temperature > 42 OR Heat_Index > 45;

SELECT * FROM Weather_Station
WHERE NOT Location = 'Mumbai';

SELECT * FROM Weather_Observation
WHERE Temperature > 40 XOR Humidity < 40;
```

#### E. IN and NOT IN

``` sql
SELECT * FROM Weather_Station
WHERE Location IN ('Mumbai', 'Pune');

SELECT * FROM Weather_Station
WHERE Location NOT IN ('Mumbai', 'Pune');
```

#### F. BETWEEN and NOT BETWEEN

``` sql
SELECT * FROM Weather_Observation
WHERE Temperature BETWEEN 35 AND 42;

SELECT * FROM Weather_Observation
WHERE Temperature NOT BETWEEN 35 AND 42;
```

#### G. NULL checking

``` sql
SELECT * FROM Weather_Observation WHERE Heat_Index IS NULL;
SELECT * FROM Weather_Observation WHERE Heat_Index IS NOT NULL;
```

#### H. ORDER BY

``` sql
SELECT * FROM Weather_Observation ORDER BY Temperature ASC;
SELECT * FROM Weather_Observation ORDER BY Temperature DESC;
```

#### I. DISTINCT

``` sql
SELECT DISTINCT Location FROM Weather_Station;
SELECT DISTINCT Risk_Level FROM Heatwave_Prediction;
```

#### J. GROUP BY and aggregate functions

``` sql
SELECT District, COUNT(*) AS Total_Stations
FROM Weather_Station
GROUP BY District;

SELECT Station_ID, AVG(Temperature) AS Average_Temperature
FROM Weather_Observation
GROUP BY Station_ID;

SELECT Station_ID, MAX(Temperature) AS Maximum_Temperature
FROM Weather_Observation
GROUP BY Station_ID;
```

#### K. HAVING

``` sql
SELECT Station_ID, AVG(Temperature) AS Average_Temperature
FROM Weather_Observation
GROUP BY Station_ID
HAVING AVG(Temperature) > 38;
```

WHERE filters individual rows; HAVING filters grouped results.

#### L. Combined query

``` sql
SELECT Station_ID,
       AVG(Temperature) AS Average_Temperature,
       MAX(Heat_Index) AS Maximum_Heat_Index
FROM Weather_Observation
GROUP BY Station_ID
HAVING AVG(Temperature) > 38
ORDER BY Average_Temperature DESC;
```

#### M. INNER JOIN

``` sql
SELECT ws.Station_Name, wo.Temperature, wo.Humidity
FROM Weather_Station ws
INNER JOIN Weather_Observation wo
ON ws.Station_ID = wo.Station_ID;
```

#### N. LEFT JOIN

``` sql
SELECT ws.Station_Name, he.Event_ID, he.Severity
FROM Weather_Station ws
LEFT JOIN Heatwave_Event he
ON ws.Station_ID = he.Station_ID;
```

#### O. RIGHT JOIN

``` sql
SELECT hp.Prediction_ID, hp.Risk_Level, ws.Station_Name
FROM Weather_Station ws
RIGHT JOIN Heatwave_Prediction hp
ON ws.Station_ID = hp.Station_ID;
```

#### P. FULL OUTER JOIN in MySQL

MySQL does not directly support FULL OUTER JOIN. Use LEFT JOIN and RIGHT
JOIN with UNION:

``` sql
SELECT ws.Station_ID, ws.Station_Name, he.Event_ID
FROM Weather_Station ws
LEFT JOIN Heatwave_Event he
ON ws.Station_ID = he.Station_ID

UNION

SELECT ws.Station_ID, ws.Station_Name, he.Event_ID
FROM Weather_Station ws
RIGHT JOIN Heatwave_Event he
ON ws.Station_ID = he.Station_ID;
```

#### Q. CROSS JOIN

``` sql
SELECT ws.Station_Name, s.Sensor_Type
FROM Weather_Station ws
CROSS JOIN Sensor s;
```

#### R. SELF JOIN

``` sql
SELECT o1.Station_ID, o1.Temperature, o2.Temperature
FROM Weather_Observation o1
INNER JOIN Weather_Observation o2
ON o1.Station_ID = o2.Station_ID
WHERE o1.Temperature > o2.Temperature;
```

#### S. JOIN across three tables

``` sql
SELECT ws.Station_Name, wo.Temperature,
       hp.Predicted_Temperature, hp.Risk_Level
FROM Weather_Station ws
INNER JOIN Weather_Observation wo
ON ws.Station_ID = wo.Station_ID
INNER JOIN Heatwave_Prediction hp
ON ws.Station_ID = hp.Station_ID;
```

#### T. Nested query using SELECT

``` sql
SELECT *
FROM Weather_Observation
WHERE Temperature >
(
    SELECT AVG(Temperature)
    FROM Weather_Observation
);
```

#### U. Nested query using IN

``` sql
SELECT Station_Name, Location
FROM Weather_Station
WHERE Station_ID IN
(
    SELECT Station_ID
    FROM Heatwave_Event
);
```

#### V. INSERT with SELECT

``` sql
CREATE TABLE High_Temperature_Observations
LIKE Weather_Observation;

INSERT INTO High_Temperature_Observations
SELECT *
FROM Weather_Observation
WHERE Temperature >
(
    SELECT AVG(Temperature)
    FROM Weather_Observation
);

SELECT * FROM High_Temperature_Observations;
```

#### W. UPDATE with SELECT

``` sql
UPDATE Sensor
SET Status = 'Priority Monitoring'
WHERE Station_ID IN
(
    SELECT Station_ID
    FROM Heatwave_Event
    WHERE Severity = 'Severe'
);

SELECT * FROM Sensor;
```

#### X. DELETE with SELECT

``` sql
DELETE FROM Weather_Observation
WHERE Station_ID NOT IN
(
    SELECT Station_ID
    FROM Heatwave_Event
);

SELECT * FROM Weather_Observation;
```

**XP 6 must-practise list:** 1. SELECT with WHERE. 2. LIKE, IN and
BETWEEN. 3. AND, OR, NOT and XOR. 4. GROUP BY and HAVING. 5. All JOIN
types. 6. Nested SELECT. 7. INSERT, UPDATE and DELETE with subqueries.

### XP 7 -- Views and triggers

#### Part A: Views

``` sql
USE climate_watch_db;

CREATE VIEW Station_Basic_View AS
SELECT Station_ID, Station_Name, District
FROM Weather_Station;

SELECT * FROM Station_Basic_View;

INSERT INTO Station_Basic_View
VALUES (205, 'Station Nashik', 'Nashik');

UPDATE Station_Basic_View
SET District = 'Raigad'
WHERE Station_ID = 201;

DELETE FROM Station_Basic_View
WHERE Station_ID = 205;
```

#### Part B: Triggers

Basic structure:

``` sql
DELIMITER //

CREATE TRIGGER trigger_name
BEFORE INSERT ON table_name
FOR EACH ROW
BEGIN
    -- SQL statements
END //

DELIMITER ;
```

**1. BEFORE INSERT**

``` sql
DELIMITER //

CREATE TRIGGER before_weather_insert
BEFORE INSERT ON Weather_Observation
FOR EACH ROW
BEGIN
    IF NEW.Humidity < 0 OR NEW.Humidity > 100 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Invalid humidity';
    END IF;
END //

DELIMITER ;
```

**2. AFTER INSERT**

``` sql
CREATE TABLE Weather_Insert_Audit (
    Observation_ID INT
);

DELIMITER //

CREATE TRIGGER after_weather_insert
AFTER INSERT ON Weather_Observation
FOR EACH ROW
BEGIN
    INSERT INTO Weather_Insert_Audit
    VALUES (NEW.Observation_ID);
END //

DELIMITER ;
```

**3. BEFORE UPDATE**

``` sql
DELIMITER //

CREATE TRIGGER before_weather_update
BEFORE UPDATE ON Weather_Observation
FOR EACH ROW
BEGIN
    IF NEW.Humidity < 0 OR NEW.Humidity > 100 THEN
        SIGNAL SQLSTATE '45000'
        SET MESSAGE_TEXT = 'Invalid humidity';
    END IF;
END //

DELIMITER ;
```

Also revise AFTER UPDATE, BEFORE DELETE, AFTER DELETE and
`SHOW TRIGGERS;`. The practical has six triggers in total.

  Keyword   Meaning
  --------- -----------------------------------
  NEW       New row values
  OLD       Previous row values
  BEFORE    Trigger executes before operation
  AFTER     Trigger executes after operation

### XP 8 -- Java + HTML + SQL CRUD

Focus on the SQL portion:

``` sql
CREATE DATABASE climate_form_db;
USE climate_form_db;

CREATE TABLE Weather_Observation (
    id INT PRIMARY KEY AUTO_INCREMENT,
    station VARCHAR(100),
    temperature DECIMAL(5,2),
    humidity DECIMAL(5,2),
    heat_index DECIMAL(5,2)
);

INSERT INTO Weather_Observation
(station, temperature, humidity, heat_index)
VALUES ('Mumbai', 40.50, 45.00, 44.00);

SELECT * FROM Weather_Observation;

UPDATE Weather_Observation
SET temperature = 42.00
WHERE id = 1;

DELETE FROM Weather_Observation
WHERE id = 1;
```

CRUD: Create = INSERT; Read = SELECT; Update = UPDATE; Delete = DELETE.

### XP 9 -- TCL

Practise AUTOCOMMIT, COMMIT, ROLLBACK and SAVEPOINT.

``` sql
USE climate_monitor_sys;

SHOW VARIABLES WHERE Variable_name = 'autocommit';
SET autocommit = 0;

START TRANSACTION;

INSERT INTO WeatherData
VALUES (404, 40.10, 58.00, 45.30, 301);

COMMIT;
```

**ROLLBACK**

``` sql
START TRANSACTION;

INSERT INTO WeatherData
VALUES (405, 43.50, 35.00, 48.60, 303);

ROLLBACK;
```

**SAVEPOINT**

``` sql
START TRANSACTION;

SAVEPOINT temperature_update;

UPDATE WeatherData
SET temperature = 42.50
WHERE data_id = 404;

ROLLBACK TO temperature_update;

COMMIT;
```

Restore autocommit:

``` sql
SET autocommit = 1;
SHOW VARIABLES WHERE Variable_name = 'autocommit';
```

  Command       Purpose
  ------------- ---------------------------------
  COMMIT        Permanently save changes
  ROLLBACK      Undo transaction
  SAVEPOINT     Create rollback point
  ROLLBACK TO   Return to savepoint
  AUTOCOMMIT    Automatically save transactions

### XP 10 -- Stored procedures and functions

**1. Procedure for INSERT**

``` sql
DELIMITER //

CREATE PROCEDURE AddCity(
    IN p_code INT,
    IN p_name VARCHAR(50),
    IN p_population INT
)
BEGIN
    INSERT INTO City
    VALUES (p_code, p_name, p_population);
END //

DELIMITER ;

CALL AddCity(103, 'Nagpur', 3100000);
```

**2. Procedure for UPDATE**

``` sql
DELIMITER //

CREATE PROCEDURE UpdateCityPopulation(
    IN p_code INT,
    IN p_population INT
)
BEGIN
    UPDATE City
    SET population = p_population
    WHERE city_code = p_code;
END //

DELIMITER ;

CALL UpdateCityPopulation(103, 3200000);
```

**3. Procedure for DELETE**

``` sql
DELIMITER //

CREATE PROCEDURE DeleteCity(
    IN p_code INT
)
BEGIN
    DELETE FROM City
    WHERE city_code = p_code;
END //

DELIMITER ;

CALL DeleteCity(103);
```

**4. Stored function**

``` sql
DELIMITER //

CREATE FUNCTION PopulationInMillions(
    p_population INT
)
RETURNS DECIMAL(10,2)
DETERMINISTIC
BEGIN
    RETURN p_population / 1000000;
END //

DELIMITER ;

SELECT PopulationInMillions(21000000);
```

**5. Drop procedures and function**

``` sql
DROP PROCEDURE AddCity;
DROP PROCEDURE UpdateCityPopulation;
DROP PROCEDURE DeleteCity;
DROP FUNCTION PopulationInMillions;
```

Procedure: executed using `CALL`. Function: returns a value and can be
used inside `SELECT`. `IN` passes input to a procedure/function.

### XP 11 -- Cursors

A cursor processes records one by one.

**1. Create table and insert records**

``` sql
CREATE DATABASE climate_cursor_db;
USE climate_cursor_db;

CREATE TABLE Weather_Observation (
    Observation_ID INT PRIMARY KEY,
    Station_ID INT,
    Temperature DECIMAL(5,2),
    Humidity DECIMAL(5,2),
    Heat_Index DECIMAL(5,2)
);

INSERT INTO Weather_Observation VALUES
(501, 201, 38.50, 65.00, 42.00),
(502, 202, 41.00, 70.00, 46.00),
(503, 203, 35.50, 55.00, 37.00);
```

**2. Cursor procedure**

``` sql
DELIMITER //

CREATE PROCEDURE DisplayTemperatures()
BEGIN
    DECLARE done INT DEFAULT 0;
    DECLARE v_station INT;
    DECLARE v_temperature DECIMAL(5,2);

    DECLARE temp_cursor CURSOR FOR
        SELECT Station_ID, Temperature
        FROM Weather_Observation;

    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET done = 1;

    OPEN temp_cursor;

    read_loop: LOOP
        FETCH temp_cursor INTO v_station, v_temperature;

        IF done = 1 THEN
            LEAVE read_loop;
        END IF;

        SELECT v_station AS Station_ID,
               v_temperature AS Temperature;
    END LOOP;

    CLOSE temp_cursor;
END //

DELIMITER ;
```

**3. Execute**

``` sql
CALL DisplayTemperatures();
```

Cursor sequence: DECLARE → OPEN → FETCH → CLOSE.

### XP 12 -- Locks and concurrency control

This experiment requires two MySQL sessions.

**1. Create database and table**

``` sql
CREATE DATABASE lock_db;
USE lock_db;

CREATE TABLE Temperature (
    ID INT PRIMARY KEY,
    Temp DECIMAL(5,2)
) ENGINE = InnoDB;

INSERT INTO Temperature VALUES
(1, 38.50),
(2, 40.00);

SELECT * FROM Temperature;
```

**2. Shared lock -- Session 1**

``` sql
USE lock_db;
SET AUTOCOMMIT = 0;
START TRANSACTION;

SELECT *
FROM Temperature
WHERE ID = 1
FOR SHARE;
```

**Session 2**

``` sql
USE lock_db;
SET AUTOCOMMIT = 0;
START TRANSACTION;

SELECT *
FROM Temperature
WHERE ID = 1
FOR SHARE;
```

Both sessions can read the same locked record. Execute `COMMIT` in both
sessions.

**3. Exclusive lock -- Session 1**

``` sql
SET AUTOCOMMIT = 0;
START TRANSACTION;

SELECT *
FROM Temperature
WHERE ID = 1
FOR UPDATE;

UPDATE Temperature
SET Temp = 41.00
WHERE ID = 1;
```

Keep Session 1 open.

**Session 2**

``` sql
SET AUTOCOMMIT = 0;
START TRANSACTION;

SELECT *
FROM Temperature
WHERE ID = 1
FOR UPDATE;
```

Session 2 waits because Session 1 holds the exclusive lock. Execute
`COMMIT` in Session 1, followed by `COMMIT` in Session 2.

  Shared Lock                  Exclusive Lock
  ---------------------------- -----------------------------
  Allows multiple readers      Used for modification
  `FOR SHARE`                  `FOR UPDATE`
  Readers can share the lock   Conflicting locks must wait

------------------------------------------------------------------------

## 3. Final revision checklist

-   [ ] XP 3 -- CREATE, ALTER, RENAME, TRUNCATE, DROP
-   [ ] XP 4 -- INSERT, UPDATE, DELETE, SELECT
-   [ ] XP 5 -- CREATE USER, GRANT, REVOKE
-   [ ] XP 6 -- Comparison, LIKE, logical operators
-   [ ] XP 6 -- IN, BETWEEN, NULL, ORDER BY, DISTINCT
-   [ ] XP 6 -- GROUP BY, HAVING, aggregate functions
-   [ ] XP 6 -- All JOIN types
-   [ ] XP 6 -- Nested queries and subqueries
-   [ ] XP 7 -- Views and triggers
-   [ ] XP 9 -- COMMIT, ROLLBACK, SAVEPOINT
-   [ ] XP 10 -- Procedures and functions
-   [ ] XP 11 -- Cursor
-   [ ] XP 12 -- Shared and exclusive locks
-   [ ] XP 8 -- CRUD revision

## 4. Important MySQL mistakes to avoid

  ---------------------------------------------------------------------
  Mistake                            Correct approach
  ---------------------------------- ----------------------------------
  Forgetting semicolon               End every SQL statement with `;`

  Updating all records accidentally  Use appropriate `WHERE`

  Using `= NULL`                     Use `IS NULL`

  Using aggregate conditions in      Use HAVING
  WHERE                              

  Forgetting GROUP BY                Group non-aggregated selected
                                     columns

  Forgetting foreign-key parent      Insert parent before child
  record                             

  Forgetting DELIMITER               Use `DELIMITER //` for
                                     procedures/triggers

  Using FULL OUTER JOIN directly     Use LEFT JOIN + RIGHT JOIN with
                                     UNION in MySQL

  Forgetting to close cursor         Use CLOSE
  ---------------------------------------------------------------------

## 5. Mini practical mock -- 8 questions

Try these without looking at the answers.

**1. Display cities having population greater than 5 million.**

``` sql
SELECT * FROM City
WHERE population > 5000000;
```

**2. Display unique districts from Weather_Station.**

``` sql
SELECT DISTINCT District
FROM Weather_Station;
```

**3. Find average temperature for each station.**

``` sql
SELECT Station_ID, AVG(Temperature)
FROM Weather_Observation
GROUP BY Station_ID;
```

**4. Display stations with their heatwave events using LEFT JOIN.**

``` sql
SELECT *
FROM Weather_Station ws
LEFT JOIN Heatwave_Event he
ON ws.Station_ID = he.Station_ID;
```

**5. Display observations having temperature greater than average
temperature.**

``` sql
SELECT *
FROM Weather_Observation
WHERE Temperature >
(
    SELECT AVG(Temperature)
    FROM Weather_Observation
);
```

**6. Undo an uncommitted transaction.**

``` sql
ROLLBACK;
```

**7. Give SELECT permission to a user.**

``` sql
GRANT SELECT
ON database_name.*
TO 'username'@'localhost';
```

**8. Execute a stored procedure named AddCity.**

``` sql
CALL AddCity(103, 'Nagpur', 3100000);
```

------------------------------------------------------------------------

## 6. Final advice

Do not spend equal time on every experiment. Get XP 6 strong first, then
practise XP 7, 9 and 10. For the remaining experiments, make sure you
can write at least one complete working query or program without
referring to your practical file.

**Simple rule:** Prioritize query-writing practice over just reading SQL
syntax.
