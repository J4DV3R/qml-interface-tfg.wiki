# Configurar y ejecutar un modelo

_Parámetros del nodo de modelo, estimación de tiempos, ejecución y cancelación._

## Parámetros del modelo

Selecciona el nodo **QML** para ver su formulario. Algunos campos solo aparecen cuando tienen sentido: por ejemplo, la tasa de aprendizaje con GD o Adam, o el número de shots en los modos con shots. Esta es la lista completa para la QCNN, con sus valores por defecto:

| Grupo | Parámetro | Por defecto | Notas |
|---|---|---|---|
| Algoritmo | Algoritmo | QCNN variacional (4 qubits) | [Catálogo de modelos](Catalogo-de-modelos) |
| Partición | Entrenamiento / Validación / Test (%) | 70 / 15 / 15 | Deben sumar 100 |
| Partición | Semilla de partición | 42 | |
| Partición | Reducción de dimensión | Automática | Automática, PCA siempre o Ninguna |
| Modelo | Arquitectura | `v1` | `v1`, `v1-param-pool`, `qibo` ([Modelo: QCNN](Modelo-QCNN)) |
| Modelo | Codificación | Angular $R_Y(\pi x)$ | O fase $H + R_Z(2\pi x)$ |
| Optimización | Optimizador | Adam | GD, Adam, SPSA o secuencial |
| Optimización | Pasos máximos | 100 | Barridos completos en el secuencial |
| Optimización | Tasa de aprendizaje | 0,5 (GD) / 0,1 (Adam) | Solo GD y Adam |
| Optimización | SPSA: ganancia a / perturbación c / estabilidad A | 1,6 / 0,1 / 6 | Solo SPSA |
| Optimización | Secuencial: puntos de rejilla | 2048 | Solo secuencial |
| Optimización | Patience | vacío | Sin valor, no hay parada temprana |
| Semillas | Semilla de inicialización | 19 | |
| Semillas | Escala de inicialización | 0,25 | Pesos iniciales uniformes en $[-0{,}25, 0{,}25]$ |
| Semillas | Semilla de ejecución | 101 | Muestreo de shots y ruido |
| Ejecución | Ejecución | Exacta | Exacta, Shots o Shots + ruido |
| Ejecución | Shots | 1000 | Solo con shots |
| Ejecución | Ruido depolarizante p | 0,001 | Solo con ruido |
| Ejecución | Error de lectura | 0,02 | Solo con ruido |

Los valores por defecto de los optimizadores son los que mejor funcionaron en los ajustes de referencia de la plataforma. Qué significa cada uno se explica en [Entrenamiento y optimizadores](Entrenamiento-y-optimizadores) y [Ejecución: exacta, con shots y con ruido](Ejecucion-exacta-shots-y-ruido).

## Estimar el tiempo antes de ejecutar

Con el nodo QML seleccionado y conectado a un Dataset válido, el recuadro **Tiempo estimado** muestra dos previsiones, que se actualizan al cambiar cualquier parámetro:

- **Simulación:** el tiempo que tardará el entrenamiento en **este equipo**. Se calcula contando exactamente los circuitos que va a ejecutar cada paso y midiendo, con una prueba corta, lo rápido que es el simulador en tu ordenador. La prueba se guarda en caché; el botón ↻ la repite, por ejemplo si el equipo estaba ocupado. Al pasar el ratón por encima se ven el equipo detectado y la memoria estimada. Con **patience**, la cifra es una **cota máxima**, porque el entrenamiento puede parar antes.
- **Hardware (Ona):** el tiempo que costaría el mismo entrenamiento en un procesador cuántico real, y la inferencia del modelo entrenado. Se basa en el número de circuitos y de shots y en **modelos de tiempo supuestos** (latencia por envío, circuitos por lote y tiempo por shot), no en medidas de un dispositivo. En modo exacto se usan 1000 shots como referencia.

Si falta el Dataset o el CSV no es válido, el recuadro lo indica.

## Modo de ejecución

- **Exacta:** para comparar modelos y configuraciones.
- **Shots:** para ver el efecto de la incertidumbre de la medida.
- **Shots + ruido:** para estudiar la sensibilidad al ruido. Es bastante más lento y la estimación lo refleja.

## Ejecutar, seguir el progreso y cancelar

| Acción | Cómo |
|---|---|
| Ejecutar todo lo pendiente | **Ejecutar flujo** o `F5` |
| Ejecutar un nodo y lo que necesita | Selecciónalo y pulsa **Ejecutar nodo** en la barra del lienzo |
| Cancelar | **Cancelar**, que sustituye a «Ejecutar flujo», o `Esc` |

Durante la ejecución:
- cada nodo muestra su progreso; en el nodo QML aparecen el paso actual, la pérdida de validación y el tiempo restante estimado;
- la barra de estado muestra el progreso global;
- el registro, en el panel inferior derecho, va anotando cada paso.

La **cancelación** interrumpe la simulación aunque esté a mitad de un paso. El botón muestra **Deteniendo…** hasta que termina, y el nodo queda **Cancelado**. Los resultados ya calculados de otros nodos se conservan.

La ejecución va en segundo plano: puedes cambiar de pestaña o consultar otro proyecto mientras tanto. Lo que no se puede es editar el flujo que se está ejecutando.

<!-- Fuentes internas: src/workbench/model/algorithms/qcnn.py (parameter_schema), src/workbench/model/nodes/qml.py,
     src/runtime_estimation.py, src/workbench/view/settings.py (EstimatePanel), src/hardware_cost.py (TIME_MODELS) -->
