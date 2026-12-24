# [20. Valid Parentheses](https://leetcode.com/problems/valid-parentheses/)

**Difficulty:** Easy  |  **Pattern:** Stack / matching nested delimiters

## Problem statement

Given a string containing only `()`, `{}`, and `[]`, determine whether every opening bracket is closed by the same type of bracket in the correct order. Return a boolean.

## Examples

1. `s = "()[]{}"` → `True`.
2. `s = "(]"` → `False`.

## Python 3 signature

```python
class Solution:
    def isValid(self, s: str) -> bool:
```

## Interview-grade solution

```python
class Solution:
    def isValid(self, s: str) -> bool:
        pairs = {')': '(', ']': '[', '}': '{'}
        stack = []

        for character in s:
            if character in pairs:
                if not stack or stack.pop() != pairs[character]:
                    return False
            else:
                stack.append(character)

        return not stack
```

## Dry run 1

Input: `s = "({[]})"`

| `character` | `stack` before | `stack` after | Action |
|---|---|---|---|
| - | `[]` | `[]` | Initialize the bracket-pair map and empty stack |
| `(` | `[]` | `['(']` | Push opening bracket |
| `{` | `['(']` | `['(', '{']` | Push opening bracket |
| `[` | `['(', '{']` | `['(', '{', '[']` | Push opening bracket |
| `]` | `['(', '{', '[']` | `['(', '{']` | Pop matching `[` |
| `}` | `['(', '{']` | `['(']` | Pop matching `{` |
| `)` | `['(']` | `[]` | Pop matching `(` |
| End | `[]` | `[]` | Stack is empty; return `True` |

Result: `True`

## Dry run 2

Input: `s = "(]"`

| `character` | `stack` before | `stack` after | Action |
|---|---|---|---|
| - | `[]` | `[]` | Initialize the bracket-pair map and empty stack |
| `(` | `[]` | `['(']` | Push opening bracket |
| `]` | `['(']` | `[]` | Pop `(`; it does not match the required `[`, so return `False` |

Result: `False`

## Dry run 3

Input: `s = "([)"`

| `character` | `stack` before | `stack` after | Action |
|---|---|---|---|
| - | `[]` | `[]` | Initialize the bracket-pair map and empty stack |
| `(` | `[]` | `['(']` | Push opening bracket |
| `[` | `['(']` | `['(', '[']` | Push opening bracket |
| `)` | `['(', '[']` | `['(']` | Pop `[`; mismatch with required `(`, so return `False` |

Result: `False`

## Time and space complexity

- **Time:** `O(n)`; each bracket is processed once.
- **Space:** `O(n)` for the stack in the worst case.

## Intuition

Nested brackets close in last-in, first-out order. Push each opener; when a closer appears, it must match the most recently opened bracket. A missing or mismatched opener makes the string invalid immediately. If the scan ends with anything left on the stack, those opening brackets were never closed.

## Fully commented solution

```python
class Solution:
    def isValid(self, s: str) -> bool:
        # Map every closing bracket to the opener it must match at the stack top.
        pairs = {')': '(', ']': '[', '}': '{'}
        # Keep unmatched opening brackets in last-opened, first-closed order.
        stack = []

        for character in s:
            if character in pairs:
                if not stack or stack.pop() != pairs[character]:
                    return False
            else:
                stack.append(character)

        # Any opener left unmatched means the string is not balanced.
        return not stack
```

# [678. Valid Parenthesis String](https://leetcode.com/problems/valid-parenthesis-string/)

**Difficulty:** Medium  |  **Pattern:** Stack / greedy range of open counts

## Problem statement

Determine whether a string containing `(`, `)`, and `*` can be balanced. Each `*` may represent an opening parenthesis, a closing parenthesis, or an empty string.

## Examples

1. `s = "(*))"` → `True`; the `*` can act as an opening parenthesis.
2. `s = ")("` → `False`; the leading close cannot be matched.

## Python 3 signature

```python
class Solution:
    def checkValidString(self, s: str) -> bool:
```

## Interview-grade solution

```python
class Solution:
    def checkValidString(self, s: str) -> bool:
        minimum_open = 0
        maximum_open = 0

        for character in s:
            if character == '(':
                minimum_open += 1
                maximum_open += 1
            elif character == ')':
                minimum_open = max(0, minimum_open - 1)
                maximum_open -= 1
            else:
                minimum_open = max(0, minimum_open - 1)
                maximum_open += 1

            if maximum_open < 0:
                return False

        return minimum_open == 0
```

## Dry run 1

Input: `s = "(*))"`

| `character` | `minimum_open` | `maximum_open` | Action |
|---|---:|---:|---|
| - | 0 | 0 | Initialize the minimum and maximum possible unmatched opens |
| `(` | 1 | 1 | A fixed open increases both bounds |
| `*` | 0 | 2 | It may close one open, open one, or be empty |
| `)` | 0 | 1 | A close reduces the maximum; minimum is clamped at zero |
| `)` | 0 | 0 | The remaining possible opens can all be closed |
| End | 0 | 0 | Minimum is zero, so a valid interpretation exists |

Result: `True`

## Dry run 2

Input: `s = ")("`

| `character` | `minimum_open` | `maximum_open` | Action |
|---|---:|---:|---|
| - | 0 | 0 | Initialize both possible-open bounds |
| `)` | 0 | -1 | No interpretation can have a negative number of opens; return `False` |

Result: `False`

## Dry run 3

Input: `s = "*"`

| `character` | `minimum_open` | `maximum_open` | Action |
|---|---:|---:|---|
| - | 0 | 0 | Initialize both possible-open bounds |
| `*` | 0 | 1 | The star may be empty (minimum) or an opening parenthesis (maximum) |
| End | 0 | 1 | Minimum is zero, so choose the empty interpretation |

Result: `True`

## Time and space complexity

- **Time:** `O(n)`; each character updates the two bounds once.
- **Space:** `O(1)`; only the bounds are maintained.

## Intuition

Track the range of possible unmatched opening parentheses rather than branching on every interpretation of `*`. `minimum_open` is the fewest opens possible and `maximum_open` is the most. Clamp the lower bound at zero; if the upper bound drops below zero, even treating every star as an opening parenthesis cannot fix the prefix. At the end, a valid interpretation exists exactly when the lower bound is zero.

## Fully commented solution

```python
class Solution:
    def checkValidString(self, s: str) -> bool:
        # Track the fewest and most unmatched opens possible after the scanned prefix.
        minimum_open = 0
        maximum_open = 0

        for character in s:
            if character == '(':
                minimum_open += 1
                maximum_open += 1
            elif character == ')':
                # A closing parenthesis can reduce opens, but the lower bound cannot be negative.
                minimum_open = max(0, minimum_open - 1)
                maximum_open -= 1
            else:
                # Treat '*' as ')' for the lower bound and '(' for the upper bound.
                minimum_open = max(0, minimum_open - 1)
                maximum_open += 1

            if maximum_open < 0:
                return False

        # A zero lower bound means some star choices can close every open.
        return minimum_open == 0
```

# [496. Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/)

**Difficulty:** Easy  |  **Pattern:** Monotonic decreasing stack

## Problem statement

For each value in `nums1`, find the first greater value to its right in `nums2`. Each `nums1` value appears in `nums2`; return `-1` when no greater value exists.

## Examples

