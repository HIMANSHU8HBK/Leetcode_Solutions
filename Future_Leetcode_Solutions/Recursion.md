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

# [100. Same Tree](https://leetcode.com/problems/same-tree/)

**Difficulty:** Easy  |  **Pattern:** Tree recursion / paired subtree comparison

## Problem statement

Determine whether two binary trees are structurally identical and have the same value at every corresponding node. Return a boolean.

## Examples

1. `p = [1, 2, 3]`, `q = [1, 2, 3]` → `True`.
2. `p = [1, 2]`, `q = [1, null, 2]` → `False`; the child structure differs.

## Python 3 signature

```python
class Solution:
    def isSameTree(self, p: Optional[TreeNode], q: Optional[TreeNode]) -> bool:
```

## Interview-grade solution

```python
class Solution:
    def isSameTree(self, p: TreeNode | None, q: TreeNode | None) -> bool:
        if not p and not q:
            return True
        if not p or not q or p.val != q.val:
            return False
        return self.isSameTree(p.left, q.left) and self.isSameTree(p.right, q.right)
```

## Dry run 1

Input: `p = [1, 2, 3]`, `q = [1, 2, 3]`

| Node pair | Check / recursive result | Result |
|---|---|---|
| `(1, 1)` | Values match; compare corresponding children | Pending |
| `(2, 2)` | Values match; both child pairs are `(None, None)` | `True` |
| `(3, 3)` | Values match; both child pairs are `(None, None)` | `True` |
| `(1, 1)` | Left and right comparisons are both true | `True` |

Result: `True`

## Dry run 2

Input: `p = [1, 2]`, `q = [1, null, 2]`

| Node pair | Check / recursive result | Result |
|---|---|---|
| `(1, 1)` | Values match; compare corresponding children | Pending |
| `(2, None)` | Exactly one node is missing | `False` |
| `(1, 1)` | Left comparison is false; `and` short-circuits | `False` |

Result: `False`

## Dry run 3

Input: `p = []`, `q = []`

| Node pair | Check / result |
|---|---|
| `(None, None)` | Both trees are empty at this position; return `True` |

Result: `True`

## Time and space complexity

- **Time:** `O(n)` for trees with the same structure; each corresponding node pair is checked once.
- **Space:** `O(h)` for recursion, where `h` is the maximum tree height.

## Intuition

Two trees are identical only if the roots match and both corresponding child pairs are identical. The paired recursion handles structural differences directly: two missing nodes match, but one missing node or unequal values do not. This checks every relevant node once.

## Fully commented solution

```python
class Solution:
    def isSameTree(self, p: TreeNode | None, q: TreeNode | None) -> bool:
        if not p and not q:
            # Matching empty positions preserve the same tree structure.
            return True
        if not p or not q or p.val != q.val:
            # A missing counterpart or different value makes these subtrees unequal.
            return False
        # Both child pairs must match for the current subtrees to match.
        return self.isSameTree(p.left, q.left) and self.isSameTree(p.right, q.right)
```

# [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/)

**Difficulty:** Easy  |  **Pattern:** Tree recursion / combine child depths

## Problem statement

Return the maximum number of nodes along a path from the root down to any leaf. An empty tree has depth zero.

## Examples

1. `root = [3, 9, 20, null, null, 15, 7]` → `3`.
2. `root = []` → `0`.

## Python 3 signature

```python
class Solution:
    def maxDepth(self, root: Optional[TreeNode]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def maxDepth(self, root: TreeNode | None) -> int:
        if not root:
            return 0
        return 1 + max(self.maxDepth(root.left), self.maxDepth(root.right))
```

## Dry run 1

Input: `root = [3, 9, 20, null, null, 15, 7]`

| Node / call | Left depth | Right depth | Returned depth |
|---|---:|---:|---:|
| `None` child | - | - | 0 |
| `9` | 0 | 0 | `1 + max(0, 0) = 1` |
| `15` | 0 | 0 | `1` |
| `7` | 0 | 0 | `1` |
| `20` | 1 | 1 | `1 + max(1, 1) = 2` |
| `3` | 1 | 2 | `1 + max(1, 2) = 3` |

Result: `3`

## Dry run 2

Input: `root = [1, null, 2, null, 3]`

| Node / call | Left depth | Right depth | Returned depth |
|---|---:|---:|---:|
| `None` child | - | - | 0 |
| `3` | 0 | 0 | 1 |
| `2` | 0 | 1 | 2 |
| `1` | 0 | 2 | 3 |

Result: `3`

## Dry run 3

Input: `root = []`

| `root` | Action / value |
|---|---|
| `None` | Base case returns depth 0 |

Result: `0`

## Time and space complexity

- **Time:** `O(n)`; each node's depth is computed once.
- **Space:** `O(h)` for the recursion stack, where `h` is tree height.

## Intuition

The depth of a node is one plus the larger depth of its two child subtrees. Return zero for an empty child, then combine the recursive answers with `max`. The longest root-to-leaf path is therefore found in one traversal.

## Fully commented solution

```python
class Solution:
    def maxDepth(self, root: TreeNode | None) -> int:
        if not root:
            # An empty subtree contributes no nodes to any root-to-leaf path.
            return 0
        # Include this node, then follow whichever child has the greater depth.
        return 1 + max(self.maxDepth(root.left), self.maxDepth(root.right))
```

# [226. Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/)

**Difficulty:** Easy  |  **Pattern:** Tree recursion / swap mirrored subtrees

## Problem statement

Invert a binary tree by swapping the left and right child at every node. Return the root of the inverted tree.

## Examples

1. `root = [4, 2, 7, 1, 3, 6, 9]` → `[4, 7, 2, 9, 6, 3, 1]`.
2. `root = [2, 1, 3]` → `[2, 3, 1]`.

## Python 3 signature

```python
class Solution:
    def invertTree(self, root: Optional[TreeNode]) -> Optional[TreeNode]:
```

## Interview-grade solution

```python
class Solution:
    def invertTree(self, root: TreeNode | None) -> TreeNode | None:
        if not root:
            return None
        root.left, root.right = self.invertTree(root.right), self.invertTree(root.left)
        return root
```

## Dry run 1

Input: `root = [4, 2, 7, 1, 3, 6, 9]`

| Node | Inverted left subtree | Inverted right subtree | Action / result |
|---:|---|---|---|
| 1 | `None` | `None` | Leaf returns unchanged |
| 3 | `None` | `None` | Leaf returns unchanged |
| 2 | `[3]` | `[1]` | Swap its recursively inverted children |
| 6 | `None` | `None` | Leaf returns unchanged |
| 9 | `None` | `None` | Leaf returns unchanged |
| 7 | `[9]` | `[6]` | Swap its recursively inverted children |
| 4 | `[7, 9, 6]` | `[2, 3, 1]` | Swap the two inverted subtrees |

Result: `[4, 7, 2, 9, 6, 3, 1]`

## Dry run 2

Input: `root = [2, 1, 3]`

| Node | Inverted left subtree | Inverted right subtree | Action / result |
|---:|---|---|---|
| 1 | `None` | `None` | Return left leaf |
| 3 | `None` | `None` | Return right leaf |
| 2 | `[3]` | `[1]` | Swap the recursively returned children |

Result: `[2, 3, 1]`

## Dry run 3

Input: `root = []`

| `root` | Action / value |
|---|---|
| `None` | Base case returns `None` |

Result: `[]`

## Time and space complexity

- **Time:** `O(n)`; every node is visited once.
- **Space:** `O(h)` for recursion, where `h` is tree height.

## Intuition

The inverse of a tree is formed by inverting each child subtree and then swapping their positions. Recursion handles the subtrees first; tuple assignment places the inverted original right subtree on the left and the inverted original left subtree on the right. The existing nodes are reused.

## Fully commented solution

```python
class Solution:
    def invertTree(self, root: TreeNode | None) -> TreeNode | None:
        if not root:
            # An empty subtree has nothing to swap.
            return None
        # Invert both original children, then place them on opposite sides.
        root.left, root.right = self.invertTree(root.right), self.invertTree(root.left)
        return root
```

# [236. Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/)

**Difficulty:** Medium  |  **Pattern:** Tree recursion / propagate target matches

## Problem statement

Given a binary tree and two distinct nodes `p` and `q` that both exist in the tree, return their lowest common ancestor: the deepest node that has both targets as descendants, with a node counted as its own descendant.

## Examples

1. In `root = [3, 5, 1, 6, 2, 0, 8, null, null, 7, 4]`, for `p = 5`, `q = 1` → node `3`.
2. In the same tree, for `p = 5`, `q = 4` → node `5`.

## Python 3 signature

```python
class Solution:
    def lowestCommonAncestor(self, root: TreeNode, p: TreeNode, q: TreeNode) -> TreeNode:
```

## Interview-grade solution

```python
class Solution:
    def lowestCommonAncestor(
        self, root: TreeNode | None, p: TreeNode, q: TreeNode
    ) -> TreeNode | None:
        if not root or root == p or root == q:
            return root

        left = self.lowestCommonAncestor(root.left, p, q)
        right = self.lowestCommonAncestor(root.right, p, q)
        if left and right:
            return root
        return left if left else right
```

## Dry run 1

Input: `p = 5`, `q = 1` in the example tree

| Call node | Left result | Right result | Return / reason |
|---:|---|---|---|
| 5 | - | - | Matches `p`; return node 5 |
| 1 | - | - | Matches `q`; return node 1 |
| 3 | 5 | 1 | Both sides returned a target; node 3 is the LCA |

Result: node `3`

## Dry run 2

Input: `p = 5`, `q = 4` in the example tree

| Call node | Left result | Right result | Return / reason |
|---:|---|---|---|
| 5 | - | - | Matches `p`; return node 5 without searching below it |
| 1 | `None` | `None` | Neither target is in this subtree |
| 3 | 5 | `None` | Propagate the non-empty result; node 5 is the LCA |

Result: node `5`

## Dry run 3

Input: root `1` with children `2` and `3`; `p = 2`, `q = 3`

| Call node | Left result | Right result | Return / reason |
|---:|---|---|---|
| 2 | - | - | Matches `p`; return node 2 |
| 3 | - | - | Matches `q`; return node 3 |
| 1 | 2 | 3 | Both sides contain a target; return node 1 |

Result: node `1`

## Time and space complexity

- **Time:** `O(n)`; each node is visited at most once.
- **Space:** `O(h)` for the recursive call stack, where `h` is tree height.

## Intuition

Each recursive call returns either `None` when neither target is found, one target or ancestor when one side contains a match, or the current node when matches arrive from both sides. If the current node is `p` or `q`, return it immediately; the problem guarantees both targets exist, so the other target will be found in an ancestor's other branch or below this node.

## Fully commented solution

```python
class Solution:
    def lowestCommonAncestor(
        self, root: TreeNode | None, p: TreeNode, q: TreeNode
    ) -> TreeNode | None:
        if not root or root == p or root == q:
            # Propagate an empty branch or a target node directly to its caller.
            return root

        # Ask each subtree whether it contains either target.
        left = self.lowestCommonAncestor(root.left, p, q)
        right = self.lowestCommonAncestor(root.right, p, q)
        if left and right:
            # Targets returned from opposite sides make this node their first shared ancestor.
            return root
        return left if left else right
```

# [543. Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/)

**Difficulty:** Easy  |  **Pattern:** Tree recursion / subtree heights

## Problem statement

Return the diameter of a binary tree: the number of edges on the longest path between any two nodes. The path does not need to pass through the root.

## Examples

1. `root = [1, 2, 3, 4, 5]` → `3`.
2. `root = [1, 2]` → `1`.

## Python 3 signature

```python
class Solution:
    def diameterOfBinaryTree(self, root: Optional[TreeNode]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def diameterOfBinaryTree(self, root: TreeNode | None) -> int:
        best = 0

        def height(node: TreeNode | None) -> int:
            nonlocal best
            if not node:
                return 0
            left = height(node.left)
            right = height(node.right)
            best = max(best, left + right)
            return 1 + max(left, right)

        height(root)
        return best
```

## Dry run 1

Input: `root = [1, 2, 3, 4, 5]`

| Node | Left height | Right height | `best` after node | Height returned |
|---:|---:|---:|---:|---:|
| 4 | 0 | 0 | 0 | 1 |
| 5 | 0 | 0 | 0 | 1 |
| 2 | 1 | 1 | 2 | 2 |
| 3 | 0 | 0 | 2 | 1 |
| 1 | 2 | 1 | 3 | 3 |

Result: `3` edges

## Dry run 2

Input: `root = [1, 2]`

| Node | Left height | Right height | `best` after node | Height returned |
|---:|---:|---:|---:|---:|
| 2 | 0 | 0 | 0 | 1 |
| 1 | 1 | 0 | 1 | 2 |

Result: `1` edge

## Dry run 3

Input: `root = []`

| `root` | Action / value |
|---|---|
| `None` | `height(None)` returns 0; `best` remains 0 |

Result: `0`

## Time and space complexity

- **Time:** `O(n)`; each node's height is computed once.
- **Space:** `O(h)` for recursion, where `h` is tree height.

## Intuition

At each node, the longest path passing through it has `left_height + right_height` edges. Update the global best with that value, then return only `1 + max(left_height, right_height)` to the parent because a path extending upward can use only one child branch. This single postorder traversal considers every possible turning point.

## Fully commented solution

```python
class Solution:
    def diameterOfBinaryTree(self, root: TreeNode | None) -> int:
        # Track the best path in edges; the longest path may not pass through the root.
        best = 0

        def height(node: TreeNode | None) -> int:
            nonlocal best
            if not node:
                # Empty subtrees contribute zero edges to a path.
                return 0
            left = height(node.left)
            right = height(node.right)
            # A path turning here combines one downward path from each child.
            best = max(best, left + right)
            # A parent can extend through only the taller child branch.
            return 1 + max(left, right)

        height(root)
        return best
```

# [124. Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/)

**Difficulty:** Hard  |  **Pattern:** Tree recursion / one-sided gain with global best

## Problem statement

Return the largest sum of values along any non-empty path in a binary tree. A path may start and end at any nodes, but each step must follow a parent-child edge.

## Examples

1. `root = [-10, 9, 20, null, null, 15, 7]` → `42`.
2. `root = [-3, -2, -1]` → `-1`.

## Python 3 signature

```python
class Solution:
    def maxPathSum(self, root: TreeNode) -> int:
```

## Interview-grade solution

```python
class Solution:
    def maxPathSum(self, root: TreeNode) -> int:
        best = float('-inf')

        def gain(node: TreeNode | None) -> int:
            nonlocal best
            if not node:
                return 0
            left = max(0, gain(node.left))
            right = max(0, gain(node.right))
            best = max(best, node.val + left + right)
            return node.val + max(left, right)

        gain(root)
        return best
```

## Dry run 1

Input: `root = [-10, 9, 20, null, null, 15, 7]`

| Node | Left gain | Right gain | Path sum through node | `best` after node | Gain returned |
|---:|---:|---:|---:|---:|---:|
| 9 | 0 | 0 | 9 | 9 | 9 |
| 15 | 0 | 0 | 15 | 15 | 15 |
| 7 | 0 | 0 | 7 | 15 | 7 |
| 20 | 15 | 7 | 42 | 42 | 35 |
| -10 | 9 | 35 | 34 | 42 | 25 |

Result: `42`

## Dry run 2

Input: `root = [-3, -2, -1]`

| Node | Left gain | Right gain | Path sum through node | `best` after node | Gain returned |
|---:|---:|---:|---:|---:|---:|
| -2 | 0 | 0 | -2 | -2 | -2 |
| -1 | 0 | 0 | -1 | -1 | -1 |
| -3 | 0 | 0 | -3 | -1 | -3 |

Result: `-1`

## Dry run 3

Input: `root = [5]`

| Node | Left gain | Right gain | `best` after node | Gain returned |
|---:|---:|---:|---:|---:|
| 5 | 0 | 0 | 5 | 5 |

Result: `5`

## Time and space complexity

- **Time:** `O(n)`; each node is visited once.
- **Space:** `O(h)` for recursion, where `h` is tree height.

## Intuition

The path that can be returned to a parent may use only one child branch, so `gain` returns the node value plus the larger non-negative child gain. A path whose highest point is the current node may use both sides; consider `node.val + left + right` for the global answer. Clamping child gains at zero avoids extending through a path that would reduce the sum.

## Fully commented solution

```python
class Solution:
    def maxPathSum(self, root: TreeNode) -> int:
        # Start below every possible node sum so all-negative trees are handled.
        best = float('-inf')

        def gain(node: TreeNode | None) -> int:
            nonlocal best
            if not node:
                # An absent child contributes no path value.
                return 0
            # Negative child paths only lower a path sum, so exclude them.
            left = max(0, gain(node.left))
            right = max(0, gain(node.right))
            # A path may turn at this node and use both child branches.
            best = max(best, node.val + left + right)
            # A parent can extend through only one child branch.
            return node.val + max(left, right)

        gain(root)
        return best
```

# [17. Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/)

**Difficulty:** Medium  |  **Pattern:** Backtracking / one choice per digit

## Problem statement

Given a string of digits from `2` through `9`, return every possible letter combination using the standard phone keypad mapping. Return an empty list for empty input.

## Examples

1. `digits = "23"` → `["ad", "ae", "af", "bd", "be", "bf", "cd", "ce", "cf"]`.
2. `digits = ""` → `[]`.

## Python 3 signature

```python
class Solution:
    def letterCombinations(self, digits: str) -> List[str]:
```

## Interview-grade solution

```python
class Solution:
    def letterCombinations(self, digits: str) -> list[str]:
        if not digits:
            return []

        letters = {
            '2': 'abc', '3': 'def', '4': 'ghi', '5': 'jkl',
            '6': 'mno', '7': 'pqrs', '8': 'tuv', '9': 'wxyz'
        }
        result = []

        def backtrack(index: int, path: list[str]) -> None:
            if index == len(digits):
                result.append(''.join(path))
                return
            for character in letters[digits[index]]:
                path.append(character)
                backtrack(index + 1, path)
                path.pop()

        backtrack(0, [])
        return result
```

## Dry run 1

Input: `digits = "23"`

| `index` | `path` | `result` after step | Action |
|---:|---|---|---|
| - | `[]` | `[]` | Initialize mapping and start at digit index 0 |
| 1 | `['a']` | `[]` | Choose `a` for digit `2` |
| 2 | `['a', 'd']` | `["ad"]` | Choose `d` for digit `3`; save complete string |
| 2 | `['a', 'e']` | `["ad", "ae"]` | Backtrack and choose `e` |
| 2 | `['a', 'f']` | `["ad", "ae", "af"]` | Backtrack and choose `f` |
| 1 | `['b']` | `["ad", "ae", "af"]` | Restore path; choose `b` for digit `2` |
| 2 | `['b', 'd']`, `['b', 'e']`, `['b', 'f']` | `["ad", "ae", "af", "bd", "be", "bf"]` | Pair `b` with each letter for digit `3` |
| 1 | `['c']` | `["ad", "ae", "af", "bd", "be", "bf"]` | Restore path; choose `c` for digit `2` |
| 2 | `['c', 'd']`, `['c', 'e']`, `['c', 'f']` | all nine combinations | Pair `c` with each letter for digit `3` |

Result: `["ad", "ae", "af", "bd", "be", "bf", "cd", "ce", "cf"]`

## Dry run 2

Input: `digits = "2"`

| `index` | `path` | `result` after step | Action |
|---:|---|---|---|
| - | `[]` | `[]` | Initialize and start at index 0 |
| 1 | `['a']` | `["a"]` | Choose `a`; all digits are consumed |
| 1 | `['b']` | `["a", "b"]` | Backtrack and choose `b` |
| 1 | `['c']` | `["a", "b", "c"]` | Backtrack and choose `c` |

Result: `["a", "b", "c"]`

## Dry run 3

Input: `digits = ""`

| `digits` | Action / value |
|---|---|
| `""` | Empty-input guard returns `[]` before building any paths |

Result: `[]`

## Time and space complexity

- **Time:** `O(m * 4^m)` upper bound for `m` digits and copying each generated string.
- **Space:** `O(m)` auxiliary space for the path and recursion, excluding the output.

## Intuition

Each digit defines the choices at one recursion level. Append one mapped letter, recurse to the next digit, then pop it so the next branch starts with the same prefix. When the index reaches the digit count, join the path into one result string. The largest branching factor is four, for digits `7` and `9`.

## Fully commented solution

```python
class Solution:
    def letterCombinations(self, digits: str) -> list[str]:
        if not digits:
            return []

        # Map each supported digit to the letters available at that recursion level.
        letters = {
            '2': 'abc', '3': 'def', '4': 'ghi', '5': 'jkl',
            '6': 'mno', '7': 'pqrs', '8': 'tuv', '9': 'wxyz'
        }
        # Store completed strings after each path has selected one letter per digit.
        result = []

        def backtrack(index: int, path: list[str]) -> None:
            if index == len(digits):
                result.append(''.join(path))
                return
            for character in letters[digits[index]]:
                path.append(character)
                backtrack(index + 1, path)
                # Undo the choice so the next keypad letter uses the same prefix.
                path.pop()

        # Start with the first digit and an empty sequence of selected letters.
        backtrack(0, [])
        return result
```

# [22. Generate Parentheses](https://leetcode.com/problems/generate-parentheses/)

**Difficulty:** Medium  |  **Pattern:** Backtracking / constrained choices

## Problem statement

Generate every valid string containing `n` pairs of parentheses. Each opening parenthesis must be matched, and no prefix may contain more closing than opening parentheses.

## Examples

1. `n = 2` → `["(())", "()()"]`.
2. `n = 1` → `["()"]`.

## Python 3 signature

```python
class Solution:
    def generateParenthesis(self, n: int) -> List[str]:
```

## Interview-grade solution

```python
class Solution:
    def generateParenthesis(self, n: int) -> list[str]:
        result = []

        def backtrack(path: list[str], opened: int, closed: int) -> None:
            if len(path) == 2 * n:
                result.append(''.join(path))
                return
            if opened < n:
                path.append('(')
                backtrack(path, opened + 1, closed)
                path.pop()
            if closed < opened:
                path.append(')')
                backtrack(path, opened, closed + 1)
                path.pop()

        backtrack([], 0, 0)
        return result
```

