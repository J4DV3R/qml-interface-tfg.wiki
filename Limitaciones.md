# Limitaciones conocidas

_Lo que la plataforma no hace (todavía)._

## De los modelos

- **Tareas:** solo hay **clasificación binaria**. No hay multiclase ni regresión.
- **Tamaño:** el modelo disponible, la QCNN, usa **4 qubits y 4 características**. Los conjuntos con más características se reducen con PCA ajustado en train.
- **Arquitectura `v1`:** su salida **no depende de la cuarta característica** ni de 3 de sus 8 pesos, porque dos CNOT consecutivas se anulan. Se conserva para reproducir resultados; para un modelo que use las 4 características, elige `v1-param-pool` o `qibo` ([Modelo QCNN](Modelo-QCNN)).
- **Arquitectura `qibo`:** 2 de sus 42 pesos no influyen en la salida.
- **Pooling lógico:** el pooling descarta qubits de forma lógica, pero el simulador sigue representando el registro completo.
- **Rendimiento:** en los estudios hechos, la QCNN supera a la clase mayoritaria, pero no a la regresión logística ([Catálogo de modelos](Catalogo-de-modelos)).

## Del entrenamiento

- **Coste del gradiente:** el parameter-shift ejecuta dos circuitos por cada aparición de cada peso y por cada ejemplo. Es el coste dominante de GD y Adam.
- **Sin minilotes:** cada paso usa todo el conjunto de entrenamiento.
- **Ruta QGD:** es experimental. Su actualización modular de los pesos no equivale a una actualización con recorte, y no se ha evaluado su convergencia.

## De la simulación

- **Tamaño del cálculo:** la simulación es local, en CPU; con matriz de densidad, la memoria crece como $4^n$ con el número de qubits.
- **Ruido:** solo hay ruido **depolarizante local** tras cada puerta y un error de lectura simétrico. No hay *amplitude damping*, *phase damping*, ruido correlacionado ni deriva temporal.
- **Ruido por defecto:** el valor $p = 0{,}001$ es una prueba de sensibilidad, no la calibración de ningún dispositivo.

## Del hardware

- **Validación:** la ruta hacia hardware está probada en simulación y con sustitutos del proveedor, **no contra un dispositivo real**.
- **Supuestos genéricos:** las puertas nativas por defecto {RX, RY, RZ, CZ}, las topologías y los modelos de tiempo son supuestos genéricos. Hay que sustituirlos por los del dispositivo.
- **Mitigación:** solo corrige el error de lectura, no el ruido de las puertas.
- **Desde la aplicación:** la aplicación ejecuta en simulación. La ejecución en hardware se lanza con los scripts ([Ejecutar en hardware real](Ejecutar-en-hardware-real)).

## De la aplicación

- **Ejecutable:** solo hay ejecutable para Windows. En otros sistemas, la aplicación se usa desde el entorno Python.
- **Conjuntos de datos:** los CSV deben tener una columna de etiqueta de dos clases y el resto numérico. No hay tratamiento de valores ausentes ni de variables categóricas.
- **Resultados guardados:** un proyecto guarda el flujo, no los resultados. Para conservarlos, expórtalos desde el nodo Resultados.

<!-- Fuentes internas: AGENTS.md §13, src/qcnn_architectures.py, results/diagnostics/light-cone*, src/workbench/model/nodes/dataset.py -->
