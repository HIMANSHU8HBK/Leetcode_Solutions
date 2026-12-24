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

## Fully commented solution

```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        # Map each value already scanned to its index so its complement can be found in O(1) average time.
        seen = {}

        for i, value in enumerate(nums):
            need = target - value  # The value needed to complete the target with this entry.
            if need in seen:
                # Check before inserting so a value cannot pair with itself at the same index.
                return [seen[need], i]
            seen[value] = i

        return []
```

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

## Fully commented solution

```python
class Solution:
    def twoSum(self, numbers: list[int], target: int) -> list[int]:
        # Begin at both ends so sorted order tells which pointer can move toward the target.
        left, right = 0, len(numbers) - 1

        while left < right:
            total = numbers[left] + numbers[right]  # Compare the current pair against the target.
            if total == target:
                # Convert the zero-based pointer positions to the required 1-based positions.
                return [left + 1, right + 1]
            if total < target:
                left += 1
            else:
                right -= 1

        return []
```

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

## Fully commented solution

```python
class Solution:
    def threeSum(self, nums: list[int]) -> list[list[int]]:
        nums.sort()  # Sorting groups duplicates and lets pointer movement control the sum.
        # Collect each value-triplet once; sorting makes duplicate values adjacent.
        result = []

        for i in range(len(nums) - 2):
            if i > 0 and nums[i] == nums[i - 1]:
                continue

            # Search the suffix for a pair that balances the fixed anchor to zero.
            left, right = i + 1, len(nums) - 1
            while left < right:
                total = nums[i] + nums[left] + nums[right]
                if total == 0:
                    result.append([nums[i], nums[left], nums[right]])
                    left += 1
                    right -= 1

                    # Skip equal values so the same triplet is not added again.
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

## Fully commented solution

```python
class Solution:
    def threeSumClosest(self, nums: list[int], target: int) -> int:
        nums.sort()  # Sorted order lets each comparison move the sum toward the target.
        # Start with a sentinel so the first examined triplet becomes the best candidate.
        best = float('inf')

        for i in range(len(nums) - 2):
            # Pair the fixed value with every inward-moving pair in its suffix.
            left, right = i + 1, len(nums) - 1
            while left < right:
                total = nums[i] + nums[left] + nums[right]  # Current candidate used for best-so-far and pointer movement.
                if abs(total - target) < abs(best - target):
                    best = total

                if total < target:
                    left += 1
                else:
                    right -= 1

        return best
```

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

| `i` | `nums[i]` | `j` | `nums[j]` | `left` | `nums[left]` | `right` | `nums[right]` | `total` | Action |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | - | - | - | - | Sort `nums`; initialize `result = []` |
| 0 | -2 | 1 | -1 | 2 | 0 | 5 | 2 | -1 | Too small; increment `left` |
| 0 | -2 | 1 | -1 | 3 | 0 | 5 | 2 | -1 | Too small; increment `left` |
| 0 | -2 | 1 | -1 | 4 | 1 | 5 | 2 | 0 | Add `[-2, -1, 1, 2]`; move both pointers |
| 0 | -2 | 2 | 0 | 3 | 0 | 5 | 2 | 0 | Add `[-2, 0, 0, 2]`; move both pointers |
| 1 | -1 | 2 | 0 | 3 | 0 | 5 | 2 | 1 | Too large; decrement `right` |
| 1 | -1 | 2 | 0 | 3 | 0 | 4 | 1 | 0 | Add `[-1, 0, 0, 1]`; move both pointers |
| 1 | -1 | 3 | 0 | - | - | - | - | - | Same `nums[j]` as previous `j`; skip duplicate |
| 2 | 0 | 3 | 0 | 4 | 1 | 5 | 2 | 3 | Too large; decrement `right` |

Result: `[[-2, -1, 1, 2], [-2, 0, 0, 2], [-1, 0, 0, 1]]`

## Dry run 2

Input: `nums = [2, 2, 2, 2, 2]`, `target = 8`

| `i` | `nums[i]` | `j` | `nums[j]` | `left` | `nums[left]` | `right` | `nums[right]` | `total` | Action |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | - | - | - | - | Sort `nums`; initialize `result = []` |
| 0 | 2 | 1 | 2 | 2 | 2 | 4 | 2 | 8 | Add `[2, 2, 2, 2]`; move both pointers |
| 0 | 2 | 2 | 2 | - | - | - | - | - | Same `nums[j]` as previous `j`; skip duplicate |
| 1 | 2 | - | - | - | - | - | - | - | Same `nums[i]` as previous `i`; skip duplicate |

Result: `[[2, 2, 2, 2]]`

## Dry run 3

Input: `nums = [-5, -2, 0, 1, 4, 6]`, `target = 1`

| `i` | `nums[i]` | `j` | `nums[j]` | `left` | `nums[left]` | `right` | `nums[right]` | `total` | Action |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | - | - | - | - | Sort `nums`; initialize `result = []` |
| 0 | -5 | 1 | -2 | 2 | 0 | 5 | 6 | -1 | Too small; increment `left` |
| 0 | -5 | 1 | -2 | 3 | 1 | 5 | 6 | 0 | Too small; increment `left` |
| 0 | -5 | 1 | -2 | 4 | 4 | 5 | 6 | 3 | Too large; decrement `right` |
| 0 | -5 | 2 | 0 | 3 | 1 | 5 | 6 | 2 | Too large; decrement `right` |
| 0 | -5 | 2 | 0 | 3 | 1 | 4 | 4 | 0 | Add `[-5, 0, 1, 4]`; move both pointers |
| 0 | -5 | 3 | 1 | 4 | 4 | 5 | 6 | 6 | Too large; decrement `right` |
| 1 | -2 | 2 | 0 | 3 | 1 | 5 | 6 | 5 | Too large; decrement `right` |
| 1 | -2 | 2 | 0 | 3 | 1 | 4 | 4 | 3 | Too large; decrement `right` |
| 1 | -2 | 3 | 1 | 4 | 4 | 5 | 6 | 9 | Too large; decrement `right` |
| 2 | 0 | 3 | 1 | 4 | 4 | 5 | 6 | 11 | Too large; decrement `right` |

Result: `[[-5, 0, 1, 4]]`

## Time and space complexity

- **Time:** `O(n^3)` after sorting; two fixed-index loops each scan the remaining range with two pointers.
- **Space:** `O(n)` worst-case temporary space for Python's in-place sort, plus `O(k)` for the `k` returned quadruplets.

## Intuition

Sort the values, fix `nums[i]` and `nums[j]`, then use two pointers to find the remaining pair with sum `target - nums[i] - nums[j]`. A small total means `left` must move right; a large total means `right` must move left. Skipping repeated fixed values and pointer values prevents duplicate quadruplets. This reduces brute force from `O(n^4)` to `O(n^3)`.

## Fully commented solution

```python
class Solution:
    def fourSum(self, nums: list[int], target: int) -> list[list[int]]:
        nums.sort()  # Sorting enables duplicate skipping and the inward two-pointer search.
        n = len(nums)  # Keep the array boundary available to both fixed-index loops.
        # Store only unique value-quadruplets; sorting exposes duplicates for skipping.
        result = []

        for i in range(n - 3):
            if i > 0 and nums[i] == nums[i - 1]:
                continue

            for j in range(i + 1, n - 2):
                if j > i + 1 and nums[j] == nums[j - 1]:
                    continue

                # The two fixed values leave a sorted suffix for the final pair search.
                left, right = j + 1, n - 1
                while left < right:
                    total = nums[i] + nums[j] + nums[left] + nums[right]  # Candidate quadruplet sum for pointer decisions.
                    if total == target:
                        result.append([nums[i], nums[j], nums[left], nums[right]])
                        left += 1
                        right -= 1

                        # Skip repeated endpoint values to keep the result unique.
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

