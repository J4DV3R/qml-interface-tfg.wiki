# Conceptos clave de la plataforma

_El vocabulario mínimo para usarla: proyecto, flujo, nodo, modelo, ejecución e informe._

## Proyectos y flujos

Un **proyecto** es un experimento guardado en un archivo `.qmlflow`. Contiene un **flujo**: un grafo dirigido de nodos conectados, sin ciclos, que va desde los datos hasta el informe. Puedes tener varios proyectos abiertos a la vez, cada uno en su pestaña ([Proyectos](Proyectos)).

Un proyecto nuevo puede partir de una **plantilla**, que es un flujo ya montado y editable como cualquier otro, o de un lienzo vacío.

## Nodos y conexiones tipadas

Un **nodo** es un paso del experimento. Tiene:
- **parámetros**, que se configuran en el panel derecho;
- **puertos de entrada**, a la izquierda;
- **puertos de salida**, a la derecha.

Cada puerto transporta un **tipo de dato**, y solo se pueden conectar puertos del mismo tipo:

| Tipo | Contenido | Lo produce | Lo consume |
|---|---|---|---|
| Conjunto de datos | Características, etiquetas y nombres, sin partir ni preprocesar | Dataset | QML |
| Resultado de entrenamiento | Particiones preprocesadas, predicciones, historial, checkpoint y estado del modelo | QML | Procesado de resultados |
| Informe de evaluación | Métricas, referencias, curvas, matrices de confusión y configuración | Procesado de resultados | Resultados |

Cada nodo muestra un **estado**:

| Estado | Significado |
|---|---|
| Pendiente | Aún no se ha ejecutado, o un cambio ha invalidado su resultado |
| Faltan entradas | Le falta alguna conexión obligatoria |
| Ejecutando… | En curso, con su progreso |
| Hecho | Terminado; su resultado está en caché |
| Error | Ha fallado; el motivo aparece en el registro |
| Cancelado | La ejecución se detuvo a petición del usuario |

La plataforma **recalcula solo lo necesario**: si cambias un parámetro, se invalidan ese nodo y los que dependen de él, y los demás conservan su resultado.

## Modelos y algoritmos

El nodo **QML** entrena un **modelo** cuántico, que se elige en su parámetro «Algoritmo». Cada algoritmo declara sus propios hiperparámetros, y el formulario cambia según el algoritmo y las opciones elegidas. Los modelos disponibles están en el [Catálogo de modelos](Catalogo-de-modelos).

Un modelo puede tener **variantes** (por ejemplo, distintas arquitecturas de circuito) y una **codificación** de datos, que decide cómo entra cada característica en los qubits ([Codificación de datos](Codificacion-de-datos)).

## Modos de ejecución

| Modo | Qué simula | Cuándo usarlo |
|---|---|---|
| Exacta | El valor esperado exacto, sin incertidumbre | Desarrollo y comparación de modelos; es el modo más rápido |
| Shots | El resultado de medir el circuito un número finito de veces | Ver cómo afecta la incertidumbre estadística de la medida |
| Shots + ruido | Lo anterior, con ruido en cada puerta y error de lectura | Estimar la sensibilidad del modelo al ruido de un dispositivo |

Los detalles están en [Ejecución: exacta, con shots y con ruido](Ejecucion-exacta-shots-y-ruido). Para ejecutar en un procesador cuántico real, consulta [Ejecutar en hardware real](Ejecutar-en-hardware-real).

## Informes

El **informe** de un experimento recoge:
- las métricas del modelo en entrenamiento, validación y test;
- las de dos **referencias clásicas** (clase mayoritaria y regresión logística);
- las curvas de entrenamiento y las matrices de confusión;
- la configuración completa, con las semillas y las huellas de las particiones.

Se ve en la aplicación y se puede exportar a JSON o CSV ([Resultados y exportación](Resultados-y-exportacion)).

Hay tres reglas que la plataforma aplica siempre, sin que tengas que acordarte:
1. El preprocesado de los datos se ajusta **solo con entrenamiento**.
2. El modelo final (**checkpoint**) se elige **solo con validación**.
3. **Test se evalúa una única vez**, al final.

Su justificación está en [Evaluación y métricas](Evaluacion-y-metricas).

<!-- Fuentes internas: src/workbench/model/data.py, src/workbench/view/style.py (STATE_LABELS),
     src/workbench/model/engine.py, docs/workbench/README.md -->
