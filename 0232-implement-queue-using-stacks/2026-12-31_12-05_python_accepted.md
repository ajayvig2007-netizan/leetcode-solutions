# 232. Implement Queue using Stacks
  
<br>**Problem:** https://leetcode.com/problems/implement-queue-using-stacks/<br>

**Difficulty:** Easy<br>
**Topics:** Stack, Design, Queue<br>
**Language:** python<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-31 12:05 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 12.4 MB (beats 25.38870000000001%)


<!-- leetgit:submissionId=2228664442 codeHash=6d054d8ef8364bc5745a66e1e0a7b1f9734ddd675129850d4c386871d99e7192 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python
class MyQueue(object):

    def __init__(self):
        self.s1=[]
        self.s2=[]
        

    def push(self, x):
        self.s1.append(x)
      

        
        

    def pop(self):
        if not self.s2:
            while self.s1:
                self.s2.append(self.s1.pop())
        return self.s2.pop()
        

    def peek(self):
        if not self.s2:
            while self.s1:
                self.s2.append(self.s1.pop())

        return self.s2[-1]
        

    def empty(self):
        return not self.s1 and not self.s2
        


# Your MyQueue object will be instantiated and called as such:
# obj = MyQueue()
# obj.push(x)
# param_2 = obj.pop()
# param_3 = obj.peek()
# param_4 = obj.empty()
```
