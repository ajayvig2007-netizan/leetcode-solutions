# 7. Reverse Integer
  
<br>**Problem:** https://leetcode.com/problems/reverse-integer/<br>

**Difficulty:** Medium<br>
**Topics:** Math<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-01 11:27 local time

**Runtime:** 20 ms (beats 61.95609999999999%)
**Memory:** 12.5 MB (beats 17.5414%)


<!-- leetgit:submissionId=2229245189 codeHash=cb6e2ebdc6c6c5772667eff1974852f2978929422c4f38a2e00f9d82777bfe56 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def reverse(self, x):
        if x < 0:
            x = str(-x)
            b = int(x[::-1]) if -int(x[::-1]) >= -2**31 else 0
            b = -b
        else:
            x = str(x)
            b = int(x[::-1]) if int(x[::-1]) <= 2**31-1 else 0
        return b
```
