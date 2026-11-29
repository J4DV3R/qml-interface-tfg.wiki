# Glosario

_Términos de QML y de la plataforma._

## Términos

| Término | Definición |
|---|---|
| **Accuracy balanceada** | Media del recall de las dos clases. No se deja engañar por un conjunto desequilibrado |
| **Ansatz** | Estructura de un circuito parametrizado, cuyos ángulos se entrenan |
| **Backend** | Lo que ejecuta los circuitos: un simulador o un dispositivo ([Backends](Backends)) |
| **Barrido** | En el optimizador secuencial, una pasada que actualiza todos los pesos uno a uno |
| **Checkpoint** | Los pesos elegidos durante el entrenamiento: los de menor pérdida de validación, incluido el paso 0 |
| **Codificación** | Cómo se cargan las características en los qubits: angular $R_Y(\pi x)$ o de fase $H + R_Z(2\pi x)$ ([Codificación de datos](Codificacion-de-datos)) |
| **Cono de luz** | Las entradas y los pesos de los que depende realmente la salida medida |
| **Count** | Número de veces que aparece cada resultado de medida en un conjunto de shots |
| **Error de lectura** | Probabilidad de leer 1 cuando el qubit estaba en 0, o al revés |
| **Estratificada** | Partición que mantiene la proporción de clases en cada parte |
| **Flujo** | Grafo de nodos conectados que describe un experimento; se guarda como `.qmlflow` |
| **Fuga de información** | Que datos de validación o test influyan en el entrenamiento o en el preprocesado |
| **Huella** | Hash SHA-256 de los datos de una partición; permite comprobar que dos experimentos usan los mismos datos |
| **Layout** | Asignación de los qubits lógicos a los qubits físicos de un chip |
| **Mapa de acoplamiento** | Las parejas de qubits físicos que pueden interactuar directamente |
| **Matriz de densidad** | Representación del estado que admite mezclas estadísticas; permite simular el ruido de forma exacta |
| **Mitigación de lectura** | Corrección del error de lectura a partir de una calibración |
| **MVC** | Modelo-Vista-Controlador, el patrón de arquitectura de la aplicación ([Arquitectura](Arquitectura)) |
| **Nodo** | Paso de un flujo, con entradas y salidas tipadas y parámetros |
| **Parameter-shift** | Regla que da la derivada exacta del valor esperado evaluando el circuito con el ángulo desplazado $\pm\pi/2$ |
| **Partición** | Cada una de las tres partes del conjunto de datos: entrenamiento (train), validación y test |
| **Patience** | Número de pasos sin mejorar la pérdida de validación tras el cual se detiene el entrenamiento |
| **PCA** | Análisis de componentes principales: reduce el número de características |
| **Plantilla** | Flujo de ejemplo que sirve de punto de partida para un proyecto |
| **Pooling** | Capa de la QCNN que reduce el número de qubits activos |
| **Puerta nativa** | Puerta que un dispositivo ejecuta directamente |
| **QCNN** | Red neuronal convolucional cuántica ([Modelo QCNN](Modelo-QCNN)) |
| **QGD** | Ruta experimental de entrenamiento en la que la actualización de los pesos se hace con un circuito |
| **QML** | Aprendizaje automático cuántico (*Quantum Machine Learning*) |
| **QPU** | Procesador cuántico |
| **Qibo** | Framework de código abierto para computación cuántica; construye y simula los circuitos |
| **Qililab** | Biblioteca para ejecutar circuitos en el hardware de Qilimanjaro |
| **Qubit** | Unidad de información cuántica |
| **Referencia (baseline)** | Modelo clásico simple con el que se compara: clase mayoritaria y regresión logística |
| **Routing** | Inserción de SWAPs para que cada puerta de dos qubits actúe sobre qubits acoplados |
| **Ruido depolarizante** | Modelo de ruido en el que, con probabilidad $p$, el qubit sufre un error de Pauli aleatorio |
| **Runcard** | Archivo de configuración que describe un dispositivo en Qililab |
| **Secuencial (Rotosolve/NFT)** | Optimizador que fija cada peso, uno a uno, en su valor óptimo dado el resto |
| **Semilla** | Número que fija una fuente de aleatoriedad: la partición, la inicialización o la ejecución ([Reproducibilidad](Reproducibilidad)) |
| **Shot** | Una ejecución y medida de un circuito |
| **SPSA** | Optimizador que estima el gradiente con dos evaluaciones, perturbando todos los pesos a la vez |
| **SWAP** | Puerta que intercambia el estado de dos qubits |
| **Transpilación** | Adaptación de un circuito a la conectividad y a las puertas nativas de un dispositivo ([Transpilación](Transpilacion)) |
| **Valor esperado $\langle Z\rangle$** | Media de la medida del qubit de lectura, entre −1 y +1; su signo es la clase predicha |

<!-- Fuentes internas: memory/frontmatter/glossary.tex, páginas de esta wiki -->
