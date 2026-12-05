---
type: study-note
tags: [sql, databases, postgresql, interview]
---
# 🗄️ SQL & Relational Databases

Examples use PostgreSQL-style SQL.

## Keys and constraints
Primary key uniquely identifies a row. Foreign key enforces relationship. UNIQUE prevents duplicates. NOT NULL requires a value. CHECK enforces a condition. DEFAULT supplies omitted value.

~~~sql
CREATE TABLE customers (
 id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
 name VARCHAR(120) NOT NULL,
 email VARCHAR(255) NOT NULL UNIQUE
);
CREATE TABLE orders (
 id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
 customer_id BIGINT NOT NULL REFERENCES customers(id),
 status VARCHAR(30) NOT NULL,
 total NUMERIC(12,2) CHECK (total >= 0),
 created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
~~~

## CRUD
~~~sql
INSERT INTO customers(name,email) VALUES ('Mina','mina@example.com');
SELECT id,name FROM customers WHERE email = 'mina@example.com';
UPDATE orders SET status='PAID' WHERE id=101;
DELETE FROM orders WHERE id=101;
~~~
Use parameterized queries. Never concatenate untrusted input into SQL.

## Filtering and joins
~~~sql
SELECT * FROM orders
WHERE status IN ('PAID','SHIPPED') AND total >= 100
ORDER BY created_at DESC LIMIT 20;

SELECT o.id,c.name,o.total
FROM orders o INNER JOIN customers c ON c.id=o.customer_id;

SELECT c.id,c.name,o.id AS order_id
FROM customers c LEFT JOIN orders o ON o.customer_id=c.id;
~~~
INNER returns matches. LEFT preserves all left rows. RIGHT preserves right rows. FULL OUTER preserves both. CROSS creates Cartesian product.

## Aggregation
~~~sql
SELECT customer_id, COUNT(*) AS order_count, SUM(total) AS revenue
FROM orders WHERE status='PAID'
GROUP BY customer_id HAVING COUNT(*) >= 2
ORDER BY revenue DESC;
~~~
WHERE filters rows; HAVING filters groups.

## CTE and window functions
~~~sql
WITH ranked AS (
 SELECT o.*,
 ROW_NUMBER() OVER (
  PARTITION BY customer_id ORDER BY created_at DESC, id DESC
 ) AS rn
 FROM orders o
)
SELECT * FROM ranked WHERE rn=1;
~~~
Window functions include ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD, SUM OVER and AVG OVER. Unlike GROUP BY, they keep individual rows.

## Common interview queries
~~~sql
-- Duplicate emails
SELECT email, COUNT(*) FROM customers
GROUP BY email HAVING COUNT(*) > 1;

-- Customers with no orders
SELECT c.* FROM customers c
LEFT JOIN orders o ON o.customer_id=c.id
WHERE o.id IS NULL;

-- Second-highest distinct salary
SELECT MAX(salary) FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Monthly revenue
SELECT DATE_TRUNC('month', created_at) AS month, SUM(total)
FROM orders WHERE status='PAID'
GROUP BY DATE_TRUNC('month', created_at) ORDER BY month;
~~~

## Transactions and ACID
Atomicity = all or nothing. Consistency = invariants hold. Isolation = concurrency obeys isolation guarantees. Durability = committed data persists.

~~~sql
BEGIN;
UPDATE accounts SET balance=balance-100 WHERE id=1;
UPDATE accounts SET balance=balance+100 WHERE id=2;
COMMIT;
~~~

Isolation levels: Read Uncommitted, Read Committed, Repeatable Read, Serializable. Exact guarantees vary by engine. Know dirty reads, non-repeatable reads, phantom reads and lost updates.

## Normalization
1NF: atomic values/no repeating groups. 2NF: no partial dependency on composite key. 3NF: avoid transitive dependency of non-key attributes. Denormalize deliberately when measured read patterns justify it.

## Common mistakes
- = NULL instead of IS NULL.
- WHERE on aggregate instead of HAVING.
- Missing join condition.
- Forgetting one-to-many joins duplicate parent rows.
- Assuming SQL syntax is identical across engines.
- Building dynamic SQL by string concatenation.

## Quiz
1. WHERE vs HAVING? 2. LEFT JOIN? 3. ROW_NUMBER? 4. ACID? 5. Why parameterize?

<details><summary>Answers</summary>
1. Rows vs groups. 2. Keeps every left row. 3. Numbers rows within ordered partitions. 4. Atomicity, Consistency, Isolation, Durability. 5. Safer values and SQL injection prevention.
</details>
