Arrays is a ordered list of elements, elements can be of any data type
 ex 
 l=[a,b,c,d,e]
 to access elements from an array, we use index
index - defintion
index is the address in the list which we use to access elements of an array

print(l[0]) # a

to access a range of values in a array:
list[upperbound : lowerbound]

ex print(l[0:3]) #[a,b,c]

list in python is also a iterator, so we can use all forloop techniques on it


arrays are very versatile in many problems and will be used in almost all of your leetcode journey and forward


other operations in arrays

array.sort() # sorts an array(nlogn)

sorted(array) # returns a sorted version of the array(nlogn)

array.index(target) # returns index of a requested value(n)

array.copy()

array.append(value) # appends value to the end of the array(o(1))

array.insert(index,value) # inserts value at required index (o(n))

array.remove(index,value) # removes values at required index (o(n))







