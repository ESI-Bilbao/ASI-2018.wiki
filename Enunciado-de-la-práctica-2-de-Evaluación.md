El alumno debe realizar un programa denominado <client.c> que se ejecutará como <./client>
en el directorio de trabajo donde reside el programa <./monitor2>. El programa monitor
propone la realización de 7 ejercicios que pueden ejecutarse de forma independiente pero que
están enunciados pensando en que se hagan de forma progresiva.
## Ejercicio 1: Leer mensajes de un named-pipe
El programa monitor creará, en el sistema de ficheros, un dispositivo tipo fifo (fifo1)
denominado “/tmp/fifo_monitor_1” y esperará durante un tiempo a que el proceso cliente
abra el dispositivo para realizar una lectura de un mensaje. Cuando el monitor detecte que el
cliente ha abierto el dispositivo procederá a escribir un mensaje de texto con formato “<999>”
donde indicará el secreto <1> que el alumno debe desvelar. El proceso monitor no conocerá de
momento si el proceso cliente ha identificado adecuadamente el secreto pero en el ejercicio 2
lo podrá descubrir. Para ello el proceso cliente debe guardar el secreto obtenido y mantener el
fifo1 abierto disponible para su uso.
## Ejercicio 2: Escribir mensajes en un named-pipe
El proceso monitor esperará durante un tiempo a que el programa cliente cree un dispositivo
fifo (fifo2) denominado “/tmp/fifo_monitor_2” que será utilizado para mandar mensajes del
cliente al monitor. Cuando aparezca ese recurso el proceso monitor lo abrirá para leer
mensajes de él. El primer mensaje que se espera recibir es un texto con formato “<999>”
donde se indique el secreto <1> obtenido en el primer ejercicio. Al recibir este mensaje el
monitor resolverá si es correcto o no el secreto <1> y enviará por el fifo1
(“/tmp/fifo_monitor_1”) un mensaje con formato “<999>” indicando el secreto <2>. El
programa cliente tendrá que leer ese mensaje y responder en eco por el fifo2
(“/tmp/fifo_monitor_2”) de forma inmediata con el mismo formato “<999>” el secreto <2>.
## Ejercicio 3: Leer mensajes de una cola de mensajes según SYS V
El proceso monitor creará una cola de mensajes según el estándar de SYS V para intercambiar
mensajes con el proceso cliente. Esta cola de mensajes tendrá por clave de acceso un número
long que coincidirá con la representación en hexadecimal de la parte numérica del DNI del
alumno. Es decir que si el DNI es “12345678G”, el hexadecimal que representa su clave es
0x12345678L (la L final informa al compilador que se debe representar este número como un
long en memoria). El monitor enviará un mensaje a esa cola cuyo tipo coincidirá con la clave
secreta <3> y cuyo contenido indicará la clave secreta <4> según el formato “<999>”. El
proceso cliente debe guardar estos dos secretos para comunicarlos posteriormente.
Cada vez que el alumno seleccione la opción 3, el monitor eliminará de la cola de mensajes
todos los mensajes y procederá a escribir de nuevo en la cola un sólo mensaje con los secretos
<3> (en el tipo de mensaje) y <4> (en el contenido con formato “<999>”).
## Ejercicio 4: Escribir mensajes en una cola de mensajes (SYS V)
El proceso monitor destruirá (si existe) la cola de mensajes que tiene como clave el DNI del
alumno en hexadecimal (Ej: 0x12345678L). Debe ser el cliente quién construya el recurso de
nuevo con esa clave para poder comunicarse con el monitor. El proceso monitor testeará
durante un tiempo determinado la existencia de la cola de mensajes con la clave del alumno y
cuando detecte su presencia procederá a leer un primer mensaje que el proceso cliente debe
introducir en esa cola. No importa el tipo de mensaje que se utilice. El contenido tendrá el
formato “<999><888>” donde 999 codificará el secreto <3> y 888 el secreto <4>. Al recibir
esto, el monitor indicará si el descubrimiento de cada secreto es correcto o no. Si, al menos, el
formato del mensaje es adecuado, independientemente que el secreto <3> y <4> estén bien
identificados, el proceso monitor desvelará el secreto <5> en pantalla.
## Ejercicio 5: Leer mensajes de determinado tipo de una cola de mensajes (SYS V)
Al seleccionar esta opción, el proceso monitor comprobará si existe la cola de mensajes con la
clave del alumno. Si existe, eliminará todos los mensajes pendientes de la cola de mensajes. Si
no existe creará la cola de mensajes de nuevo. Posteriormente, el proceso monitor introducirá
una serie de mensajes de diferente tipo en la cola de mensajes. Sólo uno de esos mensajes
tendrá como tipo un long que coincidirá con el pid del proceso cliente y llevará como
contenido una cadena con formato “<999>” donde estará codificado el secreto <6>. Se espera
que el cliente sea capaz de recoger ese mensaje únicamente de la cola y que guarde el secreto
para comunicárselo al monitor en el ejercicio siguiente.
## Ejercicio 6: Escribir mensajes de determinado tipo en una cola de mensajes (SYS V)
El proceso monitor comprobará si existe la cola de mensajes con la clave correspondiente al
DNI del alumno. SI no existiese la creará. Posteriormente esperará a recibir un mensaje del
tipo correspondiente al pid del proceso monitor con el formato “<999>” en su contenido. Si
recibe este mensaje con el formato adecuado descubrirá el secreto <7> dando por entendido
que el alumno sabe escribir mensajes en la cola de determinado tipo. Si además el valor
numérico contenido en el mensaje (999) coincide con el secreto <6> dará por buena la
realización del ejercicio 5. Es decir, el mensaje que debe enviar el proceso cliente debe ser del
tipo correspondiente al pid del proceso monitor, y debe codificar el secreto <6> en el
contenido del mensaje con formato “<999>”. 
## Ejercicio 7: Eliminar los recursos de comunicaciones IPCs creados
Se espera que el proceso cliente, sea capaz de eliminar los recursos utilizados. Cuando se
active la opción, el proceso monitor comprobará que los recursos están disponibles y esperará
un mensaje cualquiera del cliente a través de la cola de mensajes con tipo el pid del monitor.
Este mensaje servirá de inicio de la prueba. Unos segundos después, el monitor, comprobará
que el proceso cliente ha eliminado del sistema los recursos. Si es así, descubrirá el secreto
<8>.