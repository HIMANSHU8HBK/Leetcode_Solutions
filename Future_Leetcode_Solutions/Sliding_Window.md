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

# [1696. Jump Game VI](https://leetcode.com/problems/jump-game-vi/)

**Difficulty:** Medium  |  **Pattern:** Dynamic programming / monotonic deque

## Problem statement

Start at index `0` and reach the last index. From each index, jump forward between `1` and `k` positions. Return the maximum possible sum of the visited values, including both endpoints.

## Examples

1. `nums = [1, -1, -2, 4, -7, 3]`, `k = 2` → `7`.
2. `nums = [10, -5, -2, 4, 0, 3]`, `k = 3` → `17`.
3. `nums = [-1, -2, -3]`, `k = 1` → `-6`.

## Python 3 signature

```python
class Solution:
    def maxResult(self, nums: List[int], k: int) -> int:
```

## Interview-grade solution

```python
from collections import deque

class Solution:
    def maxResult(self, nums: list[int], k: int) -> int:
        scores = [0] * len(nums)
        scores[0] = nums[0]
        candidates = deque([0])

        for i in range(1, len(nums)):
            while candidates and candidates[0] < i - k:
                candidates.popleft()
            scores[i] = scores[candidates[0]] + nums[i]
            while candidates and scores[candidates[-1]] <= scores[i]:
                candidates.pop()
            candidates.append(i)

        return scores[-1]
```

## Dry run 1

Input: `nums = [1, -1, -2, 4, -7, 3]`, `k = 2`

| `i` | `nums[i]` | Expired indices | Best predecessor | `scores[i]` | Candidate deque (index: score) |
|---:|---:|---|---|---:|---|
| 0 | 1 | - | - | 1 | `[0:1]` |
| 1 | -1 | - | 0:1 | 0 | `[0:1, 1:0]` |
| 2 | -2 | - | 0:1 | -1 | `[0:1, 1:0, 2:-1]` |
| 3 | 4 | 0 | 1:0 | 4 | `[3:4]` |
| 4 | -7 | - | 3:4 | -3 | `[3:4, 4:-3]` |
| 5 | 3 | - | 3:4 | 7 | `[5:7]` |

Result: `7`

## Dry run 2

Input: `nums = [10, -5, -2, 4, 0, 3]`, `k = 3`

| `i` | `nums[i]` | Best predecessor | `scores[i]` | Candidate deque (index: score) |
|---:|---:|---|---:|---|
| 0 | 10 | - | 10 | `[0:10]` |
| 1 | -5 | 0:10 | 5 | `[0:10, 1:5]` |
| 2 | -2 | 0:10 | 8 | `[0:10, 2:8]` |
| 3 | 4 | 0:10 | 14 | `[3:14]` |
| 4 | 0 | 3:14 | 14 | `[4:14]` |
| 5 | 3 | 4:14 | 17 | `[5:17]` |

Result: `17`

## Dry run 3

Input: `nums = [-1, -2, -3]`, `k = 1`

| `i` | `nums[i]` | Expired indices | Best predecessor | `scores[i]` | Candidate deque (index: score) |
|---:|---:|---|---|---:|---|
| 0 | -1 | - | - | -1 | `[0:-1]` |
| 1 | -2 | - | 0:-1 | -3 | `[0:-1, 1:-3]` |
| 2 | -3 | 0 | 1:-3 | -6 | `[1:-3, 2:-6]` |

Result: `-6`

## Time and space complexity

- **Time:** `O(n)`; each index enters and leaves the deque at most once.
- **Space:** `O(n)` for the score array and candidate deque.

## Intuition

The best score at index `i` is `nums[i]` plus the maximum score among the previous `k` reachable indices. A decreasing deque of score candidates keeps that maximum at the front, while removing expired indices and scores dominated by the new one.

## Fully commented solution

```python
from collections import deque

class Solution:
    def maxResult(self, nums: list[int], k: int) -> int:
        # Store the best achievable score ending at each index for later transitions.
        scores = [0] * len(nums)
        # The path starts at index zero, so its score is the first value.
        scores[0] = nums[0]
        # Keep candidate indices in decreasing score order, with the best reachable one first.
        candidates = deque([0])

        for i in range(1, len(nums)):
            # Discard indices that are now farther than k jumps behind i.
            while candidates and candidates[0] < i - k:
                candidates.popleft()
            # The deque front is the maximum score among the indices still reachable.
            scores[i] = scores[candidates[0]] + nums[i]
            # A new higher-or-equal score makes lower-scoring later candidates unnecessary.
            while candidates and scores[candidates[-1]] <= scores[i]:
                candidates.pop()
            candidates.append(i)

        return scores[-1]
```

# [2024. Maximize the Confusion of an Exam](https://leetcode.com/problems/maximize-the-confusion-of-an-exam/)

**Difficulty:** Medium  |  **Pattern:** Variable-size sliding window / bounded replacements

## Problem statement

Given a string of `T` and `F` answers, change at most `k` answers and return the maximum length of a contiguous run of identical answers.

## Examples

1. `answerKey = "TTFF"`, `k = 2` → `4`.
2. `answerKey = "TFFT"`, `k = 1` → `3`.
3. `answerKey = "TFTF"`, `k = 0` → `1`.

## Python 3 signature

```python
class Solution:
    def maxConsecutiveAnswers(self, answerKey: str, k: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def maxConsecutiveAnswers(self, answerKey: str, k: int) -> int:
        def longest(target: str) -> int:
            left = 0
            changes = 0
            best = 0
            for right, answer in enumerate(answerKey):
                changes += answer != target
                while changes > k:
                    changes -= answerKey[left] != target
                    left += 1
                best = max(best, right - left + 1)
            return best

        return max(longest('T'), longest('F'))
```

## Dry run 1

Input: `answerKey = "TFFT"`, `k = 1`

| `right` | Answer | `longest('T')`: `left`, `changes`, `best` | `longest('F')`: `left`, `changes`, `best` |
|---:|---|---|---|
| - | - | `0, 0, 0` | `0, 0, 0` |
| 0 | `T` | `0, 0, 1` | `0, 1, 1` |
| 1 | `F` | `0, 1, 2` | `0, 1, 2` |
| 2 | `F` | `2, 1, 2` | `0, 1, 3` |
| 3 | `T` | `2, 1, 2` | `1, 1, 3` |

The best run has length `max(2, 3) = 3`.

Result: `3`

## Dry run 2

Input: `answerKey = "TTFF"`, `k = 2`

| Target | Longest window | Changes needed | Best length |
|---|---|---:|---:|
| `T` | `"TTFF"` | 2 | 4 |
| `F` | `"TTFF"` | 2 | 4 |

Result: `4`

## Dry run 3

Input: `answerKey = "TFTF"`, `k = 0`

| Target | Longest window with no changes | Best length |
|---|---|---:|
| `T` | `"T"` | 1 |
| `F` | `"F"` | 1 |

Result: `1`

## Time and space complexity

- **Time:** `O(n)`; scan the answer string once for each target answer.
- **Space:** `O(1)` extra space.

## Intuition

For a chosen target (`T` or `F`), a window is feasible when it contains at most `k` answers different from that target. Find the longest feasible window for each target; the larger result is the longest run achievable after replacements.

## Fully commented solution

