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

# [1456. Maximum Number of Vowels in a Substring of Given Length](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/)

**Difficulty:** Medium  |  **Pattern:** Fixed-size sliding window / vowel count

## Problem statement

Given a lowercase string and an integer `k`, return the maximum number of vowels in any contiguous substring of length `k`. Vowels are `a`, `e`, `i`, `o`, and `u`.

## Examples

1. `s = "abciiidef"`, `k = 3` → `3`.
2. `s = "aeiou"`, `k = 2` → `2`.

## Python 3 signature

```python
class Solution:
    def maxVowels(self, s: str, k: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def maxVowels(self, s: str, k: int) -> int:
        vowels = set('aeiou')
        current = sum(character in vowels for character in s[:k])
        best = current

        for right in range(k, len(s)):
            if s[right - k] in vowels:
                current -= 1
            if s[right] in vowels:
                current += 1
            best = max(best, current)

        return best
```

## Dry run 1

Input: `s = "abciiidef"`, `k = 3`

| `right` | Incoming | Outgoing | `current` | `best` | Window / action |
|---:|---|---|---:|---:|---|
| - | - | - | 1 | 1 | Initialize from `"abc"`; only `a` is a vowel |
| 3 | `i` | `a` | 1 | 1 | Add `i`, remove `a`; window `"bci"` |
| 4 | `i` | `b` | 2 | 2 | Add `i`; outgoing `b` is not a vowel; window `"cii"` |
| 5 | `i` | `c` | 3 | 3 | Add `i`; outgoing `c` is not a vowel; window `"iii"` |
| 6 | `d` | `i` | 2 | 3 | Remove outgoing vowel `i`; window `"iid"` |
| 7 | `e` | `i` | 2 | 3 | Add and remove one vowel; window `"ide"` |
| 8 | `f` | `i` | 1 | 3 | Remove outgoing vowel `i`; window `"def"` |

Result: `3`

## Dry run 2

Input: `s = "aeiou"`, `k = 2`

| `right` | Incoming | Outgoing | `current` | `best` | Window / action |
|---:|---|---|---:|---:|---|
| - | - | - | 2 | 2 | Initialize from `"ae"` |
| 2 | `i` | `a` | 2 | 2 | Replace one vowel with another; window `"ei"` |
| 3 | `o` | `e` | 2 | 2 | Replace one vowel with another; window `"io"` |
| 4 | `u` | `i` | 2 | 2 | Replace one vowel with another; window `"ou"` |

Result: `2`

## Dry run 3

Input: `s = "rhythms"`, `k = 3`

| `right` | Incoming | Outgoing | `current` | `best` | Window / action |
|---:|---|---|---:|---:|---|
| - | - | - | 0 | 0 | Initialize from `"rhy"`; no vowels |
| 3 | `t` | `r` | 0 | 0 | Both are non-vowels |
| 4 | `h` | `h` | 0 | 0 | Both are non-vowels |
| 5 | `m` | `y` | 0 | 0 | Both are non-vowels |
| 6 | `s` | `t` | 0 | 0 | Both are non-vowels |

Result: `0`

## Time and space complexity

- **Time:** `O(n)`; each character enters and leaves the window at most once.
- **Space:** `O(1)` for the constant-size vowel set and counters.

## Intuition

Count vowels in the first length-`k` window, then slide one character at a time. Only the incoming and outgoing characters can change the count, so each update takes constant time. Track the largest count seen instead of recounting every substring.

## Fully commented solution

```python
class Solution:
    def maxVowels(self, s: str, k: int) -> int:
        # Store the fixed set of lowercase vowels used to update each window.
        vowels = set('aeiou')
        # Count the first complete window so every later window can be updated incrementally.
        current = sum(character in vowels for character in s[:k])
        # Preserve the largest vowel count seen among all fixed-size windows.
        best = current

        for right in range(k, len(s)):
            if s[right - k] in vowels:
                current -= 1
            if s[right] in vowels:
                current += 1
            best = max(best, current)

        return best
```

# [1343. Number of Sub-arrays of Size K and Average Greater than or Equal to Threshold](https://leetcode.com/problems/number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold/)

**Difficulty:** Medium  |  **Pattern:** Fixed-size sliding window / threshold comparison

## Problem statement

Count contiguous subarrays of exactly `k` elements whose average is at least `threshold`. Return the number of qualifying subarrays.

## Examples

1. `arr = [2, 2, 2, 2, 5, 5, 5, 8]`, `k = 3`, `threshold = 4` → `3`.
2. `arr = [1, 1, 1]`, `k = 2`, `threshold = 2` → `0`.

## Python 3 signature

```python
class Solution:
    def numOfSubarrays(self, arr: List[int], k: int, threshold: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def numOfSubarrays(self, arr: list[int], k: int, threshold: int) -> int:
        target_sum = k * threshold
        window_sum = sum(arr[:k])
        answer = int(window_sum >= target_sum)

        for right in range(k, len(arr)):
            window_sum += arr[right] - arr[right - k]
            if window_sum >= target_sum:
                answer += 1

        return answer
```

## Dry run 1

Input: `arr = [1, 2, 3, 4]`, `k = 2`, `threshold = 3`

