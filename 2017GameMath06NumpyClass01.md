``` python

import numpy as np

# vectors
u = np.array([1,2,3])
v = np.array([1,1,1])
print(u+v)

# matrix
M = np.array(
    [[1,1,2],
     [2,1,3],
     [3,4,5]])

Mu = M.dot(u)
print(M)
print(u)
print(Mu)

dot = np.dot(u,v)
print("dot = ", dot)
uxv = np.cross(u,v)
print("cross = ", uxv)


detM = np.linalg.det(M)
print("determinant =", detM)

Minv = np.linalg.inv(M)
print(Minv)

I = M.dot(Minv)
print(I)
```

```
[2 3 4]

[[1 1 2]
 [2 1 3]
 [3 4 5]]

[1 2 3]

[ 9 13 26]

dot =  6
cross =  [-1  2 -1]
determinant = 2.0

[[-3.5  1.5  0.5]
 [-0.5 -0.5  0.5]
 [ 2.5 -0.5 -0.5]]

[[  1.00000000e+00   1.11022302e-16   0.00000000e+00]
 [ -1.77635684e-15   1.00000000e+00   0.00000000e+00]
 [  0.00000000e+00   0.00000000e+00   1.00000000e+00]]
```