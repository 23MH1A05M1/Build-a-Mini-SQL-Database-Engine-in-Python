# Build a Mini SQL Database Engine (Python)

## Overview

This project is a simplified **in-memory SQL query engine** built using Python.  
It allows users to load CSV files and execute basic SQL queries without using any external database.

The purpose of this project is to understand how:
- SQL queries are parsed
- Data is filtered and projected
- Aggregation functions like `COUNT()` work internally
- A query execution engine is designed from scratch

---

## Features

- Load CSV files into memory using Python
- Store table data as a list of dictionaries
- Support basic SQL operations:
  - `SELECT`
  - `FROM`
  - `WHERE` (single condition)
  - `COUNT()` aggregation
- Interactive command-line interface (REPL)
- User-friendly error handling
- Docker support
---------------------------------------------------
---

## Project Structure

  BUILD-A-MINI-SQL-DATABASE/
│
├── cli.py            # Command-line interface (REPL)
├── parser.py         # SQL parsing logic
├── engine.py         # Query execution engine
├── Dockerfile        # Docker configuration
├── orders.csv        # Sample dataset
├── payments.csv      # Sample dataset
├── products.csv      # Sample dataset
├── students.csv      # Sample dataset
├── users.csv         # Sample dataset
└── README.md

Each CSV file represents a table that can be queried using SQL.

---------------------------------------------------
##  Requirements

 - Python 3.10 or above

 - Docker (optional, for container execution)

 --------------------------------------------------

 ###  Running the Project Locally

 ##  Step 1: Navigate to the Project Folder

- Make sure all CSV files are in the same directory as cli.py.

##  Step 2: Start the CLI

 ``` bash 
  python cli.py
```

## Step 3: Load a CSV File
  When prompted, enter a CSV filename:
``` bash
 users.csv
```

## step 4: Run Queries
   You will see the prompt:
``` bash
  mini-sql>
```
- Enter SQL queries

- Type `exit` or `quit` to close the CLI

---------------------------------------------------

### Running with Docker

## Build the Docker Image

``` bash
   docker build -t mini-sql-engine .
```

## Run the Container

``` bash
docker run -it mini-sql-engine
```
The CLI will start automatically inside the container.

---------------------------------------------------
## Supported SQL Syntax

Only a limited subset of SQL is supported.

### General Format

``` sql
SELECT <columns>
FROM <table_name>
[WHERE <column> <operator> <value>];
```

- <table_name> = CSV filename without .csv

- Only one table per query

- WHERE supports one condition only

---------------------------------------------------

## SELECT Clause
**Select All Columns**

``` sql
SELECT * FROM users;
```

**Select Specific Columns**

``` sql
 SELECT name, email FROM users;
```

---------------------------------------------------

### Rules

- Column names must match CSV headers exactly

- Invalid column names return an error

---------------------------------------------------

## FROM Clause

- Table name comes from the CSV file name

- CSV must exist in the project directory

Example :
``` sql
SELECT * FROM products;
```
---------------------------------------------------

## WHERE Clause

### Support Operators

-   `=`
-   `!=`
-   `>`
-   `<`
-   `>=`
-   `<=`

###  Supported Value Types

- Numbers

``` sql
price > 500
```

- Strings (must be in quotes)

``` sql
name = 'laptop'
```
 ### Examples

 ``` sql
  SELECT * FROM students WHERE age > 18;
  SELECT name FROM users WHERE country = 'India';
  SELECT * FROM orders WHERE total_price >= 1000;
  ```

  -------------------------------------------------

  ## Aggregation: COUNT()

  ###  Count All Rows

  ``` sql
  SELECT COUNT(*) FROM users;
  SELECT COUNT(*) FROM users WHERE country = 'India';
```
### Count Non-Empty Column Values

 ``` sql
  SELECT COUNT(age) FROM students;
  SELECT COUNT(price) FROM products WHERE category = 'Electronics';
```

### Rules

- COUNT(*) counts total filtered rows

- COUNT(column) ignores empty or null values

- Invalid column names produce clear errors

---------------------------------------------------

## Unsupported Features
 
 - JOIN operations

- GROUP BY, ORDER BY, LIMIT

- INSERT, UPDATE, DELETE

- Multiple WHERE conditions (AND, OR)

- Multiple tables in one query

- Functions other than COUNT()

---------------------------------------------------

## Example Queries

``` sql 
SELECT * FROM users;

SELECT name, country FROM users;

SELECT * FROM students WHERE age >= 21;

SELECT COUNT(*) FROM orders;

SELECT COUNT(amount) FROM payments WHERE status = 'SUCCESS';
```

---------------------------------------------------

## Error Handling

The engine provides clear error messages for:

- Invalid SQL syntax

- Missing clauses

- Unknown tables or columns

- Unsupported operators

The application avoids Python tracebacks and keeps execution stable.

---------------------------------------------------

### Conclusion

This project demonstrates the core concepts behind SQL query execution using Python.
It provides hands-on experience with parsing, filtering, aggregation, and CLI-based application design.