| `right` | Incoming | Outgoing | `window_sum` | `answer` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | 3 | 0 | Initialize; `target_sum = 2 * 3 = 6`, first window is below it |
| 2 | 3 | 1 | 5 | 0 | Slide to `[2, 3]`; still below 6 |
| 3 | 4 | 2 | 7 | 1 | Slide to `[3, 4]`; sum reaches the threshold |

Result: `1`

## Dry run 2

Input: `arr = [5, 5, 5]`, `k = 2`, `threshold = 4`

| `right` | Incoming | Outgoing | `window_sum` | `answer` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | 10 | 1 | Initialize; `target_sum = 8`, first window qualifies |
| 2 | 5 | 5 | 10 | 2 | Next window also qualifies |

Result: `2`

## Dry run 3

Input: `arr = [1, 1, 1]`, `k = 2`, `threshold = 2`

| `right` | Incoming | Outgoing | `window_sum` | `answer` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | 2 | 0 | Initialize; `target_sum = 4`, first window does not qualify |
| 2 | 1 | 1 | 2 | 0 | Next window also remains below the threshold |

Result: `0`

## Time and space complexity

- **Time:** `O(n)`; each next window sum is updated in constant time.
- **Space:** `O(1)` extra space.

## Intuition

Because every candidate window has the same length `k`, its average is at least `threshold` exactly when its sum is at least `k * threshold`. Compare sums directly to avoid division. A running sum updates each window by adding the incoming value and subtracting the outgoing one.

## Fully commented solution

```python
class Solution:
    def numOfSubarrays(self, arr: list[int], k: int, threshold: int) -> int:
        # Convert the average requirement to an equivalent fixed-window sum requirement.
        target_sum = k * threshold
        # Initialize the sum of the first complete window.
        window_sum = sum(arr[:k])
        # Count the first window immediately if it meets the target.
        answer = int(window_sum >= target_sum)

        for right in range(k, len(arr)):
            # Slide the window by adding its new value and removing its old left value.
            window_sum += arr[right] - arr[right - k]
            if window_sum >= target_sum:
                answer += 1

        return answer
```

# [567. Permutation in String](https://leetcode.com/problems/permutation-in-string/)

**Difficulty:** Medium  |  **Pattern:** Fixed-size sliding window / matched frequencies

## Problem statement

Return `True` if some substring of `s2` is a permutation of `s1`; otherwise return `False`. The matching substring must have exactly the length and character counts of `s1`.

## Examples

1. `s1 = "ab"`, `s2 = "eidbaooo"` → `True`.
2. `s1 = "ab"`, `s2 = "eidboaoo"` → `False`.

## Python 3 signature

```python
class Solution:
    def checkInclusion(self, s1: str, s2: str) -> bool:
```

## Interview-grade solution

```python
from collections import Counter

class Solution:
    def checkInclusion(self, s1: str, s2: str) -> bool:
        if len(s1) > len(s2):
            return False

        need = Counter(s1)
        window = Counter()
        matched = 0
        left = 0

        for right, character in enumerate(s2):
            window[character] = window.get(character, 0) + 1
            if window[character] <= need[character]:
                matched += 1

            if right - left + 1 > len(s1):
                outgoing = s2[left]
                if window[outgoing] <= need[outgoing]:
                    matched -= 1
                window[outgoing] -= 1
                left += 1

            if matched == len(s1):
                return True

        return False
```

## Dry run 1

Input: `s1 = "ab"`, `s2 = "eidbaooo"`

| `right` | Added | `left` after shrink | `window` after iteration | `matched` | Action |
|---:|---|---:|---|---:|---|
| - | - | 0 | `{}` | 0 | Initialize `need = {'a': 1, 'b': 1}` |
| 0 | `e` | 0 | `{'e': 1}` | 0 | Add a character not needed by `s1` |
| 1 | `i` | 0 | `{'e': 1, 'i': 1}` | 0 | Window still has length 2 |
| 2 | `d` | 1 | `{'e': 0, 'i': 1, 'd': 1}` | 0 | Window is too long; remove outgoing `e` |
| 3 | `b` | 2 | `{'e': 0, 'i': 0, 'd': 1, 'b': 1}` | 1 | Add needed `b`; remove outgoing `i` |
| 4 | `a` | 3 | `{'e': 0, 'i': 0, 'd': 0, 'b': 1, 'a': 1}` | 2 | Add needed `a`; after shrinking, matched equals `len(s1)` |

Result: `True`

## Dry run 2

Input: `s1 = "ab"`, `s2 = "eidboaoo"`

| `right` | Added | `left` after shrink | `window` after iteration | `matched` | Action |
|---:|---|---:|---|---:|---|
| - | - | 0 | `{}` | 0 | Initialize `need = {'a': 1, 'b': 1}` |
| 0 | `e` | 0 | `{'e': 1}` | 0 | Add an unneeded character |
| 1 | `i` | 0 | `{'e': 1, 'i': 1}` | 0 | Window has length 2 |
| 2 | `d` | 1 | `{'e': 0, 'i': 1, 'd': 1}` | 0 | Remove outgoing `e` |
| 3 | `b` | 2 | `{'e': 0, 'i': 0, 'd': 1, 'b': 1}` | 1 | Match `b`; remove outgoing `i` |
| 4 | `o` | 3 | `{'e': 0, 'i': 0, 'd': 0, 'b': 1, 'o': 1}` | 1 | `o` is not needed; remove outgoing `d` |
| 5 | `a` | 4 | `{'e': 0, 'i': 0, 'd': 0, 'b': 0, 'o': 1, 'a': 1}` | 1 | Match `a`, then remove matched `b` |
| 6 | `o` | 5 | `{'e': 0, 'i': 0, 'd': 0, 'b': 0, 'o': 1, 'a': 1}` | 1 | Extra `o` enters; remove unneeded `o` |
| 7 | `o` | 6 | `{'e': 0, 'i': 0, 'd': 0, 'b': 0, 'o': 2, 'a': 0}` | 0 | Remove matched `a`; no window matches both needed counts |