1. `nums1 = [4, 1, 2]`, `nums2 = [1, 3, 4, 2]` → `[-1, 3, -1]`.
2. `nums1 = [2, 4]`, `nums2 = [1, 2, 3, 4]` → `[3, -1]`.

## Python 3 signature

```python
class Solution:
    def nextGreaterElement(self, nums1: List[int], nums2: List[int]) -> List[int]:
```

## Interview-grade solution

```python
class Solution:
    def nextGreaterElement(self, nums1: list[int], nums2: list[int]) -> list[int]:
        next_greater = {}
        stack = []

        for value in nums2:
            while stack and stack[-1] < value:
                next_greater[stack.pop()] = value
            stack.append(value)

        return [next_greater.get(value, -1) for value in nums1]
```

## Dry run 1

Input: `nums1 = [4, 1, 2]`, `nums2 = [1, 3, 4, 2]`

| `value` | `stack` after processing | `next_greater` | Action |
|---:|---|---|---|
| - | `[]` | `{}` | Initialize unresolved values and their answer map |
| 1 | `[1]` | `{}` | No larger value yet; keep `1` waiting |
| 3 | `[3]` | `{1: 3}` | Resolve `1` with `3`, then push `3` |
| 4 | `[4]` | `{1: 3, 3: 4}` | Resolve `3` with `4`, then push `4` |
| 2 | `[4, 2]` | `{1: 3, 3: 4}` | `2` is not greater than `4`; keep it waiting |
| Return | `[4, 2]` | `{1: 3, 3: 4}` | Look up `4`, `1`, `2`; missing answers become `-1` |

Result: `[-1, 3, -1]`

## Dry run 2

Input: `nums1 = [2, 4]`, `nums2 = [1, 2, 3, 4]`

| `value` | `stack` after processing | `next_greater` | Action |
|---:|---|---|---|
| - | `[]` | `{}` | Initialize stack and answer map |
| 1 | `[1]` | `{}` | Push unresolved value |
| 2 | `[2]` | `{1: 2}` | Resolve `1` with `2`; push `2` |
| 3 | `[3]` | `{1: 2, 2: 3}` | Resolve `2` with `3`; push `3` |
| 4 | `[4]` | `{1: 2, 2: 3, 3: 4}` | Resolve `3` with `4`; push `4` |
| Return | `[4]` | `{1: 2, 2: 3, 3: 4}` | `2` maps to `3`; `4` has no greater value |

Result: `[3, -1]`

## Dry run 3

Input: `nums1 = [5, 3]`, `nums2 = [5, 4, 3]`

| `value` | `stack` after processing | `next_greater` | Action |
|---:|---|---|---|
| - | `[]` | `{}` | Initialize stack and answer map |
| 5 | `[5]` | `{}` | Push unresolved value |
| 4 | `[5, 4]` | `{}` | Smaller than stack top; push |
| 3 | `[5, 4, 3]` | `{}` | Smaller than stack top; push |
| Return | `[5, 4, 3]` | `{}` | Neither query value has a greater value to its right |

Result: `[-1, -1]`

## Time and space complexity

- **Time:** `O(len(nums1) + len(nums2))` average; each value is pushed and popped at most once.
- **Space:** `O(len(nums2))` for the stack and next-greater map.

## Intuition

Scan `nums2` from left to right and keep unresolved values on a decreasing stack. When the current value is larger than the stack top, it is the first greater value for that popped element, because no earlier value resolved it. Once the scan ends, any value missing from the map has no greater value to its right. This computes answers for all values at once rather than scanning the suffix separately for each query.

## Fully commented solution

```python
class Solution:
    def nextGreaterElement(self, nums1: list[int], nums2: list[int]) -> list[int]:
        # Store answers for values whose first greater element has been encountered.
        next_greater = {}
        # Keep unresolved values in decreasing order so a larger arrival resolves their answers.
        stack = []

        for value in nums2:
            while stack and stack[-1] < value:
                next_greater[stack.pop()] = value
            stack.append(value)

        # Values not in the map have no greater value to their right.
        return [next_greater.get(value, -1) for value in nums1]
```

# [503. Next Greater Element II](https://leetcode.com/problems/next-greater-element-ii/)

**Difficulty:** Medium  |  **Pattern:** Circular monotonic decreasing stack

## Problem statement

For each value in a circular integer array, find the first greater value encountered while moving to the right, wrapping around if needed. If no greater value exists, return `-1` for that position.

## Examples

1. `nums = [1, 2, 1]` → `[2, -1, 2]`.
2. `nums = [1, 2, 3]` → `[2, 3, -1]`.

## Python 3 signature

```python
class Solution:
    def nextGreaterElements(self, nums: List[int]) -> List[int]:
```

## Interview-grade solution

```python
class Solution:
    def nextGreaterElements(self, nums: list[int]) -> list[int]:
        result = [-1] * len(nums)
        stack = []

        for index in range(2 * len(nums)):
            current_index = index % len(nums)
            while stack and nums[stack[-1]] < nums[current_index]:
                result[stack.pop()] = nums[current_index]
            if index < len(nums):
                stack.append(current_index)

        return result
```

## Dry run 1

Input: `nums = [1, 2, 1]`

| `index` | `current_index` | `stack` after processing | `result` | Action |
|---:|---:|---|---|---|
| - | - | `[]` | `[-1, -1, -1]` | Initialize unresolved answers and index stack |
| 0 | 0 | `[0]` | `[-1, -1, -1]` | First pass: push index 0 |
| 1 | 1 | `[1]` | `[2, -1, -1]` | Value 2 resolves index 0; push index 1 |
| 2 | 2 | `[1, 2]` | `[2, -1, -1]` | First pass: value 1 is not greater; push index 2 |
| 3 | 0 | `[1, 2]` | `[2, -1, -1]` | Wrap to value 1; it does not resolve an equal value |
| 4 | 1 | `[1]` | `[2, -1, 2]` | Wrap to value 2; resolve index 2; do not push during second pass |

Result: `[2, -1, 2]`

## Dry run 2

Input: `nums = [1, 2, 3]`

| `index` | `current_index` | `stack` after processing | `result` | Action |
|---:|---:|---|---|---|
| - | - | `[]` | `[-1, -1, -1]` | Initialize result and stack |
| 0 | 0 | `[0]` | `[-1, -1, -1]` | Push first-pass index 0 |
| 1 | 1 | `[1]` | `[2, -1, -1]` | Value 2 resolves index 0; push index 1 |
| 2 | 2 | `[2]` | `[2, 3, -1]` | Value 3 resolves index 1; push index 2 |
| 3 | 0 | `[2]` | `[2, 3, -1]` | Wrap to value 1; it is not greater than value 3 |
| 4 | 1 | `[2]` | `[2, 3, -1]` | Wrap to value 2; no unresolved value is smaller |
| 5 | 2 | `[2]` | `[2, 3, -1]` | Wrap to value 3; no unresolved value is smaller |

Result: `[2, 3, -1]`

## Dry run 3

Input: `nums = [5]`

| `index` | `current_index` | `stack` after processing | `result` | Action |
|---:|---:|---|---|---|
| - | - | `[]` | `[-1]` | Initialize one unresolved answer |
| 0 | 0 | `[0]` | `[-1]` | First pass pushes index 0 |
| 1 | 0 | `[0]` | `[-1]` | Wrapped value is equal, not greater; leave answer as `-1` |

Result: `[-1]`

## Time and space complexity

- **Time:** `O(n)`; the circular scan is at most `2n`, and each index is pushed and popped at most once.
- **Space:** `O(n)` for the result and unresolved indices.

