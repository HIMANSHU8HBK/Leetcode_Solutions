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

# [349. Intersection of Two Arrays](https://leetcode.com/problems/intersection-of-two-arrays/)

**Difficulty:** Easy  |  **Pattern:** Two sorted arrays / unique intersection

## Problem statement

Return the distinct values that appear in both arrays. Each value must appear once in the result; the result may be returned in any order. This implementation sorts the unique values, so it returns ascending order.

## Examples

1. `nums1 = [1, 2, 2, 1]`, `nums2 = [2, 2]` → `[2]`.
2. `nums1 = [4, 9, 5]`, `nums2 = [9, 4, 9, 8, 4]` → `[4, 9]`.
3. `nums1 = []`, `nums2 = [1]` → `[]`.

## Python 3 signature

```python
class Solution:
    def intersection(self, nums1: List[int], nums2: List[int]) -> List[int]:
```

## Interview-grade solution

```python
class Solution:
    def intersection(self, nums1: list[int], nums2: list[int]) -> list[int]:
        nums1 = sorted(set(nums1))
        nums2 = sorted(set(nums2))
        i = j = 0
        result = []

        while i < len(nums1) and j < len(nums2):
            if nums1[i] == nums2[j]:
                result.append(nums1[i])
                i += 1
                j += 1
            elif nums1[i] < nums2[j]:
                i += 1
            else:
                j += 1

        return result
```

## Dry run 1

Input: `nums1 = [1, 2, 2, 1]`, `nums2 = [2, 2]`

| Stage | Sorted unique `nums1` | Sorted unique `nums2` | `i` | `j` | `result` | Action |
|---|---|---|---:|---:|---|---|
| Initialize | `[1, 2]` | `[2]` | 0 | 0 | `[]` | Remove duplicates and sort both inputs |
| Compare | `[1, 2]` | `[2]` | 1 | 0 | `[]` | `1 < 2`, advance `i` |
| Compare | `[1, 2]` | `[2]` | 2 | 1 | `[2]` | Values match; append once and advance both |

Result: `[2]`

## Dry run 2

Input: `nums1 = [4, 9, 5]`, `nums2 = [9, 4, 9, 8, 4]`

| Stage | `nums1` | `nums2` | `i` | `j` | `result` | Action |
|---|---|---|---:|---:|---|---|
| Initialize | `[4, 5, 9]` | `[4, 8, 9]` | 0 | 0 | `[]` | Sort unique values |
| Compare | `[4, 5, 9]` | `[4, 8, 9]` | 1 | 1 | `[4]` | Match 4; advance both |
| Compare | `[4, 5, 9]` | `[4, 8, 9]` | 2 | 1 | `[4]` | `5 < 8`, advance `i` |
| Compare | `[4, 5, 9]` | `[4, 8, 9]` | 2 | 2 | `[4]` | `9 > 8`, advance `j` |
| Compare | `[4, 5, 9]` | `[4, 8, 9]` | 3 | 3 | `[4, 9]` | Match 9; advance both |

Result: `[4, 9]`

## Dry run 3

Input: `nums1 = []`, `nums2 = [1]`

| Stage | Sorted unique `nums1` | Sorted unique `nums2` | Action |
|---|---|---|---|
| Initialize | `[]` | `[1]` | `i < len(nums1)` is false, so return the empty result |

Result: `[]`

## Time and space complexity

- **Time:** `O(m log m + n log n)` for deduplicating and sorting the arrays, then `O(m + n)` for the two-pointer scan.
- **Space:** `O(m + n)` for the sorted unique arrays and result.
- **Input behavior:** The original arrays are not modified; sorted sets are assigned to local variables.

## Intuition

Deduplicate and sort each array, then merge-scan them. When values match, add the shared value once; otherwise advance the pointer at the smaller value, which cannot match any later value in the other sorted array.

## Fully commented solution

```python
class Solution:
    def intersection(self, nums1: list[int], nums2: list[int]) -> list[int]:
        # Convert each input to sorted unique values so matches are emitted only once.
        nums1 = sorted(set(nums1))
        nums2 = sorted(set(nums2))
        # Point at the next unprocessed values in each ordered collection.
        i = j = 0
        # Store only values found in both inputs.
        result = []

        while i < len(nums1) and j < len(nums2):
            if nums1[i] == nums2[j]:
                result.append(nums1[i])
                i += 1
                j += 1
            elif nums1[i] < nums2[j]:
                # The smaller value cannot match this or any later value in nums2.
                i += 1
            else:
                # The smaller value cannot match this or any later value in nums1.
                j += 1

        return result
```

# [350. Intersection of Two Arrays II](https://leetcode.com/problems/intersection-of-two-arrays-ii/)

**Difficulty:** Easy  |  **Pattern:** Two sorted arrays / multiset intersection

## Problem statement

Return the intersection of two arrays including duplicates. Each value appears in the result as many times as it appears in both arrays, up to the smaller of its two frequencies. The result may be returned in any order; this implementation returns ascending order.

## Examples

1. `nums1 = [1, 2, 2, 1]`, `nums2 = [2, 2]` → `[2, 2]`.
2. `nums1 = [4, 9, 5]`, `nums2 = [9, 4, 9, 8, 4]` → `[4, 9]`.
3. `nums1 = [1, 2]`, `nums2 = []` → `[]`.

## Python 3 signature

```python
class Solution:
    def intersect(self, nums1: List[int], nums2: List[int]) -> List[int]:
```

## Interview-grade solution

```python
class Solution:
    def intersect(self, nums1: list[int], nums2: list[int]) -> list[int]:
        nums1.sort()
        nums2.sort()
        i = j = 0
        result = []

        while i < len(nums1) and j < len(nums2):
            if nums1[i] == nums2[j]:
                result.append(nums1[i])
                i += 1
                j += 1
            elif nums1[i] < nums2[j]:
                i += 1
            else:
                j += 1

        return result
```

## Dry run 1

Input: `nums1 = [1, 2, 2, 1]`, `nums2 = [2, 2]`

| Stage | Sorted `nums1` | Sorted `nums2` | `i` | `j` | `result` | Action |
|---|---|---|---:|---:|---|---|
| Initialize | `[1, 1, 2, 2]` | `[2, 2]` | 0 | 0 | `[]` | Sort both arrays in place |
| Compare | `[1, 1, 2, 2]` | `[2, 2]` | 1 | 0 | `[]` | `1 < 2`, advance `i` |
| Compare | `[1, 1, 2, 2]` | `[2, 2]` | 2 | 0 | `[]` | `1 < 2`, advance `i` |
| Compare | `[1, 1, 2, 2]` | `[2, 2]` | 3 | 1 | `[2]` | Match one occurrence; advance both |
| Compare | `[1, 1, 2, 2]` | `[2, 2]` | 4 | 2 | `[2, 2]` | Match the second occurrence; advance both |

Result: `[2, 2]`

## Dry run 2

Input: `nums1 = [4, 9, 5]`, `nums2 = [9, 4, 9, 8, 4]`

| Compare | `nums1[i]` | `nums2[j]` | `i` after | `j` after | `result` |
|---:|---:|---:|---:|---:|---|
| Initialize | - | - | 0 | 0 | `[]` |
| 1 | 4 | 4 | 1 | 1 | `[4]` |
| 2 | 5 | 4 | 1 | 2 | `[4]` |
| 3 | 5 | 8 | 2 | 2 | `[4]` |
| 4 | 9 | 8 | 2 | 3 | `[4]` |
| 5 | 9 | 9 | 3 | 4 | `[4, 9]` |

Result: `[4, 9]`

## Dry run 3

Input: `nums1 = [1, 2]`, `nums2 = []`

| Stage | `i` | `j` | `result` | Action |
|---|---:|---:|---|---|
| Initialize | 0 | 0 | `[]` | Sort inputs; the loop condition is false because `nums2` is empty |

Result: `[]`

## Time and space complexity

- **Time:** `O(m log m + n log n)` to sort, then `O(m + n)` to scan.
- **Space:** `O(min(m, n))` for the result, apart from temporary storage used by sorting.
- **Input behavior:** Both input arrays are sorted in place.

## Intuition

Sorting places equal values together. Advance the pointer for the smaller value; when the values match, append one copy and advance both pointers. Repeating this process naturally includes duplicates only as many times as both arrays contain them.

## Fully commented solution

```python
class Solution:
    def intersect(self, nums1: list[int], nums2: list[int]) -> list[int]:
        # Sort in place so equal values can be matched in order.
        nums1.sort()
        nums2.sort()
        # Point to the next unconsumed values in each sorted array.
        i = j = 0
        # Store each matched occurrence, including duplicates.
        result = []

        while i < len(nums1) and j < len(nums2):
            if nums1[i] == nums2[j]:
                result.append(nums1[i])
                i += 1
                j += 1
            elif nums1[i] < nums2[j]:
                i += 1
            else:
                j += 1

        return result
```

# [141. Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/)

**Difficulty:** Easy  |  **Pattern:** Fast and slow pointers / cycle detection

## Problem statement

Given the head of a linked list, determine whether following `next` pointers eventually revisits a node. The input may contain a cycle, described on the platform by a tail connection that is not passed to the method.

## Examples

1. `head = [3, 2, 0, -4]`, tail connects to position `1` → `True`.
2. `head = [1, 2]`, tail connects to position `0` → `True`.
3. `head = [1]`, no cycle → `False`.

## Python 3 signature

```python
class Solution:
    def hasCycle(self, head: Optional[ListNode]) -> bool:
```

## Interview-grade solution

```python
from typing import Optional

class Solution:
    def hasCycle(self, head: Optional[ListNode]) -> bool:
        slow = head
        fast = head

        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
            if slow == fast:
                return True

        return False
```

## Dry run 1

Input: nodes `0(3) -> 1(2) -> 2(0) -> 3(-4)`, with node 3 pointing back to node 1

| Stage | `slow` node | `fast` node | Action |
|---|---|---|---|
| Initialize | 0 | 0 | Both pointers start at the head |
| 1 | 1 | 2 | Move slow one step and fast two steps |
| 2 | 2 | 1 | Fast wraps through the cycle; pointers have not met |
| 3 | 3 | 3 | Pointers meet, so return `True` |

Result: `True`

## Dry run 2

Input: nodes `0(1) -> 1(2)`, with node 1 pointing back to node 0

| Stage | `slow` node | `fast` node | Action |
|---|---|---|---|
| Initialize | 0 | 0 | Both pointers start at the head |
| 1 | 1 | 0 | Fast moves around the two-node cycle |
| 2 | 0 | 0 | Pointers meet, so return `True` |

Result: `True`

## Dry run 3

Input: acyclic nodes `0(1) -> 1(2) -> 2(3)`

| Stage | `slow` node | `fast` node | Action |
|---|---|---|---|
| Initialize | 0 | 0 | Both pointers start at the head |
| 1 | 1 | 2 | Continue while `fast` and `fast.next` exist |
| Stop | 1 | `None` | Fast cannot take another two-step move; return `False` |

Result: `False`

## Time and space complexity

- **Time:** `O(n)`; in an acyclic list fast reaches the end, and in a cycle the pointers meet after a linear number of steps.
- **Space:** `O(1)` extra space.

## Intuition

Move one pointer by one node and another by two. In an acyclic list, the fast pointer reaches `None`. In a cycle, the fast pointer gains one node per iteration and eventually catches the slow pointer.

## Fully commented solution

```python
from typing import Optional

class Solution:
    def hasCycle(self, head: Optional[ListNode]) -> bool:
        # Start both references at the head; their different speeds reveal a cycle.
        slow = head
        fast = head

        # The fast pointer must have two available links before advancing two steps.
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
            if slow == fast:
                return True

        # Reaching the end means the list has no cycle.
        return False
```

# [142. Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/)

**Difficulty:** Medium  |  **Pattern:** Fast and slow pointers / cycle entry

## Problem statement

Given the head of a linked list, return the node where a cycle begins, or `None` if the list has no cycle. The platform may describe a cycle using a tail-to-position connection; that position is not passed to the method.

## Examples

1. `head = [3, 2, 0, -4]`, tail connects to position `1` → return the node with value `2`.
2. `head = [1, 2]`, tail connects to position `0` → return the head node.
3. `head = [1]`, no cycle → `None`.

## Python 3 signature

```python
class Solution:
    def detectCycle(self, head: Optional[ListNode]) -> Optional[ListNode]:
```

## Interview-grade solution

```python
from typing import Optional

class Solution:
    def detectCycle(self, head: Optional[ListNode]) -> Optional[ListNode]:
        slow = head
        fast = head

        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
            if slow == fast:
                break
        else:
            return None

        slow = head
        while slow != fast:
            slow = slow.next
            fast = fast.next

        return slow
```

## Dry run 1

Input: nodes `0(3) -> 1(2) -> 2(0) -> 3(-4)`, with node 3 pointing back to node 1

| Phase | `slow` node | `fast` node | Action |
|---|---|---|---|
| Initialize | 0 | 0 | Begin cycle detection at the head |
| Detect 1 | 1 | 2 | Advance one and two links |
| Detect 2 | 2 | 1 | Continue until the pointers meet |
| Detect 3 | 3 | 3 | Meeting confirms a cycle |
| Reset | 0 | 3 | Move slow back to the head |
| Find entry | 1 | 1 | Advance both one link; meet at cycle entry |

Result: return node 1, with value `2`.

## Dry run 2

Input: nodes `0(1) -> 1(2)`, with node 1 pointing back to node 0

| Phase | `slow` node | `fast` node | Action |
|---|---|---|---|
| Initialize | 0 | 0 | Begin cycle detection |
| Detect 1 | 1 | 0 | Fast completes one lap and returns to node 0 |
| Detect 2 | 0 | 0 | Pointers meet inside the cycle |
| Reset / entry | 0 | 0 | Reset slow to head; it is already the cycle entry |

Result: return node 0, the head.

## Dry run 3

Input: acyclic nodes `0(1) -> 1(2) -> 2(3)`

| Stage | `slow` node | `fast` node | Action |
|---|---|---|---|
| Initialize | 0 | 0 | Begin cycle detection |
| Advance | 1 | 2 | Fast advances two links |
| Stop | 1 | `None` | The loop exits without a meeting; return `None` |

Result: `None`

## Time and space complexity

- **Time:** `O(n)`; cycle detection and entry recovery each use linear pointer movement.
- **Space:** `O(1)` extra space.

## Intuition

First use Floyd's pointers to establish whether a cycle exists and find a meeting point. If they meet, reset one pointer to the head. Moving both one step at a time makes them meet at the cycle entry because the distance from the head to the entry matches the remaining distance around the cycle from the first meeting point.

## Fully commented solution

```python
from typing import Optional

class Solution:
    def detectCycle(self, head: Optional[ListNode]) -> Optional[ListNode]:
        # Begin the detection phase from the same head node.
        slow = head
        fast = head

        # Advance at different speeds until they meet or fast reaches the list end.
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next
            if slow == fast:
                break
        else:
            # The loop ended normally, so the list is acyclic.
            return None

        # The meeting point and head are positioned so equal-speed moves reach the entry.
        slow = head
        while slow != fast:
            slow = slow.next
            fast = fast.next

        return slow
```

# [876. Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/)

**Difficulty:** Easy  |  **Pattern:** Fast and slow pointers / midpoint

## Problem statement

Given the head of a singly linked list, return its middle node. If the list has an even number of nodes, return the second of its two middle nodes.

## Examples

1. `head = [1, 2, 3, 4, 5]` → return the node with value `3`.
2. `head = [1, 2, 3, 4, 5, 6]` → return the node with value `4`.
3. `head = [1]` → return the only node.

## Python 3 signature

```python
class Solution:
    def middleNode(self, head: Optional[ListNode]) -> Optional[ListNode]:
```

## Interview-grade solution

```python
from typing import Optional

class Solution:
    def middleNode(self, head: Optional[ListNode]) -> Optional[ListNode]:
        slow = fast = head

        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

        return slow
```

## Dry run 1

Input: `head = [1, 2, 3, 4, 5]`

| Stage | `slow` node | `fast` node | Action |
|---|---:|---:|---|
| Initialize | 1 | 1 | Both pointers start at the head |
| 1 | 2 | 3 | Slow advances one node; fast advances two |
| 2 | 3 | 5 | Fast reaches the final node |
| Stop | 3 | 5 | `fast.next` is `None`; return slow |

Result: return the node with value `3`.

## Dry run 2

Input: `head = [1, 2, 3, 4, 5, 6]`

| Stage | `slow` node | `fast` node | Action |
|---|---:|---:|---|
| Initialize | 1 | 1 | Both pointers start at the head |
| 1 | 2 | 3 | Advance at different speeds |
| 2 | 3 | 5 | Continue while fast can move two links |
| 3 | 4 | `None` | Fast reaches the end; return slow |

Result: return the node with value `4`, the second middle.

## Dry run 3

Input: `head = [1]`

| Stage | `slow` node | `fast` node | Action |
|---|---:|---:|---|
| Initialize | 1 | 1 | Both pointers start at the only node |
| Stop | 1 | 1 | `fast.next` is `None`; return slow |

Result: return the only node.

## Time and space complexity

- **Time:** `O(n)`; fast traverses the list once.
- **Space:** `O(1)` extra space.

## Intuition

The fast pointer moves twice as quickly as the slow pointer. When fast reaches the end, slow has traversed half the list. For an even-length list, the loop condition leaves slow at the second middle node.

## Fully commented solution

```python
from typing import Optional

class Solution:
    def middleNode(self, head: Optional[ListNode]) -> Optional[ListNode]:
        # Start both pointers at the head; the fast pointer covers twice the distance.
        slow = fast = head

        # Require two links so the fast pointer can safely advance by two nodes.
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

        # Fast reaching the end leaves slow at the middle (the second one for even length).
        return slow
```

# [19. Remove Nth Node From End of List](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)

**Difficulty:** Medium  |  **Pattern:** Two pointers with a fixed gap

## Problem statement

Given a linked list and `n`, remove the `n`th node from the end and return the updated head. The list length is at least `n`.

## Examples

1. `head = [1, 2, 3, 4, 5]`, `n = 2` → `[1, 2, 3, 5]`.
2. `head = [1]`, `n = 1` → `[]`.
3. `head = [1, 2]`, `n = 2` → `[2]`.

## Python 3 signature

```python
class Solution:
    def removeNthFromEnd(self, head: Optional[ListNode], n: int) -> Optional[ListNode]:
```

## Interview-grade solution

```python
from typing import Optional

class Solution:
    def removeNthFromEnd(self, head: Optional[ListNode], n: int) -> Optional[ListNode]:
        dummy = ListNode(0)
        dummy.next = head
        fast = dummy
        slow = dummy

        for _ in range(n + 1):
            fast = fast.next

        while fast:
            fast = fast.next
            slow = slow.next

        slow.next = slow.next.next
        return dummy.next
```

## Dry run 1

Input: `head = [1, 2, 3, 4, 5]`, `n = 2`

| Stage | `fast` | `slow` | Action |
|---|---|---|---|
| Initialize | Dummy | Dummy | Add a dummy node so deleting the head uses the same link update |
| Gap step 1 | Node 1 | Dummy | Advance `fast` |
| Gap step 2 | Node 2 | Dummy | Advance `fast` |
| Gap step 3 | Node 3 | Dummy | `fast` is now `n + 1` links ahead |
| Move together 1 | Node 4 | Node 1 | Advance both once |
| Move together 2 | Node 5 | Node 2 | Advance both once |
| Move together 3 | `None` | Node 3 | `slow` is immediately before the node to remove |
| Remove | `None` | Node 3 | Link node 3 to node 5, skipping node 4 |

Result: `[1, 2, 3, 5]`

## Dry run 2

Input: `head = [1]`, `n = 1`

| Stage | `fast` | `slow` | Action |
|---|---|---|---|
| Initialize | Dummy | Dummy | Dummy points to node 1 |
| Gap step 1 | Node 1 | Dummy | Advance fast |
| Gap step 2 | `None` | Dummy | The gap is `n + 1` |
| Remove | `None` | Dummy | Set `dummy.next` to `None` |

Result: `[]`

## Dry run 3

Input: `head = [1, 2]`, `n = 2`

| Stage | `fast` | `slow` | Action |
|---|---|---|---|
| Initialize | Dummy | Dummy | Dummy points to node 1 |
| Gap steps | `None` | Dummy | Advance fast three links to the end |
| Remove | `None` | Dummy | Skip node 1; return node 2 |

Result: `[2]`

## Time and space complexity

- **Time:** `O(n)`; each pointer traverses at most the list length.
- **Space:** `O(1)` extra space.

## Intuition

Advance `fast` by `n + 1` links from a dummy node, then move both pointers together. When `fast` reaches the end, `slow` is immediately before the target. The dummy node also handles removing the original head without a special case.

## Fully commented solution

```python
from typing import Optional

class Solution:
    def removeNthFromEnd(self, head: Optional[ListNode], n: int) -> Optional[ListNode]:
        # Add a predecessor before the head so every deletion has a node to relink.
        dummy = ListNode(0)
        dummy.next = head
        # Keep fast n + 1 links ahead so slow stops just before the target node.
        fast = dummy
        slow = dummy

        for _ in range(n + 1):
            fast = fast.next

        # Preserve the gap while advancing until fast reaches the end.
        while fast:
            fast = fast.next
            slow = slow.next

        # Bypass the target node and return the possibly updated head.
        slow.next = slow.next.next
        return dummy.next
```

# [234. Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/)

**Difficulty:** Easy  |  **Pattern:** Fast and slow pointers / reverse second half

## Problem statement

Return `True` if the values in a singly linked list read the same from both ends; otherwise return `False`.

## Examples

1. `head = [1, 2, 2, 1]` → `True`.
2. `head = [1, 2]` → `False`.
3. `head = [1]` → `True`.

## Python 3 signature

```python
class Solution:
    def isPalindrome(self, head: Optional[ListNode]) -> bool:
```

## Interview-grade solution

```python
from typing import Optional

class Solution:
    def isPalindrome(self, head: Optional[ListNode]) -> bool:
        if not head or not head.next:
            return True

        slow = head
        fast = head
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

        if fast:
            slow = slow.next

        prev = None
        while slow:
            nxt = slow.next
            slow.next = prev
            prev = slow
            slow = nxt

        while prev:
            if head.val != prev.val:
                return False
            head = head.next
            prev = prev.next

        return True
```

## Dry run 1

Input: `head = [1, 2, 2, 1]`

| Phase | `slow` | `fast` | `prev` / action |
|---|---|---|---|
| Initialize | Node 1 | Node 1 | - |
| Find middle 1 | Node 2 (index 1) | Node 2 (index 2) | - |
| Find middle 2 | Node 2 (index 2) | `None` | Even length; reverse from `slow` |
| Reverse | `None` | `None` | Second half becomes `1 -> 2` with `prev` at the second node 1 |
| Compare 1 | Head value 1 | - | `prev` value 1; match |
| Compare 2 | Head value 2 | - | `prev` value 2; match |

Result: `True`

## Dry run 2

Input: `head = [1, 2]`

| Phase | `slow` | `fast` | Action |
|---|---|---|---|
| Initialize | Node 1 | Node 1 | - |
| Find middle | Node 2 | `None` | Even length; second half starts at node 2 |
| Reverse | Node 2 | - | Reversed second half is the single node 2 |
| Compare | Head value 1, `prev` value 2 | - | Values differ; return `False` |

Result: `False`

## Dry run 3

Input: `head = [1]`

| Stage | Action |
|---|---|
| Guard | The list has fewer than two nodes, so return `True` |

Result: `True`

## Time and space complexity

- **Time:** `O(n)`; locate the middle, reverse the second half, and compare once.
- **Space:** `O(1)` extra space.
- **Input behavior:** The parent algorithm reverses the second half and does not restore the original links.

## Intuition

Find the midpoint with fast and slow pointers. Skip the middle node for odd-length lists, reverse the second half, then compare its values with the first half. The parent solution uses constant extra space but leaves the second half reversed.

## Fully commented solution

```python
from typing import Optional

class Solution:
    def isPalindrome(self, head: Optional[ListNode]) -> bool:
        # Zero or one value is always a palindrome.
        if not head or not head.next:
            return True

        # Locate the midpoint; fast advances twice for each slow step.
        slow = head
        fast = head
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

        # For odd lengths, slow is on the middle node, which is not part of either half.
        if fast:
            slow = slow.next

        # Reverse the second half in place to compare it from its outer end.
        prev = None
        while slow:
            nxt = slow.next
            slow.next = prev
            prev = slow
            slow = nxt

        # Compare corresponding values until the reversed half is exhausted.
        while prev:
            if head.val != prev.val:
                return False
            head = head.next
            prev = prev.next

        return True
```

# [287. Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/)

**Difficulty:** Medium  |  **Pattern:** Fast and slow pointers / Floyd cycle detection

## Problem statement

An array contains `n + 1` integers in the range `[1, n]`, with exactly one value repeated one or more times. Return the duplicate without modifying the array and using constant extra space.

## Examples

1. `nums = [1, 3, 4, 2, 2]` → `2`.
2. `nums = [3, 1, 3, 4, 2]` → `3`.
3. `nums = [1, 1]` → `1`.

## Python 3 signature

```python
class Solution:
    def findDuplicate(self, nums: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def findDuplicate(self, nums: list[int]) -> int:
        slow = nums[0]
        fast = nums[0]

        while True:
            slow = nums[slow]
            fast = nums[nums[fast]]
            if slow == fast:
                break

        slow = nums[0]
        while slow != fast:
            slow = nums[slow]
            fast = nums[fast]

        return slow
```