```python
class Solution:
    def maxConsecutiveAnswers(self, answerKey: str, k: int) -> int:
        def longest(target: str) -> int:
            # Track the current range whose opposite answers can all be changed within the budget.
            left = 0
            # Count how many characters in the window differ from the chosen target.
            changes = 0
            # Preserve the longest valid range for this target.
            best = 0
            for right, answer in enumerate(answerKey):
                # Spend one change if this answer is not already the target.
                changes += answer != target
                # Shrink until no more than k changes are needed in the current window.
                while changes > k:
                    changes -= answerKey[left] != target
                    left += 1
                best = max(best, right - left + 1)
            return best

        # Either all T or all F gives the optimal result, so compare both possibilities.
        return max(longest('T'), longest('F'))
```

# [2461. Maximum Sum of Distinct Subarrays With Length K](https://leetcode.com/problems/maximum-sum-of-distinct-subarrays-with-length-k/)

**Difficulty:** Medium  |  **Pattern:** Fixed-size sliding window / frequency map

## Problem statement

Given a positive-integer array and `k`, find the maximum sum among contiguous subarrays of length `k` whose elements are all distinct. Return `0` if no such subarray exists.

## Examples

1. `nums = [1, 5, 4, 2, 9, 9, 9]`, `k = 3` → `15`.
2. `nums = [4, 4, 4]`, `k = 3` → `0`.
3. `nums = [1, 2, 3, 4]`, `k = 1` → `4`.

## Python 3 signature

```python
class Solution:
    def maximumSubarraySum(self, nums: List[int], k: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def maximumSubarraySum(self, nums: list[int], k: int) -> int:
        counts = {}
        window_sum = 0
        best = 0

        for right, value in enumerate(nums):
            counts[value] = counts.get(value, 0) + 1
            window_sum += value

            if right >= k:
                outgoing = nums[right - k]
                window_sum -= outgoing
                counts[outgoing] -= 1
                if counts[outgoing] == 0:
                    del counts[outgoing]

            if right >= k - 1 and len(counts) == k:
                best = max(best, window_sum)

        return best
```

## Dry run 1

Input: `nums = [1, 5, 4, 2, 9, 9, 9]`, `k = 3`

| `right` | Added | Removed | `window_sum` | `counts` after iteration | `best` |
|---:|---:|---|---:|---|---:|
| - | - | - | 0 | `{}` | 0 |
| 0 | 1 | - | 1 | `{1: 1}` | 0 |
| 1 | 5 | - | 6 | `{1: 1, 5: 1}` | 0 |
| 2 | 4 | - | 10 | `{1: 1, 5: 1, 4: 1}` | 10 |
| 3 | 2 | 1 | 11 | `{5: 1, 4: 1, 2: 1}` | 11 |
| 4 | 9 | 5 | 15 | `{4: 1, 2: 1, 9: 1}` | 15 |
| 5 | 9 | 4 | 20 | `{2: 1, 9: 2}` | 15 |
| 6 | 9 | 2 | 27 | `{9: 3}` | 15 |

Result: `15`

## Dry run 2

Input: `nums = [4, 4, 4]`, `k = 3`

| `right` | Added | Removed | `window_sum` | `counts` | Distinct length-3 window? | `best` |
|---:|---:|---|---:|---|---|---:|
| - | - | - | 0 | `{}` | - | 0 |
| 0 | 4 | - | 4 | `{4: 1}` | No full window | 0 |
| 1 | 4 | - | 8 | `{4: 2}` | No full window | 0 |
| 2 | 4 | - | 12 | `{4: 3}` | No | 0 |

Result: `0`

## Dry run 3

Input: `nums = [1, 2, 3, 4]`, `k = 1`

| `right` | Added | Removed | `window_sum` | `counts` | `best` |
|---:|---:|---|---:|---|---:|
| - | - | - | 0 | `{}` | 0 |
| 0 | 1 | - | 1 | `{1: 1}` | 1 |
| 1 | 2 | 1 | 2 | `{2: 1}` | 2 |
| 2 | 3 | 2 | 3 | `{3: 1}` | 3 |
| 3 | 4 | 3 | 4 | `{4: 1}` | 4 |

Result: `4`

## Time and space complexity

- **Time:** `O(n)`; update the sum and frequency map once per element.
- **Space:** `O(k)` for the current fixed-size window's frequency map.

## Intuition

Maintain a length-`k` window with a running sum and frequency map. A full window is valid exactly when it has `k` distinct keys. Update the best sum only for valid windows; positive values make `0` the right fallback when none qualifies.

## Fully commented solution

```python
class Solution:
    def maximumSubarraySum(self, nums: list[int], k: int) -> int:
        # Track each value's frequency so a full window can be checked for distinctness.
        counts = {}
        # Maintain the sum of the current at-most-k-element window.
        window_sum = 0
        # No valid window may exist, so start with the required zero fallback.
        best = 0

        for right, value in enumerate(nums):
            # Add the incoming value to both pieces of window state.
            counts[value] = counts.get(value, 0) + 1
            window_sum += value

            if right >= k:
                # Remove the value that now lies just outside the length-k window.
                outgoing = nums[right - k]
                window_sum -= outgoing
                counts[outgoing] -= 1
                # Delete zero-frequency keys so map size equals the distinct count.
                if counts[outgoing] == 0:
                    del counts[outgoing]

            # A full window with k distinct keys contains no repeated values.
            if right >= k - 1 and len(counts) == k:
                best = max(best, window_sum)

        return best
```

# [2958. Length of Longest Subarray With at Most K Frequency](https://leetcode.com/problems/length-of-longest-subarray-with-at-most-k-frequency/)

**Difficulty:** Medium  |  **Pattern:** Variable-size sliding window / frequency cap

## Problem statement

Given an integer array and `k`, return the maximum length of a contiguous subarray in which no value appears more than `k` times.

## Examples

1. `nums = [1, 2, 3, 1, 2, 3, 1, 2]`, `k = 2` → `6`.
2. `nums = [1, 2, 1, 2, 1, 2, 1, 2]`, `k = 1` → `2`.
3. `nums = [7, 7, 7]`, `k = 1` → `1`.

## Python 3 signature

```python
class Solution:
    def maxSubarrayLength(self, nums: List[int], k: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def maxSubarrayLength(self, nums: list[int], k: int) -> int:
        counts = {}
        left = 0
        best = 0

        for right, value in enumerate(nums):
            counts[value] = counts.get(value, 0) + 1
            while counts[value] > k:
                outgoing = nums[left]
                counts[outgoing] -= 1
                left += 1
            best = max(best, right - left + 1)

        return best
```

## Dry run 1

Input: `nums = [1, 2, 3, 1, 2, 3, 1, 2]`, `k = 2`

| `right` | Added | `left` after shrink | `counts` after iteration | `window` | `best` |
|---:|---:|---:|---|---|---:|
| - | - | 0 | `{}` | - | 0 |
| 0 | 1 | 0 | `{1: 1}` | `[1]` | 1 |
| 1 | 2 | 0 | `{1: 1, 2: 1}` | `[1, 2]` | 2 |
| 2 | 3 | 0 | `{1: 1, 2: 1, 3: 1}` | `[1, 2, 3]` | 3 |
| 3 | 1 | 0 | `{1: 2, 2: 1, 3: 1}` | `[1, 2, 3, 1]` | 4 |
| 4 | 2 | 0 | `{1: 2, 2: 2, 3: 1}` | `[1, 2, 3, 1, 2]` | 5 |
| 5 | 3 | 0 | `{1: 2, 2: 2, 3: 2}` | `[1, 2, 3, 1, 2, 3]` | 6 |
| 6 | 1 | 1 | `{1: 2, 2: 2, 3: 2}` | `[2, 3, 1, 2, 3, 1]` | 6 |
| 7 | 2 | 2 | `{1: 2, 2: 2, 3: 2}` | `[3, 1, 2, 3, 1, 2]` | 6 |

