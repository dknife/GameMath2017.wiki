``` python

import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation
import numpy as np
import math

plt.rcParams['toolbar'] = 'None'
fig = plt.figure(figsize=(6, 6), facecolor='white')



def drawComplex(z, color) :
    plt.scatter(z.real, z.imag, c=color)

def drawComplexNumbers(zList, color) :
    for i in range(len(zList)) :
        plt.scatter(zList[i].real, zList[i].imag, c=color)

def drawLineToComplex(z, color) :
    plt.plot([0, z.real], [0, z.imag], color=color, linestyle='-', linewidth=2)

def drawText(z) :
    plt.text(z.real, z.imag, str(z.real) + "+" + str(z.imag)+"$i$")

def drawTextAt(z, string) :
    plt.text(z.real, z.imag, string)


drawLineToComplex(3, 'y')
drawTextAt(3, "REAL")
drawLineToComplex(3j, 'y')
drawTextAt(3j, "IMAGINARY")
drawComplex(0, 'r')


# complex numbers : a+bi
numbers = np.array([0+0.5j, 0.125+0.375j, 0.25+0.25j,
                   0.375+0.125j, 0.5+0.0j,
                   0.625+0.125j, 0.75+.25j, 0.875+0.375j, 1.0+0.5j,
                   0.125+0.625j, 0.25+.75j, 0.375+0.875j, 0.5+1.0j,
                  0.625+0.875j, 0.75+.75j, 0.875+0.625j, 0.5+0.75j, 0.5+0.8j, 0.5+0.85j, 0.5+0.9j, 0.5+0.95j])
drawComplexNumbers(numbers, 'b')
drawLineToComplex(1, 'b')
drawText(1)

XformComplexNumber = 1+1j
Numbers = [ XformComplexNumber * z for z in numbers]

drawComplexNumbers(Numbers, 'r')
drawLineToComplex(XformComplexNumber, 'r')
drawText(XformComplexNumber)

reals = [z.real for z in numbers]
images = [z.imag for z in numbers]
line, = plt.plot([0, 1],[0, 0], color='green', linestyle='-', linewidth=2)
scat = plt.scatter(reals, images, c='green')

t = 0
def update(frame) :
    global t, numbers
    #interpolation from 1+0j to XformComplexNumber
    t += 0.01
    if t>1.0 :
        t -= 1.0
    Ztemp = XformComplexNumber * t + (1-t)
    numbersTemp = [ Ztemp*z for z in numbers]
    P = [[e.real, e.imag] for e in numbersTemp]
    scat.set_offsets(P)
    line.set_xdata([0,Ztemp.real])
    line.set_ydata([0,Ztemp.imag])
    return line, scat

animation  = FuncAnimation(fig, update, interval = 10, frames=500, blit=True)

plt.title("Complex numbers can rotate and scale your coordinates")
plt.grid(True)
plt.show()

```