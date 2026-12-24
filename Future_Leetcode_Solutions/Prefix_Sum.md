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

## Fully commented solution

```python
class NumArray:
    def __init__(self, nums: list[int]):
        # Keep a leading zero so prefix[x] is the sum before index x.
        self.prefix = [0]
        for value in nums:
            self.prefix.append(self.prefix[-1] + value)

    def sumRange(self, left: int, right: int) -> int:
        # Inclusive range sum = prefix through right - prefix before left.
        return self.prefix[right + 1] - self.prefix[left]
```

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

## Fully commented solution

```python
class Solution:
    def pivotIndex(self, nums: list[int]) -> int:
        total = sum(nums)  # Lets us derive the right sum without a second scan.
        left_sum = 0  # Sum strictly before the current index.

        for index, value in enumerate(nums):
            # Exclude both the left prefix and current value from the right side.
            right_sum = total - left_sum - value
            if left_sum == right_sum:
                return index
            # Add this value only after checking it as the pivot.
            left_sum += value

        return -1
```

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

## Fully commented solution

```python
class Solution:
    def runningSum(self, nums: list[int]) -> list[int]:
        total = 0  # Prefix sum before the first value is processed.
        result = []  # Stores one running prefix for each input position.

        for value in nums:
            total += value
            result.append(total)

        return result
```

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

## Fully commented solution

```python
class Solution:
    def largestAltitude(self, gain: list[int]) -> int:
        altitude = 0  # The route begins at altitude zero.
        best = 0  # Include the starting point, even if every gain is negative.

        for change in gain:
            altitude += change  # Each gain extends the prefix altitude.
            best = max(best, altitude)

        return best
```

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

## Fully commented solution

```python
class Solution:
    def findMiddleIndex(self, nums: list[int]) -> int:
        total = sum(nums)  # Derive each right-side sum from this total.
        left_sum = 0  # Sum strictly before the current index.

        for index, value in enumerate(nums):
            # Remove the left prefix and current value to get the right side.
            if left_sum == total - left_sum - value:
                return index
            # The current value joins the left prefix for the next index.
            left_sum += value

        return -1
```

# [2389. Longest Subsequence With Limited Sum](https://leetcode.com/problems/longest-subsequence-with-limited-sum/)

**Difficulty:** Easy  |  **Pattern:** Sorting + prefix sums + binary search

## Problem statement

For each query, return the maximum length of a subsequence whose sum is at most that query. The chosen values need not be contiguous.

## Examples

1. `nums = [4, 5, 2, 1]`, `queries = [3, 10, 21]` → `[2, 3, 4]`.
2. `nums = [2, 3, 4, 5]`, `queries = [1]` → `[0]`.

## Python 3 signature

```python
class Solution:
    def answerQueries(self, nums: List[int], queries: List[int]) -> List[int]:
```

## Interview-grade solution

```python
from bisect import bisect_right


class Solution:
    def answerQueries(self, nums: list[int], queries: list[int]) -> list[int]:
        nums.sort()
        prefix = [0]
        for value in nums:
            prefix.append(prefix[-1] + value)

        return [bisect_right(prefix, query) - 1 for query in queries]
```

## Dry run 1

Input: `nums = [4, 5, 2, 1]`, sorted to `[1, 2, 4, 5]`, `queries = [3, 10, 21]`

| `value` | `prefix` before | `prefix` after |
|---:|---|---|
| - | `[0]` | Initialize |
| 1 | `[0]` | `[0, 1]` |
| 2 | `[0, 1]` | `[0, 1, 3]` |
| 4 | `[0, 1, 3]` | `[0, 1, 3, 7]` |
| 5 | `[0, 1, 3, 7]` | `[0, 1, 3, 7, 12]` |

| `query` | `bisect_right(prefix, query)` | Answer |
|---:|---:|---:|
| - | - | Initialize query search |
| 3 | 3 | `3 - 1 = 2` |
| 10 | 4 | `4 - 1 = 3` |
| 21 | 5 | `5 - 1 = 4` |

## Dry run 2

Input: `nums = [5, 2]`, sorted to `[2, 5]`, `queries = [1]`

| `value` | `prefix` before | `prefix` after |
|---:|---|---|
| - | `[0]` | Initialize |
| 2 | `[0]` | `[0, 2]` |
| 5 | `[0, 2]` | `[0, 2, 7]` |

| `query` | `bisect_right(prefix, query)` | Answer |
|---:|---:|---:|
| - | - | Initialize query search |
| 1 | 1 | `1 - 1 = 0`; no non-empty subsequence fits |

## Dry run 3

Input: `nums = [2, 2, 2, 2]`, sorted unchanged, `queries = [4, 5]`

| `value` | `prefix` before | `prefix` after |
|---:|---|---|
| - | `[0]` | Initialize |
| 2 | `[0]` | `[0, 2]` |
| 2 | `[0, 2]` | `[0, 2, 4]` |
| 2 | `[0, 2, 4]` | `[0, 2, 4, 6]` |
| 2 | `[0, 2, 4, 6]` | `[0, 2, 4, 6, 8]` |

| `query` | `bisect_right(prefix, query)` | Answer |
|---:|---:|---:|
| - | - | Initialize query search |
| 4 | 3 | `3 - 1 = 2` |
| 5 | 3 | `3 - 1 = 2` |

## Time and space complexity

- **Time:** `O(n log n + q log n)` for sorting `n` values and answering `q` queries.
- **Space:** `O(n)` for the prefix array.

## Intuition

For any length, the smallest possible subsequence sum comes from choosing the smallest values. Sort once, build cumulative sums, then use `bisect_right` to find how many prefix sums fit each query. Subtract one because the prefix array includes the initial zero.

