# Trabajos Prácticos — Modelación Numérica / Análisis Numérico I

Repositorio con los dos trabajos prácticos de la materia (FIUBA, 1er cuatrimestre 2026), Grupo 9.
Cada carpeta contiene el enunciado, el notebook resuelto, los datos y el informe aprobado.

| TP | Tema | Métodos principales | Nota |
|----|------|---------------------|------|
| [TP1](TP1_1C2026_Datos/README.md) | Aproximación de funciones e integración | Interpolación de Newton, mínimos cuadrados, Simpson 3/8, cuadratura de Gauss | 9 |
| [TP2](TP2_1C2026_Datos/README.md) | Distribución lateral de velocidad en un río (LDM) | Diferencias finitas centradas, Newton-Raphson, análisis de sensibilidad | 9 |

## Estructura

```
.
├── TP1_1C2026_Datos/
│   ├── TP1_1C2026_Enunciado_V2.pdf
│   ├── 2026C1_TP1_G09_V01.ipynb      # resolución
│   ├── Data/                          # tablas crudas y normalizadas + imágenes satelitales
│   └── Informe/                       # 2026C1_TP1_G09_V02_aprobado.pdf
└── TP2_1C2026_Datos/
    ├── 2026_1c_TP#2.pdf
    ├── 2026C1_TP2_G09_V01.ipynb      # resolución
    └── Informe/                       # 2026C1_TP2_G09_V01_aprobado.pdf
```

## Requisitos

Python 3 con `numpy`, `pandas`, `matplotlib` y `scipy`, más Jupyter para abrir los notebooks.

```bash
pip install numpy pandas matplotlib scipy jupyter
```

## Cómo ejecutar

1. Entrar a la carpeta del TP.
2. Abrir el notebook: `jupyter lab 2026C1_TP1_G09_V01.ipynb` (o el de TP2).
3. Ejecutar las celdas en orden. Los notebooks leen sus datos con rutas relativas, así que hay que
   lanzar Jupyter desde la carpeta del TP, no desde la raíz del repo.

> TP1: las celdas de ajuste e integración del Puente 2 leen `Tabla-puente2-liempiezaDeDatos.csv`,
> que no está versionado. Ver la nota en el README del TP1.

## Resultados principales

| TP | Resultado |
|----|-----------|
| TP1 | Área Puente 1: 487,71 m² (Simpson) vs 517,42 m² (Gauss). Área Puente 2: 347,19 vs 347,47 m². Total: 834,90 m² → 23 camiones. |
| TP2 | U_max = 1,5302 m/s con Δy = 0,1 m (N = 1101). Newton converge en 5 iteraciones. f domina la sensibilidad frente a ε_y. |

## Autores

Valentino García Vázquez (112659) · Agustín Beltrame Labanca (112552) · Andy Rodrigo Mayuri Pajuelo (111492)
