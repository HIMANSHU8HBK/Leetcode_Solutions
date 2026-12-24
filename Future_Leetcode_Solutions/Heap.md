# [215. Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/)

**Difficulty:** Medium  |  **Pattern:** Min-heap of fixed size

## Problem statement

Return the kth largest value in an unsorted integer array. The kth largest is based on sorted order, so duplicate values count as separate positions.

## Examples

1. `nums = [3, 2, 1, 5, 6, 4]`, `k = 2` → `5`.
2. `nums = [7, 10, 4, 3]`, `k = 2` → `7`.

## Python 3 signature

```python
class Solution:
    def findKthLargest(self, nums: List[int], k: int) -> int:
```

## Interview-grade solution

```python
import heapq

class Solution:
    def findKthLargest(self, nums: list[int], k: int) -> int:
        heap = []
        for value in nums:
            heapq.heappush(heap, value)
            if len(heap) > k:
                heapq.heappop(heap)
        return heap[0]
```

## Dry run 1

Input: `nums = [3, 2, 1, 5, 6, 4]`, `k = 2`

| `value` | `heap` after size check | Removed value | Action |
|---:|---|---:|---|
| - | `[]` | - | Initialize an empty min-heap |
| 3 | `[3]` | - | Push `3`; keep it because size is at most 2 |
| 2 | `[2, 3]` | - | Push `2`; heap now contains the two largest seen values |
| 1 | `[2, 3]` | 1 | Push `1`, then remove the smallest because size became 3 |
| 5 | `[3, 5]` | 2 | Push `5`, then remove `2` |
| 6 | `[5, 6]` | 3 | Push `6`, then remove `3` |
| 4 | `[5, 6]` | 4 | Push `4`, then remove `4` |
| Return | `[5, 6]` | - | Heap root is the 2nd largest value: `5` |

Result: `5`

## Dry run 2

Input: `nums = [7, 10, 4, 3]`, `k = 2`

| `value` | `heap` after size check | Removed value | Action |
|---:|---|---:|---|
| - | `[]` | - | Initialize an empty min-heap |
| 7 | `[7]` | - | Push `7` |
| 10 | `[7, 10]` | - | Keep the two largest seen values |
| 4 | `[7, 10]` | 4 | Push and remove the smallest |
| 3 | `[7, 10]` | 3 | Push and remove the smallest |
| Return | `[7, 10]` | - | Heap root is the 2nd largest value: `7` |

Result: `7`

## Dry run 3

Input: `nums = [1]`, `k = 1`

| `value` | `heap` after size check | Removed value | Action |
|---:|---|---:|---|
| - | `[]` | - | Initialize an empty min-heap |
| 1 | `[1]` | - | Push `1`; heap size is exactly `k` |
| Return | `[1]` | - | The root is the only and kth largest value |

Result: `1`

## Time and space complexity

- **Time:** `O(n log k)`; each value is pushed once and may trigger one pop from a heap of size at most `k`.
- **Space:** `O(k)` for the retained heap.

## Intuition

Keep a min-heap containing only the largest `k` values seen so far. Whenever it grows beyond `k`, remove its smallest value; this discards a value that cannot be among the final top `k`. After scanning the array, the smallest value in this heap is the kth largest overall. Sorting all values would take `O(n log n)` time.

## Fully commented solution

```python
import heapq

class Solution:
    def findKthLargest(self, nums: list[int], k: int) -> int:
        # Keep only the largest k values seen; the smallest retained value is the answer.
        heap = []
        for value in nums:
            heapq.heappush(heap, value)
            if len(heap) > k:
                heapq.heappop(heap)
        return heap[0]
```