## Fully commented solution

```python
from bisect import bisect_right


class Solution:
    def answerQueries(self, nums: list[int], queries: list[int]) -> list[int]:
        # For a given length, the smallest values make the smallest sum.
        nums.sort()
        # prefix[x] is the sum of the first x sorted values; zero represents none.
        prefix = [0]
        for value in nums:
            prefix.append(prefix[-1] + value)

        # Find how many prefix sums fit; remove the sentinel from the length.
        return [bisect_right(prefix, query) - 1 for query in queries]
```

# [560. Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/)

**Difficulty:** Medium  |  **Pattern:** Prefix sum + frequency map

## Problem statement

Count the non-empty contiguous subarrays whose sum equals `k`. Values may be negative, so a sliding window is not generally valid.

## Examples

1. `nums = [1, 1, 1]`, `k = 2` → `2`.
2. `nums = [1, 2, 3]`, `k = 3` → `2`.

## Python 3 signature

```python
class Solution:
    def subarraySum(self, nums: List[int], k: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def subarraySum(self, nums: list[int], k: int) -> int:
        counts = {0: 1}
        prefix = 0
        answer = 0

        for value in nums:
            prefix += value
            answer += counts.get(prefix - k, 0)
            counts[prefix] = counts.get(prefix, 0) + 1

        return answer
```

## Dry run 1

Input: `nums = [1, 1, 1]`, `k = 2`

| `value` | `prefix` | `prefix - k` | `counts[prefix - k]` | `answer` after check | `counts` after update |
|---:|---:|---:|---:|---:|---|
| - | 0 | - | - | 0 | Initialize `counts = {0: 1}` |
| 1 | 1 | -1 | 0 | 0 | `{0: 1, 1: 1}` |
| 1 | 2 | 0 | 1 | 1 | `{0: 1, 1: 1, 2: 1}` |
| 1 | 3 | 1 | 1 | 2 | `{0: 1, 1: 1, 2: 1, 3: 1}` |

## Dry run 2

Input: `nums = [1, 2, 3]`, `k = 3`

| `value` | `prefix` | `prefix - k` | `counts[prefix - k]` | `answer` after check | `counts` after update |
|---:|---:|---:|---:|---:|---|
| - | 0 | - | - | 0 | Initialize `counts = {0: 1}` |
| 1 | 1 | -2 | 0 | 0 | `{0: 1, 1: 1}` |
| 2 | 3 | 0 | 1 | 1 | `{0: 1, 1: 1, 3: 1}` |
| 3 | 6 | 3 | 1 | 2 | `{0: 1, 1: 1, 3: 1, 6: 1}` |

## Dry run 3

Input: `nums = [1, -1, 0]`, `k = 0`

| `value` | `prefix` | `prefix - k` | `counts[prefix - k]` | `answer` after check | `counts` after update |
|---:|---:|---:|---:|---:|---|
| - | 0 | - | - | 0 | Initialize `counts = {0: 1}` |
| 1 | 1 | 1 | 0 | 0 | `{0: 1, 1: 1}` |
| -1 | 0 | 0 | 1 | 1 | `{0: 2, 1: 1}` |
| 0 | 0 | 0 | 2 | 3 | `{0: 3, 1: 1}` |

Result: `3`

## Time and space complexity

- **Time:** `O(n)` average; each prefix state uses constant-time hash-map operations.
- **Space:** `O(n)` for prefix frequencies.

## Intuition

If the current prefix sum is `prefix`, a subarray ending here sums to `k` whenever an earlier prefix was `prefix - k`. Add the frequency of that earlier state to the answer, then record the current prefix. Seed `{0: 1}` so subarrays starting at index zero are counted.

## Fully commented solution

```python
class Solution:
    def subarraySum(self, nums: list[int], k: int) -> int:
        # Seed the empty prefix so subarrays beginning at index 0 are counted.
        counts = {0: 1}
        prefix = 0  # Sum of values processed so far.
        answer = 0  # Number of matching non-empty subarrays found so far.

        for value in nums:
            prefix += value
            # An earlier prefix of prefix-k makes the intervening sum equal k.
            answer += counts.get(prefix - k, 0)
            # Record after lookup so this prefix cannot pair with itself.
            counts[prefix] = counts.get(prefix, 0) + 1

        return answer
```

# [523. Continuous Subarray Sum](https://leetcode.com/problems/continuous-subarray-sum/)

**Difficulty:** Medium  |  **Pattern:** Prefix remainder + earliest index

## Problem statement

Return `True` if a contiguous subarray of length at least two has a sum that is a multiple of `k`; otherwise, return `False`.

## Examples

1. `nums = [23, 2, 4, 6, 7]`, `k = 6` → `True`; `[2, 4]` sums to `6`.
2. `nums = [1, 2, 3]`, `k = 7` → `False`.

## Python 3 signature

```python
class Solution:
    def checkSubarraySum(self, nums: List[int], k: int) -> bool:
```

## Interview-grade solution

```python
class Solution:
    def checkSubarraySum(self, nums: list[int], k: int) -> bool:
        first_index = {0: -1}
        remainder = 0

        for index, value in enumerate(nums):
            remainder = (remainder + value) % k
            if remainder in first_index:
                if index - first_index[remainder] >= 2:
                    return True
            else:
                first_index[remainder] = index

        return False
```

## Dry run 1

Input: `nums = [23, 2, 4, 6, 7]`, `k = 6`

