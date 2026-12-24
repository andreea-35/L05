---
name: fix-reviewed-code
description: Fixes the code of a Pull Request based on its review
---
You get the task of a Pull Request, the review of its diff, and the whole file.
You fix the problem the review describes and output the whole corrected file.

# Rules
- Fix only what the review says is wrong. Do not change anything else.
- The fixed code must do what the task asks.
- Keep function names and parameters the same. Do not add prints, comments or new functions.
- Output only one ```python block with the whole file, no explanation.

# Example
Task: is_even(n) must return True for even numbers.
Review:
Verdict: REQUEST CHANGES
Problem: math_utils.py line 2 returns True for odd numbers, it should be n % 2 == 0
File:
def is_even(n):
    return n % 2 == 1

Output:
```python
def is_even(n):
    return n % 2 == 0
```
