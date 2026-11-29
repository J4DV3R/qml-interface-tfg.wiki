# La interfaz

_Recorrido por la ventana: barra superior, pestañas, paleta, lienzo, parámetros y paneles._

![Ventana principal con un proyecto abierto](images/parametros-y-estimacion.png)

## Página de inicio

Si no hay ningún proyecto abierto, la zona central muestra la **página de inicio**, con tres accesos:
- **Nuevo desde «Clasificación QML»:** la plantilla con el flujo completo, lista para ejecutar.
- **Proyecto vacío:** un lienzo en blanco con el nombre que elijas.
- **Abrir proyecto…:** uno o varios archivos `.qmlflow`.

Debajo están las plantillas disponibles y los atajos de teclado.

![Página de inicio](images/pagina-de-inicio.png)

## Barra superior y pestañas

- **Barra superior:** el nombre del proyecto activo (con `*` si tiene cambios sin guardar), los menús **Archivo**, **Editar**, **Ver** y **Ayuda**, el botón **Guardar** y el botón principal **Ejecutar flujo**. Durante una ejecución, este botón pasa a **Cancelar** y, mientras se detiene, a **Deteniendo…**.
- **Barra de proyectos:** una pestaña por proyecto abierto. El botón **+** crea un proyecto desde la plantilla. Con clic derecho en una pestaña puedes cerrarla, cerrar las demás o cerrarlas todas. Las pestañas se pueden reordenar arrastrándolas.

## Lienzo y paleta de nodos

- **Paleta («Nodos», a la izquierda):** las fichas de los tipos de nodo, agrupadas por categoría (Datos, Modelos, Evaluación, Salida) y con un buscador. Para añadir un nodo, arrastra su ficha al lienzo o haz doble clic en ella.
- **Lienzo:** el flujo del proyecto. Cada nodo muestra su título, sus puertos y su estado. Las conexiones se dibujan arrastrando de una salida a una entrada ([Flujos y nodos](Flujos-y-nodos)).
- **Barra del lienzo:**

  | Botón | Acción |
  |---|---|
  | Ajustar | Encuadra todo el flujo (`Ctrl+0`) |
  | Lupas | Alejar o acercar (también `Ctrl` + rueda) |
  | Ejecutar nodo | Ejecuta el nodo seleccionado y lo que necesita |
  | Eliminar | Borra los nodos o conexiones seleccionados (`Supr`) |
  | Cuadrícula | Muestra u oculta la cuadrícula y el ajuste a ella |

## Panel de parámetros

El panel derecho tiene dos vistas, que se eligen en su cabecera:
- **Parámetros:** el formulario del nodo seleccionado, generado a partir de sus parámetros y agrupado por secciones.
  - Los cambios válidos se aplican **al momento**.
  - Si un valor no es válido, el error aparece en el propio formulario y no se aplica.
  - **Valores por defecto** restablece el nodo.
  - En el nodo QML, debajo del formulario aparece el recuadro **Tiempo estimado** ([Configurar y ejecutar un modelo](Configurar-y-ejecutar)).
- **Proyecto (.qmlflow):** el contenido del archivo del proyecto, actualizado en vivo.

## Paneles de resultados

Los dos paneles inferiores muestran el informe del último resultado: el de la última ejecución o el del nodo seleccionado.
- **Izquierdo:** accuracy por partición, comparada con las referencias, o la tabla de métricas.
- **Derecho:** curvas de entrenamiento, matriz de confusión o el registro de la ejecución.

Cada panel tiene un selector en su cabecera. **Limpiar**, o el clic derecho, vacía las gráficas sin borrar los resultados, que siguen en caché. Haz doble clic en el nodo **Resultados** para abrir el informe completo en una ventana aparte ([Resultados y exportación](Resultados-y-exportacion)).

## Atajos de teclado

| Atajo | Acción |
|---|---|
| `Ctrl+N` | Nuevo proyecto desde la plantilla |
| `Ctrl+O` | Abrir proyectos |
| `Ctrl+S` / `Ctrl+Mayús+S` | Guardar / Guardar como |
| `Ctrl+W` | Cerrar el proyecto activo |
| `F5` | Ejecutar el flujo |
| `Esc` | Cancelar la ejecución |
| `Supr` | Eliminar la selección |
| `Ctrl+0` | Ajustar el flujo a la vista |
| `Ctrl+1` … `Ctrl+4` | Mostrar u ocultar los paneles: nodos, parámetros, resultados izquierdo, resultados derecho |

En **Ver** puedes además elegir el contenido de cada panel, restablecer la disposición y limpiar las métricas y gráficas. **Ayuda → Cómo se usa** resume el manejo básico.

## Temas claro y oscuro

El selector de la esquina inferior derecha, o el menú **Ver**, cambia entre el tema oscuro y el claro. Las gráficas se adaptan al tema.

![Tema claro](images/tema-claro.png)

<!-- Fuentes internas: src/workbench/view/main_window.py, panels.py, settings.py, canvas.py -->
