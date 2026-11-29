# Aprendizaje automático cuántico

_Qué es un modelo de QML y en qué se parece y diferencia de uno clásico._

## Clasificación supervisada

En **clasificación supervisada** se aprende una regla que asigna una clase a cada ejemplo a partir de ejemplos ya etiquetados. Cada ejemplo es un vector de **características**: por ejemplo, las cuatro medidas de una flor. La plataforma trabaja con problemas **binarios** y representa las clases como $-1$ y $+1$.

Un clasificador tiene **parámetros** (pesos) que se ajustan para minimizar una **función de pérdida** sobre los ejemplos de entrenamiento. La pregunta importante no es si acierta en esos ejemplos, sino si **generaliza** a ejemplos que no ha visto.

## Modelos variacionales: circuito + optimizador

Los modelos de la plataforma son **variacionales**, también llamados circuitos cuánticos parametrizados. Combinan dos partes:

```
            ┌──────────────────────── circuito cuántico ─────────────────────────┐
 x (datos) ─┤ codificación U(x) ──▶ capas con pesos W(θ) ──▶ medida ⟨Z⟩ ∈ [−1, 1] ├─▶ ŷ = signo(⟨Z⟩)
            └────────────────────────────────────────────────────────────────────┘
                                    ▲                        │
                                    │   optimizador clásico  │
                                    └──── ajusta θ ◀── pérdida(⟨Z⟩, y)
```

1. **Codificación:** el dato $x$ se carga en los qubits mediante puertas cuyos ángulos dependen de $x$ ([Codificación de datos](Codificacion-de-datos)).
2. **Capas entrenables:** puertas con ángulos $\theta$ (los pesos) y puertas de entrelazamiento. Su disposición es la **arquitectura** o *ansatz* del modelo.
3. **Medida:** el valor esperado $\langle Z\rangle$ de un qubit es la salida del modelo, y su signo es la clase predicha.
4. **Optimizador clásico:** compara la salida con la etiqueta, calcula la pérdida y propone nuevos pesos. El circuito se vuelve a ejecutar con ellos y el ciclo se repite ([Entrenamiento y optimizadores](Entrenamiento-y-optimizadores)).

Es el esquema de ejecución estándar en los procesadores cuánticos actuales: el circuito se ejecuta en el dispositivo y la optimización se hace en un ordenador clásico. La plataforma incluye también una alternativa que lleva la actualización de los pesos al propio circuito (QGD), descrita en la misma página de entrenamiento.

## Train, validación y test

Los datos se dividen en tres particiones con papeles distintos:

| Partición | Para qué se usa | Para qué **no** se usa |
|---|---|---|
| Entrenamiento (train) | Ajustar los pesos y el preprocesado | — |
| Validación (validation) | Elegir el mejor punto del entrenamiento (checkpoint) y comparar configuraciones | Ajustar pesos |
| Test | Medir una vez, al final, cómo generaliza el modelo elegido | Elegir nada |

Si test se usara para elegir el modelo o los hiperparámetros, su resultado dejaría de ser una estimación honesta. La plataforma lo impide por diseño ([Evaluación y métricas](Evaluacion-y-metricas)).

## Cuándo tiene sentido usar QML

El aprendizaje automático cuántico es un campo de investigación activo y **no garantiza ventaja** sobre los métodos clásicos. En problemas pequeños, un clasificador clásico sencillo suele igualar o superar a un modelo cuántico de pocos qubits; [Tu primer experimento](Primer-experimento) lo muestra con Iris.

Por eso la plataforma compara siempre con referencias clásicas, y su objetivo es **experimentar con rigor**: entender cómo se comportan los modelos, qué coste tienen y cómo responden al ruido, más que dar por supuesta una ventaja.

## Para saber más

- K. Mitarai, M. Negoro, M. Kitagawa y K. Fujii, «Quantum circuit learning», *Physical Review A* 98, 032309 (2018). arXiv:[1803.00745](https://arxiv.org/abs/1803.00745). Propone el esquema de modelo variacional que siguen los modelos de la plataforma.
- [Computación cuántica en breve](Computacion-cuantica-en-breve) para el vocabulario cuántico.

<!-- Fuentes internas: src/variational_training.py, src/workbench/model/nodes/qml.py -->
