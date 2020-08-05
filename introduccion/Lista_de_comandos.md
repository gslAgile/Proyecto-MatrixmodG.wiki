# Comandos MatrixModG
Para ingresar los parámetros de creación, configuración y gestión de una RDPG desde el espacio usuario hacia  el kernel y viceversa se necesita de un conjunto de comandos que sean interpretados por el DDL MatrixmodG para llevar a cabo todas las operaciones que este provee.

![Alt text](img/comandos_GIF.gif "Comandos MatrixModG")


El archivo de dispositivo del DDL MatrixModG se denomina /proc/matrixmodG_fd, cada escritura que se realiza sobre el archivo de dispositivo es considerada un comando. Si el comando es interpretado por el driver se realiza una operación asociada, en caso de no interpretar el comando el driver notifica el error por la salida de diagnóstico del kernel y no realiza ninguna otra operación. Los comandos que interpreta el driver se agrupan en cinco tipos diferentes relacionados con el tipo de operación que realiza cada uno de estos. Los tipos de comando que reconoce el driver son:
* Comandos de configuración de parámetros asociados a la RDPG.
* Comandos de configuración de la RDPG y sus componentes.
* Comandos de reportes de información de la RDPG y sus componentes.
* Comandos de control del comportamiento de la RDPG.
* Comandos de lectura de componentes de la RDPG.

<br>


### Listas de comandos disponibles DDL MatrixModG

Comandos de configuración de parámetros    |
:---------------------- |
RDPG config alloc_mode **m** |
RDPG config vdim **n** |
RDPG config posVP **n** |
RDPG config posVT **n** |

<br>

Comandos de configuración de la RDPG y sus componentes |
:---------------------- |
create RDPG **n_m** |
RDPG add **comp posn_posm_v** |
RDPG add **comp pos_v** |
RDPG set vG **pos_v** |
RDPG inc vHQCV **pos** |
RDPG dec vHQCV **pos** |
RDPG confirm |
RDPG delete |

<br>


Comandos de reportes de información de la RDPG y sus componentes |
:---------------------- |
RDPGinfo name |
RDPGinfo places |
RDPGinfo transitions |
RDPGinfo shots |
RDPGinfo shot_result |
RDPGinfo memory |
RDPGinfo **comp** |
RDPGinfo empty |
RDPG get tokens **place** |
RDPG get vHD **element** |


<br>

Comandos de control del comportamiento de la RDPG |
:---------------------- |
RDPG shoot **nt** |

<br>

Comandos de lectura de componentes de la RDPG |
:---------------------- |
RDPG cat **comp** |

<br>




### Detalle de comandos DDL MatrixmodG
**Comandos de configuración de parámetros**

Comando matrixmodG      | Descripción general
:---------------------- | -------------------
RDPG config alloc_mode **m** <br><br> Ejemplo de uso: <br> RDPG config alloc_mode 3 | Este comando indica al driver matrixmodG que deberá configurar las asignaciones de memoria para cada uno de los componentes de la RDPG con el modo m. <br><br> **m**: Indica el modo de asignación de memoria a utilizar. Puede ser 1, 2, 3, 4 o 5 ver sección de “Construcción y creación de objetos en el kernel” para más detalle.
RDPG config vdim **n** <br><br> Ejemplo de uso: <br> RDPG config vdim 15 | Este comando indica al driver MatrixmodG configurar el parámetro de dimensión de visualización de componentes (vdim) de la RDPG con el entero n. <br><br>**n:** Número entero que indica el valor al que se desea configurar vdim en la RDPG. Sus valores van de un mínimo a un máximo restringidos por el propio driver.
RDPG config posVP **n** <br><br> Ejemplo de uso: <br>RDPG config posVP 100 | Este comando indica al driver MatrixmodG que debe configurar la posición de vista de plazas (posVP) con el entero n. <br><br> **n:** Número entero que indica el valor al que se desea configurar posVP. Sus valores van de 0 a la cantidad de plazas que tenga la RDPG_o cargada en el kernel.
RDPG config posVT **n** <br><br>Ejemplo de uso:<br> RDPG config posVT 100 | Este comando indica al driver matrixmodG que debe configurar la posición de vista de transiciones (posVT) con el entero n. <br><br> **n:** Número entero que indica el valor al que se desea configurar posVT. Sus valores van de 0 a la cantidad de transiciones que tenga la RDPG_o cargada en el kernel.

