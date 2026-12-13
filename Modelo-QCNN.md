# Modelo: red convolucional cuántica (QCNN)

_El primer modelo de la plataforma: estructura, variantes y cuándo usarlo._

| | |
|---|---|
| **Algoritmo en la aplicación** | QCNN variacional (4 qubits) |
| **Tarea** | Clasificación binaria |
| **Entradas** | 4 características en $[0,1]$, una por qubit (PCA si hay más) |
| **Variantes** | `v1`, `v1-param-pool` y `qibo` |
| **Salida** | $\langle Z\rangle$ de un qubit; la clase es su signo |

## Idea: convolución y pooling en un circuito

Una QCNN imita la estructura de una red convolucional clásica:
- **Convolución:** el mismo bloque de puertas con los mismos pesos (un *filtro*) se aplica a cada par de qubits vecinos. Compartir pesos reduce mucho su número y aprovecha la estructura local de los datos.
- **Pooling:** después de cada convolución, la mitad de los qubits «vuelca» su información sobre la otra mitad mediante puertas controladas y deja de usarse. Con cuatro qubits hay dos capas: 4 → 2 → 1 qubit activo.
- **Lectura:** se mide $\langle Z\rangle$ en el qubit que queda activo al final.

El número de pesos crece con el logaritmo del número de qubits, y esa es una de las razones del interés de esta arquitectura (Cong, Choi y Lukin, 2019).

> El pooling es **lógico**: los qubits descartados no se eliminan del registro, solo dejan de recibir puertas. La simulación sigue manejando el estado completo.

## Variantes: v1, v1-param-pool y qibo

### `v1`: QCNN original

- **Filtro de convolución** sobre el par (izquierdo, derecho), con 4 pesos por capa:
  ```
  RY(w0)·RZ(w1) en izq. → CNOT(izq.→der.) → RY(w2)·RZ(w3) en der. → CNOT(der.→izq.)
  ```
- **Capa 1:** convolución en los pares (0,1), (1,2) y (2,3); pooling CNOT(1→0) y CNOT(3→2).
- **Capa 2:** convolución en (0,2); pooling CNOT(2→0); lectura en el qubit 0.
- **Pesos:** 8 (4 por capa).

### `v1-param-pool`: pooling parametrizado

Misma convolución, pero cada pooling deja de ser una CNOT fija y pasa a ser un bloque con dos pesos más por capa:

```
RY(a) en superviviente · RY(b) en descartado · CNOT(descartado→superviviente) · RY(−a) en superviviente
```

12 pesos en total; lectura en el qubit 0.

### `qibo`: ansatz de QuantumCNN de Qibo

Reproduce el ansatz de la clase `QuantumCNN` de Qibo, con la codificación y los optimizadores de la plataforma y sin sesgo entrenable:
- **Convolución de 15 pesos por par:** rotaciones $R = R_X R_Y R_Z$ en cada qubit, seguidas de $R_{ZZ}$, $R_{YY}$, $R_{XX}$ y otra vez $R$ en cada qubit. En la capa 1 se aplica a los pares (0,1) y (2,3) y en anillo a (1,2) y (3,0).
- **Pooling de 6 pesos:** $R$ en el sumidero, $R$ en la fuente, CNOT(fuente→sumidero) y $R^{-1}$ en el sumidero.
- **Tamaño:** 42 pesos (21 por capa); lectura en el qubit 3.

## Cono de luz: qué entradas y pesos usa cada variante

No todo lo que entra en un circuito influye en lo que se mide. El **cono de luz** de la salida es el conjunto de características, pesos y puertas que realmente la afectan. La plataforma lo mide numéricamente: varía cada elemento con entradas y pesos aleatorios y comprueba si $\langle Z\rangle$ cambia.

| | `v1` | `v1-param-pool` | `qibo` |
|---|---|---|---|
| Características que influyen | **3 de 4** (la 4.ª no) | 4 de 4 | 4 de 4 |
| Pesos que influyen | **5 de 8** | 12 de 12 | 40 de 42 |
| Apariciones de pesos con gradiente | 7 de 16 | 25 de 25 | 99 de 102 |
| CNOT por circuito | 11 | 11 | 3 |

**Por qué `v1` ignora una característica:** en la capa 2, la última CNOT del filtro de convolución, CNOT(2→0), coincide con la CNOT del pooling, y dos CNOT iguales seguidas se anulan. Como consecuencia, la salida de `v1` no depende de la cuarta característica ni de tres de los pesos de la capa 2. `v1-param-pool` rompe esa cancelación con las rotaciones del pooling. En `qibo`, los dos pesos sin efecto son la $R_Z$ del qubit fuente justo antes de la CNOT del pooling, porque conmuta con el control y el qubit se descarta después.

