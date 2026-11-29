# Transpilación

_Adaptar un circuito a la conectividad y a las puertas de un chip._

Un modelo se diseña sobre qubits lógicos. Su circuito puede tener una puerta entre cualquier pareja de qubits y usar cualquier puerta. Un chip real tiene dos restricciones:
- **conectividad limitada:** solo ciertas parejas de qubits físicos pueden interactuar directamente;
- **un conjunto pequeño de puertas nativas**, que son las únicas que ejecuta.

**Transpilar** es reescribir el circuito para que cumpla ambas restricciones sin cambiar lo que calcula.

## Disposición y routing

1. **Disposición inicial (layout).** Se asigna a cada qubit lógico un qubit físico, buscando que las parejas que interactúan en el circuito queden lo más cerca posible en el chip. Si existe una asignación en la que todas las interacciones caen en parejas acopladas, se encuentra.
2. **Routing.** Si una puerta de dos qubits une qubits físicos no acoplados, se insertan puertas **SWAP** a lo largo del camino más corto para acercarlos, y se actualiza la asignación. Al final, cada qubit medido se mide en su posición física final.

Cada SWAP cuesta tres puertas de dos qubits, que son las más ruidosas, así que una buena disposición importa mucho. Por ejemplo, en un chip en estrella el modelo `v1` necesita 6 SWAPs; en una línea, 2; con conectividad total, ninguno.

## Puertas nativas

Después del routing, cada puerta se descompone en las nativas. La plataforma usa por defecto **{RX, RY, RZ, CZ}**, típicas de chips superconductores:

| Puerta | Descomposición |
|---|---|
| CNOT | $R_Y(-\pi/2)$, CZ y $R_Y(\pi/2)$ sobre el objetivo |
| H | $R_Z(\pi)$ y $R_Y(\pi/2)$ (salvo fase global) |
| SWAP | Tres CNOT |
| $R_{ZZ}(\theta)$ | CNOT, $R_Z(\theta)$ y CNOT |
| $R_{XX}(\theta)$, $R_{YY}(\theta)$ | $R_{ZZ}(\theta)$ con un cambio de base en los dos qubits |

Las rotaciones consecutivas sobre el mismo eje y el mismo qubit se fusionan en una.

> **Supuesto.** El conjunto nativo y las topologías que trae la plataforma (`line`, `ring`, `star`, `grid` y `full`) son genéricos, no los de un chip concreto. Para un dispositivo real, usa su mapa de acoplamiento (`--edges`) y comprueba su conjunto de puertas nativas con el proveedor.

## Verificación

La transpilación se comprueba numéricamente: el circuito transpilado y el original dan la **misma distribución** sobre los qubits medidos, una vez deshecha la permutación de qubits. Las pruebas lo verifican para las tres arquitecturas, las dos codificaciones y varias topologías.

**Estadísticas de cada circuito transpilado:**
- la profundidad lógica y la nativa;
- el número de puertas de dos qubits y de SWAPs;
- el número de CZ y de puertas de un qubit;
- los qubits físicos usados.

Esas estadísticas alimentan la [estimación de coste](Ejecutar-en-hardware-real#coste).

**Índices de los qubits:** por defecto, el circuito transpilado se compacta a los qubits que usa (índices 0, 1, 2…), para poder simularlo localmente. Para enviarlo a un dispositivo se conservan los índices físicos reales.

<!-- Fuentes internas: src/transpilation.py, tests/test_hardware_preparation.py, docs/bsc/cost-estimates.md -->
