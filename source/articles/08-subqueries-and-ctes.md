# Subqueries and Common Table Expressions (CTEs)

**Covers:** Subquery, CTE, CTEs, Recursive CTE

Complex business questions rarely fit in a single flat `SELECT`. You often need to compute an intermediate number (like the average order value), aggregate by user first, or walk a tree of parent-child categories. Subqueries and CTEs are SQL's tools for composing multi-step logic without creating temporary tables on disk.

## Nesting Queries with a Subquery {#subquery}

A **Subquery** is a `SELECT` statement nested inside another query—commonly inside `WHERE`, `FROM`, or `SELECT`.

```sql
-- Scalar subquery: keep products priced above the catalog average
SELECT name, price
FROM products
WHERE price > (SELECT AVG(price) FROM products);
```

Subqueries come in three common shapes:
- **Scalar subquery:** Returns one single value (one row, one column), safe for `=` or `>` comparisons.
- **List subquery:** Returns one column with multiple rows, used with `IN`.
- **Derived table:** Nested inside `FROM (...) AS sub` to pre-aggregate data before joining.

Subqueries work well for quick one-off filters. However, nesting three or four derived tables inside `FROM` quickly becomes hard to read and debug because the reader has to parse from the inside out.

## Naming Modular Steps with a CTE {#cte}

A **CTE** (Common Table Expression) uses `WITH` at the top of a query to name temporary result sets, letting you read multi-step transformations sequentially from top to bottom.

```sql
WITH user_totals AS (
    SELECT user_id, SUM(amount) AS total_spent
    FROM orders
    WHERE status = 'paid'
    GROUP BY user_id
),
high_value AS (
    SELECT user_id, total_spent
    FROM user_totals
    WHERE total_spent >= 500
)
SELECT u.name, h.total_spent
FROM high_value h
JOIN users u ON h.user_id = u.id;
```

You can chain multiple CTEs separated by commas, and later CTEs (`high_value`) can reference earlier ones (`user_totals`). Unlike a nested subquery, a CTE can also be referenced multiple times in the main query, eliminating duplicated SQL blocks.

## Traversing Hierarchies with Recursive CTE {#recursive-cte}

A **Recursive CTE** (`WITH RECURSIVE`) references itself using `UNION ALL` to walk hierarchical or graph data of unknown depth—such as org charts, nested comment threads, or category trees.

SQL Server writes the same query with plain `WITH`, without the word `RECURSIVE`. Every Recursive CTE has two parts:
1. **Anchor member:** The starting rows (for example, the CEO where `mgr_id IS NULL`).
2. **Recursive member:** A query joining the CTE itself to find the next level, stopping automatically when zero new rows match.

```sql
WITH RECURSIVE org_tree AS (
    -- Anchor: top-level manager
    SELECT id, name, mgr_id, 1 AS level
    FROM employees
    WHERE mgr_id IS NULL

    UNION ALL

    -- Recursive step: direct reports
    SELECT e.id, e.name, e.mgr_id, t.level + 1
    FROM employees e
    JOIN org_tree t ON e.mgr_id = t.id
)
SELECT * FROM org_tree;
```

Always ensure your recursive step advances toward a termination condition (and guard against cycles in dirty data) so the query does not loop until hitting the database engine's maximum recursion limit.

## Choosing Between Subqueries and CTEs

Use a quick **Subquery** in `WHERE` when you only need a single threshold value, such as comparing prices against `AVG(price)`. Switch to a **CTE** whenever your query has two or more logical stages, when you need to reuse the same intermediate result twice, or when a teammate will read and maintain your SQL later. Most modern SQL optimizers inline simple CTEs automatically, giving you clean readability without extra runtime cost.

## Common mistakes

A subquery used with `=` must give back one value. If it returns several rows, PostgreSQL, MySQL and SQL Server stop with an error, while SQLite silently uses the first row. When a list is possible, use `IN` instead. To check one step of a CTE, point the final `SELECT` at that step and read its rows.

## Key points

- A **Subquery** nests inside `WHERE`, `FROM`, or `SELECT` for single-step lookups or filters.
- A **CTE** (`WITH name AS (...)`) breaks multi-step logic into named, top-to-bottom blocks.
- A **Recursive CTE** (`WITH RECURSIVE`) pairs an anchor query with a self-referencing step via `UNION ALL` to walk trees.
