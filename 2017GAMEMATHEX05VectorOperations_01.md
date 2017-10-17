``` python


import math

# Vector data

v = [1,2,3]
u = [4,5,6]

print(v)

def add3d(u, v) :
    res = [0,0,0]
    for i in range(0,3) :
        res[i] = u[i]+v[i]
    return res

def subtract3d(u, v) :
    res = [0,0,0]
    for i in range(0,3) :
        res[i] = u[i] - v[i]
    return res

def vector3d(startPoint, endPoint) :
    return subtract3d(endPoint, startPoint)

def norm3d(v) :
    return math.sqrt(v[0]*v[0] + v[1]*v[1] + v[2]*v[2])

def dot3d(u,v) :
    return u[0]*v[0]+u[1]*v[1]+u[2]*v[2]

def cross3d(u,v) :
    res = [0,0,0]
    res[0] = u[1]*v[2] - u[2]*v[1]
    res[1] = u[2]*v[0] - u[0]*v[2]
    res[2] = u[0]*v[1] - u[1]*v[0]
    return res
```