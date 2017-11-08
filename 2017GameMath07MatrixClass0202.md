``` python
import numpy as np

A = np.array([
            [1,-3],
            [3,2]])


p1 = np.array([1,1])
p2 = np.array([3,2])
p3 = np.array([2,4])

def Area(a, b, c) :
    u = b - a
    v = c - a
    uxv = np.cross(u, v)
    return 0.5*np.linalg.norm(uxv)

area = Area(p1, p2, p3)
print("Area of Original: ", area)


# compute the area of transformed triangle
detA = np.linalg.det(A)
AreaOfTransformed = detA * area
print(area, detA, AreaOfTransformed)
```