| `i` | `left` | `right` | `total` | `count increment` | `count` after check | Action |
|---:|---:|---:|---:|---:|---:|---|
| - | - | - | - | 0 | 0 | Sort `nums`; initialize `count = 0` |
| 0 | 1 | 3 | 1 | `right - left = 2` | 2 | Add all pairs; increment `left` |
| 0 | 2 | 3 | 2 | 0 | 2 | Not smaller; decrement `right` |
| 1 | 2 | 3 | 4 | 0 | 2 | Not smaller; decrement `right` |

Result: `2`

## Dry run 2

Input: `nums = [0, 0, 0]`, `target = 1`

| `i` | `left` | `right` | `total` | `count increment` | `count` after check | Action |
|---:|---:|---:|---:|---:|---:|---|
| - | - | - | - | 0 | 0 | Sort `nums`; initialize `count = 0` |
| 0 | 1 | 2 | 0 | `right - left = 1` | 1 | Add all pairs; increment `left` |

Result: `1`

## Dry run 3

Input: `nums = [-4, -1, 0, 2, 3, 5]`, `target = 4`

| `i` | `left` | `right` | `total` | `count increment` | `count` after check | Action |
|---:|---:|---:|---:|---:|---:|---|
| - | - | - | - | 0 | 0 | Sort `nums`; initialize `count = 0` |
| 0 | 1 | 5 | 0 | `right - left = 4` | 4 | Add all pairs; increment `left` |
| 0 | 2 | 5 | 1 | `right - left = 3` | 7 | Add all pairs; increment `left` |
| 0 | 3 | 5 | 3 | `right - left = 2` | 9 | Add all pairs; increment `left` |
| 0 | 4 | 5 | 4 | 0 | 9 | Not smaller; decrement `right` |
| 1 | 2 | 5 | 4 | 0 | 9 | Not smaller; decrement `right` |
| 1 | 2 | 4 | 2 | `right - left = 2` | 11 | Add all pairs; increment `left` |
| 1 | 3 | 4 | 4 | 0 | 11 | Not smaller; decrement `right` |
| 2 | 3 | 5 | 7 | 0 | 11 | Not smaller; decrement `right` |
| 2 | 3 | 4 | 5 | 0 | 11 | Not smaller; decrement `right` |

Result: `11`

## Time and space complexity

- **Time:** `O(n^2)` after sorting; each fixed index scans the remaining range with two pointers.
- **Space:** `O(n)` worst-case temporary space for Python's in-place sort; the counting scan uses `O(1)` extra space.

## Intuition

After sorting, fix `nums[i]`. If `nums[i] + nums[left] + nums[right] < target`, then every value between `left` and `right` also forms a valid triplet with `nums[i]` and `nums[left]`. Count all `right - left` such choices at once, then advance `left`. Otherwise, lower the sum by moving `right` left. This replaces brute-force `O(n^3)` enumeration with an `O(n^2)` scan.

## Fully commented solution

```python
class Solution:
    def threeSumSmaller(self, nums: list[int], target: int) -> int:
        nums.sort()  # Sorting makes it possible to count a whole suffix of pairs at once.
        # Accumulate the number of valid index triplets, including repeated values at distinct indices.
        count = 0

        for i in range(len(nums) - 2):
            # For this anchor, all remaining candidate pairs lie in this suffix.
            left, right = i + 1, len(nums) - 1
            while left < right:
                total = nums[i] + nums[left] + nums[right]  # Current sum decides whether pairs qualify.
                if total < target:
                    # Sorted order guarantees every index from left+1 through right also works.
                    count += right - left
                    left += 1
                else:
                    right -= 1

        return count
```

# [219. Contains Duplicate II](https://leetcode.com/problems/contains-duplicate-ii/)

**Difficulty:** Easy  |  **Pattern:** Hash map + index distance

## Problem statement

Return `True` if the array contains equal values at two different indices whose distance is at most `k`; otherwise, return `False`.

## Examples

1. `nums = [1, 2, 3, 1]`, `k = 3` → `True`.
2. `nums = [1, 0, 1, 1]`, `k = 1` → `True`.

## Python 3 signature

```python
class Solution:
    def containsNearbyDuplicate(self, nums: List[int], k: int) -> bool:
```

## Interview-grade solution

```python
class Solution:
    def containsNearbyDuplicate(self, nums: list[int], k: int) -> bool:
        seen = {}

        for i, value in enumerate(nums):
            if value in seen and i - seen[value] <= k:
                return True
            seen[value] = i

        return False
```

## Dry run 1

Input: `nums = [1, 2, 3, 1]`, `k = 3`

| `i` | `value` | `seen` before check | `i - seen[value]` | Action |
|---:|---:|---|---:|---|
| - | - | `{}` | - | Initialize |
| 0 | 1 | `{}` | - | Store `1: 0` |
| 1 | 2 | `{1: 0}` | - | Store `2: 1` |
| 2 | 3 | `{1: 0, 2: 1}` | - | Store `3: 2` |
| 3 | 1 | `{1: 0, 2: 1, 3: 2}` | 3 | `3 <= k`; return `True` |

