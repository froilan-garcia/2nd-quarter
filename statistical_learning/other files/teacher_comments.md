Efectivamente, de manera usual, para ajustar hiperparámetros lo habitual es usar K-fold CV (esto es particularmente relevante cuando el tamaño del dataset es mediano/estándar, que es lo más habitual). Sin embargo, el dataset de este primer trabajo es **muy grande**, por lo que para este assignment en concreto hay que hacerlo con división básica train/validation/test (eso no significa que no pueda hacerse con k-fold CV, pero no lo recomiendo para el assignment por los tiempos). Esto es así porque aún con esa división se nos quedan bastantes observaciones en cada uno de los subconjuntos (incluido el train), por lo que resulta suficiente (además de aligerar enormemente el coste computacional asociado al tuneo de los hiperparámetros).

Es siguiendo de forma algo subjetiva (ya que no se especifican umbrales) esta tabla de las diapositivas:

| Method | # of trainings | Comput. cost | Recommended use |
| --- | --- | --- | --- |
| Validation set | 1 | Low | Large datasets |
| 5-fold CV | 5 | Medium | General-purpose evaluation |
| 10-fold CV | 10 | High | Smaller datasets |
| LOOCV | $n$ | High | Very small datasets

 |

Te recomendaría que train+validation no suponga más de un 40% de la muestra; si no lo has hecho así desde el inicio (es decir, si tu train es grandecito (> 60% de la muestra)), que uses pocos hiperparámetros para hacer el tuneo (con un par de valores o tres bastaría).

(luego en clase a dicho que para la clasificación un 10% de train, otro 10 de validación y el 80% restante de test; y usar dos o tres hiperparámetros)

Ya me dices si te surgen más dudas :-)