| `index` | `value` | `remainder` | `first_index[remainder]` before | Distance | `first_index` after iteration | Action |
|---:|---:|---:|---:|---:|---|---|
| - | - | 0 | `{0: -1}` | - | `{0: -1}` | Initialize |
| 0 | 23 | 5 | - | - | `{0: -1, 5: 0}` | Store remainder `5` at index 0 |
| 1 | 2 | 1 | - | - | `{0: -1, 5: 0, 1: 1}` | Store remainder `1` at index 1 |
| 2 | 4 | 5 | 0 | 2 | `{0: -1, 5: 0, 1: 1}` | Distance is at least 2; return `True` |

## Dry run 2

Input: `nums = [1, 2, 3]`, `k = 7`

| `index` | `value` | `remainder` | `first_index[remainder]` before | Distance | `first_index` after iteration | Action |
|---:|---:|---:|---:|---:|---|---|
| - | - | 0 | `{0: -1}` | - | `{0: -1}` | Initialize |
| 0 | 1 | 1 | - | - | `{0: -1, 1: 0}` | Store remainder `1` at index 0 |
| 1 | 2 | 3 | - | - | `{0: -1, 1: 0, 3: 1}` | Store remainder `3` at index 1 |
| 2 | 3 | 6 | - | - | `{0: -1, 1: 0, 3: 1, 6: 2}` | Store remainder `6` at index 2 |

Result: `False`

## Dry run 3

Input: `nums = [5, 0, 0]`, `k = 3`

| `index` | `value` | `remainder` | `first_index[remainder]` before | Distance | `first_index` after iteration | Action |
|---:|---:|---:|---:|---:|---|---|
| - | - | 0 | `{0: -1}` | - | `{0: -1}` | Initialize |
| 0 | 5 | 2 | - | - | `{0: -1, 2: 0}` | Store remainder `2` at index 0 |
| 1 | 0 | 2 | 0 | 1 | `{0: -1, 2: 0}` | Too short; keep earliest index 0 |
| 2 | 0 | 2 | 0 | 2 | `{0: -1, 2: 0}` | Length is at least 2; return `True` |

## Time and space complexity

- **Time:** `O(n)`; each value is processed once.
- **Space:** `O(min(n, k))` distinct remainders, bounded by `O(n)`.

## Intuition

Two prefixes with the same remainder modulo `k` differ by a multiple of `k`. Store the earliest index for each remainder so the distance is as large as possible; require a distance of at least two for the subarray length.

## Fully commented solution

```python
class Solution:
    def checkSubarraySum(self, nums: list[int], k: int) -> bool:
        # The virtual prefix at -1 allows a valid subarray to start at index 0.
        first_index = {0: -1}
        remainder = 0  # Prefix remainder before reading any values.

        for index, value in enumerate(nums):
            remainder = (remainder + value) % k
            # Equal remainders mean the values between them sum to a multiple of k.
            if remainder in first_index:
                # The index gap must be at least 2 for a subarray of length 2.
                if index - first_index[remainder] >= 2:
                    return True
            else:
                # Keep the earliest occurrence to maximize a future length.
                first_index[remainder] = index

        return False
```

# [525. Contiguous Array](https://leetcode.com/problems/contiguous-array/)

**Difficulty:** Medium  |  **Pattern:** Prefix balance + earliest index

## Problem statement

Return the maximum length of a contiguous subarray containing an equal number of `0`s and `1`s.

## Examples

1. `nums = [0, 1]` → `2`.
2. `nums = [0, 1, 0]` → `2`.

## Python 3 signature

```python
class Solution:
    def findMaxLength(self, nums: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def findMaxLength(self, nums: list[int]) -> int:
        first_index = {0: -1}
        balance = 0
        best = 0

        for index, value in enumerate(nums):
            balance += 1 if value == 1 else -1
            if balance in first_index:
                best = max(best, index - first_index[balance])
            else:
                first_index[balance] = index

        return best
```

## Dry run 1

Input: `nums = [0, 1, 0]`

| `index` | `value` | `balance` after | `first_index[balance]` | Candidate length | `best` after | `first_index` after iteration |
|---:|---:|---:|---:|---:|---:|---|
| - | - | 0 | `{0: -1}` | - | 0 | `{0: -1}`; initialize |
| 0 | 0 | -1 | - | - | 0 | `{0: -1, -1: 0}`; store new balance |
| 1 | 1 | 0 | -1 | 2 | 2 | `{0: -1, -1: 0}` |
| 2 | 0 | -1 | 0 | 2 | 2 | `{0: -1, -1: 0}` |

Result: `2`

## Dry run 2

Input: `nums = [0, 1, 0, 1]`

| `index` | `value` | `balance` after | `first_index[balance]` | Candidate length | `best` after | `first_index` after iteration |
|---:|---:|---:|---:|---:|---:|---|
| - | - | 0 | `{0: -1}` | - | 0 | `{0: -1}`; initialize |
| 0 | 0 | -1 | - | - | 0 | `{0: -1, -1: 0}`; store new balance |
| 1 | 1 | 0 | -1 | 2 | 2 | `{0: -1, -1: 0}` |
| 2 | 0 | -1 | 0 | 2 | 2 | `{0: -1, -1: 0}` |
| 3 | 1 | 0 | -1 | 4 | 4 | `{0: -1, -1: 0}` |

Result: `4`

## Dry run 3

Input: `nums = [0, 0, 1]`

| `index` | `value` | `balance` after | `first_index[balance]` | Candidate length | `best` after | `first_index` after iteration |
|---:|---:|---:|---:|---:|---:|---|
| - | - | 0 | `{0: -1}` | - | 0 | `{0: -1}`; initialize |
| 0 | 0 | -1 | - | - | 0 | `{0: -1, -1: 0}`; store new balance |
| 1 | 0 | -2 | - | - | 0 | `{0: -1, -1: 0, -2: 1}`; store new balance |
| 2 | 1 | -1 | 0 | 2 | 2 | `{0: -1, -1: 0, -2: 1}` |

