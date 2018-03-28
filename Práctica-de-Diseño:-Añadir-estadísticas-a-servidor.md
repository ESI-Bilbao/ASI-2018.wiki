Introducir en la aplicación desarrollada en el ejercicio anterior (2a) un mecanismo de intercambio de
datos entre los procesos servidor y clientes a través de memoria compartida. Crear un segmento de
memoria compartida para mantener información estadística sobre los mensajes que envían los clientes
y los que traduce el servidor. El diseño es libre, pero se espera que el alumno establezca problemáticas
de acceso concurrente que deban ser resueltas mediante semáforos. Utilizando este segmento de
memoria, cada proceso mantendrá actualizados determinados valores de interés. Por ejemplo el
proceso servidor mantendrá un contador con los mensajes que va traduciendo, los que puede tener
pendientes de traducción, la longitud media de ellos, el número de caracteres recibidos, etc. También es
importante conocer en todo momento el número de sesiones activas (procesos clientes en
funcionamiento).
Además, se pide construir un proceso monitor que permita desde otra pantalla visualizar el estado de
todos los parámetros estadísticos disponibles en el segmento de memoria compartida. En aquellas
zonas de memoria que se detecten secciones críticas conviene utilizar semáforos que gestionen los
accesos a los recursos de forma simultánea.
Definir un mecanismo por el cual, exista un límite (supongamos 2) en el número de procesos cliente en
servicio simultáneo, esto supone que si se quiere ejecutar un tercer proceso cliente éste deberá esperar
a que finalicen alguno de los anteriores antes de participar en el sistema de comunicaciones.
Una ampliación de interés es el uso de parte de la memoria compartida para intercambio de los propios
mensajes.