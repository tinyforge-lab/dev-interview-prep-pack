# SQL CHEAT SHEET: Developer Interviews & Daily Work

## 1. JOIN Types (Set Theory Visualization)

**Assumptions:** Table A (Left), Table B (Right). `ON` condition matches keys.

### INNER JOIN
Returns records with matching values in **both** tables.
```text
      Set A              Set B
     ________           ________
    |   / \  |         |       |
    |  / A  \|         |   B   |
    | /______\|        |________|
    |   \  X /|        |       |
    |    \ /  |        |       |
    |     \/  |        |       |
    |____X____|________X_______|
         INTERSECTION (Result)
```

### LEFT OUTER JOIN
**All** records from A, matching B or NULL.
```text
      Set A              Set B
     ________           ________
    |   / \  |         |       |
    |  / A  \|         |   B   |
    | /______\|        |________|
    |   \  X  |        |       |
    |    \    |        |       |
    |     \   |        |       |
    |      \  |        |       |
    |_______\_|________|       |
    A (All)   B (Matched/Null)|
```

### FULL OUTER JOIN
**All** records from both tables. Unmatched sides show NULL.
```text
      Set A              Set B
     ________           ________
    |   / \  |         |       |
    |  / A  \|         |   B   |
    | /______\|        |________|
    |   \  X /|        |       |
    |    \__/  |       |      /|
    |          |       |     / |
    |          |       |    /  |
    |__________|       |___/___|
    A (All)           B (All)
```

### CROSS JOIN
Cartesian product. Every row in A × Every row in B. No condition.

---

## 2. GROUP BY + HAVING

**Rule:** `WHERE` filters rows **before** grouping. `HAVING` filters groups **after** aggregation.

**Use Case:** Find customers with > 5 orders where total spend > $1000.

```sql
SELECT customer_id, COUNT(*) as order_count, SUM(amount) as total_spend
FROM orders
WHERE status = 'COMPLETED'              -- Filters rows before grouping
GROUP BY customer_id                    -- Groups by customer
HAVING COUNT(*) > 5 AND SUM(amount) > 1000; -- Filters groups after aggregation
```

---

## 3. Window Functions

Applies calculations across a set of rows related to the current row **without collapsing** them (unlike GROUP BY). Syntax: `FUNCTION() OVER (PARTITION BY ... ORDER BY ...)`.

### Ranking Functions
| Function | Behavior | Example Result |
| :--- | :--- | :--- |
| `ROW_NUMBER()` | Unique 1, 2, 3... regardless of ties. | 1, 2, 3 |
| `RANK()` | Skips numbers on ties (gaps). | 1, 1, 3 |
| `DENSE_RANK()` | No gaps on ties. | 1, 1, 2 |

**Example: Top N per Category**
```sql
SELECT * FROM (
    SELECT 
        product_name, 
        category, 
        price,
        ROW_NUMBER() OVER (PARTITION BY category ORDER BY price DESC) as rn
    FROM products
) ranked
WHERE rn <= 3; -- Get top 3 most expensive per category
```

### LAG / LEAD (Time Series Analysis)
Access previous/next row values. Essential for calculating differences or running totals without self-joins.

```sql
SELECT 
    transaction_date,
    amount,
    amount - LAG(amount) OVER (ORDER BY transaction_date) as diff_from_prev
FROM transactions;
```

### SUM OVER PARTITION (Running Totals)
Accumulates values within a window rather than collapsing to one row.

```sql
SELECT 
    date,
    sales,
    SUM(sales) OVER (ORDER BY date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) as running_total
FROM daily_sales;
```

---

## 4. CTEs (Common Table Expressions)

Improves readability and allows recursive logic. Defined with `WITH`.

### Standard CTE
```sql
WITH active_users AS (
    SELECT id, name FROM users WHERE last_login > NOW() - INTERVAL '30 days'
), 
user_orders AS (
    SELECT user_id, SUM(amount) as total_spent FROM orders GROUP BY user_id
)
SELECT a.name, u.total_spent
FROM active_users a
JOIN user_orders u ON a.id = u.user_id;
```

### Recursive CTEs
Must have: **Anchor Member** (base case) + **Recursive Member** (references itself). Max recursion depth applies.

**Use Case:** Organizational Hierarchy (Manager ID points to Parent ID).

