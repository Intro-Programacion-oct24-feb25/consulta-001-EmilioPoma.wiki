# La Virtualización: 
La virtualización es la tecnología que nos permite crear sistemas, englobando servidores, equipos de trabajo, dispositivos de almacenamiento, entre otros, los cuales no estén atados a un servidor físico en especifico. 

Así mismo tenemos otras definiciones de virtualización, como por ejemplo VMware declara que: "La virtualización es una tecnología probada de software que permite ejecutar múltiples sistemas operativos y aplicaciones simultáneamente en un mismo servidor.".

La compañía de Marketing Tech-target nos dice que: "Virtualización es la creación de una versión virtual (en lugar de real) de algo, como un sistema operativo, un servidor, un dispositivo de almacenamiento o recursos de red.".

La utilización de estas tecnologías de virtualización nos traen distintos beneficios:

* Consolidación de recursos:  
Ejecuta distintos sistemas en un mismo servidor físico de manera simultanea. 

* Migración:  
Nos permite almacenar un sistema en un único fichero, transportar a otro lugar, realizar copias de seguridad y ejecutar en diferentes servidores físicos.

*  Detección y recuperación de errores:  
En el caso de que un sistema deje de funcionar correctamente, nos permite detectar un problema y generar una nueva instancia que continúe el trabajo. 

* Sistemas redundantes:  
Permite la comunicación entre instancias del mismo servidor, en caso de un error con la instancia principal, se puede retomar la actividad sin contratiempos.

* Balance de carga:  
Al contar con varias instancias de trabajo dentro del mismo servidor, podemos repartir la carga de trabajo entre distintos servidores.

* Emulación:
Podemos emular diferente Hardware, permitiéndonos ejecutar programas y servicios que no funcionarían en equipos corrientes. 

## Formas de Virtualización:
Existen distintos tipos de virtualización que pueden ser empleadas dependiendo del objetivo o los recursos virtualizados. Estos tipos engloban sistemas de emulación de hardware, la consolidación del espacio de almacenamiento disponible, entre otros. Algunos de estos tipos son los siguientes:

* Empaquetado de aplicaciones:
Se refiere al uso de la virtualización para aislar una aplicación, dotándola de recursos virtuales con los cuales funcionar. Esto ayuda a que la aplicación no modifique sectores críticos u otras aplicaciones. El método para aplicar el empaquetado de aplicaciones varia de acuerdo a su implementación. 
Una plataforma que utiliza el empaquetado de aplicación es Docker, aplicándola a través de contenedores.

* Emulación de Hardware:
Es una de las formas mas conocidas de virtualización en la actualidad. Lo que hace este sistema es simular una interfaz de hardware mediante software. Dicho método necesita de un sistema huésped, con un software de virtualización llamado hipervisor. El hipervisor gestiona las llamadas al sistema que realizan las máquinas virtuales mediante la interfaz hardware virtualizada, y coordina el acceso al hardware real.

* Paravirtualizacion:
Es un sistema similar a la emulación de hardware, la paravirtualizacion permite a las maquinas virtuales comunicarse con el hardware real mediante la comunicación con un hipervisor. 
A diferencia de la emulación de Hardware, la paravirtualizacion permite a las maquinas virtuales emplear el hardware de manera coordinada.

Existen numerosas alternativas de software de virtualización. Algunas de las aplicaciones mas utilizadas en este campo son las listadas a continuación: 

* VMware: VMware posee un catalogo extenso de productos destinados a la virtualización implementando no solo virtualización por hipervisor, si no que también implemente virtualización de almacenamiento o virtualización de red. Algunos de los productos que ofrece VMware son:
   > VMware vSphere.

   > VMware Workstation.

   > VMware Web Acces.

   > VMware vCenter Server.

   > VMware ESXi.

* Microsoft Hyper-V: es un software de virtualización desarrollado por Microsoft el cual esta integrado en Windows 2008 y posteriores, empleando la emulación de hardware para la creación de maquinas virtuales con el SO de Windows. Así mismo también es capaz de emplear técnicas de paravirtualizacion en caso de que el equipo cuente con las modificaciones necesarias. 

* Oracle VirtualBox: es un software desarrollado por Oracle Corporation el cual comparte algunas características con los softwares anteriormente mencionados. Como diferencia se puede nombrar que VirtualBox ofrece soporte para sistemas operativos instalados como Windows, Linux, OS X o Solaris, sin limitarse únicamente a las plataformas en donde pueda instalarse. 

* Linux VServer: este software emplea la virtualización a nivel del sistema operativo, modificando el kernel de Linux de manera que sea capaz de soportar varios sistemas al mismo tiempo. Logrando que cada maquina virtual continúe con sus propios procesos aislados del resto, asignando prioridades y una cola para las llamadas al sistema.

Otro software de virtualización muy importante a tomar en cuenta es Docker el cual trataremos a continuacion:

# ¿Qué es Docker?
Docker es una plataforma de código abierto la cual fue diseñada con la finalidad de que desarrolladores y administradores de sistemas puedan desarrollar, enviar y ejecutar aplicaciones distribuidas en contenedores capaces de ejecutarse en cualquier entorno como desarrollo, prueba o producción. Los contenedores empaquetan todo lo necesario para que uno o mas procesos funcionen con todo lo que requieran para ejecutarse de manera adecuada como por ejemplo, el código, herramientas del sistema, librerías del sistema, entre otros. Esto nos garantiza que nuestra aplicación siempre se podrá ejecutar, sin depender del entorno en el que se quiera desplegar, siendo necesario únicamente tener instalado Docker dentro de la otra maquina, sin tener problemas con el entorno de ejecución. 

Docker se ha convertido en una plataforma líder en cuanto a contenedores se refiere. Los contenedores que ofrece Docker poseen ventajas como lo son la eficiencia, la portabilidad y la escalabilidad, por mencionar algunos. Gracias que los contenedores Docker comparten el kernel del sistema operativo son mas livianos y requieren menos recursos en comparación a las VMs. Otra ventaja de Docker es que simplifica la gestión de aplicaciones y como se menciono antes, sus dependencias, garantizando la coherencia de la aplicación en distintos entornos. 

BIBLIOGRAFIA:

(S/f). Ujaen.es. Recuperado el 15 de octubre de 2024, de https://crea.ujaen.es/bitstream/10953.1/6129/1/Lopez-Chica_David.pdf

Sanjuán, M. D. (s/f). MEMORIA PRESENTADA POR: Upv.es. Recuperado el 15 de octubre de 2024, de https://riunet.upv.es/bitstream/handle/10251/115916/Dom%c3%adnguez%20-%20Virtualizaci%c3%b3n%20mediante%20entornos%20Open%20Source.pdf?sequence=1&isAllowed=y

(S/f-b). Edu.co. Recuperado el 15 de octubre de 2024, de https://repository.unad.edu.co/bitstream/handle/10596/59287/jcleondi.pdf?sequence=1&isAllowed=y








