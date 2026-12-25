# 724. Find Pivot Index
  
<br>**Problem:** https://leetcode.com/problems/find-pivot-index/<br>

**Difficulty:** Easy<br>
**Topics:** Array, Prefix Sum<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-22 20:44 local time

**Runtime:** 16 ms (beats 21.10480000000001%)
**Memory:** 13.5 MB (beats 7.950199999999999%)


<!-- leetgit:submissionId=2222686115 codeHash=fb70a76d9a79a893b1434b1d20471e854c46404700237bbdaff6acd204a88bf3 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def pivotIndex(self, nums):
        list1=[0]*len(nums)
        list1[0]=nums[0]
        for r in range(1,len(nums)):
            list1[r]=nums[r]+list1[r-1]
        for i in range(len(nums)):
            l=0
            r=0
            if i>0:
                l=list1[i-1]
            r=list1[len(nums)-1]-list1[i]
            if l==r:
                return i
        return -1
        
        
```
