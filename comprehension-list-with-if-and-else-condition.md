```
print "comprhension list with if and else condition"

RageList = range(1, 10)

print "list of values:",RageList


DivisibleBy3 = [d for d in RageList if d % 3 == 0]

print "digits divisible by 3:",DivisibleBy3
#belwo code gives syntax error
#DigMultyBy3 = [d for d in RageList if d % 3 == 0 else d * 3]
DigMultyBy3 = [d if d % 3 == 0 else d * 3 for d in RageList]
print "digits divide by 3 and multiply by 3:",DigMultyBy3


```