## Dry run 1

Input: `n = 2`

| `path` | `opened` | `closed` | `result` after step | Action |
|---|---:|---:|---|---|
| `[]` | 0 | 0 | `[]` | Initialize; opening is the only allowed first choice |
| `['(']` | 1 | 0 | `[]` | Add an opening parenthesis |
| `['(', '(']` | 2 | 0 | `[]` | Add another open; maximum opens reached |
| `['(', '(', ')']` | 2 | 1 | `[]` | Add close because `closed < opened` |
| `['(', '(', ')', ')']` | 2 | 2 | `["(())"]` | Complete valid string and save it |
| `['(', ')']` | 1 | 1 | `["(())"]` | Backtrack to first open; close it |
| `['(', ')', '(']` | 2 | 1 | `["(())"]` | Add open; recurse for its matching close |
| `['(', ')', '(', ')']` | 2 | 2 | `["(())", "()()"]` | Complete and save second valid string |

Result: `["(())", "()()"]`

## Dry run 2

Input: `n = 1`

| `path` | `opened` | `closed` | `result` after step | Action |
|---|---:|---:|---|---|
| `[]` | 0 | 0 | `[]` | Initialize with no parentheses chosen |
| `['(']` | 1 | 0 | `[]` | Add the only opening parenthesis |
| `['(', ')']` | 1 | 1 | `["()"]` | Add the matching close and save the complete string |

Result: `["()"]`

## Dry run 3

Input: `n = 3`

| Completed path | `opened` | `closed` | `result` after step |
|---|---:|---:|---|
| `"((()))"` | 3 | 3 | `["((()))"]` |
| `"(()())"` | 3 | 3 | `["((()))", "(()())"]` |
| `"(())()"` | 3 | 3 | `["((()))", "(()())", "(())()"]` |
| `"()(())"` | 3 | 3 | `["((()))", "(()())", "(())()", "()(())"]` |
| `"()()()"` | 3 | 3 | all five valid strings |

Result: `["((()))", "(()())", "(())()", "()(())", "()()()"]`

## Time and space complexity

- **Time:** `O(n * C_n)` to construct all `C_n` valid strings of length `2n`.
- **Space:** `O(n)` auxiliary space for the path and recursion, excluding output.

## Intuition

Build the string one character at a time. Add `(` only while fewer than `n` opens have been used; add `)` only when it will not make the prefix invalid (`closed < opened`). Once the path has length `2n`, it is a complete valid string. These constraints avoid generating invalid strings and then filtering them.

## Fully commented solution

```python
class Solution:
    def generateParenthesis(self, n: int) -> list[str]:
        # Collect only paths that use n opens and n closes without invalid prefixes.
        result = []

        def backtrack(path: list[str], opened: int, closed: int) -> None:
            if len(path) == 2 * n:
                result.append(''.join(path))
                return
            if opened < n:
                path.append('(')
                backtrack(path, opened + 1, closed)
                # Restore the prefix before exploring a closing-parenthesis branch.
                path.pop()
            if closed < opened:
                path.append(')')
                backtrack(path, opened, closed + 1)
                # Undo this close so sibling branches reuse the same prefix.
                path.pop()

        # Start with an empty path and no opens or closes used.
        backtrack([], 0, 0)
        return result
```

# [39. Combination Sum](https://leetcode.com/problems/combination-sum/)

**Difficulty:** Medium  |  **Pattern:** Backtracking / reusable candidates with pruning

## Problem statement

Return all unique combinations of distinct positive candidate values that sum to `target`. A candidate may be chosen multiple times, and combinations are considered the same regardless of order.

## Examples

1. `candidates = [2, 3, 6, 7]`, `target = 7` → `[[2, 2, 3], [7]]`.
2. `candidates = [2, 3, 5]`, `target = 8` → `[[2, 2, 2, 2], [2, 3, 3], [3, 5]]`.

## Python 3 signature

```python
class Solution:
    def combinationSum(self, candidates: List[int], target: int) -> List[List[int]]:
```

## Interview-grade solution

```python
class Solution:
    def combinationSum(self, candidates: list[int], target: int) -> list[list[int]]:
        candidates.sort()
        result = []

        def backtrack(start: int, remaining: int, path: list[int]) -> None:
            if remaining == 0:
                result.append(path[:])
                return
            for index in range(start, len(candidates)):
                value = candidates[index]
                if value > remaining:
                    break
                path.append(value)
                backtrack(index, remaining - value, path)
                path.pop()

        backtrack(0, target, [])
        return result
```

## Dry run 1

Input: `candidates = [2, 3, 6, 7]`, `target = 7`

| `start` | `remaining` | `path` | `result` after step | Action |
|---:|---:|---|---|---|
| 0 | 7 | `[]` | `[]` | Sort candidates and initialize the search |
| 0 | 5 | `[2]` | `[]` | Choose 2; pass index 0 again so it can be reused |
| 0 | 3 | `[2, 2]` | `[]` | Choose 2 again |
| 0 | 1 | `[2, 2, 2]` | `[]` | Choose 2; next candidate 2 exceeds remaining 1 |
| 1 | 0 | `[2, 2, 3]` | `[[2, 2, 3]]` | Choose 3; target reached |
| 0 | 5 | `[2]` | `[[2, 2, 3]]` | Backtrack to `[2]`; choose 3 and recurse from its index |
| 1 | 2 | `[2, 3]` | `[[2, 2, 3]]` | Candidate 3 exceeds remaining 2; prune |
| 3 | 0 | `[7]` | `[[2, 2, 3], [7]]` | At root, choose 7; target reached |

Result: `[[2, 2, 3], [7]]`

## Dry run 2

Input: `candidates = [2]`, `target = 3`

| `start` | `remaining` | `path` | Action |
|---:|---:|---|---|
| 0 | 3 | `[]` | Initialize search |
| 0 | 1 | `[2]` | Choose 2 once |
| 0 | 1 | `[2]` | Candidate 2 exceeds remaining 1; stop this branch |

Result: `[]`

## Dry run 3

Input: `candidates = [2, 3, 5]`, `target = 8`

| `path` | `remaining` | Action / result |
|---|---:|---|
| `[2, 2, 2, 2]` | 0 | Add this combination |
| `[2, 3, 3]` | 0 | Add this combination |
| `[3, 5]` | 0 | Add this combination |

Result: `[[2, 2, 2, 2], [2, 3, 3], [3, 5]]`

## Time and space complexity

- **Time:** Exponential in the number of candidate choices; each valid path is copied into the output.
- **Space:** `O(target / min(candidates))` for the recursion path and stack, excluding output.

## Intuition

Sort the candidates so the search can stop once a value exceeds the remaining target. Pass the chosen candidate's index into recursion to allow reuse, while never moving backward so permutations of the same combination are not generated. Reaching a remaining sum of zero completes a combination.

## Fully commented solution

```python
class Solution:
    def combinationSum(self, candidates: list[int], target: int) -> list[list[int]]:
        # Sorting both defines one order per combination and enables early pruning.
        candidates.sort()
        # Save a copy of each completed candidate combination.
        result = []

        def backtrack(start: int, remaining: int, path: list[int]) -> None:
            if remaining == 0:
                result.append(path[:])
                return
            for index in range(start, len(candidates)):
                value = candidates[index]
                if value > remaining:
                    break
                path.append(value)
                # Reuse this index to allow the same candidate to appear again.
                backtrack(index, remaining - value, path)
                # Remove the choice before trying the next candidate.
                path.pop()

        # Search from the first candidate with the full target remaining.
        backtrack(0, target, [])
        return result
```

# [46. Permutations](https://leetcode.com/problems/permutations/)

**Difficulty:** Medium  |  **Pattern:** Backtracking / choose each unused index

## Problem statement

Return every possible ordering of the distinct values in `nums`. Each input value must appear exactly once in each permutation.

## Examples

1. `nums = [1, 2, 3]` → `[[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]`.
2. `nums = [0, 1]` → `[[0, 1], [1, 0]]`.

## Python 3 signature

```python
class Solution:
    def permute(self, nums: List[int]) -> List[List[int]]:
```

## Interview-grade solution

```python
class Solution:
    def permute(self, nums: list[int]) -> list[list[int]]:
        result = []

        def backtrack(path: list[int], used: list[bool]) -> None:
            if len(path) == len(nums):
                result.append(path[:])
                return
            for index, value in enumerate(nums):
                if used[index]:
                    continue
                used[index] = True
                path.append(value)
                backtrack(path, used)
                path.pop()
                used[index] = False

        backtrack([], [False] * len(nums))
        return result
```

## Dry run 1

Input: `nums = [1, 2, 3]`

| `path` | `used` | `result` after step | Action |
|---|---|---|---|
| `[]` | `[False, False, False]` | `[]` | Initialize empty path and mark every input index unused |
| `[1]` | `[True, False, False]` | `[]` | Choose index 0 |
| `[1, 2]` | `[True, True, False]` | `[]` | Choose index 1 |
| `[1, 2, 3]` | `[True, True, True]` | `[[1, 2, 3]]` | Complete and copy the permutation |
| `[1, 3, 2]` | `[True, True, True]` | `[[1, 2, 3], [1, 3, 2]]` | Backtrack; choose index 2 before index 1 |
| `[2, 1, 3]`, `[2, 3, 1]` | indices updated per path | first four permutations | Backtrack to root and choose index 1 first |
| `[3, 1, 2]`, `[3, 2, 1]` | indices updated per path | all six permutations | Backtrack to root and choose index 2 first |

Result: `[[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]]`

## Dry run 2

Input: `nums = [0, 1]`

| `path` | `used` | `result` after step | Action |
|---|---|---|---|
| `[]` | `[False, False]` | `[]` | Initialize |
| `[0]` | `[True, False]` | `[]` | Choose index 0 |
| `[0, 1]` | `[True, True]` | `[[0, 1]]` | Complete first ordering |
| `[1]` | `[False, True]` | `[[0, 1]]` | Backtrack to root and choose index 1 |
| `[1, 0]` | `[True, True]` | `[[0, 1], [1, 0]]` | Complete second ordering |

Result: `[[0, 1], [1, 0]]`

## Dry run 3

Input: `nums = [7]`

| `path` | `used` | `result` after step | Action |
|---|---|---|---|
| `[]` | `[False]` | `[]` | Initialize one unused input index |
| `[7]` | `[True]` | `[[7]]` | Choose the only value; path is complete |

Result: `[[7]]`

## Time and space complexity

- **Time:** `O(n * n!)`; there are `n!` permutations and each completed path is copied.
- **Space:** `O(n)` auxiliary space for the path, used flags, and recursion, excluding output.

## Intuition

Each recursion depth fills one position. Try every index not already used, mark it, recurse, then undo both the path append and used mark. Once the path contains `n` values, copy it into the result. Tracking indices ensures each input occurrence is used exactly once.

## Fully commented solution

```python
class Solution:
    def permute(self, nums: list[int]) -> list[list[int]]:
        # Store complete orderings as independent copies of the working path.
        result = []

        def backtrack(path: list[int], used: list[bool]) -> None:
            if len(path) == len(nums):
                result.append(path[:])
                return
            for index, value in enumerate(nums):
                if used[index]:
                    continue
                # Mark this input position so it cannot be selected twice in one path.
                used[index] = True
                path.append(value)
                backtrack(path, used)
                # Undo both pieces of state so sibling permutations can reuse the index.
                path.pop()
                used[index] = False

        # Start with no selected values and every position available.
        backtrack([], [False] * len(nums))
        return result
```

# [47. Permutations II](https://leetcode.com/problems/permutations-ii/)

**Difficulty:** Medium  |  **Pattern:** Backtracking / duplicate-aware permutations

## Problem statement

Return every unique permutation of `nums`, which may contain duplicate values.

## Examples

1. `nums = [1, 1, 2]` → `[[1,1,2],[1,2,1],[2,1,1]]`.
2. `nums = [0, 1, 0]` → `[[0,0,1],[0,1,0],[1,0,0]]`.

## Python 3 signature

```python
class Solution:
    def permuteUnique(self, nums: List[int]) -> List[List[int]]:
```

## Interview-grade solution

```python
class Solution:
    def permuteUnique(self, nums: list[int]) -> list[list[int]]:
        nums.sort()
        result = []

        def backtrack(path: list[int], used: list[bool]) -> None:
            if len(path) == len(nums):
                result.append(path[:])
                return

            for index, value in enumerate(nums):
                if used[index]:
                    continue
                if index > 0 and nums[index] == nums[index - 1] and not used[index - 1]:
                    continue

                used[index] = True
                path.append(value)
                backtrack(path, used)
                path.pop()
                used[index] = False

        backtrack([], [False] * len(nums))
        return result
```

## Dry run 1

Input: `nums = [1, 1, 2]`

| Choice | `path` | Action |
|---|---|---|
| Index 0 (`1`) | `[1]` | Start the first branch |
| Index 1 (`1`), then index 2 (`2`) | `[1, 1, 2]` | Add the completed permutation |
| Backtrack; choose index 2 (`2`), then index 1 (`1`) | `[1, 2, 1]` | Add the second unique ordering |
| Return to root; index 1 (`1`) | `[]` | Skip: the equal previous index is unused at this depth |
| Index 2 (`2`), then indices 0 and 1 | `[2, 1, 1]` | Add the final unique ordering |

Result: `[[1,1,2],[1,2,1],[2,1,1]]`

## Dry run 2

Input: `nums = [0, 1, 0]`

After sorting, `nums = [0, 0, 1]`. At each depth, the second unused zero is skipped if the first zero has not been chosen for that path.

Result: `[[0,0,1],[0,1,0],[1,0,0]]`

## Dry run 3

Input: `nums = [1, 1]`

| Recursion depth | Choice | Completed result |
|---:|---|---|
| 1 | Use the first `1` | - |
| 2 | Use the second `1` | `[[1,1]]` |
| 1 | Try the second `1` as the first choice | Skip duplicate branch |

Result: `[[1,1]]`

## Time and space complexity

- **Time:** `O(n * P)` where `P` is the number of unique permutations; worst case `O(n * n!)`.
- **Space:** `O(n)` auxiliary space for the path, used flags, and recursion, excluding output.

## Intuition

Sort equal values together and track which input indices are already in the current path. At a recursion depth, only allow the first unused copy of a value to start a branch. If the preceding equal copy is unused, that branch would produce the same permutations as the preceding copy.

## Fully commented solution

```python
class Solution:
    def permuteUnique(self, nums: list[int]) -> list[list[int]]:
        nums.sort()
        result = []

        def backtrack(path: list[int], used: list[bool]) -> None:
            if len(path) == len(nums):
                result.append(path[:])
                return

            for index, value in enumerate(nums):
                if used[index]:
                    continue
                # Equal values are interchangeable at one depth; use their first available index.
                if index > 0 and nums[index] == nums[index - 1] and not used[index - 1]:
                    continue

                used[index] = True
                path.append(value)
                backtrack(path, used)
                # Undo the choice so the next branch starts from the same state.
                path.pop()
                used[index] = False

        backtrack([], [False] * len(nums))
        return result
```

# [78. Subsets](https://leetcode.com/problems/subsets/)

**Difficulty:** Medium  |  **Pattern:** Backtracking / include-or-exclude recursion

## Problem statement

Return all possible subsets of the distinct values in `nums`, including the empty subset.

## Examples

1. `nums = [1, 2, 3]` → `[[],[3],[2],[2,3],[1],[1,3],[1,2],[1,2,3]]` (any order).
2. `nums = [0]` → `[[],[0]]`.

## Python 3 signature

```python
class Solution:
    def subsets(self, nums: List[int]) -> List[List[int]]:
```

## Interview-grade solution

```python
class Solution:
    def subsets(self, nums: list[int]) -> list[list[int]]:
        result = []

        def backtrack(index: int, path: list[int]) -> None:
            if index == len(nums):
                result.append(path[:])
                return

            # First explore the branch that excludes this value.
            backtrack(index + 1, path)
            path.append(nums[index])
            backtrack(index + 1, path)
            path.pop()

        backtrack(0, [])
        return result
```

## Dry run 1

Input: `nums = [1, 2]`

| `index` | `path` | Action |
|---:|---|---|
| 0 | `[]` | Exclude 1 and recurse |
| 1 | `[]` | Exclude 2; record `[]` |
| 1 | `[2]` | Include 2; record `[2]` |
| 0 | `[1]` | Include 1, then explore both choices for 2 |

Result: `[[],[2],[1],[1,2]]`

## Dry run 2

Input: `nums = [0]`

| Branch | `path` at the base case | Subset recorded |
|---|---|---|
| Exclude 0 | `[]` | `[]` |
| Include 0 | `[0]` | `[0]` |

Result: `[[],[0]]`

## Dry run 3

Input: `nums = []`

| State | Action |
|---|---|
| `index = 0`, `len(nums) = 0`, `path = []` | Base case records the empty subset |

Result: `[[]]`

## Time and space complexity

- **Time:** `O(n * 2^n)` including copying every subset.
- **Space:** `O(n)` auxiliary space for the path and recursion, excluding output.

## Intuition

For each value, make exactly two choices: leave it out or include it. After processing all indices, copy the chosen path into the result. The recursion tree has one leaf for every subset.

## Fully commented solution

```python
class Solution:
    def subsets(self, nums: list[int]) -> list[list[int]]:
        result = []

        def backtrack(index: int, path: list[int]) -> None:
            if index == len(nums):
                # Copy the path because it will be changed while backtracking.
                result.append(path[:])
                return

            # Every value has one branch where it is absent.
            backtrack(index + 1, path)
            # The other branch includes it, then restores the path for its sibling.
            path.append(nums[index])
            backtrack(index + 1, path)
            path.pop()

        backtrack(0, [])
        return result
```

# [90. Subsets II](https://leetcode.com/problems/subsets-ii/)

**Difficulty:** Medium  |  **Pattern:** Backtracking / duplicate-aware subsets

## Problem statement

Return all unique subsets of `nums`, which may contain duplicate values.

## Examples

1. `nums = [1, 2, 2]` → `[[],[1],[1,2],[1,2,2],[2],[2,2]]`.
2. `nums = [0]` → `[[],[0]]`.

## Python 3 signature

```python
class Solution:
    def subsetsWithDup(self, nums: List[int]) -> List[List[int]]:
```

## Interview-grade solution

```python
class Solution:
    def subsetsWithDup(self, nums: list[int]) -> list[list[int]]:
        nums.sort()
        result = []

        def backtrack(start: int, path: list[int]) -> None:
            result.append(path[:])

            for index in range(start, len(nums)):
                # Skip only duplicates at this depth; deeper calls may use another copy.
                if index > start and nums[index] == nums[index - 1]:
                    continue
                path.append(nums[index])
                backtrack(index + 1, path)
                path.pop()

        backtrack(0, [])
        return result
```

## Dry run 1

Input: `nums = [1, 2, 2]`

| `path` | Choice | Action |
|---|---|---|
| `[]` | Record empty subset | Try first `1`, then each unique choice for `2` |
| `[1]` | First `2` | Record `[1,2]` |
| `[1,2]` | Second `2` at deeper depth | Record `[1,2,2]` |
| `[]` | First `2` at root | Record `[2]` and `[2,2]` below it |
| `[]` | Second `2` at root | Skip duplicate branch |

Result: `[[],[1],[1,2],[1,2,2],[2],[2,2]]`

## Dry run 2

Input: `nums = [0]`

| `path` | Subset recorded |
|---|---|
| `[]` | `[]` |
| `[0]` | `[0]` |

Result: `[[],[0]]`

## Dry run 3

Input: `nums = [2, 1, 2]`

After sorting, `nums = [1, 2, 2]`. Equal values are skipped only when another equal value has already started a branch at the same recursion depth; both copies can still appear in `[2,2]`.

Result: `[[],[1],[1,2],[1,2,2],[2],[2,2]]`

## Time and space complexity

- **Time:** `O(n * 2^n)` in the worst case, including copying subsets.
- **Space:** `O(n)` auxiliary space for the path and recursion, excluding output.

## Intuition

Sorting groups duplicate values together. At each recursion level, skip an equal value if its previous copy has already been considered at that same level. This removes duplicate branches while still allowing multiple copies in a subset through deeper recursive calls.

## Fully commented solution

```python
class Solution:
    def subsetsWithDup(self, nums: list[int]) -> list[list[int]]:
        nums.sort()
        result = []

        def backtrack(start: int, path: list[int]) -> None:
            # Every current path is one valid subset, including the empty one.
            result.append(path[:])

            for index in range(start, len(nums)):
                if index > start and nums[index] == nums[index - 1]:
                    continue
                path.append(nums[index])
                backtrack(index + 1, path)
                # Restore the current subset before considering its next extension.
                path.pop()

        backtrack(0, [])
        return result
```

# [79. Word Search](https://leetcode.com/problems/word-search/)

**Difficulty:** Medium  |  **Pattern:** Backtracking / grid DFS with path-local visited state

## Problem statement

Given a character grid and a word, determine whether the word can be formed by adjacent horizontal or vertical cells. A cell cannot be reused in the same path.

## Examples

1. `board = [["A","B","C","E"],["S","F","C","S"],["A","D","E","E"]]`, `word = "ABCCED"` → `True`.
2. Same board, `word = "SEE"` → `True`.
3. Same board, `word = "ABCB"` → `False`.

## Python 3 signature

```python
class Solution:
    def exist(self, board: List[List[str]], word: str) -> bool:
```

## Interview-grade solution

```python
class Solution:
    def exist(self, board: list[list[str]], word: str) -> bool:
        if not word:
            return True
        if not board or not board[0]:
            return False

        rows, columns = len(board), len(board[0])

        def search(row: int, column: int, index: int) -> bool:
            if index == len(word):
                return True
            if not (0 <= row < rows and 0 <= column < columns):
                return False
            if board[row][column] != word[index]:
                return False

            saved = board[row][column]
            board[row][column] = '#'
            found = False
            for row_step, column_step in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                if search(row + row_step, column + column_step, index + 1):
                    found = True
                    break
            board[row][column] = saved
            return found

        return any(
            search(row, column, 0)
            for row in range(rows)
            for column in range(columns)
        )
```

