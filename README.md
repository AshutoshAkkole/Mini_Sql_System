# Mini SQL System

A tiny database engine written from scratch in C++. It reads SQL-like commands from a prompt, keeps each table's schema and rows in plain files on disk, and runs the queries itself, with no database library underneath.

Built as a college course project (database systems), iterated from `V-1.0` to `V-1.3`.

## Supported commands

| Command | Example |
|---|---|
| Create a table | `CREATE TABLE students (id INT, name STRING)` |
| Drop a table | `DROP TABLE students` |
| Show a schema | `DESCRIBE students` |
| Insert a row | `INSERT INTO students VALUES (1, Ashutosh)` |
| Select | `SELECT name FROM students WHERE id = 1` |
| Update | `UPDATE students SET name = Ash WHERE id = 1` |
| Delete | `DELETE FROM students WHERE id = 1` |
| List tables | `HELP TABLES` |
| Help on a command | `HELP SELECT` |
| Exit | `QUIT` |

## Run it

```bash
cd "Course project/V-1.3"
g++ dms.cpp -o dms
./dms
```

## Layout

```
Course project/
├── V-1.0 … V-1.3   # each version of the engine (latest: V-1.3)
│   ├── dms.cpp     # the engine: parser + executor
│   ├── schema/     # table definitions
│   └── tables/     # table data
└── test/
```
