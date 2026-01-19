# SQL Guide (Deep Dive & Optimization)

Going from "It works" to "It scales".

## 1. Window Functions (Analytics)
Perform calculations across a set of table rows that are related to the current row. Unlike `GROUP BY`, rows are not collapsed.

*   **Syntax**: `FUNCTION() OVER (PARTITION BY ... ORDER BY ...)`

### Examples
*   **Rank by Salary**:
    ```sql
    SELECT name, dept, salary,
           RANK() OVER (PARTITION BY dept ORDER BY salary DESC) as rank
    FROM employees;
    ```
    *Result*: Lists *every* employee, but adds their rank within their dept.
*   **Running Total**:
    ```sql
    SELECT date, amount,
           SUM(amount) OVER (ORDER BY date) as running_total
    FROM sales;
    ```
*   **Previous Row (Lead/Lag)**:
    ```sql
    SELECT date, price,
           LAG(price, 1) OVER (ORDER BY date) as yesterday_price
    FROM stock_prices;
    ```

## 2. Common Table Expressions (CTEs)
Use `WITH` to create temporary result sets. Makes complex queries readable.

*   **Bad (Nested Subqueries)**: `SELECT * FROM (SELECT * FROM (SELECT ...))`
*   **Good (CTE)**:
    ```sql
    WITH regional_sales AS (
        SELECT region, SUM(amount) as total_sales
        FROM orders
        GROUP BY region
    ),
    top_regions AS (
        SELECT region
        FROM regional_sales
        WHERE total_sales > 100000
    )
    SELECT *
    FROM orders
    WHERE region IN (SELECT region FROM top_regions);
    ```

## 3. Index Internals (B-Tree)
*   **Structure**: Balanced Tree. Log(N) search time.
*   **Leaf Nodes**: Contain pointers to the actual Table Rows (Heap).
*   **Clustered Index**: The Leaf Nodes *ARE* the Table Rows. (Primary Key in MySQL InnoDB). Sorting by PK is free.
*   **Covering Index**: When all columns requested are in the index itself.
    *   `SELECT name FROM users WHERE age > 21` (Index on `age, name`).
    *   *Benefit*: **Zero Table Lookups**. Ultra fast.

## 4. Query Planner (EXPLAIN ANALYZE)
Before running, the DB optimizes the path.
*   `EXPLAIN ANALYZE SELECT ...`
*   **Scan Types**:
    *   **Seq Scan (Sequential)**: Reads every row. (BAD for large tables).
    *   **Index Scan**: Uses B-Tree. (GOOD).
    *   **Bitmap Heap Scan**: Uses Index to find locations, then visits table. (OK).
*   **Joins**:
    *   **Nested Loop**: For small datasets. O(N*M).
    *   **Hash Join**: Builds hash table of smaller table. O(N+M). Good for large datasets.

## 5. ACID Tuning (PostgreSQL)
*   `fsync`: Ensure data hits physical disk. Turning off is fast but dangerous (Data loss on power cut).
*   `autovacuum`: Background process that cleans up "Dead Tuples" (Deleted rows). If this lags, tables get bloated and slow.
