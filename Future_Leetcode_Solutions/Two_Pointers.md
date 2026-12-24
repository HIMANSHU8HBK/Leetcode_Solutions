# [1. Two Sum](https://leetcode.com/problems/two-sum/)

**Difficulty:** Easy  |  **Pattern:** Hash map / complement lookup

## Problem statement

Given an integer array and a target, return the indices of two distinct elements whose values add up to the target. Exactly one valid pair exists.

## Examples

1. `nums = [2, 7, 11, 15]`, `target = 9` → `[0, 1]` because `nums[0] + nums[1] = 9`.
2. `nums = [3, 3]`, `target = 6` → `[0, 1]`; the equal values are at different indices.

## Python 3 signature

```python
class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
```

## Interview-grade solution

```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        seen = {}

        for i, value in enumerate(nums):
            need = target - value
            if need in seen:
                return [seen[need], i]
            seen[value] = i

        return []
```

## Dry run 1

Input: `nums = [2, 7, 11, 15]`, `target = 9`

| `i` | `value` | `need` | `seen` before lookup | Action |
|---:|---:|---:|---|---|
| - | - | - | `{}` | Initialize |
| 0 | 2 | 7 | `{}` | Add `2: 0` |
| 1 | 7 | 2 | `{2: 0}` | Found `2`; return `[0, 1]` |

## Dry run 2

Input: `nums = [3, 3]`, `target = 6`

| `i` | `value` | `need` | `seen` before lookup | Action |
|---:|---:|---:|---|---|
| - | - | - | `{}` | Initialize |
| 0 | 3 | 3 | `{}` | Add `3: 0` |
| 1 | 3 | 3 | `{3: 0}` | Found earlier `3` at index 0; return `[0, 1]` |

## Dry run 3

Input: `nums = [5, 1, 8, 3, 10, 4]`, `target = 14`

| `i` | `value` | `need` | `seen` before lookup | Action |
|---:|---:|---:|---|---|
| - | - | - | `{}` | Initialize |
| 0 | 5 | 9 | `{}` | Add `5: 0` |
| 1 | 1 | 13 | `{5: 0}` | Add `1: 1` |
| 2 | 8 | 6 | `{5: 0, 1: 1}` | Add `8: 2` |
| 3 | 3 | 11 | `{5: 0, 1: 1, 8: 2}` | Add `3: 3` |
| 4 | 10 | 4 | `{5: 0, 1: 1, 8: 2, 3: 3}` | Add `10: 4` |
| 5 | 4 | 10 | `{5: 0, 1: 1, 8: 2, 3: 3, 10: 4}` | Found `10`; return `[4, 5]` |

## Time and space complexity

- **Time:** `O(n)` average, with one hash-map lookup per element.
- **Space:** `O(n)` in the worst case for the stored values.

## Intuition

For each value `x`, its partner must be `target - x`. A map lets us check in average `O(1)` time whether that complement appeared earlier. Looking up before inserting guarantees the two indices are distinct. Brute force checks every pair in `O(n^2)` time; this single pass reduces the time to `O(n)`.

# [167. Two Sum II - Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)

**Difficulty:** Easy  |  **Pattern:** Two pointers on a sorted array

## Problem statement

Given a sorted integer array and a target, find the two distinct elements that sum to the target. Return their positions using 1-based indexing. Exactly one pair exists.

## Examples

1. `numbers = [2, 7, 11, 15]`, `target = 9` → `[1, 2]`.
2. `numbers = [2, 3, 4]`, `target = 6` → `[1, 3]`.

## Python 3 signature

```python
class Solution:
    def twoSum(self, numbers: List[int], target: int) -> List[int]:
```

## Interview-grade solution

```python
class Solution:
    def twoSum(self, numbers: list[int], target: int) -> list[int]:
        left, right = 0, len(numbers) - 1

        while left < right:
            total = numbers[left] + numbers[right]
            if total == target:
                return [left + 1, right + 1]
            if total < target:
                left += 1
            else:
                right -= 1

        return []
```

