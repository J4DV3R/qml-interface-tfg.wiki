# Contribuir

_Normas para proponer cambios._

## Flujo de trabajo

1. Crea una rama a partir de `main`.
2. Haz el cambio con sus pruebas ([Pruebas](Pruebas)).
3. Divide el trabajo en **commits coherentes**, uno por cambio lógico, con un mensaje que diga qué cambia y por qué.
4. Abre un *pull request* que explique el cambio y cómo se ha comprobado.

## Normas de código

- **Capas:** respeta las fronteras del patrón MVC ([Arquitectura](Arquitectura)). El modelo y el controlador no importan Qt; la vista no escribe el modelo ni lanza hilos.
- **Imports:** dentro de `src/` son relativos, y los scripts se ejecutan como módulos (`python -m src…`, `python -m experiments…`).
- **Una sola implementación:** las métricas, la partición, el preprocesado y las referencias clásicas viven en el núcleo. No dupliques ese código en la aplicación ni en un script.
- **Dependencias:** las versiones están fijadas en `requirements.txt`. Una dependencia nueva debe justificarse y fijarse.
- **Identificadores estables:** no cambies el `type_id` de un nodo ni el `algorithm_id` de un algoritmo, porque están guardados en los `.qmlflow` de los usuarios.

## Normas experimentales

- **Test:** nada que entrene o elija puede leer la partición de test ([Evaluación y métricas](Evaluacion-y-metricas)).
- **Preprocesado:** todo ajuste se calcula solo con train.
- **Semillas:** las tres se mantienen separadas ([Reproducibilidad](Reproducibilidad)).
- **Resultados:** no se sobrescriben. Los scripts escriben en carpetas nuevas y los resultados guardados no se editan a mano; las tablas y figuras se generan a partir de los JSON.
- **Experimentos fallidos:** si uno falla, se conservan sus registros y resultados parciales.

## Documentación

- Si cambias el comportamiento visible, actualiza la página de la wiki correspondiente.
- Las páginas de esta wiki describen el **producto**: cómo funciona y cómo se usa, no la historia del desarrollo.
- Un modelo nuevo se documenta con la [Plantilla de modelo](Plantilla-de-modelo).

## Secretos

No incluyas en el repositorio runcards, claves, tokens ni datos de acceso a sistemas. Pásalos por argumento o variable de entorno.

<!-- Fuentes internas: AGENTS.md (reglas de edición, experimentales y de seguridad), tests/test_workbench.py -->
