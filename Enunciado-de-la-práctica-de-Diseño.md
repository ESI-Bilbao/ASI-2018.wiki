Crea un programa que al ejecutarse se desdoble el proceso padre en otros dos procesos hijos.
El proceso padre se quedará dormido e igualmente ocurrirá con el primer hijo. El segundo hijo
estará pendiente del teclado (proceso de teclado) esperando recoger una orden del operador
que le indique si envía una señal al proceso padre, si lo hace al hijo o si finaliza la
comunicación. Cada proceso mandará un mensaje a la pantalla al recibir la señal del proceso
de teclado y continuará pendiente de recibir más señales.
Por otro lado, el proceso de teclado debe tener una opción para construir un mensaje en un
fichero llamado “mensaje” que será traducido de minúsculas a mayúsculas por un thread del
proceso hijo primero. La traducción se realizará cuando el proceso teclado envíe una señal al
proceso hijo primero que le dé a entender que el mensaje está ya disponible para su
traducción. El resultado de la traducción aparecerá en pantalla informando el thread de qué
proceso lo ha realizado.
En el menú del proceso de teclado se contemplará una opción para cerrar el programa de una
forma ordenada. 