## Dry run 1

Input: `numbers = [2, 7, 11, 15]`, `target = 9`

| `left` | `right` | `numbers[left]` | `numbers[right]` | `total` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | Initialize `left = 0`, `right = 3` |
| 0 | 3 | 2 | 15 | 17 | Too large; decrement `right` |
| 0 | 2 | 2 | 11 | 13 | Too large; decrement `right` |
| 0 | 1 | 2 | 7 | 9 | Match; return `[1, 2]` |

## Dry run 2

Input: `numbers = [2, 3, 4]`, `target = 6`

| `left` | `right` | `numbers[left]` | `numbers[right]` | `total` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | Initialize `left = 0`, `right = 2` |
| 0 | 2 | 2 | 4 | 6 | Match; return `[1, 3]` |

## Dry run 3

Input: `numbers = [1, 2, 4, 7, 11, 15, 20]`, `target = 18`

| `left` | `right` | `numbers[left]` | `numbers[right]` | `total` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | Initialize `left = 0`, `right = 6` |
| 0 | 6 | 1 | 20 | 21 | Too large; decrement `right` |
| 0 | 5 | 1 | 15 | 16 | Too small; increment `left` |
| 1 | 5 | 2 | 15 | 17 | Too small; increment `left` |
| 2 | 5 | 4 | 15 | 19 | Too large; decrement `right` |
| 2 | 4 | 4 | 11 | 15 | Too small; increment `left` |
| 3 | 4 | 7 | 11 | 18 | Match; return `[4, 5]` |

## Time and space complexity

- **Time:** `O(n)`; each pointer moves inward at most `n` times total.
- **Space:** `O(1)`; only the two pointers and current sum are stored.

## Intuition

Start with the smallest and largest remaining values. If `total` is too small, moving `left` right is the only way to increase the sum; if it is too large, moving `right` left is the only way to decrease it. Sorted order lets each comparison discard one pointer position without missing a valid pair, avoiding the `O(n^2)` brute-force search.

# [15. 3Sum](https://leetcode.com/problems/3sum/)

**Difficulty:** Medium  |  **Pattern:** Sorting + fixed anchor + two pointers

## Problem statement

Return every unique triplet of distinct indices whose values sum to zero. Do not include duplicate value-triplets; return an empty list if no triplet exists.

## Examples

1. `nums = [-1, 0, 1, 2, -1, -4]` → `[[-1, -1, 2], [-1, 0, 1]]`.
2. `nums = [0, 0, 0, 0]` → `[[0, 0, 0]]`; repeated values form just one unique triplet.

## Python 3 signature

```python
class Solution:
    def threeSum(self, nums: List[int]) -> List[List[int]]:
```

## Interview-grade solution

```python
class Solution:
    def threeSum(self, nums: list[int]) -> list[list[int]]:
        nums.sort()
        result = []

        for i in range(len(nums) - 2):
            if i > 0 and nums[i] == nums[i - 1]:
                continue

            left, right = i + 1, len(nums) - 1
            while left < right:
                total = nums[i] + nums[left] + nums[right]
                if total == 0:
                    result.append([nums[i], nums[left], nums[right]])
                    left += 1
                    right -= 1
                    while left < right and nums[left] == nums[left - 1]:
                        left += 1
                    while left < right and nums[right] == nums[right + 1]:
                        right -= 1
                elif total < 0:
                    left += 1
                else:
                    right -= 1

        return result
```

## Dry run 1

Input: `nums = [-1, 0, 1, 2, -1, -4]`, sorted to `[-4, -1, -1, 0, 1, 2]`