## Dry run 1

Input: `word = "ABCCED"` on the example board.

| Index | Cell | Action |
|---:|---|---|
| 0 | `(0,0) = A` | Start a matching path |
| 1 | `(0,1) = B` | Move right |
| 2 | `(0,2) = C` | Move right |
| 3 | `(1,2) = C` | Move down |
| 4 | `(2,2) = E` | Move down |
| 5 | `(2,1) = D` | Move left; all letters matched |

Result: `True`

## Dry run 2

Input: `word = "SEE"` on the example board.

| Index | Cell | Action |
|---:|---|---|
| 0 | `(1,3) = S` | Start at the matching `S` |
| 1 | `(2,3) = E` | Move down |
| 2 | `(2,2) = E` | Move left; all letters matched |

Result: `True`

## Dry run 3

Input: `word = "ABCB"` on the example board.

The path can match `A`, `B`, and `C`, but its only adjacent `B` is already marked as part of the current path. Backtracking cannot reuse that cell, and all other branches fail.

Result: `False`

## Time and space complexity

- **Time:** `O(R * C * 3^L)` worst case, where `L` is the word length; after the first step, each cell has at most three unvisited neighbors.
- **Space:** `O(L)` for the recursion path.

## Intuition

Try each matching cell as a starting point. At each recursive step, match the next character in one of four directions, temporarily marking the current cell so the path cannot reuse it. Restore the cell before returning so other search branches can use it.

## Fully commented solution

```python
class Solution:
    def exist(self, board: list[list[str]], word: str) -> bool:
        if not word:
            return True
        if not board or not board[0]:
            return False

        rows, columns = len(board), len(board[0])

        def search(row: int, column: int, index: int) -> bool:
            if index == len(word):
                return True
            if not (0 <= row < rows and 0 <= column < columns):
                return False
            if board[row][column] != word[index]:
                return False

            # Mark this cell only for the current path to prevent revisiting it.
            saved = board[row][column]
            board[row][column] = '#'
            found = False
            for row_step, column_step in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                if search(row + row_step, column + column_step, index + 1):
                    found = True
                    break
            # Always restore before returning so sibling paths see the original board.
            board[row][column] = saved
            return found

        return any(
            search(row, column, 0)
            for row in range(rows)
            for column in range(columns)
        )
```

# [53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/)

**Difficulty:** Medium  |  **Pattern:** Divide and conquer / prefix-suffix summaries

## Problem statement

Given an integer array, find the contiguous non-empty subarray with the largest sum and return that sum.

## Examples

1. `nums = [-2,1,-3,4,-1,2,1,-5,4]` → `6`.
2. `nums = [1]` → `1`.
3. `nums = [-2,-1]` → `-1`.

## Python 3 signature

```python
class Solution:
    def maxSubArray(self, nums: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def maxSubArray(self, nums: list[int]) -> int:
        if not nums:
            return 0

        def divide(left: int, right: int) -> tuple[int, int, int, int]:
            if left == right:
                value = nums[left]
                return value, value, value, value

            middle = (left + right) // 2
            left_sum, left_prefix, left_suffix, left_best = divide(left, middle)
            right_sum, right_prefix, right_suffix, right_best = divide(middle + 1, right)

            total = left_sum + right_sum
            prefix = max(left_prefix, left_sum + right_prefix)
            suffix = max(right_suffix, right_sum + left_suffix)
            best = max(left_best, right_best, left_suffix + right_prefix)
            return total, prefix, suffix, best

        return divide(0, len(nums) - 1)[3]
```

## Dry run 1

Input: `nums = [-2,1,-3,4,-1,2,1,-5,4]`

At the top-level split, the left segment is `[-2,1,-3,4,-1]` and the right segment is `[2,1,-5,4]`.

| Summary | Left segment | Right segment |
|---|---:|---:|
| Total sum | -1 | 2 |
| Best prefix sum | 0 | 3 |
| Best suffix sum | 3 | 4 |
| Best subarray sum | 4 | 4 |

The best crossing sum is `3 + 3 = 6`, which is larger than either side's best.

Result: `6`

## Dry run 2

Input: `nums = [1]`

| Recursive range | Total | Prefix | Suffix | Best |
|---|---:|---:|---:|---:|
| `[0, 0]` | 1 | 1 | 1 | 1 |

Result: `1`

## Dry run 3

Input: `nums = [-2, -1]`

| Segment | Best subarray |
|---|---:|
| Left `[-2]` | -2 |
| Right `[-1]` | -1 |
| Crossing `[-2,-1]` | -3 |

The maximum is the right segment's `-1`; the non-empty constraint prevents returning zero.

Result: `-1`

## Time and space complexity

- **Time:** `O(n)`; each segment is combined once.
- **Space:** `O(log n)` for the recursion stack.

## Intuition

The maximum subarray lies entirely in the left half, entirely in the right half, or crosses the midpoint. To combine halves in constant time, each recursive call returns the segment sum, best prefix, best suffix, and best subarray. The crossing candidate is the left best suffix plus the right best prefix.

## Fully commented solution

```python
class Solution:
    def maxSubArray(self, nums: list[int]) -> int:
        if not nums:
            return 0

        def divide(left: int, right: int) -> tuple[int, int, int, int]:
            if left == right:
                value = nums[left]
                return value, value, value, value

            middle = (left + right) // 2
            left_sum, left_prefix, left_suffix, left_best = divide(left, middle)
            right_sum, right_prefix, right_suffix, right_best = divide(middle + 1, right)

            total = left_sum + right_sum
            # A prefix either stays in the left half or consumes all of it and extends right.
            prefix = max(left_prefix, left_sum + right_prefix)
            # A suffix either stays right or joins the left suffix to all of the right half.
            suffix = max(right_suffix, right_sum + left_suffix)
            # A crossing subarray must use a suffix of the left and a prefix of the right.
            best = max(left_best, right_best, left_suffix + right_prefix)
            return total, prefix, suffix, best

        return divide(0, len(nums) - 1)[3]
```

# [108. Convert Sorted Array to Binary Search Tree](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/)

**Difficulty:** Easy  |  **Pattern:** Recursion / balanced divide and conquer

## Problem statement

Given an ascending sorted array, construct a height-balanced binary search tree.

## Examples

1. `nums = [-10,-3,0,5,9]` → A height-balanced BST with root `0`.
2. `nums = [1,3]` → A height-balanced BST with root `1` or `3`.
3. `nums = []` → `None`.

## Python 3 signature

```python
class Solution:
    def sortedArrayToBST(self, nums: List[int]) -> Optional[TreeNode]:
```

## Interview-grade solution

```python
class Solution:
    def sortedArrayToBST(self, nums: list[int]) -> Optional[TreeNode]:
        def build(left: int, right: int) -> Optional[TreeNode]:
            if left > right:
                return None

            middle = (left + right) // 2
            node = TreeNode(nums[middle])
            node.left = build(left, middle - 1)
            node.right = build(middle + 1, right)
            return node

        return build(0, len(nums) - 1)
```

## Dry run 1

Input: `nums = [-10,-3,0,5,9]`

| Range | Middle value | Recursive children |
|---|---:|---|
| `0..4` | 0 | Left `0..1`, right `3..4` |
| `0..1` | -10 | Left empty, right contains -3 |
| `3..4` | 5 | Left empty, right contains 9 |

Resulting tree: root `0`, left child `-10` with right child `-3`, right child `5` with right child `9`.

## Dry run 2

Input: `nums = [1, 3]`

| Range | Middle value | Children |
|---|---:|---|
| `0..1` | 1 | Left empty; right contains 3 |

Result: A balanced BST with root `1` and right child `3`.

## Dry run 3

Input: `nums = []`

| Range | Action |
|---|---|
| `0..-1` | Empty range returns `None` |

Result: `None`

## Time and space complexity

- **Time:** `O(n)`; each array value creates one tree node.
- **Space:** `O(log n)` recursion depth because the tree is balanced, excluding the output tree.

## Intuition

The middle element is a root whose left and right sides contain nearly equal numbers of values. Recursively use the middle of each side for its subtree root. This preserves the search-tree ordering and keeps the tree height balanced.

## Fully commented solution

```python
class Solution:
    def sortedArrayToBST(self, nums: list[int]) -> Optional[TreeNode]:
        def build(left: int, right: int) -> Optional[TreeNode]:
            if left > right:
                return None

            middle = (left + right) // 2
            node = TreeNode(nums[middle])
            # Values left of the middle belong only in the left subtree.
            node.left = build(left, middle - 1)
            # Values right of the middle belong only in the right subtree.
            node.right = build(middle + 1, right)
            return node

        return build(0, len(nums) - 1)
```

# [148. Sort List](https://leetcode.com/problems/sort-list/)

**Difficulty:** Medium  |  **Pattern:** Divide and conquer / linked-list merge sort

## Problem statement

Sort a singly linked list in ascending order and return its head.

## Examples

1. `head = [4,2,1,3]` → `[1,2,3,4]`.
2. `head = [-1,5,3,4,0]` → `[-1,0,3,4,5]`.
3. `head = []` → `[]`.

## Python 3 signature

```python
class Solution:
    def sortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
```

## Interview-grade solution

```python
class Solution:
    def sortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if not head or not head.next:
            return head

        # Find the end of the left half, then sever the list into two smaller lists.
        slow, fast = head, head.next
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
        second = slow.next
        slow.next = None

        left = self.sortList(head)
        right = self.sortList(second)
        return self._merge(left, right)

    def _merge(
        self, left: Optional[ListNode], right: Optional[ListNode]
    ) -> Optional[ListNode]:
        dummy = ListNode(0)
        tail = dummy

        while left and right:
            if left.val <= right.val:
                tail.next = left
                left = left.next
            else:
                tail.next = right
                right = right.next
            tail = tail.next

        tail.next = left or right
        return dummy.next
```

## Dry run 1

Input: `head = [4,2,1,3]`

| Stage | Left list | Right list | Result |
|---|---|---|---|
| Split | `[4,2]` | `[1,3]` | - |
| Sort halves | `[2,4]` | `[1,3]` | - |
| Merge | `[2,4]` | `[1,3]` | `[1,2,3,4]` |

Result: `[1,2,3,4]`

## Dry run 2

Input: `head = [-1,5,3,4,0]`

| Operation | Lists |
|---|---|
| Split | `[-1,5,3]` and `[4,0]` |
| Sort and split recursively | `[-1,3,5]` and `[0,4]` |
| Merge sorted halves | `[-1,0,3,4,5]` |

Result: `[-1,0,3,4,5]`

## Dry run 3

Input: `head = []`

| State | Action |
|---|---|
| `head is None` | Base case returns `None` |

Result: `[]`

## Time and space complexity

- **Time:** `O(n log n)`; each merge level processes all nodes once.
- **Space:** `O(log n)` for recursive calls; list nodes are relinked in place.

## Intuition

Use slow and fast pointers to split the linked list into halves. Recursively sort each half until it contains at most one node, then merge the two sorted lists with a dummy head. The midpoint split keeps the recursion balanced, giving `O(n log n)` time without allocating an array of node values.

## Fully commented solution

```python
class Solution:
    def sortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if not head or not head.next:
            return head

        # Start fast one node ahead so slow stops at the last node of the left half.
        slow, fast = head, head.next
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
        second = slow.next
        slow.next = None

        left = self.sortList(head)
        right = self.sortList(second)
        return self._merge(left, right)

    def _merge(
        self, left: Optional[ListNode], right: Optional[ListNode]
    ) -> Optional[ListNode]:
        dummy = ListNode(0)
        tail = dummy

        while left and right:
            if left.val <= right.val:
                tail.next = left
                left = left.next
            else:
                tail.next = right
                right = right.next
            tail = tail.next

        # Append the remaining sorted suffix; at most one side is non-empty.
        tail.next = left or right
        return dummy.next
```

# [912. Sort an Array](https://leetcode.com/problems/sort-an-array/)

**Difficulty:** Medium  |  **Pattern:** Divide and conquer / merge sort

## Problem statement

Given an integer array, return its values sorted in ascending order.

## Examples

1. `nums = [5,2,3,1]` → `[1,2,3,5]`.
2. `nums = [5,1,1,2,0,0]` → `[0,0,1,1,2,5]`.
3. `nums = []` → `[]`.

## Python 3 signature

```python
class Solution:
    def sortArray(self, nums: List[int]) -> List[int]:
```

## Interview-grade solution

```python
class Solution:
    def sortArray(self, nums: list[int]) -> list[int]:
        if len(nums) <= 1:
            return nums

        middle = len(nums) // 2
        left = self.sortArray(nums[:middle])
        right = self.sortArray(nums[middle:])
        result = []
        left_index = right_index = 0

        while left_index < len(left) and right_index < len(right):
            if left[left_index] <= right[right_index]:
                result.append(left[left_index])
                left_index += 1
            else:
                result.append(right[right_index])
                right_index += 1

        result.extend(left[left_index:])
        result.extend(right[right_index:])
        return result
```

## Dry run 1

Input: `nums = [5,2,3,1]`

| Stage | Left half | Right half | Merged result |
|---|---|---|---|
| Split | `[5,2]` | `[3,1]` | - |
| Recursively sort | `[2,5]` | `[1,3]` | - |
| Merge | `[2,5]` | `[1,3]` | `[1,2,3,5]` |

Result: `[1,2,3,5]`

## Dry run 2

Input: `nums = [5,1,1,2,0,0]`

| Merge | Result |
|---|---|
| Sort left half `[5,1,1]` | `[1,1,5]` |
| Sort right half `[2,0,0]` | `[0,0,2]` |
| Merge both sorted halves | `[0,0,1,1,2,5]` |

Result: `[0,0,1,1,2,5]`

## Dry run 3

Input: `nums = []`

| State | Action |
|---|---|
| Length is 0 | Base case returns the empty list |

Result: `[]`

## Time and space complexity

- **Time:** `O(n log n)`; every recursion level merges `n` values.
- **Space:** `O(n)` for temporary lists and recursive results.

## Intuition

Split the array until each piece contains at most one value, then merge sorted halves by repeatedly taking the smaller front value. The merge work is linear per level, and the number of levels is logarithmic.

## Fully commented solution

```python
class Solution:
    def sortArray(self, nums: list[int]) -> list[int]:
        if len(nums) <= 1:
            return nums

        middle = len(nums) // 2
        left = self.sortArray(nums[:middle])
        right = self.sortArray(nums[middle:])
        result = []
        left_index = right_index = 0

        # Merge by taking the smallest unconsumed value from either sorted half.
        while left_index < len(left) and right_index < len(right):
            if left[left_index] <= right[right_index]:
                result.append(left[left_index])
                left_index += 1
            else:
                result.append(right[right_index])
                right_index += 1

        # Only one half can have unconsumed values after the main loop.
        result.extend(left[left_index:])
        result.extend(right[right_index:])
        return result
```

# [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/)

**Difficulty:** Medium  |  **Pattern:** Recursive quickselect / partition

## Problem statement

Return the kth largest value in an unsorted array. Duplicate values count as separate positions in sorted order.

## Examples

1. `nums = [3,2,1,5,6,4]`, `k = 2` → `5`.
2. `nums = [3,2,3,1,2,4,5,5,6]`, `k = 4` → `4`.
3. `nums = [2,2,2,1]`, `k = 2` → `2`.

## Python 3 signature

```python
class Solution:
    def findKthLargest(self, nums: List[int], k: int) -> int:
```

## Interview-grade solution

```python
import random


class Solution:
    def findKthLargest(self, nums: list[int], k: int) -> int:
        target = len(nums) - k

        def select(left: int, right: int) -> int:
            pivot_index = random.randrange(left, right + 1)
            pivot = nums[pivot_index]
            lower = current = left
            upper = right

            # Group equal values together so duplicate-heavy inputs do not shrink by one.
            while current <= upper:
                if nums[current] < pivot:
                    nums[lower], nums[current] = nums[current], nums[lower]
                    lower += 1
                    current += 1
                elif nums[current] > pivot:
                    nums[current], nums[upper] = nums[upper], nums[current]
                    upper -= 1
                else:
                    current += 1

            if target < lower:
                return select(left, lower - 1)
            if target > upper:
                return select(upper + 1, right)
            return pivot

        return select(0, len(nums) - 1)
```

## Dry run 1

Input: `nums = [3,2,1,5,6,4]`, `k = 2`; the target sorted index is `6 - 2 = 4`.

| Chosen pivot | Array after partition | Equal-value range | Next action |
|---:|---|---|---|
| 4 | `[3,2,1,4,6,5]` | `3..3` | Target 4 lies to the right |
| 5 | `[3,2,1,4,5,6]` | `4..4` | Target lies in the pivot's equal-value range |

Result: `5`

## Dry run 2

Input: `nums = [3,2,3,1,2,4,5,5,6]`, `k = 4`; the target index is `9 - 4 = 5`.

Quickselect partitions around random pivots and recurses only into the side containing index 5. Once index 5 falls in a pivot's equal-value range, that pivot value is the answer.

Result: `4`

## Dry run 3

Input: `nums = [2,2,2,1]`, `k = 2`; the target index is `4 - 2 = 2`.

Duplicates occupy distinct sorted positions. Partitioning places a `2` at index 2, so the kth largest is `2`.

Result: `2`

## Time and space complexity

- **Time:** Expected `O(n)` with randomized pivots; worst case `O(n^2)`.
- **Space:** Expected `O(log n)` recursion depth; worst case `O(n)`.

## Intuition

The kth largest value is at sorted index `len(nums) - k`. Three-way partition around a pivot so values smaller than it, equal to it, and larger than it occupy separate regions. Return the pivot if the target is in the equal region; otherwise recurse only into the one region containing the target. Randomizing the pivot avoids repeatedly choosing a poor boundary, and grouping duplicates prevents repeated equal values from creating one-element progress.

## Fully commented solution

```python
import random


class Solution:
    def findKthLargest(self, nums: list[int], k: int) -> int:
        target = len(nums) - k

        def select(left: int, right: int) -> int:
            # Random pivot selection gives expected linear work across partitions.
            pivot_index = random.randrange(left, right + 1)
            pivot = nums[pivot_index]
            lower = current = left
            upper = right

            # Partition into less-than, equal-to, and greater-than regions.
            while current <= upper:
                if nums[current] < pivot:
                    nums[lower], nums[current] = nums[current], nums[lower]
                    lower += 1
                    current += 1
                elif nums[current] > pivot:
                    nums[current], nums[upper] = nums[upper], nums[current]
                    upper -= 1
                else:
                    current += 1

            if target < lower:
                return select(left, lower - 1)
            if target > upper:
                return select(upper + 1, right)
            return pivot

        return select(0, len(nums) - 1)
```

# [198. House Robber](https://leetcode.com/problems/house-robber/)

**Difficulty:** Medium  |  **Pattern:** Memoized recursion / choose or skip

## Problem statement

Given non-negative house values in a row, choose houses to rob without taking two adjacent houses. Return the maximum amount.

## Examples

1. `nums = [1,2,3,1]` → `4`.
2. `nums = [2,7,9,3,1]` → `12`.
3. `nums = [2,1,1,2]` → `4`.

## Python 3 signature

```python
class Solution:
    def rob(self, nums: List[int]) -> int:
```

## Interview-grade solution

```python
from functools import lru_cache


class Solution:
    def rob(self, nums: list[int]) -> int:
        @lru_cache(maxsize=None)
        def best(index: int) -> int:
            if index >= len(nums):
                return 0
            skip = best(index + 1)
            take = nums[index] + best(index + 2)
            return max(skip, take)

        return best(0)
```

## Dry run 1

Input: `nums = [1,2,3,1]`

| State | Skip option | Take option | `best(index)` |
|---:|---:|---:|---:|
| 4 and beyond | 0 | 0 | 0 |
| 3 | `best(4) = 0` | `1 + best(5) = 1` | 1 |
| 2 | `best(3) = 1` | `3 + best(4) = 3` | 3 |
| 1 | `best(2) = 3` | `2 + best(3) = 3` | 3 |
| 0 | `best(1) = 3` | `1 + best(2) = 4` | 4 |

Result: `4`

## Dry run 2

Input: `nums = [2,7,9,3,1]`

| Index | Best from this index |
|---:|---:|
| 4 | 1 |
| 3 | 3 |
| 2 | 10 |
| 1 | 10 |
| 0 | 12 |

Result: `12`

## Dry run 3

Input: `nums = [2,1,1,2]`

| Choice | Amount |
|---|---:|
| Rob indices 0 and 3 | 4 |
| Rob indices 0 and 2 | 3 |
| Rob indices 1 and 3 | 3 |

The recurrence chooses the best valid combination.

Result: `4`

## Time and space complexity

- **Time:** `O(n)`; each index state is computed once.
- **Space:** `O(n)` for memoized states and recursion.

## Intuition

At each index, either skip the current house and solve from the next index, or rob it and continue two indices later. Memoization ensures each suffix state is computed once rather than exploring the same choices exponentially many times.

## Fully commented solution

```python
from functools import lru_cache


class Solution:
    def rob(self, nums: list[int]) -> int:
        @lru_cache(maxsize=None)
        def best(index: int) -> int:
            if index >= len(nums):
                return 0

            # Skipping keeps the next house available to the recursive decision.
            skip = best(index + 1)
            # Taking this house forces the next choice to start two positions later.
            take = nums[index] + best(index + 2)
            return max(skip, take)

        return best(0)
```

# [300. Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/)

**Difficulty:** Medium  |  **Pattern:** Memoized recursion / increasing subsequence

## Problem statement

Given an integer array, return the length of its longest strictly increasing subsequence. The subsequence need not be contiguous.

## Examples

1. `nums = [10,9,2,5,3,7,101,18]` → `4`.
2. `nums = [0,1,0,3,2,3]` → `4`.
3. `nums = [7,7,7,7,7]` → `1`.

