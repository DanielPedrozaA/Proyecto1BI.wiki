El equipo recibió un archivo Excel con dos columnas principales: la primera, "textos_espanol", contenía comentarios de personas sobre los Objetivos de Desarrollo Sostenible (ODS) 3, 4 y 5. La segunda columna, "sdg", incluía los valores numéricos que indicaban a cuál objetivo correspondía cada comentario (3: Buena Salud y Bienestar, 4: Educación de Calidad, 5: Igualdad de Género).

## Preparación de los Datos:
Limpieza de Datos: Durante la revisión inicial, se detectaron errores en palabras con caracteres diacríticos y símbolos especiales, los cuales fueron corregidos para asegurar la coherencia en los datos. Además, se reemplazaron símbolos como "%" por la palabra "porciento" para mantener el contexto de los números mencionados en los comentarios.
## Normalización: 
Se eliminaron caracteres ASCII especiales, se convirtieron las palabras a minúsculas y se eliminaron las stopwords (palabras vacías) para mejorar el rendimiento del análisis.
Tokenización, lemmatización y stemming: Se aplicaron técnicas de tokenización, lemmatización y stemming para reducir las palabras a su forma base, lo que mejoró la consistencia de los datos.
## Vectorización de los Datos:
Para preparar los datos para los modelos analíticos, se utilizó la técnica TF-IDF (Term Frequency-Inverse Document Frequency). Esta técnica asigna un peso a las palabras más relevantes en los documentos, facilitando una mejor representación y análisis en el modelo final.