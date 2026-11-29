# Mapa del código

_Qué hay en cada carpeta y en cada módulo._

## Raíz del repositorio

| Carpeta | Contenido |
|---|---|
| `src/` | El núcleo (biblioteca) y la aplicación (`src/workbench/`) |
| `experiments/` | Scripts de línea de órdenes: benchmarks, análisis, hardware y diagnósticos |
| `tests/` | Pruebas automáticas |
| `results/` | Resultados guardados, uno por carpeta con su README |
| `packaging/` | Construcción del ejecutable de Windows |
| `slurm/` | Plantillas de trabajos para clúster |
| `docs/` | Documentación técnica |

## Núcleo (`src/`)

| Área | Módulos |
|---|---|
| **Datos** | `datasets.py` (carga, partición estratificada y preprocesado ajustado en train) y `data_encoding.py` (codificaciones angular y por fase) |
| **Modelos** | `qcnn_architectures.py` (las arquitecturas QCNN como programas de puertas, su simulador por lotes y su circuito Qibo), `fast_qcnn.py` (el simulador NumPy de estado puro y matriz de densidad), y `qcnn_circuit.py` y `pooling.py` (la construcción Qibo original de `v1`) |
| **Entrenamiento** | `variational_training.py` (GD, Adam, SPSA y secuencial con parameter-shift y checkpoint por validación) y `optimizers.py` (COBYLA, SPSA y Nelder-Mead autónomos) |
| **Evaluación** | `metrics.py` (métricas binarias y MSE) y `classical_baseline.py` (clase mayoritaria y regresión logística) |
| **Ejecución** | `execution.py` (configuración del modo), `circuit_execution.py` (contrato de backend, perfil de recursos, simulador Qibo con counts y ruido) y `runtime_estimation.py` (estimación del tiempo) |
| **Hardware** | `transpilation.py`, `hardware_execution.py` (ejecución por lotes, mock de hardware, mitigación de lectura y ejecutor Qililab), `qililab_adapter.py` y `hardware_cost.py` |
| **Ruta QGD (opcional)** | `qcnn_engine.py`, `quantum_update.py` y `quantum_training.py`: el entrenamiento con actualización aritmética de los pesos en el circuito |
| **Legado híbrido** | `hybrid_model.py` y `training.py`: la versión inicial con PyTorch, conservada para reproducir resultados antiguos |

## Aplicación (`src/workbench/`)

| Capa | Módulos |
|---|---|
| **Modelo** (`model/`) | `workflow.py`, `node.py`, `parameters.py`, `data.py`, `engine.py`, `preprocessing.py`, `templates.py`, `nodes/` (dataset, qml, evaluation y results) y `algorithms/` (qcnn) |
| **Controlador** (`controller/`) | `workflow_controller.py` y `workspace_controller.py` |
| **Vista** (`view/`) | `app.py` (arranque), `main_window.py` (ventana, pestañas, menús y página de inicio), `canvas.py` (lienzo), `panels.py`, `settings.py` (panel de configuración y estimación), `results_view.py`, `style.py` (temas) e `icons.py` |
| **Plantillas** (`templates/`) | Los `.qmlflow` que aparecen como plantillas |
| **Entradas** | `__main__.py` (`python -m src.workbench`) y `run.py` (ejecución sin interfaz) |

## Scripts (`experiments/`)

| Grupo | Scripts |
|---|---|
| **Benchmark y análisis** | `run_variational_benchmark`, `make_variational_jobs`, `analyze_variational_benchmark`, `analyze_partitions` y `plot_variational_report` |
| **Hardware** | `run_qililab_smoke`, `run_hardware_inference` y `estimate_hardware_cost` |
| **Diagnóstico** | `diagnose_light_cone` (qué características y pesos influyen en la salida) y `diagnose_convergence` |
| **QGD y legado** | `run_quantum_training`, `compare_qgd_adam`, `compare_execution` y `run_final_qcnn` |

Todos se ejecutan como módulos desde la raíz: `python -B -m experiments.<script> --help`.

<!-- Fuentes internas: árbol de src/, experiments/, AGENTS.md (mapa del repositorio) -->
