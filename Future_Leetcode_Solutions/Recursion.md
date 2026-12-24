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

## Backlog: needs parent solution review

- [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) — The parent uses uncached branching recursion, which has exponential runtime and is infeasible for the problem's `n` up to 45. Holding off on copying it because it is not suitable for LeetCode constraints.
