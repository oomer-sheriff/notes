permutation of a list is all the different ordering of its elements , 

formula for no of permutations of a list is : n!/(k1!xk2!...) where n is the no of elements in a list and k1 is the frequency of a element in a list

if we need the list of permutations itself, we use backtracking

permutations  implementation in python:
res=[]
status=[True] x len(nums)
def dfs():
	if len(lis)== len(nums):
		res.append(lis[:])
	for i in range(len(nums)):
		if status[i] :
			status[i] = False
			dfs()
			status[i] = True
return res

