# Ejemplo POO 2: Una clase en C

Para lograr obtener una estructura al estilo de una clase en el lenguaje C se pueden seguir patrones de diseño que permitan un estilo de programación en base al paradigma orientado a objeto, en resumen se deberá cumplir con:
- Uso de estructura de datos adaptada al estilo de una clase.
- Uso de estructuras opacas para lograr mayor encapsulamiento de datos.
- Protección de inclusión en los archivos de cabecera para incluir clases creadas en cualquier parte del código fuente global.

Con estos patrones de diseño definir una clase en el lenguaje C es bastante sencillo. Por ejemplo la clase personas seria simplemente como muestran los siguientes códigos.

**Archivo cabecera de la clase:**   

```c++
// Persona_c.h
#ifndef CLASE_PERSONA_H                   /* protección de inclusión */
#define CLASE_PERSONA_H

typedef struct persona_struct Persona_c;  /* estructura opaca de clase persona*/
 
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
   const struct *p_metodos metodos;
};
 
/* Declaración de métodos de clase persona*/
extern void new_RDPG(Persona_c *p);
int edadPersona(Persona_c *p);
int alturaPersona(Persona_c *p);


#endif /* CLASE_PERSONA_H */
```

**Archivo fuente de la clase:**   
```c++
// Persona_c.c
/* Asignación de métodos a vtable de clase persona*/
struct p_metodos vtable_Persona = {
  .getEdad = edadPersona,
  .getAltura = alturaPersona
};
 
/* Implementación de constructor de clase Persona*/
extern void new_Persona(Persona_c *p){

   /* Asignación de métodos de objeto persona con la vtable de la clase persona. */
   p->metodos = &vtable_Persona;
 
 /* Inicialización por defecto de atributos del objeto. */
   p->edad= 0;
 p->altura= 0;
}
 
/* Implementación de métodos de clase Persona*/
int edadPersona(Persona_c *p){ return p->edad; }
int alturaPersona(Persona_c *p){ return p->altura; }
```

Utilizando el diseño propuesto sobre una función principal, ya sea desde el espacio usuario (programa de C) o el kernel de Linux (Device Driver Linux), se puede observar un estilo de programación basado en el paradigma orientado a objetos, tal como muestra el siguiente ejemplo:

**Función principal en un programa C de espacio usuario:**   
```c++
// main.c
#include “Persona_C.h” /* inclusión librería de clase persona*/

int main() {
Persona_c persona_1;
new_Persona(&persona_1);

printf("Edad de persona: %d \n", persona_1.metodos->getEdad(&persona_1));
printf("Altura de persona: %d \n", persona_1.metodos->getAltura(&persona_1));

  return 0;
}

```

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