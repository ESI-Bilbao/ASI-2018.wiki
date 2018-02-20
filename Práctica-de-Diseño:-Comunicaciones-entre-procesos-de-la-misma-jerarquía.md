## Caso de comunicaciones entre procesos de la misma jerarquía
Crea un programa cuyo proceso padre se desdoble en dos procesos hijos que utilicen un pipe
para comunicarse. El pipe servirá para mandar mensajes del proceso hijo 1 al hijo 2. El proceso
hijo 1 recogerá mensajes del teclado y utilizando el pipe se los mandará al otro proceso hijo 2
que traducirá el mensaje recibido a mayúsculas y lo presentará en pantalla.
## Caso de comunicación entre procesos independientes (Cliente/Servidor)
Ahora se trata de comunicar dos procesos que ejecutan dos programas diferentes. Uno como
cliente y otro como servidor. EL cliente debe recoger un mensaje del teclado y enviarlo al
proceso servidor a través de uno de los recursos de comunicaciones propuestos. El servidor
recogerá el mensaje a través de ese recurso y después de procesarlo (p.e. traducirlo a
mayúsculas) devolvérselo al proceso cliente por el mismo u otro recurso de comunicaciones
entre procesos.
En un caso se propone utilizar named-pipes como recurso de comunicaciones.
En otro caso se propone utilizar las colas de mensajes del sistema como recurso de
comunicaciones.
### Una vez implementados los diferentes mecanismos conviene observar las siguientes
cuestiones:
* ¿Qué ventajas tiene un mecanismo sobre otro (pipes vs named-pipes vs mensajes)?
* ¿Cómo se han creado los named-pipes?
* ¿Qué cosas hay que tener en cuenta al utilizar los named-pipes en cuanto a la forma de abrirlos?
* ¿Qué límites imponen la comunicación entre procesos a través de pipes, named-pipes o colas de mensajes?
* Busca con utilidades del sistema los recursos (named-pipes, colas de mensajes) que crees que está manejando el S.O. y comprueba su estado.
