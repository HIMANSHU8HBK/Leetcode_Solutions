# [50. Pow(x, n)](https://leetcode.com/problems/powx-n/)

**Difficulty:** Medium  |  **Pattern:** Recursion / exponentiation by squaring

## Problem statement

Compute `x` raised to integer power `n`, including negative exponents. Return a floating-point result and handle large positive or negative exponents efficiently.

## Examples

1. `x = 2.0`, `n = 10` → `1024.0`.
2. `x = 2.0`, `n = -3` → `0.125`.

## Python 3 signature

```python
class Solution:
    def myPow(self, x: float, n: int) -> float:
```

## Interview-grade solution

```python
class Solution:
    def myPow(self, x: float, n: int) -> float:
        if n == 0:
            return 1.0
        if n < 0:
            return 1 / self.myPow(x, -n)

        half = self.myPow(x, n // 2)
        if n % 2 == 0:
            return half * half
        return half * half * x
```

## Dry run 1

Input: `x = 2.0`, `n = 10`

| Call / return | `n` | `half` | Action / value |
|---|---:|---:|---|
| Initialize | 10 | - | Begin recursive halving |
| Call | 5 | - | `myPow(2.0, 10)` calls `myPow(2.0, 5)` |
| Call | 2 | - | `myPow(2.0, 5)` calls `myPow(2.0, 2)` |
| Call | 1 | - | `myPow(2.0, 2)` calls `myPow(2.0, 1)` |
| Base case | 0 | - | Return `1.0` |
| Return | 1 | 1.0 | Odd exponent: `1.0 * 1.0 * 2.0 = 2.0` |
| Return | 2 | 2.0 | Even exponent: `2.0 * 2.0 = 4.0` |
| Return | 5 | 4.0 | Odd exponent: `4.0 * 4.0 * 2.0 = 32.0` |
| Return | 10 | 32.0 | Even exponent: `32.0 * 32.0 = 1024.0` |

Result: `1024.0`

## Dry run 2

Input: `x = 2.0`, `n = -3`

| Call / return | `n` | Action / value |
|---|---:|---|
| Initialize | -3 | Negative exponent; compute the positive power and take its reciprocal |
| Call | 3 | Evaluate `myPow(2.0, 3)` |
| Call | 1 | Evaluate `myPow(2.0, 1)` |
| Base case | 0 | Return `1.0` |
| Return | 1 | Odd exponent gives `2.0` |
| Return | 3 | Odd exponent gives `2.0 * 2.0 * 2.0 = 8.0` |
| Return | -3 | `1 / 8.0 = 0.125` |

Result: `0.125`

## Dry run 3

Input: `x = 5.0`, `n = 0`

| `n` | Action / value |
|---:|---|
| 0 | Base case returns `1.0`; no recursive calls are needed |

Result: `1.0`

## Time and space complexity

- **Time:** `O(log |n|)`; each recursive call halves the exponent.
- **Space:** `O(log |n|)` for the recursion stack.

## Intuition

Use the identity `x^n = (x^(n//2))^2` for an even exponent. For an odd exponent, multiply that square by one extra `x`. This reduces the exponent by half at each call instead of multiplying `x` repeatedly in `O(|n|)` time. For a negative exponent, compute the positive power and take its reciprocal.

## Fully commented solution

```python
class Solution:
    def myPow(self, x: float, n: int) -> float:
        if n == 0:
            return 1.0
        if n < 0:
            # x^(-n) is the reciprocal of x^n; Python safely handles negating the exponent.
            return 1 / self.myPow(x, -n)

        # Reuse one half-power so each call reduces the exponent by roughly half.
        half = self.myPow(x, n // 2)
        if n % 2 == 0:
            return half * half
        return half * half * x
```
