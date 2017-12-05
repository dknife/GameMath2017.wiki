``` python
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
import numpy as np
import math


def makeQuaternion(s, v) :
    q = [v[i] for i in range(0,3)]
    q.append(s)
    return np.array(q)

def multQuaternion(q1, q2) :
    s1 = q1[3]
    s2 = q2[3]
    v1 = q1[0:3]
    v2 = q2[0:3]
    s = s1*s2 - np.dot(v1,v2)
    v = s1*v2 + s2*v1 + np.cross(v1,v2)
    return makeQuaternion(s,v)

c = math.cos(math.radians(270))
s = math.sin(math.radians(270))

p = makeQuaternion(0, [1,1,0])
q = makeQuaternion(c, s*[0,0,1])

pq = multQuaternion(q,p)
print(pq)

```