## Time and space complexity

- **Time:** `O(n)`; one pass over the array.
- **Space:** `O(n)` for the first index of each balance.

## Intuition

Treat each `1` as `+1` and each `0` as `-1`. A subarray has equal counts exactly when its balance change is zero, meaning the same balance appears at both ends. Keep the earliest index for each balance to maximize the length.

## Fully commented solution

```python
class Solution:
    def findMaxLength(self, nums: list[int]) -> int:
        # Balance zero before index 0 allows a matching prefix to start there.
        first_index = {0: -1}
        balance = 0  # Ones minus zeros before processing any values.
        best = 0  # Longest balanced subarray found so far.

        for index, value in enumerate(nums):
            # Encode 1 as +1 and 0 as -1; equal counts then have equal balance.
            balance += 1 if value == 1 else -1
            if balance in first_index:
                # Repeated balance encloses a zero-change, balanced subarray.
                best = max(best, index - first_index[balance])
            else:
                # Keep the earliest index to get the longest possible span.
                first_index[balance] = index

        return best
```

# [930. Binary Subarrays With Sum](https://leetcode.com/problems/binary-subarrays-with-sum/)

**Difficulty:** Medium  |  **Pattern:** Prefix sum + frequency map

## Problem statement

Count the non-empty contiguous subarrays of a binary array whose sum equals `goal`.

## Examples

1. `nums = [1, 0, 1, 0, 1]`, `goal = 2` → `4`.
2. `nums = [0, 0, 0, 0, 0]`, `goal = 0` → `15`.

## Python 3 signature

```python
class Solution:
    def numSubarraysWithSum(self, nums: List[int], goal: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def numSubarraysWithSum(self, nums: list[int], goal: int) -> int:
        counts = {0: 1}
        prefix = 0
        answer = 0

        for value in nums:
            prefix += value
            answer += counts.get(prefix - goal, 0)
            counts[prefix] = counts.get(prefix, 0) + 1

        return answer
```

## Dry run 1

Input: `nums = [1, 0, 1, 0, 1]`, `goal = 2`

| `value` | `prefix` | `prefix - goal` | `counts[prefix - goal]` | `answer` after check | `counts` after update |
|---:|---:|---:|---:|---:|---|
| - | 0 | - | - | 0 | Initialize `counts = {0: 1}` |
| 1 | 1 | -1 | 0 | 0 | `{0: 1, 1: 1}` |
| 0 | 1 | -1 | 0 | 0 | `{0: 1, 1: 2}` |
| 1 | 2 | 0 | 1 | 1 | `{0: 1, 1: 2, 2: 1}` |
| 0 | 2 | 0 | 1 | 2 | `{0: 1, 1: 2, 2: 2}` |
| 1 | 3 | 1 | 2 | 4 | `{0: 1, 1: 2, 2: 2, 3: 1}` |

## Dry run 2

Input: `nums = [0, 0, 0, 0, 0]`, `goal = 0`

| `value` | `prefix` | `prefix - goal` | `counts[prefix - goal]` | `answer` after check | `counts` after update |
|---:|---:|---:|---:|---:|---|
| - | 0 | - | - | 0 | Initialize `counts = {0: 1}` |
| 0 | 0 | 0 | 1 | 1 | `{0: 2}` |
| 0 | 0 | 0 | 2 | 3 | `{0: 3}` |
| 0 | 0 | 0 | 3 | 6 | `{0: 4}` |
| 0 | 0 | 0 | 4 | 10 | `{0: 5}` |
| 0 | 0 | 0 | 5 | 15 | `{0: 6}` |

## Dry run 3

Input: `nums = [1, 1, 1]`, `goal = 2`

| `value` | `prefix` | `prefix - goal` | `counts[prefix - goal]` | `answer` after check | `counts` after update |
|---:|---:|---:|---:|---:|---|
| - | 0 | - | - | 0 | Initialize `counts = {0: 1}` |
| 1 | 1 | -1 | 0 | 0 | `{0: 1, 1: 1}` |
| 1 | 2 | 0 | 1 | 1 | `{0: 1, 1: 1, 2: 1}` |
| 1 | 3 | 1 | 1 | 2 | `{0: 1, 1: 2, 2: 1, 3: 1}` |

## Time and space complexity

- **Time:** `O(n)` average; each prefix uses constant-time hash-map operations.
- **Space:** `O(n)` for prefix frequencies.

## Intuition

When the current prefix is `prefix`, every earlier prefix equal to `prefix - goal` identifies a subarray ending here with sum `goal`. Add that frequency to the answer, then record the current prefix. Starting with `{0: 1}` handles subarrays beginning at index zero.

## Fully commented solution

```python
class Solution:
    def numSubarraysWithSum(self, nums: list[int], goal: int) -> int:
        # Seed the empty prefix so subarrays starting at index 0 are counted.
        counts = {0: 1}
        prefix = 0  # Sum of values processed so far.
        answer = 0  # Number of matching non-empty subarrays found so far.

        for value in nums:
            prefix += value
            # Prior prefixes at prefix-goal start subarrays ending here.
            answer += counts.get(prefix - goal, 0)
            # Count this prefix only after checking non-empty subarrays.
            counts[prefix] = counts.get(prefix, 0) + 1

        return answer
```

# [974. Subarray Sums Divisible by K](https://leetcode.com/problems/subarray-sums-divisible-by-k/)

**Difficulty:** Medium  |  **Pattern:** Prefix remainder + frequency map

## Problem statement

Count the non-empty contiguous subarrays whose sums are divisible by `k`.

## Examples

