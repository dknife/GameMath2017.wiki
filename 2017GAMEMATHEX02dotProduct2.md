``` python

import math



def Dot(u, v) :
    res = 0.0
    for i in range(len(u)) :
        res += u[i]*v[i]
    return res

def Vector(p1, p2) :
    v = []
    for i in range(len(p1)) :
        v.append(p2[i]-p1[i])
    return v

def Norm(v) :
    temp = 0
    for i in range(len(v)) :
        temp += v[i]*v[i]
    return math.sqrt(temp)

def Angle(p1, p2, p3) :
    u = Vector(p2, p1)
    v = Vector(p2, p3)
    return math.acos(Dot(u,v) / (Norm(u)*Norm(v)))

def TriangleInfo(A, B, C) :
    thetaA = Angle(B,A,C)
    print("thetaA = ",thetaA)

    thetaB = Angle(A,B,C)
    print("thetaB = ", thetaB)

    thetaC = Angle(A,C,B)
    print("thetaC = ", thetaC)

    print("angle sum = ", thetaA+thetaB+thetaC)





# Theta 구하기
a = [0,1,0]
b = [-1,0,0]
c = [1,0,0]
TriangleInfo(a,b,c)



```