Result: `False`

## Dry run 3

Input: `s1 = "a"`, `s2 = "a"`

| `right` | Added | `window` after iteration | `matched` | Action |
|---:|---|---|---:|---|
| - | - | `{}` | 0 | Initialize `need = {'a': 1}` |
| 0 | `a` | `{'a': 1}` | 1 | Character count matches; window length is 1, so return `True` |

Result: `True`

## Time and space complexity

- **Time:** `O(n)` average; each character enters and leaves the fixed-size window at most once.
- **Space:** `O(1)` for counters over the fixed lowercase English alphabet.

## Intuition

Maintain a window no longer than `len(s1)` and count how many characters are currently matched against `s1`'s required frequencies. Adding a needed character increases `matched` only while its count does not exceed the requirement; removing a character decreases it only when that outgoing occurrence was contributing to a match. A full-size window with `matched == len(s1)` has exactly the required multiset.

## Fully commented solution

```python
from collections import Counter

class Solution:
    def checkInclusion(self, s1: str, s2: str) -> bool:
        if len(s1) > len(s2):
            return False

        # Store the required frequency of every character from the shorter string.
        need = Counter(s1)
        # Track frequencies in the current window without comparing full maps each step.
        window = Counter()
        # Count characters that currently contribute toward their required frequencies.
        matched = 0
        # Keep the window's left boundary so its size never exceeds len(s1).
        left = 0

        for right, character in enumerate(s2):
            window[character] = window.get(character, 0) + 1
            if window[character] <= need[character]:
                matched += 1

            if right - left + 1 > len(s1):
                outgoing = s2[left]
                if window[outgoing] <= need[outgoing]:
                    matched -= 1
                window[outgoing] -= 1
                left += 1

            if matched == len(s1):
                return True

        return False
```

# [438. Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/)

**Difficulty:** Medium  |  **Pattern:** Fixed-size sliding window / frequency map

## Problem statement

Return every starting index in `s` where a substring is an anagram of `p`. The answer indices may be returned in any order; each matching start must appear once.

## Examples

1. `s = "cbaebabacd"`, `p = "abc"` → `[0, 6]`.
2. `s = "abab"`, `p = "ab"` → `[0, 1, 2]`.

## Python 3 signature

```python
class Solution:
    def findAnagrams(self, s: str, p: str) -> List[int]:
```

## Interview-grade solution

```python
from collections import Counter

class Solution:
    def findAnagrams(self, s: str, p: str) -> list[int]:
        if len(p) > len(s):
            return []

        need = Counter(p)
        window = Counter(s[:len(p)])
        result = []

        if window == need:
            result.append(0)

        for right in range(len(p), len(s)):
            window[s[right]] += 1
            outgoing = s[right - len(p)]
            window[outgoing] -= 1
            if window[outgoing] == 0:
                del window[outgoing]
            if window == need:
                result.append(right - len(p) + 1)

        return result
```

## Dry run 1

Input: `s = "cbaebabacd"`, `p = "abc"`

| `right` | Incoming | `window` after update | `result` | Action |
|---:|---|---|---|---|
| - | - | `{'c': 1, 'b': 1, 'a': 1}` | `[0]` | Initialize first window; it matches `need = {'a': 1, 'b': 1, 'c': 1}` |
| 3 | `e` | `{'a': 1, 'b': 1, 'e': 1}` | `[0]` | Add `e`, remove outgoing `c`; not an anagram |
| 4 | `b` | `{'a': 1, 'b': 1, 'e': 1}` | `[0]` | Add then remove `b`; counts still differ from `need` |
| 5 | `a` | `{'a': 1, 'b': 1, 'e': 1}` | `[0]` | Add then remove `a`; no match |
| 6 | `b` | `{'a': 1, 'b': 2}` | `[0]` | Add `b`, remove outgoing `e`; no match |
| 7 | `a` | `{'a': 2, 'b': 1}` | `[0]` | Add `a`, remove outgoing `b`; no match |
| 8 | `c` | `{'a': 1, 'b': 1, 'c': 1}` | `[0, 6]` | Add `c`, remove outgoing `a`; counts match |

Result: `[0, 6]`

## Dry run 2

Input: `s = "abab"`, `p = "ab"`

| `right` | Incoming | `window` after update | `result` | Action |
|---:|---|---|---|---|
| - | - | `{'a': 1, 'b': 1}` | `[0]` | Initial length-2 window is an anagram |
| 2 | `a` | `{'a': 1, 'b': 1}` | `[0, 1]` | Add `a`, remove outgoing `a`; next window also matches |
| 3 | `b` | `{'a': 1, 'b': 1}` | `[0, 1, 2]` | Add `b`, remove outgoing `b`; next window also matches |

