# 1411. Convert Binary Number in a Linked List to Integer
  
<br>**Problem:** https://leetcode.com/problems/convert-binary-number-in-a-linked-list-to-integer/<br>

**Difficulty:** Easy<br>
**Topics:** Linked List, Math<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-09 21:19 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 12.1 MB (beats 58.33340000000001%)


<!-- leetgit:submissionId=2213290602 codeHash=39deaaf4861464723f6a35d6b567a58860b746bf1713c4df62cbf6f56de73e5d notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
# Definition for singly-linked list.
# class ListNode(object):
#     def __init__(self, val=0, next=None):
#         self.val = val
#         self.next = next
class Solution(object):
    def getDecimalValue(self, head):
        n=head
        ans=0
        while n is not None:
            ans=ans*2+n.val
            n=n.next
        return ans


        
        
```
