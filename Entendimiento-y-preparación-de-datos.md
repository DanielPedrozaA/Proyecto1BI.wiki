Se nos entregó un archivo Excel con dos columnas. La primera columna, llamada "textos_espanol", contiene comentarios en español que las personas han realizado sobre los Objetivos de Desarrollo Sostenible (ODS), específicamente los ODS 3, 4 y 5. La segunda columna, denominada "sdg", contiene valores numéricos entre 3 y 5, que indican a cuál objetivo corresponde cada comentario.

**Los objetivos trabajados son:**

* Buena Salud y Bienestar (3)
* Educación de Calidad (4)
* Igualdad de Género (5)

Al revisar los datos en la columna "textos_espanol", detectamos errores significativos en palabras que contenían caracteres diacríticos, como tildes y la letra "ñ". Estos errores resultaban en la aparición de caracteres extraños, por ejemplo, "comparaciÃ³n" en lugar de "comparación". A continuación, realizamos una búsqueda de valores nulos en los datos, la cual arrojó un 0% de nulos, lo que implica que no había datos faltantes ni vacíos que requirieran manejo adicional.

Posteriormente, verificamos el tipo de datos en ambas columnas. La columna "textos_espanol" fue identificada con el tipo object, mientras que la columna "sdg" fue correctamente detectada como int.

## Preparación de Datos
El proceso de limpieza de datos comenzó reemplazando el símbolo "%" por la palabra "porciento". Esta decisión se tomó debido a la presencia de números en los comentarios que incluían porcentajes, como en el caso específico de "15.3%". Si solo elimináramos el símbolo de porcentaje, se perdería el contexto del número, lo cual afectaría el análisis.

A continuación, se corrigieron los errores de codificación relacionados con los caracteres diacríticos. Esto se logró reemplazando las palabras que contenían estos caracteres extraños por sus equivalentes sin acentos ni tildes (por ejemplo, cambiando "á" por "a", y "ñ" por "n"). Luego, se eliminaron los caracteres ASCII especiales, se convirtieron todas las palabras a minúsculas y se eliminó la puntuación.

Después, se manejaron los números escritos en los textos, convirtiéndolos a su forma textual. Posteriormente, se eliminaron las stopwords (palabras vacías) con el fin de reducir el tamaño de los datos y evitar palabras genéricas que no aportan valor al análisis.

### Tokenización, lemmatización y stemming
El siguiente paso fue realizar la tokenización de las palabras, generando una nueva columna con los tokens resultantes. A continuación, se llevó a cabo la normalización de los datos mediante lemmatización y stemming, lo que permitió reducir las palabras a su forma base. Este proceso mejora la consistencia de los datos y facilita su análisis.Finalmente, se creó una nueva columna con las palabras modificadas tras los procesos de limpieza, tokenización y normalización.

### Vectorización 
Para preparar los datos para el modelo, se utilizó la técnica de vectorización TF-IDF (Term Frequency-Inverse Document Frequency). Esta técnica mide la importancia de una palabra en un documento en relación con el corpus completo. Ayuda a identificar las palabras más relevantes asignando un peso a aquellas que son más importantes, lo que permite una mejor representación y análisis por parte del modelo.