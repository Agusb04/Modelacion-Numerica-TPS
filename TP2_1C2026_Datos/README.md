# TP2 — Distribución lateral de la velocidad en un río

Resolución numérica del método de distribución lateral (LDM) para obtener el perfil de velocidad
longitudinal `U(y)` en una sección transversal trapezoidal de cauce. El problema es una EDO no
lineal de segundo orden con condiciones de borde de derivada nula en ambas márgenes.

## Modelo

```
g·h·Ix − (f/8)·U² + h·d/dy(εy·dU/dy) = 0
dU/dy|y=0 = dU/dy|y=B = 0
```

| Parámetro | Valor |
|-----------|-------|
| Base `b` | 50 m |
| Talud | 1V:10H |
| Profundidad central `H_c` | 3 m |
| Ancho total `B = b + 2·10·H_c` | 110 m |
| Gravedad `g` | 9,8 m/s² |
| Fricción `f` | 0,02 |
| Viscosidad de torbellino `εy` | 0,1 m²/s |
| Pendiente longitudinal `Ix` | 0,0002 |

`h(y)` se calcula geométricamente según el tramo: talud izquierdo, fondo y talud derecho.

> El enunciado escribe `Ix = 0,0002 cm/km`; el código usa el valor numérico `0,0002` sin conversión
> de unidades, igual que el informe.

## Método numérico

1. **Discretización:** diferencias finitas centradas de segundo orden para la segunda derivada de
   `U`. Como `h` y `εy` son uniformes, la ecuación se reduce a aproximar solo `d²U/dy²`.
2. **Condiciones de borde:** Neumann (`dU/dy = 0`) con nodos fantasma, manteniendo el orden 2.
3. **Sistema no lineal:** `F(U) = 0` resuelto por Newton-Raphson.
4. **Álgebra lineal:** jacobiana tridiagonal armada con `scipy.sparse.diags` y resuelta con
   `spsolve`, en cada iteración.
5. **Semilla:** `U₀ = sqrt(8·g·h·Ix / f)`, que es la solución local sin difusión lateral.

El notebook marca los nodos secos (`h ≤ 1e-12`) y los saca del sistema, así que la malla cubre todo
`[0, B]` sin casos especiales.

## Recorrido del notebook

| Sección | Celda | Contenido |
|---------|-------|-----------|
| A | 1 | Planteo, armado de `F(U)` y `J(U)`, Newton-Raphson, gráfico de `h(y)` y `U(y)` |
| B | 3 | Estudio de convergencia: barrido de `N`, error relativo en `U_max`, gráfico log-log |
| C | 5 | Sensibilidad: barrido de `f` y `εy`, índice `S(p)`, perfiles comparados |

## Resultados

**Convergencia del esquema no lineal:** 5 iteraciones para `‖δU‖ < 1e-6` con `N = 1101`.

| Iteración | ‖δU‖ |
|-----------|------|
| 1 | 1,591e+00 |
| 2 | 3,001e-01 |
| 3 | 1,523e-02 |
| 4 | 3,411e-05 |
| 5 | 1,627e-10 |

**Convergencia espacial:** el error relativo en `U_max` cae con orden ≈ 2, consistente con el
esquema centrado. Se adopta **Δy = 0,1 m (N = 1101)**: alcanza precisión mejor al 1 por mil en la
velocidad y resuelve bien los gradientes de los taludes.

| N | Δy [m] | U_max [m/s] | Error rel. [‰] |
|---|--------|-------------|----------------|
| 6 | 22,0 | 1,518937 | 7,382 |
| 23 | 5,0 | 1,530206 | 0,017 |
| 111 | 1,0 | 1,530254 | 0,014 |
| 1101 | 0,1 | 1,530239 | 0,0039 |
| 5501 | 0,020 | 1,530233 | 0,0000 |

**Velocidad:** `U_max ≈ 1,5302 m/s` en la zona central, con caída marcada hacia los taludes.

**Sensibilidad** con índice adimensional `S(p) = (∂U_max/∂p)·(p/U_max)` calculado por diferencias
centrales:

- `S(f) ≈ −0,5`: coherente con `U_max ∝ f^(−1/2)`. El perfil es fuertemente sensible a la fricción;
  variando `f` entre 0,005 y 0,08, `U_max` va de 3,04 a 0,77 m/s.
- `S(εy)` es pequeño y secundario, aunque crece con `εy`: la difusión lateral suaviza la transición
  en los taludes pero influye poco en el máximo.

Conclusión: estimar bien `f` importa mucho más que afinar `εy`.

## Cómo reproducir

```bash
cd TP2_1C2026_Datos
jupyter lab 2026C1_TP2_G09_V01.ipynb
```

Dependencias: `numpy`, `matplotlib`, `scipy`. El notebook es autocontenido (no lee archivos de
datos) y cada celda define sus propias constantes, así que se puede ejecutar de forma
independiente.

Costo de ejecución: la celda C resuelve el sistema 60 veces con `N = 1101`; tarda del orden de
decenas de segundos.

## Informe

`Informe/2026C1_TP2_G09_V01_aprobado.pdf` — aprobado con nota 9 (18/06/2026).
Incluye el desarrollo algebraico completo y el link al Colab en el anexo.
