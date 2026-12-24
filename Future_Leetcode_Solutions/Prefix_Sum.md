# [303. Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/)

**Difficulty:** Easy  |  **Pattern:** Prefix-sum preprocessing

## Problem statement

Build a data structure that answers inclusive range-sum queries on an unchanged integer array.

## Examples

For `nums = [-2, 0, 3, -5, 2, -1]`:

1. `sumRange(0, 2)` → `1`.
2. `sumRange(2, 5)` → `-1`.

## Python 3 signature

```python
class NumArray:
    def __init__(self, nums: List[int]):
    def sumRange(self, left: int, right: int) -> int:
```

## Interview-grade solution

```python
class NumArray:
    def __init__(self, nums: list[int]):
        self.prefix = [0]
        for value in nums:
            self.prefix.append(self.prefix[-1] + value)

    def sumRange(self, left: int, right: int) -> int:
        return self.prefix[right + 1] - self.prefix[left]
```

## Dry run 1

Input: `nums = [-2, 0, 3, -5, 2, -1]`, query `sumRange(0, 2)`

| `value` | `prefix` before | `prefix` after |
|---:|---|---|
| - | `[0]` | Initialize |
| -2 | `[0]` | `[0, -2]` |
| 0 | `[0, -2]` | `[0, -2, -2]` |
| 3 | `[0, -2, -2]` | `[0, -2, -2, 1]` |
| -5 | `[0, -2, -2, 1]` | `[0, -2, -2, 1, -4]` |
| 2 | `[0, -2, -2, 1, -4]` | `[0, -2, -2, 1, -4, -2]` |
| -1 | `[0, -2, -2, 1, -4, -2]` | `[0, -2, -2, 1, -4, -2, -3]` |

Query: `prefix[right + 1] - prefix[left] = prefix[3] - prefix[0] = 1 - 0 = 1`.

## Dry run 2

Using the same prefix array, query `sumRange(2, 5)`:

| `left` | `right` | `prefix[right + 1]` | `prefix[left]` | Query result |
|---:|---:|---:|---:|---:|
| - | - | - | - | Initialize query |
| 2 | 5 | `prefix[6] = -3` | `prefix[2] = -2` | `-3 - (-2) = -1` |

## Dry run 3

Input: `nums = [5]`, query `sumRange(0, 0)`

| `value` | `prefix` before | `prefix` after |
|---:|---|---|
| - | `[0]` | Initialize |
| 5 | `[0]` | `[0, 5]` |

Query: `prefix[1] - prefix[0] = 5 - 0 = 5`.

## Time and space complexity

- **Construction time:** `O(n)`.
- **Query time:** `O(1)`.
- **Space:** `O(n)` for the prefix array.

## Intuition

Let `prefix[x]` store the sum of the first `x` values, so `prefix[0] = 0`. The inclusive range `[left, right]` is `prefix[right + 1] - prefix[left]`; the prefix before `left` cancels out.

# [724. Find Pivot Index](https://leetcode.com/problems/find-pivot-index/)

**Difficulty:** Easy  |  **Pattern:** Running prefix + total sum

## Problem statement

Return an index where the sum of all values to its left equals the sum of all values to its right. An empty side has sum zero; return `-1` if no such index exists.

## Examples

1. `nums = [1, 7, 3, 6, 5, 6]` → `3`.
2. `nums = [1, 2, 3]` → `-1`.

## Python 3 signature

```python
class Solution:
    def pivotIndex(self, nums: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def pivotIndex(self, nums: list[int]) -> int:
        total = sum(nums)
        left_sum = 0

        for index, value in enumerate(nums):
            right_sum = total - left_sum - value
            if left_sum == right_sum:
                return index
            left_sum += value

        return -1
```

## Dry run 1

Input: `nums = [1, 7, 3, 6, 5, 6]`, `total = 28`

| `index` | `value` | `left_sum` | `right_sum = total - left_sum - value` | Action |
|---:|---:|---:|---:|---|
| - | - | 0 | - | Initialize `total = 28`, `left_sum = 0` |
| 0 | 1 | 0 | 27 | Not equal; add `1` to `left_sum` |
| 1 | 7 | 1 | 20 | Not equal; add `7` to `left_sum` |
| 2 | 3 | 8 | 17 | Not equal; add `3` to `left_sum` |
| 3 | 6 | 11 | 11 | Equal; return index `3` |

