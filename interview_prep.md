# Data Analytics Interview Preparation — Daniel Nyongesa

This document covers answers to five core data analytics technical questions and two behavioral stories structured using the **STAR** method (**Situation, Task, Action, Result**), grounded in hands-on analytics and engineering projects.

---

## Part 1: Technical Questions

### 1. Explain a `LEFT JOIN` and when you would use it instead of an `INNER JOIN`
A **`LEFT JOIN`** returns **all rows from the left (first) table** and the matching rows from the right (second) table. When there is no match in the right table, columns from the right table are returned as `NULL`. By contrast, an **`INNER JOIN`** returns **only rows that have a match in both tables**, dropping unmatched records from the left table.

* **When to use a `LEFT JOIN`:**
  * **Completeness & data quality audits:** When you want every user, order, or record from your base table regardless of whether a related event occurred—such as listing all registered users alongside their transactions so inactive users (`NULL` transaction fields) are still counted and diagnosed.
  * **Detecting missing or orphaned relationships:** Filtering `WHERE right_table.id IS NULL` (`anti-join` pattern) to find records missing lookup attributes, experiment assignments, or follow-up events.
  * **Preserving denominators:** Calculating conversion or retention rates where the denominator must include users who did not convert or return.

```sql
SELECT
    u.user_id,
    u.signup_date,
    COUNT(t.txn_id) AS txn_count,
    COALESCE(SUM(t.amount), 0) AS total_spend
FROM users u
LEFT JOIN transactions t
    ON u.user_id = t.user_id
GROUP BY u.user_id, u.signup_date;