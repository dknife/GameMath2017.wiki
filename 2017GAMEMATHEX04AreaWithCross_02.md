``` python
import math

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

def Cross(u,v) :
    res = [0,0,0]
    # u = u0, u1, u2
    # v = v0, v1, v2
    #uxv= u1*v2-u2*v1, u2*v0-u0*v2, u0*v1-u1*v0
    res[0] = u[1]*v[2]-u[2]*v[1]
    res[1] = u[2]*v[0]-u[0]*v[2]
    res[2] = u[0]*v[1]-u[1]*v[0]
    return res


def TriangleArea(p1, p2, p3) :
    u   = Vector(p1,p2)
    v   = Vector(p1,p3)
    uxv = Cross(u,v)
    area= 0.5*Norm(uxv)
    return area



p1 = [0,1,0]
p2 = [1,0,5]
p3 = [0,1,-5]

print("area=", TriangleArea(p1,p2,p3))

```