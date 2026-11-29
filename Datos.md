# Trabajar con datos

_Conjuntos integrados, CSV propios y cómo se parten y preprocesan._

## Conjuntos integrados

El nodo **Dataset** ofrece, en su parámetro **Fuente**:

| Fuente | Muestras | Características | Clases (−1 / +1) |
|---|---|---|---|
| Iris (setosa / versicolor) | 100 | 4 (longitud y anchura de sépalo y pétalo) | setosa / versicolor, 50 y 50 |
| Breast Cancer Wisconsin | 569 | 30 medidas de núcleos celulares | maligno / benigno, 212 y 357 |
| Archivo CSV | Las de tu archivo | Las columnas numéricas | Las dos clases de tu columna de etiqueta |

Iris tiene exactamente 4 características, tantas como qubits, así que entra directamente en el modelo. Breast Cancer necesita reducción a 4 componentes (PCA), que el nodo QML aplica automáticamente.

## Cargar un CSV

Elige **Fuente → Archivo CSV** y completa:
- **Ruta del CSV.**
- **Columna de etiqueta:** el nombre de la columna con la clase. Por defecto, `label`.
- **Separador:** por defecto, `,`. Usa `;` para CSV de Excel en español.

**Requisitos del archivo:**
- La primera fila es una cabecera, y después hay al menos 3 filas de datos.
- Todas las filas tienen el mismo número de columnas que la cabecera. Las filas vacías se ignoran.
- La columna de etiqueta tiene **exactamente dos** valores distintos.
- Todas las demás columnas son **numéricas y finitas**: no puede haber texto, vacíos ni `NaN`.
- La codificación es UTF-8, con o sin BOM.

Las etiquetas se ordenan alfabéticamente: la primera clase pasa a ser $-1$ y la segunda $+1$. Si el archivo no es válido, el nodo pasa a **Error** y el registro explica el motivo, por ejemplo «se esperaban 2 clases y hay 3».

Ejemplo mínimo:

```csv
largo,ancho,alto,peso,label
0.2,1.5,3.1,10.0,a
0.4,1.1,2.9,12.5,b
0.3,1.7,3.3,11.2,a
0.5,0.9,2.7,13.0,b
```

## Partición y semilla

La partición se configura en el nodo **QML**, grupo **Partición**:
- **Entrenamiento / Validación / Test (%)**, que deben sumar 100. Por defecto, 70 / 15 / 15.
- **Semilla de partición**, que fija qué ejemplos van a cada partición. Por defecto, 42.

La partición es **estratificada**: cada partición mantiene la proporción de clases del conjunto completo. Se hace en dos pasos: primero se separa entrenamiento y después, del resto, validación y test. Los porcentajes no pueden dejar una partición vacía, y entrenamiento necesita al menos 2 ejemplos.

## Preprocesado sin fugas

Dentro del nodo QML, y **solo con los datos de entrenamiento**, se ajusta:
1. **Estandarización y PCA**, si hacen falta según la **Reducción de dimensión** ([Codificación de datos](Codificacion-de-datos)).
2. **Normalización min-max** a $[0, 1]$, con recorte de los valores de validación y test que queden fuera de rango.

Esas transformaciones, ya ajustadas, se aplican después a validación y test. El informe registra los pasos aplicados, los tamaños de cada partición y una **huella SHA-256** de cada una, que identifica los datos exactos usados ([Reproducibilidad](Reproducibilidad)).

<!-- Fuentes internas: src/workbench/model/nodes/dataset.py (SOURCES, load_csv), src/datasets.py,
     src/workbench/model/preprocessing.py, src/workbench/model/nodes/qml.py -->
