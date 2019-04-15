# Medidas contra bloqueo permanente

Dada la ingente cantidad de peticiones que requiere la obtención de información del portal **idealista.com**, se han tomado una serie de medidas para lograr que éste se acabe pudiendo realizar:

<br />

## Evitar bloqueos

+ Con ánimo de evitar bloqueos, se ha añadido un middleware llamado **Random-Useragent** que hace que el rastreador utilice un User-Agent distinto por cada petición.
+ Además, se ha añadido otro middleware llamado **Rotating Proxies** para hacer que las peticiones fueran hechas desde distinta dirección cada vez
+ Por la misma razón, se han limitado las peticiones concurrentes, y se ha instaurado un retardo de 1 segundo por petición, además de distintos retardos entre distintos procesos iterativos
+ Asimismo, se ha incluido la obligación de verificar y respetar el fichero `robots.txt`

<br />

## Reinicio y recuperación de enlaces tras bloqueo

Aún y todo, si bien las medidas tomadas permiten una obtención satisfactoria de la información, no evitan del todo que, de cuando en cuando, se produzcan bloqueos. Para que estos bloqueos no resulten permanentes, se han eliminado los reintentos tras caída, y en su lugar, se han instaurado una serie de temporizadores que detienen las peticiones por un tiempo.

Además, se ha implementado un mecanismo para ir almacenando temporalmente todas las peticiones de páginas denegadas para que, pasado un tiempo considerable, se vuelva a intentar de forma automatizada.