range queries are queries that act upon a range of values, for example sum() is used to find the sum of a list of values

generally to perform range queries without any optimization, we utilize oprtations like sum(), max(), min() etc

for example:
	sum(l[1:10])

but this is very slow, its o(n) in time complexity

if we perform this operation repeatedly, its very inefficient might hit o(n2)

we can use various techniques to greatly optimize range queries

they are :
- prefix suffix techniques
- segment trees
- binary indexed trees or fenwick trees

