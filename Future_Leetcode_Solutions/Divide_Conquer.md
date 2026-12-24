# [148. Sort List](https://leetcode.com/problems/sort-list/)

**Difficulty:** Medium  |  **Pattern:** Divide and conquer / linked-list merge sort

## Problem statement

Sort a singly linked list in ascending order and return its head. The list must be sorted by relinking nodes rather than converting it to an array.

## Examples

1. `head = [4, 2, 1, 3]` → `[1, 2, 3, 4]`.
2. `head = [-1, 5, 3, 4, 0]` → `[-1, 0, 3, 4, 5]`.

## Python 3 signature

```python
class Solution:
    def sortList(self, head: Optional[ListNode]) -> Optional[ListNode]:
```

## Interview-grade solution

```python
class Solution:
    def sortList(self, head: ListNode | None) -> ListNode | None:
        if not head or not head.next:
            return head

        slow, fast = head, head.next
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

        second = slow.next
        slow.next = None
        left = self.sortList(head)
        right = self.sortList(second)
        return self.merge(left, right)

    def merge(self, left: ListNode | None, right: ListNode | None) -> ListNode | None:
        dummy = ListNode(0)
        tail = dummy
        while left and right:
            if left.val <= right.val:
                tail.next = left
                left = left.next
            else:
                tail.next = right
                right = right.next
            tail = tail.next
        tail.next = left if left else right
        return dummy.next
```

## Dry run 1

Input: `head = [4, 2, 1, 3]`

| Stage | Left list | Right list | Result / action |
|---|---|---|---|
| Initialize | `[4, 2, 1, 3]` | - | Base case does not apply; set `slow = 4`, `fast = 2` |
| Split | `[4, 2]` | `[1, 3]` | Slow/fast meet the midpoint; cut after `2` |
| Sort left half | `[2, 4]` | - | Recursively split `[4, 2]` into `[4]` and `[2]`, then merge |
| Sort right half | `[1, 3]` | - | Recursively split `[1, 3]` into `[1]` and `[3]`, then merge |
| Merge halves | `[2, 4]` | `[1, 3]` | Link nodes in order: `1`, `2`, `3`, `4` |

Result: `[1, 2, 3, 4]`

## Dry run 2

Input: `head = [-1, 5, 3, 4, 0]`

| Stage | Left list | Right list | Result / action |
|---|---|---|---|
| Initialize | `[-1, 5, 3, 4, 0]` | - | Set `slow = -1`, `fast = 5` |
| Split | `[-1, 5, 3]` | `[4, 0]` | Fast advances two links per step; cut after `3` |
| Sort left half | `[-1, 3, 5]` | - | Recursively split and merge the three-node half |
| Sort right half | `[0, 4]` | - | Recursively split and merge the two-node half |
| Merge halves | `[-1, 3, 5]` | `[0, 4]` | Link the smaller current node until both halves are consumed |

Result: `[-1, 0, 3, 4, 5]`

## Dry run 3

Input: `head = []`

| Stage | `head` | Result / action |
|---|---|---|
| Initialize | `None` | Empty list satisfies the base case |
| Return | `None` | Return the original head |

Result: `[]`

## Time and space complexity

- **Time:** `O(n log n)`; each recursion level splits the list and merges all `n` nodes.
- **Space:** `O(log n)` recursion stack; merging relinks existing nodes.

## Intuition

Merge sort fits linked lists because the midpoint can be found with slow and fast pointers, and sorted halves can be merged by changing links without random access. Cut the list into two smaller lists, sort each recursively, then merge them with two pointers. The halving gives `O(log n)` levels, with `O(n)` work per level.

## Fully commented solution

```python
class Solution:
    def sortList(self, head: ListNode | None) -> ListNode | None:
        # A list with fewer than two nodes is already sorted and needs no links changed.
        if not head or not head.next:
            return head

        # Slow advances one node while fast advances two, locating the midpoint.
        slow, fast = head, head.next
        while fast and fast.next:
            slow = slow.next
            fast = fast.next.next

        # Detach the second half so the recursive calls receive independent lists.
        second = slow.next
        slow.next = None
        left = self.sortList(head)
        right = self.sortList(second)
        return self.merge(left, right)

    def merge(self, left: ListNode | None, right: ListNode | None) -> ListNode | None:
        # Dummy head avoids a special case for choosing the first merged node.
        dummy = ListNode(0)
        tail = dummy
        while left and right:
            if left.val <= right.val:
                tail.next = left
                left = left.next
            else:
                tail.next = right
                right = right.next
            tail = tail.next

        # Only one half can remain; attach it without copying any nodes.
        tail.next = left if left else right
        return dummy.next
```
