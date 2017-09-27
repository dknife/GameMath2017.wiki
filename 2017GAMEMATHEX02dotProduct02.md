``` python

import math

# vector = array

a = [1,2,3]
b = [2,1,1]

print(len(a), len(b))

# dot product
dot = a[0]*b[0] + a[1]*b[1] + a[2]*b[2]

print(dot)

# dot product function
def Dot(u, v) :
    res = 0
    for i in range(0, len(v)) :
        res += u[i]*v[i]
    return res



def Norm(u) :
    squareSum = 0
    for i in range(0, len(u)) :
        squareSum += u[i]*u[i]
    return math.sqrt(squareSum)


u = []
u.append(1)
u.append(100)
print(u)

def Vector(p1, p2) :
    v = []
    for i in range(0, len(p1)) :
        v.append(p2[i]-p1[i])
    return v


print(Vector([1,1,1], [2,2,2]))

A = [2,3]
B = [1,2]
C = [2,2]

# B에서의 각도 ?
u = Vector(B, A)
v = Vector(B, C)
cosTheta = Dot(u,v)/(Norm(u)*Norm(v))
theta = math.acos(cosTheta)
print(180*theta/3.141592, "degree")

```

### 실행결과

```
3 3
7
[1, 100]
[1, 1, 1]
45.00000936198612 degree
```