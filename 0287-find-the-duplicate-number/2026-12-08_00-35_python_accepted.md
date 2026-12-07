# 287. Find the Duplicate Number
  
<br>**Problem:** https://leetcode.com/problems/find-the-duplicate-number/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Two Pointers, Binary Search, Bit Manipulation, Pigeonhole Principle, Floyd's Cycle Finding Algorithm<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-08 00:35 local time

**Runtime:** 38 ms (beats 55.110900000000036%)
**Memory:** 21 MB (beats 36.78880000000001%)


<!-- leetgit:submissionId=2211789378 codeHash=e79694f22755b921aca21b230e5aa1542e842768f381f1cdb189de96172f81ac notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def findDuplicate(self, nums):
        slow=nums[0]
        fast=nums[0]

        while True:
            slow=nums[slow]
            fast=nums[nums[fast]]
            if slow==fast:
                break
        slow=nums[0]
        while slow!=fast:
            slow=nums[slow]
            fast=nums[fast]
        return slow
        
        
```
