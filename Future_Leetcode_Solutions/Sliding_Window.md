# [643. Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/)

**Difficulty:** Easy  |  **Pattern:** Fixed-size sliding window

## Problem statement

Given an integer array and an integer `k`, find the contiguous subarray of exactly `k` elements with the largest average. Return that average as a floating-point value.

## Examples

1. `nums = [1, 12, -5, -6, 50, 3]`, `k = 4` → `12.75`.
2. `nums = [5]`, `k = 1` → `5.0`.

## Python 3 signature

```python
class Solution:
    def findMaxAverage(self, nums: List[int], k: int) -> float:
```

## Interview-grade solution

```python
class Solution:
    def findMaxAverage(self, nums: list[int], k: int) -> float:
        window_sum = sum(nums[:k])
        best_sum = window_sum

        for right in range(k, len(nums)):
            window_sum += nums[right] - nums[right - k]
            best_sum = max(best_sum, window_sum)

        return best_sum / k
```

## Dry run 1

Input: `nums = [1, 12, -5, -6, 50, 3]`, `k = 4`

| `right` | Incoming | Outgoing | `window_sum` | `best_sum` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | 2 | 2 | Initialize from first window `[1, 12, -5, -6]` |
| 4 | 50 | 1 | 51 | 51 | Add incoming `50`, remove outgoing `1` |
| 5 | 3 | 12 | 42 | 51 | Add incoming `3`, remove outgoing `12` |
| Return | - | - | - | 51 | Divide best sum by `k`: `51 / 4 = 12.75` |

Result: `12.75`

## Dry run 2

Input: `nums = [5]`, `k = 1`

| `right` | Incoming | Outgoing | `window_sum` | `best_sum` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | 5 | 5 | The only window contains `5` |
| Return | - | - | - | 5 | Divide by 1 |

Result: `5.0`

## Dry run 3

Input: `nums = [-1, -12, -5, -6, -3]`, `k = 2`

| `right` | Incoming | Outgoing | `window_sum` | `best_sum` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | -13 | -13 | Initialize from `[-1, -12]` |
| 2 | -5 | -1 | -16 | -13 | Slide to `[-12, -5]`; keep the best sum |
| 3 | -6 | -12 | -11 | -13 | Slide to `[-5, -6]`; keep the best sum |
| 4 | -3 | -5 | -9 | -9 | Slide to `[-6, -3]`; update the best sum |
| Return | - | - | - | -9 | Divide by `k`: `-9 / 2 = -4.5` |

Result: `-4.5`

## Time and space complexity

- **Time:** `O(n)`; initialize the first window, then update each next window in constant time.
- **Space:** `O(1)` extra space.

## Intuition

Recomputing each length-`k` sum would repeat most additions and cost `O(nk)`. Instead, maintain the current window sum: when it slides right, add the incoming element and subtract the outgoing one. Track the maximum sum and divide by `k` once at the end.

## Fully commented solution

```python
class Solution:
    def findMaxAverage(self, nums: list[int], k: int) -> float:
        # Start with the first complete window so every candidate has the required size.
        window_sum = sum(nums[:k])
        # Keep the largest window sum seen; average order is the same because k is fixed.
        best_sum = window_sum

        for right in range(k, len(nums)):
            # Slide one position: include the new right value and remove the old left value.
            window_sum += nums[right] - nums[right - k]
            best_sum = max(best_sum, window_sum)

        return best_sum / k
```
