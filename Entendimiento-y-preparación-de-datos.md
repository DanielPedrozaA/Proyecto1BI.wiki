Se nos entregó un archivo Excel con dos columnas. La primera columna, llamada "textos_espanol", contiene comentarios en español que las personas han realizado sobre los Objetivos de Desarrollo Sostenible (ODS), específicamente los ODS 3, 4 y 5. La segunda columna, denominada "sdg", contiene valores numéricos entre 3 y 5, que indican a cuál objetivo corresponde cada comentario.

**Los objetivos trabajados son:**

* Buena Salud y Bienestar (3)
* Educación de Calidad (4)
* Igualdad de Género (5)

Al revisar los datos en la columna "textos_espanol", detectamos errores significativos en palabras que contenían caracteres diacríticos, como tildes y la letra "ñ". Estos errores resultaban en la aparición de caracteres extraños, por ejemplo, "comparaciÃ³n" en lugar de "comparación". A continuación, realizamos una búsqueda de valores nulos en los datos, la cual arrojó un 0% de nulos, lo que implica que no había datos faltantes ni vacíos que requirieran manejo adicional.

Posteriormente, verificamos el tipo de datos en ambas columnas. La columna "textos_espanol" fue identificada con el tipo object, mientras que la columna "sdg" fue correctamente detectada como int.


 