## Python 3 signature

```python
class Solution:
    def lengthOfLIS(self, nums: List[int]) -> int:
```

## Interview-grade solution

```python
from functools import lru_cache


class Solution:
    def lengthOfLIS(self, nums: list[int]) -> int:
        @lru_cache(maxsize=None)
        def length(index: int) -> int:
            best = 1
            for next_index in range(index + 1, len(nums)):
                if nums[next_index] > nums[index]:
                    best = max(best, 1 + length(next_index))
            return best

        return max((length(index) for index in range(len(nums))), default=0)
```

## Dry run 1

Input: `nums = [10,9,2,5,3,7,101,18]`

`length(i)` is the best increasing subsequence that begins at index `i`.

| Value at index | Best length beginning there |
|---|---:|
| 10 | 2 |
| 9 | 2 |
| 2 | 4 |
| 5 | 3 |
| 3 | 3 |
| 7 | 2 |
| 101 | 1 |
| 18 | 1 |

Result: `4`

## Dry run 2

Input: `nums = [0,1,0,3,2,3]`

One longest subsequence is `[0,1,2,3]`; another valid one is `[0,1,3]` but has length 3.

Result: `4`

## Dry run 3

Input: `nums = [7,7,7,7,7]`

No later value is strictly greater than the value at any index, so every cached state returns `1`.

Result: `1`

## Time and space complexity

- **Time:** `O(n^2)`; each of `n` cached states scans later indices.
- **Space:** `O(n)` for memoized states and recursion.

## Intuition

Define `length(i)` as the longest strictly increasing subsequence that starts at index `i`. From that state, any later larger value can be the next element. Memoization ensures each starting index is solved once, and the answer is the maximum over every possible first index.

## Fully commented solution

```python
from functools import lru_cache


class Solution:
    def lengthOfLIS(self, nums: list[int]) -> int:
        @lru_cache(maxsize=None)
        def length(index: int) -> int:
            # The value at index is always a valid one-element subsequence.
            best = 1
            for next_index in range(index + 1, len(nums)):
                if nums[next_index] > nums[index]:
                    # Extend only with a strictly larger value to preserve the invariant.
                    best = max(best, 1 + length(next_index))
            return best

        # Any index can start the globally longest increasing subsequence.
        return max((length(index) for index in range(len(nums))), default=0)
```

# [329. Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/)

**Difficulty:** Hard  |  **Pattern:** DFS recursion / memoized matrix states

## Problem statement

Given an integer matrix, find the length of the longest path that moves horizontally or vertically and strictly increases at every step.

## Examples

1. `matrix = [[9,9,4],[6,6,8],[2,1,1]]` → `4`.
2. `matrix = [[3,4,5],[3,2,6],[2,2,1]]` → `4`.
3. `matrix = [[1]]` → `1`.

## Python 3 signature

```python
class Solution:
    def longestIncreasingPath(self, matrix: List[List[int]]) -> int:
```

## Interview-grade solution

```python
from functools import lru_cache


class Solution:
    def longestIncreasingPath(self, matrix: list[list[int]]) -> int:
        if not matrix or not matrix[0]:
            return 0

        rows, columns = len(matrix), len(matrix[0])
        directions = ((1, 0), (-1, 0), (0, 1), (0, -1))

        @lru_cache(maxsize=None)
        def path(row: int, column: int) -> int:
            best = 1
            for row_step, column_step in directions:
                next_row = row + row_step
                next_column = column + column_step
                if (0 <= next_row < rows and 0 <= next_column < columns
                        and matrix[next_row][next_column] > matrix[row][column]):
                    best = max(best, 1 + path(next_row, next_column))
            return best

        return max(
            path(row, column)
            for row in range(rows)
            for column in range(columns)
        )
```

## Dry run 1

Input: `matrix = [[9,9,4],[6,6,8],[2,1,1]]`

One longest path is `1 -> 2 -> 6 -> 9`.

| Cell | Best increasing path starting there |
|---|---|
| `(2,1) = 1` | `1 -> 2 -> 6 -> 9`, length 4 |
| `(2,0) = 2` | `2 -> 6 -> 9`, length 3 |
| `(1,2) = 8` | `8 -> 9`, length 2 |
| `(0,0) = 9` | Length 1 |

Result: `4`

## Dry run 2

Input: `matrix = [[3,4,5],[3,2,6],[2,2,1]]`

One longest path is `3 -> 4 -> 5 -> 6`; memoized DFS returns length 4 from its starting cell.

Result: `4`

## Dry run 3

Input: `matrix = [[1]]`

The only cell forms a path of length 1; there is no larger adjacent value.

Result: `1`

## Time and space complexity

- **Time:** `O(rows * columns)`; each cell is memoized and checks four neighbors.
- **Space:** `O(rows * columns)` for cached results and recursion.

## Intuition

Let `path(r,c)` be the longest increasing path starting at a cell. Recursively try only adjacent cells with a strictly greater value. Because values strictly increase along every recursive edge, cycles are impossible; memoization lets every cell's answer be reused.

## Fully commented solution

```python
from functools import lru_cache


class Solution:
    def longestIncreasingPath(self, matrix: list[list[int]]) -> int:
        if not matrix or not matrix[0]:
            return 0

        rows, columns = len(matrix), len(matrix[0])
        directions = ((1, 0), (-1, 0), (0, 1), (0, -1))

        @lru_cache(maxsize=None)
        def path(row: int, column: int) -> int:
            # The path may always stop at the current cell.
            best = 1
            for row_step, column_step in directions:
                next_row = row + row_step
                next_column = column + column_step
                if (0 <= next_row < rows and 0 <= next_column < columns
                        and matrix[next_row][next_column] > matrix[row][column]):
                    # Strict increase makes the recursive graph acyclic.
                    best = max(best, 1 + path(next_row, next_column))
            return best

        return max(
            path(row, column)
            for row in range(rows)
            for column in range(columns)
        )
```

# [115. Distinct Subsequences](https://leetcode.com/problems/distinct-subsequences/)

**Difficulty:** Hard  |  **Pattern:** Memoized recursion / include-or-skip counting

## Problem statement

Given strings `s` and `t`, count how many distinct subsequences of `s` equal `t`. A subsequence keeps relative order but may skip characters.

## Examples

1. `s = "rabbbit"`, `t = "rabbit"` → `3`.
2. `s = "babgbag"`, `t = "bag"` → `5`.
3. `s = "abc"`, `t = "abcd"` → `0`.

## Python 3 signature

```python
class Solution:
    def numDistinct(self, s: str, t: str) -> int:
```

## Interview-grade solution

```python
from functools import lru_cache


class Solution:
    def numDistinct(self, s: str, t: str) -> int:
        @lru_cache(maxsize=None)
        def count(source_index: int, target_index: int) -> int:
            if target_index == len(t):
                return 1
            if source_index == len(s):
                return 0

            total = count(source_index + 1, target_index)
            if s[source_index] == t[target_index]:
                total += count(source_index + 1, target_index + 1)
            return total

        return count(0, 0)
```

## Dry run 1

Input: `s = "rabbbit"`, `t = "rabbit"`

The target's `r`, `a`, and final `b`, `i`, `t` have fixed matches; the three source `b` characters can supply the target's two consecutive `b`s in three distinct ways.

Result: `3`

## Dry run 2

Input: `s = "babgbag"`, `t = "bag"`

| Matching indices in `s` | Subsequence |
|---|---|
| `(0, 1, 3)` | `"bag"` |
| `(0, 1, 6)` | `"bag"` |
| `(0, 5, 6)` | `"bag"` |
| `(2, 5, 6)` | `"bag"` |
| `(4, 5, 6)` | `"bag"` |

Result: `5`

## Dry run 3

Input: `s = "abc"`, `t = "abcd"`

The source is exhausted before the target is complete, so the state with `source_index == len(s)` returns `0`.

Result: `0`

## Time and space complexity

- **Time:** `O(len(s) * len(t))` memoized states.
- **Space:** `O(len(s) * len(t))` for the cache and `O(len(s))` recursion depth.

## Intuition

At state `(i,j)`, skip `s[i]` and count matches from the remaining source. If `s[i] == t[j]`, also count the subsequences that use it and advance both indices. Reaching the end of `t` contributes one completed subsequence; running out of `s` first contributes zero.

## Fully commented solution

```python
from functools import lru_cache


class Solution:
    def numDistinct(self, s: str, t: str) -> int:
        @lru_cache(maxsize=None)
        def count(source_index: int, target_index: int) -> int:
            if target_index == len(t):
                # The entire target has been matched in this distinct way.
                return 1
            if source_index == len(s):
                return 0

            # Skipping the current source character is always one possible branch.
            total = count(source_index + 1, target_index)
            if s[source_index] == t[target_index]:
                # Matching consumes this source character and advances the target.
                total += count(source_index + 1, target_index + 1)
            return total

        return count(0, 0)
```

# [2. Add Two Numbers](https://leetcode.com/problems/add-two-numbers/)

**Difficulty:** Medium  |  **Pattern:** Linked-list recursion / carry propagation

## Problem statement

Two non-empty linked lists represent non-negative integers in reverse digit order. Add the numbers and return the sum as a linked list in the same format.

## Examples

1. `l1 = [2,4,3]`, `l2 = [5,6,4]` → `[7,0,8]`.
2. `l1 = [0]`, `l2 = [0]` → `[0]`.
3. `l1 = [9,9,9]`, `l2 = [1]` → `[0,0,0,1]`.

## Python 3 signature

```python
class Solution:
    def addTwoNumbers(self, l1: Optional[ListNode], l2: Optional[ListNode]) -> Optional[ListNode]:
```

## Interview-grade solution

```python
class Solution:
    def addTwoNumbers(
        self, l1: Optional[ListNode], l2: Optional[ListNode]
    ) -> Optional[ListNode]:
        def add(first: Optional[ListNode], second: Optional[ListNode], carry: int) -> Optional[ListNode]:
            if not first and not second and carry == 0:
                return None

            value = carry
            if first:
                value += first.val
                first = first.next
            if second:
                value += second.val
                second = second.next

            node = ListNode(value % 10)
            node.next = add(first, second, value // 10)
            return node

        return add(l1, l2, 0)
```

## Dry run 1

Input: `l1 = [2,4,3]`, `l2 = [5,6,4]`

| Digits added | Carry in | New digit | Carry out |
|---|---:|---:|---:|
| 2 + 5 | 0 | 7 | 0 |
| 4 + 6 | 0 | 0 | 1 |
| 3 + 4 | 1 | 8 | 0 |

Result: `[7,0,8]`

## Dry run 2

Input: `l1 = [0]`, `l2 = [0]`

| Digits added | Carry in | New digit | Carry out |
|---|---:|---:|---:|
| 0 + 0 | 0 | 0 | 0 |

Result: `[0]`

## Dry run 3

Input: `l1 = [9,9,9]`, `l2 = [1]`

| Position | Sum including carry | New digit | Carry out |
|---:|---:|---:|---:|
| 0 | 9 + 1 = 10 | 0 | 1 |
| 1 | 9 + 1 = 10 | 0 | 1 |
| 2 | 9 + 1 = 10 | 0 | 1 |
| 3 | Carry only | 1 | 0 |

Result: `[0,0,0,1]`

## Time and space complexity

- **Time:** `O(max(m,n))` for lists of lengths `m` and `n`.
- **Space:** `O(max(m,n))` for the recursive calls, plus the output nodes.

## Intuition

One recursive call handles one digit position. Add available digits and the incoming carry, create a node for `value % 10`, and pass `value // 10` to the next position. Stop only when both lists and the carry are exhausted.

## Fully commented solution

```python
class Solution:
    def addTwoNumbers(
        self, l1: Optional[ListNode], l2: Optional[ListNode]
    ) -> Optional[ListNode]:
        def add(first: Optional[ListNode], second: Optional[ListNode], carry: int) -> Optional[ListNode]:
            # A final carry must be represented by one more node before stopping.
            if not first and not second and carry == 0:
                return None

            value = carry
            if first:
                value += first.val
                first = first.next
            if second:
                value += second.val
                second = second.next

            node = ListNode(value % 10)
            # The remainder of the sum is exactly the recursively built next pointer.
            node.next = add(first, second, value // 10)
            return node

        return add(l1, l2, 0)
```

# [24. Swap Nodes in Pairs](https://leetcode.com/problems/swap-nodes-in-pairs/)

**Difficulty:** Medium  |  **Pattern:** Linked-list recursion / pair rewiring

## Problem statement

Swap every two adjacent nodes in a linked list and return the new head. Node values must not be changed.

## Examples

1. `head = [1,2,3,4]` → `[2,1,4,3]`.
2. `head = [1,2,3]` → `[2,1,3]`.
3. `head = []` → `[]`.

## Python 3 signature

```python
class Solution:
    def swapPairs(self, head: Optional[ListNode]) -> Optional[ListNode]:
```

## Interview-grade solution

```python
class Solution:
    def swapPairs(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if not head or not head.next:
            return head

        first, second = head, head.next
        first.next = self.swapPairs(second.next)
        second.next = first
        return second
```

## Dry run 1

Input: `head = [1,2,3,4]`

| Pair handled | Pair after swap | Recursively swapped suffix |
|---|---|---|
| `(3,4)` | `4 -> 3` | `None` |
| `(1,2)` | `2 -> 1` | `4 -> 3` |

Result: `[2,1,4,3]`

## Dry run 2

Input: `head = [1,2,3]`

| Step | Resulting links |
|---|---|
| Recursively process suffix `[3]` | `3` remains unchanged |
| Swap first pair | `2 -> 1 -> 3` |

Result: `[2,1,3]`

## Dry run 3

Input: `head = []`

The base case returns the empty head without making a recursive call.

Result: `[]`

## Time and space complexity

- **Time:** `O(n)`; each node is visited once.
- **Space:** `O(n)` recursion depth.

## Intuition

For a pair, keep references to its first and second nodes. Recursively swap everything after the pair, link the first node to that returned suffix, and make the second node point to the first. The second node becomes the head of the current recursive result.

## Fully commented solution

```python
class Solution:
    def swapPairs(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if not head or not head.next:
            return head

        first, second = head, head.next
        # Attach the recursively swapped suffix after the first node.
        first.next = self.swapPairs(second.next)
        # The second node becomes this call's new head.
        second.next = first
        return second
```

# [143. Reorder List](https://leetcode.com/problems/reorder-list/)

**Difficulty:** Medium  |  **Pattern:** Linked-list recursion / middle, reverse, merge

## Problem statement

Reorder `L0 -> L1 -> ... -> Ln` into `L0 -> Ln -> L1 -> Ln-1 -> ...` by changing links only; do not change node values.

## Examples

1. `head = [1,2,3,4]` → `[1,4,2,3]`.
2. `head = [1,2,3,4,5]` → `[1,5,2,4,3]`.
3. `head = [1]` → `[1]`.

## Python 3 signature

```python
class Solution:
    def reorderList(self, head: Optional[ListNode]) -> None:
```

## Interview-grade solution

```python
class Solution:
    def reorderList(self, head: Optional[ListNode]) -> None:
        if not head or not head.next:
            return

        slow, fast = head, head
        while fast.next and fast.next.next:
            slow = slow.next
            fast = fast.next.next

        second = slow.next
        slow.next = None

        previous = None
        while second:
            following = second.next
            second.next = previous
            previous = second
            second = following
        second = previous

        first = head
        while second:
            first_next = first.next
            second_next = second.next
            first.next = second
            second.next = first_next
            first = first_next
            second = second_next
```

## Dry run 1

Input: `head = [1,2,3,4]`

| Phase | First half | Reversed second half |
|---|---|---|
| Split after the middle | `1 -> 2` | `3 -> 4` |
| Reverse right half | `1 -> 2` | `4 -> 3` |
| Alternate links | `1 -> 4 -> 2 -> 3` | - |

Result: `[1,4,2,3]`

## Dry run 2

Input: `head = [1,2,3,4,5]`

| Phase | First half | Reversed second half |
|---|---|---|
| Split after the middle | `1 -> 2 -> 3` | `4 -> 5` |
| Reverse right half | `1 -> 2 -> 3` | `5 -> 4` |
| Alternate links | `1 -> 5 -> 2 -> 4 -> 3` | - |

Result: `[1,5,2,4,3]`

## Dry run 3

Input: `head = [1]`

The list has fewer than two nodes, so it is already in the required order.

Result: `[1]`

## Time and space complexity

- **Time:** `O(n)` to find the middle, reverse, and merge.
- **Space:** `O(1)` auxiliary space; nodes are relinked in place.

## Intuition

Find the end of the left half, detach and reverse the right half, then weave one node from each half. Detaching before reversal is essential: it keeps the two chains disjoint and prevents cycles while rewiring.

## Fully commented solution

```python
class Solution:
    def reorderList(self, head: Optional[ListNode]) -> None:
        if not head or not head.next:
            return

        # Leave the middle node in the first half for odd-length lists.
        slow, fast = head, head
        while fast.next and fast.next.next:
            slow = slow.next
            fast = fast.next.next

        second = slow.next
        slow.next = None

        # Reverse the detached right half so its farthest node comes first.
        previous = None
        while second:
            following = second.next
            second.next = previous
            previous = second
            second = following
        second = previous

        # Weave the reversed half into the gaps of the original left half.
        first = head
        while second:
            first_next = first.next
            second_next = second.next
            first.next = second
            second.next = first_next
            first = first_next
            second = second_next
```

# [247. Strobogrammatic Number II](https://leetcode.com/problems/strobogrammatic-number-ii/)

**Difficulty:** Medium  |  **Pattern:** Recursion / center-out mirrored construction

## Problem statement

Given `n`, return all length-`n` numbers that look the same after a 180-degree rotation.

## Examples

1. `n = 1` → `["0","1","8"]`.
2. `n = 2` → `["11","69","88","96"]`.
3. `n = 3` → `["101","609","808","906","111","619","818","916","181","689","888","986"]`.

## Python 3 signature

```python
class Solution:
    def findStrobogrammatic(self, n: int) -> List[str]:
```

## Interview-grade solution

```python
class Solution:
    def findStrobogrammatic(self, n: int) -> list[str]:
        def build(length: int) -> list[str]:
            if length == 0:
                return ['']
            if length == 1:
                return ['0', '1', '8']

            result = []
            for middle in build(length - 2):
                for left, right in (
                    ('0', '0'), ('1', '1'), ('6', '9'), ('8', '8'), ('9', '6')
                ):
                    if length != n or left != '0':
                        result.append(left + middle + right)
            return result

        return build(n)
```

## Dry run 1

Input: `n = 2`

The inner call returns `[""]`; surrounding it with valid mirrored pairs, excluding outer `0`, gives:

| Pair | Number |
|---|---|
| `1 / 1` | `"11"` |
| `6 / 9` | `"69"` |
| `8 / 8` | `"88"` |
| `9 / 6` | `"96"` |

Result: `["11","69","88","96"]`

## Dry run 2

Input: `n = 1`

The center base case directly returns the digits that rotate to themselves.

Result: `["0","1","8"]`

## Dry run 3

Input: `n = 3`

Place each valid center between the four allowed non-leading-zero outer pairs.

Result: `["101","609","808","906","111","619","818","916","181","689","888","986"]`

## Time and space complexity

- **Time:** `O(n * 5^(n/2))` in the output-size upper bound.
- **Space:** `O(n)` recursion depth, excluding the generated strings.

## Intuition

Build from the center outward. The center is empty for even lengths or one of `0`, `1`, and `8` for odd lengths. Each larger result is formed by surrounding a smaller valid result with one rotationally matching pair. The outermost pair cannot be `0/0`, because that would create a leading zero.

## Fully commented solution

```python
class Solution:
    def findStrobogrammatic(self, n: int) -> list[str]:
        def build(length: int) -> list[str]:
            if length == 0:
                return ['']
            if length == 1:
                return ['0', '1', '8']

            result = []
            for middle in build(length - 2):
                for left, right in (
                    ('0', '0'), ('1', '1'), ('6', '9'), ('8', '8'), ('9', '6')
                ):
                    # Only the outermost pair is forbidden from introducing a leading zero.
                    if length != n or left != '0':
                        result.append(left + middle + right)
            return result

        return build(n)
```

# [255. Verify Preorder Sequence in Binary Search Tree](https://leetcode.com/problems/verify-preorder-sequence-in-binary-search-tree/)

**Difficulty:** Medium  |  **Pattern:** Recursive preorder parsing / BST bounds

## Problem statement

Given a sequence, determine whether it can be the preorder traversal of a binary search tree with distinct values.

## Examples

1. `preorder = [5,2,6,1,3]` → `False`.
2. `preorder = [5,2,1,3,6]` → `True`.
3. `preorder = [2,1,3]` → `True`.

## Python 3 signature

```python
class Solution:
    def verifyPreorder(self, preorder: List[int]) -> bool:
```

## Interview-grade solution

```python
class Solution:
    def verifyPreorder(self, preorder: list[int]) -> bool:
        index = 0

        def consume(lower: float, upper: float) -> None:
            nonlocal index
            if index == len(preorder):
                return

            value = preorder[index]
            if not lower < value < upper:
                return

            index += 1
            consume(lower, value)
            consume(value, upper)

        consume(float('-inf'), float('inf'))
        return index == len(preorder)
```

## Dry run 1

Input: `preorder = [5,2,6,1,3]`

| Value | Allowed range when considered | Action |
|---:|---|---|
| 5 | `(-inf, inf)` | Consume as root |
| 2 | `(-inf, 5)` | Consume in the left subtree |
| 6 | `(-inf, 2)` then `(2, 5)` | Outside both left-subtree ranges; leave unconsumed |
| 6 | `(5, inf)` | Consume as right child |
| 1 | `(5, 6)` | Outside range; later values also remain unconsumed |

Not every value is consumed in preorder order.

Result: `False`

## Dry run 2

Input: `preorder = [5,2,1,3,6]`

The root `5` consumes `2` and `1` in its left subtree, then `3` as the right child of `2`, and finally `6` in the root's right subtree. The input cursor reaches the end.

