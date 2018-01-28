Estas indicaciones están enfocadas en proponer una metodología sencilla de trabajo en 
laboratorio que pueda servir para formar suficientemente al alumno para conseguir sus 
objetivos. Algunos aspectos que se deberían practicar en el tiempo de laboratorio son los
siguientes:
1. Familiarizarse con el entorno de desarrollo. Es aconsejable utilizar una consola pues es
la interfaz estandarizada de cualquier sistema UNIX y el uso de aplicaciones con salida 
textual es importante para formar a los alumnos en la administración de este tipo de
sistemas. En este sentido se aconseja: (a) utilizar el editor vi como editor de
programas, (b) compilar con gcc, (c) organizar el proceso de compilación con make,
etc.
2. De cara a esta práctica y a otras posteriores, conviene que el alumno se familiarice con
el mecanismo de recogida de parámetros de la línea de comandos desde la función
main(). Al menos el manejo de los parámetros argc y argv de esa función main es 
importante. Para alumnos más avanzados se propone que aprendan a manejar el
estándar de tratamiento de parámetros de UNIX consultando el manual de getopt().
3. Aunque en el enunciado de la práctica adicional se propone una jerarquía clara de
procesos, reflexionar sobre qué procesos se van a ejecutar y qué función va a realizar
cada proceso en la aplicación. Hacer un programa sencillo que despliegue los procesos
y, posteriormente, monitorizarlos desde el sistema con ps, top, etc. Pensar bien en qué 
información maneja cada proceso para decidir quién debe realizar qué funciones
dentro de la jerarquía.



![](https://github.com/ESI-Bilbao/ASI-2018/blob/images/croquis-p1-c1.png =250x)




4. Monitorizar los procesos y threads creados con los comandos del sistema ps, top, etc.
Se pueden mandar señales desde comando kill de la Shell para poder realizar pruebas.
5. En la aplicación se debe interactuar con el usuario mediante un menú. Centrar los
esfuerzos en recoger del teclado la opción de un usuario de selección de un menú. Se
desaconseja utilizar scanf() pues esta llamada sirve para entradas formateadas y los
usuarios difícilmente se ajustan a un formato. Se aconseja estudiar como leer de la
entrada estándar con fgets() y si se quiere identificar un formato determinado utilizar
funciones de transformación de strings como atoi() e incluso sscanf(). Con estas ideas
hacer una función de selección de opciones en menú.
6. Hay que saber programar la recepción de una señal (signal()) y saber enviar las señales
adecuadas (kill()). En sistemas UNIX las señales están ya definidas y muchas de ellas
están asociadas a determinadas funciones. Conviene aprender el uso estándar de
algunas de ellas. Consultar el manual con el comando man de algunas de esas
funciones (Ej: man –a signal). La sección SEE ALSO permite ver comandos y funciones
asociadas. Aprender cómo se organiza el man de UNIX en secciones es de interés. La
sección de funciones es la 2, así que si queremos saber la información de una función
se debe usar p.e. man 2 signal.
7. En la aplicación se debe manejar un fichero para introducir un mensaje que debe ser
traducido por otro proceso que debe leerlo y traducirlo en pantalla a mayúsculas. Las
operaciones sobre ficheros de texto se pueden realizar con open(), close(), read(),
write() que son llamadas estándares o con fopen(), fclose(), fread() y fwrite() que son
similares pero de un mayor grado de abstracción para el sistema. En principio se
aconseja usar estás últimas pues permiten controlar el tamaño de los búferes
intermedios. Estudiarlas con man 2.
8. Hacer una función sencilla de traducción de cadenas de minúsculas a mayúsculas. Esta
función se puede llamar toupper_str() y se puede apoyar en las macros toupper() para
traducir cada carácter de la cadena a mayúsculas. Analizar qué diferencia hay entre
macro y función. 