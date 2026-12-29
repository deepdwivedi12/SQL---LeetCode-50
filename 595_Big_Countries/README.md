# 595. Big Countries

**Platform:** LeetCode

**Difficulty:** Easy

**Language:** MySQL

## Problem Link
https://leetcode.com/problems/big-countries/

## Problem Description

A country is considered big if:

1. It has an area of at least 3 million square kilometers.
2. OR it has a population of at least 25 million.

Write a solution to find the name, population, and area of all big countries.

## Table: World

| Column | Type |
|---|---|
| name | varchar |
| continent | varchar |
| area | int |
| population | int |
| gdp | bigint |

## Concepts Used

- SELECT
- FROM
- WHERE
- OR
- Comparison Operators (>=)

## Approach

We need to find countries that satisfy at least one of the following conditions:

1. Area must be greater than or equal to 3,000,000.
2. Population must be greater than or equal to 25,000,000.

We use the OR operator because a country can qualify by satisfying either condition.

## SQL Solution

```sql
SELECT name, population, area
FROM World
WHERE area >= 3000000
OR population >= 25000000;
```

## Explanation (Line by Line)

**1. SELECT name, population, area**

Retrieves the country name, population, and area.

**2. FROM World**

Specifies the World table from which data is retrieved.

**3. WHERE area >= 3000000**

Selects countries having an area of at least 3 million.

**4. OR population >= 25000000**

Also selects countries having a population of at least 25 million.

## Important Learning

- `>=` means greater than or equal to.
- `OR` means at least one condition must be true.
- `WHERE` filters records based on conditions.

## Learning Outcome

In this problem, I learned how to:

- Retrieve multiple columns using SELECT.
- Filter records using WHERE.
- Use OR for multiple conditions.
- Apply comparison operators such as >=.

**Status:** Solved ✅