## Dry run 2

Input: `nums = [1, 0, 1, 1]`, `k = 1`

| `i` | `value` | `seen` before check | `i - seen[value]` | Action |
|---:|---:|---|---:|---|
| - | - | `{}` | - | Initialize |
| 0 | 1 | `{}` | - | Store `1: 0` |
| 1 | 0 | `{1: 0}` | - | Store `0: 1` |
| 2 | 1 | `{1: 0, 0: 1}` | 2 | Too far; update most recent index to `1: 2` |
| 3 | 1 | `{1: 2, 0: 1}` | 1 | `1 <= k`; return `True` |

## Dry run 3

Input: `nums = [1, 2, 3, 1]`, `k = 2`

| `i` | `value` | `seen` before check | `i - seen[value]` | Action |
|---:|---:|---|---:|---|
| - | - | `{}` | - | Initialize |
| 0 | 1 | `{}` | - | Store `1: 0` |
| 1 | 2 | `{1: 0}` | - | Store `2: 1` |
| 2 | 3 | `{1: 0, 2: 1}` | - | Store `3: 2` |
| 3 | 1 | `{1: 0, 2: 1, 3: 2}` | 3 | Too far; update `1: 3` |

Result: `False`

## Time and space complexity

- **Time:** `O(n)` average; each value is checked once.
- **Space:** `O(n)` for the most recent index of each value.

## Intuition

Store the most recent index for each value. When a repeat appears, the latest previous index gives the smallest possible distance to the current index. If that distance is too large, update it so a later repeat can still qualify.

## Fully commented solution

```python
class Solution:
    def containsNearbyDuplicate(self, nums: list[int], k: int) -> bool:
        # Keep the latest index for each value to minimize the distance on a repeat.
        seen = {}

        for i, value in enumerate(nums):
            if value in seen and i - seen[value] <= k:
                return True
            # Keep the latest index so future repeats are compared to the closest prior one.
            seen[value] = i

        return False
```

# [26. Remove Duplicates from Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)

**Difficulty:** Easy  |  **Pattern:** Read/write pointers + in-place compaction

## Problem statement

Given a sorted array, remove duplicates in place so each distinct value appears once. Return the number of unique values; the first `k` positions must contain them in sorted order.

## Examples

1. `nums = [1, 1, 2]` → return `2`, with prefix `[1, 2]`.
2. `nums = [0, 0, 1, 1, 1, 2, 2, 3, 3, 4]` → return `5`, with prefix `[0, 1, 2, 3, 4]`.

## Python 3 signature

```python
class Solution:
    def removeDuplicates(self, nums: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def removeDuplicates(self, nums: list[int]) -> int:
        if not nums:
            return 0

        write = 1
        for read in range(1, len(nums)):
            if nums[read] != nums[write - 1]:
                nums[write] = nums[read]
                write += 1

        return write
```

## Dry run 1

Input: `nums = [1, 1, 2]`

| `read` | `nums[read]` | `write` before | `nums[write - 1]` | Action |
|---:|---:|---:|---:|---|
| - | - | 1 | - | Initialize `write = 1` |
| 1 | 1 | 1 | 1 | Duplicate; do not write |
| 2 | 2 | 1 | 1 | Write `2` at index 1; increment `write` |

Result: return `2`; prefix is `[1, 2]`.

## Dry run 2

Input: `nums = []`

| `read` | `nums[read]` | `write` | Action |
|---:|---:|---:|---|
| - | - | - | Empty input; return `0` |

## Dry run 3

Input: `nums = [0, 0, 1, 1, 2, 2, 3, 3, 4]`

| `read` | `nums[read]` | `write` before | `nums[write - 1]` | Action |
|---:|---:|---:|---:|---|
| - | - | 1 | - | Initialize `write = 1` |
| 1 | 0 | 1 | 0 | Duplicate; do not write |
| 2 | 1 | 1 | 0 | Write `1` at index 1; increment `write` |
| 3 | 1 | 2 | 1 | Duplicate; do not write |
| 4 | 2 | 2 | 1 | Write `2` at index 2; increment `write` |
| 5 | 2 | 3 | 2 | Duplicate; do not write |
| 6 | 3 | 3 | 2 | Write `3` at index 3; increment `write` |
| 7 | 3 | 4 | 3 | Duplicate; do not write |
| 8 | 4 | 4 | 3 | Write `4` at index 4; increment `write` |

Result: return `5`; prefix is `[0, 1, 2, 3, 4]`.

## Time and space complexity

- **Time:** `O(n)`; each element is read once.
- **Space:** `O(1)`; compaction happens in place.

## Intuition

Because the array is sorted, any duplicate must be adjacent to the previous unique value. `write` marks the next slot for a new value, while `read` scans the input. Copy only when the current value differs from the last value kept.

## Fully commented solution

```python
class Solution:
    def removeDuplicates(self, nums: list[int]) -> int:
        if not nums:
            return 0

        # The first value is already unique, so new values start at index 1.
        write = 1
        for read in range(1, len(nums)):
            if nums[read] != nums[write - 1]:
                nums[write] = nums[read]
                write += 1

        return write
```

# [27. Remove Element](https://leetcode.com/problems/remove-element/)

**Difficulty:** Easy  |  **Pattern:** Read/write pointers + in-place filtering

## Problem statement

Remove every occurrence of `val` in place and return the new length `k`. The first `k` array positions must contain all values other than `val`.

## Examples

1. `nums = [3, 2, 2, 3]`, `val = 3` → return `2`, with prefix `[2, 2]`.
2. `nums = [0, 1, 2, 2, 3, 0, 4, 2]`, `val = 2` → return `5`, with prefix `[0, 1, 3, 0, 4]`.

## Python 3 signature

```python
class Solution:
    def removeElement(self, nums: List[int], val: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def removeElement(self, nums: list[int], val: int) -> int:
        write = 0
        for value in nums:
            if value != val:
                nums[write] = value
                write += 1
        return write
```

## Dry run 1

Input: `nums = [3, 2, 2, 3]`, `val = 3`

| `value` | `write` before | Action |
|---:|---:|---|
| - | 0 | Initialize `write = 0` |
| 3 | 0 | Matches `val`; skip |
| 2 | 0 | Write at index 0; increment `write` |
| 2 | 1 | Write at index 1; increment `write` |
| 3 | 2 | Matches `val`; skip |

