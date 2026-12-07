# Multi-Table JOINs and Unmatched Rows

**Covers:** INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL OUTER JOIN, Anti-Join

Because relational databases split data across separate tables (`users`, `orders`, `products`), answering real questions means stitching tables back together along their Primary and Foreign Keys. Picking the wrong join type silently drops records—or floods your output with unexpected `NULL`s.

## Matching Pairs with INNER JOIN {#inner-join}

An **INNER JOIN** keeps only rows where the join key exists in **both** the left and right tables. Unmatched rows from either side are excluded.

```sql
SELECT o.id, u.name, o.amount
FROM orders o
INNER JOIN users u ON o.user_id = u.id;
```

Suppose `users` has IDs `(1, 2)` and `orders` only contains an order for user `1`. An `INNER JOIN` returns rows only for user `1`; user `2` disappears completely. If user `1` placed 3 orders, user `1` appears 3 times—one row per matched pair (a one-to-many match). Always double-check join keys when row counts suddenly multiply: if the join column repeats on **both** sides (for example, 3 rows on the left matching 4 rows on the right), SQL multiplies them into 12 paired rows.

## Preserving the Left Table with LEFT JOIN {#left-join}

A **LEFT JOIN** keeps **every row** from the left table, plus matching rows from the right table. When a left row has no match on the right, SQL fills all right-table columns with `NULL`.

```sql
SELECT u.name, o.id AS order_id
FROM users u
LEFT JOIN orders o ON u.id = o.user_id;
```

**Watch out for `WHERE` after `LEFT JOIN`:** Filtering a right-table column in `WHERE` (such as `WHERE o.status = 'paid'`) turns your `LEFT JOIN` back into an `INNER JOIN`, because unmatched rows have `o.status = NULL` and fail the `WHERE` check! If you want every user plus only their *paid* orders, put `AND o.status = 'paid'` inside the `ON` clause instead of `WHERE`.

## Preserving the Right Table with RIGHT JOIN {#right-join}

A **RIGHT JOIN** is the mirror image of `LEFT JOIN`: it keeps **every row** from the right table and fills missing left-table columns with `NULL`.

```sql
-- Given L=(1,2) and R=(2,3), returns keys 2 and 3
SELECT l.id, r.id
FROM left_tbl l
RIGHT JOIN right_tbl r ON l.id = r.id;
```

In practice, most engineering teams avoid `RIGHT JOIN` and rewrite it as a `LEFT JOIN` with the tables swapped. Keeping all joins as `INNER` or `LEFT` makes long multi-join queries read consistently from top to bottom as "start with the primary entity, then optionally attach extra tables."

## Keeping Everything with FULL OUTER JOIN {#full-outer-join}

A **FULL OUTER JOIN** keeps **all rows from both tables**, matching pairs where keys align and placing `NULL` on whichever side lacks a match.

```sql
-- Given L=(1,2) and R=(2,3), returns keys 1, 2, and 3
SELECT l.id AS left_id, r.id AS right_id
FROM left_tbl l
FULL OUTER JOIN right_tbl r ON l.id = r.id;
```

MySQL has no `FULL OUTER JOIN`; there you stack the results of a `LEFT JOIN` and a `RIGHT JOIN` instead.

`FULL OUTER JOIN` is especially useful for data reconciliation—comparing yesterday's snapshot against today's to spot both added and removed IDs in one pass.

## Finding Missing Matches with Anti-Join {#anti-join}

An **Anti-Join** finds rows in the left table that have **zero matches** in the right table—for example, users who never placed an order, or products never sold. You build it with `LEFT JOIN` plus `WHERE right.key IS NULL`:

```sql
SELECT u.id, u.email
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE o.id IS NULL;
```

Because `o.id` is `NULL` only when no matching order exists, `WHERE o.id IS NULL` isolates unmatched users cleanly.

### Join Summary

| Join Type | Keeps Left Unmatched? | Keeps Right Unmatched? |
| --- | --- | --- |
| `INNER JOIN` | No | No |
| `LEFT JOIN` | Yes | No |
| `RIGHT JOIN` | No | Yes |
| `FULL OUTER JOIN` | Yes | Yes |
| `Anti-Join` | Only unmatched left | No |

## Key points

- `INNER JOIN` keeps only matched pairs; `LEFT JOIN` keeps all left rows and pads missing right columns with `NULL`.
- `RIGHT JOIN` keeps all right rows; `FULL OUTER JOIN` keeps all rows from both tables.
- Use an **Anti-Join** (`LEFT JOIN ... WHERE right.id IS NULL`) to find left rows with zero matches.
