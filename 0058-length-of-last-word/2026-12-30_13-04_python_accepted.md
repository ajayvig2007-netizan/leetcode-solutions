# 58. Length of Last Word
  
<br>**Problem:** https://leetcode.com/problems/length-of-last-word/<br>

**Difficulty:** Easy<br>
**Topics:** String<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-30 13:04 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 12.3 MB (beats 52.55669999999999%)


<!-- leetgit:submissionId=2227969907 codeHash=22fd4993ee4acf2b9f236aad6e63acb2f28a74414f425cc896f3423e8544a3eb notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def lengthOfLastWord(self, s):
        list1=s.split()
        return len(list1[-1])

        
```
