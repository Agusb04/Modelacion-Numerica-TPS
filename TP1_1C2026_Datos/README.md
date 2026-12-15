# TP1 — Aproximación de funciones e integración

Modelado de la geometría de dos puentes del Arroyo Las Piedras a partir de puntos digitalizados
de imágenes satelitales, para estimar el área cubierta de residuos sólidos flotantes y la cantidad
de camiones necesarios para retirarlos.

El problema surge del proyecto PIDAE 2026 de detección automática de residuos en arroyos urbanos.
El aporte del TP es el modelado numérico: interpolar/ajustar los perfiles de los puentes e integrar
el área bajo esas curvas comparando dos métodos.

## Datos

| Archivo | Contenido |
|---------|-----------|
| `Data/Tabla1.csv` | 12 puntos digitalizados del Puente 1, en píxeles |
| `Data/Tabla2.csv` | 18 puntos digitalizados del Puente 2, en píxeles |
| `Data/Tabla1_normalizada.csv` | Los mismos 12 puntos en metros, P1 como origen |
| `Data/Tabla2_normalizada.csv` | Los mismos 18 puntos en metros, P1 como origen |
| `Data/Puente1_*.png`, `Data/Puente2_*.png` | Imágenes satelitales originales y rotadas |

Los CSV normalizados tienen dos columnas (`x, y`), sin encabezado, y conservan el orden de los
puntos: la fila `i` es el punto `P(i+1)`.

Los puentes tienen 20 m entre P1 y P2. Por lo tanto P1 es el origen de coordenadas y la distancia
P1–P2 en píxeles define el factor de escala a metros. También se invierte el eje y para pasar al
sistema cartesiano.

## Limpieza y normalización de los datos

Los CSV originales guardan coordenadas en píxeles, tal como las exporta WebPlotDigitizer. El punto
1.b las convierte a metros con el mismo procedimiento para ambos puentes:

1. **Traslado a P1.** P1 (fila 0) pasa a ser el origen: `x_shift = x − x_P1`, `y_shift = y − y_P1`.
2. **Escala.** La distancia P1–P2 en píxeles equivale a la luz del puente:
   `dist_px = ‖P2 − P1‖`, `escala = 20 / dist_px`.
3. **Conversión a metros.** `x_m = x_shift · escala`, `y_m = y_shift · escala`.
4. **Inversión del eje y.** En la imagen el eje crece hacia abajo; se multiplica por −1.
5. **Redondeo a 3 decimales** (1 mm) al exportar.

| Tabla | Puntos | dist_px | escala [m/px] |
|-------|--------|---------|---------------|
| 1 | 12 | 92,1234 | 0,217100 |
| 2 | 18 | 165,3403 | 0,120963 |

Chequeo de sanidad: después de normalizar, P1 debe quedar en `(0; 0)` y P2 en `(20; 0)`. Si eso no
se cumple, el problema está en la escala.

### Puntos que se descartan

| Alcance | Punto | Motivo |
|---------|-------|--------|
| Ambos puentes | P2 | Es la referencia de escala, no un punto del perfil |
| Puente 1 | P12 | Está sobre `y = 0`, es la margen opuesta a nivel del agua |
| Puente 1 | P5 | Queda a 0,28 m de P6 en x con 3,1 m de caída en y; su inclusión eleva el grado a 7 y provoca oscilaciones |
| Puente 2 | — | Solo se descarta P2; el resto entra en los dos ajustes |

### Precisión y verificación

3 decimales son 1 mm: cien veces más fino que la resolución del digitalizado (0,121–0,217 m/px).
Con esa precisión, `Tabla2_normalizada.csv` reproduce los coeficientes del informe aprobado:

| Ajuste | `a` recalculado | `a` del informe | Error cuadrático |
|--------|-----------------|-----------------|------------------|
| Tramo 1 | −0,10733224408892041 | −0,10733224408892046 | 1,670481 |
| Tramo 2 | −0,01300167363814348 | −0,01300167363814271 | 2,547853 |
| Global | −0,00991805836253636 | −0,00991805836253658 | 21,250736 |

La diferencia es del orden de `1e-15`, es decir ruido de punto flotante. Eso confirma que el
archivo preprocesado que usaba el notebook original era exactamente esta transformación redondeada
a 3 decimales.

