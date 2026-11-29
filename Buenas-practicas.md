# Buenas prácticas experimentales

_Cómo diseñar un experimento cuyas conclusiones se sostengan._

La plataforma evita los errores mecánicos: fugas de información, elegir con test o evaluar test varias veces ([Evaluación y métricas](Evaluacion-y-metricas)). Lo que no puede evitar es un **mal diseño**, como probar muchas cosas y quedarse con la que mejor sale. Esta página resume el protocolo recomendado.

## Ajuste sin test

Separa el trabajo en dos fases:

1. **Ajuste (exploración).** Prueba arquitecturas, codificaciones, optimizadores e hiperparámetros, y compáralos **solo por validación**: la pérdida y la accuracy de validación del informe. En esta fase, ignora test.
2. **Confirmación.** Fija la configuración elegida y ejecútala **una vez** con semillas nuevas. Solo ahora se mira test.

Si después de mirar test cambias algo y vuelves a mirar, test ha dejado de ser una medida honesta: has convertido test en una segunda validación.

## Varias semillas y particiones

Un solo entrenamiento no basta para comparar:
- **Semillas de inicialización:** repite con al menos 5–8 semillas distintas, porque cada una parte de pesos distintos.
- **Particiones:** repite con varias **semillas de partición**. En conjuntos pequeños, una partición concreta puede favorecer a un modelo; en los estudios hechos con la plataforma, una sola partición hizo parecer a la QCNN mejor de lo que era.
- **Diferencias pareadas:** compara las configuraciones sobre las mismas particiones y semillas, para que la diferencia no dependa del reparto.
- **Qué informar:** la media, la desviación y un intervalo de confianza, por ejemplo por *bootstrap*, no solo la media.

Para hacerlo de forma sistemática, usa [Experimentos por lotes](Experimentos-por-lotes).

## Pre-registro

Antes de una fase de confirmación, **escribe** qué vas a hacer y guárdalo junto a los resultados, por ejemplo en el README de la carpeta del experimento:
- las configuraciones y sus hiperparámetros, ya fijados;
- las particiones y semillas;
- la métrica principal y la comparación principal;
- cómo vas a analizar los resultados y qué consideras una diferencia.

Así se distingue lo que se quería comprobar de lo que se encontró por el camino.

## Comparaciones múltiples

Si comparas muchas parejas de configuraciones, alguna saldrá «significativa» por azar. Corrige los valores $p$, por ejemplo con el método de **Holm**, que es el que aplica el análisis por particiones de la plataforma, y distingue la comparación principal de las exploratorias.

## Qué no concluir

- **Una diferencia de una o dos muestras de test** no es un resultado; con 15 ejemplos, cada uno vale casi 7 puntos de accuracy.
- **«El modelo cuántico es mejor»** solo si lo es frente a referencias clásicas razonables y con varias particiones.
- **Lo que no se ha ejecutado:** los resultados de simulación no son resultados de hardware, ni el ruido simulado es el de un dispositivo concreto.
- **Más allá de los datos:** lo que vale para Iris o Breast Cancer con 4 características no tiene por qué valer para otros datos.

<!-- Fuentes internas: docs/experimental-protocol.md, experiments/analyze_partitions.py (Holm),
     results/variational/*/README.md (pre-registros de las fases B y C) -->
