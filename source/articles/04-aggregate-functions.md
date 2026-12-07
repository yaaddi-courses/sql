# Aggregate Functions: Summarizing Data

**Covers:** COUNT(), SUM(), AVG(), MIN(), MAX()

Listing raw rows is useful for debugging, but business decisions depend on totals, counts, averages, and extremes. SQL's five core aggregate functions collapse multiple rows into summary metrics while following strict, predictable rules for `NULL` values.

## Counting Rows and Values with COUNT() {#count}

**COUNT()** tallies either rows or non-NULL values, and the distinction between `COUNT(*)` and `COUNT(column)` is one of the most frequently tested SQL concepts:

- `COUNT(*)` counts **every row** matching the `WHERE` filter, including rows where some or all columns are `NULL`.
- `COUNT(column)` counts only rows where `column` is **not `NULL`**.
- `COUNT(DISTINCT column)` counts unique non-NULL values, ignoring duplicates and `NULL`s.

```sql
-- Given values (10, NULL, 20):
SELECT
    COUNT(*) AS total_rows,          -- returns 3
    COUNT(val) AS non_null_vals,     -- returns 2
    COUNT(DISTINCT val) AS uniq_vals -- returns 2
FROM metrics;
```

Note that `COUNT(*)` on an empty table (or when zero rows match `WHERE`) returns `0`, never `NULL`.

## Adding Numbers with SUM() {#sum}

**SUM()** adds all non-NULL numeric values in a column. Unlike `COUNT()`, if all rows are `NULL` or zero rows match `WHERE`, `SUM()` returns `NULL` rather than `0`. Whenever downstream code expects a number, wrap it in `COALESCE(SUM(amount), 0)`.

```sql
-- Values = (10, NULL, 20) -> returns 30
SELECT SUM(amount) AS revenue
FROM orders;
```

You can also sum arithmetic expressions directly inside `SUM()`, such as `SUM(price * quantity)`, instead of creating an intermediate column first.

## Computing Averages with AVG() {#avg}

**AVG()** computes the arithmetic mean of non-NULL numeric values (`SUM(col) / COUNT(col)`). Because `NULL`s are skipped in both the numerator and the denominator, `(10, NULL, 20)` has an average of `(10 + 20) / 2 = 15`, **not** `10`.

```sql
-- Scores = (10, NULL, 20) -> returns 15
SELECT AVG(score) AS mean_score
FROM tests;
```

That `NULL`-skipping behavior matters in practice. If a student skipped a test (`NULL`) and you want skipped tests counted as zero, convert `NULL`s first with `AVG(COALESCE(score, 0))`. Also watch out for integer division in engines like PostgreSQL and SQL Server if you divide two integers manually (`SUM(x) / COUNT(x)`). `AVG()` of whole numbers keeps decimals in PostgreSQL, MySQL and SQLite, but SQL Server returns a whole number: averaging `10` and `15` gives `12`. Use `AVG(score * 1.0)` there.

## Finding the Smallest Value with MIN() {#min}

**MIN()** returns the smallest non-NULL value in a column. Unlike `SUM()` and `AVG()`, `MIN()` works on numbers, dates/timestamps (returning the earliest date), and text strings (returning the alphabetically first value).

```sql
-- Prices = (4, 12, 9) -> returns 4
SELECT MIN(price) AS lowest_price
FROM products;
```

## Finding the Largest Value with MAX() {#max}

**MAX()** returns the largest non-NULL value in a column—the highest price, the most recent timestamp, or the alphabetically last string.

```sql
-- Prices = (4, 12, 9) -> returns 12
SELECT MAX(price) AS highest_price
FROM products;
```

### NULL Behavior Summary

| Function | Skips `NULL`? | Valid Data Types | Empty Table Result |
| --- | --- | --- | --- |
| `COUNT(*)` | No (counts all rows) | Any | `0` |
| `COUNT(col)` | Yes | Any | `0` |
| `SUM(col)` | Yes | Numeric | `NULL` |
| `AVG(col)` | Yes | Numeric | `NULL` |
| `MIN(col)` / `MAX(col)` | Yes | Numeric, Date, Text | `NULL` |

**Common mistake:** Mixing unaggregated columns with aggregates in a plain `SELECT`. Writing `SELECT city, COUNT(*) FROM users` fails in standard SQL because the database produces one total count for the whole table and does not know which single `city` to display beside it.

## Key points

- `COUNT(*)` counts all rows including `NULL`s; `COUNT(column)` skips `NULL`s.
- `SUM()`, `AVG()`, `MIN()`, and `MAX()` all ignore `NULL` values and return `NULL` when no non-NULL rows exist.
- Wrap `SUM()` or `AVG()` in `COALESCE(..., 0)` when you need zero instead of `NULL` on empty sets.
