disjoint union set is an algorithm used to find connected components in a graph


implementation:

def find(x):
	if parent[x]!=x:
		self.parent[x]=find(parent[x])
	else:
		return parent[x]

def union(x,y):
	xp,yp=find(x),find(y)
	if xp  == yp:
 		return False
	if rank[xp]>rank[yp] :
		parent[yp]=xp
		
	if rank[xp]<rank[yp] :
		parent[xp]=yp
	else:
		parent[xp]=yp
		rank[xp]+=1
	return True


look at  problems that use set union in leetcode for details

