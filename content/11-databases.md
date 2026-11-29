---
id: databases
title: Databases
short: Databases
color: #b7791f
blurb: Indexes, joins, window functions, transactions, isolation, deadlocks, NoSQL and sharding — with pictures that stick.
---

## Cheatsheet
- **Index = the phone book's alphabetical order.** Composite `(a, b, c)` works left to right.
- **LEFT JOIN + WHERE on the right table = accidental INNER JOIN.**
- **WHERE filters rows, HAVING filters groups.**
- **ACID: all or nothing; rules hold; others don't see half work; once saved, stays saved.**
- **Deadlock fix: always lock in the same order** (and retry).
- **Replica = copy (more reads). Shard = split (more writes).**
- **Redis is a whiteboard, not a filing cabinet.**

## SQL Fundamentals

### How do indexes work, and how do you choose one for a lookup? {basic, hot, id=1qyu2v}
**Definition:** An **index** is a separate data structure (usually a **B-tree**) that stores column values **in sorted order** with pointers to the table rows. The database can find matching rows in O(log n) instead of scanning the whole table. The cost is extra storage and slower inserts and updates.

**Answer:** Index the column you search by, with its real uniqueness scope: `UNIQUE (partner_id, external_ref)` if references are unique only per partner.

> [!remember] A **phone book** sorted by surname: you jump to "S" instead of reading every name.

#### How it works
- Every index costs **write time and storage**. Don't index everything.
- Low-selectivity columns (a boolean) alone are usually useless.
- Check with `EXPLAIN`: index scan vs sequential scan.

> [!real] Support searched 30M orders by partner reference: 8 s → 3 ms with a composite unique index, which also blocked duplicate imports.

#### Senior follow-up
**"Unique per partner?"** A global unique on `external_ref` would wrongly reject partner B's "123".

#### Practice task
Partners A and B both send ref 123. Which constraint allows both but catches A's replay?

> [!check] `UNIQUE(partner_id, external_ref)`.

### Composite index column order — what's the leftmost prefix rule? {mid, hot, id=1cil0z}
**Key terms**
- **Composite index:** an index on several columns, sorted by the first column, then the second within it, and so on.
- **Leftmost prefix rule:** a composite index can be used for queries on its **leading columns in order**. `(a, b, c)` helps `a`, `a,b` and `a,b,c`, but not `b` alone.

**Answer:** Index `(tenant, status, created_at)` is sorted by tenant, then status, then date. It's fully used when you filter **equality on the leading columns** and **sort or range on the next one**. Skip a middle column and the order after it is lost.

> [!remember] A phone book sorted by **city → surname → first name**. "Smiths in Pune sorted by first name" is easy. "Everyone in Pune by first name" is not, because surnames are in the way.

#### How it works
- Rule of thumb: **equality columns first, then range or sort columns**.
- `WHERE tenant=1 AND status='open' ORDER BY created_at` → perfect.
- `WHERE tenant=1 ORDER BY created_at` → uses the tenant prefix, then needs a sort.

> [!real] Helpdesk inboxes: "open tickets for my team, newest first" is the classic composite index.

#### Senior follow-up
**"Partial index?"** `CREATE INDEX ... WHERE status = 'open'` keeps it small when most rows are closed.

#### Practice task
Open-ticket inbox vs all-status inbox for one tenant. Which scans by date naturally?

> [!check] The open-ticket one.

### Why did my LEFT JOIN drop customers with zero orders? {basic, hot, id=1o1ae4}
**Key terms**
- **INNER JOIN:** returns only rows that match in both tables.
- **LEFT (OUTER) JOIN:** returns **all rows from the left table**, with `NULL`s where the right table has no match.
- **ON vs WHERE:** `ON` decides how rows are matched during the join. `WHERE` filters the joined result afterwards.

**Answer:** A `WHERE orders.status = 'paid'` removes the NULL rows LEFT JOIN created, so it acts like an INNER JOIN. Put the condition **in the `ON` clause** and `COUNT(o.id)`.

> [!remember] Inviting everyone to a party (LEFT JOIN), then the bouncer says "**only people with a paid ticket**" (WHERE). Guests without tickets are thrown out.

