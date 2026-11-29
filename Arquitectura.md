# Arquitectura

_Cómo está organizada la plataforma por dentro._

La plataforma tiene dos niveles:
- **El núcleo** (`src/`): datos, modelos, simuladores, optimizadores, métricas y ejecución en hardware. Es una biblioteca de Python sin interfaz, que usan tanto la aplicación como los scripts de experimentación.
- **La aplicación** (`src/workbench/`): la interfaz gráfica, organizada con el patrón **Modelo-Vista-Controlador (MVC)**. Usa el núcleo; el núcleo no sabe nada de ella.

```
            ┌──────────── Vista (PySide6) ────────────┐
            │  ventana, lienzo, paneles, resultados    │
            └───────▲──────────────────────┬──────────┘
          eventos   │                      │ órdenes
            ┌───────┴──────── Controlador ─▼──────────┐
            │  WorkspaceController · WorkflowController │
            │  (proyectos, ejecución en segundo plano)  │
            └───────▲──────────────────────┬──────────┘
          eventos   │                      │ cambios
            ┌───────┴────────── Modelo ────▼──────────┐
            │  flujo, nodos, parámetros, motor, caché  │
            └──────────────────────┬──────────────────┘
                                   │ usa
            ┌──────────────────────▼──────────────────┐
            │  Núcleo (src/): datos, modelos, métricas │
            └─────────────────────────────────────────┘
```

## Modelo

`src/workbench/model/` no importa Qt y se puede usar sin interfaz.

- **Flujo** (`workflow.py`): los nodos, los enlaces y sus parámetros. Valida que cada enlace una puertos del mismo tipo y que no haya ciclos. Se guarda y se carga como `.qmlflow`.
- **Nodos** (`node.py`, `nodes/`): cada tipo de nodo es un *plugin* con sus puertos de entrada y salida tipados, su esquema de parámetros y su método `run`.
- **Tipos de dato** (`data.py`): lo que viaja por los enlaces, que es un `Dataset`, un `TrainingResult` o un `EvaluationReport`.
- **Parámetros** (`parameters.py`): esquemas declarativos (entero, real, elección, booleano, texto) con límites, ayuda, grupo y visibilidad condicionada. La vista construye los formularios a partir de ellos y el modelo valida con ellos.
- **Algoritmos** (`algorithms/`): los modelos de QML, que se eligen dentro del nodo QML y también son plugins.
- **Motor** (`engine.py`): ejecuta el flujo en orden topológico y guarda en **caché** la salida de cada nodo, bajo una firma que combina su tipo, sus parámetros y las firmas de todo lo que tiene aguas arriba. Cambiar un parámetro invalida exactamente ese nodo y sus descendientes.
- **Preprocesado** (`preprocessing.py`): la partición y el preprocesado del núcleo, más la procedencia y las huellas.

## Controlador

`src/workbench/controller/` tampoco importa Qt.

- **`WorkflowController`**, uno por proyecto, ofrece las órdenes: crear, abrir, guardar, añadir nodos, conectar, cambiar parámetros, ejecutar, cancelar y estimar el tiempo. Ejecuta y estima en **hilos de segundo plano**, y emite eventos como `workflow_changed`, `node_state`, `log`, `run_started`, `run_finished` y `dirty`.
- **`WorkspaceController`** gestiona los proyectos abiertos: abrir, activar, reordenar y cerrar, con eventos `project_added`, `active_changed`, `project_moved` y `project_removed`. También sabe qué proyectos tienen cambios sin guardar.

Los eventos pasan por un *dispatcher*. La vista lo configura para que lleguen al hilo de la interfaz.

## Vista

`src/workbench/view/` es lo único que importa PySide6. Dibuja el estado y traduce las acciones del usuario en órdenes del controlador. Tiene tres reglas:
- **no escribe el modelo** directamente, sino a través del controlador;
- **no lanza hilos**, porque el trabajo en segundo plano es del controlador;
- **no decide reglas por tipo de nodo.** Por ejemplo, pregunta al controlador si un nodo admite estimación de tiempo, en lugar de comprobar si es «el nodo QML».

## Fronteras comprobadas

Estas reglas no son solo una convención: hay pruebas automáticas que analizan el código fuente y fallan si el modelo o el controlador importan Qt o la vista, si el modelo importa el controlador o si la vista escribe el modelo, lanza hilos o compara tipos de nodo. Consulta [Pruebas](Pruebas).

**Consecuencias de este diseño:**
- **Sin vista que tocar:** añadir un nodo, un algoritmo o un parámetro no requiere tocar la vista ([Añadir un nodo](Anadir-un-nodo), [Añadir un modelo](Anadir-un-modelo)).
- **Ejecución sin interfaz:** el mismo flujo se ejecuta con `python -m src.workbench.run` ([Línea de órdenes](Linea-de-ordenes)).
- **Mismos números:** la aplicación y los scripts dan los mismos resultados, porque comparten el núcleo.

<!-- Fuentes internas: src/workbench/model/*, src/workbench/controller/*, src/workbench/view/*,
     tests/test_workbench.py (ArchitectureTests), docs/workbench/README.md -->
