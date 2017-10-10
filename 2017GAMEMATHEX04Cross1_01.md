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
    res.append(u[1] * v[2] - u[2] * v[1])
    res.append(u[2] * v[0] - u[0] * v[2])
    res.append(u[0] * v[1] - u[1] * v[0])
    return res

a = [1,0,0]
b = [0,1,0]

c = Cross(a,b)

P1 = [1,1,1]
P2 = [1,2,4]
P3 = [-3,4,2]

# Compute Area of the Triangle(P1, P2, P3)



```