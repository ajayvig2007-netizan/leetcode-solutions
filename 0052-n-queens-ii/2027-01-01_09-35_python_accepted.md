# 52. N-Queens II
  
<br>**Problem:** https://leetcode.com/problems/n-queens-ii/<br>

**Difficulty:** Hard<br>
**Topics:** Backtracking, Algorithm X<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-01 09:35 local time

**Runtime:** 10 ms (beats 55.533899999999996%)
**Memory:** 12.2 MB (beats 51.2621%)


<!-- leetgit:submissionId=2229195159 codeHash=f8d89d463084999b9d38bf707fac224f501fca23880d198e7412ee08ce75999b notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def totalNQueens(self, n):
        col = set()
        posdiag = set()
        negdiag = set()
        count = [0]

        def backtracking(r):
            if r == n:
                count[0] += 1
                return

            for c in range(n):
                if c in col or r+c in posdiag or r-c in negdiag:
                    continue

                col.add(c)
                posdiag.add(r+c)
                negdiag.add(r-c)

                backtracking(r+1)

                col.remove(c)
                posdiag.remove(r+c)
                negdiag.remove(r-c)

        backtracking(0)
        return count[0]
```