## Intuition

Use a decreasing stack of indices, as in the linear next-greater problem, but scan two copies of the array so each original position can see values after the wraparound. Push indices only during the first pass; the second pass only resolves pending indices. Each index is added once and removed at most once.

## Fully commented solution

```python
class Solution:
    def nextGreaterElements(self, nums: list[int]) -> list[int]:
        # Default to -1 because some values have no greater value anywhere in the circle.
        result = [-1] * len(nums)
        # Store original indices whose next greater value has not been found.
        stack = []

        for index in range(2 * len(nums)):
            # Modulo maps the second pass back onto the original circular array.
            current_index = index % len(nums)
            while stack and nums[stack[-1]] < nums[current_index]:
                result[stack.pop()] = nums[current_index]
            if index < len(nums):
                # Add each original index once; the wraparound pass only resolves waits.
                stack.append(current_index)

        return result
```

# [739. Daily Temperatures](https://leetcode.com/problems/daily-temperatures/)

**Difficulty:** Medium  |  **Pattern:** Monotonic decreasing stack of indices

## Problem statement

For each day, report how many days must pass until a warmer temperature. If no later day is warmer, report `0`.

## Examples

1. `temperatures = [73, 74, 75, 71, 69, 72, 76, 73]` → `[1, 1, 4, 2, 1, 1, 0, 0]`.
2. `temperatures = [30, 40, 50, 60]` → `[1, 1, 1, 0]`.

## Python 3 signature

```python
class Solution:
    def dailyTemperatures(self, temperatures: List[int]) -> List[int]:
```

## Interview-grade solution

```python
class Solution:
    def dailyTemperatures(self, temperatures: list[int]) -> list[int]:
        answer = [0] * len(temperatures)
        stack = []

        for today, temperature in enumerate(temperatures):
            while stack and temperatures[stack[-1]] < temperature:
                previous = stack.pop()
                answer[previous] = today - previous
            stack.append(today)

        return answer
```

## Dry run 1

Input: `temperatures = [73, 74, 75, 71, 69, 72, 76, 73]`

| `today` | `temperature` | `stack` after processing | `answer` after processing | Action |
|---:|---:|---|---|---|
| - | - | `[]` | `[0, 0, 0, 0, 0, 0, 0, 0]` | Initialize answers and unresolved day indices |
| 0 | 73 | `[0]` | `[0, 0, 0, 0, 0, 0, 0, 0]` | No previous day to resolve; push index 0 |
| 1 | 74 | `[1]` | `[1, 0, 0, 0, 0, 0, 0, 0]` | Resolve day 0; push index 1 |
| 2 | 75 | `[2]` | `[1, 1, 0, 0, 0, 0, 0, 0]` | Resolve day 1; push index 2 |
| 3 | 71 | `[2, 3]` | `[1, 1, 0, 0, 0, 0, 0, 0]` | Cooler; push index 3 |
| 4 | 69 | `[2, 3, 4]` | `[1, 1, 0, 0, 0, 0, 0, 0]` | Cooler; push index 4 |
| 5 | 72 | `[2, 5]` | `[1, 1, 0, 2, 1, 0, 0, 0]` | Resolve days 4 and 3; push index 5 |
| 6 | 76 | `[6]` | `[1, 1, 4, 2, 1, 1, 0, 0]` | Resolve days 5 and 2; push index 6 |
| 7 | 73 | `[6, 7]` | `[1, 1, 4, 2, 1, 1, 0, 0]` | Cooler than day 6; unresolved days keep answer 0 |

Result: `[1, 1, 4, 2, 1, 1, 0, 0]`

## Dry run 2

Input: `temperatures = [30, 40, 50, 60]`

| `today` | `temperature` | `stack` after processing | `answer` after processing | Action |
|---:|---:|---|---|---|
| - | - | `[]` | `[0, 0, 0, 0]` | Initialize output and stack |
| 0 | 30 | `[0]` | `[0, 0, 0, 0]` | Push first day |
| 1 | 40 | `[1]` | `[1, 0, 0, 0]` | Resolve day 0; push current day |
| 2 | 50 | `[2]` | `[1, 1, 0, 0]` | Resolve day 1; push current day |
| 3 | 60 | `[3]` | `[1, 1, 1, 0]` | Resolve day 2; day 3 has no warmer day |

Result: `[1, 1, 1, 0]`

## Dry run 3

Input: `temperatures = [70, 70, 71]`

| `today` | `temperature` | `stack` after processing | `answer` after processing | Action |
|---:|---:|---|---|---|
| - | - | `[]` | `[0, 0, 0]` | Initialize output and stack |
| 0 | 70 | `[0]` | `[0, 0, 0]` | Push first day |
| 1 | 70 | `[0, 1]` | `[0, 0, 0]` | Equal temperature is not warmer; push current day |
| 2 | 71 | `[2]` | `[2, 1, 0]` | Resolve both equal-temperature days; push current day |

Result: `[2, 1, 0]`

## Time and space complexity

- **Time:** `O(n)`; each day index is pushed and popped at most once.
- **Space:** `O(n)` for the output and unresolved day indices.

## Intuition

Keep indices of days whose next warmer day has not yet appeared. Their temperatures form a non-increasing stack. When today's temperature is warmer than the top, today is the first warmer day for that index, so pop it and store the distance. Each index is resolved once, replacing a scan of all future days for every position.

## Fully commented solution

```python
class Solution:
    def dailyTemperatures(self, temperatures: list[int]) -> list[int]:
        # Default every day to zero because some days never have a warmer day.
        answer = [0] * len(temperatures)
        # Store indices, not temperatures, so a warmer day can compute the wait distance.
        stack = []

        for today, temperature in enumerate(temperatures):
            while stack and temperatures[stack[-1]] < temperature:
                previous = stack.pop()
                answer[previous] = today - previous
            stack.append(today)

        return answer
```

# [901. Online Stock Span](https://leetcode.com/problems/online-stock-span/)

**Difficulty:** Medium  |  **Pattern:** Monotonic decreasing stack / span compression

## Problem statement

Design a `StockSpanner` that receives one daily stock price per call to `next`. For each price, return the span: the number of consecutive days ending today whose prices are less than or equal to today's price.

## Examples

1. Prices `[100, 80, 60, 70, 60, 75, 85]` → spans `[1, 1, 1, 2, 1, 4, 6]`.
2. Prices `[31, 41, 48, 59, 79]` → spans `[1, 2, 3, 4, 5]`.

## Python 3 signature

```python
class StockSpanner:
    def __init__(self):

    def next(self, price: int) -> int:
```

## Interview-grade solution

```python
class StockSpanner:
    def __init__(self):
        self.stack = []

    def next(self, price: int) -> int:
        span = 1
        while self.stack and self.stack[-1][0] <= price:
            span += self.stack.pop()[1]
        self.stack.append((price, span))
        return span
```

## Dry run 1

Price calls: `[100, 80, 60, 70, 60, 75, 85]`

