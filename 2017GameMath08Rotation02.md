``` python
import matplotlib.pyplot as plt
import numpy as np
import math

def drawPoint(p, color) :
    plt.scatter(p[0], p[1], c=color)

drawPoint([5,5],'r')
drawPoint([-5,-5],'r')
drawPoint([0,0], 'r')


# rotation matrix R
def Rotation(angle) :
    c = math.cos(math.radians(angle))
    s = math.sin(math.radians(angle))
    R = np.array([
            [c, -s],
            [s,  c]])
    return R


p1 = np.array([2,0])
drawPoint(p1, 'b')

for i in range(10,360, 10) :
    R = Rotation(i)
    P1 = R.dot(p1)
    drawPoint(P1, 'g')


plt.grid(True)
plt.show()
```