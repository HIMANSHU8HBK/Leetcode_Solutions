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
