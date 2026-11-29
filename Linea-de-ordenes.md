# Línea de órdenes

_Referencia de los comandos y scripts._

Todos se ejecutan desde la raíz del repositorio con el Python del entorno; aquí se abrevia como `python`, que equivale a `.venv-py310\Scripts\python.exe`. Cada script describe todos sus argumentos con `--help`.

## Aplicación y ejecución sin interfaz

| Comando | Qué hace |
|---|---|
| `python -m src.workbench` | Abre la aplicación |
| `python -B -m src.workbench.run <flujo.qmlflow>` | Ejecuta un flujo sin abrir la ventana e imprime el progreso y las métricas |
| `python -B -m src.workbench.run --template clasificacion-qml` | Igual, con una plantilla |
| `"QML Workbench.exe" --selftest <informe.txt>` | Autoprueba del ejecutable: entrena la plantilla y escribe el resultado; devuelve 0 si todo va bien |

La ejecución sin interfaz devuelve el código 0 si todos los nodos terminan bien, y 1 en otro caso.

## Scripts de experimentación

| Script | Qué hace | Argumentos clave |
|---|---|---|
| `experiments.run_variational_benchmark` | Entrena con varias semillas sobre una partición y evalúa test una vez por entrenamiento | `--dataset`, `--dataset-seed`, `--architecture`, `--encodings`, `--optimizers`, `--init-seeds`, `--max-steps`, `--shots`, `--noise`, `--screening`, `--output-dir` |
| `experiments.make_variational_jobs` | Genera la lista de trabajos de un estudio para Slurm | `--datasets`, `--dataset-seeds`, `--optimizers`, `--encodings`, `--init-seeds`, `--architecture`, `--extra`, `--output-root`, `--jobs-file` |
| `experiments.analyze_variational_benchmark` | Resumen estadístico de uno o varios lotes | `<carpetas>`, `--output`, `--json`, `--curves-csv`, `--reference` |
| `experiments.analyze_partitions` | Análisis por partición con corrección de Holm | `<carpetas>`, `--output`, `--json`, `--no-patience` |
| `experiments.plot_variational_report` | Figuras y tablas LaTeX a partir de los JSON | — |
| `experiments.diagnose_light_cone` | Qué características y pesos influyen en la salida de una arquitectura | `--architecture`, `--samples`, `--seed`, `--output-dir` |

Uso detallado: [Experimentos por lotes](Experimentos-por-lotes).

## Scripts de hardware

| Script | Qué hace | Argumentos clave |
|---|---|---|
| `experiments.run_qililab_smoke` | Prueba mínima en un dispositivo, sin datos: `X` en un qubit o Bell en dos | `--runcard`, `--physical-qubits`, `--operation`, `--shots`, `--chip-id`, `--output` |
| `experiments.run_hardware_inference` | Inferencia de checkpoints entrenados en un dispositivo o en el mock | `<run-*.json>`, `--executor`, `--edges` o `--topology`, `--shots`, `--calibration-shots`, `--splits`, `--max-samples`, `--runcard`, `--output` |
| `experiments.estimate_hardware_cost` | Tamaño de los circuitos transpilados y coste en circuitos y horas | `--architecture`, `--shots`, `--output`, `--json` |

Uso detallado: [Ejecutar en hardware real](Ejecutar-en-hardware-real).

## Otros

| Script | Qué hace |
|---|---|
| `experiments.run_quantum_training` y `experiments.compare_qgd_adam` | Entrenamiento con la ruta QGD opcional y su comparación con Adam |
| `experiments.compare_execution`, `experiments.diagnose_convergence` y `experiments.run_final_qcnn` | Experimentos del modelo híbrido heredado (necesitan PyTorch) |
| `packaging\build_exe.ps1` | Construye el ejecutable de Windows ([Instalación](Instalacion)) |

<!-- Fuentes internas: experiments/*.py (build_parser), src/workbench/run.py, packaging/workbench_launcher.py -->
