# 234. Palindrome Linked List
  
<br>**Problem:** https://leetcode.com/problems/palindrome-linked-list/<br>

**Difficulty:** Easy<br>
**Topics:** Linked List, Two Pointers, Stack, Recursion<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-09 22:46 local time

**Runtime:** 173 ms (beats 10.615399999999863%)
**Memory:** 66 MB (beats 91.65649999999997%)


<!-- leetgit:submissionId=2213362674 codeHash=31c859fd5aa459df0ffcdfc3f308c5bd14f87dc78149bcb4dabd948b65da068f notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
# Definition for singly-linked list.
# class ListNode(object):
#     def __init__(self, val=0, next=None):
#         self.val = val
#         self.next = next
class Solution(object):
    def isPalindrome(self, head):
        if head.next is None:
            return True
        fast=head
        slow =head
        while fast is not None and fast.next is not None:
            slow=slow.next
            fast=fast.next.next
        temp = None
        while slow is not None:
            next1 = slow.next
            slow.next = temp
            temp = slow
            slow = next1
        t = temp
        a=head
        while t is not None:
            if t.val!=a.val:
                return False
            t=t.next
            a=a.next
        return True
        

        

        
```