| `price` | `span` returned | `self.stack` after call | Action |
|---:|---:|---|---|
| - | - | `[]` | Initialize stack of `(price, span)` pairs |
| 100 | 1 | `[(100, 1)]` | No prior price is at most 100 |
| 80 | 1 | `[(100, 1), (80, 1)]` | 100 is greater; start a new span |
| 60 | 1 | `[(100, 1), (80, 1), (60, 1)]` | 80 is greater; start a new span |
| 70 | 2 | `[(100, 1), (80, 1), (70, 2)]` | Pop `(60, 1)` and include that day |
| 60 | 1 | `[(100, 1), (80, 1), (70, 2), (60, 1)]` | 70 is greater; start a new span |
| 75 | 4 | `[(100, 1), (80, 1), (75, 4)]` | Pop spans for 60 and 70; total span is `1 + 1 + 2` |
| 85 | 6 | `[(100, 1), (85, 6)]` | Pop spans for 75 and 80; total span is `1 + 4 + 1` |

Result: `[1, 1, 1, 2, 1, 4, 6]`

## Dry run 2

Price calls: `[31, 41, 48, 59, 79]`

| `price` | `span` returned | `self.stack` after call | Action |
|---:|---:|---|---|
| - | - | `[]` | Initialize an empty stack |
| 31 | 1 | `[(31, 1)]` | First price starts span 1 |
| 41 | 2 | `[(41, 2)]` | Pop 31 and absorb its span |
| 48 | 3 | `[(48, 3)]` | Pop 41 and absorb its span |
| 59 | 4 | `[(59, 4)]` | Pop 48 and absorb its span |
| 79 | 5 | `[(79, 5)]` | Pop 59 and absorb its span |

Result: `[1, 2, 3, 4, 5]`

## Dry run 3

Price calls: `[100, 100, 90]`

| `price` | `span` returned | `self.stack` after call | Action |
|---:|---:|---|---|
| - | - | `[]` | Initialize stack of `(price, span)` pairs |
| 100 | 1 | `[(100, 1)]` | First price starts span 1 |
| 100 | 2 | `[(100, 2)]` | Equal prior price is included because the comparison is `<=` |
| 90 | 1 | `[(100, 2), (90, 1)]` | 100 is greater, so start a new span |

Result: `[1, 2, 1]`

## Time and space complexity

- **Time:** Amortized `O(1)` per `next` call; each stored pair is pushed and popped at most once.
- **Space:** `O(n)` in the worst case for the monotonic stack.

## Intuition

Keep decreasing prices on the stack, storing each price together with the span it already represents. When a new price arrives, every top price less than or equal to it is dominated and can be absorbed into the new span. The remaining top, if any, is the first earlier price greater than today's and forms the span boundary.

## Fully commented solution

```python
class StockSpanner:
    def __init__(self):
        # Each pair stores a decreasing boundary price and the span it summarizes.
        self.stack = []

    def next(self, price: int) -> int:
        # Today always counts as one day in its own span.
        span = 1
        while self.stack and self.stack[-1][0] <= price:
            # Absorb dominated days and all days already summarized by their spans.
            span += self.stack.pop()[1]
        self.stack.append((price, span))
        return span
```

# [84. Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/)

**Difficulty:** Hard  |  **Pattern:** Monotonic increasing stack of indices

## Problem statement

Given the heights of adjacent histogram bars, find the largest rectangle that can be formed using consecutive bars.

## Examples

1. `heights = [2, 1, 5, 6, 2, 3]` → `10`.
2. `heights = [2, 4]` → `4`.

## Python 3 signature

```python
class Solution:
    def largestRectangleArea(self, heights: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def largestRectangleArea(self, heights: list[int]) -> int:
        stack = []
        largest = 0

        # A trailing zero forces every remaining bar to find its right boundary.
        for right, height in enumerate(heights + [0]):
            while stack and heights[stack[-1]] > height:
                bar = stack.pop()
                left = stack[-1] + 1 if stack else 0
                width = right - left
                largest = max(largest, heights[bar] * width)
            stack.append(right)

        return largest
```

## Dry run 1

Input: `heights = [2, 1, 5, 6, 2, 3]`

| `right` | `height` | Stack after processing | Rectangle evaluated |
|---:|---:|---|---|
| 0 | 2 | `[0]` | No bar has found a smaller right boundary |
| 1 | 1 | `[1]` | Pop height 2: width 1, area 2 |
| 2 | 5 | `[1, 2]` | Height 5 waits for a shorter bar |
| 3 | 6 | `[1, 2, 3]` | Height 6 waits for a shorter bar |
| 4 | 2 | `[1, 4]` | Pop height 6: area 6; height 5: width 2, area 10 |
| 5 | 3 | `[1, 4, 5]` | Height 3 waits for a shorter bar |
| 6 | 0 | `[6]` | Flush height 3 (area 3), 2 (area 8), and 1 (area 6) |

Result: `10`

## Dry run 2

Input: `heights = [2, 4]`

| `right` | `height` | Stack after processing | Rectangle evaluated |
|---:|---:|---|---|
| 0 | 2 | `[0]` | Height 2 waits |
| 1 | 4 | `[0, 1]` | Height 4 waits |
| 2 | 0 | `[2]` | Pop height 4: area 4; height 2: width 2, area 4 |

Result: `4`

## Dry run 3

Input: `heights = [1, 1]`

| `right` | `height` | Stack after processing | Rectangle evaluated |
|---:|---:|---|---|
| 0 | 1 | `[0]` | Equal heights remain together because only strictly taller bars pop |
| 1 | 1 | `[0, 1]` | Keep the equal-height bar |
| 2 | 0 | `[2]` | Pop height 1 bars: areas 1 and 2 |

Result: `2`

## Time and space complexity

- **Time:** `O(n)`; each index is pushed and popped at most once.
- **Space:** `O(n)` for the stack.

## Intuition

For each bar, its maximum rectangle extends until the first shorter bar on either side. An increasing stack keeps bars whose right boundary is not known yet. When a shorter bar arrives, popped bars have just found that boundary, and the new stack top identifies their left boundary.

## Fully commented solution

```python
class Solution:
    def largestRectangleArea(self, heights: list[int]) -> int:
        # Store indices so each popped bar can recover its full horizontal width.
        stack = []
        largest = 0

        # The zero sentinel closes every increasing run, including at the end.
        for right, height in enumerate(heights + [0]):
            while stack and heights[stack[-1]] > height:
                bar = stack.pop()
                # The new top is the previous shorter bar; the rectangle starts after it.
                left = stack[-1] + 1 if stack else 0
                width = right - left
                largest = max(largest, heights[bar] * width)
            stack.append(right)

        return largest
```

# [85. Maximal Rectangle](https://leetcode.com/problems/maximal-rectangle/)

**Difficulty:** Hard  |  **Pattern:** Histogram reduction / monotonic stack

## Problem statement

Given a binary matrix, find the largest rectangle containing only `1`s.

## Examples

1. `matrix = [["1","0","1","0","0"],["1","0","1","1","1"],["1","1","1","1","1"],["1","0","0","1","0"]]` → `6`.
2. `matrix = [["0"]]` → `0`.

## Python 3 signature

```python
class Solution:
    def maximalRectangle(self, matrix: List[List[str]]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def maximalRectangle(self, matrix: list[list[str]]) -> int:
        if not matrix or not matrix[0]:
            return 0

        heights = [0] * len(matrix[0])
        largest = 0

        for row in matrix:
            for column, value in enumerate(row):
                heights[column] = heights[column] + 1 if value == '1' else 0
            largest = max(largest, self._largest_histogram_rectangle(heights))

        return largest

    def _largest_histogram_rectangle(self, heights: list[int]) -> int:
        stack = []
        largest = 0

        for right in range(len(heights) + 1):
            height = heights[right] if right < len(heights) else 0
            while stack and heights[stack[-1]] > height:
                bar = stack.pop()
                left = stack[-1] + 1 if stack else 0
                largest = max(largest, heights[bar] * (right - left))
            stack.append(right)

        return largest
```

