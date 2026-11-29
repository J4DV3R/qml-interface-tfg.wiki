# Resultados y exportación

_Leer el informe y exportarlo._

## Métricas por partición

Al terminar una ejecución, el panel inferior izquierdo muestra la **accuracy por partición**: entrenamiento, validación y test del modelo, junto a las dos referencias clásicas. Su selector cambia a la **tabla de métricas**, con accuracy, precisión, recall, F1, accuracy balanceada, número de muestras y MSE de cada partición.

![Tabla de métricas y matriz de confusión](images/metricas-y-matriz.png)

**Cómo leerla:**
- **Entrenamiento mucho mejor que validación y test:** sobreajuste.
- **Las tres particiones cerca de la clase mayoritaria:** el modelo no ha aprendido.
- **Diferencias pequeñas en test:** pueden deberse a la partición; consulta [Evaluación y métricas](Evaluacion-y-metricas).

## Curvas de entrenamiento

El panel inferior derecho muestra por defecto las **curvas**: la pérdida (MSE) de entrenamiento y de validación en cada paso, con una línea discontinua en el **checkpoint** elegido. Sirven para ver:
- si el entrenamiento ha convergido;
- si ha seguido mejorando hasta el final, en cuyo caso conviene dar más pasos;
- si validación empeora mientras entrenamiento mejora, lo que indica sobreajuste.

## Matrices de confusión

Para cada partición, el informe muestra cuántos ejemplos de cada clase se clasificaron en cada clase. Ayudan a ver si los errores se concentran en una clase.

## Informe completo

Haz doble clic en el nodo **Resultados** para abrir el informe en una ventana aparte. Tiene cuatro pestañas:
- **Resumen:** métricas y referencias de las tres particiones, el paso del checkpoint, los circuitos de optimización, el tiempo real frente al estimado y la estimación en hardware.
- **Curvas.**
- **Matriz de confusión.**
- **Configuración:** todos los parámetros, la partición con sus huellas y el estado del modelo.

Si la arquitectura tiene alguna limitación conocida, el resumen la avisa.

![Informe completo](images/informe-completo.png)

## Exportar a JSON y CSV

Las exportaciones se configuran en el nodo **Resultados** y se escriben al ejecutarlo:

| Parámetro | Por defecto | Contenido |
|---|---|---|
| Exportar informe JSON / Ruta del JSON | No / `results/workbench/informe.json` | El informe completo: métricas, referencias, curvas, matrices de confusión, configuración, notas y **predicciones por muestra** (etiqueta real y salida del modelo) |
| Exportar métricas CSV / Ruta del CSV | No / `results/workbench/metricas.csv` | Una fila por modelo y partición con todas las métricas; las referencias, con su accuracy |
| Formato del CSV | Excel en español | **Excel en español** (`;` como separador y coma decimal) o **Estándar** (`,` y punto decimal). Siempre en UTF-8 con BOM, para que Excel muestre bien los acentos |

Las rutas relativas se resuelven desde la carpeta en la que se abrió la aplicación. El registro muestra la ruta completa de cada archivo exportado. El formato del JSON se detalla en [Formato de resultados](Formato-de-resultados).

<!-- Fuentes internas: src/workbench/model/nodes/results.py, evaluation.py, src/workbench/view/results_view.py, panels.py -->
