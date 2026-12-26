<!-- solved:problem:v1 -->

# [1. Two Sum](https://leetcode.com/problems/two-sum/)

![Easy](https://img.shields.io/badge/Easy-16856a)

**Topics** · Array · Hash Table

## Description

You are given an array of integers `nums` and an integer `target`, return *indices of the two numbers such that they add up to `target`*.

You may assume that each input would have ***exactly* one solution**, and you may not use the *same* element twice.

You can return the answer in any order.

**Example 1:**

**Input:** `nums = [2,7,11,15], target = 9`

**Output:** `[0,1]`

**Explanation:**

The sum of `nums[0]` and `nums[1]` is `2 + 7 = 9`, which equals the target. Therefore, the indices `[0, 1]` are returned.

**Example 2:**

**Input:** `nums = [3,2,4], target = 6`

**Output:** `[1,2]`

**Explanation:**

The sum of `nums[1]` and `nums[2]` is `2 + 4 = 6`, which equals the target. Therefore, the indices `[1, 2]` are returned.

**Example 3:**

**Input:** `nums = [3,3], target = 6`

**Output:** `[0,1]`

**Explanation:**

The sum of `nums[0]` and `nums[1]` is `3 + 3 = 6`, which equals the target. Therefore, the indices `[0, 1]` are returned.

**Constraints:**

- `2 <= nums.length <= 10^4`
- `-10^9 <= nums[i] <= 10^9`
- `-10^9 <= target <= 10^9`
- **Only one valid answer exists.**

**Follow-up:** Can you come up with an algorithm that is less than `O(n^2)` time complexity?

<details>
<summary>Hints (3)</summary>

**Hint 1**

A really brute force way would be to search for all possible pairs of numbers but that would be too slow. Again, it's best to try out brute force solutions just for completeness. It is from these brute force solutions that you can come up with optimizations.

**Hint 2**

So, if we fix one of the numbers, say `x`, we have to scan the entire array to find the next number `y` which is `value - x` where value is the input parameter. Can we change our array somehow so that this search becomes faster?

**Hint 3**

The second train of thought is, without changing the array, can we use additional space somehow? Like maybe a hash map to speed up the search?

</details>

## Accepted submissions

| Date (IST) | Language | Runtime | Beats | Memory | Beats |
| --- | --- | ---: | ---: | ---: | ---: |
| [2026-06-30 15:23:34](https://leetcode.com/problems/two-sum/submissions/2051058973/) | [Java](./solution.java) | 37 ms | 39.86% | 46.8 MB | 12.73% |

<!-- data:W3siZGF0ZSI6IjIwMjYtMDYtMzBUMDk6NTM6MzQuMDAwWiIsIm1lbW9yeSI6IjQ2LjggTUIiLCJtZW1vcnlQZXJjZW50aWxlIjoxMi43MzExOTk5OTk5OTk5NzMsInJ1bnRpbWUiOiIzNyBtcyIsInJ1bnRpbWVQZXJjZW50aWxlIjozOS44NjAyOTk5OTk5OTk5OCwiZmlsZSI6InNvbHV0aW9uLmphdmEiLCJpZCI6MjA1MTA1ODk3MywibGFuZ3VhZ2UiOiJqYXZhIiwiZGlnZXN0IjoiNzRhNWEzMDhmMTY2ZTNlNDIyM2I0M2UzZmM3NzEwY2E5ODU2NDJjZDA2ZTdkMjE4ZTkyOWNmODRjODU2NjhhMSJ9XQ== -->

<!-- /solved:problem -->
