# 1. Two Sum
  
<br>**Problem:** https://leetcode.com/problems/two-sum/<br>

**Difficulty:** Easy<br>
**Topics:** Array, Hash Table<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-25 15:12 local time

**Runtime:** 1 ms (beats 81.8283%)
**Memory:** 13 MB (beats 36.4237%)


<!-- leetgit:submissionId=2224473810 codeHash=0b8b54ed871e25b74895bd0753f38b692d1b58ad628e267710e7aae697921e1d notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def twoSum(self,nums,target):
        hashmap={}
        for r in range(len(nums)):
            find=target-nums[r]
            if find in hashmap:
                return (hashmap[find],r)
            hashmap[nums[r]]=r
            
       
```
