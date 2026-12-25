# 51. N-Queens
  
<br>**Problem:** https://leetcode.com/problems/n-queens/<br>

**Difficulty:** Hard<br>
**Topics:** Array, Backtracking, Algorithm X<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-24 19:35 local time

**Runtime:** 51 ms (beats 15.105999999999979%)
**Memory:** 12.5 MB (beats 29.7779%)


<!-- leetgit:submissionId=2224024521 codeHash=3a36fec6b3b8a11256f210984dd818ca3cb44afdbbc1f3b8efb8160825cdd0bc notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class Solution(object):
    def solveNQueens(self, n):
        res = []
        board = [['.'] * n for i in range(n)]

        def safe(r, c):
            for i in range(r):
                if board[i][c] == 'Q':
                    return False

            i, j = r-1, c-1
            while i >= 0 and j >= 0:
                if board[i][j] == 'Q':
                    return False
                i -= 1
                j -= 1

            i, j = r-1, c+1
            while i >= 0 and j < n:
                if board[i][j] == 'Q':
                    return False
                i -= 1
                j += 1

            return True

        def backtrack(r):
            if r == n:
                res.append([''.join(row) for row in board])
                return

            for c in range(n):
                if safe(r, c):
                    board[r][c] = 'Q'
                    backtrack(r+1)
                    board[r][c] = '.'

        backtrack(0)
        return res
```
