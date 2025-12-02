# 📐 Métodos Numéricos para Ecuaciones Diferenciales Ordinarias

Este repositorio contiene implementaciones en Python de los principales métodos numéricos para resolver **Ecuaciones Diferenciales Ordinarias (EDOs)** con condiciones iniciales.

## 📋 Contenido

El notebook `metodos_numericos_EDO.ipynb` incluye:

### Métodos Implementados

| Método | Orden | Descripción |
|--------|-------|-------------|
| **Euler Simple** | $O(h)$ | Método básico de primer orden |
| **Euler Mejorado (Heun)** | $O(h^2)$ | Método predictor-corrector de segundo orden |
| **Runge-Kutta 4 (RK4)** | $O(h^4)$ | Método clásico de cuarto orden |
| **Adams-Bashforth-Moulton** | $O(h^4)$ | Método multipaso predictor-corrector |

### Casos de Estudio

| # | Ecuación | Condición Inicial | Método |
|---|----------|-------------------|--------|
| 1 | $y' = e^{-y}$ | $y(0) = 0$ | Euler Mejorado |
| 2 | $y' = x + y^2$ | $y(0) = 0$ | Euler Mejorado |
| 3 | $y' = (x - y)^2$ | $y(0) = 0.6$ | Euler Mejorado |
| 4 | $y' = xy + \sqrt{y}$ | $y(0) = 5$ | Euler Mejorado |
| 5 | $y' = (x + y - 1)^2$ | $y(0) = 2$ | Euler Mejorado |
| 6 | $y' = (x + y - 1)^2$ | $y(0) = 2$ | RK4 |
| 7 | $y' = x + y^2$ | $y(0) = 0$ | RK4 |
| 8 | $y' = xy + \sqrt{y}$ | $y(0) = 1$ | Adams-Bashforth-Moulton |
| 9 | $y' = y + \cos(x)$ | $y(0) = 6$ | Adams-Bashforth-Moulton |
| 10 | $y' = 2x - 3y + 1$ | $y(1) = 4$ | Euler Simple |

## 🚀 Uso

### Requisitos

```bash
pip install numpy pandas
```

### Ejemplo de Uso

```python
import numpy as np

# Definir la EDO: dy/dx = f(x, y)
def f(x, y):
    return x + y**2

# Resolver con Euler Mejorado
tabla, y_final = euler_mejorado(f, x0=0, y0=0, x_final=0.5, h=0.1)
print(f"y(0.5) ≈ {y_final:.4f}")
```

## 📚 Fórmulas

### Euler Simple
$$y_{n+1} = y_n + h \cdot f(x_n, y_n)$$

### Euler Mejorado (Heun)
$$y^*_{n+1} = y_n + h \cdot f(x_n, y_n)$$
$$y_{n+1} = y_n + \frac{h}{2}[f(x_n, y_n) + f(x_{n+1}, y^*_{n+1})]$$

### Runge-Kutta 4 (RK4)
$$k_1 = h \cdot f(x_n, y_n)$$
$$k_2 = h \cdot f(x_n + \frac{h}{2}, y_n + \frac{k_1}{2})$$
$$k_3 = h \cdot f(x_n + \frac{h}{2}, y_n + \frac{k_2}{2})$$
$$k_4 = h \cdot f(x_n + h, y_n + k_3)$$
$$y_{n+1} = y_n + \frac{1}{6}(k_1 + 2k_2 + 2k_3 + k_4)$$

### Adams-Bashforth-Moulton
**Predictor:**
$$y^*_{n+1} = y_n + \frac{h}{24}(55f_n - 59f_{n-1} + 37f_{n-2} - 9f_{n-3})$$

**Corrector:**
$$y_{n+1} = y_n + \frac{h}{24}(9f^*_{n+1} + 19f_n - 5f_{n-1} + f_{n-2})$$

## 📊 Estructura del Proyecto

```
Métodos Numéricos/
├── README.md
└── metodos_numericos_EDO.ipynb
```

## 🎓 Contexto Académico

Este proyecto fue desarrollado para el curso de **Modelación de Sistemas con Ecuaciones Diferenciales** del programa de Ciencia de Datos en el Tecnológico de Monterrey.

## 📝 Licencia

Este proyecto es de uso académico y educativo.

---

⭐ Si este repositorio te fue útil, ¡no olvides darle una estrella!
