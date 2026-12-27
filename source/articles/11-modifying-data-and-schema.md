# Modifying Data and Defining Tables

**Covers:** INSERT INTO, UPDATE statement, DELETE statement, TRUNCATE, CREATE TABLE

So far we have focused on reading data with `SELECT`. Applications also need to create tables, insert new records, update existing values, and delete obsolete rows—safely, without accidentally wiping an entire production table.

## Adding Rows with INSERT INTO {#insert-into}

The **INSERT INTO** statement adds one or more new rows into an existing table. Always list the target column names explicitly so your query stays safe even if new columns are added to the table later.

```sql
INSERT INTO users (name, email)
VALUES
    ('Ada', 'ada@example.com'),
    ('Bruno', 'bruno@example.com');
```

Any omitted column receives its `DEFAULT` value (or `NULL` if nullable). If a column is marked `NOT NULL` with no default, omitting it raises an error immediately. You can also insert rows produced by a query using `INSERT INTO archive_orders SELECT * FROM orders WHERE created_at < '2025-01-01'`.

## Editing Rows with UPDATE {#update-statement}

The **UPDATE statement** modifies existing rows in a table. You specify the table, the column assignments with `SET`, and a `WHERE` filter selecting which rows to change.

```sql
UPDATE items
SET price = 10
WHERE id = 2;
```

**Critical safety rule:** If you omit `WHERE` in an `UPDATE`, SQL updates **every row in the table**! Before running a manual `UPDATE`, run a `SELECT` with the exact same `WHERE` clause first to verify how many rows match and confirm you are editing the intended records.

## Removing Rows with DELETE {#delete-statement}

The **DELETE statement** removes rows matching a `WHERE` condition from a table.

```sql
DELETE FROM logs
WHERE id = 9;
```

Just like `UPDATE`, running `DELETE FROM users;` with **no `WHERE` clause** deletes **every row** in `users` (leaving an empty table with the schema intact). Note the difference between `DELETE` and `TRUNCATE`: `DELETE` removes rows individually (respecting `WHERE` and logging each row), whereas `TRUNCATE TABLE logs` empties the entire table instantly without a `WHERE` filter.

## Defining Schemas with CREATE TABLE {#create-table}

**CREATE TABLE** is a DDL (Data Definition Language) statement that defines a new table's columns, data types, and integrity constraints.

```sql
CREATE TABLE items (
    id INT PRIMARY KEY,
    name TEXT NOT NULL,
    price NUMERIC(10, 2) DEFAULT 0 CHECK (price >= 0)
);
```

Common constraints enforce data quality right at the database layer so buggy application code cannot insert invalid records:
- `PRIMARY KEY`: unique and non-NULL row identifier.
- `NOT NULL`: forbids missing (`NULL`) values in that column.
- `UNIQUE`: prevents duplicate values across rows.
- `CHECK (...)`: rejects values failing a boolean rule (such as negative prices).
- `REFERENCES parent(id)`: enforces Foreign Key referential integrity.

When evolving an existing schema later, `ALTER TABLE` lets you add columns or constraints without dropping the table and losing stored rows. Always test schema changes in staging first so locking or default-value backfills do not stall live traffic.

## Common mistakes

After an `UPDATE` or `DELETE`, most tools report how many rows were affected. Compare that number with the count you expected. If you meant to change one account and the tool says 4,000 rows, the filter is wrong. Filtering on the Primary Key, such as `WHERE id = 2`, is the safest way to target exactly one row.

## Key points

- `INSERT INTO` adds new rows; always list column names explicitly.
- `UPDATE` edits rows and `DELETE` removes rows—omitting `WHERE` affects **every row** in the table.
- `CREATE TABLE` defines columns, types, and constraints (`PRIMARY KEY`, `NOT NULL`, `CHECK`, `REFERENCES`).
