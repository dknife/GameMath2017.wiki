``` python
import matplotlib.pyplot as plt
import numpy as np
import math
p1 = np.array([1,0])
# R = cos -sin
#     sin  cos
angle = math.radians(270)
R = np.array([
        [math.cos(angle),-math.sin(angle)],
        [math.sin(angle), math.cos(angle)]])

P1 = R.dot(p1)

plt.scatter( 0, 0, c='r')
plt.scatter( 5, 5, c='r')
plt.scatter(-5,-5, c='r')

plt.scatter( p1[0], p1[1], c = 'b')
plt.scatter( P1[0], P1[1], c = 'g')

plt.grid(True)
plt.show()
```