## Dry run 1

Input: `nums = [1, 3, 4, 2, 2]`

| Phase | `slow` | `fast` | Action |
|---|---:|---:|---|
| Initialize | 1 | 1 | Both begin at `nums[0]` |
| Detect 1 | 3 | 2 | Move slow one indexed link and fast two |
| Detect 2 | 2 | 2 | Pointers meet inside the cycle |
| Reset | 1 | 2 | Reset slow to `nums[0]` |
| Find entry 1 | 3 | 4 | Advance both one indexed link |
| Find entry 2 | 2 | 2 | Meet at the duplicate value |

Result: `2`

## Dry run 2

Input: `nums = [3, 1, 3, 4, 2]`

| Phase | `slow` | `fast` | Action |
|---|---:|---:|---|
| Initialize | 3 | 3 | Both begin at `nums[0]` |
| Detect 1 | 4 | 2 | Advance slow one link and fast two |
| Detect 2 | 2 | 4 | Continue through the value-indexed cycle |
| Detect 3 | 3 | 3 | Pointers meet |
| Reset / entry | 3 | 3 | Slow starts at `nums[0]`, already the cycle entry |

Result: `3`

## Dry run 3

Input: `nums = [1, 1]`

| Phase | `slow` | `fast` | Action |
|---|---:|---:|---|
| Initialize | 1 | 1 | Both begin at `nums[0]` |
| Detect | 1 | 1 | Both follow index 1 and meet |
| Reset / entry | 1 | 1 | The duplicate is the cycle entry |

Result: `1`

## Time and space complexity

- **Time:** `O(n)`; both Floyd phases traverse the value-indexed cycle linearly.
- **Space:** `O(1)` extra space; the input is not modified.

## Intuition

Treat each array value as the next index in a linked structure. Because values stay within valid indices and a duplicate exists, this structure contains a cycle. Floyd's algorithm first finds a meeting point, then locates the cycle entry, which is the duplicate value.

## Fully commented solution

```python
class Solution:
    def findDuplicate(self, nums: list[int]) -> int:
        # Begin both cycle-detection pointers at the first value-indexed link.
        slow = nums[0]
        fast = nums[0]

        # Move through the implicit linked list until the different speeds meet.
        while True:
            slow = nums[slow]
            fast = nums[nums[fast]]
            if slow == fast:
                break

        # Reset one pointer to the start; equal-speed movement now finds cycle entry.
        slow = nums[0]
        while slow != fast:
            slow = nums[slow]
            fast = nums[fast]

        return slow
```

# [202. Happy Number](https://leetcode.com/problems/happy-number/)

**Difficulty:** Easy  |  **Pattern:** Fast and slow pointers / cycle detection

## Problem statement

Repeatedly replace a positive integer with the sum of the squares of its digits. Return `True` if the process reaches `1`; otherwise, it eventually repeats a non-1 value and should return `False`.

## Examples

1. `n = 19` → `True`.
2. `n = 2` → `False`.
3. `n = 1` → `True`.

## Python 3 signature

```python
class Solution:
    def isHappy(self, n: int) -> bool:
```

## Interview-grade solution

```python
class Solution:
    def isHappy(self, n: int) -> bool:
        def next_number(x: int) -> int:
            total = 0
            while x:
                x, mod = divmod(x, 10)
                total += mod * mod
            return total

        slow = n
        fast = n

        while True:
            slow = next_number(slow)
            fast = next_number(next_number(fast))
            if slow == fast:
                break

        return slow == 1
```

## Dry run 1

Input: `n = 19`

| Iteration | `slow` | `fast` | Action |
|---:|---:|---:|---|
| - | 19 | 19 | Initialize both pointers |
| 1 | 82 | 68 | `19 -> 82`; fast also advances `82 -> 68` |
| 2 | 68 | 1 | Slow advances once; fast advances twice |
| 3 | 100 | 1 | Continue the digit-square transformation |
| 4 | 1 | 1 | Pointers meet at 1; return `True` |

Result: `True`

## Dry run 2

Input: `n = 2`

| Iteration | `slow` | `fast` | Action |
|---:|---:|---:|---|
| - | 2 | 2 | Initialize both pointers |
| 1 | 4 | 16 | Follow the digit-square sequence |
| 2 | 16 | 58 | Fast advances two transformations |
| 3 | 37 | 145 | Continue through the sequence |
| 4 | 58 | 20 | Continue |
| 5 | 89 | 16 | Continue |
| 6 | 145 | 58 | Continue |
| 7 | 42 | 145 | Continue |
| 8 | 20 | 20 | Meet in the non-1 cycle; return `False` |

Result: `False`

## Dry run 3

Input: `n = 1`

| Iteration | `slow` | `fast` | Action |
|---:|---:|---:|---|
| - | 1 | 1 | Initialize both pointers |
| 1 | 1 | 1 | `next_number(1) == 1`; return `True` |

Result: `True`

## Time and space complexity

- **Time:** `O(log n)` for digit processing; under the problem constraints, transformed values are bounded and Floyd's cycle detection adds a constant number of steps.
- **Space:** `O(1)` extra space.

## Intuition

The digit-square transformation creates a deterministic sequence. It either reaches 1 or enters a cycle. Run the transformation once for slow and twice for fast; when they meet, the meeting value is 1 exactly when the number is happy.

## Fully commented solution

```python
class Solution:
    def isHappy(self, n: int) -> bool:
        def next_number(x: int) -> int:
            # Accumulate squared digits while consuming the decimal number.
            total = 0
            while x:
                x, mod = divmod(x, 10)
                total += mod * mod
            return total

        # Start both pointers at the input in the deterministic transformation sequence.
        slow = n
        fast = n

        # A meeting proves the sequence reached a cycle; fast takes two transforms per turn.
        while True:
            slow = next_number(slow)
            fast = next_number(next_number(fast))
            if slow == fast:
                break

        # The only successful cycle is the fixed point at 1.
        return slow == 1
```

# [204. Count Primes](https://leetcode.com/problems/count-primes/)

**Difficulty:** Medium  |  **Pattern:** Sieve / mark composite multiples

## Problem statement

Return the number of prime numbers strictly less than `n`. A prime number is greater than 1 and has no positive divisors other than 1 and itself.

## Examples

1. `n = 10` → `4` (`2`, `3`, `5`, and `7`).
2. `n = 0` → `0`.
3. `n = 3` → `1`.

## Python 3 signature

```python
class Solution:
    def countPrimes(self, n: int) -> int:
```

## Interview-grade solution

```python
import math

class Solution:
    def countPrimes(self, n: int) -> int:
        if n < 2:
            return 0

        is_prime = [True] * n
        is_prime[0] = is_prime[1] = False

        for p in range(2, int(math.sqrt(n)) + 1):
            if is_prime[p]:
                for multiple in range(p * p, n, p):
                    is_prime[multiple] = False

        return sum(is_prime)
```

## Dry run 1

Input: `n = 10`

| Stage | `p` | `is_prime` | Action |
|---|---:|---|---|
| Initialize | - | `[F, F, T, T, T, T, T, T, T, T]` | Mark 0 and 1 as non-prime |
| Sieve | 2 | `[F, F, T, T, F, T, F, T, F, T]` | Mark 4, 6, and 8 |
| Sieve | 3 | `[F, F, T, T, F, T, F, T, F, F]` | Mark 9 |
| Count | - | - | Four `True` entries remain: 2, 3, 5, and 7 |

Result: `4`

## Dry run 2

Input: `n = 0`

| Stage | Action | Result |
|---|---|---:|
| Guard | `n < 2`, so return before allocating the sieve | 0 |

Result: `0`

## Dry run 3

Input: `n = 3`

| Stage | `is_prime` | Action |
|---|---|---|
| Initialize | `[F, F, T]` | Mark 0 and 1 as non-prime |
| Sieve loop | `[F, F, T]` | No `p` is at most `sqrt(3)` |
| Count | `[F, F, T]` | Only 2 is prime and less than 3 |

Result: `1`

## Time and space complexity

- **Time:** `O(n log log n)` for the Sieve of Eratosthenes.
- **Space:** `O(n)` for the primality flags.

## Intuition

Start by assuming every number from 2 to `n - 1` is prime. For each still-prime `p` up to `sqrt(n)`, mark its multiples starting at `p * p`; smaller multiples already have a smaller prime factor. Count the flags that remain true.

## Fully commented solution

```python
import math

class Solution:
    def countPrimes(self, n: int) -> int:
        # No prime number is less than 2.
        if n < 2:
            return 0

        # Treat candidates as prime until a factor proves otherwise.
        is_prime = [True] * n
        # Zero and one are not prime by definition.
        is_prime[0] = is_prime[1] = False

        # A composite has a factor no greater than its square root.
        for p in range(2, int(math.sqrt(n)) + 1):
            if is_prime[p]:
                # Start at p squared because lower multiples were marked by smaller primes.
                for multiple in range(p * p, n, p):
                    is_prime[multiple] = False

        # Count all unmarked values in the required exclusive range [0, n).
        return sum(is_prime)
```

# [125. Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)

**Difficulty:** Easy  |  **Pattern:** Opposing pointers / filtered comparison

## Problem statement

Determine whether a string is a palindrome after ignoring non-alphanumeric characters and comparing letters without regard to case. An empty filtered string is a palindrome.

## Examples

1. `s = "A man, a plan, a canal: Panama"` → `True`.
2. `s = "race a car"` → `False`.
3. `s = "., "` → `True`.

## Python 3 signature

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
```

## Interview-grade solution

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        left, right = 0, len(s) - 1

        while left < right:
            while left < right and not s[left].isalnum():
                left += 1
            while left < right and not s[right].isalnum():
                right -= 1
            if s[left].lower() != s[right].lower():
                return False
            left += 1
            right -= 1

        return True
```

## Dry run 1

Input: `s = "a, A"`

| `left` | `right` | Characters compared | Action |
|---:|---:|---|---|
| 0 | 3 | `a`, `A` | Compare lowercase forms; they match, then move inward |
| 1 | 2 | `,`, space | Skip the comma; the center compares to itself and cannot mismatch |
| 3 | 1 | - | Pointers cross; return `True` |

Result: `True`

## Dry run 2

Input: `s = "ab,ca"`

| `left` | `right` | Characters compared | Action |
|---:|---:|---|---|
| 0 | 4 | `a`, `a` | Match; move inward |
| 1 | 3 | `b`, `c` | Lowercase characters differ; return `False` |

Result: `False`

## Dry run 3

Input: `s = "."`

| `left` | `right` | Action |
|---:|---:|---|
| 0 | 0 | The loop is skipped because the single character is already the center |

Result: `True`

## Time and space complexity

- **Time:** `O(n)`; each pointer moves inward across the string at most once.
- **Space:** `O(1)` extra space.

## Intuition

Only alphanumeric characters affect the palindrome check. Advance each end past ignored characters, compare the next meaningful pair case-insensitively, and stop at the first mismatch or when the pointers meet.

## Fully commented solution

```python
class Solution:
    def isPalindrome(self, s: str) -> bool:
        # Compare the next eligible characters from the two ends of the string.
        left, right = 0, len(s) - 1

        while left < right:
            # Ignore characters excluded from the palindrome definition.
            while left < right and not s[left].isalnum():
                left += 1
            while left < right and not s[right].isalnum():
                right -= 1
            # Case folding makes uppercase and lowercase letters equivalent.
            if s[left].lower() != s[right].lower():
                return False
            left += 1
            right -= 1

        return True
```

# [680. Valid Palindrome II](https://leetcode.com/problems/valid-palindrome-ii/)

**Difficulty:** Easy  |  **Pattern:** Opposing pointers / one-skip retry

## Problem statement

Return `True` if a lowercase string can become a palindrome after deleting at most one character.

## Examples

1. `s = "aba"` → `True`.
2. `s = "abca"` → `True`.
3. `s = "abc"` → `False`.

## Python 3 signature

```python
class Solution:
    def validPalindrome(self, s: str) -> bool:
```

## Interview-grade solution

```python
class Solution:
    def validPalindrome(self, s: str) -> bool:
        def is_palindrome(lo: int, hi: int) -> bool:
            while lo < hi:
                if s[lo] != s[hi]:
                    return False
                lo += 1
                hi -= 1
            return True

        left, right = 0, len(s) - 1
        while left < right:
            if s[left] == s[right]:
                left += 1
                right -= 1
            else:
                return is_palindrome(left + 1, right) or is_palindrome(left, right - 1)
        return True
```

## Dry run 1

Input: `s = "abca"`

| `left` | `right` | Characters | Action |
|---:|---:|---|---|
| 0 | 3 | `a`, `a` | Match; move inward |
| 1 | 2 | `b`, `c` | First mismatch; try deleting either endpoint |
| 2 | 2 | `c` | Skip `b`; remaining range is a palindrome |

Result: `True`

## Dry run 2

Input: `s = "aba"`

| `left` | `right` | Characters | Action |
|---:|---:|---|---|
| 0 | 2 | `a`, `a` | Match; move inward |
| 1 | 1 | `b` | Pointers meet without a deletion |

Result: `True`

## Dry run 3

Input: `s = "abc"`

| Check | Remaining substring | Palindrome? |
|---|---|---|
| Initial | `"abc"` | Mismatch at `a` and `c` |
| Delete left `a` | `"bc"` | No |
| Delete right `c` | `"ab"` | No |

Result: `False`

## Time and space complexity

- **Time:** `O(n)`; at most two linear palindrome checks follow the first mismatch.
- **Space:** `O(1)` extra space.

## Intuition

Matching outer characters are safe to keep. At the first mismatch, any valid solution must delete one of those two endpoints, so check both remaining ranges with a helper and accept if either is a palindrome.

## Fully commented solution

```python
class Solution:
    def validPalindrome(self, s: str) -> bool:
        def is_palindrome(lo: int, hi: int) -> bool:
            # Verify a candidate range after using the one allowed deletion.
            while lo < hi:
                if s[lo] != s[hi]:
                    return False
                lo += 1
                hi -= 1
            return True

        # Begin by comparing the outermost characters.
        left, right = 0, len(s) - 1
        while left < right:
            if s[left] == s[right]:
                left += 1
                right -= 1
            else:
                # The first mismatch forces the only deletion to be one of these endpoints.
                return is_palindrome(left + 1, right) or is_palindrome(left, right - 1)
        return True
```

# [7. Reverse Integer](https://leetcode.com/problems/reverse-integer/)

**Difficulty:** Medium  |  **Pattern:** Digit processing / overflow guard

## Problem statement

Reverse the decimal digits of a signed 32-bit integer. If the reversed value falls outside `[-2^31, 2^31 - 1]`, return `0`. Reversed leading zeros are omitted naturally.

## Examples

1. `x = 123` → `321`.
2. `x = -120` → `-21`.
3. `x = 1534236469` → `0` because the reversed value exceeds the 32-bit range.

## Python 3 signature

```python
class Solution:
    def reverse(self, x: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def reverse(self, x: int) -> int:
        sign = -1 if x < 0 else 1
        x = abs(x)
        result = 0

        while x:
            if result > (2**31 - 1) // 10:
                return 0
            result = result * 10 + x % 10
            x //= 10

        return sign * result
```

## Dry run 1

Input: `x = 123`

| `x` before | Digit | `result` after | `x` after |
|---:|---:|---:|---:|
| 123 | 3 | 3 | 12 |
| 12 | 2 | 32 | 1 |
| 1 | 1 | 321 | 0 |

Result: `321`

## Dry run 2

Input: `x = -120`

| Stage | `sign` | Magnitude `x` | `result` | Action |
|---|---:|---:|---:|---|
| Initialize | -1 | 120 | 0 | Save the sign and process the magnitude |
| Digit 0 | -1 | 12 | 0 | Append trailing zero; result stays 0 |
| Digit 2 | -1 | 1 | 2 | Append digit 2 |
| Digit 1 | -1 | 0 | 21 | Append digit 1 |

Result: `-21`

## Dry run 3

Input: `x = 1534236469`

| Stage | `result` | Remaining `x` | Action |
|---|---:|---:|---|
| Initialize | 0 | 1534236469 | Sign is positive |
| Process digits | 964632435 | 1 | The reversed prefix is still within the guard |
| Overflow check | 964632435 | 1 | `result > (2**31 - 1) // 10`, so return `0` before appending the last digit |

Result: `0`

## Time and space complexity

- **Time:** `O(log |x|)`; process each decimal digit once.
- **Space:** `O(1)` extra space.

## Intuition

Peel off the final digit with modulo and append it to the result. Before multiplying the current result by ten, guard against exceeding the 32-bit positive limit; preserve the sign separately and reapply it after the digits are reversed.

## Fully commented solution

```python
class Solution:
    def reverse(self, x: int) -> int:
        # Keep the sign separate so digit extraction works on a non-negative magnitude.
        sign = -1 if x < 0 else 1
        x = abs(x)
        # Accumulate reversed digits from least significant to most significant.
        result = 0

        while x:
            # If another decimal shift would exceed the 32-bit bound, the answer is invalid.
            if result > (2**31 - 1) // 10:
                return 0
            result = result * 10 + x % 10
            x //= 10

        return sign * result
```

# [121. Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)

**Difficulty:** Easy  |  **Pattern:** One-pass minimum / buy before sell

## Problem statement

Given daily stock prices, choose one day to buy and a later day to sell to maximize profit. Return `0` if no positive profit is possible.

## Examples

1. `prices = [7, 1, 5, 3, 6, 4]` → `5`.
2. `prices = [7, 6, 4, 3, 1]` → `0`.
3. `prices = [2, 4, 1]` → `2`.

## Python 3 signature

```python
class Solution:
    def maxProfit(self, prices: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        if not prices:
            return 0

        min_price = prices[0]
        best = 0

        for price in prices[1:]:
            min_price = min(min_price, price)
            best = max(best, price - min_price)

        return best
```

## Dry run 1

Input: `prices = [7, 1, 5, 3, 6, 4]`

| `price` | `min_price` after update | `best` after update | Action |
|---:|---:|---:|---|
| - | 7 | 0 | Initialize from the first price |
| 1 | 1 | 0 | New minimum; no profit yet |
| 5 | 1 | 4 | Profit from buying at 1 |
| 3 | 1 | 4 | Keep the prior best |
| 6 | 1 | 5 | Improve profit to 5 |
| 4 | 1 | 5 | Keep the prior best |

Result: `5`

## Dry run 2

Input: `prices = [7, 6, 4, 3, 1]`

| `price` | `min_price` | `best` |
|---:|---:|---:|
| - | 7 | 0 |
| 6 | 6 | 0 |
| 4 | 4 | 0 |
| 3 | 3 | 0 |
| 1 | 1 | 0 |

Result: `0`

## Dry run 3

Input: `prices = [2, 4, 1]`

| `price` | `min_price` | `best` |
|---:|---:|---:|
| - | 2 | 0 |
| 4 | 2 | 2 |
| 1 | 1 | 2 |

Result: `2`

## Time and space complexity

- **Time:** `O(n)`; inspect each price once.
- **Space:** `O(n)` for the `prices[1:]` slice created by this parent implementation.

## Intuition

At each selling day, the best possible earlier buy is the minimum price seen so far. Update that minimum and compare the current price against it; this enforces buying before selling while tracking the best profit.

## Fully commented solution

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        # No buy-and-sell pair exists in an empty price list.
        if not prices:
            return 0

        # The first day is the earliest possible buy day.
        min_price = prices[0]
        # Zero is the best result when prices only decline.
        best = 0

        for price in prices[1:]:
            # Keep the cheapest buy price available before or on this day.
            min_price = min(min_price, price)
            # Treat this day as a possible sell day after considering its price.
            best = max(best, price - min_price)

        return best
