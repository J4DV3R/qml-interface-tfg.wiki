# Preguntas frecuentes

_Respuestas cortas a dudas habituales._

## Uso

**¿Por qué no puedo ejecutar un nodo?**
Porque le falta una entrada conectada (estado **Faltan entradas**) o porque tiene un parámetro no válido; el panel de parámetros indica cuál. Consulta [Flujos y nodos](Flujos-y-nodos).

**Si cambio un parámetro, ¿se vuelve a entrenar todo?**
No. Solo se recalculan el nodo cambiado y los que dependen de él; el resto se reutiliza de la caché.

**¿Puedo usar mis propios datos?**
Sí, como CSV con una columna de etiqueta de dos clases y el resto numérico ([Trabajar con datos](Datos)).

**¿Dónde se guardan los archivos exportados?**
En la ruta del nodo Resultados. Si es relativa, se resuelve desde la carpeta en la que se abrió la aplicación; para no dudar, usa una ruta absoluta.

**¿Cuánto va a tardar?**
Selecciona el nodo QML: el panel de configuración estima el tiempo en tu equipo antes de ejecutar. Las simulaciones con ruido son mucho más lentas que las exactas.

**¿Puedo seguir trabajando mientras se entrena?**
Sí. La ejecución va en segundo plano, puedes cancelarla en cualquier momento y puedes abrir y editar otros proyectos en otras pestañas.

## Resultados

**¿Por qué el modelo cuántico no supera a la regresión logística?**
Con 4 características y conjuntos pequeños, un modelo clásico simple es una referencia muy fuerte. Las referencias están en el informe precisamente para que esa comparación sea visible ([Evaluación y métricas](Evaluacion-y-metricas)).

**Con otra semilla de partición el resultado cambia mucho. ¿Es un error?**
No. Con conjuntos pequeños, cada partición pone ejemplos distintos en test. Para comparar configuraciones, repite con varias particiones ([Buenas prácticas](Buenas-practicas)).

**El checkpoint es el paso 0. ¿Qué significa?**
Que ningún paso mejoró la pérdida de validación de los pesos iniciales. Prueba otra tasa de aprendizaje, otro optimizador o más pasos.

**La precisión es 0 y la accuracy 1. ¿Cómo puede ser?**
Pasa cuando la partición evaluada no tiene ejemplos positivos: no hay positivos que acertar y todos los negativos se aciertan. Ocurre sobre todo con muy pocas muestras.

**En otro ordenador el checkpoint sale en otro paso.**
Con otra versión de NumPy, los cálculos pueden diferir en la última cifra decimal. Si dos pasos tienen pérdidas de validación prácticamente iguales, eso basta para elegir uno u otro. Para reproducir exactamente, usa las versiones de `requirements.txt` ([Reproducibilidad](Reproducibilidad)).

## Hardware

**¿Puedo entrenar en un ordenador cuántico desde la aplicación?**
No. La aplicación entrena en simulación. La inferencia y el entrenamiento en hardware se lanzan con los scripts ([Ejecutar en hardware real](Ejecutar-en-hardware-real)).

**¿El modo «Shots + ruido» simula un dispositivo real?**
No uno concreto: es una prueba de sensibilidad con ruido depolarizante y error de lectura. Para un dispositivo, usa sus datos de calibración o ejecuta en él.

**¿Qué necesito para ejecutar en un dispositivo?**
Acceso al proveedor, su runcard, el chip y su mapa de acoplamiento, y su biblioteca cliente. Empieza siempre por la prueba mínima.

## Desarrollo

**¿Por qué `requirements.txt` incluye PyTorch si la aplicación no lo usa?**
Lo usan solo los modelos híbridos heredados, que se conservan para reproducir resultados antiguos. El ejecutable de Windows no lo incluye.

**¿Por qué se mantiene la arquitectura `v1` si ignora una característica?**
Para poder reproducir exactamente los resultados obtenidos con ella. Para trabajo nuevo, usa `v1-param-pool` o `qibo`.

**¿Cómo añado otro modelo?**
Consulta [Añadir un modelo](Anadir-un-modelo). No hace falta tocar la interfaz.

<!-- Fuentes internas: páginas de esta wiki; src/workbench/model/engine.py; src/workbench/model/nodes/results.py -->
