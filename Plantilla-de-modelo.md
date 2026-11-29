# Plantilla de página de modelo

_Estructura común que debe seguir la página de cada modelo nuevo._

Copia este esqueleto en una página nueva (`Modelo-<Nombre>.md`), rellena cada apartado y añade el modelo a la tabla del [Catálogo de modelos](Catalogo-de-modelos) y a la barra lateral. La página de la [QCNN](Modelo-QCNN) es un ejemplo completo.

```markdown
# Modelo: <nombre completo> (<sigla>)

_Una frase: qué es y para qué sirve._

| | |
|---|---|
| **Algoritmo en la aplicación** | <label del algoritmo> |
| **Tarea** | <clasificación binaria, …> |
| **Entradas** | <número de características, rango, preprocesado> |
| **Variantes** | <lista, o «ninguna»> |
| **Salida** | <observable medido y cómo se convierte en predicción> |

## Idea
<La intuición del modelo en dos o tres párrafos, con un esquema del circuito.>

## Variantes
<Una subsección por variante: puertas, pesos, qubit de lectura.>

## Parámetros configurables
<Tabla por grupo del formulario: nombre en la interfaz, significado y valor por defecto.>

## Coste
<Circuitos por ejemplo y paso con cada optimizador; recursos tras transpilar.>

## Comportamiento esperado
<Resultados con protocolo (particiones, semillas) y su dispersión; enlace a los JSON.
 Si aún no se ha evaluado, dilo.>

## Limitaciones
<Qué no hace, supuestos, sensibilidad al ruido.>

## Referencias
<Artículos o documentación de origen, con DOI o arXiv.>
```

**Normas:**
- Las cifras de comportamiento se toman de resultados guardados, con su protocolo y su dispersión. No se escriben de memoria.
- Si una variante no se ha evaluado, la página lo dice.
- Los nombres de parámetros son los que muestra la interfaz.

<!-- Fuentes internas: Modelo-QCNN.md como referencia -->
