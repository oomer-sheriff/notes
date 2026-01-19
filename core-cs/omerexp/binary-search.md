Binary search is the most optimal search in sorted arrays, outside of bucket search/sort


time complexity o(logn)

general algorithm code psuedo

l=0
r=len(list)-1

while l<=r:
	mid =(l+r)//2
	if mid== target:
		return mid
	elif mid>target:
		r=mid-1
	else:
		l=mid+1
return Notfound

binary search is very important in insertion/search in logn optimal time complexity

used for :
- search in sorted array
- looking for minimal threshold in answer range(look koko banana leetcode, escape fire leetcode)
this is directly implemented through bisect_left/right in python