```sql
WITH RECURSIVE hierarchy AS (
    -- Anchor: Start with top-level manager
    SELECT id, name, manager_id, 1 as level
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    -- Recursive: Join children
    SELECT e.id, e.name, e.manager_id, h.level + 1
    FROM employees e
    INNER JOIN hierarchy h ON e.manager_id = h.id
)
SELECT * FROM hierarchy WHERE level <= 5;
```

---

## 5. Subqueries vs JOINs Performance

**Modern Optimizers:** Postgres/MySQL optimizers usually rewrite subqueries into joins automatically.
**General Rule:** Prefer `JOIN` for readability and flexibility unless using EXISTS (anti-join).

| Approach | Syntax | Best For |
| :--- | :--- | :--- |
| **IN Subquery** | `WHERE id IN (SELECT id FROM ...)` | Small result sets, simple filtering. Slower on large datasets than JOINs usually. |
| **EXISTS** | `WHERE EXISTS (SELECT 1 FROM ...)` | Large datasets. Stops searching once a match is found (**Semi-Join**). |
| **JOIN** | `FROM A JOIN B ON ...` | Retrieving columns from both tables. Generally preferred for explicit logic. |

**Optimization Tip:** For "Check if exists" without needing data, use `EXISTS`. For "Get matching rows", use `LEFT JOIN ... WHERE null`.

```sql
-- Anti-Join: Users with NO orders (Faster than NOT IN on large sets)
SELECT u.* 
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
WHERE o.user_id IS NULL;
```

---

## 6. Index Types & Strategy

**B-Tree:** Default. Good for equality (`=`), ranges (`>`, `<`), sorting, DISTINCT.
**Hash:** Equality only (`=`). Faster B-Tree lookups but no range support or ordering.
**GIN (Generalized Inverted):** PostgreSQL specific. JSONB arrays, full-text search, array containment.
**GiST:** Geospatial data, ranges, approximate searches.
**BRIN:** Massive tables with naturally ordered columns (e.g., timestamps). Low overhead.

### Covering Indexes
Include non-key columns in the index to allow **Index Only Scans**.
```sql
-- Base Index
CREATE INDEX idx_user_email ON users(email);

-- Covering Index (Postgres)
CREATE INDEX idx_users_covering ON users(id, email) INCLUDE (name, status);
-- Allows query to be satisfied entirely from the index without touching heap.
```

### When NOT to index:
1.  Small tables (< 200 rows).
2.  Columns with high cardinality but low usage in WHERE/JOINs.
3.  Frequently updated columns (write overhead).

---

## 7. Reading EXPLAIN / ANALYZE

Run `EXPLAIN ANALYZE <query>;`. Do not trust `Cost` alone; look at actual `Rows` and `Time`.

**Key Metrics:**
*   **Seq Scan:** Full table scan. Bad for large tables unless filtering >10-20% of rows.
*   **Index Scan:** Reading index then table (heap). Good for selective queries.
*   **Bitmap Heap Scan:** Uses bitmap to find pages, good for multiple indexes.
*   **Join Method:** Nested Loop (good if outer is small), Hash Join (good for large equi-joins), Merge Join (requires sorting).

**Example Output Analysis:**
```text
Seq Scan on orders  (cost=0.00..50.23 rows=1 width=64) 
   -> Filter: user_id = 5
   -> Actual time=0.50..2.10 rows=1 loops=1
```
*Diagnosis:* `Seq Scan` on large table for specific ID implies missing Index on `user_id`.

---

## 8. Query Optimization Tips

1.  **Avoid SELECT ***:** Only pull needed columns (reduces I/O).
2.  **SARGable Queries:** Avoid functions on indexed columns in WHERE clauses.
    *   ❌ `WHERE DATE(created_at) = '2023-01-01'` (Breaks index usage)
    *   ✅ `WHERE created_at >= '2023-01-01' AND created_at < '2023-01-02'`
3.  **Pagination:** Avoid `OFFSET 10000`. Use Keyset Pagination (Seek Method).
    ```sql
    -- Good
    WHERE id > last_seen_id ORDER BY id LIMIT 10;
    -- Bad
    WHERE ... ORDER BY id LIMIT 10 OFFSET 10000;
    ```
4.  **Update Statistics:** Run `ANALYZE table_name;` after bulk loads so optimizer has accurate row counts.
5.  **Connection Pooling:** Use PgBouncer to handle connection overhead in high-concurrency apps.

---

## 9. Transactions & Isolation Levels

**ACID Properties:** Atomicity, Consistency, Isolation, Durability.

**Standard Block:**
```sql
BEGIN; -- or START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT; --