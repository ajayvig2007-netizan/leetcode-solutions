# 20. Valid Parentheses
  
<br>**Problem:** https://leetcode.com/problems/valid-parentheses/<br>

**Difficulty:** Easy<br>
**Topics:** String, Stack, Bracket Sequences<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-23 18:28 local time

**Runtime:** 4 ms (beats 34.4972%)
**Memory:** 12.2 MB (beats 60.6016%)


<!-- leetgit:submissionId=2223304165 codeHash=2008d9e3f3b184f1dbe71c4abb2c71dc08b5d4322f326c2f8f487836b9a9ad96 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def isValid(self, s):
        stack=[]
        dict1={')':'(',']':'[','}':'{'}

        for b in s:
            if b in ')}]' and not stack:
                return False
            elif b in '({[':
                stack.append(b)
            else:
                if dict1[b] != stack[-1]:
                    return False
                else:
                    stack.pop()

        if stack:
            return False
        return True
```