1. `nums = [4, 5, 0, -2, -3, 1]`, `k = 5` → `7`.
2. `nums = [5]`, `k = 9` → `0`.

## Python 3 signature

```python
class Solution:
    def subarraysDivByK(self, nums: List[int], k: int) -> int:
```

## Interview-grade solution

```python
from collections import defaultdict


class Solution:
    def subarraysDivByK(self, nums: list[int], k: int) -> int:
        counts = defaultdict(int)
        counts[0] = 1
        remainder = 0
        answer = 0

        for value in nums:
            remainder = (remainder + value) % k
            answer += counts[remainder]
            counts[remainder] += 1

        return answer
```

## Dry run 1

Input: `nums = [4, 5, 0, -2, -3, 1]`, `k = 5`

| `value` | `remainder` | `counts[remainder]` before | `answer` after check | `counts` after iteration |
|---:|---:|---:|---:|---|
| - | 0 | - | 0 | Initialize `counts = {0: 1}` |
| 4 | 4 | 0 | 0 | `{0: 1, 4: 1}` |
| 5 | 4 | 1 | 1 | `{0: 1, 4: 2}` |
| 0 | 4 | 2 | 3 | `{0: 1, 4: 3}` |
| -2 | 2 | 0 | 3 | `{0: 1, 2: 1, 4: 3}` |
| -3 | 4 | 3 | 6 | `{0: 1, 2: 1, 4: 4}` |
| 1 | 0 | 1 | 7 | `{0: 2, 2: 1, 4: 4}` |

## Dry run 2

Input: `nums = [5]`, `k = 9`

| `value` | `remainder` | `counts[remainder]` before | `answer` after check | `counts` after iteration |
|---:|---:|---:|---:|---|
| - | 0 | - | 0 | Initialize `counts = {0: 1}` |
| 5 | 5 | 0 | 0 | `{0: 1, 5: 1}` |

Result: `0`

## Dry run 3

Input: `nums = [-1, 2, 9]`, `k = 5`

| `value` | `remainder` | `counts[remainder]` before | `answer` after check | `counts` after iteration |
|---:|---:|---:|---:|---|
| - | 0 | - | 0 | Initialize `counts = {0: 1}` |
| -1 | 4 | 0 | 0 | `{0: 1, 4: 1}` |
| 2 | 1 | 0 | 0 | `{0: 1, 4: 1, 1: 1}` |
| 9 | 0 | 1 | 1 | `{0: 2, 4: 1, 1: 1}` |

Result: `1`

## Time and space complexity

- **Time:** `O(n)` average; each value uses constant-time hash-map operations.
- **Space:** `O(min(n, k))` distinct remainders, bounded by `O(n)`.

## Intuition

Two prefixes with the same remainder modulo `k` differ by a multiple of `k`. For each new remainder, add the number of earlier prefixes with that remainder; each one starts a valid subarray ending here.

## Fully commented solution

```python
from collections import defaultdict


class Solution:
    def subarraysDivByK(self, nums: list[int], k: int) -> int:
        counts = defaultdict(int)  # Frequencies of prefix remainders seen so far.
        counts[0] = 1  # Empty prefix lets subarrays starting at index 0 count.
        remainder = 0  # Prefix remainder before any values are processed.
        answer = 0  # Number of divisible subarrays found so far.

        for value in nums:
            remainder = (remainder + value) % k
            # Matching earlier remainders make the intervening sum divisible by k.
            answer += counts[remainder]
            counts[remainder] += 1  # Include this prefix for future subarrays.

        return answer
```

# [1248. Count Number of Nice Subarrays](https://leetcode.com/problems/count-number-of-nice-subarrays/)

**Difficulty:** Medium  |  **Pattern:** Prefix odd-count + frequency map

## Problem statement

Count the contiguous subarrays containing exactly `k` odd numbers.

## Examples

1. `nums = [1, 1, 2, 1, 1]`, `k = 3` → `2`.
2. `nums = [2, 4, 6]`, `k = 1` → `0`.

## Python 3 signature

```python
class Solution:
    def numberOfSubarrays(self, nums: List[int], k: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def numberOfSubarrays(self, nums: list[int], k: int) -> int:
        counts = {0: 1}
        odd_count = 0
        answer = 0

        for value in nums:
            odd_count += value % 2
            answer += counts.get(odd_count - k, 0)
            counts[odd_count] = counts.get(odd_count, 0) + 1

        return answer
```

## Dry run 1

Input: `nums = [1, 1, 2, 1, 1]`, `k = 3`

| `value` | `odd_count` | `odd_count - k` | `counts[odd_count - k]` | `answer` after check | `counts` after iteration |
|---:|---:|---:|---:|---:|---|
| - | 0 | - | - | 0 | Initialize `counts = {0: 1}` |
| 1 | 1 | -2 | 0 | 0 | `{0: 1, 1: 1}` |
| 1 | 2 | -1 | 0 | 0 | `{0: 1, 1: 1, 2: 1}` |
| 2 | 2 | -1 | 0 | 0 | `{0: 1, 1: 1, 2: 2}` |
| 1 | 3 | 0 | 1 | 1 | `{0: 1, 1: 1, 2: 2, 3: 1}` |
| 1 | 4 | 1 | 1 | 2 | `{0: 1, 1: 1, 2: 2, 3: 1, 4: 1}` |

## Dry run 2

Input: `nums = [2, 4, 6]`, `k = 1`

| `value` | `odd_count` | `odd_count - k` | `counts[odd_count - k]` | `answer` after check | `counts` after iteration |
|---:|---:|---:|---:|---:|---|
| - | 0 | - | - | 0 | Initialize `counts = {0: 1}` |
| 2 | 0 | -1 | 0 | 0 | `{0: 2}` |
| 4 | 0 | -1 | 0 | 0 | `{0: 3}` |
| 6 | 0 | -1 | 0 | 0 | `{0: 4}` |

