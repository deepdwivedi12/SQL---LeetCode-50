# 584. Find Customer Referee

**Platform:** LeetCode

**Difficulty:** Easy

**Language:** MySQL

## Problem Link
https://leetcode.com/problems/find-customer-referee/

## Problem Description
Find the names of customers who were not referred by the customer with ID 2.

## Table: Customer

| Column | Type |
|---|---|
| id | int |
| name | varchar |
| referee_id | int |

## Concepts Used
- SELECT
- FROM
- WHERE
- OR
- IS NULL

## Approach

We need to find customers who were not referred by customer ID 2.

There are two conditions:

1. `referee_id != 2` – Select customers whose referee ID is not 2.
2. `referee_id IS NULL` – Also include customers who do not have any referee.

We use the OR operator because either condition can be true.

## SQL Solution

```sql
SELECT name
FROM Customer
WHERE referee_id != 2
OR referee_id IS NULL;
```

## Explanation (Line by Line)

**1. SELECT name**

Retrieves the names of customers.

**2. FROM Customer**

Specifies the Customer table.

**3. WHERE referee_id != 2**

Filters customers who were not referred by customer ID 2.

**4. OR referee_id IS NULL**

Includes customers who have no referee assigned.

## Important Learning

In SQL, NULL cannot be compared using `= NULL` or `!= NULL`.

We use:
- `IS NULL`
- `IS NOT NULL`

## Learning Outcome

In this problem, I learned how to:
- Retrieve specific columns using SELECT.
- Filter records using WHERE.
- Use OR for multiple conditions.
- Handle NULL values using IS NULL.

**Status:** Solved ✅
