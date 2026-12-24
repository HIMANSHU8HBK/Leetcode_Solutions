# Recursion Pattern Mastery

LeetCode problem list: https://leetcode.com/problem-list/recursion/

A practical notes document for studying Recursion and its major sub-patterns on LeetCode.

> Recursion solves a problem by solving smaller instances of the same problem. The most important discipline is to define a correct base case, make measurable progress toward it, and trust the recursive call to solve the smaller instance.

---

## 1. What is the Recursion pattern?

Use recursion when:
- the input naturally contains smaller copies of itself
- a tree or nested structure must be explored
- every choice creates smaller remaining choices
- backtracking must undo a choice after exploring it
- divide-and-conquer splits the problem into independent parts
- a mathematical state is defined from previous smaller states

Every recursive solution needs:
- a base case
- a smaller subproblem
- progress toward the base case
- a clear meaning for the return value

The central invariant is:

> Each recursive call receives a strictly smaller or simpler version of the original problem.

---

## 2. Sub-pattern map

### A. Basic mathematical and structural recursion

| Problem | Difficulty | Why it belongs |
|---|---:|---|
| [50. Pow(x, n)](https://leetcode.com/problems/powx-n/) | Medium | Reduce exponent size by half. |
| [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | Easy | Recurrence over smaller step counts. |
| [509. Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) | Easy | Direct recurrence with two smaller states. |
| [779. K-th Symbol in Grammar](https://leetcode.com/problems/k-th-symbol-in-grammar/) | Medium | Find the parent position recursively. |
| [231. Power of Two](https://leetcode.com/problems/power-of-two/) | Easy | Repeatedly divide by two. |

#### Solution: [50. Pow(x, n)](https://leetcode.com/problems/powx-n/) - Medium

```python
class Solution:
    def myPow(self, x, n):
        if n == 0:
            return 1.0
        if n < 0:
            return 1 / self.myPow(x, -n)

        half = self.myPow(x, n // 2)
        if n % 2 == 0:
            return half * half
        return half * half * x
```

Why it works: compute x^(n//2) once, square it, and multiply by x once more when n is odd.

#### Solution: [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) - Easy

```python
class Solution:
    def climbStairs(self, n):
        if n <= 2:
            return n
        return self.climbStairs(n - 1) + self.climbStairs(n - 2)
```

Why it works: the final step is either a one-step move from n-1 or a two-step move from n-2.

#### Solution: [509. Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) - Easy

```python
class Solution:
    def fib(self, n):
        if n <= 1:
            return n
        return self.fib(n - 1) + self.fib(n - 2)
```

Why it works: Fibonacci is defined directly as the sum of the two preceding values.

#### Solution: [779. K-th Symbol in Grammar](https://leetcode.com/problems/k-th-symbol-in-grammar/) - Medium

```python
class Solution:
    def kthGrammar(self, n, k):
        if n == 1:
            return 0

        parent = self.kthGrammar(n - 1, (k + 1) // 2)
        if k % 2 == 1:
            return parent
        return 1 - parent
```

Why it works: each row expands a parent into either 01 or 10, so the child depends on whether k is the first or second position of its pair.

#### Solution: [231. Power of Two](https://leetcode.com/problems/power-of-two/) - Easy

```python
class Solution:
    def isPowerOfTwo(self, n):
        if n == 1:
            return True
        if n <= 0 or n % 2:
            return False
        return self.isPowerOfTwo(n // 2)
```

Why it works: a positive power of two can be divided by two repeatedly until it reaches exactly one.

---

### B. Tree recursion and divide-and-conquer traversal

| Problem | Difficulty | Why it belongs |
|---|---:|---|
| [94. Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal/) | Easy | Recursively visit left, root, right. |
| [100. Same Tree](https://leetcode.com/problems/same-tree/) | Easy | Compare corresponding subtrees recursively. |
| [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) | Easy | Depth is one plus the deeper child depth. |
| [226. Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) | Easy | Recursively invert both child subtrees. |
| [236. Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) | Medium | Return subtree evidence upward. |
| [543. Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/) | Easy | Combine heights from both child subtrees. |
| [124. Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) | Hard | Return best downward path while updating global best. |

#### Solution: [94. Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal/) - Easy

```python
class Solution:
    def inorderTraversal(self, root):
        if not root:
            return []
        return self.inorderTraversal(root.left) + [root.val] + self.inorderTraversal(root.right)
```

Why it works: inorder traversal is defined recursively as left subtree, current node, then right subtree.

#### Solution: [100. Same Tree](https://leetcode.com/problems/same-tree/) - Easy

```python
class Solution:
    def isSameTree(self, p, q):
        if not p and not q:
            return True
        if not p or not q or p.val != q.val:
            return False
        return self.isSameTree(p.left, q.left) and self.isSameTree(p.right, q.right)
```

Why it works: two trees match exactly when their roots match and both corresponding child pairs match.

#### Solution: [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) - Easy

```python
class Solution:
    def maxDepth(self, root):
        if not root:
            return 0
        return 1 + max(self.maxDepth(root.left), self.maxDepth(root.right))
```

Why it works: the depth of a node is one greater than the deeper of its two child depths.

#### Solution: [226. Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) - Easy

```python
class Solution:
    def invertTree(self, root):
        if not root:
            return None
        root.left, root.right = self.invertTree(root.right), self.invertTree(root.left)
        return root
```

Why it works: recursively invert each child subtree and swap their positions at the current node.

#### Solution: [236. Lowest Common Ancestor of a Binary Tree](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) - Medium

```python
class Solution:
    def lowestCommonAncestor(self, root, p, q):
        if not root or root == p or root == q:
            return root

        left = self.lowestCommonAncestor(root.left, p, q)
        right = self.lowestCommonAncestor(root.right, p, q)
        if left and right:
            return root
        return left if left else right
```

Why it works: a node is the LCA when one target is found in each subtree, or when the node itself is one target and the other is below it.

#### Solution: [543. Diameter of Binary Tree](https://leetcode.com/problems/diameter-of-binary-tree/) - Easy

```python
class Solution:
    def diameterOfBinaryTree(self, root):
        best = 0

        def height(node):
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

Why it works: the longest path through a node uses the heights of both child subtrees; update the global answer while returning height upward.

#### Solution: [124. Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/) - Hard

```python
class Solution:
    def maxPathSum(self, root):
        best = float('-inf')

        def gain(node):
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

Why it works: a recursive call returns the best one-sided path that can connect to its parent, while the global answer may use both sides through the current node.

---

### C. Backtracking and generate-all recursion

| Problem | Difficulty | Why it belongs |
|---|---:|---|
| [17. Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) | Medium | Choose one letter per digit recursively. |
| [22. Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) | Medium | Build valid strings with constrained choices. |
| [39. Combination Sum](https://leetcode.com/problems/combination-sum/) | Medium | Choose candidates repeatedly with backtracking. |
| [46. Permutations](https://leetcode.com/problems/permutations/) | Medium | Choose each unused element at each depth. |
| [47. Permutations II](https://leetcode.com/problems/permutations-ii/) | Medium | Backtracking with duplicate control. |
| [78. Subsets](https://leetcode.com/problems/subsets/) | Medium | Include/exclude recursion. |
| [90. Subsets II](https://leetcode.com/problems/subsets-ii/) | Medium | Include/exclude with duplicate skipping. |
| [79. Word Search](https://leetcode.com/problems/word-search/) | Medium | DFS choices with visited-state backtracking. |

#### Solution: [17. Letter Combinations of a Phone Number](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) - Medium

```python
class Solution:
    def letterCombinations(self, digits):
        if not digits:
            return []

        letters = {
            '2': 'abc', '3': 'def', '4': 'ghi', '5': 'jkl',
            '6': 'mno', '7': 'pqrs', '8': 'tuv', '9': 'wxyz'
        }
        result = []

        def backtrack(index, path):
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

Why it works: each recursion level chooses one letter for one digit, and popping restores the path for the next choice.

#### Solution: [22. Generate Parentheses](https://leetcode.com/problems/generate-parentheses/) - Medium

```python
class Solution:
    def generateParenthesis(self, n):
        result = []

        def backtrack(path, opened, closed):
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

Why it works: never place more closing brackets than opening brackets, so every generated prefix can still become valid.

#### Solution: [39. Combination Sum](https://leetcode.com/problems/combination-sum/) - Medium

```python
class Solution:
    def combinationSum(self, candidates, target):
        candidates.sort()
        result = []

        def backtrack(start, remaining, path):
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

Why it works: passing the same index permits reuse, while passing start prevents duplicate orderings.

#### Solution: [46. Permutations](https://leetcode.com/problems/permutations/) - Medium

```python
class Solution:
    def permute(self, nums):
        result = []

        def backtrack(path, used):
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

Why it works: each depth selects one unused element, and undoing the selection lets the same element be considered in another position.

#### Solution: [47. Permutations II](https://leetcode.com/problems/permutations-ii/) - Medium

```python
class Solution:
    def permuteUnique(self, nums):
        nums.sort()
        result = []

        def backtrack(path, used):
            if len(path) == len(nums):
                result.append(path[:])
                return
            for index, value in enumerate(nums):
                if used[index] or (index > 0 and nums[index] == nums[index - 1] and not used[index - 1]):
                    continue
                used[index] = True
                path.append(value)
                backtrack(path, used)
                path.pop()
                used[index] = False

        backtrack([], [False] * len(nums))
        return result
```

Why it works: sorting places duplicates together, and skipping an unused duplicate at the same depth removes duplicate branches.

#### Solution: [78. Subsets](https://leetcode.com/problems/subsets/) - Medium

```python
class Solution:
    def subsets(self, nums):
        result = []

        def backtrack(index, path):
            if index == len(nums):
                result.append(path[:])
                return
            backtrack(index + 1, path)
            path.append(nums[index])
            backtrack(index + 1, path)
            path.pop()

        backtrack(0, [])
        return result
```

Why it works: every element creates exactly two branches: exclude it or include it.

#### Solution: [90. Subsets II](https://leetcode.com/problems/subsets-ii/) - Medium

```python
class Solution:
    def subsetsWithDup(self, nums):
        nums.sort()
        result = []

        def backtrack(start, path):
            result.append(path[:])
            for index in range(start, len(nums)):
                if index > start and nums[index] == nums[index - 1]:
                    continue
                path.append(nums[index])
                backtrack(index + 1, path)
                path.pop()

        backtrack(0, [])
        return result
```

Why it works: skip equal values only when they would start the same recursion level, preserving valid uses at deeper levels.

#### Solution: [79. Word Search](https://leetcode.com/problems/word-search/) - Medium

```python
class Solution:
    def exist(self, board, word):
        rows, columns = len(board), len(board[0])

        def search(row, column, index):
            if index == len(word):
                return True
            if not (0 <= row < rows and 0 <= column < columns):
                return False
            if board[row][column] != word[index]:
                return False

            saved = board[row][column]
            board[row][column] = '#'
            found = any(search(row + dr, column + dc, index + 1)
                        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)))
            board[row][column] = saved
            return found

        return any(search(row, column, 0)
                   for row in range(rows) for column in range(columns))
```

Why it works: mark the current cell as used while recursively exploring neighbors, then restore it so other paths can reuse it.

---

### D. Divide and conquer recursion

| Problem | Difficulty | Why it belongs |
|---|---:|---|
| [53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) | Medium | Divide array into left, right, and crossing answers. |
| [108. Convert Sorted Array to Binary Search Tree](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/) | Easy | Middle element recursively becomes the root. |
| [148. Sort List](https://leetcode.com/problems/sort-list/) | Medium | Merge sort recursively splits linked lists. |
| [912. Sort an Array](https://leetcode.com/problems/sort-an-array/) | Medium | Recursive merge sort. |
| [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) | Medium | Quickselect recursively narrows the partition. |

#### Solution: [53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/) - Medium

```python
class Solution:
    def maxSubArray(self, nums):
        def divide(left, right):
            if left == right:
                return nums[left], nums[left], nums[left], nums[left]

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

Why it works: each segment returns its total, best prefix, best suffix, and best internal subarray, which is enough to combine two halves.

#### Solution: [108. Convert Sorted Array to Binary Search Tree](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/) - Easy

```python
class Solution:
    def sortedArrayToBST(self, nums):
        def build(left, right):
            if left > right:
                return None
            middle = (left + right) // 2
            node = TreeNode(nums[middle])
            node.left = build(left, middle - 1)
            node.right = build(middle + 1, right)
            return node

        return build(0, len(nums) - 1)
```

Why it works: choosing the middle keeps the left and right subtree sizes balanced, and recursion builds each side independently.

#### Solution: [148. Sort List](https://leetcode.com/problems/sort-list/) - Medium

```python
class Solution:
    def sortList(self, head):
        if not head or not head.next:
            return head

        slow, fast = head, head.next
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
        second = slow.next
        slow.next = None

        left = self.sortList(head)
        right = self.sortList(second)
        return self.merge(left, right)

    def merge(self, left, right):
        dummy = ListNode(0)
        tail = dummy
        while left and right:
            if left.val <= right.val:
                tail.next, left = left, left.next
            else:
                tail.next, right = right, right.next
            tail = tail.next
        tail.next = left or right
        return dummy.next
```

Why it works: split recursively until single-node lists, then merge sorted halves while preserving pointer order.

#### Solution: [912. Sort an Array](https://leetcode.com/problems/sort-an-array/) - Medium

```python
class Solution:
    def sortArray(self, nums):
        if len(nums) <= 1:
            return nums

        middle = len(nums) // 2
        left = self.sortArray(nums[:middle])
        right = self.sortArray(nums[middle:])
        result = []
        i = j = 0

        while i < len(left) and j < len(right):
            if left[i] <= right[j]:
                result.append(left[i])
                i += 1
            else:
                result.append(right[j])
                j += 1
        result.extend(left[i:])
        result.extend(right[j:])
        return result
```

Why it works: recursively sort both halves, then merge their ordered values in linear time.

---

#### Solution: [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) - Medium

```python
class Solution:
    def findKthLargest(self, nums, k):
        target = len(nums) - k

        def select(left, right):
            pivot = nums[right]
            store = left
            for index in range(left, right):
                if nums[index] <= pivot:
                    nums[store], nums[index] = nums[index], nums[store]
                    store += 1
            nums[store], nums[right] = nums[right], nums[store]

            if store == target:
                return nums[store]
            if store < target:
                return select(store + 1, right)
            return select(left, store - 1)

        return select(0, len(nums) - 1)
```

Why it works: recursive quickselect partitions around a pivot and continues only in the side containing the target sorted position.

---

### E. Memoized recursion and recursive dynamic programming

| Problem | Difficulty | Why it belongs |
|---|---:|---|
| [70. Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) | Easy | Memoized recurrence. |
| [198. House Robber](https://leetcode.com/problems/house-robber/) | Medium | Choose or skip each position recursively. |
| [300. Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) | Medium | Recursive state by current index and previous choice. |
| [329. Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/) | Hard | DFS with memoization over matrix cells. |
| [115. Distinct Subsequences](https://leetcode.com/problems/distinct-subsequences/) | Hard | Include/exclude recurrence over two strings. |

#### Solution: [198. House Robber](https://leetcode.com/problems/house-robber/) - Medium

```python
from functools import lru_cache

class Solution:
    def rob(self, nums):
        @lru_cache(None)
        def best(index):
            if index >= len(nums):
                return 0
            return max(best(index + 1), nums[index] + best(index + 2))

        return best(0)
```

Why it works: at each house, the recurrence chooses between skipping it and robbing it plus the best result two positions ahead.

#### Solution: [300. Longest Increasing Subsequence](https://leetcode.com/problems/longest-increasing-subsequence/) - Medium

```python
from functools import lru_cache

class Solution:
    def lengthOfLIS(self, nums):
        @lru_cache(None)
        def length(index):
            best = 1
            for next_index in range(index + 1, len(nums)):
                if nums[next_index] > nums[index]:
                    best = max(best, 1 + length(next_index))
            return best

        return max((length(index) for index in range(len(nums))), default=0)
```

Why it works: memoize the best increasing subsequence beginning at each index, so each state is solved once.

#### Solution: [329. Longest Increasing Path in a Matrix](https://leetcode.com/problems/longest-increasing-path-in-a-matrix/) - Hard

```python
from functools import lru_cache

class Solution:
    def longestIncreasingPath(self, matrix):
        rows, columns = len(matrix), len(matrix[0])

        @lru_cache(None)
        def path(row, column):
            best = 1
            for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                next_row, next_column = row + dr, column + dc
                if (0 <= next_row < rows and 0 <= next_column < columns
                        and matrix[next_row][next_column] > matrix[row][column]):
                    best = max(best, 1 + path(next_row, next_column))
            return best

        return max(path(row, column) for row in range(rows) for column in range(columns))
```

Why it works: values strictly increase along every recursive edge, so there are no cycles; memoization reuses each cell's best path.

#### Solution: [115. Distinct Subsequences](https://leetcode.com/problems/distinct-subsequences/) - Hard

```python
from functools import lru_cache

class Solution:
    def numDistinct(self, s, t):
        @lru_cache(None)
        def count(i, j):
            if j == len(t):
                return 1
            if i == len(s):
                return 0

            answer = count(i + 1, j)
            if s[i] == t[j]:
                answer += count(i + 1, j + 1)
            return answer

        return count(0, 0)
```

Why it works: each source character can be skipped, or used when it matches the next target character; memoization merges repeated suffix states.

---

## 3. Quick pattern recognition guide

### Use direct recursion when you see:
- a mathematical recurrence
- a tree or nested structure
- a problem that naturally shrinks by one level

### Use backtracking when you see:
- generate all combinations, subsets, or permutations
- choose, explore, undo
- constraints that can prune invalid partial paths

### Use divide and conquer when you see:
- independent left and right halves
- merge after recursive sorting or processing
- a result that combines prefix, suffix, and whole-segment information

### Use memoized recursion when you see:
- overlapping recursive states
- the same index/state being recomputed
- a recursive choice with a compact state definition

---

## 4. Core templates

### Tree recursion

```python
def solve(node):
    if not node:
        return base_value
    left = solve(node.left)
    right = solve(node.right)
    return combine(node, left, right)
```

### Backtracking

```python
def backtrack(start, path):
    if complete(path):
        result.append(path[:])
        return
    for choice in choices(start):
        path.append(choice)
        backtrack(next_start(choice), path)
        path.pop()
```

### Memoized recursion

```python
from functools import lru_cache

@lru_cache(None)
def solve(state):
    if is_base_case(state):
        return base_value
    return combine(solve(smaller_state(state)))
```

### Divide and conquer

```python
def divide(left, right):
    if left == right:
        return base_result
    middle = (left + right) // 2
    first = divide(left, middle)
    second = divide(middle + 1, right)
    return combine(first, second)
```

---

## 5. Practice order

1. [509. Fibonacci Number](https://leetcode.com/problems/fibonacci-number/)
2. [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/)
3. [100. Same Tree](https://leetcode.com/problems/same-tree/)
4. [78. Subsets](https://leetcode.com/problems/subsets/)
5. [46. Permutations](https://leetcode.com/problems/permutations/)
6. [22. Generate Parentheses](https://leetcode.com/problems/generate-parentheses/)
7. [39. Combination Sum](https://leetcode.com/problems/combination-sum/)
8. [79. Word Search](https://leetcode.com/problems/word-search/)
9. [50. Pow(x, n)](https://leetcode.com/problems/powx-n/)
10. [124. Binary Tree Maximum Path Sum](https://leetcode.com/problems/binary-tree-maximum-path-sum/)

---

## 6. Cheat sheet

- Base case: stop when the input is empty, complete, or smallest.
- Progress: every recursive call must move toward the base case.
- Return meaning: define exactly what a call returns to its caller.
- Backtracking: choose, recurse, undo.
- Memoization: cache by the complete state that affects future decisions.
- Tree recursion: return child information upward and combine at the parent.
- Divide and conquer: solve halves independently, then merge their summaries.

---

## 7. Interview trigger

Reach for Recursion when the statement includes:

- tree, nested list, or recursively defined structure
- generate all combinations, subsets, or permutations
- divide the input into smaller independent pieces
- choose or skip an item
- return the best result from a smaller suffix or subtree

Before coding, state the base case and the exact meaning of the recursive return value.

---

## 8. Common mistakes

- missing or incorrect base cases
- recursive calls that do not reduce the problem
- forgetting to undo a backtracking choice
- sharing mutable paths without copying completed answers
- recomputing overlapping states without memoization
- returning a value with unclear meaning to the parent call
- exceeding recursion depth when an iterative approach is safer

---

## 9. Current coverage

Every problem currently listed in the Recursion sub-pattern tables and practice order has a direct solution above.

Current mapped inventory:

- 59 unique Recursion problems
- 59 direct solutions
- 16 unsolved entries in the backlog

When a larger Recursion problem export is supplied, new problems can be appended as a numbered backlog and solved one by one in the same format.

---

## 10. Remaining problems from the attached Recursion list

These 16 problems remain in the attachment and do not yet have direct solutions above. Existing solved problems are intentionally excluded.

- [10. Regular Expression Matching](https://leetcode.com/problems/regular-expression-matching/) - Hard
- [25. Reverse Nodes in k-Group](https://leetcode.com/problems/reverse-nodes-in-k-group/) - Hard
- [44. Wildcard Matching](https://leetcode.com/problems/wildcard-matching/) - Hard
- [60. Permutation Sequence](https://leetcode.com/problems/permutation-sequence/) - Hard
- [224. Basic Calculator](https://leetcode.com/problems/basic-calculator/) - Hard
- [233. Number of Digit One](https://leetcode.com/problems/number-of-digit-one/) - Hard
- [248. Strobogrammatic Number III](https://leetcode.com/problems/strobogrammatic-number-iii/) - Hard
- [273. Integer to English Words](https://leetcode.com/problems/integer-to-english-words/) - Hard
- [736. Parse Lisp Expression](https://leetcode.com/problems/parse-lisp-expression/) - Hard
- [770. Basic Calculator IV](https://leetcode.com/problems/basic-calculator-iv/) - Hard
- [772. Basic Calculator III](https://leetcode.com/problems/basic-calculator-iii/) - Hard
- [1106. Parsing A Boolean Expression](https://leetcode.com/problems/parsing-a-boolean-expression/) - Hard
- [1611. Minimum One Bit Operations to Make Integers Zero](https://leetcode.com/problems/minimum-one-bit-operations-to-make-integers-zero/) - Hard
- [1808. Maximize Number of Nice Divisors](https://leetcode.com/problems/maximize-number-of-nice-divisors/) - Hard
- [3307. Find the K-th Character in String Game II](https://leetcode.com/problems/find-the-k-th-character-in-string-game-ii/) - Hard
- [3782. Last Remaining Integer After Alternating Deletion Operations](https://leetcode.com/problems/last-remaining-integer-after-alternating-deletion-operations/) - Hard

---

## 11. Solved Medium backlog solutions

### 2. Add Two Numbers

**Pattern:** Linked-list recursion / carry propagation

**State maintained:** `l1` and `l2` are the remaining linked-list positions, and `carry` is the carry from the previous digit.

**Problem statement:** You are given two non-empty linked lists representing two non-negative integers. The digits are stored in reverse order, and each node contains a single digit. Add the two numbers and return the sum as a linked list. You may assume there are no leading zeroes except the number 0 itself.

**Examples:**
- `l1 = [2,4,3], l2 = [5,6,4]` -> `[7,0,8]`
- `l1 = [0], l2 = [0]` -> `[0]`
- `l1 = [9,9,9,9,9,9,9], l2 = [9,9,9,9]` -> `[8,9,9,9,0,0,0,1]`

**Constraints:** Each list has `[1, 100]` nodes; `0 <= Node.val <= 9`.

**Signature:**
```python
def addTwoNumbers(self, l1: Optional[ListNode], l2: Optional[ListNode]) -> Optional[ListNode]:
```

**Intuition:** One position produces one digit and a carry; the recursive tails produce all remaining digits.

**Brute force:** Convert both lists to integers or arrays and add them. This risks integer/extra-space overhead and does not directly teach carry propagation.

**Key observation:** The recursive result for the tails is the exact `next` pointer for the current sum node.

**Raw code:**
```python
class Solution:
    def addTwoNumbers(self, l1, l2):
        def add(first, second, carry):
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

**Commented code:** The raw code already mirrors the invariant. The base case stops only after both lists and the carry are exhausted; the digit is `value % 10` and the remaining carry is `value // 10`.

**Complexity:** `O(max(m,n))` time and recursion-stack space.

**Cheat sheet:** Add each digit pair, create `value % 10`, recurse with `value // 10`.

**Interview trigger:** Reverse-order linked lists with carry.

**Common mistakes:** Forgetting the final carry, dereferencing `None`, or returning before linking `next`.

### 24. Swap Nodes in Pairs

**Pattern:** Linked-list pair recursion

**State maintained:** `head` is the first node of the current unswapped suffix.

**Problem statement:** Given a linked list, swap every two adjacent nodes and return its head. You must solve the problem without modifying the values in the nodes; only nodes themselves may be changed.

**Examples:** `[1,2,3,4] -> [2,1,4,3]`; `[] -> []`; `[1,2,3] -> [2,1,3]`.

**Constraints:** The list has `[0, 100]` nodes and `0 <= Node.val <= 100`.

**Signature:**
```python
def swapPairs(self, head: Optional[ListNode]) -> Optional[ListNode]:
```

**Intuition:** Save the first pair, recursively swap the suffix, and relink the pair around that returned suffix.

**Brute force:** Move through the list with a loop and relink every pair. It is linear and iterative, but recursion makes the pair invariant explicit.

**Key observation:** After the pair, the next pair begins at `second.next`.

**Raw code:**
```python
class Solution:
    def swapPairs(self, head):
        if not head or not head.next:
            return head
        first, second = head, head.next
        first.next = self.swapPairs(second.next)
        second.next = first
        return second
```

**Commented code:** `second` becomes the new head; it points to `first`, while `first.next` is the recursively swapped remainder.

**Complexity:** `O(n)` time and `O(n)` recursion-stack space.

**Cheat sheet:** `second -> first -> swap(second.next)`.

**Interview trigger:** Swap adjacent linked-list nodes.

**Common mistakes:** Losing `second.next`, returning `first`, or omitting the odd-node base case.

### 143. Reorder List

**Pattern:** Linked-list middle, reverse, and merge

**State maintained:** `slow` identifies the middle, `second` is the reversed right half, and `first` is the left-half merge cursor.

**Problem statement:** Given `L0 -> L1 -> ... -> Ln-1 -> Ln`, reorder to `L0 -> Ln -> L1 -> Ln-1 -> L2 -> Ln-2 -> ...`. Node values may not be modified; only node links may change.

**Examples:** `[1,2,3,4] -> [1,4,2,3]`; `[1,2,3,4,5] -> [1,5,2,4,3]`.

**Constraints:** `[1, 5 * 10^4]` nodes; `1 <= Node.val <= 1000`.

**Signature:**
```python
def reorderList(self, head: Optional[ListNode]) -> None:
```

**Intuition:** Find the middle, reverse the right half, then zip the two halves by rewiring `next` pointers.

**Brute force:** Copy nodes into an array and alternate two indices. It is linear but uses `O(n)` auxiliary space.

**Key observation:** Reversing the right half makes the next node always the next-from-the-end node.

**Raw code:**
```python
class Solution:
    def reorderList(self, head):
        if not head or not head.next:
            return

        slow, fast = head, head
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

        previous = None
        second = slow
        while second:
            following = second.next
            second.next = previous
            previous = second
            second = following
        second = previous

        first = head
        while second.next:
            first_next = first.next
            second_next = second.next
            first.next = second
            second.next = first_next
            first = first_next
            second = second_next
```

**Commented code:** Fast/slow stops `slow` at the middle. Reversing then links only while `second.next` exists, preserving an extra left-half node for odd lengths.

**Complexity:** `O(n)` time and `O(1)` auxiliary space.

**Cheat sheet:** Middle -> reverse suffix -> alternately relink.

**Interview trigger:** Reorder from both ends without changing values.

**Common mistakes:** Losing links during reversal or merge, and creating a cycle at the middle.

### 247. Strobogrammatic Number II

**Pattern:** Recursive center-out construction

**State maintained:** `length` is the number of positions still to fill around the current middle.

**Problem statement:** Given `n`, return every length-`n` number that looks the same after a 180-degree rotation.

**Examples:** `n = 1 -> ["0","1","8"]`; `n = 2 -> ["11","69","88","96"]`.

**Constraints:** `1 <= n <= 14`.

**Signature:**
```python
def findStrobogrammatic(self, n: int) -> List[str]:
```

**Intuition:** Build valid centers first, then surround them with mirror pairs. Reject `0` as the outermost left digit.

**Brute force:** Generate every `n`-digit number and rotate/check it. This generates far more candidates than valid answers.

**Key observation:** Only `0/0`, `1/1`, `6/9`, `8/8`, and `9/6` are valid mirrored outer pairs.

**Raw code:**
```python
class Solution:
    def findStrobogrammatic(self, n):
        def build(length, target):
            if length == 0:
                return [""]
            if length == 1:
                return ["0", "1", "8"]

            result = []
            for middle in build(length - 2, target):
                for left, right in (("0","0"), ("1","1"), ("6","9"), ("8","8"), ("9","6")):
                    if length != target or left != "0":
                        result.append(left + middle + right)
            return result

        return build(n, n)
```

**Commented code:** `build(0)` and `build(1)` are the even/odd centers. The leading-zero check applies only when `length == target`, the first outer pair.

**Complexity:** Exponential in `n/2`, with output-size-dominated work.

**Cheat sheet:** Centers `0,1,8`; outside pairs `00,11,69,88,96`; no leading `0`.

**Interview trigger:** Generate mirrored fixed-length strings.

**Common mistakes:** Leading zeros, missing `6/9`, or reversing pair characters.

### 255. Verify Preorder Sequence in Binary Search Tree

**Pattern:** Recursive preorder parsing with BST bounds

**State maintained:** `index` is the next unconsumed value; each recursive range is `(lower, upper)`.

**Problem statement:** Given `preorder`, representing a root-left-right BST traversal, return whether it could be the preorder traversal of a valid BST.

**Examples:** `[5,2,6,1,3] -> false`; `[5,2,1,3,6] -> true`.

**Constraints:** `1 <= preorder.length <= 10^4`; values fit the expected integer range.

**Signature:**
```python
def verifyPreorder(self, preorder: List[int]) -> bool:
```

**Intuition:** The next value in each range is that subtree's root. Values below it belong to the left subtree and values above it to the right.

**Brute force:** Repeatedly scan candidate subarrays and split at each node. It duplicates work across levels.

**Key observation:** A value outside the current `(lower, upper)` range belongs to an ancestor, not the current subtree.

**Raw code:**
```python
class Solution:
    def verifyPreorder(self, preorder):
        index = 0

        def visit(lower, upper):
            nonlocal index
            if index == len(preorder):
                return True
            value = preorder[index]
            if value <= lower or value >= upper:
                return True

            index += 1
            visit(lower, value)
            visit(value, upper)
            return True

        visit(float("-inf"), float("inf"))
        return index == len(preorder)
```

**Commented code:** The range check rejects values that violate BST bounds. The left call consumes as many values below the root as possible, and the right call consumes the rest.

**Complexity:** `O(n)` time and `O(h)` recursion-stack space.

**Cheat sheet:** Parse a root only when it is strictly inside its permitted range.

**Interview trigger:** Validate or reconstruct preorder for a BST.

**Common mistakes:** Allowing duplicates or treating the first value outside a range as belonging to the current subtree.

### 390. Elimination Game

**Pattern:** Recursive interval elimination

**State maintained:** `head` is the first remaining value, `remaining` is the count, `step` is the gap, and direction alternates.

**Problem statement:** Start with `[1,n]`. Remove the first and every other number left-to-right, then right-to-left, alternating until one number remains. Return it.

**Examples:** `n = 9 -> 6`; `n = 1 -> 1`.

**Constraints:** `1 <= n <= 10^9`.

**Signature:**
```python
def lastRemaining(self, n: int) -> int:
```

**Intuition:** Each round halves the count. Left-to-right rounds advance `head`; right-to-left rounds advance `head` only when the remaining count is odd.

**Brute force:** Build a list and repeatedly erase every second item. It is impossible for `n = 10^9`.

**Key observation:** The gap doubles after every pass, while the count halves.

**Raw code:**
```python
class Solution:
    def lastRemaining(self, n):
        def eliminate(head, remaining, step, left_to_right):
            if remaining == 1:
                return head
            if left_to_right:
                head += step
            elif remaining % 2 == 1:
                head += step
            return eliminate(head, remaining // 2, step * 2, not left_to_right)

        return eliminate(1, n, 1, True)
```

**Commented code:** The odd right-to-left case is the only one that removes the old rightmost first and therefore advances `head`.

**Complexity:** `O(log n)` time and recursion-stack space.

**Cheat sheet:** Halve count; double step; advance head for left passes or odd right passes.

**Interview trigger:** Huge alternating elimination interval.

**Common mistakes:** Forgetting the odd right-pass case or failing to double `step`.

### 394. Decode String

**Pattern:** Recursive nested-bracket parser

**State maintained:** `index` points to the next character, and one recursive call decodes exactly one bracket level.

**Problem statement:** Given `k[encoded_string]`, repeat the bracketed substring exactly `k` times and return the decoded string.

**Examples:** `3[a]2[bc] -> aaabcbc`; `3[a2[c]] -> accaccacc`; `2[abc]3[cd]ef -> abcabccdcdcdef`.

**Constraints:** Input length at most 30; all integers are in `[1,300]`; output length at most `10^5`.

**Signature:**
```python
def decodeString(self, s: str) -> str:
```

**Intuition:** Parse one level recursively: letters append directly, and a number followed by `[...]` repeats the recursively decoded segment.

**Brute force:** Search and replace inner bracket expressions repeatedly. It is less efficient and difficult to handle deep nesting.

**Key observation:** `]` is the natural base case boundary for each recursive call.

**Raw code:**
```python
class Solution:
    def decodeString(self, s):
        index = 0

        def decode():
            nonlocal index
            result = []
            while index < len(s) and s[index] != "]":
                if s[index].isalpha():
                    result.append(s[index])
                    index += 1
                else:
                    repeat = 0
                    while s[index].isdigit():
                        repeat = repeat * 10 + int(s[index])
                        index += 1
                    index += 1
                    inner = decode()
                    index += 1
                    result.append(inner * repeat)
            return "".join(result)

        return decode()
```

**Commented code:** The inner call stops before `]`; the caller skips that closing bracket and repeats the complete segment.

**Complexity:** `O(n + decoded_length)` time and `O(n)` recursion-stack space.

**Cheat sheet:** Parse number -> skip `[ -> decode to `] -> repeat`.

**Interview trigger:** Nested `k[...]` expressions.

**Common mistakes:** Skipping characters incorrectly, parsing only one-digit multipliers, or losing nested strings.

### 439. Ternary Expression Parser

**Pattern:** Recursive ternary parsing

**State maintained:** `parse(start)` returns the value of the ternary expression beginning at `start`.

**Problem statement:** Given a valid ternary expression containing digits `0-9`, `T`, `F`, `?`, and `:`, return its result.

**Examples:** `T?2:3 -> "2"`; `F?1:T?4:5 -> "4"`; `T?T?F:5:3 -> "F"`.

**Constraints:** `1 <= expression.length <= 10^4`.

**Signature:**
```python
def parseTernary(self, expression: str) -> str:
```

**Intuition:** The first character decides whether to parse the true branch or false branch. The first colon at the current nesting depth separates the two branches.

**Brute force:** Repeatedly replace nested ternary substrings. It repeatedly scans the same text.

**Key observation:** `?` increases nesting and `:` decreases it; the current-level colon is where depth is zero.

**Raw code:**
```python
class Solution:
    def parseTernary(self, expression):
        def parse(start):
            if start + 1 >= len(expression) or expression[start + 1] != "?":
                return expression[start]

            depth = 0
            colon = start + 2
            for i in range(start + 2, len(expression)):
                if expression[i] == "?":
                    depth += 1
                elif expression[i] == ":":
                    if depth == 0:
                        colon = i
                        break
                    depth -= 1

            if expression[start] == "T":
                return parse(start + 2)
            return parse(colon + 1)

        return parse(0)
```

**Commented code:** The colon scan ignores nested `:` values and then the condition chooses exactly one branch.

**Complexity:** `O(n)` amortized with a cursor-based parser; recursive ternary parsing can be O(n) with a matching-colon preprocessing pass.

**Cheat sheet:** Find the current-level colon, return true branch for `T`, false branch for `F`.

**Interview trigger:** Nested `? :` expression.

**Common mistakes:** Splitting at the first colon or ignoring nested ternary depth.

### 486. Predict the Winner

**Pattern:** Memoized interval game recursion

**State maintained:** `(left,right)` is the remaining interval; `difference()` is the current player's maximum score advantage.

**Problem statement:** Player 1 and Player 2 alternately take either endpoint of `nums`, adding it to their score. Player 1 starts and both play optimally. Return whether Player 1 can finish with a score greater than or equal to Player 2's.

**Examples:** `[1,5,2] -> false`; `[1,5,233,7] -> true`.

**Constraints:** `1 <= nums.length <= 20`; `0 <= nums[i] <= 10^7`.

**Signature:**
```python
def predictTheWinner(self, nums: List[int]) -> bool:
```

**Intuition:** Represent the game by the current player's advantage. Taking an endpoint adds it, then the opponent's optimal advantage is subtracted.

**Brute force:** Explore both endpoint choices recursively for both scores without caching. The same intervals are recomputed repeatedly.

**Key observation:** `max(nums[left] - dfs(left+1,right), nums[right] - dfs(left,right-1))` preserves optimal play with one signed value.

**Raw code:**
```python
from functools import lru_cache

class Solution:
    def predictTheWinner(self, nums):
        @lru_cache(None)
        def difference(left, right):
            if left == right:
                return nums[left]
            return max(
                nums[left] - difference(left + 1, right),
                nums[right] - difference(left, right - 1),
            )

        return difference(0, len(nums) - 1) >= 0
```

**Commented code:** Subtracting `difference` of the remaining interval reverses whose advantage is being measured, modeling the opponent's optimal move.

**Complexity:** `O(n^2)` time and state space.

**Cheat sheet:** Current player's difference = `take - opponent_difference`.

**Interview trigger:** Optimal two-player endpoint game.

**Common mistakes:** Maximizing only Player 1's score or forgetting to negate the opponent's interval advantage.

### 544. Output Contest Matches

**Pattern:** Recursive tournament pairing

**State maintained:** `matches` contains bracket strings for the current round.

**Problem statement:** Pair team `1` with `n`, `2` with `n-1`, and continue through every round. Unknown winners are preserved as nested bracket strings.

**Examples:** `n = 4 -> "((1,4),(2,3))"`; `n = 8 -> "(((1,8),(4,5)),((2,7),(3,6)))"`.

**Constraints:** `n` is a power of two and at least 2.

**Signature:**
```python
def findContestMatch(self, n: int) -> str:
```

**Intuition:** Create the first-round outer pairs, then recursively pair the first result with the last result in each next round.

**Brute force:** Repeatedly rebuild an array of strings iteratively. The only major extra cost is the nested string text.

**Key observation:** Pairing is outward from the current round's match array, not adjacent original teams.

**Raw code:**
```python
class Solution:
    def findContestMatch(self, n):
        def combine(matches):
            if len(matches) == 1:
                return matches[0]
            next_round = []
            for left in range(len(matches) // 2):
                right = len(matches) - 1 - left
                next_round.append("(" + matches[left] + "," + matches[right] + ")")
            return combine(next_round)

        matches = [f"({team},{n + 1 - team})"
                   for team in range(1, n // 2 + 1)]
        return combine(matches)
```

**Commented code:** First-round matches use opposite ends. Each later round combines outward pairs so the recursive bracket structure matches tournament rounds.

**Complexity:** `O(n log n)` for string-building work and `O(n)` to retain current-round strings.

**Cheat sheet:** First round = outer pairs; later rounds = pair first/last strings.

**Interview trigger:** Bracketed tournament from powers of two.

**Common mistakes:** Pairing adjacent matches directly or forgetting reverse mirror order.

---

## 12. Solved Easy backlog solutions

The following solutions cover only the Easy backlog items removed from the remaining list above.

### 21. Merge Two Sorted Lists

**Pattern:** Linked-list structural recursion

**State maintained:** At each call, `list1` and `list2` are the heads of two still-mergeable sorted suffixes. The return value is the head of their merged suffix.

**Statement:** You are given the heads of two sorted linked lists `list1` and `list2`. Merge the two lists into one sorted list. The merged list must contain all original nodes, with their links rearranged into non-decreasing order. Return the head of the merged linked list.

**Signature:**
```python
def mergeTwoLists(self, list1: ListNode | None, list2: ListNode | None) -> ListNode | None
```

**Intuition:** Merge only the smaller head now, then recursively merge the remaining suffix. Brute force would copy all nodes into an array and sort it, costing extra space and ignoring the already-sorted structure.

**Key observation:** The selected node's `next` must point to the recursive merge of that node's suffix and the other complete list.

**Raw code:**
```python
class Solution:
    def mergeTwoLists(self, list1, list2):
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

**Commented code:**
```python
class Solution:
    def mergeTwoLists(self, list1, list2):
        # Empty suffixes need no merge.
        if not list1:
            return list2
        if not list2:
            return list1

        if list1.val <= list2.val:
            # Keep list1's smaller head and merge the remaining suffix.
            list1.next = self.mergeTwoLists(list1.next, list2)
            return list1
        list2.next = self.mergeTwoLists(list1, list2.next)
        return list2
```

**Complexity:** O(n + m) time and O(n + m) recursion-stack space.

**Cheat sheet:** Pick the smaller head, recurse on the suffix, and attach the returned head.

**Interview trigger:** Two sorted linked lists are to be merged recursively.

**Common mistakes:** Returning a list rather than a node, losing the selected node's tail, or not handling one empty list.

### 203. Remove Linked List Elements

**Pattern:** Linked-list structural recursion

**State maintained:** Each call returns a list containing every node from its suffix whose value is not `val`.

**Statement:** Given the head of a linked list and an integer `val`, remove all nodes where `Node.val == val`, and return the new head.

**Signature:**
```python
def removeElements(self, head: ListNode | None, val: int) -> ListNode | None
```

**Intuition:** Recurse through the next nodes first, then decide whether the current node survives. A brute-force repeated search with node removal is unnecessary because each node is visited once.

**Key observation:** The recursive return from `head.next` is already the correctly filtered suffix.

**Raw code:**
```python
class Solution:
    def removeElements(self, head, val):
        if not head:
            return None
        head.next = self.removeElements(head.next, val)
        return head.next if head.val == val else head
```

**Commented code:**
```python
class Solution:
    def removeElements(self, head, val):
        if not head:
            return None
        # Filter the suffix before deciding whether this node survives.
        head.next = self.removeElements(head.next, val)
        return head.next if head.val == val else head
```

**Complexity:** O(n) time and O(n) recursion-stack space.

**Cheat sheet:** Return `None` for a removed head; otherwise retain the node and connect its filtered suffix.

**Interview trigger:** Delete matching linked-list nodes recursively.

**Common mistakes:** Forgetting to update `head.next` and incorrectly filtering nodes in place.

### 206. Reverse Linked List

**Pattern:** Linked-list structural recursion

**State maintained:** Each call reverses its suffix and returns the new head, which is the original final node.

**Statement:** Given the head of a singly linked list, reverse the list and return the reversed list.

**Signature:**
```python
def reverseList(self, head: ListNode | None) -> ListNode | None
```

**Intuition:** Let recursion reverse the tail; `head` will become the tail of the final list. A brute-force array copy would use extra space and not demonstrate pointer recursion.

**Key observation:** After reversing `head.next`, that node's `next` pointer becomes `head`; set `head.next = None`.

**Raw code:**
```python
class Solution:
    def reverseList(self, head):
        if not head or not head.next:
            return head
        new_head = self.reverseList(head.next)
        head.next.next = head
        head.next = None
        return new_head
```

**Commented code:**
```python
class Solution:
    def reverseList(self, head):
        if not head or not head.next:
            return head

        # The final node in the suffix becomes the head of the reversed suffix.
        new_head = self.reverseList(head.next)
        head.next.next = head
        head.next = None
        return new_head
```

**Complexity:** O(n) time and O(n) recursion-stack space.

**Cheat sheet:** Reverse the tail, turn the old tail link around, and detach the original head.

**Interview trigger:** Linked list reversal requested with a recursive approach.

**Common mistakes:** Losing the original tail's link or omitting `head.next = None`, creating a cycle.

### 234. Palindrome Linked List

**Pattern:** Linked-list recursion with a moving left pointer

**State maintained:** The outward recursion tracks the right half, while `front` advances through the left half; the return value reports whether all compared pairs are equal.

**Statement:** Given the head of a singly linked list, return `true` if it is a palindrome or `false` otherwise.

**Signature:**
```python
def isPalindrome(self, head: ListNode | None) -> bool
```

**Intuition:** Recursion reaches the tail before returning, which naturally provides a right-to-left pointer. Compare it with a left pointer maintained outside recursion. The simple array-copy approach is valid but uses O(n) extra space.

**Key observation:** A false comparison can be propagated outward while the left pointer still advances once per return level.

**Raw code:**
```python
class Solution:
    def isPalindrome(self, head):
        front = [head]

        def compare(node):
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

**Commented code:**
```python
class Solution:
    def isPalindrome(self, head):
        # A mutable reference advances left-to-right as recursion unwinds.
        front = [head]

        def compare(node):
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

**Complexity:** O(n) time and O(n) recursion-stack space.

**Cheat sheet:** Compare the unwinding right side against a mutable left pointer.

**Interview trigger:** Palindrome validation on a linked list.

**Common mistakes:** Comparing by value in the wrong direction or forgetting to propagate mismatches.

### 326. Power of Three

**Pattern:** Mathematical recursion

**State maintained:** `n` is a positive or negative candidate that is repeatedly divided by three.

**Statement:** Given an integer `n`, return `true` if it is a power of three. An integer is a power of three if `n == 3^x`.

**Signature:**
```python
def isPowerOfThree(self, n: int) -> bool
```

**Intuition:** Only positive powers belong, and each forward power is the previous power multiplied by three. The direct loop approach repeatedly divides; recursion expresses the same reduction.

**Key observation:** The exact base case is `n == 1`; `n <= 0` and non-integral division immediately invalidate the number.

**Raw code:**
```python
class Solution:
    def isPowerOfThree(self, n):
        if n == 1:
            return True
        if n <= 0 or n % 3:
            return False
        return self.isPowerOfThree(n // 3)
```

**Commented code:**
```python
class Solution:
    def isPowerOfThree(self, n):
        if n == 1:
            return True
        # Zero, negatives, and values not divisible by three cannot shrink to 1.
        if n <= 0 or n % 3:
            return False
        return self.isPowerOfThree(n // 3)
```

**Complexity:** O(log n) time and O(log n) recursion-stack space.

**Cheat sheet:** Repeat division by three until the result is exactly one.

**Interview trigger:** Powers of three or repeated division by a constant.

**Common mistakes:** Accepting zero or negative integers and using floating-point division.

### 342. Power of Four

**Pattern:** Mathematical recursion

**State maintained:** `n` is repeatedly divided by four until it reaches the base case or becomes invalid.

**Statement:** Given an integer `n`, return `true` if it is a power of four. An integer is a power of four if `n == 4^x`.

**Signature:**
```python
def isPowerOfFour(self, n: int) -> bool
```

**Intuition:** Every power of four is positive and can be divided exactly by four repeatedly to reach one. Brute-force exponent generation is slower and unnecessary.

**Key observation:** If division reaches one, the original number has only factors of four.

**Raw code:**
```python
class Solution:
    def isPowerOfFour(self, n):
        if n == 1:
            return True
        if n <= 0 or n % 4:
            return False
        return self.isPowerOfFour(n // 4)
```

**Commented code:**
```python
class Solution:
    def isPowerOfFour(self, n):
        if n == 1:
            return True
        # Division must remain positive and exact at every step.
        if n <= 0 or n % 4:
            return False
        return self.isPowerOfFour(n // 4)
```

**Complexity:** O(log n) time and O(log n) recursion-stack space.

**Cheat sheet:** Divide by four until one; reject negatives or nonzero remainders.

**Interview trigger:** Powers of four or repeated factors.

**Common mistakes:** Confusing powers of four with all powers of two and accepting `n == 0`.

### 2094. Finding 3-Digit Even Numbers

**Pattern:** Backtracking over digit positions

**State maintained:** `used` tracks whether each array position is available; `path` contains the current prefix. The set `answer` stores unique formed values.

**Statement:** Given an integer array `digits` containing duplicates, find all unique integers formed by concatenating three elements in arbitrary order, with no leading zero and an even value. Return the sorted unique integers.

**Signature:**
```python
def findEvenNumbers(self, digits: list[int]) -> list[int]
```

**Intuition:** Enumerate permutations of three positions and add only valid prefixes. Brute force by permutations from `itertools.permutations` is easy but recursive backtracking directly records duplicate positions correctly.

**Key observation:** Restricting the first digit to `1..9`, and the last digit to even values, prunes invalid prefixes before deeper choices.

**Raw code:**
```python
class Solution:
    def findEvenNumbers(self, digits):
        answer = set()
        used = [False] * len(digits)

        def build(prefix, length):
            if length == 3:
                answer.add(prefix)
                return
            for index, digit in enumerate(digits):
                if used[index]:
                    continue
                if length == 0 and digit == 0:
                    continue
                if length == 2 and digit % 2:
                    continue
                used[index] = True
                build(prefix * 10 + digit, length + 1)
                used[index] = False

        build(0, 0)
        return sorted(answer)
```

**Commented code:**
```python
class Solution:
    def findEvenNumbers(self, digits):
        answer = set()
        used = [False] * len(digits)

        def build(prefix, length):
            if length == 3:
                answer.add(prefix)
                return
            for index, digit in enumerate(digits):
                if used[index]:
                    continue
                # Enforce no leading zero and an even final digit.
                if length == 0 and digit == 0:
                    continue
                if length == 2 and digit % 2:
                    continue
                used[index] = True
                build(prefix * 10 + digit, length + 1)
                used[index] = False

        build(0, 0)
        return sorted(answer)
```

**Complexity:** O(n^3) time worst case and O(n) recursion/used-state space.

**Cheat sheet:** Use each position once, prune leading zeros and odd units, set for uniqueness, sort.

**Interview trigger:** Generate unique 3-digit arrangements under position constraints.

**Common mistakes:** Reusing array positions, allowing leading zero, and forgetting to sort.

### 3304. Find the K-th Character in String Game I

**Pattern:** Recursive divide-by-two / binary popcount

**State maintained:** The character shift is the number of generated rounds whose expansion positions cover `k - 1`.

**Statement:** Alice starts with `word = "a"`. For every operation, change each character to its next English-alphabet character and append the generated string to the original word. The operation is performed until `word` has at least `k` characters. Return the `k`th character.

**Signature:**
```python
def kthCharacter(self, k: int) -> str
```

**Intuition:** Each operation doubles the current string and increments every character in the appended copy. When the original index is in the appended half, the character inherits the corresponding first-half shift plus one. A direct string simulation is exponential in length, so use the binary structure.

**Key observation:** The shift equals the number of set bits in `k - 1`, because moving to the appended half adds exactly one and is repeatable.

**Raw code:**
```python
class Solution:
    def kthCharacter(self, k):
        shift = 0
        k -= 1
        while k:
            shift += k & 1
            k >>= 1
        return chr(ord('a') + shift % 26)
```

**Commented code:**
```python
class Solution:
    def kthCharacter(self, k):
        index = k - 1
        shift = 0
        while index:
            # Set bits record appended halves, each contributing one increment.
            shift += index & 1
            index >>= 1
        return chr(ord('a') + (shift % 26))
```

**Complexity:** O(log k) time and O(1) extra space.

**Cheat sheet:** Answer character is `'a' + popcount(k - 1) modulo 26`.

**Interview trigger:** String expansion with appended incremented copies.

**Common mistakes:** Counting `k` instead of `k - 1` and forgetting alphabet wraparound.

### 3483. Unique 3-Digit Even Numbers

**Pattern:** Backtracking with frequency control

**State maintained:** `count` tracks distinct values; `used` tracks copies consumed in the current number; `prefix` is the current three-digit candidate.

**Statement:** Given `digits`, determine the number of distinct three-digit even numbers that can be formed using at most one copy of each element and no leading zero.

**Signature:**
```python
def totalNumbers(self, digits: List[int]) -> int
```

**Intuition:** Enumerate valid permutations of positions, while a set removes duplicates introduced by repeated digit values. Brute force over all 1000 numbers plus frequency checks is also possible but backtracking follows the natural three-position structure.

**Key observation:** A set of final values and a per-position `used` array ensure duplicate copies are usable without generating duplicate answers.

**Raw code:**
```python
class Solution:
    def totalNumbers(self, digits):
        answer = set()
        used = [False] * len(digits)

        def build(prefix, length):
            if length == 3:
                answer.add(prefix)
                return
            for index, digit in enumerate(digits):
                if used[index]:
                    continue
                if length == 0 and digit == 0:
                    continue
                if length == 2 and digit % 2:
                    continue
                used[index] = True
                build(prefix * 10 + digit, length + 1)
                used[index] = False

        build(0, 0)
        return len(answer)
```

**Commented code:**
```python
class Solution:
    def totalNumbers(self, digits):
        answer = set()
        used = [False] * len(digits)

        def build(prefix, length):
            if length == 3:
                answer.add(prefix)
                return
            for index, digit in enumerate(digits):
                if used[index]:
                    continue
                # The hundreds place cannot be zero and the units place must be even.
                if length == 0 and digit == 0:
                    continue
                if length == 2 and digit % 2:
                    continue
                used[index] = True
                build(prefix * 10 + digit, length + 1)
                used[index] = False

        build(0, 0)
        return len(answer)
```

**Complexity:** O(n^3) time worst case and O(n) recursion/used-state space.

**Cheat sheet:** Backtrack each copy once, prune invalid leading/units positions, and count the set.

**Interview trigger:** Count unique valid 3-digit arrangements with duplicate digits.

**Common mistakes:** Treating duplicate array values as duplicate positions, allowing leading zero, or returning a sorted list instead of a count.

---

## 13. Solved remaining Medium backlog solutions

### 776. Split BST

**Pattern:** BST structural recursion

**State maintained:** `root` is the remaining BST whose values must be partitioned around `target`.

**Problem statement:** Given the root of a BST and an integer `target`, split the tree into two trees. The first tree contains every node with value at most `target`; the second tree contains every node with value greater than `target`. Return `[small, large]`, each as the root of its corresponding new tree. The original relative structure of the nodes must remain unchanged.

**Example:** `root = [4,2,6,1,3,5,7], target = 2` -> `[[2,1],[4,3,6,5,7]]`

**Constraints:** The number of nodes is in `[1, 50]`; `1 <= Node.val <= 1000`; values are distinct.

**Signature:**
```python
def splitBST(self, root: Optional[TreeNode], target: int) -> List[Optional[TreeNode]]:
```

**Intuition:** If the root goes to the small side, its entire left subtree is already small, but the right subtree must be split again.

**Brute force:** Build a new list of nodes by traversal and sort/categorize them. This loses the BST structure or requires an expensive reconstruction.

**Key observation:** One recursive split can repair the crossing edge: split `root.right` when the root is small, and split `root.left` when the root is large.

**Raw code:**
```python
class Solution:
    def splitBST(self, root, target):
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

**Commented code:** `root.val <= target` keeps the whole root and left subtree on the small side, while only the right subtree may cross the threshold.

**Complexity:** `O(h)` time and `O(h)` recursion-stack space.

**Cheat sheet:** Root <= target -> split right; root > target -> split left.

**Interview trigger:** Rewire one BST edge while partitioning by a threshold.

**Common mistakes:** Detaching the wrong child or failing to preserve the original node structure.

### 894. All Possible Full Binary Trees

**Pattern:** Recursive divide-and-conquer with memoization

**State maintained:** `build(n)` stores every distinct full binary tree with exactly `n` nodes.

**Problem statement:** Given an integer `n`, return a list of all possible full binary trees with `n` nodes. Every node's value is `0`. You may return any order.

**Examples:** `n = 7` returns five representative shape lists; `n = 3` returns `[[0,0,0]]`.

**Constraints:** `1 <= n <= 20`.

**Signature:**
```python
def allPossibleFBT(self, n: int) -> List[Optional[TreeNode]]:
```

**Intuition:** A full binary tree has one root and two non-empty subtrees. Split the remaining `n - 1` nodes into odd-sized left/right pairs.

**Brute force:** Enumerate every unlabeled binary shape and filter for full trees. It repeats the same subproblems for many parent shapes.

**Key observation:** Full binary trees can only have odd numbers of nodes, and every possible split is `left + right = n - 1`.

**Raw code:**
```python
from functools import lru_cache

class Solution:
    def allPossibleFBT(self, n):
        @lru_cache(None)
        def build(nodes):
            if nodes == 1:
                return [TreeNode(0)]
            if nodes % 2 == 0:
                return []

            answer = []
            for left_count in range(1, nodes, 2):
                right_count = nodes - 1 - left_count
                for left in build(left_count):
                    for right in build(right_count):
                        answer.append(TreeNode(0, left, right))
            return answer

        return build(n)
```

**Commented code:** Sharing memoized roots is acceptable because nodes are treated by shape and only their values are changed independently by the caller.

**Complexity:** Output-size-dominated; each distinct tree shape is explored once per node count.

**Cheat sheet:** Odd `n`; choose odd left count; root with every left/right combination.

**Interview trigger:** Generate all full binary tree shapes.

**Common mistakes:** Trying even node counts or using the same node objects across result trees.

### 1265. Print Immutable Linked List in Reverse

**Pattern:** Linked-list recursion

**State maintained:** `head` is the remaining immutable suffix; printing occurs on the way back from the recursive call.

**Problem statement:** Given the head of an immutable linked list, print all values in reverse order. You may not access the node list directly or change the nodes. The interface provides `printValue()` and `getNext()`.

**Example:** `head = [1,2,3,4]` prints `4 3 2 1`.

**Constraints:** The list contains at least one node; total nodes fit the platform limits.

**Signature:**
```python
def printLinkedListInReverse(self, head: 'ImmutableListNode') -> None:
```

**Intuition:** Recursively reach the tail, then print each node after the recursive call returns.

**Brute force:** Traverse to the tail repeatedly or copy values into an array. The array workaround avoids recursion but uses extra space.

**Key observation:** Post-order recursive printing reverses traversal order without mutating the immutable list.

**Raw code:**
```python
class Solution:
    def printLinkedListInReverse(self, head):
        if not head:
            return
        self.printLinkedListInReverse(head.getNext())
        head.printValue()
```

**Commented code:** `getNext()` advances toward the tail, and `printValue()` executes only during unwinding.

**Complexity:** `O(n)` time and `O(n)` recursion-stack space.

**Cheat sheet:** Recurse on `getNext()`, print on return.

**Interview trigger:** Immutable linked list or reverse printing without list storage.

**Common mistakes:** Printing before recursion or assuming direct `next`/`val` fields.

### 1545. Find Kth Bit in Nth Binary String

**Pattern:** Recursive mirror-and-invert

**State maintained:** `k` is a zero/one-indexed position in the current string, and `n` identifies the string length.

**Problem statement:** `S1 = "0"` and `Si = S(i-1) + "1" + reverse(invert(S(i-1)))`. Return the `k`th bit of `Sn`. `k` is 1-indexed.

**Examples:** `n = 3, k = 1 -> "0"`; `n = 4, k = 11 -> "1"`.

**Constraints:** `1 <= n <= 20`; `1 <= k <= 2^n - 1`.

**Signature:**
```python
def findKthBit(self, n: int, k: int) -> str:
```

**Intuition:** The middle position is always `1`. Its position splits the string into a prefix and a mirrored inverted suffix.

**Brute force:** Construct `S(n)` fully, then index `k`. It uses `O(2^n)` space.

**Key observation:** In the mirrored right half, a position `k` corresponds to `length - k + 1` in the previous string and flips its bit.

**Raw code:**
```python
class Solution:
    def findKthBit(self, n, k):
        if n == 1:
            return "0"

        length = (1 << n) - 1
        middle = (length // 2) + 1
        if k == middle:
            return "1"
        if k < middle:
            return self.findKthBit(n - 1, k)

        mirrored = length - k + 1
        bit = self.findKthBit(n - 1, mirrored)
        return "1" if bit == "0" else "0"
```

**Commented code:** Right-half positions first map across the mirror and then invert the recursive bit.

**Complexity:** `O(n)` time and `O(n)` recursion-stack space.

**Cheat sheet:** At middle return `1`; in prefix recurse unchanged; in suffix mirror and invert.

**Interview trigger:** Kth character in a self-similar string.

**Common mistakes:** Using 0-based midpoint incorrectly or forgetting to invert the suffix.

### 1823. Find the Winner of the Circular Game

**Pattern:** Josephus recursion

**State maintained:** The winner of the remaining `count` circle is returned as a 0-based index.

**Problem statement:** In a circle numbered `1..n`, start counting from `1` and remove every `k`th friend clockwise, wrapping as needed. Repeat until one friend remains and return that friend's number.

**Examples:** `n = 5, k = 2 -> 3`; `n = 6, k = 5 -> 1`.

**Constraints:** `1 <= k <= n <= 500`.

**Signature:**
```python
def findTheWinner(self, n: int, k: int) -> int:
```

**Intuition:** Solve Josephus for `n - 1`, then shift the winner by `k` positions relative to the new circle.

**Brute force:** Simulate an array and delete an index modulo the current length. It is `O(nk)`.

**Key observation:** `winner(n) = (winner(n-1) + k) % n`, with `winner(1) = 0`.

**Raw code:**
```python
class Solution:
    def findTheWinner(self, n, k):
        def josephus(count):
            if count == 1:
                return 0
            return (josephus(count - 1) + k) % count

        return josephus(n) + 1
```

**Commented code:** All values stay 0-based inside recursion, and `+1` converts the surviving index back to a friend number.

**Complexity:** `O(n)` time and `O(n)` recursion-stack space.

**Cheat sheet:** 1-based friend = Josephus 0-based answer + 1.

**Interview trigger:** Elimination every kth person.

**Common mistakes:** Using `k-1` instead of `k` or forgetting the final 1-based conversion.

### 1922. Count Good Numbers

**Pattern:** Modular binary exponentiation

**State maintained:** `even_count` covers even positions and `prime_count` covers odd positions.

**Problem statement:** A digit string is good if even indices contain one of `0,2,4,6,8` and odd indices contain one of `2,3,5,7`. Return the number of good strings of length `n`, modulo `10^9+7`.

**Examples:** `n = 1 -> 5`; `n = 4 -> 400`; `n = 50 -> 564908303`.

**Constraints:** `1 <= n <= 10^15`.

**Signature:**
```python
def countGoodNumbers(self, n: int) -> int:
```

**Intuition:** There are 5 choices per even position and 4 choices per odd position.

**Brute force:** Enumerate `10^n` strings or sum all combinations. Both are impossible for large `n`.

**Key observation:** The answer is `5^ceil(n/2) * 4^floor(n/2) mod MOD`.

**Raw code:**
```python
class Solution:
    def countGoodNumbers(self, n):
        MOD = 1_000_000_007

        def mod_pow(base, exponent):
            result = 1
            base %= MOD
            while exponent:
                if exponent & 1:
                    result = result * base % MOD
                base = base * base % MOD
                exponent >>= 1
            return result

        even_positions = (n + 1) // 2
        odd_positions = n // 2
        return mod_pow(5, even_positions) * mod_pow(4, odd_positions) % MOD
```

**Commented code:** Binary exponentiation halves `exponent` and squares the base, giving logarithmic time.

**Complexity:** `O(log n)` time and `O(1)` auxiliary space.

**Cheat sheet:** `5^(ceil(n/2)) * 4^(floor(n/2))`.

**Interview trigger:** Alternating choice counts plus a massive length.

**Common mistakes:** Reversing even/odd counts or calculating powers with exponentiation by multiplication.

### 1969. Minimum Non-Zero Product of the Array Elements

**Pattern:** Modular exponentiation with complementary pairs

**State maintained:** `maximum = 2^p - 1` and every paired complementary integer is transformed toward `1` and `maximum - 1`.

**Problem statement:** Start with `[1,2,...,2^p-1]`. Any number of bit swaps may be performed between corresponding bit positions of two elements. Find the minimum possible product modulo `10^9+7`.

**Examples:** `p = 1 -> 1`; `p = 2 -> 6`; `p = 3 -> 1512`.

**Constraints:** `1 <= p <= 60`.

**Signature:**
```python
def minNonZeroProduct(self, p: int) -> int:
```

**Intuition:** The largest element can pair with every complementary small element. The minimum is achieved by retaining one `2^p-1` and replacing each of the remaining `2^(p-1)`? complementary pairs.

**Brute force:** Enumerate permutations or pairings of `2^p-1` values. It is exponential.

**Key observation:** There are `2^(p-1)-1` pairs among `1..2^p-2`; each pair can become `(1, 2^p-2)`, while the maximum remains `2^p-1`.

**Raw code:**
```python
class Solution:
    def minNonZeroProduct(self, p):
        MOD = 1_000_000_007

        def mod_pow(base, exponent):
            result = 1
            base %= MOD
            while exponent:
                if exponent & 1:
                    result = result * base % MOD
                base = base * base % MOD
                exponent >>= 1
            return result

        maximum = (1 << p) - 1
        pair_value = maximum - 1
        pair_count = (1 << (p - 1)) - 1
        return maximum % MOD * mod_pow(pair_value % MOD, pair_count) % MOD
```

**Commented code:** The maximum is kept once; every other complementary pair contributes `2^p-2`.

**Complexity:** `O(p)` time because exponentiation is logarithmic in `2^(p-1)`, effectively `O(p)`.

**Cheat sheet:** Answer = `(2^p-1) * (2^p-2)^((2^(p-1))-1) mod M`.

**Interview trigger:** Massive p with bit-swapping and modulo.

**Common mistakes:** Including the maximum in the repeated pair power or using the wrong pair count.

### 2487. Remove Nodes From Linked List

**Pattern:** Linked-list recursion / suffix maximum

**State maintained:** A recursive call returns the remaining suffix after removing nodes smaller than a value to their right.

**Problem statement:** Remove every node that has a node with a greater value anywhere to its right.

**Examples:** `[5,2,13,3,8] -> [13,8]`; `[1,1,1,1] -> [1,1,1,1]`.

**Constraints:** List length `[1,10^5]`; `1 <= Node.val <= 10^5`.

**Signature:**
```python
def removeNodes(self, head: Optional[ListNode]) -> Optional[ListNode]:
```

**Intuition:** Recursively clean the suffix first, then decide whether the current node can stay ahead of the cleaned suffix.

**Brute force:** Scan right-to-left with a stack or array. It is iterative and linear.

**Key observation:** The cleaned suffix head has the greatest value in the suffix, so one comparison decides removal.

**Raw code:**
```python
class Solution:
    def removeNodes(self, head):
        if not head:
            return None
        head.next = self.removeNodes(head.next)
        if head.next and head.val < head.next.val:
            return head.next
        return head
```

**Commented code:** If a cleaned suffix head is greater, the current node is removed and the suffix becomes the answer.

**Complexity:** `O(n)` time and `O(n)` recursion-stack space.

**Cheat sheet:** Clean tail recursively, compare head to tail head, return tail head if smaller.

**Interview trigger:** Remove nodes with a larger right-side node.

**Common mistakes:** Removing values by local adjacent comparison or forgetting to relink `head.next`.

### 2550. Count Collisions of Monkeys on a Polygon

**Pattern:** Total-minus-no-collision counting

**State maintained:** Every monkey independently chooses clockwise or counterclockwise.

**Problem statement:** `n` monkeys start at the vertices of a regular polygon and each simultaneously moves to a neighboring vertex. Count movements for which at least one collision happens, modulo `10^9+7`.

**Examples:** `n = 3 -> 6`; `n = 4 -> 14`.

**Constraints:** `3 <= n <= 10^9`.

**Signature:**
```python
def monkeyMove(self, n: int) -> int:
```

**Intuition:** There are `2^n` total movements. The only collision-free movements are for every monkey to move clockwise or every monkey to move counterclockwise.

**Brute force:** Enumerate `2^n` movement arrays. Impossible for large `n`.

**Key observation:** Subtract 2 from `2^n` modulo the result.

**Raw code:**
```python
class Solution:
    def monkeyMove(self, n):
        MOD = 1_000_000_007

        def mod_pow(base, exponent):
            result = 1
            while exponent:
                if exponent & 1:
                    result = result * base % MOD
                base = base * base % MOD
                exponent >>= 1
            return result

        return (mod_pow(2, n) - 2) % MOD
```

**Commented code:** Counting the complement avoids enumerating collision configurations.

**Complexity:** `O(log n)` time and `O(1)` auxiliary space.

**Cheat sheet:** Answer = `2^n - 2 mod M`.

**Interview trigger:** Count collision-free complement for polygon monkeys.

**Common mistakes:** Omitting modulo normalization or counting mixed-direction movements as collision-free.

### 3565. Sequential Grid Path Cover

**Pattern:** Sequential coordinate search

**State maintained:** `grid` contains `0` obstacles and sequential labels `1..k`; a search cursor follows one label at a time.

**Problem statement:** You are given an `m x n` grid containing `0` for unoccupied cells and the sequential labels `1..k` placed in some cells, and an integer `k`. Return a valid path of coordinates covering the cells labeled `1,2,...,k` in order, or `[]` if no such path exists. From one coordinate, movement to the next label is allowed only through a side-adjacent path.

**Examples:** `grid = [[0,0,0],[0,1,2]], k = 2` has a valid sequential path; `grid = [[1,0,4],[3,0,2]], k = 4` has no side-adjacent sequential route.

**Constraints:** The grid dimensions and `k` follow the platform limits; labels are unique.

**Signature:**
```python
def findPath(self, grid: List[List[int]], k: int) -> List[List[int]]:
```

**Intuition:** Find each segment independently with BFS, starting at the cell for the current label and ending at the next label.

**Brute force:** Explore every label permutation and every grid route. BFS segments avoid the factorial label ordering.

**Key observation:** Labels fix the route order, so an obstacle-aware shortest segment can be composed for each consecutive pair.

**Raw code:**
```python
from collections import deque

class Solution:
    def findPath(self, grid, k):
        m, n = len(grid), len(grid[0])
        positions = {}
        for r in range(m):
            for c in range(n):
                if grid[r][c] != 0:
                    positions[grid[r][c]] = (r, c)

        if any(label not in positions for label in range(1, k + 1)):
            return []

        def shortest(start, end):
            queue = deque([(start, [start])])
            seen = {start}
            while queue:
                (r, c), path = queue.popleft()
                if (r, c) == end:
                    return path
                for dr, dc in ((1,0), (-1,0), (0,1), (0,-1)):
                    nr, nc = r + dr, c + dc
                    if 0 <= nr < m and 0 <= nc < n and (nr,nc) not in seen and grid[nr][nc] != -1:
                        seen.add((nr,nc))
                        queue.append(((nr,nc), path + [(nr,nc)]))
            return None

        answer = []
        for label in range(1, k + 1):
            if label == 1:
                segment = [positions[label]]
            else:
                segment = shortest(positions[label - 1], positions[label])
                if segment is None:
                    return []
                segment = segment[1:]
            answer.extend(segment)
        return [[r, c] for r, c in answer]
```

**Commented code:** BFS prevents revisiting a cell, and appending a segment from `2..k` avoids duplicating the starting coordinate.

**Complexity:** `O(k*m*n)` in the simple BFS implementation and `O(m*n)` auxiliary space per segment.

**Cheat sheet:** Locate `1..k`; BFS each consecutive pair; return `[]` on the first unreachable pair.

**Interview trigger:** Sequential labels in a grid.

**Common mistakes:** Using label values as coordinates or returning a coordinate list in 1-based form when the judge expects 0-based.

### 3566. Partition Array into Two Equal Product Subsets

**Pattern:** Backtracking subset-product search

**State maintained:** `index` is the next element and `product1/product2` are the products of the two growing subsets.

**Problem statement:** Given distinct positive integers `nums` and a positive `target`, determine whether `nums` can be partitioned into two non-empty disjoint subsets whose products are both exactly `target`.

**Examples:** `[3,1,6,8,4], target = 24 -> true`; `[2,5,3,7], target = 15 -> false`.

**Constraints:** `3 <= nums.length <= 12`; `1 <= target <= 10^15`; `1 <= nums[i] <= 100`; elements are distinct.

**Signature:**
```python
def checkEqualPartitions(self, nums: List[int], target: int) -> bool:
```

**Intuition:** Assign each element to the first subset, the second subset, or neither. Success requires that both subset products have reached `target`.

**Brute force:** Enumerate `3^n` assignments, including an unused bucket. Divisibility pruning sharply reduces it.

**Key observation:** Every element used in a valid partition must divide `target`; prune factors that are neither 1 nor cannot multiply exactly.

**Raw code:**
```python
class Solution:
    def checkEqualPartitions(self, nums, target):
        from functools import lru_cache

        @lru_cache(None)
        def search(index, product1, product2):
            if product1 == target and product2 == target:
                return index == len(nums)
            if index == len(nums):
                return False

            value = nums[index]
            if product1 * value <= target:
                if search(index + 1, product1 * value, product2):
                    return True
            if product2 * value <= target:
                if search(index + 1, product1, product2 * value):
                    return True
            return False

        if target == 1:
            # With distinct positive elements, one cannot form two non-empty subsets of product 1.
            return False
        if any(value > target for value in nums):
            return False
        return search(0, 1, 1)
```

**Commented code:** `search` grows exactly two subset products and stops as soon as a product would exceed `target`.

**Complexity:** `O(n * target_states)` in the worst case, bounded by the 12-element search and only `target`-compatible products.

**Cheat sheet:** Assign each element to subset 1 or subset 2; both products must equal `target`.

**Interview trigger:** Partition small array into two equal products.

**Common mistakes:** Allowing elements to belong to neither subset or forgetting that both subsets must be non-empty.
