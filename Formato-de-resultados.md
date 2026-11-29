# Formato de resultados

_Estructura de los archivos que produce la plataforma._

## Informe de la aplicación (JSON y CSV)

El nodo **Resultados** exporta ([Resultados y exportación](Resultados-y-exportacion)):

**JSON**, con estos campos:

| Campo | Contenido |
|---|---|
| `title` | Algoritmo y conjunto de datos |
| `metrics` | Por partición (`train`, `validation`, `test`): `accuracy`, `precision`, `recall`, `f1`, `balanced_accuracy`, `support`, `mse` |
| `baselines` | Accuracy de «Clase mayoritaria» y «Regresión logística» por partición |
| `curves` | Por paso: `step`, `train_loss`, `validation_loss`, `validation_accuracy`, `optimization_circuits` |
| `confusion` | Por partición: `tp`, `fp`, `tn`, `fn` |
| `configuration` | El algoritmo, los hiperparámetros, el resumen del conjunto de datos, la partición (porcentajes, semilla, pasos, tamaños y **huellas**), el checkpoint, el coste (circuitos, tiempo real y estimado, estimación en hardware) y el estado del modelo (pesos inicial y del checkpoint, arquitectura) |
| `notes` | Avisos, por ejemplo limitaciones conocidas de la arquitectura |
| `predictions` | Por partición: `target` (etiqueta real) y `output` (salida $\langle Z\rangle$) de cada ejemplo |

**CSV:** columnas `modelo`, `particion` y una por métrica. Hay una fila por partición del modelo (`QML`) y otra por partición y referencia, en la que solo está la accuracy.

## Manifiesto y ejecuciones de un lote

Cada invocación del benchmark ([Experimentos por lotes](Experimentos-por-lotes)) escribe una carpeta:

```
<output-dir>/
├── manifest.json                      configuración común, datos, referencias, procedencia
└── run-<codificación>-<optimizador>-init<semilla>.json   uno por entrenamiento
```

**`manifest.json`:**

| Campo | Contenido |
|---|---|
| `configuration` | Todos los argumentos de la invocación |
| `dataset` | Nombre, semilla, fracciones, preprocesado y, por partición, `samples`, `positives`, `negatives`, `features_sha256` y `targets_sha256` |
| `baselines` | `majority_class` y `logistic_regression`, con sus métricas en validación y test |
| `noise_model`, `classical_quantum_boundary` | Qué se simula y qué parte del proceso es clásica |
| `provenance` | `git_revision`, `working_tree_dirty`, `working_tree_status`, `uncommitted_diff_sha256`, `untracked_code_sha256`, `python`, `platform`, `packages` y `command_argv` |
| `status`, `runs_planned`, `runs` | Estado del lote y lista de archivos de ejecución |

**`run-*.json`:**

| Campo | Contenido |
|---|---|
| `condition` | Conjunto de datos, codificación, optimizador, shots, ruido, error de lectura, backend y arquitectura |
| `seeds` | Semillas de partición, de inicialización y de ejecución, y cómo se derivó el generador |
| `training_config`, `hyperparameters` | La configuración del optimizador |
| `training` | `initial_weights`, `best_weights`, `final_weights`, `best_step`, `best_validation_loss`, `steps_completed`, `stop_reason`, `optimization_circuits`, `evaluation_circuits`, `elapsed_seconds` y `history` (un registro por paso con pérdidas, métricas, circuitos y pesos) |
| `test` | Evaluado una sola vez tras elegir el checkpoint: `checkpoint_step`, `mse_loss` y `metrics`, más un diagnóstico exacto sin ruido del mismo checkpoint (`exact_noiseless_diagnostic`) |

## Campos principales

| Para saber… | Mira |
|---|---|
| La accuracy de test de un entrenamiento | `test.metrics.accuracy` (en modo exacto, igual que `test.exact_noiseless_diagnostic.metrics.accuracy`) |
| En qué paso se eligió el modelo | `training.best_step` |
| El coste hasta el checkpoint | `training.history[best_step].optimization_circuits` |
| Si dos ejecuciones usan los mismos datos | `dataset.partitions.*.features_sha256` del manifiesto |
| Con qué código se generó | `provenance.git_revision` y `provenance.working_tree_dirty` |

<!-- Fuentes internas: src/workbench/model/data.py (EvaluationReport.to_dict), src/workbench/model/nodes/results.py (write_csv),
     experiments/run_variational_benchmark.py, results/variational/C-partitions/*/*/manifest.json -->
