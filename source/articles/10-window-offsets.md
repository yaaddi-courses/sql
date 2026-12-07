# Window Offsets and Running Totals

**Covers:** LAG(), LEAD()

Time-series and behavioral analytics constantly compare today against yesterday, this month's revenue against last month's, or one user event against the next. Before window functions existed, engineers had to write fragile Self-Joins on row numbers or dates. Today, `LAG()`, `LEAD()`, and ordered `SUM() OVER` solve these problems in a single readable pass.

## Reading Previous Rows with LAG() {#lag}

**LAG()** accesses a column value from a **previous** row in the same window partition without needing a Self-Join. Its full signature is `LAG(column, offset, default_value) OVER (...)`:

- `column`: the value to read from the earlier row.
- `offset`: how many rows back to look (defaults to `1`).
- `default_value`: what to return when no previous row exists, such as the very first row in a partition (defaults to `NULL`).

```sql
-- month is a date, so it sorts by time: Jan 10, Feb 25, Mar 40
SELECT
    month,
    sales,
    LAG(sales, 1, 0) OVER (ORDER BY month) AS prev_sales,
    sales - LAG(sales, 1) OVER (ORDER BY month) AS mom_change
FROM monthly_sales;
```

For `Feb` (`25`), `LAG(sales, 1)` returns `10`, so `mom_change` is `15`. For `Jan`, `LAG(sales, 1, 0)` returns `0` instead of `NULL`. When tracking metrics per customer or product, always add `PARTITION BY customer_id` before `ORDER BY` so one customer's history never leaks into the next customer's first row!

## Reading Following Rows with LEAD() {#lead}

**LEAD()** is the forward-looking counterpart to `LAG()`: it reads a value from a **following** row in the partition, taking the same `(column, offset, default_value)` arguments.

```sql
-- month is a date, so it sorts by time: Jan 10, Feb 25, Mar 40
-- For Feb (25), LEAD(sales, 1) returns 40
SELECT
    month,
    sales,
    LEAD(sales, 1) OVER (ORDER BY month) AS next_sales
FROM monthly_sales;
```

`LEAD()` is especially useful for **sessionization and duration** queries—for example, computing how long a user spent on each page by taking `LEAD(viewed_at) OVER (PARTITION BY user_id ORDER BY viewed_at) - viewed_at`. On each user's final page view, `LEAD()` returns `NULL` because there is no next event.

## Running Totals with Ordered Aggregates

Adding `ORDER BY` inside `SUM(...) OVER (...)` turns a partition total into a **cumulative running total** from the start of the partition up to the current row:

```sql
SELECT
    day,
    amount,
    SUM(amount) OVER (ORDER BY day) AS running_total
FROM daily_revenue;
```

**Subtle gotcha:** If two rows share the exact same `day` value, standard SQL's default frame (`RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`) adds **both** tied rows together on each of them. If you want strict row-by-row accumulation even on duplicate timestamps, add `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` or include a unique `id` tie-breaker in `ORDER BY day, id`.

You can also build moving metrics—such as a 7-day rolling average—by changing the frame to `AVG(amount) OVER (ORDER BY day ROWS BETWEEN 6 PRECEDING AND CURRENT ROW)`. That frame looks back at the 6 preceding rows plus the current row, updating smoothly as the window slides down the table.

## Common mistakes

`LAG()` counts rows, not calendar time. If February has no sales row, the row before March is January, and the difference spans two months without any warning. When gaps are possible, first build a list with one row per month, join the sales to it, and fill missing totals with `COALESCE(sales, 0)`.

## Key points

- `LAG(col, offset, default)` reads a **previous** row in the partition; `LEAD(col, offset, default)` reads a **following** row.
- Always include `PARTITION BY` when comparing rows per entity (such as per user or store).
- `SUM(col) OVER (ORDER BY ...)` computes a running total across ordered rows.
