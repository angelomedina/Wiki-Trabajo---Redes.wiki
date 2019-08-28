# Enrutamiento

El enrutamiento es el proceso de enviar paquetes de información entre las redes por medio de rutas que son analizadas y seleccionadas según su optimización.
Existen dos tipos de enrutamiento:
* Enrutamiento estático.
* Enrutamiento dinámico.

***
 ## Enrutamiento estático
Este tipo de enrutamiento suele utilizarse en redes pequeñas y requiere de una configuración manual. En esta configuración  se indica de manera explícita a cada equipo las redes y la ruta que tiene accesible.

Como ventajas, cabe destacar que no supone ninguna sobrecarga adicional sobre los routers ni la CPU, es fácil de configurar y hay mayor seguridad porque la configuración manual le permite al usuario tener contexto de las rutas sobre las que se va a navegar.

El siguiente [video](https://www.youtube.com/watch?v=5PMlVjSDDf0)
explica el comportamiento de este tipo de enrutamiento.
![](https://github.com/angelomedina/Wiki-Trabajo---Redes/blob/master/enrestatico.jpg)

 ## Enrutamiento dinámico
En este tipo de enrutamiento se utilizan _protocolos_, estos permiten administrar el ruteo de los paquetes de forma más rápida y eficiente; también permiten controlar situaciones complejas con mayor velocidad de lo que un administrador en un enrutamiento estático lo haría. 

La ventaja de velocidad que brindan los protocolos se debe a que pueden detectar fallas de cualquier enlace principal y determinar un enlace alternativo para enviar el paquete a su destino.

![](https://github.com/angelomedina/Wiki-Trabajo---Redes/blob/master/enrdinamico.jpg)

Algunos protocolos de enrutamiento dinámico son:
* RIP.
* IGRP.
* EIGRP.
* OSPF.
* IS-IS.
* BGP.

***
# Protocolos

Es un conjunto de reglas usadas por un router para comunicarse y compartir información de enrutamiento con otros router.

## Protocolo IGRP
Son conocidos como protocolos de vector-distancia.
Este protocolo posee la característica de que se puede configurar para utilizar una combinación de variables para calcular una métrica compuesta. 
Las variables incluyen un ancho de banda, retardo, carga y confiabilidad.

Generalmente, cuando se usan los router con este protocolo, estos deben enviar parte de su tabla de enrutamiento por medio de un mensaje que actualiza el enrutamiento, también se destaca que conforme la información de enrutamiento viaja por la red, los routers hacen funciones como identificar los nuevos destinos y saber sobre las fallas que se puedan presentar.

El siguiente [video](https://www.youtube.com/watch?v=YF1MeoQv6p0) muestra una explicación sobre cómo opera este tipo de protocolo.

## Protocolo OSPF
Suele ser utilizado para distribuir la información de ruteo dentro de un solo sistema autónomo, donde encuentra la trayectoria más corta de un dispositivo de encaminamiento hacia los demás.

Se caracteriza por contar con tres tipos de conexiones y redes, estas son:
* Redes multiacceso con difusión (la mayoría son de redes LAN).
* Redes multiacceso sin difusión (la mayoría son de redes WAN).
* Líneas punto a punto entre dos dispositivos.

En este [documento](https://www.cisco.com/c/es_mx/support/docs/ip/open-shortest-path-first-ospf/7039-1.pdf) se detalla más información sobre el protocolo OSPF.

## Cuadro comparativo: Protocolos IGRP y OSPF
![](https://github.com/angelomedina/Wiki-Trabajo---Redes/blob/master/cuadroComparativoProtocolos.png)


[⬅️](https://github.com/angelomedina/Wiki-Trabajo---Redes/wiki) Atrás| Continuar[➡️](https://github.com/angelomedina/Wiki-Trabajo---Redes/wiki/Fortalezas-de-los-algoritmos)
--- | ---