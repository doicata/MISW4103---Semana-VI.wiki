| Pros |
|------|
| **Simple de comparación de imágenes:** La comparación de imágenes con PixelMatch es extremadamente simple. Utiliza una única función con parámetros predefinidos, lo que permite realizar la comparación de imágenes de manera rápida. |
| **Eficiente de ejecución:** La ejecución de las comparaciones de imágenes se realizó sin demoras significativas, garantizando que el proceso fuera ágil teniendo en cuenta la cantidad de escenarios de prueba. |
| **Detección de diferencias en la GUI:** Al realizar comparaciones con PixelMatch, los resultados resaltan las áreas modificadas, lo que facilita la identificación de diferencias visuales. Esto es particularmente útil para verificar si un cambio en la interfaz de usuario ha afectado de manera inesperada su apariencia. |
| **Umbrales de Parámetros:** PixelMatch permite ajustar el umbral de comparación (threshold) entre las imágenes, lo que ofrece la posibilidad de modificar la sensibilidad en la detección de diferencias. Este ajuste permite una evaluación más detallada y precisa de las diferencias, adaptándose a las necesidades específicas de la prueba. |
| **Resultado de la comparación:** PixelMatch no solo genera una imagen que resalta las diferencias entre las imágenes comparadas, sino que también proporciona la cantidad exacta de píxeles que varían entre ellas. Esto permite calcular el porcentaje de diferencia, lo que facilita el análisis visual de la interfaz. |


| Cons |
|------|
| **Imagen resultante:** Aunque la imagen generada por PixelMatch muestra las diferencias entre las imágenes, la superposición de las variaciones puede volverse visualmente abrumadora cuando la comparación incluye muchas diferencias. Esto hace que la interpretación de los resultados sea más compleja y dificulte la visualización clara de los cambios en áreas con muchas diferencias. |
