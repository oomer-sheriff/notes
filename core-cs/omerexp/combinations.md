combinations of a list is the list of all possible subsequences of a list

formula for combinations is n!/(r!(n-r)!) where n is the no  of element in a list , r is the no of elements to be selected regardless of ordering

to get the actual list of all possible combinations:

implementation

def dfs(i,l):
	if i>=len(nums):
		if l:
			res.append(l)
		return 
	dfs(i+1,l)
	dfs(i+1,l+[nums [ i ] ])
return res