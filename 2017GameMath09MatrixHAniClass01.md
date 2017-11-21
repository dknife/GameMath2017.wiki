``` python
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
import numpy as np
import math


plt.rcParams['toolbar'] = 'None'
fig = plt.figure(figsize=(6, 6), facecolor='white')

def drawPoint(p, color) :
    plt.scatter(p[0], p[1], c=color)

def drawPoints(pList, color) :
    for i in range(len(pList)) :
        plt.scatter(pList[i,0], pList[i,1], c=color)


drawPoint([0,0], 'r')

# homogeneous coordinate (x,y,w)
points = np.array([[0,0.5,1], [0.125,0.375,1], [0.25, 0.25,1],
                   [0.375, 0.125,1], [0.5,0.0,1],
                   [0.625,0.125,1], [0.75,0.25,1], [0.875, 0.375,1], [1.0,0.5,1],
                   [0.125, 0.625,1], [0.25,0.75,1], [0.375, 0.875,1], [0.5, 1.0,1],
                  [0.625, 0.875,1], [0.75,0.75,1], [0.875,0.625,1]])
drawPoints(points, 'b')
plt.plot([0, 1], [0, 0], color='r', linestyle='-', linewidth=2)
plt.plot([0, 0], [0, 1], color='g', linestyle='-', linewidth=2)


angle1 = math.radians(20)
dx, dy = 1, 1
angle2 = math.radians(10)
#R = np.array([
#    [ 0, -1, dx],
#    [ 1,  0, dy],
#    [ 0,  0, 1]])

# rotation
rotate1 = np.array([
    [ math.cos(angle1), -math.sin(angle1), 0],
    [ math.sin(angle1),  math.cos(angle1), 0],
    [ 0,  0, 1]])

rotate2 = np.array([
    [ math.cos(angle2), -math.sin(angle2), 0],
    [ math.sin(angle2),  math.cos(angle2), 0],
    [ 0,  0, 1]])


translate = np.array([
    [ 1,  0, dx],
    [ 0,  1, dy],
    [ 0,  0, 1]])

R = rotate2.dot(translate.dot(rotate1))

for i in range(len(points)) :
    P = R.dot(points[i])
    drawPoint(P, 'g')

print("detR =", np.linalg.det(R))
u = R.dot([1,0,1])
v = R.dot([0,1,1])
plt1 = plt.plot([R[0][2], u[0]], [R[1][2], u[1]], color='r', linestyle='-.', linewidth=2)
plt2 = plt.plot([R[0][2], v[0]], [R[1][2], v[1]], color='g', linestyle='-.', linewidth=2)

line,  = plt.plot([0,1,0,0], [0,0,0,1], color='k', linestyle='-', linewidth=2)
scat  = plt.scatter(points[:,0], points[:,1],  c='red')
t = 0

def update(frame) :
    global R, t, line, scat, points, dx, dy

    t += 0.01
    if t > 1.0 :
        t -= 1.0

    u = [R[0][0]*t + 1.0*(1.0-t), R[1][0]*t]
    v = [R[0][1]*t, R[1][1]*t + 1.0*(1.0-t)]
    a = R[0][2]*t
    b = R[1][2]*t
    M = np.array([
        [u[0], v[0], a],
        [u[1], v[1], b],
        [   0,    0, 1]
    ])

    P = np.ones((len(points), 2))
    for i in range(len(points)) :
        pTemp = M.dot(points[i])
        P[i] = pTemp[0:2]
    scat.set_offsets(P)

    line.set_xdata([a, a+u[0], a, a+v[0]])
    line.set_ydata([b, b+u[1], b, b+v[1]])
    return line, scat

animation  = FuncAnimation(fig, update, interval = 10, frames=500, blit=True)
plt.grid(True)
plt.show()
```