| `i` | `nums[i]` | `left` | `right` | `total` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | Sort `nums`; initialize `result = []` |
| 0 | -4 | 1 | 5 | -3 | Too small; increment `left` |
| 0 | -4 | 2 | 5 | -3 | Too small; increment `left` |
| 0 | -4 | 3 | 5 | -2 | Too small; increment `left` |
| 0 | -4 | 4 | 5 | -1 | Too small; increment `left` |
| 1 | -1 | 2 | 5 | 0 | Add `[-1, -1, 2]`; move both pointers |
| 1 | -1 | 3 | 4 | 0 | Add `[-1, 0, 1]`; move both pointers |
| 2 | -1 | - | - | - | Same anchor as previous `i`; skip duplicate |
| 3 | 0 | 4 | 5 | 3 | Too large; decrement `right` |

Result: `[[-1, -1, 2], [-1, 0, 1]]`

## Dry run 2

Input: `nums = [0, 0, 0, 0]`

| `i` | `nums[i]` | `left` | `right` | `total` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | Sort `nums`; initialize `result = []` |
| 0 | 0 | 1 | 3 | 0 | Add `[0, 0, 0]`; move both pointers |
| 1 | 0 | - | - | - | Same anchor as previous `i`; skip duplicate |

Result: `[[0, 0, 0]]`

## Dry run 3

Input: `nums = [-4, -2, -1, 0, 1, 2, 3, 5]`, `target = 0`

| `i` | `nums[i]` | `left` | `right` | `total` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | Sort `nums`; initialize `result = []` |
| 0 | -4 | 1 | 7 | -1 | Too small; increment `left` |
| 0 | -4 | 2 | 7 | 0 | Add `[-4, -1, 5]`; move both pointers |
| 0 | -4 | 3 | 6 | -1 | Too small; increment `left` |
| 0 | -4 | 4 | 6 | 0 | Add `[-4, 1, 3]`; move both pointers |
| 1 | -2 | 2 | 7 | 2 | Too large; decrement `right` |
| 1 | -2 | 2 | 6 | 0 | Add `[-2, -1, 3]`; move both pointers |
| 1 | -2 | 3 | 5 | 0 | Add `[-2, 0, 2]`; move both pointers |
| 2 | -1 | 3 | 7 | 4 | Too large; decrement `right` |
| 2 | -1 | 3 | 6 | 2 | Too large; decrement `right` |
| 2 | -1 | 3 | 5 | 1 | Too large; decrement `right` |
| 2 | -1 | 3 | 4 | 0 | Add `[-1, 0, 1]`; move both pointers |
| 3 | 0 | 4 | 7 | 6 | Too large; decrement `right` |
| 3 | 0 | 4 | 6 | 4 | Too large; decrement `right` |
| 3 | 0 | 4 | 5 | 3 | Too large; decrement `right` |
| 4 | 1 | 5 | 7 | 8 | Too large; decrement `right` |
| 4 | 1 | 5 | 6 | 6 | Too large; decrement `right` |
| 5 | 2 | 6 | 7 | 10 | Too large; decrement `right` |

Result: `[[-4, -1, 5], [-4, 1, 3], [-2, -1, 3], [-2, 0, 2], [-1, 0, 1]]`

## Time and space complexity

- **Time:** `O(n^2)` after sorting; each fixed anchor scans the remaining range with two pointers.
- **Space:** `O(n)` worst-case temporary space for Python's in-place sort, plus `O(k)` for the `k` returned triplets.

## Intuition

Sort the array, fix `nums[i]`, then find a pair in the remaining suffix whose sum is `-nums[i]`. If `total < 0`, move `left` forward to increase the sum; if `total > 0`, move `right` backward to decrease it. Skip repeated anchor and pointer values so the result contains unique triplets. This reduces the brute-force `O(n^3)` search to `O(n^2)`.

# [16. 3Sum Closest](https://leetcode.com/problems/3sum-closest/)

**Difficulty:** Medium  |  **Pattern:** Sorting + two pointers + best-so-far

## Problem statement

Choose three distinct values whose sum is closest to `target`, and return that sum. A unique closest sum is guaranteed.

## Examples

1. `nums = [-1, 2, 1, -4]`, `target = 1` → `2`; `-1 + 2 + 1 = 2` is closest.
2. `nums = [0, 0, 0]`, `target = 1` → `0`.

