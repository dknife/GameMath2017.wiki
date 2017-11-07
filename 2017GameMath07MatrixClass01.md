### 역행렬

``` python

import numpy as np

A = np.array([
    [1,2,3],
    [2,3,1],
    [1,5,1]])

detA = np.linalg.det(A)
print(detA)

Ainv = np.linalg.inv(A) # compute A**-1
print(detA*Ainv)  # adjoint matrix of A

```


### 행렬식의 의미

``` python 

import numpy as np

A = np.array([
    [2,-3],
    [2,1]])

p1 = np.array([1,1])
p2 = np.array([5,2])
p3 = np.array([2,3])

def Area(a,b,c) :
    u = b - a
    v = c - a
    return 0.5*np.linalg.norm(np.cross(u,v))

# compute triangle (p1,p2,p3)
originalArea = Area(p1,p2,p3)
print("Area(p1,p2,p3) =", originalArea)

### Area 사용 금지

P1 = A.dot(p1)
P2 = A.dot(p2)
P3 = A.dot(p3)

detA = np.linalg.det(A)

print(P1, P2, P3)
print("Area(P1,P2,P3) =", originalArea*detA)

```