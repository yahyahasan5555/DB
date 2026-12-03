# Day 6: Database Files, Column Properties, Schemas, Constraints and Rules

> **In one sentence:** We look at how a database is stored on disk (files and filegroups), how a column can be special (identity, computed, sparse), what happens to child rows when a parent row changes, how to group objects in schemas, and how to protect data with constraints (and the older rules).

## Table of Contents

- Part 1: How a database is stored
    - Physical files]
    - Filegroups]
    - CREATE DATABASE with filegroups
- Part 2: Special column properties
    - IDENTITY
    - Computed columns
    - SPARSE columns
- Part 3: Relationship actions (referential actions
- Part 4: Schemas
    - The 10 steps: a user who can only SELECT and INSERT
- Part 5: Synonyms
- Part 6: DELETE vs TRUNCATE vs DROP
- Part 7: Data integrity and constraints
    - The three kinds of integrity
    - Constraints in code
    - Adding and dropping constraints
- Part 8: Rules, defaults and alias data types
    - Rule vs constraint
---

## Part 1: How a database is stored

A database has two views:

```mermaid
flowchart TD
    DB["Database"] --> P["Physical view<br/>the real files on disk"]
    DB --> L["Logical view<br/>how SQL Server groups them"]
    P --> MDF[".mdf<br/>primary data file"]
    P --> NDF[".ndf<br/>secondary data files (optional)"]
    P --> LDF[".ldf<br/>transaction log file"]
    L --> FGP["PRIMARY filegroup"]
    L --> FG2["Filegroup FG2"]
    L --> FG3["Filegroup FG3"]
    FGP --> MDF
    FG2 --> NDF1[".ndf on disk 1<br/>table Student"]
    FG3 --> NDF2[".ndf on disk 2<br/>table Dept"]
```

### Physical files

| File   | Name                     | What is inside                                                                                                                                                                                           |
| ------ | ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `.mdf` | **Primary data file**    | the data of the tables **and** the system tables (the _metadata_: which tables, columns and indexes exist). Every database has exactly one                                                               |
| `.ndf` | **Secondary data file**  | more data files, optional. Used to spread the data over more disks                                                                                                                                       |
| `.ldf` | **Transaction log file** | a record of **every change** (what was changed, and when a transaction began and committed). SQL Server uses it to **roll back** a transaction, to **recover** after a crash, and for backup and restore |


Inside a data file, the space is cut into **pages**. A page is **8 KB**, and 8 pages together make an **extent** (64 KB). SQL Server reads and writes whole pages.

Every file has settings:

|Setting|Meaning|
|---|---|
|**Initial size**|the size when it is created|
|**Autogrowth**|how much it grows when it is full (a number of MB, or a percent)|
|**Maximum size**|the limit it can never pass (or unlimited)|

### Filegroups

A **filegroup** is a **named group of data files**. It is not a pointer: it is a container, and you choose which filegroup a table is created on.

- The **PRIMARY** filegroup holds the `.mdf` (and any `.ndf` you put in it).
- You can create more filegroups (FG2, FG3, ...). Each holds one or more `.ndf` files.
- **A table has two important facts:** its name, and the **filegroup** it is stored on.
- The log file `.ldf` is **not** part of any filegroup.

**Why use several filegroups?**

- **Speed:** put two tables that are often joined on **different disks**. The two disks can then be read **at the same time** (in parallel) during the join, instead of one disk doing everything.
- **Backup and restore:** you can back up (and restore) **one filegroup** instead of the whole database.
- **Management:** you can put big or busy tables on faster disks.

> [!NOTE]
> 
> - The speed gain exists only if the filegroups are on **different physical disks**. In Docker with one volume, or on one SSD, you will see little or no gain.
> - A filegroup backup is something you choose to do. The "backup only what changed" idea belongs to a **differential backup**: that is a different feature.

### CREATE DATABASE with filegroups

The paths below are for SQL Server on **Linux / Docker**. On Windows, use paths like `D:\Data\...`. (Use a new name, so it does not touch your `DemoDB`.)

```sql
CREATE DATABASE FGDemo
ON PRIMARY
   (NAME = FGDemo_data, FILENAME = '/var/opt/mssql/data/FGDemo.mdf',
    SIZE = 50MB, MAXSIZE = 500MB, FILEGROWTH = 10MB),
FILEGROUP FG2
   (NAME = FGDemo_fg2,  FILENAME = '/var/opt/mssql/data/FGDemo_fg2.ndf',
    SIZE = 20MB, FILEGROWTH = 10MB),
FILEGROUP FG3
   (NAME = FGDemo_fg3,  FILENAME = '/var/opt/mssql/data/FGDemo_fg3.ndf',
    SIZE = 20MB, FILEGROWTH = 10MB)
LOG ON
   (NAME = FGDemo_log,  FILENAME = '/var/opt/mssql/data/FGDemo_log.ldf',
    SIZE = 20MB, FILEGROWTH = 10MB);
GO

USE FGDemo;
GO
-- the table is created ON a filegroup
CREATE TABLE dbo.Student (id INT PRIMARY KEY, name VARCHAR(50)) ON FG2;
CREATE TABLE dbo.Dept    (id INT PRIMARY KEY, name VARCHAR(50)) ON FG3;
GO

-- Which files does the database have?
SELECT name, physical_name, size * 8 / 1024 AS size_mb FROM sys.database_files;

-- Which filegroup is each table on?
SELECT t.name AS table_name, fg.name AS filegroup_name
FROM sys.tables t
JOIN sys.indexes i      ON i.object_id = t.object_id AND i.index_id IN (0, 1)
JOIN sys.filegroups fg  ON fg.data_space_id = i.data_space_id;
```

(`size` in `sys.database_files` is counted in 8 KB pages, so `size * 8 / 1024` gives MB.)

---

## Part 2: Special column properties

### IDENTITY

`IDENTITY(seed, increment)` makes SQL Server fill the column with numbers by itself.

|Attribute|Meaning|
|---|---|
|**Seed**|the first value|
|**Increment**|how much to add for each new row|

```sql
CREATE TABLE dbo.Visitor (
    id   INT IDENTITY(1, 1) PRIMARY KEY,     -- 1, 2, 3, ...
    name VARCHAR(30)
);
INSERT INTO dbo.Visitor (name) VALUES ('Ali'), ('Mona');   -- do not give a value for id
SELECT SCOPE_IDENTITY();                                    -- the last id made in this scope
```

- A table can have **only one** identity column.
- You cannot `UPDATE` it, and you cannot insert your own value unless you use `SET IDENTITY_INSERT table ON`.
- **Gaps are normal** (a deleted row, or a rolled-back insert, does not give its number back).
- `IDENTITY` does **not** make the values unique by itself. Uniqueness comes from a `PRIMARY KEY` or `UNIQUE` constraint.
- To restart the counter: `DBCC CHECKIDENT ('dbo.Visitor', RESEED, 0)`, or `TRUNCATE TABLE` (see Part 6).

### Computed columns

A **computed column** (derived attribute) is calculated from other columns. Normally we do **not** store derived data, because the copy can become different from its source. A computed column avoids that problem, because SQL Server recalculates it for you.

```sql
netsal AS (ISNULL(sal, 0) + ISNULL(overtime, 0))             -- calculated when you read it
netsal AS (ISNULL(sal, 0) + ISNULL(overtime, 0)) PERSISTED   -- calculated and stored
```

||Not persisted (default)|`PERSISTED`|
|---|---|---|
|Stored on disk?|No: calculated every time you read it|**Yes**, like a normal column (updated by SQL Server when the source columns change)|
|Cost|CPU on every read|extra space, a little work on every write|
|Needs a deterministic formula?|No|**Yes**|

In the SSMS table designer these are the two options under _Computed Column Specification_: the **Formula** and **Is Persisted**. 

**When to use `PERSISTED`:**

- the formula is **heavy** and you read the column **often**;
- you want to **index** it, or use it in a `UNIQUE` or `PRIMARY KEY` constraint (this needs a **deterministic** formula: the same inputs always give the same result).

> [!WARNING] A formula with `GETDATE()` is not deterministic, so it **cannot** be `PERSISTED` or indexed. Also note that `YEAR(GETDATE()) - YEAR(BD)` is only an **approximate age**: it ignores whether the birthday has already passed this year.

You cannot `INSERT` or `UPDATE` a computed column. You change the columns it is made from.

### SPARSE columns

`SPARSE` is for a column that is **`NULL` in almost all rows**.

```sql
CREATE TABLE dbo.Product (
    id      INT PRIMARY KEY,
    name    VARCHAR(50),
    voltage INT SPARSE NULL        -- only a few products have a voltage
);
```

- A `NULL` in a sparse column takes **no space**.
- But a value that is **not** `NULL` takes **more** space than in a normal column (for `INT`: 8 bytes instead of 4).
- So it saves space **only** when most values are `NULL`. Microsoft's table says that for `INT` you need about **64% NULL** to save 40% of the space (for `BIT`, 98%).

> [!NOTE] The lecture note compared the rows to an array that must "shift all the cells". That is not how SQL Server stores rows. The real cost is that a row gets **bigger** when a `NULL` becomes a value, and that non-`NULL` values are bigger.

**A sparse column cannot:** be `NOT NULL`, have a `DEFAULT`, be bound to a rule, have `IDENTITY`, be part of a primary key, or be of the types `text`, `ntext`, `image`, `timestamp`, `geometry`, `geography` (or a user-defined type).

---

## Part 3: Relationship actions (referential actions)

A foreign key links a **child** row to a **parent** row. The question: **what happens to the children when the parent row is deleted or its key is changed?** You decide with `ON DELETE` and `ON UPDATE`:

|Action|When the parent row is deleted / its key is updated...|
|---|---|
|`NO ACTION` (**the default**)|the change is **rejected** with an error, because children exist|
|`CASCADE`|the children are **deleted** (or their foreign key is **updated** to the new key) too|
|`SET NULL`|the child's foreign key becomes `NULL` (the column must allow `NULL`)|
|`SET DEFAULT`|the child's foreign key becomes the column's `DEFAULT` value (the column needs a `DEFAULT`, and that value must exist in the parent, or you get an error)|

```sql
CREATE TABLE dbo.Dept (
    dept_id   INT PRIMARY KEY,
    dept_name VARCHAR(30)
);

CREATE TABLE dbo.Worker (
    w_id    INT PRIMARY KEY,
    w_name  VARCHAR(30),
    dept_id INT NULL DEFAULT 1,
    CONSTRAINT fk_worker_dept FOREIGN KEY (dept_id)
        REFERENCES dbo.Dept (dept_id)
        ON DELETE SET NULL          -- or NO ACTION | CASCADE | SET DEFAULT
        ON UPDATE CASCADE           -- or NO ACTION | SET NULL | SET DEFAULT
);

INSERT INTO dbo.Dept   VALUES (1, 'HR'), (2, 'IT');
INSERT INTO dbo.Worker VALUES (1, 'Ali', 2), (2, 'Mona', 2);

DELETE FROM dbo.Dept WHERE dept_id = 2;    -- with SET NULL: Ali and Mona now have dept_id = NULL
```

|Parent action|`NO ACTION`|`CASCADE`|`SET NULL`|`SET DEFAULT`|
|---|---|---|---|---|
|`DELETE` Dept 2|error|Ali and Mona are deleted|their `dept_id` = `NULL`|their `dept_id` = `1`|

Notes:

- `ON UPDATE` matters only if the parent key can change. An `IDENTITY` key cannot be updated, so it is not needed there.
- You can choose a different action for `DELETE` and for `UPDATE`.
- SQL Server refuses some `CASCADE` designs where a table could be reached by two different cascade paths (an error about _multiple cascade paths_). Use `NO ACTION` for one of them.

---

## Part 4: Schemas

A **schema** is a **logical group of objects** (tables, views, functions, ...) inside a database. The full name of an object is `schema.object`.

**What problems does it solve?**

- **Names:** an object name must be unique **inside its schema**, not in the whole database. So `dbo.Student` and `demo_schema.Student` can both exist.
- **Organization:** in a database with 200 tables, you can group the tables of each area (`HR.Employee`, `Sales.Orders`).
- **Security:** you can give a permission on a **whole schema** at once (see the 10 steps below).

|Command|What it does|
|---|---|
|`CREATE SCHEMA name`|creates an empty schema (a logical thing: nothing seems to happen)|
|`ALTER SCHEMA name TRANSFER obj`|moves an object into the schema|
|`DROP SCHEMA name`|removes it. It must be **empty**: move or drop its objects first|

```sql
USE DemoDB;
GO

-- A small table to move (skip if you already have an emp table)
CREATE TABLE dbo.emp (eid INT PRIMARY KEY, ename VARCHAR(30));
INSERT INTO dbo.emp VALUES (1, 'Ali'), (2, 'Mona');
GO

CREATE SCHEMA demo_schema;       -- must be alone in its batch, so GO after it
GO

ALTER SCHEMA demo_schema TRANSFER dbo.emp;   

-- SELECT * FROM emp;                           -- error: Invalid object name 'emp'
SELECT * FROM demo_schema.emp;                  -- write the schema name now

-- Create a table directly in a schema
CREATE TABLE demo_schema.student (
    id   INT PRIMARY KEY,
    name VARCHAR(50) DEFAULT 'no name'
);

-- Two different tables with the same name in one database
CREATE TABLE dbo.student (id INT PRIMARY KEY, name VARCHAR(50));
SELECT * FROM dbo.student;
SELECT * FROM demo_schema.student;
```

**What does `SELECT * FROM Student` (no schema) mean?** SQL Server looks in the **default schema of your user** first (it is `dbo` for most users), and then in `dbo`. So with the two tables above, it gives you `dbo.student`. To make your user look in another schema first: `ALTER USER some_user WITH DEFAULT_SCHEMA = demo_schema`. The safest habit: **always write the schema name**.

> [!WARNING] `ALTER SCHEMA ... TRANSFER` **removes all permissions** on the moved object, and it does **not** update views, procedures or triggers that use the old name. Check what depends on a table before you move it.

### The 10 steps: a user who can only SELECT and INSERT

The goal: a user who can **read and insert** in the objects of one schema, but **cannot update or delete**.

|#|Step|Note|
|---|---|---|
|1|Make sure SQL logins are allowed|On Windows: change the server to _mixed mode_. On **Linux/Docker it is always allowed**, so nothing to do (see Day 5)|
|2|Restart the server|needed only after changing the mode on Windows|
|3|Create a **login** (name + password)|server level|
|4|Create a **user** in your database for that login|database level|
|5|Create the **schema**||
|6|**Transfer** the objects into the schema||
|7|Give the user **permissions on the schema**|one command covers every object in it, even the ones created later|
|8|`GRANT` what is allowed, `DENY` what is not|`DENY` always wins|
|9|**Test** with the new login|`SELECT` and `INSERT` work. `UPDATE` and `DELETE` give _error 229: permission denied_|
|10|**Clean up**|drop the user first, then the login (and disconnect the login before)|

```sql
-- As sa (steps 3, 4, 7, 8)
CREATE LOGIN school_login WITH PASSWORD = '<replace-with-a-strong-password>';
GO
USE DemoDB;
CREATE USER school_user FOR LOGIN school_login;

GRANT SELECT, INSERT  ON SCHEMA::demo_schema TO school_user;
DENY  UPDATE, DELETE  ON SCHEMA::demo_schema TO school_user;
GO

-- As school_login (step 9)
USE DemoDB;
SELECT * FROM demo_schema.student;                              -- works
INSERT INTO demo_schema.student VALUES (1, 'Ali');              -- works
UPDATE demo_schema.student SET name = 'X' WHERE id = 1;         -- error 229
DELETE FROM demo_schema.student WHERE id = 1;                   -- error 229
SELECT * FROM dbo.student;                                      -- error 229: no right on dbo

-- As sa (step 10)
USE DemoDB;
DROP USER school_user;
GO
DROP LOGIN school_login;
GO
```

---

## Part 5: Synonyms

A **synonym** is another **name** for an object. It stores **no data**: it only points to the real object, and you can use it in `SELECT`, `INSERT`, `UPDATE`, `DELETE` and `EXEC`.

```sql
CREATE SYNONYM SE FOR demo_schema.emp;       -- the synonym SE is created in dbo

SELECT * FROM SE;                            -- same as SELECT * FROM demo_schema.emp

DROP SYNONYM SE;
```

Good uses:

- a **short name** for a long path (`OtherDb.dbo.LongTableName`);
- **hiding the location:** if the table moves to another schema or database, you change the synonym and the code that uses it stays the same.

Good to know:

- The target is **not checked** when you create the synonym. A wrong name fails later, when you use it.
- You cannot `ALTER` a synonym. To point it somewhere else, drop it and create it again.
- You **cannot use a synonym in DDL**: `ALTER TABLE SE ...` is an error.

---

## Part 6: DELETE vs TRUNCATE vs DROP



||`DELETE FROM t`|`TRUNCATE TABLE t`|`DROP TABLE t`|
|---|---|---|---|
|Type|DML|DDL|DDL|
|What it removes|rows (all, or the rows of a `WHERE`)|**all** rows|rows **and** the table itself (structure, constraints, indexes)|
|`WHERE`|Yes|**No**|No|
|Identity counter|**keeps** counting|**reset** to the seed|gone with the table|
|Triggers|fire|**do not** fire|no|
|Speed|slower: logs **every** row|faster: logs only the **page deallocations**|fast|
|Rollback inside a transaction|Yes|**Yes**|Yes|
|Table referenced by a foreign key|allowed (child rows block it, unless `CASCADE`)|**not allowed**|not allowed until the foreign key is removed|
|Permission needed|`DELETE` on the table|`ALTER` on the table|`ALTER` on the schema, or `CONTROL` on the table|

```sql
DELETE FROM demo_schema.student WHERE id = 1;    -- one row
TRUNCATE TABLE demo_schema.student;               -- all rows, ids restart
DROP TABLE demo_schema.student;                   -- everything
```

> [!IMPORTANT]
> 
> - `TRUNCATE` **is** logged (the page deallocations), and it **can** be rolled back inside a transaction. It is faster only because it logs much less.
> - "A parent table must be emptied with `DELETE`, not `TRUNCATE`" is correct: `TRUNCATE` is refused on any table that a foreign key refers to, even if the child table is empty.

---

## Part 7: Data integrity and constraints

**Data integrity** means the data in the database is **correct and consistent**. SQL Server protects it in three places, and has two kinds of tools for each: **constraints** (part of the table) and other **objects**.

### The three kinds of integrity

||**Domain integrity**|**Entity integrity**|**Referential integrity**|
|---|---|---|---|
|Protects|a **column**: the range of allowed values|the **rows**: each row is unique|the **relationship** between tables|
|**Constraints**|data type  <br>`DEFAULT` (for example `'Cairo'`)  <br>`NULL` / `NOT NULL`  <br>`CHECK`|`PRIMARY KEY`  <br>`UNIQUE` (allows **one** `NULL` in SQL Server)|`FOREIGN KEY`|
|**Other objects**|rules, triggers|indexes, triggers|triggers|

In SQL Server the constraints are: **`PRIMARY KEY`, `UNIQUE`, `FOREIGN KEY`, `CHECK`, `DEFAULT`** (plus `NOT NULL`). Triggers are code that runs on its own after a change (a later lecture), and they can enforce any custom rule.


Constraints apply to **new** data, and when you add one to an existing table, SQL Server also **checks the old rows** (see the next section).

The example table, with a name for every constraint (the numbers are the names used in the lecture):

```sql
IF OBJECT_ID('dbo.department') IS NULL
    CREATE TABLE dbo.department (dept_id INT PRIMARY KEY, dept_name VARCHAR(30));
GO

CREATE TABLE dbo.emp (
    eid      INT IDENTITY(1, 1),
    ename    VARCHAR(30),
    eadd     VARCHAR(20) DEFAULT 'Alex',                 -- DEFAULT constraint (domain)
    hiredate DATE        DEFAULT GETDATE(),              -- DEFAULT constraint (domain)
    sal      INT,
    overtime INT,
    netsal   AS (ISNULL(sal, 0) + ISNULL(overtime, 0)),  -- computed column
    BD       DATE,
    age      AS (YEAR(GETDATE()) - YEAR(BD)),            -- computed (approximate age)
    gender   CHAR(1),
    hour_rate INT NOT NULL,                              -- NOT NULL (domain)
    did      INT,

    CONSTRAINT c1_pk   PRIMARY KEY (eid, ename),         -- entity: a composite key
    CONSTRAINT c2_sal  UNIQUE (sal),                     -- entity
    CONSTRAINT c3_ot   UNIQUE (overtime),                -- entity
    CONSTRAINT c4_sal  CHECK (sal > 1000),               -- domain
    CONSTRAINT c5_city CHECK (eadd IN ('Cairo', 'Mansoura', 'Alex')),
    CONSTRAINT c6_gen  CHECK (gender = 'F' OR gender = 'M'),
    CONSTRAINT c7_ot   CHECK (overtime BETWEEN 100 AND 500),
    CONSTRAINT c8_fk   FOREIGN KEY (did) REFERENCES dbo.department (dept_id)   -- referential
);
```

**What to notice**

- **Two ways to write a constraint:** at the column (`hour_rate INT NOT NULL`) or at the end of the table with a name (`CONSTRAINT c4_sal CHECK ...`). Give every constraint a clear name: a constraint name must be **unique inside its schema**, and a name like `c1` can easily clash with another table's.
- **The default must satisfy the `CHECK`.** `'Alex'` is in the list of `c5_city` on purpose. If it was not, any insert that skips `eadd` would fail.
- **`UNIQUE (sal, overtime)`** (two columns in one constraint) makes the **pair** unique, not each column alone. For each column alone, use two constraints (`c2_sal`, `c3_ot`).
- **`CHECK` lets `NULL` pass.** A `NULL` makes the condition _unknown_, not false, so `sal = NULL` is accepted by `sal > 1000`. Add `NOT NULL` if `NULL` must be refused.
- **`UNIQUE` allows only one `NULL`.** With `UNIQUE (sal)`, only **one** employee can have no salary.
- **`IDENTITY` is not a key.** Here the primary key is `(eid, ename)`, so `eid` alone is not guaranteed unique by the key.
- `age` uses `GETDATE()`, so it cannot be `PERSISTED`.
- The foreign key needs `dept_id` to be a `PRIMARY KEY` or `UNIQUE` in the parent.

> [!WARNING] `UNIQUE (sal)` is only good for **learning**. In a real table two employees can have the same salary.

**Test it** (each row breaks only one rule; the numbers are SQL Server's error numbers):

```sql
INSERT INTO dbo.department VALUES (10, 'IT');

INSERT INTO dbo.emp (ename, eadd, sal, overtime, BD, gender, hour_rate, did)
VALUES ('Ali', 'Cairo', 3000, 200, '2000-05-01', 'M', 150, 10);        -- OK

INSERT INTO dbo.emp (ename, eadd, sal, overtime, BD, gender, hour_rate, did)
VALUES ('T1', 'Cairo',  500, 210, '2000-01-01', 'M', 150, 10);         -- 547: c4_sal  (sal > 1000)
INSERT INTO dbo.emp (ename, eadd, sal, overtime, BD, gender, hour_rate, did)
VALUES ('T2', 'Cairo', 3000, 220, '2000-01-01', 'M', 150, 10);         -- 2627: c2_sal (3000 already used)
INSERT INTO dbo.emp (ename, eadd, sal, overtime, BD, gender, hour_rate, did)
VALUES ('T3', 'Paris', 3100, 230, '2000-01-01', 'M', 150, 10);         -- 547: c5_city
INSERT INTO dbo.emp (ename, eadd, sal, overtime, BD, gender, hour_rate, did)
VALUES ('T4', 'Cairo', 3200, 240, '2000-01-01', 'X', 150, 10);         -- 547: c6_gen
INSERT INTO dbo.emp (ename, eadd, sal, overtime, BD, gender, hour_rate, did)
VALUES ('T5', 'Cairo', 3300, 900, '2000-01-01', 'M', 150, 10);         -- 547: c7_ot
INSERT INTO dbo.emp (ename, eadd, sal, overtime, BD, gender, hour_rate, did)
VALUES ('T6', 'Cairo', 3400, 250, '2000-01-01', 'M', NULL, 10);        -- 515: hour_rate is NOT NULL
INSERT INTO dbo.emp (ename, eadd, sal, overtime, BD, gender, hour_rate, did)
VALUES ('T7', 'Cairo', 3500, 260, '2000-01-01', 'M', 150, 99);         -- 547: c8_fk (no department 99)

SELECT eid, ename, eadd, hiredate, sal, overtime, netsal, age FROM dbo.emp;   -- only Ali
```

### Adding and dropping constraints

```sql
-- Add: SQL Server checks the OLD rows too. It fails (and the constraint is not created)
-- if even one existing row breaks it.
ALTER TABLE dbo.emp ADD CONSTRAINT c100 CHECK (hour_rate > 100);

-- Add, but skip the old rows (only new data is checked)
ALTER TABLE dbo.emp WITH NOCHECK ADD CONSTRAINT c101 CHECK (hour_rate < 1000);

-- Drop
ALTER TABLE dbo.emp DROP CONSTRAINT c3_ot;          -- (c3 in the lecture)

-- Switch one off and on without dropping it
ALTER TABLE dbo.emp NOCHECK CONSTRAINT c100;
ALTER TABLE dbo.emp CHECK   CONSTRAINT c100;
```

> [!NOTE] The lecture comment said "if the old data doesn't match, the constraint doesn't be applied". More exactly: the `ALTER TABLE` **fails with an error**, and nothing is added. `WITH NOCHECK` is the way to skip the old rows, but then the constraint is marked as _not trusted_, so the optimizer cannot rely on it.

---

## Part 8: Rules, defaults and alias data types

**The problems rules were made for:**

1. A constraint belongs to **one table**. A rule is written **once** and can be **shared** by many columns.
2. They can be applied to a **data type**, so every column of that type follows it.

### Rule

```sql
CREATE TABLE dbo.Employee (id INT PRIMARY KEY, salary INT);
INSERT INTO dbo.Employee VALUES (1, 500);            -- an old row

CREATE RULE r1 AS @x > 1000;        -- @x is any variable name: it stands for the incoming value
GO                                  -- CREATE RULE must be alone in its batch

EXEC sp_bindrule 'r1', 'Employee.salary';            -- bind: "table.column"
EXEC sp_bindrule 'r1', 'emp.overtime';               -- the same rule on another column

INSERT INTO dbo.Employee VALUES (2, 800);            -- error: conflicts with the rule
INSERT INTO dbo.Employee VALUES (3, 1500);           -- OK
SELECT * FROM dbo.Employee;                          -- row 1 (500) is still there: old data is not checked

EXEC sp_unbindrule 'Employee.salary';                -- unbind first...
EXEC sp_unbindrule 'emp.overtime';
DROP RULE r1;                                        -- ...then drop (you cannot drop a bound rule)
```

### Default object

An old way to give a default value to a column, with the same create / bind / unbind / drop steps:

```sql
CREATE DEFAULT def1 AS 5000;
GO
EXEC sp_bindefault 'def1', 'Employee.salary';
-- ...
EXEC sp_unbindefault 'Employee.salary';
DROP DEFAULT def1;
```

(The modern way is a normal `DEFAULT` constraint: `salary INT DEFAULT 5000`.)

### Alias data types (user-defined types)

A **user-defined data type** is a name for a base type, with its own null setting. The goal of the lecture's example: a type `SalValue` that is an `INT`, **greater than 1000**, with a **default of 3000**.

```sql
-- Old way (deprecated), as in the lecture
EXEC sp_addtype new_dtype, 'nvarchar(50)', 'not null';

-- Modern way
CREATE TYPE SalValue FROM INT NOT NULL;
GO

-- A type cannot hold constraints, so attach a rule and a default to it
CREATE RULE r_sal AS @x > 1000;
GO
CREATE DEFAULT d_sal AS 3000;
GO
EXEC sp_bindrule    'r_sal', 'SalValue';
EXEC sp_bindefault  'd_sal', 'SalValue';

CREATE TABLE dbo.Worker (id INT PRIMARY KEY, salary SalValue);

INSERT INTO dbo.Worker (id)         VALUES (1);          -- salary = 3000 (the default)
INSERT INTO dbo.Worker (id, salary) VALUES (2, 500);     -- error: breaks the rule
INSERT INTO dbo.Worker (id, salary) VALUES (3, 2000);    -- OK

-- Cleanup (the order matters)
DROP TABLE dbo.Worker;
EXEC sp_unbindrule   'SalValue';
EXEC sp_unbindefault 'SalValue';
DROP RULE r_sal;
DROP DEFAULT d_sal;
DROP TYPE SalValue;
```

(The default `3000` must satisfy the rule `> 1000`, or SQL Server raises an error every time it tries to use the default.)

### Rule vs constraint

||Constraint|Rule|
|---|---|---|
|Where it lives|**part of a table** (its definition)|a separate **database object**|
|Shared by many columns / tables|No: one table|**Yes**: bind it to many columns|
|Old data|checked when added (unless `WITH NOCHECK`)|**never** checked: only new inserts and updates|
|How many on one column|**many**|**one**: binding a new rule to the same column **replaces** the old one, with no error|
|Bound to a data type|No|Yes|
|Can be dropped while in use|yes (`ALTER TABLE ... DROP CONSTRAINT`)|**no**: unbind first, then drop|
|Status|**recommended**|deprecated|

A column can have **one rule and many constraints**, and **all of them are checked** (Microsoft says "all restrictions are evaluated"). The rule is an old alternative to the `CHECK` constraint.

> [!NOTE] The lecture note said "the constraint is applied first". Microsoft's documentation only says that all restrictions are evaluated, so do not depend on an order.

---

## References

- Microsoft Learn: [Pages and extents architecture guide](https://learn.microsoft.com/sql/relational-databases/pages-and-extents-architecture-guide)
- Microsoft Learn: [TRUNCATE TABLE](https://learn.microsoft.com/en-us/sql/t-sql/statements/truncate-table-transact-sql)
- Microsoft Learn: [CREATE RULE](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-rule-transact-sql)
- Microsoft Learn: [sp_bindrule](https://learn.microsoft.com/en-us/sql/relational-databases/system-stored-procedures/sp-bindrule-transact-sql)
- Microsoft Learn: [Use sparse columns](https://learn.microsoft.com/sv-se/sql/relational-databases/tables/use-sparse-columns?view=aps-pdw-2016)
- Microsoft Learn: [Specify computed columns in a table](https://learn.microsoft.com/en-us/sql/relational-databases/tables/specify-computed-columns-in-a-table)
- Microsoft Learn: [ALTER SCHEMA](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-schema-transact-sql)
- Microsoft Learn: [Synonyms](https://learn.microsoft.com/sk-sk/sql/relational-databases/synonyms/synonyms-database-engine)
- Microsoft Learn: [sp_addtype](https://learn.microsoft.com/vi-vn/sql/relational-databases/system-stored-procedures/sp-addtype-transact-sql?view=sql-server-2016)