Result: `[0, 1, 2]`

## Dry run 3

Input: `s = "a"`, `p = "ab"`

| `s` | `p` | Action / value |
|---|---|---|
| `"a"` | `"ab"` | Pattern is longer than the text; return `[]` immediately |

Result: `[]`

## Time and space complexity

- **Time:** `O(n)` for a fixed lowercase alphabet; each step updates a constant-size frequency map.
- **Space:** `O(1)` for the two frequency maps over the fixed alphabet, excluding result indices.

## Intuition

An anagram must have the same character counts as `p`, and every candidate window has exactly `len(p)` characters. Initialize one frequency map, then slide by adding one character and removing one. Compare the updated counts with `need`; matching maps identify a starting index.

## Fully commented solution

```python
from collections import Counter

class Solution:
    def findAnagrams(self, s: str, p: str) -> list[int]:
        if len(p) > len(s):
            return []

        # Frequency map for the exact character multiset every valid window must match.
        need = Counter(p)
        # Start with the first complete window so its counts can be checked immediately.
        window = Counter(s[:len(p)])
        # Store every starting index whose window has the required frequencies.
        result = []

        if window == need:
            result.append(0)

        for right in range(len(p), len(s)):
            window[s[right]] += 1
            outgoing = s[right - len(p)]
            window[outgoing] -= 1
            if window[outgoing] == 0:
                del window[outgoing]
            if window == need:
                result.append(right - len(p) + 1)

        return result
```

# [1052. Grumpy Bookstore Owner](https://leetcode.com/problems/grumpy-bookstore-owner/)

**Difficulty:** Medium  |  **Pattern:** Fixed-size sliding window / maximize recoverable value

## Problem statement

Given the number of customers each minute and whether the owner is grumpy, calculate the maximum customers that can be satisfied by choosing one contiguous `minutes`-long interval during which the owner suppresses their grumpiness. Customers already satisfied outside the interval still count.

## Examples

1. `customers = [1, 0, 1, 2, 1, 1, 7, 5]`, `grumpy = [0, 1, 0, 1, 0, 1, 0, 1]`, `minutes = 3` → `16`.
2. `customers = [1]`, `grumpy = [0]`, `minutes = 1` → `1`.

## Python 3 signature

```python
class Solution:
    def maxSatisfied(self, customers: List[int], grumpy: List[int], minutes: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def maxSatisfied(self, customers: list[int], grumpy: list[int], minutes: int) -> int:
        baseline = sum(customers[i] for i in range(len(customers)) if grumpy[i] == 0)
        recovered = sum(customers[i] for i in range(minutes) if grumpy[i] == 1)
        best_recovered = recovered

        for right in range(minutes, len(customers)):
            if grumpy[right] == 1:
                recovered += customers[right]
            if grumpy[right - minutes] == 1:
                recovered -= customers[right - minutes]
            best_recovered = max(best_recovered, recovered)

        return baseline + best_recovered
```

## Dry run 1

Input: `customers = [1, 0, 1, 2, 1, 1, 7, 5]`, `grumpy = [0, 1, 0, 1, 0, 1, 0, 1]`, `minutes = 3`

| `right` | Incoming recoverable | Outgoing recoverable | `recovered` | `best_recovered` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | 0 | 0 | Baseline is 10; initial window has no grumpy customers |
| 3 | 2 | 0 | 2 | 2 | Add grumpy minute 3; outgoing minute 0 is already satisfied |
| 4 | 0 | 0 | 2 | 2 | Incoming minute 4 is satisfied; remove grumpy minute 1 with 0 customers |
| 5 | 1 | 0 | 3 | 3 | Add grumpy minute 5; outgoing minute 2 is satisfied |
| 6 | 0 | 2 | 1 | 3 | Incoming minute 6 is satisfied; remove minute 3's 2 recoverable customers |
| 7 | 5 | 0 | 6 | 6 | Add grumpy minute 7; outgoing minute 4 is satisfied |
| Return | - | - | - | 6 | Total is baseline `10` plus best recovery `6` |

Result: `16`

## Dry run 2

Input: `customers = [1]`, `grumpy = [0]`, `minutes = 1`

| `right` | Baseline | `recovered` | `best_recovered` | Action |
|---:|---:|---:|---:|---|
| - | 1 | 0 | 0 | The only customer is already satisfied; initialize the one-minute window |
| Return | 1 | 0 | 0 | Return baseline plus recovery |

Result: `1`

## Dry run 3

Input: `customers = [4, 10, 10]`, `grumpy = [1, 1, 1]`, `minutes = 2`

| `right` | Incoming recoverable | Outgoing recoverable | `recovered` | `best_recovered` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | 14 | 14 | Baseline is 0; first two grumpy minutes can recover 4 + 10 |
| 2 | 10 | 4 | 20 | 20 | Slide to minutes 1 and 2; recover 10 + 10 |
| Return | - | - | - | 20 | Return baseline 0 plus best recovery 20 |

Result: `20`

## Time and space complexity

- **Time:** `O(n)`; calculate the baseline and update each fixed window in constant time.
- **Space:** `O(1)` extra space.

## Intuition

Customers arriving when the owner is not grumpy form a fixed baseline. The one-time technique can recover only customers in grumpy minutes inside the chosen interval, so use a fixed-size window to find the interval with the largest recoverable total. Add that best recovery to the baseline.

