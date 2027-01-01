# 7. Reverse Integer
  
<br>**Problem:** https://leetcode.com/problems/reverse-integer/<br>

**Difficulty:** Medium<br>
**Topics:** Math<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-01 11:27 local time

**Runtime:** 13 ms (beats 99.8056%)
**Memory:** 12.5 MB (beats 17.5414%)


<!-- leetgit:submissionId=2229244888 codeHash=9916ae0ef4b687d0515cf574616538cf6ec02234f51e1f9a2b72eace9368c885 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def reverse(self, x):
        if x < 0:
            x = str(-x)
            b = int(x[::-1]) if -int(x[::-1]) > -2**31 else 0
            b = -b
        else:
            x = str(x)
            b = int(x[::-1]) if int(x[::-1]) < 2**31-1 else 0
        return b
```
