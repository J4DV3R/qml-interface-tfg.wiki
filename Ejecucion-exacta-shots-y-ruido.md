# Ejecución: exacta, con shots y con ruido

_Qué simula cada modo de ejecución y cuándo usarlo._

El parámetro **Ejecución** del nodo QML decide cómo se evalúan los circuitos, tanto durante el entrenamiento como al predecir.

## Simulación exacta

Se calcula el estado completo y $\langle Z\rangle$ sin incertidumbre. Es determinista y la más rápida, porque el simulador vectorizado evalúa miles de circuitos a la vez.

Úsala para desarrollar, comparar modelos y optimizadores y cualquier estudio en el que quieras aislar el efecto del modelo del de la medida.

## Muestreo con shots

En un dispositivo real, $\langle Z\rangle$ no se conoce: se **estima** midiendo el circuito un número finito de veces. En este modo, cada valor esperado se sustituye por el resultado de una muestra binomial con el número de **shots** indicado (1000 por defecto). El error estadístico es de como mucho $1/\sqrt{\text{shots}}$, en torno a 0,03 con 1000 shots, y afecta a:
- los gradientes, que se vuelven ruidosos;
- la pérdida;
- las predicciones de los ejemplos cuya salida está cerca de 0.

La **semilla de ejecución** fija el muestreo, de modo que dos ejecuciones con la misma configuración dan el mismo resultado.

## Modelo de ruido y error de lectura

El modo **Shots + ruido** añade un modelo de ruido simplificado:
- **Ruido de puerta:** después de cada puerta, a cada qubit implicado se le aplica un canal **despolarizante** local, $\rho \rightarrow (1-p)\,\rho + p\,I/2$. El parámetro es $p$ («Ruido depolarizante p», 0,001 por defecto).
- **Error de lectura:** cada bit medido se invierte con una probabilidad fija y simétrica («Error de lectura», 0,02 por defecto).

El ruido se simula de forma **exacta** con matrices de densidad, y cada shot se muestrea de forma independiente. Es más lento y consume más memoria que la simulación exacta; la estimación de tiempo lo tiene en cuenta.

## Simulación frente a hardware real

El modelo de ruido sirve para estudiar la **sensibilidad** de un modelo al ruido, **no** para predecir lo que dará un dispositivo concreto. Un procesador real tiene además:
- errores distintos en cada qubit y en cada puerta, que cambian con el tiempo;
- *amplitude damping* y *phase damping*;
- una topología limitada, que obliga a añadir puertas al transpilar.

Ninguno de estos efectos se modela. Para ejecutar en un procesador real, consulta [Ejecutar en hardware real](Ejecutar-en-hardware-real).

| | Exacta | Shots | Shots + ruido | Hardware real |
|---|---|---|---|---|
| Incertidumbre estadística | No | Sí | Sí | Sí |
| Ruido de puerta | No | No | Despolarizante local, uniforme | Real, específico del dispositivo |
| Error de lectura | No | No | Simétrico | Real; se puede mitigar |
| Coste | El más bajo | Bajo | Alto (matriz de densidad) | Tiempo de dispositivo |

<!-- Fuentes internas: src/fast_qcnn.py (modelo de ruido, sample_expectations), src/circuit_execution.py,
     src/workbench/model/algorithms/qcnn.py (parámetros de ejecución) -->
