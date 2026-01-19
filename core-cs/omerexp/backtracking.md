backtracking is a algorithm where we try all possible combinations of valid moves until we hit a target or base condition, backtracking is mostly implemented through dfs style recursion

basic template of most backtracking problems include

recursive function implementation

base condition/boundary conditions / return conditions-:
- return True or val for target base condition or return False for boundary conditions or early pruning conditions

pruning :
 - used to cut short the recursive calls by early stoppage of paths that wont lead to solution, need ideas for pruning
 
state transitions:
- this is the heart of backtracking algorithms and it defines the state transitions that we can take from the current state, for the depth first search of states

back tracking is a brute force algorithm and its time complexity is usually in the range of o(n!), it essentially looks at all possible states

look at constraint satisfactory problems like n queens 1 and 2 and etc , permutations, combinations etc to see how backtracking beatifully solves very hard state transition problems.

general template for backtracking:

def dfs(state):
	if tbasecondition:
		return 1
	if state>boundary:
		return 0
	 res=dfs(state+transition)
	return res
return dfs(startstate)