## Python 3 signature

```python
class Solution:
    def threeSumClosest(self, nums: List[int], target: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def threeSumClosest(self, nums: list[int], target: int) -> int:
        nums.sort()
        best = float('inf')

        for i in range(len(nums) - 2):
            left, right = i + 1, len(nums) - 1
            while left < right:
                total = nums[i] + nums[left] + nums[right]
                if abs(total - target) < abs(best - target):
                    best = total
                if total < target:
                    left += 1
                else:
                    right -= 1

        return best
```

## Dry run 1

Input: `nums = [-1, 2, 1, -4]`, sorted to `[-4, -1, 1, 2]`, `target = 1`

| `i` | `nums[i]` | `left` | `right` | `total` | `best` after check | Action |
|---:|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | `inf` | Sort `nums`; initialize `best = inf` |
| 0 | -4 | 1 | 3 | -3 | -3 | Update `best`; too small, increment `left` |
| 0 | -4 | 2 | 3 | -1 | -1 | Update `best`; too small, increment `left` |
| 1 | -1 | 2 | 3 | 2 | 2 | Update `best`; too large, decrement `right` |

Result: `2`

## Dry run 2

Input: `nums = [0, 0, 0]`, `target = 1`

| `i` | `nums[i]` | `left` | `right` | `total` | `best` after check | Action |
|---:|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | `inf` | Sort `nums`; initialize `best = inf` |
| 0 | 0 | 1 | 2 | 0 | 0 | Update `best`; too small, increment `left` |

Result: `0`

## Dry run 3

Input: `nums = [-10, -3, 1, 4, 8]`, `target = 7`

| `i` | `nums[i]` | `left` | `right` | `total` | `best` after check | Action |
|---:|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | `inf` | Sort `nums`; initialize `best = inf` |
| 0 | -10 | 1 | 4 | -5 | -5 | Update `best`; too small, increment `left` |
| 0 | -10 | 2 | 4 | -1 | -1 | Update `best`; too small, increment `left` |
| 0 | -10 | 3 | 4 | 2 | 2 | Update `best`; too small, increment `left` |
| 1 | -3 | 2 | 4 | 6 | 6 | Update `best`; too small, increment `left` |
| 1 | -3 | 3 | 4 | 9 | 6 | Keep `best`; too large, decrement `right` |
| 2 | 1 | 3 | 4 | 13 | 6 | Keep `best`; too large, decrement `right` |

Result: `6`

## Time and space complexity

- **Time:** `O(n^2)` after sorting; each anchor scans the remaining range with two pointers.
- **Space:** `O(n)` worst-case temporary space for Python's in-place sort; the scan itself uses `O(1)` extra space.

## Intuition

Sort the values and track the closest sum found in `best`. For each fixed `nums[i]`, move two pointers inward: when `total < target`, increase `left` to raise the sum; otherwise decrease `right` to lower it. Update `best` only when the new sum is closer, using `abs(total - target)`. This improves on checking all triplets in `O(n^3)` time.

# [18. 4Sum](https://leetcode.com/problems/4sum/)

**Difficulty:** Medium  |  **Pattern:** Sorting + two fixed indices + two pointers

## Problem statement

Return all unique quadruplets of distinct indices whose values sum to `target`. Do not include duplicate value-quadruplets; return an empty list if no solution exists.

## Examples

1. `nums = [1, 0, -1, 0, -2, 2]`, `target = 0` → `[[-2, -1, 1, 2], [-2, 0, 0, 2], [-1, 0, 0, 1]]`.
2. `nums = [2, 2, 2, 2, 2]`, `target = 8` → `[[2, 2, 2, 2]]`.

## Python 3 signature

```python
class Solution:
    def fourSum(self, nums: List[int], target: int) -> List[List[int]]:
```

## Interview-grade solution

