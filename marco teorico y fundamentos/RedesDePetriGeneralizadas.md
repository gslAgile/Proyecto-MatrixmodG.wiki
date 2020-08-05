# Redes de Petri Generalizadas
#### ¿Qué son las Redes de Petri?
Las **Redes de Petri Generalizadas** (RDPG), son una mejora del modelo propuesto por las [RdP](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/RedesDePetri). Ampliando la capacidad de expresión para la solución de problemas de concurrencia. 

Las extensiones del nuevo modelo propuesto por las RDPG, impactan tanto en el **modelo gráfico** como en el **modelo matemático**. Se trata de un **nuevo conjunto de arcos** y **mayor funcionalidad sobre las transiciones**.

De esta forma la solución expresada por la ecuación de estado de las RDPG da origen a un algoritmo que:

- Preserva el modelo original, 
- Facilita su ejecución en paralelo
- Permite abordar problemas de mayor tamaño y complejidad.


#### ¿Cuales son las nuevas extensiones de las RDPG?
Como se observa en los ejemplos de la siguiente imagen, las RDPG ademas de los nodos que hedera de las RdP contiene los siguientes nuevos nodos en su estructura de grafo:
- Arcos inhibidores.
- Arcos lectores.
- Arcos reset.
- Transiciones temporales.
- Transiciones con guardas.
- Transiciones con eventos.  

![Alt text](img/RDPG_animated.gif "Red de Petri Generalizada")

<br><br>


[<< Previous page](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/RedesDePetri) | [Home](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki) | [Next page >>](https://github.com/gslAgile/Proyecto-MatrixmodG/wiki/Ejemplo-POO-1)