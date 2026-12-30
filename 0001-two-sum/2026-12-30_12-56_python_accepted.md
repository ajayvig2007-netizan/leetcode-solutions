# 1. Two Sum
  
<br>**Problem:** https://leetcode.com/problems/two-sum/<br>

**Difficulty:** Easy<br>
**Topics:** Array, Hash Table<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-30 12:56 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 12.9 MB (beats 56.33280000000002%)


<!-- leetgit:submissionId=2227964782 codeHash=7bec91cab9463237e97136fa9c9b2b3e41d84af93c4a45bb848f198abb6a731f notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def twoSum(self, nums, target):
        hashmap={}
        for r in range(len(nums)):
            find=target-nums[r]
            if find in hashmap:
                return(r,hashmap[find])
            hashmap[nums[r]]=r
            
        
```