Result: `True`

## Dry run 3

Input: `preorder = [2,1,3]`

| Value | Allowed range | Placement |
|---:|---|---|
| 2 | `(-inf, inf)` | Root |
| 1 | `(-inf, 2)` | Left subtree |
| 3 | `(2, inf)` | Right subtree |

Result: `True`

## Time and space complexity

- **Time:** `O(n)`; each value is consumed at most once.
- **Space:** `O(h)` recursion depth, up to `O(n)` for a skewed tree.

## Intuition

Preorder visits a subtree root before its children. Pass each recursive subtree a strict `(lower, upper)` value range. Consume the next sequence value only if it belongs in that range; recursively parse its left and right subtrees. The sequence is valid exactly when every value is consumed.

## Fully commented solution

```python
class Solution:
    def verifyPreorder(self, preorder: list[int]) -> bool:
        index = 0

        def consume(lower: float, upper: float) -> None:
            nonlocal index
            if index == len(preorder):
                return

            value = preorder[index]
            if not lower < value < upper:
                # This value belongs to an ancestor or a later subtree, not this range.
                return

            index += 1
            consume(lower, value)
            consume(value, upper)

        consume(float('-inf'), float('inf'))
        return index == len(preorder)
```

# [390. Elimination Game](https://leetcode.com/problems/elimination-game/)

**Difficulty:** Medium  |  **Pattern:** Recursion / shrinking arithmetic progression

## Problem statement

Starting with the integers from `1` to `n`, repeatedly remove every other number, alternating left-to-right and right-to-left. Return the last remaining number.

## Examples

1. `n = 9` → `6`.
2. `n = 1` → `1`.
3. `n = 10` → `8`.

## Python 3 signature

```python
class Solution:
    def lastRemaining(self, n: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def lastRemaining(self, n: int) -> int:
        def eliminate(
            head: int, remaining: int, step: int, left_to_right: bool
        ) -> int:
            if remaining == 1:
                return head

            if left_to_right or remaining % 2 == 1:
                head += step
            return eliminate(head, remaining // 2, step * 2, not left_to_right)

        return eliminate(1, n, 1, True)
```

## Dry run 1

Input: `n = 9`

| Round | Direction | Head before round | Remaining | Head after round | New step |
|---:|---|---:|---:|---:|---:|
| 1 | Left to right | 1 | 9 | 2 | 2 |
| 2 | Right to left | 2 | 4 | 2 | 4 |
| 3 | Left to right | 2 | 2 | 6 | 8 |

One value remains.

Result: `6`

## Dry run 2

Input: `n = 1`

The base case has one remaining value and returns `head = 1`.

Result: `1`

## Dry run 3

Input: `n = 10`

| Round | Direction | Head before round | Remaining | Head after round |
|---:|---|---:|---:|---:|
| 1 | Left to right | 1 | 10 | 2 |
| 2 | Right to left | 2 | 5 | 4 |
| 3 | Left to right | 4 | 2 | 8 |

Result: `8`

## Time and space complexity

- **Time:** `O(log n)`; the remaining count is halved each round.
- **Space:** `O(log n)` for the recursion stack.

## Intuition

The remaining values always form an arithmetic progression described by its first value (`head`), count, and gap (`step`). Each round halves the count and doubles the gap. A left-to-right round always removes the old head; a right-to-left round removes it only when the count is odd.

## Fully commented solution

```python
class Solution:
    def lastRemaining(self, n: int) -> int:
        def eliminate(
            head: int, remaining: int, step: int, left_to_right: bool
        ) -> int:
            if remaining == 1:
                return head

            # From the right, the first value shifts only when an odd count is removed.
            if left_to_right or remaining % 2 == 1:
                head += step
            return eliminate(head, remaining // 2, step * 2, not left_to_right)

        return eliminate(1, n, 1, True)
```

# [394. Decode String](https://leetcode.com/problems/decode-string/)

**Difficulty:** Medium  |  **Pattern:** Recursive parsing / nested repetition

## Problem statement

Decode an encoded string where `k[encoded_string]` means the bracketed substring is repeated `k` times. Encoded sections may be nested.

## Examples

1. `s = "3[a]2[bc]"` → `"aaabcbc"`.
2. `s = "3[a2[c]]"` → `"accaccacc"`.
3. `s = "10[a]"` → `"aaaaaaaaaa"`.

## Python 3 signature

```python
class Solution:
    def decodeString(self, s: str) -> str:
```

## Interview-grade solution

```python
class Solution:
    def decodeString(self, s: str) -> str:
        index = 0

        def decode() -> str:
            nonlocal index
            parts = []

            while index < len(s) and s[index] != ']':
                if s[index].isalpha():
                    parts.append(s[index])
                    index += 1
                    continue

                repeat = 0
                while index < len(s) and s[index].isdigit():
                    repeat = repeat * 10 + int(s[index])
                    index += 1

                index += 1
                inner = decode()
                index += 1
                parts.append(inner * repeat)

            return ''.join(parts)

        return decode()
```

## Dry run 1

Input: `s = "3[a]2[bc]"`

| Encoded section | Recursive result | Action |
|---|---|---|
| `3[a]` | `"aaa"` | Decode `a`, then repeat 3 times |
| `2[bc]` | `"bcbc"` | Decode `bc`, then repeat 2 times |
| Whole string | `"aaabcbc"` | Concatenate both decoded sections |

Result: `"aaabcbc"`

## Dry run 2

Input: `s = "3[a2[c]]"`

| Parsing step | Result |
|---|---|
| Decode inner `2[c]` | `"cc"` |
| Finish current outer contents `a + "cc"` | `"acc"` |
| Repeat outer contents 3 times | `"accaccacc"` |

Result: `"accaccacc"`

## Dry run 3

Input: `s = "10[a]"`

The digit loop reads both characters in `10`, then the recursive call decodes `a` and the caller repeats it ten times.

Result: `"aaaaaaaaaa"`

## Time and space complexity

- **Time:** `O(n * m)` worst case, where `n` is encoded length and `m` is decoded length; nested Python string construction may copy intermediate results.
- **Space:** `O(n + m)` for recursive context and the decoded output.

## Intuition

A recursive call decodes one bracket level and stops at its matching `]`. The caller reads the possibly multi-digit repeat count, enters the nested call, skips the closing bracket, and appends the repeated decoded result. Nested expressions resolve from the inside out.

## Fully commented solution

```python
class Solution:
    def decodeString(self, s: str) -> str:
        index = 0

        def decode() -> str:
            nonlocal index
            parts = []

            # This call owns the text up to its matching closing bracket.
            while index < len(s) and s[index] != ']':
                if s[index].isalpha():
                    parts.append(s[index])
                    index += 1
                    continue

                repeat = 0
                while index < len(s) and s[index].isdigit():
                    repeat = repeat * 10 + int(s[index])
                    index += 1

                index += 1  # Move past '[' before parsing the nested contents.
                inner = decode()
                index += 1  # The recursive call stops at ']', so consume it here.
                parts.append(inner * repeat)

            return ''.join(parts)

        return decode()
```

# [439. Ternary Expression Parser](https://leetcode.com/problems/ternary-expression-parser/)

**Difficulty:** Medium  |  **Pattern:** Recursive expression parsing

## Problem statement

Parse a valid ternary expression containing single-character operands and return its evaluated result. Ternary expressions associate from right to left.

## Examples

1. `expression = "T?2:3"` → `"2"`.
2. `expression = "F?1:T?4:5"` → `"4"`.
3. `expression = "T?T?F:5:3"` → `"F"`.

## Python 3 signature

```python
class Solution:
    def parseTernary(self, expression: str) -> str:
```

## State maintained

`start` identifies the currently selected subexpression. A precomputed map identifies the colon paired with each question mark at the same nesting level.

## Brute force

Repeatedly substitute innermost ternary expressions. This rescans and rebuilds strings, while the expression can be evaluated directly from its nested structure.

## Key observation

The matching colon is the first colon at the question mark's nesting depth. Precompute these pairs once. Since each condition selects exactly one recursive branch, follow those tail-recursive choices in a loop to avoid Python call-depth limits.

## Interview-grade solution

```python
class Solution:
    def parseTernary(self, expression: str) -> str:
        question_stack = []
        colon_for_question = {}
        for index, character in enumerate(expression):
            if character == '?':
                question_stack.append(index)
            elif character == ':':
                question_index = question_stack.pop()
                colon_for_question[question_index] = index

        start = 0
        while start + 1 < len(expression) and expression[start + 1] == '?':
            colon = colon_for_question[start + 1]
            if expression[start] == 'T':
                start += 2
            else:
                start = colon + 1

        return expression[start]
```

## Dry run 1

Input: `expression = "T?2:3"`

The `?` at index `1` matches the `:` at index `3`. Since the condition is `T`, evaluate the true branch beginning at index `2`.

Result: `"2"`

## Dry run 2

Input: `expression = "F?1:T?4:5"`

The outer condition is `F`, so skip its true branch and evaluate the nested expression `T?4:5`. Its condition is true, so the selected leaf is `4`.

Result: `"4"`

## Dry run 3

Input: `expression = "T?T?F:5:3"`

The outer condition selects `T?F:5`. That nested condition is true and selects `F`.

Result: `"F"`

## Time and space complexity

- **Time:** `O(n)` to pair delimiters and evaluate the selected branches.
- **Space:** `O(n)` for the pairing map and matching stack; branch evaluation uses `O(1)` extra space.

## Intuition

A ternary expression is a condition followed by two recursively structured branches. Pairing each `?` with its corresponding `:` avoids rescanning nested text. The recursive choice is tail-only, so a loop can evaluate the selected branch without building a deep Python call stack.

## Cheat sheet

Pair `?` and `:` by nesting depth; move to the true branch for `T`, otherwise move just after the matching colon.

## Interview trigger

Use recursive parsing when an expression contains nested operators whose branches have the same grammar as the full expression; tail-only branches can be followed iteratively to avoid stack limits.

## Common mistakes

- Splitting at the first colon, even when it belongs to a nested ternary.
- Parsing the expression left-to-right without respecting right associativity.
- Re-scanning the remaining suffix at every recursive level.

## Fully commented solution

```python
class Solution:
    def parseTernary(self, expression: str) -> str:
        question_stack = []
        colon_for_question = {}
        for index, character in enumerate(expression):
            if character == '?':
                question_stack.append(index)
            elif character == ':':
                # The nearest unmatched question mark owns this colon.
                question_index = question_stack.pop()
                colon_for_question[question_index] = index

        start = 0
        while start + 1 < len(expression) and expression[start + 1] == '?':
            colon = colon_for_question[start + 1]
            # Follow only the branch selected by the current condition.
            if expression[start] == 'T':
                start += 2
            else:
                start = colon + 1

        return expression[start]
```

# [486. Predict the Winner](https://leetcode.com/problems/predict-the-winner/)

**Difficulty:** Medium  |  **Pattern:** Memoized interval game recursion

## Problem statement

Two players alternately take a number from either end of `nums`. Both play optimally. Return whether the first player can finish with at least as many points as the second.

## Examples

1. `nums = [1,5,2]` → `False`.
2. `nums = [1,5,233,7]` → `True`.
3. `nums = [0]` → `True`.

## Python 3 signature

```python
class Solution:
    def predictTheWinner(self, nums: List[int]) -> bool:
```

## State maintained

`difference(left, right)` is the best score advantage the current player can secure over the opponent using that interval.

## Brute force

Recursively explore both endpoint choices without caching. Many game sequences reach the same interval, so this repeats work exponentially.

## Key observation

After taking an endpoint, the opponent becomes the current player for the remaining interval. Subtract the opponent's best advantage from the value just taken.

## Interview-grade solution

```python
from functools import lru_cache


class Solution:
    def predictTheWinner(self, nums: list[int]) -> bool:
        @lru_cache(maxsize=None)
        def difference(left: int, right: int) -> int:
            if left == right:
                return nums[left]

            take_left = nums[left] - difference(left + 1, right)
            take_right = nums[right] - difference(left, right - 1)
            return max(take_left, take_right)

        return difference(0, len(nums) - 1) >= 0
```

## Dry run 1

Input: `nums = [1,5,2]`

- Take `1`: the opponent can secure an advantage of `5 - 2 = 3`, leaving `1 - 3 = -2`.
- Take `2`: the opponent can secure `5 - 1 = 4`, leaving `2 - 4 = -2`.

The best possible difference is negative.

Result: `False`

## Dry run 2

Input: `nums = [1,5,233,7]`

Taking `1` leaves `[5,233,7]`, whose best advantage for the next player is `-221`; the resulting difference is `1 - (-221) = 222`. Taking `7` leaves `[1,5,233]`, whose best advantage is `229`, so that choice gives `7 - 229 = -222`. The first player chooses the better endpoint.

Result: `True`

## Dry run 3

Input: `nums = [0]`

The only interval has one value, so the score difference is `0`.

Result: `True`

## Time and space complexity

- **Time:** `O(n^2)` memoized intervals.
- **Space:** `O(n^2)` cache and `O(n)` recursion depth.

## Intuition

Keep one signed value rather than tracking both players' scores. Every move changes whose advantage is being measured, so the remaining interval's optimal difference is subtracted from the value taken.

## Cheat sheet

For either endpoint: `current advantage = picked value - opponent's best advantage`.

## Interview trigger

Use interval recursion when two optimal players repeatedly choose from either end of a sequence.

## Common mistakes

- Maximizing only the first player's raw score.
- Adding the opponent's advantage instead of subtracting it.
- Omitting memoization for repeated intervals.

## Fully commented solution

```python
from functools import lru_cache


class Solution:
    def predictTheWinner(self, nums: list[int]) -> bool:
        @lru_cache(maxsize=None)
        def difference(left: int, right: int) -> int:
            if left == right:
                return nums[left]

            # The next player becomes the perspective of the remaining interval.
            take_left = nums[left] - difference(left + 1, right)
            take_right = nums[right] - difference(left, right - 1)
            return max(take_left, take_right)

        # A nonnegative advantage means the first player can tie or win.
        return difference(0, len(nums) - 1) >= 0
```

# [544. Output Contest Matches](https://leetcode.com/problems/output-contest-matches/)

**Difficulty:** Medium  |  **Pattern:** Recursive tournament construction

## Problem statement

For `n` teams, pair the first and last teams, the second and second-last teams, and so on. Repeat this pairing on each round's bracket strings until one final match remains.

## Examples

1. `n = 2` → `"(1,2)"`.
2. `n = 4` → `"((1,4),(2,3))"`.
3. `n = 8` → `"(((1,8),(4,5)),((2,7),(3,6)))"`.

## Python 3 signature

```python
class Solution:
    def findContestMatch(self, n: int) -> str:
```

## State maintained

`matches` contains each bracket string in the current round, in team order.

## Brute force

Repeatedly build and retain every round's arrays. The recursive construction is equally clear, and each team is combined once per round.

## Key observation

Every round pairs the outermost current entries, not adjacent entries. The resulting pair becomes one entry in the next round.

## Interview-grade solution

```python
class Solution:
    def findContestMatch(self, n: int) -> str:
        def combine(matches: list[str]) -> str:
            if len(matches) == 1:
                return matches[0]

            next_round = []
            for left in range(len(matches) // 2):
                right = len(matches) - 1 - left
                next_round.append(f"({matches[left]},{matches[right]})")
            return combine(next_round)

        matches = [
            f"({team},{n + 1 - team})"
            for team in range(1, n // 2 + 1)
        ]
        return combine(matches)
```

## Dry run 1

Input: `n = 2`

The first round has one pair, `(1,2)`, so the recursion is already at its base case.

Result: `"(1,2)"`

## Dry run 2

Input: `n = 4`

| Round | Matches |
|---|---|
| First | `(1,4)`, `(2,3)` |
| Final | `((1,4),(2,3))` |

Result: `"((1,4),(2,3))"`

## Dry run 3

Input: `n = 8`

First round: `(1,8)`, `(2,7)`, `(3,6)`, `(4,5)`.

Next round pairs the outside entries, producing `((1,8),(4,5))` and `((2,7),(3,6))`; pairing those yields the final bracket.

Result: `"(((1,8),(4,5)),((2,7),(3,6)))"`

## Time and space complexity

- **Time:** `O(n log^2 n)` characters are emitted across the recursively constructed rounds.
- **Space:** `O(n log^2 n)` in the worst case because earlier round strings remain referenced during recursive calls.

## Intuition

The base case is a single match string. Each recursive level turns the current round into a smaller list by pairing entries from opposite ends.

## Cheat sheet

Seed with mirrored teams; recursively pair the first and last current matches.

## Interview trigger

Use recursive construction when each round combines a symmetric set of current results into a smaller structure.

## Common mistakes

- Pairing adjacent entries rather than opposite ends.
- Reversing the mirror order in later rounds.
- Forgetting that `n` is a power of two, so each round has an even number of entries until the base case.

## Fully commented solution

```python
class Solution:
    def findContestMatch(self, n: int) -> str:
        def combine(matches: list[str]) -> str:
            if len(matches) == 1:
                return matches[0]

            next_round = []
            for left in range(len(matches) // 2):
                right = len(matches) - 1 - left
                # Opposite ends of the bracket meet in each match.
                next_round.append(f"({matches[left]},{matches[right]})")
            return combine(next_round)

        # The opening round pairs the lowest and highest seed numbers.
        matches = [
            f"({team},{n + 1 - team})"
            for team in range(1, n // 2 + 1)
        ]
        return combine(matches)
```

# [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/)

**Difficulty:** Easy  |  **Pattern:** Linked-list structural recursion

## Problem statement

Merge two sorted linked lists by reusing their nodes, and return the head of the merged sorted list.

## Examples

1. `list1 = [1,2,4]`, `list2 = [1,3,4]` → `[1,1,2,3,4,4]`.
2. `list1 = []`, `list2 = []` → `[]`.
3. `list1 = []`, `list2 = [0]` → `[0]`.

## Python 3 signature

```python
class Solution:
    def mergeTwoLists(
        self, list1: Optional[ListNode], list2: Optional[ListNode]
    ) -> Optional[ListNode]:
```

## State maintained

Each call receives two sorted suffixes and returns the head of their merged suffix.

## Brute force

Copy all values into an array, sort them, and build a new list. This uses extra space and ignores that both inputs are already sorted.

## Key observation

The smaller current head must be first in the merged suffix. Recursively merge its remaining nodes with the other list.

## Interview-grade solution

```python
class Solution:
    def mergeTwoLists(
        self, list1: Optional[ListNode], list2: Optional[ListNode]
    ) -> Optional[ListNode]:
        if not list1:
            return list2
        if not list2:
            return list1

        if list1.val <= list2.val:
            list1.next = self.mergeTwoLists(list1.next, list2)
            return list1

        list2.next = self.mergeTwoLists(list1, list2.next)
        return list2
```

## Dry run 1

Input: `list1 = [1,2,4]`, `list2 = [1,3,4]`

The equal `1` heads select `list1` first. The next comparisons select `list2`'s `1`, then `list1`'s `2`, `list2`'s `3`, and the remaining `4` nodes.

Result: `[1,1,2,3,4,4]`

## Dry run 2

Input: `list1 = []`, `list2 = []`

The first base case returns the empty second list.

Result: `[]`

## Dry run 3

Input: `list1 = []`, `list2 = [0]`

The first base case returns `list2` unchanged.

Result: `[0]`

## Time and space complexity

- **Time:** `O(n + m)`; each node is selected once.
- **Space:** `O(n + m)` recursion depth.

## Intuition

The smaller head is guaranteed to precede every remaining node in the other list. Keep that node, and let the recursive call solve the smaller suffix problem.

## Cheat sheet

Choose the smaller head; attach the recursive merge of the remaining suffixes.

## Interview trigger

Use structural recursion when sorted linked-list heads determine the next node in the answer.

## Common mistakes

- Returning a value instead of the selected node.
- Forgetting to reassign the selected node's `next`.
- Failing to return the nonempty suffix when the other list ends.

## Fully commented solution

```python
class Solution:
    def mergeTwoLists(
        self, list1: Optional[ListNode], list2: Optional[ListNode]
    ) -> Optional[ListNode]:
        if not list1:
            return list2
        if not list2:
            return list1

        if list1.val <= list2.val:
            # Preserve the smaller head and connect it to the merged suffix.
            list1.next = self.mergeTwoLists(list1.next, list2)
            return list1

        list2.next = self.mergeTwoLists(list1, list2.next)
        return list2
```

# [203. Remove Linked List Elements](https://leetcode.com/problems/remove-linked-list-elements/)

**Difficulty:** Easy  |  **Pattern:** Linked-list structural recursion

## Problem statement

Remove every node whose value equals `val` and return the resulting list's head.

## Examples

1. `head = [1,2,6,3,4,5,6]`, `val = 6` → `[1,2,3,4,5]`.
2. `head = []`, `val = 1` → `[]`.
3. `head = [7,7,7,7]`, `val = 7` → `[]`.

## Python 3 signature

```python
class Solution:
    def removeElements(
        self, head: Optional[ListNode], val: int
    ) -> Optional[ListNode]:
```

## State maintained

Each call returns the filtered version of the list beginning at `head`.

## Brute force

Repeatedly search for and remove matching nodes. This revisits list structure unnecessarily; one recursive pass can filter each suffix.

## Key observation

Filter `head.next` first. Then either discard `head` by returning the filtered suffix, or keep it and link it to that suffix.

## Interview-grade solution

```python
class Solution:
    def removeElements(
        self, head: Optional[ListNode], val: int
    ) -> Optional[ListNode]:
        if not head:
            return None

        head.next = self.removeElements(head.next, val)
        return head.next if head.val == val else head
```

## Dry run 1

Input: `head = [1,2,6,3,4,5,6]`, `val = 6`

Unwinding from the tail removes the final `6`, keeps `5`, `4`, and `3`, removes the earlier `6`, then keeps `2` and `1`.

Result: `[1,2,3,4,5]`

## Dry run 2

Input: `head = []`, `val = 1`

The empty-list base case returns `None`.

Result: `[]`

