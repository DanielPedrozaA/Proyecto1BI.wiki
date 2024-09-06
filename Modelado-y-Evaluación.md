Como se menciono en la seccion de enfoque analitico se trabajaron tres algoritmos:
* Support Vector Machine
* Regresion Logistica
* Random Forest

## Support Vector Machine (SVM)
El algoritmo SVM funciona para clasificar datos en múltiples clases, incluso cuando estas no son linealmente separables. En nuestro caso, las opiniones relacionadas con los ODS son complejas y pueden no seguir patrones lineales claros. SVM es ideal para esta situaciones, ya que permite encontrar un hiperplano óptimo que separa las clases de manera efectiva, maximizando el margen entre los diferentes grupos.

Además, le permite transformar los datos en un espacio de mayor dimensión donde las clases sean más fáciles de separar. Este aspecto es útil para la clasificacion de texto, donde las palabras y frases pueden tener interacciones complejas. Por estas razones, SVM fue una elección natural para este problema.

Funciona, al buscar la mejor línea o plano que separe las clases de datos de la manera más clara posible, maximizando la distancia entre los puntos más cercanos de cada clase. Si los datos no se pueden separar linealmente, SVM transforma el espacio para hacerlo posible, usando un kernel

## Regresión Logística
La Regresión Logística es un algoritmo de clasificación que es eficiente y fácil de interpretar. Su capacidad para modelar probabilidades y asignar observaciones a clases con base en estas probabilidades lo hace una opción adecuada para problemas de clasificación multiclase, como el que enfrentamos con los ODS.

Este algoritmo es especialmente útil cuando las relaciones entre las características (en este caso, las palabras en los textos) y las clases son principalmente lineales. Aunque puede no ser tan flexible como SVM para manejar relaciones no lineales, su simplicidad y eficiencia lo convierten en una excelente para cualquier problema de clasificación. 

Funciona, ya que asigna una probabilidad a cada clase basándose en las características de los datos. Utiliza una fórmula matemática que transforma la información en probabilidades y luego clasifica la observación en una clase en función de estas probabilidades.

## Random Forest
Random Forest es un algoritmo de ensamblaje que combina múltiples árboles de decisión, lo que le permite capturar relaciones no lineales en los datos de manera robusta. Se eligió este modelo debido a su capacidad para manejar conjuntos de datos con gran cantidad de características (como es el caso con los datos textuales que hemos vectorizado) y su baja susceptibilidad al sobreajuste.

Otra ventaja clave de Random Forest es que proporciona interpretabilidad mediante la importancia de las características. En nuestro caso, esto permite identificar qué palabras o términos son más relevantes para la clasificación de las opiniones, lo que aporta valor adicional al análisis. Por su versatilidad y capacidad para manejar tanto datos lineales como no lineales, Random Forest fue elegido como uno de los modelos principales para este ejercicio.

La forma en la que funciona es que construye muchos árboles de decisión pequeños y toma la decisión final por votación mayoritaria. Al promediar las predicciones de múltiples árboles, mejora la precisión y reduce el riesgo de errores debido a ruido en los datos.