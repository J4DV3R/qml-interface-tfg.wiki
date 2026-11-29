# Proyectos

_Guardar, abrir y trabajar con varios proyectos a la vez._

## Guardar y abrir

| Acción | Cómo |
|---|---|
| Guardar | **Guardar** en la barra superior o `Ctrl+S`; la primera vez pide la ruta |
| Guardar con otro nombre | **Archivo → Guardar como…** o `Ctrl+Mayús+S` |
| Abrir | **Archivo → Abrir…** o `Ctrl+O`; admite varios archivos a la vez |
| Nuevo | `Ctrl+N` (plantilla), **Archivo → Nuevo desde plantilla** o **Archivo → Proyecto vacío** |

Si abres un archivo que ya está abierto, la aplicación cambia a su pestaña en lugar de abrirlo dos veces.

## Formato .qmlflow

Un proyecto es un archivo JSON con extensión `.qmlflow`. Guarda el flujo y sus parámetros, **no** los resultados: al abrirlo, los nodos están pendientes de ejecutar y, con las mismas semillas, producen los mismos resultados. Este es, completo, el de la plantilla «Clasificación QML»:

```json
{
  "format": "qml-workbench-flow",
  "version": 1,
  "name": "Clasificación QML",
  "description": "Flujo principal: dataset → modelo QML → procesado de resultados → resultados. Es una plantilla: los nodos pueden reconfigurarse, añadirse o reconectarse.",
  "nodes": [
    {"id": "dataset", "type": "dataset", "title": null, "position": [0, 0],
     "params": {"source": "iris-binary"}},
    {"id": "qml", "type": "qml", "title": null, "position": [312, 0],
     "params": {"algorithm": "qcnn-variational", "train_percent": 70, "validation_percent": 15,
                "test_percent": 15, "split_seed": 42, "optimizer": "sequential", "max_steps": 20}},
    {"id": "evaluation", "type": "evaluation", "title": null, "position": [624, 0], "params": {}},
    {"id": "results", "type": "results", "title": null, "position": [936, 0], "params": {}}
  ],
  "links": [
    {"id": "l1", "source": ["dataset", "data"], "target": ["qml", "data"]},
    {"id": "l2", "source": ["qml", "result"], "target": ["evaluation", "result"]},
    {"id": "l3", "source": ["evaluation", "report"], "target": ["results", "report"]}
  ]
}
```

Al ser texto, un `.qmlflow` se puede versionar con Git, compartir o revisar. El panel derecho puede mostrar en vivo el contenido del proyecto activo (vista **Proyecto (.qmlflow)**).

## Varios proyectos en pestañas

Cada proyecto abierto tiene su pestaña, con su propio flujo, sus resultados y su registro.
- Cambiar de pestaña cambia todo lo que se ve.
- Puedes ejecutar un proyecto mientras trabajas en otro.
- Clic derecho en una pestaña: **Cerrar**, **Cerrar otros** o **Cerrar todos**.
- Las pestañas se reordenan arrastrándolas.

Es la forma más cómoda de comparar dos configuraciones lado a lado.

## Cambios sin guardar

El nombre de un proyecto con cambios sin guardar lleva un `*` en su pestaña y en el título de la ventana. Si intentas cerrarlo, o cerrar la aplicación, se te pregunta si quieres descartar los cambios. Si hay varios proyectos afectados, aparecen todos en la misma pregunta.

<!-- Fuentes internas: src/workbench/model/workflow.py (to_dict, FORMAT), src/workbench/controller/workspace_controller.py,
     src/workbench/view/main_window.py -->
