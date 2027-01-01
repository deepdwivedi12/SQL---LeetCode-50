# 1527. Patients With a Condition

**LeetCode Problem:** [Patients With a Condition](https://leetcode.com/problems/patients-with-a-condition/)

## Problem Description

We are given a Patients table containing patient details.

Our task is to find patients who have a condition code starting with `DIAB1`.

## SQL Concepts Used

- `SELECT`
- `WHERE`
- `LIKE`
- `OR`

## Approach

1. Select all columns from the Patients table.
2. Use `LIKE` to search for the condition code `DIAB1`.
3. Check whether the condition starts with `DIAB1` or contains it after a space.
4. Use `OR` to combine both conditions.

## SQL Query

```sql
SELECT *
FROM Patients
WHERE conditions LIKE 'DIAB1%'
   OR conditions LIKE '% DIAB1%';
```

## Line-by-Line Explanation

- `SELECT *`: Selects all columns.
- `FROM Patients`: Gets data from the Patients table.
- `WHERE`: Filters records based on a condition.
- `LIKE 'DIAB1%'`: Finds conditions starting with `DIAB1`.
- `LIKE '% DIAB1%'`: Finds `DIAB1` after a space.
- `OR`: Returns records matching either condition.

## Learning Outcome

Learned how to filter records using `LIKE`, wildcards (`%`), and the `OR` operator.

## Status

**Solved** ✅
