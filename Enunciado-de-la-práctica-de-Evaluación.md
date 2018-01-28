El alumno debe realizar un programa denominado <client.c> que se ejecutará como <./client>
en el directorio de trabajo donde reside el programa <./monitor-1>. El programa monitor
propone la realización de 6 ejercicios que deben realizarse en un único programa de forma
secuencial. Con el fin de facilitar la sincronización con el programa monitor, es conveniente
que el programa cliente espere la intervención del usuario para avanzar en la ejecución de los
diferentes ejercicios (mediante la pulsación de una tecla, por ejemplo).

## Ejercicio 1: Enviar señales

El programa monitor esperará durante un minuto a recibir la señal SIGUSR1 desde el proceso
<client>. Cuando esto se produzca desvelará el secreto <1>.
El programa <client> debe, inicialmente, recoger como parámetro de la línea de comandos un
dato que le informe del número de proceso del programa monitor. Después de enviar la señal
SIGUSR1 al proceso monitor, el cliente deberá dormir durante 5 segundos.

## Ejercicio 2: Recibir señales
Para avisar al monitor del comienzo de la prueba, el cliente debe inicialmente enviar la señal
SIGUSR1 al proceso monitor. Éste esperará la señal durante unos segundos después de
seleccionada la opción adecuada.
Cuando se reciba la señal de arranque, el proceso monitor enviará al proceso cliente la señal
SIGUSR2 y esperará recibir como respuesta, de forma inmediata, un “eco” consistente en la
señal SIGUSR2 enviada desde el proceso <client>.
Si todo se realiza de forma correcta el proceso monitor desvelará el secreto <2>

## Ejercicio 3: Crear procesos
Para avisar al monitor del comienzo de la prueba, el cliente debe inicialmente enviar la señal
SIGUSR1 al proceso monitor. Éste esperará la señal durante unos segundos después de
seleccionada la opción adecuada.
El proceso <client> debe enviar la señal SIGUSR1 de arranque de la prueba y después de un
segundo proceder a la creación de dos procesos hijos denominados <hijo 1> e <hijo 2>. Para
avisar de la finalización del ejercicio el cliente enviará al monitor de nuevo la señal SIGUSR1.
Entre las dos señales SIGUSR1 de arranque y finalización no debe transcurrir más de 2
segundos. Si todo se realiza de forma correcta el proceso monitor desvelará el secreto <3>

## Ejercicio 4: Crear hilos
El proceso <hijo 1> del programa <client> debe permanecer a la espera de la señal SIGUSR2
para lanzar un hilo de ejecución que presente en la pantalla datos de su actividad cada cinco
segundos durante un tiempo de 20 segundos aproximadamente.
El proceso monitor, al activarse la opción, mandará un número aleatorio de señales SIGUSR2 al
proceso <hijo 1> para la activación de hilos, durante un periodo máximo de 20 segundos. El
alumno debe conocer cuántos hilos se han activado. Si todo se realiza de forma correcta el
proceso monitor desvelará el secreto <4> 

## Ejercicio 5: Contar señales
Para avisar al monitor del comienzo de la prueba, el cliente debe inicialmente enviar la señal
SIGUSR1 al proceso monitor. Éste esperará la señal durante unos segundos después de
seleccionada la opción adecuada.
Posteriormente el proceso monitor enviará al proceso <hijo 2> del programa <client> una
señal SIGUSR1 para avisar del inicio de un periodo de prueba que durará unos 60 segundos.
Durante ese periodo el proceso monitor enviará una serie de señales SIGUSR2 aleatorias que el
cliente debe contar y responder a ellas en tiempo con otra señal SIGUSR2 de eco. El periodo de
prueba finalizará cuando el cliente reciba otra señal SIGUSR1.
Se trata de que el proceso <hijo 2> del programa <client> cuente el número de señales
SIGUSR2 que el proceso monitor le ha enviado en un periodo de tiempo señalizado por dos
señales SIGUSR1. Si todo se realiza de forma correcta el proceso monitor desvelará el secreto
<5>

## Ejercicio 6: Cerrar aplicación
Para avisar al monitor del comienzo de la prueba, el cliente debe inicialmente enviar la señal
SIGUSR1 al proceso monitor. Éste esperará la señal durante unos segundos después de
seleccionada la opción adecuada.
El cliente debe enviar la señal SIGUSR1 de arranque de la prueba y después de esperar un
segundo proceder al cierre de la aplicación cliente de forma ordenada. No deben quedar
procesos descolgados, ni en estado <zombie>. El monitor supervisará que se ha realizado todo
de forma correcta en un tiempo máximo de dos segundos y en ese caso revelará el secreto <6>

