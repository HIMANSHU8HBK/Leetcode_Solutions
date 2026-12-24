# Sliding Window Pattern Mastery

LeetCode problem list: https://leetcode.com/problem-list/sliding-window/

A practical notes document for studying the Sliding Window pattern on LeetCode.

> Sliding Window is a specialized two-pointer technique for maintaining a contiguous range while updating its state incrementally. Problems overlap with strings, arrays, frequency maps, prefix sums, and monotonic queues, so each problem is grouped by the primary idea it teaches.

---

## 1. What is the Sliding Window pattern?

Use Sliding Window when:
- the problem asks about a contiguous subarray or substring
- a window has a fixed size k
- a window must satisfy an at-most, at-least, or exact condition
- you need the longest, shortest, maximum, minimum, or count of valid ranges
- the state of a window can be updated when one value enters and one value leaves

Typical idea:
- expand the right side to include new values
- update the window state
- shrink the left side when the window becomes invalid
- record the answer while the window satisfies the invariant

The central invariant is:

> The current window always represents exactly the range described by the maintained state.

---

## 2. Sub-pattern map

### A. Fixed-size windows

Core idea: the window always contains exactly k elements. Add the incoming value and remove the outgoing value in O(1).

| Problem | Difficulty | Why it belongs |
|---|---:|---|
| [643. Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/) | Easy | Fixed-size running sum. |
| [1456. Maximum Number of Vowels in a Substring of Given Length](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/) | Medium | Fixed-size frequency/count state. |
| [1343. Number of Sub-arrays of Size K and Average Greater than or Equal to Threshold](https://leetcode.com/problems/number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold/) | Medium | Count fixed windows satisfying a sum condition. |
| [567. Permutation in String](https://leetcode.com/problems/permutation-in-string/) | Medium | Fixed-size frequency-map window. |
| [438. Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/) | Medium | Find every fixed-size frequency match. |
| [1052. Grumpy Bookstore Owner](https://leetcode.com/problems/grumpy-bookstore-owner/) | Medium | Fixed window maximizes recoverable value. |
| [1423. Maximum Points You Can Obtain from Cards](https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards/) | Medium | Complement window transforms edge selection into a fixed window. |
| [2461. Maximum Sum of Distinct Subarrays With Length K](https://leetcode.com/problems/maximum-sum-of-distinct-subarrays-with-length-k/) | Medium | Fixed-size sum plus distinctness state. |

#### Solution: [643. Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/) - Easy

```python
class Solution:
    def findMaxAverage(self, nums, k):
        window_sum = sum(nums[:k])
        best_sum = window_sum

        for right in range(k, len(nums)):
            window_sum += nums[right] - nums[right - k]
            best_sum = max(best_sum, window_sum)

        return best_sum / k
```

Why it works: every next window differs by one incoming and one outgoing value, so the sum is updated in O(1).

Time complexity is O(n), and extra space is O(1).

#### Solution: [1456. Maximum Number of Vowels in a Substring of Given Length](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/) - Medium

```python
class Solution:
    def maxVowels(self, s, k):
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

Why it works: maintain the number of vowels in the current length-k window instead of recounting each substring.

Time complexity is O(n), and extra space is O(1) aside from the constant-size vowel set.

#### Solution: [1343. Number of Sub-arrays of Size K and Average Greater than or Equal to Threshold](https://leetcode.com/problems/number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold/) - Medium

```python
class Solution:
    def numOfSubarrays(self, arr, k, threshold):
        target_sum = k * threshold
        window_sum = sum(arr[:k])
        answer = int(window_sum >= target_sum)

        for right in range(k, len(arr)):
            window_sum += arr[right] - arr[right - k]
            if window_sum >= target_sum:
                answer += 1

        return answer
```

Why it works: because k is fixed, average >= threshold is equivalent to sum >= k * threshold.

Time complexity is O(n), and extra space is O(1).

---

### B. Variable-size windows with an at-most condition

Core idea: expand the right pointer, then shrink from the left until the window satisfies an at-most constraint.

| Problem | Difficulty | Why it belongs |
|---|---:|---|
| [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) | Medium | At most one occurrence of each character. |
| [904. Fruit Into Baskets](https://leetcode.com/problems/fruit-into-baskets/) | Medium | Longest window with at most two distinct values. |
| [1004. Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/) | Medium | At most k zero replacements. |
| [2024. Maximize the Confusion of an Exam](https://leetcode.com/problems/maximize-the-confusion-of-an-exam/) | Medium | At most k changes for either character. |
| [2958. Length of Longest Subarray With at Most K Frequency](https://leetcode.com/problems/length-of-longest-subarray-with-at-most-k-frequency/) | Medium | Frequency cap inside a variable window. |
| [340. Longest Substring with At Most K Distinct Characters](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/) | Medium | Classic distinct-count window. |

#### Solution: [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) - Medium

```python
class Solution:
    def lengthOfLongestSubstring(self, s):
        last_seen = {}
        left = 0
        best = 0

        for right, character in enumerate(s):
            if character in last_seen and last_seen[character] >= left:
                left = last_seen[character] + 1
            last_seen[character] = right
            best = max(best, right - left + 1)

        return best
```

Why it works: when a repeated character appears inside the current window, move left just beyond its previous occurrence.

#### Solution: [904. Fruit Into Baskets](https://leetcode.com/problems/fruit-into-baskets/) - Medium

```python
class Solution:
    def totalFruit(self, fruits):
        counts = {}
        left = 0
        best = 0

        for right, fruit in enumerate(fruits):
            counts[fruit] = counts.get(fruit, 0) + 1

            while len(counts) > 2:
                outgoing = fruits[left]
                counts[outgoing] -= 1
                if counts[outgoing] == 0:
                    del counts[outgoing]
                left += 1

            best = max(best, right - left + 1)

        return best
```

Why it works: the current window is always the longest valid range ending at right with no more than two fruit types.

#### Solution: [1004. Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/) - Medium

```python
class Solution:
    def longestOnes(self, nums, k):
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

Why it works: shrink only when the window uses more than k zero replacements, leaving every recorded window valid.

---

### C. Variable-size windows with a minimum or threshold condition

Core idea: expand until the condition becomes true, then shrink aggressively to find the shortest or count all valid windows.

| Problem | Difficulty | Why it belongs |
|---|---:|---|
| [209. Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) | Medium | Shortest positive-sum window reaching a target. |
| [713. Subarray Product Less Than K](https://leetcode.com/problems/subarray-product-less-than-k/) | Medium | Count valid product windows. |
| [76. Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) | Hard | Smallest window containing required frequencies. |
| [1358. Number of Substrings Containing All Three Characters](https://leetcode.com/problems/number-of-substrings-containing-all-three-characters/) | Medium | Count suffixes after the window becomes valid. |
| [1234. Replace the Substring for Balanced String](https://leetcode.com/problems/replace-the-substring-for-balanced-string/) | Medium | Find the smallest replaceable window. |
| [1658. Minimum Operations to Reduce X to Zero](https://leetcode.com/problems/minimum-operations-to-reduce-x-to-zero/) | Medium | Complement transformation to longest valid window. |

#### Solution: [209. Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) - Medium

```python
class Solution:
    def minSubArrayLen(self, target, nums):
        left = 0
        current_sum = 0
        best = float('inf')

        for right, value in enumerate(nums):
            current_sum += value
            while current_sum >= target:
                best = min(best, right - left + 1)
                current_sum -= nums[left]
                left += 1

        return 0 if best == float('inf') else best
```

Why it works: once the sum reaches the target, removing values from the left finds the shortest valid window ending at right.

#### Solution: [76. Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/) - Hard

```python
from collections import Counter

class Solution:
    def minWindow(self, s, t):
        need = Counter(t)
        missing = len(t)
        left = 0
        best_start = 0
        best_length = float('inf')

        for right, character in enumerate(s):
            if need[character] > 0:
                missing -= 1
            need[character] -= 1

            while missing == 0:
                if right - left + 1 < best_length:
                    best_start = left
                    best_length = right - left + 1

                outgoing = s[left]
                need[outgoing] += 1
                if need[outgoing] > 0:
                    missing += 1
                left += 1

        return '' if best_length == float('inf') else s[best_start:best_start + best_length]
```

Why it works: `missing` tracks how many required characters are still absent, so the left pointer can shrink exactly while the window remains valid.

#### Solution: [713. Subarray Product Less Than K](https://leetcode.com/problems/subarray-product-less-than-k/) - Medium

```python
class Solution:
    def numSubarrayProductLessThanK(self, nums, k):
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

Why it works: after shrinking to a valid product window, every subarray ending at right and starting from left through right is also valid.

---

### D. Exact-count and frequency-map windows

Core idea: maintain counts, then use either a fixed-size window or the difference between two at-most counts.

| Problem | Difficulty | Why it belongs |
|---|---:|---|
| [438. Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/) | Medium | Exact frequency match in a fixed window. |
| [567. Permutation in String](https://leetcode.com/problems/permutation-in-string/) | Medium | Exact frequency match with a boolean answer. |
| [992. Subarrays with K Different Integers](https://leetcode.com/problems/subarrays-with-k-different-integers/) | Hard | Exactly k = atMost(k) - atMost(k - 1). |
| [1248. Count Number of Nice Subarrays](https://leetcode.com/problems/count-number-of-nice-subarrays/) | Medium | Exact odd-count window. |
| [930. Binary Subarrays With Sum](https://leetcode.com/problems/binary-subarrays-with-sum/) | Medium | Exact sum using two at-most counts. |
| [1456. Maximum Number of Vowels in a Substring of Given Length](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/) | Medium | Fixed frequency property. |

#### Solution: [438. Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/) - Medium

```python
from collections import Counter

class Solution:
    def findAnagrams(self, s, p):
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

Why it works: every window has exactly the pattern length, so equality of the frequency maps is exactly the anagram condition.

#### Solution: [992. Subarrays with K Different Integers](https://leetcode.com/problems/subarrays-with-k-different-integers/) - Hard

```python
class Solution:
    def subarraysWithKDistinct(self, nums, k):
        def at_most(limit):
            counts = {}
            left = 0
            answer = 0

            for right, value in enumerate(nums):
                counts[value] = counts.get(value, 0) + 1
                while len(counts) > limit:
                    outgoing = nums[left]
                    counts[outgoing] -= 1
                    if counts[outgoing] == 0:
                        del counts[outgoing]
                    left += 1
                answer += right - left + 1

            return answer

        return at_most(k) - at_most(k - 1)
```

Why it works: every window with exactly k distinct values is counted in at-most-k but excluded from at-most-(k-1).

---

### E. Monotonic deque windows

Core idea: maintain a deque of useful candidates so the maximum or minimum of the current window is available in O(1).

| Problem | Difficulty | Why it belongs |
|---|---:|---|
| [239. Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) | Hard | Decreasing deque stores maximum candidates. |
| [1438. Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/) | Medium | Two deques maintain current minimum and maximum. |
| [862. Shortest Subarray with Sum at Least K](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/) | Hard | Monotonic prefix-sum deque. |
| [1696. Jump Game VI](https://leetcode.com/problems/jump-game-vi/) | Medium | Deque optimizes the maximum DP transition in a window. |

#### Solution: [239. Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/) - Hard

```python
from collections import deque

class Solution:
    def maxSlidingWindow(self, nums, k):
        window = deque()
        result = []

        for right, value in enumerate(nums):
            while window and window[0] <= right - k:
                window.popleft()
            while window and nums[window[-1]] <= value:
                window.pop()
            window.append(right)

            if right >= k - 1:
                result.append(nums[window[0]])

        return result
```

Why it works: indices leave from the front when expired, and dominated smaller values leave from the back, so the front is always the current maximum.

---

### F. Complement and transformation windows

Core idea: turn an edge-removal or replacement problem into finding the longest valid contiguous window.

| Problem | Difficulty | Why it belongs |
|---|---:|---|
| [1423. Maximum Points You Can Obtain from Cards](https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards/) | Medium | Keep the longest middle window after choosing edge cards. |
| [1658. Minimum Operations to Reduce X to Zero](https://leetcode.com/problems/minimum-operations-to-reduce-x-to-zero/) | Medium | Keep the longest subarray whose sum is total - x. |
| [1493. Longest Subarray of 1's After Deleting One Element](https://leetcode.com/problems/longest-subarray-of-1s-after-deleting-one-element/) | Medium | At most one zero in the kept window. |
| [2024. Maximize the Confusion of an Exam](https://leetcode.com/problems/maximize-the-confusion-of-an-exam/) | Medium | At most k opposite answers in the window. |

#### Solution: [1423. Maximum Points You Can Obtain from Cards](https://leetcode.com/problems/maximum-points-you-can-obtain-from-cards/) - Medium

```python
class Solution:
    def maxScore(self, cardPoints, k):
        total = sum(cardPoints)
        window_size = len(cardPoints) - k

        if window_size == 0:
            return total

        window_sum = sum(cardPoints[:window_size])
        smallest_middle = window_sum

        for right in range(window_size, len(cardPoints)):
            window_sum += cardPoints[right] - cardPoints[right - window_size]
            smallest_middle = min(smallest_middle, window_sum)

        return total - smallest_middle
```

Why it works: taking k cards from the ends is equivalent to removing one contiguous middle window of length n-k; minimize that middle sum.

---

### Additional direct solutions for every mapped problem

#### Solution: [340. Longest Substring with At Most K Distinct Characters](https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/) - Medium

```python
class Solution:
    def lengthOfLongestSubstringKDistinct(self, s, k):
        counts = {}
        left = 0
        best = 0

        for right, character in enumerate(s):
            counts[character] = counts.get(character, 0) + 1
            while len(counts) > k:
                outgoing = s[left]
                counts[outgoing] -= 1
                if counts[outgoing] == 0:
                    del counts[outgoing]
                left += 1
            best = max(best, right - left + 1)

        return best
```

Why it works: the window is shrunk until it contains at most k distinct characters, then its length is a valid candidate.

#### Solution: [1052. Grumpy Bookstore Owner](https://leetcode.com/problems/grumpy-bookstore-owner/) - Medium

```python
class Solution:
    def maxSatisfied(self, customers, grumpy, minutes):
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

Why it works: baseline satisfaction is fixed; the window finds the contiguous minutes that recover the most dissatisfied customers.

#### Solution: [1234. Replace the Substring for Balanced String](https://leetcode.com/problems/replace-the-substring-for-balanced-string/) - Medium

```python
from collections import Counter

class Solution:
    def balancedString(self, s):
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

Why it works: the kept outside characters must already fit the balanced limits; the smallest window covering all excess counts is the answer.

#### Solution: [1248. Count Number of Nice Subarrays](https://leetcode.com/problems/count-number-of-nice-subarrays/) - Medium

```python
class Solution:
    def numberOfSubarrays(self, nums, k):
        def at_most(limit):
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

Why it works: exactly k odd numbers equals the number with at most k odds minus the number with at most k-1 odds.

#### Solution: [1358. Number of Substrings Containing All Three Characters](https://leetcode.com/problems/number-of-substrings-containing-all-three-characters/) - Medium

```python
class Solution:
    def numberOfSubstrings(self, s):
        last_seen = [-1, -1, -1]
        answer = 0

        for right, character in enumerate(s):
            last_seen[ord(character) - ord('a')] = right
            answer += min(last_seen) + 1

        return answer
```

Why it works: once all three characters have appeared, every start at or before the earliest last occurrence produces a valid substring ending at right.

#### Solution: [1493. Longest Subarray of 1's After Deleting One Element](https://leetcode.com/problems/longest-subarray-of-1s-after-deleting-one-element/) - Medium

```python
class Solution:
    def longestSubarray(self, nums):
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

Why it works: keep a window with at most one zero, then subtract one from its size because one element must be deleted.

#### Solution: [1658. Minimum Operations to Reduce X to Zero](https://leetcode.com/problems/minimum-operations-to-reduce-x-to-zero/) - Medium

```python
class Solution:
    def minOperations(self, nums, x):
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

Why it works: removing from both ends leaves a middle subarray with sum total-x, so maximize that middle window.

#### Solution: [1696. Jump Game VI](https://leetcode.com/problems/jump-game-vi/) - Medium

```python
from collections import deque

class Solution:
    def maxResult(self, nums, k):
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

Why it works: the deque keeps the largest reachable previous score at its front while removing expired and dominated indices.

#### Solution: [2024. Maximize the Confusion of an Exam](https://leetcode.com/problems/maximize-the-confusion-of-an-exam/) - Medium

```python
class Solution:
    def maxConsecutiveAnswers(self, answerKey, k):
        def longest(target):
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

Why it works: test each target answer separately and allow at most k opposite answers inside the window.

#### Solution: [2461. Maximum Sum of Distinct Subarrays With Length K](https://leetcode.com/problems/maximum-sum-of-distinct-subarrays-with-length-k/) - Medium

```python
class Solution:
    def maximumSubarraySum(self, nums, k):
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

Why it works: the window is always length k, and a window is eligible only when its frequency map contains k distinct values.

#### Solution: [2958. Length of Longest Subarray With at Most K Frequency](https://leetcode.com/problems/length-of-longest-subarray-with-at-most-k-frequency/) - Medium

```python
class Solution:
    def maxSubarrayLength(self, nums, k):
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

Why it works: only the newly added value can violate the frequency cap, so shrink until its count is at most k again.

#### Solution: [567. Permutation in String](https://leetcode.com/problems/permutation-in-string/) - Medium

```python
from collections import Counter

class Solution:
    def checkInclusion(self, s1, s2):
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

Why it works: maintain a window of s1's length and count how many characters are satisfied without comparing complete maps each time.

#### Solution: [862. Shortest Subarray with Sum at Least K](https://leetcode.com/problems/shortest-subarray-with-sum-at-least-k/) - Hard

```python
from collections import deque

class Solution:
    def shortestSubarray(self, nums, k):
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

Why it works: prefix sums turn subarray sums into differences; the deque keeps candidate prefixes increasing and removes dominated or already-valid starts.

#### Solution: [930. Binary Subarrays With Sum](https://leetcode.com/problems/binary-subarrays-with-sum/) - Medium

```python
class Solution:
    def numSubarraysWithSum(self, nums, goal):
        def at_most(limit):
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

Why it works: for binary values, exactly goal is the difference between subarrays with sum at most goal and at most goal-1.

#### Solution: [1438. Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/) - Medium

```python
from collections import deque

class Solution:
    def longestSubarray(self, nums, limit):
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

Why it works: the two monotonic deques expose the current minimum and maximum, so invalid windows can be shrunk in amortized O(1) time.

---

## 3. Quick pattern recognition guide

### Use a fixed-size window when you see:
- substring or subarray of exactly length k
- maximum/minimum/count over every length-k range
- one element entering and one leaving each step

### Use a variable-size window when you see:
- longest or shortest contiguous range satisfying a condition
- at most k changes, zeros, distinct values, or frequency counts
- expand until invalid, then shrink until valid

### Use a frequency map when you see:
- anagram or permutation
- required character counts
- distinct-element limits
- exact counts that can be expressed as a difference of at-most counts

### Use a monotonic deque when you see:
- maximum/minimum for every sliding window
- a range condition involving both current maximum and minimum
- DP transitions restricted to the previous k positions

---

## 4. Core templates

### Fixed-size window

```python
window = sum(nums[:k])
answer = window

for right in range(k, len(nums)):
    window += nums[right] - nums[right - k]
    answer = update(answer, window)
```

### Longest valid variable window

```python
left = 0
for right, value in enumerate(nums):
    add(value)

    while window_is_invalid:
        remove(nums[left])
        left += 1

    answer = max(answer, right - left + 1)
```

### Count valid windows

```python
left = 0
for right, value in enumerate(nums):
    add(value)
    while window_is_invalid:
        remove(nums[left])
        left += 1
    answer += right - left + 1
```

### Exactly k distinct values

```python
exactly_k = at_most(k) - at_most(k - 1)
```

### Monotonic deque

```python
from collections import deque

window = deque()
for right, value in enumerate(nums):
    while window and window[0] <= right - k:
        window.popleft()
    while window and nums[window[-1]] <= value:
        window.pop()
    window.append(right)
```

---

## 5. Practice order

1. [643. Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/)
2. [1456. Maximum Number of Vowels in a Substring of Given Length](https://leetcode.com/problems/maximum-number-of-vowels-in-a-substring-of-given-length/)
3. [3. Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)
4. [904. Fruit Into Baskets](https://leetcode.com/problems/fruit-into-baskets/)
5. [209. Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/)
6. [76. Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)
7. [438. Find All Anagrams in a String](https://leetcode.com/problems/find-all-anagrams-in-a-string/)
8. [992. Subarrays with K Different Integers](https://leetcode.com/problems/subarrays-with-k-different-integers/)
9. [239. Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/)
10. [1658. Minimum Operations to Reduce X to Zero](https://leetcode.com/problems/minimum-operations-to-reduce-x-to-zero/)

---

## 6. Cheat sheet

- Fixed window: add the incoming value and remove the outgoing value.
- Longest valid window: expand right, shrink while invalid, then record length.
- Shortest valid window: expand until valid, then shrink as much as possible.
- Count windows: after restoring validity, add `right - left + 1`.
- Exact k: calculate at-most-k minus at-most-(k-1).
- Maximum/minimum window values: use a monotonic deque.
- Complement trick: replace edge selection with a longest or shortest middle window.

---

## 7. Interview trigger

Reach for Sliding Window when the statement includes:

- contiguous subarray or substring
- longest, shortest, maximum, minimum, or number of ranges
- at most k, exactly k, or at least k
- distinct characters or frequencies
- a fixed length k

Before coding, state the invariant explicitly: what does the current window contain, and exactly when is it valid?

---

## 8. Common mistakes

- forgetting to remove the outgoing value in a fixed-size window
- shrinking only once instead of while the window is invalid
- recording the answer before restoring validity
- confusing exactly k with at-most k
- comparing averages when comparing sums is sufficient
- storing values instead of indices in a monotonic deque
- failing to remove expired deque indices

---

## 9. Current coverage

Every problem currently listed in the sub-pattern tables, practice order, and suggested problem inventory has a direct solution above.

Current mapped inventory:

- 28 unique Sliding Window problems
- 28 direct solutions
- 0 unsolved entries in the current file

When a larger Sliding Window problem export is supplied, new problems can be appended here as a numbered backlog and solved one by one in the same format.

---

## 10. Remaining problems from the attached Sliding Window list

These 115 problems were present in the attachment but do not yet have direct solutions above. They are listed here as the next solution backlog. Existing solved problems are intentionally excluded.

#### Solution: [594. Longest Harmonious Subsequence](https://leetcode.com/problems/longest-harmonious-subsequence/) - Easy

**Pattern:** Frequency map

**State maintained:** Count of every value

**Key observation:** For each value `x`, only a subsequence containing `x` and `x + 1` can be harmonious.

```python
class Solution:
    def findLHS(self, nums):
        counts = {}
        for value in nums:
            counts[value] = counts.get(value, 0) + 1

        answer = 0
        for value, frequency in counts.items():
            answer = max(answer, frequency + counts.get(value + 1, 0))

        return answer
```

**Complexity:** `O(n)` time and `O(n)` extra space.

#### Solution: [1176. Diet Plan Performance](https://leetcode.com/problems/diet-plan-performance/) - Easy

**Pattern:** Fixed-size window

**State maintained:** Sum of the current `k`-day window

```python
class Solution:
    def dietPlanPerformance(self, calories, k, lower, upper):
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

**Complexity:** `O(n)` time and `O(1)` extra space.

#### Solution: [1652. Defuse the Bomb](https://leetcode.com/problems/defuse-the-bomb/) - Easy

**Pattern:** Circular fixed window

**State maintained:** The next or previous `|k|` values

```python
class Solution:
    def decrypt(self, code, k):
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

**Complexity:** `O(n * |k|)` time and `O(n)` output space.

#### Solution: [1763. Longest Nice Substring](https://leetcode.com/problems/longest-nice-substring/) - Easy

**Pattern:** Divide and conquer

**State maintained:** Characters that appear on only one side of the case split

```python
class Solution:
    def longestNiceSubstring(self, s):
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

**Complexity:** `O(n^2)` worst-case time and `O(n)` recursion-stack space.

#### Solution: [1876. Substrings of Size Three with Distinct Characters](https://leetcode.com/problems/substrings-of-size-three-with-distinct-characters/) - Easy

**Pattern:** Fixed-size window

**State maintained:** The three characters of the current window

```python
class Solution:
    def countGoodSubstrings(self, s):
        answer = 0

        for right in range(2, len(s)):
            if s[right] != s[right - 1] and s[right] != s[right - 2] and s[right - 1] != s[right - 2]:
                answer += 1

        return answer
```

**Complexity:** `O(n)` time and `O(1)` extra space.

#### Solution: [1984. Minimum Difference Between Highest and Lowest of K Scores](https://leetcode.com/problems/minimum-difference-between-highest-and-lowest-of-k-scores/) - Easy

**Pattern:** Sorted fixed-size window

**State maintained:** Minimum range among every contiguous window of size `k`

```python
class Solution:
    def minimumDifference(self, nums, k):
        nums.sort()
        return min(nums[i + k - 1] - nums[i] for i in range(len(nums) - k + 1))
```

**Complexity:** `O(n log n)` time and `O(1)` extra space apart from sorting.

#### Solution: [2269. Find the K-Beauty of a Number](https://leetcode.com/problems/find-the-k-beauty-of-a-number/) - Easy

**Pattern:** Fixed-size digit window

**State maintained:** Each `k`-digit substring

```python
class Solution:
    def divisorSubstrings(self, num, k):
        digits = str(num)
        answer = 0

        for left in range(len(digits) - k + 1):
            value = int(digits[left:left + k])
            if value != 0 and num % value == 0:
                answer += 1

        return answer
```

**Complexity:** `O(d * k)` time where `d` is the number of digits, and `O(d)` extra space.

#### Solution: [2379. Minimum Recolors to Get K Consecutive Black Blocks](https://leetcode.com/problems/minimum-recolors-to-get-k-consecutive-black-blocks/) - Easy

**Pattern:** Fixed-size window

**State maintained:** Number of white blocks in the current window

```python
class Solution:
    def minimumRecolors(self, blocks, k):
        whites = sum(char == "W" for char in blocks[:k])
        answer = whites

        for right in range(k, len(blocks)):
            whites += blocks[right] == "W"
            whites -= blocks[right - k] == "W"
            answer = min(answer, whites)

        return answer
```

**Complexity:** `O(n)` time and `O(1)` extra space.

#### Solution: [2760. Longest Even Odd Subarray With Threshold](https://leetcode.com/problems/longest-even-odd-subarray-with-threshold/) - Easy

**Pattern:** Variable window restart

**State maintained:** Length of the valid alternating suffix ending at the current index

```python
class Solution:
    def longestAlternatingSubarray(self, nums, threshold):
        best = 0
        length = 0

        for i, value in enumerate(nums):
            if value > threshold:
                length = 0
                continue

            if length == 0:
                length = 1 if value % 2 == 0 else 0
            else:
                if nums[i - 1] % 2 == value % 2:
                    length = 1 if value % 2 == 0 else 0
                else:
                    length += 1

            best = max(best, length)

        return best
```

**Complexity:** `O(n)` time and `O(1)` extra space.

#### Solution: [2932. Maximum Strong Pair XOR I](https://leetcode.com/problems/maximum-strong-pair-xor-i/) - Easy

**Pattern:** Pair enumeration

**State maintained:** Maximum XOR found

```python
class Solution:
    def maximumStrongPairXor(self, nums):
        answer = 0

        for first in nums:
            for second in nums:
                if abs(first - second) <= min(first, second):
                    answer = max(answer, first ^ second)

        return answer
```

**Complexity:** `O(n^2)` time and `O(1)` extra space.

#### Solution: [3090. Maximum Length Substring With Two Occurrences](https://leetcode.com/problems/maximum-length-substring-with-two-occurrences/) - Easy

**Pattern:** Variable window with frequency cap

**State maintained:** Character counts in the current window

```python
class Solution:
    def maximumLengthSubstring(self, s):
        counts = {}
        left = 0
        best = 0

        for right, character in enumerate(s):
            counts[character] = counts.get(character, 0) + 1
            while counts[character] > 2:
                counts[s[left]] -= 1
                left += 1
            best = max(best, right - left + 1)

        return best
```

**Complexity:** `O(n)` time and `O(1)` extra space.

#### Solution: [3095. Shortest Subarray With OR at Least K I](https://leetcode.com/problems/shortest-subarray-with-or-at-least-k-i/) - Easy

**Pattern:** Enumerated subarrays

**State maintained:** Running OR of each left boundary

```python
class Solution:
    def minimumSubarrayLength(self, nums, k):
        answer = float("inf")

        for left in range(len(nums)):
            current_or = 0
            for right in range(left, len(nums)):
                current_or |= nums[right]
                if current_or >= k:
                    answer = min(answer, right - left + 1)
                    break

        return -1 if answer == float("inf") else answer
```

**Complexity:** `O(n^2)` time and `O(1)` extra space.

#### Solution: [3206. Alternating Groups I](https://leetcode.com/problems/alternating-groups-i/) - Easy

**Pattern:** Circular fixed-size window

**State maintained:** The middle tile of each length-3 group

```python
class Solution:
    def numberOfAlternatingGroups(self, colors):
        n = len(colors)
        answer = 0

        for i in range(n):
            if colors[i] != colors[(i + 1) % n] and colors[(i + 1) % n] != colors[(i + 2) % n]:
                answer += 1

        return answer
```

**Complexity:** `O(n)` time and `O(1)` extra space.

#### Solution: [3258. Count Substrings That Satisfy K-Constraint I](https://leetcode.com/problems/count-substrings-that-satisfy-k-constraint-i/) - Easy

**Pattern:** Variable window with two frequency counts

**State maintained:** Zero count and one count in the current window

**Key observation:** Shrink while both counts exceed `k`, because only then is neither k-condition true.

```python
class Solution:
    def countKConstraintSubstrings(self, s, k):
        zeros = ones = 0
        left = 0
        answer = 0

        for right, char in enumerate(s):
            zeros += char == "0"
            ones += char == "1"

            while zeros > k and ones > k:
                zeros -= s[left] == "0"
                ones -= s[left] == "1"
                left += 1

            answer += right - left + 1

        return answer
```

**Complexity:** `O(n)` time and `O(1)` extra space.

#### Solution: [3318. Find X-Sum of All K-Long Subarrays I](https://leetcode.com/problems/find-x-sum-of-all-k-long-subarrays-i/) - Easy

**Pattern:** Fixed-size frequency window

**State maintained:** Frequency of values in each length-k window

```python
class Solution:
    def findXSum(self, nums, k, x):
        answer = []

        for left in range(len(nums) - k + 1):
            window = nums[left:left + k]
            counts = {}
            for value in window:
                counts[value] = counts.get(value, 0) + 1

            selected = sorted(counts, key=lambda value: (-counts[value], -value))[:x]
            answer.append(sum(value * counts[value] for value in selected))

        return answer
```

**Complexity:** `O(n * k log k)` time and `O(k)` extra space.

#### Solution: [3364. Minimum Positive Sum Subarray](https://leetcode.com/problems/minimum-positive-sum-subarray/) - Easy

**Pattern:** Prefix sums over bounded lengths

**State maintained:** Prefix sum and all allowed subarray lengths

```python
class Solution:
    def minimumSumSubarray(self, nums, l, r):
        prefix = [0]
        for value in nums:
            prefix.append(prefix[-1] + value)

        answer = float("inf")
        for left in range(len(nums)):
            for length in range(l, r + 1):
                right = left + length
                if right <= len(nums):
                    total = prefix[right] - prefix[left]
                    if total > 0:
                        answer = min(answer, total)

        return -1 if answer == float("inf") else answer
```

**Complexity:** `O(n * (r - l + 1))` time and `O(n)` extra space.

#### Solution: [3411. Maximum Subarray With Equal Products](https://leetcode.com/problems/maximum-subarray-with-equal-products/) - Easy

**Pattern:** Enumerated subarrays

**State maintained:** Product, gcd, and lcm of the current subarray

```python
from math import gcd
from math import lcm

class Solution:
    def maxLength(self, nums):
        best = 0

        for left in range(len(nums)):
            product = 1
            gcd_value = 0
            lcm_value = 1

            for right in range(left, len(nums)):
                product *= nums[right]
                gcd_value = nums[right] if right == left else gcd(gcd_value, nums[right])
                lcm_value = lcm(lcm_value, nums[right])

                if product == gcd_value * lcm_value:
                    best = max(best, right - left + 1)

        return best
```

**Complexity:** `O(n^2 log V)` time and `O(1)` extra space.

#### Solution: [30. Substring with Concatenation of All Words](https://leetcode.com/problems/substring-with-concatenation-of-all-words/) - Hard

```python
from collections import Counter

class Solution:
    def findSubstring(self, s, words):
        if not s or not words:
            return []

        word_length = len(words[0])
        word_count = len(words)
        total_length = word_length * word_count
        required = Counter(words)
        result = []

        for offset in range(word_length):
            left = offset
            used = Counter()
            matched = 0

            for right in range(offset, len(s) - word_length + 1, word_length):
                word = s[right:right + word_length]
                if word not in required:
                    left = right + word_length
                    used.clear()
                    matched = 0
                    continue

                used[word] += 1
                matched += 1

                while used[word] > required[word]:
                    outgoing = s[left:left + word_length]
                    used[outgoing] -= 1
                    left += word_length
                    matched -= 1

                if matched == word_count:
                    result.append(left)
                    outgoing = s[left:left + word_length]
                    used[outgoing] -= 1
                    left += word_length
                    matched -= 1

        return result
```

Why it works: scan each possible word alignment and keep a window containing exactly the required number of fixed-length words.

#### Solution: [159. Longest Substring with At Most Two Distinct Characters](https://leetcode.com/problems/longest-substring-with-at-most-two-distinct-characters/) - Medium

```python
class Solution:
    def lengthOfLongestSubstringTwoDistinct(self, s):
        counts = {}
        left = 0
        best = 0

        for right, character in enumerate(s):
            counts[character] = counts.get(character, 0) + 1
            while len(counts) > 2:
                outgoing = s[left]
                counts[outgoing] -= 1
                if counts[outgoing] == 0:
                    del counts[outgoing]
                left += 1
            best = max(best, right - left + 1)

        return best
```

Why it works: maintain a frequency map and shrink only when the window contains a third distinct character.

#### Solution: [187. Repeated DNA Sequences](https://leetcode.com/problems/repeated-dna-sequences/) - Medium

```python
class Solution:
    def findRepeatedDnaSequences(self, s):
        seen = set()
        repeated = set()

        for start in range(len(s) - 9):
            sequence = s[start:start + 10]
            if sequence in seen:
                repeated.add(sequence)
            else:
                seen.add(sequence)

        return list(repeated)
```

Why it works: every length-10 window is recorded once, and a second occurrence moves it to the result set.

#### Solution: [219. Contains Duplicate II](https://leetcode.com/problems/contains-duplicate-ii/) - Easy

```python
class Solution:
    def containsNearbyDuplicate(self, nums, k):
        last_seen = {}

        for index, value in enumerate(nums):
            if value in last_seen and index - last_seen[value] <= k:
                return True
            last_seen[value] = index

        return False
```

Why it works: the latest index is the only previous occurrence that can be closest to the current index.

#### Solution: [220. Contains Duplicate III](https://leetcode.com/problems/contains-duplicate-iii/) - Hard

```python
class Solution:
    def containsNearbyAlmostDuplicate(self, nums, indexDiff, valueDiff):
        if valueDiff < 0:
            return False

        width = valueDiff + 1
        buckets = {}

        def bucket_id(value):
            return value // width if value >= 0 else -((-value - 1) // width) - 1

        for index, value in enumerate(nums):
            bucket = bucket_id(value)
            if bucket in buckets:
                return True
            if bucket - 1 in buckets and abs(value - buckets[bucket - 1]) <= valueDiff:
                return True
            if bucket + 1 in buckets and abs(value - buckets[bucket + 1]) <= valueDiff:
                return True

            buckets[bucket] = value
            if index >= indexDiff:
                del buckets[bucket_id(nums[index - indexDiff])]

        return False
```

Why it works: values within valueDiff must be in the same or neighboring value buckets, while the map is kept to the last indexDiff elements.

#### Solution: [395. Longest Substring with At Least K Repeating Characters](https://leetcode.com/problems/longest-substring-with-at-least-k-repeating-characters/) - Medium

```python
from collections import Counter

class Solution:
    def longestSubstring(self, s, k):
        if len(s) < k:
            return 0

        counts = Counter(s)
        for index, character in enumerate(s):
            if counts[character] < k:
                return max(self.longestSubstring(s[:index], k), self.longestSubstring(s[index + 1:], k))

        return len(s)
```

Why it works: a character occurring fewer than k times cannot belong to a valid answer, so split around that character and solve both sides.

#### Solution: [413. Arithmetic Slices](https://leetcode.com/problems/arithmetic-slices/) - Medium

```python
class Solution:
    def numberOfArithmeticSlices(self, nums):
        current = 0
        answer = 0

        for index in range(2, len(nums)):
            if nums[index] - nums[index - 1] == nums[index - 1] - nums[index - 2]:
                current += 1
                answer += current
            else:
                current = 0

        return answer
```

Why it works: every continued equal difference creates one new arithmetic slice for each valid slice ending at the previous position.

#### Solution: [424. Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/) - Medium

```python
class Solution:
    def characterReplacement(self, s, k):
        counts = {}
        left = 0
        most_frequent = 0
        best = 0

        for right, character in enumerate(s):
            counts[character] = counts.get(character, 0) + 1
            most_frequent = max(most_frequent, counts[character])

            while right - left + 1 - most_frequent > k:
                counts[s[left]] -= 1
                left += 1

            best = max(best, right - left + 1)

        return best
```

Why it works: the window is valid when all characters except the most frequent one can be replaced within k operations.

#### Solution: [480. Sliding Window Median](https://leetcode.com/problems/sliding-window-median/) - Hard

```python
from bisect import bisect_left, insort

class Solution:
    def medianSlidingWindow(self, nums, k):
        window = sorted(nums[:k])
        result = []

        def median():
            if k % 2:
                return float(window[k // 2])
            return (window[k // 2 - 1] + window[k // 2]) / 2

        result.append(median())
        for right in range(k, len(nums)):
            window.pop(bisect_left(window, nums[right - k]))
            insort(window, nums[right])
            result.append(median())

        return result
```

Why it works: maintain the current window in sorted order, remove the outgoing value, insert the incoming value, and read the middle element or pair.

#### Solution: [487. Max Consecutive Ones II](https://leetcode.com/problems/max-consecutive-ones-ii/) - Medium

```python
class Solution:
    def findMaxConsecutiveOnes(self, nums):
        left = 0
        zeros = 0
        best = 0

        for right, value in enumerate(nums):
            zeros += value == 0
            while zeros > 1:
                zeros -= nums[left] == 0
                left += 1
            best = max(best, right - left + 1)

        return best
```

Why it works: maintain a window containing at most one zero, which is the zero allowed to be flipped.

- [632. Smallest Range Covering Elements from K Lists](https://leetcode.com/problems/smallest-range-covering-elements-from-k-lists/) - Hard
#### Solution: [658. Find K Closest Elements](https://leetcode.com/problems/find-k-closest-elements/) - Medium

**Pattern:** Binary boundary plus sorted output

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def findClosestElements(self, arr, k, x):
        left, right = 0, len(arr) - k
        while left < right:
            mid = (left + right) // 2
            if x - arr[mid] > arr[mid + k] - x:
                left = mid + 1
            else:
                right = mid
        return arr[left:left + k]
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Compare the two window boundaries, and remember to sort the final k values.
- [683. K Empty Slots](https://leetcode.com/problems/k-empty-slots/) - Hard
- [689. Maximum Sum of 3 Non-Overlapping Subarrays](https://leetcode.com/problems/maximum-sum-of-3-non-overlapping-subarrays/) - Hard
#### Solution: [718. Maximum Length of Repeated Subarray](https://leetcode.com/problems/maximum-length-of-repeated-subarray/) - Medium

**Pattern:** Rolling 2D DP

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def findLength(self, nums1, nums2):
        previous = [0] * (len(nums2) + 1)
        answer = 0
        for value1 in nums1:
            current = [0] * (len(nums2) + 1)
            for j, value2 in enumerate(nums2, 1):
                if value1 == value2:
                    current[j] = previous[j - 1] + 1
                    answer = max(answer, current[j])
            previous = current
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Reset a diagonal after a mismatch because the repeated subarray cannot skip elements.
- [727. Minimum Window Subsequence](https://leetcode.com/problems/minimum-window-subsequence/) - Hard
#### Solution: [837. New 21 Game](https://leetcode.com/problems/new-21-game/) - Medium

**Pattern:** Sliding probability prefix

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def new21Game(self, n, k, maxPts):
        if k == 0 or n >= k + maxPts - 1:
            return 1.0
        dp = [0.0] * (n + 1)
        dp[0] = 1.0
        window = 1.0
        answer = 0.0
        for score in range(1, n + 1):
            dp[score] = window / maxPts
            if score < k:
                window += dp[score]
            else:
                answer += dp[score]
            if score - maxPts >= 0:
                window -= dp[score - maxPts]
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Only probabilities from already drawn-under-k scores enter the next window.
#### Solution: [978. Longest Turbulent Subarray](https://leetcode.com/problems/longest-turbulent-subarray/) - Medium

**Pattern:** Variable restart

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def maxTurbulenceSize(self, arr):
        answer = 1
        increasing = decreasing = 1
        for i in range(1, len(arr)):
            if arr[i - 1] < arr[i]:
                increasing = decreasing + 1
                decreasing = 1
            elif arr[i - 1] > arr[i]:
                decreasing = increasing + 1
                increasing = 1
            else:
                increasing = decreasing = 1
            answer = max(answer, increasing, decreasing)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** An equality immediately resets the valid start, while neighboring comparisons must alternate.
- [995. Minimum Number of K Consecutive Bit Flips](https://leetcode.com/problems/minimum-number-of-k-consecutive-bit-flips/) - Hard
#### Solution: [1016. Binary String With Substrings Representing 1 To N](https://leetcode.com/problems/binary-string-with-substrings-representing-1-to-n/) - Medium

**Pattern:** Binary substring membership

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def queryString(self, s, n):
        for value in range(1, n + 1):
            if bin(value)[2:] not in s:
                return False
        return True
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Check the binary representation with no leading zeroes.
#### Solution: [1031. Maximum Sum of Two Non-Overlapping Subarrays](https://leetcode.com/problems/maximum-sum-of-two-non-overlapping-subarrays/) - Medium

**Pattern:** Two prefix orientations

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def maxSumTwoNoOverlap(self, nums, firstLen, secondLen):
        def maximum(first, second):
            prefix = [0]
            for value in nums:
                prefix.append(prefix[-1] + value)
            first_sum = sum(nums[:first])
            best_first = first_sum
            answer = 0
            for start in range(first, len(nums) - second + 1):
                answer = max(answer, best_first + prefix[start + second] - prefix[start])
                first_sum += nums[start] - nums[start - first]
                best_first = max(best_first, first_sum)
            return answer
        return max(maximum(firstLen, secondLen), maximum(secondLen, firstLen))
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Do not assume the first-length block comes before the second-length block.
#### Solution: [1040. Moving Stones Until Consecutive II](https://leetcode.com/problems/moving-stones-until-consecutive-ii/) - Medium

**Pattern:** Sorted range window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def numMovesStonesII(self, stones):
        stones.sort()
        n = len(stones)
        if stones[-1] - stones[0] + 1 == n:
            return [0, 0]
        maximum = max(stones[-1] - stones[1] - n + 2,
                      stones[-2] - stones[0] - n + 2)
        left = 0
        minimum = n
        for right in range(n):
            while stones[right] - stones[left] + 1 > n:
                left += 1
            covered = right - left + 1
            cost = n - covered
            if covered == n - 1 and stones[right] - stones[left] == n - 2:
                cost = 2
            minimum = min(minimum, cost)
        return [minimum, maximum]
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** The n - 1 stones packed in n - 1 positions with an endpoint gap have a special cost.
- [1044. Longest Duplicate Substring](https://leetcode.com/problems/longest-duplicate-substring/) - Hard
#### Solution: [1100. Find K-Length Substrings With No Repeated Characters](https://leetcode.com/problems/find-k-length-substrings-with-no-repeated-characters/) - Medium

**Pattern:** Fixed distinct window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def numKLenSubstrNoRepeats(self, s, k):
        if k > len(s):
            return 0
        counts = {}
        answer = 0
        for right, char in enumerate(s):
            counts[char] = counts.get(char, 0) + 1
            if right >= k:
                outgoing = s[right - k]
                counts[outgoing] -= 1
                if counts[outgoing] == 0:
                    del counts[outgoing]
            if right >= k - 1 and len(counts) == k:
                answer += 1
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** In a fixed window of length k, k distinct characters proves every character is unique.
#### Solution: [1151. Minimum Swaps to Group All 1's Together](https://leetcode.com/problems/minimum-swaps-to-group-all-1-s-together/) - Medium

**Pattern:** Fixed window zero count

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def minSwaps(self, data):
        window = sum(data)
        if window < 2:
            return 0
        zeros = sum(1 - value for value in data[:window])
        answer = zeros
        for right in range(window, len(data)):
            zeros += (1 - data[right]) - (1 - data[right - window])
            answer = min(answer, zeros)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** The window length is the number of ones, not any fixed input parameter.
#### Solution: [1156. Swap For Longest Repeated Character Substring](https://leetcode.com/problems/swap-for-longest-repeated-character-substring/) - Medium

**Pattern:** Character runs and one bridge

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def maxRepOpt1(self, text):
        counts = {char: text.count(char) for char in set(text)}
        answer = 0
        i = 0
        while i < len(text):
            j = i
            while j < len(text) and text[j] == text[i]:
                j += 1
            left_run = j - i
            answer = max(answer, min(left_run + 1, counts[text[i]]))
            i = j

        i = 0
        while i < len(text):
            j = i
            while j < len(text) and text[j] == text[i]:
                j += 1
            if i > 0 and j < len(text):
                k = j + 1
                while k < len(text) and text[k] == text[i]:
                    k += 1
                left_run = i
                l = i - 1
                while l >= 0 and text[l] == text[i]:
                    l -= 1
                left_run = i - l - 1
                right_run = k - j - 1
                answer = max(answer, min(left_run + right_run + 1, counts[text[i]]))
            i = j
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** A swap can join only two runs separated by exactly one other character.
#### Solution: [1208. Get Equal Substrings Within Budget](https://leetcode.com/problems/get-equal-substrings-within-budget/) - Medium

**Pattern:** Variable at-most cost window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def equalSubstring(self, s, t, maxCost):
        left = 0
        cost = 0
        answer = 0
        for right, (first, second) in enumerate(zip(s, t)):
            cost += abs(ord(first) - ord(second))
            while cost > maxCost:
                cost -= abs(ord(s[left]) - ord(t[left]))
                left += 1
            answer = max(answer, right - left + 1)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Maintain character-change costs for the current window, not the prefix sum.
#### Solution: [1297. Maximum Number of Occurrences of a Substring](https://leetcode.com/problems/maximum-number-of-occurrences-of-a-substring/) - Medium

**Pattern:** Distinct-character cap plus fixed prefix

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def maxFreq(self, s, maxLetters, minSize, maxSize):
        counts = {}
        answer = 0
        for length in range(minSize, min(maxSize, len(s)) + 1):
            for left in range(len(s) - length + 1):
                substring = s[left:left + length]
                if len(set(substring)) <= maxLetters:
                    counts[substring] = counts.get(substring, 0) + 1
                    answer = max(answer, counts[substring])
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Do not overcount invalid substrings; maxSize is unnecessary because the answer's frequency cannot require it.
- [1425. Constrained Subsequence Sum](https://leetcode.com/problems/constrained-subsequence-sum/) - Hard
#### Solution: [1477. Find Two Non-overlapping Sub-arrays Each With Target Sum](https://leetcode.com/problems/find-two-non-overlapping-sub-arrays-each-with-target-sum/) - Medium

**Pattern:** Prefix sums plus shortest target windows

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def minSumOfLengths(self, arr, target):
        prefix = {0: -1}
        total = 0
        shortest = [float("inf")] * len(arr)
        best = float("inf")
        for right, value in enumerate(arr):
            total += value
            if total - target in prefix:
                left = prefix[total - target] + 1
                length = right - left + 1
                if left > 0:
                    best = min(best, shortest[left - 1] + length)
                shortest[right] = length
            if right:
                shortest[right] = min(shortest[right], shortest[right - 1])
            prefix[total] = right
        return -1 if best == float("inf") else best
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Each candidate needs a shortest complete subarray strictly before its left boundary.
- [1499. Max Value of Equation](https://leetcode.com/problems/max-value-of-equation/) - Hard
- [1610. Maximum Number of Visible Points](https://leetcode.com/problems/maximum-number-of-visible-points/) - Hard
#### Solution: [1695. Maximum Erasure Value](https://leetcode.com/problems/maximum-erasure-value/) - Medium

**Pattern:** Variable distinct window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def maximumUniqueSubarray(self, nums):
        counts = set()
        left = 0
        total = 0
        answer = 0
        for right, value in enumerate(nums):
            while value in counts:
                counts.remove(nums[left])
                total -= nums[left]
                left += 1
            counts.add(value)
            total += value
            answer = max(answer, total)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Remove every duplicated prefix value before evaluating the new sum.
- [1703. Minimum Adjacent Swaps for K Consecutive Ones](https://leetcode.com/problems/minimum-adjacent-swaps-for-k-consecutive-ones/) - Hard
#### Solution: [1838. Frequency of the Most Frequent Element](https://leetcode.com/problems/frequency-of-the-most-frequent-element/) - Medium

**Pattern:** Sorted variable window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def maxFrequency(self, nums, k):
        nums.sort()
        left = 0
        total = 0
        answer = 0
        for right, value in enumerate(nums):
            total += value
            while value * (right - left + 1) - total > k:
                total -= nums[left]
                left += 1
            answer = max(answer, right - left + 1)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** The cost to raise the whole window to its rightmost value is target_count minus the sum.
#### Solution: [1839. Longest Substring Of All Vowels in Order](https://leetcode.com/problems/longest-substring-of-all-vowels-in-order/) - Medium

**Pattern:** Stateful vowel run

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def longestBeautifulSubstring(self, word):
        best = 0
        left = 0
        state = 0
        for right, char in enumerate(word):
            if char == "a" and state == 0:
                left = right
                state = 1
            elif char == "a" and state == 5:
                left = right
                state = 1
            elif state == 1 and char == "a":
                pass
            elif state == 1 and char == "e":
                state = 2
            elif state == 2 and char == "e":
                pass
            elif state == 2 and char == "i":
                state = 3
            elif state == 3 and char == "i":
                pass
            elif state == 3 and char == "o":
                state = 4
            elif state == 4 and char == "o":
                pass
            elif state == 4 and char == "u":
                state = 5
            elif state == 5 and char == "u":
                pass
            else:
                left = right + 1
                state = 0
            if state == 5:
                best = max(best, right - left + 1)
        return best
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** A new 'a' restarts the candidate, and any consonant or descending vowel invalidates it.
- [1852. Distinct Numbers in Each Subarray](https://leetcode.com/problems/distinct-numbers-in-each-subarray/) - Medium

**Verification note:** The exact statement or Python signature for Distinct Numbers in Each Subarray could not be verified, so this bullet remains unresolved.
#### Solution: [1871. Jump Game VII](https://leetcode.com/problems/jump-game-vii/) - Medium

**Pattern:** Sliding reachable prefix

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def canReach(self, s, minJump, maxJump):
        n = len(s)
        reachable = [False] * n
        reachable[0] = s[0] == "0"
        prefix = [0] * (n + 1)
        prefix[1] = 1
        for i in range(1, n):
            if s[i] == "0":
                left = max(0, i - maxJump)
                right = i - minJump
                total = prefix[right + 1] - prefix[left] if right >= left else 0
                reachable[i] = total > 0
            prefix[i + 1] = prefix[i] + reachable[i]
        return reachable[-1]
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** The last possible start is in [i - maxJump, i - minJump], inclusive.
#### Solution: [1888. Minimum Number of Flips to Make the Binary String Alternating](https://leetcode.com/problems/minimum-number-of-flips-to-make-the-binary-string-alternating/) - Medium

**Pattern:** Extended string fixed window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def minFlips(self, s):
        n = len(s)
        doubled = s + s
        answer = n
        for start in ("0", "1"):
            flips = 0
            for i in range(2 * n):
                if doubled[i] != ("0" if (i % 2 == int(start)) else "1"):
                    flips += 1
                if i >= n:
                    old = i - n
                    if doubled[old] != ("0" if (old % 2 == int(start)) else "1"):
                        flips -= 1
                if i >= n - 1:
                    answer = min(answer, flips)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Two possible alternating targets require two fixed-window passes.
- [1918. Kth Smallest Subarray Sum](https://leetcode.com/problems/kth-smallest-subarray-sum/) - Medium

**Verification note:** The exact statement or Python signature for Kth Smallest Subarray Sum could not be verified, so this bullet remains unresolved.
- [1956. Minimum Time For K Virus Variants to Spread](https://leetcode.com/problems/minimum-time-for-k-virus-variants-to-spread/) - Hard
- [2009. Minimum Number of Operations to Make Array Continuous](https://leetcode.com/problems/minimum-number-of-operations-to-make-array-continuous/) - Hard
- [2067. Number of Equal Count Substrings](https://leetcode.com/problems/number-of-equal-count-substrings/) - Medium

**Verification note:** The exact statement or Python signature for Number of Equal Count Substrings could not be verified, so this bullet remains unresolved.
#### Solution: [2090. K Radius Subarray Averages](https://leetcode.com/problems/k-radius-subarray-averages/) - Medium

**Pattern:** Fixed radius sum

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def getAverages(self, nums, k):
        n = len(nums)
        answer = [-1] * n
        radius = 2 * k + 1
        if radius > n:
            return answer
        window = sum(nums[:radius])
        for i in range(k, n - k):
            answer[i] = window // radius
            right = i + k + 1
            left = i - k
            if right < n:
                window += nums[right] - nums[left]
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** The first and last k indices always lack a full radius window.
- [2106. Maximum Fruits Harvested After at Most K Steps](https://leetcode.com/problems/maximum-fruits-harvested-after-at-most-k-steps/) - Hard
- [2107. Number of Unique Flavors After Sharing K Candies](https://leetcode.com/problems/number-of-unique-flavors-after-sharing-k-candies/) - Medium

**Verification note:** The exact statement or Python signature for Number of Unique Flavors After Sharing K Candies could not be verified, so this bullet remains unresolved.
#### Solution: [2110. Number of Smooth Descent Periods of a Stock](https://leetcode.com/problems/number-of-smooth-descent-periods-of-a-stock/) - Medium

**Pattern:** Variable descending run

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def getDescentPeriods(self, prices):
        answer = length = 1
        for i in range(1, len(prices)):
            length = length + 1 if prices[i - 1] - prices[i] == 1 else 1
            answer += length
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Each new element creates one run of length one plus all continuing descent runs.
#### Solution: [2134. Minimum Swaps to Group All 1's Together II](https://leetcode.com/problems/minimum-swaps-to-group-all-1-s-together-ii/) - Medium

**Pattern:** Circular fixed window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def minSwaps(self, nums):
        n = len(nums)
        ones = sum(nums)
        if ones == 0:
            return 0
        extended = nums + nums
        zeros = sum(1 - value for value in extended[:ones])
        answer = zeros
        for right in range(ones, ones + n):
            zeros += (1 - extended[right]) - (1 - extended[right - ones])
            answer = min(answer, zeros)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** The same fixed window slides across two copies of the circular array.
- [2156. Find Substring With Given Hash Value](https://leetcode.com/problems/find-substring-with-given-hash-value/) - Hard
#### Solution: [2260. Minimum Consecutive Cards to Pick Up](https://leetcode.com/problems/minimum-consecutive-cards-to-pick-up/) - Medium

**Pattern:** Most recent duplicate distance

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def minimumCardPickup(self, cards):
        last = {}
        answer = len(cards) + 1
        for i, card in enumerate(cards):
            if card in last:
                answer = min(answer, i - last[card] + 1)
            last[card] = i
        return -1 if answer == len(cards) + 1 else answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Keep the latest index only because it gives the shortest range ending at i.
#### Solution: [2271. Maximum White Tiles Covered by a Carpet](https://leetcode.com/problems/maximum-white-tiles-covered-by-a-carpet/) - Medium

**Pattern:** Sorted range window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def maximumWhiteTiles(self, tiles, carpetLen):
        from bisect import bisect_right
        tiles.sort()
        answer = 0
        prefix = [0]
        for start, end in tiles:
            prefix.append(prefix[-1] + end - start + 1)
        starts = [start for start, end in tiles]
        for left, (start, end) in enumerate(tiles):
            boundary = start + carpetLen - 1
            right_index = bisect_right(starts, boundary)
            covered = prefix[right_index] - prefix[left]
            if right_index < len(tiles):
                pass
            if right_index > left and tiles[right_index - 1][1] > boundary:
                covered -= tiles[right_index - 1][1] - boundary
            answer = max(answer, covered)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Carpet coverage must include partial tiles only once.
- [2302. Count Subarrays With Score Less Than K](https://leetcode.com/problems/count-subarrays-with-score-less-than-k/) - Hard
- [2398. Maximum Number of Robots Within Budget](https://leetcode.com/problems/maximum-number-of-robots-within-budget/) - Hard
#### Solution: [2401. Longest Nice Subarray](https://leetcode.com/problems/longest-nice-subarray/) - Medium

**Pattern:** Variable AND-window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def longestNiceSubarray(self, nums):
        mask = 0
        left = 0
        answer = 0
        for right, value in enumerate(nums):
            while mask & value:
                mask ^= nums[left]
                left += 1
            mask |= value
            answer = max(answer, right - left + 1)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Remove outgoing values with XOR because the window mask uses each retained bit once.
#### Solution: [2411. Smallest Subarrays With Maximum Bitwise OR](https://leetcode.com/problems/smallest-subarrays-with-maximum-bitwise-or/) - Medium

**Pattern:** Suffix next candidate

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def smallestSubarrays(self, nums):
        n = len(nums)
        answer = [1] * n
        near = {}
        for i in range(n - 1, -1, -1):
            farthest = i
            for bit in near:
                if near[bit] > farthest:
                    farthest = near[bit]
            for bit in range(32):
                if nums[i] & (1 << bit):
                    near[bit] = i
                    farthest = max(farthest, i)
            answer[i] = farthest - i + 1
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** OR from i can only stop increasing when a bit position has no later setter.
- [2444. Count Subarrays With Fixed Bounds](https://leetcode.com/problems/count-subarrays-with-fixed-bounds/) - Hard
#### Solution: [2516. Take K of Each Character From Left and Right](https://leetcode.com/problems/take-k-of-each-character-from-left-and-right/) - Medium

**Pattern:** Complement longest middle window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def takeCharacters(self, s, k):
        total = [s.count("a"), s.count("b"), s.count("c")]
        if min(total) < k:
            return -1
        limit = [total[i] - k for i in range(3)]
        window = [0, 0, 0]
        left = 0
        longest = 0
        for right, char in enumerate(s):
            index = ord(char) - ord("a")
            window[index] += 1
            while window[index] > limit[index]:
                outgoing = ord(s[left]) - ord("a")
                window[outgoing] -= 1
                left += 1
            longest = max(longest, right - left + 1)
        return len(s) - longest
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** The middle window must leave at least k copies of each character outside.
- [2524. Maximum Frequency Score of a Subarray](https://leetcode.com/problems/maximum-frequency-score-of-a-subarray/) - Hard
- [2528. Maximize the Minimum Powered City](https://leetcode.com/problems/maximize-the-minimum-powered-city/) - Hard
#### Solution: [2537. Count the Number of Good Subarrays](https://leetcode.com/problems/count-the-number-of-good-subarrays/) - Medium

**Pattern:** Pair count in variable window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def countGood(self, nums, k):
        counts = {}
        pairs = 0
        left = 0
        answer = 0
        for right, value in enumerate(nums):
            pairs += counts.get(value, 0)
            counts[value] = counts.get(value, 0) + 1
            while pairs >= k:
                outgoing = nums[left]
                counts[outgoing] -= 1
                pairs -= counts[outgoing]
                left += 1
            answer += left
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** When the window is valid, every start before left is also too small.
#### Solution: [2555. Maximize Win From Two Segments](https://leetcode.com/problems/maximize-win-from-two-segments/) - Medium

**Pattern:** Prefix maximum fixed window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def maximizeWin(self, prizePositions, k):
        n = len(prizePositions)
        best = [0] * (n + 1)
        left = 0
        answer = 0
        for right, position in enumerate(prizePositions):
            while position - prizePositions[left] > k:
                left += 1
            best[right + 1] = max(best[right], right - left + 1)
            answer = max(answer, right - left + 1 + best[left])
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** The second segment's maximum must end before the first segment's left boundary.
#### Solution: [2653. Sliding Subarray Beauty](https://leetcode.com/problems/sliding-subarray-beauty/) - Medium

**Pattern:** Fixed frequency plus rank

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def getSubarrayBeauty(self, nums, k, x):
        counts = [0] * 101
        answer = []
        for i, value in enumerate(nums):
            counts[value + 50] += 1
            if i >= k:
                counts[nums[i - k] + 50] -= 1
            if i >= k - 1:
                seen = 0
                beauty = 0
                for rank, frequency in enumerate(counts):
                    seen += frequency
                    if seen >= x:
                        beauty = rank - 50
                        break
                answer.append(min(0, beauty))
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Only negative values affect the beauty, and the rank is over the full -50..50 range.
#### Solution: [2730. Find the Longest Semi-Repetitive Substring](https://leetcode.com/problems/find-the-longest-semi-repetitive-substring/) - Medium

**Pattern:** At most one adjacent duplicate

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def longestSemiRepetitiveSubstring(self, s):
        left = duplicates = 0
        answer = 1
        for right in range(1, len(s)):
            if s[right] == s[right - 1]:
                duplicates += 1
            while duplicates > 1:
                if s[left] == s[left + 1]:
                    duplicates -= 1
                left += 1
            answer = max(answer, right - left + 1)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Count adjacent equal pairs; shrink until there is at most one pair.
- [2743. Count Substrings Without Repeating Character](https://leetcode.com/problems/count-substrings-without-repeating-character/) - Medium

**Verification note:** The exact statement or Python signature for Count Substrings Without Repeating Character could not be verified, so this bullet remains unresolved.
#### Solution: [2747. Count Zero Request Servers](https://leetcode.com/problems/count-zero-request-servers/) - Medium

**Pattern:** Difference and fixed request window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def countServers(self, n, logs, x, queries):
        logs.sort(key=lambda item: item[1])
        counts = [0] * (n + 1)
        distinct = 0
        left = right = 0
        answer = [0] * len(queries)
        for index in sorted(range(len(queries)), key=lambda i: queries[i]):
            time = queries[index]
            while right < len(logs) and logs[right][1] <= time:
                server = logs[right][0]
                if counts[server] == 0:
                    distinct += 1
                counts[server] += 1
                right += 1
            while left < len(logs) and logs[left][1] < time - x:
                server = logs[left][0]
                counts[server] -= 1
                if counts[server] == 0:
                    distinct -= 1
                left += 1
            answer[index] = n - distinct
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Offline sort queries because the time window has to move in increasing order.
#### Solution: [2762. Continuous Subarrays](https://leetcode.com/problems/continuous-subarrays/) - Medium

**Pattern:** Monotonic deques for min and max

**State maintained:** The state of the current sliding window.

```python
from collections import deque

class Solution:
    def continuousSubarrays(self, nums):
        minimum, maximum = deque(), deque()
        left = 0
        answer = 0
        for right, value in enumerate(nums):
            while minimum and nums[minimum[-1]] >= value:
                minimum.pop()
            minimum.append(right)
            while maximum and nums[maximum[-1]] <= value:
                maximum.pop()
            maximum.append(right)
            while nums[maximum[0]] - nums[minimum[0]] > 2:
                left += 1
                while minimum and minimum[0] < left:
                    minimum.popleft()
                while maximum and maximum[0] < left:
                    maximum.popleft()
            answer += right - left + 1
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** The deque fronts must remain inside the current left..right window.
#### Solution: [2779. Maximum Beauty of an Array After Applying Operation](https://leetcode.com/problems/maximum-beauty-of-an-array-after-applying-operation/) - Medium

**Pattern:** Sorted range window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def maximumBeauty(self, nums, k):
        nums.sort()
        left = 0
        answer = 0
        for right, value in enumerate(nums):
            while value - nums[left] > 2 * k:
                left += 1
            answer = max(answer, right - left + 1)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Each pair is connectable only when their original values differ by at most 2k.
- [2781. Length of the Longest Valid Substring](https://leetcode.com/problems/length-of-the-longest-valid-substring/) - Hard
#### Solution: [2799. Count Complete Subarrays in an Array](https://leetcode.com/problems/count-complete-subarrays-in-an-array/) - Medium

**Pattern:** At-most distinct counting

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def countCompleteSubarrays(self, nums):
        total = len(set(nums))
        counts = {}
        left = 0
        answer = 0
        for right, value in enumerate(nums):
            counts[value] = counts.get(value, 0) + 1
            while len(counts) == total:
                counts[nums[left]] -= 1
                if counts[nums[left]] == 0:
                    del counts[nums[left]]
                left += 1
            answer += left
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** For each right, every start before left is valid once the window reaches all distinct values.
#### Solution: [2831. Find the Longest Equal Subarray](https://leetcode.com/problems/find-the-longest-equal-subarray/) - Medium

**Pattern:** Grouped positions plus at-most deletions

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def longestEqualSubarray(self, nums, k):
        positions = {}
        for i, value in enumerate(nums):
            positions.setdefault(value, []).append(i)
        answer = 0
        for indexes in positions.values():
            left = 0
            for right, position in enumerate(indexes):
                while position - indexes[left] + 1 - (right - left + 1) > k:
                    left += 1
                answer = max(answer, right - left + 1)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** The deletions are positions between consecutive occurrences of the chosen value.
#### Solution: [2841. Maximum Sum of Almost Unique Subarray](https://leetcode.com/problems/maximum-sum-of-almost-unique-subarray/) - Medium

**Pattern:** Fixed length plus distinct cap

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def maxSum(self, nums, m, k):
        counts = {}
        total = 0
        answer = 0
        for right, value in enumerate(nums):
            counts[value] = counts.get(value, 0) + 1
            total += value
            if right >= k:
                outgoing = nums[right - k]
                total -= outgoing
                counts[outgoing] -= 1
                if counts[outgoing] == 0:
                    del counts[outgoing]
            if right >= k - 1 and len(counts) >= m:
                answer = max(answer, total)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** An almost unique window needs at least m distinct values, not exactly m.
#### Solution: [2875. Minimum Size Subarray in Infinite Array](https://leetcode.com/problems/minimum-size-subarray-in-infinite-array/) - Medium

**Pattern:** Modulo target plus shortest prefix

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def minSizeSubarray(self, nums, target):
        total = sum(nums)
        cycles, remainder = divmod(target, total)
        if remainder == 0:
            return cycles * len(nums)
        prefix = {0: -1}
        running = 0
        answer = len(nums) + 1
        for i in range(len(nums) * 2):
            running += nums[i % len(nums)]
            prefix.setdefault(running, i)
            if running - remainder in prefix:
                left = prefix[running - remainder] + 1
                answer = min(answer, i - left + 1)
            if i >= len(nums) - 1:
                break
        return cycles * len(nums) + answer if answer <= len(nums) else -1
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Only a remainder shorter than one cycle is needed after full cycles.
- [2902. Count of Sub-Multisets With Bounded Sum](https://leetcode.com/problems/count-of-sub-multisets-with-bounded-sum/) - Hard
#### Solution: [2904. Shortest and Lexicographically Smallest Beautiful String](https://leetcode.com/problems/shortest-and-lexicographically-smallest-beautiful-string/) - Medium

**Pattern:** At-most-k-removal fixed count

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def shortestBeautifulSubstring(self, s, k):
        if s.count("1") < k:
            return ""
        left = 0
        ones = 0
        answer = ""
        for right, char in enumerate(s):
            ones += char == "1"
            while ones > k:
                ones -= s[left] == "1"
                left += 1
            while ones >= k:
                if right - left + 1 >= k:
                    candidate = s[left:right + 1]
                    if not answer or len(candidate) < len(answer) or (len(candidate) == len(answer) and candidate < answer):
                        answer = candidate
                ones -= s[left] == "1"
                left += 1
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Lexicographic tie-breaking is required after shortest-window length is fixed.
(https://leetcode.com/problems/maximum-strong-pair-xor-ii/) - Hard
- [2953. Count Complete Substrings](https://leetcode.com/problems/count-complete-substrings/) - Hard
#### Solution: [2962. Count Subarrays Where Max Element Appears at Least K Times](https://leetcode.com/problems/count-subarrays-where-max-element-appears-at-least-k-times/) - Medium

**Pattern:** Suffix count after threshold

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def countSubarrays(self, nums, k):
        maximum = max(nums)
        left = 0
        frequency = 0
        answer = 0
        for right, value in enumerate(nums):
            if value == maximum:
                frequency += 1
            while frequency >= k:
                if nums[left] == maximum:
                    frequency -= 1
                left += 1
            answer += left
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Every start from 0 through left - 1 belongs to a valid subarray ending at right.
- [2968. Apply Operations to Maximize Frequency Score](https://leetcode.com/problems/apply-operations-to-maximize-frequency-score/) - Hard
#### Solution: [2981. Find Longest Special Substring That Occurs Thrice I](https://leetcode.com/problems/find-longest-special-substring-that-occurs-thrice-i/) - Medium

**Pattern:** Run length frequency

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def maximumLength(self, s):
        counts = {}
        i = 0
        while i < len(s):
            j = i
            while j < len(s) and s[j] == s[i]:
                j += 1
            length = j - i
            for size in range(1, length + 1):
                key = s[i] * size
                counts[key] = counts.get(key, 0) + length - size + 1
            i = j
        answer = max((len(key) for key, value in counts.items() if value >= 3), default=-1)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Special substrings are only homogeneous, and all windows inside a run add occurrences.
#### Solution: [2982. Find Longest Special Substring That Occurs Thrice II](https://leetcode.com/problems/find-longest-special-substring-that-occurs-thrice-ii/) - Medium

**Pattern:** Run length frequency

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def maximumLength(self, s):
        runs = {}
        i = 0
        while i < len(s):
            j = i
            while j < len(s) and s[j] == s[i]:
                j += 1
            runs.setdefault(s[i], []).append(j - i)
            i = j
        answer = -1
        for char, lengths in runs.items():
            for candidate in range(1, max(lengths) + 1):
                occurrences = sum(max(0, length - candidate + 1) for length in lengths)
                if occurrences >= 3:
                    answer = max(answer, candidate)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Aggregate every run of the same character instead of counting every substring.
- [3013. Divide an Array Into Subarrays With Minimum Cost II](https://leetcode.com/problems/divide-an-array-into-subarrays-with-minimum-cost-ii/) - Hard
- [3023. Find Pattern in Infinite Stream I](https://leetcode.com/problems/find-pattern-in-infinite-stream-i/) - Medium

**Verification note:** The exact statement or Python signature for Find Pattern in Infinite Stream I could not be verified, so this bullet remains unresolved.
- [3037. Find Pattern in Infinite Stream II](https://leetcode.com/problems/find-pattern-in-infinite-stream-ii/) - Hard
- [3086. Minimum Moves to Pick K Ones](https://leetcode.com/problems/minimum-moves-to-pick-k-ones/) - Hard
#### Solution: [3097. Shortest Subarray With OR at Least K II](https://leetcode.com/problems/shortest-subarray-with-or-at-least-k-ii/) - Medium

**Pattern:** Bit-count variable window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def minimumSubarrayLength(self, nums, k):
        bits = [0] * 32
        left = 0
        answer = len(nums) + 1
        current = 0
        for right, value in enumerate(nums):
            current |= value
            for bit in range(32):
                if value & (1 << bit):
                    bits[bit] += 1
            while left <= right and current >= k:
                answer = min(answer, right - left + 1)
                outgoing = nums[left]
                for bit in range(32):
                    if outgoing & (1 << bit):
                        bits[bit] -= 1
                        if bits[bit] == 0:
                            current &= ~(1 << bit)
                left += 1
        return -1 if answer == len(nums) + 1 else answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Recompute OR by clearing only bits whose outgoing count reaches zero.
- [3134. Find the Median of the Uniqueness Array](https://leetcode.com/problems/find-the-median-of-the-uniqueness-array/) - Hard
- [3135. Equalize Strings by Adding or Removing Characters at Ends](https://leetcode.com/problems/equalize-strings-by-adding-or-removing-characters-at-ends/) - Medium

**Verification note:** The exact statement or Python signature for Equalize Strings by Adding or Removing Characters at Ends could not be verified, so this bullet remains unresolved.
#### Solution: [3191. Minimum Operations to Make Binary Array Elements Equal to One I](https://leetcode.com/problems/minimum-operations-to-make-binary-array-elements-equal-to-one-i/) - Medium

**Pattern:** Greedy length-3 flips

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def minOperations(self, nums):
        answer = 0
        for i in range(len(nums) - 2):
            if nums[i] == 0:
                nums[i:i + 3] = [value ^ 1 for value in nums[i:i + 3]]
                answer += 1
        return answer if nums[-1] == nums[-2] == 1 else -1
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** When a position is reached, only a flip starting there can affect it.
#### Solution: [3208. Alternating Groups II](https://leetcode.com/problems/alternating-groups-ii/) - Medium

**Pattern:** Circular fixed window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def numberOfAlternatingGroups(self, colors, k):
        n = len(colors)
        answer = 0
        bad = 0
        for i in range(n + k - 1):
            if i > 0 and colors[i % n] == colors[(i - 1) % n]:
                bad += 1
            if i >= k:
                if colors[(i - k) % n] == colors[(i - k + 1) % n]:
                    bad -= 1
            if i >= k - 1:
                answer += bad == 0
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Bad boundaries are adjacent equal colors, extended across the circular array.
#### Solution: [3254. Find the Power of K-Size Subarrays I](https://leetcode.com/problems/find-the-power-of-k-size-subarrays-i/) - Medium

**Pattern:** Fixed consecutive window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def resultsArray(self, nums, k):
        answer = []
        bad = 0
        for i in range(len(nums)):
            if i > 0 and nums[i] != nums[i - 1] + 1:
                bad += 1
            if i >= k - 1:
                answer.append(nums[i] if bad == 0 else -1)
                outgoing = i - k + 1
                if outgoing >= 0 and outgoing + 1 < len(nums) and nums[outgoing + 1] != nums[outgoing] + 1:
                    bad -= 1
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Resetting the run requires careful removal of the outgoing first edge.
#### Solution: [3255. Find the Power of K-Size Subarrays II](https://leetcode.com/problems/find-the-power-of-k-size-subarrays-ii/) - Medium

**Pattern:** Fixed consecutive window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def resultsArray(self, nums, k):
        answer = []
        bad = 0
        for i, value in enumerate(nums):
            if i > 0 and value != nums[i - 1] + 1:
                bad += 1
            if i >= k - 1:
                answer.append(value if bad == 0 else -1)
                outgoing = i - k + 1
                if outgoing >= 0 and outgoing + 1 < len(nums) and nums[outgoing + 1] != nums[outgoing] + 1:
                    bad -= 1
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Use a run length that is never allowed to exceed the current window size.
(https://leetcode.com/problems/count-substrings-that-satisfy-k-constraint-ii/) - Hard
#### Solution: [3297. Count Substrings That Can Be Rearranged to Contain a String I](https://leetcode.com/problems/count-substrings-that-can-be-rearranged-to-contain-a-string-i/) - Medium

**Pattern:** At-most? variable suffix frequency

**State maintained:** The state of the current sliding window.

```python
from collections import Counter

class Solution:
    def validSubstringCount(self, word1, word2):
        need = Counter(word2)
        missing = len(need)
        counts = {}
        left = 0
        answer = 0
        for right, char in enumerate(word1):
            counts[char] = counts.get(char, 0) + 1
            if char in need:
                if counts[char] == need[char]:
                    missing -= 1
            while missing == 0:
                answer += len(word1) - right
                if word1[left] in need:
                    counts[word1[left]] -= 1
                    if counts[word1[left]] < need[word1[left]]:
                        missing += 1
                left += 1
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Each valid left boundary contributes every suffix through the end.
- [3298. Count Substrings That Can Be Rearranged to Contain a String II](https://leetcode.com/problems/count-substrings-that-can-be-rearranged-to-contain-a-string-ii/) - Hard
#### Solution: [3305. Count of Substrings Containing Every Vowel and K Consonants I](https://leetcode.com/problems/count-of-substrings-containing-every-vowel-and-k-consonants-i/) - Medium

**Pattern:** At-most exact consonants

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def countOfSubstrings(self, word, k):
        vowels = set("aeiou")
        def at_most(limit):
            counts = {}
            consonants = 0
            left = 0
            answer = 0
            for right, char in enumerate(word):
                if char in vowels:
                    counts[char] = counts.get(char, 0) + 1
                else:
                    consonants += 1
                while consonants > limit:
                    outgoing = word[left]
                    if outgoing in vowels:
                        counts[outgoing] -= 1
                        if counts[outgoing] == 0:
                            del counts[outgoing]
                    else:
                        consonants -= 1
                    left += 1
                if len(counts) == 5:
                    answer += right - left + 1
            return answer
        return at_most(k) - at_most(k - 1)
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Exactly k consonants is at-most k minus at-most k - 1.
#### Solution: [3306. Count of Substrings Containing Every Vowel and K Consonants II](https://leetcode.com/problems/count-of-substrings-containing-every-vowel-and-k-consonants-ii/) - Medium

**Pattern:** At-most consonants prefix difference

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def countOfSubstrings(self, word, k):
        vowels = set("aeiou")
        def at_most(limit):
            counts = {}
            consonants = 0
            left = 0
            answer = 0
            for right, char in enumerate(word):
                if char in vowels:
                    counts[char] = counts.get(char, 0) + 1
                else:
                    consonants += 1
                while consonants > limit:
                    outgoing = word[left]
                    if outgoing in vowels:
                        counts[outgoing] -= 1
                        if counts[outgoing] == 0:
                            del counts[outgoing]
                    else:
                        consonants -= 1
                    left += 1
                if len(counts) == 5:
                    answer += right - left + 1
            return answer
        return at_most(k) - at_most(k - 1)
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Subtracting at-most(k - 1) removes every window with too few consonants.
(https://leetcode.com/problems/find-x-sum-of-all-k-long-subarrays-ii/) - Hard
- [3323. Minimize Connected Groups by Inserting Interval](https://leetcode.com/problems/minimize-connected-groups-by-inserting-interval/) - Medium

**Verification note:** The exact statement or Python signature for Minimize Connected Groups by Inserting Interval could not be verified, so this bullet remains unresolved.
#### Solution: [3325. Count Substrings With K-Frequency Characters I](https://leetcode.com/problems/count-substrings-with-k-frequency-characters-i/) - Medium

**Pattern:** Variable frequency threshold

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def numberOfSubstrings(self, s, k):
        total = len(s) * (len(s) + 1) // 2
        counts = {}
        left = 0
        valid = 0
        for right, char in enumerate(s):
            counts[char] = counts.get(char, 0) + 1
            while any(value >= k for value in counts.values()):
                counts[s[left]] -= 1
                if counts[s[left]] == 0:
                    del counts[s[left]]
                left += 1
            valid += right - left + 1
        return total - valid
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** The same-substring count must include starts before the first position that makes a character frequent.
- [3329. Count Substrings With K-Frequency Characters II](https://leetcode.com/problems/count-substrings-with-k-frequency-characters-ii/) - Hard
#### Solution: [3346. Maximum Frequency of an Element After Performing Operations I](https://leetcode.com/problems/maximum-frequency-of-an-element-after-performing-operations-i/) - Medium

**Pattern:** Sorted range plus prefix

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def maxFrequency(self, nums, k, numOperations):
        nums.sort()
        from bisect import bisect_left, bisect_right
        answer = 1
        candidates = set(nums)
        for value in candidates:
            left = bisect_left(nums, value - k)
            right = bisect_right(nums, value + k)
            existing = bisect_right(nums, value) - bisect_left(nums, value)
            answer = max(answer, min(right - left, existing + numOperations))
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** A range does not guarantee enough distinct operations for every position to become the same value.
- [3347. Maximum Frequency of an Element After Performing Operations II](https://leetcode.com/problems/maximum-frequency-of-an-element-after-performing-operations-ii/) - Hard
#### Solution: [3413. Maximum Coins From K Consecutive Bags](https://leetcode.com/problems/maximum-coins-from-k-consecutive-bags/) - Medium

**Pattern:** Interval prefix sliding window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def maximumCoins(self, coins, k):
        from bisect import bisect_left
        events = {}
        candidates = set()
        for left, right, value in coins:
            events[left] = events.get(left, 0) + value
            events[right + 1] = events.get(right + 1, 0) - value
            candidates.add(left)
            candidates.add(right - k + 1)
        positions = sorted(events)
        prefix = []
        total = 0
        for position in positions:
            total += events[position]
            prefix.append(total)
        answer = 0
        for start in candidates:
            end = start + k
            before = bisect_left(positions, start)
            value_before = 0 if before == 0 else prefix[before - 1]
            after = bisect_left(positions, end)
            value_after = 0 if after == 0 else prefix[after - 1]
            answer = max(answer, value_after - value_before)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Sweep the interval boundaries rather than expanding through every bag coordinate.
- [3420. Count Non-Decreasing Subarrays After K Operations](https://leetcode.com/problems/count-non-decreasing-subarrays-after-k-operations/) - Hard
- [3422. Minimum Operations to Make Subarray Elements Equal](https://leetcode.com/problems/minimum-operations-to-make-subarray-elements-equal/) - Medium

**Verification note:** The exact statement or Python signature for Minimum Operations to Make Subarray Elements Equal could not be verified, so this bullet remains unresolved.
#### Solution: [3439. Reschedule Meetings for Maximum Free Time I](https://leetcode.com/problems/reschedule-meetings-for-maxfree-time-i/) - Medium

**Pattern:** Fixed free-slot window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def maxFreeTime(self, eventTime, k, startTime, endTime):
        gaps = [startTime[0]]
        gaps += [startTime[i] - endTime[i - 1] for i in range(1, len(startTime))]
        gaps.append(eventTime - endTime[-1])
        window = sum(gaps[:k + 1])
        answer = window
        for right in range(k + 1, len(gaps)):
            window += gaps[right] - gaps[right - k - 1]
            answer = max(answer, window)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Rescheduling k meetings frees k + 1 adjacent gap slots.
- [3445. Maximum Difference Between Even and Odd Frequency II](https://leetcode.com/problems/maximum-difference-between-even-and-odd-frequency-ii/) - Hard
- [3505. Minimum Operations to Make Elements Within K Subarrays Equal](https://leetcode.com/problems/minimum-operations-to-make-elements-within-k-subarrays-equal/) - Hard
#### Solution: [3578. Count Partitions With Max-Min Difference at Most K](https://leetcode.com/problems/count-partitions-with-max-min-difference-at-most-k/) - Medium

**Pattern:** DP plus monotonic valid end

**State maintained:** The state of the current sliding window.

```python
from collections import deque

class Solution:
    def countPartitions(self, nums, k):
        mod = 10**9 + 7
        n = len(nums)
        dp = [0] * (n + 1)
        dp[0] = 1
        prefix = [0]
        minimum, maximum = deque(), deque()
        left = 0
        for right, value in enumerate(nums):
            while minimum and nums[minimum[-1]] >= value:
                minimum.pop()
            minimum.append(right)
            while maximum and nums[maximum[-1]] <= value:
                maximum.pop()
            maximum.append(right)
            while nums[maximum[0]] - nums[minimum[0]] > k:
                left += 1
                while minimum and minimum[0] < left:
                    minimum.popleft()
                while maximum and maximum[0] < left:
                    maximum.popleft()
            dp[right + 1] = (prefix[right] - (prefix[left] if left else 0)) % mod
            prefix.append((prefix[-1] + dp[right + 1]) % mod)
        return dp[n]
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** The partition DP sums all valid left boundaries, not only the longest window.
#### Solution: [3589. Count Prime-Gap Balanced Subarrays](https://leetcode.com/problems/count-prime-gap-balanced-subarrays/) - Medium

**Pattern:** Sliding value range plus prime count

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def primeSubarray(self, nums, k):
        def is_prime(value):
            if value < 2:
                return False
            d = 2
            while d * d <= value:
                if value % d == 0:
                    return False
                d += 1
            return True
        primes = [is_prime(value) for value in nums]
        left = 0
        values = []
        count = 0
        answer = 0
        from collections import deque
        minimum, maximum = deque(), deque()
        for right, value in enumerate(nums):
            if primes[right]:
                count += 1
            while minimum and nums[minimum[-1]] >= value:
                minimum.pop()
            minimum.append(right)
            while maximum and nums[maximum[-1]] <= value:
                maximum.pop()
            maximum.append(right)
            while count >= 2 and nums[maximum[0]] - nums[minimum[0]] > k:
                left += 1
                if primes[left - 1]:
                    count -= 1
                while minimum and minimum[0] < left:
                    minimum.popleft()
                while maximum and maximum[0] < left:
                    maximum.popleft()
            if count >= 2:
                answer += right - left + 1
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** The prime-gap condition depends on both prime occurrences and the min/max window range.
#### Solution: [3634. Minimum Removals to Balance Array](https://leetcode.com/problems/minimum-removals-to-balance-array/) - Medium

**Pattern:** Sorted longest balanced window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def minRemoval(self, nums, k):
        nums.sort()
        left = 0
        longest = 0
        for right, value in enumerate(nums):
            while value > k * nums[left]:
                left += 1
            longest = max(longest, right - left + 1)
        return len(nums) - longest
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Keep the maximum and minimum ratio inside k, after sorting.
- [3641. Longest Semi-Repeating Subarray](https://leetcode.com/problems/longest-semi-repeating-subarray/) - Medium

**Verification note:** The exact statement or Python signature for Longest Semi-Repeating Subarray could not be verified, so this bullet remains unresolved.
#### Solution: [3652. Best Time to Buy and Sell Stock using Strategy](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-using-strategy/) - Medium

**Pattern:** Fixed window profit delta

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def maxProfit(self, prices, strategy, k):
        base = sum(price * action for price, action in zip(prices, strategy))
        def gain(left):
            total = 0
            for i in range(left, left + k):
                new_action = -1 if i - left < k // 2 else 1
                total += prices[i] * (new_action - strategy[i])
            return total
        answer = base + max([gain(left) for left in range(len(prices) - k + 1)], default=0)
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** This fixed-window gain formula must be applied consistently to every length-k window.
- [3672. Sum of Weighted Modes in Subarrays](https://leetcode.com/problems/sum-of-weighted-modes-in-subarrays/) - Medium

**Verification note:** The exact statement or Python signature for Sum of Weighted Modes in Subarrays could not be verified, so this bullet remains unresolved.
#### Solution: [3679. Minimum Discards to Balance Inventory](https://leetcode.com/problems/minimum-discards-to-balance-inventory/) - Medium

**Pattern:** Fixed delivery window frequency

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def minArrivalsToDiscard(self, arrivals, w, m):
        kept = {}
        discard = 0
        for i, value in enumerate(arrivals):
            if i >= w:
                outgoing = arrivals[i - w]
                kept[outgoing] = kept.get(outgoing, 0) - 1
                if kept[outgoing] == 0:
                    del kept[outgoing]
            if kept.get(value, 0) < m:
                kept[value] = kept.get(value, 0) + 1
            else:
                arrivals[i] = 0
                discard += 1
        return discard
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** An item can be kept only if its current window count is below m.
#### Solution: [3694. Distinct Points Reachable After Substring Removal](https://leetcode.com/problems/distinct-points-reachable-after-substring-removal/) - Medium

**Pattern:** Prefix/suffix coordinate set

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def distinctPoints(self, moves, k):
        prefix = [(0, 0)]
        x = y = 0
        for move in moves:
            if move == "U": y += 1
            elif move == "D": y -= 1
            elif move == "L": x -= 1
            else: x += 1
            prefix.append((x, y))
        suffix = [(0, 0)] * (len(moves) + 1)
        for i in range(len(moves) - 1, -1, -1):
            sx, sy = suffix[i + 1]
            move = moves[i]
            if move == "U": sy -= 1
            elif move == "D": sy += 1
            elif move == "L": sx += 1
            else: sx -= 1
            suffix[i] = (sx, sy)
        points = set()
        for left in range(len(moves) - k + 1):
            px, py = prefix[left]
            dx, dy = suffix[left + k]
            points.add((px + dx, py + dy))
        return len(points)
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Removing a substring translates the suffix by the negative substring displacement.
- [3768. Minimum Inversion Count in Subarrays of Fixed Length](https://leetcode.com/problems/minimum-inversion-count-in-subarrays-of-fixed-length/) - Hard
#### Solution: [3795. Minimum Subarray Length With Distinct Sum At Least K](https://leetcode.com/problems/minimum-subarray-length-with-distinct-sum-at-least-k/) - Medium

**Pattern:** Distinct-value sum variable window

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def minLength(self, nums, k):
        counts = {}
        distinct_sum = 0
        left = 0
        answer = len(nums) + 1
        for right, value in enumerate(nums):
            if counts.get(value, 0) == 0:
                distinct_sum += value
            counts[value] = counts.get(value, 0) + 1
            while distinct_sum >= k:
                answer = min(answer, right - left + 1)
                outgoing = nums[left]
                counts[outgoing] -= 1
                if counts[outgoing] == 0:
                    distinct_sum -= outgoing
                    del counts[outgoing]
                left += 1
        return -1 if answer == len(nums) + 1 else answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Distinct sum excludes duplicate occurrences, and only the first occurrence adds value.
- [3845. Maximum Subarray XOR with Bounded Range](https://leetcode.com/problems/maximum-subarray-xor-with-bounded-range/) - Hard
- [3851. Maximum Requests Without Violating the Limit](https://leetcode.com/problems/maximum-requests-without-violating-the-limit/) - Medium

**Verification note:** The exact statement or Python signature for Maximum Requests Without Violating the Limit could not be verified, so this bullet remains unresolved.
- [3859. Count Subarrays With K Distinct Integers](https://leetcode.com/problems/count-subarrays-with-k-distinct-integers/) - Hard
- [3956. Maximum Sum of M Non-Overlapping Subarrays I](https://leetcode.com/problems/maximum-sum-of-m-non-overlapping-subarrays-i/) - Hard
- [3957. Maximum Sum of M Non-Overlapping Subarrays II](https://leetcode.com/problems/maximum-sum-of-m-non-overlapping-subarrays-ii/) - Hard
#### Solution: [3969. Valid Subarrays With Matching Sum Digits I](https://leetcode.com/problems/valid-subarrays-with-matching-sum-digits-i/) - Medium

**Pattern:** Fixed prefix-sum matching

**State maintained:** The state of the current sliding window.

```python
class Solution:
    def countValidSubarrays(self, nums):
        prefix = 0
        counts = {0: 1}
        answer = 0
        for value in nums:
            prefix += sum(int(digit) for digit in str(value))
            answer += counts.get(prefix, 0)
            counts[prefix] = counts.get(prefix, 0) + 1
        return answer
```

**Complexity:** Sliding-window update is linear; extra space is at most window-state size.

**Common trap:** Matching digit sums are prefix-sum matches, not element-wise matches.
- [3972. Valid Subarrays With Matching Sum Digits II](https://leetcode.com/problems/valid-subarrays-with-matching-sum-digits-ii/) - Hard