## Dry run 3

Input: `head = [7,7,7,7]`, `val = 7`

Each call filters to an empty suffix, then discards its current `7`.

Result: `[]`

## Time and space complexity

- **Time:** `O(n)`; each node is handled once.
- **Space:** `O(n)` recursion depth.

## Intuition

The recursive result already contains only valid nodes from the tail. The current call has just one decision left: keep the current node or bypass it.

## Cheat sheet

Filter the suffix; return the suffix if the current node matches, otherwise reconnect and return the current node.

## Interview trigger

Use suffix recursion when each linked-list node can be retained or removed independently based on its value.

## Common mistakes

- Not assigning the recursive result back to `head.next`.
- Removing a matching node without returning the filtered suffix.
- Mishandling consecutive matching values at the head.

## Fully commented solution

```python
class Solution:
    def removeElements(
        self, head: Optional[ListNode], val: int
    ) -> Optional[ListNode]:
        if not head:
            return None

        # The suffix is already filtered before deciding whether this node stays.
        head.next = self.removeElements(head.next, val)
        return head.next if head.val == val else head
```

# [206. Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/)

**Difficulty:** Easy  |  **Pattern:** Linked-list structural recursion

## Problem statement

Reverse a singly linked list and return the new head.

## Examples

1. `head = [1,2,3,4,5]` → `[5,4,3,2,1]`.
2. `head = [1,2]` → `[2,1]`.
3. `head = []` → `[]`.

## Python 3 signature

```python
class Solution:
    def reverseList(self, head: Optional[ListNode]) -> Optional[ListNode]:
```

## State maintained

Each call reverses the suffix beginning at `head` and returns that suffix's new head.

## Brute force

Copy nodes into an array and rebuild in reverse order. This takes `O(n)` extra space and does not use the linked structure directly.

## Key observation

Once the tail is reversed, the old `head.next` is the new tail of that suffix. Reverse its link toward `head`, then detach `head` from its former successor.

## Interview-grade solution

```python
class Solution:
    def reverseList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if not head or not head.next:
            return head

        new_head = self.reverseList(head.next)
        head.next.next = head
        head.next = None
        return new_head
```

## Dry run 1

Input: `head = [1,2,3]`

The recursive calls reach `3`. On the way back, `2.next.next = 2` creates `3 -> 2`; then `1.next.next = 1` creates `2 -> 1`. Each old forward link is cleared.

Result: `[3,2,1]`

## Dry run 2

Input: `head = [1,2]`

The base case returns node `2`; the caller points `2` back to `1` and clears `1.next`.

Result: `[2,1]`

## Dry run 3

Input: `head = []`

The base case returns `None` without changing any links.

Result: `[]`

## Time and space complexity

- **Time:** `O(n)`; each node is visited once.
- **Space:** `O(n)` recursion depth.

## Intuition

Let recursion reverse the tail first. During unwinding, the old forward edge can safely be reversed because its destination has already been processed.

## Cheat sheet

Reverse the tail; point the old successor back to the current node; clear the current forward link.

## Interview trigger

Use recursive structural decomposition when reversing a list by treating the tail as a smaller list.

## Common mistakes

- Returning `head` instead of the new head from the base case.
- Forgetting to clear `head.next`, which creates a cycle.
- Reversing the link before the recursive suffix is ready.

## Fully commented solution

```python
class Solution:
    def reverseList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if not head or not head.next:
            return head

        # The old tail becomes the head of the entire reversed list.
        new_head = self.reverseList(head.next)
        # Reverse the edge from the old successor back to this node.
        head.next.next = head
        # Detach the old forward edge so the new tail terminates.
        head.next = None
        return new_head
```

# [234. Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/)

**Difficulty:** Easy  |  **Pattern:** Recursive linked-list comparison

## Problem statement

Return whether a singly linked list reads the same forward and backward.

## Examples

1. `head = [1,2,2,1]` → `True`.
2. `head = [1,2]` → `False`.
3. `head = [1]` → `True`.

## Python 3 signature

```python
class Solution:
    def isPalindrome(self, head: Optional[ListNode]) -> bool:
```

## State maintained

The recursive parameter walks from the head toward the tail. A mutable `front` reference advances from the head as calls unwind.

## Brute force

Copy all values into an array and compare mirrored indices. This is simple but uses `O(n)` auxiliary storage.

## Key observation

Recursion unwinds from tail to head, providing a right-to-left traversal. Compare each returning node with the current left-to-right `front` node.

## Interview-grade solution

```python
class Solution:
    def isPalindrome(self, head: Optional[ListNode]) -> bool:
        front = [head]

        def compare(node: Optional[ListNode]) -> bool:
            if not node:
                return True
            if not compare(node.next):
                return False
            if front[0].val != node.val:
                return False
            front[0] = front[0].next
            return True

        return compare(head)
```

## Dry run 1

Input: `head = [1,2,2,1]`

On unwind, compare the rightmost `1` with the leftmost `1`, then the right-side `2` with the left-side `2`. All mirrored pairs match.

Result: `True`

## Dry run 2

Input: `head = [1,2]`

The first comparison on unwind is right-side `2` against left-side `1`, so the mismatch propagates outward.

Result: `False`

## Dry run 3

Input: `head = [1]`

The only node compares with itself.

Result: `True`

## Time and space complexity

- **Time:** `O(n)`; each node is visited once.
- **Space:** `O(n)` recursion depth.

## Intuition

The call stack stores the forward traversal and unwinds in reverse order. A shared front pointer lets each return compare one symmetric pair without copying values.

## Cheat sheet

Recurse to the tail; compare on unwind against a shared pointer moving from the head.

## Interview trigger

Use recursion when a reverse traversal is needed but the data structure only supports forward links.

## Common mistakes

- Advancing the front pointer before comparing.
- Failing to propagate an earlier mismatch.
- Assuming recursion is constant-space; the call stack grows with the list.

## Fully commented solution

```python
class Solution:
    def isPalindrome(self, head: Optional[ListNode]) -> bool:
        front = [head]

        def compare(node: Optional[ListNode]) -> bool:
            if not node:
                return True
            if not compare(node.next):
                # Do not let an outer match hide an inner mismatch.
                return False

            if front[0].val != node.val:
                return False
            front[0] = front[0].next
            return True

        return compare(head)
```

# [326. Power of Three](https://leetcode.com/problems/power-of-three/)

**Difficulty:** Easy  |  **Pattern:** Mathematical recursion

## Problem statement

Return whether an integer is an exact power of three.

## Examples

1. `n = 27` → `True`.
2. `n = 0` → `False`.
3. `n = -3` → `False`.

## Python 3 signature

```python
class Solution:
    def isPowerOfThree(self, n: int) -> bool:
```

## State maintained

The recursive argument is the candidate remaining after repeatedly removing factors of three.

## Brute force

Generate powers of three until reaching or exceeding `n`. Repeated division directly shrinks the candidate and handles invalid values cleanly.

## Key observation

A positive number is a power of three exactly when repeated exact division reaches `1`.

## Interview-grade solution

```python
class Solution:
    def isPowerOfThree(self, n: int) -> bool:
        if n == 1:
            return True
        if n <= 0 or n % 3 != 0:
            return False
        return self.isPowerOfThree(n // 3)
```

## Dry run 1

Input: `n = 27`

`27 -> 9 -> 3 -> 1`, so the base case is reached.

Result: `True`

## Dry run 2

Input: `n = 0`

Zero fails the positive-number guard and does not recurse.

Result: `False`

## Dry run 3

Input: `n = -3`

The negative candidate fails the guard.

Result: `False`

## Time and space complexity

- **Time:** `O(log_3 n)` for positive `n`.
- **Space:** `O(log_3 n)` recursion depth.

## Intuition

Every valid power can be reduced to `1` by exact division. A non-positive value or a value with a factor other than three cannot reach that base case.

## Cheat sheet

Accept `1`; reject non-positive or non-divisible values; otherwise recurse on `n // 3`.

## Interview trigger

Use a shrinking recursive definition when repeated division by a fixed factor characterizes membership.

## Common mistakes

- Accepting zero or negative values.
- Using floating-point logarithms near exact powers.
- Recursing when the division is not exact.

## Fully commented solution

```python
class Solution:
    def isPowerOfThree(self, n: int) -> bool:
        if n == 1:
            return True
        if n <= 0 or n % 3 != 0:
            # These values cannot shrink to the positive base case.
            return False
        return self.isPowerOfThree(n // 3)
```

# [342. Power of Four](https://leetcode.com/problems/power-of-four/)

**Difficulty:** Easy  |  **Pattern:** Mathematical recursion

## Problem statement

Return whether an integer is an exact power of four.

## Examples

1. `n = 16` → `True`.
2. `n = 5` → `False`.
3. `n = 1` → `True`.

## Python 3 signature

```python
class Solution:
    def isPowerOfFour(self, n: int) -> bool:
```

## State maintained

The recursive argument is the candidate after removing one factor of four.

## Brute force

Generate powers of four and compare with `n`. Exact repeated division expresses the same check without separately tracking exponents.

## Key observation

A positive candidate is a power of four exactly when repeated division by four reaches `1` with no remainder.

## Interview-grade solution

```python
class Solution:
    def isPowerOfFour(self, n: int) -> bool:
        if n == 1:
            return True
        if n <= 0 or n % 4 != 0:
            return False
        return self.isPowerOfFour(n // 4)
```

## Dry run 1

Input: `n = 16`

`16 -> 4 -> 1`, so recursion reaches the base case.

Result: `True`

## Dry run 2

Input: `n = 5`

`5 % 4 != 0`, so the candidate is rejected immediately.

Result: `False`

## Dry run 3

Input: `n = 1`

The base case accepts one, corresponding to `4^0`.

Result: `True`

## Time and space complexity

- **Time:** `O(log_4 n)` for positive `n`.
- **Space:** `O(log_4 n)` recursion depth.

## Intuition

Repeated exact division removes one power of four at a time. Reaching `1` proves every factor was four; any remainder or non-positive value proves otherwise.

## Cheat sheet

Accept `1`; reject non-positive or non-divisible values; recurse on `n // 4`.

## Interview trigger

Use recursive factor reduction to test whether a number is a power of a fixed integer.

## Common mistakes

- Treating every power of two as a power of four.
- Accepting zero or negative values.
- Relying on floating-point logarithms.

## Fully commented solution

```python
class Solution:
    def isPowerOfFour(self, n: int) -> bool:
        if n == 1:
            return True
        if n <= 0 or n % 4 != 0:
            # A valid power must remain positive and divisible at each step.
            return False
        return self.isPowerOfFour(n // 4)
```

# [2094. Finding 3-Digit Even Numbers](https://leetcode.com/problems/finding-3-digit-even-numbers/)

**Difficulty:** Easy  |  **Pattern:** Backtracking over digit positions

## Problem statement

Use three distinct positions from `digits` to form every unique three-digit even number. The hundreds digit cannot be zero; return the results sorted.

## Examples

1. `digits = [2,1,3,0]` → `[102,120,130,132,210,230,302,310,312,320]`.
2. `digits = [2,2,8,8,2]` → `[222,228,282,288,822,828,882]`.
3. `digits = [3,7,5]` → `[]`.

## Python 3 signature

```python
class Solution:
    def findEvenNumbers(self, digits: List[int]) -> List[int]:
```

## State maintained

`used` tracks chosen input positions, `length` identifies the next place value, and `prefix` stores the number formed so far.

## Brute force

Generate all length-three permutations, then filter leading zeroes, odd last digits, and duplicate values. Backtracking applies the constraints as soon as each position is chosen.

## Key observation

The hundreds digit must be nonzero, and the units digit must be even. A set removes duplicate numbers formed from repeated digit values.

## Interview-grade solution

```python
class Solution:
    def findEvenNumbers(self, digits: list[int]) -> list[int]:
        answer = set()
        used = [False] * len(digits)

        def build(prefix: int, length: int) -> None:
            if length == 3:
                answer.add(prefix)
                return

            for index, digit in enumerate(digits):
                if used[index]:
                    continue
                if length == 0 and digit == 0:
                    continue
                if length == 2 and digit % 2 != 0:
                    continue

                used[index] = True
                build(prefix * 10 + digit, length + 1)
                used[index] = False

        build(0, 0)
        return sorted(answer)
```

## Dry run 1

Input: `digits = [2,1,3,0]`

Valid units digits are `0` and `2`; leading zero is rejected. Backtracking forms each valid three-position arrangement, and the set retains ten unique results.

Result: `[102,120,130,132,210,230,302,310,312,320]`

## Dry run 2

Input: `digits = [2,2,8,8,2]`

Repeated input positions can form the same number in several ways. The set deduplicates them, leaving all valid arrangements that end in `2` or `8`.

Result: `[222,228,282,288,822,828,882]`

## Dry run 3

Input: `digits = [3,7,5]`

There is no even digit available for the units place, so every path is rejected before a three-digit number is completed.

Result: `[]`

## Time and space complexity

- **Time:** `O(n^3)` in the worst case, with `O(n)` candidate iteration per recursion level.
- **Space:** `O(n)` for the recursion path and used-position array, plus the unique results.

## Intuition

Choose positions one place at a time, marking each used position until the number has three digits. Pruning invalid first and last digits avoids exploring numbers that can never be answers.

## Cheat sheet

Use each position once; reject leading zero and odd units; deduplicate with a set; sort at the end.

## Interview trigger

Use backtracking when selecting a fixed number of input positions under local constraints, especially when duplicate values can create duplicate outputs.

## Common mistakes

- Reusing one input position more than once.
- Rejecting duplicate digits by value before considering that they occupy distinct positions.
- Forgetting the leading-zero or even-units constraints.
- Returning an unsorted set-derived list.

## Fully commented solution

```python
class Solution:
    def findEvenNumbers(self, digits: list[int]) -> list[int]:
        answer = set()
        used = [False] * len(digits)

        def build(prefix: int, length: int) -> None:
            if length == 3:
                answer.add(prefix)
                return

            for index, digit in enumerate(digits):
                if used[index]:
                    continue
                # Enforce the no-leading-zero and even-units rules early.
                if length == 0 and digit == 0:
                    continue
                if length == 2 and digit % 2 != 0:
                    continue

                used[index] = True
                build(prefix * 10 + digit, length + 1)
                used[index] = False

        build(0, 0)
        return sorted(answer)
```

# [3304. Find the K-th Character in String Game I](https://leetcode.com/problems/find-the-k-th-character-in-string-game-i/)

**Difficulty:** Easy  |  **Pattern:** Recursive expansion / binary popcount

## Problem statement

Start with `"a"`. Each operation appends a copy of the current word with every character advanced by one letter. Return the character at 1-based position `k`.

## Examples

1. `k = 5` → `"b"`.
2. `k = 10` → `"c"`.
3. `k = 1` → `"a"`.

## Python 3 signature

```python
class Solution:
    def kthCharacter(self, k: int) -> str:
```

## State maintained

`index = k - 1` is the zero-based target position; each set bit records an appended-half choice and adds one character shift.

## Brute force

Generate and concatenate whole strings until they reach `k`. Their lengths double each operation, so this wastes time and memory when only one position is needed.

## Key observation

At each expansion, the appended half maps to the same position in the old word and adds one to that character. The number of such choices is `popcount(k - 1)`.

## Interview-grade solution

```python
class Solution:
    def kthCharacter(self, k: int) -> str:
        index = k - 1
        shift = 0
        while index:
            shift += index & 1
            index >>= 1
        return chr(ord('a') + shift % 26)
```

## Dry run 1

Input: `k = 5`

`k - 1 = 4 = 100₂` has one set bit, so the character is shifted once from `a`.

Result: `"b"`

## Dry run 2

Input: `k = 10`

`k - 1 = 9 = 1001₂` has two set bits, so the character is shifted twice from `a`.

Result: `"c"`

## Dry run 3

Input: `k = 1`

`k - 1 = 0` has no set bits, so there is no shift.

Result: `"a"`

## Time and space complexity

- **Time:** `O(log k)` to count the set bits.
- **Space:** `O(1)`.

## Intuition

The generated word is never needed. The target's binary index describes which recursive half choices lead to it; every right-half choice contributes one shift.

## Cheat sheet

Convert to zero-based index; count its set bits; shift `a` by that amount modulo 26.

## Interview trigger

Use positional recursion or bit counting when a string is built by repeatedly doubling with a fixed transformation on each appended half.

## Common mistakes

- Counting bits in `k` instead of `k - 1`.
- Building the exponentially growing word for a single-position query.
- Forgetting that letters wrap around after `z`.

## Fully commented solution

```python
class Solution:
    def kthCharacter(self, k: int) -> str:
        index = k - 1
        shift = 0
        while index:
            # Each appended-half choice contributes exactly one alphabet step.
            shift += index & 1
            index >>= 1
        return chr(ord('a') + (shift % 26))
```

# [3483. Unique 3-Digit Even Numbers](https://leetcode.com/problems/unique-3-digit-even-numbers/)

**Difficulty:** Easy  |  **Pattern:** Backtracking with duplicate values

## Problem statement

Return the number of unique three-digit even numbers that can be formed from the available digit positions, without reusing a position or placing zero in the hundreds place.

## Examples

1. `digits = [2,1,3,0]` → `10`.
2. `digits = [2,2,2]` → `1`.
3. `digits = [3,7,5]` → `0`.

## Python 3 signature

```python
class Solution:
    def totalNumbers(self, digits: List[int]) -> int:
```

## State maintained

`used` marks input positions already selected, `length` identifies the next place value, and `prefix` stores the partial number. A set contains completed unique values.

## Brute force

Enumerate every three-position permutation, then filter leading zeroes, odd last digits, and duplicate values. Backtracking applies the constraints before exploring deeper choices.

## Key observation

Equal digits at different indices are distinct usable positions, but may form the same final number. Track positions separately and deduplicate only completed numbers.

## Interview-grade solution

```python
class Solution:
    def totalNumbers(self, digits: list[int]) -> int:
        answer = set()
        used = [False] * len(digits)

        def build(prefix: int, length: int) -> None:
            if length == 3:
                answer.add(prefix)
                return

            for index, digit in enumerate(digits):
                if used[index]:
                    continue
                if length == 0 and digit == 0:
                    continue
                if length == 2 and digit % 2 != 0:
                    continue

                used[index] = True
                build(prefix * 10 + digit, length + 1)
                used[index] = False

        build(0, 0)
        return len(answer)
```

## Dry run 1

Input: `digits = [2,1,3,0]`

The units digit can be `0` or `2`; the hundreds digit cannot be `0`. Backtracking forms ten distinct valid numbers.

Result: `10`

## Dry run 2

Input: `digits = [2,2,2]`

The three positions are all usable, but every arrangement produces the same number.

Result: `1`

## Dry run 3

Input: `digits = [3,7,5]`

No available digit is even, so no path can complete a valid units place.

Result: `0`

## Time and space complexity

- **Time:** `O(n^3)` in the worst case; there are three choices with up to `n` candidates each.
- **Space:** `O(n)` for the used-position array and recursion path, plus the set of unique results.

## Intuition

Build exactly three places from distinct indices. The local constraints prune invalid candidates, and the set handles repeated digit values without discarding usable positions.

## Cheat sheet

Choose indices, not values; reject leading zero and odd units; count a set of completed numbers.

## Interview trigger

Use backtracking when selecting a fixed-size arrangement from input positions with local placement rules and duplicate values.

## Common mistakes

- Marking a digit value as used and losing valid duplicates.
- Reusing one index more than once.
- Allowing a leading zero or odd final digit.

## Fully commented solution

```python
class Solution:
    def totalNumbers(self, digits: list[int]) -> int:
        answer = set()
        used = [False] * len(digits)

        def build(prefix: int, length: int) -> None:
            if length == 3:
                answer.add(prefix)
                return

            for index, digit in enumerate(digits):
                if used[index]:
                    continue
                # Apply place-specific rules before recursing.
                if length == 0 and digit == 0:
                    continue
                if length == 2 and digit % 2 != 0:
                    continue

                used[index] = True
                build(prefix * 10 + digit, length + 1)
                used[index] = False

        build(0, 0)
        return len(answer)
```

# [776. Split BST](https://leetcode.com/problems/split-bst/)

**Difficulty:** Medium  |  **Pattern:** BST structural recursion

## Problem statement

Split a BST into two trees: one containing values at most `target`, and the other containing values greater than `target`. Preserve the original relative tree structure and reuse the nodes.

## Examples

1. `root = [4,2,6,1,3,5,7]`, `target = 2` → `[[2,1],[4,3,6,5,7]]`.
2. `root = [1]`, `target = 0` → `[[],[1]]`.
3. `root = [1]`, `target = 1` → `[[1],[]]`.

## Python 3 signature

```python
class Solution:
    def splitBST(
        self, root: Optional[TreeNode], target: int
    ) -> List[Optional[TreeNode]]:
```

## State maintained

`root` is the current subtree being partitioned. Each call returns roots for the `<= target` and `> target` parts of that subtree.

## Brute force

Traverse all nodes, divide them into two collections, and rebuild both trees. This loses the original structure and performs unnecessary reconstruction.

## Key observation

BST ordering means only one child subtree can cross the threshold. Recurse into that child and reconnect the returned piece to the current root.

## Interview-grade solution

```python
class Solution:
    def splitBST(
        self, root: Optional[TreeNode], target: int
    ) -> list[Optional[TreeNode]]:
        if not root:
            return [None, None]

        if root.val <= target:
            small_right, large = self.splitBST(root.right, target)
            root.right = small_right
            return [root, large]

        small, large_left = self.splitBST(root.left, target)
        root.left = large_left
        return [small, root]
```

## Dry run 1

Input: `root = [4,2,6,1,3,5,7]`, `target = 2`

- At `4`, recurse left because `4 > 2`.
- At `2`, recurse right because `2 <= 2`; its right subtree rooted at `3` belongs to the large side.
- Reconnect `2` with left child `1` as the small tree; the remaining nodes form the large tree rooted at `4`.

Result: `[[2,1],[4,3,6,5,7]]`

## Dry run 2

Input: `root = [1]`, `target = 0`