## Dry run 1

Input:
`[["1","0","1","0","0"], ["1","0","1","1","1"], ["1","1","1","1","1"], ["1","0","0","1","0"]]`

| Row | Histogram heights | Largest rectangle so far |
|---:|---|---:|
| 1 | `[1, 0, 1, 0, 0]` | 1 |
| 2 | `[2, 0, 2, 1, 1]` | 3 |
| 3 | `[3, 1, 3, 2, 2]` | 6 |
| 4 | `[4, 0, 0, 3, 0]` | 6 |

Result: `6`

## Dry run 2

Input: `matrix = [["0"]]`

| Row | Histogram heights | Largest rectangle so far |
|---:|---|---:|
| 1 | `[0]` | 0 |

Result: `0`

## Dry run 3

Input: `matrix = [["1","1"], ["1","1"]]`

| Row | Histogram heights | Largest rectangle so far |
|---:|---|---:|
| 1 | `[1, 1]` | 2 |
| 2 | `[2, 2]` | 4 |

Result: `4`

## Time and space complexity

- **Time:** `O(rows * columns)`; each row histogram is processed in linear time.
- **Space:** `O(columns)` for the heights and monotonic stack.

## Intuition

Treat each row as the bottom of a histogram. The height at a column is the number of consecutive `1`s ending at that row. The largest rectangle ending on that row is exactly the largest rectangle in that histogram, so reuse the monotonic-stack boundary technique for every row.

## Fully commented solution

```python
class Solution:
    def maximalRectangle(self, matrix: list[list[str]]) -> int:
        if not matrix or not matrix[0]:
            return 0

        # Each height counts consecutive ones ending at the current row.
        heights = [0] * len(matrix[0])
        largest = 0

        for row in matrix:
            for column, value in enumerate(row):
                heights[column] = heights[column] + 1 if value == '1' else 0
            largest = max(largest, self._largest_histogram_rectangle(heights))

        return largest

    def _largest_histogram_rectangle(self, heights: list[int]) -> int:
        # Increasing bar indices wait until a shorter height fixes their width.
        stack = []
        largest = 0

        for right in range(len(heights) + 1):
            height = heights[right] if right < len(heights) else 0
            while stack and heights[stack[-1]] > height:
                bar = stack.pop()
                left = stack[-1] + 1 if stack else 0
                largest = max(largest, heights[bar] * (right - left))
            stack.append(right)

        return largest
```

# [907. Sum of Subarray Minimums](https://leetcode.com/problems/sum-of-subarray-minimums/)

**Difficulty:** Medium  |  **Pattern:** Monotonic stack / contribution counting

## Problem statement

For every contiguous subarray, take its minimum; return the sum of those minimums modulo `10**9 + 7`.

## Examples

1. `arr = [3, 1, 2, 4]` → `17`.
2. `arr = [11, 81, 94, 43, 3]` → `444`.

## Python 3 signature

```python
class Solution:
    def sumSubarrayMins(self, arr: List[int]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def sumSubarrayMins(self, arr: list[int]) -> int:
        modulo = 10**9 + 7
        stack = []
        total = 0

        # The sentinel is smaller than every allowed array value, so it flushes the stack.
        for right in range(len(arr) + 1):
            current = arr[right] if right < len(arr) else 0
            while stack and arr[stack[-1]] > current:
                minimum = stack.pop()
                left_count = minimum - (stack[-1] if stack else -1)
                right_count = right - minimum
                total += arr[minimum] * left_count * right_count
            stack.append(right)

        return total % modulo
```

## Dry run 1

Input: `arr = [3, 1, 2, 4]`

| Minimum value | Left choices | Right choices | Contribution |
|---:|---:|---:|---:|
| 3 | 1 | 1 | 3 |
| 1 | 2 | 3 | 6 |
| 2 | 1 | 2 | 4 |
| 4 | 1 | 1 | 4 |

Result: `3 + 6 + 4 + 4 = 17`

## Dry run 2

Input: `arr = [2, 2]`

| Index | Value | Left choices | Right choices | Contribution |
|---:|---:|---:|---:|---:|
| 0 | 2 | 1 | 2 | 4 |
| 1 | 2 | 1 | 1 | 2 |

Result: `6`; the strict `>` pop condition gives equal values a consistent tie ownership.

## Dry run 3

Input: `arr = [5]`

| Index | Value | Left choices | Right choices | Contribution |
|---:|---:|---:|---:|---:|
| 0 | 5 | 1 | 1 | 5 |

Result: `5`

## Time and space complexity

- **Time:** `O(n)`; each index is pushed and popped at most once.
- **Space:** `O(n)` for the stack.

## Intuition

Count subarrays by their minimum instead of enumerating them. When an index is popped, the stack top is its nearest previous strictly smaller value and the current position is its next smaller value. The number of subarrays where it owns the minimum is the product of the available left and right boundary choices. Using a strict comparison assigns duplicate minima consistently.

## Fully commented solution

```python
class Solution:
    def sumSubarrayMins(self, arr: list[int]) -> int:
        modulo = 10**9 + 7
        # Increasing values stay unresolved until a smaller value fixes their right boundary.
        stack = []
        total = 0

        # All input values are positive, so zero safely flushes every remaining index.
        for right in range(len(arr) + 1):
            current = arr[right] if right < len(arr) else 0
            while stack and arr[stack[-1]] > current:
                minimum = stack.pop()
                left_count = minimum - (stack[-1] if stack else -1)
                right_count = right - minimum
                # Multiply the number of left/right choices by this minimum's value.
                total += arr[minimum] * left_count * right_count
            stack.append(right)

        return total % modulo
```

# [150. Evaluate Reverse Polish Notation](https://leetcode.com/problems/evaluate-reverse-polish-notation/)

**Difficulty:** Medium  |  **Pattern:** Stack / postfix expression evaluation

## Problem statement

Evaluate an arithmetic expression written in Reverse Polish Notation. Each operator applies to the two most recent values, with division truncating toward zero.

## Examples

1. `tokens = ["2","1","+","3","*"]` → `9`.
2. `tokens = ["4","13","5","/","+"]` → `6`.

## Python 3 signature

```python
class Solution:
    def evalRPN(self, tokens: List[str]) -> int:
```

## Interview-grade solution

```python
class Solution:
    def evalRPN(self, tokens: list[str]) -> int:
        stack = []
        operators = {'+', '-', '*', '/'}

        for token in tokens:
            if token not in operators:
                stack.append(int(token))
                continue

            right = stack.pop()
            left = stack.pop()
            if token == '+':
                stack.append(left + right)
            elif token == '-':
                stack.append(left - right)
            elif token == '*':
                stack.append(left * right)
            else:
                quotient = abs(left) // abs(right)
                stack.append(-quotient if (left < 0) != (right < 0) else quotient)

        return stack[-1]
```

## Dry run 1

Input: `tokens = ["2", "1", "+", "3", "*"]`

| Token | Stack after processing | Action |
|---|---|---|
| `2` | `[2]` | Push operand |
| `1` | `[2, 1]` | Push operand |
| `+` | `[3]` | Pop 1 and 2; push `2 + 1` |
| `3` | `[3, 3]` | Push operand |
| `*` | `[9]` | Pop 3 and 3; push `3 * 3` |

