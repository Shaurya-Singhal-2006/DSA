<!-- solved:problem:v1 -->

# [2235. Add Two Integers](https://leetcode.com/problems/add-two-integers/)

![Easy](https://img.shields.io/badge/Easy-16856a)

**Topics** · Math

## Description

Given two integers `num1` and `num2`, return *the **sum** of the two integers*.  

**Example 1:**

```
Input: num1 = 12, num2 = 5
Output: 17
Explanation: num1 is 12, num2 is 5, and their sum is 12 + 5 = 17, so 17 is returned.
```

**Example 2:**

```
Input: num1 = -10, num2 = 4
Output: -6
Explanation: num1 + num2 = -6, so -6 is returned.
```

**Constraints:**

- `-100 <= num1, num2 <= 100`

## Accepted submissions

| Date (IST) | Language | Runtime | Beats | Memory | Beats |
| --- | --- | ---: | ---: | ---: | ---: |
| [2026-12-26 23:00:26](https://leetcode.com/problems/add-two-integers/submissions/2225355635/) | [Java](./solution.java) | 1 ms | 10.03% | 41.9 MB | 17.47% |
| [2026-12-26 22:50:47](https://leetcode.com/problems/add-two-integers/submissions/2225349034/) | [Java](./submissions/2225349034/solution.java) | 0 ms | 100.00% | 41.8 MB | 33.02% |
| [2026-12-26 22:50:27](https://leetcode.com/problems/add-two-integers/submissions/2225348780/) | [Java](./solution.java) | 0 ms | 100.00% | 41.5 MB | 91.13% |
| [2026-12-26 22:35:41](https://leetcode.com/problems/add-two-integers/submissions/2225338659/) | [Java](./submissions/2225338659/solution.java) | 0 ms | 100.00% | 41.4 MB | 91.13% |
| [2026-06-30 04:34:09](https://leetcode.com/problems/add-two-integers/submissions/2050559383/) | [Java](./submissions/2050559383/solution.java) | 0 ms | 100.00% | 42.1 MB | 6.81% |
| [2026-06-29 16:04:32](https://leetcode.com/problems/add-two-integers/submissions/2049938497/) | [Java](./submissions/2049938497/solution.java) | 0 ms | 100.00% | 41.9 MB | 17.47% |

<!-- data:W3siZGF0ZSI6IjIwMjYtMTItMjZUMTc6MzA6MjYuMDAwWiIsInJ1bnRpbWUiOiIxIG1zIiwibWVtb3J5IjoiNDEuOSBNQiIsInJ1bnRpbWVQZXJjZW50aWxlIjoxMC4wMjg0MDAwMDAwMDAwMDUsIm1lbW9yeVBlcmNlbnRpbGUiOjE3LjQ3MDg5OTk5OTk5OTk4LCJmaWxlIjoic29sdXRpb24uamF2YSIsImlkIjoyMjI1MzU1NjM1LCJsYW5ndWFnZSI6ImphdmEifSx7ImRhdGUiOiIyMDI2LTEyLTI2VDE3OjIwOjQ3LjAwMFoiLCJtZW1vcnkiOiI0MS44IE1CIiwibWVtb3J5UGVyY2VudGlsZSI6MzMuMDE1Mzk5OTk5OTk5OTgsInJ1bnRpbWUiOiIwIG1zIiwicnVudGltZVBlcmNlbnRpbGUiOjEwMCwiZmlsZSI6InNvbHV0aW9uLmphdmEiLCJpZCI6MjIyNTM0OTAzNCwibGFuZ3VhZ2UiOiJqYXZhIiwiZGlnZXN0IjoiZWJjMmE4YTcxM2NhY2RkNTg4MTM3NGZhNTM5ZmIxZmJjMjBlNDQ5NjNjYTRmMzRjMGEyNGI5ZDBmOWIwZDMxOSIsInNuYXBzaG90Ijoic3VibWlzc2lvbnMvMjIyNTM0OTAzNC9zb2x1dGlvbi5qYXZhIn0seyJkYXRlIjoiMjAyNi0xMi0yNlQxNzoyMDoyNy4wMDBaIiwicnVudGltZSI6IjAgbXMiLCJtZW1vcnkiOiI0MS41IE1CIiwicnVudGltZVBlcmNlbnRpbGUiOjEwMCwibWVtb3J5UGVyY2VudGlsZSI6OTEuMTI3NCwiZmlsZSI6InNvbHV0aW9uLmphdmEiLCJpZCI6MjIyNTM0ODc4MCwibGFuZ3VhZ2UiOiJqYXZhIn0seyJkYXRlIjoiMjAyNi0xMi0yNlQxNzowNTo0MS4wMDBaIiwibWVtb3J5IjoiNDEuNCBNQiIsIm1lbW9yeVBlcmNlbnRpbGUiOjkxLjEyNzQsInJ1bnRpbWUiOiIwIG1zIiwicnVudGltZVBlcmNlbnRpbGUiOjEwMCwiZmlsZSI6InNvbHV0aW9uLmphdmEiLCJpZCI6MjIyNTMzODY1OSwibGFuZ3VhZ2UiOiJqYXZhIiwiZGlnZXN0IjoiZWJjMmE4YTcxM2NhY2RkNTg4MTM3NGZhNTM5ZmIxZmJjMjBlNDQ5NjNjYTRmMzRjMGEyNGI5ZDBmOWIwZDMxOSIsInNuYXBzaG90Ijoic3VibWlzc2lvbnMvMjIyNTMzODY1OS9zb2x1dGlvbi5qYXZhIn0seyJkYXRlIjoiMjAyNi0wNi0yOVQyMzowNDowOS4wMDBaIiwibWVtb3J5IjoiNDIuMSBNQiIsIm1lbW9yeVBlcmNlbnRpbGUiOjYuODEzNzk5OTk5OTk5OTc5LCJydW50aW1lIjoiMCBtcyIsInJ1bnRpbWVQZXJjZW50aWxlIjoxMDAsImZpbGUiOiJzb2x1dGlvbi5qYXZhIiwiaWQiOjIwNTA1NTkzODMsImxhbmd1YWdlIjoiamF2YSIsImRpZ2VzdCI6IjYzMTA0ZmRlNDNjODhjNTIzYjk2YWFmMWY2YTIzOGVkMGUxMDBhMmEzMzBjZmVjMTQ2N2YxYTMyMzM4MmJiMTAiLCJzbmFwc2hvdCI6InN1Ym1pc3Npb25zLzIwNTA1NTkzODMvc29sdXRpb24uamF2YSJ9LHsiZGF0ZSI6IjIwMjYtMDYtMjlUMTA6MzQ6MzIuMDAwWiIsIm1lbW9yeSI6IjQxLjkgTUIiLCJtZW1vcnlQZXJjZW50aWxlIjoxNy40NzA4OTk5OTk5OTk5OCwicnVudGltZSI6IjAgbXMiLCJydW50aW1lUGVyY2VudGlsZSI6MTAwLCJmaWxlIjoic29sdXRpb24uamF2YSIsImlkIjoyMDQ5OTM4NDk3LCJsYW5ndWFnZSI6ImphdmEiLCJkaWdlc3QiOiJlYmMyYThhNzEzY2FjZGQ1ODgxMzc0ZmE1MzlmYjFmYmMyMGU0NDk2M2NhNGYzNGMwYTI0YjlkMGY5YjBkMzE5Iiwic25hcHNob3QiOiJzdWJtaXNzaW9ucy8yMDQ5OTM4NDk3L3NvbHV0aW9uLmphdmEifV0= -->

<!-- /solved:problem -->
