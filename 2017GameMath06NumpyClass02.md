``` python

import numpy as np

# vectors
u = np.array([1,2,3])
v = np.array([4,5,6])

print(u+v)

dot = np.dot(u,v)
uxv = np.cross(u,v)
print(dot)
print(uxv)
print(np.linalg.norm(u))

# matrix
M = np.array(
    [[1,2,3],
     [3,2,1],
     [1,1,0]])

v = np.array([1,2,3])

# matrix x vector
Mv = M.dot(v)
print(Mv)

# matrix determinant
det = np.linalg.det(M)
print("det = ", det)

Minv = np.linalg.inv(M)
print("Minv = ", Minv)

I = Minv.dot(M)
print(I)
```