Result: return `2`; prefix is `[2, 2]`.

## Dry run 2

Input: `nums = [1, 2, 3]`, `val = 4`

| `value` | `write` before | Action |
|---:|---:|---|
| - | 0 | Initialize `write = 0` |
| 1 | 0 | Write at index 0; increment `write` |
| 2 | 1 | Write at index 1; increment `write` |
| 3 | 2 | Write at index 2; increment `write` |

Result: return `3`; all values remain.

## Dry run 3

Input: `nums = [0, 1, 2, 2, 3, 0, 4, 2]`, `val = 2`

| `value` | `write` before | Action |
|---:|---:|---|
| - | 0 | Initialize `write = 0` |
| 0 | 0 | Write at index 0; increment `write` |
| 1 | 1 | Write at index 1; increment `write` |
| 2 | 2 | Matches `val`; skip |
| 2 | 2 | Matches `val`; skip |
| 3 | 2 | Write at index 2; increment `write` |
| 0 | 3 | Write at index 3; increment `write` |
| 4 | 4 | Write at index 4; increment `write` |
| 2 | 5 | Matches `val`; skip |

Result: return `5`; prefix is `[0, 1, 3, 0, 4]`.

## Time and space complexity

- **Time:** `O(n)`; each element is checked once.
- **Space:** `O(1)`; retained values are written in place.

## Intuition

Scan each value once and copy only values that are not equal to `val` into the next write position. The write pointer never moves ahead of the scan, so overwriting cannot destroy an unread value.

## Fully commented solution

```python
class Solution:
    def removeElement(self, nums: list[int], val: int) -> int:
        # `write` is the next slot for a value that should remain in the array.
        write = 0
        for value in nums:
            if value != val:
                nums[write] = value
                write += 1
        return write
```

# [80. Remove Duplicates from Sorted Array II](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/)

**Difficulty:** Medium  |  **Pattern:** Read/write pointers + bounded duplicates

## Problem statement

Given a sorted array, keep each distinct value at most twice in place. Return the new length `k`; the first `k` positions must contain the retained values in sorted order.

## Examples

1. `nums = [1, 1, 1, 2, 2, 3]` → return `5`, with prefix `[1, 1, 2, 2, 3]`.
2. `nums = [1, 1]` → return `2`.

## Python 3 signature

```python
class Solution:
    def removeDuplicates(self, nums: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def removeDuplicates(self, nums: list[int]) -> int:
        if len(nums) <= 2:
            return len(nums)

        write = 2
        for i in range(2, len(nums)):
            if nums[i] != nums[write - 2]:
                nums[write] = nums[i]
                write += 1

        return write
```

## Dry run 1

Input: `nums = [1, 1, 1, 2, 2, 3]`

| `i` | `nums[i]` | `write` before | `nums[write - 2]` | Action |
|---:|---:|---:|---:|---|
| - | - | 2 | - | Initialize `write = 2`; first two values are retained |
| 2 | 1 | 2 | 1 | Would exceed two copies; skip |
| 3 | 2 | 2 | 1 | Write `2` at index 2; increment `write` |
| 4 | 2 | 3 | 1 | Write `2` at index 3; increment `write` |
| 5 | 3 | 4 | 2 | Write `3` at index 4; increment `write` |

Result: return `5`; prefix is `[1, 1, 2, 2, 3]`.

## Dry run 2

Input: `nums = [1, 1]`

| `i` | `nums[i]` | `write` | Action |
|---:|---:|---:|---|
| - | - | - | Length is at most 2; return `2` without scanning |

## Dry run 3

Input: `nums = [0, 0, 1, 1, 1, 1, 2, 3, 3]`

| `i` | `nums[i]` | `write` before | `nums[write - 2]` | Action |
|---:|---:|---:|---:|---|
| - | - | 2 | - | Initialize `write = 2`; first two values are retained |
| 2 | 1 | 2 | 0 | Write `1` at index 2; increment `write` |
| 3 | 1 | 3 | 0 | Write `1` at index 3; increment `write` |
| 4 | 1 | 4 | 1 | Would exceed two copies; skip |
| 5 | 1 | 4 | 1 | Would exceed two copies; skip |
| 6 | 2 | 4 | 1 | Write `2` at index 4; increment `write` |
| 7 | 3 | 5 | 1 | Write `3` at index 5; increment `write` |
| 8 | 3 | 6 | 2 | Write `3` at index 6; increment `write` |

Result: return `7`; prefix is `[0, 0, 1, 1, 2, 3, 3]`.

## Time and space complexity

- **Time:** `O(n)`; each value after the first two is checked once.
- **Space:** `O(1)`; the retained prefix is built in place.

## Intuition

The sorted order puts equal values together. Before keeping `nums[i]`, compare it with `nums[write - 2]`, the value two kept positions behind. If they match, adding the current value would create a third copy; otherwise, it is safe to write.

## Fully commented solution

```python
class Solution:
    def removeDuplicates(self, nums: list[int]) -> int:
        if len(nums) <= 2:
            return len(nums)

        # The first two values are always allowed; later writes must respect that cap.
        write = 2
        for i in range(2, len(nums)):
            if nums[i] != nums[write - 2]:
                nums[write] = nums[i]
                write += 1

        return write
```

# [88. Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/)

**Difficulty:** Easy  |  **Pattern:** Backward two-pointer merge

## Problem statement

Merge sorted `nums2` into sorted `nums1` in place. The first `m` entries of `nums1` and all `n` entries of `nums2` are valid; `nums1` has room for all `m + n` values.

## Examples

1. `nums1 = [1, 2, 3, 0, 0, 0]`, `m = 3`, `nums2 = [2, 5, 6]`, `n = 3` → `nums1 = [1, 2, 2, 3, 5, 6]`.
2. `nums1 = [1]`, `m = 1`, `nums2 = []`, `n = 0` → `nums1 = [1]`.

## Python 3 signature

```python
class Solution:
    def merge(self, nums1: List[int], m: int, nums2: List[int], n: int) -> None:
```

## Interview-grade solution

```python
class Solution:
    def merge(self, nums1: list[int], m: int, nums2: list[int], n: int) -> None:
        i = m - 1
        j = n - 1
        k = m + n - 1

        while i >= 0 and j >= 0:
            if nums1[i] > nums2[j]:
                nums1[k] = nums1[i]
                i -= 1
            else:
                nums1[k] = nums2[j]
                j -= 1
            k -= 1

        while j >= 0:
            nums1[k] = nums2[j]
            j -= 1
            k -= 1
```

