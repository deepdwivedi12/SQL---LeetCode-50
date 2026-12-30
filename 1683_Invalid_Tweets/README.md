# 1683. Invalid Tweets

**Platform:** LeetCode

**Difficulty:** Easy

**Language:** MySQL

## Problem Link
https://leetcode.com/problems/invalid-tweets/

## Problem Description

Find the IDs of invalid tweets.

A tweet is considered invalid if the number of characters in its content is strictly greater than 15.

## Table: Tweets

| Column | Type |
|---|---|
| tweet_id | int |
| content | varchar |

## Concepts Used

- SELECT
- FROM
- WHERE
- CHAR_LENGTH()
- Comparison Operator (>)

## Approach

We need to find tweets whose content contains more than 15 characters.

To solve this problem:

1. Select the tweet_id column.
2. Retrieve records from the Tweets table.
3. Use CHAR_LENGTH() to calculate the number of characters in the content.
4. Apply the condition greater than 15 to find invalid tweets.

## SQL Solution

```sql
SELECT tweet_id
FROM Tweets
WHERE CHAR_LENGTH(content) > 15;
```

## Explanation (Line by Line)

**1. SELECT tweet_id**

Retrieves the IDs of tweets.

**2. FROM Tweets**

Specifies the Tweets table.

**3. WHERE CHAR_LENGTH(content) > 15**

Checks the character length of each tweet and selects only those with more than 15 characters.

## Important Learning

- CHAR_LENGTH() counts the number of characters in a string.
- LENGTH() counts the number of bytes.
- The greater than (>) operator checks whether a value exceeds 15.
- WHERE filters records based on a condition.

## Learning Outcome

In this problem, I learned how to:

- Retrieve specific columns using SELECT.
- Filter records using WHERE.
- Calculate string length using CHAR_LENGTH().
- Apply comparison operators.

**Status:** Solved ✅
