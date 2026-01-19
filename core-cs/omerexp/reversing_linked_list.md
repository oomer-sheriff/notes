reversing a linked list includes the following strategy:

create a prev pointer to keep track of the previous curr
next pointer to point to curr next


pseudo code:

`prev=None,curr=head`
while curr:
	next=curr.next
	prev=curr
	curr=next

return prev