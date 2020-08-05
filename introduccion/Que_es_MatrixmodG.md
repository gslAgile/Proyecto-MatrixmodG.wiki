# Driver MatrixModG
**MatrixmodG** es un device driver de Linux que sirve para gestionar Redes de Petri Generalizadas (RDPG) en el kernel.

Su creación permite aprovechar la capacidad de comunicación de procesos y el rendimiento del kernel desde programas y aplicaciones de espacio usuario para solucionar, controlar y simular problemas de concurrencia complejos mediante el uso de RDPG.

![Alt text](img/interfaces.png "Driver MatrixModG")
El driver MatrixmodG se lo puede entender como una nueva funcionalidad del sistema operativo Linux, ya que esta disponible para todo el espacio usuario. El driver puede ser utilizado por cualquier aplicación del espacio usuario como la terminal de Linux o cualquier programa que tenga la posibilidad de utilizar llamadas al sistema.
Por ejemplo, actualmente se crearon las librerías asociadas al driver para ser utilizadas en programas de C y C++ tratando las RDPG como un objeto que trabaja por detrás con el kernel de Linux a través de la interacción con llamadas al sistema entre el programa y el file device (archivo de dispositivo) /proc/matrixmodG_fd del driver MatrixmodG.


## Instalación de driver MatrixmodG en Linux
Para utilizar el DDL MatrixModG en su sistema operativo Linux, seguir los siguientes pasos:
- Descargar la ultima versión estable del proyecto MatrixmodG ([descargar](https://github.com/gslAgile/Proyecto-MatrixmodG/releases)).
- Descomprimir el proyecto en un directorio destino.
- Ingresar a la carpeta /Proyecto-MatrixmodG-sv/matrixmodG.
- Desde el directorio /Proyecto-MatrixmodG-sv/matrixmodG ingresar a una terminal de Linux.
- Desde la terminal de Linux ingresar a modo administrador ejecutando el siguiente comando: ```sudo su``` (se solicita la clave de usuario para aceptar hacer cambios en el sistema con permisos avanzados).
- Generar el archivo ejecutable (archivo con extensión .ko) del DDL MatrixmodG a través de la compilación del DDL mediante el makefile disponible ejecutando el siguiente comando: ```make```
- Siguiendo en modo administrador Instalar el modulo al sistema ejecutando el siguiente comando: ```insmod matrixmodG_SV1.ko```   

Los siguientes videos muestran la secuencia de pasos descritos anteriormente.

![Alt text](img/descarga.gif "Descarga de Proyecto MatrixmodG")<p align="center">**Paso 1** Descarga de Proyecto MatrixmodG.</p><br>

![Alt text](img/instalacion.gif "Instalación de DDL MatrixmodG")<p align="center">**Paso 2** Instalación de DDL MatrixmodG.</p><br>


## Características del driver MatrixmodG
* Diseño POO y uso de patrones de diseño.
* Soporte SMPs.
* Librerías espacio usuario C y C++ .
* Macros para proceso de pruebas y debug.
* Pruebas unitarias e integrales con framework KTF.
* Pruebas de sistema para fugas de memoria con framework KEDR herramienta LeakCheck.

<br><br>

[<< Home](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/) | [Next page >>](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/Que_hace_MatrixmodG)

<!-- En preparacion

### Diseño POO y uso de patrones de diseño

### Soporte SMPs

### Librerías espacio usuario
Se implementaron las librerías libMatrixmodG.h/.c y LibMatrixmodG.hpp/.cpp de los lenguajes de programación C y C++ respectivamente, para gestionar RDPG en programas .c y .cpp a través del driver MatrixmodG.

### Macros para proceso de pruebas

 -->
