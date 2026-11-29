# Ejecutar en hardware real

_Llevar un modelo entrenado a un ordenador cuántico real._

> **Estado.** La ruta hacia hardware está preparada y probada **en simulación**: transpilación, ejecución por lotes, mitigación de lectura y adaptador para Qililab. Todavía no se ha validado contra un dispositivo real. Esta página describe el procedimiento; los valores propios de cada dispositivo (runcard, chip, conectividad, límites) los proporciona el proveedor.

## Qué se ejecuta en el dispositivo

El entrenamiento variacional **no exige** entrenar en hardware. El flujo recomendado es:

1. **Entrenar en simulación** y elegir el checkpoint por validación ([Entrenamiento y optimizadores](Entrenamiento-y-optimizadores)).
2. **Inferencia en hardware.** Se ejecuta el circuito del checkpoint con cada ejemplo de validación o test y se mide el qubit de lectura. Así se compara lo que predice el dispositivo con lo que predice la simulación exacta con los mismos pesos.
3. **Entrenamiento en hardware (opcional).** Solo tiene sentido con presupuestos pequeños y con optimizadores que gastan pocos circuitos: SPSA o el secuencial. Consulta su coste antes en [Configurar y ejecutar](Configurar-y-ejecutar), con la estimación de tiempo.

Para pasar al dispositivo, cada circuito se **transpila** a la conectividad y a las puertas nativas del chip ([Transpilación](Transpilacion)) y se ejecuta con un número finito de shots. Los counts vuelven al ordenador, que calcula $\langle Z\rangle$, lo corrige con la **mitigación de lectura** y obtiene las métricas.

## Preparación

Hace falta, del proveedor:
- acceso al sistema y un **runcard**, el archivo que describe el dispositivo;
- el **chip** y sus **qubits físicos**, con el **mapa de acoplamiento**;
- el número máximo de shots y de circuitos por trabajo, y la política de colas;
- la biblioteca cliente: para los sistemas basados en Qililab, el módulo `qililab` instalado en el entorno de ejecución.

> Ni el runcard ni ninguna credencial se guardan en el repositorio. Pásalos por argumento o con variables de entorno (`RUNCARD_BLUE`, `RUNCARD_RED`).

## Procedimiento

Sigue estas fases en orden y no pases a la siguiente sin que la anterior funcione:

| Fase | Qué se ejecuta | Qué se comprueba |
|---|---|---|
| 1. Prueba mínima | Un circuito `X` y una medida en un qubit | Que se obtienen counts y que suman los shots pedidos |
| 2. Dos qubits | Un estado de Bell en una pareja acoplada | La conectividad y la correlación de las medidas |
| 3. Una muestra | El modelo con un ejemplo | La disposición de qubits, las puertas nativas y la comparación con la simulación exacta |
| 4. Inferencia | Toda la partición de test con un checkpoint | Las métricas en bruto y mitigadas |
| 5. Varios checkpoints | Las semillas de un estudio | La dispersión entre semillas en hardware |
| 6. Entrenamiento corto | SPSA o secuencial con presupuesto fijo | Solo después de las fases 1–4 |

**Fases 1 y 2:** sin datos ni modelos.

```powershell
python -B -m experiments.run_qililab_smoke --runcard <runcard> --physical-qubits 0 --shots 100 --operation x --output results/hardware/smoke.json
```

Con `--operation bell` y `--physical-qubits 4,5` se prueba una pareja de qubits.

**Fases 3–5:** inferencia con checkpoints entrenados, que son los `run-*.json` de un lote.

```powershell
python -B -m experiments.run_hardware_inference <run-*.json> `
    --executor qililab --runcard <runcard> --chip-id <chip> --edges "0-1,1-2,2-3" `
    --shots 1000 --splits test --max-samples 1 --output results/hardware/inferencia.json
```

**Argumentos de la inferencia:**

| Argumento | Significado |
|---|---|
| `--executor` | `mock` (simulador que imita un dispositivo) o `qililab` |
| `--edges` o `--topology` + `--device-qubits` | Mapa de acoplamiento real, o uno genérico para el simulador |
| `--shots`, `--calibration-shots` | Shots por circuito y para calibrar la lectura |
| `--splits`, `--max-samples` | Particiones evaluadas y límite de ejemplos (para pruebas) |
| `--basis-gates`, `--max-qubits`, `--max-shots` | Límites declarados del dispositivo, que se validan antes de enviar nada |
| `--noise-1q`, `--noise-2q`, `--readout-p01`, `--readout-p10` | Solo para `mock`: el ruido simulado |

Antes de usar el dispositivo, ejecuta el mismo comando con `--executor mock` para comprobar el flujo completo sin gastar tiempo de máquina.

## Interpretar los resultados

Para cada partición, el JSON de salida da tres versiones de las métricas:
- **`exact`:** la simulación exacta con los mismos pesos, que es la referencia;
- **`raw`:** el dispositivo, tal cual;
- **`mitigated`:** el dispositivo con la mitigación de lectura.

También da el error medio de $\langle Z\rangle$ frente a la simulación exacta, en bruto y mitigado, y los valores por ejemplo.

La **mitigación de lectura** mide antes y después de la inferencia la probabilidad de leer 1 habiendo preparado 0, y la contraria. Con esas probabilidades invierte el error de lectura de cada $\langle Z\rangle$. Corrige la lectura, no el ruido de las puertas.

La salida también registra la disposición de qubits, la profundidad nativa, la calibración y el coste en circuitos y horas.

## Coste

`experiments.estimate_hardware_cost --architecture <arq> --output costes.md --json costes.json` calcula, por arquitectura y topología:
- el tamaño del circuito transpilado;
- los circuitos y shots de escenarios típicos: prueba mínima, inferencia de un conjunto de datos y entrenamientos cortos;
- las horas según dos modelos de tiempo **supuestos**: una cota sin lotes y un supuesto con lotes.

Sustituye esos modelos por los tiempos medidos en cuanto los tengas.

Como orden de magnitud, con el modelo `v1`, la inferencia de test de Iris son unos 250 circuitos. Un entrenamiento con Adam de 100 pasos supera los 200 000, y por eso en hardware se prefieren SPSA o el secuencial.

<!-- Fuentes internas: docs/bsc/README.md, docs/bsc/pilot-execution.md, experiments/run_qililab_smoke.py,
     experiments/run_hardware_inference.py, src/hardware_execution.py, src/qililab_adapter.py,
     docs/bsc/cost-estimates*.md, results/hardware/local-pilot/ -->
