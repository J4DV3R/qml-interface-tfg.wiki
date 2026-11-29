# Experimentos por lotes (línea de órdenes)

_Lanzar estudios sistemáticos con los scripts y en clúster._

La aplicación es cómoda para explorar. Para estudios con muchas semillas, particiones y configuraciones, la plataforma incluye scripts de línea de órdenes que usan **el mismo motor**: el mismo pipeline de datos, los mismos modelos y las mismas referencias. Se necesita la instalación con entorno Python ([Instalación](Instalacion)). Los ejemplos usan `python` como abreviatura de `.venv-py310\Scripts\python.exe`.

## Benchmark multi-semilla

`experiments.run_variational_benchmark` entrena una o varias configuraciones con varias semillas de inicialización sobre **una** partición, y evalúa test **una vez** por entrenamiento:

```powershell
python -B -m experiments.run_variational_benchmark `
    --dataset iris --dataset-seed 3 `
    --architecture v1-param-pool --encodings angle phase --optimizers adam sequential `
    --init-seeds 19 23 29 31 37 41 43 47 --execution-seed 101 --max-steps 100 `
    --adam-lr 0.1 --output-dir results/mi-estudio/iris/ds3
```

**Argumentos principales:**

| Argumento | Por defecto | Significado |
|---|---|---|
| `--dataset` | `breast-cancer` | `iris` o `breast-cancer` |
| `--dataset-seed` | 42 | Semilla de partición |
| `--architecture` | `v1` | `v1`, `v1-param-pool` o `qibo` |
| `--encodings`, `--optimizers` | angle; todos | Una o varias codificaciones y optimizadores |
| `--init-seeds` | 19 23 29 31 37 | Semillas de inicialización |
| `--max-steps`, `--patience`, `--max-optimization-circuits` | 100; —; — | Presupuesto y parada temprana |
| `--shots`, `--noise`, `--readout-error` | exacto; 0; 0 | Modo de ejecución |
| `--gd-lr`, `--adam-lr`, `--spsa-a`, `--spsa-c`, `--spsa-stability`, `--sequential-grid-points` | | Hiperparámetros de cada optimizador |
| `--screening` | | Fase de ajuste: **no** evalúa test |
| `--output-dir` | obligatorio | Carpeta **nueva**; el script no sobrescribe resultados |

El resultado es un `manifest.json` y un `run-*.json` por entrenamiento ([Formato de resultados](Formato-de-resultados)).

## Análisis de resultados

| Script | Qué hace |
|---|---|
| `experiments.analyze_variational_benchmark <carpetas> --output informe.md [--json] [--curves-csv]` | Resumen por condición: media, desviación, IC bootstrap, diferencias pareadas frente a una referencia (`--reference`, por defecto Adam) y curvas |
| `experiments.analyze_partitions <carpetas> --output informe.md --json resumen.json` | Análisis por partición de un estudio con varias particiones: contrastes pareados, Wilcoxon con corrección de Holm, referencias por partición y efecto de la *patience* reconstruido a partir del historial |
| `experiments.plot_variational_report` | Figuras y tablas LaTeX derivadas de los JSON |

Los análisis leen los JSON y no los modifican.

## Trabajos en Slurm

Para un estudio grande, por ejemplo 10 particiones × 2 conjuntos × 4 optimizadores × 2 codificaciones, conviene un clúster:

1. **Genera la lista de trabajos**, una línea de argumentos por trabajo:

   ```powershell
   python -B -m experiments.make_variational_jobs `
       --datasets breast-cancer iris --dataset-seeds 1 2 3 4 5 6 7 8 9 10 `
       --architecture v1-param-pool `
       --output-root results/mi-estudio --jobs-file slurm/jobs/mi-estudio.txt
   ```

2. **Lanza un *job array*** con `slurm/mn5_gpp_array.sbatch`. Cada tarea lee la línea `$SLURM_ARRAY_TASK_ID` del archivo y ejecuta el benchmark con esos argumentos. Antes hay que completar la cuenta, la QoS y el módulo de Python del clúster, marcados como `<…>` en el script.

<!-- Fuentes internas: experiments/run_variational_benchmark.py, analyze_variational_benchmark.py, analyze_partitions.py,
     make_variational_jobs.py, slurm/README.md, slurm/mn5_gpp_array.sbatch -->
