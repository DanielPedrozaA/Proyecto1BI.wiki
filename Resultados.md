# Descripcion de los resultados obtenidos
Los resultados de los modelos analiticos, mostraron metricas de precision, recall y F1-Score con una consistencia alta, esto indica que se logra una clasificacion precisa de las opiniones relacionadas con los Objetivos de Desarollo Sostenible 3,4 y 5. 
Los valores de precision y recall en los tres modelos se acercan al 98% en la mayoria de las clases. Esto, indica que los modelos son altamente efectivos para identificar las opiniiones correctas en cada categoria.

* **Support Vector Machine (SVM)** Este mostro una precision del 98% en las clases 3 y 4, y del 99% en la clase 5. El recall en todas las clases fue igualmente alto, esto asegura que la mayoria de las opiniones en los datos fueron clasificadas correctamente.

![Matriz de Confusion SVM](https://cdn.discordapp.com/attachments/938625558382784532/1281754341912350740/wC2ttJMbjDUBQAAAABJRU5ErkJggg.png?ex=66dcde40&is=66db8cc0&hm=730207ebabe9034b1ce6c04eaeb46a78378d79ff0b867be79eda2f55209be1c4&)

**Que nos dice la matriz de confusion?**

La matriz de confusión para el modelo Support Vector Machine (SVM) nos muestra que, de los 372 ejemplos que pertenecen a la clase 3 (Buena Salud y Bienestar), 367 fueron correctamente clasificados, mientras que 3 fueron incorrectamente clasificados como clase 4 y 2 como clase 5. En el caso de la clase 4 (Educación de Calidad), de 402 ejemplos, 394 fueron clasificados correctamente, con 4 clasificaciones erróneas como clase 3 y 4 como clase 5. Finalmente, para la clase 5 (Igualdad de Género), de 441 ejemplos, 433 fueron correctamente clasificados, mientras que 6 fueron clasificados como clase 4 y 2 como clase 3. 

* **Regresion Logistica:** Este alcanzo resultados similares a los que demostro SVM, teniendo una precision general del 98%, esto implica una muy buena opcion a la hora de realizar la tarea de clasificacion multiclase. El algoritmo se basa en el concepto de margenes y vectores de soporte, este modelado genera la relacion de la clase especifica, permitiendo una mayor interpretabilidad sobre las preopucacioines cambiantes de los ciudadanos en relacion con los ODS.


![Matriz de Confusion Regresion Logistica](https://cdn.discordapp.com/attachments/938625558382784532/1281754319611236446/Hib5JAAAAAElFTkSuQmCC.png?ex=66dcde3b&is=66db8cbb&hm=bc41c09d7001e4f60dab85d6e8b4501e35498c667a0b92df9c2578430696eefd&)

**Que nos dice la matriz de confusion?**

La matriz de confusión para el modelo de Regresión Logística nos muestra que para la clase 3 (Buena Salud y Bienestar), de 372 ejemplos, 366 fueron correctamente clasificados, mientras que 4 fueron incorrectamente clasificados como clase 4 y 2 como clase 5. En la clase 4 (Educación de Calidad), de 402 ejemplos, 394 fueron clasificados correctamente, con 4 errores al ser clasificados como clase 3 y 4 como clase 5. Finalmente, para la clase 5 (Igualdad de Género), de 441 ejemplos, 432 fueron clasificados correctamente, mientras que 6 fueron clasificados erróneamente como clase 4 y 3 como clase 3. 



* **Random Forest:** Con una precision del 97%, se vio un rendimiento ligeramente inferior a las otros, pero continua mostrando resultados significantes por lo que se puede considerar un modelo fiable. Este permite medir la importancia de las caracreristicas lo que significa que el modelo indica cuales son las palabras o caracteristicas mas relevantes a la hora de clasificar las opioniones.


![Matriz de Confusion Random Forest](https://cdn.discordapp.com/attachments/938625558382784532/1281754292260176005/1LiUQgrhddIAAAAASUVORK5CYII.png?ex=66dcde35&is=66db8cb5&hm=a4d8966d27117ca7235bc86014ae77043cfab3479dfdd8bdb65bd4048d88f9fc&)

**Que nos dice la matriz de confusion?**

La matriz de confusión para el modelo de Regresión Logística nos muestra que para la clase 3 (Buena Salud y Bienestar), de 372 ejemplos, 362 fueron correctamente clasificados, mientras que 5 fueron clasificados incorrectamente como clase 4 y 5 como clase 5. Para la clase 4 (Educación de Calidad), de 402 ejemplos, 391 fueron clasificados correctamente, con 6 errores como clase 3 y 5 como clase 5. Finalmente, para la clase 5 (Igualdad de Género), de 441 ejemplos, 428 fueron correctamente clasificados, mientras que 9 fueron clasificados como clase 4 y 4 como clase 3.

# Analisis de las palabras identificadas y estrategias para la organizacion

A partir de los gráficos que muestran las 20 palabras más utilizadas en los comentarios relacionados con los ODS 3 (Buena Salud y Bienestar), ODS 4 (Educación de Calidad) y ODS 5 (Igualdad de Género), se pueden extraer insights valiosos que orienten a la organización en el diseño de estrategias focalizadas y efectivas para abordar las preocupaciones de los ciudadanos.



## ODS 3 (Buena Salud y Bienestar)
En el gráfico del ODS 3, destacan términos como "salud", "atención", "servicios", "pacientes" y "mental", lo que indica que las preocupaciones principales giran en torno a la calidad de los servicios de atención sanitaria, el acceso a la salud mental y la atención a los pacientes. Palabras como "países" y "sistema" también sugieren comparaciones con los servicios de salud en otros lugares y cómo se percibe la calidad del sistema de salud en general.

![Top 20 SBG](https://cdn.discordapp.com/attachments/938625558382784532/1281760634354270230/file-WFIqEMqSpcYKcpNfVsyD3apa.png?ex=66dce41d&is=66db929d&hm=c60346f9183ed2881ae17d681d5384378270ae139de7ce80d8dc79e9a8b19f4d&)

### Estrategias para la Organización:

* Mejorar los servicios de atención sanitaria: El foco en "atención" y "servicios" indica la necesidad de mejorar la eficiencia y calidad en la prestación de servicios médicos, incluyendo la atención a la salud mental, que es otra preocupación frecuente.

* Fortalecer los sistemas de salud pública: La mención del "sistema" y "países" sugiere la necesidad de crear políticas que fortalezcan el sistema de salud local en comparación con estándares internacionales.

## ODS 4 (Educación de Calidad)
Las palabras más recurrentes en el gráfico del ODS 4 incluyen "educación", "estudiantes", "escuelas" y "docentes", lo que indica que las preocupaciones giran en torno a la infraestructura educativa, el acceso a una educación de calidad y la capacitación de los docentes. Términos como "evaluación" y "OCDE" reflejan un interés en mejorar la evaluación educativa en comparación con estándares globales.

![Top 20 ODS 4](https://cdn.discordapp.com/attachments/938625558382784532/1281761207551918111/file-JSBSDSsuPsvqDDVUpxbCrTLh.png?ex=66dce4a5&is=66db9325&hm=39dfea1ae0ced7d9fced25ae4b3167532e2738bfbec544e1193f5a74f5b2ab56&)

### Estrategias para la Organización:

* Mejorar la infraestructura educativa y el acceso a escuelas para asegurar que más estudiantes puedan beneficiarse de un entorno adecuado para el aprendizaje.

* Fortalecer la capacitación de docentes y mejorar los métodos de evaluación educativa, asegurando que el sistema se alinee con las mejores prácticas internacionales.

## ODS 5 (Igualdad de Género)
En el gráfico del ODS 5, términos como "mujeres", "género", "igualdad", "hombres", "violencia" y "trabajo" destacan como las principales preocupaciones. Esto refleja que la equidad de género, la lucha contra la violencia de género y la igualdad laboral son temas prioritarios para los ciudadanos.

![Top 20 ODS 5](https://cdn.discordapp.com/attachments/938625558382784532/1281762203812499469/file-rMkLzAgT06rVEqstHAc2RyTT.png?ex=66dce593&is=66db9413&hm=b85e59d0e94db1bfc82f9b3d4cf452da221d4981e3af1f2deaf74cc7e193a850&)

### Estrategias para la Organización:

* Promover políticas contra la violencia de género y fortalecer las leyes que protegen a las mujeres, dado que "violencia" es una de las preocupaciones clave.

* Fomentar la igualdad laboral entre hombres y mujeres mediante la creación de programas que promuevan la igualdad de oportunidades en el trabajo y en otras esferas sociales.

