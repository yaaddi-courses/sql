# Window Functions and Ranking

**Covers:** Window function, OVER(), PARTITION BY, ROW_NUMBER(), RANK(), DENSE_RANK()

`GROUP BY` collapses many rows into one summary row per group, which loses individual row details. Whenever you want to show **each row alongside** a group total, a running sum, or a rank within its category, you need a **Window function**.

## Computing Across Rows with Window Functions {#window-function}

A **Window function** performs a calculation across a set of related rows defined by an `OVER (...)` clause, **without collapsing** the original rows. If the input table has 5 rows, `SELECT id, SUM(amt) OVER () FROM t` still returns all 5 rows.

```sql
-- Each order shows its own amount AND the grand total across all orders
SELECT
    id,
    amount,
    SUM(amount) OVER () AS grand_total
FROM orders;
```

Because window functions run **after** `WHERE`, `GROUP BY`, and `HAVING` (right alongside `SELECT`), you cannot filter on a window function directly in `WHERE`. Instead, compute the window function inside a CTE and filter in the outer `SELECT`.

## Splitting Windows with PARTITION BY {#partition-by}

Inside `OVER (...)`, **PARTITION BY** splits rows into independent groups—just like `GROUP BY`, except every row stays in the output.

```sql
-- Rows = (NY, 10), (NY, 20), (CA, 5)
-- Both NY rows show city_total = 30; CA shows 5
SELECT
    city,
    amount,
    SUM(amount) OVER (PARTITION BY city) AS city_total
FROM orders;
```

You can combine `PARTITION BY` and `ORDER BY` inside `OVER (...)`: `PARTITION BY` defines the group boundary (for example, resetting ranks to `1` for each department), and `ORDER BY` defines the row sequence within each partition.

## Comparing Ranking Functions: Ties Matter

SQL provides three ranking window functions that behave identically when values are unique, but differ sharply when **ties** occur. Consider scores `(100, 100, 90)`:

### Unique Sequential Numbers: ROW_NUMBER() {#row-number}

**ROW_NUMBER()** assigns a strictly unique integer (`1, 2, 3...`) to every row in the partition, even when values tie.

```sql
-- Scores (100, 100, 90) -> 1, 2, 3
ROW_NUMBER() OVER (ORDER BY score DESC)
```

`ROW_NUMBER()` is the standard pattern for **deduplicating** rows or picking the single latest record per user:

```sql
WITH ranked AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC) AS rn
    FROM logins
)
SELECT * FROM ranked WHERE rn = 1;
```

### Gaps After Ties: RANK() {#rank}

**RANK()** gives tied rows the **same** rank and **skips** the next number(s) (Olympic-style ranking: two gold medals means no silver).

```sql
-- Scores (100, 100, 90) -> 1, 1, 3
RANK() OVER (ORDER BY score DESC)
```

### No Gaps After Ties: DENSE_RANK() {#dense-rank}

**DENSE_RANK()** gives tied rows the **same** rank with **no gaps** afterward.

```sql
-- Scores (100, 100, 90) -> 1, 1, 2
DENSE_RANK() OVER (ORDER BY score DESC)
```

Use `DENSE_RANK()` whenever a prompt asks for the **"Nth highest distinct value"** (such as the 2nd highest salary even when two employees tie for 1st).

### Ranking Comparison on (100, 100, 90)

| Function | Ranks Assigned | Handles Ties By |
| --- | --- | --- |
| `ROW_NUMBER()` | `1, 2, 3` | Breaking ties arbitrarily |
| `RANK()` | `1, 1, 3` | Same rank, leaves gap |
| `DENSE_RANK()` | `1, 1, 2` | Same rank, no gap |

When using `ROW_NUMBER()` for deduplication, always include a deterministic tie-breaker in `ORDER BY` (such as `ORDER BY created_at DESC, id DESC`). Without a unique tie-breaker, two rows created in the exact same millisecond could swap ranks between runs.

## Common mistakes

To keep only the top row of each group, rank inside a CTE and filter outside it. Writing `WHERE ROW_NUMBER() OVER (...) = 1` fails, because `WHERE` runs before window functions are calculated. Pick the function by the question: one row per group needs `ROW_NUMBER()`, while every tied leader needs `RANK()` or `DENSE_RANK()`.

## Key points

- A **Window function** (`OVER (...)`) computes across related rows while keeping every input row intact.
- `PARTITION BY` splits `OVER (...)` into independent groups without collapsing rows.
- On ties `(100, 100, 90)`: `ROW_NUMBER()` gives `1,2,3`, `RANK()` gives `1,1,3`, and `DENSE_RANK()` gives `1,1,2`.
