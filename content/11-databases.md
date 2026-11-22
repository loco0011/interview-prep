---
id: databases
title: Databases
short: Databases
color: #b7791f
blurb: MySQL, PostgreSQL, MongoDB and Redis: indexes, joins, transactions and isolation, normalization, SQL vs NoSQL, and the query-writing questions asked in coding rounds.
---

## Cheatsheet
- **ACID**: Atomicity, Consistency, Isolation, Durability.
- Indexes are usually **B-trees**; composite index follows the **leftmost prefix** rule.
- Index columns used in `WHERE`, `JOIN`, `ORDER BY`; too many indexes slow down writes.
- `INNER JOIN` = matching rows only; `LEFT JOIN` = all left rows + matches (or NULL).
- `WHERE` filters rows **before** grouping; `HAVING` filters **after** `GROUP BY`.
- Isolation levels: Read Uncommitted → Read Committed → **Repeatable Read (MySQL default)** → Serializable.
- SQL for relations and transactions (orders, payments); NoSQL for flexible schemas and huge scale.
- Redis: cache, sessions, rate limits, queues, locks, leaderboards; data lives **in memory**.

## SQL Fundamentals

### What is an index and how does it work? {basic, hot}
An index is a separate data structure (usually a **B+ tree**) that keeps column values sorted with pointers to rows, so the DB can **find rows without scanning the whole table**, like a book index.

- Speeds up `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`.
- Costs disk space and **slows down INSERT/UPDATE/DELETE** (each index must be updated).
- **Clustered index** (InnoDB primary key): the table rows are stored in PK order. **Secondary indexes** store the PK to find the row.
- **Covering index**: contains all columns the query needs, so the table isn't touched.

### Composite indexes and the leftmost prefix rule {mid, hot}
An index on `(user_id, status, created_at)` can be used for:
- `WHERE user_id = ?`
- `WHERE user_id = ? AND status = ?`
- `WHERE user_id = ? AND status = ? ORDER BY created_at`

But **not** efficiently for `WHERE status = ?` alone, because `user_id` (the leftmost column) is missing.

==Order columns: equality filters first, then range filters / sort column.==

### Types of joins {basic, hot}
| Join | Returns |
|---|---|
| `INNER JOIN` | Rows with a match in both tables |
| `LEFT JOIN` | All rows from left + matches from right (NULL if none) |
| `RIGHT JOIN` | All rows from right + matches from left |
| `FULL OUTER JOIN` | All rows from both (not in MySQL; use UNION) |
| `CROSS JOIN` | Every combination |
| Self join | A table joined to itself (employee → manager) |

```sql
-- Users who never placed an order
SELECT u.* FROM users u LEFT JOIN orders o ON o.user_id = u.id WHERE o.id IS NULL;
```

### `WHERE` vs `HAVING`, `GROUP BY` {basic}
`WHERE` filters rows **before** grouping; `HAVING` filters **groups** after aggregation.

```sql
SELECT user_id, COUNT(*) AS orders, SUM(amount) AS total
FROM orders
WHERE status = 'paid'
GROUP BY user_id
HAVING SUM(amount) > 10000
ORDER BY total DESC;
```

### Classic SQL questions: second-highest salary, duplicates, top N per group {mid, hot}
```sql
-- Second highest salary
SELECT MAX(salary) FROM employees WHERE salary < (SELECT MAX(salary) FROM employees);
-- or with window functions (handles ties)
SELECT salary FROM (
  SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS r FROM employees
) t WHERE r = 2 LIMIT 1;

-- Find duplicate emails
SELECT email, COUNT(*) FROM users GROUP BY email HAVING COUNT(*) > 1;

-- Top 3 earners in each department
SELECT * FROM (
  SELECT e.*, ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS rn FROM employees e
) t WHERE rn <= 3;
```

> [!tip] Know `ROW_NUMBER` vs `RANK` vs `DENSE_RANK`: with ties (100, 100, 90) they give 1,2,3 / 1,1,3 / 1,1,2.

### What is normalization? When do you denormalize? {mid}
Normalization organises tables to **remove duplicate data** and update anomalies.
- **1NF**: atomic values, no repeating groups.
- **2NF**: no partial dependency on part of a composite key.
- **3NF**: no transitive dependency (non-key column depending on another non-key column).

**Denormalize** for read performance: store `order_total` or `comments_count`, summary/reporting tables, copying product name into `order_items` (also needed historically: the product price at time of order).

## Transactions