## Fully commented solution

```python
class Solution:
    def maxSatisfied(self, customers: list[int], grumpy: list[int], minutes: int) -> int:
        # Count customers already satisfied; this portion does not depend on the chosen interval.
        baseline = sum(customers[i] for i in range(len(customers)) if grumpy[i] == 0)
        # Sum only grumpy-minute customers in the first interval that can be recovered.
        recovered = sum(customers[i] for i in range(minutes) if grumpy[i] == 1)
        # Keep the greatest recoverable total across all intervals.
        best_recovered = recovered

        for right in range(minutes, len(customers)):
            if grumpy[right] == 1:
                recovered += customers[right]
            if grumpy[right - minutes] == 1:
                recovered -= customers[right - minutes]
            best_recovered = max(best_recovered, recovered)

        return baseline + best_recovered
```

# [1234. Replace the Substring for Balanced String](https://leetcode.com/problems/replace-the-substring-for-balanced-string/)

**Difficulty:** Medium  |  **Pattern:** Variable-size sliding window / frequency limits

## Problem statement

Given a string of length divisible by four containing only `Q`, `W`, `E`, and `R`, replace one contiguous substring so the whole string becomes balanced. Return the minimum replacement length. A balanced string has exactly `len(s) // 4` occurrences of each character.

## Examples

1. `s = "QWER"` → `0`.
2. `s = "QQWE"` → `1`.
3. `s = "QQQW"` → `2`.

## Python 3 signature

```python
class Solution:
    def balancedString(self, s: str) -> int:
```

## Interview-grade solution

```python
from collections import Counter

class Solution:
    def balancedString(self, s: str) -> int:
        required = len(s) // 4
        counts = Counter(s)
        left = 0
        best = len(s)

        for right, character in enumerate(s):
            counts[character] -= 1
            while left <= right and all(counts[c] <= required for c in 'QWER'):
                best = min(best, right - left + 1)
                counts[s[left]] += 1
                left += 1

        return best
```

## Dry run 1

Input: `s = "QQQW"`; `required = 1`

| `right` | Incoming | `left` after shrink | `counts` after iteration (`Q`, `W`, `E`, `R`) | `best` | Action |
|---:|---|---:|---|---:|---|
| - | - | 0 | `(3, 1, 0, 0)` | 4 | Initialize counts for characters outside the replacement window |
| 0 | `Q` | 0 | `(2, 1, 0, 0)` | 4 | Outside still has too many `Q`s |
| 1 | `Q` | 1 | `(2, 1, 0, 0)` | 2 | The two-character window makes outside counts valid; shrinking once restores an excess `Q` |
| 2 | `Q` | 2 | `(2, 1, 0, 0)` | 2 | The two-character window is still the shortest one that makes outside counts valid |
| 3 | `W` | 2 | `(2, 0, 0, 0)` | 2 | Outside still has two `Q`s, so the current window is not yet enough |

Result: `2`

## Dry run 2

Input: `s = "QQWE"`; `required = 1`

| `right` | Incoming | `left` after shrink | `counts` after iteration (`Q`, `W`, `E`, `R`) | `best` | Action |
|---:|---|---:|---|---:|---|
| - | - | 0 | `(2, 1, 1, 0)` | 4 | Initialize counts outside the window |
| 0 | `Q` | 1 | `(2, 1, 1, 0)` | 1 | Outside becomes valid; record length 1, then restore the `Q` |
| 1 | `Q` | 2 | `(2, 1, 1, 0)` | 1 | The next one-character replacement also balances the outside |
| 2 | `W` | 2 | `(2, 0, 1, 0)` | 1 | Outside still has too many `Q`s |
| 3 | `E` | 2 | `(2, 0, 0, 0)` | 1 | Outside still has too many `Q`s |

Result: `1`

## Dry run 3

Input: `s = "QWER"`; `required = 1`

| `right` | Incoming | `left` after shrink | `counts` after iteration (`Q`, `W`, `E`, `R`) | `best` | Action |
|---:|---|---:|---|---:|---|
| - | - | 0 | `(1, 1, 1, 1)` | 4 | The original string already satisfies all limits |
| 0 | `Q` | 1 | `(1, 1, 1, 1)` | 0 | The empty replacement window is valid, so the minimum becomes 0 |
| 1 | `W` | 2 | `(1, 1, 1, 1)` | 0 | Continue shrinking the valid replacement window |
| 2 | `E` | 3 | `(1, 1, 1, 1)` | 0 | The empty window remains sufficient |
| 3 | `R` | 4 | `(1, 1, 1, 1)` | 0 | No replacement is needed |

Result: `0`

## Time and space complexity

- **Time:** `O(n)` with four fixed-limit checks per valid window; each character enters and leaves the window at most once.
- **Space:** `O(1)` for the four-character frequency map.

## Intuition

Treat the current substring as the part we are allowed to replace. The characters outside it must already be within the target limit for every letter. Expand the window until that condition holds, then shrink it while valid to find the shortest possible replacement.

## Fully commented solution