**Recomendación:** usa `v1-param-pool` si quieres que el modelo aproveche las cuatro características con un coste moderado; `qibo` cuesta unas 4 veces más circuitos y solo aporta una mejora clara en algunos casos (ver más abajo). `v1` se mantiene porque es la arquitectura con la que se hicieron los estudios de referencia de la plataforma.

## Parámetros configurables

Todos están en el nodo QML. La lista completa está en [Configurar y ejecutar un modelo](Configurar-y-ejecutar).

| Grupo | Parámetros |
|---|---|
| Modelo | Arquitectura, codificación (angular o fase) |
| Optimización | Optimizador, pasos máximos, tasa de aprendizaje (GD/Adam), hiperparámetros de SPSA o rejilla del secuencial, patience |
| Semillas | Semilla de inicialización, escala de inicialización, semilla de ejecución |
| Ejecución | Exacta, shots o shots + ruido; número de shots; ruido $p$; error de lectura |

## Coste y comportamiento esperado

**Coste por ejemplo de entrenamiento y paso**, en circuitos:

| | `v1` | `v1-param-pool` | `qibo` |
|---|---|---|---|
| GD / Adam (parameter-shift) | 33 | 51 | 205 |
| Secuencial (un barrido) | 40 | 62 | 246 |
| SPSA | 2 | 2 | 2 |

**En hardware real**, la arquitectura `qibo` es mucho más profunda tras la transpilación. Por ejemplo, en una topología lineal de cinco qubits con las puertas nativas $\{R_X,R_Y,R_Z,CZ\}$, que es un supuesto de diseño ([Transpilación](Transpilacion)):

| | `v1` | `v1-param-pool` | `qibo` |
|---|---|---|---|
| SWAP añadidos | 2 | 2 | 6 |
| Profundidad nativa | 35 | 36 | 173 |
| Puertas CZ | 17 | 17 | 51 |

**Comportamiento observado (`v1`, simulación exacta):** se evaluó en diez particiones de Iris binario y de Breast Cancer (con PCA a 4 componentes), con cuatro optimizadores y ocho semillas.
- **Breast Cancer:** accuracy de test media entre 0,85 y 0,91 según el optimizador y la codificación.
- **Iris:** entre 0,82 y 0,93.
- **Frente a las referencias:** supera siempre a la clase mayoritaria y queda por debajo de la regresión logística, entre 0,03 y 0,18 puntos según el conjunto y la configuración.

**Comportamiento observado de las tres variantes** (simulación exacta, las mismas diez particiones, Adam con 100 pasos y ocho semillas; accuracy de test media):

| | `v1` | `v1-param-pool` | `qibo` |
|---|---|---|---|
| Breast Cancer, angular | 0,911 | 0,923 | 0,927 |
| Breast Cancer, fase | 0,874 | 0,931 | 0,937 |
| Iris, angular | 0,903 | 0,997 | 1,000 |
| Iris, fase | 0,855 | 0,924 | 0,994 |
| Circuitos por entrenamiento (Breast Cancer) | 1 313 400 | 2 029 800 | 8 159 000 |

- **Corregir la cancelación ayuda:** las dos variantes corregidas superan a `v1` de forma consistente entre particiones.
- **`qibo` frente a `v1-param-pool`:** `qibo` solo mejora claramente a `v1-param-pool` en Iris con codificación de fase, y gasta unas 4 veces más circuitos.
- **Frente a la regresión logística** (0,937 en Breast Cancer y 1,000 en Iris), la logística sigue igual o por delante. Con `qibo` y codificación de fase en Breast Cancer, la diferencia es de una milésima.

Tómalo como orientación: los conjuntos son pequeños y todo es simulación.

## Limitaciones

- Solo clasificación binaria y exactamente 4 características de entrada.
- `v1` usa solo 3 de las 4 características.
- El pooling es lógico: el coste de simulación no baja al descartar qubits.
- Con `qibo`, el entrenamiento por parameter-shift es unas 6 veces más caro que con `v1`, y el circuito transpilado es mucho más profundo, así que es más sensible al ruido real.

## Referencias

- I. Cong, S. Choi y M. D. Lukin, «Quantum convolutional neural networks», *Nature Physics* 15, 1273–1278 (2019). arXiv:[1810.03787](https://arxiv.org/abs/1810.03787).
- Documentación de Qibo (`qibo.models.QuantumCNN`): <https://qibo.science>.

<!-- Fuentes internas: src/qcnn_architectures.py, src/fast_qcnn.py, results/diagnostics/light-cone*/,
     docs/bsc/cost-estimates*.md, results/variational/C-partitions (tabla tab_phaseC_summary),
     results/variational/D-architectures/analysis.md (tabla tab_phaseD_summary),
     docs/TFG-technical-log.md §§37, 40 -->
