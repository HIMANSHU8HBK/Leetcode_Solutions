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