```python
class Solution:
    def fourSum(self, nums: list[int], target: int) -> list[list[int]]:
        nums.sort()
        n = len(nums)
        result = []

        for i in range(n - 3):
            if i > 0 and nums[i] == nums[i - 1]:
                continue

            for j in range(i + 1, n - 2):
                if j > i + 1 and nums[j] == nums[j - 1]:
                    continue

                left, right = j + 1, n - 1
                while left < right:
                    total = nums[i] + nums[j] + nums[left] + nums[right]
                    if total == target:
                        result.append([nums[i], nums[j], nums[left], nums[right]])
                        left += 1
                        right -= 1
                        while left < right and nums[left] == nums[left - 1]:
                            left += 1
                        while left < right and nums[right] == nums[right + 1]:
                            right -= 1
                    elif total < target:
                        left += 1
                    else:
                        right -= 1

        return result
```

## Dry run 1

Input: `nums = [1, 0, -1, 0, -2, 2]`, sorted to `[-2, -1, 0, 0, 1, 2]`, `target = 0`

| `i` | `j` | `left` | `right` | `total` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | Sort `nums`; initialize `result = []` |
| 0 | 1 | 2 | 5 | -1 | Too small; increment `left` |
| 0 | 1 | 3 | 5 | -1 | Too small; increment `left` |
| 0 | 1 | 4 | 5 | 0 | Add `[-2, -1, 1, 2]`; move both pointers |
| 0 | 2 | 3 | 5 | 0 | Add `[-2, 0, 0, 2]`; move both pointers |
| 1 | 2 | 3 | 5 | 1 | Too large; decrement `right` |
| 1 | 2 | 3 | 4 | 0 | Add `[-1, 0, 0, 1]`; move both pointers |
| 1 | 3 | - | - | - | Same `nums[j]` as previous `j`; skip duplicate |
| 2 | 3 | 4 | 5 | 3 | Too large; decrement `right` |

Result: `[[-2, -1, 1, 2], [-2, 0, 0, 2], [-1, 0, 0, 1]]`

## Dry run 2

Input: `nums = [2, 2, 2, 2, 2]`, `target = 8`

| `i` | `j` | `left` | `right` | `total` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | Sort `nums`; initialize `result = []` |
| 0 | 1 | 2 | 4 | 8 | Add `[2, 2, 2, 2]`; move both pointers |
| 0 | 2 | - | - | - | Same `nums[j]` as previous `j`; skip duplicate |
| 1 | - | - | - | - | Same `nums[i]` as previous `i`; skip duplicate |

Result: `[[2, 2, 2, 2]]`

## Dry run 3

Input: `nums = [-5, -2, 0, 1, 4, 6]`, `target = 1`

| `i` | `j` | `left` | `right` | `total` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | Sort `nums`; initialize `result = []` |
| 0 | 1 | 2 | 5 | -1 | Too small; increment `left` |
| 0 | 1 | 3 | 5 | 0 | Too small; increment `left` |
| 0 | 1 | 4 | 5 | 3 | Too large; decrement `right` |
| 0 | 2 | 3 | 5 | 2 | Too large; decrement `right` |
| 0 | 2 | 3 | 4 | 0 | Add `[-5, 0, 1, 4]`; move both pointers |
| 0 | 3 | 4 | 5 | 6 | Too large; decrement `right` |
| 1 | 2 | 3 | 5 | 5 | Too large; decrement `right` |
| 1 | 2 | 3 | 4 | 3 | Too large; decrement `right` |
| 1 | 3 | 4 | 5 | 9 | Too large; decrement `right` |
| 2 | 3 | 4 | 5 | 11 | Too large; decrement `right` |

Result: `[[-5, 0, 1, 4]]`

## Time and space complexity

- **Time:** `O(n^3)` after sorting; two fixed-index loops each scan the remaining range with two pointers.
- **Space:** `O(n)` worst-case temporary space for Python's in-place sort, plus `O(k)` for the `k` returned quadruplets.

## Intuition

Sort the values, fix `nums[i]` and `nums[j]`, then use two pointers to find the remaining pair with sum `target - nums[i] - nums[j]`. A small total means `left` must move right; a large total means `right` must move left. Skipping repeated fixed values and pointer values prevents duplicate quadruplets. This reduces brute force from `O(n^4)` to `O(n^3)`.