```python
from collections import Counter

class Solution:
    def balancedString(self, s: str) -> int:
        # Each of the four letters must occur this many times in a balanced string.
        required = len(s) // 4
        # Track letters outside the replaceable window; those outside counts must fit the limit.
        counts = Counter(s)
        # Mark the left edge of the substring currently considered for replacement.
        left = 0
        # No answer can require replacing more than the entire string.
        best = len(s)

        for right, character in enumerate(s):
            # Move this character into the replaceable window, reducing its outside count.
            counts[character] -= 1
            # Once every outside count fits, shorten the replacement window as much as possible.
            while left <= right and all(counts[c] <= required for c in 'QWER'):
                best = min(best, right - left + 1)
                # Restore the departing character to the outside counts before advancing left.
                counts[s[left]] += 1
                left += 1

        return best
```

# [1248. Count Number of Nice Subarrays](https://leetcode.com/problems/count-number-of-nice-subarrays/)

**Difficulty:** Medium  |  **Pattern:** Variable-size sliding window / at-most subtraction

## Problem statement

Count contiguous subarrays containing exactly `k` odd numbers. A subarray is "nice" when its number of odd values is exactly `k`.

## Examples

1. `nums = [1, 1, 2, 1, 1]`, `k = 3` → `2`.
2. `nums = [2, 4, 6]`, `k = 1` → `0`.
3. `nums = [1, 3, 5]`, `k = 2` → `2`.

## Python 3 signature

```python
class Solution:
    def numberOfSubarrays(self, nums: List[int], k: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def numberOfSubarrays(self, nums: list[int], k: int) -> int:
        def at_most(limit: int) -> int:
            left = 0
            answer = 0
            for right, value in enumerate(nums):
                limit -= value % 2
                while limit < 0:
                    limit += nums[left] % 2
                    left += 1
                answer += right - left + 1
            return answer

        return at_most(k) - at_most(k - 1)
```

## Dry run 1

Input: `nums = [1, 1, 2, 1, 1]`, `k = 3`

| `right` | Value | `at_most(3)`: `left`, remaining limit, added, total | `at_most(2)`: `left`, remaining limit, added, total |
|---:|---:|---|---|
| - | - | `0, 3, -, 0` | `0, 2, -, 0` |
| 0 | 1 | `0, 2, 1, 1` | `0, 1, 1, 1` |
| 1 | 1 | `0, 1, 2, 3` | `0, 0, 2, 3` |
| 2 | 2 | `0, 1, 3, 6` | `0, 0, 3, 6` |
| 3 | 1 | `0, 0, 4, 10` | `1, 0, 3, 9` |
| 4 | 1 | `1, 0, 4, 14` | `2, 0, 3, 12` |

`at_most(3) - at_most(2) = 14 - 12 = 2`.

Result: `2`

## Dry run 2

Input: `nums = [2, 4, 6]`, `k = 1`

| `right` | Value | `at_most(1)`: added, total | `at_most(0)`: added, total |
|---:|---:|---|---|
| - | - | `-, 0` | `-, 0` |
| 0 | 2 | `1, 1` | `1, 1` |
| 1 | 4 | `2, 3` | `2, 3` |
| 2 | 6 | `3, 6` | `3, 6` |

Every subarray has zero odd values, so the difference is `6 - 6 = 0`.

Result: `0`

## Dry run 3

Input: `nums = [1, 3, 5]`, `k = 2`

| `right` | Value | `at_most(2)`: added, total | `at_most(1)`: `left`, added, total |
|---:|---:|---|---|
| - | - | `-, 0` | `0, -, 0` |
| 0 | 1 | `1, 1` | `0, 1, 1` |
| 1 | 3 | `2, 3` | `1, 1, 2` |
| 2 | 5 | `2, 5` | `2, 1, 3` |

`at_most(2) - at_most(1) = 5 - 3 = 2`.

Result: `2`

## Time and space complexity

- **Time:** `O(n)`; each helper pass advances both pointers at most `n` times.
- **Space:** `O(1)` extra space.

## Intuition

Counting exactly `k` directly is awkward, while counting at most a limit is easy with a sliding window. The number of subarrays with exactly `k` odd values is `at_most(k) - at_most(k - 1)`.

## Fully commented solution

```python
class Solution:
    def numberOfSubarrays(self, nums: list[int], k: int) -> int:
        def at_most(limit: int) -> int:
            # Start with an empty valid window and no subarrays counted.
            left = 0
            answer = 0
            for right, value in enumerate(nums):
                # Spend one unit of the odd-number allowance when this value is odd.
                limit -= value % 2
                # Restore allowance until the window contains no more than the limit.
                while limit < 0:
                    limit += nums[left] % 2
                    left += 1
                # Every start from left through right forms a valid subarray ending at right.
                answer += right - left + 1
            return answer

        # Remove windows with fewer than k odds from those with at most k odds.
        return at_most(k) - at_most(k - 1)
```

# [1358. Number of Substrings Containing All Three Characters](https://leetcode.com/problems/number-of-substrings-containing-all-three-characters/)

**Difficulty:** Medium  |  **Pattern:** Sliding window / last-seen positions

## Problem statement

Given a string containing only `a`, `b`, and `c`, count the non-empty substrings that contain at least one of each character.

## Examples

1. `s = "abcabc"` → `10`.
2. `s = "aaac"` → `0`.
3. `s = "aaaa"` → `0`.

## Python 3 signature

```python
class Solution:
    def numberOfSubstrings(self, s: str) -> int:
```

## Interview-grade solution

