# 7. Reverse Integer
  
<br>**Problem:** https://leetcode.com/problems/reverse-integer/<br>

**Difficulty:** Medium<br>
**Topics:** Math<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-01 11:24 local time

**Runtime:** 19 ms (beats 73.68029999999999%)
**Memory:** 12.3 MB (beats 17.5414%)


<!-- leetgit:submissionId=2229243421 codeHash=a5b5872afde12478bbb7b5e51e6f20dc3be8ade8abefa79d413622c2318000bc notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def reverse(self, x):
        if x<0:
            x*=-1
            x=str(x)
            b=x[::-1]
            x=int(b)
            return -x if -x>-2**31 else 0
        else:
            x=str(x)
            b=x[::-1]
            x=int(b)
            return x if x<(2**31)-1 else 0

        
```
