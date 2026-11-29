# Añadir un dataset o un backend

_Ampliar las fuentes de datos y los lugares de ejecución._

## Un dataset

**Sin programar:** cualquier CSV con una columna de etiqueta de dos clases y el resto numérico se carga con la fuente **Archivo CSV** del nodo Dataset ([Datos](Datos)).

**Como fuente integrada:**

1. **Cargador en el núcleo.** En `src/datasets.py`, escribe una función que devuelva `(características, etiquetas)` como arrays de NumPy, con las etiquetas en 0/1 y **sin** partir ni preprocesar. Sigue el modelo de `load_binary_iris_arrays` y `load_breast_cancer_arrays`.
2. **Opción en el nodo.** En `src/workbench/model/nodes/dataset.py`, añade la fuente a `SOURCES` y un caso en `load_builtin` que construya el `Dataset` con los nombres de las características y de las clases. Añade también su tamaño en `estimate_dataset_size`, que usa la estimación de tiempo.
3. **Benchmark (opcional).** Para usarlo en los scripts, añade su nombre a las opciones de `--dataset` y su caso en `load_dataset_partitions`.

La partición estratificada, la estandarización, el PCA y la normalización a $[0,1]$ ajustados en train se aplican solos: no los implementes en el cargador.

Añade una prueba en `tests/test_datasets.py` que compruebe el tamaño, las clases y que la partición es estratificada y reproducible.

## Un backend

Un backend para counts es cualquier objeto con:

```python
class MiBackend:
    capabilities = ResourceProfile(max_qubits=..., max_shots=..., basis_gates=(...), connectivity=(...))

    def execute_counts(self, circuit, *, shots, seed=None) -> dict[str, int]:
        ...   # claves "0"/"1" en el orden de los qubits medidos; deben sumar `shots`

    def execute_batch(self, circuits, *, shots, seed=None) -> list[dict[str, int]]:
        ...   # opcional: varios circuitos en un envío
```

Consulta el contrato completo en [Backends](Backends).

**Para conectar un proveedor nuevo:**
1. Escribe el adaptador. Toma como modelo `src/qililab_adapter.py`: importa la biblioteca del proveedor **solo** al ejecutar, recibe la configuración por argumento sin guardar credenciales y normaliza y valida los counts.
2. Si el dispositivo tiene otras puertas nativas o conectividad, pásalas al transpilador ([Transpilación](Transpilacion)) y decláralas en `capabilities`.
3. Prueba el adaptador con un sustituto en memoria que imite la respuesta del proveedor, como hacen las pruebas de `tests/test_hardware_preparation.py` con Qililab, antes de usar el dispositivo.
4. Sigue el procedimiento por fases de [Ejecutar en hardware real](Ejecutar-en-hardware-real).

El script de inferencia admite un módulo adaptador externo con `--qililab-adapter-module`, siempre que exponga `execute_batch(circuits, shots, seed, runcard, physical_qubits)`.

<!-- Fuentes internas: src/datasets.py, src/workbench/model/nodes/dataset.py, src/circuit_execution.py,
     src/hardware_execution.py (QililabExecutor), src/qililab_adapter.py, tests/test_hardware_preparation.py -->
