# 7. Reverse Integer
  
<br>**Problem:** https://leetcode.com/problems/reverse-integer/<br>

**Difficulty:** Medium<br>
**Topics:** Math<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-01 11:28 local time

**Runtime:** 19 ms (beats 73.68029999999999%)
**Memory:** 12.2 MB (beats 49.0353%)


<!-- leetgit:submissionId=2229245539 codeHash=478d2f3237e36cbd663d60f0aead74c21b4abf8096d45351087dbe1fc0f4540d notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def reverse(self, x):
        if x < 0:
            x = str(-x)
            b = x[::-1]

            if len(b) > 10 or (len(b) == 10 and b > "2147483648"):
                return 0

            return -int(b)

        else:
            x = str(x)
            b = x[::-1]

            if len(b) > 10 or (len(b) == 10 and b > "2147483647"):
                return 0

            return int(b)
```
