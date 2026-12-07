# Grouping Rows and SQL Execution Order

**Covers:** GROUP BY, HAVING clause, Execution order

Once you know how to summarize an entire table, the next step is summarizing **per category**—revenue per city, orders per customer, or errors per service. That requires `GROUP BY`, `HAVING`, and a clear mental model of SQL's logical execution order so you know where filters and aliases belong.

## Collapsing Rows by Key with GROUP BY {#group-by}

The **GROUP BY** clause splits rows into buckets sharing the same key values and runs aggregate functions (`COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`) independently inside each bucket.

```sql
SELECT city, COUNT(*) AS user_count, SUM(spend) AS total_spend
FROM users
GROUP BY city;
```

Suppose `orders` has `(NY, 10)`, `(NY, 20)`, and `(CA, 5)`. Grouping by `city` collapses the two `NY` rows into one `NY` summary row (`30`) and keeps `CA` as `5`. Every column in your `SELECT` list that is **not** wrapped inside an aggregate function must appear in `GROUP BY`. You can also group by multiple columns—for example `GROUP BY country, city`—to produce one summary row per unique `(country, city)` pair. Note that `GROUP BY` treats all `NULL` values in the grouping column as belonging to one shared `NULL` group.

## Filtering Groups with HAVING {#having-clause}

The **HAVING clause** filters summary groups **after** `GROUP BY` and aggregate calculations finish. The golden rule is simple: use `WHERE` to filter individual rows before grouping, and `HAVING` to filter aggregated groups after grouping.

```sql
SELECT city, COUNT(*) AS order_count
FROM orders
WHERE status = 'paid'        -- 1. Filter individual rows first
GROUP BY city                -- 2. Group remaining rows by city
HAVING COUNT(*) >= 10;       -- 3. Keep only cities with 10+ paid orders
```

Putting `COUNT(*) >= 10` inside `WHERE` fails because individual rows do not have a group count yet. Conversely, putting `status = 'paid'` inside `WHERE` rather than `HAVING` is both required (when `status` is not grouped) and much faster, because SQL discards unpaid rows before doing any grouping work.

## SQL Logical Execution Order {#execution-order}

Although you write `SELECT` at the top of a query, SQL evaluates clauses in a strict **Execution order**:

1. **`FROM` (and joins):** Identify and combine source tables.
2. **`WHERE`:** Filter individual rows.
3. **`GROUP BY`:** Collapse matching rows into groups.
4. **`HAVING`:** Filter groups based on aggregate results.
5. **`SELECT`:** Compute output expressions and assign `AS` aliases.
6. **`DISTINCT`:** Remove duplicate output rows.
7. **`ORDER BY`:** Sort the resulting rows.
8. **`LIMIT`:** Cap how many rows return.

### Why Execution Order Explains Common Errors

- **Why `WHERE` cannot use a `SELECT` alias:** `WHERE` (step 2) runs before `SELECT` (step 5), so `SELECT price * qty AS total ... WHERE total > 100` fails with "column `total` does not exist." Repeat the expression `price * qty > 100` in `WHERE`.
- **Why `ORDER BY` *can* use a `SELECT` alias:** `ORDER BY` (step 7) runs after `SELECT` (step 5), so `ORDER BY total DESC` works across SQL engines.
- **Why `LIMIT` runs last:** Sorting (`ORDER BY`) happens before `LIMIT`, guaranteeing that `ORDER BY score DESC LIMIT 5` finds the true top 5 across the whole result rather than slicing 5 random rows first.

## Key points

- `GROUP BY` collapses rows sharing the same key values; non-aggregated `SELECT` columns must appear in `GROUP BY`.
- `WHERE` filters individual rows before grouping; `HAVING` filters groups after `GROUP BY`.
- SQL's **Execution order** (`FROM -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> LIMIT`) explains why `WHERE` cannot reference `SELECT` aliases.
