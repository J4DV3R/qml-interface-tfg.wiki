# Añadir un nodo

_Crear un nuevo tipo de nodo para los flujos._

Un tipo de nodo es una subclase de `NodeType` (`src/workbench/model/node.py`) registrada con `@register_node`. Al registrarlo aparece en la paleta, se puede usar en plantillas y lo ejecuta el motor, también sin interfaz. **No hace falta tocar la vista.**

## Estructura de un nodo

```python
from src.workbench.model.data import EVALUATION_REPORT
from src.workbench.model.node import NodeType, PortSpec, register_node
from src.workbench.model.parameters import FloatParam

@register_node
class UmbralNode(NodeType):
    type_id = "umbral"                  # identificador estable (se guarda en los .qmlflow)
    title = "Umbral de decisión"        # nombre en la paleta y en el lienzo
    category = "Evaluación"             # grupo de la paleta
    description = "Recalcula las métricas con otro umbral de decisión."
    inputs = (PortSpec("report", EVALUATION_REPORT, "Informe"),)
    outputs = (PortSpec("report", EVALUATION_REPORT, "Informe"),)

    def parameter_schema(self, values=None):
        return [FloatParam("threshold", "Umbral", 0.0, minimum=-1.0, maximum=1.0)]

    def run(self, inputs, params, context):
        report = inputs["report"]
        context.log(f"Umbral {params['threshold']}")
        ...
        return {"report": nuevo_informe}
```

- **Puertos:** cada uno tiene un nombre, un **tipo de dato** y una etiqueta. Solo se pueden unir puertos del mismo tipo. Los tipos actuales son `Dataset`, `TrainingResult` y `EvaluationReport` (`data.py`). Para un tipo nuevo, añade su constante y su etiqueta en `PORT_TYPE_LABELS`.
- **Parámetros:** se declaran con `IntParam`, `FloatParam`, `ChoiceParam`, `BoolParam` o `StringParam`, con `group` para agruparlos y `visible_when` para mostrarlos solo con ciertos valores de otros parámetros. El esquema puede depender de los valores actuales. Las restricciones entre parámetros van en `cross_validate`.
- **`run`:** recibe las entradas, los parámetros ya validados y un `RunContext` con `progress`, `log` y `check_cancelled`. Debe devolver un diccionario con una entrada por puerto de salida, y no debe modificar sus entradas, porque están en la caché.

Para que se cargue, añade el módulo a `src/workbench/model/nodes/__init__.py`.

## Capacidades declarativas

En lugar de que la vista decida por el tipo de nodo, el nodo declara lo que admite:

| Atributo | Efecto |
|---|---|
| `supports_runtime_estimate = True` | El panel de configuración muestra la estimación de tiempo |
| `produces_final_report = True` | Su salida `report` se muestra como informe final al terminar la ejecución |

## Caché y reejecución

El motor guarda la salida del nodo bajo una firma que depende de su tipo, de sus parámetros y de todo lo que tiene aguas arriba. Por eso `run` debe ser **determinista**: con las mismas entradas y parámetros, la misma salida. Si usa números aleatorios, la semilla debe ser un parámetro.

## Añadir una plantilla

Una plantilla es un `.qmlflow` normal ([Proyectos](Proyectos#formato-qmlflow)) guardado en `src/workbench/templates/`. La aplicación lista todos los archivos de esa carpeta y muestra su `name` y su `description` en la página de inicio y en **Archivo → Nuevo desde plantilla**.

1. Monta el flujo en la aplicación y guárdalo.
2. Edita `name` y `description` en el archivo.
3. Cópialo a `src/workbench/templates/<identificador>.qmlflow`. El nombre del archivo, sin la extensión, es el identificador que usa `python -m src.workbench.run --template <identificador>`.

Para el ejecutable de Windows, las plantillas se empaquetan al construirlo, así que hay que reconstruirlo.

## Pruebas

Añade a `tests/test_workbench.py` una prueba que construya un flujo con el nodo y lo ejecute con `Engine` sin interfaz. Las pruebas de arquitectura comprobarán automáticamente que el nodo no importa Qt.

<!-- Fuentes internas: src/workbench/model/node.py, parameters.py, data.py, engine.py, nodes/*.py -->
