# Ventajas de usar DDL MatrixModG
El **DDL MatrixModG** impacta positivamente en los programas y aplicaciones de espacio usuario que lo utilizan.

* Permite la solución de problemas de concurrencia complejos.
* Mejora significativamente el rendimiento promedio de la capa de aplicación.
* Es una herramienta totalmente independiente del lenguaje de programación a utilizar en la capa de aplicación.
* Posibilita la solución de problemas de concurrencia con múltiples aplicaciones simultáneamente.

Se comprobó a través de pruebas de rendimiento que para programas de C++ el DDL obtiene mejoras significativas para la gestion de RDPG en la capa de aplicación de un 30% en promedio para RDPG pequeñas, medianas y grandes.
<br>

## Mejoras de rendimiento programas c++
### Comparación DDL vs APP operación disparo de transición de RDPG
A través de una prueba de rendimiento se comprobó la respuesta de una aplicación C++ que gestionan las RDPG con ayuda del DDL MatrixmodG y otra aplicación que gestiona las RDPG sin ayuda del DDL.

Las aplicaciones disparan transiciones sensibilizadas de una RDPG de la misma manera y se repite la operación por un numero de muestras significativo para obtener resultados promedios con mayor certeza.

La prueba se realiza para diferentes tamaños de RDPG para verificar las mejoras sobre diferentes tamaños de redes.

Los resultados de la prueba se observan en la figura 3.1.
![Alt text](img/mejora_disparo.png "Mejora en disparo de transición")<p align="center">**Figura 3.1** Mejoras de aplicaciones C++ en operación de disparo de transiciones de una RDPG.</p>




<!-- comentarios

 -->