Result: `6`

## Dry run 2

Input: `nums = [1, 2, 1, 2, 1, 2]`, `k = 1`

| `right` | Added | `left` after shrink | `counts` after iteration | `window` | `best` |
|---:|---:|---:|---|---|---:|
| - | - | 0 | `{}` | - | 0 |
| 0 | 1 | 0 | `{1: 1}` | `[1]` | 1 |
| 1 | 2 | 0 | `{1: 1, 2: 1}` | `[1, 2]` | 2 |
| 2 | 1 | 1 | `{2: 1, 1: 1}` | `[2, 1]` | 2 |
| 3 | 2 | 2 | `{1: 1, 2: 1}` | `[1, 2]` | 2 |
| 4 | 1 | 3 | `{2: 1, 1: 1}` | `[2, 1]` | 2 |
| 5 | 2 | 4 | `{1: 1, 2: 1}` | `[1, 2]` | 2 |

Result: `2`

## Dry run 3

Input: `nums = [7, 7, 7]`, `k = 1`

| `right` | Added | `left` after shrink | `counts` after iteration | `window` | `best` |
|---:|---:|---:|---|---|---:|
| - | - | 0 | `{}` | - | 0 |
| 0 | 7 | 0 | `{7: 1}` | `[7]` | 1 |
| 1 | 7 | 1 | `{7: 1}` | `[7]` | 1 |
| 2 | 7 | 2 | `{7: 1}` | `[7]` | 1 |

Result: `1`

## Time and space complexity

- **Time:** `O(n)`; each element enters the window once and leaves at most once.
- **Space:** `O(n)` in the worst case for the frequency map.

## Intuition

After adding a value, only that value's frequency can have newly exceeded `k`. Shrink from the left until its count is back within the limit. The resulting window is valid, so its length can update the maximum.

## Fully commented solution

```python
class Solution:
    def maxSubarrayLength(self, nums: list[int], k: int) -> int:
        # Track frequencies for the current range so any over-limit value is visible.
        counts = {}
        # Mark the left edge of the current valid-or-being-repaired window.
        left = 0
        # Store the longest valid window encountered so far.
        best = 0

        for right, value in enumerate(nums):
            # Include the new value; this is the only frequency that can newly exceed k.
            counts[value] = counts.get(value, 0) + 1
            # Remove leftmost values until the newly overfull value fits the frequency cap.
            while counts[value] > k:
                outgoing = nums[left]
                counts[outgoing] -= 1
                left += 1
            best = max(best, right - left + 1)

        return best
```

# [862. Shortest Subarray with Sum at Least K](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/)

**Difficulty:** Hard  |  **Pattern:** Prefix sum / monotonic deque

## Problem statement

Given an integer array that may contain negative values and an integer `k`, return the length of the shortest non-empty contiguous subarray whose sum is at least `k`. Return `-1` if no such subarray exists.

## Examples

1. `nums = [1]`, `k = 1` → `1`.
2. `nums = [1, 2]`, `k = 4` → `-1`.
3. `nums = [2, -1, 2]`, `k = 3` → `3`.

## Python 3 signature

```python
class Solution:
    def shortestSubarray(self, nums: List[int], k: int) -> int:
```

## Interview-grade solution

```python
from collections import deque

class Solution:
    def shortestSubarray(self, nums: list[int], k: int) -> int:
        prefix = [0]
        for value in nums:
            prefix.append(prefix[-1] + value)

        candidates = deque()
        best = len(nums) + 1

        for right, total in enumerate(prefix):
            while candidates and total - prefix[candidates[0]] >= k:
                best = min(best, right - candidates.popleft())
            while candidates and prefix[candidates[-1]] >= total:
                candidates.pop()
            candidates.append(right)

        return -1 if best == len(nums) + 1 else best
```

## Dry run 1

Input: `nums = [2, -1, 2]`, `k = 3`; `prefix = [0, 2, 1, 3]`

| `right` | Prefix total | Valid start removed / `best` | Dominated index removed | Deque after iteration (index: prefix) |
|---:|---:|---|---|---|
| - | - | - / 4 | - | `[]` |
| 0 | 0 | - / 4 | - | `[0:0]` |
| 1 | 2 | - / 4 | - | `[0:0, 1:2]` |
| 2 | 1 | - / 4 | `1` | `[0:0, 2:1]` |
| 3 | 3 | `0` / 3 | - | `[2:1, 3:3]` |

Result: `3`

## Dry run 2

Input: `nums = [1, 2]`, `k = 4`; `prefix = [0, 1, 3]`

| `right` | Prefix total | Valid start removed? | Deque after iteration (index: prefix) |
|---:|---:|---|---|
| - | - | - | `[]` |
| 0 | 0 | No | `[0:0]` |
| 1 | 1 | No | `[0:0, 1:1]` |
| 2 | 3 | No | `[0:0, 1:1, 2:3]` |

No prefix difference reaches `4`, so the sentinel remains unchanged.

Result: `-1`

## Dry run 3

Input: `nums = [1, -1, 5]`, `k = 5`; `prefix = [0, 1, 0, 5]`

| `right` | Prefix total | Valid start removed / `best` | Dominated indices removed | Deque after iteration (index: prefix) |
|---:|---:|---|---|---|
| - | - | - / 4 | - | `[]` |
| 0 | 0 | - / 4 | - | `[0:0]` |
| 1 | 1 | - / 4 | - | `[0:0, 1:1]` |
| 2 | 0 | - / 4 | `1, 0` | `[2:0]` |
| 3 | 5 | `2` / 1 | - | `[3:5]` |

The one-element subarray `[5]` reaches the target.

Result: `1`

## Time and space complexity

- **Time:** `O(n)`; each prefix index is appended and removed from the deque at most once.
- **Space:** `O(n)` for prefix sums and deque candidates.

## Intuition

Prefix sums turn each subarray sum into a difference of two prefix values. The deque keeps candidate starting prefixes in increasing order: a later prefix with a smaller or equal sum dominates an earlier one, while a front prefix that already reaches the target gives a candidate length to record and remove. This handles negative numbers, where a standard sliding window is not reliable.

## Fully commented solution

```python
from collections import deque

class Solution:
    def shortestSubarray(self, nums: list[int], k: int) -> int:
        # Prefix differences let each contiguous subarray sum be checked in constant time.
        prefix = [0]
        for value in nums:
            prefix.append(prefix[-1] + value)

        # Keep prefix indices in increasing prefix-sum order as possible subarray starts.
        candidates = deque()
        # Larger than any valid answer, signaling that no qualifying subarray is known yet.
        best = len(nums) + 1

        for right, total in enumerate(prefix):
            # A front prefix that reaches the target gives a candidate length; later starts
            # can only be shorter for this same right endpoint.
            while candidates and total - prefix[candidates[0]] >= k:
                best = min(best, right - candidates.popleft())
            # A lower-or-equal current prefix dominates larger earlier prefixes as a start.
            while candidates and prefix[candidates[-1]] >= total:
                candidates.pop()
            candidates.append(right)

        # Convert the untouched sentinel to the required no-solution result.
        return -1 if best == len(nums) + 1 else best
```

