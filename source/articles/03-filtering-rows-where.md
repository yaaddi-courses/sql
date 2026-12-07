# Filtering Rows and Handling NULLs

**Covers:** WHERE clause, AND operator, OR operator, IN operator, BETWEEN operator, LIKE operator, IS NULL, COALESCE()

Real tables contain millions of rows, yet most questions only care about a slice—active customers in Canada, orders above \$50, or shipments still waiting to leave the warehouse. SQL's `WHERE` clause and NULL-handling tools let you express those filters accurately without pulling unwanted data over the network.

## Filtering with WHERE {#where-clause}

The **WHERE clause** evaluates a condition for each individual row and keeps only rows where the condition is `TRUE`. Rows evaluating to `FALSE` or `NULL` (unknown) are excluded.

```sql
SELECT id, amount
FROM orders
WHERE status = 'paid' AND amount >= 50;
```

Write text values in single quotes (`'paid'`). In standard SQL and PostgreSQL, double quotes name things such as columns instead. MySQL accepts double quotes for text by default, but single quotes work everywhere. Numeric literals (`50`, `3.14`) are never quoted.

## Combining Conditions with AND {#and-operator}

The **AND operator** requires **both** conditions to be true for a row to pass. If either side is `FALSE` (or `NULL`), the row is filtered out.

```sql
WHERE age >= 18 AND active = TRUE
```

## Allowing Alternatives with OR {#or-operator}

The **OR operator** passes a row when **at least one** condition is true.

```sql
WHERE role = 'admin' OR role = 'moderator'
```

**Operator precedence trap:** `AND` binds tighter than `OR`, just like multiplication binds tighter than addition. Without parentheses, `country = 'US' AND role = 'admin' OR role = 'mod'` matches moderators in **any** country! Always wrap `OR` branches in parentheses when mixing with `AND`:

```sql
-- Safe and unambiguous
WHERE country = 'US' AND (role = 'admin' OR role = 'mod')
```

## Matching Lists with IN {#in-operator}

The **IN operator** is a clean shorthand for multiple `OR` equality checks against a list of values.

```sql
WHERE country IN ('CA', 'US', 'UK')
```

Watch out for `NOT IN` when the list can contain `NULL`: in SQL three-valued logic, `x NOT IN ('a', NULL)` expands to `x != 'a' AND x != NULL`, which evaluates to `UNKNOWN` and returns **zero rows**! Filter out `NULL`s first whenever using `NOT IN`.

## Checking Ranges with BETWEEN {#between-operator}

The **BETWEEN operator** checks whether a value falls within an **inclusive** range from low bound to high bound (`low <= val AND val <= high`).

```sql
-- Keeps prices 10, 25, and 50 (excludes 5 and 60)
WHERE price BETWEEN 10 AND 50
```

Be careful with `TIMESTAMP` columns: `created_at BETWEEN '2026-01-01' AND '2026-01-31'` treats `'2026-01-31'` as midnight (`00:00:00`), missing orders placed later that afternoon. For timestamps, `created_at >= '2026-01-01' AND created_at < '2026-02-01'` is safer.

## Pattern Matching with LIKE {#like-operator}

The **LIKE operator** matches text patterns using two wildcards:
- `%` matches zero or more characters (`'%@gmail.com'` matches `'ada@gmail.com'`).
- `_` matches **exactly one** character (`'A_1'` matches `'A91'` but not `'A991'`).

```sql
WHERE email LIKE '%@gmail.com'
```

Standard `LIKE` is case-sensitive in PostgreSQL (which also offers `ILIKE` for case-insensitive matching) and case-insensitive by default in MySQL and SQLite.

## Testing Missing Data with IS NULL {#is-null}

In SQL, `NULL` means "missing or unknown"—not zero and not an empty string. Comparing anything to `NULL` with `=` or `!=` yields `UNKNOWN`, never `TRUE`. Always use **IS NULL** or `IS NOT NULL`.

```sql
-- Correct
WHERE shipped_at IS NULL

-- Wrong: always returns 0 rows
WHERE shipped_at = NULL
```

## Providing Fallbacks with COALESCE() {#coalesce}

**COALESCE()** accepts two or more arguments and returns the **first non-NULL** value from left to right.

```sql
SELECT COALESCE(nickname, full_name, 'Guest') AS display_name
FROM users;
```

If `nickname` is `NULL` and `full_name` is `'Ada'`, `COALESCE()` returns `'Ada'`. If all arguments are `NULL`, it returns `NULL`. It is also essential for arithmetic: in SQL, `100 - NULL` equals `NULL`, so wrap nullable numbers with `COALESCE(discount, 0)`.

## Key points

- Use parentheses whenever mixing `AND` and `OR` because `AND` has higher precedence.
- `BETWEEN` is inclusive on both ends; `LIKE` uses `%` (any length) and `_` (single character).
- Test missing values with `IS NULL` (never `= NULL`) and supply defaults with `COALESCE()`.