Since `1 > 0`, split its empty left subtree and keep node `1` as the large root.

Result: `[[],[1]]`

## Dry run 3

Input: `root = [1]`, `target = 1`

Since `1 <= 1`, keep node `1` as the small root; its empty right subtree leaves no large tree.

Result: `[[1],[]]`

## Time and space complexity

- **Time:** `O(h)`, where `h` is the tree height; only one root-to-leaf path is visited.
- **Space:** `O(h)` recursion depth.

## Intuition

At each root, the BST invariant already classifies one full side. Only the child on the threshold-crossing side needs to be split, after which one link is repaired.

## Cheat sheet

If `root.val <= target`, split right; otherwise split left. Reattach the matching returned subtree.

## Interview trigger

Use structural recursion when a BST threshold partitions most of each subtree without inspecting every node.

## Common mistakes

- Recursing into both children even though BST ordering classifies one side entirely.
- Reconnecting the wrong returned subtree.
- Copying nodes instead of preserving the existing structure.

## Fully commented solution

```python
class Solution:
    def splitBST(
        self, root: Optional[TreeNode], target: int
    ) -> list[Optional[TreeNode]]:
        if not root:
            return [None, None]

        if root.val <= target:
            # The left subtree is already small; only the right can cross the split.
            small_right, large = self.splitBST(root.right, target)
            root.right = small_right
            return [root, large]

        # The right subtree is already large; only the left can cross the split.
        small, large_left = self.splitBST(root.left, target)
        root.left = large_left
        return [small, root]
```

# [894. All Possible Full Binary Trees](https://leetcode.com/problems/all-possible-full-binary-trees/)

**Difficulty:** Medium  |  **Pattern:** Memoized divide and conquer

## Problem statement

Return every structurally unique full binary tree with exactly `n` nodes. Every node has value `0`; each node must have either zero or two children.

## Examples

1. `n = 1` → one single-node tree.
2. `n = 3` → one root with two leaf children.
3. `n = 5` → two distinct tree shapes.

## Python 3 signature

```python
class Solution:
    def allPossibleFBT(self, n: int) -> List[Optional[TreeNode]]:
```

## State maintained

`shapes(nodes)` memoizes immutable nested tuples representing all full-tree shapes of that size. `materialize(shape)` creates fresh tree nodes for a returned shape.

## Brute force

Enumerate all binary tree shapes and filter for the full-tree property. This creates many invalid structures and repeats the same subtree-size problems.

## Key observation

A full tree has an odd node count. Its root consumes one node, leaving odd-sized left and right subtrees whose sizes sum to `nodes - 1`.

## Interview-grade solution

```python
from functools import lru_cache


class Solution:
    def allPossibleFBT(self, n: int) -> list[Optional[TreeNode]]:
        @lru_cache(maxsize=None)
        def shapes(nodes: int) -> tuple:
            if nodes == 1:
                return ((None, None),)
            if nodes % 2 == 0:
                return ()

            result = []
            for left_count in range(1, nodes, 2):
                right_count = nodes - 1 - left_count
                for left_shape in shapes(left_count):
                    for right_shape in shapes(right_count):
                        result.append((left_shape, right_shape))
            return tuple(result)

        def materialize(shape: tuple) -> TreeNode:
            left_shape, right_shape = shape
            left = materialize(left_shape) if left_shape is not None else None
            right = materialize(right_shape) if right_shape is not None else None
            return TreeNode(0, left, right)

        return [materialize(shape) for shape in shapes(n)]
```

## Dry run 1

Input: `n = 1`

The base shape has no children, so materialization creates one leaf node.

Result: one single-node tree.

## Dry run 2

Input: `n = 3`

The root leaves two nodes. The only valid split is `1 + 1`, so both children are leaves.

Result: one tree with a root and two leaf children.

## Dry run 3

Input: `n = 5`

The root leaves four nodes. The valid splits are `1 + 3` and `3 + 1`, producing a deeper subtree on either the right or left.

Result: two distinct tree shapes.

## Time and space complexity

- **Time:** `O(T * n)` to materialize the returned trees, where `T` is the number of full-tree shapes for `n`.
- **Space:** `O(T * n)` for the output and memoized immutable shapes; the recursion depth is `O(n)`.

## Intuition

The root divides the node budget between two full subtrees. Memoize the possible shapes for each odd node count, then build independent `TreeNode` objects from each final shape so different returned trees never share mutable nodes.

## Cheat sheet

Even node count -> no trees; otherwise enumerate odd left/right sizes around one root and combine every pair of shapes.

## Interview trigger

Use memoized divide and conquer when generating all structures from all pairs of smaller structures.

## Common mistakes

- Including even-sized subtrees, which cannot be full.
- Omitting asymmetric left/right size splits.
- Reusing mutable `TreeNode` objects across different returned trees.

## Fully commented solution

```python
from functools import lru_cache


class Solution:
    def allPossibleFBT(self, n: int) -> list[Optional[TreeNode]]:
        @lru_cache(maxsize=None)
        def shapes(nodes: int) -> tuple:
            if nodes == 1:
                return ((None, None),)
            if nodes % 2 == 0:
                return ()

            result = []
            for left_count in range(1, nodes, 2):
                right_count = nodes - 1 - left_count
                for left_shape in shapes(left_count):
                    for right_shape in shapes(right_count):
                        # Tuples are immutable, so cached shapes can be safely shared.
                        result.append((left_shape, right_shape))
            return tuple(result)

        def materialize(shape: tuple) -> TreeNode:
            left_shape, right_shape = shape
            left = materialize(left_shape) if left_shape is not None else None
            right = materialize(right_shape) if right_shape is not None else None
            # Every returned tree receives its own mutable node objects.
            return TreeNode(0, left, right)

        return [materialize(shape) for shape in shapes(n)]
```

# [1265. Print Immutable Linked List in Reverse](https://leetcode.com/problems/print-immutable-linked-list-in-reverse/)

**Difficulty:** Medium  |  **Pattern:** Linked-list recursion / postorder action

## Problem statement

Print the values of an immutable linked list in reverse order. The node interface provides `getNext()` and `printValue()`; links and values cannot be accessed or changed directly.

## Examples

1. `head = [1,2,3,4]` → prints `4 3 2 1`.
2. `head = [7]` → prints `7`.
3. `head = [2,5]` → prints `5 2`.

## Python 3 signature

```python
class Solution:
    def printLinkedListInReverse(self, head: 'ImmutableListNode') -> None:
```

## State maintained

Each call holds the current immutable node and the suffix returned by `getNext()`. Printing is deferred until the recursive call finishes.

## Brute force

Copy values into a list and print that list backward. It works but uses `O(n)` extra storage and is unnecessary when the call stack already stores the forward path.

## Key observation

A recursive call reaches the tail first; calling `printValue()` after it returns naturally prints from tail to head.

## Interview-grade solution

```python
class Solution:
    def printLinkedListInReverse(self, head: 'ImmutableListNode') -> None:
        if not head:
            return

        self.printLinkedListInReverse(head.getNext())
        head.printValue()
```

## Dry run 1

Input: `head = [1,2,3]`

Calls follow `1 -> 2 -> 3 -> None`. Unwinding invokes `printValue()` on `3`, then `2`, then `1`.

Output: `3 2 1`

## Dry run 2

Input: `head = [7]`

The recursive call on `None` returns immediately; the only node then prints.

Output: `7`

## Dry run 3

Input: `head = [2,5]`

The call reaches `5` before returning to `2`.

Output: `5 2`

## Time and space complexity

- **Time:** `O(n)`; each node is visited once.
- **Space:** `O(n)` recursion depth.

## Intuition

The immutable interface prevents reversing or collecting nodes in place. Postorder recursion delays the action until every node after the current one has been visited.

## Cheat sheet

Recurse through `getNext()` first; call `printValue()` on the way back.

## Interview trigger

Use postorder recursion when output must reverse a forward-only immutable structure.

## Common mistakes

- Printing before the recursive call, which preserves forward order.
- Assuming fields such as `.next` or `.val` are accessible.
- Trying to modify links on an immutable node.

## Fully commented solution

```python
class Solution:
    def printLinkedListInReverse(self, head: 'ImmutableListNode') -> None:
        if not head:
            return

        # Delay printing until the suffix has printed itself.
        self.printLinkedListInReverse(head.getNext())
        head.printValue()
```

# [1545. Find Kth Bit in Nth Binary String](https://leetcode.com/problems/find-kth-bit-in-nth-binary-string/)

**Difficulty:** Medium  |  **Pattern:** Recursive mirror and invert

## Problem statement

Define `S1 = "0"` and `Sn = S(n-1) + "1" + reverse(invert(S(n-1)))`. Return the 1-indexed `k`th bit of `Sn`.

## Examples

1. `n = 3`, `k = 1` → `"0"`.
2. `n = 4`, `k = 11` → `"1"`.
3. `n = 3`, `k = 5` → `"0"`.

## Python 3 signature

```python
class Solution:
    def findKthBit(self, n: int, k: int) -> str:
```

## State maintained

`n` identifies the current string. The 1-indexed position `k` is either in its unchanged first half, at the center, or in its reversed-and-inverted second half.

## Brute force

Construct the full string at each level. Its length is `2^n - 1`, although one character can be found by following only one recursive branch.

## Key observation

The center is always `1`. A position in the second half maps to `length - k + 1` in the previous string and flips its bit.

## Interview-grade solution

```python
class Solution:
    def findKthBit(self, n: int, k: int) -> str:
        if n == 1:
            return "0"

        length = (1 << n) - 1
        middle = length // 2 + 1
        if k == middle:
            return "1"
        if k < middle:
            return self.findKthBit(n - 1, k)

        mirrored = length - k + 1
        bit = self.findKthBit(n - 1, mirrored)
        return "1" if bit == "0" else "0"
```

## Dry run 1

Input: `n = 3`, `k = 1`

The first position is in the first half at each level, so recurse unchanged until `S1`.

Result: `"0"`

## Dry run 2

Input: `n = 4`, `k = 11`

`S4` has length `15` and center position `8`. Position `11` mirrors to `15 - 11 + 1 = 5` in `S3`; the recursive bit at `5` is inverted.

Result: `"1"`

## Dry run 3

Input: `n = 3`, `k = 5`

`S3` has length `7` and center position `4`. Position `5` mirrors to `7 - 5 + 1 = 3` in `S2`; the bit at position `3` is `"1"`, so invert it.

Result: `"0"`

## Time and space complexity

- **Time:** `O(n)`; one recursive branch is followed per level.
- **Space:** `O(n)` recursion depth.

## Intuition

The recursive definition is symmetric around its middle. Avoid building the exponentially long string by mapping the requested position into the smaller string and tracking whether its bit must be inverted.

## Cheat sheet

Middle -> `1`; first half -> recurse unchanged; second half -> mirror position and invert.

## Interview trigger

Use recursive position mapping when a huge string is defined from a smaller copy, its reverse, or a transformed copy.

## Common mistakes

- Treating `k` as zero-based when computing the mirror.
- Returning the recursive suffix bit without inverting it.
- Constructing all `2^n - 1` characters.

## Fully commented solution

```python
class Solution:
    def findKthBit(self, n: int, k: int) -> str:
        if n == 1:
            return "0"

        length = (1 << n) - 1
        middle = length // 2 + 1
        if k == middle:
            return "1"
        if k < middle:
            # The first half is exactly the previous string.
            return self.findKthBit(n - 1, k)

        # Reverse maps the position; invert flips the recursively found bit.
        mirrored = length - k + 1
        bit = self.findKthBit(n - 1, mirrored)
        return "1" if bit == "0" else "0"
```

# [1823. Find the Winner of the Circular Game](https://leetcode.com/problems/find-the-winner-of-the-circular-game/)

**Difficulty:** Medium  |  **Pattern:** Josephus recursion

## Problem statement

Friends numbered `1` through `n` stand in a circle. Starting at friend `1`, remove every `k`th friend until one remains; return that friend's number.

## Examples

1. `n = 5`, `k = 2` → `3`.
2. `n = 6`, `k = 5` → `1`.
3. `n = 1`, `k = 1` → `1`.

## Python 3 signature

```python
class Solution:
    def findTheWinner(self, n: int, k: int) -> int:
```

## State maintained

`josephus(count)` returns the winner's zero-based index in a circle of `count` friends.

## Brute force

Simulate the circle with a list and delete every `k`th index. Deletions repeatedly shift list elements and obscure the invariant.

## Key observation

After reducing the circle to `count - 1` friends, adding `k` and wrapping modulo `count` maps the smaller winner back to the current circle.

## Interview-grade solution

```python
class Solution:
    def findTheWinner(self, n: int, k: int) -> int:
        def josephus(count: int) -> int:
            if count == 1:
                return 0
            return (josephus(count - 1) + k) % count

        return josephus(n) + 1
```

## Dry run 1

Input: `n = 5`, `k = 2`

Zero-based recurrence values are `J(1)=0`, `J(2)=0`, `J(3)=2`, `J(4)=0`, and `J(5)=2`.

Result: `2 + 1 = 3`

## Dry run 2

Input: `n = 6`, `k = 5`

The recurrence ends at zero-based winner index `0` for six friends.

Result: `0 + 1 = 1`

## Dry run 3

Input: `n = 1`, `k = 1`

The base case returns index `0`, which converts to friend `1`.

Result: `1`

## Time and space complexity

- **Time:** `O(n)`.
- **Space:** `O(n)` recursion depth.

## Intuition

The survivor of a smaller circle is still the survivor after one friend is added, but the removal start shifts the index by `k`. Modulo maps that index into the larger circle.

## Cheat sheet

`J(1)=0`; `J(n)=(J(n-1)+k) % n`; convert the final index to 1-based.

## Interview trigger

Use the Josephus recurrence for repeated circular elimination with a fixed step.

## Common mistakes

- Mixing zero-based and one-based indices inside the recurrence.
- Shifting by `k - 1` instead of `k`.
- Forgetting the final `+1`.

## Fully commented solution

```python
class Solution:
    def findTheWinner(self, n: int, k: int) -> int:
        def josephus(count: int) -> int:
            if count == 1:
                return 0
            # Reinsert the smaller circle's winner at its shifted position.
            return (josephus(count - 1) + k) % count

        return josephus(n) + 1
```

# [1922. Count Good Numbers](https://leetcode.com/problems/count-good-numbers/)

**Difficulty:** Medium  |  **Pattern:** Recursive modular exponentiation

## Problem statement

Count digit strings of length `n` whose even indices contain an even digit and whose odd indices contain a prime digit. Return the count modulo `10^9 + 7`.

## Examples

1. `n = 1` → `5`.
2. `n = 4` → `400`.
3. `n = 50` → `564908303`.

## Python 3 signature

```python
class Solution:
    def countGoodNumbers(self, n: int) -> int:
```

## State maintained

`even_count = (n + 1) // 2` positions have five choices; `odd_count = n // 2` positions have four choices.

## Brute force

Generate every length-`n` digit string and test its positions. The number of candidates grows exponentially.

## Key observation

The answer is `5^even_count * 4^odd_count mod MOD`; compute each power by recursive exponentiation by squaring.

## Interview-grade solution

```python
class Solution:
    def countGoodNumbers(self, n: int) -> int:
        mod = 1_000_000_007

        def mod_pow(base: int, exponent: int) -> int:
            if exponent == 0:
                return 1
            half = mod_pow(base, exponent // 2)
            result = half * half % mod
            if exponent % 2:
                result = result * base % mod
            return result

        even_count = (n + 1) // 2
        odd_count = n // 2
        return mod_pow(5, even_count) * mod_pow(4, odd_count) % mod
```

## Dry run 1

Input: `n = 1`

There is one even-index position and no odd-index positions, so the count is `5^1 * 4^0`.

Result: `5`

## Dry run 2

Input: `n = 4`

There are two positions of each type, so the count is `5^2 * 4^2 = 400`.

Result: `400`

## Dry run 3

Input: `n = 50`

There are `25` even-index positions and `25` odd-index positions. The powers are computed in logarithmic time and multiplied modulo `1_000_000_007`.

Result: `564908303`

## Time and space complexity

- **Time:** `O(log n)` for the two modular powers.
- **Space:** `O(log n)` recursive depth.

## Intuition

Positions are independent, so multiply their choice counts. Exponentiation by squaring turns the huge powers into logarithmic recursive work.

## Cheat sheet

`5^ceil(n/2) * 4^floor(n/2) mod 1_000_000_007`.

## Interview trigger

Use modular exponentiation when independent position counts produce an enormous exponent.

## Common mistakes

- Swapping the even and odd position counts.
- Computing powers with a linear loop up to `n`.
- Applying modulo only after multiplying two potentially large powers.

## Fully commented solution

```python
class Solution:
    def countGoodNumbers(self, n: int) -> int:
        mod = 1_000_000_007

        def mod_pow(base: int, exponent: int) -> int:
            if exponent == 0:
                return 1
            # The square of the half-power handles two equal exponent halves.
            half = mod_pow(base, exponent // 2)
            result = half * half % mod
            if exponent % 2:
                result = result * base % mod
            return result

        even_count = (n + 1) // 2
        odd_count = n // 2
        return mod_pow(5, even_count) * mod_pow(4, odd_count) % mod
```

# [1969. Minimum Non-Zero Product of the Array Elements](https://leetcode.com/problems/minimum-non-zero-product-of-the-array-elements/)

**Difficulty:** Medium  |  **Pattern:** Complementary pairs / modular exponentiation

## Problem statement

For `p`, consider all integers from `1` through `2^p - 1`. After optimally swapping corresponding bits between elements, return the minimum possible nonzero product modulo `10^9 + 7`.

## Examples

1. `p = 1` → `1`.
2. `p = 2` → `6`.
3. `p = 3` → `1512`.

## Python 3 signature

```python
class Solution:
    def minNonZeroProduct(self, p: int) -> int:
```

## State maintained

`maximum = 2^p - 1` remains once; `pair_value = 2^p - 2` is repeated for each complementary pair.

## Brute force

Enumerate bit swaps and calculate the resulting products. The input range is exponential in `p`, so direct enumeration is infeasible.

## Key observation

The minimum product is `(2^p - 1) * (2^p - 2)^(2^(p-1)-1)`. Compute the exponent with modular exponentiation.

## Interview-grade solution

```python
class Solution:
    def minNonZeroProduct(self, p: int) -> int:
        mod = 1_000_000_007

        def mod_pow(base: int, exponent: int) -> int:
            if exponent == 0:
                return 1
            half = mod_pow(base, exponent // 2)
            result = half * half % mod
            if exponent % 2:
                result = result * base % mod
            return result

        maximum = (1 << p) - 1
        pair_value = maximum - 1
        pair_count = (1 << (p - 1)) - 1
        return maximum % mod * mod_pow(pair_value, pair_count) % mod
```

## Dry run 1

Input: `p = 1`

`maximum = 1`, `pair_value = 0`, and `pair_count = 0`; the empty repeated product is `1`.

Result: `1`

## Dry run 2

Input: `p = 2`

`maximum = 3`, `pair_value = 2`, and `pair_count = 1`.

Result: `3 * 2 = 6`

## Dry run 3

Input: `p = 3`

`maximum = 7`, `pair_value = 6`, and `pair_count = 3`.

Result: `7 * 6^3 = 1512`

## Time and space complexity

- **Time:** `O(p)`; the exponent has `O(p)` bits.
- **Space:** `O(p)` recursive depth.

## Intuition

The optimal swaps leave the maximum value once and make every other complementary pair contribute the same near-maximum value. Only a modular power remains to compute.

## Cheat sheet

`(2^p - 1) * (2^p - 2)^(2^(p-1)-1) mod MOD`.

## Interview trigger

Use complementary pairing when a bit-swap operation preserves total bit counts, then reduce the product to a modular power.

## Common mistakes

- Repeating the maximum value in the exponent instead of `2^p - 2`.
- Using `2^(p-1)` pairs rather than `2^(p-1)-1`.
- Building the enormous power before taking modulo.

## Fully commented solution

```python
class Solution:
    def minNonZeroProduct(self, p: int) -> int:
        mod = 1_000_000_007

        def mod_pow(base: int, exponent: int) -> int:
            if exponent == 0:
                return 1
            # Squaring reuses the recursively computed half exponent.
            half = mod_pow(base, exponent // 2)
            result = half * half % mod
            if exponent % 2:
                result = result * base % mod
            return result

        maximum = (1 << p) - 1
        pair_value = maximum - 1
        pair_count = (1 << (p - 1)) - 1
        return maximum % mod * mod_pow(pair_value, pair_count) % mod
```

# [2487. Remove Nodes From Linked List](https://leetcode.com/problems/remove-nodes-from-linked-list/)

**Difficulty:** Medium  |  **Pattern:** Suffix maximum / reverse traversal

## Problem statement

Remove every linked-list node that has a strictly greater value somewhere to its right.

## Examples

1. `head = [5,2,13,3,8]` → `[13,8]`.
2. `head = [1,1,1]` → `[1,1,1]`.
3. `head = [1,2,3]` → `[3]`.

## Python 3 signature

```python
class Solution:
    def removeNodes(self, head: Optional[ListNode]) -> Optional[ListNode]:
```

## State maintained

While scanning the reversed list, `maximum_to_right` is the greatest original value to the right of the current node. `kept_head` is the filtered suffix built in original order.

## Brute force

For each node, scan all following nodes to find a greater value. This can take `O(n^2)` time.

## Key observation

The recursive solution makes this decision while unwinding from the tail. Reverse the list to process nodes in that same order iteratively, avoiding recursion depth for lists up to `10^5` nodes.

## Interview-grade solution

```python
class Solution:
    def removeNodes(self, head: Optional[ListNode]) -> Optional[ListNode]:
        previous = None
        while head:
            following = head.next
            head.next = previous
            previous = head
            head = following

        current = previous
        kept_head = None
        maximum_to_right = float('-inf')
        while current:
            following = current.next
            if current.val >= maximum_to_right:
                maximum_to_right = current.val
                current.next = kept_head
                kept_head = current
            current = following

        return kept_head
```

