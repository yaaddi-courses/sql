# Self-Joins, Set Operations, and CASE WHEN

**Covers:** Self-Join, UNION, UNION ALL, CASE WHEN

Not every comparison happens between two different tables. Sometimes you need to compare rows **within the same table**, such as an employee against their manager. You may also need to stack the results of two queries, or branch values inside `SELECT`.

## Comparing Rows in One Table with Self-Join {#self-join}

A **Self-Join** joins a table to itself using two distinct table aliases so SQL can pair two rows from the same table side by side.

```sql
-- Find employees who earn more than their manager
SELECT e.name AS employee, m.name AS manager
FROM employees e
JOIN employees m ON e.mgr_id = m.id
WHERE e.salary > m.salary;
```

Without two aliases (`e` and `m`), SQL could not tell whether `salary` refers to the employee's row or the manager's row. Self-Joins also help pair items in one catalog, such as two products in the same category. If the two copies are named `a` and `b`, adding `AND a.id < b.id` keeps each pair once: (1, 2) stays, while (2, 1) and (1, 1) are dropped.

## Stacking and Deduplicating with UNION {#union}

The **UNION** operator stacks rows from two `SELECT` queries vertically and removes duplicate rows. Both queries must return the **same number of columns** in the same order with compatible data types. Column names in the final output come from the first `SELECT`.

```sql
-- A=(1, 2), B=(2, 3) -> returns (1, 2, 3)
SELECT id FROM customers_2025
UNION
SELECT id FROM customers_2026;
```

Because `UNION` must sort or hash the combined result to eliminate duplicates, it adds CPU and memory overhead on large datasets. Also remember that if you want to sort the combined output, place a single `ORDER BY` at the very end after the second `SELECT`.

## Fast Vertical Stacking with UNION ALL {#union-all}

**UNION ALL** stacks rows from two queries vertically **without** removing duplicates.

```sql
-- A=(1, 2), B=(2, 3) -> returns 4 rows: (1, 2, 2, 3)
SELECT id FROM events_jan
UNION ALL
SELECT id FROM events_feb;
```

Whenever you already know two result sets cannot overlap (such as January logs and February logs) or you want to keep every occurrence, always prefer `UNION ALL` over `UNION`—it skips the expensive deduplication pass and streams rows directly.

## Conditional Logic with CASE WHEN {#case-when}

**CASE WHEN** brings `if / else if / else` branching directly into SQL expressions. SQL evaluates each `WHEN` condition from top to bottom. It returns the `THEN` value for the **first** match, and falls back to `ELSE` (or `NULL` if `ELSE` is omitted). Every `CASE` expression must close with `END`.

```sql
SELECT
    id,
    score,
    CASE
        WHEN score >= 90 THEN 'A'
        WHEN score >= 70 THEN 'B'
        ELSE 'C'
    END AS grade
FROM exams;
```

Because SQL stops at the first matching `WHEN`, order your thresholds carefully from most specific to most general. For instance, place `score >= 90` before `score >= 70`; otherwise a `95` would match `>= 70` first and receive `'B'`.

You can also use `CASE WHEN` inside `ORDER BY` to define custom sort priorities (such as putting `'urgent'` tickets before `'normal'` ones). Pair `CASE WHEN` with `SUM()` or `COUNT()` for conditional aggregation (pivoting) in a single table scan:

```sql
SELECT
    COUNT(CASE WHEN status = 'paid' THEN 1 END) AS paid_count,
    COUNT(CASE WHEN status = 'refunded' THEN 1 END) AS refunded_count
FROM orders;
```

Notice how `COUNT()` skips `NULL`s automatically when no `ELSE` branch is provided. That makes conditional counting concise and fast without scanning the table twice.

## Common mistakes

A common slip is expecting `UNION` to match columns by name. It matches them by position, so `SELECT name, city` stacked on `SELECT city, name` runs without error and mixes the two columns. List the columns in the same order in both queries.

## Key points

- A **Self-Join** aliases the same table twice (`e` and `m`) to compare rows within one table.
- `UNION` stacks rows vertically and deduplicates them; `UNION ALL` keeps all rows for speed.
- `CASE WHEN ... THEN ... ELSE ... END` evaluates branches top-to-bottom and stops at the first match.