Result: `9`

## Dry run 2

Input: `tokens = ["4", "13", "5", "/", "+"]`

| Token | Stack after processing | Action |
|---|---|---|
| `4` | `[4]` | Push operand |
| `13` | `[4, 13]` | Push operand |
| `5` | `[4, 13, 5]` | Push operand |
| `/` | `[4, 2]` | Compute `13 / 5`, truncating toward zero |
| `+` | `[6]` | Add the two remaining operands |

Result: `6`

## Dry run 3

Input: `tokens = ["-7", "3", "/"]`

| Token | Stack after processing | Action |
|---|---|---|
| `-7` | `[-7]` | Push negative operand |
| `3` | `[-7, 3]` | Push divisor |
| `/` | `[-2]` | Truncate `-7 / 3` toward zero |

Result: `-2`

## Time and space complexity

- **Time:** `O(n)` for `n` tokens.
- **Space:** `O(n)` for the operand stack.

## Intuition

Postfix notation puts each operator after its operands, so no precedence rules or parentheses need to be parsed. Push operands. At an operator, pop the right operand first and then the left, apply the operation in that order, and push the result for later operators.

## Fully commented solution

```python
class Solution:
    def evalRPN(self, tokens: list[str]) -> int:
        # Values on the stack are operands whose operators have not appeared yet.
        stack = []
        operators = {'+', '-', '*', '/'}

        for token in tokens:
            if token not in operators:
                stack.append(int(token))
                continue

            # Pop right first: subtraction and division are not commutative.
            right = stack.pop()
            left = stack.pop()
            if token == '+':
                stack.append(left + right)
            elif token == '-':
                stack.append(left - right)
            elif token == '*':
                stack.append(left * right)
            else:
                # Integer floor division rounds away from zero for negatives; truncate explicitly.
                quotient = abs(left) // abs(right)
                stack.append(-quotient if (left < 0) != (right < 0) else quotient)

        return stack[-1]
```

# [224. Basic Calculator](https://leetcode.com/problems/basic-calculator/)

**Difficulty:** Hard  |  **Pattern:** Stack / nested expression signs

## Problem statement

Evaluate a string expression containing non-negative integers, `+`, `-`, parentheses, and spaces. Parentheses may be nested.

## Examples

1. `s = "1 + 1"` → `2`.
2. `s = " 2-1 + 2 "` → `3`.
3. `s = "(1+(4+5+2)-3)+(6+8)"` → `23`.

## Python 3 signature

```python
class Solution:
    def calculate(self, s: str) -> int:
```

## Interview-grade solution

```python
class Solution:
    def calculate(self, s: str) -> int:
        stack = []
        total = 0
        number = 0
        sign = 1

        for character in s:
            if character.isdigit():
                number = number * 10 + int(character)
            elif character in '+-':
                total += sign * number
                number = 0
                sign = 1 if character == '+' else -1
            elif character == '(':
                # Save the outer expression context before evaluating the nested one.
                stack.append(total)
                stack.append(sign)
                total = 0
                sign = 1
            elif character == ')':
                total += sign * number
                number = 0
                total *= stack.pop()
                total += stack.pop()

        return total + sign * number
```

## Dry run 1

Input: `s = "2-(3+1)"`

| Character/event | `total` | `number` | `sign` | Stack | Action |
|---|---:|---:|---:|---|---|
| `2` | 0 | 2 | 1 | `[]` | Build the first number |
| `-` | 2 | 0 | -1 | `[]` | Commit 2 and set subtraction sign |
| `(` | 0 | 0 | 1 | `[2, -1]` | Save outer total and sign |
| `3+1` | 3 | 1 | 1 | `[2, -1]` | Accumulate the inner expression |
| `)` | -2 | 0 | 1 | `[]` | Finish 4, multiply by -1, then add the saved outer total 2 |

Result: `-2`

## Dry run 2

Input: `s = "1-(2-5)"`

| Character/event | `total` | `number` | `sign` | Stack | Action |
|---|---:|---:|---:|---|---|
| `1-` | 1 | 0 | -1 | `[]` | Commit the outer 1 |
| `(` | 0 | 0 | 1 | `[1, -1]` | Save the outer expression |
| `2-` | 2 | 0 | -1 | `[1, -1]` | Start subtracting the next number |
| `5)` | 4 | 0 | 1 | `[]` | Inner result is -3; outer negative makes it 3, then add outer 1 |

Result: `4`

## Dry run 3

Input: `s = "-(3-(2+1)+4)"`

| Event | Current expression state | Action |
|---|---|---|
| `-(` | Outer sign `-1` saved on the stack | Begin the parenthesized expression |
| `3-` | Inner total is 3; next sign is negative | Prepare to evaluate `(2+1)` |
| `(2+1)` | Inner total becomes 0 | The nested group evaluates to 3, so `3 - 3 = 0` |
| `+4)` | Parenthesized total becomes 4 | Apply the saved outer sign |

Result: `-4`

## Time and space complexity

- **Time:** `O(n)` for the expression.
- **Space:** `O(n)` in the worst case for nested parentheses.

## Intuition

Within one parenthesis level, only addition and subtraction matter, so keep a running total, the current number, and its sign. When `(` appears, save the outer total and sign; when `)` closes, finish the inner number, apply the saved sign to the inner total, and merge it into the outer expression.

## Fully commented solution

```python
class Solution:
    def calculate(self, s: str) -> int:
        # Track the current level separately from any enclosing parentheses.
        stack = []
        total = 0
        number = 0
        sign = 1

        for character in s:
            if character.isdigit():
                number = number * 10 + int(character)
            elif character in '+-':
                # A sign applies to the complete number immediately before it.
                total += sign * number
                number = 0
                sign = 1 if character == '+' else -1
            elif character == '(':
                # Save outer state so the nested result can be signed and restored.
                stack.append(total)
                stack.append(sign)
                total = 0
                sign = 1
            elif character == ')':
                total += sign * number
                number = 0
                total *= stack.pop()
                total += stack.pop()

        return total + sign * number
```

# [227. Basic Calculator II](https://leetcode.com/problems/basic-calculator-ii/)

**Difficulty:** Medium  |  **Pattern:** Stack / operator precedence

## Problem statement

Evaluate an expression containing non-negative integers and the operators `+`, `-`, `*`, and `/`. Multiplication and division have precedence over addition and subtraction; division truncates toward zero.

## Examples

1. `s = "3+2*2"` → `7`.
2. `s = " 14-3/2 "` → `13`.
3. `s = "0-3/2"` → `-1`.

## Python 3 signature

```python
class Solution:
    def calculate(self, s: str) -> int:
```

## Interview-grade solution

```python
class Solution:
    def calculate(self, s: str) -> int:
        stack = []
        number = 0
        operator = '+'

        for index, character in enumerate(s + '+'):
            if character.isdigit():
                number = number * 10 + int(character)
                continue
            if character == ' ':
                continue

            if operator == '+':
                stack.append(number)
            elif operator == '-':
                stack.append(-number)
            elif operator == '*':
                stack.append(stack.pop() * number)
            else:
                previous = stack.pop()
                quotient = abs(previous) // number
                stack.append(-quotient if previous < 0 else quotient)

            number = 0
            operator = character

        return sum(stack)
```

## Dry run 1

Input: `s = "3+2*2"`

