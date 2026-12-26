# 148. Sort List
  
<br>**Problem:** https://leetcode.com/problems/sort-list/<br>

**Difficulty:** Medium<br>
**Topics:** Linked List, Two Pointers, Divide and Conquer, Sorting, Merge Sort<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-26 17:44 local time

**Runtime:** 206 ms (beats 91.46659999999996%)
**Memory:** 68.2 MB (beats 5.251500000000013%)


<!-- leetgit:submissionId=2225159927 codeHash=0b17b2410d0e80dd647ddcc146d8ce4f2e686c76a081ea4958fc598f0e408e4a notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
# Definition for singly-linked list.
# class ListNode(object):
#     def __init__(self, val=0, next=None):
#         self.val = val
#         self.next = next
class Solution(object):
    def sortList(self, head):
        arr=[]
        curr =head
        if head is None:
            return None
        while curr is not None:
            arr.append(curr.val)
            curr=curr.next
        arr.sort()
        d=ListNode(0)
        curr=d
        for i in arr:
            curr.next=ListNode(i)
            curr=curr.next
        return d.next

        
        
```