# [930. Binary Subarrays With Sum](https://leetcode.com/problems/binary-subarrays-with-sum/)

**Difficulty:** Medium  |  **Pattern:** Variable-size sliding window / at-most subtraction

## Problem statement

Given a binary array and an integer `goal`, count the non-empty contiguous subarrays whose sum is exactly `goal`.

## Examples

1. `nums = [1, 0, 1, 0, 1]`, `goal = 2` → `4`.
2. `nums = [0, 0, 0, 0, 0]`, `goal = 0` → `15`.
3. `nums = [1, 1, 1]`, `goal = 0` → `0`.

## Python 3 signature

```python
class Solution:
    def numSubarraysWithSum(self, nums: List[int], goal: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def numSubarraysWithSum(self, nums: list[int], goal: int) -> int:
        def at_most(limit: int) -> int:
            if limit < 0:
                return 0
            left = 0
            answer = 0
            for right, value in enumerate(nums):
                limit -= value
                while limit < 0:
                    limit += nums[left]
                    left += 1
                answer += right - left + 1
            return answer

        return at_most(goal) - at_most(goal - 1)
```

## Dry run 1

Input: `nums = [1, 0, 1, 0, 1]`, `goal = 2`

| `right` | Value | `at_most(2)`: `left`, remaining, added, total | `at_most(1)`: `left`, remaining, added, total |
|---:|---:|---|---|
| - | - | `0, 2, -, 0` | `0, 1, -, 0` |
| 0 | 1 | `0, 1, 1, 1` | `0, 0, 1, 1` |
| 1 | 0 | `0, 1, 2, 3` | `0, 0, 2, 3` |
| 2 | 1 | `0, 0, 3, 6` | `1, 0, 2, 5` |
| 3 | 0 | `0, 0, 4, 10` | `1, 0, 3, 8` |
| 4 | 1 | `1, 0, 4, 14` | `3, 0, 2, 10` |

`at_most(2) - at_most(1) = 14 - 10 = 4`.

Result: `4`

## Dry run 2

Input: `nums = [0, 0, 0, 0, 0]`, `goal = 0`

| Limit | Count | Reason |
|---|---:|---|
| `at_most(0)` | 15 | Every one of the `5 * 6 / 2` subarrays has sum 0 |
| `at_most(-1)` | 0 | A non-negative subarray sum cannot be at most -1 |

Result: `15`

## Dry run 3

Input: `nums = [1, 1, 1]`, `goal = 0`

| Limit | Count | Reason |
|---|---:|---|
| `at_most(0)` | 0 | Every non-empty window containing a 1 is shrunk to empty |
| `at_most(-1)` | 0 | The helper immediately returns 0 for a negative limit |

Result: `0`

## Time and space complexity

- **Time:** `O(n)`; each helper pass advances both pointers at most `n` times.
- **Space:** `O(1)` extra space.

## Intuition

For binary values, a window with sum at most a limit can be counted by shrinking whenever the limit goes negative. The number of subarrays with sum exactly `goal` is `at_most(goal) - at_most(goal - 1)`. The negative-limit guard is necessary when `goal` is zero.

## Fully commented solution

```python
class Solution:
    def numSubarraysWithSum(self, nums: list[int], goal: int) -> int:
        def at_most(limit: int) -> int:
            # A non-empty subarray cannot have a negative sum in a binary array.
            if limit < 0:
                return 0
            # Keep the left edge of the current window with sum within the limit.
            left = 0
            # Count all valid subarrays as each right endpoint is processed.
            answer = 0
            for right, value in enumerate(nums):
                # Spend part of the sum allowance on the incoming bit.
                limit -= value
                # Move past leftmost bits until the window sum is within the allowance.
                while limit < 0:
                    limit += nums[left]
                    left += 1
                # Any start from left through right yields a valid ending window.
                answer += right - left + 1
            return answer

        # Exclude windows below goal from all windows at most goal.
        return at_most(goal) - at_most(goal - 1)
```

# [1438. Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/)

**Difficulty:** Medium  |  **Pattern:** Variable-size sliding window / monotonic deques

## Problem statement

Return the length of the longest contiguous subarray whose maximum value minus its minimum value is at most `limit`.

## Examples

1. `nums = [8, 2, 4, 7]`, `limit = 4` → `2`.
2. `nums = [10, 1, 2, 4, 7, 2]`, `limit = 5` → `4`.
3. `nums = [4, 2, 2, 2]`, `limit = 0` → `3`.

## Python 3 signature

```python
class Solution:
    def longestSubarray(self, nums: List[int], limit: int) -> int:
```

## Interview-grade solution

```python
from collections import deque

class Solution:
    def longestSubarray(self, nums: list[int], limit: int) -> int:
        minimums = deque()
        maximums = deque()
        left = 0
        best = 0

        for right, value in enumerate(nums):
            while minimums and nums[minimums[-1]] >= value:
                minimums.pop()
            while maximums and nums[maximums[-1]] <= value:
                maximums.pop()
            minimums.append(right)
            maximums.append(right)

            while nums[maximums[0]] - nums[minimums[0]] > limit:
                if minimums[0] == left:
                    minimums.popleft()
                if maximums[0] == left:
                    maximums.popleft()
                left += 1

            best = max(best, right - left + 1)

        return best
```

## Dry run 1

Input: `nums = [8, 2, 4, 7]`, `limit = 4`

| `right` | Value | `left` after shrink | `minimums` (index:value) | `maximums` (index:value) | `best` |
|---:|---:|---:|---|---|---:|
| - | - | 0 | `[]` | `[]` | 0 |
| 0 | 8 | 0 | `[0:8]` | `[0:8]` | 1 |
| 1 | 2 | 1 | `[1:2]` | `[1:2]` | 1 |
| 2 | 4 | 1 | `[1:2, 2:4]` | `[2:4]` | 2 |
| 3 | 7 | 2 | `[2:4, 3:7]` | `[3:7]` | 2 |

Result: `2`

## Dry run 2

Input: `nums = [10, 1, 2, 4, 7, 2]`, `limit = 5`

| `right` | Value | `left` after shrink | `minimums` (index:value) | `maximums` (index:value) | `best` |
|---:|---:|---:|---|---|---:|
| - | - | 0 | `[]` | `[]` | 0 |
| 0 | 10 | 0 | `[0:10]` | `[0:10]` | 1 |
| 1 | 1 | 1 | `[1:1]` | `[1:1]` | 1 |
| 2 | 2 | 1 | `[1:1, 2:2]` | `[2:2]` | 2 |
| 3 | 4 | 1 | `[1:1, 2:2, 3:4]` | `[3:4]` | 3 |
| 4 | 7 | 2 | `[2:2, 3:4, 4:7]` | `[4:7]` | 3 |
| 5 | 2 | 2 | `[5:2]` | `[4:7, 5:2]` | 4 |

Result: `4`

## Dry run 3

Input: `nums = [4, 2, 2, 2]`, `limit = 0`

