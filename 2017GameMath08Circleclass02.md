``` python
import matplotlib.pyplot as plt
import numpy as np
import math
p1 = np.array([1,0])
# R = cos -sin
#     sin  cos

def drawPoint(p, color) :
    plt.scatter(p[0], p[1], c=color)

def Rotation(degree) :
    angle = math.radians(degree)
    R = np.array([
        [math.cos(angle),-math.sin(angle)],
        [math.sin(angle), math.cos(angle)]])
    return R

drawPoint( [0, 0], 'r')
drawPoint( [5, 5], 'r')
drawPoint([-5,-5], 'r')

drawPoint(p1, 'b')

for i in range(10, 360, 10) :
    P = Rotation(i).dot(p1)
    drawPoint(P, 'g')

plt.grid(True)
plt.show()
```