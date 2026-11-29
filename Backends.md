# Backends

_Dónde se ejecutan los circuitos: simuladores y dispositivos._

Un **backend** es lo que ejecuta los circuitos del modelo. La plataforma separa el modelo del backend: el mismo modelo con los mismos pesos puede evaluarse en el simulador exacto, con shots, con ruido simulado o en un dispositivo real.

## Backends disponibles

| Backend | Qué devuelve | Uso |
|---|---|---|
| **Simulador NumPy** | Valores exactos, o counts muestreados | Entrenamiento y evaluación; es el que usa la aplicación. Admite estado puro y matriz de densidad con ruido |
| **Simulador Qibo** | Counts | Ejecución de circuitos Qibo medidos; referencia de equivalencia |
| **Mock de hardware** | Counts | Imita un dispositivo: exige circuitos transpilados a las puertas nativas y a la conectividad declarada, y añade ruido de puertas y de lectura configurable |
| **Qililab** | Counts | Dispositivos reales basados en Qililab, como los del BSC. Necesita `qililab` y un runcard |

El simulador NumPy se ha validado frente a Qibo: las salidas coinciden con un error menor que $10^{-10}$, y es unas 76 veces más rápido en el modelo de 4 qubits.

## Contrato de un backend

Cualquier backend que devuelva counts cumple el mismo contrato:
- **`execute_counts(circuito, shots=…, seed=…)`** devuelve un diccionario de cadenas de bits a recuentos, con las claves en el orden de los qubits medidos. Los recuentos deben sumar exactamente los shots pedidos.
- **`execute_batch(circuitos, shots=…, seed=…)`** ejecuta varios circuitos en un envío, que es lo que reduce el tiempo en un dispositivo. Si el backend no lo implementa, se ejecutan uno a uno.
- **`capabilities`** es un *perfil de recursos* que declara el máximo de qubits y de shots, las puertas nativas y la conectividad. Las peticiones se validan contra él antes de enviar nada.

Deliberadamente, el contrato **no** incluye el acceso al estado cuántico: un dispositivo real solo da counts, y así nada del código que usa counts puede depender de algo que el hardware no ofrece. Los counts devueltos se validan siempre: claves de solo 0 y 1, la longitud correcta y la suma igual a los shots.

## Añadir un backend

Para conectar otro proveedor, escribe un adaptador con ese contrato. Consulta [Añadir un dataset o backend](Anadir-un-dataset-o-backend).

<!-- Fuentes internas: src/circuit_execution.py (CircuitExecutor, ResourceProfile, validate_counts, QiboSimulatorExecutor),
     src/hardware_execution.py (HardwareMockExecutor, QililabExecutor), src/fast_qcnn.py, tests/test_fast_qcnn.py -->