| `right` | Value | `left` after shrink | `minimums` (index:value) | `maximums` (index:value) | `best` |
|---:|---:|---:|---|---|---:|
| - | - | 0 | `[]` | `[]` | 0 |
| 0 | 4 | 0 | `[0:4]` | `[0:4]` | 1 |
| 1 | 2 | 1 | `[1:2]` | `[1:2]` | 1 |
| 2 | 2 | 1 | `[2:2]` | `[2:2]` | 2 |
| 3 | 2 | 1 | `[3:2]` | `[3:2]` | 3 |

Result: `3`

## Time and space complexity

- **Time:** `O(n)`; each index is added to and removed from each deque at most once.
- **Space:** `O(n)` for the two index deques.

## Intuition

Maintain indices in two monotonic deques: one exposes the current minimum and the other the maximum. If their difference exceeds `limit`, move the left edge until the window is valid again. The deque fronts discard expired indices as the window shrinks.

## Fully commented solution

```python
from collections import deque

class Solution:
    def longestSubarray(self, nums: list[int], limit: int) -> int:
        # Keep candidate minimum indices in increasing value order.
        minimums = deque()
        # Keep candidate maximum indices in decreasing value order.
        maximums = deque()
        # Track the current window's left boundary.
        left = 0
        # Preserve the longest window satisfying the max-min limit.
        best = 0

        for right, value in enumerate(nums):
            # Later values no greater than these tails dominate them as minimum candidates.
            while minimums and nums[minimums[-1]] >= value:
                minimums.pop()
            # Later values no smaller than these tails dominate them as maximum candidates.
            while maximums and nums[maximums[-1]] <= value:
                maximums.pop()
            minimums.append(right)
            maximums.append(right)

            # Shrink until the current maximum and minimum fit within the allowed difference.
            while nums[maximums[0]] - nums[minimums[0]] > limit:
                if minimums[0] == left:
                    minimums.popleft()
                if maximums[0] == left:
                    maximums.popleft()
                left += 1

            best = max(best, right - left + 1)

        return best
```

# [594. Longest Harmonious Subsequence](https://leetcode.com/problems/longest-harmonious-subsequence/)

**Difficulty:** Easy  |  **Pattern:** Frequency map

## Problem statement

Find the longest subsequence whose maximum and minimum values differ by exactly `1`. A subsequence may omit elements while keeping the original order; return its length, or `0` if no such subsequence exists.

## Examples

1. `nums = [1, 3, 2, 2, 5, 2, 3, 7]` → `5`.
2. `nums = [1, 2, 3, 4]` → `2`.
3. `nums = [1, 1, 1, 1]` → `0`.

## Python 3 signature

```python
class Solution:
    def findLHS(self, nums: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def findLHS(self, nums: list[int]) -> int:
        counts = {}
        for value in nums:
            counts[value] = counts.get(value, 0) + 1

        answer = 0
        for value, frequency in counts.items():
            answer = max(answer, frequency + counts.get(value + 1, 0))

        return answer
```

## Dry run 1

Input: `nums = [1, 3, 2, 2, 5, 2, 3, 7]`

| Stage | Value | `counts` | Candidate harmonious length | `answer` |
|---|---:|---|---:|---:|
| Initialize | - | `{}` | - | 0 |
| Build map | 1 | `{1: 1}` | - | 0 |
| Build map | 3 | `{1: 1, 3: 1}` | - | 0 |
| Build map | 2 | `{1: 1, 3: 1, 2: 1}` | - | 0 |
| Build map | 2 | `{1: 1, 3: 1, 2: 2}` | - | 0 |
| Build map | 5 | `{1: 1, 3: 1, 2: 2, 5: 1}` | - | 0 |
| Build map | 2 | `{1: 1, 3: 1, 2: 3, 5: 1}` | - | 0 |
| Build map | 3 | `{1: 1, 3: 2, 2: 3, 5: 1}` | - | 0 |
| Build map | 7 | `{1: 1, 3: 2, 2: 3, 5: 1, 7: 1}` | - | 0 |
| Check pair | 1 | Map unchanged | `1 + 3 = 4` | 4 |
| Check pair | 3 | Map unchanged | `2 + 0 = 2` | 4 |
| Check pair | 2 | Map unchanged | `3 + 2 = 5` | 5 |
| Check pair | 5 | Map unchanged | `1 + 0 = 1` | 5 |
| Check pair | 7 | Map unchanged | `1 + 0 = 1` | 5 |

Result: `5`

## Dry run 2

Input: `nums = [1, 2, 3, 4]`

| `value` | `frequency` | `counts[value + 1]` | Candidate length | `answer` |
|---:|---:|---:|---:|---:|
| 1 | 1 | 1 | 2 | 2 |
| 2 | 1 | 1 | 2 | 2 |
| 3 | 1 | 1 | 2 | 2 |
| 4 | 1 | 0 | Not harmonious | 2 |

Result: `2`

## Dry run 3

Input: `nums = [1, 1, 1, 1]`

| `value` | `frequency` | `counts[value + 1]` | Candidate length | `answer` |
|---:|---:|---:|---|---:|
| 1 | 4 | 0 | Not harmonious | 0 |

Result: `0`

## Time and space complexity

- **Time:** `O(n)` average; count all values and inspect each distinct value once.
- **Space:** `O(n)` for the frequency map.

## Intuition

A harmonious subsequence can contain only two adjacent values, `x` and `x + 1`; their combined frequencies give the longest subsequence for that pair. Count values once, then inspect each value's next integer.

## Fully commented solution

```python
class Solution:
    def findLHS(self, nums: list[int]) -> int:
        # Count each value so candidate subsequence lengths can be computed by frequency.
        counts = {}
        for value in nums:
            counts[value] = counts.get(value, 0) + 1

        # Zero is the correct fallback when no adjacent-value pair exists.
        answer = 0
        for value, frequency in counts.items():
            # A harmonious subsequence uses exactly value and value + 1.
            answer = max(answer, frequency + counts.get(value + 1, 0))

        return answer
```

# [1176. Diet Plan Performance](https://leetcode.com/problems/diet-plan-performance/)

**Difficulty:** Easy  |  **Pattern:** Fixed-size sliding window / score each window

## Problem statement

For every consecutive `k`-day window, compare its calorie sum with `lower` and `upper`: subtract one point if the sum is below `lower`, add one if above `upper`, and make no change when it is within the inclusive range. Return the final points.

## Examples

1. `calories = [1, 2, 3, 4, 5]`, `k = 1`, `lower = 3`, `upper = 3` → `0`.
2. `calories = [3, 2]`, `k = 2`, `lower = 0`, `upper = 1` → `1`.
3. `calories = [6, 5, 0, 0]`, `k = 2`, `lower = 1`, `upper = 5` → `0`.

## Python 3 signature

```python
class Solution:
    def dietPlanPerformance(self, calories: List[int], k: int, lower: int, upper: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def dietPlanPerformance(self, calories: list[int], k: int, lower: int, upper: int) -> int:
        window_sum = sum(calories[:k])
        points = 0

        if window_sum < lower:
            points -= 1
        elif window_sum > upper:
            points += 1

        for right in range(k, len(calories)):
            window_sum += calories[right] - calories[right - k]
            if window_sum < lower:
                points -= 1
            elif window_sum > upper:
                points += 1

        return points
```

## Dry run 1

Input: `calories = [1, 2, 3, 4, 5]`, `k = 1`, `lower = 3`, `upper = 3`

