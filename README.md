# tarea-6.1-ejercicio1
import numpy as np
import matplotlib.pyplot as plt

# Parámetros
R = 1000
C = 0.001
Vfuente = 5
t0, tf, n = 0, 5, 20
h = (tf - t0)/n

# Método de Euler
t = np.linspace(t0, tf, n+1)
V = np.zeros(n+1)
V[0] = 0

for i in range(n):
    V[i+1] = V[i] + h*((Vfuente - V[i])/(R*C))

# Solución analítica
V_exact = Vfuente*(1 - np.exp(-t/(R*C)))

# Gráfica
plt.plot(t, V, 'o-', label="Euler")
plt.plot(t, V_exact, '-', label="Analítica")
plt.xlabel("Tiempo (s)")
plt.ylabel("Voltaje (V)")
plt.title("Método de Euler - Carga de un capacitor")
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()
