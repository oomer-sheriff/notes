copying a  linked list includes a  two pass algorithm where yu first map the original list to a new made list using  a hashmap

and then in the second pass you use the hashmap connections to the curr to make the copy / new list

here is the implementation with random pointer

class Solution:

	def copyRandomList(self, head: 'Optional[Node]') -> 'Optional[Node]':

		hashm ={None:None}

		curr=head

		while curr:

			new=Node(curr.val)

			hashm[curr]=new

			curr=curr.next

		curr=head

		while curr:

			new = hashm[curr]

			new.random=hashm[curr.random]

			new.next=hashm[curr.next]

			curr=curr.next

		return hashm[head]