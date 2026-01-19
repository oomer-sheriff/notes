prefix sum is a algorithm thats used to answer range sum queries in o(1) time complexity


here is how it works


first we form a prefix sum list

prefix=[0]xlen(nums)+1
for i in range(len(nums)):
	prefix[i+1]=prefix[i]+nums[i]
then function to query it:

def rangesum(l,r):
	return prefix[r]-prefix[l]
