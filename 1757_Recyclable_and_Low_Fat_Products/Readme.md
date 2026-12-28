# 1757. Recyclable and Low Fat Products

**Platform:** LeetCode  
**Difficulty:** Easy  
**Language:** MySQL

## Problem Link
https://leetcode.com/problems/recyclable-and-low-fat-products/

## Problem Description
Write a solution to find the IDs of products that are both low fat and recyclable.

## Table: Products

| Column | Type |
|---|---|
| product_id | int |
| low_fats | enum |
| recyclable | enum |

## Concepts Used
- SELECT
- FROM
- WHERE
- AND

## Approach

We need to find products that satisfy two conditions:

1. The product must be low fat (`low_fats = 'Y'`).
2. The product must be recyclable (`recyclable = 'Y'`).

Both conditions must be true to select a product.

## SQL Solution

```sql
SELECT product_id
FROM Products
WHERE low_fats = 'Y'
AND recyclable = 'Y';
```

## Explanation (Line by Line)

**1. SELECT product_id**

Retrieves the product ID from the table.

**2. FROM Products**

Specifies the Products table from which we want to retrieve data.

**3. WHERE low_fats = 'Y'**

Filters products that are low fat.

**4. AND recyclable = 'Y'**

Checks that the products are also recyclable.

The AND operator ensures that both conditions must be true.

## Expected Output

| product_id |
|---|
| 1 |
| 3 |

## Learning Outcome

In this problem, I learned how to:
- Retrieve specific columns using SELECT.
- Filter records using WHERE.
- Apply multiple conditions using AND.

**Status:** Solved ✅
