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
| [2026-12-26 23:02:01](https://leetcode.com/problems/add-two-integers/submissions/2225356750/) | [Java](./solution.java) | 0 ms | 100.00% | 41.8 MB | 33.02% |
| [2026-12-26 23:00:26](https://leetcode.com/problems/add-two-integers/submissions/2225355635/) | [Java](./solution.java) | 1 ms | 10.03% | 41.9 MB | 17.47% |
| [2026-12-26 22:58:56](https://leetcode.com/problems/add-two-integers/submissions/2225354586/) | [Java](./submissions/2225354586/solution.java) | 0 ms | 100.00% | 41.3 MB | 95.21% |
| [2026-12-26 22:54:34](https://leetcode.com/problems/add-two-integers/submissions/2225351632/) | [Java](./submissions/2225351632/solution.java) | 1 ms | 10.03% | 41.7 MB | 51.49% |
| [2026-12-26 22:50:47](https://leetcode.com/problems/add-two-integers/submissions/2225349034/) | [Java](./submissions/2225349034/solution.java) | 0 ms | 100.00% | 41.8 MB | 33.02% |
| [2026-12-26 22:50:27](https://leetcode.com/problems/add-two-integers/submissions/2225348780/) | [Java](./solution.java) | 0 ms | 100.00% | 41.5 MB | 91.13% |
| [2026-12-26 22:35:41](https://leetcode.com/problems/add-two-integers/submissions/2225338659/) | [Java](./submissions/2225338659/solution.java) | 0 ms | 100.00% | 41.4 MB | 91.13% |
| [2026-06-30 04:34:09](https://leetcode.com/problems/add-two-integers/submissions/2050559383/) | [Java](./submissions/2050559383/solution.java) | 0 ms | 100.00% | 42.1 MB | 6.81% |
| [2026-06-29 16:04:32](https://leetcode.com/problems/add-two-integers/submissions/2049938497/) | [Java](./submissions/2049938497/solution.java) | 0 ms | 100.00% | 41.9 MB | 17.47% |

<!-- data:W3siZGF0ZSI6IjIwMjYtMTItMjZUMTc6MzI6MDEuMDAwWiIsIm1lbW9yeSI6IjQxLjggTUIiLCJtZW1vcnlQZXJjZW50aWxlIjozMy4wMTUzOTk5OTk5OTk5OCwicnVudGltZSI6IjAgbXMiLCJydW50aW1lUGVyY2VudGlsZSI6MTAwLCJmaWxlIjoic29sdXRpb24uamF2YSIsImlkIjoyMjI1MzU2NzUwLCJsYW5ndWFnZSI6ImphdmEiLCJkaWdlc3QiOiI4ZGMzNDc5ZWZhZDUzNDk3OGRjYmJkYmRiN2ZjZjU3Njg4YmY3MTIyMTA4NDMzMGY4ZTg3NDY5YWNlYmI3ZjFjIn0seyJkYXRlIjoiMjAyNi0xMi0yNlQxNzozMDoyNi4wMDBaIiwicnVudGltZSI6IjEgbXMiLCJtZW1vcnkiOiI0MS45IE1CIiwicnVudGltZVBlcmNlbnRpbGUiOjEwLjAyODQwMDAwMDAwMDAwNSwibWVtb3J5UGVyY2VudGlsZSI6MTcuNDcwODk5OTk5OTk5OTgsImZpbGUiOiJzb2x1dGlvbi5qYXZhIiwiaWQiOjIyMjUzNTU2MzUsImxhbmd1YWdlIjoiamF2YSJ9LHsiZGF0ZSI6IjIwMjYtMTItMjZUMTc6Mjg6NTYuMDAwWiIsIm1lbW9yeSI6IjQxLjMgTUIiLCJtZW1vcnlQZXJjZW50aWxlIjo5NS4yMTM3OTk5OTk5OTk5OSwicnVudGltZSI6IjAgbXMiLCJydW50aW1lUGVyY2VudGlsZSI6MTAwLCJmaWxlIjoic29sdXRpb24uamF2YSIsImlkIjoyMjI1MzU0NTg2LCJsYW5ndWFnZSI6ImphdmEiLCJkaWdlc3QiOiJlYmMyYThhNzEzY2FjZGQ1ODgxMzc0ZmE1MzlmYjFmYmMyMGU0NDk2M2NhNGYzNGMwYTI0YjlkMGY5YjBkMzE5Iiwic25hcHNob3QiOiJzdWJtaXNzaW9ucy8yMjI1MzU0NTg2L3NvbHV0aW9uLmphdmEifSx7ImRhdGUiOiIyMDI2LTEyLTI2VDE3OjI0OjM0LjAwMFoiLCJtZW1vcnkiOiI0MS43IE1CIiwibWVtb3J5UGVyY2VudGlsZSI6NTEuNDkwMzk5OTk5OTk5OTgsInJ1bnRpbWUiOiIxIG1zIiwicnVudGltZVBlcmNlbnRpbGUiOjEwLjAyODQwMDAwMDAwMDAwNSwiZmlsZSI6InNvbHV0aW9uLmphdmEiLCJpZCI6MjIyNTM1MTYzMiwibGFuZ3VhZ2UiOiJqYXZhIiwiZGlnZXN0IjoiMzE5MjE1ZTVhMTljOTZjYmE5NzcxMWI5ZmFhMGRmNGRjZDYzOTQ3M2QyZTkwODNkYjNkZGU1ZTUzN2IyMzY2YiIsInNuYXBzaG90Ijoic3VibWlzc2lvbnMvMjIyNTM1MTYzMi9zb2x1dGlvbi5qYXZhIn0seyJkYXRlIjoiMjAyNi0xMi0yNlQxNzoyMDo0Ny4wMDBaIiwibWVtb3J5IjoiNDEuOCBNQiIsIm1lbW9yeVBlcmNlbnRpbGUiOjMzLjAxNTM5OTk5OTk5OTk4LCJydW50aW1lIjoiMCBtcyIsInJ1bnRpbWVQZXJjZW50aWxlIjoxMDAsImZpbGUiOiJzb2x1dGlvbi5qYXZhIiwiaWQiOjIyMjUzNDkwMzQsImxhbmd1YWdlIjoiamF2YSIsImRpZ2VzdCI6ImViYzJhOGE3MTNjYWNkZDU4ODEzNzRmYTUzOWZiMWZiYzIwZTQ0OTYzY2E0ZjM0YzBhMjRiOWQwZjliMGQzMTkiLCJzbmFwc2hvdCI6InN1Ym1pc3Npb25zLzIyMjUzNDkwMzQvc29sdXRpb24uamF2YSJ9LHsiZGF0ZSI6IjIwMjYtMTItMjZUMTc6MjA6MjcuMDAwWiIsInJ1bnRpbWUiOiIwIG1zIiwibWVtb3J5IjoiNDEuNSBNQiIsInJ1bnRpbWVQZXJjZW50aWxlIjoxMDAsIm1lbW9yeVBlcmNlbnRpbGUiOjkxLjEyNzQsImZpbGUiOiJzb2x1dGlvbi5qYXZhIiwiaWQiOjIyMjUzNDg3ODAsImxhbmd1YWdlIjoiamF2YSJ9LHsiZGF0ZSI6IjIwMjYtMTItMjZUMTc6MDU6NDEuMDAwWiIsIm1lbW9yeSI6IjQxLjQgTUIiLCJtZW1vcnlQZXJjZW50aWxlIjo5MS4xMjc0LCJydW50aW1lIjoiMCBtcyIsInJ1bnRpbWVQZXJjZW50aWxlIjoxMDAsImZpbGUiOiJzb2x1dGlvbi5qYXZhIiwiaWQiOjIyMjUzMzg2NTksImxhbmd1YWdlIjoiamF2YSIsImRpZ2VzdCI6ImViYzJhOGE3MTNjYWNkZDU4ODEzNzRmYTUzOWZiMWZiYzIwZTQ0OTYzY2E0ZjM0YzBhMjRiOWQwZjliMGQzMTkiLCJzbmFwc2hvdCI6InN1Ym1pc3Npb25zLzIyMjUzMzg2NTkvc29sdXRpb24uamF2YSJ9LHsiZGF0ZSI6IjIwMjYtMDYtMjlUMjM6MDQ6MDkuMDAwWiIsIm1lbW9yeSI6IjQyLjEgTUIiLCJtZW1vcnlQZXJjZW50aWxlIjo2LjgxMzc5OTk5OTk5OTk3OSwicnVudGltZSI6IjAgbXMiLCJydW50aW1lUGVyY2VudGlsZSI6MTAwLCJmaWxlIjoic29sdXRpb24uamF2YSIsImlkIjoyMDUwNTU5MzgzLCJsYW5ndWFnZSI6ImphdmEiLCJkaWdlc3QiOiI2MzEwNGZkZTQzYzg4YzUyM2I5NmFhZjFmNmEyMzhlZDBlMTAwYTJhMzMwY2ZlYzE0NjdmMWEzMjMzODJiYjEwIiwic25hcHNob3QiOiJzdWJtaXNzaW9ucy8yMDUwNTU5MzgzL3NvbHV0aW9uLmphdmEifSx7ImRhdGUiOiIyMDI2LTA2LTI5VDEwOjM0OjMyLjAwMFoiLCJtZW1vcnkiOiI0MS45IE1CIiwibWVtb3J5UGVyY2VudGlsZSI6MTcuNDcwODk5OTk5OTk5OTgsInJ1bnRpbWUiOiIwIG1zIiwicnVudGltZVBlcmNlbnRpbGUiOjEwMCwiZmlsZSI6InNvbHV0aW9uLmphdmEiLCJpZCI6MjA0OTkzODQ5NywibGFuZ3VhZ2UiOiJqYXZhIiwiZGlnZXN0IjoiZWJjMmE4YTcxM2NhY2RkNTg4MTM3NGZhNTM5ZmIxZmJjMjBlNDQ5NjNjYTRmMzRjMGEyNGI5ZDBmOWIwZDMxOSIsInNuYXBzaG90Ijoic3VibWlzc2lvbnMvMjA0OTkzODQ5Ny9zb2x1dGlvbi5qYXZhIn1d -->

<!-- /solved:problem -->