## Dry run 2

Input: `nums = [1, 2, 3]`, `total = 6`

| `index` | `value` | `left_sum` | `right_sum` | Action |
|---:|---:|---:|---:|---|
| - | - | 0 | - | Initialize `total = 6`, `left_sum = 0` |
| 0 | 1 | 0 | 5 | Not equal; update `left_sum` to `1` |
| 1 | 2 | 1 | 3 | Not equal; update `left_sum` to `3` |
| 2 | 3 | 3 | 0 | Not equal; finish and return `-1` |

## Dry run 3

Input: `nums = [2, 1, -1]`, `total = 2`

| `index` | `value` | `left_sum` | `right_sum` | Action |
|---:|---:|---:|---:|---|
| - | - | 0 | - | Initialize `total = 2`, `left_sum = 0` |
| 0 | 2 | 0 | 0 | Equal; return index `0` (left side is empty) |

## Time and space complexity

- **Time:** `O(n)` for the total and one scan.
- **Space:** `O(1)` extra space.

## Intuition

At each index, `right_sum = total - left_sum - value`. This avoids building separate left and right prefix arrays; the running `left_sum` and whole-array `total` determine both sides.

# [1480. Running Sum of 1d Array](https://leetcode.com/problems/running-sum-of-1d-array/)

**Difficulty:** Easy  |  **Pattern:** Running prefix sum

## Problem statement

Return an array where each position contains the sum of the input values from index `0` through that position.

## Examples

1. `nums = [1, 2, 3, 4]` → `[1, 3, 6, 10]`.
2. `nums = [1, 1, 1, 1]` → `[1, 2, 3, 4]`.

## Python 3 signature

```python
class Solution:
    def runningSum(self, nums: List[int]) -> List[int]:
```

## Interview-grade solution

```python
class Solution:
    def runningSum(self, nums: list[int]) -> list[int]:
        total = 0
        result = []

        for value in nums:
            total += value
            result.append(total)

        return result
```

## Dry run 1

Input: `nums = [1, 2, 3, 4]`

| `value` | `total` before | `total` after | `result` after append |
|---:|---:|---:|---|
| - | 0 | 0 | Initialize `result = []` |
| 1 | 0 | 1 | `[1]` |
| 2 | 1 | 3 | `[1, 3]` |
| 3 | 3 | 6 | `[1, 3, 6]` |
| 4 | 6 | 10 | `[1, 3, 6, 10]` |

## Dry run 2

Input: `nums = [1, -1, 2, -2]`

| `value` | `total` before | `total` after | `result` after append |
|---:|---:|---:|---|
| - | 0 | 0 | Initialize `result = []` |
| 1 | 0 | 1 | `[1]` |
| -1 | 1 | 0 | `[1, 0]` |
| 2 | 0 | 2 | `[1, 0, 2]` |
| -2 | 2 | 0 | `[1, 0, 2, 0]` |

## Dry run 3

Input: `nums = [2, -1, 4, 0, 3]`

| `value` | `total` before | `total` after | `result` after append |
|---:|---:|---:|---|
| - | 0 | 0 | Initialize `result = []` |
| 2 | 0 | 2 | `[2]` |
| -1 | 2 | 1 | `[2, 1]` |
| 4 | 1 | 5 | `[2, 1, 5]` |
| 0 | 5 | 5 | `[2, 1, 5, 5]` |
| 3 | 5 | 8 | `[2, 1, 5, 5, 8]` |

## Time and space complexity

- **Time:** `O(n)`; each input value is processed once.
- **Space:** `O(n)` for the returned running-sum array.

## Intuition

Maintain one running `total`. After adding each value, that total is exactly the prefix sum ending at the current position, so append it to the result.

# [1732. Find the Highest Altitude](https://leetcode.com/problems/find-the-highest-altitude/)

**Difficulty:** Easy  |  **Pattern:** Prefix sum + running maximum

## Problem statement

Starting at altitude zero, each value in `gain` changes the altitude for the next point. Return the highest altitude reached, including the starting point.

## Examples

1. `gain = [-5, 1, 5, 0, -7]` → `1`.
2. `gain = [-4, -3, -2]` → `0`; the starting altitude is the maximum.

## Python 3 signature

```python
class Solution:
    def largestAltitude(self, gain: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def largestAltitude(self, gain: list[int]) -> int:
        altitude = 0
        best = 0

        for change in gain:
            altitude += change
            best = max(best, altitude)

        return best
```

