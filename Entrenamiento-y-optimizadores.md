# Entrenamiento y optimizadores

_Cómo aprende un modelo variacional y qué optimizador elegir._

## Función de pérdida

Para cada ejemplo, el modelo produce $f_\theta(x) = \langle Z\rangle \in [-1,1]$, y la etiqueta es $y \in \{-1, +1\}$. La pérdida es el **error cuadrático medio** sobre los $N$ ejemplos de entrenamiento:

$$L(\theta) = \frac{1}{N}\sum_{i=1}^{N} \big(f_\theta(x_i) - y_i\big)^2 .$$

La clase predicha es el signo de $f_\theta(x)$. Entrenar es buscar los pesos $\theta$ que minimizan $L$.

## Gradientes en circuitos: parameter-shift

En una red neuronal clásica el gradiente se calcula con *backpropagation*. En un circuito cuántico, en cambio, solo se observan los resultados de medir. La **regla de parameter-shift** obtiene la derivada **exacta** respecto al ángulo de una rotación ejecutando el circuito dos veces, con el ángulo desplazado $\pm\pi/2$:

$$\frac{\partial \langle Z\rangle}{\partial \theta} = \frac{\langle Z\rangle_{\theta + \pi/2} - \langle Z\rangle_{\theta - \pi/2}}{2}.$$

Cuando un mismo peso aparece en varias puertas, por ejemplo un filtro compartido, se suma la contribución de cada aparición. **Consecuencia práctica:** el coste de un gradiente crece con el número de apariciones de pesos. Es el principal cuello de botella del entrenamiento, y por eso la plataforma cuenta el coste en **circuitos ejecutados**.

## Optimizadores: GD, Adam, SPSA y secuencial

| Optimizador | Cómo actualiza los pesos | Circuitos por ejemplo y paso | Hiperparámetros (valor por defecto) |
|---|---|---|---|
| **Descenso de gradiente (GD)** | $\theta \leftarrow \theta - \eta\,\nabla L$ con gradiente parameter-shift | $1 + 2\times$(apariciones de pesos) | Tasa de aprendizaje $\eta$ (0,5) |
| **Adam** | Gradiente con momentos adaptativos (Kingma y Ba, 2015) | Igual que GD | $\eta$ (0,1); $\beta_1=0{,}9$, $\beta_2=0{,}999$, $\epsilon=10^{-8}$ |
| **SPSA** | Estima el gradiente perturbando **todos** los pesos a la vez en una dirección aleatoria $\pm1$ (Spall, 1992) | 2, sea cual sea el número de pesos | Ganancia $a$ (1,6), perturbación $c$ (0,1), estabilidad $A$ (6); exponentes 0,602 y 0,101 |
| **Secuencial** (tipo Rotosolve/NFT) | Optimiza los pesos de uno en uno: como la pérdida depende de cada peso como un polinomio trigonométrico, la reconstruye exactamente con $2d+1$ evaluaciones ($d$ = apariciones del peso) y salta al mínimo, buscado en una rejilla | $\sum (2d+1)$ por barrido | Puntos de rejilla (2048) |

En el secuencial, un «paso» es un barrido completo por todos los pesos.

**Cómo elegir:**
- **Secuencial**, para empezar. En los estudios hechos con la plataforma alcanzó la misma accuracy que Adam con entre 3 y 9 veces menos circuitos, y no tiene tasa de aprendizaje que ajustar.
- **Adam**, como referencia robusta cuando el número de pesos es moderado.
- **SPSA**, cuando el coste por paso manda (por ejemplo, en hardware real con muchos pesos). Es mucho más barato por paso, pero más ruidoso y sensible a sus hiperparámetros.
- **GD**, como referencia didáctica.

## Selección del modelo (checkpoint)

El entrenamiento no se queda con los pesos del último paso. En cada paso, **incluido el paso 0** (los pesos iniciales), se mide la pérdida en validación, y se conserva el **checkpoint** con la menor. Así:
- un entrenamiento que empeora al final no penaliza el resultado;
- test no interviene en la elección.

Con **patience** = $P$, el entrenamiento se detiene si la pérdida de validación no mejora durante $P$ pasos seguidos, lo que ahorra circuitos.

> Si varios pasos tienen pérdidas de validación prácticamente iguales, el elegido puede cambiar entre versiones de NumPy, porque el desempate depende de la última cifra decimal. Las métricas del modelo no cambian; consulta [Reproducibilidad](Reproducibilidad).

## Coste en circuitos

El historial de cada entrenamiento registra los **circuitos de optimización** acumulados. Es la medida de coste comparable entre optimizadores y la que determina el tiempo en un procesador real ([Backends de ejecución](Backends)). Antes de ejecutar, la aplicación estima el tiempo y los circuitos ([Configurar y ejecutar un modelo](Configurar-y-ejecutar)).

## Actualización cuántica de pesos (QGD, opcional)

La plataforma incluye una forma alternativa de entrenar, el **descenso de gradiente cuántico discreto (QGD)**, que lleva la actualización de los pesos al propio circuito:
- los pesos y los gradientes se representan como registros discretos de $b$ bits;
- la actualización es una suma modular reversible que se ejecuta como circuito y se mide;
- la preparación de los registros, la decodificación de las medidas y el control del bucle siguen siendo clásicos.

Es una vía experimental, disponible desde la línea de órdenes (`experiments/run_quantum_training.py`, [Línea de órdenes](Linea-de-ordenes)), no en la aplicación. **Ojo con la configuración:** con pocos bits o una tasa de aprendizaje pequeña, el desplazamiento entero puede ser cero para todos los gradientes y los pesos no se mueven. El programa avisa de esas configuraciones estáticas.

## Para saber más

- K. Mitarai, M. Negoro, M. Kitagawa y K. Fujii, «Quantum circuit learning», *Phys. Rev. A* 98, 032309 (2018), arXiv:[1803.00745](https://arxiv.org/abs/1803.00745): modelos variacionales y gradientes por desplazamiento de parámetros.
- D. P. Kingma y J. Ba, «Adam: A method for stochastic optimization», ICLR 2015, arXiv:[1412.6980](https://arxiv.org/abs/1412.6980).
- J. C. Spall, «Multivariate stochastic approximation using a simultaneous perturbation gradient approximation», *IEEE Transactions on Automatic Control* 37(3), 1992.

<!-- Fuentes internas: src/variational_training.py (VariationalTrainingConfig, _sequential_sweep),
     src/workbench/model/algorithms/qcnn.py, src/quantum_update.py, src/quantum_training.py,
     results/variational/C-partitions (O4: secuencial 3,2-9,4 veces menos circuitos) -->
