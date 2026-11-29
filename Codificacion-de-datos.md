# Codificación de datos

_Cómo un dato clásico se convierte en un estado cuántico._

Un circuito no lee números: hay que **codificarlos** en el estado de los qubits. Los modelos actuales de la plataforma usan **una característica por qubit**, de modo que un modelo de cuatro qubits recibe cuatro características.

## Normalización previa

Las codificaciones esperan valores en $[0, 1]$. La plataforma aplica una **normalización min-max** a cada característica:
- el mínimo y el máximo se calculan **solo con los datos de entrenamiento**;
- esa misma transformación se aplica a validación y test;
- si un valor de validación o test queda fuera del rango de entrenamiento, se recorta a $[0, 1]$, sin mirar su etiqueta.

Calcular el mínimo y el máximo con todos los datos filtraría información de test al modelo. Esta precaución es uno de los errores habituales que la plataforma evita por construcción.

## Codificación angular

Cada característica $x \in [0,1]$ gira su qubit alrededor del eje $Y$:

$$R_Y(\pi x)\,|0\rangle = \cos\!\left(\tfrac{\pi x}{2}\right)|0\rangle + \sin\!\left(\tfrac{\pi x}{2}\right)|1\rangle .$$

$x=0$ deja el qubit en $\lvert 0\rangle$ y $x=1$ lo lleva a $\lvert 1\rangle$; los valores intermedios dan superposiciones. La información queda en las **probabilidades** de medida: por sí sola, la codificación ya produce $\langle Z\rangle = \cos(\pi x)$.

## Codificación por fase

Cada qubit se pone primero en superposición con $H$ y después gira alrededor de $Z$:

$$R_Z(2\pi x)\,H\,|0\rangle \propto |0\rangle + e^{i 2\pi x}\,|1\rangle .$$

Aquí la información queda en la **fase relativa** entre $\lvert 0\rangle$ y $\lvert 1\rangle$, que no se ve midiendo $Z$ directamente: $\langle Z\rangle = 0$ para cualquier $x$. Hace falta que las capas del modelo conviertan esa fase en algo medible.

## Reducción de dimensión (PCA)

Si un conjunto de datos tiene más características que qubits, hay que reducirlas. El nodo QML lo hace con un **análisis de componentes principales (PCA)**, ajustado solo con entrenamiento:
1. estandariza cada característica (media 0, desviación 1);
2. proyecta los datos sobre las componentes principales;
3. aplica la normalización min-max a esas componentes.

Por ejemplo, Breast Cancer Wisconsin pasa de 30 características a 4 componentes. El parámetro «Reducción de dimensión» decide cuándo se aplica:

| Opción | Comportamiento |
|---|---|
| Automática | PCA solo si el conjunto tiene más características de las que usa el modelo |
| PCA siempre | PCA aunque el número de características ya coincida |
| Ninguna | Sin PCA; el número de características debe coincidir con el del modelo |

El PCA descarta información: con 4 componentes de 30 características, parte de lo que distingue las clases puede perderse.

## Cómo elegir

- **Angular** es el punto de partida recomendado: la información es directamente medible y, en los estudios hechos con la plataforma, ha dado resultados iguales o mejores que la fase.
- **Fase** es útil para estudiar arquitecturas que explotan la interferencia, y como comparación.

Compáralas con varias particiones antes de concluir ([Buenas prácticas](Buenas-practicas)): con una sola, las diferencias pueden ser casualidad.

<!-- Fuentes internas: src/data_encoding.py, src/datasets.py (preprocess_partitions),
     src/workbench/model/nodes/qml.py, results/variational/C-partitions (O3: angular - fase en Breast Cancer) -->