## Dry run 1

Input: `gain = [-5, 1, 5, 0, -7]`

| `change` | `altitude` before | `altitude` after | `best` after |
|---:|---:|---:|---:|
| - | 0 | 0 | Initialize `best = 0` |
| -5 | 0 | -5 | 0 |
| 1 | -5 | -4 | 0 |
| 5 | -4 | 1 | 1 |
| 0 | 1 | 1 | 1 |
| -7 | 1 | -6 | 1 |

## Dry run 2

Input: `gain = [-4, -3, -2]`

| `change` | `altitude` before | `altitude` after | `best` after |
|---:|---:|---:|---:|
| - | 0 | 0 | Initialize `best = 0` |
| -4 | 0 | -4 | 0 |
| -3 | -4 | -7 | 0 |
| -2 | -7 | -9 | 0 |

Result: `0`

## Dry run 3

Input: `gain = [3, -6, 4, 2, -5]`

| `change` | `altitude` before | `altitude` after | `best` after |
|---:|---:|---:|---:|
| - | 0 | 0 | Initialize `best = 0` |
| 3 | 0 | 3 | 3 |
| -6 | 3 | -3 | 3 |
| 4 | -3 | 1 | 3 |
| 2 | 1 | 3 | 3 |
| -5 | 3 | -2 | 3 |

## Time and space complexity

- **Time:** `O(n)`; each altitude change is processed once.
- **Space:** `O(1)` extra space.

## Intuition

The altitude after each change is a prefix sum of `gain`. Track that running prefix and its maximum. Starting `best` at zero includes the initial point, even when every change is negative.

# [1991. Find the Middle Index in Array](https://leetcode.com/problems/find-the-middle-index-in-array/)

**Difficulty:** Easy  |  **Pattern:** Running prefix + total sum

## Problem statement

Return an index where the sum of the values strictly to its left equals the sum strictly to its right. Either side may be empty; return `-1` if no such index exists.

## Examples

1. `nums = [2, 3, -1, 8, 4]` → `3`.
2. `nums = [1, -1, 4]` → `2`.

## Python 3 signature

```python
class Solution:
    def findMiddleIndex(self, nums: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def findMiddleIndex(self, nums: list[int]) -> int:
        total = sum(nums)
        left_sum = 0

        for index, value in enumerate(nums):
            if left_sum == total - left_sum - value:
                return index
            left_sum += value

        return -1
```

## Dry run 1

Input: `nums = [2, 3, -1, 8, 4]`, `total = 16`

| `index` | `value` | `left_sum` | `right_sum = total - left_sum - value` | Action |
|---:|---:|---:|---:|---|
| - | - | 0 | - | Initialize `total = 16`, `left_sum = 0` |
| 0 | 2 | 0 | 14 | Not equal; add `2` to `left_sum` |
| 1 | 3 | 2 | 11 | Not equal; add `3` to `left_sum` |
| 2 | -1 | 5 | 12 | Not equal; add `-1` to `left_sum` |
| 3 | 8 | 4 | 4 | Equal; return index `3` |

## Dry run 2

Input: `nums = [1, -1, 4]`, `total = 4`

| `index` | `value` | `left_sum` | `right_sum` | Action |
|---:|---:|---:|---:|---|
| - | - | 0 | - | Initialize `total = 4`, `left_sum = 0` |
| 0 | 1 | 0 | 3 | Not equal; update `left_sum` to `1` |
| 1 | -1 | 1 | 4 | Not equal; update `left_sum` to `0` |
| 2 | 4 | 0 | 0 | Equal; return index `2` |

## Dry run 3

Input: `nums = [2, 5]`, `total = 7`

| `index` | `value` | `left_sum` | `right_sum` | Action |
|---:|---:|---:|---:|---|
| - | - | 0 | - | Initialize `total = 7`, `left_sum = 0` |
| 0 | 2 | 0 | 5 | Not equal; update `left_sum` to `2` |
| 1 | 5 | 2 | 0 | Not equal; finish and return `-1` |

## Time and space complexity

- **Time:** `O(n)` for one total calculation and one scan.
- **Space:** `O(1)` extra space.

## Intuition

At each index, the right-side sum is `total - left_sum - value`. Compare it with the running sum before the current index. This checks both sides in one pass without storing separate prefix arrays.
