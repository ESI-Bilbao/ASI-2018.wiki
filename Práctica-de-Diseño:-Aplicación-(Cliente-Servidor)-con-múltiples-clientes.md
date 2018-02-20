Generalizar el ejercicio anterior utilizando colas de mensajes para la comunicación entre
diferentes procesos independientes, construyendo un proceso servidor que atienda mensajes
de varios procesos cliente independientes arrancados por diferentes usuarios y proporcione un
servicio de traducción de mensajes de minúsculas a mayúsculas.
El proceso servidor recibirá los mensajes de los diferentes procesos cliente a través de una cola
de mensajes determinada. Procesará cada mensaje y contestará a cada proceso cliente a 
través de la cola de mensajes. Será el proceso cliente quién mostrará en pantalla el mensaje
traducido.
Para poder simular el trabajo de varios procesos clientes de forma simultánea, conviene
modificar el programa cliente para permitir el envío de mensajes de forma desatendida. Es
decir en vez de leer los mensajes desde el teclado, permitir que algunos procesos lancen un
número determinado de mensajes de una lista proporcionada, guardando una temporización
definida a gusto del usuario entre mensajes. Se debe de conservar también el procedimiento
original por si se quisiera realizar pruebas manuales.
### A la hora de pensar en el diseño de la aplicación conviene analizar algunos aspectos como:
* ¿Cómo se distinguen los mensajes de cada proceso cliente en la cola?
* ¿Cómo conoce el proceso servidor donde mandar los mensajes a los procesos cliente?
* ¿Cómo se gestiona la entrega de mensajes de respuesta hacia los procesos cliente?
* ¿En qué estado quedan las colas de mensajes?