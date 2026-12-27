# Database Indexes and Transactions

**Covers:** Database Index, Transaction, COMMIT, ROLLBACK

Writing correct SQL is half the job; production SQL also has to be **fast** at scale and **safe** when concurrent writes collide or crash mid-flight. Indexes solve read performance, while Transactions guarantee all-or-nothing data integrity.

## Speeding Up Lookups with Database Indexes {#database-index}

Without an index, a query like `WHERE email = 'ada@example.com'` must perform a **full table scan**, reading every row from top to bottom. A **Database Index** (usually a sorted tree structure called a B-tree) stores sorted pointers to rows so the engine can locate matching records in a few steps instead of scanning millions of rows.

```sql
CREATE INDEX idx_users_email
ON users (email);
```

### When Indexes Help—and What They Cost

Indexes dramatically accelerate:
- `WHERE` equality and range filters (`=`, `>`, `BETWEEN`) on columns with many different values.
- `JOIN` foreign-key lookups (PostgreSQL indexes Primary Keys automatically, **not** Foreign Keys!).
- `ORDER BY` sorting when the index matches the sort order.

However, indexes are **not free**: every `INSERT`, `UPDATE`, and `DELETE` must update every index on that table, slowing down writes and consuming extra disk and memory. Also avoid wrapping an indexed column in a function inside `WHERE` (such as `WHERE LOWER(email) = 'ada@example.com'`), which prevents the database from using a standard index unless you create an expression index. Create indexes deliberately for your most frequent `WHERE` and `JOIN` columns rather than indexing every column blindly.

## Keeping Multi-Step Writes Atomic with Transactions {#transaction}

A **Transaction** groups multiple SQL statements into a single atomic unit of work: **either every statement succeeds (`COMMIT`), or every change is undone (`ROLLBACK`)**.

Most databases start one with `BEGIN`; SQL Server writes `BEGIN TRANSACTION`. Consider transferring \$100 from Alice to Bob:

```sql
BEGIN;

UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

COMMIT;
```

If the server crashes or a `CHECK` constraint fails on step 2, running `ROLLBACK` (or letting the connection abort) undoes step 1 so \$100 never vanishes into thin air.

## Understanding ACID Guarantees

Production relational databases design Transactions around four **ACID** properties:
- **Atomicity:** All steps commit together or roll back together—never half-applied.
- **Consistency:** Constraints (`PRIMARY KEY`, `FOREIGN KEY`, `CHECK`) remain valid before and after the transaction.
- **Isolation:** Concurrent transactions do not corrupt each other's intermediate states while reading or writing simultaneously.
- **Durability:** Once `COMMIT` returns success, the changes are written to permanent storage and survive power loss or crashes.

Keep Transactions as short as possible in production web apps. Holding a Transaction open while waiting on slow external API calls locks rows longer than needed and can cause deadlocks, where two Transactions each wait for the other.

## Common mistakes

To check whether a query really uses an index, ask the database for its plan. PostgreSQL and MySQL accept `EXPLAIN` before a query, and SQLite uses `EXPLAIN QUERY PLAN`. A plan that still scans the whole table can mean the filter wraps the column in a function, or the table is so small that scanning is cheaper.

## Key points

- A **Database Index** speeds up `WHERE`, `JOIN`, and `ORDER BY` reads, at the cost of slower writes (`INSERT`/`UPDATE`/`DELETE`).
- A **Transaction** wraps multi-step writes in `BEGIN ... COMMIT` (save all) or `ROLLBACK` (undo all) for atomic safety.
- **ACID** (Atomicity, Consistency, Isolation, Durability) keeps concurrent database writes reliable.
