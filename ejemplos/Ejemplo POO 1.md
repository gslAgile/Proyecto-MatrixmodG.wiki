# Ejemplo POO 1: Protección de inclusion

Con el patron de diseño de **protección de inclusion** se asegura que en toda inclusión por parte de un conjunto de archivos fuentes de lenguaje C no se incluya el mismo archivo de cabecera dentro de una compilación final (compilación del conjunto de archivos fuentes que conforman un programa o driver). Este patrón es una directiva de pre-compilación que brinda la flexibilidad de incluir cuantas veces se quiera, un mismo archivo de cabecera, pero garantizando que este archivo de cabecera será compilado solamente una única vez ignorando posteriores llamados. Un archivo de cabecera con protección de inclusión en el lenguaje C, se implementa como detalla en el siguiente ejemplo:

```c++
// mi_clase.h
#ifndef MI_CLASE_H // protección de inclusión
#define MI_CLASE_H

struct persona_struct {
    int edad;
    int (*getEdad)(persona_c *);
};

#endif /* MI_CLASE_H */
```
<br><br>

[<< Previous page](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/RedesDePetriGeneralizadas) | [Home](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki) | [Next page >>](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/Ejemplo-POO-2)