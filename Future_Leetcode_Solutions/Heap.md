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

# [347. Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)

**Difficulty:** Medium  |  **Pattern:** Bounded min-heap / top-k frequency

## Problem statement

Given an integer array and an integer `k`, return the `k` most frequent elements. The answer may be returned in any order.

## Examples

1. `nums = [1, 1, 1, 2, 2, 3]`, `k = 2` → `[1, 2]` (either order).
2. `nums = [1]`, `k = 1` → `[1]`.

## Python 3 signature

```python
class Solution:
    def topKFrequent(self, nums: List[int], k: int) -> List[int]:
```

## Interview-grade solution

```python
import heapq
from collections import Counter


class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        frequencies = Counter(nums)
        heap = []

        for value, frequency in frequencies.items():
            heapq.heappush(heap, (frequency, value))
            if len(heap) > k:
                heapq.heappop(heap)

        return [value for frequency, value in heap]
```

## Dry run 1

Input: `nums = [1, 1, 1, 2, 2, 3]`, `k = 2`

| Value and frequency | Heap after size check | Action |
|---|---|---|
| `(1, 3)` | `[(3, 1)]` | Keep first distinct value |
| `(2, 2)` | `[(2, 2), (3, 1)]` | Keep both current top-frequency candidates |
| `(3, 1)` | `[(2, 2), (3, 1)]` | Push then remove the lowest frequency `(1, 3)` |

