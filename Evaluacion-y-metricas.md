# Evaluación y métricas

_Cómo saber si un modelo funciona de verdad._

## Métricas de clasificación

El informe calcula, para entrenamiento, validación y test, las siguientes métricas, con la clase $+1$ como positiva:

| Métrica | Definición | Lectura |
|---|---|---|
| Accuracy | Aciertos / total | Proporción de ejemplos bien clasificados |
| Accuracy balanceada | Media de la sensibilidad y la especificidad | Útil si las clases están desequilibradas |
| Precisión | VP / (VP + FP) | De los que predice positivos, cuántos lo son |
| Recall (sensibilidad) | VP / (VP + FN) | De los positivos reales, cuántos detecta |
| F1 | Media armónica de precisión y recall | Resumen de ambas |
| MSE | Error cuadrático medio entre $\langle Z\rangle$ y la etiqueta | La pérdida que se optimiza; mide la confianza además del acierto |

VP, FP, VN y FN (verdaderos y falsos positivos y negativos) forman la **matriz de confusión**, que el informe muestra para cada partición.

## Referencias clásicas (baselines)

Una accuracy aislada no dice mucho. El informe la compara con dos referencias, ajustadas **solo con entrenamiento** y con **las mismas características** que ve el modelo:

- **Clase mayoritaria:** predice siempre la clase más frecuente en entrenamiento. Es el mínimo exigible; un modelo que no la supera no ha aprendido nada útil.
- **Regresión logística:** un clasificador lineal clásico. Superarla o igualarla es una señal mucho más exigente.

En problemas pequeños es normal que la regresión logística iguale o supere a un modelo cuántico de pocos qubits. Ese resultado también es informativo: dice dónde está el modelo cuántico respecto a una alternativa clásica sencilla.

## Variabilidad: semillas y particiones

Un experimento depende del azar en tres puntos, y cada uno tiene su propia **semilla**:

| Semilla | Qué fija |
|---|---|
| Semilla de partición | Qué ejemplos van a entrenamiento, validación y test |
| Semilla de inicialización | Los pesos iniciales del modelo |
| Semilla de ejecución | El muestreo de shots y de ruido |

Con conjuntos pequeños, cambiar la partición puede mover la accuracy de test varias centésimas, a veces más que la diferencia entre dos configuraciones. Un test de 15 ejemplos, como el de Iris al 15 %, solo admite valores en saltos de 1/15 ≈ 0,067.

> **Ejemplo real:** en los estudios hechos con la plataforma, con una sola partición de Breast Cancer la QCNN parecía mejor que la regresión logística (0,919 frente a 0,907 de accuracy de test). Con diez particiones distintas, quedó de media por debajo en todas las configuraciones, entre 0,026 y 0,084 puntos.

Por eso, antes de comparar configuraciones, conviene repetir con varias semillas de inicialización **y** varias particiones, e informar de la media, la dispersión y un intervalo ([Buenas prácticas experimentales](Buenas-practicas)).

## Errores metodológicos que la plataforma evita

| Error | Cómo lo impide la plataforma |
|---|---|
| Ajustar la normalización o el PCA con todos los datos (fuga de información) | El preprocesado se ajusta dentro del nodo QML, solo con entrenamiento |
| Elegir la mejor época mirando test | El checkpoint se elige solo con validación; el algoritmo no recibe test |
| Evaluar test varias veces y quedarse con el mejor | Test se predice una única vez, después de elegir el checkpoint |
| Comparar con una referencia ajustada de otra forma | Las referencias usan la misma partición y las mismas características |
| No poder decir de dónde sale un número | El informe guarda la configuración, las semillas y las huellas de las particiones |

Lo que la plataforma **no** puede impedir es probar muchas configuraciones y quedarse con la que mejor sale en test. Para eso hay que seguir un protocolo: ajustar en validación y fijar la configuración antes de mirar test ([Buenas prácticas experimentales](Buenas-practicas)).

<!-- Fuentes internas: src/metrics.py, src/classical_baseline.py, src/workbench/model/nodes/evaluation.py,
     docs/experimental-protocol.md, results/variational/B-confirm-bc y C-partitions (partición 42 favorable) -->