## Dry run 1

Input: `nums1 = [1, 2, 3, 0, 0, 0]`, `m = 3`, `nums2 = [2, 5, 6]`, `n = 3`

| `i` | `j` | `k` | `nums1[i]` | `nums2[j]` | `nums1` after write |
|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | Initialize `i = 2`, `j = 2`, `k = 5`; `nums1 = [1, 2, 3, 0, 0, 0]` |
| 2 | 2 | 5 | 3 | 6 | Write `6` from `nums2`; `[1, 2, 3, 0, 0, 6]` |
| 2 | 1 | 4 | 3 | 5 | Write `5` from `nums2`; `[1, 2, 3, 0, 5, 6]` |
| 2 | 0 | 3 | 3 | 2 | Write `3` from `nums1`; `[1, 2, 3, 3, 5, 6]` |
| 1 | 0 | 2 | 2 | 2 | Write `2` from `nums2`; `[1, 2, 2, 3, 5, 6]` |

Result: `nums1 = [1, 2, 2, 3, 5, 6]`

## Dry run 2

Input: `nums1 = [1]`, `m = 1`, `nums2 = []`, `n = 0`

| `i` | `j` | `k` | `nums1` after write |
|---:|---:|---:|---|
| - | - | - | Initialize `i = 0`, `j = -1`, `k = 0`; no writes; `nums1 = [1]` |

Result: `nums1 = [1]`

## Dry run 3

Input: `nums1 = [4, 5, 6, 0, 0, 0]`, `m = 3`, `nums2 = [1, 2, 3]`, `n = 3`

| `i` | `j` | `k` | `nums1[i]` | `nums2[j]` | `nums1` after write |
|---:|---:|---:|---:|---:|---|
| - | - | - | - | - | Initialize `i = 2`, `j = 2`, `k = 5`; `nums1 = [4, 5, 6, 0, 0, 0]` |
| 2 | 2 | 5 | 6 | 3 | Write `6` from `nums1`; `[4, 5, 6, 0, 0, 6]` |
| 1 | 2 | 4 | 5 | 3 | Write `5` from `nums1`; `[4, 5, 6, 0, 5, 6]` |
| 0 | 2 | 3 | 4 | 3 | Write `4` from `nums1`; `[4, 5, 6, 4, 5, 6]` |
| -1 | 2 | 2 | - | 3 | Copy `3` from `nums2`; `[4, 5, 3, 4, 5, 6]` |
| -1 | 1 | 1 | - | 2 | Copy `2` from `nums2`; `[4, 2, 3, 4, 5, 6]` |
| -1 | 0 | 0 | - | 1 | Copy `1` from `nums2`; `[1, 2, 3, 4, 5, 6]` |

Result: `nums1 = [1, 2, 3, 4, 5, 6]`

## Time and space complexity

- **Time:** `O(m + n)`; each pointer moves left at most its array's length.
- **Space:** `O(1)` extra space; the merge reuses the allocated `nums1` buffer.

## Intuition

Fill `nums1` from the last index backward, always writing the larger remaining value. This preserves the unread values in `nums1`; if `nums1` runs out first, copy the remaining `nums2` values. Any leftover `nums1` values are already in their correct positions.

## Fully commented solution

```python
class Solution:
    def merge(self, nums1: list[int], m: int, nums2: list[int], n: int) -> None:
        # `i` and `j` track the last unread values in each sorted input region.
        i = m - 1
        j = n - 1
        # `k` marks the last open slot, so writes cannot overwrite unread nums1 values.
        k = m + n - 1

        while i >= 0 and j >= 0:
            if nums1[i] > nums2[j]:
                nums1[k] = nums1[i]
                i -= 1
            else:
                nums1[k] = nums2[j]
                j -= 1
            k -= 1

        # If nums1 is exhausted, copy nums2's remaining prefix; leftover nums1 is in place.
        while j >= 0:
            nums1[k] = nums2[j]
            j -= 1
            k -= 1
```

# [75. Sort Colors](https://leetcode.com/problems/sort-colors/)

**Difficulty:** Medium  |  **Pattern:** Dutch National Flag / three-way partition

## Problem statement

Sort an array containing only `0`, `1`, and `2` in place, without using a built-in sorting function. The relative order of equal values does not matter.

## Examples

1. `nums = [2, 0, 2, 1, 1, 0]` → `nums = [0, 0, 1, 1, 2, 2]`.
2. `nums = [2, 0, 1]` → `nums = [0, 1, 2]`.

## Python 3 signature

```python
class Solution:
    def sortColors(self, nums: List[int]) -> None:
```

## Interview-grade solution

```python
class Solution:
    def sortColors(self, nums: list[int]) -> None:
        low, mid, high = 0, 0, len(nums) - 1

        while mid <= high:
            if nums[mid] == 0:
                nums[low], nums[mid] = nums[mid], nums[low]
                low += 1
                mid += 1
            elif nums[mid] == 1:
                mid += 1
            else:
                nums[mid], nums[high] = nums[high], nums[mid]
                high -= 1
```

## Dry run 1

Input: `nums = [2, 0, 2, 1, 1, 0]`

| `low` | `mid` | `high` | `nums` after step | Action |
|---:|---:|---:|---|---|
| 0 | 0 | 5 | `[2, 0, 2, 1, 1, 0]` | Initialize; `[0, low)` is empty and `[high + 1, end]` is empty |
| 0 | 0 | 5 | `[0, 0, 2, 1, 1, 2]` | `2`: swap with `nums[high]`; decrement `high` to 4 |
| 0 | 0 | 4 | `[0, 0, 2, 1, 1, 2]` | `0`: swap into the low region; advance `low` and `mid` |
| 1 | 1 | 4 | `[0, 0, 2, 1, 1, 2]` | `0`: swap into the low region; advance `low` and `mid` |
| 2 | 2 | 4 | `[0, 0, 1, 1, 2, 2]` | `2`: swap with `nums[high]`; decrement `high` to 3 |
| 2 | 2 | 3 | `[0, 0, 1, 1, 2, 2]` | `1`: already in the middle region; advance `mid` |
| 2 | 3 | 3 | `[0, 0, 1, 1, 2, 2]` | `1`: already in the middle region; advance `mid` to 4 and stop |

