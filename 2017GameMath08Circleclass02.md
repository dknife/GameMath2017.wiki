``` python
import matplotlib.pyplot as plt
import numpy as np
import math
p1 = np.array([1,0])
# R = cos -sin
#     sin  cos

def Rotation(degree) :
    angle = math.radians(degree)
    R = np.array([
        [math.cos(angle),-math.sin(angle)],
        [math.sin(angle), math.cos(angle)]])
    return R

plt.scatter( 0, 0, c='r')
plt.scatter( 5, 5, c='r')
plt.scatter(-5,-5, c='r')

plt.scatter( p1[0], p1[1], c = 'b')

for i in range(10, 360, 10) :
    P = Rotation(i).dot(p1)
    plt.scatter(P[0], P[1], c='g')

plt.grid(True)
plt.show()
```