#### How it works
```sql
SELECT c.id, COUNT(o.id) AS paid_orders
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id AND o.status = 'paid'
GROUP BY c.id;
```
- `COUNT(*)` would count 1 for customers with no orders. `COUNT(o.id)` gives 0.

> [!real] A billing report "lost" inactive customers, so they were never sent re-engagement offers.

#### Senior follow-up
**"Join types?"** INNER (matches only), LEFT (all left), FULL (all both), CROSS (every combination), self-join.

#### Practice task
A: no orders, B: 1 paid, C: 1 failed. Paid counts?

> [!check] 0, 1, 0.

### WHERE vs HAVING — who spent over 500 last month? {basic, id=5hbcsa}
**Definitions**
- **`WHERE`:** filters **individual rows before** grouping. It cannot use aggregate functions.
- **`HAVING`:** filters **groups after** `GROUP BY` and aggregation. It can use `SUM`, `COUNT` and so on.
- **Key difference:** WHERE decides which rows go into the groups, HAVING decides which groups are returned.

**Answer:** Put the "last month" date range in WHERE and `SUM(amount) > 500` in HAVING.

> [!remember] WHERE = **which receipts go into the shoebox**. HAVING = **which shoeboxes add up to more than 500**.

#### How it works
```sql
SELECT customer_id, SUM(amount) AS spent
FROM payments
WHERE paid_at >= '2026-10-01' AND paid_at < '2026-11-01'   -- half-open range
GROUP BY customer_id
HAVING SUM(amount) > 500;
```
- Half-open ranges avoid missing `23:59:59.5`.

> [!real] Loyalty-tier and "high-value customer" reports.

#### Senior follow-up
**"Logical query order?"** FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT.

#### Practice task
300 + 300 this month, 800 last month. Which total is tested?

> [!check] 600.

### `ROW_NUMBER` vs `RANK` vs `DENSE_RANK` — top 2 salaries per department? {mid, hot, id=1dbast}
**Definitions** (all are window functions that number rows within a partition)
- **`ROW_NUMBER()`:** unique sequential numbers, with ties broken arbitrarily: 1, 2, 3.
- **`RANK()`:** ties share a rank and the **next rank is skipped**: 1, 1, 3.
- **`DENSE_RANK()`:** ties share a rank with **no gaps**: 1, 1, 2.
- **Key difference:** how ties and the numbers after them are handled.

**Answer:** For "everyone in the top two pay bands per department", use `DENSE_RANK() OVER (PARTITION BY dept ORDER BY salary DESC)` and keep rank ≤ 2.

> [!remember] A race: **ROW_NUMBER** gives everyone a unique position (a photo-finish decides). **RANK** = two golds, **no silver**, then bronze. **DENSE_RANK** = two golds, **then silver**.

#### How it works
```sql
SELECT * FROM (
  SELECT e.*, DENSE_RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) r
  FROM employees e WHERE salary IS NOT NULL
) t WHERE r <= 2;
```
- 100, 100, 90 → ROW_NUMBER 1, 2, 3. RANK 1, 1, 3. DENSE_RANK 1, 1, 2.

> [!real] Leaderboards, "latest order per customer" (`ROW_NUMBER() = 1`), dedupe.

#### Senior follow-up
**"Other windows?"** `LAG`/`LEAD` (compare with the previous row), running totals with `SUM() OVER (ORDER BY ...)`.

#### Practice task
Salaries 100, 100, 90, 80. Dense ranks and rows returned?

> [!check] 1, 1, 2, 3. The two 100s and the 90.

