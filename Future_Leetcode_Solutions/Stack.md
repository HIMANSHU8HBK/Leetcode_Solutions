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
