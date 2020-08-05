# Driver MatrixModG
## Funcionamiento general
Suponiendo que el driver MatrixmodG ya esta instalado en Linux, de manera resumida todo el trabajo realizado, funciona como se describe en las figuras que siguen a continuación.   
![Alt text](img/libMatrixmodG.png "Espacio kernel")<p align="center">**Figura 1** Funciones desde espacio usuario.</p>

La figura 1 muestra como un código de espacio usuario puede hacer uso del driver mediante la inclusión de la librería <libMatrixmodG.hpp>, la misma procesa los datos para convertirlos a cadenas de carácter y armar los comandos interpretados por el driver, que se envían a través de llamadas al sistema logrando la comunicación con el driver MatrixmodG desde su file device (o archivo de dispositivo) asociado, denominado fd_matrixmodG.

![Alt text](img/kernel_space.png "Espacio kernel")<p align="center">**Figura 2** Funciones desde espacio kernel.</p>

La figura 2 muestra como desde el lado del kernel se reciben todas las peticiones del espacio usuario en cadenas de carácter, que son los comandos interpretados por el driver. Ante operaciones de escritura al file device /proc/matrixmodG_fd, el driver MatrixmodG siempre se encuentra interpretando los comandos y procesando las cadenas para extraer los datos adecuados de cada comando. De esta forma se puede realizar la operación asociada a la solicitud de un usuario, también durante las peticiones de lecturas al file device /proc/matrixmodG_fd, se convierten todos los datos del kernel a cadenas de carácter para enviarlos adecuadamente al espacio usuario.

<br><br>

[<< Previous page](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/Que_es_MatrixmodG) | [Home](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/) | [Next page >>](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/Ventajas_MatrixmodG)

<!-- En preparacion

### Diseño POO y uso de patrones de diseño

### Soporte SMPs

### Librerías espacio usuario
Se implementaron las librerías libMatrixmodG.h/.c y LibMatrixmodG.hpp/.cpp de los lenguajes de programación C y C++ respectivamente, para gestionar RDPG en programas .c y .cpp a través del driver MatrixmodG.

### Macros para proceso de pruebas

 -->
