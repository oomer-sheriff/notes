bucket sort is a algorithm thats used to sort a list in o(n) time if and only if the input range is within the length of the list


sample for bucket sort for frequency sorting


`bucket=[[] for i in range(len(arr))]
freq=Counter(arr)
for key,val in freq.items():
	bucket[val].append(key)
res=[]
for i in bucket:
	while i:
	    res.append(i.pop())
return res






`
