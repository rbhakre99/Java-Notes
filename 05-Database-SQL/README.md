# Database and SQL

## 1. Indexes
An index is an auxiliary data structure that speeds up reads at the cost of storage and write overhead. B-tree indexes are common for equality and range queries.

Index columns used in selective filters, joins, and sorting. For composite indexes, column order matters and should match query patterns. Avoid indexing every column.

## 2. Joins
- `INNER JOIN`: Matching rows only.
- `LEFT JOIN`: All left rows plus matching right rows; unmatched right columns are NULL.
- `RIGHT JOIN`: All right rows plus matching left rows.
- `FULL OUTER JOIN`: All rows from both sides, matched where possible (support varies by database).

## 3. Find employees with their manager
```sql
SELECT e.name AS employee, m.name AS manager
FROM employee e
LEFT JOIN employee m ON e.manager_id = m.id;
```

## 4. Second-highest distinct salary
```sql
SELECT MAX(salary)
FROM employee
WHERE salary < (SELECT MAX(salary) FROM employee);
```

## 5. Transactions and ACID
- Atomicity: All-or-nothing.
- Consistency: Constraints remain valid.
- Isolation: Concurrent transactions are controlled.
- Durability: Committed data survives failures.

Isolation levels trade consistency anomalies against concurrency. Understand dirty reads, non-repeatable reads, and phantom reads.

## 6. Query performance checklist
1. Capture the slow query and parameters.
2. Inspect `EXPLAIN` / execution plan.
3. Check indexes, cardinality, and table statistics.
4. Avoid unnecessary columns and N+1 queries.
5. Check locks, connection pool saturation, and database CPU/I/O.
6. Measure before and after changes.

## 7. Connection pooling
A pool reuses database connections. Set maximum size based on database capacity and application concurrency. Monitor active, idle, pending, and timeout counts. More connections do not always mean more throughput.
