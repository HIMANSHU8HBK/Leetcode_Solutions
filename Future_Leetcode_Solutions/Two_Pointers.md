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
