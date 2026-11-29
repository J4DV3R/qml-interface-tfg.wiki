# Computación cuántica en breve

_Lo imprescindible para entender los modelos: qubits, puertas, circuitos y medida._

Esta página no es un curso: da el vocabulario justo para seguir el resto de la wiki. Si quieres profundizar, consulta las referencias del final.

## Qubits y estados

Un bit clásico vale 0 o 1. Un **qubit** puede estar en una **superposición** de ambos:

$$|\psi\rangle = \alpha\,|0\rangle + \beta\,|1\rangle, \qquad |\alpha|^2 + |\beta|^2 = 1,$$

donde $\alpha$ y $\beta$ son números complejos (amplitudes). Al **medir** el qubit se obtiene 0 con probabilidad $|\alpha|^2$ y 1 con probabilidad $|\beta|^2$, y la superposición se pierde.

Con $n$ qubits, el estado tiene $2^n$ amplitudes. Por eso simular un circuito en un ordenador clásico cuesta memoria y tiempo exponenciales en el número de qubits. Los modelos de esta plataforma usan cuatro qubits: $2^4 = 16$ amplitudes, que se simulan sin dificultad.

Varios qubits pueden estar **entrelazados**: su estado conjunto no se puede describir qubit a qubit. El entrelazamiento es lo que permite a un circuito combinar información de distintas entradas.

## Puertas y circuitos

Una **puerta** transforma el estado. Las que aparecen en la plataforma son:

| Puerta | Qubits | Efecto |
|---|---|---|
| $R_X(\theta)$, $R_Y(\theta)$, $R_Z(\theta)$ | 1 | Rotación de ángulo $\theta$ alrededor de un eje. Son las puertas **parametrizadas**: su ángulo puede ser un dato o un peso entrenable |
| $H$ (Hadamard) | 1 | Crea una superposición equilibrada a partir de $\lvert 0\rangle$ |
| CNOT | 2 | Invierte el qubit objetivo si el de control está a 1; genera entrelazamiento |
| CZ | 2 | Cambia el signo de $\lvert 11\rangle$; es la puerta de dos qubits nativa en muchos procesadores |
| $R_{XX}$, $R_{YY}$, $R_{ZZ}$ | 2 | Rotaciones conjuntas de dos qubits |

Un **circuito** es una secuencia de puertas aplicadas a un registro de qubits que empieza en $\lvert 0\dots0\rangle$. En esta plataforma, los circuitos los construye y simula [Qibo](https://qibo.science), junto con un simulador propio vectorizado que da los mismos resultados.

## Medida, shots y valores esperados

Un circuito se ejecuta muchas veces; cada ejecución con su medida es un **shot**. Los modelos de la plataforma no usan un resultado aislado, sino el **valor esperado** del observable $Z$ en un qubit:

$$\langle Z\rangle = P(0) - P(1) \in [-1, 1].$$

En simulación se puede calcular exactamente. En un procesador real se **estima** con un número finito de shots, y la estimación tiene un error estadístico que disminuye como $1/\sqrt{\text{shots}}$. Con 1000 shots, el error típico de $\langle Z\rangle$ está en torno a 0,03.

## Ruido en el hardware real

Los procesadores cuánticos actuales son ruidosos:
- las puertas no son perfectas, porque el estado se degrada o **decoherencia**;
- la lectura confunde a veces el 0 con el 1 (**error de lectura**);
- solo algunos pares de qubits pueden interactuar directamente (**topología**).

Por eso, antes de ejecutar un circuito en un dispositivo, hay que adaptarlo ([Transpilación](Transpilacion)) y conviene corregir el error de lectura ([Ejecutar en hardware real](Ejecutar-en-hardware-real)). La plataforma puede simular un ruido simplificado para estudiar la sensibilidad de un modelo ([Ejecución: exacta, con shots y con ruido](Ejecucion-exacta-shots-y-ruido)).

## Para saber más

- M. A. Nielsen e I. L. Chuang, *Quantum Computation and Quantum Information*, Cambridge University Press, edición del 10.º aniversario, 2010. El texto de referencia.
- Documentación de Qibo: <https://qibo.science>.

<!-- Fuentes internas: src/data_encoding.py, src/fast_qcnn.py, src/transpilation.py -->
