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