| Operator just processed | Stack | Action |
|---|---|---|
| `+` | `[3]` | Store the first additive term |
| `*` | `[3, 2]` | Store 2; multiplication is deferred until its right operand is read |
| Sentinel `+` | `[3, 4]` | Replace the previous term with `2 * 2` |

Result: `sum([3, 4]) = 7`

## Dry run 2

Input: `s = "14-3/2"`

| Operator just processed | Stack | Action |
|---|---|---|
| `-` | `[14]` | Store the first term |
| `/` | `[14, -3]` | Store `-3` as the subtraction term |
| Sentinel `+` | `[14, -1]` | Divide the prior term by 2, truncating toward zero |

Result: `13`

## Dry run 3

Input: `s = "0-3/2"`

| Operator just processed | Stack | Action |
|---|---|---|
| `-` | `[0]` | Store the first term |
| `/` | `[0, -3]` | Store the subtraction term |
| Sentinel `+` | `[0, -1]` | Compute `-3 / 2` with truncation toward zero |

Result: `-1`

## Time and space complexity

- **Time:** `O(n)` for the expression.
- **Space:** `O(n)` for additive terms in the stack.

## Intuition

Addition and subtraction can be postponed because they have lower precedence. Keep each additive term on the stack with its sign. When `*` or `/` is encountered, immediately combine the current number with the previous term. A trailing sentinel operator commits the final number without a special end-of-string branch.

## Fully commented solution

```python
class Solution:
    def calculate(self, s: str) -> int:
        # Store signed additive terms; multiplication and division collapse in place.
        stack = []
        number = 0
        operator = '+'

        for index, character in enumerate(s + '+'):
            if character.isdigit():
                number = number * 10 + int(character)
                continue
            if character == ' ':
                continue

            if operator == '+':
                stack.append(number)
            elif operator == '-':
                stack.append(-number)
            elif operator == '*':
                stack.append(stack.pop() * number)
            else:
                previous = stack.pop()
                # The divisor is a non-negative parsed number; preserve truncation toward zero.
                quotient = abs(previous) // number
                stack.append(-quotient if previous < 0 else quotient)

            number = 0
            operator = character

        return sum(stack)
```

# [394. Decode String](https://leetcode.com/problems/decode-string/)

**Difficulty:** Medium  |  **Pattern:** Stack / nested repetition

## Problem statement

Decode an encoded string where `k[encoded_string]` means the bracketed string is repeated `k` times. Encoded sections may be nested.

## Examples

1. `s = "3[a]2[bc]"` → `"aaabcbc"`.
2. `s = "3[a2[c]]"` → `"accaccacc"`.
3. `s = "2[abc]3[cd]ef"` → `"abcabccdcdcdef"`.

## Python 3 signature

```python
class Solution:
    def decodeString(self, s: str) -> str:
```

## Interview-grade solution

```python
class Solution:
    def decodeString(self, s: str) -> str:
        stack = []
        number = 0
        current = ''

        for character in s:
            if character.isdigit():
                number = number * 10 + int(character)
            elif character == '[':
                stack.append((current, number))
                current = ''
                number = 0
            elif character == ']':
                previous, repeat = stack.pop()
                current = previous + current * repeat
            else:
                current += character

        return current
```

## Dry run 1

Input: `s = "3[a]2[bc]"`

| Character/event | `current` | Stack | Action |
|---|---|---|---|
| `3[` | `""` | `[("", 3)]` | Save repeat count and outer text |
| `a]` | `"aaa"` | `[]` | Repeat inner text three times |
| `2[` | `""` | `[("aaa", 2)]` | Save current decoded prefix |
| `bc]` | `"aaabcbc"` | `[]` | Append `"bc"` twice to the prefix |

Result: `"aaabcbc"`

## Dry run 2

Input: `s = "3[a2[c]]"`

| Character/event | `current` | Stack | Action |
|---|---|---|---|
| `3[a` | `"a"` | `[("", 3)]` | Start the outer repeated section |
| `2[` | `""` | `[("", 3), ("a", 2)]` | Save outer partial text and nested count |
| `c]` | `"acc"` | `[("", 3)]` | Expand inner `"c"` twice after `"a"` |
| `]` | `"accaccacc"` | `[]` | Repeat the completed outer text three times |

Result: `"accaccacc"`

## Dry run 3

Input: `s = "2[ab3[c]]"`

| Character/event | `current` | Stack | Action |
|---|---|---|---|
| `2[ab` | `"ab"` | `[("", 2)]` | Build the outer section |
| `3[` | `""` | `[("", 2), ("ab", 3)]` | Save `"ab"` and begin the nested section |
| `c]` | `"abccc"` | `[("", 2)]` | Expand `"c"` three times |
| `]` | `"abcccabccc"` | `[]` | Repeat the nested result twice |

Result: `"abcccabccc"`

## Time and space complexity

- **Time:** `O(n * m)` worst case, where `n` is the encoded input length and `m` is the decoded output length; Python string concatenation may copy an intermediate decoded prefix at each nesting level.
- **Space:** `O(n * m)` worst case because nested frames can retain prefixes, plus the decoded output.

## Intuition

An opening bracket starts a new decoding context. Save the already-decoded prefix and its repeat count, then build the inner text independently. At the matching closing bracket, expand the inner text and attach it to the saved prefix. Nested brackets naturally resolve from the stack's top.

## Fully commented solution

```python
class Solution:
    def decodeString(self, s: str) -> str:
        # Each frame preserves the outer text and repeat count for one open bracket.
        stack = []
        number = 0
        current = ''

        for character in s:
            if character.isdigit():
                number = number * 10 + int(character)
            elif character == '[':
                stack.append((current, number))
                current = ''
                number = 0
            elif character == ']':
                previous, repeat = stack.pop()
                # The most recently opened section finishes first.
                current = previous + current * repeat
            else:
                current += character

        return current
```

# [71. Simplify Path](https://leetcode.com/problems/simplify-path/)

**Difficulty:** Medium  |  **Pattern:** Stack / path normalization

## Problem statement

Given an absolute Unix-style path, normalize it by removing redundant separators, `.` components, and resolvable `..` components.

## Examples

1. `path = "/home/"` → `"/home"`.
2. `path = "/../"` → `"/"`.
3. `path = "/home//foo/"` → `"/home/foo"`.

## Python 3 signature

```python
class Solution:
    def simplifyPath(self, path: str) -> str:
```

## Interview-grade solution

```python
class Solution:
    def simplifyPath(self, path: str) -> str:
        stack = []

        for part in path.split('/'):
            if part in {'', '.'}:
                continue
            if part == '..':
                if stack:
                    stack.pop()
            else:
                stack.append(part)

        return '/' + '/'.join(stack)
```

## Dry run 1

Input: `path = "/home/"`

| Component | Stack after processing | Action |
|---|---|---|
| `""` | `[]` | Ignore the leading separator |
| `"home"` | `["home"]` | Add a directory |
| `""` | `["home"]` | Ignore the trailing separator |

Result: `"/home"`

## Dry run 2

Input: `path = "/a/./b/../../c/"`

| Component | Stack after processing | Action |
|---|---|---|
| `"a"` | `["a"]` | Add directory |
| `"."` | `["a"]` | Current directory does not change the path |
| `"b"` | `["a", "b"]` | Add directory |
| `".."` | `["a"]` | Move up one directory |
| `".."` | `[]` | Move up again |
| `"c"` | `["c"]` | Add directory from root |

Result: `"/c"`

## Dry run 3