# [259. 3Sum Smaller](https://leetcode.com/problems/3sum-smaller/)

**Difficulty:** Medium  |  **Pattern:** Sorting + two pointers + combinatorial counting

## Problem statement

Count index triplets `i < j < k` whose values sum to less than `target`. Different index choices count separately, even when values repeat.

## Examples

1. `nums = [-2, 0, 1, 3]`, `target = 2` → `2`.
2. `nums = [0, 0, 0]`, `target = 1` → `1`.

## Python 3 signature

```python
class Solution:
    def threeSumSmaller(self, nums: List[int], target: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def threeSumSmaller(self, nums: list[int], target: int) -> int:
        nums.sort()
        count = 0

        for i in range(len(nums) - 2):
            left, right = i + 1, len(nums) - 1
            while left < right:
                total = nums[i] + nums[left] + nums[right]
                if total < target:
                    count += right - left
                    left += 1
                else:
                    right -= 1

        return count
```

## Dry run 1

Input: `nums = [-2, 0, 1, 3]`, sorted unchanged, `target = 2`

| `i` | `left` | `right` | `total` | `count` after check | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | - | 0 | Sort `nums`; initialize `count = 0` |
| 0 | 1 | 3 | 1 | 2 | Add `right - left = 2`; increment `left` |
| 0 | 2 | 3 | 2 | 2 | Not smaller; decrement `right` |
| 1 | 2 | 3 | 4 | 2 | Not smaller; decrement `right` |

Result: `2`

## Dry run 2

Input: `nums = [0, 0, 0]`, `target = 1`

| `i` | `left` | `right` | `total` | `count` after check | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | - | 0 | Sort `nums`; initialize `count = 0` |
| 0 | 1 | 2 | 0 | 1 | Add `right - left = 1`; increment `left` |

Result: `1`

## Dry run 3

Input: `nums = [-4, -1, 0, 2, 3, 5]`, `target = 4`

| `i` | `left` | `right` | `total` | `count` after check | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | - | 0 | Sort `nums`; initialize `count = 0` |
| 0 | 1 | 5 | 0 | 4 | Add `right - left = 4`; increment `left` |
| 0 | 2 | 5 | 1 | 7 | Add `right - left = 3`; increment `left` |
| 0 | 3 | 5 | 3 | 9 | Add `right - left = 2`; increment `left` |
| 0 | 4 | 5 | 4 | 9 | Not smaller; decrement `right` |
| 1 | 2 | 5 | 4 | 9 | Not smaller; decrement `right` |
| 1 | 2 | 4 | 2 | 11 | Add `right - left = 2`; increment `left` |
| 1 | 3 | 4 | 4 | 11 | Not smaller; decrement `right` |
| 2 | 3 | 5 | 7 | 11 | Not smaller; decrement `right` |
| 2 | 3 | 4 | 5 | 11 | Not smaller; decrement `right` |

Result: `11`

## Time and space complexity

- **Time:** `O(n^2)` after sorting; each fixed index scans the remaining range with two pointers.
- **Space:** `O(n)` worst-case temporary space for Python's in-place sort; the counting scan uses `O(1)` extra space.

## Intuition

After sorting, fix `nums[i]`. If `nums[i] + nums[left] + nums[right] < target`, then every value between `left` and `right` also forms a valid triplet with `nums[i]` and `nums[left]`. Count all `right - left` such choices at once, then advance `left`. Otherwise, lower the sum by moving `right` left. This replaces brute-force `O(n^3)` enumeration with an `O(n^2)` scan.

## Backlog: needs parent solution review

- [611. Valid Triangle Number](https://leetcode.com/problems/valid-triangle-number/) — The parent implementation appears to undercount. For `[2, 2, 3, 4]`, it counts `2`, but there are `3` valid index triplets. Holding off on copying this solution until the parent source is reviewed.