| `right` | Incoming | Outgoing | `window_sum` | `points` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | 1 | -1 | Initialize the first window; sum is below `lower` |
| 1 | 2 | 1 | 2 | -2 | Below `lower`, subtract one point |
| 2 | 3 | 2 | 3 | -2 | Inside the inclusive range, no point change |
| 3 | 4 | 3 | 4 | -1 | Above `upper`, add one point |
| 4 | 5 | 4 | 5 | 0 | Above `upper`, add one point |

Result: `0`

## Dry run 2

Input: `calories = [3, 2]`, `k = 2`, `lower = 0`, `upper = 1`

| Stage | `window_sum` | `points` | Action |
|---|---:|---:|---|
| Initialize | 5 | 0 | The first and only two-day window is above `upper` |
| Score window | 5 | 1 | Add one point |

Result: `1`

## Dry run 3

Input: `calories = [6, 5, 0, 0]`, `k = 2`, `lower = 1`, `upper = 5`

| `right` | Incoming | Outgoing | `window_sum` | `points` | Action |
|---:|---:|---:|---:|---:|---|
| - | - | - | 11 | 1 | Initialize; first window is above `upper` |
| 2 | 0 | 6 | 5 | 1 | Window is within bounds |
| 3 | 0 | 5 | 0 | 0 | Window is below `lower`, subtract one point |

Result: `0`

## Time and space complexity

- **Time:** `O(n)`; initialize one window and update each following sum in constant time.
- **Space:** `O(1)` extra space.

## Intuition

Each day contributes to exactly one window as it enters and one as it leaves. Keep the current `k`-day sum, adjust it by the incoming and outgoing calories, and score each window independently against the two thresholds.

## Fully commented solution

```python
class Solution:
    def dietPlanPerformance(self, calories: list[int], k: int, lower: int, upper: int) -> int:
        # Initialize the sum for the first complete k-day window.
        window_sum = sum(calories[:k])
        # Accumulate one point change for each window as it is evaluated.
        points = 0

        if window_sum < lower:
            points -= 1
        elif window_sum > upper:
            points += 1

        for right in range(k, len(calories)):
            # Slide one day by adding the new calorie value and removing the old one.
            window_sum += calories[right] - calories[right - k]
            if window_sum < lower:
                points -= 1
            elif window_sum > upper:
                points += 1

        return points
```

# [1652. Defuse the Bomb](https://leetcode.com/problems/defuse-the-bomb/)

**Difficulty:** Easy  |  **Pattern:** Circular window / modular indexing

## Problem statement

Given a circular array `code` and integer `k`, return a new array where each position is replaced by the sum of the next `k` values if `k > 0`, the previous `|k|` values if `k < 0`, or zero if `k == 0`. Values wrap around the ends of the array.

## Examples

1. `code = [5, 7, 1, 4]`, `k = 3` → `[12, 10, 16, 13]`.
2. `code = [1, 2, 3, 4]`, `k = 0` → `[0, 0, 0, 0]`.
3. `code = [2, 4, 9, 3]`, `k = -2` → `[12, 5, 6, 13]`.

## Python 3 signature

```python
class Solution:
    def decrypt(self, code: List[int], k: int) -> List[int]:
```

## Interview-grade solution

```python
class Solution:
    def decrypt(self, code: list[int], k: int) -> list[int]:
        n = len(code)
        answer = [0] * n

        if k == 0:
            return answer

        for i in range(n):
            total = 0
            step = 1 if k > 0 else -1
            for distance in range(1, abs(k) + 1):
                total += code[(i + step * distance) % n]
            answer[i] = total

        return answer
```

## Dry run 1

Input: `code = [5, 7, 1, 4]`, `k = 3`

| `i` | `step` | Wrapped indices used | `total` | `answer` so far |
|---:|---:|---|---:|---|
| - | - | - | - | `[0, 0, 0, 0]` |
| 0 | 1 | `1, 2, 3` → `7 + 1 + 4` | 12 | `[12, 0, 0, 0]` |
| 1 | 1 | `2, 3, 0` → `1 + 4 + 5` | 10 | `[12, 10, 0, 0]` |
| 2 | 1 | `3, 0, 1` → `4 + 5 + 7` | 16 | `[12, 10, 16, 0]` |
| 3 | 1 | `0, 1, 2` → `5 + 7 + 1` | 13 | `[12, 10, 16, 13]` |

Result: `[12, 10, 16, 13]`

## Dry run 2

Input: `code = [1, 2, 3, 4]`, `k = 0`

| Stage | `answer` | Action |
|---|---|---|
| Initialize | `[0, 0, 0, 0]` | Prepare one output per input position |
| Return | `[0, 0, 0, 0]` | With `k == 0`, no neighboring values are summed |

Result: `[0, 0, 0, 0]`

## Dry run 3

Input: `code = [2, 4, 9, 3]`, `k = -2`

| `i` | `step` | Wrapped indices used | `total` | `answer` so far |
|---:|---:|---|---:|---|
| - | - | - | - | `[0, 0, 0, 0]` |
| 0 | -1 | `3, 2` → `3 + 9` | 12 | `[12, 0, 0, 0]` |
| 1 | -1 | `0, 3` → `2 + 3` | 5 | `[12, 5, 0, 0]` |
| 2 | -1 | `1, 0` → `4 + 2` | 6 | `[12, 5, 6, 0]` |
| 3 | -1 | `2, 1` → `9 + 4` | 13 | `[12, 5, 6, 13]` |

Result: `[12, 5, 6, 13]`

## Time and space complexity

- **Time:** `O(n * |k|)`; sum `|k|` circular neighbors for each position.
- **Space:** `O(n)` for the returned array.

## Intuition

For each output position, choose a direction based on the sign of `k` and sum the next `|k|` circular elements. Modulo maps every stepped index back into the array. When `k` is zero, the initialized zero array is already the answer.

## Fully commented solution

```python
class Solution:
    def decrypt(self, code: list[int], k: int) -> list[int]:
        # Keep the array length for output sizing and circular index wrapping.
        n = len(code)
        # Each position receives a sum; zero is already correct when k is zero.
        answer = [0] * n

        if k == 0:
            return answer

        for i in range(n):
            # Accumulate the selected neighbors for this output position.
            total = 0
            # Positive k looks forward; negative k looks backward around the circle.
            step = 1 if k > 0 else -1
            for distance in range(1, abs(k) + 1):
                # Modulo wraps indices across either end of the circular array.
                total += code[(i + step * distance) % n]
            answer[i] = total

        return answer
```

# [1763. Longest Nice Substring](https://leetcode.com/problems/longest-nice-substring/)

**Difficulty:** Easy  |  **Pattern:** Divide and conquer / character set

## Problem statement

A substring is nice if every letter that appears has both its lowercase and uppercase forms present. Return the longest nice substring; if multiple answers have the same maximum length, return the leftmost one.

## Examples

1. `s = "YazaAay"` → `"aAa"`.
2. `s = "Bb"` → `"Bb"`.
3. `s = "c"` → `""`.

## Python 3 signature

```python
class Solution:
    def longestNiceSubstring(self, s: str) -> str:
```

## Interview-grade solution

```python
class Solution:
    def longestNiceSubstring(self, s: str) -> str:
        if len(s) < 2:
            return ""

        characters = set(s)
        if all(
            char.lower() in characters and char.upper() in characters
            for char in characters
        ):
            return s

        for i, char in enumerate(s):
            if char.lower() not in characters or char.upper() not in characters:
                left = self.longestNiceSubstring(s[:i])
                right = self.longestNiceSubstring(s[i + 1:])
                return left if len(left) >= len(right) else right

        return ""
```

