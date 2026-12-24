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

# [509. Fibonacci Number](https://leetcode.com/problems/fibonacci-number/)

**Difficulty:** Easy  |  **Pattern:** Recursion / overlapping subproblems

## Problem statement

Return the nth Fibonacci number, where `F(0) = 0`, `F(1) = 1`, and each later value is the sum of the two previous values.

## Examples

1. `n = 2` → `1`.
2. `n = 4` → `3`.

## Python 3 signature

```python
class Solution:
    def fib(self, n: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def fib(self, n: int) -> int:
        if n <= 1:
            return n
        return self.fib(n - 1) + self.fib(n - 2)
```

## Dry run 1

Input: `n = 4`

| Call / return | Value | Action |
|---|---:|---|
| Initialize | - | Start `fib(4)` |
| `fib(4)` | - | Wait for `fib(3) + fib(2)` |
| `fib(3)` | - | Wait for `fib(2) + fib(1)` |
| `fib(2)` | - | Wait for `fib(1) + fib(0)` |
| `fib(1)` | 1 | Base case returns 1 |
| `fib(0)` | 0 | Base case returns 0 |
| `fib(2)` | 1 | Return `1 + 0` |
| `fib(1)` | 1 | Base case for the second branch of `fib(3)` |
| `fib(3)` | 2 | Return `1 + 1` |
| `fib(2)` | 1 | Recompute the overlapping subproblem for `fib(4)` |
| `fib(4)` | 3 | Return `2 + 1` |

Result: `3`

## Dry run 2

Input: `n = 5`

| `n` | Recurrence | Value |
|---:|---|---:|
| 0 | Base case | 0 |
| 1 | Base case | 1 |
| 2 | `fib(1) + fib(0)` | 1 |
| 3 | `fib(2) + fib(1)` | 2 |
| 4 | `fib(3) + fib(2)` | 3 |
| 5 | `fib(4) + fib(3)` | 5 |

Result: `5`

## Dry run 3

Input: `n = 0`

| `n` | Action / value |
|---:|---|
| 0 | Base case returns `0` without further calls |

Result: `0`

## Time and space complexity

- **Time:** `O(2^n)`; the direct recursion recomputes overlapping Fibonacci values.
- **Space:** `O(n)` for the deepest recursion path.

## Intuition

The recurrence mirrors the definition: every value is the sum of the two previous values. The recursion is simple, but it repeats the same subproblems many times; memoization or iteration would improve performance. This note preserves the parent guide's direct-recursion algorithm.

## Fully commented solution

```python
class Solution:
    def fib(self, n: int) -> int:
        if n <= 1:
            # F(0) and F(1) are the recurrence's base values.
            return n
        # Combine the two preceding values exactly as the recurrence defines.
        return self.fib(n - 1) + self.fib(n - 2)
```

# [779. K-th Symbol in Grammar](https://leetcode.com/problems/k-th-symbol-in-grammar/)

**Difficulty:** Medium  |  **Pattern:** Recursion / parent-position reduction

## Problem statement

The first row contains `0`. Each later row replaces every `0` with `01` and every `1` with `10`. Return the 1-indexed kth symbol in row `n`.

## Examples

1. `n = 1`, `k = 1` → `0`.
2. `n = 4`, `k = 5` → `1`.

## Python 3 signature

```python
class Solution:
    def kthGrammar(self, n: int, k: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def kthGrammar(self, n: int, k: int) -> int:
        if n == 1:
            return 0

        parent = self.kthGrammar(n - 1, (k + 1) // 2)
        if k % 2 == 1:
            return parent
        return 1 - parent
```

## Dry run 1

Input: `n = 4`, `k = 5`

| `n` | `k` | `parent` | Action / return |
|---:|---:|---:|---|
| 4 | 5 | - | Reduce to parent position `(5 + 1) // 2 = 3` |
| 3 | 3 | - | Reduce to parent position `(3 + 1) // 2 = 2` |
| 2 | 2 | - | Reduce to parent position `(2 + 1) // 2 = 1` |
| 1 | 1 | - | Base case returns `0` |
| 2 | 2 | 0 | Even position flips parent: return `1` |
| 3 | 3 | 1 | Odd position keeps parent: return `1` |
| 4 | 5 | 1 | Odd position keeps parent: return `1` |

Result: `1`

## Dry run 2

Input: `n = 4`, `k = 4`

| `n` | `k` | `parent` | Action / return |
|---:|---:|---:|---|
| 4 | 4 | - | Reduce to parent position 2 |
| 3 | 2 | - | Reduce to parent position 1 |
| 2 | 1 | - | Reduce to row 1, position 1 |
| 1 | 1 | - | Base case returns `0` |
| 2 | 1 | 0 | Odd position keeps parent: return `0` |
| 3 | 2 | 0 | Even position flips parent: return `1` |
| 4 | 4 | 1 | Even position flips parent: return `0` |

Result: `0`

## Dry run 3

Input: `n = 1`, `k = 1`

| `n` | `k` | Action / value |
|---:|---:|---|
| 1 | 1 | Base row contains only `0`; return `0` |

Result: `0`

## Time and space complexity

- **Time:** `O(n)`; each call moves up exactly one row.
- **Space:** `O(n)` for the recursion stack.

## Intuition

Each symbol in a new row comes from one parent in the previous row. The 1-indexed parent position is `(k + 1) // 2`. The first child keeps the parent's bit, while the second child flips it, so each recursive step reduces the row and determines whether to preserve or invert the result.

## Fully commented solution