Result: `[1, 2]` (the heap's output order is not guaranteed)

## Dry run 2

Input: `nums = [1]`, `k = 1`

| Value and frequency | Heap after size check | Action |
|---|---|---|
| `(1, 1)` | `[(1, 1)]` | The only distinct value is among the top one |

Result: `[1]`

## Dry run 3

Input: `nums = [4, 4, 5, 5, 6]`, `k = 2`

| Value and frequency | Heap after size check | Action |
|---|---|---|
| `(4, 2)` | `[(2, 4)]` | Keep value 4 |
| `(5, 2)` | `[(2, 4), (2, 5)]` | Keep value 5; both frequencies tie |
| `(6, 1)` | `[(2, 4), (2, 5)]` | Remove the lower frequency value 6 |

Result: `[4, 5]`

## Time and space complexity

- **Time:** `O(n + u log k)` on average, where `u` is the number of distinct values; counting takes `O(n)`.
- **Space:** `O(u + k)` for the frequency map and bounded heap.

## Intuition

Count each value, then keep a min-heap of at most `k` `(frequency, value)` pairs. If a new pair makes the heap too large, the smallest frequency is discarded. After processing every distinct value, only the top `k` frequencies remain. Equal-frequency choices are valid because the problem permits any order and any tied top-k selection.

## Fully commented solution

```python
import heapq
from collections import Counter


class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        # Count once so heap work is performed per distinct value, not per input item.
        frequencies = Counter(nums)
        heap = []

        for value, frequency in frequencies.items():
            heapq.heappush(heap, (frequency, value))
            if len(heap) > k:
                # The root is the weakest retained frequency and cannot make the top k.
                heapq.heappop(heap)

        return [value for frequency, value in heap]
```

# [692. Top K Frequent Words](https://leetcode.com/problems/top-k-frequent-words/)

**Difficulty:** Medium  |  **Pattern:** Heap selection / frequency and lexical priority

## Problem statement

Given a list of words, return the `k` most frequent words. Sort by descending frequency; when frequencies tie, sort words in lexicographical order.

## Examples

1. `words = ["i","love","leetcode","i","love","coding"]`, `k = 2` → `["i","love"]`.
2. `words = ["the","day","is","sunny","the","the","the","sunny","is","is"]`, `k = 4` → `["the","is","sunny","day"]`.

## Python 3 signature

```python
class Solution:
    def topKFrequent(self, words: List[str], k: int) -> List[str]:
```

## Interview-grade solution

```python
import heapq
from collections import Counter


class Solution:
    def topKFrequent(self, words: list[str], k: int) -> list[str]:
        frequencies = Counter(words)
        return heapq.nsmallest(
            k,
            frequencies,
            key=lambda word: (-frequencies[word], word)
        )
```

## Dry run 1

Input: `words = ["i", "love", "leetcode", "i", "love", "coding"]`, `k = 2`

| Word | Frequency | Priority key `(-frequency, word)` |
|---|---:|---|
| `"i"` | 2 | `(-2, "i")` |
| `"love"` | 2 | `(-2, "love")` |
| `"leetcode"` | 1 | `(-1, "leetcode")` |
| `"coding"` | 1 | `(-1, "coding")` |

The two smallest priority keys are `(-2, "i")` and `(-2, "love")`.

Result: `["i", "love"]`

## Dry run 2

Input: `words = ["the", "day", "is", "sunny", "the", "the", "the", "sunny", "is", "is"]`, `k = 4`

| Word | Frequency | Priority key |
|---|---:|---|
| `"the"` | 4 | `(-4, "the")` |
| `"is"` | 3 | `(-3, "is")` |
| `"sunny"` | 2 | `(-2, "sunny")` |
| `"day"` | 1 | `(-1, "day")` |

Result: `["the", "is", "sunny", "day"]`

## Dry run 3

Input: `words = ["a", "b", "a", "b", "c"]`, `k = 2`

| Word | Frequency | Priority key |
|---|---:|---|
| `"a"` | 2 | `(-2, "a")` |
| `"b"` | 2 | `(-2, "b")` |
| `"c"` | 1 | `(-1, "c")` |

Equal frequencies are resolved lexicographically, so `"a"` comes before `"b"`.

Result: `["a", "b"]`

## Time and space complexity

- **Time:** `O(u log k)` for the bounded heap selection, after `O(n)` frequency counting; `u` is the number of unique words.
- **Space:** `O(u + k)` for the frequency map and selection heap.

## Intuition

The required ordering is descending frequency, then ascending word. The key `(-frequency, word)` turns that into ascending tuple order, allowing `heapq.nsmallest` to select and return exactly the first `k` words in the required order.

## Fully commented solution

```python
import heapq
from collections import Counter


class Solution:
    def topKFrequent(self, words: list[str], k: int) -> list[str]:
        frequencies = Counter(words)

        # Negating frequency sorts larger counts first; the word breaks ties alphabetically.
        return heapq.nsmallest(
            k,
            frequencies,
            key=lambda word: (-frequencies[word], word)
        )
```

# [703. Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/)

**Difficulty:** Easy  |  **Pattern:** Streaming top-k / bounded min-heap

## Problem statement

Design a class that receives a stream of integers and returns the kth largest value after each new value is added.

## Examples

1. With `k = 3`, initial values `[4, 5, 8, 2]`, and additions `[3, 5, 10, 9, 4]`, return values are `[4, 5, 5, 8, 8]`.
2. With `k = 1`, initial values `[]`, and additions `[-3, -2, -4]`, return values are `[-3, -2, -2]`.

## Python 3 signature

```python
class KthLargest:
    def __init__(self, k: int, nums: List[int]):

    def add(self, val: int) -> int:
```

## Interview-grade solution

```python
import heapq


class KthLargest:
    def __init__(self, k: int, nums: list[int]):
        self.k = k
        self.heap = []
        for value in nums:
            self.add(value)

    def add(self, val: int) -> int:
        heapq.heappush(self.heap, val)
        if len(self.heap) > self.k:
            heapq.heappop(self.heap)
        return self.heap[0]
```

## Dry run 1

Initialize with `k = 3`, `nums = [4, 5, 8, 2]`, then add `[3, 5, 10, 9, 4]`. Heap contents are shown sorted for readability.

| Value added | Heap after size check | Returned kth largest |
|---:|---|---:|
| Initialize | `[4, 5, 8]` | - |
| 3 | `[4, 5, 8]` | 4 |
| 5 | `[5, 5, 8]` | 5 |
| 10 | `[5, 8, 10]` | 5 |
| 9 | `[8, 9, 10]` | 8 |
| 4 | `[8, 9, 10]` | 8 |

Result: `[4, 5, 5, 8, 8]`

## Dry run 2

Initialize with `k = 1`, `nums = []`, then add `[-3, -2, -4]`.

| Value added | Heap after size check | Returned largest |
|---:|---|---:|
| -3 | `[-3]` | -3 |
| -2 | `[-2]` | -2 |
| -4 | `[-2]` | -2 |

Result: `[-3, -2, -2]`

## Dry run 3

Initialize with `k = 2`, `nums = [5, 5, 8]`, then add `5`.

| Phase | Heap after size check | Action |
|---|---|---|
| Initialize | `[5, 8]` | Keep only the two largest values |
| Add 5 | `[5, 8]` | Duplicate 5 counts as a separate stream value |

Result: `5`

## Time and space complexity

- **Time:** `O(log k)` per `add`; initialization is `O(n log k)` for `n` initial values.
- **Space:** `O(k)` for the retained values.

## Intuition

Keep the largest `k` values seen so far in a min-heap. If a new value makes the heap larger than `k`, pop its minimum; it cannot be among the current top `k`. The root is then the smallest of those largest `k` values, which is exactly the kth largest.

## Fully commented solution

```python
import heapq


class KthLargest:
    def __init__(self, k: int, nums: list[int]):
        self.k = k
        # Reuse add so initial and streaming values follow the same size-k invariant.
        self.heap = []
        for value in nums:
            self.add(value)

    def add(self, val: int) -> int:
        heapq.heappush(self.heap, val)
        if len(self.heap) > self.k:
            # Discard the smallest value so the heap remains the largest k seen so far.
            heapq.heappop(self.heap)
        return self.heap[0]
```

# [973. K Closest Points to Origin](https://leetcode.com/problems/k-closest-points-to-origin/)

**Difficulty:** Medium  |  **Pattern:** Bounded max-heap / k nearest values

## Problem statement

Given points on a 2D plane, return the `k` points closest to the origin. The answer may be returned in any order.

## Examples

1. `points = [[1,3],[-2,2],[5,8],[0,1]]`, `k = 2` → `[[0,1],[-2,2]]` (either order).
2. `points = [[3,3],[5,-1],[-2,4]]`, `k = 2` → `[[3,3],[-2,4]]` (either order).

## Python 3 signature

```python
class Solution:
    def kClosest(self, points: List[List[int]], k: int) -> List[List[int]]:
```

## Interview-grade solution

```python
import heapq


class Solution:
    def kClosest(self, points: list[list[int]], k: int) -> list[list[int]]:
        heap = []

        for x, y in points:
            distance_squared = x * x + y * y
            heapq.heappush(heap, (-distance_squared, x, y))
            if len(heap) > k:
                heapq.heappop(heap)

        return [[x, y] for distance, x, y in heap]
```

## Dry run 1

Input: `points = [[1,3],[-2,2],[5,8],[0,1]]`, `k = 2`

| Point | Squared distance | Heap after size check |
|---|---:|---|
| `[1, 3]` | 10 | `[(-10, 1, 3)]` |
| `[-2, 2]` | 8 | `[(-10, 1, 3), (-8, -2, 2)]` |
| `[5, 8]` | 89 | `[(-10, 1, 3), (-8, -2, 2)]`; remove farthest `[5, 8]` |
| `[0, 1]` | 1 | `[(-8, -2, 2), (-1, 0, 1)]`; remove farthest `[1, 3]` |

Result: `[[-2, 2], [0, 1]]` (either order)

## Dry run 2

Input: `points = [[3,3],[5,-1],[-2,4]]`, `k = 2`

| Point | Squared distance | Heap after size check |
|---|---:|---|
| `[3, 3]` | 18 | `[(-18, 3, 3)]` |
| `[5, -1]` | 26 | `[(-26, 5, -1), (-18, 3, 3)]` |
| `[-2, 4]` | 20 | `[(-20, -2, 4), (-18, 3, 3)]`; remove farthest `[5, -1]` |

Result: `[[-2, 4], [3, 3]]` (either order)

## Dry run 3

Input: `points = [[-1,0],[1,0],[0,2]]`, `k = 2`

| Point | Squared distance | Heap after size check |
|---|---:|---|
| `[-1, 0]` | 1 | `[(-1, -1, 0)]` |
| `[1, 0]` | 1 | `[(-1, -1, 0), (-1, 1, 0)]` |
| `[0, 2]` | 4 | The farthest point is removed; both distance-1 points remain |

Result: `[[-1, 0], [1, 0]]`

## Time and space complexity

- **Time:** `O(n log k)` for `n` points.
- **Space:** `O(k)` for the heap.

## Intuition

Squared Euclidean distance preserves the same ordering as actual distance and avoids square roots. Store negative squared distances in Python's min-heap to make the root the farthest retained point. Keeping only `k` points means that whenever a closer candidate arrives, the farthest of the current candidates is removed.

## Fully commented solution

```python
import heapq


class Solution:
    def kClosest(self, points: list[list[int]], k: int) -> list[list[int]]:
        # Negated distances turn Python's min-heap into a max-heap of retained points.
        heap = []

        for x, y in points:
            distance_squared = x * x + y * y
            heapq.heappush(heap, (-distance_squared, x, y))
            if len(heap) > k:
                # The root is the farthest point among the current k + 1 candidates.
                heapq.heappop(heap)

        return [[x, y] for distance, x, y in heap]
```

# [1046. Last Stone Weight](https://leetcode.com/problems/last-stone-weight/)

**Difficulty:** Easy  |  **Pattern:** Max-heap / repeated largest-pair selection

## Problem statement

Repeatedly take the two heaviest stones and smash them together. If their weights differ, put the difference back; if they are equal, both disappear. Return the final stone's weight, or `0` if no stones remain.

## Examples

1. `stones = [2,7,4,1,8,1]` → `1`.
2. `stones = [1]` → `1`.
3. `stones = [2,2]` → `0`.

## Python 3 signature

```python
class Solution:
    def lastStoneWeight(self, stones: List[int]) -> int:
```

## Interview-grade solution

```python
import heapq


class Solution:
    def lastStoneWeight(self, stones: list[int]) -> int:
        heap = [-stone for stone in stones]
        heapq.heapify(heap)

        while len(heap) > 1:
            heaviest = -heapq.heappop(heap)
            second_heaviest = -heapq.heappop(heap)
            if heaviest != second_heaviest:
                heapq.heappush(heap, -(heaviest - second_heaviest))

        return -heap[0] if heap else 0
```

## Dry run 1

Input: `stones = [2, 7, 4, 1, 8, 1]`

| Smash | Two heaviest | Heap after smash (weights shown descending) |
|---:|---|---|
| 1 | 8 and 7 → 1 | `[4, 2, 1, 1, 1]` |
| 2 | 4 and 2 → 2 | `[2, 1, 1, 1]` |
| 3 | 2 and 1 → 1 | `[1, 1, 1]` |
| 4 | 1 and 1 → 0 | `[1]` |

Result: `1`

## Dry run 2

Input: `stones = [1]`

| Phase | Heap (weights shown descending) | Action |
|---|---|---|
| Initialize | `[1]` | Only one stone remains; no smash is needed |

Result: `1`

## Dry run 3

Input: `stones = [2, 2]`

| Smash | Two heaviest | Heap after smash |
|---:|---|---|
| 1 | 2 and 2 → 0 | `[]` |

Result: `0`

## Time and space complexity

- **Time:** `O(n log n)` in the worst case; each smash performs heap operations.
- **Space:** `O(n)` for the heap.

## Intuition

Every turn requires the two current maximum weights, so use a max-heap. Python provides a min-heap, which can represent a max-heap by storing negative weights. Smash the two roots, push their positive difference back as a negative value when nonzero, and continue until at most one stone remains.

## Fully commented solution

```python
import heapq


class Solution:
    def lastStoneWeight(self, stones: list[int]) -> int:
        # Negative weights make the smallest heap entry represent the heaviest stone.
        heap = [-stone for stone in stones]
        heapq.heapify(heap)

        while len(heap) > 1:
            heaviest = -heapq.heappop(heap)
            second_heaviest = -heapq.heappop(heap)
            if heaviest != second_heaviest:
                # The heavier stone survives with only the difference in weight.
                heapq.heappush(heap, -(heaviest - second_heaviest))

        return -heap[0] if heap else 0
```

# [378. Kth Smallest Element in a Sorted Matrix](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/)

**Difficulty:** Medium  |  **Pattern:** Min-heap / k-way merge

## Problem statement

Given a matrix whose rows and columns are sorted in ascending order, return the kth smallest value.

## Examples

1. `matrix = [[1,5,9],[10,11,13],[12,13,15]]`, `k = 8` → `13`.
2. `matrix = [[-5]]`, `k = 1` → `-5`.

## Python 3 signature

```python
class Solution:
    def kthSmallest(self, matrix: List[List[int]], k: int) -> int:
```

## Interview-grade solution

```python
import heapq


class Solution:
    def kthSmallest(self, matrix: list[list[int]], k: int) -> int:
        rows = len(matrix)
        heap = []

        # A row can contribute at most one candidate at a time.
        for row in range(min(k, rows)):
            heapq.heappush(heap, (matrix[row][0], row, 0))

        value = 0
        for _ in range(k):
            value, row, column = heapq.heappop(heap)
            if column + 1 < len(matrix[row]):
                next_column = column + 1
                heapq.heappush(
                    heap,
                    (matrix[row][next_column], row, next_column)
                )

        return value
```

## Dry run 1

Input: `matrix = [[1,5,9],[10,11,13],[12,13,15]]`, `k = 8`

| Pop number | Value removed | Next value added from that row |
|---:|---:|---:|
| 1 | 1 | 5 |
| 2 | 5 | 9 |
| 3 | 9 | None |
| 4 | 10 | 11 |
| 5 | 11 | 13 |
| 6 | 12 | 13 |
| 7 | 13 | None |
| 8 | 13 | 15 |

Result: `13`

## Dry run 2

Input: `matrix = [[-5]]`, `k = 1`

| Pop number | Heap value | Action |
|---:|---:|---|
| 1 | -5 | It is the only matrix value |

Result: `-5`

## Dry run 3

Input: `matrix = [[1,3],[2,4]]`, `k = 3`

| Pop number | Value removed | Next value added |
|---:|---:|---:|
| 1 | 1 | 3 |
| 2 | 2 | 4 |
| 3 | 3 | None |

Result: `3`

## Time and space complexity

- **Time:** `O(k log min(k, rows))` for the `k` extractions and heap updates.
- **Space:** `O(min(k, rows))` for one active candidate per seeded row.

## Intuition

Each matrix row is a sorted list, so merge the rows by keeping their smallest unvisited values in a min-heap. Popping the root gives the next global smallest value; then only that value's row needs to contribute its next element. Seeding at most `k` rows is sufficient because the first elements of the first `k` rows are no greater than the first element of any later row.

## Fully commented solution

```python
import heapq


class Solution:
    def kthSmallest(self, matrix: list[list[int]], k: int) -> int:
        heap = []

        # The first k rows are enough: each has a first element no greater than later rows.
        for row in range(min(k, len(matrix))):
            heapq.heappush(heap, (matrix[row][0], row, 0))

        value = 0
        for _ in range(k):
            value, row, column = heapq.heappop(heap)
            if column + 1 < len(matrix[row]):
                next_column = column + 1
                heapq.heappush(
                    heap,
                    (matrix[row][next_column], row, next_column)
                )

        return value
```

# [23. Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/)

**Difficulty:** Hard  |  **Pattern:** Min-heap / k-way linked-list merge

## Problem statement

Merge `k` sorted linked lists into one sorted linked list and return its head.

## Examples

1. `lists = [[1,4,5],[1,3,4],[2,6]]` → `[1,1,2,3,4,4,5,6]`.
2. `lists = []` → `[]`.

## Python 3 signature

```python
class Solution:
    def mergeKLists(self, lists: List[Optional[ListNode]]) -> Optional[ListNode]:
```

## Interview-grade solution

```python
import heapq


class Solution:
    def mergeKLists(self, lists: list[Optional[ListNode]]) -> Optional[ListNode]:
        heap = []
        for list_index, node in enumerate(lists):
            if node:
                # The list index breaks equal-value ties without comparing ListNode objects.
                heapq.heappush(heap, (node.val, list_index, node))

        dummy = ListNode(0)
        tail = dummy

        while heap:
            value, list_index, node = heapq.heappop(heap)
            tail.next = node
            tail = node
            if node.next:
                heapq.heappush(heap, (node.next.val, list_index, node.next))

        return dummy.next
```

## Dry run 1

Input lists: `1 -> 4 -> 5`, `1 -> 3 -> 4`, `2 -> 6`

| Node appended | Heap candidates after adding its successor |
|---:|---|
| 1 (list 0) | 1 (list 1), 2 (list 2), 4 (list 0) |
| 1 (list 1) | 2 (list 2), 3 (list 1), 4 (list 0) |
| 2 (list 2) | 3 (list 1), 4 (list 0), 6 (list 2) |
| 3 (list 1) | 4 (list 0), 4 (list 1), 6 (list 2) |
| 4 (list 0) | 4 (list 1), 5 (list 0), 6 (list 2) |
| 4 (list 1) | 5 (list 0), 6 (list 2) |
| 5, then 6 | No candidates remain |

Result: `1 -> 1 -> 2 -> 3 -> 4 -> 4 -> 5 -> 6`

## Dry run 2

Input lists: `[]`

| Phase | Heap | Action |
|---|---|---|
| Initialize | `[]` | No non-empty lists to merge |

Result: `[]`

## Dry run 3

Input lists: `[]`, `[0]`, `[2]`

| Node appended | Heap after processing |
|---:|---|
| 0 | `[2]` |
| 2 | `[]` |

Result: `0 -> 2`

## Time and space complexity

- **Time:** `O(N log k)` for `N` total nodes across `k` lists.
- **Space:** `O(k)` for the heap; the existing list nodes are relinked.

## Intuition

At any moment, the next node in the merged order must be the smallest head among the lists that still have nodes. Keep one current node per non-empty list in a min-heap. After appending the minimum, insert only its successor, preserving the invariant that every list contributes its next unmerged candidate.

## Fully commented solution

```python
import heapq


class Solution:
    def mergeKLists(self, lists: list[Optional[ListNode]]) -> Optional[ListNode]:
        heap = []
        for list_index, node in enumerate(lists):
            if node:
                # Include a unique list index so equal values never compare node objects.
                heapq.heappush(heap, (node.val, list_index, node))

        dummy = ListNode(0)
        tail = dummy

        while heap:
            value, list_index, node = heapq.heappop(heap)
            tail.next = node
            tail = node
            if node.next:
                # Advance only the list whose current head was just merged.
                heapq.heappush(heap, (node.next.val, list_index, node.next))

        return dummy.next
```

# [373. Find K Pairs with Smallest Sums](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/)

**Difficulty:** Medium  |  **Pattern:** Min-heap / merge sorted pair-sum rows

## Problem statement

Given two sorted integer arrays, return the `k` pairs `(nums1[i], nums2[j])` with the smallest sums.

## Examples

1. `nums1 = [1,7,11]`, `nums2 = [2,4,6]`, `k = 3` → `[[1,2],[1,4],[1,6]]`.
2. `nums1 = [1,1,2]`, `nums2 = [1,2,3]`, `k = 2` → `[[1,1],[1,1]]`.

## Python 3 signature

```python
class Solution:
    def kSmallestPairs(self, nums1: List[int], nums2: List[int], k: int) -> List[List[int]]:
```

## Interview-grade solution

```python
import heapq


class Solution:
    def kSmallestPairs(
        self, nums1: list[int], nums2: list[int], k: int
    ) -> list[list[int]]:
        if not nums1 or not nums2 or k == 0:
            return []

        # Each i defines a sorted row of sums as j increases.
        heap = [
            (nums1[i] + nums2[0], i, 0)
            for i in range(min(k, len(nums1)))
        ]
        heapq.heapify(heap)
        result = []

        while heap and len(result) < k:
            total, i, j = heapq.heappop(heap)
            result.append([nums1[i], nums2[j]])
            if j + 1 < len(nums2):
                next_j = j + 1
                heapq.heappush(
                    heap,
                    (nums1[i] + nums2[next_j], i, next_j)
                )

        return result
```

## Dry run 1

Input: `nums1 = [1,7,11]`, `nums2 = [2,4,6]`, `k = 3`

| Pair removed | Sum | Pair added from the same row |
|---|---:|---|
| `[1, 2]` | 3 | `[1, 4]` |
| `[1, 4]` | 5 | `[1, 6]` |
| `[1, 6]` | 7 | `[7, 2]` |

Result: `[[1,2],[1,4],[1,6]]`

## Dry run 2

Input: `nums1 = [1,1,2]`, `nums2 = [1,2,3]`, `k = 2`

| Pair removed | Sum | Action |
|---|---:|---|
| `[1, 1]` from index 0 | 2 | Add the next pair from row 0 |
| `[1, 1]` from index 1 | 2 | Equal values at different indices are distinct pairs |

Result: `[[1,1],[1,1]]`

## Dry run 3

Input: `nums1 = []`, `nums2 = [1,2]`, `k = 3`

| Phase | Result | Action |
|---|---|---|
| Initialize | `[]` | An empty input means there are no pairs |

Result: `[]`

## Time and space complexity

- **Time:** `O(k log min(k, len(nums1)))` for up to `k` pair removals and heap updates.
- **Space:** `O(min(k, len(nums1)) + r)` including the heap and `r` returned pairs.

## Intuition

For each fixed `nums1[i]`, the sums increase as `nums2[j]` increases, forming a sorted row of candidate pairs. Seed the heap with the first pair from up to `k` rows. Each time a row's smallest remaining pair is removed, only its next pair can become the next candidate from that row.

## Fully commented solution

```python
import heapq


class Solution:
    def kSmallestPairs(
        self, nums1: list[int], nums2: list[int], k: int
    ) -> list[list[int]]:
        if not nums1 or not nums2 or k == 0:
            return []

        heap = [
            (nums1[i] + nums2[0], i, 0)
            for i in range(min(k, len(nums1)))
        ]
        heapq.heapify(heap)
        result = []

        while heap and len(result) < k:
            total, i, j = heapq.heappop(heap)
            result.append([nums1[i], nums2[j]])
            if j + 1 < len(nums2):
                next_j = j + 1
                # Advance just this sorted row; other rows remain represented in the heap.
                heapq.heappush(
                    heap,
                    (nums1[i] + nums2[next_j], i, next_j)
                )

        return result
```

# [632. Smallest Range Covering Elements from K Lists](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/)

**Difficulty:** Hard  |  **Pattern:** Min-heap / k-way range tracking

## Problem statement

Given `k` sorted integer lists, find the smallest range that includes at least one number from every list. If ranges tie in length, prefer the one with the smaller left endpoint.

## Examples

1. `nums = [[4,10,15,24,26],[0,9,12,20],[5,18,22,30]]` → `[20,24]`.
2. `nums = [[1,2,3],[1,2,3],[1,2,3]]` → `[1,1]`.

## Python 3 signature

```python
class Solution:
    def smallestRange(self, nums: List[List[int]]) -> List[int]:
```

## Interview-grade solution

```python
import heapq


class Solution:
    def smallestRange(self, nums: list[list[int]]) -> list[int]:
        heap = []
        current_max = float('-inf')

        for list_index, values in enumerate(nums):
            heapq.heappush(heap, (values[0], list_index, 0))
            current_max = max(current_max, values[0])

        best = [heap[0][0], current_max]
        while True:
            current_min, list_index, value_index = heapq.heappop(heap)
            if current_max - current_min < best[1] - best[0]:
                best = [current_min, current_max]

            next_index = value_index + 1
            if next_index == len(nums[list_index]):
                break

            next_value = nums[list_index][next_index]
            current_max = max(current_max, next_value)
            heapq.heappush(heap, (next_value, list_index, next_index))

        return best
```

## Dry run 1

Input: `nums = [[4,10,15,24,26],[0,9,12,20],[5,18,22,30]]`

| Current minimum | Current maximum | Candidate range | Action |
|---:|---:|---|---|
| 0 | 5 | `[0, 5]` | Initial range |
| 4 | 9 | `[4, 9]` | Width ties initial range; keep left endpoint 0 |
| 5 | 10 | `[5, 10]` | Same width; keep earlier left endpoint 0 |
| 9 | 18 | `[9, 18]` | Wider |
| 10 | 18 | `[10, 18]` | Wider |
| 12 | 18 | `[12, 18]` | Wider |
| 15 | 20 | `[15, 20]` | Width 5; keep earlier left endpoint 0 |
| 18 | 24 | `[18, 24]` | Wider |
| 20 | 24 | `[20, 24]` | New smallest width, 4 |

Result: `[20, 24]`

## Dry run 2

Input: `nums = [[1,2,3],[1,2,3],[1,2,3]]`

| Current minimum | Current maximum | Candidate range |
|---:|---:|---|
| 1 | 1 | `[1, 1]` |

Result: `[1, 1]`

## Dry run 3

Input: `nums = [[1,5,8],[4,12],[7,8,10]]`

| Current minimum | Current maximum | Candidate range |
|---:|---:|---|
| 1 | 7 | `[1, 7]` |
| 4 | 7 | `[4, 7]` |
| 5 | 12 | `[5, 12]` |
| 7 | 12 | `[7, 12]` |
| 8 | 12 | `[8, 12]` |

The list that supplied 8 is exhausted, so the scan ends with its best range.

Result: `[4, 7]`

## Time and space complexity

- **Time:** `O(N log k)` for `N` total values across the lists.
- **Space:** `O(k)` for the heap.

## Intuition

Keep one current value from each list in a min-heap. Together with the largest current value, the heap root forms the narrowest range covering the current candidates. To move the range forward, advance the list that currently supplies its minimum. Once that list ends, no later range can include a value from it using this advancing frontier.

## Fully commented solution

```python
import heapq


class Solution:
    def smallestRange(self, nums: list[list[int]]) -> list[int]:
        heap = []
        current_max = float('-inf')

        for list_index, values in enumerate(nums):
            heapq.heappush(heap, (values[0], list_index, 0))
            current_max = max(current_max, values[0])

        best = [heap[0][0], current_max]
        while True:
            current_min, list_index, value_index = heapq.heappop(heap)
            # Strict improvement preserves the earlier left endpoint when widths tie.
            if current_max - current_min < best[1] - best[0]:
                best = [current_min, current_max]

            next_index = value_index + 1
            if next_index == len(nums[list_index]):
                break

            next_value = nums[list_index][next_index]
            current_max = max(current_max, next_value)
            heapq.heappush(heap, (next_value, list_index, next_index))

        return best
```

# [295. Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/)

**Difficulty:** Hard  |  **Pattern:** Two heaps / streaming order statistics

## Problem statement

Design a data structure that supports adding integers and returning the median of all values seen so far.

## Examples

1. Add `1`, add `2` → median `1.5`; add `3` → median `2`.
2. Add `5`, add `15`, add `1`, add `3` → medians `[5, 10, 5, 4]`.

## Python 3 signature

```python
class MedianFinder:
    def __init__(self):

    def addNum(self, num: int) -> None:

    def findMedian(self) -> float:
```

## Interview-grade solution

```python
import heapq


class MedianFinder:
    def __init__(self):
        self.lower = []  # Max-heap, represented by negated values.
        self.upper = []  # Min-heap.

    def addNum(self, num: int) -> None:
        heapq.heappush(self.lower, -num)
        heapq.heappush(self.upper, -heapq.heappop(self.lower))

        if len(self.upper) > len(self.lower):
            heapq.heappush(self.lower, -heapq.heappop(self.upper))

    def findMedian(self) -> float:
        if len(self.lower) > len(self.upper):
            return float(-self.lower[0])
        return (-self.lower[0] + self.upper[0]) / 2
```

## Dry run 1

Add values `[5, 15, 1, 3]`.

| Added | Lower half (descending) | Upper half (ascending) | Median |
|---:|---|---|---:|
| 5 | `[5]` | `[]` | 5 |
| 15 | `[5]` | `[15]` | 10 |
| 1 | `[1, 5]` | `[15]` | 5 |
| 3 | `[1, 3]` | `[5, 15]` | 4 |

Resulting medians: `[5, 10, 5, 4]`

## Dry run 2

Add values `[1, 2, 3]`.

| Added | Lower half (descending) | Upper half (ascending) | Median |
|---:|---|---|---:|
| 1 | `[1]` | `[]` | 1 |
| 2 | `[1]` | `[2]` | 1.5 |
| 3 | `[2, 1]` | `[3]` | 2 |

Resulting medians: `[1, 1.5, 2]`

## Dry run 3

Add values `[-1, -1, -2]`.

| Added | Lower half (descending) | Upper half (ascending) | Median |
|---:|---|---|---:|
| -1 | `[-1]` | `[]` | -1 |
| -1 | `[-1]` | `[-1]` | -1 |
| -2 | `[-1, -2]` | `[-1]` | -1 |

Resulting medians: `[-1, -1, -1]`

## Time and space complexity

- **Time:** `O(log n)` per `addNum`; `O(1)` per `findMedian`.
- **Space:** `O(n)` for the two heaps.

## Intuition

Split values into a lower half and an upper half. A max-heap exposes the largest value in the lower half, and a min-heap exposes the smallest value in the upper half. Keep the lower heap the same size as the upper or larger by one; then the middle value(s) are always at the roots.

## Fully commented solution

```python
import heapq


class MedianFinder:
    def __init__(self):
        # Negated values make this min-heap expose the largest lower-half value.
        self.lower = []
        self.upper = []

    def addNum(self, num: int) -> None:
        heapq.heappush(self.lower, -num)
        # Move the lower root across so every upper value stays >= every lower value.
        heapq.heappush(self.upper, -heapq.heappop(self.lower))

        if len(self.upper) > len(self.lower):
            heapq.heappush(self.lower, -heapq.heappop(self.upper))

    def findMedian(self) -> float:
        if len(self.lower) > len(self.upper):
            return float(-self.lower[0])
        return (-self.lower[0] + self.upper[0]) / 2
```

# [502. IPO](https://leetcode.com/problems/ipo/)

**Difficulty:** Hard  |  **Pattern:** Greedy selection / max-heap of affordable projects

## Problem statement

Given initial capital, project profits, and the minimum capital required for each project, choose at most `k` projects to maximize final capital. A project can be selected only if it is affordable at the time.

## Examples

1. `k = 2`, `w = 0`, `profits = [1,2,3]`, `capital = [0,1,1]` → `4`.
2. `k = 3`, `w = 0`, `profits = [1,2,3]`, `capital = [0,1,2]` → `6`.

## Python 3 signature

```python
class Solution:
    def findMaximizedCapital(self, k: int, w: int, profits: List[int], capital: List[int]) -> int:
```

## Interview-grade solution

```python
import heapq


class Solution:
    def findMaximizedCapital(
        self, k: int, w: int, profits: list[int], capital: list[int]
    ) -> int:
        projects = sorted(zip(capital, profits))
        available = []
        index = 0

        for _ in range(k):
            while index < len(projects) and projects[index][0] <= w:
                heapq.heappush(available, -projects[index][1])
                index += 1

            if not available:
                break

            # Negative profits turn the min-heap into a max-heap.
            w -= heapq.heappop(available)

        return w
```

## Dry run 1

Input: `k = 2`, `w = 0`, `profits = [1,2,3]`, `capital = [0,1,1]`

| Project selection | Affordable projects added | Chosen profit | Capital after selection |
|---:|---|---:|---:|
| 1 | `(0,1)` | 1 | 1 |
| 2 | `(1,2)`, `(1,3)` | 3 | 4 |

Result: `4`

## Dry run 2

Input: `k = 3`, `w = 0`, `profits = [1,2,3]`, `capital = [0,1,2]`

| Project selection | New affordable project | Chosen profit | Capital |
|---:|---|---:|---:|
| 1 | `(0,1)` | 1 | 1 |
| 2 | `(1,2)` | 2 | 3 |
| 3 | `(2,3)` | 3 | 6 |

Result: `6`

## Dry run 3

Input: `k = 2`, `w = 0`, `profits = [5]`, `capital = [1]`

| Phase | Affordable heap | Action |
|---|---|---|
| First selection | `[]` | No project is affordable, so stop |

Result: `0`

## Time and space complexity

- **Time:** `O(n log n + k log n)` for sorting and selecting up to `k` projects.
- **Space:** `O(n)` for the sorted project list and available-profit heap.

## Intuition

Capital only increases after choosing a project, so each choice unlocks more projects. Sort projects by required capital and add all currently affordable profits to a max-heap. Taking the largest available profit at every step is optimal because it gives the greatest immediate capital increase and cannot make any future project less affordable.

## Fully commented solution

```python
import heapq


class Solution:
    def findMaximizedCapital(
        self, k: int, w: int, profits: list[int], capital: list[int]
    ) -> int:
        # Sorting by requirement lets each newly affordable project enter once.
        projects = sorted(zip(capital, profits))
        available = []
        index = 0

        for _ in range(k):
            while index < len(projects) and projects[index][0] <= w:
                heapq.heappush(available, -projects[index][1])
                index += 1

            if not available:
                break

            # Choose the greatest currently affordable profit to grow future options fastest.
            w -= heapq.heappop(available)

        return w
```

# [253. Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/)

**Difficulty:** Medium  |  **Pattern:** Min-heap / resource reuse

## Problem statement

Given meeting start and end times, return the minimum number of rooms required so no overlapping meetings share a room.

## Examples

1. `intervals = [[0,30],[5,10],[15,20]]` → `2`.
2. `intervals = [[7,10],[2,4]]` → `1`.
3. `intervals = [[0,5],[5,10]]` → `1`.

## Python 3 signature

```python
class Solution:
    def minMeetingRooms(self, intervals: List[List[int]]) -> int:
```

## Interview-grade solution

```python
import heapq


class Solution:
    def minMeetingRooms(self, intervals: list[list[int]]) -> int:
        ending_times = []

        for start, end in sorted(intervals):
            if ending_times and ending_times[0] <= start:
                heapq.heappop(ending_times)
            heapq.heappush(ending_times, end)

        return len(ending_times)
```

## Dry run 1

Input: `intervals = [[0,30],[5,10],[15,20]]`

| Meeting | Earliest existing end | Heap after processing | Action |
|---|---:|---|---|
| `[0,30]` | - | `[30]` | Allocate first room |
| `[5,10]` | 30 | `[10,30]` | Both rooms are needed concurrently |
| `[15,20]` | 10 | `[20,30]` | Reuse the room that ended at 10 |

Result: `2`

## Dry run 2

Input: `intervals = [[7,10],[2,4]]`

| Meeting in sorted order | Heap after processing | Action |
|---|---|---|
| `[2,4]` | `[4]` | Allocate a room |
| `[7,10]` | `[10]` | Reuse the room because it ended by time 7 |

Result: `1`

## Dry run 3

Input: `intervals = [[0,5],[5,10]]`

| Meeting | Heap after processing | Action |
|---|---|---|
| `[0,5]` | `[5]` | Allocate a room |
| `[5,10]` | `[10]` | Reuse it because an end equal to the next start is available |

Result: `1`

## Time and space complexity

- **Time:** `O(n log n)` for sorting and heap operations.
- **Space:** `O(n)` in the worst case when every meeting overlaps.

## Intuition

Process meetings by start time and store each occupied room's ending time in a min-heap. The earliest ending room is the only room that could be reused first. If it has ended by the next meeting's start, pop it and reuse that room; otherwise allocate another room. The heap size after processing all meetings is the maximum concurrent room count.

## Fully commented solution

```python
import heapq


class Solution:
    def minMeetingRooms(self, intervals: list[list[int]]) -> int:
        ending_times = []

        # Earliest start first makes the heap represent rooms currently in use.
        for start, end in sorted(intervals):
            if ending_times and ending_times[0] <= start:
                # Free one room whose meeting has already ended.
                heapq.heappop(ending_times)
            heapq.heappush(ending_times, end)

        return len(ending_times)
```

# [621. Task Scheduler](https://leetcode.com/problems/task-scheduler/)

**Difficulty:** Medium  |  **Pattern:** Max-heap / cooldown scheduling

## Problem statement

Given tasks represented by capital letters and a cooldown interval `n`, find the minimum number of intervals needed to execute every task. Identical tasks must be separated by at least `n` intervals; idle intervals are allowed.

## Examples

1. `tasks = ["A","A","A","B","B","B"]`, `n = 2` → `8`.
2. `tasks = ["A","A","A","B","B","B"]`, `n = 0` → `6`.
3. `tasks = ["A","A","A"]`, `n = 2` → `7`.

## Python 3 signature

```python
class Solution:
    def leastInterval(self, tasks: List[str], n: int) -> int:
```

## Interview-grade solution

```python
import heapq
from collections import Counter


class Solution:
    def leastInterval(self, tasks: list[str], n: int) -> int:
        heap = [-frequency for frequency in Counter(tasks).values()]
        heapq.heapify(heap)
        time = 0

        while heap:
            waiting = []
            for _ in range(n + 1):
                time += 1
                if heap:
                    remaining = -heapq.heappop(heap) - 1
                    if remaining:
                        waiting.append(remaining)
                if not heap and not waiting:
                    break

            for remaining in waiting:
                heapq.heappush(heap, -remaining)

        return time
```

## Dry run 1

Input: `tasks = ["A","A","A","B","B","B"]`, `n = 2`

| Cycle | Executed slots | Counts waiting for cooldown | Time so far |
|---:|---|---|---:|
| 1 | `A, B, idle` | `A:2, B:2` | 3 |
| 2 | `A, B, idle` | `A:1, B:1` | 6 |
| 3 | `A, B` | None | 8 |

Result: `8`

## Dry run 2

Input: `tasks = ["A","A","A","B","B","B"]`, `n = 0`

| Cycle | Executed slots | Time so far |
|---:|---|---:|
| 1 | `A` | 1 |
| 2 | `B` | 2 |
| 3 | `A` | 3 |
| 4 | `B` | 4 |
| 5 | `A` | 5 |
| 6 | `B` | 6 |

Result: `6`

## Dry run 3

Input: `tasks = ["A","A","A"]`, `n = 2`

| Cycle | Executed slots | Time so far |
|---:|---|---:|
| 1 | `A, idle, idle` | 3 |
| 2 | `A, idle, idle` | 6 |
| 3 | `A` | 7 |

Result: `7`

## Time and space complexity

- **Time:** `O(L log u)`, where `L` is the schedule length including idle intervals and `u` is the number of task types.
- **Space:** `O(u)` for the frequency heap and the current cooldown cycle.

## Intuition

In each block of `n + 1` slots, schedule the most frequent remaining task types first. This delays repeated tasks by the required cooldown while using idle slots only when no eligible task remains in the current block. A max-heap always provides the task with the most remaining executions.

## Fully commented solution

```python
import heapq
from collections import Counter


class Solution:
    def leastInterval(self, tasks: list[str], n: int) -> int:
        # Negative counts make the smallest heap entry the most frequent task.
        heap = [-frequency for frequency in Counter(tasks).values()]
        heapq.heapify(heap)
        time = 0

        while heap:
            waiting = []
            # One cycle is long enough to enforce the cooldown for each repeated task.
            for _ in range(n + 1):
                time += 1
                if heap:
                    remaining = -heapq.heappop(heap) - 1
                    if remaining:
                        waiting.append(remaining)
                if not heap and not waiting:
                    break

            # These tasks become available again only after the cycle ends.
            for remaining in waiting:
                heapq.heappush(heap, -remaining)

        return time
```

# [630. Course Schedule III](https://leetcode.com/problems/course-schedule-iii/)

**Difficulty:** Hard  |  **Pattern:** Greedy selection / max-heap of durations

## Problem statement

Each course has a duration and a deadline. Choose the maximum number of courses that can be completed in sequence, starting at time zero and finishing each course by its deadline.

## Examples

1. `courses = [[100,200],[200,1300],[1000,1250],[2000,3200]]` → `3`.
2. `courses = [[1,2],[2,3]]` → `2`.
3. `courses = [[3,2],[4,3]]` → `0`.

## Python 3 signature

```python
class Solution:
    def scheduleCourse(self, courses: List[List[int]]) -> int:
```

## Interview-grade solution

```python
import heapq


class Solution:
    def scheduleCourse(self, courses: list[list[int]]) -> int:
        selected = []
        elapsed = 0

        for duration, deadline in sorted(courses, key=lambda course: course[1]):
            heapq.heappush(selected, -duration)
            elapsed += duration

            if elapsed > deadline:
                # Remove the longest chosen course to recover as much time as possible.
                elapsed += heapq.heappop(selected)

        return len(selected)
```

## Dry run 1

Input: `courses = [[100,200],[200,1300],[1000,1250],[2000,3200]]`

| Course `(duration, deadline)` | Selected durations | Elapsed time | Action |
|---|---|---:|---|
| `(100, 200)` | `[100]` | 100 | Keep it |
| `(1000, 1250)` | `[100, 1000]` | 1100 | Keep it |
| `(200, 1300)` | `[100, 1000, 200]` | 1300 | Finish exactly by deadline |
| `(2000, 3200)` | `[100, 1000, 200]` | 1300 | Total exceeded deadline; remove duration 2000 |

Result: `3`

## Dry run 2

Input: `courses = [[1,2],[2,3]]`

| Course | Selected durations | Elapsed time |
|---|---|---:|
| `(1, 2)` | `[1]` | 1 |
| `(2, 3)` | `[1, 2]` | 3 |

Result: `2`

## Dry run 3

Input: `courses = [[3,2],[4,3]]`

| Course | Selected durations after deadline check | Elapsed time |
|---|---|---:|
| `(3, 2)` | `[]` | 0 |
| `(4, 3)` | `[]` | 0 |

Result: `0`

## Time and space complexity

- **Time:** `O(n log n)` for sorting and heap operations.
- **Space:** `O(n)` for selected course durations.

## Intuition

Process courses by earliest deadline so every retained schedule respects the tightest deadline first. Add each course, then if the total duration misses the current deadline, drop the longest course chosen so far. Replacing a long course with the current one can only reduce total time while keeping the same number of courses.

## Fully commented solution

```python
import heapq


class Solution:
    def scheduleCourse(self, courses: list[list[int]]) -> int:
        selected = []
        elapsed = 0

        for duration, deadline in sorted(courses, key=lambda course: course[1]):
            heapq.heappush(selected, -duration)
            elapsed += duration

            if elapsed > deadline:
                # The longest duration is the best single course to remove from an overfull schedule.
                elapsed += heapq.heappop(selected)

        return len(selected)
```

# [1834. Single-Threaded CPU](https://leetcode.com/problems/single-threaded-cpu/)

**Difficulty:** Medium  |  **Pattern:** Min-heap / event-driven scheduling

## Problem statement

Each task has an enqueue time and processing time. A single-threaded CPU chooses an available task with the shortest processing time, breaking ties by the smallest original index. Return the task processing order.

## Examples

1. `tasks = [[1,2],[2,4],[3,2],[4,1]]` → `[0,2,3,1]`.
2. `tasks = [[7,10],[7,12],[7,5],[7,4],[7,2]]` → `[4,3,2,0,1]`.

## Python 3 signature

```python
class Solution:
    def getOrder(self, tasks: List[List[int]]) -> List[int]:
```

## Interview-grade solution

```python
import heapq


class Solution:
    def getOrder(self, tasks: list[list[int]]) -> list[int]:
        ordered = sorted(
            (start, duration, index)
            for index, (start, duration) in enumerate(tasks)
        )
        available = []
        result = []
        time = 0
        index = 0

        while index < len(ordered) or available:
            if not available and time < ordered[index][0]:
                time = ordered[index][0]

            while index < len(ordered) and ordered[index][0] <= time:
                start, duration, task_index = ordered[index]
                heapq.heappush(available, (duration, task_index))
                index += 1

            duration, task_index = heapq.heappop(available)
            time += duration
            result.append(task_index)

        return result
```

## Dry run 1

Input: `tasks = [[1,2],[2,4],[3,2],[4,1]]`

| CPU time before selection | Newly available tasks `(duration, index)` | Selected index | Time after task |
|---:|---|---:|---:|
| 1 | `(2, 0)` | 0 | 3 |
| 3 | `(4, 1)`, `(2, 2)` | 2 | 5 |
| 5 | `(1, 3)`, `(4, 1)` | 3 | 6 |
| 6 | `(4, 1)` | 1 | 10 |

Result: `[0, 2, 3, 1]`

## Dry run 2

Input: `tasks = [[7,10],[7,12],[7,5],[7,4],[7,2]]`

All tasks are available at time 7. The heap orders them by `(duration, original_index)`.

| Selected task | Time after processing |
|---:|---:|
| 4 (duration 2) | 9 |
| 3 (duration 4) | 13 |
| 2 (duration 5) | 18 |
| 0 (duration 10) | 28 |
| 1 (duration 12) | 40 |

Result: `[4, 3, 2, 0, 1]`

## Dry run 3

Input: `tasks = [[5,1]]`

| CPU time before selection | Selected index | Time after task |
|---:|---:|---:|
| 5 | 0 | 6 |

Result: `[0]`

## Time and space complexity

- **Time:** `O(n log n)` for sorting and heap operations.
- **Space:** `O(n)` for sorted tasks, available tasks, and result.

## Intuition

Sort tasks by enqueue time, then maintain a min-heap of currently available tasks keyed by processing time and original index. If the heap is empty, the CPU is idle, so jump directly to the next task's enqueue time. Otherwise process the heap root and add every task that has arrived by the updated time.

## Fully commented solution

```python
import heapq


class Solution:
    def getOrder(self, tasks: list[list[int]]) -> list[int]:
        # Keep arrival ordering separate from the heap's processing-priority ordering.
        ordered = sorted(
            (start, duration, index)
            for index, (start, duration) in enumerate(tasks)
        )
        available = []
        result = []
        time = 0
        index = 0

        while index < len(ordered) or available:
            if not available and time < ordered[index][0]:
                # Jump across idle time instead of advancing one unit at a time.
                time = ordered[index][0]

            while index < len(ordered) and ordered[index][0] <= time:
                start, duration, task_index = ordered[index]
                heapq.heappush(available, (duration, task_index))
                index += 1

            duration, task_index = heapq.heappop(available)
            time += duration
            result.append(task_index)

        return result
```

# [2402. Meeting Rooms III](https://leetcode.com/problems/meeting-rooms-iii/)

**Difficulty:** Hard  |  **Pattern:** Two heaps / room allocation and delayed meetings

## Problem statement

Schedule meetings in `n` rooms. Use the lowest-numbered free room when possible; otherwise delay the meeting until the earliest room is free. Return the room that hosted the most meetings, breaking ties by room number.

## Examples

1. `n = 2`, `meetings = [[0,10],[1,5],[2,7],[3,4]]` → `0`.
2. `n = 3`, `meetings = [[1,20],[2,10],[3,5],[4,9],[6,8]]` → `1`.

## Python 3 signature

```python
class Solution:
    def mostBooked(self, n: int, meetings: List[List[int]]) -> int:
```

## Interview-grade solution

```python
import heapq


class Solution:
    def mostBooked(self, n: int, meetings: list[list[int]]) -> int:
        meetings.sort()
        available = list(range(n))
        heapq.heapify(available)
        occupied = []
        used = [0] * n

        for start, end in meetings:
            duration = end - start
            while occupied and occupied[0][0] <= start:
                finish, room = heapq.heappop(occupied)
                heapq.heappush(available, room)

            if available:
                room = heapq.heappop(available)
                finish = end
            else:
                finish, room = heapq.heappop(occupied)
                finish += duration

            heapq.heappush(occupied, (finish, room))
            used[room] += 1

        return max(range(n), key=lambda room: used[room])
```

## Dry run 1

Input: `n = 2`, `meetings = [[0,10],[1,5],[2,7],[3,4]]`

| Meeting | Assigned room and actual interval | Room counts |
|---|---|---|
| `[0,10]` | Room 0: `[0,10]` | `[1,0]` |
| `[1,5]` | Room 1: `[1,5]` | `[1,1]` |
| `[2,7]` | Room 1: `[5,10]` | `[1,2]` |
| `[3,4]` | Room 0: `[10,11]` | `[2,2]` |

Result: `0` (tie goes to the lower room number)

## Dry run 2

Input: `n = 3`, `meetings = [[1,20],[2,10],[3,5],[4,9],[6,8]]`

| Meeting | Assigned room and actual interval | Room counts |
|---|---|---|
| `[1,20]` | Room 0: `[1,20]` | `[1,0,0]` |
| `[2,10]` | Room 1: `[2,10]` | `[1,1,0]` |
| `[3,5]` | Room 2: `[3,5]` | `[1,1,1]` |
| `[4,9]` | Room 2: `[5,10]` | `[1,1,2]` |
| `[6,8]` | Room 1: `[10,12]` | `[1,2,2]` |

Result: `1` (tie between rooms 1 and 2 goes to room 1)

## Dry run 3

Input: `n = 1`, `meetings = [[0,5],[1,2],[2,3]]`

| Meeting | Assigned interval | Room 0 meeting count |
|---|---|---:|
| `[0,5]` | `[0,5]` | 1 |
| `[1,2]` | Delayed to `[5,6]` | 2 |
| `[2,3]` | Delayed to `[6,7]` | 3 |

Result: `0`

## Time and space complexity

- **Time:** `O(m log m + m log n)` for sorting `m` meetings and heap operations.
- **Space:** `O(n)` for room heaps and usage counts.

## Intuition

Use one min-heap for available room numbers and another ordered by `(finish_time, room_number)` for occupied rooms. Before each meeting, release every room whose meeting has ended. If none are available, delay the meeting in the room that becomes free first; the tuple ordering automatically breaks equal-finish ties by room number.

## Fully commented solution

```python
import heapq


class Solution:
    def mostBooked(self, n: int, meetings: list[list[int]]) -> int:
        meetings.sort()
        # The smallest available room number must always be assigned first.
        available = list(range(n))
        heapq.heapify(available)
        # Occupied entries use (finish time, room number) for earliest-room selection.
        occupied = []
        used = [0] * n

        for start, end in meetings:
            duration = end - start
            while occupied and occupied[0][0] <= start:
                finish, room = heapq.heappop(occupied)
                heapq.heappush(available, room)

            if available:
                room = heapq.heappop(available)
                finish = end
            else:
                finish, room = heapq.heappop(occupied)
                # Preserve the meeting duration when it must wait for a room.
                finish += duration

            heapq.heappush(occupied, (finish, room))
            used[room] += 1

        return max(range(n), key=lambda room: used[room])
```

# [1642. Furthest Building You Can Reach](https://leetcode.com/problems/furthest-building-you-can-reach/)

**Difficulty:** Medium  |  **Pattern:** Greedy resource allocation / min-heap

## Problem statement

Given building heights, a number of bricks, and a number of ladders, move from left to right and return the furthest building index you can reach. Bricks pay a climb's height difference; a ladder can cover any climb.

## Examples

1. `heights = [4,2,7,6,9,14,12]`, `bricks = 5`, `ladders = 1` → `4`.
2. `heights = [4,12,2,7,3,18,20,3,19]`, `bricks = 10`, `ladders = 2` → `7`.
3. `heights = [14,3,19,3]`, `bricks = 17`, `ladders = 0` → `3`.

## Python 3 signature

```python
class Solution:
    def furthestBuilding(self, heights: List[int], bricks: int, ladders: int) -> int:
```

## Interview-grade solution

```python
import heapq


class Solution:
    def furthestBuilding(
        self, heights: list[int], bricks: int, ladders: int
    ) -> int:
        ladder_climbs = []

        for index in range(len(heights) - 1):
            climb = heights[index + 1] - heights[index]
            if climb <= 0:
                continue

            heapq.heappush(ladder_climbs, climb)
            if len(ladder_climbs) > ladders:
                bricks -= heapq.heappop(ladder_climbs)
            if bricks < 0:
                return index

        return len(heights) - 1
```

## Dry run 1

Input: `heights = [4,2,7,6,9,14,12]`, `bricks = 5`, `ladders = 1`

| Move | Climb | Ladder candidates | Bricks left | Action |
|---|---:|---|---:|---|
| 0 → 1 | -2 | `[]` | 5 | No resource needed |
| 1 → 2 | 5 | `[5]` | 5 | Reserve the ladder |
| 2 → 3 | -1 | `[5]` | 5 | No resource needed |
| 3 → 4 | 3 | `[5]` | 2 | Pay 3 bricks; keep ladder for climb 5 |
| 4 → 5 | 5 | `[5]` | -3 | Pay 5 bricks after keeping the largest climb for the ladder; cannot continue |

Result: `4`

## Dry run 2

Input: `heights = [14,3,19,3]`, `bricks = 17`, `ladders = 0`

| Move | Climb | Bricks left | Action |
|---|---:|---:|---|
| 0 → 1 | -11 | 17 | Descend for free |
| 1 → 2 | 16 | 1 | Pay 16 bricks |
| 2 → 3 | -16 | 1 | Descend for free |

Result: `3`

## Dry run 3

Input: `heights = [4,12,2,7,3,18,20,3,19]`, `bricks = 10`, `ladders = 2`

| Climb | Ladder candidates after allocation | Bricks left | Action |
|---|---|---:|---|
| 4 → 12 (8) | `[8]` | 10 | Reserve one ladder |
| 2 → 7 (5) | `[5, 8]` | 10 | Reserve the second ladder |
| 3 → 18 (15) | `[8, 15]` | 5 | Pay the smaller climb, 5 bricks |
| 18 → 20 (2) | `[8, 15]` | 3 | Pay 2 bricks |
| 3 → 19 (16) | `[15, 16]` | -5 | Pay the displaced climb of 8 with bricks; cannot continue |

Result: `7`

## Time and space complexity

- **Time:** `O(n log(ladders + 1))` for positive climbs.
- **Space:** `O(ladders + 1)` for the largest climbs retained while deciding resource use.

## Intuition

Use ladders on the largest climbs and bricks on the smaller ones. Keep positive climbs in a min-heap; whenever more than `ladders` climbs have been seen, the smallest must be paid for with bricks. If the brick budget becomes negative, the current climb is the first one that cannot be covered.

## Fully commented solution

```python
import heapq


class Solution:
    def furthestBuilding(
        self, heights: list[int], bricks: int, ladders: int
    ) -> int:
        # Retain climbs provisionally assigned to ladders, with the smallest at the root.
        ladder_climbs = []

        for index in range(len(heights) - 1):
            climb = heights[index + 1] - heights[index]
            if climb <= 0:
                continue

            heapq.heappush(ladder_climbs, climb)
            if len(ladder_climbs) > ladders:
                # Among all climbs seen, the smallest is the best one to pay with bricks.
                bricks -= heapq.heappop(ladder_climbs)
            if bricks < 0:
                return index

        return len(heights) - 1
```
