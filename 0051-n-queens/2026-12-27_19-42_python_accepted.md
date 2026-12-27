# 51. N-Queens
  
<br>**Problem:** https://leetcode.com/problems/n-queens/<br>

**Difficulty:** Hard<br>
**Topics:** Array, Backtracking, Algorithm X<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-27 19:42 local time

**Runtime:** 12 ms (beats 64.44820000000001%)
**Memory:** 12.2 MB (beats 97.28229999999999%)


<!-- leetgit:submissionId=2225977798 codeHash=de05ed3141179201201549f2e1cf2467ebccc23c9be77dfaf347bb4d2beee91e notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def solveNQueens(self, n):
        col = set()
        posdiag = set()
        negdiag = set()
        res = []
        board = [['.'] * n for i in range(n)]

        def backtrack(r):
            if r == n:
                copy = ["".join(row) for row in board]
                res.append(copy)
                return

            for c in range(n):
                if c in col or r+c in posdiag or r-c in negdiag:
                    continue

                col.add(c)
                posdiag.add(r+c)
                negdiag.add(r-c)
                board[r][c] = 'Q'

                backtrack(r+1)

                col.remove(c)
                posdiag.remove(r+c)
                negdiag.remove(r-c)
                board[r][c] = '.'

        backtrack(0)
        return res
```
