# Enrutamiento Dinámico
* Topología [IGRP](https://github.com/angelomedina/Wiki-Trabajo---Redes/wiki/Ejemplo-de-implementaci%C3%B3n-de-algoritmos/#igrp)
* Topología [OSPF](https://github.com/angelomedina/Wiki-Trabajo---Redes/wiki/Ejemplo-de-implementaci%C3%B3n-de-algoritmos/#ospf)

Este método es útil para las redes que crecen con el tiempo(redes escalables) para hacer una configuración más rápida en cada dispositivo.
La topología que se muestra a continuación es un ejemplo de una posible red a la cual se le puede aplicar enrutamiento dinámico, más específicamente usando los protocolos IGRP y OSPF.
<img src="https://github.com/angelomedina/Wiki-Trabajo---Redes/blob/master/xd.png" width="900"/>

## IGRP
<img src="https://github.com/angelomedina/Wiki-Trabajo---Redes/blob/master/igrp.png" width="900"/>

Como se muestra en la imagen, cada router representa un salto y cómo este protocolo es un RIP mejorado, tiene un alcance de hasta 255 saltos. Se muestra esta topología porque sería una buena manera de implementarlo, por ejemplo; tomando el cuadro verde como referencia a una central de servicios como lo es el ICE, Coopelesca o Cabletica que tengan este tipo de estructura, se puede implementar este protocolo que está actualizando su tabla de enrutamiento constantemente con sus redes vecinas y si una línea falla, pues busca la otra más factible. Esto para tener una buena comunicación.
## OSPF
<img src="https://github.com/angelomedina/Wiki-Trabajo---Redes/blob/master/ospf.png" width="900"/>

También tenemos este protocolo de enrutamiento dinámico el cual ofrece una funcionalidad similar a la anterior pero con sus diferencias, por ejemplo; en lo topología mostrada con respecto a OSPF, se puede notar las áreas que se trabajan, como se decía anteriormente, se toma el cuadro verde como referencia de una central de servicios la cual se denomina como área0 por el estándar recomendado, también se pide que la mayor cantidad de redes estén conectadas directamente con esta área pero de no ser posible, existe la forma de crear sub-áreas o áreas virtuales, el punto es, que puede dividir de una mejor forma cada zona por medio de estas áreas y tener un mayor control a la hora de agregar o quitar una red al árbol.

Además, trabajar este tipo de protocolo de enrutamiento dinámico es más flexible para las compañías en cuanto a gastos y que tenerlo bien implementado disminuye problemas a futuro, ya que este crea un "árbol de routers" o redes para tener el camino con menor peso en la red o paquetes asignados específicamente a ese canal y debe actualizar cada uno de los routers cada vez que ocurre un cambio.

[⬅️](https://github.com/angelomedina/Wiki-Trabajo---Redes/wiki/Fortalezas-de-los-algoritmos) Atrás| Continuar[➡️](https://github.com/angelomedina/Wiki-Trabajo---Redes/wiki/Posibles-usos-de-los-protocolos)
--- | ---