Result: `nums = [0, 0, 1, 1, 2, 2]`

## Dry run 2

Input: `nums = [2, 0, 1]`

| `low` | `mid` | `high` | `nums` after step | Action |
|---:|---:|---:|---|---|
| 0 | 0 | 2 | `[2, 0, 1]` | Initialize all values as unclassified |
| 0 | 0 | 2 | `[1, 0, 2]` | `2`: swap with the high value; decrement `high` |
| 0 | 0 | 1 | `[1, 0, 2]` | `1`: advance `mid` |
| 0 | 1 | 1 | `[0, 1, 2]` | `0`: swap into the low region; advance `low` and `mid` to 1 and 2 |

Result: `nums = [0, 1, 2]`

## Dry run 3

Input: `nums = [0, 1, 2]`

| `low` | `mid` | `high` | `nums` after step | Action |
|---:|---:|---:|---|---|
| 0 | 0 | 2 | `[0, 1, 2]` | Initialize all values as unclassified |
| 0 | 0 | 2 | `[0, 1, 2]` | `0`: keep in the low region; advance `low` and `mid` |
| 1 | 1 | 2 | `[0, 1, 2]` | `1`: keep in the middle region; advance `mid` |
| 1 | 2 | 2 | `[0, 1, 2]` | `2`: swap with itself; decrement `high` and stop |

Result: `nums = [0, 1, 2]`

## Time and space complexity

- **Time:** `O(n)`; each value is classified once, and `mid` or `high` moves inward.
- **Space:** `O(1)`; the three regions are rearranged in place.

## Intuition

Maintain four regions: values before `low` are `0`, values from `low` to `mid - 1` are `1`, values after `high` are `2`, and `mid` through `high` is unclassified. Move `mid` past a `1`; for a `0`, move it into the low region; for a `2`, exchange it with the high region and inspect the incoming value before advancing `mid`. This partitions the array in one pass instead of counting and rewriting or sorting in `O(n log n)`.

## Fully commented solution

```python
class Solution:
    def sortColors(self, nums: list[int]) -> None:
        # `low` ends the 0-region, `mid` scans unknown values, and `high` starts the 2-region.
        low, mid, high = 0, 0, len(nums) - 1

        while mid <= high:
            if nums[mid] == 0:
                nums[low], nums[mid] = nums[mid], nums[low]
                low += 1
                mid += 1
            elif nums[mid] == 1:
                mid += 1
            else:
                # The value swapped in from `high` is still unclassified, so inspect `mid` again.
                nums[mid], nums[high] = nums[high], nums[mid]
                high -= 1
```

# [283. Move Zeroes](https://leetcode.com/problems/move-zeroes/)

**Difficulty:** Easy  |  **Pattern:** Read/write pointers + stable compaction

## Problem statement

Move every zero in an integer array to the end while keeping the relative order of non-zero values. Modify the array in place and do not return a value.

## Examples

1. `nums = [0, 1, 0, 3, 12]` → `nums = [1, 3, 12, 0, 0]`.
2. `nums = [0]` → `nums = [0]`.

## Python 3 signature

```python
class Solution:
    def moveZeroes(self, nums: List[int]) -> None:
```

## Interview-grade solution

```python
class Solution:
    def moveZeroes(self, nums: list[int]) -> None:
        write = 0
        for value in nums:
            if value != 0:
                nums[write] = value
                write += 1

        for i in range(write, len(nums)):
            nums[i] = 0
```

## Dry run 1

Input: `nums = [0, 1, 0, 3, 12]`

| Phase / value | `write` before | Index written | `nums` after step | Action |
|---|---:|---:|---|---|
| Initialize | 0 | - | `[0, 1, 0, 3, 12]` | `write` marks the next slot for a non-zero value |
| Scan `0` | 0 | - | `[0, 1, 0, 3, 12]` | Skip zero |
| Scan `1` | 0 | 0 | `[1, 1, 0, 3, 12]` | Copy non-zero to `write`; increment `write` |
| Scan `0` | 1 | - | `[1, 1, 0, 3, 12]` | Skip zero |
| Scan `3` | 1 | 1 | `[1, 3, 0, 3, 12]` | Copy non-zero to `write`; increment `write` |
| Scan `12` | 2 | 2 | `[1, 3, 12, 3, 12]` | Copy non-zero to `write`; increment `write` to 3 |
| Fill `i = 3` | 3 | 3 | `[1, 3, 12, 0, 12]` | Set the first remaining slot to zero |
| Fill `i = 4` | 3 | 4 | `[1, 3, 12, 0, 0]` | Set the remaining slot to zero |

Result: `nums = [1, 3, 12, 0, 0]`

## Dry run 2

Input: `nums = [1, 2, 3]`

| Phase / value | `write` before | Index written | `nums` after step | Action |
|---|---:|---:|---|---|
| Initialize | 0 | - | `[1, 2, 3]` | Start the non-zero write position at the front |
| Scan `1` | 0 | 0 | `[1, 2, 3]` | Keep in order; increment `write` |
| Scan `2` | 1 | 1 | `[1, 2, 3]` | Keep in order; increment `write` |
| Scan `3` | 2 | 2 | `[1, 2, 3]` | Keep in order; increment `write` to 3 |
| Fill | 3 | - | `[1, 2, 3]` | No zero slots remain |

Result: `nums = [1, 2, 3]`

## Dry run 3

Input: `nums = [0, 0, 0]`

| Phase / value | `write` before | Index written | `nums` after step | Action |
|---|---:|---:|---|---|
| Initialize | 0 | - | `[0, 0, 0]` | No non-zero values have been retained |
| Scan `0` | 0 | - | `[0, 0, 0]` | Skip zero |
| Scan `0` | 0 | - | `[0, 0, 0]` | Skip zero |
| Scan `0` | 0 | - | `[0, 0, 0]` | Skip zero |
| Fill `i = 0..2` | 0 | 0..2 | `[0, 0, 0]` | Fill the entire array with zeros |

Result: `nums = [0, 0, 0]`

## Time and space complexity

- **Time:** `O(n)`; one pass compacts non-zero values and one pass fills the tail.
- **Space:** `O(1)`; values are compacted in the original array.

## Intuition

Use `write` to track the next slot for a non-zero value. Copying each non-zero value in scan order preserves their relative order; after the scan, every index from `write` onward belongs to the zero suffix. This avoids repeated swaps and takes linear time.

