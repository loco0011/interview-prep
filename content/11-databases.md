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
**Short answer:** A B-tree index is a **sorted copy of columns with pointers to rows**, so lookups take O(log n) instead of scanning everything. Index what you **filter and join on**, with the **real uniqueness scope**: `UNIQUE(partner_id, external_ref)`.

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
**Short answer:** Index `(tenant, status, created_at)` is sorted by tenant, then status, then date. It's fully used when you filter **equality on the leading columns** and **sort or range on the next one**. Skip a middle column and the order after it is lost.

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
**Short answer:** A `WHERE orders.status = 'paid'` removes the NULL rows LEFT JOIN created, so it acts like an INNER JOIN. Put the condition **in the `ON` clause** and `COUNT(o.id)`.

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
**Short answer:** **WHERE** filters **rows before grouping** (last month's transactions). **HAVING** filters **groups after aggregation** (SUM > 500).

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
**Short answer:** Use `DENSE_RANK()` with `PARTITION BY department ORDER BY salary DESC`, then filter `<= 2` in an outer query. Ties share a rank, with no gaps.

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
**Short answer:** No. **Current data** (the customer's address) is normalized, one source. **Historical facts** (the address *on that invoice*) are **snapshotted** at creation time.

> [!remember] Moving house doesn't change the address on **last year's letters**. They record **where you lived then**.

#### How it works
- Normalize to avoid update anomalies. Denormalize or snapshot for history, legal docs and read speed.
- Same for prices on order lines: copy `unit_price` at purchase time.

> [!real] Updating product prices changed totals on old orders because lines referenced the product price instead of copying it.

#### Senior follow-up
**"Normal forms?"** 1NF atomic values, 2NF no partial dependency, 3NF no transitive dependency. In practice, 3NF plus deliberate denormalization.

#### Practice task
City changes after invoice A, then invoice B is issued. Cities?

> [!check] A: old city. B: new city.

## Transactions

### I saved my address and immediately saw the old one. Why? {senior, id=anpjql}
**Short answer:** **Replication lag**: the write went to the primary, the read went to an async **replica** that hasn't caught up. For read-your-writes, read from the primary for a short window or wait for the replica to reach the write's position.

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
**Short answer:**
- **A**tomic: debit + credit both happen or neither does.
- **C**onsistent: rules hold (no negative balance).
- **I**solated: others don't see half a transfer.
- **D**urable: once committed, it survives a crash.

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
**Short answer:** In **Read Committed** (Postgres default), **each statement** sees the latest commits, so two queries can disagree. Use **Repeatable Read** (one snapshot for the whole transaction) for consistent reports.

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
**Short answer:** Two transactions each hold a lock the other needs, so they wait forever. The DB kills one. Prevent it by **always locking in the same order** (by ID), keep transactions short, and **retry** the victim.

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
**Short answer:** Choose by **consistency needs and access patterns**. **Relational** for cross-record rules, joins and transactions (orders, seats, money). **Document** for data read and written together with a flexible shape (a product catalogue, CMS content).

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
**Short answer:** **Embed** small, bounded data always read together (an address, the top 5 reviews). **Reference** large or unbounded data (all reviews). There's a 16 MB document limit and hot-write contention.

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
**Short answer:** Redis is **in-memory** and can **evict** keys (by `maxmemory-policy`) or lose recent writes depending on persistence settings. Use it for **rebuildable** data (cache, sessions with fallback, rate limits). Keep **orders and payments** in a durable DB.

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
**Short answer:** **Replication** = copies of the same data (scales **reads**, gives HA). **Sharding** = splitting data by a key across servers (scales **writes** and storage). Sharding makes cross-shard joins and transactions hard. Pick the **shard key** carefully.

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
