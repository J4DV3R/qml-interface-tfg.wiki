# Reproducibilidad

_Repetir un experimento y comprobar que da lo mismo._

Un experimento de la plataforma es **determinista**: con la misma configuración, las mismas semillas y el mismo entorno, produce exactamente los mismos números. Esta página explica qué garantiza ese resultado y cómo comprobarlo.

## Semillas

Hay tres semillas independientes, para que cambiar una no altere lo que controlan las otras:

| Semilla | Controla | Parámetro en la aplicación | Argumento del benchmark |
|---|---|---|---|
| Partición | Qué ejemplos van a cada partición | Semilla de partición | `--dataset-seed` |
| Inicialización | Los pesos iniciales | Semilla de inicialización | `--init-seeds` |
| Ejecución | El muestreo de shots y de ruido, y las perturbaciones de SPSA | Semilla de ejecución | `--execution-seed` |

En el benchmark, el generador aleatorio de cada entrenamiento se deriva de la semilla de ejecución **y** de la de inicialización, de modo que dos entrenamientos con distinta inicialización no comparten el mismo flujo de números aleatorios.

## Huellas de las particiones

Cada informe y cada manifiesto guardan una **huella SHA-256** de las características y de las etiquetas de cada partición. Si dos experimentos tienen las mismas huellas, han usado **exactamente** los mismos datos, con el mismo preprocesado. Así se puede comprobar que una comparación es justa o que una repetición usa los mismos datos que el original.

La plataforma comprueba automáticamente que su código actual reproduce las huellas de todos los estudios de referencia guardados.

## Procedencia del código

Cada manifiesto de un lote registra:
- la **revisión de Git** y si el árbol de trabajo tenía cambios sin confirmar, con un hash de esos cambios y de los archivos no versionados;
- las versiones de Python, del sistema y de las bibliotecas principales (NumPy, SciPy, Qibo, scikit-learn);
- el **comando** exacto con el que se lanzó.

## Repetir una ejecución

- **En la aplicación:** abre el `.qmlflow` y ejecútalo. Con el mismo entorno, el informe será idéntico.
- **En un lote:** copia el comando del campo `provenance.command_argv` del manifiesto, cambia `--output-dir` por una carpeta nueva y ejecútalo con la misma revisión del código. Después compara las huellas y las métricas.

**Límites de la reproducibilidad:**
- **Entre entornos distintos** (otra versión de NumPy o de Python), los cálculos pueden diferir en la última cifra decimal. Normalmente no cambia ninguna métrica. Pero si varios pasos del entrenamiento tienen pérdidas de validación prácticamente iguales, el **paso elegido como checkpoint** puede cambiar; con la plantilla de ejemplo es el 13 o el 15 según la versión, con la misma accuracy. Para una reproducción exacta, usa las versiones fijadas de `requirements.txt`.
- **El hardware real no es determinista:** la misma ejecución da counts distintos. La semilla solo fija la simulación.

<!-- Fuentes internas: experiments/run_variational_benchmark.py (collect_provenance, seeds), src/workbench/model/preprocessing.py
     (fingerprints), tests/test_datasets.py (132 huellas B/C), comprobación del checkpoint 13/15 (29-nov-2026) -->
