# [102. Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/)

**Difficulty:** Medium  |  **Pattern:** Breadth-first search / level order

## Problem statement

Return the values of a binary tree grouped by depth, from the root level downward. Values within each level must be listed from left to right.

## Examples

1. `root = [3, 9, 20, null, null, 15, 7]` → `[[3], [9, 20], [15, 7]]`.
2. `root = [1]` → `[[1]]`.

## Python 3 signature

```python
class Solution:
    def levelOrder(self, root: Optional[TreeNode]) -> List[List[int]]:
```

## Interview-grade solution

```python
from collections import deque

class Solution:
    def levelOrder(self, root: TreeNode | None) -> list[list[int]]:
        if not root:
            return []

        result = []
        queue = deque([root])
        while queue:
            level = []
            for _ in range(len(queue)):
                node = queue.popleft()
                level.append(node.val)
                if node.left:
                    queue.append(node.left)
                if node.right:
                    queue.append(node.right)
            result.append(level)

        return result
```

## Dry run 1

Input: `root = [3, 9, 20, null, null, 15, 7]`

| Level processed | Queue before level | Values collected | Queue after level | `result` |
|---:|---|---|---|---|
| - | `[3]` | - | `[3]` | Initialize queue with root and `result = []` |
| 0 | `[3]` | `[3]` | `[9, 20]` | Pop root; enqueue its children |
| 1 | `[9, 20]` | `[9, 20]` | `[15, 7]` | Process exactly the two nodes present at level start |
| 2 | `[15, 7]` | `[15, 7]` | `[]` | Process the final level; both are leaves |

Result: `[[3], [9, 20], [15, 7]]`

## Dry run 2

Input: `root = [1]`

| Level processed | Queue before level | Values collected | Queue after level | `result` |
|---:|---|---|---|---|
| - | `[1]` | - | `[1]` | Initialize queue with root |
| 0 | `[1]` | `[1]` | `[]` | Pop the only node; it has no children |

Result: `[[1]]`

## Dry run 3

Input: `root = []`

| `root` | Queue | `result` | Action |
|---|---|---|---|
| `None` | - | - | Empty-tree guard returns `[]` before queue creation |

Result: `[]`

## Time and space complexity

- **Time:** `O(n)`; each node is enqueued and removed once.
- **Space:** `O(n)` for the output and, at most, the queue holding one tree level.

## Intuition

BFS visits nodes in increasing depth. Capture the queue length before processing a level and pop exactly that many nodes; children appended during that loop belong to the next level. This boundary keeps level groups separate while preserving left-to-right order.

## Fully commented solution

```python
from collections import deque

class Solution:
    def levelOrder(self, root: TreeNode | None) -> list[list[int]]:
        if not root:
            return []

        # Store completed levels in traversal order.
        result = []
        # The queue holds nodes waiting to be processed, starting with the root.
        queue = deque([root])
        while queue:
            # Capture this level's width before its children are appended.
            level = []
            for _ in range(len(queue)):
                node = queue.popleft()
                level.append(node.val)
                if node.left:
                    queue.append(node.left)
                if node.right:
                    queue.append(node.right)
            result.append(level)

        return result
```
