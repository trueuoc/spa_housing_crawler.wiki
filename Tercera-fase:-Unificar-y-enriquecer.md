## Tercera fase: Unificar y enriquecer

<br />
<p align="center">
<img src="https://nhg.secure.footprint.net/-/media/Articles/Green-building-house-Development-Environmental-Conservation-Magnifier-Scrutiny.jpg?t=20170613T101854Z" width='400' class="centerImage">
</p>
<br />
<br />

> La idea de esta ultima fase reside en unificar cada fichero obtenido en la segunda fase y a su vez añadir a cada provincia escaneada datos de interés para entender posibles diferencias de precios entre provincias.

### ¿Cómo funciona esta segunda fase?
Cuando se han obtenido todas las casas de las diferentes provincias se va proceder a extraer datos de interés de la web de [Instituto Nacional de Estadistica](http://www.ine.es) de cara a añadir mas información a cada registros. El proceso entrara en las diferentes webs de datos que se han seleccionado y extraerá los datos de las tablas de 2018.
Una vez se dispone de estos datos y con la ayuda de un notebook en jupyter, se unificaran todos los ficheros de casas y a su vez, se añadirá los datos del INE y de las rentas medias de cada provincia (estas rentas se descargaron en csv de: [agencia tributaria](https://www.agenciatributaria.es/AEAT/Contenidos_Comunes/La_Agencia_Tributaria/Estadisticas/Publicaciones/sites/irpfCodPostal/2016/jrubikf15b9305df2e5d53b0bbd20afaea102233fc84fd9.html) y [eustat](http://www.eustat.eus/bankupx/pxweb/es/spanish/-/PX_2380_rpf_rp22_2p.px#axzz5kVI8ElHo)) para finalmente generar un CSV llamado spanish_houses.csv.

El proceso para realizar esta fase será:
+ Ejecutar el script: main_additional.py
+ Abrir el notebook y ejecutar cada fila

### Por que usar jupyter y no otro script
Dado que estamos hablando de nombres de poblaciones y no de identificadores únicos (números) y que estas poblaciones pueden llamarse de diferente manera según el idioma de la población, se puede dar el caso de que se produzca algún error a la hora de unificar la información. Por este motivo, creemos que es mas fácil, en caso de error repararlo.