### What does ACID mean? {basic, hot}
- **Atomicity**: all statements in a transaction succeed or none do.
- **Consistency**: the DB moves from one valid state to another (constraints hold).
- **Isolation**: concurrent transactions don't see each other's partial work.
- **Durability**: once committed, data survives crashes (written to the log).

Example: transfer money: debit A and credit B must both happen or neither.

### Explain isolation levels and read anomalies. {senior, hot}
| Level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| Read Uncommitted | Possible | Possible | Possible |
| Read Committed (Postgres default) | No | Possible | Possible |
| Repeatable Read (MySQL default) | No | No | Possible* |
| Serializable | No | No | No |

- **Dirty read**: reading uncommitted data from another transaction.
- **Non-repeatable read**: same row read twice gives different values.
- **Phantom read**: same query returns new rows.

*InnoDB prevents most phantoms with next-key (gap) locks. Higher isolation = more locking and less concurrency.

### What is a deadlock and how do you handle it? {senior}
Two transactions each hold a lock the other needs, so both wait forever. The DB detects it and **kills one** (MySQL error 1213).

- **Retry** the failed transaction (Laravel `DB::transaction($fn, 3)`).
- Always lock rows in the **same order** (e.g. by ascending ID).
- Keep transactions **short**; don't call external APIs inside them.
- Proper indexes so updates lock fewer rows.

## NoSQL & Redis

### SQL vs NoSQL: when to use which? {mid, hot}
| | SQL (MySQL, Postgres) | NoSQL (MongoDB, DynamoDB) |
|---|---|---|
| Schema | Fixed, enforced | Flexible documents |
| Relations | Joins, foreign keys | Embed or reference; joins are limited |
| Transactions | Strong ACID | Supported, but designed around single documents |
| Scaling | Vertical + read replicas, sharding is harder | Built for horizontal sharding |
| Best for | Orders, payments, inventory, reporting | Catalogues with varied attributes, logs, events, content, high-scale key lookups |

> [!say] "For payments and orders I want relational integrity and transactions, so SQL. For flexible product attributes or activity feeds, a document store can fit. Many systems use both."

### MongoDB: embedding vs referencing; what is the aggregation pipeline? {mid}
- **Embed** data that is read together and bounded in size (order with its line items, user with addresses).
- **Reference** data that is large, unbounded or shared (user's millions of logs, products used by many orders).
- Document limit is 16 MB.

The **aggregation pipeline** processes documents in stages: `$match → $group → $sort → $project → $lookup` (join).

```js
db.orders.aggregate([
  { $match: { status: 'paid' } },
  { $group: { _id: '$userId', total: { $sum: '$amount' } } },
  { $sort: { total: -1 } },
  { $limit: 10 },
]);
```

### What do you use Redis for? {mid, hot}
- **Cache** (query results, rendered fragments) with TTL.
- **Sessions** shared across servers.
- **Rate limiting** with `INCR` + `EXPIRE`.
- **Queues** (BullMQ, Laravel Horizon).
- **Distributed locks** (`SET key val NX PX 30000`).
- **Leaderboards** with sorted sets, counters, pub/sub for real-time.

Persistence: **RDB** snapshots and/or **AOF** log. Eviction policies like `allkeys-lru` when memory is full.

### Replication vs sharding {senior}
- **Replication**: copies of the same data on several servers. A primary takes writes; **read replicas** take reads. Improves read scaling and availability. Watch **replication lag**: read-your-own-writes may need the primary.
- **Sharding / partitioning**: split data across servers by a **shard key** (user_id, region). Scales writes and storage, but cross-shard queries and transactions get hard. Pick a key that spreads load evenly.


## Practical SQL

Use this employee fixture for the questions below. The ranking queries use MySQL 8 and PostgreSQL-compatible syntax.

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    department_id INT NOT NULL,
    salary INT
);

INSERT INTO employees (id, department_id, salary) VALUES
    (1, 10, 120000), (2, 10, 120000), (3, 10, 90000),
    (4, 20, 90000), (5, 20, 80000), (6, 20, 80000),
    (7, 20, NULL), (8, 30, NULL);
```

### Find the highest-paid employees, including ties {basic, hot}
Return IDs 1 and 2 from the fixture. Ignore unknown salaries. Return zero rows if every salary is NULL.

**Brute force — compare each employee with all employees who earn more.** The join may generate a large intermediate result when many employees have different salaries.

```sql
SELECT e.id, e.salary
FROM employees AS e
LEFT JOIN employees AS higher ON higher.salary > e.salary
WHERE e.salary IS NOT NULL AND higher.id IS NULL
ORDER BY e.id;
```

**Optimized — find the maximum once, then match employees.** An index on `salary` can help locate the maximum and its matching rows.

```sql
SELECT id, salary
FROM employees
WHERE salary = (SELECT MAX(salary) FROM employees)
ORDER BY id;
```

**Without aggregate or window functions — use NOT EXISTS.** The database can stop looking once it finds a higher salary.

```sql
SELECT e.id, e.salary
FROM employees AS e
WHERE e.salary IS NOT NULL
  AND NOT EXISTS (
      SELECT 1
      FROM employees AS higher
      WHERE higher.salary > e.salary
  )
