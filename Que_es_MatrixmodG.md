# Driver MatrixModG
**MatrixmodG** es un device driver de Linux que sirve para gestionar Redes de Petri Generalizadas (RDPG) en el kernel.

La idea de su creación es llevar al espacio usuario una nueva herramienta para gestionar RDPG aumentando el rendimiento en su gestión gracias a los privilegios que provee el kernel de Linux.

![Alt text](img/interfaces.png "Driver MatrixModG")
El driver MatrixmodG se lo puede entender como una nueva funcionalidad del sistema operativo Linux, ya que esta disponible para todo el espacio usuario. El driver puede ser utilizado por cualquier aplicación del espacio usuario como la terminal de Linux o cualquier programa que tenga la posibilidad de utilizar llamadas al sistema.
Por ejemplo, actualmente se crearon las librerías asociadas la driver para ser utilizadas en programas de C y C++ tratando las RDPG como un objeto que trabaja por detrás con el kernel de Linux a través de la interacción con llamadas al sistema entre el programa y el file device (archivo de dispositivo) del driver MatrixmodG.

## Funcionamiento general
De manera resumida todo el trabajo realizado funciona como se describe en las figuras que siguen a continuación.
![Alt text](img/libMatrixmodG.png "Espacio kernel")<p align="center">**Figura 1** Funciones desde espacio usuario.</p>

La figura 1 muestra como un código de espacio usuario puede hacer uso del driver mediante la inclusión de la librería <libMatrixmodG.hpp>, la misma procesa los datos para convertirlos a cadenas de carácter y armar los comandos interpretados por el driver, que se envían a través de llamadas al sistema logrando la comunicación con el driver MatrixmodG desde su file device (o archivo de dispositivo) asociado, denominado fd_matrixmodG.

![Alt text](img/kernel_space.png "Espacio kernel")<p align="center">**Figura 2** Funciones desde espacio kernel.</p>

La figura 2 muestra como desde el lado del kernel se reciben todas las peticiones del espacio usuario en cadenas de carácter, que son los comandos interpretados por el driver. Ante operaciones de escritura, el driver MatrixmodG siempre se encuentra interpretando los comandos y procesando las cadenas para extraer los datos adecuados de cada comando. De esta forma se puede realizar la operación asociada a la solicitud de un usuario, también para el caso de las lecturas al driver se convierten todos los datos del kernel a cadenas de carácter para enviarlos adecuadamente al espacio usuario.


## Características del driver MatrixmodG
* Diseño POO y uso de patrones de diseño.
* Soporte SMPs.
* Librerías espacio usuario C y C++ .
* Macros para proceso de pruebas y debug.
* Pruebas unitarias e integrales con framework KTF.
* Pruebas de sistema para fugas de memoria con framework KEDR herramienta LeakCheck.

<!-- En preparacion

### Diseño POO y uso de patrones de diseño

### Soporte SMPs

### Librerías espacio usuario
Se implementaron las librerías libMatrixmodG.h/.c y LibMatrixmodG.hpp/.cpp de los lenguajes de programación C y C++ respectivamente, para gestionar RDPG en programas .c y .cpp a través del driver MatrixmodG.

### Macros para proceso de pruebas

 -->
