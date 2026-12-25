# 1. Two Sum
  
<br>**Problem:** https://leetcode.com/problems/two-sum/<br>

**Difficulty:** Easy<br>
**Topics:** Array, Hash Table<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-24 19:17 local time

**Runtime:** 1 ms (beats 81.7867%)
**Memory:** 12.8 MB (beats 88.13029999999999%)


<!-- leetgit:submissionId=2224013697 codeHash=1d8530de8e17e113ef213428534cef1fcb3b326e9c383e0a3c3e2d55972679f8 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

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
