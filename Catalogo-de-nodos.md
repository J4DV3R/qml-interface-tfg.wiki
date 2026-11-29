# Catálogo de nodos

_Referencia de cada nodo: entradas, salidas y parámetros._

Los nodos se conectan por **puertos tipados**: un puerto de salida solo se une a una entrada del mismo tipo. La cadena básica es:

**Dataset** → `Conjunto de datos` → **QML** → `Resultado de entrenamiento` → **Procesado de resultados** → `Informe de evaluación` → **Resultados**

Cómo se usan en la aplicación: [Flujos y nodos](Flujos-y-nodos).

## Dataset

_Categoría Datos._ Carga un conjunto de datos binario, sin partirlo ni preprocesarlo; la partición y el preprocesado se hacen en el nodo QML.

| | |
|---|---|
| **Entradas** | Ninguna |
| **Salida** | `data` (Conjunto de datos) |

| Parámetro | Por defecto | Valores |
|---|---|---|
| Fuente | Iris | Iris (setosa / versicolor), Breast Cancer Wisconsin o Archivo CSV |
| Ruta del CSV | — | Solo con CSV |
| Columna de etiqueta | `label` | Solo con CSV; debe tener exactamente dos clases |
| Separador | `,` | Solo con CSV |

Más detalles: [Trabajar con datos](Datos).

## QML

_Categoría Modelos._ Parte los datos, ajusta el preprocesado solo con train y entrena el algoritmo elegido. El checkpoint se elige con validación y test se predice una sola vez. Admite la estimación de tiempo.

| | |
|---|---|
| **Entrada** | `data` (Conjunto de datos) |
| **Salida** | `result` (Resultado de entrenamiento) |

**Parámetros comunes:**

| Grupo | Parámetro | Por defecto | Valores |
|---|---|---|---|
| Algoritmo | Algoritmo | QCNN variacional | Los del [Catálogo de modelos](Catalogo-de-modelos) |
| Partición | Entrenamiento, validación y test (%) | 70, 15 y 15 | Enteros que sumen 100 |
| Partición | Semilla de partición | 42 | Entero ≥ 0 |
| Partición | Reducción de dimensión | Automática | Automática (PCA solo si sobran características), PCA siempre o Ninguna |

**Parámetros de la QCNN variacional:**

| Grupo | Parámetro | Por defecto | Valores |
|---|---|---|---|
| Modelo | Arquitectura | `v1` | `v1` (8 pesos), `v1-param-pool` (12) o `qibo` (42) |
| Modelo | Codificación | Angular | Angular $R_Y(\pi x)$ o de fase $H + R_Z(2\pi x)$ |
| Optimización | Optimizador | Adam | Descenso de gradiente, Adam, SPSA o secuencial |
| Optimización | Pasos máximos | 100 | 1–10 000 (barridos en el secuencial) |
| Optimización | Tasa de aprendizaje | 0,1 (0,5 con GD) | Solo con GD y Adam |
| Optimización | SPSA: ganancia $a$, perturbación $c$ y estabilidad $A$ | 1,6, 0,1 y 6 | Solo con SPSA |
| Optimización | Secuencial: puntos de rejilla | 2048 | 16–100 000 |
| Optimización | Patience | Vacío (sin parada temprana) | Pasos sin mejorar la pérdida de validación |
| Semillas | Semilla de inicialización | 19 | Entero ≥ 0 |
| Semillas | Escala de inicialización | 0,25 | Pesos iniciales en $[-s, s]$ |
| Semillas | Semilla de ejecución | 101 | Entero ≥ 0 |
| Ejecución | Ejecución | Exacta | Exacta, Shots o Shots + ruido |
| Ejecución | Shots | 1000 | Con Shots y con Shots + ruido |
| Ejecución | Ruido depolarizante $p$ | 0,001 | Solo con ruido |
| Ejecución | Error de lectura | 0,02 | Solo con ruido |

Qué significa cada uno: [Configurar y ejecutar un modelo](Configurar-y-ejecutar).

## Procesado de resultados

_Categoría Evaluación._ Calcula por partición la accuracy, la accuracy balanceada, la precisión, el recall, el F1 y el MSE; las referencias clásicas, ajustadas en train; las curvas y la matriz de confusión.

| | |
|---|---|
| **Entrada** | `result` (Resultado de entrenamiento) |
| **Salida** | `report` (Informe de evaluación) |

| Parámetro | Por defecto | Efecto |
|---|---|---|
| Calcular baselines clásicas | Sí | Clase mayoritaria y regresión logística sobre las mismas características |

## Resultados

_Categoría Salida._ Muestra el informe en la aplicación y, si se pide, lo exporta. Su informe es el que aparece al terminar la ejecución.

| | |
|---|---|
| **Entrada** | `report` (Informe de evaluación) |
| **Salidas** | Ninguna |

| Parámetro | Por defecto | Efecto |
|---|---|---|
| Exportar informe JSON | No | Escribe el informe completo |
| Ruta del JSON | `results/workbench/informe.json` | Relativa a la carpeta desde la que se abrió la aplicación, o absoluta |
| Exportar métricas CSV | No | Escribe una tabla de métricas |
| Ruta del CSV | `results/workbench/metricas.csv` | Igual que la del JSON |
| Formato del CSV | Excel en español | Excel en español (`;` y coma decimal) o estándar (`,` y punto decimal) |

Estructura de los archivos: [Formato de resultados](Formato-de-resultados).

<!-- Fuentes internas: src/workbench/model/nodes/*.py, src/workbench/model/algorithms/qcnn.py -->
