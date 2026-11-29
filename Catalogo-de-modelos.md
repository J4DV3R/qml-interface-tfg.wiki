# Catálogo de modelos

_Qué modelos ofrece la plataforma y cómo compararlos._

## Modelos disponibles

| Modelo | Tarea | Qubits | Variantes | Página |
|---|---|---|---|---|
| QCNN variacional | Clasificación binaria | 4 | `v1`, `v1-param-pool`, `qibo` | [Modelo: QCNN](Modelo-QCNN) |

Cada modelo aparece en el desplegable **Algoritmo** del nodo QML con su propio formulario de hiperparámetros. Todos comparten lo que aporta la plataforma:
- el pipeline de datos sin fugas;
- la selección del checkpoint con validación y el test evaluado una sola vez;
- las referencias clásicas;
- los modos de ejecución;
- la estimación de tiempos;
- el informe y la exportación.

## Tabla comparativa

| | QCNN `v1` | QCNN `v1-param-pool` | QCNN `qibo` |
|---|---|---|---|
| Pesos entrenables | 8 (5 efectivos) | 12 | 42 (40 efectivos) |
| Características que usa | 3 de 4 | 4 de 4 | 4 de 4 |
| Circuitos por ejemplo y paso (Adam) | 33 | 51 | 205 |
| CZ tras transpilar (línea de 5 qubits) | 17 | 17 | 51 |
| Evaluación sistemática | Sí (10 particiones × 2 conjuntos) | Pendiente | Pendiente |

## Cómo elegir un modelo

- **Para empezar:** QCNN `v1-param-pool`. Usa todas las características y es barato de entrenar, aunque su evaluación sistemática está pendiente.
- **Para comparar con estudios de referencia:** QCNN `v1`.
- **Para máxima expresividad en simulación:** QCNN `qibo`. Es el más costoso y el más sensible al ruido en hardware.

Compara siempre con las referencias clásicas del informe y con varias particiones ([Buenas prácticas experimentales](Buenas-practicas)).

## Modelos previstos

La arquitectura de la plataforma está pensada para incorporar más algoritmos de QML sin modificar el resto del sistema: un modelo nuevo se registra como algoritmo y aparece en el nodo QML con su formulario. El próximo modelo **está por decidir**.

Para añadir uno, sigue [Añadir un modelo](Anadir-un-modelo) y documéntalo con la [Plantilla de página de modelo](Plantilla-de-modelo).

<!-- Fuentes internas: src/workbench/model/algorithms/, src/qcnn_architectures.py, docs/bsc/cost-estimates*.md -->
