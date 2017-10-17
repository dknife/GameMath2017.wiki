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

def normalize3d(v) :
    mag = norm3d(v)
    v[0] /= mag
    v[1] /= mag
    v[2] /= mag

p1 = [0,0,0]
p2 = [1,0,0]
p3 = [2,0,5]

p4 = [1,3,2]

# triangle (p1,p2,p3)와 점 p4 사이의 거리는?
# normal vector
v = vector3d(p2, p1)
u = vector3d(p2, p3)
N = cross3d(u,v)
normalize3d(N)
print(N)

vectorFromPlaneToP4 = vector3d(p1, p4)
distance = dot3d(vectorFromPlaneToP4, N)
print(distance)


```