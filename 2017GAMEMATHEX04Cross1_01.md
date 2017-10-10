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

def Cross(u, v) :
    if len(u) is not 3 or len(v) is not 3 :
        print("invalid dimension (only 3-d vectors are acceptable)")
        return [0,0,0]
    res = []
    # computation
    # u = u0, u1, u2
    # v = v0, v1, v2
    # uxv = u1v2-u2v1, u2v0-u0v2, u0v1-u1v0
    for i in range(0,3) :
        res.append(u[(i+1)%3] * v[(i+2)%3] -
                   u[(i+2)%3] * v[(i+1)%3])
    return res



P1 = [0,0,0]
P2 = [2,0,0]
P3 = [0,2,0]

def TriangleArea(p1, p2, p3) :
    u = Vector(p1,p2)
    v = Vector(p1,p3)
    uxv = Cross(u,v)
    return 0.5*Norm(uxv)


print("Area = ", TriangleArea(P1, P2, P3))

```