## Dry run 1

Input: `s = "YazaAay"`

| Call input | First unpaired character | Split | Left result | Right result | Returned |
|---|---|---|---|---|---|
| `"YazaAay"` | `z` (`Z` is absent) | `"Ya"` / `"aAay"` | `""` | `"aAa"` | `"aAa"` |
| `"Ya"` | `Y` (`y` is absent) | `""` / `"a"` | `""` | `""` | `""` |
| `"aAay"` | `y` (`Y` is absent) | `"aAa"` / `""` | `"aAa"` | `""` | `"aAa"` |
| `"aAa"` | - | Entire string is nice | - | - | `"aAa"` |

Result: `"aAa"`

## Dry run 2

Input: `s = "Bb"`

| `s` | `characters` | Check | Returned |
|---|---|---|---|
| `"Bb"` | `{'B', 'b'}` | Both cases exist for each letter | `"Bb"` |

Result: `"Bb"`

## Dry run 3

Input: `s = "c"`

| `s` | Length check | Returned |
|---|---|---|
| `"c"` | Length is less than 2 | `""` |

Result: `""`

## Time and space complexity

- **Time:** `O(n^2)` worst case from repeated scans and substring splits.
- **Space:** `O(n)` recursion depth; recursive substring copies and character sets can require `O(n^2)` total temporary space in the worst case.

## Intuition

If a character appears without its opposite case, no nice substring can cross that position. Split there and recursively solve both sides. If every character has both cases, the entire current string is already the longest nice substring for that call. Choosing the left result on ties preserves the leftmost answer.

## Fully commented solution

```python
class Solution:
    def longestNiceSubstring(self, s: str) -> str:
        # A nice substring needs at least two positions for a letter and its opposite case.
        if len(s) < 2:
            return ""

        # Use membership checks to find letters whose opposite case is absent.
        characters = set(s)
        if all(
            char.lower() in characters and char.upper() in characters
            for char in characters
        ):
            # If every letter is paired, this whole substring is a valid candidate.
            return s

        for i, char in enumerate(s):
            if char.lower() not in characters or char.upper() not in characters:
                # No nice substring can cross this unpaired character, so solve each side.
                left = self.longestNiceSubstring(s[:i])
                right = self.longestNiceSubstring(s[i + 1:])
                # Keep the left answer on ties to satisfy the leftmost-result requirement.
                return left if len(left) >= len(right) else right

        return ""
```

# [1876. Substrings of Size Three with Distinct Characters](https://leetcode.com/problems/substrings-of-size-three-with-distinct-characters/)

**Difficulty:** Easy  |  **Pattern:** Fixed-size window / distinctness check

## Problem statement

Count the length-three contiguous substrings in `s` whose three characters are all different.

## Examples

1. `s = "xyzzaz"` → `1`.
2. `s = "aababcabc"` → `4`.
3. `s = "aaa"` → `0`.

## Python 3 signature

```python
class Solution:
    def countGoodSubstrings(self, s: str) -> int:
```

## Interview-grade solution

```python
class Solution:
    def countGoodSubstrings(self, s: str) -> int:
        answer = 0

        for right in range(2, len(s)):
            if s[right] != s[right - 1] and s[right] != s[right - 2] and s[right - 1] != s[right - 2]:
                answer += 1

        return answer
```

## Dry run 1

Input: `s = "xyzzaz"`

| `right` | Three-character window | All distinct? | `answer` |
|---:|---|---|---:|
| - | - | - | 0 |
| 2 | `"xyz"` | Yes | 1 |
| 3 | `"yzz"` | No, repeated `z` | 1 |
| 4 | `"zza"` | No, repeated `z` | 1 |
| 5 | `"zaz"` | No, repeated `z` | 1 |

Result: `1`

## Dry run 2

Input: `s = "aababcabc"`

| `right` | Three-character window | All distinct? | `answer` |
|---:|---|---|---:|
| - | - | - | 0 |
| 2 | `"aab"` | No | 0 |
| 3 | `"aba"` | No | 0 |
| 4 | `"bab"` | No | 0 |
| 5 | `"abc"` | Yes | 1 |
| 6 | `"bca"` | Yes | 2 |
| 7 | `"cab"` | Yes | 3 |
| 8 | `"abc"` | Yes | 4 |

Result: `4`

## Dry run 3

Input: `s = "aaa"`

| `right` | Three-character window | All distinct? | `answer` |
|---:|---|---|---:|
| - | - | - | 0 |
| 2 | `"aaa"` | No | 0 |

Result: `0`

## Time and space complexity

- **Time:** `O(n)`; inspect each length-three window once.
- **Space:** `O(1)` extra space.

## Intuition

Each possible length-three window is identified by its right endpoint. Compare the three characters pairwise; the window is good exactly when no pair is equal.

## Fully commented solution

```python
class Solution:
    def countGoodSubstrings(self, s: str) -> int:
        # Count windows that have exactly three positions and no repeated character.
        answer = 0

        for right in range(2, len(s)):
            # Compare every pair in the current size-three window for distinctness.
            if s[right] != s[right - 1] and s[right] != s[right - 2] and s[right - 1] != s[right - 2]:
                answer += 1

        return answer
```

# [1984. Minimum Difference Between Highest and Lowest of K Scores](https://leetcode.com/problems/minimum-difference-between-highest-and-lowest-of-k-scores/)

**Difficulty:** Easy  |  **Pattern:** Sorting / fixed-size window

## Problem statement

Choose any `k` scores and return the smallest possible difference between the highest and lowest chosen scores.

## Examples

1. `nums = [9, 4, 1, 7]`, `k = 2` → `2`.
2. `nums = [90, 100, 110, 120, 130]`, `k = 3` → `20`.
3. `nums = [5]`, `k = 1` → `0`.

## Python 3 signature

```python
class Solution:
    def minimumDifference(self, nums: List[int], k: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def minimumDifference(self, nums: list[int], k: int) -> int:
        nums.sort()
        return min(nums[i + k - 1] - nums[i] for i in range(len(nums) - k + 1))
```

## Dry run 1

Input: `nums = [9, 4, 1, 7]`, `k = 2`

| Stage | Sorted scores | Window | Difference | `best` |
|---|---|---|---:|---:|
| Initialize | `[1, 4, 7, 9]` | - | - | - |
| Check | `[1, 4, 7, 9]` | `[1, 4]` | 3 | 3 |
| Check | `[1, 4, 7, 9]` | `[4, 7]` | 3 | 3 |
| Check | `[1, 4, 7, 9]` | `[7, 9]` | 2 | 2 |

Result: `2`

## Dry run 2

Input: `nums = [90, 100, 110, 120, 130]`, `k = 3`

| Window | Difference | `best` |
|---|---:|---:|
| `[90, 100, 110]` | 20 | 20 |
| `[100, 110, 120]` | 20 | 20 |
| `[110, 120, 130]` | 20 | 20 |

Result: `20`

## Dry run 3

Input: `nums = [5]`, `k = 1`

| Stage | Window | Difference |
|---|---|---:|
| Sort | `[5]` | - |
| Check | `[5]` | `5 - 5 = 0` |

Result: `0`

## Time and space complexity

