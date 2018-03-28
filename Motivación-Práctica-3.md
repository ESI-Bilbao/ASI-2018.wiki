Cuando se quiere compartir datos entre dos procesos que están en la misma máquina, uno de los
mecanismos más utilizados es la creación de un segmento de memoria compartida. De esta forma
ambos procesos pueden ver simultáneamente el contenido de esa memoria. Sin embargo, este
mecanismo de comunicaciones tiene el inconveniente que los procesos que comparten ese segmento
de memoria no tienen consciencia de cuando algún otro proceso puede estar usando a la vez los
mismos datos que otro, con lo cual pueden producirse problemas de concurrencia que pueden llegar a
corromper el recurso o la forma de interpretar el contenido de esa memoria. Por ello surge la necesidad
de hacer una gestión adecuada de ese recurso compartido y es preciso disponer de mecanismos de
arbitrio cuando se quiere acceder a partes críticas de ese recurso. El diseñador debe ser consciente de
esta necesidad y debe proponer los mecanismos adecuados para resolver los problemas. Por todo ello
es muy común usar de forma combinada el acceso a segmentos de memoria compartida con
mecanismos de arbitrio como los semáforos.