---
type: study-note
tags: [database, indexes, performance, sql]
---
# ⚙️ Database Indexes and Internals

An index is an extra data structure to find rows without scanning the whole table. It speeds selected reads but costs storage and makes writes more expensive.

## B-tree index
Many relational databases use balanced B-tree/B+ tree indexes for equality, ranges and sorting.

~~~mermaid
flowchart TB
 R[Root] --> A[Internal page]
 R --> B[Internal page]
 A --> L1[Leaf keys + row refs]
 A --> L2[Leaf keys + row refs]
 B --> L3[Leaf keys + row refs]
 B --> L4[Leaf keys + row refs]
~~~

## Create indexes
~~~sql
CREATE INDEX idx_orders_customer ON orders(customer_id);
CREATE INDEX idx_orders_status_date ON orders(status, created_at DESC);
CREATE UNIQUE INDEX uq_users_email ON users(email);
~~~

Composite index order matters. An index on (status, created_at) suits filtering by status and date; filtering only by created_at may not use it efficiently. Leftmost-prefix is a starting rule, not universal law.

Index types: B-tree, hash, full-text, spatial, partial/filtered, composite. PostgreSQL also has GIN and GiST. Covering indexes include all values needed by a query; syntax/support vary.

## When an index may not help
Tiny table, query returns most rows, low selectivity, function/cast mismatch, leading wildcard LIKE, stale stats, or too many indexes.

## Query plans
~~~sql
EXPLAIN SELECT * FROM orders
WHERE customer_id=42 ORDER BY created_at DESC LIMIT 20;

-- PostgreSQL: executes query; use carefully
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders WHERE customer_id=42;
~~~
Know sequential scan, index scan, index-only scan, nested-loop/hash/merge join, estimated vs actual rows. EXPLAIN ANALYZE executes the query.

## Optimization workflow
1. Measure slow query.
2. Inspect plan.
3. Check estimates/join order.
4. Review indexes.
5. Select needed columns only.
6. Avoid N+1.
7. Paginate.
8. Check locks, pool and DB saturation.
9. Measure again.

## N+1
ORM loads N parents then one query per parent's relationship. Use fetch join, entity graph, batch fetch or DTO projection. Eagerly loading everything can also create huge joins.

## Locking and scaling
Optimistic locking uses version field and detects conflicting updates. Pessimistic locking acquires DB locks before update.

~~~java
@Version
private Long version;
~~~

Replication copies data (read replicas may lag). Sharding partitions data across nodes; poor shard keys create hot spots.

## Interview questions
1. Why not index every column?
2. Composite index column order?
3. What does EXPLAIN ANALYZE do?
4. Index scan vs sequential scan?
5. What is N+1?
6. Optimistic vs pessimistic locking?
7. Replication vs sharding?

## Quiz
1. Why indexes slow writes? 2. Covering index? 3. What does @Version detect?

<details><summary>Answers</summary>
1. Index entries must be maintained. 2. Index can satisfy query without table lookup. 3. Concurrent update conflict.
</details>