## Fully commented solution

```python
class Solution:
    def moveZeroes(self, nums: list[int]) -> None:
        # `write` marks the next position for a retained non-zero value.
        write = 0
        for value in nums:
            if value != 0:
                # Copying forward in scan order keeps non-zero values stable.
                nums[write] = value
                write += 1

        # All non-zero values are packed; overwrite the remaining suffix with zeros.
        for i in range(write, len(nums)):
            nums[i] = 0
```

# [977. Squares of a Sorted Array](https://leetcode.com/problems/squares-of-a-sorted-array/)

**Difficulty:** Easy  |  **Pattern:** Opposing pointers + fill output backward

## Problem statement

Given a non-decreasing integer array, return a new array containing the squares in non-decreasing order. The input may contain negative values.

## Examples

1. `nums = [-4, -1, 0, 3, 10]` → `[0, 1, 9, 16, 100]`.
2. `nums = [-7, -3, 2, 3, 11]` → `[4, 9, 9, 49, 121]`.

## Python 3 signature

```python
class Solution:
    def sortedSquares(self, nums: List[int]) -> List[int]:
```

## Interview-grade solution

```python
class Solution:
    def sortedSquares(self, nums: list[int]) -> list[int]:
        result = [0] * len(nums)
        left, right = 0, len(nums) - 1
        index = len(nums) - 1

        while left <= right:
            left_square = nums[left] * nums[left]
            right_square = nums[right] * nums[right]
            if left_square > right_square:
                result[index] = left_square
                left += 1
            else:
                result[index] = right_square
                right -= 1
            index -= 1

        return result
```

## Dry run 1

Input: `nums = [-4, -1, 0, 3, 10]`

| `left` | `right` | `index` | `left_square` | `right_square` | `result` after write | Action |
|---:|---:|---:|---:|---:|---|---|
| 0 | 4 | 4 | - | - | `[0, 0, 0, 0, 0]` | Initialize output and pointers |
| 0 | 4 | 4 | 16 | 100 | `[0, 0, 0, 0, 100]` | Larger square is from the right; decrement `right` |
| 0 | 3 | 3 | 16 | 9 | `[0, 0, 0, 16, 100]` | Larger square is from the left; increment `left` |
| 1 | 3 | 2 | 1 | 9 | `[0, 0, 9, 16, 100]` | Larger square is from the right; decrement `right` |
| 1 | 2 | 1 | 1 | 0 | `[0, 1, 9, 16, 100]` | Larger square is from the left; increment `left` |
| 2 | 2 | 0 | 0 | 0 | `[0, 1, 9, 16, 100]` | Write the remaining square; pointers cross |

Result: `[0, 1, 9, 16, 100]`

## Dry run 2

Input: `nums = [-7, -3, 2, 3, 11]`

| `left` | `right` | `index` | `left_square` | `right_square` | `result` after write | Action |
|---:|---:|---:|---:|---:|---|---|
| 0 | 4 | 4 | - | - | `[0, 0, 0, 0, 0]` | Initialize output and pointers |
| 0 | 4 | 4 | 49 | 121 | `[0, 0, 0, 0, 121]` | Write the larger right square |
| 0 | 3 | 3 | 49 | 9 | `[0, 0, 0, 49, 121]` | Write the larger left square |
| 1 | 3 | 2 | 9 | 9 | `[0, 0, 9, 49, 121]` | Equal squares; take the right one |
| 1 | 2 | 1 | 9 | 4 | `[0, 9, 9, 49, 121]` | Write the larger left square |
| 2 | 2 | 0 | 4 | 4 | `[4, 9, 9, 49, 121]` | Write the remaining square |

Result: `[4, 9, 9, 49, 121]`

## Dry run 3

Input: `nums = [1, 2, 3]`

| `left` | `right` | `index` | `left_square` | `right_square` | `result` after write | Action |
|---:|---:|---:|---:|---:|---|---|
| 0 | 2 | 2 | - | - | `[0, 0, 0]` | Initialize output and pointers |
| 0 | 2 | 2 | 1 | 9 | `[0, 0, 9]` | Write larger right square |
| 0 | 1 | 1 | 1 | 4 | `[0, 4, 9]` | Write larger right square |
| 0 | 0 | 0 | 1 | 1 | `[1, 4, 9]` | Write remaining square |

Result: `[1, 4, 9]`

## Time and space complexity

- **Time:** `O(n)`; each pointer moves inward once per output position.
- **Space:** `O(n)` for the returned array.

## Intuition

The largest absolute value in a sorted array must be at one of its ends. Compare the endpoint squares, place the larger one at the end of `result`, and move that endpoint inward. Filling from right to left avoids a second sorting pass; sorting the squared values directly would take `O(n log n)`.

## Fully commented solution

```python
class Solution:
    def sortedSquares(self, nums: list[int]) -> list[int]:
        # Allocate the output so the largest squares can be placed at its end first.
        result = [0] * len(nums)
        # The largest remaining absolute values are at one of these two ends.
        left, right = 0, len(nums) - 1
        # Fill result backward from its final valid index.
        index = len(nums) - 1

        while left <= right:
            left_square = nums[left] * nums[left]
            right_square = nums[right] * nums[right]
            if left_square > right_square:
                result[index] = left_square
                left += 1
            else:
                result[index] = right_square
                right -= 1
            index -= 1

        return result
```

# [344. Reverse String](https://leetcode.com/problems/reverse-string/)

**Difficulty:** Easy  |  **Pattern:** Opposing pointers + in-place reversal

## Problem statement

Reverse a list of characters in place. Do not return a new list; the input list itself must be modified.

## Examples

1. `s = ["h", "e", "l", "l", "o"]` → `["o", "l", "l", "e", "h"]`.
2. `s = ["c", "o", "d", "e"]` → `["e", "d", "o", "c"]`.

## Python 3 signature

```python
class Solution:
    def reverseString(self, s: List[str]) -> None:
```

## Interview-grade solution

```python
class Solution:
    def reverseString(self, s: list[str]) -> None:
        left, right = 0, len(s) - 1

        while left < right:
            s[left], s[right] = s[right], s[left]
            left += 1
            right -= 1
```

## Dry run 1

Input: `s = ["h", "e", "l", "l", "o"]`