> `Tabla1_normalizada.csv` es un artefacto de referencia: el notebook del Puente 1 transforma
> `Tabla1.csv` en el momento y en 1.E usa coeficientes ya redondeados a 6 decimales. Si se usara el
> archivo normalizado, el área cambiaría en 0,002 m² (Simpson) y 0,008 m² (Gauss), muy por debajo
> de la resolución de los datos.

## Recorrido del notebook

| Punto | Celda | Qué hace |
|-------|-------|----------|
| 1.a | 1 | Gráficos de puntos de ambas tablas |
| 1.b | 3 | Traslado a P1, escala a metros, inversión de y |
| 1.c.i | 6 | Puente 1: función partida (lineal + polinomio de Newton en el tramo central + lineal) |
| 1.c.ii | 8 | Puente 2: mínimos cuadrados, 2 tramos cuadráticos vs 1 tramo cuadrático |
| 1.d | 10-11 | Verificación visual de ambas curvas contra los puntos |
| 1.e | 13 | Integración: Simpson 3/8 (h = 1 m) y Gauss de 3 puntos |
| 2 | 15 | Volumen, masa y cantidad de camiones |
| 3 | — | Conclusiones en el informe |

## Resultados

### Curvas

- **Puente 1:** tres tramos. Lineal izquierdo `4,766667·x` en `[0; 8,4507]`; polinomio de Newton
  de grado 6 en el tramo central (se descartó el punto P5 y los puntos P2/P12 sobre `y = 0` para
  evitar el fenómeno de Runge); lineal derecho `3,0·x − 48,169014`.
- **Puente 2:** dos tramos cuadráticos negativos más una recta interpolada.

| Configuración Puente 2 | Error cuadrático |
|---|---|
| 2 tramos cuadráticos (P1–P8 y P8–P18) | 1,6705 + 2,5479 = **4,2183** |
| 1 tramo cuadrático (P1–P18) | 21,2507 |

El ajuste por tramos reduce el error cuadrático unas cinco veces, por eso es el adoptado.

### Integración

| Puente | Simpson 3/8 | Gauss 3 puntos | Diferencia | Evaluaciones |
|--------|-------------|----------------|------------|--------------|
| 1 | 487,7095 m² | 517,4233 m² | ~6 % | 19 vs 3 |
| 2 | 347,1917 m² | 347,4667 m² | < 0,1 % | 36 vs 9 |

La diferencia del Puente 1 se explica por el carácter oscilatorio del polinomio de grado 6: Gauss
de 3 puntos solo integra exacto hasta grado 5. En el Puente 2, con una función suave y cuadrática,
ambos métodos coinciden.

### Camiones

Área total 834,90 m², espesor medio 0,40 m, densidad 800 kg/m³:

- Volumen ≈ 333,96 m³ → 19 camiones por límite de volumen.
- Masa ≈ 267.168 kg → 23 camiones por límite de carga (12 t).

**Resultado: 23 camiones.** La restricción de masa es la dominante.

## Cómo reproducir

```bash
cd TP1_1C2026_Datos
jupyter lab 2026C1_TP1_G09_V01.ipynb
```

Dependencias: `numpy`, `pandas`, `matplotlib`.

> **Nota sobre datos:** las celdas de 1.c.ii y del gráfico del Puente 2 en 1.d leen
> `Tabla-puente2-liempiezaDeDatos.csv`, que no está versionado. Su contenido es exactamente
> `Tabla2_normalizada.csv` (verificado contra los coeficientes del informe). Para reproducir esas
> celdas, apuntar ambas llamadas `read_csv` a `Tabla2_normalizada.csv`, o copiar el archivo con el
> nombre viejo. Las celdas de 1.a, 1.b, 1.c.i y 1.d del Puente 1 usan `Tabla1.csv` y `Tabla2.csv`
> directamente.

## Informe

`Informe/2026C1_TP1_G09_V02_aprobado.pdf` — aprobado con nota 9 (21/05/2026). La V01 fue devuelta
para corregir los resultados de integración del Puente 2.

Anexo con link al Colab: en la última sección del informe.
