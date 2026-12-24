# [77. Combinations](https://leetcode.com/problems/combinations/)

**Difficulty:** Medium  |  **Pattern:** Backtracking / choose k values

## Problem statement

Return every way to choose `k` distinct values from `1` through `n`. Each combination must be in increasing order, and the result must not contain duplicate combinations.

## Examples

1. `n = 4`, `k = 2` → `[[1, 2], [1, 3], [1, 4], [2, 3], [2, 4], [3, 4]]`.
2. `n = 1`, `k = 1` → `[[1]]`.

## Python 3 signature

```python
class Solution:
    def combine(self, n: int, k: int) -> List[List[int]]:
```

## Interview-grade solution

```python
class Solution:
    def combine(self, n: int, k: int) -> list[list[int]]:
        result = []

        def backtrack(start: int, path: list[int]) -> None:
            if len(path) == k:
                result.append(path[:])
                return
            for value in range(start, n + 1):
                path.append(value)
                backtrack(value + 1, path)
                path.pop()

        backtrack(1, [])
        return result
```

## Dry run 1

Input: `n = 3`, `k = 2`

| `start` | `path` | `result` | Action |
|---:|---|---|---|
| 1 | `[]` | `[]` | Initialize; call `backtrack(1, [])` |
| 2 | `[1]` | `[]` | Choose `1`; recurse with next start `2` |
| 3 | `[1, 2]` | `[[1, 2]]` | Reached length 2; append a copy and return |
| 2 | `[1]` | `[[1, 2]]` | Pop `2`; choose `3` in this call |
| 4 | `[1, 3]` | `[[1, 2], [1, 3]]` | Reached length 2; append a copy and return |
| 1 | `[]` | `[[1, 2], [1, 3]]` | Pop `3`, then pop `1`; root call next chooses `2` |
| 3 | `[2]` | `[[1, 2], [1, 3]]` | Choose `2`; recurse with next start `3` |
| 4 | `[2, 3]` | `[[1, 2], [1, 3], [2, 3]]` | Reached length 2; append a copy |
| 1 | `[]` | `[[1, 2], [1, 3], [2, 3]]` | Pop both choices; root call has no more candidates |

Result: `[[1, 2], [1, 3], [2, 3]]`

## Dry run 2

Input: `n = 4`, `k = 1`

| `start` | `path` | `result` | Action |
|---:|---|---|---|
| 1 | `[]` | `[]` | Initialize and start at value `1` |
| 2 | `[1]` | `[[1]]` | Choose `1`; complete this combination |
| 1 | `[]` | `[[1]]` | Return to root and pop `1`; next choose `2` |
| 3 | `[2]` | `[[1], [2]]` | Choose `2`; complete this combination |
| 1 | `[]` | `[[1], [2]]` | Return to root and pop `2`; next choose `3` |
| 4 | `[3]` | `[[1], [2], [3]]` | Choose `3`; complete this combination |
| 1 | `[]` | `[[1], [2], [3]]` | Return to root and pop `3`; next choose `4` |
| 5 | `[4]` | `[[1], [2], [3], [4]]` | Choose `4`; complete this combination |

Result: `[[1], [2], [3], [4]]`

## Dry run 3

Input: `n = 2`, `k = 2`

| `start` | `path` | `result` | Action |
|---:|---|---|---|
| 1 | `[]` | `[]` | Initialize and start at value `1` |
| 2 | `[1]` | `[]` | Choose `1`; recurse with next start `2` |
| 3 | `[1, 2]` | `[[1, 2]]` | Path reached length 2; append a copy |
| 1 | `[]` | `[[1, 2]]` | Return to root, pop both choices, and finish |

Result: `[[1, 2]]`

## Time and space complexity

- **Time:** `O(k * C(n, k))` to generate and copy all combinations.
- **Space:** `O(k)` auxiliary space for the current path and recursion stack, excluding the output.

## Intuition

Build one combination incrementally. At each level, choose a value at least `start`, then recurse from the next value so a number cannot be reused and every combination is generated in increasing order. When the path reaches length `k`, append a copy because backtracking will later mutate the working path.

## Fully commented solution

```python
class Solution:
    def combine(self, n: int, k: int) -> list[list[int]]:
        # Store completed combinations; each one is copied before the working path changes.
        result = []

        def backtrack(start: int, path: list[int]) -> None:
            # `path` is the chosen prefix; `start` prevents reusing or reordering values.
            if len(path) == k:
                # Save a snapshot because later backtracking will mutate `path`.
                result.append(path[:])
                return
            for value in range(start, n + 1):
                path.append(value)
                backtrack(value + 1, path)
                # Undo this choice so the next candidate starts from the same prefix.
                path.pop()

        # Begin at 1 because combinations are chosen from the range 1 through n.
        backtrack(1, [])
        return result
```
