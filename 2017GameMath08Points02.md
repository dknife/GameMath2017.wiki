``` python
import matplotlib.pyplot as plt
import numpy as np
import math

def drawPoint(p, color) :
    plt.scatter(p[0], p[1], c=color)

def drawPoints(pList, color) :
    for i in range(len(pList)) :
        plt.scatter(pList[i,0], pList[i,1], c=color)

drawPoint([5,5],'r')
drawPoint([-5,-5],'r')
drawPoint([0,0], 'r')

points = np.array([[0,1], [0.25,0.75], [0.5, 0.5],
                   [0.75, 0.25], [1.0,0],
                   [1.25,0.25], [1.5,0.5], [1.75, 0.75], [2.0,1.0],
                   [0.25, 1.25], [0.5,1.5], [0.75, 1.75], [1.0, 2.0],
                  [1.25, 1.75], [1.5,1.5], [1.75,1.25]])
drawPoints(points, 'b')

R = np.array( [
        [2, 3],
        [-3, 2]])

for i in range(len(points)) :
    P = R.dot(points[i])
    drawPoint(P, 'g')

print(np.linalg.det(R))

plt.grid(True)
plt.show()

```