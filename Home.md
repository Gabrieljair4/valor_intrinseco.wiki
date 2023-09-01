Welcome to the valor_intrinseco wiki!
#calcular o valor indrincico de uma ação em python 
import math
from math import sqrt

print("informe o lucro por açao: ")
lpa = float(input())

print("agora ,informe o valor patrimonial: ")
vpa = float(input())

v = sqrt(22.5*lpa*vpa)

print("valor intrincico: ",v)