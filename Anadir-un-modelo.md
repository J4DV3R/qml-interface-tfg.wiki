# Añadir un modelo

_Incorporar un nuevo algoritmo de QML o una nueva arquitectura._

Hay dos niveles de extensión:
- **Una arquitectura nueva** de un modelo existente, por ejemplo otra QCNN. Reutiliza su simulador, sus optimizadores y su ruta hacia hardware.
- **Un algoritmo nuevo**, otro tipo de modelo de QML. Aparece en el desplegable **Algoritmo** del nodo QML.

En ambos casos, documenta el modelo con la [plantilla de página de modelo](Plantilla-de-modelo) y añádelo al [Catálogo de modelos](Catalogo-de-modelos).

## Una arquitectura nueva de QCNN

Las arquitecturas se describen en `src/qcnn_architectures.py` como **programas de puertas**: una lista de puertas `Gate` con su tipo, sus qubits, la capa, el índice de peso y un coeficiente $\pm 1$. Se agrupan en un `Ansatz` con el número de capas, los pesos por capa, el qubit de lectura y las etiquetas de los pesos.

1. Escribe una función `_build_<nombre>(n_qubits)` que construya el `Ansatz`.
2. Añade el nombre a `ARCHITECTURES` y a `build_ansatz`.
3. Como cada puerta parametrizada es $e^{-i\,\theta P/2}$ con $P$ un producto de Paulis, el parameter-shift, el optimizador secuencial, el simulador por lotes, el circuito Qibo y la transpilación **funcionan sin más cambios**.
4. Añade la arquitectura a las pruebas de `tests/test_qcnn_architectures.py`: la estructura, la equivalencia con Qibo, el cono de luz y el entrenamiento. Añádela también a la prueba de transpilación por arquitectura.
5. Comprueba qué entradas y pesos influyen realmente en la salida:
   ```powershell
   python -B -m experiments.diagnose_light_cone --architecture <nombre>
   ```

Con la arquitectura en `ARCHITECTURES`, el benchmark la acepta con `--architecture`. Para que la aplicación la ofrezca en el parámetro **Arquitectura**, añádela, con su nombre visible, a `ARCHITECTURE_CHOICES` en `src/workbench/model/algorithms/qcnn.py`.

## Un algoritmo nuevo

Un algoritmo es una subclase de `QMLAlgorithm` (`src/workbench/model/algorithms/`) registrada con `@register_algorithm`:

```python
from src.workbench.model.algorithms import FitOutcome, QMLAlgorithm, register_algorithm
from src.workbench.model.parameters import ChoiceParam, IntParam

@register_algorithm
class MiModelo(QMLAlgorithm):
    algorithm_id = "mi-modelo"          # identificador estable (se guarda en los .qmlflow)
    label = "Mi modelo"                 # nombre en el desplegable
    description = "Qué hace, en una frase."
    n_features = 4                      # características que necesita (None = cualquiera)

    def parameter_schema(self, values):
        return [IntParam("max_steps", "Pasos máximos", 50, minimum=1, group="Entrenamiento"),
                ChoiceParam("encoding", "Codificación", "angle",
                            choices=[("angle", "Angular"), ("phase", "Fase")], group="Modelo")]

    def fit(self, splits, params, context):
        # Entrena SOLO con splits.train_* y splits.validation_*; nunca leas splits.test_*.
        ...
        for step in range(params["max_steps"]):
            context.check_cancelled()              # permite cancelar a mitad
            context.progress(step / params["max_steps"], f"paso {step}")
            ...
        return FitOutcome(predict=lambda x: ...,   # salidas reales; el signo es la clase
                          history=[...],          # un registro por paso, con "step" y "validation_loss"
                          checkpoint={"step": ...},
                          model_state={...})
```

Para que se cargue, impórtalo en `_ensure_builtin()` de `algorithms/__init__.py`.

**Qué hace la plataforma, no el algoritmo:**
- la partición y el preprocesado ajustado en train, que reducen a `n_features` características en $[0,1]$;
- la predicción de test **una sola vez**, después de `fit`;
- las métricas, las referencias clásicas, las curvas y el informe;
- el formulario de parámetros, generado a partir de `parameter_schema`.

**Opcional:**
- `cross_validate(values)` para las restricciones entre parámetros;
- `estimate_runtime(n_samples, params)` para que el panel de estimación de tiempo funcione con tu modelo;
- `cost` y `notes` en `FitOutcome` para mostrar el coste en circuitos y avisos en el informe.

<!-- Fuentes internas: src/qcnn_architectures.py, src/workbench/model/algorithms/__init__.py, algorithms/qcnn.py,
     src/workbench/model/nodes/qml.py, tests/test_qcnn_architectures.py -->
