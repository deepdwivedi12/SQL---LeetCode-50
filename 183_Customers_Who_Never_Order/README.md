# 183. Customers Who Never Order

**LeetCode Problem:** [Customers Who Never Order](https://leetcode.com/problems/customers-who-never-order/)

## Problem Description

We are given two tables: `Customers` and `Orders`.

Our task is to find the names of customers who have never placed an order.

## SQL Concepts Used

- `SELECT`
- `FROM`
- `WHERE`
- `NOT IN`
- Subquery

## Approach

1. Get customer IDs from the Orders table.
2. Use `NOT IN` to find IDs that are not present in the Orders table.
3. Display the names of those customers.

## SQL Query

```sql
SELECT name AS Customers
FROM Customers
WHERE id NOT IN (
    SELECT customerId
    FROM Orders
);
```

## Line-by-Line Explanation

- `SELECT name AS Customers`: Displays customer names with the output column named Customers.
- `FROM Customers`: Gets records from the Customers table.
- `WHERE id NOT IN`: Filters customers whose IDs are not in the given list.
- `SELECT customerId FROM Orders`: Gets IDs of customers who have placed orders.

## Learning Outcome

Learned how to use `NOT IN` and a subquery to find records that are not present in another table.

## Status

**Solved** ✅
