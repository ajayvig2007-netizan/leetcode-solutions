# 202. Happy Number
  
<br>**Problem:** https://leetcode.com/problems/happy-number/<br>

**Difficulty:** Easy<br>
**Topics:** Hash Table, Math, Two Pointers, Floyd's Cycle Finding Algorithm<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-07 23:40 local time

**Runtime:** 1 ms (beats 82.9428%)
**Memory:** 12.4 MB (beats 11.277799999999996%)


<!-- leetgit:submissionId=2211753900 codeHash=16c27b567434dfa74da09c925ad3030dcb2f196bfd470c389bfcd9e9213e07fa notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def isHappy(self, n):
        def getSum(n):
            total=0
            while n>0:
                total+=(n%10)*(n%10)
                n//=10
            return total
        slow=n
        fast=n
        while True:
            slow=getSum(slow)
            fast=getSum(getSum(fast))

            if fast==1:
                return True       
            if fast==slow:
                return False 
        
```
