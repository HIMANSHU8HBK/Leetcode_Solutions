# 1. Two Sum

## Problem details

- **Link:** [LeetCode 1. Two Sum](https://leetcode.com/problems/two-sum/)
- **Difficulty:** Easy
- **Pattern:** Hash map / complement lookup

## Problem statement

Given an integer array and a target, return the indices of two distinct elements whose values add up to the target. Exactly one valid pair exists.

## Examples

1. `nums = [2, 7, 11, 15]`, `target = 9` → `[0, 1]` because `nums[0] + nums[1] = 9`.
2. `nums = [3, 3]`, `target = 6` → `[0, 1]`; the equal values are at different indices.

## Python 3 signature

```python
def twoSum(self, nums: List[int], target: int) -> List[int]:
```

## Interview-grade solution

```python
from typing import List


class Solution:
    def twoSum(self, nums: List[int], target: int) -> List[int]:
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
