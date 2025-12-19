# Mini SQL Database Engine in Python

## Overview

This project is a simplified, **in-memory SQL query engine** implemented in Python.

It loads data from CSV files, parses a restricted subset of SQL, and executes queries on data stored entirely in memory.

The goal of this project is to:

- Demystify how a database processes basic `SELECT` queries
- Practice data parsing, filtering, and aggregation logic
- Understand query execution without relying on an actual database engine

---

## Key Features

- Load CSV files into memory as a list of dictionaries (one dictionary per row)
- Support for `SELECT`, `FROM`, optional single-condition `WHERE`, and `COUNT` aggregation
- Interactive command-line REPL for executing SQL-like queries
- Clear and user-friendly error messages for invalid syntax and unsupported queries

---


```markdown
## Project Structure
mini_sql_engine/
│
├── cli.py            # Command-line REPL, entry point
├── parser.py         # Small SQL parser for restricted grammar
├── engine.py         # In-memory query execution engine
├── Dockerfile        # Container image definition
├── employees.csv
├── sales.csv
├── sensors.csv
├── users.csv
├── mixed_types.csv
└── README.md
---
## Running the CLI Locally

-Ensure the CSV files you want to query (for example, orders.csv, users.csv)
-are in the same directory as cli.py.

Start the CLI:

python cli.py


When prompted, enter the CSV filename:

orders.csv


You will then see the SQL prompt:

mini-sql>


Enter SQL queries using the supported grammar

Type exit or quit to leave the REPL

Running with Docker
Pull the Docker Image
docker pull bhagyasri1805/mini-sql-engine

Run the Container
docker run -it bhagyasri1805/mini-sql-engine


The container automatically runs:

python cli.py


Inside the CLI:

Enter the CSV filename (e.g., orders.csv)

Run SQL queries at the mini-sql> prompt

Type exit or quit to stop the container

Supported SQL Grammar

The engine supports only a restricted subset of SQL.

General Form
SELECT <select_list>
FROM <table_name>
[WHERE <column> <operator> <value>];


<table_name> corresponds to the CSV filename without .csv

Only one table can be queried at a time

WHERE supports only one condition

SELECT (Projection)
Select all columns
SELECT * FROM students;

Select specific columns
SELECT id,name FROM students;

Rules

Column names must exactly match CSV headers

Non-existent columns produce:

Selected column not found: <name>

FROM (Table Name)

Table name is derived from the CSV filename without extension

Unknown tables produce:

Unknown table: <name>


Example:

SELECT * FROM users;

WHERE (Filtering)
Pattern
WHERE <column> <operator> <value>

Supported Operators

=

!=

>

<

>=

<=

Value Types

Numbers: marks > 30

Strings: name= 'Alice'

Examples
SELECT name, marks FROM students WHERE marks > 80;
SELECT COUNT(*) FROM students;

Errors
Column in WHERE not found: <name>
Unsupported operator in WHERE

Aggregation: COUNT
Count all rows
SELECT COUNT(*) FROM students;

Count non-empty column values
SELECT COUNT(age) FROM students;

Rules

COUNT(*) → total filtered rows

COUNT(column) → non-empty values only

Missing column:

Column not found for COUNT: <name>

Unsupported Queries

The following SQL features are intentionally not supported:

JOIN, GROUP BY, ORDER BY, LIMIT

INSERT, UPDATE, DELETE

Multiple tables in one query

Multiple WHERE conditions (AND / OR / NOT)

Functions other than COUNT

Aliases, subqueries, nested SELECTs

Example Queries
SELECT name FROM students WHERE age > 20;
SELECT title FROM movies WHERE year > 2015;
SELECT COUNT(*) FROM payments;

Example Error Queries
SELECT name, age WHERE age > 30;
SELECT foo FROM students;
SELECT * FROM students WHERE foo = 'X';
SELECT * FROM students WHERE age >> 30;

Error Handling Behavior

The engine is designed to fail fast and clearly:

Invalid syntax → clear error messages

Non-existent tables or columns → informative messages

Unexpected issues → handled gracefully without Python tracebacks

This keeps the CLI stable, predictable, and user-friendly.