<br><br>

**Comandos de configuración de la RDPG y sus componentes**

Comando matrixmodG      | Descripción general
:---------------------- | -------------------
RDPGinfo empty <br><br> **Ejemplo de uso:** <br> RDPGinfo empty | El comando indica si la RDPG del kernel se encuentra vacía o no.


<br><br>

**Comandos de reportes de información de la RDPG y sus componentes**

<br>

**Comandos de control del comportamiento de la RDPG**

<br>

**Comandos de lectura de componentes de la RDPG**

<br>



## Escritura y lectura de DDL MatrixModG
El driver MatrixmodG responde a las escrituras y lecturas que se realizan desde el espacio usuario sobre el archivo de dispositivo (o file device) asociado.
Una forma de realizar la escritura al file device del driver es mediante la redirección de cadenas de caracteres al file device desde una terminal de Linux, por ejemplo:
```sh
$ echo RDPG config alloc_mode 3 > /proc/matrixmodG_fd
$ echo create RDPG 6_4 > /proc/matrixmodG_fd
```   

Los comandos de consola del ejemplo anterior, son una de las formas de escribir sobre el file device del driver cuyo nombre es “matrixmodG_fd”, ubicado sobre el sistema de archivos /proc. El primer comando del ejemplo realiza el cambio del modo en que el driver MatrixmodG reservara memoria para los objetos gestionados en el kernel. Por otro lado el segundo comando del ejemplo solicita al driver MatrixmodG que realice la creación de una RDPG en el kernel de 6 plazas con 4 transiciones.

La forma de realizar una lectura al file device del driver mediante el uso de una consola de Linux se realiza con el comando cat propio del sistema, por ejemplo:

```sh
$ cat /proc/matrixmodG_fd
     T0 T1 T2 T3
 P0  0  0  0  0
 P1  0  0  0  0
 P2  0  0  0  0
 P3  0  0  0  0
 P4  0  0  0  0
 P5  0  0  0  0
```
La salida devuelta por el driver MatrixmodG al realizar una lectura va depender de la configuración realizada con los comandos de escritura previamente realizados, en el ejemplo anterior se muestra la matriz de incidencia de una RDPG donde no se cargaron sus valores asociados a la matriz de incidencia.
<br><br>

## Construcción y creación de objetos en el kernel
**Construcción de objetos**   
De acuerdo con el paradigma de programación orientado a objetos en el kernel, previo a la creación de cada uno de los objetos en el kernel estos deben construirse. Esta etapa se realiza con el método constructor de cada objeto. En el diseño del driver se normalizo el uso del nombre new_obj para cada constructor de los objetos que componen el driver. Por ejemplo para la construcción de una nueva RDPG, una matriz y un vector en el driver se usa de la siguiente forma:
```c
/* Declaración de objetos RDPG_o, matrix_o y vector_o. */
RDPG_o RDPG1;
matrix_o matrix1;
vector_o vector1;

/* Construcción de nuevo objeto RDPG_o con nombre RDPG1. */
new_RDPG(&RDPG1, "RDPG1");

/* Construcción de nuevo objeto matrix_o con nombre Matriz de prueba. */
new_matrix(&matrix1, "Matriz de prueba");

/* Construcción de nuevo objeto vector_o con nombre Vector de prueba. */
new_vector(&vector1, "Vector de prueba");
```
El constructor de los objetos se encarga de inicializar las variables y configurar los valores por defecto sobre los atributos de un objeto. De esta forma el objeto del kernel ya puede llamar a cualquier de sus métodos propios del objeto ya que la primer inicialización se encarga de hacer conocer al objeto cuales son todos sus métodos, es decir cada objeto conoce su propia vtable de métodos disponibles.<br><br>

