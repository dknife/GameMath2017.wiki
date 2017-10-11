``` python


def Cross(u,v) :
    res = [0,0,0]
    # u = u0, u1, u2
    # v = v0, v1, v2
    #uxv= u1*v2-u2*v1, u2*v0-u0*v2, u0*v1-u1*v0
    res[0] = u[1]*v[2]-u[2]*v[1]
    res[1] = u[2]*v[0]-u[0]*v[2]
    res[2] = u[0]*v[1]-u[1]*v[0]
    return res

u = [1,0,0]
v = [0,1,0]

c = Cross(u,v)

print(c)


```