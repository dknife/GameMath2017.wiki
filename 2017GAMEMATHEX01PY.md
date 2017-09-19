``` python

# ex 01 : print
print("hello world")

# ex 02 : variable
a = 5.2
b = 1
c = a+b
print(c)


# ex03 : function
def add(a, b):
    c = a+b
    return c

print(add(a,b))
print(add(1,1))
print(add(2,1))
print(add(3,2))

# ex04 : if-else
scoreA = 95
scoreB = 95
if scoreA > scoreB :
    print("A wins")
elif scoreA < scoreB :
    print("B wins")
else :
    print("draw")


# ex05 : for-statement
sum = 0;
for i in range(1, 1001, 3):
    print(i)
    sum += i;
print(sum)

# ex06 : array
a = [1,2,3,4,5,6,7]
print("array length = ", len(a))

# ex07 : print all elements in the array
for i in range(0, len(a)) :
    print("a[",i,"]=", a[i])


# ex08 : vector dot product
def vDot(u, w) :
    dotProduct = 0;
    if len(u) is len(w) :
        for i in range(0, len(u)) :
            dotProduct += u[i]*w[i]
    return dotProduct


a = [1,1,2]
b = [3,2,2]
c = vDot(a,b)
print(c)

```

#### 참고

``` python
import numpy as np

# ex 1 - print a message
print("hello world")

# ex 2 - variables
a = 1.0
b = 3
c = a+b
print(a+b)

# ex 3 - list
a = [1,2,3]
b = [2,3,4]
print(a[1])

for i in range(0,3) :
    print("a[", i, "] = ", a[i])


c = a + b
print(c)

# ex 4 - more list example
for i in range(0, len(c)) :
    print("c[", i, "] = ", c[i])

# ex 5 - element-wise add

def elementAdd(a1, a2) :
    sum = []
    if len(a1) is not len(a2) :
        print("size error")
        return sum
    else :
        for i in range(0, len(a1)) :
            sum.append(a1[i]+a2[i])
        return sum

a = [1,2,3]
b = [3,2,3]
c = elementAdd(a,b)

for i in range(0, len(c)) :
    print("c[", i, "] = ", c[i])

# ex 6 - two-dimensional array
x = [[1,2,3], [4,5,6]]
for i in range(0,2) :
    for j in range(0,3) :
        print(i, j)
        print(x[i][j])

# ex 7 - dot product
print("dot =", np.dot(x[0], x[1]))

```