Input: `path = "/../../"`

| Component | Stack after processing | Action |
|---|---|---|
| `".."` | `[]` | At root, moving up has no effect |
| `".."` | `[]` | Cannot move above root |

Result: `"/"`

## Time and space complexity

- **Time:** `O(n)` for a path of length `n`.
- **Space:** `O(n)` for path components.

## Intuition

Each ordinary directory enters the path, while `..` removes the most recent directory when possible. The stack cannot move above root, and empty or `.` components do not change the path. Joining the remaining components with one leading slash produces the canonical absolute path.

## Fully commented solution

```python
class Solution:
    def simplifyPath(self, path: str) -> str:
        # Keep only directories that remain in the canonical path.
        stack = []

        for part in path.split('/'):
            if part in {'', '.'}:
                continue
            if part == '..':
                # A root path has no parent, so ignore excess ".." components.
                if stack:
                    stack.pop()
            else:
                stack.append(part)

        return '/' + '/'.join(stack)
```

# [402. Remove K Digits](https://leetcode.com/problems/remove-k-digits/)

**Difficulty:** Medium  |  **Pattern:** Greedy monotonic stack

## Problem statement

Given a non-negative integer as a string, remove exactly `k` digits so the remaining number is as small as possible. Return the result without leading zeros, or `"0"` if it is empty.

## Examples

1. `num = "1432219", k = 3` → `"1219"`.
2. `num = "10200", k = 1` → `"200"`.
3. `num = "10", k = 2` → `"0"`.

## Python 3 signature

```python
class Solution:
    def removeKdigits(self, num: str, k: int) -> str:
```

## Interview-grade solution

```python
class Solution:
    def removeKdigits(self, num: str, k: int) -> str:
        stack = []

        for digit in num:
            # Removing a larger earlier digit improves the number at the earliest position.
            while k and stack and stack[-1] > digit:
                stack.pop()
                k -= 1
            stack.append(digit)

        # If digits were non-decreasing, remove the remaining count from the right.
        if k:
            stack = stack[:-k]

        return ''.join(stack).lstrip('0') or '0'
```

## Dry run 1

Input: `num = "1432219", k = 3`

| Digit | Stack after processing | Remaining removals |
|---:|---|---:|
| 1 | `"1"` | 3 |
| 4 | `"14"` | 3 |
| 3 | `"13"` | 2 |
| 2 | `"12"` | 1 |
| 2 | `"122"` | 1 |
| 1 | `"121"` | 0 |
| 9 | `"1219"` | 0 |

Result: `"1219"`

## Dry run 2

Input: `num = "10200", k = 1`

| Digit | Stack after processing | Remaining removals |
|---:|---|---:|
| 1 | `"1"` | 1 |
| 0 | `"0"` | 0 |
| 2 | `"02"` | 0 |
| 0 | `"020"` | 0 |
| 0 | `"0200"` | 0 |

After trimming leading zeros, result: `"200"`

## Dry run 3

Input: `num = "12345", k = 2`

| Phase | Stack/value | Action |
|---|---|---|
| Scan | `"12345"` | No descending adjacent pair allows a greedy pop |
| Remove remaining digits | `"123"` | Remove the last two digits |

Result: `"123"`

## Time and space complexity

- **Time:** `O(n)`; each digit is pushed once and popped at most once.
- **Space:** `O(n)` for the stack.

## Intuition

The most significant remaining digit should be as small as possible. When a smaller digit arrives, remove any larger preceding digit while removals remain; this improves the number at the earliest differing position. If the digits are already non-decreasing, remove from the end. Strip leading zeros after all removals.

## Fully commented solution

```python
class Solution:
    def removeKdigits(self, num: str, k: int) -> str:
        # Keep the smallest useful prefix by discarding larger digits before a smaller one.
        stack = []

        for digit in num:
            while k and stack and stack[-1] > digit:
                stack.pop()
                k -= 1
            stack.append(digit)

        # A non-decreasing number is minimized by removing its least significant digits.
        if k:
            stack = stack[:-k]

        # An empty result and an all-zero result both represent zero.
        return ''.join(stack).lstrip('0') or '0'
```

# [316. Remove Duplicate Letters](https://leetcode.com/problems/remove-duplicate-letters/)

**Difficulty:** Medium  |  **Pattern:** Greedy monotonic stack / lexicographic subsequence

## Problem statement

Remove repeated letters so every distinct letter appears once, and the result is the smallest possible in lexicographic order while preserving relative order.

## Examples

1. `s = "bcabc"` → `"abc"`.
2. `s = "cbacdcbc"` → `"acdb"`.

## Python 3 signature

```python
class Solution:
    def removeDuplicateLetters(self, s: str) -> str:
```

## Interview-grade solution

```python
from collections import Counter


class Solution:
    def removeDuplicateLetters(self, s: str) -> str:
        remaining = Counter(s)
        stack = []
        used = set()

        for character in s:
            remaining[character] -= 1
            if character in used:
                continue

            # Replace a larger choice only when it can still be included later.
            while (stack and stack[-1] > character
                   and remaining[stack[-1]] > 0):
                used.remove(stack.pop())

            stack.append(character)
            used.add(character)

        return ''.join(stack)
```

## Dry run 1

Input: `s = "bcabc"`

| Character | Stack after processing | Action |
|---|---|---|
| `b` | `"b"` | First occurrence; keep it |
| `c` | `"bc"` | Keep it |
| `a` | `"a"` | Pop `c` and `b`; both occur again later |
| `b` | `"ab"` | Add `b` again |
| `c` | `"abc"` | Add `c` again |

Result: `"abc"`

## Dry run 2

Input: `s = "cbacdcbc"`

| Character | Stack after processing | Action |
|---|---|---|
| `c`, `b`, `a` | `"a"` | Each larger top can be removed because it appears later |
| `c`, `d` | `"acd"` | Add new distinct letters |
| `c` | `"acd"` | Skip; `c` is already used |
| `b` | `"acdb"` | Keep `d` and `c`; neither can be added later |
| `c` | `"acdb"` | Skip duplicate |

Result: `"acdb"`

## Dry run 3

Input: `s = "abacb"`

| Character | Stack after processing | Action |
|---|---|---|
| `a` | `"a"` | Keep first `a` |
| `b` | `"ab"` | Keep `b` |
| `a` | `"ab"` | Skip duplicate |
| `c` | `"abc"` | Add `c` |
| `b` | `"abc"` | Skip duplicate |

Result: `"abc"`

## Time and space complexity

- **Time:** `O(n)`; every character is pushed and popped at most once.
- **Space:** `O(n)` for frequencies, membership, and stack.

## Intuition

Build the answer from left to right. A smaller character should replace a larger stack-top character if that larger character appears again later; otherwise popping it would make it impossible to include every distinct letter. The `used` set prevents duplicates, and remaining frequencies tell whether a popped character can be recovered.

## Fully commented solution

```python
from collections import Counter


class Solution:
    def removeDuplicateLetters(self, s: str) -> str:
        # Remaining counts answer whether a popped character can be placed later.
        remaining = Counter(s)
        stack = []
        used = set()

        for character in s:
            remaining[character] -= 1
            if character in used:
                continue

            while (stack and stack[-1] > character
                   and remaining[stack[-1]] > 0):
                # Remove a worse prefix choice only when its required copy remains ahead.
                used.remove(stack.pop())

            stack.append(character)
            used.add(character)

        return ''.join(stack)
```
