``` python


import math

# dot product function
def Dot(u, v) :
    res = 0
    for i in range(0, len(v)) :
        res += u[i]*v[i]
    return res

# vector norm
def Norm(u) :
    squareSum = 0
    for i in range(0, len(u)) :
        squareSum += u[i]*u[i]
    return math.sqrt(squareSum)


# vector from p1 to p2
def Vector(p1, p2) :
    v = []
    for i in range(0, len(p1)) :
        v.append(p2[i]-p1[i])
    return v

def Scale(s, array) :
    v = []
    for i in range(0, len(array)) :
        v.append(s * array[i])
    return v

def Add(u, v) :
    res = []
    for i in range(0, len(u)) :
        res.append(u[i]+v[i])
    return res


A = [0,2,0]
B = [-2,0,0]
C = [2,0,0]

u = Vector(B,C)
v = Vector(B,A)
ShadowLength = Dot(u,v)/Norm(u)
dir = Scale( 1 / Norm(u), u)

Aprj = Add(B , Scale(ShadowLength, dir))
print(Aprj)

```

### 결과
```
[0.0, 0.0, 0.0]
```