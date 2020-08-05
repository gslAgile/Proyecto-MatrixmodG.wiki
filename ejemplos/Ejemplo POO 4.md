# Ejemplo POO 4: Definición de clases en C (kernel space)

De la misma forma que el [ejemplo POO 2](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/Ejemplo-POO-2) del espacio usuario, en el espacio kernel de Linux también es posible trabajar con el uso de la POO.

Para el diseño e implementación de **Device Drivers Linux** (DDL) esto puede ser una ventaja muy util y que ayuda a reducir la complejidad de los DDL del espacio kernel.

Siguiendo con el ejemplo de la definición de la clase persona, en el espacio kernel seria como muestran los códigos de los siguientes archivos.
<br><br>

**Archivo cabecera de la clase:**   

```c++
// Persona_c.h
#ifndef CLASE_PERSONA_H                   	/* protección de inclusión */
#define CLASE_PERSONA_H

#include <linux/module.h>
#include <linux/kernel.h>

/* Información del DDL (Device Driver Linux) */
MODULE_LICENSE("GPL");						/* Licencia del módulo */


typedef struct persona_struct Persona_c;  	/* estructura opaca de clase persona*/
 
/* Vtable de clase persona*/
struct p_metodos
{
  int (*getEdad)(Persona_c *);
  int (*getAltura)(Persona_c *);
};
 
/* Estructura de la clase persona*/
struct persona_struct
{
   /* Atributos */
   int edad;
   int altura;
 
   /* Metodos */
   const struct p_metodos *metodos;
};
 
/* Declaración de métodos de clase persona*/
void new_Persona(Persona_c *p);

int edadPersona(Persona_c *p);
int alturaPersona(Persona_c *p);


#endif /* CLASE_PERSONA_H */
```

<br>

**Archivo fuente de la clase:**   
```c++
// Persona_c.c
#include "Persona_c.h"

/* Asignación de métodos a vtable de clase persona*/
struct p_metodos vtable_Persona = {
	.getEdad = edadPersona,
	.getAltura = alturaPersona
};
 
/* Implementación de constructores de clase Persona*/
extern void new_Persona(Persona_c *p){

	/* Asignación de métodos de objeto persona con la vtable de la clase persona. */
	p->metodos = &vtable_Persona;
 
	/* Inicialización por defecto de atributos del objeto. */
	p->edad = 1;
	p->altura = 1;
}

 
/* Implementación de métodos de clase Persona*/
int edadPersona(Persona_c *p){ return p->edad; }
int alturaPersona(Persona_c *p){ return p->altura; }
```
<br>

**Función principal de un Device Driver Linux en C de espacio kernel:**   
```c++
// mi_driver.c
#include "Persona_c.h"     /* inclusión librería de clase persona*/
 
Persona_c persona_1;
 
static int __init init_miDriver(void)
{
    new_Persona(&persona_1);
 
    printk(KERN_INFO "Edad de persona: %d \n", persona_1.metodos->getEdad(&persona_1));
    printk(KERN_INFO "Altura de persona: %d \n", persona_1.metodos->getAltura(&persona_1));  

    return 0;
}

static void __exit exit_miDriver(void)
{
  printk(KERN_INFO "DDL desinstalado del kernel exitosamente!\n");
}
 
module_init(init_miDriver);
module_exit(exit_miDriver);
```
<br>

**IMPORTANTE:** Tener en cuenta que los registros de punto flotante (float) en el kernel no son de fácil uso. Es por lo cual en este ejemplo se ignoran para no entrar en detalles.

Como sucede en el espacio usuario, en el espacio kernel también la memoria de pila (o stack) debe reservarse para el funcionamiento del proceso, mientras que se deberá utilizar la memoria del heap para almacenar objetos con gran cantidad datos. Para esto en el kernel de Linux también es posible usar memoria dinámica aprovechando la flexibilidad de la memoria del heap. El ejemplo POO 5 muestra como instanciar objetos gestionando la memoria de manera eficiente.
<br><br>

Descarga el código fuente del ejemplo [aquí](https://github.com/gslAgile/Proyecto-MatrixmodG/tree/master/ejemplos/espacio_kernel/ejemplo_POO_4).
<br><br>


[<< Previous page](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/Ejemplo-POO-3) | [Home](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki) | [Next page >>](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/Ejemplo-POO-5)