| `left` | `right` | `s` after step | Action |
|---:|---:|---|---|
| 0 | 4 | `["h", "e", "l", "l", "o"]` | Initialize pointers at both ends |
| 0 | 4 | `["o", "e", "l", "l", "h"]` | Swap endpoints; move both pointers inward |
| 1 | 3 | `["o", "l", "l", "e", "h"]` | Swap next pair; pointers meet at 2 |

Result: `s = ["o", "l", "l", "e", "h"]`

## Dry run 2

Input: `s = ["c", "o", "d", "e"]`

| `left` | `right` | `s` after step | Action |
|---:|---:|---|---|
| 0 | 3 | `["c", "o", "d", "e"]` | Initialize pointers at both ends |
| 0 | 3 | `["e", "o", "d", "c"]` | Swap endpoints; move pointers to 1 and 2 |
| 1 | 2 | `["e", "d", "o", "c"]` | Swap inner pair; pointers cross |

Result: `s = ["e", "d", "o", "c"]`

## Dry run 3

Input: `s = ["x"]`

| `left` | `right` | `s` after step | Action |
|---:|---:|---|---|
| 0 | 0 | `["x"]` | Initialize; the single element is already in place |

Result: `s = ["x"]`

## Time and space complexity

- **Time:** `O(n)`; each character participates in at most one swap.
- **Space:** `O(1)`; swaps are performed in the input list.

## Intuition

Swap the outermost unprocessed characters, then move both pointers inward. Each swap places two characters in their final positions, so the process stops once the pointers meet or cross. This reverses the list in place without allocating another array.

## Fully commented solution

```python
class Solution:
    def reverseString(self, s: list[str]) -> None:
        # Start at the ends; each swap fixes two characters in their final positions.
        left, right = 0, len(s) - 1

        while left < right:
            s[left], s[right] = s[right], s[left]
            left += 1
            right -= 1
```

# [345. Reverse Vowels of a String](https://leetcode.com/problems/reverse-vowels-of-a-string/)

**Difficulty:** Easy  |  **Pattern:** Opposing pointers + filtered reversal

## Problem statement

Return a string with only its vowels reversed. Vowels are `a`, `e`, `i`, `o`, `u` in either case; all consonants and their positions remain unchanged.

## Examples

1. `s = "hello"` → `"holle"`.
2. `s = "leetcode"` → `"leotcede"`.

## Python 3 signature

```python
class Solution:
    def reverseVowels(self, s: str) -> str:
```

## Interview-grade solution

```python
class Solution:
    def reverseVowels(self, s: str) -> str:
        vowels = set('aeiouAEIOU')
        chars = list(s)
        left, right = 0, len(chars) - 1

        while left < right:
            while left < right and chars[left] not in vowels:
                left += 1
            while left < right and chars[right] not in vowels:
                right -= 1
            if left < right:
                chars[left], chars[right] = chars[right], chars[left]
                left += 1
                right -= 1

        return ''.join(chars)
```

## Dry run 1

Input: `s = "hello"`

| `left` | `right` | `chars` | Action |
|---:|---:|---|---|
| 0 | 4 | `['h', 'e', 'l', 'l', 'o']` | Initialize vowel set, mutable characters, and pointers |
| 1 | 4 | `['h', 'e', 'l', 'l', 'o']` | Skip consonant `h`; left points to `e` |
| 2 | 3 | `['h', 'o', 'l', 'l', 'e']` | Swap vowels `e` and `o`; move both pointers |
| 3 | 3 | `['h', 'o', 'l', 'l', 'e']` | The remaining characters are consonants; pointers meet |

Result: `"holle"`

## Dry run 2

Input: `s = "leetcode"`

| `left` | `right` | `chars` | Action |
|---:|---:|---|---|
| 0 | 7 | `['l', 'e', 'e', 't', 'c', 'o', 'd', 'e']` | Initialize vowel set, mutable characters, and pointers |
| 1 | 7 | `['l', 'e', 'e', 't', 'c', 'o', 'd', 'e']` | Skip left consonant `l` |
| 2 | 6 | `['l', 'e', 'e', 't', 'c', 'o', 'd', 'e']` | Swap the endpoint vowels `e` and `e`; move both pointers |
| 2 | 5 | `['l', 'e', 'e', 't', 'c', 'o', 'd', 'e']` | Skip right consonant `d`; right now points to `o` |
| 3 | 4 | `['l', 'e', 'o', 't', 'c', 'e', 'd', 'e']` | Swap vowels `e` and `o`; move both pointers |
| 4 | 4 | `['l', 'e', 'o', 't', 'c', 'e', 'd', 'e']` | Remaining pointers meet while skipping consonants |

Result: `"leotcede"`

## Dry run 3

Input: `s = "rhythm"`

| `left` | `right` | `chars` | Action |
|---:|---:|---|---|
| 0 | 5 | `['r', 'h', 'y', 't', 'h', 'm']` | Initialize vowel set, mutable characters, and pointers |
| 5 | 5 | `['r', 'h', 'y', 't', 'h', 'm']` | No vowels are found; the pointers meet after the left scan |

Result: `"rhythm"`

## Time and space complexity

- **Time:** `O(n)`; each pointer moves across the character list at most once.
- **Space:** `O(n)` for the mutable character list.

## Intuition

Convert the immutable string to a character list, then search inward from both ends for the next vowels. Swapping those vowels reverses their order while leaving every non-vowel untouched. The two scans together take linear time; rebuilding the string is necessary because strings are immutable.

## Fully commented solution

```python
class Solution:
    def reverseVowels(self, s: str) -> str:
        # Treat uppercase and lowercase vowels alike, as required by the problem.
        vowels = set('aeiouAEIOU')
        # Strings are immutable, so use a list for in-place vowel swaps.
        chars = list(s)
        # The next vowel pair must be found from these inward-moving boundaries.
        left, right = 0, len(chars) - 1

        while left < right:
            while left < right and chars[left] not in vowels:
                left += 1
            while left < right and chars[right] not in vowels:
                right -= 1
            if left < right:
                chars[left], chars[right] = chars[right], chars[left]
                left += 1
                right -= 1

        return ''.join(chars)
```

## Backlog: needs parent solution review

- [611. Valid Triangle Number](https://leetcode.com/problems/valid-triangle-number/) — The parent implementation appears to undercount. For `[2, 2, 3, 4]`, it counts `2`, but there are `3` valid index triplets. Holding off on copying this solution until the parent source is reviewed.
