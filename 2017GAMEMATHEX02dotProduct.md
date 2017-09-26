``` python

import math



def Dot(u, v) :
    res = 0.0
    for i in range(len(u)) :
        res += u[i]*v[i]
    return res

def Vector(p1, p2) :
    v = []
    for i in range(len(p1)) :
        v.append(p2[i]-p1[i])
    return v

def Norm(v) :
    temp = 0
    for i in range(len(v)) :
        temp += v[i]*v[i]
    return math.sqrt(temp)

def Angle(p1, p2, p3) :
    u = Vector(p2, p1)
    v = Vector(p2, p3)
    dot = Dot(u,v)
    uNorm = Norm(u)
    vNorm = Norm(v)
    cosTheta = dot / (uNorm*vNorm)
    return math.acos(cosTheta)

# Theta 구하기
a = [3.0, 2.0, 0.0]
b = [0.0, 0.0, 0.0]
c = [4.0, 1.0, 0.0]
angle = Angle(a, b, c)

print(a, b, c, "angle=", angle*180/3.141592, "degree")

```