```python
class Solution:
    def numberOfSubstrings(self, s: str) -> int:
        last_seen = [-1, -1, -1]
        answer = 0

        for right, character in enumerate(s):
            last_seen[ord(character) - ord('a')] = right
            answer += min(last_seen) + 1

        return answer
```

## Dry run 1

Input: `s = "abcabc"`

| `right` | Character | `last_seen` (`a`, `b`, `c`) | Added substrings | `answer` |
|---:|---|---|---:|---:|
| - | - | `(-1, -1, -1)` | - | 0 |
| 0 | `a` | `(0, -1, -1)` | 0 | 0 |
| 1 | `b` | `(0, 1, -1)` | 0 | 0 |
| 2 | `c` | `(0, 1, 2)` | 1 | 1 |
| 3 | `a` | `(3, 1, 2)` | 2 | 3 |
| 4 | `b` | `(3, 4, 2)` | 3 | 6 |
| 5 | `c` | `(3, 4, 5)` | 4 | 10 |

Result: `10`

## Dry run 2

Input: `s = "aaac"`

| `right` | Character | `last_seen` (`a`, `b`, `c`) | Added substrings | `answer` |
|---:|---|---|---:|---:|
| - | - | `(-1, -1, -1)` | - | 0 |
| 0 | `a` | `(0, -1, -1)` | 0 | 0 |
| 1 | `a` | `(1, -1, -1)` | 0 | 0 |
| 2 | `a` | `(2, -1, -1)` | 0 | 0 |
| 3 | `c` | `(2, -1, 3)` | 0 | 0 |

No `b` occurs, so the string has no valid substring.

Result: `0`

## Dry run 3

Input: `s = "abc"`

| `right` | Character | `last_seen` (`a`, `b`, `c`) | Added substrings | `answer` |
|---:|---|---|---:|---:|
| - | - | `(-1, -1, -1)` | - | 0 |
| 0 | `a` | `(0, -1, -1)` | 0 | 0 |
| 1 | `b` | `(0, 1, -1)` | 0 | 0 |
| 2 | `c` | `(0, 1, 2)` | 1 | 1 |

Result: `1`

## Time and space complexity

- **Time:** `O(n)`; each character updates one last-seen position.
- **Space:** `O(1)` for three positions and the running total.

## Intuition

For each ending index, once all three letters have appeared, any start at or before the earliest of their latest positions gives a valid substring. That earliest position determines how many valid starts there are, so add `min(last_seen) + 1` for each character.

## Fully commented solution

```python
class Solution:
    def numberOfSubstrings(self, s: str) -> int:
        # Store each required letter's most recent index; -1 means it has not appeared.
        last_seen = [-1, -1, -1]
        # Accumulate valid substrings across all possible right endpoints.
        answer = 0

        for right, character in enumerate(s):
            # Map 'a', 'b', or 'c' to its slot and refresh that letter's latest position.
            last_seen[ord(character) - ord('a')] = right
            # Every start up to the earliest latest-position includes all three letters.
            answer += min(last_seen) + 1

        return answer
```

# [1493. Longest Subarray of 1's After Deleting One Element](https://leetcode.com/problems/longest-subarray-of-1s-after-deleting-one-element/)

**Difficulty:** Medium  |  **Pattern:** Variable-size sliding window / at most one zero

## Problem statement

Given a binary array, delete exactly one element and return the length of the longest non-empty subarray containing only `1`s.

## Examples

1. `nums = [1, 1, 0, 1]` → `3`.
2. `nums = [1, 1, 1]` → `2`.
3. `nums = [0, 0, 0]` → `0`.

## Python 3 signature

```python
class Solution:
    def longestSubarray(self, nums: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def longestSubarray(self, nums: list[int]) -> int:
        left = 0
        zeros = 0
        best = 0

        for right, value in enumerate(nums):
            zeros += value == 0
            while zeros > 1:
                zeros -= nums[left] == 0
                left += 1
            best = max(best, right - left)

        return best
```

## Dry run 1

Input: `nums = [1, 1, 0, 1]`

| `right` | Value | `left` | `zeros` | Valid window | `best` after deleting one |
|---:|---:|---:|---:|---|---:|
| - | - | 0 | 0 | - | 0 |
| 0 | 1 | 0 | 0 | `[1]` | 0 |
| 1 | 1 | 0 | 0 | `[1, 1]` | 1 |
| 2 | 0 | 0 | 1 | `[1, 1, 0]` | 2 |
| 3 | 1 | 0 | 1 | `[1, 1, 0, 1]` | 3 |

Result: `3`

## Dry run 2

Input: `nums = [1, 1, 1]`

| `right` | Value | `left` | `zeros` | Window length | `best = length - 1` |
|---:|---:|---:|---:|---:|---:|
| - | - | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 2 | 1 |
| 2 | 1 | 0 | 0 | 3 | 2 |

Even when every value is `1`, one element must still be deleted.

Result: `2`

## Dry run 3

Input: `nums = [0, 0, 0]`

| `right` | Value | `left` after shrink | `zeros` | Window after shrink | `best` |
|---:|---:|---:|---:|---|---:|
| - | - | 0 | 0 | - | 0 |
| 0 | 0 | 0 | 1 | `[0]` | 0 |
| 1 | 0 | 1 | 1 | `[0]` | 0 |
| 2 | 0 | 2 | 1 | `[0]` | 0 |

