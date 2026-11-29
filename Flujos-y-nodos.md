# Flujos y nodos

_Construir y editar flujos de trabajo._

## Añadir, conectar y desconectar nodos

| Quiero… | Cómo |
|---|---|
| Añadir un nodo | Arrastra su ficha desde la paleta al lienzo, o haz doble clic en la ficha (aparece en el centro de la vista) |
| Conectar dos nodos | Arrastra desde un puerto de **salida** (derecha de un nodo) hasta un puerto de **entrada** (izquierda de otro) |
| Desconectar | Arrastra desde una entrada ya conectada y suelta en vacío |
| Mover nodos | Arrástralos; con la cuadrícula activa se ajustan a ella |
| Renombrar un nodo | Selecciónalo y usa **Editar → Renombrar nodo…** |
| Eliminar | Selecciona nodos o conexiones y pulsa `Supr` |
| Seleccionar todo | **Editar → Seleccionar todo** |

La plataforma **rechaza** las conexiones entre tipos de dato distintos, las que crearían un ciclo y las que conectan una entrada que ya está ocupada. El motivo aparece en la barra de estado.

## Tipos de datos entre nodos

| Tipo | Del nodo | Al nodo |
|---|---|---|
| Conjunto de datos | Dataset | QML |
| Resultado de entrenamiento | QML | Procesado de resultados |
| Informe de evaluación | Procesado de resultados | Resultados |

Una salida puede alimentar **varias** entradas. Por ejemplo, un mismo Dataset puede conectarse a dos nodos QML con modelos u optimizadores distintos, cada uno con su propio procesado y sus resultados, para compararlos en el mismo proyecto.

```
              ┌─▶ QML (Adam) ───────▶ Procesado ──▶ Resultados
Dataset ──────┤
              └─▶ QML (secuencial) ─▶ Procesado ──▶ Resultados
```

## Plantillas

Una **plantilla** es un flujo ya montado que sirve de punto de partida:
- **Nuevo desde plantilla:** menú **Archivo** o página de inicio.
- **Plantilla incluida:** **Clasificación QML** (Dataset → QML → Procesado de resultados → Resultados).
- **Plantillas propias:** cualquier proyecto guardado puede servir como tal. Para que aparezca en la lista, copia su `.qmlflow` en la carpeta de plantillas de la aplicación ([Añadir un nodo o una plantilla](Anadir-un-nodo)).

## Recalcular solo lo que cambia

Cada nodo guarda su resultado en una **caché**, identificada por su tipo, sus parámetros y los de todos los nodos de los que depende.
- Al cambiar un parámetro, solo ese nodo y los que dependen de él vuelven a **Pendiente**.
- **Ejecutar flujo** (`F5`) ejecuta lo pendiente, en orden.
- **Ejecutar nodo**, en la barra del lienzo, ejecuta el nodo seleccionado y lo que necesita, y nada más.

Si un nodo falla, su estado pasa a **Error**, el motivo aparece en el registro y los nodos que dependen de él no se ejecutan. El resto del flujo no se ve afectado.

<!-- Fuentes internas: src/workbench/model/workflow.py, engine.py, src/workbench/view/canvas.py -->