**Creación de objetos**   
Luego de la etapa de construcción de un objeto en el kernel, sigue la etapa de creación del objeto. Se aprovecha esta etapa para inicializar los valores por parámetros, configurar nombres y asignar memoria dinámicamente según los requerimientos de cada objeto en particular. Esto da gran flexibilidad y eficiencia en la gestión de memoria ya que no es lo mismo una RDPG de 1000 plazas y 1000 transiciones que una RDPG de 10 plazas y 10 transiciones. Por ejemplo para la creación de una RDPG se usa:
```c
/* Creación del objeto RDPG_o RDPG1, con 10 plazas y 5 transiciones. */
RDPG1.methods->create_rdpg(&RDPG1, "10_5");
```
Todos los parámetros se envían como parámetros de tipo carácter ya que el driver recibe todo por medio de caracteres. De esta forma los métodos de cada objeto RDPG deben filtrar los caracteres para la gestión de errores y para la extracción de los datos como enteros. Si las entradas de carácter pasan adecuadamente los filtros de control y detección de errores que tiene el objeto RDPG, entonces los datos se pudieron extraer correctamente para la creación de cada uno de los componentes de una RDPG.

Cada componente que conforma una RDPG es una matriz o un vector, a los cuales se le debe asignar memoria dinámicamente (en tiempo de ejecución) para almacenar sus datos. Como se vio en el marco teórico para la reservar memoria en el kernel existen diferentes interfaces, de acuerdo con esto, en el driver se diseñó un conjunto de alternativas para la asignación de memoria en cada componente de una RDPG, esto permitirá estudiar cuál de los tipos de asignadores utilizados tiene un mejor rendimiento. El driver permite asignar memoria de acuerdo con la tabla 6.1:


Modo de asignación   | Descripción general
:------------------: | :--------------------
**M_KMALLOC** <br>(ID = 1) | Asigna memoria en regiones físicamente contiguas.<br> Requiere de inicialización de elementos. <br>Puede asignar más memoria de la solicitada para satisfacer la región contigua.
**M_KZALLOC** <br>(ID = 2) | Asigna memoria en regiones físicamente contiguas. <br> Inicializa todos los elementos a cero. <br> Puede asignar más memoria de la solicitada para satisfacer la región contigua.
**M_KCALLOC** <br>(ID = 3) | Asigna memoria en regiones físicamente contiguas. <br> Inicializa todos los elementos a cero. <br> Optimización para la gestión de vectores o arreglos. <br> Puede asignar más memoria de la solicitada para satisfacer la región contigua.
**M_VMALLOC** <br>(ID = 4) | Asigna memoria en regiones virtualmente contigua, pude ser no contigua físicamente. <br> Requiere de inicialización de elementos. <br> Asigna la memoria solicitada. <br> Soporta grandes asignaciones de memoria.
**M_VZALLOC** <br>(ID = 5) | Asigna memoria en regiones virtualmente contigua, pude ser no contigua físicamente. <br> Inicializa todos los elementos a cero. <br> Asigna la memoria solicitada. <br> Soporta grandes asignaciones de memoria.


De esta forma para seleccionar un modo de asignación de memoria se usa:
```c
/* Configuración de un modo de asignación de memoria dinámica. */
RDPG1.methods->set_allocMemMode(&RDPG1, "3");
```
El parámetro “3” indica el modo M_KCALLOC para la asignación de memoria en cada componente de la RDPG.

<br><br>

[<< Previous page](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/Ventajas_MatrixmodG) | [Home](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki) | [Next page >>](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/RedesDePetri)
<!-- comentarios

 -->
