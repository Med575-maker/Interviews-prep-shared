---
type: study-note
area: databases
tags: [acid, transactions, isolation, concurrency, mysql, postgresql, interview]
---

# ACID Transactions & Database Concurrency

> ACID explains transaction guarantees. Concurrency control protects correctness when multiple operations happen at the same time.

## 1. ACID

| Property | Meaning | Example |
|---|---|---|
| Atomicity | All operations commit or none do | Transfer debit + credit |
| Consistency | A transaction preserves defined constraints/invariants | Balance cannot become negative if enforced |
| Isolation | Concurrent transactions follow the database isolation guarantee | Two buyers compete for stock |
| Durability | Committed changes survive supported failures | Confirmed payment record remains |

**Consistency does not mean every replica instantly has the same data.** ACID consistency means transactions preserve database rules and invariants.

## 2. Transaction example

~~~sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1 AND balance >= 100;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
~~~

In real code, verify the debit updated exactly one row. If any required step fails, roll back. The database transaction must include both changes.

## 3. Concurrency anomalies

### Dirty read
A transaction reads another transaction's uncommitted change.

### Non-repeatable read
A row read twice returns different committed values because another transaction updated it.

### Phantom read
Repeating a predicate query returns a different set of rows because another transaction inserted/deleted matching rows.

### Lost update
Two transactions read the same value and overwrite each other's changes, losing one update.

~~~mermaid
sequenceDiagram
  participant A as Transaction A
  participant B as Transaction B
  participant DB as Database
  A->>DB: Read stock = 5
  B->>DB: Read stock = 5
  A->>DB: Write stock = 4
  B->>DB: Write stock = 4
  Note over DB: One decrement is lost without protection
~~~

## 4. Isolation levels

| Level | Typical protection |
|---|---|
| Read Uncommitted | Weakest; dirty reads may occur |
| Read Committed | Prevents dirty reads |
| Repeatable Read | Prevents dirty and non-repeatable reads; phantom behavior depends on engine/implementation |
| Serializable | Strongest isolation; behaves as if transactions ran serially, with possible aborts/retries |

Exact behavior differs by database. MySQL InnoDB and PostgreSQL do not implement every detail identically. Always check the engine documentation.

## 5. Optimistic vs pessimistic locking

**Optimistic locking:** assume conflicts are uncommon; detect conflict at update time.

~~~java
@Entity
class Product {
    @Id
    private Long id;

    @Version
    private Long version;

    private int stock;
}
~~~

If another transaction changes the version, the update fails with an optimistic locking conflict. The application can retry or return a conflict response.

**Pessimistic locking:** acquire a database lock before modifying a row.

~~~java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select p from Product p where p.id = :id")
Optional<Product> findForUpdate(Long id);
~~~

Choose optimistic locking for low-conflict workloads. Consider pessimistic locking for highly contended critical rows, while understanding blocking and deadlock risk.

## 6. Deadlocks

A deadlock happens when transactions wait on each other's locks in a cycle.

~~~mermaid
flowchart LR
  A["Transaction A holds row 1"] --> B["Waits for row 2"]
  C["Transaction B holds row 2"] --> D["Waits for row 1"]
  B --> C
  D --> A
~~~

Reduce risk:
- Access rows in a consistent order.
- Keep transactions short.
- Avoid user interaction inside a transaction.
- Add appropriate indexes to reduce scanned/locked rows.
- Retry deadlock victims safely when appropriate.

A deadlock victim is normally rolled back by the database; the application should handle the error.

## 7. MVCC

Multi-Version Concurrency Control keeps multiple row versions so readers can often access a consistent snapshot without blocking writers. Details differ between database engines.

Benefits: read/write concurrency. Costs: old versions need cleanup, long transactions can retain old versions, and conflicts still exist.

## 8. Spring @Transactional

~~~java
@Service
class TransferService {
    private final AccountRepository accounts;

    TransferService(AccountRepository accounts) {
        this.accounts = accounts;
    }

    @Transactional
    public void transfer(long from, long to, BigDecimal amount) {
        Account source = accounts.findById(from).orElseThrow();
        Account target = accounts.findById(to).orElseThrow();

        source.withdraw(amount);
        target.deposit(amount);
    }
}
~~~

Know these details:
- Spring commonly applies transactions through proxies.
- Self-invocation can bypass proxy-based transaction interception.
- By default, unchecked exceptions trigger rollback; checked exceptions do not unless configured.
- Transaction boundaries should usually be around a business use case.
- Avoid slow external HTTP calls while holding database locks/transactions.
- A local @Transactional boundary does not create one atomic transaction across RabbitMQ and other services.

## 9. Database transaction vs distributed transaction

A database transaction can atomically update records in one transactional resource.

Across services, use patterns such as:
- Saga with compensating actions.
- Transactional Outbox for reliable event publication.
- Idempotent consumers and deduplication.
- Reconciliation for uncertain external payment outcomes.

Do not claim a Spring @Transactional annotation makes a multi-service workflow atomic.

## 10. Interview questions

1. Explain ACID with a bank transfer.
2. ACID consistency vs distributed consistency?
3. Dirty vs non-repeatable vs phantom read?
4. What is a lost update?
5. Compare isolation levels.
6. Optimistic vs pessimistic locking?
7. What is MVCC?
8. How does a deadlock happen?
9. How does @Transactional work in Spring?
10. Why does self-invocation matter?
11. Why is a database transaction not enough for RabbitMQ?

## Common mistakes

- Saying ACID consistency means all distributed replicas are synchronized.
- Assuming every database has identical isolation behavior.
- Using SERIALIZABLE everywhere without considering contention.
- Retrying a non-idempotent operation blindly.
- Holding transactions open during network calls.
- Assuming @Transactional covers messages and external services.

## Quick revision

> Atomicity: all or nothing. Consistency: preserve invariants. Isolation: control concurrent effects. Durability: committed data persists. Optimistic locking detects conflicts; pessimistic locking blocks conflicts. MVCC uses row versions. Saga handles multi-service workflows.

## Related

- [[SQL & Relational Databases]]
- [[Database Internals & Indexes]]
- [[../Spring/Spring Data JPA]]
- [[../Architecture/System Design Deep Dive]]
