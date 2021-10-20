## Nombre del proyecto: Proceso de aprendizaje

Integrantes:
* Bryan Machín García
* José Alejandro Solís Fernández
* Adrianna Alvarez Lorenzo

Se quiere simular un proceso de aprendizaje en el cual se tengan varios elementos que deben ser aprendidos. Los elementos a aprender pueden tener dependencias, por ejemplo: no se puede aprender recursividad sin saber condicionales. En general se puede decir que cada elemento tiene un conjunto dependencias (que puede ser vacío).
Cada elemento puede estar en una de determinadas categorías como pueden ser: aprendido, susceptible de ser aprendido, actualmente imposible de aprender, olvidado etc. Para pasar de una categoría a otra existen reglas. Por ejemplo, para que un elemento pase de actualmente imposible de aprender a susceptible de ser aprendido, es necesario que todas las dependencias de ese elemento estén en aprendidos. Se pueden definir tantas reglas como se desee.
Además, la probabilidad de pasar de una categoría a otra, puede depender de varios factores que se decidan definir. Por ejemplo, pudiera ser que un elemento pase de olvidado a aprendido de manera totalmente aleatoria o pudiera ser que esa probabilidad sea dada por cuántas dependencias de ese elemento estén en olvidadas o en aprendidas.
La diferencia entre distintos escenarios se determinará por variables como las mencionadas anteriormente: elementos a aprender, dependencias entre estos, probabilidades y factores que determinen el cambio de estado de un elemento.
El objetivo de este proyecto sería diseñar e implementar un sistema que permita simular varios de estos escenarios de aprendizaje. 

