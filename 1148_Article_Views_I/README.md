# 1148. Article Views I

**Platform:** LeetCode

**Difficulty:** Easy

**Language:** MySQL

## Problem Link
https://leetcode.com/problems/article-views-i/

## Problem Description

Find all authors who viewed at least one of their own articles.

Return the author IDs as `id` and sort them in ascending order.

## Table: Views

| Column | Type |
|---|---|
| article_id | int |
| author_id | int |
| viewer_id | int |
| view_date | date |

## Concepts Used

- SELECT
- DISTINCT
- WHERE
- ORDER BY
- AS (Alias)

## Approach

We need to find authors who viewed their own articles.

1. Compare author_id with viewer_id.
2. If both values are equal, the author viewed their own article.
3. Use DISTINCT to remove duplicate author IDs.
4. Use AS to rename author_id as id.
5. Use ORDER BY to sort IDs in ascending order.

## SQL Solution

```sql
SELECT DISTINCT author_id AS id
FROM Views
WHERE author_id = viewer_id
ORDER BY id ASC;
```

## Explanation (Line by Line)

**1. SELECT DISTINCT author_id AS id**

Selects unique author IDs and renames the column as id.

**2. FROM Views**

Specifies the Views table.

**3. WHERE author_id = viewer_id**

Checks whether the author viewed their own article.

**4. ORDER BY id ASC**

Sorts author IDs in ascending order.

## Important Learning

- DISTINCT removes duplicate values.
- AS assigns an alias to a column.
- WHERE compares column values.
- ORDER BY sorts the output.
- ASC means ascending order.

## Learning Outcome

In this problem, I learned how to:

- Remove duplicates using DISTINCT.
- Compare two columns using WHERE.
- Rename columns using AS.
- Sort results using ORDER BY.

**Status:** Solved ✅
