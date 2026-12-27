# Relational Databases and Keys

**Covers:** Relational database, SQL, SQL table, Primary Key, NULL, Foreign Key

Most business software runs on structured records such as customers, orders and invoices. They must stay accurate even when thousands of users read and write at once. A relational database organizes them into tables and links the tables with keys. That idea is the foundation of every SQL query you will write.

## What Is a Relational Database {#relational-database}

A **Relational database** stores data across multiple structured tables that connect through shared key values. It does not dump everything into one giant spreadsheet. Instead of repeating a customer's full name, email, and shipping address on every order they place, you store the customer once in a `users` table and store only their ID in the `orders` table.

That separation prevents **update anomalies** (changing an email in one place instead of 500 order rows). It also prevents **deletion anomalies** (deleting an order does not erase the customer's profile). Storage waste drops too, because large text fields are never duplicated across thousands of child records. Popular relational database engines include PostgreSQL, MySQL, SQLite, SQL Server, and Oracle. All of them speak SQL (Structured Query Language), with minor syntax differences around data types and pagination.

## Inside an SQL Table {#sql-table}

An **SQL table** is a named grid of horizontal rows and vertical columns representing one entity type, such as `users`, `orders`, or `products`.

- **Columns** define the schema: each column has a name and a strict data type (`INT`, `TEXT`, `NUMERIC`, `DATE`, `BOOLEAN`). Every row in the table shares the exact same columns, and the database rejects values that violate the column's type.
- **Rows** (also called records or tuples) hold individual entries, such as one specific user or one specific order.

```sql
-- Example: users table
id  | name  | email              | country
----+-------+--------------------+--------
101 | Ada   | ada@example.com    | US
102 | Bruno | bruno@example.com  | CA
```

Unlike spreadsheets, SQL tables have no guaranteed physical row order. Even if you insert Bruno after Ada, the database may return rows in any order. Sort the output when order matters.

## Primary Key {#primary-key}

A **Primary Key** is a column (or combination of columns) that uniquely identifies every single row in a table. Every Primary Key enforces two strict rules:

1. **Uniqueness:** No two rows can share the same Primary Key value.
2. **Non-nullability:** A Primary Key can never be `NULL` (empty or missing).

Most tables use a single auto-incrementing integer or UUID (a globally unique random ID) `id` column as the Primary Key:

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE
);
```

When you search or join by a Primary Key, the database can jump straight to the matching row using an automatic lookup structure instead of scanning the entire table from top to bottom. Occasionally a linking table (also called a join table, which connects two tables such as `orders` and `products`) uses a **composite Primary Key** made of two columns together (such as `(order_id, product_id)`) when neither column is unique alone.

## Missing Values and NULL {#null}

**NULL** means a value is missing or unknown—for example, a customer who did not enter a phone number has `phone = NULL`. `NULL` is not zero (`0`) and not an empty string (`''`); it means "no value was recorded." Because `NULL` means unknown, a Primary Key forbids `NULL`, whereas ordinary columns allow it unless marked `NOT NULL`.

## Foreign Key {#foreign-key}

A **Foreign Key** is a column in a child table that references a Primary Key in a parent table, creating a verified relationship between the two tables.

```sql
CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT REFERENCES users(id),
    amount NUMERIC(10, 2)
);
```

Unlike a Primary Key, a Foreign Key value **can repeat** across many rows—one user (`id = 101`) can place 20 different orders, so `user_id = 101` appears 20 times in `orders`. However, **referential integrity** blocks an order with `user_id = 999` if that user does not exist. It also blocks deleting user `101` while orders still point to them, unless the database is told to delete those orders too (a cascading delete).

### Key Comparison

| Concept | Purpose | Duplicates Allowed? | NULL Allowed? |
| --- | --- | --- | --- |
| Primary Key | Uniquely identifies each row | No | No |
| Foreign Key | Links child row to parent table | Yes (one-to-many) | Yes (unless `NOT NULL`) |

**Common mistake:** Confusing `PRIMARY KEY` with `UNIQUE`. A `UNIQUE` column forbids duplicates too, but usually allows `NULL` and a table can have several `UNIQUE` columns, whereas a table has only one Primary Key.

## Key points

- A **Relational database** splits entities into linked tables instead of repeating data in one flat sheet.
- An **SQL table** organizes records as horizontal rows and typed vertical columns.
- A **Primary Key** uniquely identifies each row and can never be `NULL`.
- **NULL** represents a missing or unknown value, different from `0` or `''`.
- A **Foreign Key** points to a parent table's Primary Key and can repeat across child rows.