Result: `0`

## Dry run 3

Input: `nums = [2, 1, 4, 6, 3, 2]`, `k = 0`

| `value` | `odd_count` | `odd_count - k` | `counts[odd_count - k]` | `answer` after check | `counts` after iteration |
|---:|---:|---:|---:|---:|---|
| - | 0 | - | - | 0 | Initialize `counts = {0: 1}` |
| 2 | 0 | 0 | 1 | 1 | `{0: 2}` |
| 1 | 1 | 1 | 0 | 1 | `{0: 2, 1: 1}` |
| 4 | 1 | 1 | 1 | 2 | `{0: 2, 1: 2}` |
| 6 | 1 | 1 | 2 | 4 | `{0: 2, 1: 3}` |
| 3 | 2 | 2 | 0 | 4 | `{0: 2, 1: 3, 2: 1}` |
| 2 | 2 | 2 | 1 | 5 | `{0: 2, 1: 3, 2: 2}` |

Result: `5`

## Time and space complexity

- **Time:** `O(n)` average; one pass with hash-map frequency lookups.
- **Space:** `O(n)` for the odd-count frequencies.

## Intuition

Track how many odd values have appeared in each prefix. A subarray contains exactly `k` odds when its ending prefix has `k` more odds than an earlier prefix; look up the frequency of `odd_count - k`.

## Fully commented solution

```python
class Solution:
    def numberOfSubarrays(self, nums: list[int], k: int) -> int:
        counts = {0: 1}  # Empty prefix supports subarrays starting at index 0.
        odd_count = 0  # Number of odd values processed so far.
        answer = 0  # Number of subarrays with exactly k odd values.

        for value in nums:
            odd_count += value % 2  # Add 1 for odd values and 0 for even ones.
            # Earlier prefixes k odds behind start valid subarrays here.
            answer += counts.get(odd_count - k, 0)
            counts[odd_count] = counts.get(odd_count, 0) + 1

        return answer
```

# [1590. Make Sum Divisible by P](https://leetcode.com/problems/make-sum-divisible-by-p/)

**Difficulty:** Medium  |  **Pattern:** Prefix remainder + latest-index map

## Problem statement

Remove the shortest contiguous subarray so the remaining sum is divisible by `p`. Return its length, or `-1` if doing so would require removing the entire array.

## Examples

1. `nums = [3, 1, 4, 2]`, `p = 6` → `1`; remove `[4]`.
2. `nums = [6, 3, 5, 2]`, `p = 9` → `2`; remove `[5, 2]`.

## Python 3 signature

```python
class Solution:
    def minSubarray(self, nums: List[int], p: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def minSubarray(self, nums: list[int], p: int) -> int:
        total_remainder = sum(nums) % p
        if total_remainder == 0:
            return 0

        last_index = {0: -1}
        remainder = 0
        best = len(nums)

        for index, value in enumerate(nums):
            remainder = (remainder + value) % p
            needed = (remainder - total_remainder) % p
            if needed in last_index:
                best = min(best, index - last_index[needed])
            last_index[remainder] = index

        return -1 if best == len(nums) else best
```

## Dry run 1

Input: `nums = [3, 1, 4, 2]`, `p = 6`, `total_remainder = 4`

| `index` | `value` | `remainder` | `needed` | `last_index[needed]` | `best` after check | `last_index` after iteration |
|---:|---:|---:|---:|---:|---:|---|
| - | - | 0 | - | - | 4 | Initialize `last_index = {0: -1}` |
| 0 | 3 | 3 | 5 | - | 4 | `{0: -1, 3: 0}` |
| 1 | 1 | 4 | 0 | -1 | 2 | `{0: -1, 3: 0, 4: 1}` |
| 2 | 4 | 2 | 4 | 1 | 1 | `{0: -1, 3: 0, 4: 1, 2: 2}` |
| 3 | 2 | 4 | 0 | -1 | 1 | `{0: -1, 3: 0, 4: 3, 2: 2}` |

Result: `1`

## Dry run 2

Input: `nums = [6, 3, 5, 2]`, `p = 9`, `total_remainder = 7`

| `index` | `value` | `remainder` | `needed` | `last_index[needed]` | `best` after check | `last_index` after iteration |
|---:|---:|---:|---:|---:|---:|---|
| - | - | 0 | - | - | 4 | Initialize `last_index = {0: -1}` |
| 0 | 6 | 6 | 8 | - | 4 | `{0: -1, 6: 0}` |
| 1 | 3 | 0 | 2 | - | 4 | `{0: 1, 6: 0}` |
| 2 | 5 | 5 | 7 | - | 4 | `{0: 1, 6: 0, 5: 2}` |
| 3 | 2 | 7 | 0 | 1 | 2 | `{0: 1, 6: 0, 5: 2, 7: 3}` |

Result: `2`

## Dry run 3

Input: `nums = [1, 2, 3]`, `p = 7`, `total_remainder = 6`

| `index` | `value` | `remainder` | `needed` | `last_index[needed]` | `best` after check | `last_index` after iteration |
|---:|---:|---:|---:|---:|---:|---|
| - | - | 0 | - | - | 3 | Initialize `last_index = {0: -1}` |
| 0 | 1 | 1 | 2 | - | 3 | `{0: -1, 1: 0}` |
| 1 | 2 | 3 | 4 | - | 3 | `{0: -1, 1: 0, 3: 1}` |
| 2 | 3 | 6 | 0 | -1 | 3 | `{0: -1, 1: 0, 3: 1, 6: 2}` |

