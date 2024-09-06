# Entendimiento del Negocio y Enfoque Analítico

## Problema/Oportunidad del Negocio
El Fondo de Poblaciones de las Naciones Unidas (UNFPA) enfrenta el reto de identificar y abordar los problemas relacionados con los Objetivos de Desarrollo Sostenible (ODS) 3, 4 y 5. Estos ODS están centrados en la salud, educación, y equidad de género, y el UNFPA busca evaluar las opiniones de los ciudadanos sobre estos temas para guiar el desarrollo de políticas públicas efectivas.

La oportunidad radica en utilizar técnicas avanzadas de analítica de textos para extraer información relevante de las opiniones de los ciudadanos, facilitando la toma de decisiones basada en datos. Este enfoque permitirá a las entidades relacionadas con los ODS evaluar problemas clave a nivel local y formular soluciones más precisas y efectivas.

Con esto dicho, se realizan técnicas de analítica de textos para extraer información relevante de las opiniones de los ciudadanos, facilitando la toma de decisiones basada en datos. Este enfoque permitirá a las entidades relacionadas con los ODS evaluar problemas clave a nivel local y formular soluciones más precisas y efectivas.

## Objetivos y Criterios de Éxito
### El principal objetivo de esta etapa del proyecto es desarrollar un modelo analítico que permita:
* Identificar automáticamente las opiniones de los ciudadanos que se relacionan con los ODS 3, 4 y 5.
* Evaluar y entender las problemáticas locales relacionadas con la salud, educación y equidad de género.
* Generar insights accionables para el UNFPA y otras organizaciones involucradas, con el fin de crear estrategias más efectivas y centradas en la mejora de los ODS.

### Los criterios de éxito incluyen:
* La precisión del modelo para clasificar las opiniones correctamente en relación con los ODS seleccionados.
* La utilidad de los resultados obtenidos para las organizaciones beneficiarias, proporcionando datos claros y relevantes a la hora de tomar decisiones.
* La capacidad del modelo para mejorar la formulación de políticas basadas en los datos obtenidos de las opiniones de los ciudadanos.

## Organización y rol que se beneficia
La organización beneficiaria de este proyecto es el Fondo de Poblaciones de las Naciones Unidas (UNFPA). Los beneficiarios dentro del UNFPA incluyen:
* Analistas de politicas, que pueden utilizar los resultados para desarrollar y adoptar políticas públicas
* Directores de proyectos, van a guiar las estrategias a corto y largo plazo basándose en los insights generados por el modelo.

Aparte de esto el modelo le dará información valiosa a otras organizaciones terceras y entidades colaboradoras, ayudando a identificar áreas críticas de los diversos procesos, guiando en acciones concretas en pro de los ODS.

## Impacto en Colombia
El impacto de este proyecto en Colombia será significativo, ya que permitirá a las organizaciones interpretar y utilizar las opiniones de los ciudadanos de manera más eficiente para guiar el desarrollo de políticas públicas. Al relacionar automáticamente las opiniones con los ODS 3, 4 y 5, el modelo ayudará a:
* Identificando áreas críticas en salud, educación y equidad de género. Problemáticas que requieren atención y acción inmediata.
* Promover un desarrollo sostenible al asegurar que las políticas públicas sean tomadas desde un punto de información para focalizar problemas claves identificados por la población.
* Aumentar la efectividad de las intervenciones públicas, esto asegura que los recursos se asignen en áreas que requieren de mayor atención y necesidades, por lo que los resultados tendrán un impacto real en el bienestar de la población.

## Enfoque Analítico
El enfoque que se empleará para abordar el problema es de analítica predictiva, específicamente centrado en la clasificación de texto. La tarea principal consiste en clasificar automáticamente las opiniones de los ciudadanos y relacionarlas con los Objetivos de Desarrollo Sostenible (ODS) 3, 4 y 5, que abarcan temas como la salud, la educación y la equidad de género.

### Categoria de Analisis
Como se menciono previamente la categoria de analisis es predictiva, esto se basa en el hecho de que el objetivo principal es predecir la categoria (ODS) a la que pertenece una opinion o reseña de un contenido textual. Al ser predictivo se identicaran patrones y caracteristicas clave en las opiniones publicas para mejorar la toma de decisiones y politicas publicas. 
### Tarea de Aprendizaje 
La tarea de aprendizaje es de clasificacion supervisada, esto viene del hecho que los modelos aprenden a partir de datos etiquetados, siendo las opiniones categorizadas en ODS 3,4, y 5. Esto se utiliza para predecir la categoria de nuevas opiniones no etiquetadas. 
### Tecnicas y Algoritmos Propuestos
Las tecnicas y algoritmos seleccionados son:
**Support Vector Machine(SVM):** Este es un algoritmo de clasificacion que se utiliza para maximiza el margen entre diferentes clases. En nuestro caso es util ya que maneja bien las clases separables linealmente como aquellas que no lo son.
**Regresion Logistica:** Este algoritmo 
