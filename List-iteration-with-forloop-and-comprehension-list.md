```
x = [1,2,3]
print "printing list:",x

#iteration
for i in x:
    print "index:",i
#comprehension list

print ([i for i in x])

fruits = ['apples', 'oranges', 'pears', 'apricots']
print "fruits with out caps:",fruits
FcapW = [w.title() for w in fruits]
print "list with Fruits:",FcapW
print ([w.capitalize()for w in fruits])

#iteration with index through range fucntion

for i in range(0,len(fruits)):
    print "%s at index fruite is %s"%(i,fruits[i])


```