Result: `0`

## Time and space complexity

- **Time:** `O(n)`; each index enters the window once and leaves at most once.
- **Space:** `O(1)` extra space.

## Intuition

Keep the window at no more than one zero. Deleting that zero leaves a run of ones; if the window contains no zero, one of its ones still must be deleted. Thus the number of ones after one deletion is `right - left`, which is the window length minus one.

## Fully commented solution

```python
class Solution:
    def longestSubarray(self, nums: list[int]) -> int:
        # Track the current window's left boundary as it moves through the array.
        left = 0
        # Keep at most one zero because that zero can be the element we delete.
        zeros = 0
        # Store the best post-deletion length; it may be zero for arrays of only zeros.
        best = 0

        for right, value in enumerate(nums):
            # Include the new value and account for it if it is the window's zero.
            zeros += value == 0
            # More than one zero cannot become all ones with a single deletion.
            while zeros > 1:
                zeros -= nums[left] == 0
                left += 1
            # One element must be deleted even when the current window has no zero.
            best = max(best, right - left)

        return best
```

# [1658. Minimum Operations to Reduce X to Zero](https://leetcode.com/problems/minimum-operations-to-reduce-x-to-zero/)

**Difficulty:** Medium  |  **Pattern:** Variable-size sliding window / longest subarray with target sum

## Problem statement

Given a positive-integer array and `x`, remove elements from either end until their removed sum is exactly `x`. Return the minimum number of removals, or `-1` if it is impossible.

## Examples

1. `nums = [1, 1, 4, 2, 3]`, `x = 5` → `2`.
2. `nums = [5, 6, 7, 8, 9]`, `x = 4` → `-1`.
3. `nums = [1, 1]`, `x = 2` → `2`.

## Python 3 signature

```python
class Solution:
    def minOperations(self, nums: List[int], x: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def minOperations(self, nums: list[int], x: int) -> int:
        target = sum(nums) - x
        if target < 0:
            return -1
        if target == 0:
            return len(nums)

        left = 0
        current = 0
        longest = -1

        for right, value in enumerate(nums):
            current += value
            while current > target:
                current -= nums[left]
                left += 1
            if current == target:
                longest = max(longest, right - left + 1)

        return -1 if longest == -1 else len(nums) - longest
```

## Dry run 1

Input: `nums = [1, 1, 4, 2, 3]`, `x = 5`; `target = sum(nums) - x = 6`

| `right` | Value | `left` after shrink | `current` | `longest` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | 0 | 0 | -1 | Initialize the search for the longest middle subarray summing to 6 |
| 0 | 1 | 0 | 1 | -1 | Current sum is below 6 |
| 1 | 1 | 0 | 2 | -1 | Current sum is below 6 |
| 2 | 4 | 0 | 6 | 3 | Match `[1, 1, 4]` |
| 3 | 2 | 2 | 6 | 3 | Shrink past indices 0 and 1; match `[4, 2]` |
| 4 | 3 | 3 | 5 | 3 | Remove 4 from the left; no new match |

Minimum removals are `len(nums) - longest = 5 - 3 = 2`.

Result: `2`

## Dry run 2

Input: `nums = [5, 6, 7, 8, 9]`, `x = 4`; `target = 31`

| Stage | Value | Explanation |
|---|---:|---|
| Initialize | 31 | Total sum is 35, so the middle subarray would need sum 31 |
| Search | - | No contiguous subarray sums to 31 |
| Return | -1 | No way to remove elements from the ends to sum to 4 |

Result: `-1`

## Dry run 3

Input: `nums = [1, 1]`, `x = 2`; `target = 0`

| Stage | Value | Explanation |
|---|---:|---|
| Initialize | 0 | The desired middle subarray has sum zero |
| Guard | `len(nums) = 2` | Remove every element; no middle elements need to remain |

Result: `2`

## Time and space complexity

- **Time:** `O(n)`; the sum is computed once and each pointer advances at most `n` times.
- **Space:** `O(1)` extra space.

## Intuition

Removing a prefix and suffix with total sum `x` leaves a contiguous middle subarray summing to `sum(nums) - x`. To minimize removals, maximize the length of that middle subarray. Positive values make a sliding window valid: shrink whenever its sum exceeds the target.

## Fully commented solution

```python
class Solution:
    def minOperations(self, nums: list[int], x: int) -> int:
        # Removing ends that sum to x leaves a middle segment totaling total minus x.
        target = sum(nums) - x
        # A negative remainder cannot be formed by a subarray of positive values.
        if target < 0:
            return -1
        # A zero remainder means every array element must be removed from the ends.
        if target == 0:
            return len(nums)

        # Mark the left edge of the candidate middle subarray.
        left = 0
        # Track the sum of the current middle-subarray candidate.
        current = 0
        # Use -1 to indicate that no subarray matching the target has been found yet.
        longest = -1

        for right, value in enumerate(nums):
            # Expand the candidate with the next value.
            current += value
            # Positive values make the sum decrease safely as the left edge advances.
            while current > target:
                current -= nums[left]
                left += 1
            if current == target:
                # A longer kept middle segment means fewer removals from the two ends.
                longest = max(longest, right - left + 1)

        # Convert the longest kept middle segment into the fewest end removals.
        return -1 if longest == -1 else len(nums) - longest
```
