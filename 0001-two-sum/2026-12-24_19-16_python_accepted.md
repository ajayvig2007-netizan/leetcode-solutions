# 1. Two Sum
  
<br>**Problem:** https://leetcode.com/problems/two-sum/<br>

**Difficulty:** Easy<br>
**Topics:** Array, Hash Table<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-24 19:16 local time

**Runtime:** 1 ms (beats 81.7867%)
**Memory:** 12.8 MB (beats 88.13029999999999%)


<!-- leetgit:submissionId=2224013027 codeHash=1d52c847448ceb107fa8be0d7a0889e273ccbd32a1bf1eeddbdafb9e14c036be notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def twoSum(self, nums, target):
        hashmap={}
        r=0
        while r<len(nums):
            if target-nums[r] in hashmap:
                return(r,hashmap[target-nums[r]])
            hashmap[nums[r]]=r
            r+=1







            
        
        
        
```
