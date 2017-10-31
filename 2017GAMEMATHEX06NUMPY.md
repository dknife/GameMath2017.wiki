``` python
import numpy as np
import math

A = np.array(
    [[1,2,3],
     [2,1,4],
     [1,1,1]])

x = np.array([1,2,3])


v = A.dot(x)

print(np.dot(x,v))
print(np.cross(x,v))
print(np.linalg.norm(x))

print(v)

Ainv = np.linalg.inv(A)
det = np.linalg.det(A)
a = np.linalg.eig(A)
print(det)
det = np.linalg.det(Ainv)
print(det)

print(Ainv)

reverse = Ainv.dot(v)

print(x)
print(reverse)
```