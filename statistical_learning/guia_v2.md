# Guía de la versión 2 (solo para nosotros, no se entrega)

## Qué ha cambiado en `assignment1_v2.Rmd`

Parte de `assignment1.Rmd` con el último commit de Miguel (`b31744f`). Los experimentos son los mismos: misma semilla, mismas grids y mismos modelos.

| Dónde | Cambio |
|:--|:--|
| Todo | Títulos cortos, con la pregunta del enunciado debajo en cursiva |
| 1.1, 1.2 | Texto más corto y fórmula del píxel: j = 28(r-1) + c |
| 1.2, 2.3, 3.2 | Los dígitos ya no salen deformados; figuras con título y etiquetas |
| 2.2 | La tabla del ruido tiene dos columnas más (% de píxeles en 0 y en 255) y se comenta |
| 2.3 | Los histogramas ya no cortan la primera barra |
| 3.1 | Se distinguen los componentes para reducir dimensión y para reconstruir (lo pide el enunciado) |
| 3.3 | **Código nuevo:** comprobación de q alrededor de 400 con ruido bajo |
| 4.2 | Los modelos se entrenan de verdad en el knit (antes `eval=FALSE` y `load`); q* se lee de la tabla de 3.3 |
| 4.3 | **Código nuevo:** tabla con los cuatro pares de dígitos más confundidos |
| 5.2 | **Código nuevo:** cuántos vecinos de kNN cambian con el ruido. Explica por qué PCA no ayuda con ruido bajo |
| 5.4 | Conclusión nueva sobre el recorte; textos más precisos |
| Parte 6 | Tabla de semillas y parámetros, y `sessionInfo()` |
| Apéndice | **Código nuevo:** comprobación de las fórmulas del ruido recortado (Apéndice A del informe) |

## Preguntas probables y respuesta corta

**¿Por qué 10/10/80?**
kNN compara cada imagen nueva con todas las de entrenamiento, y entrenamos en cinco condiciones. Con 6.000 imágenes hay unas 600 por dígito, y las 48.000 de test dan un error estándar de 0,0014 para una accuracy de 0,9.

**¿Por qué no validación cruzada?**
Con tantos datos, un solo conjunto de validación de 6.000 imágenes es suficiente y mucho más barato.

**¿Por qué esos valores de sigma?**
Por comparación con la desviación típica de los píxeles limpios (78,5): un tercio, casi igual y el doble.

**¿Qué implica que la covarianza sea sigma² por la identidad?**
Misma varianza en todos los píxeles, ruido independiente entre píxeles y ninguna dirección preferida.

**¿Qué efecto tiene recortar a [0, 255]?**
En el fondo solo sobrevive el ruido positivo. Con sigma = 150, el ruido real tiene media 42,24 y desviación 87,90, no 0 y 150.

**¿Por qué no escaláis antes de PCA?**
Todos los píxeles tienen las mismas unidades y 113 son constantes en entrenamiento: habría que dividir por cero.

**¿Por qué PCA elimina ruido?**
El dígito se concentra en los primeros componentes y el ruido se reparte por igual entre los 784. Al quedarnos con q, conservamos casi todo el dígito y una parte pequeña del ruido.

**¿Por qué q* baja cuando sube el ruido?**
Un componente compensa solo si aporta más señal que ruido (valor propio mayor que sigma²). Con más ruido, eso lo cumplen menos componentes.

**La regla da 252, 75 y 30, pero vosotros usáis 400, 86 y 43. ¿Por qué?**
La regla supone que entra todo el ruido, y el recorte elimina una parte. Además, nuestra grid solo tiene cinco valores.

**q* = 400 es el extremo de la grid. ¿No habría que probar más?**
Lo comprobamos: el mínimo está cerca de 350 (216,48), casi igual que en 400 (219,08), y a partir de ahí el error sube.

**¿43 componentes es lo mismo que el 80% de la varianza?**
Coincide el número, pero son dos criterios distintos: uno es la varianza explicada y el otro el MSE en validación.

**¿Por qué el árbol sufre más con el ruido?**
Cada pregunta del árbol mira un solo píxel; kNN combina los 784 en una distancia.

**Con ruido bajo el MSE baja un 35% y kNN no mejora. ¿Por qué?**
El 87,7% de los cinco vecinos más cercanos son los mismos que con imágenes limpias, así que PCA casi no tiene nada que arreglar. Con ruido alto solo lo son el 10,4%.

**¿Por qué k sube a 13 con ruido alto?**
Las distancias son menos fiables, y promediar más vecinos lo compensa.

**¿Qué aportan las métricas macro?**
Con ruido alto, kNN predice "1" 11.120 veces cuando hay 5.376 unos. La accuracy no lo muestra; la diferencia entre precision (0,795) y recall (0,733) sí.

**¿Cómo evitáis el data leakage?**
Una sola partición; PCA se ajusta solo con entrenamiento; q*, k y el árbol se eligen con validación; cada modelo elegido se evalúa una vez en test.

## Lo que NO hemos demostrado (mejor no afirmarlo)

- Por qué kNN se va justo hacia el 1 con ruido alto: lo observamos, pero no lo hemos estudiado.
- A partir de qué nivel de ruido compensa PCA: con ruido medio no clasificamos.
- Que q* sea el mejor valor para clasificar: se eligió por MSE.


## Sección 6 completa, para pegar en `assignment1.Rmd`

Va al final del notebook, debajo de `...should distinguish experimental results from their interpretation.`

````markdown
The notebook runs from beginning to end and contains all the code needed to reproduce the results. It only needs the file `MNIST.RData` in the same folder and the packages `MASS`, `class` and `rpart`. The complete run takes about 1.5 hours on our computer, almost all of it in the training of Part 4. The seeds and parameters are:

| Element | Value |
|:--|:--|
| Seed of the data split, the noise, the examples in 2.3 and kNN (random ties) | `100601719` |
| Seed of the representative images in 1.2 | `1006016719` |
| Training / validation / test | 6,000 / 6,000 / 48,000 images (10% / 10% / 80%) |
| Noise levels | $\sigma$ = 25 (low), 75 (medium), 150 (high) |
| Components compared in 3.3 | $q$ = 10, 43, 86, 150, 400 |
| Components used in Part 4 | $q^*$ = 400 (low noise), 43 (high noise) |
| kNN grid | $k$ = 1, 5, 9, 13, 17 |
| Decision tree grid (`minsplit` / `maxdepth` / `cp`) | 2/30/0, 5/30/0.0005, 10/25/0.001, 20/20/0.003, 40/15/0.005 |

**Note on the seeds.** We call `set.seed()` before every random step, and not only once at the beginning. During the development we ran the notebook chunk by chunk, and in this way each chunk gives the same random numbers even if the previous ones have been changed or executed several times. PCA and the decision trees do not need a seed, because they have no random component (in `rpart` we set `xval = 0`, so there is no cross-validation).

```{r}
sessionInfo()
```
````