## Dry run 1

Input: `head = [5,2,13,3,8]`

After reversal, scan `[8,3,13,2,5]`. Keep `8`, discard `3`, keep `13` and link it before `8`, then discard `2` and `5`.

Result: `[13,8]`

## Dry run 2

Input: `head = [1,1,1]`

After reversal, every value ties the greatest value seen so far, so all nodes are retained.

Result: `[1,1,1]`

## Dry run 3

Input: `head = [1,2,3]`

After reversal, the scan sees `[3,2,1]`. Only `3` is at least the maximum to its right.

Result: `[3]`

## Time and space complexity

- **Time:** `O(n)`; each node is reversed and inspected once.
- **Space:** `O(1)` auxiliary space.

## Intuition

The recursive suffix-maximum approach is naturally a right-to-left scan. Reverse the links, keep each node that is at least the maximum already seen, and prepend retained nodes to restore their original order.

## Cheat sheet

Reverse; scan while tracking a maximum; keep ties; prepend retained nodes.

## Interview trigger

Use suffix maxima when whether an item survives depends on values later in a sequence.

## Common mistakes

- Removing equal values even though only strictly greater values trigger removal.
- Comparing only with the next node instead of the suffix maximum.
- Forgetting that the retained nodes must finish in original order.

## Fully commented solution

```python
class Solution:
    def removeNodes(self, head: Optional[ListNode]) -> Optional[ListNode]:
        previous = None
        while head:
            following = head.next
            head.next = previous
            previous = head
            head = following

        current = previous
        kept_head = None
        maximum_to_right = float('-inf')
        while current:
            following = current.next
            if current.val >= maximum_to_right:
                # Keep ties: only a strictly greater value to the right removes a node.
                maximum_to_right = current.val
                current.next = kept_head
                kept_head = current
            current = following

        return kept_head
```

# [2550. Count Collisions of Monkeys on a Polygon](https://leetcode.com/problems/count-collisions-of-monkeys-on-a-polygon/)

**Difficulty:** Medium  |  **Pattern:** Complement counting / modular exponentiation

## Problem statement

Each of `n` monkeys at the vertices of a polygon moves to one of its two neighboring vertices. Count the movement choices that cause at least one collision, modulo `10^9 + 7`.

## Examples

1. `n = 3` → `6`.
2. `n = 4` → `14`.
3. `n = 500` → `pow(2, 500, 1_000_000_007) - 2` modulo `1_000_000_007`.

## Python 3 signature

```python
class Solution:
    def monkeyMove(self, n: int) -> int:
```

## State maintained

`mod_pow(2, n)` counts all direction assignments. The two assignments with no collision are all-clockwise and all-counterclockwise.

## Brute force

Enumerate all `2^n` direction assignments and detect collisions. This is infeasible for large `n`.

## Key observation

Every mixed direction assignment causes at least one collision, so the answer is `2^n - 2` modulo `MOD`.

## Interview-grade solution

```python
class Solution:
    def monkeyMove(self, n: int) -> int:
        mod = 1_000_000_007

        def mod_pow(base: int, exponent: int) -> int:
            if exponent == 0:
                return 1
            half = mod_pow(base, exponent // 2)
            result = half * half % mod
            if exponent % 2:
                result = result * base % mod
            return result

        return (mod_pow(2, n) - 2) % mod
```

## Dry run 1

Input: `n = 3`

There are `2^3 = 8` direction assignments. Subtract the two uniform directions.

Result: `8 - 2 = 6`

## Dry run 2

Input: `n = 4`

There are `2^4 = 16` assignments; only all-clockwise and all-counterclockwise avoid collision.

Result: `16 - 2 = 14`

## Dry run 3

Input: `n = 500`

Compute `2^500` by modular exponentiation, then subtract two and normalize modulo `1_000_000_007`.

Result: `(pow(2, 500, 1_000_000_007) - 2) % 1_000_000_007`

## Time and space complexity

- **Time:** `O(log n)`.
- **Space:** `O(log n)` recursion depth.

## Intuition

Count the complement rather than enumerating collisions. The only collision-free cases move every monkey in the same direction.

## Cheat sheet

Count all assignments `2^n`; subtract the two uniform directions; take modulo.

## Interview trigger

Use complement counting when the valid configurations are all choices except a small, describable set.

## Common mistakes

- Subtracting zero or one collision-free pattern instead of two.
- Returning a negative remainder for small `n`.
- Computing `2^n` with a linear loop.

## Fully commented solution

```python
class Solution:
    def monkeyMove(self, n: int) -> int:
        mod = 1_000_000_007

        def mod_pow(base: int, exponent: int) -> int:
            if exponent == 0:
                return 1
            # Squaring reduces the exponent by half at each recursive call.
            half = mod_pow(base, exponent // 2)
            result = half * half % mod
            if exponent % 2:
                result = result * base % mod
            return result

        return (mod_pow(2, n) - 2) % mod
```

# [3565. Sequential Grid Path Cover](https://leetcode.com/problems/sequential-grid-path-cover/)

**Difficulty:** Medium  |  **Pattern:** Bitmask DFS / Hamiltonian backtracking

## Problem statement

Given a grid containing each label from `1` through `k` exactly once and `0` in every other cell, find a path that visits every grid cell exactly once while visiting the numbered cells in increasing order. Moves are up, down, left, or right.

## Examples

1. `grid = [[0,0,0],[0,1,2]]`, `k = 2` → `[[0,0],[1,0],[1,1],[1,2],[0,2],[0,1]]`.
2. `grid = [[1,0,4],[3,0,2]]`, `k = 4` → `[]`.
3. `grid = [[1]]`, `k = 1` → `[[0,0]]`.

## Python 3 signature

```python
class Solution:
    def findPath(self, grid: List[List[int]], k: int) -> List[List[int]]:
```

## State maintained

The DFS state is the current cell, a bitmask of visited cells, and the next required label. `path` stores the coordinates chosen so far.

## Brute force

Enumerate every ordering of all grid cells and test adjacency and label order. Backtracking prunes immediately when a move revisits a cell or enters a numbered cell out of order.

## Key observation

The path must be Hamiltonian, not just a sequence of shortest routes between labels. A cell is a legal next step only if it is unvisited and contains either `0` or the next required label.

## Interview-grade solution

```python
class Solution:
    def findPath(self, grid: list[list[int]], k: int) -> list[list[int]]:
        rows, columns = len(grid), len(grid[0])
        total = rows * columns
        full_mask = (1 << total) - 1
        path = []
        failed = set()
        directions = ((1, 0), (-1, 0), (0, 1), (0, -1))

        def dfs(row: int, column: int, mask: int, next_label: int) -> bool:
            cell_id = row * columns + column
            mask |= 1 << cell_id
            if grid[row][column] == next_label:
                next_label += 1

            if mask == full_mask:
                if next_label == k + 1:
                    path.append([row, column])
                    return True
                return False

            state = (cell_id, mask, next_label)
            if state in failed:
                return False

            path.append([row, column])
            for row_step, column_step in directions:
                next_row = row + row_step
                next_column = column + column_step
                if not (0 <= next_row < rows and 0 <= next_column < columns):
                    continue

                next_id = next_row * columns + next_column
                if mask & (1 << next_id):
                    continue
                if grid[next_row][next_column] not in (0, next_label):
                    continue
                if dfs(next_row, next_column, mask, next_label):
                    return True

            path.pop()
            failed.add(state)
            return False

        for row in range(rows):
            for column in range(columns):
                if grid[row][column] in (0, 1):
                    if dfs(row, column, 0, 1):
                        return path
        return []
```

## Dry run 1

Input: `grid = [[0,0,0],[0,1,2]]`, `k = 2`

One valid route starts at `[0,0]`, visits `[1,0]`, then labels `1` and `2`, and finishes the two remaining zero cells without revisiting.

Result: `[[0,0],[1,0],[1,1],[1,2],[0,2],[0,1]]`

## Dry run 2

Input: `grid = [[1,0,4],[3,0,2]]`, `k = 4`

The route must visit labels in order and also cover both zero cells exactly once. Every attempted continuation either reaches a numbered cell out of order or leaves cells unreachable.

Result: `[]`

## Dry run 3

Input: `grid = [[1]]`, `k = 1`

The start is the only cell. It consumes label `1` and completes the full visited mask.

Result: `[[0,0]]`

## Time and space complexity

- **Time:** `O(V * 2^V)` memoized states with at most four transitions per state, where `V = rows * columns`.
- **Space:** `O(V * 2^V)` failed-state memoization, plus `O(V)` path and recursion depth.

## Intuition

This is a constrained Hamiltonian path search. Bitmasking makes visited-cell checks constant time, and memoizing failed states avoids repeating the same remaining search from an equivalent position and label progress.

## Cheat sheet

Try starts containing `0` or `1`; DFS to an unvisited neighbor containing `0` or the next label; succeed only after all cells and labels are covered.

## Interview trigger

Use bitmask backtracking when a small grid requires visiting every cell exactly once under a sequential constraint.

## Common mistakes

- Solving only shortest paths between labels and failing to cover every cell.
- Stepping on a later label before its turn.
- Forgetting to include the final cell in the returned path.
- Omitting visited-state restoration or failed-state memoization.

## Fully commented solution

```python
class Solution:
    def findPath(self, grid: list[list[int]], k: int) -> list[list[int]]:
        rows, columns = len(grid), len(grid[0])
        total = rows * columns
        full_mask = (1 << total) - 1
        path = []
        failed = set()
        directions = ((1, 0), (-1, 0), (0, 1), (0, -1))

        def dfs(row: int, column: int, mask: int, next_label: int) -> bool:
            cell_id = row * columns + column
            mask |= 1 << cell_id
            if grid[row][column] == next_label:
                next_label += 1

            if mask == full_mask:
                if next_label == k + 1:
                    path.append([row, column])
                    return True
                return False

            # The future depends only on current position, visited cells, and label progress.
            state = (cell_id, mask, next_label)
            if state in failed:
                return False

            path.append([row, column])
            for row_step, column_step in directions:
                next_row = row + row_step
                next_column = column + column_step
                if not (0 <= next_row < rows and 0 <= next_column < columns):
                    continue

                next_id = next_row * columns + next_column
                if mask & (1 << next_id):
                    continue
                # Zero cells are free to visit; numbered cells must be visited in order.
                if grid[next_row][next_column] not in (0, next_label):
                    continue
                if dfs(next_row, next_column, mask, next_label):
                    return True

            path.pop()
            failed.add(state)
            return False

        for row in range(rows):
            for column in range(columns):
                if grid[row][column] in (0, 1):
                    if dfs(row, column, 0, 1):
                        return path
        return []
```

# [3566. Partition Array into Two Equal Product Subsets](https://leetcode.com/problems/partition-array-into-two-equal-product-subsets/)

**Difficulty:** Medium  |  **Pattern:** Memoized backtracking / subset products

## Problem statement

Determine whether the distinct positive values in `nums` can be partitioned into two non-empty subsets whose products are both exactly `target`.

## Examples

1. `nums = [3,1,6,8,4]`, `target = 24` → `True`.
2. `nums = [2,5,3,7]`, `target = 15` → `False`.
3. `nums = [1,2,3]`, `target = 6` → `False`.

## Python 3 signature

```python
class Solution:
    def checkEqualPartitions(self, nums: List[int], target: int) -> bool:
```

## State maintained

`search(index, product1, product2)` assigns every remaining value to one of the two subsets and tracks each partial product.

## Brute force

Try assigning every number to either subset, giving up to `2^n` assignments. Memoization merges assignments that reach the same index and pair of products.

## Key observation

The full product must equal `target * target`. Since all values are positive, a partial product may exceed `target` or cease to divide it only to become impossible.

## Interview-grade solution

```python
from functools import lru_cache
from math import prod


class Solution:
    def checkEqualPartitions(self, nums: list[int], target: int) -> bool:
        if target == 1 or prod(nums) != target * target:
            return False

        @lru_cache(maxsize=None)
        def search(index: int, product1: int, product2: int) -> bool:
            if index == len(nums):
                return product1 == target and product2 == target

            value = nums[index]
            next_product1 = product1 * value
            if (next_product1 <= target and target % next_product1 == 0
                    and search(index + 1, next_product1, product2)):
                return True

            next_product2 = product2 * value
            if (next_product2 <= target and target % next_product2 == 0
                    and search(index + 1, product1, next_product2)):
                return True
            return False

        return search(0, 1, 1)
```

## Dry run 1

Input: `nums = [3,1,6,8,4]`, `target = 24`

Assign `3` and `8` to the first subset for product `24`; assign `1`, `6`, and `4` to the second for product `24`. The full product is `576 = 24^2`.

Result: `True`

## Dry run 2

Input: `nums = [2,5,3,7]`, `target = 15`

The total product is `210`, but two subsets with product `15` would require total product `225`.

Result: `False`

## Dry run 3

Input: `nums = [1,2,3]`, `target = 6`

The total product is `6`, not `36`, so it cannot split into two subsets each with product `6`.

Result: `False`

## Time and space complexity

- **Time:** `O(2^n)` worst case, with at most two assignments per value and memoized states.
- **Space:** `O(2^n)` memoized states and `O(n)` recursion depth.

## Intuition

Every value must belong to exactly one subset. Grow each product only while it remains a divisor of the target; at the end, both products must equal the target.

## Cheat sheet

Check total product is `target²`; assign each element to one side; prune products above or not dividing target.

## Interview trigger

Use memoized subset assignment when a small array must split into groups satisfying multiplicative targets.

## Common mistakes

- Leaving values unused when the problem asks for a partition.
- Allowing a partial product to exceed the target.
- Forgetting both subsets must reach the target, not merely one.
- Missing the total-product necessary condition.

## Fully commented solution

```python
from functools import lru_cache
from math import prod


class Solution:
    def checkEqualPartitions(self, nums: list[int], target: int) -> bool:
        if target == 1 or prod(nums) != target * target:
            return False

        @lru_cache(maxsize=None)
        def search(index: int, product1: int, product2: int) -> bool:
            if index == len(nums):
                return product1 == target and product2 == target

            value = nums[index]
            next_product1 = product1 * value
            if (next_product1 <= target and target % next_product1 == 0
                    and search(index + 1, next_product1, product2)):
                return True

            next_product2 = product2 * value
            if (next_product2 <= target and target % next_product2 == 0
                    and search(index + 1, product1, next_product2)):
                return True
            return False

        return search(0, 1, 1)
```

# [10. Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching/)

**Difficulty:** Hard  |  **Pattern:** Memoized recursion / string matching

## Problem statement

Implement full-string matching for `s` and pattern `p`, where `.` matches any single character and `*` matches zero or more of the preceding element.

## Examples

1. `s = "aa"`, `p = "a"` → `False`.
2. `s = "aa"`, `p = "a*"` → `True`.
3. `s = "ab"`, `p = ".*"` → `True`.

## Python 3 signature

```python
class Solution:
    def isMatch(self, s: str, p: str) -> bool:
```

## State maintained

`matches(i, j)` reports whether `s[i:]` fully matches `p[j:]`.

## Brute force

Try every possible repetition count for each `x*` segment. This repeats suffix comparisons and can be exponential.

## Key observation

For `x*`, either use zero copies and skip both pattern characters, or consume one matching source character and stay at the same pattern position.

## Interview-grade solution

```python
from functools import lru_cache


class Solution:
    def isMatch(self, s: str, p: str) -> bool:
        @lru_cache(maxsize=None)
        def matches(source_index: int, pattern_index: int) -> bool:
            if pattern_index == len(p):
                return source_index == len(s)

            first_matches = (
                source_index < len(s)
                and p[pattern_index] in (s[source_index], '.')
            )

            if (pattern_index + 1 < len(p)
                    and p[pattern_index + 1] == '*'):
                return (
                    matches(source_index, pattern_index + 2)
                    or (
                        first_matches
                        and matches(source_index + 1, pattern_index)
                    )
                )

            return (
                first_matches
                and matches(source_index + 1, pattern_index + 1)
            )

        return matches(0, 0)
```

## Dry run 1

Input: `s = "aa"`, `p = "a"`

The pattern matches the first `a`, but then ends while one source character remains.

Result: `False`

## Dry run 2

Input: `s = "aa"`, `p = "a*"`

At `a*`, the zero-copy branch does not match the remaining source. The consume branch matches one `a` and stays at `a*`; it consumes the second `a`, then skips `a*` as zero further copies.

Result: `True`

## Dry run 3

Input: `s = "ab"`, `p = ".*"`

`.` matches `a`; staying on `.*` lets it match `b` too. The pattern can then match zero more characters and finish with the source.

Result: `True`

## Time and space complexity

- **Time:** `O(m * n)` memoized states, where `m = len(s)` and `n = len(p)`.
- **Space:** `O(m * n)` cache and `O(m + n)` recursion depth.

## Intuition

The recursion advances through source and pattern indices. A star creates two meaningful choices, and memoization ensures each pair of suffix positions is evaluated once.

## Cheat sheet

No `*`: match one character and advance both. With `*`: skip its pair or consume one source character and stay.

## Interview trigger

Use memoized recursion when pattern tokens consume zero or more characters and the same suffix pair can recur.

## Common mistakes

- Treating `*` as a wildcard on its own instead of a modifier of the preceding element.
- Advancing the pattern after consuming one starred character.
- Accepting a prefix match without consuming both complete strings.

## Fully commented solution

```python
from functools import lru_cache


class Solution:
    def isMatch(self, s: str, p: str) -> bool:
        @lru_cache(maxsize=None)
        def matches(source_index: int, pattern_index: int) -> bool:
            if pattern_index == len(p):
                return source_index == len(s)

            first_matches = (
                source_index < len(s)
                and p[pattern_index] in (s[source_index], '.')
            )

            if (pattern_index + 1 < len(p)
                    and p[pattern_index + 1] == '*'):
                # Either use zero copies or consume one and keep the star active.
                return (
                    matches(source_index, pattern_index + 2)
                    or (
                        first_matches
                        and matches(source_index + 1, pattern_index)
                    )
                )

            return (
                first_matches
                and matches(source_index + 1, pattern_index + 1)
            )

        return matches(0, 0)
```

# [25. Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/)

**Difficulty:** Hard  |  **Pattern:** Linked-list group reversal

## Problem statement

Reverse nodes in groups of `k`. If fewer than `k` nodes remain at the end, leave that suffix unchanged. Rewire nodes without changing their values.

## Examples

1. `head = [1,2,3,4,5]`, `k = 2` → `[2,1,4,3,5]`.
2. `head = [1,2,3,4,5]`, `k = 3` → `[3,2,1,4,5]`.
3. `head = [1,2]`, `k = 2` → `[2,1]`.

## Python 3 signature

```python
class Solution:
    def reverseKGroup(
        self, head: Optional[ListNode], k: int
    ) -> Optional[ListNode]:
```

## State maintained

`group_previous` is the node before the group being processed; `kth` identifies the group's last node and `group_next` is the untouched suffix.

## Brute force

Copy node values into an array, reverse each complete chunk, and write values back. This violates the requirement to rearrange nodes rather than values.

## Key observation

Confirm all `k` nodes exist before changing links. Reverse the group against `group_next`, then connect its old head to the next group.

## Interview-grade solution

```python
class Solution:
    def reverseKGroup(
        self, head: Optional[ListNode], k: int
    ) -> Optional[ListNode]:
        dummy = ListNode(0, head)
        group_previous = dummy

        while True:
            kth = group_previous
            for _ in range(k):
                kth = kth.next
                if not kth:
                    return dummy.next

            group_next = kth.next
            previous = group_next
            current = group_previous.next
            while current is not group_next:
                following = current.next
                current.next = previous
                previous = current
                current = following

            old_group_head = group_previous.next
            group_previous.next = kth
            group_previous = old_group_head
```

## Dry run 1

Input: `head = [1,2,3,4,5]`, `k = 2`

Reverse `[1,2]` to `[2,1]`, then `[3,4]` to `[4,3]`. Only one node remains, so leave it unchanged.

Result: `[2,1,4,3,5]`

## Dry run 2

Input: `head = [1,2,3,4,5]`, `k = 3`

The first three nodes reverse to `[3,2,1]`. Only two nodes remain, fewer than `k`, so they keep their original order.

Result: `[3,2,1,4,5]`

## Dry run 3

Input: `head = [1,2]`, `k = 2`

Exactly one complete group exists. Reverse it and then leave the empty suffix untouched.

Result: `[2,1]`

## Time and space complexity

- **Time:** `O(n)`; each node is checked and rewired a constant number of times.
- **Space:** `O(1)` auxiliary space.

## Intuition

The recursive view processes one complete group and then the remaining suffix. The iterative version keeps the same group boundary invariant without a call stack, which is safer when `k = 1` and the list is long.

## Cheat sheet

Find the kth node; leave an incomplete group alone; reverse against the suffix; reconnect and continue.

## Interview trigger

Use group-wise pointer reversal when a linked list must be transformed in fixed-size chunks.

## Common mistakes

- Reversing a final group with fewer than `k` nodes.
- Losing the connection to the suffix after reversing.
- Moving `group_previous` to the new head instead of the old group head.
- Recursing once per group without considering worst-case stack depth.

## Fully commented solution

```python
class Solution:
    def reverseKGroup(
        self, head: Optional[ListNode], k: int
    ) -> Optional[ListNode]:
        dummy = ListNode(0, head)
        group_previous = dummy

        while True:
            kth = group_previous
            for _ in range(k):
                kth = kth.next
                if not kth:
                    return dummy.next

            group_next = kth.next
            previous = group_next
            current = group_previous.next
            while current is not group_next:
                following = current.next
                # Reversing toward group_next keeps the suffix attached.
                current.next = previous
                previous = current
                current = following

            old_group_head = group_previous.next
            group_previous.next = kth
            # The old head is now the tail and precedes the next group.
            group_previous = old_group_head

## Backlog: needs parent solution review

- [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) — The parent uses uncached branching recursion, which has exponential runtime and is infeasible for the problem's `n` up to 45. Holding off on copying it because it is not suitable for LeetCode constraints.
