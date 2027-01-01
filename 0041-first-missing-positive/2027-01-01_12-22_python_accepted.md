# 41. First Missing Positive
  
<br>**Problem:** https://leetcode.com/problems/first-missing-positive/<br>

**Difficulty:** Hard<br>
**Topics:** Array, Hash Table<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-01 12:22 local time

**Runtime:** 101 ms (beats 29.14350000000006%)
**Memory:** 20.4 MB (beats 36.826500000000024%)


<!-- leetgit:submissionId=2229276704 codeHash=94968ecfb3e8afdf868c43b2769e1042494f323a334626921581b232e5a23296 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def firstMissingPositive(self, nums):
        n = len(nums)
        i = 0
        while i < n:
            if 1 <= nums[i] <= n and nums[i] != nums[nums[i]-1]:
                j = nums[i] - 1
                nums[i], nums[j] = nums[j], nums[i]
            else:
                i += 1
        for i in range(n):
            if nums[i] != i + 1:
                return i + 1
        return n + 1
        
```