ORDER BY e.id;
```

### Find the second- and third-highest distinct salaries {mid, hot}
The fixture's first three distinct salaries are 120000, 90000 and 80000. Rank 2 should return 90000 and rank 3 should return 80000. Each salary should appear once. If a rank is unavailable, return zero rows for that rank.

**Brute force — count the distinct salaries above each candidate.** A salary with exactly one higher distinct salary has rank 2. Use `= 2` for rank 3. Repeated correlated counts can be expensive.

```sql
SELECT DISTINCT e.salary
FROM employees AS e
WHERE e.salary IS NOT NULL
  AND (
      SELECT COUNT(DISTINCT higher.salary)
      FROM employees AS higher
      WHERE higher.salary > e.salary
  ) = 1;
```

**Optimized — deduplicate once and rank the salary values.** `DENSE_RANK()` assigns consecutive ranks. This query returns both requested ranks.

```sql
WITH distinct_salaries AS (
    SELECT DISTINCT salary
    FROM employees
    WHERE salary IS NOT NULL
), ranked AS (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS salary_rank
    FROM distinct_salaries
)
SELECT salary_rank, salary
FROM ranked
WHERE salary_rank IN (2, 3)
ORDER BY salary_rank;
```

**Without window functions — sort distinct salaries and skip the higher ones.** Use `OFFSET 1` for second highest and `OFFSET 2` for third highest.

```sql
SELECT DISTINCT salary
FROM employees
WHERE salary IS NOT NULL
ORDER BY salary DESC
LIMIT 1 OFFSET 2;
```

> [!tip] On the original employee rows, order the window by salary alone to preserve ties. For 120000, 120000, 90000, the ranks are 1, 1, 2 with DENSE_RANK and 1, 1, 3 with RANK. ROW_NUMBER gives a unique number to each employee. Use employee ID in the final ORDER BY for deterministic display without breaking salary ties.

### Find everyone in the top two salary bands per department {mid, hot}
Include every tie and ignore NULL salaries. With the fixture, department 10 returns IDs 1, 2, and 3, and department 20 returns IDs 4, 5, and 6. Department 30 has no known salary and returns no rows.

**Brute force — count distinct higher salaries for each employee in their own department.** An index on `(department_id, salary)` can help the correlated range lookup.

```sql
SELECT e.department_id, e.id, e.salary
FROM employees AS e
WHERE e.salary IS NOT NULL
  AND (
      SELECT COUNT(DISTINCT higher.salary)
      FROM employees AS higher
      WHERE higher.department_id = e.department_id
        AND higher.salary > e.salary
  ) < 2
ORDER BY e.department_id, e.salary DESC, e.id;
```

**Optimized — rank each department in one window query.** `PARTITION BY` restarts the rank for every department.

```sql
WITH ranked AS (
    SELECT department_id, id, salary,
           DENSE_RANK() OVER (
               PARTITION BY department_id ORDER BY salary DESC
           ) AS salary_rank
    FROM employees
    WHERE salary IS NOT NULL
)
SELECT department_id, id, salary
FROM ranked
WHERE salary_rank <= 2
ORDER BY department_id, salary DESC, id;
```

**Without window functions — compute the top two values per department.** Find each department's maximum, then its largest value below that maximum. Join those values back to the employee rows to preserve ties.

```sql
WITH first_salary AS (
    SELECT department_id, MAX(salary) AS salary
    FROM employees
    WHERE salary IS NOT NULL
    GROUP BY department_id
), second_salary AS (
    SELECT e.department_id, MAX(e.salary) AS salary
    FROM employees AS e
    JOIN first_salary AS highest
      ON highest.department_id = e.department_id AND e.salary < highest.salary
    GROUP BY e.department_id
), top_salaries AS (
    SELECT department_id, salary FROM first_salary
    UNION ALL
    SELECT department_id, salary FROM second_salary
)
SELECT e.department_id, e.id, e.salary
FROM employees AS e
JOIN top_salaries AS top_salary
  ON top_salary.department_id = e.department_id AND top_salary.salary = e.salary
ORDER BY e.department_id, e.salary DESC, e.id;
```