- **Time:** `O(n log n)` for sorting plus `O(n)` to inspect all size-`k` windows.
- **Space:** `O(n)` worst-case temporary space for Python's in-place sort.
- **Input behavior:** The parent solution sorts `nums` in place.

## Intuition

After sorting, the best group of `k` scores must be contiguous: any gap between selected scores can only widen the range. Check each consecutive window and minimize its last value minus its first.

## Fully commented solution

```python
class Solution:
    def minimumDifference(self, nums: list[int], k: int) -> int:
        # Sorting puts the scores in an order where minimum-range groups are contiguous.
        nums.sort()
        # For each size-k window, its endpoints are its minimum and maximum scores.
        return min(nums[i + k - 1] - nums[i] for i in range(len(nums) - k + 1))
```

# [2269. Find the K-Beauty of a Number](https://leetcode.com/problems/find-the-k-beauty-of-a-number/)

**Difficulty:** Easy  |  **Pattern:** Fixed-size digit window

## Problem statement

The k-beauty of `num` is the number of length-`k` substrings of its decimal representation that are nonzero divisors of `num`. Count every substring position separately.

## Examples

1. `num = 240`, `k = 2` → `2`.
2. `num = 430043`, `k = 2` → `2`.
3. `num = 10`, `k = 1` → `1`.

## Python 3 signature

```python
class Solution:
    def divisorSubstrings(self, num: int, k: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def divisorSubstrings(self, num: int, k: int) -> int:
        digits = str(num)
        answer = 0

        for left in range(len(digits) - k + 1):
            value = int(digits[left:left + k])
            if value != 0 and num % value == 0:
                answer += 1

        return answer
```

## Dry run 1

Input: `num = 240`, `k = 2`

| `left` | Digit substring | `value` | Nonzero divisor? | `answer` |
|---:|---|---:|---|---:|
| - | - | - | - | 0 |
| 0 | `"24"` | 24 | Yes (`240 % 24 == 0`) | 1 |
| 1 | `"40"` | 40 | Yes (`240 % 40 == 0`) | 2 |

Result: `2`

## Dry run 2

Input: `num = 430043`, `k = 2`

| `left` | Digit substring | `value` | Nonzero divisor? | `answer` |
|---:|---|---:|---|---:|
| - | - | - | - | 0 |
| 0 | `"43"` | 43 | Yes | 1 |
| 1 | `"30"` | 30 | No | 1 |
| 2 | `"00"` | 0 | No; zero is skipped | 1 |
| 3 | `"04"` | 4 | No | 1 |
| 4 | `"43"` | 43 | Yes | 2 |

Result: `2`

## Dry run 3

Input: `num = 10`, `k = 1`

| `left` | Digit substring | `value` | Nonzero divisor? | `answer` |
|---:|---|---:|---|---:|
| - | - | - | - | 0 |
| 0 | `"1"` | 1 | Yes | 1 |
| 1 | `"0"` | 0 | No; zero is skipped | 1 |

Result: `1`

## Time and space complexity

- **Time:** `O(d * k)` where `d` is the number of decimal digits; each substring conversion may inspect `k` digits.
- **Space:** `O(d)` for the decimal representation.

## Intuition

Enumerate each possible length-`k` digit window, convert it to an integer, and count it only if it is nonzero and divides `num`. Leading zeros are naturally handled by integer conversion, while zero must be skipped to avoid division by zero.

## Fully commented solution

```python
class Solution:
    def divisorSubstrings(self, num: int, k: int) -> int:
        # String form makes each contiguous decimal digit window easy to select.
        digits = str(num)
        # Count qualifying window positions, including repeated values at different positions.
        answer = 0

        for left in range(len(digits) - k + 1):
            # Convert this k-digit slice; leading zeros become part of the integer value.
            value = int(digits[left:left + k])
            # Zero cannot divide num, so test nonzero before applying modulo.
            if value != 0 and num % value == 0:
                answer += 1

        return answer
```

# [2379. Minimum Recolors to Get K Consecutive Black Blocks](https://leetcode.com/problems/minimum-recolors-to-get-k-consecutive-black-blocks/)

**Difficulty:** Easy  |  **Pattern:** Fixed-size sliding window / minimize white count

## Problem statement

Given a string of black (`B`) and white (`W`) blocks, find the minimum number of white blocks that must be recolored so some contiguous group of `k` blocks is all black.

## Examples

1. `blocks = "WBBWWBBWBW"`, `k = 7` → `3`.
2. `blocks = "WBWBBBW"`, `k = 2` → `0`.
3. `blocks = "WWWW"`, `k = 3` → `3`.

## Python 3 signature

```python
class Solution:
    def minimumRecolors(self, blocks: str, k: int) -> int:
```

## Interview-grade solution

```python
class Solution:
    def minimumRecolors(self, blocks: str, k: int) -> int:
        whites = sum(char == "W" for char in blocks[:k])
        answer = whites

        for right in range(k, len(blocks)):
            whites += blocks[right] == "W"
            whites -= blocks[right - k] == "W"
            answer = min(answer, whites)

        return answer
```

## Dry run 1

Input: `blocks = "WBBWWBBWBW"`, `k = 7`

| `right` | Incoming | Outgoing | Current window | `whites` | `answer` |
|---:|---|---|---|---:|---:|
| - | - | - | `"WBBWWBB"` | 3 | 3 |
| 7 | `W` | `W` | `"BBWWBBW"` | 3 | 3 |
| 8 | `B` | `B` | `"BWWBBWB"` | 3 | 3 |
| 9 | `W` | `B` | `"WWBBWBW"` | 4 | 3 |

Result: `3`

## Dry run 2

Input: `blocks = "WBWBBBW"`, `k = 2`

| `right` | Incoming | Outgoing | Current window | `whites` | `answer` |
|---:|---|---|---|---:|---:|
| - | - | - | `"WB"` | 1 | 1 |
| 2 | `W` | `W` | `"BW"` | 1 | 1 |
| 3 | `B` | `B` | `"WB"` | 1 | 1 |
| 4 | `B` | `W` | `"BB"` | 0 | 0 |
| 5 | `B` | `B` | `"BB"` | 0 | 0 |
| 6 | `W` | `B` | `"BW"` | 1 | 0 |

Result: `0`

## Dry run 3

Input: `blocks = "WWWW"`, `k = 3`

| `right` | Incoming | Outgoing | Current window | `whites` | `answer` |
|---:|---|---|---|---:|---:|
| - | - | - | `"WWW"` | 3 | 3 |
| 3 | `W` | `W` | `"WWW"` | 3 | 3 |

Result: `3`

## Time and space complexity

- **Time:** `O(n)`; update the white count once per slide.
- **Space:** `O(1)` extra space.

## Intuition

For any length-`k` window, every white block must be recolored and every black block can stay. Thus the number of recolors needed is exactly the white count. Maintain that count as each fixed-size window slides and return its minimum.

## Fully commented solution

```python
class Solution:
    def minimumRecolors(self, blocks: str, k: int) -> int:
        # Count recolors needed for the first complete window.
        whites = sum(char == "W" for char in blocks[:k])
        # The first window is a valid candidate for the minimum.
        answer = whites

        for right in range(k, len(blocks)):
            # Add the incoming block if it is white.
            whites += blocks[right] == "W"
            # Remove the outgoing block's contribution if it was white.
            whites -= blocks[right - k] == "W"
            answer = min(answer, whites)

        return answer
```
