# Ventajas de usar DDL MatrixModG
El **DDL MatrixModG** impacta positivamente en los programas y aplicaciones de espacio usuario que lo utilizan.

* Permite la solución de problemas de concurrencia complejos.
* Mejora significativa del rendimiento promedio de programas y aplicaciones en la gestion de RDPG.
* Es una herramienta totalmente independiente del lenguaje de programación a utilizar en la capa de aplicación.
* Posibilita la solución de problemas de concurrencia con múltiples aplicaciones simultáneamente.

Se comprobó a través de pruebas de rendimiento que para programas de C++ el DDL obtiene mejoras significativas para la gestion de RDPG en la capa de aplicación de un 30% en promedio para RDPG pequeñas, medianas y grandes.
<br><br>

## Mejoras de rendimiento programas c++
### Comparación DDL vs APP en operación de disparo de transición de RDPG
A través de una prueba de rendimiento se comprobó la respuesta de una aplicación C++ que gestionan las RDPG con ayuda del DDL MatrixmodG y otra aplicación que gestiona las RDPG sin ayuda del DDL.

Las aplicaciones disparan transiciones sensibilizadas de una RDPG de la misma manera y se repite la operación por un numero de muestras significativo para obtener resultados promedios con mayor certeza.

La prueba se realiza para diferentes tamaños de RDPG para verificar las mejoras sobre diferentes tamaños de redes.

Los resultados de la prueba se observan en la figura 3.1.
![Alt text](img/mejora_disparo.png "Mejora en disparo de transición")<p align="center">**Figura 3.1** Mejoras de aplicaciones C++ en operación de disparo de transiciones de una RDPG.</p>
Se puede observar una mejora significativa promedio del 45% a favor de las aplicaciones que gestionan las RDPG con ayuda del DDL MatrixmodG.

<br><br>

### Comparación DDL vs APP en operación de obtención de estado completo de RDPG
La obtención del estado completo de una RDPG es el conocimiento de todos sus componentes vectores y matrices.

De la misma manera que la prueba anterior se realizo la  prueba de rendimiento, en donde las aplicaciones en este caso, obtienen el estado completo de la RDPG para mostrarlo por la salida estándar o guardarlo.

Los resultados de la prueba se observan en la figura 3.2.   
![Alt text](img/mejora_componentes.png "Mejora en obtencion de estado completo de RDPG")<p align="center">**Figura 3.2** Mejoras de aplicaciones C++ en la obtencion del estado completo de los componentes de una RDPG.</p>

Los resultados muestran una mejora significativa del 60% promedio para las aplicaciones que hacen uso del DDL MatrixmodG.
<br><br>


### Comparación DDL vs APP en ejecución de caso de aplicación con 5 hilos concurrentes
Utilizando el DDL MatrixmodG de manera general, es decir para todas las operaciones disponibles, se realizo una prueba de rendimiento entre una APP C++ que usan el DDL y otra App C++ que no lo utiliza, como las pruebas anteriores.

La prueba ejecuta el control de una RDPG mediana que simula un procesador dual-core. La RDPG se ejecuta con 5 hilos concurrentes sobre la RDPG, en donde:
- Un hilo genera tareas para el procesador.
- Dos hilos atiende el core 1 del procesador.
- Y análogamente dos hilos mas atiende el core 2 del procesador.

La prueba se ejecuta para que el procesador procese 10, 100, 1000, 10000 y hasta 100000 tareas. La prueba mayormente opera con escrituras sobre el file device del DDL (/proc/matrixmodG_fd) para disparar transiciones y controlar las transiciones con guardas de la RDPG.

Los resultados obtenidos son los que se observan en la figura 3.3.   

![Alt text](img/mejora_CA.png "Mejora en ejecución de caso de aplicacion de una RDPG")<p align="center">**Figura 3.2** Mejoras de aplicación C++ en la ejecución del caso de aplicación de una RDPG mediana con 5 hilos concurrentes.</p>

Los resultados demuestran que la aplicación C++ que opera con el DDL MatrixmodG obtiene mejoras significativas de un 30% en promedio, siendo una mejora que se mantiene constante sobre los diferentes números de trabajo sobre la RDPG.

<br><br>

[<< Previous page](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/Que_hace_MatrixmodG) | [Home](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki) | [Next page >>](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/Lista_de_comandos)




<!-- comentarios

 -->