### Normalization vs snapshot: should old invoices change when an address changes? {mid, id=hucn2u}
**Definitions**
- **Normalization:** designing tables so **each fact is stored in exactly one place**. Related data is linked by foreign keys instead of being copied. This avoids update anomalies, where one change has to be made in many rows and some get missed. The common forms are 1NF, 2NF and 3NF.
- **Denormalization:** deliberately **copying data** into another table, usually for read speed.
- **Snapshot:** a specific kind of denormalization. You **copy the values as they were at a moment in time** into a record that must not change later (an invoice address, an order line's unit price).
- **Key difference:** normalized data always shows the **current** value. A snapshot keeps the **historical** value even after the source changes.

**Answer:** No. The customer's address stays normalized (one current record). The invoice stores a snapshot of the billing address from the day it was issued, because an invoice is a legal record of what happened at that time.

> [!remember] Moving house doesn't change the address on **last year's letters**. They record **where you lived then**.

#### How it works
| | Normalized (customers table) | Snapshot (invoices table) |
|---|---|---|
| Stores | the **current** address | the address **at issue time** |
| On address change | updated in one place | never changes |
| Used for | shipping the next order | legal and audit record |

- Same rule for prices: an order line copies `unit_price` at purchase time instead of pointing at `products.price`.

> [!real] Updating product prices changed totals on old orders because lines referenced the product price instead of copying it.

#### Senior follow-up
**"Explain the normal forms."**
- **1NF:** each column holds a single atomic value. No lists in a cell and no repeating groups.
- **2NF:** 1NF, plus every non-key column depends on the **whole** primary key, not just part of a composite key.
- **3NF:** 2NF, plus no non-key column depends on another non-key column (no transitive dependency). For example, `city` should not depend on `zip` inside the orders table.

Most OLTP schemas aim for 3NF and denormalize deliberately where history or read speed requires it.

#### Practice task
City changes after invoice A, then invoice B is issued. Cities?

> [!check] A: old city. B: new city.

## Transactions

### I saved my address and immediately saw the old one. Why? {senior, id=anpjql}
**Key terms**
- **Primary / replica:** writes go to the primary, and replicas receive copies of the changes.
- **Asynchronous replication:** the primary doesn't wait for replicas, so replicas can be behind (**replication lag**).
- **Read-your-writes consistency:** a guarantee that a user always sees their own latest writes.

**Answer:** **Replication lag**: the write went to the primary, the read went to an async **replica** that hasn't caught up. For read-your-writes, read from the primary for a short window or wait for the replica to reach the write's position.

> [!remember] You **posted a letter** (primary) and checked your **friend's copy of the mailbox** (replica). It hasn't arrived there yet.

#### How it works
- Sticky primary reads for N seconds after a user's write (Laravel `'sticky' => true`).
- Or track the commit LSN/GTID and route to a replica that has applied it.
- Don't use a fixed sleep. It's a guess.

> [!real] "My profile didn't save!" tickets after moving reads to replicas.

#### Senior follow-up
**"Consistency models?"** Strong, read-your-writes, monotonic reads, eventual.

#### Practice task
Save at position 105. Replica A is at 103, B at 106. Who can serve now?

> [!check] The primary or B. A must catch up.

### Explain ACID with a money transfer. {basic, hot, id=hzi911}
**Definition:** **ACID** is the set of guarantees a database transaction provides:
- **Atomicity:** all of the transaction's changes happen, or none do.
- **Consistency:** the transaction moves the database from one valid state to another (constraints hold).
- **Isolation:** concurrent transactions don't see each other's uncommitted, partial work.
- **Durability:** once committed, changes survive crashes and power loss.

**Answer:** Debit and credit in one transaction. A crash before commit rolls both back. After commit, both are permanent.

> [!remember] Buying from a **vending machine**: either you get the drink **and** it takes the coin, or you get **both back**. Never coin gone, no drink.

#### How it works
```sql
BEGIN;
UPDATE wallets SET bal = bal - 30 WHERE id = 1 AND bal >= 30;  -- check 1 row
UPDATE wallets SET bal = bal + 30 WHERE id = 2;
INSERT INTO transfers(id, ...) VALUES ('tx_abc', ...);           -- unique ID
COMMIT;
```
- A unique transfer ID lets a client whose reply was lost check "did it happen?".

> [!real] Every wallet, banking and ledger system.

#### Senior follow-up
**"Across two databases or services?"** No shared ACID. Use the saga pattern with compensations, or an outbox.

#### Practice task
100 and 10, transfer 30. Valid end states?

> [!check] (100, 10) or (70, 40). Never anything else.

### What are isolation levels? Why did my report total change between queries? {senior, hot, id=16402f}
**Definition:** An **isolation level** controls **what a transaction can see of other transactions' changes** while it runs. The SQL standard defines four levels, each preventing more anomalies:
- **Read Uncommitted:** can see other transactions' uncommitted changes (*dirty reads*).
- **Read Committed:** sees only committed data, but **each statement** may see newer commits (*non-repeatable reads*). This is the PostgreSQL default.
- **Repeatable Read:** the transaction keeps seeing the same snapshot. This is the MySQL InnoDB default.
- **Serializable:** results are as if transactions ran one at a time.

**Answer:** The report ran under Read Committed, so a transfer that committed between its two queries changed the second result. Run the report in one Repeatable Read transaction.

> [!remember] Read Committed = **looking out of the window twice**: things moved. Repeatable Read = **taking one photo** and reading everything from it.

#### How it works
| Level | Prevents |
|---|---|
| Read Uncommitted | almost nothing (dirty reads possible) |
| Read Committed | dirty reads |
| Repeatable Read | + non-repeatable reads (MySQL InnoDB default) |
| Serializable | + phantoms / write skew (may need retries) |

> [!real] A finance report summed balances in two queries and was off by the amount of a transfer that committed in between.

#### Senior follow-up
**"Write skew?"** Two doctors both go off call because each saw "the other is on call". Only Serializable or explicit locks prevent it.

#### Practice task
A transfer commits between the report's queries. What should both queries see under a snapshot?

> [!check] The state at the snapshot start.

### What is a deadlock, and how do you prevent it? {senior, id=1cxz4x}
**Definition:** A **deadlock** is when two or more transactions **each hold a lock the other needs**, so none can proceed. The database detects the cycle and aborts one of them (the *victim*) with an error.

**Answer:** Always acquire locks in the **same order** (e.g. by ascending wallet ID), keep transactions short, and retry the aborted transaction.

> [!remember] Two cars on a **narrow bridge** from both ends: nobody can move. Rule: **always enter from the north side first**.

#### How it works
```sql
-- transfer between 8 and 3: always lock the smaller id first
SELECT * FROM wallets WHERE id IN (3, 8) ORDER BY id FOR UPDATE;
```
- Retry up to N times with a stable operation ID, so a retry doesn't double-transfer.

> [!real] Opposite-direction transfers (A→B and B→A) at the same moment caused nightly deadlock errors.

#### Senior follow-up
**"Debugging?"** MySQL `SHOW ENGINE INNODB STATUS`, Postgres `log_lock_waits` + `deadlock_timeout`.

#### Practice task
Transfers 8→3 and 3→8 at once. Lock order?

> [!check] Both lock 3 first, then 8.

## NoSQL & Redis

### SQL vs NoSQL — how do you choose? {mid, hot, id=gpg46x}
**Definitions**
- **SQL (relational) database:** stores data in tables with a fixed schema, relates them with foreign keys and joins, and supports multi-row ACID transactions (PostgreSQL, MySQL).
- **NoSQL database:** a broad family of non-relational stores, usually with flexible schemas and built to scale out. Types: **document** (MongoDB), **key-value** (Redis, DynamoDB), **wide-column** (Cassandra), **graph** (Neo4j).
- **Key difference:** relational databases are strongest at cross-record rules and ad-hoc queries. NoSQL databases are strongest when access patterns are known and data is read and written as one unit.

**Answer:** Unique reservations across products need cross-record constraints and transactions, so start relational.

> [!remember] SQL is a **filing cabinet with cross-references and a strict clerk**. A document DB is a **folder per customer**: grab everything at once, but rules across folders are on you.

#### How it works
- Key-value (Redis, DynamoDB): fast lookups by key.
- Wide-column (Cassandra): huge write throughput, query-first design.
- Graph (Neo4j): relationships (recommendations, fraud).
- Many systems use **Postgres + JSONB** for both.

> [!real] Seat reservations need a global unique constraint, so relational. Product attributes vary per category, so JSON/documents.

#### Senior follow-up
**"Mongo has transactions now?"** Yes, but cross-document transactions are slower. Design so most writes touch one document.

#### Practice task
A cart summary vs a globally unique seat claim. Which needs storage-level arbitration?

> [!check] The seat claim.

### Embed or reference in MongoDB? {mid, id=1k4xln}
**Key terms**
- **Embedding:** storing related data **inside** the parent document (an array of subdocuments).
- **Referencing:** storing related data in a separate collection and linking by ID.
- **Unbounded array:** an embedded list that can grow without limit. MongoDB documents are capped at 16 MB.

**Answer:** **Embed** small, bounded data always read together (an address, the top 5 reviews). **Reference** large or unbounded data (all reviews). There's a 16 MB document limit and hot-write contention.

> [!remember] Keep your **ID card in your wallet** (embed). Keep your **photo albums at home** (reference).

#### How it works
- Product: `{ ..., rating: { avg: 4.3, count: 812 }, recentReviews: [5 items] }`.
- `reviews` collection indexed by `(productId, createdAt)`.
- Update the summary on each review (or periodically).

> [!real] A product with 50k embedded reviews: every page load fetched megabytes and writes conflicted.

#### Senior follow-up
**"Subset pattern"** (embed recent items) and **"computed pattern"** (store aggregates) are official MongoDB design patterns.

#### Practice task
Product page with average rating + 20 recent reviews. What's bounded?

> [!check] The average and the 20-item preview. All reviews live separately.

### What should (and shouldn't) live only in Redis? {mid, hot, id=4zk8z7}
**Key terms**
- **In-memory store:** keeps data in RAM for speed. Data may be lost on restart depending on persistence settings (RDB snapshots, AOF).
- **Eviction policy (`maxmemory-policy`):** what Redis deletes when memory is full (e.g. `allkeys-lru` removes least-recently-used keys).
- **Cache miss:** the requested key isn't in the cache, so the app must load it from the source.

**Answer:** Redis is **in-memory** and can **evict** keys (by `maxmemory-policy`) or lose recent writes depending on persistence settings. Use it for **rebuildable** data (cache, sessions with fallback, rate limits). Keep **orders and payments** in a durable DB.

> [!remember] Redis is a **whiteboard**: fast and handy, but someone may wipe it. Contracts go in the **filing cabinet**.

#### How it works
- Eviction policies: `allkeys-lru`, `volatile-ttl`, `noeviction`.
- A cache miss must be a normal path: rebuild from the DB.
- Uses: cache, sessions, rate limits, queues (BullMQ), locks, leaderboards (sorted sets), pub/sub.

> [!real] A cart kept only in Redis vanished during a memory spike. Customers lost carts on sale day.

#### Senior follow-up
**"Redis locks (Redlock)?"** Fine for efficiency. For correctness, back them with a DB constraint or fencing tokens.

#### Practice task
Delete a product cache key and an order summary key. Next read?

> [!check] Both are rebuilt from the database.

### Replication vs sharding? {senior, id=1y3r52}
**Definitions**
- **Replication:** keeping **copies of the same data** on several servers. Writes go to the primary and are copied to replicas. It scales **reads** and provides failover.
- **Sharding (horizontal partitioning):** **splitting the data** across servers by a shard key (e.g. `tenant_id`), so each server holds only part of it. It scales **writes** and storage.
- **Key difference:** replicas all hold everything, while each shard holds a slice. Sharding makes cross-shard joins and transactions hard.

> [!remember] Replication = **photocopying** the library so more people can read. Sharding = **splitting the library** into A–M and N–Z buildings so more people can *write*.

#### How it works
- Good shard key: high cardinality, even traffic, most queries hit one shard (`tenant_id`, `user_id`).
- Hot shard: one huge tenant takes 70% of traffic. Use a finer key or a dedicated shard.
- Tools: Vitess, Citus, DynamoDB partitions, MongoDB sharding.

> [!real] Instagram/Notion-style sharding by user or workspace ID.

#### Senior follow-up
**"Before sharding?"** Vertical scaling, query and index tuning, caching, archiving old data, read replicas. Sharding is a last resort.

#### Practice task
One tenant = 70% of writes. Does sharding by tenant help?

> [!check] No. It all lands on one shard, so you need a finer key.
