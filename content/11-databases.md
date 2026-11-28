---
id: databases
title: Databases
short: Databases
color: #b7791f
blurb: Design indexes for real queries and reason through ties, locks and stale reads.
---

## Cheatsheet
- A unique constraint should use the same scope as the business identifier.
- Filter source rows before grouping and aggregated groups afterward.
- Give transfers a stable identity so a lost reply can be recovered.

## SQL Fundamentals

### Customer support searches millions of orders by external reference. Which index would you create? {basic, hot, id=1qyu2v}
Index the lookup key with its real scope. If a partner reference is unique only within that partner, use a unique composite index on partner and reference. Check the query plan and account for extra work on writes.

#### Practice task
Partner A and partner B both send reference 123. Which uniqueness rule permits both yet catches A's replay?

> [!check] A unique constraint on (partner_id, external_reference) allows each partner one 123.

### An index starts with tenant, then status, then date. Which inbox query uses its ordering best? {mid, hot, id=1cil0z}
Matching tenant and status by equality leaves date ordered within that slice of a B-tree. A tenant-only query spanning multiple statuses can still use the tenant prefix but may need a separate date sort. Verify with the plan.

#### Practice task
Compare an open-ticket inbox with an all-status inbox for one tenant. Which can naturally scan that index by date?

> [!check] The open-ticket query fixes the first two columns. The all-status query encounters separate date-ordered ranges per status.

### A billing report must include customers who placed zero orders. Why did a LEFT JOIN lose them? {basic, hot, id=1o1ae4}
A WHERE filter on the right table can discard null-extended rows. Put the qualifying order conditions in the join and count a non-null order ID so customers with no matches receive zero.

#### Practice task
Customer A has no orders, B has one paid order and C has one failed order. Predict the paid counts.

> [!check] A gets zero, B one and C zero when paid status is part of the join condition.

### Which customers spent over 500 last month? Where do the date and total filters go? {basic, id=5hbcsa}
Filter individual eligible transactions in WHERE, group by customer and filter the resulting SUM in HAVING. Use a half-open date range and define whether refunds count toward net spend.

#### Practice task
A customer spends 300 twice in the month and 800 the month before. What total should the threshold test use?

> [!check] 600 from the chosen month. Applying the threshold to each individual row would incorrectly exclude that customer.

### Two people tie for first salary in their department. How do you return everyone in the top two pay bands? {mid, hot, id=1dbast}
Exclude unknown salaries, then apply `DENSE_RANK()` partitioned by department and ordered by salary descending. Filter ranks up to two in an outer query. Use employee ID only for final display order.

#### Practice task
In one department salaries are 100, 100, 90 and 80. Assign each dense rank and identify the returned rows.

> [!check] Ranks are 1, 1, 2 and 3. Both 100 earners and the 90 earner qualify.

### A customer edits their address. Should last month's invoice change too? {mid, id=hucn2u}
Keep the current customer address in its own record. Snapshot the billing address when issuing the invoice because it records a historical fact. Update each copy according to what it represents.

#### Practice task
Change a customer's city after invoice A, then issue invoice B. Which city should appear on each invoice?

> [!check] A keeps its original city. B records the newly applicable address.

## Transactions

### A customer saves a new address and immediately sees the old one. Where should the next read go? {senior}
If the write committed on the primary, an asynchronous read replica may still be behind. For a read-your-writes guarantee, route that customer's next read to the primary or wait for a replica to reach the write's commit position within a deadline.

#### Practice task
The save response carries commit position 105. Replica A has applied up to 103 and B up to 106 on the same log. Which sources can serve the confirmation page immediately?

> [!check] The primary or B can show the saved change. A must catch up first. A fixed sleep would only guess how long replication takes.

### A transfer debits one wallet before the process crashes. What should the database guarantee? {basic, hot, id=hzi911}
Commit the debit and credit in one transaction with sufficient-funds enforcement and a unique transfer ID. Before commit, both changes roll back on failure. After commit, a lost reply can be recovered by looking up that ID.

#### Practice task
Start with balances 100 and 10 and transfer 30. List the only valid balance pairs after recovery.

> [!check] Either (100, 10) or (70, 40). The total remains 110 and replay must not transfer another 30.

### A report reads balances twice and sees two different totals. Which isolation behavior matters? {senior, hot, id=16402f}
At statement-snapshot read committed, each statement can see newer commits. Use one consistent snapshot for a report requiring an as-of view. For multi-row write rules, check the engine's isolation guarantees and retry policy separately.

#### Practice task
A transfer commits between report queries. Specify which version both queries should see for a start-of-report snapshot.

> [!check] Both should see the state visible when the snapshot was established, even if another transaction commits later.

### One transfer locks wallet A then B, another locks B then A. How do you handle the deadlock? {senior, id=1cxz4x}
Acquire wallet locks in a consistent ID order and keep transactions short. Still handle a database-selected deadlock victim by retrying the entire transaction with a bounded policy and a stable operation ID.

#### Practice task
Two requests move money in opposite directions between wallets 8 and 3. Write their lock order.

> [!check] Both lock 3 first and 8 second, regardless of transfer direction.

## NoSQL & Redis

### An order must enforce unique reservations across products. Would you start with documents or relational tables? {mid, hot, id=gpg46x}
Start from the required consistency boundary and access patterns. Relational constraints and transactions fit cross-record reservations. Documents fit data read and updated together, provided document growth and cross-document rules are manageable.

#### Practice task
Model a cart summary and a globally unique seat claim. Which operation requires storage-level arbitration?

> [!check] The seat claim needs a unique or conditional write shared by all claimants. A cart summary alone cannot enforce it.

### Would you embed every review inside a MongoDB product document? {mid, id=1k4xln}
Embed small, bounded data read with the product. An unbounded review list grows the document and makes the product a hot write target. Store reviews separately by product ID and maintain a summary when it improves reads.

#### Practice task
Design a product page showing average rating and 20 recent reviews. Which data is bounded?

> [!check] The average and a limited preview are bounded. Keep the full reviews separately and index them by product and review order.

### Redis evicts a key under memory pressure. Which checkout data should survive? {mid, hot, id=4zk8z7}
Cache recomputable catalog data in Redis with explicit freshness bounds. Keep authoritative orders and payment records in durable storage appropriate to their guarantees. Design a missing cache entry as a normal read path.

#### Practice task
Delete a product cache key and an order summary cache key in a test environment. What should the next read do?

> [!check] Rebuild both from the authoritative records. Inventory ownership and payment history remain recoverable.

### Read replicas helped catalog traffic, but writes still bottleneck. What changes with sharding? {senior, id=1y3r52}
Replication copies data and can scale eligible reads. Sharding assigns different keys to different write owners. Choose a partition key that balances actual traffic and account for cross-shard transactions, queries and rebalancing.

#### Practice task
A single tenant produces 70% of writes. Would partitioning only by tenant solve that tenant's bottleneck?

> [!check] Its writes still land on one shard. Consider a finer key if you can preserve the tenant's required transactions and queries.
