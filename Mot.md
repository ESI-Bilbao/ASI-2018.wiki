# Motivación

UNIX es un sistema operativo multiplataforma, multiproceso y multiusuario. Multiplataforma
quiere decir que se puede encontrar este sistema operativo en muchas arquitecturas
diferentes de computación, desde arquitecturas multiprocesador, a ordenadores personales o
grandes ordenadores de empresa. Multiproceso es que el sistema permite ejecutar
simultáneamente muchas aplicaciones o instancias de ejecución de programas. En este sentido
existen sistemas UNIX que planifican procesos compartiendo el tiempo, otros que son capaces
de asignar instancias de ejecución a diferentes procesadores de forma simultánea y otros
diseñados para dar respuestas en el rango de tiempo real. Por último la característica
multiusuario quiere decir que en la misma máquina se pueden atender a varios usuarios del
sistema de forma simultánea. Esto es gracias a la característica de multiproceso del sistema
que permite crear contextos de proceso específicos para atender las necesidades de cada
usuario. Antiguamente, los usuarios se conectaban a los ordenadores a través de terminales
“tontos” que no eran capaces de ejecutar procesos computacionales, sino que sólo servían
para interactuar con el usuario vía teclado y pantalla. Las órdenes se comunicaban al
ordenador central a través de la línea de comunicaciones y era ese sistema central
(generalmente una máquina UNIX) la que daba la capacidad de cómputo a un entorno con
múltiples usuarios, terminales y aplicaciones. Como podéis ver, las comunicaciones era algo
intrínseco al diseño original de los sistemas UNIX. Eso ha hecho que casi todos los productos
actuales se basen en sistemas embebidos con la filosofía UNIX. Aprender cómo funcionan
estos sistemas ayudará a los alumnos a entender el mundo de las comunicaciones.
En esta práctica, se pretende que el alumno se familiarice con esta característica de
multiproceso de los sistemas UNIX. Por ello se propone lanzar desde un programa diferentes
instancias de ejecución que pueden ser tanto procesos como hilos de ejecución. Convendría
aprender las diferencias entre programa-proceso-hilo. También se pretende introducir al
alumno en los mecanismos básicos de comunicación entre procesos como son las señales. Las
señales sirven para dar avisos entre procesos para manejar determinadas incidencias. Una
señal en principio no transmite ninguna información más que ella misma ha ocurrido. En el
mundo de las comunicaciones entre terminales de un sistema UNIX, las señales han jugado un
papel fundamental. Muchas de ellas han sido diseñadas para identificar situaciones concretas
de la línea de comunicaciones de un terminal con el ordenador central, y avisar a los
programas de esas situaciones para poder reaccionar. Un ejemplo de ello es la caída de la línea
de comunicaciones de un terminal remoto. Eso supone en un sistema UNIX que todos los
procesos asociados a esa línea deben de finalizarse. Cuando pulsamos la combinación <CTRL>C
de nuestro terminal de teclado estamos simulando esa circunstancia a nuestro terminal y eso
se comunica a los procesos a través de una señal que en principio está programada para
eliminar todos los procesos de esa terminal. 