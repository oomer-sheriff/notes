monotonic stack is a specific type of stack that follows rules while appending values to it 

monotonic stacks preserves certain properties when appending

example:

we might need the stack to be only increasing , we might pop values from the stack to make sure this rule holds true

monotonic stack ex:

while stack and stack[-1]<value:
	stack.pop()
stack.append(value)

for further examples , look at youtube or solved problems

