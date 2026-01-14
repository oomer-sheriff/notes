# SQL Command Guide

This guide covers the essential Structured Query Language (SQL) commands for managing databases, structured by "Data Definition" (Structure) and "Data Manipulation" (Content).

## 1. Data Definition Language (DDL)
Commands that define the structure of the database (Tables, Schemas).

| Command | Syntax / Example | Why use it? |
| :--- | :--- | :--- |
| `CREATE TABLE` | `CREATE TABLE users (id INT, name VARCHAR(50));` | To create a new container (table) for your data. |
| `ALTER TABLE` | `ALTER TABLE users ADD email VARCHAR(100);` | To modify an existing table structure (e.g., adding a forgotten column). |
| `DROP TABLE` | `DROP TABLE users;` | To permanently delete a table and all its data. |
| `TRUNCATE TABLE` | `TRUNCATE TABLE users;` | To empty a table completely but keep the structure. |

### Constraints (Rules)
*   **PRIMARY KEY**: Uniquely identifies each row (e.g., User ID).
*   **FOREIGN KEY**: Links to another table's Primary Key (Enforces relationships).
*   **NOT NULL**: Ensures a column cannot be empty.
*   **UNIQUE**: Ensures all values in a column are different.

---

## 2. Data Manipulation Language (DML)
Commands that manage the data *inside* the tables.

| Command | Syntax / Example | Why use it? |
| :--- | :--- | :--- |
| `INSERT` | `INSERT INTO users (name, age) VALUES ('Oomer', 25);` | To add new records to the database. |
| `UPDATE` | `UPDATE users SET age = 26 WHERE name = 'Oomer';` | To modify existing records. **Always use WHERE** or you update everything! |
| `DELETE` | `DELETE FROM users WHERE id = 1;` | To remove specific records. **Always use WHERE** or you wipe the table! |

---

## 3. Data Query Language (DQL)
Commands to retrieve data. The most common part of SQL.

### Basic Selection
| Command | Syntax / Example | Why use it? |
| :--- | :--- | :--- |
| `SELECT` | `SELECT name, age FROM users;` | To pick which columns you want to see. |
| `SELECT *` | `SELECT * FROM users;` | To see everything (all columns). |
| `DISTINCT` | `SELECT DISTINCT country FROM users;` | To remove duplicates from results. |

### Filtering (The `WHERE` Clause)
Used to narrow down results.

| Operator | Example | Description |
| :--- | :--- | :--- |
| `=` / `!=` | `WHERE age = 25` | Exact match or not equal. |
| `>` / `<` | `WHERE age > 18` | Greater than / Less than. |
| `AND` / `OR` | `WHERE age > 18 AND city = 'NY'` | Combine multiple conditions. |
| `IN` | `WHERE id IN (1, 2, 5)` | Matches any value in a list. |
| `BETWEEN` | `WHERE age BETWEEN 20 AND 30` | Matches a range. |
| `LIKE` | `WHERE name LIKE 'A%'` | Pattern matching (`%` matches anything). |
| `IS NULL` | `WHERE email IS NULL` | Finds empty matching fields. |

### Sorting & Limiting
| Command | Syntax / Example | Why use it? |
| :--- | :--- | :--- |
| `ORDER BY` | `SELECT * FROM users ORDER BY age DESC;` | To sort results (ASCending or DESCending). |
| `LIMIT` | `SELECT * FROM users LIMIT 10;` | To get only the top X results (good for paging). |

---

## 4. Advanced Aggregation
Grouping data to get insights.

| Command | Example | Why use it? |
| :--- | :--- | :--- |
| `COUNT` | `SELECT COUNT(*) FROM users;` | To count how many rows exist. |
| `SUM` / `AVG` | `SELECT AVG(price) FROM orders;` | To calculate totals or averages. |
| `GROUP BY` | `SELECT city, COUNT(*) FROM users GROUP BY city;` | To categorize data (e.g., users per city). |
| `HAVING` | `... GROUP BY city HAVING COUNT(*) > 5;` | To filter *after* grouping (WHERE doesn't work on groups). |

---

## 5. JOINS
Connecting data from multiple tables.

**Scenario**: `Users` table and `Orders` table. `Orders` has a `user_id`.

| Join Type | Description | Diagram Concept |
| :--- | :--- | :--- |
| **INNER JOIN** | Returns records that have matching values in *both* tables. | intersection only. |
| **LEFT JOIN** | Returns *all* records from the left table, and matched records from the right. | All Users, plus their Orders (if any). |
| **RIGHT JOIN** | Returns *all* records from the right table, and matched from the left. | All Orders, even if User is missing. |
| **FULL JOIN** | Returns all records when there is a match in *either* left or right. | Everything from both. |

**Example**:
```sql
SELECT users.name, orders.product
FROM users
INNER JOIN orders ON users.id = orders.user_id;
```
*Why?* To see which user bought which product.

---

## 6. Transactions
Grouping commands into a single "All or Nothing" unit.

| Command | Description | Why use it? |
| :--- | :--- | :--- |
| `BEGIN` | Starts a new transaction. | Start of a safe block. |
| `COMMIT` | Saves all changes made since `BEGIN`. | "I am sure, make it permanent." |
| `ROLLBACK` | Undoes all changes since `BEGIN`. | "Something went wrong, undo everything!" |
