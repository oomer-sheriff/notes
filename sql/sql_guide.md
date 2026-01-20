# SQL Guide (Basics to Advanced Internals)

From zero to production-grade scaling.

## 1. The Fundamentals (CRUD & Basics)

### CRUD
*   **SELECT**: `SELECT name, age FROM users WHERE age > 18;`
*   **INSERT**: `INSERT INTO users (name, age) VALUES ('Oomer', 25);`
*   **UPDATE**: `UPDATE users SET age = 26 WHERE name = 'Oomer';`
*   **DELETE**: `DELETE FROM users WHERE age < 18;`

### Filtering & Sorting
*   **WHERE**: Filters *rows*. `WHERE city = 'NY' AND active = true`.
*   **ORDER BY**: Sorts results. `ORDER BY salary DESC, name ASC`.
*   **LIMIT**: Paginates results. `LIMIT 10 OFFSET 20`.

### Aggregation
*   **GROUP BY**: Collapses multiple rows into one.
    ```sql
    SELECT dept, AVG(salary) FROM employees GROUP BY dept;
    ```
*   **HAVING**: Filters *groups* (runs after GROUP BY).
    ```sql
    SELECT dept, AVG(salary) FROM employees GROUP BY dept HAVING AVG(salary) > 50000;
    ```
    *   *Rule*: `WHERE` filters rows before grouping. `HAVING` filters groups after grouping.

## 2. Intermediate Concepts

### Joins (Merging Tables)
*   **INNER JOIN**: Returns rows where match exists in *both* tables. (Common intersection).
*   **LEFT JOIN**: Returns all rows from Left table, and matches from Right. (If no match, returns NULL).
*   **RIGHT JOIN**: Returns all rows from Right table.
*   **FULL OUTER JOIN**: Returns all rows from both tables.

### Constraints (Data Integrity)
*   **PRIMARY KEY (PK)**: Unique ID. Cannot be NULL.
*   **FOREIGN KEY (FK)**: Enforces relationships (e.g., `user_id` in `orders` must exist in `users`).
*   **UNIQUE**: No duplicates allowed (e.g., `email`).
*   **CHECK**: Logic validation. `CHECK (age >= 18)`.
*   **NOT NULL**: Mandatory field.

### Transactions (ACID)
Group multiple SQL statements into one atomic unit.
```sql
BEGIN;
  UPDATE accounts SET balance = balance - 100 WHERE id = 1;
  UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT; -- Or ROLLBACK if something failed
```

## 3. Advanced Querying (Window Functions & CTEs)

### Window Functions
Calculations across table rows related to the current row, without collapsing them.
*   **Rank**: `RANK() OVER (PARTITION BY dept ORDER BY salary DESC)`
*   **Lead/Lag**: Access previous/next row data. `LAG(price, 1) OVER (ORDER BY date)`.

### Common Table Expressions (CTEs)
Using `WITH` to create readable, temporary result sets instead of nested subqueries.
```sql
WITH top_sales AS (
    SELECT region, SUM(amount) as total FROM sales GROUP BY region
)
SELECT * FROM top_sales WHERE total > 10000;
```

## 4. Internals & Optimization (Deep Dive)

### Index Internals (B-Tree)
*   **B-Tree**: Balanced Tree structure (O(log N)).
*   **Clustered Index**: The Table data *is* the Index (sorted by PK). Fast retrieval.
*   **Non-Clustered**: Separate structure pointing to the Table data.
*   **Covering Index**: When Index contains all requested columns. Zero table lookup.

### Query Planner
*   **Seq Scan**: Reading every row (Slow for large info).
*   **Index Scan**: Using B-Tree to find rows.
*   **Index Seek**: Jumping directly to a record.

### Normalization
*   **1NF**: Atomic values (No lists in a cell).
*   **2NF**: No partial dependencies.
*   **3NF**: No transitive dependencies. (Every column depends on "The Key, The Whole Key, and Nothing But The Key").

## Glossary

*   **ACID**: Atomicity, Consistency, Isolation, Durability.
*   **B-Tree**: Data structure used for SQL Indexes.
*   **Cardinality**: Uniqueness of data values contained in a column. High Cardinality = Good for Indexing (e.g., UUID). Low Cardinality = Bad (e.g., Gender).
*   **Normalization**: Process of organizing data to reduce redundancy.
*   **Optimistic Locking**: Strategy where you verify data hasn't changed before updating (using version numbers) rather than locking the database row.
