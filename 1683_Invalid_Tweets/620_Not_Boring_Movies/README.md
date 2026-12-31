# 620. Not Boring Movies

**Platform:** LeetCode

**Difficulty:** Easy

**Language:** MySQL

## Problem Link
https://leetcode.com/problems/not-boring-movies/

## Problem Description

Find all movies with an odd-numbered ID and a description that is not boring.

Return the results sorted by rating in descending order.

## Table: Cinema

| Column | Type |
|---|---|
| id | int |
| movie | varchar |
| description | varchar |
| rating | float |

## Concepts Used

- SELECT
- FROM
- WHERE
- MOD()
- AND
- Not Equal (!=)
- ORDER BY DESC

## Approach

We need to find movies that satisfy two conditions:

1. Movie ID must be an odd number.
2. Movie description must not be 'boring'.

After filtering the movies, we need to sort them by rating from highest to lowest.

## SQL Solution

```sql
SELECT *
FROM Cinema
WHERE MOD(id, 2) = 1
AND description != 'boring'
ORDER BY rating DESC;
```

## Explanation (Line by Line)

**1. SELECT \***

Retrieves all columns from the Cinema table.

**2. FROM Cinema**

Specifies the Cinema table.

**3. WHERE MOD(id, 2) = 1**

MOD() calculates the remainder. If the remainder is 1, the ID is an odd number.

**4. AND description != 'boring'**

Selects only movies whose description is not boring.

**5. ORDER BY rating DESC**

Sorts movies by rating in descending order, from highest to lowest.

## Important Learning

- MOD() calculates the remainder.
- MOD(id, 2) = 1 identifies odd numbers.
- != means not equal to.
- AND requires both conditions to be true.
- DESC sorts data in descending order.

## Learning Outcome

In this problem, I learned how to:

- Check odd numbers using MOD().
- Apply multiple conditions using AND.
- Filter unwanted values using !=.
- Sort records using ORDER BY DESC.

**Status:** Solved ✅