```python
class Solution:
    def kthGrammar(self, n: int, k: int) -> int:
        if n == 1:
            # The first row contains only the initial symbol.
            return 0

        # Both child positions share this parent in the previous row.
        parent = self.kthGrammar(n - 1, (k + 1) // 2)
        if k % 2 == 1:
            return parent
        return 1 - parent
```

# [231. Power of Two](https://leetcode.com/problems/power-of-two/)

**Difficulty:** Easy  |  **Pattern:** Recursion / repeated halving

## Problem statement

Return `True` if integer `n` is a power of two, and `False` otherwise. A power of two is a positive integer that can be written as `2^x` for an integer `x >= 0`.

## Examples

1. `n = 16` → `True`.
2. `n = 18` → `False`.

## Python 3 signature

```python
class Solution:
    def isPowerOfTwo(self, n: int) -> bool:
```

## Interview-grade solution

```python
class Solution:
    def isPowerOfTwo(self, n: int) -> bool:
        if n == 1:
            return True
        if n <= 0 or n % 2:
            return False
        return self.isPowerOfTwo(n // 2)
```

## Dry run 1

Input: `n = 16`

| `n` | Action / result |
|---:|---|
| 16 | Positive and even; recurse with `8` |
| 8 | Positive and even; recurse with `4` |
| 4 | Positive and even; recurse with `2` |
| 2 | Positive and even; recurse with `1` |
| 1 | Base case returns `True` |

Result: `True`

## Dry run 2

Input: `n = 18`

| `n` | Action / result |
|---:|---|
| 18 | Positive and even; recurse with `9` |
| 9 | Odd and not 1; return `False` |
| Return | The original call returns `False` |

Result: `False`

## Dry run 3

Input: `n = 0`

| `n` | Action / result |
|---:|---|
| 0 | Non-positive; return `False` |

Result: `False`

## Time and space complexity

- **Time:** `O(log n)` for positive `n`; each recursive call halves the value.
- **Space:** `O(log n)` for the recursion stack.

## Intuition

A positive power of two stays even as it is repeatedly divided by two, eventually reaching exactly one. Reject zero, negatives, and odd values other than one; otherwise recurse on the half. The repeated halving takes logarithmic time.

## Fully commented solution

```python
class Solution:
    def isPowerOfTwo(self, n: int) -> bool:
        if n == 1:
            # Reaching one after halving confirms the input was a positive power of two.
            return True
        if n <= 0 or n % 2:
            # Non-positive values and odd values above one cannot be powers of two.
            return False
        # Keep halving while the value is positive and even.
        return self.isPowerOfTwo(n // 2)
```

# [94. Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal/)

**Difficulty:** Easy  |  **Pattern:** Tree recursion / inorder traversal

## Problem statement

Return the values of a binary tree in inorder: recursively visit the left subtree, then the current node, then the right subtree.

## Examples

1. `root = [1, null, 2, 3]` → `[1, 3, 2]`.
2. `root = [1, 2, 3]` → `[2, 1, 3]`.

## Python 3 signature

```python
class Solution:
    def inorderTraversal(self, root: Optional[TreeNode]) -> List[int]:
```

## Interview-grade solution

```python
class Solution:
    def inorderTraversal(self, root: TreeNode | None) -> list[int]:
        if not root:
            return []
        return self.inorderTraversal(root.left) + [root.val] + self.inorderTraversal(root.right)
```

## Dry run 1

Input: `root = [1, null, 2, 3]`

| Node / call | Left result | Current value | Right result | Returned list |
|---|---|---:|---|---|
| `None` (left of 1) | - | - | - | `[]` |
| `3` | `[]` | 3 | `[]` | `[3]` |
| `2` | `[3]` | 2 | `[]` | `[3, 2]` |
| `1` | `[]` | 1 | `[3, 2]` | `[1, 3, 2]` |

Result: `[1, 3, 2]`

## Dry run 2

Input: `root = [1, 2, 3]`

| Node / call | Left result | Current value | Right result | Returned list |
|---|---|---:|---|---|
| `2` | `[]` | 2 | `[]` | `[2]` |
| `3` | `[]` | 3 | `[]` | `[3]` |
| `1` | `[2]` | 1 | `[3]` | `[2, 1, 3]` |

Result: `[2, 1, 3]`

## Dry run 3

Input: `root = []`

| `root` | Action / value |
|---|---|
| `None` | Base case returns an empty list |

Result: `[]`

## Time and space complexity

- **Time:** `O(n^2)` worst case for this parent implementation because recursive list concatenation repeatedly copies results; balanced trees take `O(n log n)`.
- **Space:** `O(n)` for returned and temporary lists, plus `O(h)` recursion depth where `h` is tree height.

## Intuition

Inorder traversal is defined recursively: collect the left subtree's values, add the current node, then append the right subtree's values. The empty tree is the base case. This direct list-concatenation implementation follows the parent algorithm; its repeated copying can be quadratic for a skewed tree.

## Fully commented solution

```python
class Solution:
    def inorderTraversal(self, root: TreeNode | None) -> list[int]:
        if not root:
            # An empty subtree contributes no values to the traversal.
            return []
        # Concatenate in inorder sequence: left subtree, current node, then right subtree.
        return self.inorderTraversal(root.left) + [root.val] + self.inorderTraversal(root.right)
```

## Backlog: needs parent solution review

- [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) — The parent uses uncached branching recursion, which has exponential runtime and is infeasible for the problem's `n` up to 45. Holding off on copying it because it is not suitable for LeetCode constraints.
