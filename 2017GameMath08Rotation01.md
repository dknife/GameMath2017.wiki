``` python
import matplotlib.pyplot as plt
import numpy as np
import math

p1 = np.array([2,0])
# rotation matrix R
c = math.cos(math.radians(90))
s = math.sin(math.radians(90))
R = np.array([
            [c, -s],
            [s,  c]])
P1 = R.dot(p1)

def drawPoint(p, color) :
    plt.scatter(p[0], p[1], c=color)

drawPoint([5,5],'r')
drawPoint([-5,-5],'r')
drawPoint([0,0], 'r')

drawPoint(p1, 'b')
drawPoint(P1, 'g')

plt.grid(True)
plt.show()
```