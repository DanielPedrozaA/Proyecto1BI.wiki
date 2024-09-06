# Descripcion de los resultados obtenidos
Los resultados de los modelos analiticos, mostraron metricas de precision, recall y F1-Score con una consistencia alta, esto indica que se logra una clasificacion precisa de las opiniones relacionadas con los Objetivos de Desarollo Sostenible 3,4 y 5. 
Los valores de precision y recall en los tres modelos se acercan al 98% en la mayoria de las clases. Esto, indica que los modelos son altamente efectivos para identificar las opiniiones correctas en cada categoria.

* SVM: Este mostro una precision del 98% en las clases 3 y 4, y del 99% en la clase 5. El recall en todas las clases fue igualmente alto, esto asegura que la mayoria de las opiniones en los datos fueron clasificadas correctamente.

* Regresion Logistica: Este alcanzo resultados similares a los que demostro SVM, teniendo una precision general del 98%, esto implica una muy buena opcion a la hora de realizar la tarea de clasificacion multiclase. El algoritmo se basa en el concepto de margenes y vectores de soporte, este modelado genera la relacion de la clase especifica, permitiendo una mayor interpretabilidad sobre las preopucacioines cambiantes de los ciudadanos en relacion con los ODS.
![Matriz de Confusion SVM](https://cdn.discordapp.com/attachments/938625558382784532/1281754341912350740/wC2ttJMbjDUBQAAAABJRU5ErkJggg.png?ex=66dcde40&is=66db8cc0&hm=730207ebabe9034b1ce6c04eaeb46a78378d79ff0b867be79eda2f55209be1c4&)

![Matriz de Confusion Regresion Logistica](https://cdn.discordapp.com/attachments/938625558382784532/1281754319611236446/Hib5JAAAAAElFTkSuQmCC.png?ex=66dcde3b&is=66db8cbb&hm=bc41c09d7001e4f60dab85d6e8b4501e35498c667a0b92df9c2578430696eefd&)

* Random Forest: Con una precision del 97%, se vio un rendimiento ligeramente inferior a las otros, pero continua mostrando resultados significantes por lo que se puede considerar un modelo fiable. Este permite medir la importancia de las caracreristicas lo que significa que el modelo indica cuales son las palabras o caracteristicas mas relevantes a la hora de clasificar las opioniones.
![Matriz de Confusion Random Forest](https://cdn.discordapp.com/attachments/938625558382784532/1281754292260176005/1LiUQgrhddIAAAAASUVORK5CYII.png?ex=66dcde35&is=66db8cb5&hm=a4d8966d27117ca7235bc86014ae77043cfab3479dfdd8bdb65bd4048d88f9fc&)
# Analisis de las palabras identificadas y estrategias para la organizacion

