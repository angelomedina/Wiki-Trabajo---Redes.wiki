# Algoritmos
Los algoritmos que implementan los protocolos de enrutamiento se ubican en la capa de red.

Para la comunicación en el enrutamiento dinámico, se utilizan algoritmos para conocer y seleccionar la mejor ruta para el envío de los paquetes.

En el siguiente [documento](http://www.profesores.frc.utn.edu.ar/sistemas/ingsanchez/Redes/Archivos/enrutam.asp#_Toc522523384) se mencionan propiedades de los algoritmos de enrutamiento. 

# IGRP
Algunas de las fortalezas de este algoritmo son:
* Las redes están libres de bucles.
* Existe direccionamiento multicast (método para comunicaciones _uno a muchos_ y _muchos a muchos_) para actualizaciones.
* Brinda soporte para diferentes tecnologías.
* Utiliza muy poco el ancho de banda.
* Su configuración es sencilla.

# OSPF
Algunas de las fortalezas de este algoritmo son:
* Basado en algoritmo de ruta más corta.
* Su configuración es sencilla.
* Calcula la ruta más corta libre de bucles.
* Tiene mejor rendimiento que el protocolo RIP.
* Permite un mejor balanceo de carga.
* Permite la autenticación de enrutamiento mediante diferentes métodos de autenticación de contraseñas.


# OSPF
Algunas fortalezas del algoritmo OSPF son:
* Tiene la capacidad de segmentar la red de manera más lógica. 
* Cada enrutador participante tiene un _estado de enlace_ con la base de datos.
* Es capaz de adaptarse con facilidad a los cambios de las topologías.
* Soporta VLSM o CIDR.