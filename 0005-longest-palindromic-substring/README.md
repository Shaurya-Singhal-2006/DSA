<!-- solved:problem:v1 -->

# [5. Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/)

![Medium](https://img.shields.io/badge/Medium-c47700)

**Topics** · Two Pointers · String · Dynamic Programming · Manacher

## Description

Given a string `s`, return *the longest* *palindromic* *substring* in `s`.

**Example 1:**

```
Input: s = "babad"
Output: "bab"
Explanation: "aba" is also a valid answer.
```

**Example 2:**

```
Input: s = "cbbd"
Output: "bb"
```

**Constraints:**

- `1 <= s.length <= 1000`
- `s` consist of only digits and English letters.

<details>
<summary>Hints (3)</summary>

**Hint 1**

How can we reuse a previously computed palindrome to compute a larger palindrome?

**Hint 2**

If “aba” is a palindrome, is “xabax” a palindrome? Similarly is “xabay” a palindrome?

**Hint 3**

Complexity based hint:  
 If we use brute-force and check whether for every start and end position a substring is a palindrome we have O(n^2) start - end pairs and O(n) palindromic checks. Can we reduce the time for palindromic checks to O(1) by reusing some previous computation.

</details>

## Accepted submissions

| Date (IST) | Language | Runtime | Beats | Memory | Beats |
| --- | --- | ---: | ---: | ---: | ---: |
| [2026-12-27 11:50:01](https://leetcode.com/problems/longest-palindromic-substring/submissions/2225709245/) | [Java](./solution.java) | 2645 ms | 5.00% | 46.6 MB | 12.31% |

<!-- data:W3siZGF0ZSI6IjIwMjYtMTItMjdUMDY6MjA6MDEuMDAwWiIsIm1lbW9yeSI6IjQ2LjYgTUIiLCJtZW1vcnlQZXJjZW50aWxlIjoxMi4zMTQ2MDAwMDAwMDAwMDgsInJ1bnRpbWUiOiIyNjQ1IG1zIiwicnVudGltZVBlcmNlbnRpbGUiOjUuMDAzNjAwMDAwMDAwMDkzLCJmaWxlIjoic29sdXRpb24uamF2YSIsImlkIjoyMjI1NzA5MjQ1LCJsYW5ndWFnZSI6ImphdmEiLCJkaWdlc3QiOiJkZDAwNzIxODA4NjY1YzRkY2YzMTg0ZDliNTkxNjIzZGJlNzc1YzIzNjdiNjBhNTJiNTY2ZTFkN2I1NTBkNGEyIn1d -->

<!-- /solved:problem -->