The only matching removal is the entire array, so return `-1`.

## Time and space complexity

- **Time:** `O(n)` average; each prefix remainder is processed once.
- **Space:** `O(n)` for the latest index of each remainder.

## Intuition

Let `total_remainder` be the amount that must be removed modulo `p`. For a subarray ending at the current index, its prefix remainder must differ from the current remainder by `total_remainder`. Store the latest index for each remainder to find the shortest such interval.

## Fully commented solution

```python
class Solution:
    def minSubarray(self, nums: list[int], p: int) -> int:
        total_remainder = sum(nums) % p  # Remainder that the removed range must match.
        if total_remainder == 0:
            return 0  # The full sum already satisfies divisibility.

        last_index = {0: -1}  # Virtual prefix allows a removal starting at index 0.
        remainder = 0  # Prefix remainder before processing values.
        best = len(nums)  # Start with the invalid option of removing everything.

        for index, value in enumerate(nums):
            remainder = (remainder + value) % p
            needed = (remainder - total_remainder) % p
            if needed in last_index:
                # The latest matching prefix gives the shortest removal ending here.
                best = min(best, index - last_index[needed])
            # Keep the latest index because this problem minimizes interval length.
            last_index[remainder] = index

        # Removing the entire array is not allowed.
        return -1 if best == len(nums) else best
```

# [1124. Longest Well-Performing Interval](https://leetcode.com/problems/longest-well-performing-interval/)

**Difficulty:** Medium  |  **Pattern:** Transformed prefix score + earliest index

## Problem statement

Return the longest interval where the number of days with more than 8 hours worked exceeds the number of days with 8 hours or less.

## Examples

1. `hours = [9, 9, 6, 0, 6, 6, 9]` → `3`.
2. `hours = [6, 6, 6]` → `0`.

## Python 3 signature

```python
class Solution:
    def longestWPI(self, hours: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def longestWPI(self, hours: list[int]) -> int:
        first_index = {0: -1}
        score = 0
        best = 0

        for index, hour in enumerate(hours):
            score += 1 if hour > 8 else -1
            if score > 0:
                best = index + 1
            else:
                if score not in first_index:
                    first_index[score] = index
                if score - 1 in first_index:
                    best = max(best, index - first_index[score - 1])

        return best
```

## Dry run 1

Input: `hours = [9, 9, 6, 0, 6, 6, 9]`

| `index` | `hour` | `score` after | `best` after | `first_index` after iteration | Action |
|---:|---:|---:|---:|---|---|
| - | - | 0 | 0 | `{0: -1}` | Initialize |
| 0 | 9 | 1 | 1 | `{0: -1}` | Positive score; interval from start |
| 1 | 9 | 2 | 2 | `{0: -1}` | Positive score; interval from start |
| 2 | 6 | 1 | 3 | `{0: -1}` | Positive score; interval from start |
| 3 | 0 | 0 | 3 | `{0: -1}` | No new score; `score - 1` absent |
| 4 | 6 | -1 | 3 | `{0: -1, -1: 4}` | Store first index for score `-1` |
| 5 | 6 | -2 | 3 | `{0: -1, -1: 4, -2: 5}` | Store first index for score `-2` |
| 6 | 9 | -1 | 3 | `{0: -1, -1: 4, -2: 5}` | `score - 1` first seen at 5; candidate length 1 |

## Dry run 2

Input: `hours = [6, 6, 6]`

| `index` | `hour` | `score` after | `best` after | `first_index` after iteration | Action |
|---:|---:|---:|---:|---|---|
| - | - | 0 | 0 | `{0: -1}` | Initialize |
| 0 | 6 | -1 | 0 | `{0: -1, -1: 0}` | Store first index for score `-1` |
| 1 | 6 | -2 | 0 | `{0: -1, -1: 0, -2: 1}` | Store first index for score `-2` |
| 2 | 6 | -3 | 0 | `{0: -1, -1: 0, -2: 1, -3: 2}` | Store first index for score `-3` |

Result: `0`

## Dry run 3

Input: `hours = [6, 9, 6, 9, 6, 9]`

| `index` | `hour` | `score` after | `best` after | `first_index` after iteration | Action |
|---:|---:|---:|---:|---|---|
| - | - | 0 | 0 | `{0: -1}` | Initialize |
| 0 | 6 | -1 | 0 | `{0: -1, -1: 0}` | Store first index for score `-1` |
| 1 | 9 | 0 | 1 | `{0: -1, -1: 0}` | `score - 1` first seen at 0; candidate length 1 |
| 2 | 6 | -1 | 1 | `{0: -1, -1: 0}` | Score already stored; no longer interval found |
| 3 | 9 | 0 | 3 | `{0: -1, -1: 0}` | `score - 1` first seen at 0; candidate length 3 |
| 4 | 6 | -1 | 3 | `{0: -1, -1: 0}` | Score already stored; no longer interval found |
| 5 | 9 | 0 | 5 | `{0: -1, -1: 0}` | `score - 1` first seen at 0; candidate length 5 |

Result: `5`

## Time and space complexity

- **Time:** `O(n)`; one pass over the hours.
- **Space:** `O(n)` for the first index of each non-positive score.

## Intuition

Convert each tiring day (`hour > 8`) to `+1` and each other day to `-1`. A well-performing interval has a positive score. Positive prefixes give valid intervals from index zero; otherwise, an earlier prefix one point lower identifies a positive-sum interval ending here.

## Fully commented solution

