``` python

import numpy as np

A = np.array([
    [1,2,3],
    [2,3,1],
    [1,5,1]])

detA = np.linalg.det(A)
print(detA)

Ainv = np.linalg.inv(A)
print(detA*Ainv)

```