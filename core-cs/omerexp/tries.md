tries are a memory effiecient data structure that is used to check whether a given word is valid or not, and also used for autocomplete,


class treenode:

	def __init__(self):

		self.childs={}

		self.ends=False

class Trie:

  

	def __init__(self):

		self.trie=treenode()

		#print(self.trie[""])

  

	def insert(self, word: str) -> None:

		ranger=self.trie

		for i in range(len(word)):

			if word[i] not in ranger.childs:

				ranger.childs[word[i]]=treenode()

			if i==len(word)-1:

				ranger=ranger.childs[word[i]]

				ranger.ends=True

				break

		ranger=ranger.childs[word[i]]

		#print(self.trie)

		return None

  
  

	def search(self, word: str) -> bool:

		ranger=self.trie

		for i in range(len(word)):

			if word[i] not in ranger.childs:

				return False

			if i==len(word)-1:

				ranger=ranger.childs[word[i]]

				if ranger.ends==True:

					#print(word[i])

					return True

				else:

					return False

  

			ranger=ranger.childs[word[i]]

  

	def startsWith(self, prefix: str) -> bool:

		ranger=self.trie

		for i in range(len(prefix)):

			#print(prefix[i])

			if prefix[i] not in ranger.childs:

				return False

			ranger=ranger.childs[prefix[i]]

		return True
this is how a trie is created and used , each operation is o(k) where k is the length of the given string

