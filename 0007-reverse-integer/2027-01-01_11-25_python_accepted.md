# 7. Reverse Integer
  
<br>**Problem:** https://leetcode.com/problems/reverse-integer/<br>

**Difficulty:** Medium<br>
**Topics:** Math<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-01 11:25 local time

**Runtime:** 21 ms (beats 48.85609999999999%)
**Memory:** 12.4 MB (beats 17.5414%)


<!-- leetgit:submissionId=2229243744 codeHash=6c586e2d54a3cfb7f9e2c846fadb574490973d18d164cdddfc111320161078ac notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def reverse(self, x):
        if x < 0:
            x = str(-x)
            b = int(x[::-1])
            b = -b
        else:
            x = str(x)
            b = int(x[::-1])

        if b < -2**31 or b > 2**31-1:
            return 0

        return b
```