```

# [122. Best Time to Buy and Sell Stock II](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-ii/)

**Difficulty:** Medium  |  **Pattern:** Greedy adjacent gains

## Problem statement

Given daily stock prices, maximize profit by making as many transactions as desired, but complete a sale before buying again. Return the total profit.

## Examples

1. `prices = [7, 1, 5, 3, 6, 4]` → `7`.
2. `prices = [1, 2, 3, 4, 5]` → `4`.
3. `prices = [7, 6, 4, 3, 1]` → `0`.

## Python 3 signature

```python
class Solution:
    def maxProfit(self, prices: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        profit = 0
        for i in range(1, len(prices)):
            if prices[i] > prices[i - 1]:
                profit += prices[i] - prices[i - 1]
        return profit
```

## Dry run 1

Input: `prices = [7, 1, 5, 3, 6, 4]`

| `i` | Previous price | Current price | Added gain | `profit` |
|---:|---:|---:|---:|---:|
| - | - | - | - | 0 |
| 1 | 7 | 1 | 0 | 0 |
| 2 | 1 | 5 | 4 | 4 |
| 3 | 5 | 3 | 0 | 4 |
| 4 | 3 | 6 | 3 | 7 |
| 5 | 6 | 4 | 0 | 7 |

Result: `7`

## Dry run 2

Input: `prices = [1, 2, 3, 4, 5]`

| `i` | Previous price | Current price | Added gain | `profit` |
|---:|---:|---:|---:|---:|
| - | - | - | - | 0 |
| 1 | 1 | 2 | 1 | 1 |
| 2 | 2 | 3 | 1 | 2 |
| 3 | 3 | 4 | 1 | 3 |
| 4 | 4 | 5 | 1 | 4 |

Result: `4`

## Dry run 3

Input: `prices = [7, 6, 4, 3, 1]`

| `i` | Previous price | Current price | Added gain | `profit` |
|---:|---:|---:|---:|---:|
| - | - | - | - | 0 |
| 1 | 7 | 6 | 0 | 0 |
| 2 | 6 | 4 | 0 | 0 |
| 3 | 4 | 3 | 0 | 0 |
| 4 | 3 | 1 | 0 | 0 |

Result: `0`

## Time and space complexity

- **Time:** `O(n)`; inspect each adjacent price pair once.
- **Space:** `O(1)` extra space.

## Intuition

Every positive day-to-day rise can be captured as profit. Adding all positive adjacent differences is equivalent to buying before an increasing run and selling at its end, then repeating for later runs.

## Fully commented solution

```python
class Solution:
    def maxProfit(self, prices: list[int]) -> int:
        # Accumulate all profitable upward steps across the price sequence.
        profit = 0
        for i in range(1, len(prices)):
            # A positive rise can be captured as a buy on the previous day and sell today.
            if prices[i] > prices[i - 1]:
                profit += prices[i] - prices[i - 1]
        return profit
```

# [11. Container With Most Water](https://leetcode.com/problems/container-with-most-water/)

**Difficulty:** Medium  |  **Pattern:** Opposing pointers / greedy boundary reduction

## Problem statement

Given non-negative heights at consecutive positions, choose two lines that with the x-axis hold the most water. The container's area is the distance between the lines multiplied by the shorter height.

## Examples

1. `height = [1, 8, 6, 2, 5, 4, 8, 3, 7]` → `49`.
2. `height = [1, 1]` → `1`.
3. `height = [1, 2, 1]` → `2`.

## Python 3 signature

```python
class Solution:
    def maxArea(self, height: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def maxArea(self, height: list[int]) -> int:
        left, right = 0, len(height) - 1
        best = 0

        while left < right:
            width = right - left
            best = max(best, min(height[left], height[right]) * width)

            if height[left] <= height[right]:
                left += 1
            else:
                right -= 1

        return best
```

## Dry run 1

Input: `height = [1, 8, 6, 2, 5, 4, 8, 3, 7]`

| `left` | `right` | Heights | `width` | Area | `best` | Move |
|---:|---:|---|---:|---:|---:|---|
| - | - | - | - | - | 0 | Initialize at both ends |
| 0 | 8 | 1, 7 | 8 | 8 | 8 | Move left (shorter side) |
| 1 | 8 | 8, 7 | 7 | 49 | 49 | Move right |
| 1 | 7 | 8, 3 | 6 | 18 | 49 | Move right |
| 1 | 6 | 8, 8 | 5 | 40 | 49 | Move left on tie |
| 2 | 6 | 6, 8 | 4 | 24 | 49 | Move left |
| 3 | 6 | 2, 8 | 3 | 6 | 49 | Move left |
| 4 | 6 | 5, 8 | 2 | 10 | 49 | Move left |
| 5 | 6 | 4, 8 | 1 | 4 | 49 | Move left; pointers meet |

Result: `49`

## Dry run 2

Input: `height = [1, 1]`

| `left` | `right` | `width` | Area | `best` |
|---:|---:|---:|---:|---:|
| - | - | - | - | 0 |
| 0 | 1 | 1 | 1 | 1 |

Result: `1`

## Dry run 3

Input: `height = [1, 2, 1]`

| `left` | `right` | Heights | `width` | Area | `best` | Move |
|---:|---:|---|---:|---:|---:|---|
| - | - | - | - | - | 0 | Initialize |
| 0 | 2 | 1, 1 | 2 | 2 | 2 | Move left on tie |
| 1 | 2 | 2, 1 | 1 | 1 | 2 | Move right; pointers meet |

Result: `2`

## Time and space complexity

- **Time:** `O(n)`; each step moves one pointer inward.
- **Space:** `O(1)` extra space.

## Intuition

Area is limited by the shorter wall. Moving the taller wall cannot improve the height bound and only reduces width, so discard the shorter wall and search for a taller replacement. Track the best area seen before each move.

## Fully commented solution

```python
class Solution:
    def maxArea(self, height: list[int]) -> int:
        # Begin with the widest possible container.
        left, right = 0, len(height) - 1
        # Keep the largest area found while reducing the candidate width.
        best = 0

        while left < right:
            # The shorter wall sets the water height for this pair.
            width = right - left
            best = max(best, min(height[left], height[right]) * width)

            # Only moving the shorter wall can possibly find a taller limiting boundary.
            if height[left] <= height[right]:
                left += 1
            else:
                right -= 1

        return best
```

# [21. Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/)

**Difficulty:** Easy  |  **Pattern:** Two-list merge / linked-list pointers

## Problem statement

Merge two sorted linked lists into one sorted linked list by reusing their nodes. Return the head of the merged list.

## Examples

1. `list1 = [1, 2, 4]`, `list2 = [1, 3, 4]` → `[1, 1, 2, 3, 4, 4]`.
2. `list1 = []`, `list2 = [0, 2]` → `[0, 2]`.
3. `list1 = [1, 2]`, `list2 = []` → `[1, 2]`.

## Python 3 signature

```python
class Solution:
    def mergeTwoLists(self, list1: Optional[ListNode], list2: Optional[ListNode]) -> Optional[ListNode]:
```

## Interview-grade solution

```python
from typing import Optional

class Solution:
    def mergeTwoLists(self, list1: Optional[ListNode], list2: Optional[ListNode]) -> Optional[ListNode]:
        dummy = ListNode(0)
        tail = dummy

        while list1 and list2:
            if list1.val <= list2.val:
                tail.next = list1
                list1 = list1.next
            else:
                tail.next = list2
                list2 = list2.next
            tail = tail.next

        tail.next = list1 if list1 else list2
        return dummy.next
```

## Dry run 1

Input: `list1 = [1, 2, 4]`, `list2 = [1, 3, 4]`

| `list1` head | `list2` head | Appended node | Merged values |
|---:|---:|---:|---|
| - | - | - | Initialize dummy and tail |
| 1 | 1 | 1 from `l1` | `[1]` |
| 2 | 1 | 1 from `l2` | `[1, 1]` |
| 2 | 3 | 2 from `l1` | `[1, 1, 2]` |
| 4 | 3 | 3 from `l2` | `[1, 1, 2, 3]` |
| 4 | 4 | 4 from `l1` | `[1, 1, 2, 3, 4]` |
| `None` | 4 | Attach remaining `l2` | `[1, 1, 2, 3, 4, 4]` |

Result: `[1, 1, 2, 3, 4, 4]`

## Dry run 2

Input: `list1 = []`, `list2 = [0, 2]`

| Stage | `list1` | `list2` | Action |
|---|---|---|---|
| Initialize | `None` | Node 0 | Create dummy and set tail to it |
| Attach remainder | `None` | Node 0 | No comparison loop; connect `dummy.next` to `l2` |

Result: `[0, 2]`

## Dry run 3

Input: `list1 = [1, 2]`, `list2 = []`

| Stage | `list1` | `list2` | Action |
|---|---|---|---|
| Initialize | Node 1 | `None` | Create dummy and set tail to it |
| Attach remainder | Node 1 | `None` | Connect tail to the remaining `l1` list |

Result: `[1, 2]`

## Time and space complexity

- **Time:** `O(m + n)`; each node is consumed once.
- **Space:** `O(1)` auxiliary space, reusing the input nodes.

## Intuition

Use a dummy head to simplify building the result. Repeatedly attach the smaller current node, advance that list, and move the tail. Once one list ends, attach the other remainder because it is already sorted.

## Fully commented solution

```python
from typing import Optional

class Solution:
    def mergeTwoLists(self, list1: Optional[ListNode], list2: Optional[ListNode]) -> Optional[ListNode]:
        # Provide a predecessor so the first selected node is attached uniformly.
        dummy = ListNode(0)
        tail = dummy

        while list1 and list2:
            if list1.val <= list2.val:
                tail.next = list1
                list1 = list1.next
            else:
                tail.next = list2
                list2 = list2.next
            # Advance the merged-list tail after attaching the smaller node.
            tail = tail.next

        # The remaining list is already sorted and can be appended as one chain.
        tail.next = list1 if list1 else list2
        return dummy.next
```

# [23. Merge k Sorted Lists](https://leetcode.com/problems/merge-k-sorted-lists/)

**Difficulty:** Hard  |  **Pattern:** Min-heap / k-way merge

## Problem statement

Given `k` sorted linked lists, merge them into one sorted linked list by reusing the nodes. Return the head of the merged list.

## Examples

1. `lists = [[1, 4, 5], [1, 3, 4], [2, 6]]` → `[1, 1, 2, 3, 4, 4, 5, 6]`.
2. `lists = []` → `[]`.
3. `lists = [[]]` → `[]`.

## Python 3 signature

```python
class Solution:
    def mergeKLists(self, lists: List[Optional[ListNode]]) -> Optional[ListNode]:
```

## Interview-grade solution

```python
import heapq
from typing import List, Optional

class Solution:
    def mergeKLists(self, lists: List[Optional[ListNode]]) -> Optional[ListNode]:
        heap = []

        for i, head in enumerate(lists):
            if head:
                heapq.heappush(heap, (head.val, i, head))

        dummy = ListNode(0)
        tail = dummy

        while heap:
            val, index, node = heapq.heappop(heap)
            tail.next = node
            tail = tail.next

            if node.next:
                heapq.heappush(heap, (node.next.val, index, node.next))

        return dummy.next
```

## Dry run 1

Input: `lists = [[1, 4, 5], [1, 3, 4], [2, 6]]`

| Popped node `(value, list index)` | Heap candidates after push | Merged values |
|---|---|---|
| - | `[(1, 0), (1, 1), (2, 2)]` | `[]` |
| `(1, 0)` | `[(1, 1), (2, 2), (4, 0)]` | `[1]` |
| `(1, 1)` | `[(2, 2), (3, 1), (4, 0)]` | `[1, 1]` |
| `(2, 2)` | `[(3, 1), (4, 0), (6, 2)]` | `[1, 1, 2]` |
| `(3, 1)` | `[(4, 0), (4, 1), (6, 2)]` | `[1, 1, 2, 3]` |
| `(4, 0)` | `[(4, 1), (5, 0), (6, 2)]` | `[1, 1, 2, 3, 4]` |
| `(4, 1)` | `[(5, 0), (6, 2)]` | `[1, 1, 2, 3, 4, 4]` |
| `(5, 0)` | `[(6, 2)]` | `[1, 1, 2, 3, 4, 4, 5]` |
| `(6, 2)` | `[]` | `[1, 1, 2, 3, 4, 4, 5, 6]` |

Result: `[1, 1, 2, 3, 4, 4, 5, 6]`

## Dry run 2

Input: `lists = []`

| Stage | Heap | Action |
|---|---|---|
| Initialize | `[]` | No list heads to add |
| Merge | `[]` | Skip the loop; return `dummy.next`, which is `None` |

Result: `[]`

## Dry run 3

Input: `lists = [[], []]`

| Stage | Heap | Action |
|---|---|---|
| Initialize | `[]` | Empty list heads are skipped |
| Merge | `[]` | No nodes to append; return `None` |

Result: `[]`

## Time and space complexity

- **Time:** `O(N log k)`; each of the `N` nodes is pushed and popped once, with heap size at most `k`.
- **Space:** `O(k)` for the heap, reusing the input nodes.

## Intuition

The smallest remaining node must be one of the `k` current list heads. Keep one head per non-empty list in a min-heap, pop the smallest, append it, then add that node's successor from the same list. The list index in each heap tuple breaks ties without comparing node objects.

## Fully commented solution

```python
import heapq
from typing import List, Optional

class Solution:
    def mergeKLists(self, lists: List[Optional[ListNode]]) -> Optional[ListNode]:
        # Keep only the current head of each non-empty list in the min-heap.
        heap = []

        for i, head in enumerate(lists):
            if head:
                # The list index breaks equal-value ties before Python compares node objects.
                heapq.heappush(heap, (head.val, i, head))

        # Use a dummy predecessor while building the merged chain.
        dummy = ListNode(0)
        tail = dummy

        while heap:
            # The smallest available list head is the next node in sorted order.
            val, index, node = heapq.heappop(heap)
            tail.next = node
            tail = tail.next

            # Add only this node's successor, keeping at most one candidate per list.
            if node.next:
                heapq.heappush(heap, (node.next.val, index, node.next))

        return dummy.next
```

# [328. Odd Even Linked List](https://leetcode.com/problems/odd-even-linked-list/)

**Difficulty:** Medium  |  **Pattern:** Linked-list pointer rewiring / stable positional grouping

## Problem statement

Reorder a linked list so nodes at odd 1-based positions come first, followed by nodes at even positions. Preserve the original relative order within both groups, change links rather than node values, and use constant extra space.

## Examples

1. `head = [1, 2, 3, 4, 5]` → `[1, 3, 5, 2, 4]`.
2. `head = [2, 1, 3, 5, 6, 4, 7]` → `[2, 3, 6, 7, 1, 5, 4]`.
3. `head = []` → `[]`.

## Python 3 signature

```python
class Solution:
    def oddEvenList(self, head: Optional[ListNode]) -> Optional[ListNode]:
```

## Interview-grade solution

```python
from typing import Optional

class Solution:
    def oddEvenList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if not head or not head.next:
            return head

        odd = head
        even = head.next
        even_head = even

        while even and even.next:
            odd.next = even.next
            odd = odd.next
            even.next = odd.next
            even = even.next

        odd.next = even_head
        return head
```

## Dry run 1

Input: `head = [1, 2, 3, 4, 5]`

| Stage | `odd` | `even` | Link updates / arrangement |
|---|---:|---:|---|
| Initialize | 1 | 2 | Save `even_head = 2`; original chain is `1 -> 2 -> 3 -> 4 -> 5` |
| Iteration 1 | 1 -> 3 | 2 -> 4 | Set `1.next = 3`, then `2.next = 4` |
| Iteration 2 | 3 -> 5 | 4 -> None | Set `3.next = 5`, then `4.next = None` |
| Reconnect | 5 | None | Set `5.next = even_head`; result is `1 -> 3 -> 5 -> 2 -> 4` |

Result: `[1, 3, 5, 2, 4]`

## Dry run 2

Input: `head = [2, 1, 3, 5, 6, 4, 7]`

| Stage | `odd` | `even` | Link updates / arrangement |
|---|---:|---:|---|
| Initialize | 2 | 1 | Save `even_head = 1` |
| Iteration 1 | 2 -> 3 | 1 -> 5 | Link the next odd node after 2 and next even node after 1 |
| Iteration 2 | 3 -> 6 | 5 -> 4 | Extend both positional chains |
| Iteration 3 | 6 -> 7 | 4 -> None | Add final odd node and terminate the even chain |
| Reconnect | 7 | None | Set `7.next = even_head`; result is `2 -> 3 -> 6 -> 7 -> 1 -> 5 -> 4` |

Result: `[2, 3, 6, 7, 1, 5, 4]`

## Dry run 3

Input: `head = []`

| Stage | `head` | Action |
|---|---|---|
| Initialize | `None` | The guard returns the unchanged head before creating group pointers |

Result: `[]`

## Time and space complexity

- **Time:** `O(n)`; each node is visited once.
- **Space:** `O(1)` extra space; the existing links are rewired in place.

## Intuition

Maintain two chains using the current odd-position and even-position nodes. The first even node is saved as `even_head`; after alternating links to build both stable chains, connect the odd chain's tail to that saved head.

## Fully commented solution

```python
from typing import Optional

class Solution:
    def oddEvenList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        # Lists shorter than two nodes already have the required grouping.
        if not head or not head.next:
            return head

        # The odd chain starts at the head; preserve the even chain's head for reconnection.
        odd = head
        even = head.next
        even_head = even

        while even and even.next:
            # Link the next odd-position node, then advance the odd-chain tail.
            odd.next = even.next
            odd = odd.next
            # Link the next even-position node using the odd node's still-unprocessed successor.
            even.next = odd.next
            even = even.next

        # Keep the two stable positional groups contiguous.
        odd.next = even_head
        return head
```

# [206. Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/)

**Difficulty:** Easy  |  **Pattern:** Linked-list pointer reversal

## Problem statement

Reverse all links in a singly linked list in place and return the new head. The node values stay unchanged; an empty list returns `None`.

## Examples

1. `head = [1, 2, 3, 4, 5]` → `[5, 4, 3, 2, 1]`.
2. `head = [1, 2]` → `[2, 1]`.
3. `head = []` → `[]`.

## Python 3 signature

```python
class Solution:
    def reverseList(self, head: Optional[ListNode]) -> Optional[ListNode]:
```

## Interview-grade solution

```python
from typing import Optional

class Solution:
    def reverseList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        prev = None
        curr = head

        while curr:
            nxt = curr.next
            curr.next = prev
            prev = curr
            curr = nxt

        return prev
```

## Dry run 1

Input: `head = [1, 2, 3]`

| Stage | `prev` | `curr` | `nxt` | Reversed prefix |
|---|---:|---:|---:|---|
| Initialize | `None` | 1 | - | Empty |
| Iteration 1 | 1 | 2 | 2 | `1 -> None` |
| Iteration 2 | 2 | 3 | 3 | `2 -> 1 -> None` |
| Iteration 3 | 3 | `None` | `None` | `3 -> 2 -> 1 -> None` |

Result: `[3, 2, 1]`

## Dry run 2

Input: `head = []`

| Stage | `prev` | `curr` | Action |
|---|---|---|---|
| Initialize | `None` | `None` | The loop is skipped |
| Return | `None` | `None` | Return `prev` |

Result: `[]`

## Dry run 3

Input: `head = [7]`

| Stage | `prev` | `curr` | `nxt` | Reversed prefix |
|---|---:|---:|---:|---|
| Initialize | `None` | 7 | - | Empty |
| Iteration 1 | 7 | `None` | `None` | `7 -> None` |

Result: `[7]`

## Time and space complexity

- **Time:** `O(n)`; each node is processed once.
- **Space:** `O(1)` extra space.

## Intuition

At each node, save its original successor before reversing the link. Then point the current node back to the already-reversed prefix and advance both pointers. `prev` becomes the new head once `curr` reaches the end.

## Fully commented solution

```python
from typing import Optional

class Solution:
    def reverseList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        # The reversed prefix is empty before the first node is processed.
        prev = None
        curr = head

        while curr:
            # Preserve the unprocessed suffix before overwriting this node's link.
            nxt = curr.next
            # Extend the reversed prefix by pointing the current node backward.
            curr.next = prev
            prev = curr
            curr = nxt

        # The final processed node is now the head of the reversed list.
        return prev
```

# [92. Reverse Linked List II](https://leetcode.com/problems/reverse-linked-list-ii/)

**Difficulty:** Medium  |  **Pattern:** Linked-list segment reversal / head insertion

## Problem statement

Given a singly linked list and 1-based positions `left` and `right`, reverse the nodes from `left` through `right` and return the list head. Keep nodes outside the segment in place.

## Examples

1. `head = [1, 2, 3, 4, 5]`, `left = 2`, `right = 4` → `[1, 4, 3, 2, 5]`.
2. `head = [5]`, `left = 1`, `right = 1` → `[5]`.
3. `head = [1, 2, 3]`, `left = 1`, `right = 3` → `[3, 2, 1]`.

## Python 3 signature

```python
class Solution:
    def reverseBetween(self, head: Optional[ListNode], left: int, right: int) -> Optional[ListNode]:
```

## Interview-grade solution

```python
from typing import Optional

class Solution:
    def reverseBetween(self, head: Optional[ListNode], left: int, right: int) -> Optional[ListNode]:
        dummy = ListNode(0)
        dummy.next = head
        prev = dummy

        for _ in range(left - 1):
            prev = prev.next

        curr = prev.next
        for _ in range(right - left):
            nxt = curr.next
            curr.next = nxt.next
            nxt.next = prev.next
            prev.next = nxt

        return dummy.next
```

## Dry run 1

Input: `head = [1, 2, 3, 4, 5]`, `left = 2`, `right = 4`

| Stage | `prev` | `curr` | `nxt` | List after update |
|---|---:|---:|---:|---|
| Initialize | dummy before 1 | 2 | - | `1 -> 2 -> 3 -> 4 -> 5` |
| Iteration 1 | dummy before 1 | 2 | 3 | `1 -> 3 -> 2 -> 4 -> 5` |
| Iteration 2 | dummy before 1 | 2 | 4 | `1 -> 4 -> 3 -> 2 -> 5` |

Result: `[1, 4, 3, 2, 5]`

## Dry run 2

Input: `head = [5]`, `left = 1`, `right = 1`

| Stage | `prev` | `curr` | Action |
|---|---|---:|---|
| Initialize | dummy | 5 | The reversal loop runs zero times |
| Return | dummy | 5 | `dummy.next` is still the original head |

Result: `[5]`

## Dry run 3

Input: `head = [1, 2, 3]`, `left = 1`, `right = 3`

| Iteration | `prev` | `curr` | `nxt` | List after update |
|---:|---|---:|---:|---|
| Initialize | dummy | 1 | - | `1 -> 2 -> 3` |
| 1 | dummy | 1 | 2 | `2 -> 1 -> 3` |
| 2 | dummy | 1 | 3 | `3 -> 2 -> 1` |

Result: `[3, 2, 1]`

## Time and space complexity

- **Time:** `O(n)`; locating the segment and moving its nodes each take at most one pass.
- **Space:** `O(1)` extra space.

## Intuition

Find the node before the segment, then repeatedly remove the node after `curr` and insert it at the segment's front. `curr` remains the segment's tail while the sublist grows in reverse order.

## Fully commented solution

```python
from typing import Optional

class Solution:
    def reverseBetween(self, head: Optional[ListNode], left: int, right: int) -> Optional[ListNode]:
        # A dummy predecessor handles reversal that begins at the original head.
        dummy = ListNode(0)
        dummy.next = head
        prev = dummy

        # Stop at the node immediately before the segment to be reversed.
        for _ in range(left - 1):
            prev = prev.next

        # Keep curr at the segment tail as nodes after it are moved to the front.
        curr = prev.next
        for _ in range(right - left):
            # Save the node being moved and preserve the remainder of the list.
            nxt = curr.next
            curr.next = nxt.next
            # Insert nxt immediately after prev, growing the reversed prefix.
            nxt.next = prev.next
            prev.next = nxt

        return dummy.next
```

# [209. Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/)

**Difficulty:** Medium  |  **Pattern:** Variable sliding window / minimum valid range

## Problem statement

Given a positive integer `target` and an array of positive integers, return the minimum length of a contiguous subarray whose sum is at least `target`. Return `0` if no such subarray exists.

## Examples

1. `target = 7`, `nums = [2, 3, 1, 2, 4, 3]` → `2`.
2. `target = 4`, `nums = [1, 4, 4]` → `1`.
3. `target = 11`, `nums = [1, 1, 1, 1]` → `0`.

## Python 3 signature

```python
class Solution:
    def minSubArrayLen(self, target: int, nums: List[int]) -> int:
```

## Interview-grade solution

```python
from typing import List

class Solution:
    def minSubArrayLen(self, target: int, nums: List[int]) -> int:
        left = 0
        current = 0
        best = float('inf')

        for right, value in enumerate(nums):
            current += value
            while current >= target:
                best = min(best, right - left + 1)
                current -= nums[left]
                left += 1

        return 0 if best == float('inf') else best
```

## Dry run 1

Input: `target = 7`, `nums = [2, 3, 1, 2, 4, 3]`

| Stage / `right` | `left` | `current` after shrinking | `best` | Action |
|---|---:|---:|---:|---|
| Initialize | 0 | 0 | `inf` | No values are in the window |
| 0 | 0 | 2 | `inf` | Add 2; sum is below target |
| 1 | 0 | 5 | `inf` | Add 3; sum is below target |
| 2 | 0 | 6 | `inf` | Add 1; sum is below target |
| 3 | 1 | 6 | 4 | Add 2 to reach 8; record length 4, remove 2 |
| 4 | 3 | 6 | 3 | Add 4 to reach 10; record length 4, remove 3 then 1 |
| 5 | 5 | 3 | 2 | Add 3 to reach 9; record length 3, remove 2 then 4 |

Result: `2`

## Dry run 2

Input: `target = 4`, `nums = [1, 4, 4]`

| `right` | `left` after shrinking | `current` | `best` |
|---:|---:|---:|---:|
| - | 0 | 0 | `inf` |
| 0 | 0 | 1 | `inf` |
| 1 | 2 | 0 | 1 |
| 2 | 3 | 0 | 1 |

Result: `1`

## Dry run 3

Input: `target = 11`, `nums = [1, 1, 1, 1]`

| Stage | `left` | `current` | `best` | Action |
|---|---:|---:|---:|---|
| Initialize | 0 | 0 | `inf` | Start with no valid candidate |
| Scan all values | 0 | 4 | `inf` | The sum never reaches 11 |
| Return | 0 | 4 | `inf` | Convert the unchanged sentinel to 0 |

Result: `0`

## Time and space complexity

- **Time:** `O(n)`; both pointers advance at most `n` times.
- **Space:** `O(1)` extra space.

## Intuition

Because all numbers are positive, extending the right edge only increases the sum, and removing values from the left only decreases it. Once the sum reaches the target, record the length and keep shrinking to find the shortest valid window ending at that right index.

## Fully commented solution

```python
from typing import List

class Solution:
    def minSubArrayLen(self, target: int, nums: List[int]) -> int:
        # Maintain the sum and left boundary of the current contiguous window.
        left = 0
        current = 0
        # Infinity marks that no qualifying window has been found yet.
        best = float('inf')

        for right, value in enumerate(nums):
            current += value
            # Every valid window can be shortened from the left while its sum stays sufficient.
            while current >= target:
                best = min(best, right - left + 1)
                current -= nums[left]
                left += 1

        return 0 if best == float('inf') else best
```

# [713. Subarray Product Less Than K](https://leetcode.com/problems/subarray-product-less-than-k/)

**Difficulty:** Medium  |  **Pattern:** Variable sliding window / bounded product

## Problem statement

Given an array of positive integers and an integer `k`, return the number of contiguous non-empty subarrays whose product is strictly less than `k`.

## Examples

1. `nums = [10, 5, 2, 6]`, `k = 100` → `8`.
2. `nums = [1, 2, 3]`, `k = 0` → `0`.
3. `nums = [1, 2, 1]`, `k = 3` → `6`.

## Python 3 signature

```python
class Solution:
    def numSubarrayProductLessThanK(self, nums: List[int], k: int) -> int:
```

## Interview-grade solution

```python
from typing import List

class Solution:
    def numSubarrayProductLessThanK(self, nums: List[int], k: int) -> int:
        if k <= 1:
            return 0

        left = 0
        product = 1
        answer = 0

        for right, value in enumerate(nums):
            product *= value
            while product >= k:
                product //= nums[left]
                left += 1
            answer += right - left + 1

        return answer
```

## Dry run 1

Input: `nums = [10, 5, 2, 6]`, `k = 100`

| `right` | `left` after shrinking | `product` | New subarrays counted | `answer` |
|---:|---:|---:|---:|---:|
| - | 0 | 1 | 0 | 0 |
| 0 | 0 | 10 | 1 | 1 |
| 1 | 0 | 50 | 2 | 3 |
| 2 | 1 | 10 | 2 | 5 |
| 3 | 1 | 60 | 3 | 8 |

Result: `8`

## Dry run 2

Input: `nums = [1, 2, 3]`, `k = 0`

| Stage | `left` | `product` | `answer` | Action |
|---|---:|---:|---:|---|
| Initialize | 0 | 1 | 0 | `k <= 1`, return immediately |

Result: `0`

## Dry run 3

Input: `nums = [1, 2, 1]`, `k = 3`

| `right` | `left` | `product` | New subarrays counted | `answer` |
|---:|---:|---:|---:|---:|
| - | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 1 | 1 |
| 1 | 0 | 2 | 2 | 3 |
| 2 | 0 | 2 | 3 | 6 |

Result: `6`

## Time and space complexity

- **Time:** `O(n)`; each element enters and leaves the window at most once.
- **Space:** `O(1)` extra space.

## Intuition

Keep the product of a window with product below `k`. If multiplying by the new right value breaks the limit, remove left values until the product is valid. Every suffix of the valid window ending at `right` is also valid, contributing `right - left + 1` subarrays.

## Fully commented solution

```python
from typing import List

class Solution:
    def numSubarrayProductLessThanK(self, nums: List[int], k: int) -> int:
        # Positive products cannot fall below 1, so no non-empty window works here.
        if k <= 1:
            return 0

        left = 0
        product = 1
        answer = 0

        for right, value in enumerate(nums):
            product *= value
            while product >= k:
                # The outgoing positive value is an exact factor of the maintained product.
                product //= nums[left]
                left += 1
            # Every non-empty suffix of this valid window is also below k.
            answer += right - left + 1

        return answer
```

# [438. Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/)

**Difficulty:** Medium  |  **Pattern:** Fixed-size sliding window / frequency match

## Problem statement

Given strings `s` and `p`, return all starting indices in `s` where a substring is an anagram of `p`. The result may be returned in any order.

## Examples

1. `s = "cbaebabacd"`, `p = "abc"` → `[0, 6]`.
2. `s = "abab"`, `p = "ab"` → `[0, 1, 2]`.
3. `s = "a"`, `p = "aa"` → `[]`.

## Python 3 signature

```python
class Solution:
    def findAnagrams(self, s: str, p: str) -> List[int]:
```

## Interview-grade solution

```python
from collections import Counter
from typing import List

class Solution:
    def findAnagrams(self, s: str, p: str) -> List[int]:
        need = Counter(p)
        window = Counter()
        left = 0
        result = []

        for right, ch in enumerate(s):
            window[ch] += 1

            while right - left + 1 > len(p):
                left_ch = s[left]
                window[left_ch] -= 1
                if window[left_ch] == 0:
                    del window[left_ch]
                left += 1

            if window == need:
                result.append(left)

        return result
```

## Dry run 1

Input: `s = "abab"`, `p = "ab"`

| `right` | Added char | `window` after size adjustment | Match? | `result` |
|---:|---|---|---|---|
| - | - | `{}` | - | `[]` |
| 0 | `a` | `{'a': 1}` | No | `[]` |
| 1 | `b` | `{'a': 1, 'b': 1}` | Yes at 0 | `[0]` |
| 2 | `a` | `{'a': 1, 'b': 1}` | Yes at 1 | `[0, 1]` |
| 3 | `b` | `{'a': 1, 'b': 1}` | Yes at 2 | `[0, 1, 2]` |

Result: `[0, 1, 2]`

## Dry run 2

Input: `s = "a"`, `p = "a"`

| `right` | `window` | Match? | `result` |
|---:|---|---|---|
| - | `{}` | - | `[]` |
| 0 | `{'a': 1}` | Yes at 0 | `[0]` |

Result: `[0]`

## Dry run 3

Input: `s = "a"`, `p = "aa"`

| `right` | Window length | `window` | Match? |
|---:|---:|---|---|
| - | 0 | `{}` | - |
| 0 | 1 | `{'a': 1}` | No; it is shorter than `p` |

Result: `[]`

## Time and space complexity

- **Time:** `O(n · Σ + m)` generally, where `Σ` is the character alphabet size; this is `O(n + m)` for the problem's fixed lowercase English alphabet.
- **Space:** `O(Σ)` for the two frequency maps, where `Σ` is the character alphabet represented.

## Intuition

An anagram has exactly the same character counts as `p`. Keep a window no longer than `len(p)` and compare its frequency map with `Counter(p)`; once the window reaches the required size, equality identifies an anagram start.

## Fully commented solution

```python
from collections import Counter
from typing import List

class Solution:
    def findAnagrams(self, s: str, p: str) -> List[int]:
        # The target counts define exactly which character multiset each window must match.
        need = Counter(p)
        window = Counter()
        left = 0
        result = []

        for right, ch in enumerate(s):
            window[ch] += 1

            # Keep the active window at most the pattern's length.
            while right - left + 1 > len(p):
                left_ch = s[left]
                window[left_ch] -= 1
                if window[left_ch] == 0:
                    del window[left_ch]
                left += 1

            if window == need:
                result.append(left)

        return result
```

# [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)

**Difficulty:** Medium  |  **Pattern:** Variable sliding window / last-seen index

## Problem statement

Given a string, return the length of its longest contiguous substring containing no repeated characters.

## Examples

1. `s = "abcabcbb"` → `3`.
2. `s = "bbbbb"` → `1`.
3. `s = "pwwkew"` → `3`.

## Python 3 signature

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
```

## Interview-grade solution

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        left = 0
        seen = {}
        best = 0

        for right, ch in enumerate(s):
            if ch in seen and seen[ch] >= left:
                left = seen[ch] + 1
            seen[ch] = right
            best = max(best, right - left + 1)

        return best
```

## Dry run 1

Input: `s = "abba"`

| `right` | `ch` | `left` after update | `seen` after update | `best` |
|---:|---|---:|---|---:|
| - | - | 0 | `{}` | 0 |
| 0 | `a` | 0 | `{'a': 0}` | 1 |
| 1 | `b` | 0 | `{'a': 0, 'b': 1}` | 2 |
| 2 | `b` | 2 | `{'a': 0, 'b': 2}` | 2 |
| 3 | `a` | 2 | `{'a': 3, 'b': 2}` | 2 |

Result: `2`

## Dry run 2

Input: `s = ""`

| Stage | `left` | `seen` | `best` |
|---|---:|---|---:|
| Initialize | 0 | `{}` | 0 |
| Return | 0 | `{}` | 0 |

Result: `0`

## Dry run 3

Input: `s = "bbbbb"`

| `right` | `left` | `seen['b']` after update | `best` |
|---:|---:|---:|---:|
| - | 0 | - | 0 |
| 0 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 |
| 2 | 2 | 2 | 1 |
| 3 | 3 | 3 | 1 |
| 4 | 4 | 4 | 1 |

Result: `1`

## Time and space complexity

- **Time:** `O(n)`; each character is processed once.
- **Space:** `O(Σ)` for the last-seen index map.

## Intuition

Store each character's most recent index. When a repeated character lies inside the current window, move `left` just past its previous index; the boundary never moves backward, so the window remains duplicate-free.

## Fully commented solution

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        # left marks the start of the current substring with unique characters.
        left = 0
        # Retain last positions so repeats can advance the boundary in one step.
        seen = {}
        best = 0

        for right, ch in enumerate(s):
            if ch in seen and seen[ch] >= left:
                # Ignore older occurrences that have already fallen outside the window.
                left = seen[ch] + 1
            seen[ch] = right
            best = max(best, right - left + 1)

        return best
```

# [395. Longest Substring with At Least K Repeating Characters](https://leetcode.com/problems/longest-substring-with-at-least-k-repeating-characters/)

**Difficulty:** Hard  |  **Pattern:** Divide and conquer / invalid-character splitting

## Problem statement

Given a string and integer `k`, return the length of the longest substring in which every distinct character appears at least `k` times. Return `0` if no non-empty substring qualifies.

## Examples

1. `s = "aaabb"`, `k = 3` → `3`.
2. `s = "ababbc"`, `k = 2` → `5`.
3. `s = "abc"`, `k = 2` → `0`.

## Python 3 signature

```python
class Solution:
    def longestSubstring(self, s: str, k: int) -> int:
```

## Interview-grade solution

```python
from collections import Counter

class Solution:
    def longestSubstring(self, s: str, k: int) -> int:
        if len(s) < k:
            return 0

        counts = Counter(s)
        for i, ch in enumerate(s):
            if counts[ch] < k:
                return max(self.longestSubstring(s[:i], k), self.longestSubstring(s[i + 1:], k))

        return len(s)
```

## Dry run 1

Input: `s = "aaabb"`, `k = 3`

| Call substring | Counts | Decision / result |
|---|---|---|
| `"aaabb"` | `{'a': 3, 'b': 2}` | `b` is below `k`; split into `"aaa"` and `"b"` |
| `"aaa"` | `{'a': 3}` | Every character meets `k`; return 3 |
| `"b"` | - | Length is less than `k`; return 0 |

Result: `3`

## Dry run 2

Input: `s = "ababbc"`, `k = 2`

| Call substring | Counts | Decision / result |
|---|---|---|
| `"ababbc"` | `{'a': 2, 'b': 3, 'c': 1}` | Split at `c`, which cannot be part of a valid substring |
| `"ababb"` | `{'a': 2, 'b': 3}` | Every character meets `k`; return 5 |
| `""` | - | Return 0 |

Result: `5`

## Dry run 3

Input: `s = "abc"`, `k = 2`

| Call substring | Decision |
|---|---|
| `"abc"` | Each character occurs once; split at `a` |
| `"bc"` | Length is at least `k`, but both characters occur once; split again |
| `"c"` and empty ranges | Each is shorter than `k`; return 0 |

Result: `0`

## Time and space complexity

- **Time:** `O(n^2)` worst case from repeated scans of nearly full substrings across recursive splits.
- **Space:** `O(n^2)` worst case from retained substring copies and recursive calls.

## Intuition

If a character occurs fewer than `k` times in a candidate string, no valid answer can include that character. Split at such a character and solve the independent regions on either side. If every character in a region meets the threshold, the entire region is valid.

## Fully commented solution

```python
from collections import Counter

class Solution:
    def longestSubstring(self, s: str, k: int) -> int:
        # A shorter region cannot contain any character k times.
        if len(s) < k:
            return 0

        counts = Counter(s)
        for i, ch in enumerate(s):
            if counts[ch] < k:
                # This infrequent character separates independent candidate regions.
                return max(self.longestSubstring(s[:i], k), self.longestSubstring(s[i + 1:], k))

        # No character invalidates the region, so the whole substring qualifies.
        return len(s)
```

# [1004. Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/)

**Difficulty:** Medium  |  **Pattern:** Sliding window / at-most-k replacements

## Problem statement

Given a binary array and an integer `k`, find the longest contiguous subarray that can contain only ones after changing at most `k` zeros to ones. Return its length.

## Examples

1. `nums = [1, 1, 1, 0, 0, 0, 1, 1, 1, 1, 0]`, `k = 2` → `6`.
2. `nums = [0, 0, 1, 1, 1, 0, 0]`, `k = 0` → `3`.
3. `nums = [0, 0, 0]`, `k = 2` → `2`.

## Python 3 signature

```python
class Solution:
    def longestOnes(self, nums: List[int], k: int) -> int:
```

## Interview-grade solution

```python
from typing import List

class Solution:
    def longestOnes(self, nums: List[int], k: int) -> int:
        left = 0
        zeros = 0
        best = 0

        for right, value in enumerate(nums):
            if value == 0:
                zeros += 1

            while zeros > k:
                if nums[left] == 0:
                    zeros -= 1
                left += 1

            best = max(best, right - left + 1)

        return best
```

## Dry run 1

Input: `nums = [1, 1, 1, 0, 0, 0, 1, 1, 1, 1, 0]`, `k = 2`

| Stage / `right` | `left` | `zeros` | `best` | Action |
|---|---:|---:|---:|---|
| Initialize | 0 | 0 | 0 | Start with an empty valid window |
| 0 | 0 | 0 | 1 | Add `1`; window length is 1 |
| 1 | 0 | 0 | 2 | Add `1`; window length is 2 |
| 2 | 0 | 0 | 3 | Add `1`; window length is 3 |
| 3 | 0 | 1 | 4 | Add the first zero; still within the budget |
| 4 | 0 | 2 | 5 | Add the second zero; still valid |
| 5 | 4 | 2 | 5 | Third zero exceeds `k`; shrink past the first zero |
| 6 | 4 | 2 | 5 | Add `1`; window length is 3 |
| 7 | 4 | 2 | 5 | Add `1`; window length is 4 |
| 8 | 4 | 2 | 5 | Add `1`; window length is 5 |
| 9 | 4 | 2 | 6 | Add `1`; best length becomes 6 |
| 10 | 5 | 2 | 6 | Third zero enters; shrink past one zero and retain a length-6 window |

Result: `6`

## Dry run 2

Input: `nums = [1, 0, 1]`, `k = 0`

| `right` | `left` after shrinking | `zeros` | `best` |
|---:|---:|---:|---:|
| - | 0 | 0 | 0 |
| 0 | 0 | 0 | 1 |
| 1 | 2 | 0 | 1 |
| 2 | 2 | 0 | 1 |

Result: `1`

## Dry run 3

Input: `nums = [0, 0, 0]`, `k = 2`

| `right` | `left` | `zeros` | `best` | Action |
|---:|---:|---:|---:|---|
| - | 0 | 0 | 0 | Initialize |
| 0 | 0 | 1 | 1 | First zero fits |
| 1 | 0 | 2 | 2 | Second zero fits |
| 2 | 1 | 2 | 2 | Third zero enters; remove the leftmost zero |

Result: `2`

## Time and space complexity

- **Time:** `O(n)`; each index enters and leaves the window at most once.
- **Space:** `O(1)` extra space.

## Intuition

Track the number of zeros in the current window. It is valid while that count is at most `k`; when a new zero makes it invalid, advance `left` until the window is valid again, then update the longest length.

## Fully commented solution

```python
from typing import List

class Solution:
    def longestOnes(self, nums: List[int], k: int) -> int:
        # Keep a window that uses no more than k zero-to-one flips.
        left = 0
        zeros = 0
        best = 0

        for right, value in enumerate(nums):
            if value == 0:
                zeros += 1

            # Drop elements from the left until the flip budget is valid again.
            while zeros > k:
                if nums[left] == 0:
                    zeros -= 1
                left += 1

            # The current valid window is a candidate for the longest run.
            best = max(best, right - left + 1)

        return best
```

# [42. Trapping Rain Water](https://leetcode.com/problems/trapping-rain-water/)

**Difficulty:** Hard  |  **Pattern:** Opposing pointers / running boundary maxima

## Problem statement

Given non-negative bar heights, compute how much water can be trapped between them after raining. Each bar has width one.

## Examples

1. `height = [0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]` → `6`.
2. `height = [4, 2, 0, 3, 2, 5]` → `9`.
3. `height = []` → `0`.

## Python 3 signature

```python
class Solution:
    def trap(self, height: List[int]) -> int:
```

## Interview-grade solution

```python
from typing import List

class Solution:
    def trap(self, height: List[int]) -> int:
        left, right = 0, len(height) - 1
        left_max = 0
        right_max = 0
        water = 0

        while left < right:
            if height[left] <= height[right]:
                if height[left] >= left_max:
                    left_max = height[left]
                else:
                    water += left_max - height[left]
                left += 1
            else:
                if height[right] >= right_max:
                    right_max = height[right]
                else:
                    water += right_max - height[right]
                right -= 1

        return water
```

## Dry run 1

Input: `height = [4, 2, 0, 3, 2, 5]`

| Stage / pointers | `left_max` | `right_max` | Water added | `water` |
|---|---:|---:|---:|---:|
| Initialize `left=0, right=5` | 0 | 0 | 0 | 0 |
| `left=0`, height 4 <= height 5 | 4 | 0 | 0 | 0 |
| `left=1`, height 2 <= height 5 | 4 | 0 | 2 | 2 |
| `left=2`, height 0 <= height 5 | 4 | 0 | 4 | 6 |
| `left=3`, height 3 <= height 5 | 4 | 0 | 1 | 7 |
| `left=4`, height 2 <= height 5 | 4 | 0 | 2 | 9 |

Result: `9`

## Dry run 2

Input: `height = [4, 2, 3]`

| `left` | `right` | Heights | Updated maximum | Water added | `water` |
|---:|---:|---|---|---:|---:|
| - | - | - | Initialize both maxima to 0 | 0 | 0 |
| 0 | 2 | 4, 3 | `right_max = 3` | 0 | 0 |
| 0 | 1 | 4, 2 | `right_max` remains 3 | 1 | 1 |

Result: `1`

## Dry run 3

Input: `height = []`

| Stage | `left` | `right` | `water` | Action |
|---|---:|---:|---:|---|
| Initialize | 0 | -1 | 0 | The loop is skipped |

Result: `0`

## Time and space complexity

- **Time:** `O(n)`; each pointer moves inward at most once.
- **Space:** `O(1)` extra space.

## Intuition

The water level at a boundary is limited by the shorter of the highest walls on the two sides. The pointer at the shorter current boundary is safe to process: the opposite side already supplies a wall at least that tall, so its running maximum determines the trapped water there.

## Fully commented solution

```python
from typing import List

class Solution:
    def trap(self, height: List[int]) -> int:
        # Start with the two outer boundaries and the highest walls seen from each side.
        left, right = 0, len(height) - 1
        left_max = 0
        right_max = 0
        water = 0

        while left < right:
            # The shorter current boundary is fully constrained by its own-side maximum.
            if height[left] <= height[right]:
                if height[left] >= left_max:
                    left_max = height[left]
                else:
                    water += left_max - height[left]
                left += 1
            else:
                if height[right] >= right_max:
                    right_max = height[right]
                else:
                    water += right_max - height[right]
                right -= 1

        return water
```

# [763. Partition Labels](https://leetcode.com/problems/partition-labels/)

**Difficulty:** Medium  |  **Pattern:** Greedy boundary expansion

## Problem statement

Split a string into as many contiguous parts as possible so each letter appears in at most one part. Return the lengths of those parts in order.

## Examples

1. `s = "ababcbacadefegdehijhklij"` → `[9, 7, 8]`.
2. `s = "abc"` → `[1, 1, 1]`.
3. `s = "a"` → `[1]`.

## Python 3 signature

```python
class Solution:
    def partitionLabels(self, s: str) -> List[int]:
```

## Interview-grade solution

```python
from typing import List

class Solution:
    def partitionLabels(self, s: str) -> List[int]:
        last = {ch: i for i, ch in enumerate(s)}
        result = []
        start = 0
        end = 0

        for i, ch in enumerate(s):
            end = max(end, last[ch])
            if i == end:
                result.append(end - start + 1)
                start = i + 1

        return result
```

## Dry run 1

Input: `s = "abac"`

| `i` | `ch` | `last[ch]` | `end` after update | Partition closed? | `result` |
|---:|---|---:|---:|---|---|
| - | - | - | 0 | Initialize `start = 0` | `[]` |
| 0 | `a` | 2 | 2 | No | `[]` |
| 1 | `b` | 1 | 2 | No | `[]` |
| 2 | `a` | 2 | 2 | Yes, length 3 | `[3]` |
| 3 | `c` | 3 | 3 | Yes, length 1 | `[3, 1]` |

Result: `[3, 1]`

## Dry run 2

Input: `s = "abc"`

| `i` | `ch` | `end` | Partition closed? | `result` |
|---:|---|---:|---|---|
| - | - | 0 | Initialize | `[]` |
| 0 | `a` | 0 | Yes | `[1]` |
| 1 | `b` | 1 | Yes | `[1, 1]` |
| 2 | `c` | 2 | Yes | `[1, 1, 1]` |

Result: `[1, 1, 1]`

## Dry run 3

Input: `s = ""`

| Stage | `last` | `result` | Action |
|---|---|---|---|
| Initialize | `{}` | `[]` | No characters to partition |

Result: `[]`

## Time and space complexity

- **Time:** `O(n)`; build last positions and scan the string once.
- **Space:** `O(n)` for the last-occurrence map and result.

## Intuition

When a partition starts, its right boundary must include the last occurrence of every character already inside it. Expand `end` as characters are encountered; once the scan reaches that boundary, the partition is complete and no character in it appears later.

## Fully commented solution

```python
from typing import List

class Solution:
    def partitionLabels(self, s: str) -> List[int]:
        # Each partition must reach the final occurrence of every character it contains.
        last = {ch: i for i, ch in enumerate(s)}
        result = []
        start = 0
        end = 0

        for i, ch in enumerate(s):
            # Extend the required boundary if this character appears farther ahead.
            end = max(end, last[ch])
            if i == end:
                # This is the earliest point where the current partition is self-contained.
                result.append(end - start + 1)
                start = i + 1

        return result
```

# [1329. Sort the Matrix Diagonally](https://leetcode.com/problems/sort-the-matrix-diagonally/)

**Difficulty:** Medium  |  **Pattern:** Diagonal grouping / sort and restore

## Problem statement

Sort each matrix diagonal in ascending order, from its top-left end toward its bottom-right end. Return the matrix after modifying its diagonal values.

## Examples

1. `mat = [[3, 3, 1], [2, 2, 1], [1, 1, 1]]` → `[[1, 1, 1], [1, 2, 3], [1, 2, 3]]`.
2. `mat = [[7]]` → `[[7]]`.
3. `mat = [[4, 1, 7], [3, 2, 5]]` → `[[2, 1, 7], [3, 4, 5]]`.

## Python 3 signature

```python
class Solution:
    def diagonalSort(self, mat: List[List[int]]) -> List[List[int]]:
```

## Interview-grade solution

```python
from collections import defaultdict
from typing import List

class Solution:
    def diagonalSort(self, mat: List[List[int]]) -> List[List[int]]:
        groups = defaultdict(list)

        for i in range(len(mat)):
            for j in range(len(mat[0])):
                groups[i - j].append(mat[i][j])

        for key in groups:
            groups[key].sort()

        for i in range(len(mat)):
            for j in range(len(mat[0])):
                mat[i][j] = groups[i - j].pop(0)

        return mat
```

## Dry run 1

Input: `mat = [[3, 3, 1], [2, 2, 1], [1, 1, 1]]`

| Stage | Diagonal groups keyed by `i - j` | Matrix |
|---|---|---|
| Initialize | `{}` | `[[3, 3, 1], [2, 2, 1], [1, 1, 1]]` |
| Collect | `0: [3, 2, 1]`, `-1: [3, 1]`, `-2: [1]`, `1: [2, 1]`, `2: [1]` | Unchanged |
| Sort groups | `0: [1, 2, 3]`, `-1: [1, 3]`, `-2: [1]`, `1: [1, 2]`, `2: [1]` | Unchanged |
| Restore | Each cell takes the first remaining value from its diagonal group | `[[1, 1, 1], [1, 2, 3], [1, 2, 3]]` |

Result: `[[1, 1, 1], [1, 2, 3], [1, 2, 3]]`

## Dry run 2

Input: `mat = [[7]]`

| Stage | Group `0` | Matrix |
|---|---|---|
| Initialize | `[]` | `[[7]]` |
| Collect and sort | `[7]` | `[[7]]` |
| Restore | `[]` | `[[7]]` |

Result: `[[7]]`

## Dry run 3

Input: `mat = [[4, 1, 7], [3, 2, 5]]`

| Stage | Diagonal groups keyed by `i - j` | Matrix |
|---|---|---|
| Initialize | `{}` | `[[4, 1, 7], [3, 2, 5]]` |
| Collect | `0: [4, 2]`, `-1: [1, 5]`, `-2: [7]`, `1: [3]` | Unchanged |
| Sort groups | `0: [2, 4]`, `-1: [1, 5]`, `-2: [7]`, `1: [3]` | Unchanged |
| Restore | Pop each sorted diagonal value into its original diagonal positions | `[[2, 1, 7], [3, 4, 5]]` |

Result: `[[2, 1, 7], [3, 4, 5]]`

## Time and space complexity

- **Time:** `O(mn log d + mn d)` with this parent implementation, where `d = min(m, n)`. Sorting costs at most `O(mn log d)`; repeated `pop(0)` shifts up to `d` values per diagonal.
- **Space:** `O(mn)` to store all matrix values in the diagonal groups.

## Intuition

Cells on the same top-left-to-bottom-right diagonal have the same `i - j` value. Group those values by that key, sort each group, then traverse the matrix in the same order and place each group's next smallest value back.

## Fully commented solution

```python
from collections import defaultdict
from typing import List

class Solution:
    def diagonalSort(self, mat: List[List[int]]) -> List[List[int]]:
        # The row-column difference uniquely identifies a top-left-to-bottom-right diagonal.
        groups = defaultdict(list)

        for i in range(len(mat)):
            for j in range(len(mat[0])):
                groups[i - j].append(mat[i][j])

        # Sorting prepares each diagonal's values for a top-left-to-bottom-right refill.
        for key in groups:
            groups[key].sort()

        for i in range(len(mat)):
            for j in range(len(mat[0])):
                # Each diagonal is visited in sorted order, so its next smallest value belongs here.
                mat[i][j] = groups[i - j].pop(0)

        return mat
```

# [986. Interval List Intersections](https://leetcode.com/problems/interval-list-intersections/)

**Difficulty:** Medium  |  **Pattern:** Two-pointer sweep / interval overlap

## Problem statement

Given two lists of closed intervals, each sorted by start and non-overlapping within its own list, return all intersections in sorted order. A shared endpoint counts as an intersection.

## Examples

1. `firstList = [[0, 2], [5, 10]]`, `secondList = [[1, 5], [8, 12]]` → `[[1, 2], [5, 5], [8, 10]]`.
2. `firstList = [[1, 2]]`, `secondList = [[4, 5]]` → `[]`.
3. `firstList = []`, `secondList = [[1, 3]]` → `[]`.

## Python 3 signature

```python
class Solution:
    def intervalIntersection(self, firstList: List[List[int]], secondList: List[List[int]]) -> List[List[int]]:
```

## Interview-grade solution

```python
from typing import List

class Solution:
    def intervalIntersection(self, firstList: List[List[int]], secondList: List[List[int]]) -> List[List[int]]:
        i = j = 0
        result = []

        while i < len(firstList) and j < len(secondList):
            lo = max(firstList[i][0], secondList[j][0])
            hi = min(firstList[i][1], secondList[j][1])

            if lo <= hi:
                result.append([lo, hi])

            if firstList[i][1] < secondList[j][1]:
                i += 1
            else:
                j += 1

        return result
```

## Dry run 1

Input: `firstList = [[0, 2], [5, 10]]`, `secondList = [[1, 5], [8, 12]]`

| `i` | `j` | Interval pair | `lo` | `hi` | `result` | Pointer move |
|---:|---:|---|---:|---:|---|---|
| - | - | - | - | - | `[]` | Initialize |
| 0 | 0 | `[0, 2]`, `[1, 5]` | 1 | 2 | `[[1, 2]]` | First ends earlier; `i += 1` |
| 1 | 0 | `[5, 10]`, `[1, 5]` | 5 | 5 | `[[1, 2], [5, 5]]` | Second ends earlier; `j += 1` |
| 1 | 1 | `[5, 10]`, `[8, 12]` | 8 | 10 | `[[1, 2], [5, 5], [8, 10]]` | First ends earlier; `i += 1` |

Result: `[[1, 2], [5, 5], [8, 10]]`

## Dry run 2

Input: `firstList = [[1, 2]]`, `secondList = [[4, 5]]`

| `i` | `j` | `lo` | `hi` | Action |
|---:|---:|---:|---:|---|
| 0 | 0 | 4 | 2 | No overlap; advance the interval ending at 2 |

Result: `[]`

## Dry run 3

Input: `firstList = []`, `secondList = [[1, 3]]`

| Stage | `i` | `j` | Action |
|---|---:|---:|---|
| Initialize | 0 | 0 | The loop is skipped because the first list is empty |

Result: `[]`

## Time and space complexity

- **Time:** `O(m + n)`; each pointer advances through its interval list at most once.
- **Space:** `O(1)` auxiliary space, excluding the `O(m + n)` output in the worst case.

## Intuition

The intersection of two closed intervals is `[max(starts), min(ends)]` when the lower bound is no greater than the upper bound. After checking a pair, advance the interval that ends first because it cannot intersect any later interval in the other sorted list.

## Fully commented solution

```python
from typing import List

class Solution:
    def intervalIntersection(self, firstList: List[List[int]], secondList: List[List[int]]) -> List[List[int]]:
        # i and j identify the earliest intervals not yet fully processed.
        i = j = 0
        result = []

        while i < len(firstList) and j < len(secondList):
            # The overlap begins at the later start and ends at the earlier finish.
            lo = max(firstList[i][0], secondList[j][0])
            hi = min(firstList[i][1], secondList[j][1])

            if lo <= hi:
                result.append([lo, hi])

            # The interval ending first cannot overlap any later interval in the other list.
            if firstList[i][1] < secondList[j][1]:
                i += 1
            else:
                j += 1

        return result
```

# [228. Summary Ranges](https://leetcode.com/problems/summary-ranges/)

**Difficulty:** Easy  |  **Pattern:** Consecutive-run scan

## Problem statement

Given a sorted array of unique integers, summarize each maximal consecutive run as either one number or a `"start->end"` string. Return the summaries in order.

## Examples

1. `nums = [0, 1, 2, 4, 5, 7]` → `["0->2", "4->5", "7"]`.
2. `nums = []` → `[]`.
3. `nums = [1]` → `["1"]`.

## Python 3 signature

```python
class Solution:
    def summaryRanges(self, nums: List[int]) -> List[str]:
```

## Interview-grade solution

```python
from typing import List

class Solution:
    def summaryRanges(self, nums: List[int]) -> List[str]:
        if not nums:
            return []

        result = []
        start = prev = nums[0]

        for value in nums[1:]:
            if value == prev + 1:
                prev = value
            else:
                if start == prev:
                    result.append(str(start))
                else:
                    result.append(f"{start}->{prev}")
                start = prev = value

        if start == prev:
            result.append(str(start))
        else:
            result.append(f"{start}->{prev}")

        return result
```

## Dry run 1

Input: `nums = [0, 1, 2, 4, 5, 7]`

| `value` | `start` | `prev` after update | `result` | Action |
|---:|---:|---:|---|---|
| - | 0 | 0 | `[]` | Initialize the first run |
| 1 | 0 | 1 | `[]` | Consecutive; extend the run |
| 2 | 0 | 2 | `[]` | Consecutive; extend the run |
| 4 | 4 | 4 | `["0->2"]` | Gap; emit prior run and start a new one |
| 5 | 4 | 5 | `["0->2"]` | Consecutive; extend the run |
| 7 | 7 | 7 | `["0->2", "4->5"]` | Gap; emit prior run and start a new one |
| Finish | 7 | 7 | `["0->2", "4->5", "7"]` | Emit the final run |

Result: `["0->2", "4->5", "7"]`

## Dry run 2

Input: `nums = []`

| Stage | `result` | Action |
|---|---|---|
| Initialize | `[]` | Empty input returns immediately |

Result: `[]`

## Dry run 3

Input: `nums = [1]`

| Stage | `start` | `prev` | `result` |
|---|---:|---:|---|
| Initialize | 1 | 1 | `[]` |
| Finish | 1 | 1 | `["1"]` |

Result: `["1"]`

## Time and space complexity

- **Time:** `O(n)`; inspect each number once.
- **Space:** `O(n)` for the output and the `nums[1:]` slice used by the parent implementation.

## Intuition

Track the first and most recent values of the current consecutive run. Extend it when the next value is exactly one larger; otherwise emit the completed run and begin a new one. Flush the last run after the scan.

## Fully commented solution

```python
from typing import List

class Solution:
    def summaryRanges(self, nums: List[int]) -> List[str]:
        if not nums:
            return []

        # Keep the bounds of the consecutive run currently being assembled.
        result = []
        start = prev = nums[0]

        for value in nums[1:]:
            if value == prev + 1:
                prev = value
            else:
                # Emit a singleton without an arrow; longer runs show both endpoints.
                if start == prev:
                    result.append(str(start))
                else:
                    result.append(f"{start}->{prev}")
                start = prev = value

        # The loop only emits runs when a gap occurs, so flush the final one here.
        if start == prev:
            result.append(str(start))
        else:
            result.append(f"{start}->{prev}")

        return result
```

# [53. Maximum Subarray](https://leetcode.com/problems/maximum-subarray/)

**Difficulty:** Easy  |  **Pattern:** Kadane's algorithm / best ending here

## Problem statement

Given a non-empty integer array, find the contiguous subarray with the largest sum and return that sum. The subarray must contain at least one element.

## Examples

1. `nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]` → `6`.
2. `nums = [-3, -2, -5]` → `-2`.
3. `nums = [5]` → `5`.

## Python 3 signature

```python
class Solution:
    def maxSubArray(self, nums: List[int]) -> int:
```

## Interview-grade solution

```python
from typing import List

class Solution:
    def maxSubArray(self, nums: List[int]) -> int:
        best = nums[0]
        current = nums[0]

        for value in nums[1:]:
            current = max(value, current + value)
            best = max(best, current)

        return best
```

## Dry run 1

Input: `nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]`

| `value` | `current` after update | `best` | Choice |
|---:|---:|---:|---|
| -2 | -2 | -2 | Initialize from the first value |
| 1 | 1 | 1 | Start fresh rather than extend -2 |
| -3 | -2 | 1 | Extend the subarray ending at 1 |
| 4 | 4 | 4 | Start fresh rather than extend -2 |
| -1 | 3 | 4 | Extend the current subarray |
| 2 | 5 | 5 | Extend the current subarray |
| 1 | 6 | 6 | Extend; this is the best sum so far |
| -5 | 1 | 6 | Extend but reduce the ending sum |
| 4 | 5 | 6 | Start fresh or extend; best remains 6 |

Result: `6`

## Dry run 2

Input: `nums = [-3, -2, -5]`

| `value` | `current` | `best` | Choice |
|---:|---:|---:|---|
| -3 | -3 | -3 | Initialize |
| -2 | -2 | -2 | Start a new subarray |
| -5 | -5 | -2 | Start a new subarray; keep prior best |

Result: `-2`

## Dry run 3

Input: `nums = [5]`

| Stage | `current` | `best` |
|---|---:|---:|
| Initialize | 5 | 5 |
| Scan remainder | 5 | 5 |

Result: `5`

## Time and space complexity

- **Time:** `O(n)`; process each value once.
- **Space:** `O(n)` for the `nums[1:]` slice in this parent implementation.

## Intuition

At each index, the best subarray ending there either starts at that value or extends the best subarray ending at the previous index. Keep that local best in `current` and the largest value seen in `best`; initializing both from the first element handles all-negative input.

## Fully commented solution

```python
from typing import List

class Solution:
    def maxSubArray(self, nums: List[int]) -> int:
        # A non-empty subarray is required, so the first value is the initial candidate.
        best = nums[0]
        current = nums[0]

        for value in nums[1:]:
            # Discard a negative prefix when starting at this value is better.
            current = max(value, current + value)
            best = max(best, current)

        return best
```

# [152. Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/)

**Difficulty:** Medium  |  **Pattern:** Dynamic scan / maximum and minimum products

## Problem statement

Given a non-empty integer array, return the largest product obtainable from any contiguous, non-empty subarray.

## Examples

1. `nums = [2, 3, -2, 4]` → `6`.
2. `nums = [-2, 0, -1]` → `0`.
3. `nums = [-2, 3, -4]` → `24`.

## Python 3 signature

```python
class Solution:
    def maxProduct(self, nums: List[int]) -> int:
```

## Interview-grade solution

```python
from typing import List

class Solution:
    def maxProduct(self, nums: List[int]) -> int:
        best = nums[0]
        curr_max = nums[0]
        curr_min = nums[0]

        for value in nums[1:]:
            prev_max, prev_min = curr_max, curr_min
            curr_max = max(value, prev_max * value, prev_min * value)
            curr_min = min(value, prev_max * value, prev_min * value)
            best = max(best, curr_max)

        return best
```

## Dry run 1

Input: `nums = [2, 3, -2, 4]`

| `value` | Previous max/min | `curr_max` | `curr_min` | `best` |
|---:|---|---:|---:|---:|
| 2 | - | 2 | 2 | 2 |
| 3 | 2, 2 | 6 | 3 | 6 |
| -2 | 6, 3 | -2 | -12 | 6 |
| 4 | -2, -12 | 4 | -48 | 6 |

Result: `6`

## Dry run 2

Input: `nums = [-2, 0, -1]`

| `value` | `curr_max` | `curr_min` | `best` |
|---:|---:|---:|---:|
| -2 | -2 | -2 | -2 |
| 0 | 0 | 0 | 0 |
| -1 | 0 | -1 | 0 |

Result: `0`

## Dry run 3

Input: `nums = [-2, 3, -4]`

| `value` | `curr_max` | `curr_min` | `best` |
|---:|---:|---:|---:|
| -2 | -2 | -2 | -2 |
| 3 | 3 | -6 | 3 |
| -4 | 24 | -12 | 24 |

Result: `24`

## Time and space complexity

- **Time:** `O(n)`; update the ending products once per value.
- **Space:** `O(n)` for the `nums[1:]` slice in this parent implementation.

## Intuition

A negative number can turn a large negative product into the next maximum, so track both the largest and smallest products ending at the current index. Compute both from the previous pair before overwriting either state.

## Fully commented solution

```python
from typing import List

class Solution:
    def maxProduct(self, nums: List[int]) -> int:
        # The first value is required because the best subarray cannot be empty.
        best = nums[0]
        curr_max = nums[0]
        curr_min = nums[0]

        for value in nums[1:]:
            # Preserve both prior states because a negative value can swap their roles.
            prev_max, prev_min = curr_max, curr_min
            curr_max = max(value, prev_max * value, prev_min * value)
            curr_min = min(value, prev_max * value, prev_min * value)
            best = max(best, curr_max)

        return best
```

# [31. Next Permutation](https://leetcode.com/problems/next-permutation/)

**Difficulty:** Medium  |  **Pattern:** Lexicographic pivot / suffix reversal

## Problem statement

Rearrange the numbers in place into the next lexicographically greater permutation. If no greater permutation exists, rearrange them into the smallest ascending order. Do not return a value.

## Examples

1. `nums = [1, 2, 3]` → `[1, 3, 2]`.
2. `nums = [3, 2, 1]` → `[1, 2, 3]`.
3. `nums = [1, 1, 5]` → `[1, 5, 1]`.

## Python 3 signature

```python
class Solution:
    def nextPermutation(self, nums: List[int]) -> None:
```

## Interview-grade solution

```python
from typing import List

class Solution:
    def nextPermutation(self, nums: List[int]) -> None:
        n = len(nums)
        i = n - 2

        while i >= 0 and nums[i] >= nums[i + 1]:
            i -= 1

        if i >= 0:
            j = n - 1
            while nums[j] <= nums[i]:
                j -= 1
            nums[i], nums[j] = nums[j], nums[i]

        left, right = i + 1, n - 1
        while left < right:
            nums[left], nums[right] = nums[right], nums[left]
            left += 1
            right -= 1
```

## Dry run 1

Input: `nums = [1, 2, 3]`

| Stage | `i` | `j` | `left`, `right` | `nums` | Action |
|---|---:|---:|---|---|---|
| Initialize | 1 | - | - | `[1, 2, 3]` | Begin at the rightmost possible pivot |
| Find pivot | 1 | - | - | `[1, 2, 3]` | `2 < 3`, so pivot is index 1 |
| Find successor | 1 | 2 | - | `[1, 2, 3]` | 3 is the rightmost value greater than 2 |
| Swap | 1 | 2 | - | `[1, 3, 2]` | Exchange pivot and successor |
| Reverse suffix | 1 | 2 | 2, 2 | `[1, 3, 2]` | Suffix has one value; no further swap |

Result: `[1, 3, 2]`

## Dry run 2

Input: `nums = [3, 2, 1]`

| Stage | `i` | `left`, `right` | `nums` | Action |
|---|---:|---|---|---|
| Initialize | 1 | - | `[3, 2, 1]` | Scan for a rising adjacent pair from the right |
| Find pivot | -1 | - | `[3, 2, 1]` | Entire sequence is non-increasing |
| Reverse suffix | -1 | 0, 2 | `[1, 2, 3]` | Reverse the whole sequence to its minimum order |

Result: `[1, 2, 3]`

## Dry run 3

Input: `nums = [1, 1, 5]`

| Stage | `i` | `j` | `nums` | Action |
|---|---:|---:|---|---|
| Initialize | 1 | - | `[1, 1, 5]` | Start at index 1 |
| Find pivot | 1 | - | `[1, 1, 5]` | 1 is smaller than its successor 5 |
| Find successor | 1 | 2 | `[1, 1, 5]` | Choose 5 |
| Swap | 1 | 2 | `[1, 5, 1]` | Swap pivot and successor |
| Reverse suffix | 1 | - | `[1, 5, 1]` | One-item suffix is unchanged |

Result: `[1, 5, 1]`

## Time and space complexity

- **Time:** `O(n)`; scan and reverse portions of the array at most once.
- **Space:** `O(1)` extra space.

## Intuition

The rightmost ascending pair identifies the smallest suffix that can be changed. Increase its left value by swapping with the smallest greater value to its right, then reverse the suffix, which is in descending order, to make the remainder as small as possible.

## Fully commented solution

```python
from typing import List

class Solution:
    def nextPermutation(self, nums: List[int]) -> None:
        n = len(nums)
        # The pivot is the rightmost position that can be increased.
        i = n - 2

        # A non-increasing suffix is already the largest permutation of its values.
        while i >= 0 and nums[i] >= nums[i + 1]:
            i -= 1

        if i >= 0:
            # The rightmost value larger than the pivot is its smallest valid successor.
            j = n - 1
            while nums[j] <= nums[i]:
                j -= 1
            nums[i], nums[j] = nums[j], nums[i]

        # Reversing the suffix makes it the smallest order after the pivot.
        left, right = i + 1, n - 1
        while left < right:
            nums[left], nums[right] = nums[right], nums[left]
            left += 1
            right -= 1
```

# [5. Longest Palindromic Substring](https://leetcode.com/problems/longest-palindromic-substring/)

**Difficulty:** Medium  |  **Pattern:** Expand around center

## Problem statement

Given a string, return its longest palindromic substring. If multiple answers have the same maximum length, returning any one of them is acceptable.

## Examples

1. `s = "babad"` → `"bab"` ( `"aba"` is also valid).
2. `s = "cbbd"` → `"bb"`.
3. `s = ""` → `""`.

## Python 3 signature

```python
class Solution:
    def longestPalindrome(self, s: str) -> str:
```

## Interview-grade solution

```python
class Solution:
    def longestPalindrome(self, s: str) -> str:
        best_start = 0
        best_length = 1 if s else 0

        def expand(left, right):
            while left >= 0 and right < len(s) and s[left] == s[right]:
                left -= 1
                right += 1
            return left + 1, right - left - 1

        for center in range(len(s)):
            odd_start, odd_length = expand(center, center)
            even_start, even_length = expand(center, center + 1)

            if odd_length > best_length:
                best_start, best_length = odd_start, odd_length
            if even_length > best_length:
                best_start, best_length = even_start, even_length

        return s[best_start:best_start + best_length]
```

## Dry run 1

Input: `s = "babad"`

| `center` | Odd palindrome | Even palindrome | `best_start` | `best_length` |
|---:|---|---|---:|---:|
| - | - | - | 0 | 1 |
| 0 | `"b"` | `""` | 0 | 1 |
| 1 | `"bab"` | `""` | 0 | 3 |
| 2 | `"aba"` | `""` | 0 | 3 |
| 3 | `"a"` | `""` | 0 | 3 |
| 4 | `"d"` | `""` | 0 | 3 |

Result: `"bab"`

## Dry run 2

Input: `s = "cbbd"`

| `center` | Odd palindrome | Even palindrome | `best_start` | `best_length` |
|---:|---|---|---:|---:|
| - | - | - | 0 | 1 |
| 0 | `"c"` | `""` | 0 | 1 |
| 1 | `"b"` | `"bb"` | 1 | 2 |
| 2 | `"b"` | `""` | 1 | 2 |
| 3 | `"d"` | `""` | 1 | 2 |

Result: `"bb"`

## Dry run 3

Input: `s = ""`

| Stage | `best_start` | `best_length` | Action |
|---|---:|---:|---|
| Initialize | 0 | 0 | Empty input initializes an empty best substring |
| Scan | 0 | 0 | No centers exist |

Result: `""`

## Time and space complexity

- **Time:** `O(n^2)`; each of the `2n` possible centers can expand across the string.
- **Space:** `O(1)` extra space, excluding the returned substring.

## Intuition

Every palindrome is centered either on one character or on the gap between two characters. Expand outward from both center types and keep the longest bounds found.

## Fully commented solution

```python
class Solution:
    def longestPalindrome(self, s: str) -> str:
        # Preserve an empty result for empty input; otherwise a single character is a palindrome.
        best_start = 0
        best_length = 1 if s else 0

        def expand(left, right):
            # Continue while the current pair matches and stays within the string.
            while left >= 0 and right < len(s) and s[left] == s[right]:
                left -= 1
                right += 1
            # The loop stops one step beyond the palindrome on both sides.
            return left + 1, right - left - 1

        for center in range(len(s)):
            # Odd palindromes center on a character; even ones center on a gap.
            odd_start, odd_length = expand(center, center)
            even_start, even_length = expand(center, center + 1)

            if odd_length > best_length:
                best_start, best_length = odd_start, odd_length
            if even_length > best_length:
                best_start, best_length = even_start, even_length

        return s[best_start:best_start + best_length]
```

# [28. Find the Index of the First Occurrence in a String](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string/)

**Difficulty:** Easy  |  **Pattern:** Fixed-window substring scan

## Problem statement

Return the first index where `needle` occurs as a contiguous substring of `haystack`. Return `-1` if it does not occur; an empty `needle` returns `0`.

## Examples

1. `haystack = "sadbutsad"`, `needle = "sad"` → `0`.
2. `haystack = "leetcode"`, `needle = "leeto"` → `-1`.
3. `haystack = "a"`, `needle = ""` → `0`.

## Python 3 signature

```python
class Solution:
    def strStr(self, haystack: str, needle: str) -> int:
```

## Interview-grade solution

```python
class Solution:
    def strStr(self, haystack: str, needle: str) -> int:
        if not needle:
            return 0

        for start in range(len(haystack) - len(needle) + 1):
            if haystack[start:start + len(needle)] == needle:
                return start

        return -1
```

## Dry run 1

Input: `haystack = "hello"`, `needle = "ll"`

| `start` | Candidate substring | Match? | Action |
|---:|---|---|---|
| - | - | - | Initialize search |
| 0 | `"he"` | No | Try next start |
| 1 | `"el"` | No | Try next start |
| 2 | `"ll"` | Yes | Return 2 |

Result: `2`

## Dry run 2

Input: `haystack = "aaaaa"`, `needle = "bba"`

| `start` | Candidate substring | Match? |
|---:|---|---|
| 0 | `"aaa"` | No |
| 1 | `"aaa"` | No |
| 2 | `"aaa"` | No |
| 3 | - | No more valid start positions |

Result: `-1`

## Dry run 3

Input: `haystack = "a"`, `needle = ""`

| Stage | Action |
|---|---|
| Initialize | Empty `needle` returns index 0 immediately |

Result: `0`

## Time and space complexity

- **Time:** `O((n - m + 1)m)` worst case, where `n = len(haystack)` and `m = len(needle)`.
- **Space:** `O(m)` temporary space for each candidate slice.

## Intuition

Every valid match must begin at an index from `0` through `n - m`. Compare the length-`m` slice at each possible start and return the first match; the empty pattern is defined to match at index zero.

## Fully commented solution

```python
class Solution:
    def strStr(self, haystack: str, needle: str) -> int:
        # The empty pattern is defined to occur before the first character.
        if not needle:
            return 0

        # Stop where there are no longer enough characters for a full candidate.
        for start in range(len(haystack) - len(needle) + 1):
            if haystack[start:start + len(needle)] == needle:
                return start

        return -1
```

# [61. Rotate List](https://leetcode.com/problems/rotate-list/)

**Difficulty:** Medium  |  **Pattern:** Linked-list cycle / cut at new tail

## Problem statement

Rotate a singly linked list to the right by `k` positions and return its new head. The list may be empty, and `k` may exceed its length.

## Examples

1. `head = [1, 2, 3, 4, 5]`, `k = 2` → `[4, 5, 1, 2, 3]`.
2. `head = [0, 1, 2]`, `k = 4` → `[2, 0, 1]`.
3. `head = []`, `k = 0` → `[]`.

## Python 3 signature

```python
class Solution:
    def rotateRight(self, head: Optional[ListNode], k: int) -> Optional[ListNode]:
```

## Interview-grade solution

```python
from typing import Optional

class Solution:
    def rotateRight(self, head: Optional[ListNode], k: int) -> Optional[ListNode]:
        if not head or not head.next or k == 0:
            return head

        length = 1
        tail = head
        while tail.next:
            tail = tail.next
            length += 1

        k %= length
        if k == 0:
            return head

        tail.next = head
        steps_to_new_tail = length - k
        new_tail = tail
        for _ in range(steps_to_new_tail):
            new_tail = new_tail.next

        new_head = new_tail.next
        new_tail.next = None
        return new_head
```

## Dry run 1

Input: `head = [1, 2, 3, 4, 5]`, `k = 2`

| Stage | `length` | `k` | `new_tail` | List / action |
|---|---:|---:|---:|---|
| Initialize | 5 | 2 | - | Find tail node 5 |
| Normalize | 5 | 2 | - | `k %= length`; connect `5.next` to head 1 |
| Step 1 | 5 | 2 | 1 | Advance from tail to node 1 |
| Step 2 | 5 | 2 | 2 | Advance to node 2 |
| Step 3 | 5 | 2 | 3 | Advance to node 3; its successor 4 is the new head |
| Cut | 5 | 2 | 3 | Set `3.next = None`; result `4 -> 5 -> 1 -> 2 -> 3` |

Result: `[4, 5, 1, 2, 3]`

## Dry run 2

Input: `head = [0, 1, 2]`, `k = 4`

| Stage | `length` | `k` after normalization | Action |
|---|---:|---:|---|
| Initialize | 3 | 4 | Find tail node 2 |
| Normalize | 3 | 1 | Connect the tail to the head |
| Find new tail | 3 | 1 | `length - k = 2` steps reach node 1 |
| Cut | 3 | 1 | New head is 2; break after node 1 |

Result: `[2, 0, 1]`

## Dry run 3

Input: `head = []`, `k = 0`

| Stage | `head` | Action |
|---|---|---|
| Initialize | `None` | Guard returns before traversing or linking nodes |

Result: `[]`

## Time and space complexity

- **Time:** `O(n)`; find the length and locate the new tail with linear traversals.
- **Space:** `O(1)` extra space.

## Intuition

After reducing `k` modulo the list length, the rotation boundary is `length - k` links from the old tail. Temporarily connect tail to head to form a ring, then cut it just after the new tail.

## Fully commented solution

```python
from typing import Optional

class Solution:
    def rotateRight(self, head: Optional[ListNode], k: int) -> Optional[ListNode]:
        # These cases need no link changes.
        if not head or not head.next or k == 0:
            return head

        # Find both the list length and its tail in one traversal.
        length = 1
        tail = head
        while tail.next:
            tail = tail.next
            length += 1

        # Rotating by a whole number of list lengths leaves the list unchanged.
        k %= length
        if k == 0:
            return head

        # A temporary ring makes the right rotation a single cut operation.
        tail.next = head
        steps_to_new_tail = length - k
        new_tail = tail
        for _ in range(steps_to_new_tail):
            new_tail = new_tail.next

        new_head = new_tail.next
        new_tail.next = None
        return new_head
```

# [82. Remove Duplicates from Sorted List II](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/)

**Difficulty:** Medium  |  **Pattern:** Linked-list run skipping / dummy predecessor

## Problem statement

Given a sorted linked list, remove every value that occurs more than once. Return only nodes whose values appeared exactly once, preserving their order.

## Examples

1. `head = [1, 2, 3, 3, 4, 4, 5]` → `[1, 2, 5]`.
2. `head = [1, 1, 1, 2, 3]` → `[2, 3]`.
3. `head = []` → `[]`.

## Python 3 signature

```python
class Solution:
    def deleteDuplicates(self, head: Optional[ListNode]) -> Optional[ListNode]:
```

## Interview-grade solution

```python
from typing import Optional

class Solution:
    def deleteDuplicates(self, head: Optional[ListNode]) -> Optional[ListNode]:
        dummy = ListNode(0)
        dummy.next = head
        prev = dummy

        while head:
            if head.next and head.val == head.next.val:
                duplicate = head.val
                while head and head.val == duplicate:
                    head = head.next
                prev.next = head
            else:
                prev = head
                head = head.next

        return dummy.next
```

## Dry run 1

Input: `head = [1, 2, 3, 3, 4, 4, 5]`

| Stage | `prev` | `head` | Action / retained chain |
|---|---:|---:|---|
| Initialize | dummy | 1 | `dummy.next` points to the original head |
| Visit 1 | 1 | 2 | 1 is unique so far; keep it |
| Visit 2 | 2 | 3 | 2 is unique so far; keep it |
| Skip run 3 | 2 | 4 | Skip both 3s; connect 2 directly to 4 |
| Skip run 4 | 2 | 5 | Skip both 4s; connect 2 directly to 5 |
| Visit 5 | 5 | `None` | Keep 5; return `1 -> 2 -> 5` |

Result: `[1, 2, 5]`

## Dry run 2

Input: `head = [1, 1, 1, 2, 3]`

| Stage | `prev` | `head` | Action |
|---|---:|---:|---|
| Initialize | dummy | 1 | No values have been retained |
| Skip run 1 | dummy | 2 | Skip all 1s; `dummy.next` becomes 2 |
| Visit 2 | 2 | 3 | Keep 2 |
| Visit 3 | 3 | `None` | Keep 3 |

Result: `[2, 3]`

## Dry run 3

Input: `head = []`

| Stage | `prev` | `head` | Action |
|---|---|---|---|
| Initialize | dummy | `None` | Skip the loop; `dummy.next` is `None` |

Result: `[]`

## Time and space complexity

- **Time:** `O(n)`; each node is visited once.
- **Space:** `O(1)` extra space.

## Intuition

The dummy node gives the retained list a predecessor even when the first run is duplicated. Keep `prev` at the last confirmed unique node; when a repeated value is found, advance `head` past its entire run and connect `prev` directly to the next candidate.

## Fully commented solution

```python
from typing import Optional

class Solution:
    def deleteDuplicates(self, head: Optional[ListNode]) -> Optional[ListNode]:
        # The dummy predecessor allows the original head run to be removed uniformly.
        dummy = ListNode(0)
        dummy.next = head
        prev = dummy

        while head:
            if head.next and head.val == head.next.val:
                # Sorted order makes every copy of this duplicate value contiguous.
                duplicate = head.val
                while head and head.val == duplicate:
                    head = head.next
                # Bypass the entire run so none of its nodes remain in the result.
                prev.next = head
            else:
                # This value is unique, so advance both the retained tail and scan pointer.
                prev = head
                head = head.next

        return dummy.next
```

# [86. Partition List](https://leetcode.com/problems/partition-list/)

**Difficulty:** Medium  |  **Pattern:** Stable linked-list partition

## Problem statement

Reorder a linked list so nodes with values less than `x` come before nodes with values greater than or equal to `x`. Preserve the original relative order within both groups and return the partitioned head.

## Examples

1. `head = [1, 4, 3, 2, 5, 2]`, `x = 3` → `[1, 2, 2, 4, 3, 5]`.
2. `head = [2, 1]`, `x = 2` → `[1, 2]`.
3. `head = []`, `x = 0` → `[]`.

## Python 3 signature

```python
class Solution:
    def partition(self, head: Optional[ListNode], x: int) -> Optional[ListNode]:
```

## Interview-grade solution

```python
from typing import Optional

class Solution:
    def partition(self, head: Optional[ListNode], x: int) -> Optional[ListNode]:
        before = ListNode(0)
        after = ListNode(0)
        before_tail = before
        after_tail = after

        while head:
            if head.val < x:
                before_tail.next = head
                before_tail = before_tail.next
            else:
                after_tail.next = head
                after_tail = after_tail.next
            head = head.next

        after_tail.next = None
        before_tail.next = after.next
        return before.next
```

## Dry run 1

Input: `head = [1, 4, 3, 2, 5, 2]`, `x = 3`

| Node read | `before` chain | `after` chain | Action |
|---:|---|---|---|
| - | `[]` | `[]` | Initialize both dummy-headed chains |
| 1 | `[1]` | `[]` | Append 1 to the `< x` chain |
| 4 | `[1]` | `[4]` | Append 4 to the `>= x` chain |
| 3 | `[1]` | `[4, 3]` | Append 3 after 4 |
| 2 | `[1, 2]` | `[4, 3]` | Append 2 after 1 |
| 5 | `[1, 2]` | `[4, 3, 5]` | Append 5 after 3 |
| 2 | `[1, 2, 2]` | `[4, 3, 5]` | Append 2 after the prior smaller node |
| Join | `[1, 2, 2]` | `[4, 3, 5]` | Terminate the after chain, then connect it; result `[1, 2, 2, 4, 3, 5]` |

Result: `[1, 2, 2, 4, 3, 5]`

## Dry run 2

Input: `head = [2, 1]`, `x = 2`

| Node read | `before` chain | `after` chain | Action |
|---:|---|---|---|
| - | `[]` | `[]` | Initialize |
| 2 | `[]` | `[2]` | 2 belongs in the `>= x` chain |
| 1 | `[1]` | `[2]` | 1 belongs in the `< x` chain |
| Join | `[1]` | `[2]` | Connect the smaller chain before the after chain |

Result: `[1, 2]`

## Dry run 3

Input: `head = []`, `x = 0`

| Stage | `before` chain | `after` chain | Action |
|---|---|---|---|
| Initialize | `[]` | `[]` | No nodes to classify |
| Join | `[]` | `[]` | Return `before.next`, which is `None` |

Result: `[]`

## Time and space complexity

- **Time:** `O(n)`; each node is assigned to one chain once.
- **Space:** `O(1)` extra space, reusing the input nodes.

## Intuition

Build two stable chains while scanning: one for values below `x`, and one for the rest. Terminate the second chain to avoid stale links, then append it to the first chain.

## Fully commented solution

```python
from typing import Optional

class Solution:
    def partition(self, head: Optional[ListNode], x: int) -> Optional[ListNode]:
        # Separate dummy heads make the first node in either group easy to attach.
        before = ListNode(0)
        after = ListNode(0)
        before_tail = before
        after_tail = after

        while head:
            if head.val < x:
                before_tail.next = head
                before_tail = before_tail.next
            else:
                after_tail.next = head
                after_tail = after_tail.next
            head = head.next

        # Cut stale links from the original list before joining the stable groups.
        after_tail.next = None
        before_tail.next = after.next
        return before.next
```

# [143. Reorder List](https://leetcode.com/problems/reorder-list/)

**Difficulty:** Medium  |  **Pattern:** Find middle / reverse / interleave

## Problem statement

Reorder a linked list in place from `L0 -> L1 -> ... -> Ln` to `L0 -> Ln -> L1 -> Ln-1 -> ...`. Modify links without changing node values and return no value.

## Examples

1. `head = [1, 2, 3, 4]` → `[1, 4, 2, 3]`.
2. `head = [1, 2, 3, 4, 5]` → `[1, 5, 2, 4, 3]`.
3. `head = [1]` → `[1]`.

## Python 3 signature

```python
class Solution:
    def reorderList(self, head: Optional[ListNode]) -> None:
```

## Interview-grade solution

```python
from typing import Optional

class Solution:
    def reorderList(self, head: Optional[ListNode]) -> None:
        if not head or not head.next:
            return

        slow = fast = head
        while fast.next and fast.next.next:
            slow = slow.next
            fast = fast.next.next

        second = slow.next
        slow.next = None
        previous = None
        while second:
            next_node = second.next
            second.next = previous
            previous = second
            second = next_node

        first = head
        second = previous
        while second:
            first_next = first.next
            second_next = second.next
            first.next = second
            second.next = first_next
            first = first_next
            second = second_next
```

## Dry run 1

Input: `head = [1, 2, 3, 4, 5]`

| Stage | `slow` | `fast` | `first` | `second` | List / action |
|---|---:|---:|---:|---:|---|
| Initialize | 1 | 1 | - | - | `1 -> 2 -> 3 -> 4 -> 5` |
| Find midpoint | 3 | 5 | - | - | `slow` stops at 3 |
| Split and reverse | 3 | 5 | 1 | 5 | First half `1 -> 2 -> 3`; reversed second half `5 -> 4` |
| Weave 1 | 3 | 5 | 2 | 4 | `1 -> 5 -> 2 -> 3` |
| Weave 2 | 3 | 5 | 3 | `None` | `1 -> 5 -> 2 -> 4 -> 3` |

Result: `[1, 5, 2, 4, 3]`

## Dry run 2

Input: `head = [1, 2, 3, 4]`

| Stage | First chain | Reversed second chain | Action |
|---|---|---|---|
| Split | `1 -> 2` | `4 -> 3` | Cut after node 2, reverse nodes 3 and 4 |
| Weave 1 | `1 -> 4 -> 2` | `3` | Insert 4 after 1 |
| Weave 2 | `1 -> 4 -> 2 -> 3` | `None` | Insert 3 after 2 |

Result: `[1, 4, 2, 3]`

## Dry run 3

Input: `head = [1]`

| Stage | `head` | Action |
|---|---:|---|
| Initialize | 1 | The guard returns; no links need changing |

Result: `[1]`

## Time and space complexity

- **Time:** `O(n)`; find the midpoint, reverse half the nodes, and weave once.
- **Space:** `O(1)` extra space.

## Intuition

The target order alternates from the front and back. Split near the middle, reverse the second half so its tail is available first, then weave the two halves together.

## Fully commented solution

```python
from typing import Optional

class Solution:
    def reorderList(self, head: Optional[ListNode]) -> None:
        # Lists with fewer than two nodes already have the required order.
        if not head or not head.next:
            return

        # Find the end of the first half; for odd lengths it includes the middle node.
        slow = fast = head
        while fast.next and fast.next.next:
            slow = slow.next
            fast = fast.next.next

        # Separate the halves so reversing the second cannot affect the first.
        second = slow.next
        slow.next = None
        previous = None
        while second:
            # Save the unprocessed suffix before turning this link backward.
            next_node = second.next
            second.next = previous
            previous = second
            second = next_node

        # Interleave one node from each half, starting from the outside.
        first = head
        second = previous
        while second:
            first_next = first.next
            second_next = second.next
            first.next = second
            second.next = first_next
            first = first_next
            second = second_next
```

# [148. Sort List](https://leetcode.com/problems/sort-list/)

**Difficulty:** Medium  |  **Pattern:** Linked-list merge sort

## Problem statement

Sort a singly linked list in ascending order and return its head. The required time complexity is `O(n log n)`; the merge sort reuses the list nodes.

## Examples

1. `head = [4, 2, 1, 3]` → `[1, 2, 3, 4]`.
2. `head = [-1, 5, 3, 4, 0]` → `[-1, 0, 3, 4, 5]`.
3. `head = []` → `[]`.

## Python 3 signature

```python
class Solution:
    def sortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
```

## Interview-grade solution

```python
from typing import Optional

class Solution:
    def sortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        if not head or not head.next:
            return head

        slow = head
        fast = head.next
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

        second = slow.next
        slow.next = None
        left = self.sortList(head)
        right = self.sortList(second)
        return self.merge(left, right)

    def merge(self, left: Optional[ListNode], right: Optional[ListNode]) -> Optional[ListNode]:
        dummy = ListNode(0)
        tail = dummy
        while left and right:
            if left.val <= right.val:
                tail.next = left
                left = left.next
            else:
                tail.next = right
                right = right.next
            tail = tail.next
        tail.next = left if left else right
        return dummy.next
```

## Dry run 1

Input: `head = [4, 2, 1, 3]`

| Stage | Left part | Right part | Result / action |
|---|---|---|---|
| Split | `[4, 2]` | `[1, 3]` | Cut the list into halves |
| Sort left | `[2]`, `[4]` | - | Merge to `[2, 4]` |
| Sort right | `[1]`, `[3]` | - | Merge to `[1, 3]` |
| Final merge | `[2, 4]` | `[1, 3]` | Choose 1, 2, 3, 4 in order |

Result: `[1, 2, 3, 4]`

## Dry run 2

Input: `head = [5, 1]`

| Stage | Left part | Right part | Action |
|---|---|---|---|
| Split | `[5]` | `[1]` | Each one-node list is already sorted |
| Merge | `[5]` | `[1]` | Append 1, then attach remaining 5 |

Result: `[1, 5]`

## Dry run 3

Input: `head = []`

| Stage | `head` | Action |
|---|---|---|
| Initialize | `None` | Base case returns the empty list |

Result: `[]`

## Time and space complexity

- **Time:** `O(n log n)`; each recursion level merges all nodes once, with `O(log n)` levels.
- **Space:** `O(log n)` recursion stack; merge reuses existing nodes.

## Intuition

Split the list into nearly equal halves, recursively sort each half, and merge the two sorted chains. Slow/fast pointers find the split without converting the list to an array.

## Fully commented solution

```python
from typing import Optional

class Solution:
    def sortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
        # A list of zero or one node is already sorted.
        if not head or not head.next:
            return head

        # Find the midpoint while keeping fast one step ahead for an even split.
        slow = head
        fast = head.next
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

        # Detach the halves so the recursive calls receive independent lists.
        second = slow.next
        slow.next = None
        left = self.sortList(head)
        right = self.sortList(second)
        return self.merge(left, right)

    def merge(self, left: Optional[ListNode], right: Optional[ListNode]) -> Optional[ListNode]:
        # A dummy node keeps the first merge attachment uniform.
        dummy = ListNode(0)
        tail = dummy
        while left and right:
            if left.val <= right.val:
                tail.next = left
                left = left.next
            else:
                tail.next = right
                right = right.next
            tail = tail.next
        # The remaining sorted suffix can be appended without further comparisons.
        tail.next = left if left else right
        return dummy.next
```

# [151. Reverse Words in a String](https://leetcode.com/problems/reverse-words-in-a-string/)

**Difficulty:** Medium  |  **Pattern:** Split / two-pointer word reversal

## Problem statement

Reverse the order of words in a string. Words are separated by spaces; remove leading and trailing spaces and reduce multiple spaces between words to one in the returned string.

## Examples

1. `s = "the sky is blue"` → `"blue is sky the"`.
2. `s = "  hello world  "` → `"world hello"`.
3. `s = "a good   example"` → `"example good a"`.

## Python 3 signature

```python
class Solution:
    def reverseWords(self, s: str) -> str:
```

## Interview-grade solution

```python
class Solution:
    def reverseWords(self, s: str) -> str:
        words = s.split()
        left, right = 0, len(words) - 1
        while left < right:
            words[left], words[right] = words[right], words[left]
            left += 1
            right -= 1
        return ' '.join(words)
```

## Dry run 1

Input: `s = "the sky is blue"`

| Stage | `left` | `right` | `words` |
|---|---:|---:|---|
| Initialize | 0 | 3 | `["the", "sky", "is", "blue"]` |
| Swap 1 | 1 | 2 | `["blue", "sky", "is", "the"]` |
| Swap 2 | 2 | 1 | `["blue", "is", "sky", "the"]` |
| Finish | 2 | 1 | Join words with one space |

Result: `"blue is sky the"`

## Dry run 2

Input: `s = "  hello world  "`

| Stage | `words` | Action |
|---|---|---|
| Split | `["hello", "world"]` | `split()` removes surrounding and repeated spaces |
| Reverse | `["world", "hello"]` | Swap the two words |
| Join | `["world", "hello"]` | Join with one space |

Result: `"world hello"`

## Dry run 3

Input: `s = ""`

| Stage | `words` | Result |
|---|---|---|
| Split | `[]` | No words |
| Reverse | `[]` | No swaps |
| Join | `[]` | Empty string |

Result: `""`

## Time and space complexity

- **Time:** `O(n)`; splitting, reversing, and joining scan the characters/words linearly.
- **Space:** `O(n)` for the word list and returned string.

## Intuition

`split()` produces the words while normalizing whitespace. Reverse that list with opposing pointers, then join once using a single space to form the required output.

## Fully commented solution

```python
class Solution:
    def reverseWords(self, s: str) -> str:
        # Splitting on whitespace also drops leading/trailing spaces and repeated separators.
        words = s.split()
        left, right = 0, len(words) - 1
        while left < right:
            words[left], words[right] = words[right], words[left]
            left += 1
            right -= 1
        # Joining once creates exactly one space between consecutive words.
        return ' '.join(words)
```

# [160. Intersection of Two Linked Lists](https://leetcode.com/problems/intersection-of-two-linked-lists/)

**Difficulty:** Easy  |  **Pattern:** Two-list pointer switching

## Problem statement

Given the heads of two singly linked lists, return the node where they physically intersect, or `None` if they do not intersect. Equal values alone do not imply an intersection.

## Examples

1. A list with prefix `[4, 1]` and one with prefix `[5, 6, 1]` then share the node with value `8` → return that shared node.
2. Lists `[2, 6, 4]` and `[1, 5]` → `None`.
3. Both lists are empty → `None`.

## Python 3 signature

```python
class Solution:
    def getIntersectionNode(self, headA: Optional[ListNode], headB: Optional[ListNode]) -> Optional[ListNode]:
```

## Interview-grade solution

```python
from typing import Optional

class Solution:
    def getIntersectionNode(self, headA: Optional[ListNode], headB: Optional[ListNode]) -> Optional[ListNode]:
        pointer_a = headA
        pointer_b = headB

        while pointer_a != pointer_b:
            pointer_a = pointer_a.next if pointer_a else headB
            pointer_b = pointer_b.next if pointer_b else headA

        return pointer_a
```

## Dry run 1

Input: A is `4 -> 1 -> X(8) -> 4 -> 5`; B is `5 -> 6 -> 1 -> X(8) -> 4 -> 5`

| Step | `pointer_a` | `pointer_b` | Action |
|---:|---|---|---|
| Initialize | A:4 | B:5 | Begin at each list head |
| 1 | A:1 | B:6 | Advance both |
| 2 | X:8 | B:1 | A reaches the shared tail |
| 3 | X:4 | X:8 | Continue through each current path |
| 4 | X:5 | X:4 | Advance |
| 5 | `None` | X:5 | A reaches the end |
| 6 | B:5 | `None` | A switches to B; B reaches the end |
| 7 | B:6 | A:4 | Continue through the other list |
| 8 | B:1 | A:1 | Continue |
| 9 | X:8 | X:8 | Both pointers reach the shared node |

Result: the shared node `X(8)`.

## Dry run 2

Input: A is `2 -> 6 -> 4`; B is `1 -> 5`

| Step | `pointer_a` | `pointer_b` | Action |
|---:|---|---|---|
| Initialize | A:2 | B:1 | Begin at each head |
| 1 | A:6 | B:5 | Advance |
| 2 | A:4 | `None` | B reaches the end |
| 3 | `None` | A:2 | A reaches the end; B switches to A |
| 4 | B:1 | A:6 | Continue through the other list |
| 5 | B:5 | A:4 | Advance both |
| 6 | `None` | `None` | Both finish; return `None` |

Result: `None`

## Dry run 3

Input: `headA = None`, `headB = None`

| Stage | `pointer_a` | `pointer_b` | Action |
|---|---|---|---|
| Initialize | `None` | `None` | Pointers already match; return immediately |

Result: `None`

## Time and space complexity

- **Time:** `O(m + n)`; each pointer traverses at most both lists once.
- **Space:** `O(1)` extra space.

## Intuition

The pointer switches make both traversals cover the same total length: A then B, and B then A. Their length difference cancels, so they meet at the shared node or at `None`.

## Fully commented solution

```python
from typing import Optional

class Solution:
    def getIntersectionNode(self, headA: Optional[ListNode], headB: Optional[ListNode]) -> Optional[ListNode]:
        # Each pointer will traverse both lists, neutralizing any length difference.
        pointer_a = headA
        pointer_b = headB

        while pointer_a != pointer_b:
            pointer_a = pointer_a.next if pointer_a else headB
            pointer_b = pointer_b.next if pointer_b else headA

        return pointer_a
```

# [161. One Edit Distance](https://leetcode.com/problems/one-edit-distance/)

**Difficulty:** Medium  |  **Pattern:** Two-pointer mismatch / suffix alignment

## Problem statement

Return `True` only if two strings are exactly one edit apart, where one edit is an insertion, deletion, or replacement of a single character. Identical strings are not one edit apart.

## Examples

1. `s = "ab"`, `t = "acb"` → `True`.
2. `s = "1203"`, `t = "1213"` → `True`.
3. `s = "ab"`, `t = "ab"` → `False`.

## Python 3 signature

```python
class Solution:
    def isOneEditDistance(self, s: str, t: str) -> bool:
```

## Interview-grade solution

```python
class Solution:
    def isOneEditDistance(self, s: str, t: str) -> bool:
        if abs(len(s) - len(t)) > 1:
            return False
        if len(s) > len(t):
            s, t = t, s

        for i in range(len(s)):
            if s[i] != t[i]:
                if len(s) == len(t):
                    return s[i + 1:] == t[i + 1:]
                return s[i:] == t[i + 1:]

        return len(t) == len(s) + 1
```

## Dry run 1

Input: `s = "ab"`, `t = "acb"`

| `i` | `s[i]` | `t[i]` | Action |
|---:|---|---|---|
| - | - | - | `s` is shorter by one |
| 0 | `a` | `a` | Match; continue |
| 1 | `b` | `c` | Compare `s[1:] = "b"` with `t[2:] = "b"`; insertion fits |

Result: `True`

## Dry run 2

Input: `s = "1203"`, `t = "1213"`

| `i` | `s[i]` | `t[i]` | Action |
|---:|---|---|---|
| 0 | `1` | `1` | Match |
| 1 | `2` | `2` | Match |
| 2 | `0` | `1` | Equal lengths; suffixes `s[3:]` and `t[3:]` both equal `"3"` |

Result: `True`

## Dry run 3

Input: `s = "ab"`, `t = "ab"`

| Stage | `i` | Action |
|---|---:|---|
| Compare | 0 | Characters match |
| Compare | 1 | Characters match |
| Finish | 2 | No mismatch and lengths are equal; return `False` |

Result: `False`

## Time and space complexity

- **Time:** `O(n)`; scan the common prefix and compare a suffix once.
- **Space:** `O(n)` temporarily when creating suffix slices.

## Intuition

Strings more than one character apart in length cannot be one edit away. After aligning the shorter string, the first mismatch determines the only possible edit: skip one character in the longer string for insertion/deletion, or skip one in both for replacement. The remaining suffixes must match exactly.

## Fully commented solution

```python
class Solution:
    def isOneEditDistance(self, s: str, t: str) -> bool:
        # A single insertion or deletion changes length by at most one.
        if abs(len(s) - len(t)) > 1:
            return False
        # Keep s as the shorter (or equal-length) string for suffix comparisons.
        if len(s) > len(t):
            s, t = t, s

        for i in range(len(s)):
            if s[i] != t[i]:
                if len(s) == len(t):
                    # Equal lengths require replacing this character and matching the rest.
                    return s[i + 1:] == t[i + 1:]
                # With unequal lengths, skip the mismatching character only in longer t.
                return s[i:] == t[i + 1:]

        # If the common prefix consumed s, exactly one extra character must remain in t.
        return len(t) == len(s) + 1
```

# [165. Compare Version Numbers](https://leetcode.com/problems/compare-version-numbers/)

**Difficulty:** Medium  |  **Pattern:** Two-pointer component comparison

## Problem statement

Compare two dot-separated version strings by their numeric revision values. Ignore leading zeros within a revision and treat missing trailing revisions as zero. Return `-1`, `1`, or `0` according to their ordering.

## Examples

1. `version1 = "1.01"`, `version2 = "1.001"` → `0`.
2. `version1 = "1.0"`, `version2 = "1.0.0"` → `0`.
3. `version1 = "0.1"`, `version2 = "1.1"` → `-1`.

## Python 3 signature

```python
class Solution:
    def compareVersion(self, version1: str, version2: str) -> int:
```

## Interview-grade solution

```python
class Solution:
    def compareVersion(self, version1: str, version2: str) -> int:
        parts1 = version1.split('.')
        parts2 = version2.split('.')
        length = max(len(parts1), len(parts2))

        for i in range(length):
            value1 = int(parts1[i]) if i < len(parts1) else 0
            value2 = int(parts2[i]) if i < len(parts2) else 0
            if value1 < value2:
                return -1
            if value1 > value2:
                return 1

        return 0
```

## Dry run 1

Input: `version1 = "1.01"`, `version2 = "1.001"`

| `i` | `value1` | `value2` | Comparison | Decision |
|---:|---:|---:|---|---|
| - | - | - | Split into `["1", "01"]` and `["1", "001"]` | Initialize |
| 0 | 1 | 1 | Equal | Continue |
| 1 | 1 | 1 | Equal after integer conversion | Return 0 |

Result: `0`

## Dry run 2

Input: `version1 = "1.0"`, `version2 = "1.0.0"`

| `i` | `value1` | `value2` | Decision |
|---:|---:|---:|---|
| 0 | 1 | 1 | Equal; continue |
| 1 | 0 | 0 | Equal; continue |
| 2 | 0 (missing) | 0 | Missing revision is treated as zero |

Result: `0`

## Dry run 3

Input: `version1 = "0.1"`, `version2 = "1.1"`

| `i` | `value1` | `value2` | Decision |
|---:|---:|---:|---|
| 0 | 0 | 1 | First revision is smaller; return -1 |

Result: `-1`

## Time and space complexity

- **Time:** `O(n + m)` for splitting and comparing the revision components.
- **Space:** `O(n + m)` for the component lists.

## Intuition

Split both strings into revision components and compare corresponding numeric values from left to right. Numeric conversion removes leading-zero differences, while an absent component contributes zero.

## Fully commented solution

```python
class Solution:
    def compareVersion(self, version1: str, version2: str) -> int:
        # Split once so each revision can be compared numerically.
        parts1 = version1.split('.')
        parts2 = version2.split('.')
        length = max(len(parts1), len(parts2))

        for i in range(length):
            # A missing trailing revision has the same value as an explicit zero.
            value1 = int(parts1[i]) if i < len(parts1) else 0
            value2 = int(parts2[i]) if i < len(parts2) else 0
            if value1 < value2:
                return -1
            if value1 > value2:
                return 1

        return 0
```

# [170. Two Sum III - Data structure design](https://leetcode.com/problems/two-sum-iii-data-structure-design/)

**Difficulty:** Easy  |  **Pattern:** Hash map / complement lookup

## Problem statement

Design a `TwoSum` data structure with `add(number)` and `find(value)`. `find` should report whether any two stored numbers, from distinct occurrences, sum to `value`.

## Examples

1. Add `1` and `3`; `find(4)` → `True`.
2. With the same values, `find(2)` → `False`.
3. Add `3` twice; `find(6)` → `True`.

## Python 3 signature

```python
class TwoSum:
    def __init__(self) -> None:
    def add(self, number: int) -> None:
    def find(self, value: int) -> bool:
```

## Interview-grade solution

```python
class TwoSum:
    def __init__(self):
        self.counts = {}

    def add(self, number: int) -> None:
        self.counts[number] = self.counts.get(number, 0) + 1

    def find(self, value: int) -> bool:
        for number, count in self.counts.items():
            complement = value - number
            if complement != number and complement in self.counts:
                return True
            if complement == number and count > 1:
                return True
        return False
```

## Dry run 1

Operations: `add(1)`, `add(3)`, `find(4)`

| Operation | `counts` | Check / result |
|---|---|---|
| Initialize | `{}` | No values |
| `add(1)` | `{1: 1}` | Store one occurrence |
| `add(3)` | `{1: 1, 3: 1}` | Store one occurrence |
| `find(4)` | `{1: 1, 3: 1}` | Complement of 1 is 3; return `True` |

Result: `True`

## Dry run 2

Operations: `add(1)`, `add(3)`, `find(2)`

| Operation | `counts` | Check / result |
|---|---|---|
| Initialize | `{}` | No values |
| `add(1)` | `{1: 1}` | Store one occurrence |
| `add(3)` | `{1: 1, 3: 1}` | Store one occurrence |
| `find(2)` | `{1: 1, 3: 1}` | Complement 1 needs a second 1; return `False` |

Result: `False`

## Dry run 3

Operations: `add(3)`, `add(3)`, `find(6)`

| Operation | `counts` | Check / result |
|---|---|---|
| Initialize | `{}` | No values |
| `add(3)` | `{3: 1}` | First occurrence |
| `add(3)` | `{3: 2}` | Second occurrence |
| `find(6)` | `{3: 2}` | Matching complement is the same value and count is 2; return `True` |

Result: `True`

## Time and space complexity

- **Time:** `O(1)` average for `add`; `O(u)` for `find`, where `u` is the number of distinct stored values.
- **Space:** `O(u)` for the frequency map.

## Intuition

Store frequencies rather than just membership. A different complement needs one occurrence; when a number is its own complement, two occurrences are required to form a pair of distinct elements.

## Fully commented solution

```python
class TwoSum:
    def __init__(self):
        # Counts distinguish a valid repeated-value pair from one stored occurrence.
        self.counts = {}

    def add(self, number: int) -> None:
        self.counts[number] = self.counts.get(number, 0) + 1

    def find(self, value: int) -> bool:
        for number, count in self.counts.items():
            complement = value - number
            if complement != number and complement in self.counts:
                return True
            if complement == number and count > 1:
                return True
        return False
```

# [186. Reverse Words in a String II](https://leetcode.com/problems/reverse-words-in-a-string-ii/)

**Difficulty:** Medium  |  **Pattern:** In-place reversal / reverse whole then words

## Problem statement

Given a character array containing words separated by single spaces, reverse the word order in place. Do not return a value; modify the input array.

## Examples

1. `s = ["t", "h", "e", " ", "s", "k", "y"]` → `["s", "k", "y", " ", "t", "h", "e"]`.
2. `s = ["h", "e", "l", "l", "o"]` → unchanged.
3. `s = ["a", " ", "b"]` → `["b", " ", "a"]`.

## Python 3 signature

```python
class Solution:
    def reverseWords(self, s: List[str]) -> None:
```

## Interview-grade solution

```python
from typing import List

class Solution:
    def reverseWords(self, s: List[str]) -> None:
        def reverse(left, right):
            while left < right:
                s[left], s[right] = s[right], s[left]
                left += 1
                right -= 1

        reverse(0, len(s) - 1)
        start = 0
        for end in range(len(s) + 1):
            if end == len(s) or s[end] == ' ':
                reverse(start, end - 1)
                start = end + 1
```

## Dry run 1

Input: `s = ["t", "h", "e", " ", "s", "k", "y"]`

| Stage | `start` | `end` | `s` | Action |
|---|---:|---:|---|---|
| Initialize | 0 | - | `["t", "h", "e", " ", "s", "k", "y"]` | Character array |
| Reverse all | 0 | - | `["y", "k", "s", " ", "e", "h", "t"]` | Word order is reversed, letters are reversed too |
| First word | 0 | 3 | `["s", "k", "y", " ", "e", "h", "t"]` | Reverse characters before the space |
| Second word | 4 | 7 | `["s", "k", "y", " ", "t", "h", "e"]` | Reverse through the end |

Result: `["s", "k", "y", " ", "t", "h", "e"]`

## Dry run 2

Input: `s = ["h", "e", "l", "l", "o"]`

| Stage | `s` | Action |
|---|---|---|
| Initialize | `["h", "e", "l", "l", "o"]` | One word |
| Reverse all | `["o", "l", "l", "e", "h"]` | Reverse the full array |
| Reverse word | `["h", "e", "l", "l", "o"]` | Reverse the only word to restore its letters |

Result: `["h", "e", "l", "l", "o"]`

## Dry run 3

Input: `s = ["a", " ", "b"]`

| Stage | `s` | Action |
|---|---|---|
| Initialize | `["a", " ", "b"]` | Two one-character words |
| Reverse all | `["b", " ", "a"]` | Reverse word order and both letters |
| Reverse each word | `["b", " ", "a"]` | Single-character words remain unchanged |

Result: `["b", " ", "a"]`

## Time and space complexity

- **Time:** `O(n)`; each character is reversed a constant number of times.
- **Space:** `O(1)` extra space; the input character array is modified in place.

## Intuition

Reversing the entire character array puts the words in reverse order but reverses each word's letters too. Reverse each word segment afterward to restore its internal character order without changing the new word order.

## Fully commented solution

```python
from typing import List

class Solution:
    def reverseWords(self, s: List[str]) -> None:
        def reverse(left, right):
            # Swap inward so only the selected character range is changed.
            while left < right:
                s[left], s[right] = s[right], s[left]
                left += 1
                right -= 1

        # This reverses word order and each word's letters.
        reverse(0, len(s) - 1)
        start = 0
        for end in range(len(s) + 1):
            if end == len(s) or s[end] == ' ':
                # Restore letters within one word while keeping the word order reversed.
                reverse(start, end - 1)
                start = end + 1
```

# [189. Rotate Array](https://leetcode.com/problems/rotate-array/)

**Difficulty:** Medium  |  **Pattern:** In-place array reversal

## Problem statement

Rotate an integer array to the right by `k` positions in place. The array length is positive, and `k` may be larger than its length.

## Examples

1. `nums = [1, 2, 3, 4, 5, 6, 7]`, `k = 3` → `[5, 6, 7, 1, 2, 3, 4]`.
2. `nums = [-1, -100, 3, 99]`, `k = 2` → `[3, 99, -1, -100]`.
3. `nums = [1, 2]`, `k = 2` → `[1, 2]`.

## Python 3 signature

```python
class Solution:
    def rotate(self, nums: List[int], k: int) -> None:
```

## Interview-grade solution

```python
from typing import List

class Solution:
    def rotate(self, nums: List[int], k: int) -> None:
        n = len(nums)
        k %= n

        def reverse(left, right):
            while left < right:
                nums[left], nums[right] = nums[right], nums[left]
                left += 1
                right -= 1

        reverse(0, n - 1)
        reverse(0, k - 1)
        reverse(k, n - 1)
```

## Dry run 1

Input: `nums = [1, 2, 3, 4, 5, 6, 7]`, `k = 3`

| Stage | `k` | `left`, `right` | `nums` |
|---|---:|---|---|
| Initialize | 3 | - | `[1, 2, 3, 4, 5, 6, 7]` |
| Reverse all | 3 | 0, 6 | `[7, 6, 5, 4, 3, 2, 1]` |
| Reverse first `k` | 3 | 0, 2 | `[5, 6, 7, 4, 3, 2, 1]` |
| Reverse remainder | 3 | 3, 6 | `[5, 6, 7, 1, 2, 3, 4]` |

Result: `[5, 6, 7, 1, 2, 3, 4]`

## Dry run 2

Input: `nums = [1, 2]`, `k = 2`

| Stage | `k` after normalization | `nums` | Action |
|---|---:|---|---|
| Initialize | 2 | `[1, 2]` | `n = 2` |
| Normalize | 0 | `[1, 2]` | `k %= n`; full rotation |
| Reverse all | 0 | `[2, 1]` | Reverse the whole array |
| Reverse first `k` | 0 | `[2, 1]` | Empty range, so no swaps |
| Reverse remainder | 0 | `[1, 2]` | Reverse the whole array back |

Result: `[1, 2]`

## Dry run 3

Input: `nums = [-1, -100, 3, 99]`, `k = 2`

| Stage | `nums` | Action |
|---|---|---|
| Initialize | `[-1, -100, 3, 99]` | `k` is already less than the length |
| Reverse all | `[99, 3, -100, -1]` | Reverse the complete array |
| Reverse first two | `[3, 99, -100, -1]` | Restore the order of the moved suffix |
| Reverse remainder | `[3, 99, -1, -100]` | Restore the order of the original prefix |

Result: `[3, 99, -1, -100]`

## Time and space complexity

- **Time:** `O(n)`; the three reversals process at most a constant number of times per element.
- **Space:** `O(1)` extra space.

## Intuition

After normalizing `k`, reverse the whole array so the final `k` values move to the front in reverse order. Reversing the first `k` values and the remaining suffix restores each segment's internal order.

## Fully commented solution

```python
from typing import List

class Solution:
    def rotate(self, nums: List[int], k: int) -> None:
        n = len(nums)
        # Rotations differing by a multiple of n have the same result.
        k %= n

        def reverse(left, right):
            # Reverse a chosen inclusive range without allocating another array.
            while left < right:
                nums[left], nums[right] = nums[right], nums[left]
                left += 1
                right -= 1

        # Put the last k values at the front, then restore order within each part.
        reverse(0, n - 1)
        reverse(0, k - 1)
        reverse(k, n - 1)
```

# [244. Shortest Word Distance II](https://leetcode.com/problems/shortest-word-distance-ii/)

**Difficulty:** Medium  |  **Pattern:** Preprocessed positions / two-pointer minimum distance

## Problem statement

Design `WordDistance` to preprocess a word list and answer repeated queries for the shortest distance between two distinct words that appear in the list.

## Examples

1. `wordsDict = ["practice", "makes", "perfect", "coding", "makes"]`; `shortest("coding", "practice")` → `3`.
2. With the same list, `shortest("makes", "coding")` → `1`.
3. `wordsDict = ["a", "b", "a", "c"]`; `shortest("a", "c")` → `1`.

## Python 3 signature

```python
class WordDistance:
    def __init__(self, wordsDict: List[str]):
    def shortest(self, word1: str, word2: str) -> int:
```

## Interview-grade solution

```python
from typing import List

class WordDistance:
    def __init__(self, wordsDict: List[str]):
        self.positions = {}
        for index, word in enumerate(wordsDict):
            self.positions.setdefault(word, []).append(index)

    def shortest(self, word1: str, word2: str) -> int:
        first = self.positions[word1]
        second = self.positions[word2]
        i = j = 0
        best = float('inf')

        while i < len(first) and j < len(second):
            best = min(best, abs(first[i] - second[j]))
            if first[i] < second[j]:
                i += 1
            else:
                j += 1

        return best
```

## Dry run 1

Input: `wordsDict = ["a", "b", "a", "c"]`, query `("a", "c")`

| Stage | `first` positions | `second` positions | `i`, `j` | `best` |
|---|---|---|---|---:|
| Initialize | `[0, 2]` | `[3]` | 0, 0 | `inf` |
| Compare | `[0, 2]` | `[3]` | 0, 0 | 3 |
| Advance earlier position | `[0, 2]` | `[3]` | 1, 0 | 3 |
| Compare | `[0, 2]` | `[3]` | 1, 0 | 1 |
| Finish | `[0, 2]` | `[3]` | 2, 0 | 1 |

Result: `1`

## Dry run 2

Input: `wordsDict = ["practice", "makes", "perfect", "coding", "makes"]`, query `("coding", "practice")`

| Stage | `first` positions | `second` positions | Compared positions | `best` |
|---|---|---|---|---:|
| Initialize | `[3]` | `[0]` | - | `inf` |
| Compare | `[3]` | `[0]` | 3 and 0 | 3 |
| Advance earlier list | `[3]` | `[0]` | second list is exhausted | 3 |

Result: `3`

## Dry run 3

Input: `wordsDict = ["a", "b", "a", "b"]`, query `("a", "b")`

| `i` | `j` | Positions | Distance | `best` | Move |
|---:|---:|---|---:|---:|---|
| - | - | `[0, 2]`, `[1, 3]` | - | `inf` | Initialize |
| 0 | 0 | 0, 1 | 1 | 1 | Advance `i` |
| 1 | 0 | 2, 1 | 1 | 1 | Advance `j` |
| 1 | 1 | 2, 3 | 1 | 1 | Advance `i`; first list ends |

Result: `1`

## Time and space complexity

- **Preprocessing time:** `O(n)` for `n` words.
- **Query time:** `O(p + q)` for the occurrence-list lengths of the two queried words.
- **Space:** `O(n)` to store all word positions.

## Intuition

Each word's occurrence indices are already sorted by the preprocessing scan. For a query, compare the current pair and advance the pointer at the earlier index; that occurrence cannot produce a closer match with any later position in the other list.

## Fully commented solution

```python
from typing import List

class WordDistance:
    def __init__(self, wordsDict: List[str]):
        # Store each word's indices in increasing order for linear two-pointer queries.
        self.positions = {}
        for index, word in enumerate(wordsDict):
            self.positions.setdefault(word, []).append(index)

    def shortest(self, word1: str, word2: str) -> int:
        first = self.positions[word1]
        second = self.positions[word2]
        i = j = 0
        best = float('inf')

        while i < len(first) and j < len(second):
            best = min(best, abs(first[i] - second[j]))
            # The earlier occurrence cannot be closer to any later index in the other list.
            if first[i] < second[j]:
                i += 1
            else:
                j += 1

        return best
```

# [246. Strobogrammatic Number](https://leetcode.com/problems/strobogrammatic-number/)

**Difficulty:** Easy  |  **Pattern:** Opposing pointers / rotational digit mapping

## Problem statement

Determine whether a non-negative integer string looks the same after a 180-degree rotation. Only `0`, `1`, `6`, `8`, and `9` are valid, with `6` and `9` mapping to each other.

## Examples

1. `num = "69"` → `True`.
2. `num = "88"` → `True`.
3. `num = "962"` → `False`.

## Python 3 signature

```python
class Solution:
    def isStrobogrammatic(self, num: str) -> bool:
```

## Interview-grade solution

```python
class Solution:
    def isStrobogrammatic(self, num: str) -> bool:
        pairs = {'0': '0', '1': '1', '6': '9', '8': '8', '9': '6'}
        left, right = 0, len(num) - 1

        while left <= right:
            if num[left] not in pairs or pairs[num[left]] != num[right]:
                return False
            left += 1
            right -= 1

        return True
```

## Dry run 1

Input: `num = "69"`

| `left` | `right` | Characters | Mapping check | Action |
|---:|---:|---|---|---|
| 0 | 1 | `6`, `9` | `6` maps to `9` | Match; move inward |
| 1 | 0 | - | Pointers crossed | Return `True` |

Result: `True`

## Dry run 2

Input: `num = "88"`

| `left` | `right` | Characters | Mapping check |
|---:|---:|---|---|
| 0 | 1 | `8`, `8` | `8` maps to `8`; match |
| 1 | 0 | - | Pointers crossed; return `True` |

Result: `True`

## Dry run 3

Input: `num = "962"`

| `left` | `right` | Characters | Mapping check |
|---:|---:|---|---|
| 0 | 2 | `9`, `2` | `9` maps to `6`, not `2`; return `False` |

Result: `False`

## Time and space complexity

- **Time:** `O(n)`; compare each mirrored pair once.
- **Space:** `O(1)` extra space; the digit mapping has fixed size.

## Intuition

Each left digit must rotate into the character at the mirrored right position. Compare mirrored pairs using the fixed rotation mapping; a missing mapping or mismatch disproves the number.

## Fully commented solution

```python
class Solution:
    def isStrobogrammatic(self, num: str) -> bool:
        # Map every digit that remains valid under a 180-degree rotation.
        pairs = {'0': '0', '1': '1', '6': '9', '8': '8', '9': '6'}
        left, right = 0, len(num) - 1

        while left <= right:
            # The left digit must rotate exactly to its mirrored right digit.
            if num[left] not in pairs or pairs[num[left]] != num[right]:
                return False
            left += 1
            right -= 1

        return True
```

# [251. Flatten 2D Vector](https://leetcode.com/problems/flatten-2d-vector/)

**Difficulty:** Medium  |  **Pattern:** Iterator / row-column pointers

## Problem statement

Implement an iterator over a 2D integer vector that returns its values in row-major order. Empty rows should be skipped; `next()` is called only when `hasNext()` is true.

## Examples

1. `vec = [[1, 2], [3], [4, 5, 6]]` → values `1, 2, 3, 4, 5, 6`.
2. `vec = [[], [7], []]` → value `7`.
3. `vec = [[], []]` → no values.

## Python 3 signature

```python
class Vector2D:
    def __init__(self, vec: List[List[int]]):
    def next(self) -> int:
    def hasNext(self) -> bool:
```

## Interview-grade solution

```python
from typing import List

class Vector2D:
    def __init__(self, vec: List[List[int]]):
        self.vec = vec
        self.row = 0
        self.column = 0
        self._skip_empty_rows()

    def _skip_empty_rows(self):
        while self.row < len(self.vec) and self.column >= len(self.vec[self.row]):
            self.row += 1
            self.column = 0

    def next(self) -> int:
        value = self.vec[self.row][self.column]
        self.column += 1
        self._skip_empty_rows()
        return value

    def hasNext(self) -> bool:
        self._skip_empty_rows()
        return self.row < len(self.vec)
```

## Dry run 1

Input: `vec = [[1, 2], [], [3]]`

| Operation | `row` | `column` | Returned value / action |
|---|---:|---:|---|
| Initialize | 0 | 0 | Start at the first element |
| `next()` | 0 | 1 | Return 1 |
| `next()` | 2 | 0 | Return 2; skip the empty row |
| `next()` | 3 | 0 | Return 3; reach the end |
| `hasNext()` | 3 | 0 | Return `False` |

Result: iteration yields `1, 2, 3`.

## Dry run 2

Input: `vec = [[], [7]]`

| Operation | `row` | `column` | Result |
|---|---:|---:|---|
| Initialize | 1 | 0 | Skip the empty first row |
| `hasNext()` | 1 | 0 | `True` |
| `next()` | 2 | 0 | Return 7 |
| `hasNext()` | 2 | 0 | `False` |

Result: iteration yields `7`.

## Dry run 3

Input: `vec = [[], []]`

| Operation | `row` | `column` | Result |
|---|---:|---:|---|
| Initialize | 2 | 0 | Skip both empty rows |
| `hasNext()` | 2 | 0 | `False` |

Result: no values.

## Time and space complexity

- **Time:** `O(1)` amortized per `next()` or `hasNext()` call; each empty row is skipped once.
- **Space:** `O(1)` extra space, retaining a reference to the input vector.

## Intuition

Store the current row and column rather than flattening the vector. Normalize the pointer by skipping exhausted or empty rows before reading a value and before reporting whether more values remain.

## Fully commented solution

```python
from typing import List

class Vector2D:
    def __init__(self, vec: List[List[int]]):
        # Keep the source vector and the next unread location.
        self.vec = vec
        self.row = 0
        self.column = 0
        self._skip_empty_rows()

    def _skip_empty_rows(self):
        # Move to the first row that still has an unread element.
        while self.row < len(self.vec) and self.column >= len(self.vec[self.row]):
            self.row += 1
            self.column = 0

    def next(self) -> int:
        value = self.vec[self.row][self.column]
        self.column += 1
        self._skip_empty_rows()
        return value

    def hasNext(self) -> bool:
        self._skip_empty_rows()
        return self.row < len(self.vec)
```

# [253. Meeting Rooms II](https://leetcode.com/problems/meeting-rooms-ii/)

**Difficulty:** Medium  |  **Pattern:** Two sorted timelines / room allocation

## Problem statement

Given meeting intervals, return the minimum number of rooms required so that no overlapping meetings share a room. Meetings that end when another begins do not overlap.

## Examples

1. `intervals = [[0, 30], [5, 10], [15, 20]]` → `2`.
2. `intervals = [[7, 10], [2, 4]]` → `1`.
3. `intervals = []` → `0`.

## Python 3 signature

```python
class Solution:
    def minMeetingRooms(self, intervals: List[List[int]]) -> int:
```

## Interview-grade solution

```python
from typing import List

class Solution:
    def minMeetingRooms(self, intervals: List[List[int]]) -> int:
        starts = sorted(interval[0] for interval in intervals)
        ends = sorted(interval[1] for interval in intervals)
        start = end = 0
        rooms = 0

        while start < len(starts):
            if starts[start] < ends[end]:
                rooms += 1
                start += 1
            else:
                end += 1
                start += 1

        return rooms
```

## Dry run 1

Input: `intervals = [[0, 30], [5, 10], [15, 20]]`

| Stage / meeting | `start` | `end` | `rooms` | Action |
|---|---:|---:|---:|---|
| Initialize | 0 | 0 | 0 | `starts = [0, 5, 15]`, `ends = [10, 20, 30]` |
| Start 0 vs end 10 | 1 | 0 | 1 | Need a room |
| Start 5 vs end 10 | 2 | 0 | 2 | Need a second room |
| Start 15 vs end 10 | 3 | 1 | 2 | A room is free; reuse it |

Result: `2`

## Dry run 2

Input: `intervals = [[7, 10], [2, 4]]`

| Stage / meeting | `start` | `end` | `rooms` | Action |
|---|---:|---:|---:|---|
| Initialize | 0 | 0 | 0 | `starts = [2, 7]`, `ends = [4, 10]` |
| Start 2 vs end 4 | 1 | 0 | 1 | Allocate one room |
| Start 7 vs end 4 | 2 | 1 | 1 | Reuse the room after the earlier meeting ends |

Result: `1`

## Dry run 3

Input: `intervals = []`

| Stage | `starts` | `ends` | `rooms` |
|---|---|---|---:|
| Initialize | `[]` | `[]` | 0 |
| Scan | `[]` | `[]` | The loop is skipped |

Result: `0`

## Time and space complexity

- **Time:** `O(n log n)` for sorting start and end times, followed by an `O(n)` scan.
- **Space:** `O(n)` for the two sorted time arrays.

## Intuition

Sort meeting start and end times independently. If the next start is before the earliest end, all allocated rooms are occupied and one more is needed; otherwise, reuse a room that has become free.

## Fully commented solution

```python
from typing import List

class Solution:
    def minMeetingRooms(self, intervals: List[List[int]]) -> int:
        # Independent sorted timelines expose the next start and earliest finish.
        starts = sorted(interval[0] for interval in intervals)
        ends = sorted(interval[1] for interval in intervals)
        start = end = 0
        rooms = 0

        while start < len(starts):
            if starts[start] < ends[end]:
                # The next meeting starts before any current room becomes available.
                rooms += 1
                start += 1
            else:
                # Reuse the room that finished first, then process the next meeting.
                end += 1
                start += 1

        return rooms
```

# [272. Closest Binary Search Tree Value II](https://leetcode.com/problems/closest-binary-search-tree-value-ii/)

**Difficulty:** Hard  |  **Pattern:** Inorder traversal / distance ranking

## Problem statement

Given a BST, a target value, and `k`, return the `k` node values with the smallest absolute difference from the target. Results may be in any order.

## Examples

1. BST values `[1, 2, 3, 4, 5]`, `target = 3.7`, `k = 2` → `[4, 3]`.
2. BST with only value `5`, `target = 4.8`, `k = 1` → `[5]`.
3. BST values `[1, 2, 3]`, `target = 2`, `k = 3` → `[1, 2, 3]`.

## Python 3 signature

```python
class Solution:
    def closestKValues(self, root: Optional[TreeNode], target: float, k: int) -> List[int]:
```

## Interview-grade solution

```python
from typing import List, Optional

class Solution:
    def closestKValues(self, root: Optional[TreeNode], target: float, k: int) -> List[int]:
        values = []

        def inorder(node):
            if not node:
                return
            inorder(node.left)
            values.append(node.val)
            inorder(node.right)

        inorder(root)
        values.sort(key=lambda value: abs(value - target))
        return values[:k]
```

## Dry run 1

Input: BST values `[1, 2, 3, 4, 5]`, `target = 3.7`, `k = 2`

| Stage | `values` | Action |
|---|---|---|
| Initialize | `[]` | Begin inorder traversal |
| Inorder | `[1, 2, 3, 4, 5]` | Collect BST values in sorted order |
| Rank by distance | `[4, 3, 5, 2, 1]` | Distances are `0.3, 0.7, 1.3, 1.7, 2.7` |
| Select | `[4, 3]` | Keep the first `k = 2` values |

Result: `[4, 3]`

## Dry run 2

Input: BST with only value `5`, `target = 4.8`, `k = 1`

| Stage | `values` | Action |
|---|---|---|
| Initialize | `[]` | Start traversal |
| Inorder | `[5]` | Visit the single node |
| Rank and select | `[5]` | Its distance is 0.2; return the first value |

Result: `[5]`

## Dry run 3

Input: BST values `[1, 2, 3]`, `target = 2`, `k = 3`

| Stage | `values` | Action |
|---|---|---|
| Inorder | `[1, 2, 3]` | Collect all node values |
| Rank by distance | `[2, 1, 3]` | Distances are 0, 1, 1 |
| Select | `[2, 1, 3]` | `k` equals the node count |

Result: `[2, 1, 3]`

## Time and space complexity

- **Time:** `O(n log n)` to traverse and sort all `n` values.
- **Space:** `O(n)` for stored values and the recursive traversal stack.

## Intuition

Inorder traversal lists BST values in sorted order, but this parent implementation then ranks every value by absolute distance to the target. Sorting those distances and taking the first `k` yields the requested values.

## Fully commented solution

```python
from typing import List, Optional

class Solution:
    def closestKValues(self, root: Optional[TreeNode], target: float, k: int) -> List[int]:
        values = []

        def inorder(node):
            if not node:
                return
            # Inorder traversal visits the BST's values in ascending order.
            inorder(node.left)
            values.append(node.val)
            inorder(node.right)

        inorder(root)
        # Rank the collected values by distance from the target.
        values.sort(key=lambda value: abs(value - target))
        return values[:k]
```

# [277. Find the Celebrity](https://leetcode.com/problems/find-the-celebrity/)

**Difficulty:** Medium  |  **Pattern:** Candidate elimination / verification

## Problem statement

Among `n` people, find the celebrity: someone who knows nobody else and is known by everybody else. Use the provided `knows(a, b)` API and return the celebrity's index, or `-1` if none exists.

## Examples

1. `n = 3`, person 1 is known by persons 0 and 2 and knows neither → `1`.
2. `n = 3`, no person satisfies both conditions → `-1`.
3. `n = 1` → `0`.

## Python 3 signature

```python
class Solution:
    def findCelebrity(self, n: int) -> int:
```

`knows(a, b)` is provided by the platform.

## Interview-grade solution

```python
class Solution:
    def findCelebrity(self, n: int) -> int:
        candidate = 0

        for person in range(1, n):
            if knows(candidate, person):
                candidate = person

        for person in range(n):
            if person == candidate:
                continue
            if knows(candidate, person) or not knows(person, candidate):
                return -1

        return candidate
```

## Dry run 1

Input: `n = 3`; person 1 is the celebrity

| Stage | `candidate` | `person` | API result / action |
|---|---:|---:|---|
| Initialize | 0 | - | Start with person 0 as candidate |
| Eliminate | 1 | 1 | `knows(0, 1)` is true; 0 cannot be celebrity |
| Eliminate | 1 | 2 | `knows(1, 2)` is false; keep 1 |
| Verify 0 | 1 | 0 | 1 does not know 0; 0 knows 1 |
| Verify 2 | 1 | 2 | 1 does not know 2; 2 knows 1 |

Result: `1`

## Dry run 2

Input: `n = 3`; `knows(0, 1) = False`, `knows(0, 2) = True`, `knows(2, 0) = True`

| Stage | `candidate` | `person` | Action |
|---|---:|---:|---|
| Initialize | 0 | - | Start with 0 |
| Eliminate | 0 | 1 | `knows(0, 1)` is false; retain 0 |
| Eliminate | 2 | 2 | `knows(0, 2)` is true; replace candidate with 2 |
| Verify 0 | 2 | 0 | Candidate 2 knows 0, so verification fails |

Result: `-1`

## Dry run 3

Input: `n = 1`

| Stage | `candidate` | Action |
|---|---:|---|
| Initialize | 0 | Only person is the candidate |
| Verify | 0 | No other people to disqualify or confirm against |

Result: `0`

## Time and space complexity

- **Time:** `O(n)` API calls across elimination and verification.
- **Space:** `O(1)` extra space.

## Intuition

If the current candidate knows someone, they cannot be the celebrity, so that person becomes the only remaining candidate. After one pass, verify the survivor's two required properties against everyone else.

## Fully commented solution

```python
class Solution:
    def findCelebrity(self, n: int) -> int:
        # A person known by the current candidate is the only possible replacement.
        candidate = 0

        for person in range(1, n):
            if knows(candidate, person):
                candidate = person

        # Elimination leaves one candidate; this pass checks both defining conditions.
        for person in range(n):
            if person == candidate:
                continue
            if knows(candidate, person) or not knows(person, candidate):
                return -1

        return candidate
```

# [295. Find Median from Data Stream](https://leetcode.com/problems/find-median-from-data-stream/)

**Difficulty:** Hard  |  **Pattern:** Two heaps / balanced halves

## Problem statement

Design a data structure that supports adding integers and returning the median of all values added so far. For an even count, return the average of the two middle values.

## Examples

1. `addNum(1)`, `addNum(2)`, `findMedian()` → `1.5`; then `addNum(3)`, `findMedian()` → `2.0`.
2. `addNum(5)`, `findMedian()` → `5`.
3. `addNum(2)`, `addNum(2)`, `findMedian()` → `2.0`.

## Python 3 signature

```python
class MedianFinder:
    def __init__(self) -> None:
    def addNum(self, num: int) -> None:
    def findMedian(self) -> float:
```

## Interview-grade solution

```python
import heapq

class MedianFinder:
    def __init__(self):
        self.lower = []
        self.upper = []

    def addNum(self, num: int) -> None:
        heapq.heappush(self.lower, -num)
        heapq.heappush(self.upper, -heapq.heappop(self.lower))

        if len(self.upper) > len(self.lower):
            heapq.heappush(self.lower, -heapq.heappop(self.upper))

    def findMedian(self) -> float:
        if len(self.lower) > len(self.upper):
            return -self.lower[0]
        return (-self.lower[0] + self.upper[0]) / 2
```

## Dry run 1

Operations: `addNum(1)`, `addNum(2)`, `findMedian()`, `addNum(3)`, `findMedian()`

| Operation | `lower` as negated values | `upper` | Median |
|---|---|---|---:|
| Initialize | `[]` | `[]` | - |
| `addNum(1)` | `[-1]` | `[]` | - |
| `addNum(2)` | `[-1]` | `[2]` | - |
| `findMedian()` | `[-1]` | `[2]` | 1.5 |
| `addNum(3)` | `[-2, -1]` | `[3]` | - |
| `findMedian()` | `[-2, -1]` | `[3]` | 2.0 |

Result: medians `1.5`, then `2.0`.

## Dry run 2

Operations: `addNum(5)`, `findMedian()`

| Operation | `lower` | `upper` | Median |
|---|---|---|---:|
| Initialize | `[]` | `[]` | - |
| Add 5 | `[-5]` | `[]` | - |
| Find | `[-5]` | `[]` | 5 |

Result: `5`

## Dry run 3

Operations: `addNum(2)`, `addNum(2)`, `findMedian()`

| Operation | `lower` | `upper` | Median |
|---|---|---|---:|
| Initialize | `[]` | `[]` | - |
| Add first 2 | `[-2]` | `[]` | - |
| Add second 2 | `[-2]` | `[2]` | - |
| Find | `[-2]` | `[2]` | 2.0 |

Result: `2.0`

## Time and space complexity

- **Time:** `O(log n)` per insertion; `O(1)` per median query.
- **Space:** `O(n)` for the two heaps.

## Intuition

Keep the lower half in a max-heap (represented by negated values) and the upper half in a min-heap. Balance their sizes so the lower heap has either the same number of values or one extra; the heap roots then provide the middle value(s).

## Fully commented solution

```python
import heapq

class MedianFinder:
    def __init__(self):
        # Negated values make lower behave as a max-heap; upper is a min-heap.
        self.lower = []
        self.upper = []

    def addNum(self, num: int) -> None:
        # Route the new value through lower, then move its largest value to upper.
        heapq.heappush(self.lower, -num)
        heapq.heappush(self.upper, -heapq.heappop(self.lower))

        # Restore the size invariant: lower has the same size or one extra value.
        if len(self.upper) > len(self.lower):
            heapq.heappush(self.lower, -heapq.heappop(self.upper))

    def findMedian(self) -> float:
        if len(self.lower) > len(self.upper):
            return -self.lower[0]
        return (-self.lower[0] + self.upper[0]) / 2
```

# [321. Create Maximum Number](https://leetcode.com/problems/create-maximum-number/)

**Difficulty:** Hard  |  **Pattern:** Greedy subsequences / lexicographic merge

## Problem statement

Given two digit arrays and `k`, choose `k` digits total while preserving the relative order of chosen digits from each array. Merge them to form the lexicographically largest possible number and return its digits.

## Examples

1. `nums1 = [3, 4, 6, 5]`, `nums2 = [9, 1, 2, 5, 8, 3]`, `k = 5` → `[9, 8, 6, 5, 3]`.
2. `nums1 = [3, 4]`, `nums2 = [6, 5]`, `k = 3` → `[6, 5, 4]`.
3. `nums1 = [6, 7]`, `nums2 = [6, 0, 4]`, `k = 5` → `[6, 7, 6, 0, 4]`.

## Python 3 signature

```python
class Solution:
    def maxNumber(self, nums1: List[int], nums2: List[int], k: int) -> List[int]:
```

## Interview-grade solution

```python
from typing import List

class Solution:
    def maxNumber(self, nums1: List[int], nums2: List[int], k: int) -> List[int]:
        best = []

        for take in range(max(0, k - len(nums2)), min(k, len(nums1)) + 1):
            first = self.pick(nums1, take)
            second = self.pick(nums2, k - take)
            candidate = self.merge(first, second)
            best = max(best, candidate)

        return best

    def pick(self, nums: List[int], length: int) -> List[int]:
        drop = len(nums) - length
        stack = []
        for value in nums:
            while drop and stack and stack[-1] < value:
                stack.pop()
                drop -= 1
            stack.append(value)
        return stack[:length]

    def merge(self, first: List[int], second: List[int]) -> List[int]:
        result = []
        while first or second:
            if first > second:
                result.append(first.pop(0))
            else:
                result.append(second.pop(0))
        return result
```

## Dry run 1

Input: `nums1 = [3, 4]`, `nums2 = [6, 5]`, `k = 3`

| `take` from `nums1` | `first` picked | `second` picked | Merged candidate | `best` |
|---:|---|---|---|---|
| - | - | - | - | `[]` |
| 1 | `[4]` | `[6, 5]` | `[6, 5, 4]` | `[6, 5, 4]` |
| 2 | `[3, 4]` | `[6]` | `[6, 3, 4]` | `[6, 5, 4]` |

Result: `[6, 5, 4]`

## Dry run 2

Input: `nums1 = [6, 7]`, `nums2 = [6, 0, 4]`, `k = 5`

| Stage | `first` | `second` | Result / action |
|---|---|---|---|
| Choose split | `[6, 7]` | `[6, 0, 4]` | Take all digits because `k` equals total length |
| Compare suffixes | `[6, 7]` | `[6, 0, 4]` | Equal leading 6s; `[6, 7]` is larger, so take from `first` |
| Continue merge | `[7]` | `[6, 0, 4]` | Take 7, then append the remaining second suffix |

Result: `[6, 7, 6, 0, 4]`

## Dry run 3

Input: `nums1 = [9, 1]`, `nums2 = [2, 5]`, `k = 2`

| `take` from `nums1` | `first` picked | `second` picked | Candidate |
|---:|---|---|---|
| 0 | `[]` | `[2, 5]` | `[2, 5]` |
| 1 | `[9]` | `[5]` | `[9, 5]` |
| 2 | `[9, 1]` | `[]` | `[9, 1]` |

Result: `[9, 5]`

## Time and space complexity

- **Time:** `O(k(m + n) + k^3)` with this parent implementation; it tries up to `k + 1` splits, and `merge` uses front removals that can cost `O(k^2)` per split.
- **Space:** `O(m + n + k)` for picked subsequences, stacks, and candidate/result lists.

## Intuition

Try each feasible division of the `k` selected digits between the two arrays. For each side, a monotonic stack chooses its lexicographically largest subsequence of the required length. Then repeatedly take from the lexicographically larger remaining suffix so the merged sequence is maximized.

## Fully commented solution

```python
from typing import List

class Solution:
    def maxNumber(self, nums1: List[int], nums2: List[int], k: int) -> List[int]:
        best = []

        # Every valid split takes some digits from each source while totaling k.
        for take in range(max(0, k - len(nums2)), min(k, len(nums1)) + 1):
            first = self.pick(nums1, take)
            second = self.pick(nums2, k - take)
            candidate = self.merge(first, second)
            best = max(best, candidate)

        return best

    def pick(self, nums: List[int], length: int) -> List[int]:
        # Drop smaller preceding digits when enough later digits remain to fill the subsequence.
        drop = len(nums) - length
        stack = []
        for value in nums:
            while drop and stack and stack[-1] < value:
                stack.pop()
                drop -= 1
            stack.append(value)
        return stack[:length]

    def merge(self, first: List[int], second: List[int]) -> List[int]:
        result = []
        while first or second:
            # Compare remaining suffixes, not only their first digits, to break ties correctly.
            if first > second:
                result.append(first.pop(0))
            else:
                result.append(second.pop(0))
        return result
```

# [360. Sort Transformed Array](https://leetcode.com/problems/sort-transformed-array/)

**Difficulty:** Medium  |  **Pattern:** Sorted endpoints / quadratic transformation

## Problem statement

Given a sorted array and coefficients `a`, `b`, and `c`, transform every value using `a*x^2 + b*x + c` and return the transformed values in sorted order.

## Examples

1. `nums = [-4, -2, 2, 4]`, `a = 1`, `b = 3`, `c = 5` → `[3, 9, 15, 33]`.
2. `nums = [-4, -2, 2, 4]`, `a = -1`, `b = 0`, `c = 0` → `[-16, -16, -4, -4]`.
3. `nums = []`, `a = 1`, `b = 0`, `c = 0` → `[]`.

## Python 3 signature

```python
class Solution:
    def sortTransformedArray(self, nums: List[int], a: int, b: int, c: int) -> List[int]:
```

## Interview-grade solution

```python
from typing import List

class Solution:
    def sortTransformedArray(self, nums: List[int], a: int, b: int, c: int) -> List[int]:
        def transform(value):
            return a * value * value + b * value + c

        result = [0] * len(nums)
        left, right = 0, len(nums) - 1

        if a >= 0:
            index = len(nums) - 1
            while left <= right:
                left_value = transform(nums[left])
                right_value = transform(nums[right])
                if left_value > right_value:
                    result[index] = left_value
                    left += 1
                else:
                    result[index] = right_value
                    right -= 1
                index -= 1
        else:
            index = 0
            while left <= right:
                left_value = transform(nums[left])
                right_value = transform(nums[right])
                if left_value < right_value:
                    result[index] = left_value
                    left += 1
                else:
                    result[index] = right_value
                    right -= 1
                index += 1

        return result
```

## Dry run 1

Input: `nums = [-4, -2, 2, 4]`, `a = 1`, `b = 3`, `c = 5`

| `left` | `right` | Transformed endpoints | Write position | `result` |
|---:|---:|---|---:|---|
| - | - | - | - | Initialize `[0, 0, 0, 0]` |
| 0 | 3 | 9, 33 | 3 | `[0, 0, 0, 33]` |
| 0 | 2 | 9, 15 | 2 | `[0, 0, 15, 33]` |
| 0 | 1 | 9, 3 | 1 | `[0, 9, 15, 33]` |
| 1 | 1 | 3, 3 | 0 | `[3, 9, 15, 33]` |

Result: `[3, 9, 15, 33]`

## Dry run 2

Input: `nums = [-4, -2, 2, 4]`, `a = -1`, `b = 0`, `c = 0`

| `left` | `right` | Transformed endpoints | Write position | `result` |
|---:|---:|---|---:|---|
| - | - | - | - | Initialize `[0, 0, 0, 0]` |
| 0 | 3 | -16, -16 | 0 | `[-16, 0, 0, 0]` |
| 0 | 2 | -16, -4 | 1 | `[-16, -16, 0, 0]` |
| 1 | 2 | -4, -4 | 2 | `[-16, -16, -4, 0]` |
| 1 | 1 | -4, -4 | 3 | `[-16, -16, -4, -4]` |

Result: `[-16, -16, -4, -4]`

## Dry run 3

Input: `nums = []`, `a = 1`, `b = 0`, `c = 0`

| Stage | `left` | `right` | `result` | Action |
|---|---:|---:|---|---|
| Initialize | 0 | -1 | `[]` | Both loops are skipped |

Result: `[]`

## Time and space complexity

- **Time:** `O(n)`; each endpoint is transformed and consumed once.
- **Space:** `O(n)` for the result array.

## Intuition

For a quadratic, transformed values at the ends are the extreme candidates. If `a >= 0`, take the larger endpoint and fill the result from right to left; if `a < 0`, take the smaller endpoint and fill from left to right.

## Fully commented solution

```python
from typing import List

class Solution:
    def sortTransformedArray(self, nums: List[int], a: int, b: int, c: int) -> List[int]:
        def transform(value):
            return a * value * value + b * value + c

        # Allocate the output once; endpoint choices fill it from the correct side.
        result = [0] * len(nums)
        left, right = 0, len(nums) - 1

        if a >= 0:
            # An upward-opening parabola has its largest transformed values at the ends.
            index = len(nums) - 1
            while left <= right:
                left_value = transform(nums[left])
                right_value = transform(nums[right])
                if left_value > right_value:
                    result[index] = left_value
                    left += 1
                else:
                    result[index] = right_value
                    right -= 1
                index -= 1
        else:
            # A downward-opening parabola has its smallest transformed values at the ends.
            index = 0
            while left <= right:
                left_value = transform(nums[left])
                right_value = transform(nums[right])
                if left_value < right_value:
                    result[index] = left_value
                    left += 1
                else:
                    result[index] = right_value
                    right -= 1
                index += 1

        return result
```

# [392. Is Subsequence](https://leetcode.com/problems/is-subsequence/)

**Difficulty:** Easy  |  **Pattern:** Greedy subsequence pointer

## Problem statement

Return whether `s` is a subsequence of `t`: the characters of `s` must appear in `t` in order, but need not be adjacent.

## Examples

1. `s = "abc"`, `t = "ahbgdc"` → `True`.
2. `s = "axc"`, `t = "ahbgdc"` → `False`.
3. `s = ""`, `t = "anything"` → `True`.

## Python 3 signature

```python
class Solution:
    def isSubsequence(self, s: str, t: str) -> bool:
```

## Interview-grade solution

```python
class Solution:
    def isSubsequence(self, s: str, t: str) -> bool:
        i = 0
        for character in t:
            if i < len(s) and s[i] == character:
                i += 1
        return i == len(s)
```

## Dry run 1

Input: `s = "abc"`, `t = "ahbgdc"`

| `character` from `t` | `i` after update | Action |
|---|---:|---|
| - | 0 | Initialize the next required index in `s` |
| `a` | 1 | Match `s[0]` |
| `h` | 1 | Not the next required character |
| `b` | 2 | Match `s[1]` |
| `g` | 2 | Not the next required character |
| `d` | 2 | Not the next required character |
| `c` | 3 | Match `s[2]`; all of `s` was found |

Result: `True`

## Dry run 2

Input: `s = "axc"`, `t = "ahbgdc"`

| `character` from `t` | Next required `s[i]` | `i` after update |
|---|---|---:|
| - | `a` | 0 |
| `a` | `x` | 1 |
| `h` | `x` | 1 |
| `b` | `x` | 1 |
| `g` | `x` | 1 |
| `d` | `x` | 1 |
| `c` | `x` | 1 |

Result: `False`

## Dry run 3

Input: `s = ""`, `t = "anything"`

| Stage | `i` | Action |
|---|---:|---|
| Initialize | 0 | Empty `s` already has all of its characters matched |
| Return | 0 | `i == len(s)` |

Result: `True`

## Time and space complexity

- **Time:** `O(n)` for `n = len(t)`.
- **Space:** `O(1)` extra space.

## Intuition

Scan `t` once and advance the pointer in `s` only when the next required character appears. If the pointer reaches the end of `s`, every character was matched in order.

## Fully commented solution

```python
class Solution:
    def isSubsequence(self, s: str, t: str) -> bool:
        # i always points to the next character that must be matched in s.
        i = 0
        for character in t:
            if i < len(s) and s[i] == character:
                i += 1
        return i == len(s)
```

# [408. Valid Word Abbreviation](https://leetcode.com/problems/valid-word-abbreviation/)

**Difficulty:** Easy  |  **Pattern:** Two-pointer parsing / numeric skips

## Problem statement

Determine whether `abbr` is a valid abbreviation of `word`. Letters must match literally; each positive integer in `abbr` skips that many characters in `word`. Numbers cannot have leading zeros.

## Examples

1. `word = "internationalization"`, `abbr = "i12iz4n"` → `True`.
2. `word = "apple"`, `abbr = "a2e"` → `False`.
3. `word = "a"`, `abbr = "01"` → `False`.

## Python 3 signature

```python
class Solution:
    def validWordAbbreviation(self, word: str, abbr: str) -> bool:
```

## Interview-grade solution

```python
class Solution:
    def validWordAbbreviation(self, word: str, abbr: str) -> bool:
        word_index = 0
        abbr_index = 0

        while word_index < len(word) and abbr_index < len(abbr):
            if abbr[abbr_index].isalpha():
                if word[word_index] != abbr[abbr_index]:
                    return False
                word_index += 1
                abbr_index += 1
                continue

            if abbr[abbr_index] == '0':
                return False

            number = 0
            while abbr_index < len(abbr) and abbr[abbr_index].isdigit():
                number = number * 10 + int(abbr[abbr_index])
                abbr_index += 1
            word_index += number

        return word_index == len(word) and abbr_index == len(abbr)
```

## Dry run 1

Input: `word = "internationalization"`, `abbr = "i12iz4n"`

| Stage | `word_index` | `abbr_index` | Action |
|---|---:|---:|---|
| Initialize | 0 | 0 | Both pointers start at the beginning |
| Match `i` | 1 | 1 | Literal matches |
| Parse `12` | 13 | 3 | Skip 12 word characters |
| Match `i` | 14 | 4 | Literal matches |
| Match `z` | 15 | 5 | Literal matches |
| Parse `4` | 19 | 6 | Skip four characters |
| Match `n` | 20 | 7 | Both pointers reach their ends |

Result: `True`

## Dry run 2

Input: `word = "apple"`, `abbr = "a2e"`

| Stage | `word_index` | `abbr_index` | Action |
|---|---:|---:|---|
| Initialize | 0 | 0 | Start at both beginnings |
| Match `a` | 1 | 1 | Literal matches |
| Parse `2` | 3 | 2 | Skip `p`, `p` |
| Compare `l` with `e` | 3 | 2 | Mismatch; return `False` |

Result: `False`

## Dry run 3

Input: `word = "a"`, `abbr = "01"`

| Stage | `word_index` | `abbr_index` | Action |
|---|---:|---:|---|
| Initialize | 0 | 0 | Both pointers start at the beginning |
| Check leading digit | 0 | 0 | A numeric token beginning with `0` is invalid |

Result: `False`

## Time and space complexity

- **Time:** `O(n + m)` for `n = len(word)` and `m = len(abbr)`.
- **Space:** `O(1)` extra space.

## Intuition

Use one pointer for each string. Match letters directly; when a digit starts, parse the entire number and advance the word pointer by that amount. Leading zeroes are rejected because abbreviations must use positive skip counts without leading zeros.

## Fully commented solution

```python
class Solution:
    def validWordAbbreviation(self, word: str, abbr: str) -> bool:
        # Track the next unread position in each input.
        word_index = 0
        abbr_index = 0

        while word_index < len(word) and abbr_index < len(abbr):
            if abbr[abbr_index].isalpha():
                if word[word_index] != abbr[abbr_index]:
                    return False
                word_index += 1
                abbr_index += 1
                continue

            # A zero cannot begin a positive skip count.
            if abbr[abbr_index] == '0':
                return False

            # Read a whole multi-digit skip value before moving through the word.
            number = 0
            while abbr_index < len(abbr) and abbr[abbr_index].isdigit():
                number = number * 10 + int(abbr[abbr_index])
                abbr_index += 1
            word_index += number

        # Both inputs must be consumed exactly; an overlong skip fails this check.
        return word_index == len(word) and abbr_index == len(abbr)
```

## Backlog: needs parent solution review

- [611. Valid Triangle Number](https://leetcode.com/problems/valid-triangle-number/) - The parent implementation appears to undercount. For `[2, 2, 3, 4]`, it counts `2`, but there are `3` valid index triplets. Holding off on copying this solution until the parent source is reviewed.
- [315. Count of Smaller Numbers After Self](https://leetcode.com/problems/count-of-smaller-numbers-after-self/) - The parent merge step increments `counts[indexes[j]]` when a right-side value precedes left-side values. This counts smaller values before that right-side element rather than smaller values after each original index; for `[5, 2, 6, 1]` it does not produce the expected `[2, 1, 1, 0]`. Holding off on copying this implementation until the parent source is reviewed.
