# Querying Data with SELECT

**Covers:** SELECT clause, FROM clause, DISTINCT, AS alias, ORDER BY, ASC, DESC, LIMIT clause

Reading data is the most frequent operation in SQL. Even complex analytical reports start with the same six building blocks: choosing which columns to display, naming the source table, removing duplicates, renaming output fields, sorting rows, and capping how many rows come back.

## Choosing Columns with SELECT {#select-clause}

The **SELECT clause** lists the columns or calculated expressions you want in your result set. You can pick specific columns by name, compute derived values on the fly, or use the `*` wildcard to return every column in the table.

```sql
SELECT name, email
FROM users;

-- Computed expression
SELECT name, price * quantity
FROM order_items;
```

In production code, prefer naming the exact columns you need rather than `SELECT *`. Selecting only needed columns reduces network traffic, avoids breaking downstream code when new columns are added later, and allows databases to satisfy queries directly from narrower lookup structures without reading full rows from disk.

## Naming the Source with FROM {#from-clause}

The **FROM clause** tells SQL which table (or joined tables) supplies the rows. Although you write `SELECT` before `FROM`, SQL logically inspects `FROM` first so it knows which columns exist before evaluating your `SELECT` list.

```sql
SELECT order_id, total
FROM orders;
```

If a column name you type in `SELECT` does not exist in the table named by `FROM`, the query fails immediately during planning before any rows are read.

## Removing Duplicates with DISTINCT {#distinct}

The **DISTINCT** keyword goes immediately after `SELECT` and collapses identical output rows into unique combinations.

```sql
-- If users live in ('NY', 'CA', 'NY'), returns ('NY', 'CA')
SELECT DISTINCT city
FROM users;
```

When you write `SELECT DISTINCT city, country`, SQL deduplicates based on the **pair** `(city, country)`, not `city` alone. Avoid throwing `DISTINCT` onto every query by habit—deduplicating forces the engine to sort or hash every returned row, and if duplicates appear unexpectedly, a hidden bug in your table design or join condition is often the real cause.

## Renaming Output with AS {#as-alias}

An **AS alias** assigns a temporary, human-readable name to a column or table inside a single query. It **never** alters the stored table schema or renames columns on disk.

```sql
SELECT
    price * quantity AS line_total,
    oi.price AS unit_price
FROM order_items AS oi;
```

Use column aliases to label computed expressions so dashboards and application code receive predictable field names, and use a short table alias such as `oi` to keep queries concise and readable. Note that if an alias contains spaces, you must quote it (`AS "Line Total"`), though snake_case names like `line_total` are much easier to work with.

## Sorting Results with ORDER BY {#order-by}

The **ORDER BY** clause sorts output rows by one or more columns. Ascending (`ASC`) is the default (`1, 2, 3` or `A, B, C`); add `DESC` to sort largest-to-smallest or newest-to-oldest.

```sql
-- Highest score first; ties broken alphabetically by name
SELECT name, score
FROM students
ORDER BY score DESC, name ASC;
```

Remember: without `ORDER BY`, SQL is free to return rows in any order. Never rely on insertion order when displaying rankings, building reports, or paginating results—parallel scans and updates regularly shuffle physical row order.

## Capping Rows with LIMIT {#limit-clause}

The **LIMIT clause** caps how many rows the query returns, which is essential for "top N" queries and quick previews of million-row tables.

```sql
-- Top 3 highest-paid employees
SELECT name, salary
FROM employees
ORDER BY salary DESC
LIMIT 3;
```

Always pair `LIMIT` with `ORDER BY`. Without `ORDER BY`, `LIMIT 3` returns three arbitrary rows that can change between runs. SQL Server uses `SELECT TOP 3` instead of `LIMIT 3`.

To show results page by page, add `OFFSET`, which skips rows first: `LIMIT 3 OFFSET 3` returns rows 4 to 6.

## Key points

- `SELECT` picks output columns and expressions; `FROM` names the source table.
- `DISTINCT` removes duplicate rows; `AS` renames output columns for that query only.
- `ORDER BY` sorts rows (`ASC` default, `DESC` descending) and should always accompany `LIMIT`.
