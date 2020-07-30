# Ejemplo POO 4: Definición de clases en C (kernel space)

De la misma forma que el [Ejemplo POO 2](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/Ejemplo-POO-2) para el espacio usuario, en el espacio kernel de Linux también es posible trabajar con el uso de la POO.

**Función principal de un Device Driver Linux en C de espacio kernel:**   
```c++
// mi_driver.c
#include <linux/module.h>
#include "Persona_c.h"     /* inclusión librería de clase persona*/
 
Persona_c persona_1;
 
static int __init init_miDriver(void)
{
    new_Persona(&persona_1);
 
    printk(KERN_INFO "Edad de persona: %d \n", persona_1.metodos->getEdad(&persona_1));
    printK(KERN_INFO "Altura de persona: %d \n", persona_1.metodos->getAltura(&persona_1));  
}
 
module_init(init_miDriver);
```