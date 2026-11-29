# Pruebas

_Cómo ejecutar las pruebas automáticas y qué comprueban._

## Ejecutar

Desde la raíz del repositorio, con el entorno del proyecto:

```powershell
.venv-py310\Scripts\python.exe -m unittest discover -s tests -v
```

Las pruebas de la interfaz necesitan PySide6. Para ejecutarlas sin pantalla, por ejemplo en integración continua:

```powershell
$env:QT_QPA_PLATFORM = "offscreen"
```

Para ejecutar un solo archivo o una sola prueba:

```powershell
.venv-py310\Scripts\python.exe -m unittest tests.test_workbench -v
```

```powershell
.venv-py310\Scripts\python.exe -m unittest tests.test_workbench.ArchitectureTests -v
```

## Qué cubren

| Archivo | Comprueba |
|---|---|
| `test_datasets.py` | Carga, partición y preprocesado; que se reproducen las huellas de las particiones de los estudios guardados; que el núcleo y la aplicación no cargan PyTorch |
| `test_fast_qcnn.py` | Que el simulador NumPy coincide con Qibo (estado puro, ruido y lectura) |
| `test_qcnn_architectures.py` | La estructura de cada arquitectura, su equivalencia con Qibo, el cono de luz y el entrenamiento |
| `test_variational_training.py` | Los optimizadores, el parameter-shift, el checkpoint por validación, el benchmark y el análisis |
| `test_partition_analysis.py` | El análisis por particiones y la corrección de Holm |
| `test_runtime_estimation.py` | Que la estimación de circuitos coincide con un entrenamiento real |
| `test_hardware_preparation.py` | Las descomposiciones nativas exactas, la transpilación en varias topologías y arquitecturas, el mock de hardware, la mitigación, el adaptador Qililab con sustitutos y el coste |
| `test_circuit_execution.py` | El contrato de backend, la validación de counts y los modos de ruido |
| `test_experiment_clis.py` | Pruebas de humo de los scripts y que las tablas de los informes se regeneran idénticas |
| `test_workbench.py` | Parámetros, flujos, caché, plantillas, controladores y **fronteras MVC**, más una prueba de humo de la ventana |
| `test_quantum_*.py`, `test_optimizers.py`, `test_compare_qgd_adam.py` | La ruta QGD opcional y los optimizadores autónomos |
| `test_qcnn.py` | El circuito original y el legado híbrido (necesita PyTorch) |

## Pruebas de arquitectura

`ArchitectureTests` no ejecuta la aplicación: **lee el código fuente** y falla si se rompe una frontera del patrón MVC ([Arquitectura](Arquitectura)). Si una de estas pruebas falla al añadir algo, la solución no es relajar la prueba, sino mover el código a la capa que le corresponde.

## Antes de entregar un cambio

- Ejecuta las pruebas de lo que has tocado y, antes de integrar, la batería completa.
- Comprueba la sintaxis: `python -m compileall src experiments tests`.
- Comprueba los espacios: `git diff --check`.

<!-- Fuentes internas: tests/*.py, AGENTS.md (validación rápida) -->
