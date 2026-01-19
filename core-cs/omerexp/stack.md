Stack is a FIFO type of data structure that works like a bucket

stack supports these 3 operations mainly:

stack[-1] # looks at the top of the stack without popping (useful in monotonic stack problems)

stack.pop() # removes the top of the stack

stack.append(value) # append new value to the top of the stack

stack is used in many types of problems 

archetypes include:
- calculator style problems - evaluators
- max rectangle style problems 
- permutations
- non recursive dfs / iterative dfs


stack in python doesnt use any fancy libraries, array itself works like a stack in python supporting optimal time complexity for these operations