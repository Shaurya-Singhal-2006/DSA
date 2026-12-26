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
| [2026-12-26 22:58:56](https://leetcode.com/problems/add-two-integers/submissions/2225354586/) | [Java](./submissions/2225354586/solution.java) | 0 ms | 100.00% | 41.3 MB | 95.21% |
| [2026-12-26 22:54:34](https://leetcode.com/problems/add-two-integers/submissions/2225351632/) | [Java](./submissions/2225351632/solution.java) | 1 ms | 10.03% | 41.7 MB | 51.49% |
| [2026-12-26 22:50:47](https://leetcode.com/problems/add-two-integers/submissions/2225349034/) | [Java](./submissions/2225349034/solution.java) | 0 ms | 100.00% | 41.8 MB | 33.02% |
| [2026-12-26 22:50:27](https://leetcode.com/problems/add-two-integers/submissions/2225348780/) | [Java](./solution.java) | 0 ms | 100.00% | 41.5 MB | 91.13% |
| [2026-12-26 22:35:41](https://leetcode.com/problems/add-two-integers/submissions/2225338659/) | [Java](./submissions/2225338659/solution.java) | 0 ms | 100.00% | 41.4 MB | 91.13% |
| [2026-06-30 04:34:09](https://leetcode.com/problems/add-two-integers/submissions/2050559383/) | [Java](./submissions/2050559383/solution.java) | 0 ms | 100.00% | 42.1 MB | 6.81% |
| [2026-06-29 16:04:32](https://leetcode.com/problems/add-two-integers/submissions/2049938497/) | [Java](./submissions/2049938497/solution.java) | 0 ms | 100.00% | 41.9 MB | 17.47% |

<!-- data:W3siZGF0ZSI6IjIwMjYtMTItMjZUMTc6MzA6MjYuMDAwWiIsInJ1bnRpbWUiOiIxIG1zIiwibWVtb3J5IjoiNDEuOSBNQiIsInJ1bnRpbWVQZXJjZW50aWxlIjoxMC4wMjg0MDAwMDAwMDAwMDUsIm1lbW9yeVBlcmNlbnRpbGUiOjE3LjQ3MDg5OTk5OTk5OTk4LCJmaWxlIjoic29sdXRpb24uamF2YSIsImlkIjoyMjI1MzU1NjM1LCJsYW5ndWFnZSI6ImphdmEifSx7ImRhdGUiOiIyMDI2LTEyLTI2VDE3OjI4OjU2LjAwMFoiLCJtZW1vcnkiOiI0MS4zIE1CIiwibWVtb3J5UGVyY2VudGlsZSI6OTUuMjEzNzk5OTk5OTk5OTksInJ1bnRpbWUiOiIwIG1zIiwicnVudGltZVBlcmNlbnRpbGUiOjEwMCwiZmlsZSI6InNvbHV0aW9uLmphdmEiLCJpZCI6MjIyNTM1NDU4NiwibGFuZ3VhZ2UiOiJqYXZhIiwiZGlnZXN0IjoiZWJjMmE4YTcxM2NhY2RkNTg4MTM3NGZhNTM5ZmIxZmJjMjBlNDQ5NjNjYTRmMzRjMGEyNGI5ZDBmOWIwZDMxOSIsInNuYXBzaG90Ijoic3VibWlzc2lvbnMvMjIyNTM1NDU4Ni9zb2x1dGlvbi5qYXZhIn0seyJkYXRlIjoiMjAyNi0xMi0yNlQxNzoyNDozNC4wMDBaIiwibWVtb3J5IjoiNDEuNyBNQiIsIm1lbW9yeVBlcmNlbnRpbGUiOjUxLjQ5MDM5OTk5OTk5OTk4LCJydW50aW1lIjoiMSBtcyIsInJ1bnRpbWVQZXJjZW50aWxlIjoxMC4wMjg0MDAwMDAwMDAwMDUsImZpbGUiOiJzb2x1dGlvbi5qYXZhIiwiaWQiOjIyMjUzNTE2MzIsImxhbmd1YWdlIjoiamF2YSIsImRpZ2VzdCI6IjMxOTIxNWU1YTE5Yzk2Y2JhOTc3MTFiOWZhYTBkZjRkY2Q2Mzk0NzNkMmU5MDgzZGIzZGRlNWU1MzdiMjM2NmIiLCJzbmFwc2hvdCI6InN1Ym1pc3Npb25zLzIyMjUzNTE2MzIvc29sdXRpb24uamF2YSJ9LHsiZGF0ZSI6IjIwMjYtMTItMjZUMTc6MjA6NDcuMDAwWiIsIm1lbW9yeSI6IjQxLjggTUIiLCJtZW1vcnlQZXJjZW50aWxlIjozMy4wMTUzOTk5OTk5OTk5OCwicnVudGltZSI6IjAgbXMiLCJydW50aW1lUGVyY2VudGlsZSI6MTAwLCJmaWxlIjoic29sdXRpb24uamF2YSIsImlkIjoyMjI1MzQ5MDM0LCJsYW5ndWFnZSI6ImphdmEiLCJkaWdlc3QiOiJlYmMyYThhNzEzY2FjZGQ1ODgxMzc0ZmE1MzlmYjFmYmMyMGU0NDk2M2NhNGYzNGMwYTI0YjlkMGY5YjBkMzE5Iiwic25hcHNob3QiOiJzdWJtaXNzaW9ucy8yMjI1MzQ5MDM0L3NvbHV0aW9uLmphdmEifSx7ImRhdGUiOiIyMDI2LTEyLTI2VDE3OjIwOjI3LjAwMFoiLCJydW50aW1lIjoiMCBtcyIsIm1lbW9yeSI6IjQxLjUgTUIiLCJydW50aW1lUGVyY2VudGlsZSI6MTAwLCJtZW1vcnlQZXJjZW50aWxlIjo5MS4xMjc0LCJmaWxlIjoic29sdXRpb24uamF2YSIsImlkIjoyMjI1MzQ4NzgwLCJsYW5ndWFnZSI6ImphdmEifSx7ImRhdGUiOiIyMDI2LTEyLTI2VDE3OjA1OjQxLjAwMFoiLCJtZW1vcnkiOiI0MS40IE1CIiwibWVtb3J5UGVyY2VudGlsZSI6OTEuMTI3NCwicnVudGltZSI6IjAgbXMiLCJydW50aW1lUGVyY2VudGlsZSI6MTAwLCJmaWxlIjoic29sdXRpb24uamF2YSIsImlkIjoyMjI1MzM4NjU5LCJsYW5ndWFnZSI6ImphdmEiLCJkaWdlc3QiOiJlYmMyYThhNzEzY2FjZGQ1ODgxMzc0ZmE1MzlmYjFmYmMyMGU0NDk2M2NhNGYzNGMwYTI0YjlkMGY5YjBkMzE5Iiwic25hcHNob3QiOiJzdWJtaXNzaW9ucy8yMjI1MzM4NjU5L3NvbHV0aW9uLmphdmEifSx7ImRhdGUiOiIyMDI2LTA2LTI5VDIzOjA0OjA5LjAwMFoiLCJtZW1vcnkiOiI0Mi4xIE1CIiwibWVtb3J5UGVyY2VudGlsZSI6Ni44MTM3OTk5OTk5OTk5NzksInJ1bnRpbWUiOiIwIG1zIiwicnVudGltZVBlcmNlbnRpbGUiOjEwMCwiZmlsZSI6InNvbHV0aW9uLmphdmEiLCJpZCI6MjA1MDU1OTM4MywibGFuZ3VhZ2UiOiJqYXZhIiwiZGlnZXN0IjoiNjMxMDRmZGU0M2M4OGM1MjNiOTZhYWYxZjZhMjM4ZWQwZTEwMGEyYTMzMGNmZWMxNDY3ZjFhMzIzMzgyYmIxMCIsInNuYXBzaG90Ijoic3VibWlzc2lvbnMvMjA1MDU1OTM4My9zb2x1dGlvbi5qYXZhIn0seyJkYXRlIjoiMjAyNi0wNi0yOVQxMDozNDozMi4wMDBaIiwibWVtb3J5IjoiNDEuOSBNQiIsIm1lbW9yeVBlcmNlbnRpbGUiOjE3LjQ3MDg5OTk5OTk5OTk4LCJydW50aW1lIjoiMCBtcyIsInJ1bnRpbWVQZXJjZW50aWxlIjoxMDAsImZpbGUiOiJzb2x1dGlvbi5qYXZhIiwiaWQiOjIwNDk5Mzg0OTcsImxhbmd1YWdlIjoiamF2YSIsImRpZ2VzdCI6ImViYzJhOGE3MTNjYWNkZDU4ODEzNzRmYTUzOWZiMWZiYzIwZTQ0OTYzY2E0ZjM0YzBhMjRiOWQwZjliMGQzMTkiLCJzbmFwc2hvdCI6InN1Ym1pc3Npb25zLzIwNDk5Mzg0OTcvc29sdXRpb24uamF2YSJ9XQ== -->

<!-- /solved:problem -->