```python
class Solution:
    def longestWPI(self, hours: list[int]) -> int:
        first_index = {0: -1}  # Virtual score before index 0 supports full-prefix intervals.
        score = 0  # Running tiring-minus-non-tiring balance.
        best = 0  # Longest well-performing interval found so far.

        for index, hour in enumerate(hours):
            # A tiring day raises the score; every other day lowers it.
            score += 1 if hour > 8 else -1
            if score > 0:
                # The entire prefix has more tiring days than non-tiring days.
                best = index + 1
            else:
                if score not in first_index:
                    # Preserve the earliest occurrence for the longest span.
                    first_index[score] = index
                if score - 1 in first_index:
                    # A prefix one point lower makes the intervening score positive.
                    best = max(best, index - first_index[score - 1])

        return best
```

# [1442. Count Triplets That Can Form Two Arrays of Equal XOR](https://leetcode.com/problems/count-triplets-that-can-form-two-arrays-of-equal-xor/)

**Difficulty:** Medium  |  **Pattern:** Prefix XOR + equal-state counting

## Problem statement

Count index triplets `i < j <= k` where the XOR of `arr[i:j]` equals the XOR of `arr[j:k + 1]`.

## Examples

1. `arr = [2, 3, 1, 6, 7]` → `4`.
2. `arr = [1, 1, 1, 1, 1]` → `10`.

## Python 3 signature

```python
class Solution:
    def countTriplets(self, arr: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def countTriplets(self, arr: list[int]) -> int:
        prefix = [0]
        for value in arr:
            prefix.append(prefix[-1] ^ value)

        answer = 0
        for i in range(len(arr)):
            for k in range(i + 1, len(arr)):
                if prefix[i] == prefix[k + 1]:
                    answer += k - i

        return answer
```

## Dry run 1

Input: `arr = [2, 3, 1, 6, 7]`

| `value` | `prefix` before | `prefix` after |
|---:|---|---|
| - | `[0]` | Initialize |
| 2 | `[0]` | `[0, 2]` |
| 3 | `[0, 2]` | `[0, 2, 1]` |
| 1 | `[0, 2, 1]` | `[0, 2, 1, 0]` |
| 6 | `[0, 2, 1, 0]` | `[0, 2, 1, 0, 6]` |
| 7 | `[0, 2, 1, 0, 6]` | `[0, 2, 1, 0, 6, 1]` |

| `i` | `k` | `prefix[i]` | `prefix[k + 1]` | Triplets added (`k - i`) | `answer` |
|---:|---:|---:|---:|---:|---:|
| - | - | - | - | 0 | Initialize `answer = 0` |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 0 | 2 | 0 | 0 | 2 | 2 |
| 0 | 3 | 0 | 6 | 0 | 2 |
| 0 | 4 | 0 | 1 | 0 | 2 |
| 1 | 2 | 2 | 0 | 0 | 2 |
| 1 | 3 | 2 | 6 | 0 | 2 |
| 1 | 4 | 2 | 1 | 0 | 2 |
| 2 | 3 | 1 | 6 | 0 | 2 |
| 2 | 4 | 1 | 1 | 2 | 4 |
| 3 | 4 | 0 | 1 | 0 | 4 |

## Dry run 2

Input: `arr = [1, 1, 1, 1, 1]`

Prefix XOR: `[0, 1, 0, 1, 0, 1]`

| `i` | `k` | `prefix[i]` | `prefix[k + 1]` | Triplets added (`k - i`) | `answer` |
|---:|---:|---:|---:|---:|---:|
| - | - | - | - | 0 | Initialize `answer = 0` |
| 0 | 1 | 0 | 0 | 1 | 1 |
| 0 | 2 | 0 | 1 | 0 | 1 |
| 0 | 3 | 0 | 0 | 3 | 4 |
| 0 | 4 | 0 | 1 | 0 | 4 |
| 1 | 2 | 1 | 1 | 1 | 5 |
| 1 | 3 | 1 | 0 | 0 | 5 |
| 1 | 4 | 1 | 1 | 3 | 8 |
| 2 | 3 | 0 | 0 | 1 | 9 |
| 2 | 4 | 0 | 1 | 0 | 9 |
| 3 | 4 | 1 | 1 | 1 | 10 |

## Dry run 3

Input: `arr = [1, 2, 3]`

Prefix XOR: `[0, 1, 3, 0]`

| `i` | `k` | `prefix[i]` | `prefix[k + 1]` | Triplets added (`k - i`) | `answer` |
|---:|---:|---:|---:|---:|---:|
| - | - | - | - | 0 | Initialize `answer = 0` |
| 0 | 1 | 0 | 3 | 0 | 0 |
| 0 | 2 | 0 | 0 | 2 | 2 |
| 1 | 2 | 1 | 0 | 0 | 2 |

Result: `2`

## Time and space complexity

- **Time:** `O(n^2)` for the two index loops, plus `O(n)` to build prefix XOR.
- **Space:** `O(n)` for the prefix XOR array.

## Intuition

If `prefix[i] == prefix[k + 1]`, the XOR from `i` through `k` is zero. XOR can then be split at any `j` with `i < j <= k` into two equal parts, giving `k - i` valid triplets for that pair `(i, k)`.

## Fully commented solution

```python
class Solution:
    def countTriplets(self, arr: list[int]) -> int:
        prefix = [0]  # Prefix XOR before index 0 is the identity value.
        for value in arr:
            prefix.append(prefix[-1] ^ value)

        answer = 0  # Number of valid index triplets found so far.
        for i in range(len(arr)):
            for k in range(i + 1, len(arr)):
                # Equal outer prefixes mean XOR of arr[i:k+1] is zero.
                if prefix[i] == prefix[k + 1]:
                    # Any split j with i < j <= k gives equal XOR parts.
                    answer += k - i

        return answer
```
