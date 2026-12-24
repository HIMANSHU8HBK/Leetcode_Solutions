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

| Index `i` | Value | Needed complement | Map before lookup | Action |
|---:|---:|---:|---|---|
| 0 | 2 | 7 | `{}` | 7 is absent; store `2: 0` |
| 1 | 7 | 2 | `{2: 0}` | 2 is present; return `[0, 1]` |

## Dry run 2

Input: `nums = [3, 3]`, `target = 6`

| Index `i` | Value | Needed complement | Map before lookup | Action |
|---:|---:|---:|---|---|
| 0 | 3 | 3 | `{}` | 3 is absent; store `3: 0` |
| 1 | 3 | 3 | `{3: 0}` | The earlier 3 is at index 0; return `[0, 1]` |

## Time and space complexity

- **Time:** `O(n)` average, with one hash-map lookup per element.
- **Space:** `O(n)` in the worst case for the stored values.

## Intuition

For each value `x`, its partner must be `target - x`. A map lets us check in average `O(1)` time whether that complement appeared earlier. Looking up before inserting guarantees the two indices are distinct. Brute force checks every pair in `O(n^2)` time; this single pass reduces the time to `O(n)`.
