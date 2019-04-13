## Primera fase: Obtención de links de provincias y zonas

<br />
<p align="center">
<img src="https://www.worldipreview.com/media/image/leone-v-shutterstock-com.jpg" width='250' class="centerImage">
</p>
<br />
<br />

> El cometido principal de esta 1ª fase es obtener todos los links que contienen listados de los anuncios de viviendas en alquiler y venta del portal **idealista.com**. Estos links se almacenan en el fichero [links.csv](https://github.com/trueuoc/spa_housing_crawler/blob/master/additional_csv/links.csv).

### ¿Por qué es necesario este archivo (_links.csv_)?

El rastreador que alimenta el dataset de **spanish_houses** requiere como punto de partida un fichero que contenga los enlaces de las páginas en los que se halla el listado de anuncios

### ¿Cómo funciona esta primera fase?

La página **idealista.com** contiene una gran cantidad de viviendas en venta y alquiler. A la hora de obtener la información de estas viviendas, la forma más sencilla es accediendo al listado general de anuncios de cada provincia, y yendo página por página obteniendo los links de cada uno de los anuncios. Así, una vez se han obtenido los links de los anuncios, a continuación se bucea en cada uno ellos y se obtiene desde la ficha propia de cada vivienda la información que se requiere.

<br />
<p align="center">
    <img src="https://github.com/trueuoc/spa_housing_crawler/blob/master/assets/ad_list.png" width='350' class="centerImage">
</p>
<br />



Sin embargo, cada listado de anuncios tiene un límite de 60 páginas (equivalente a 1800 links de anuncios), independientemente del número de viviendas en venta/alquiler que contenga cada provincia. Por este motivo, a la hora de desarrollar el rastreador, se ha optado por acceder al listado, no de cada provincia, sino de cada zona que contiene cada provincia, para así, poder almacenar listados de anuncios de no más de 1800 links. Además, en aquellos casos en los que dichas zonas también tuvieran más de 1800 anuncios, se ha implementado un mecanismo por el cual el rastreador va accediendo a subzonas, distritos, barrios, o finalmente, calles, siempre con la clara motivación de poder recoger el total de las casas de cada provincia que se almacenan en el portal.

Esta decisión de no limitarse a 1800 casas por provincia, sin embargo, tiene un precio. Y es la necesidad de tener que desarrollar rastreadores previos al rastreador que finalmente obtendrá la información de las casas. En concreto, se han implementado 2:

+ Un rastreador que, primero, obtiene los enlaces de las provincias disponibles (más de 100, teniendo en cuenta que los links de alquiler y venta son distintos)
+ Y luego otro rastreador que, para cada provincia obtenida en la fase anterior, extrae todos los links que permitan una captura final de todas las viviendas. (en total, más de 2000 enlaces). 

Estos 2 rastreadores están implementados en los scripts [getZones.py](https://github.com/trueuoc/spa_housing_crawler/blob/master/spa_housing_crawler/spiders/getZones.py) y [getLinks.py](https://github.com/trueuoc/spa_housing_crawler/blob/master/spa_housing_crawler/spiders/getLinks.py) respectivamente, ambos contenidos en la carpeta `spiders`. Para automatizar el lanzamiento de estos rastreadores, se ha escrito un script principal llamado [main_zones.py](https://github.com/trueuoc/spa_housing_crawler/blob/master/main_links.py) que, si se ejecuta, se encarga primero de lanzar el primer rastreador - generando como salida un csv con los links de todas las provincias-, y después lanza los segundos rastreadores de forma iterativa (uno por cada provincia), obteniendo así todos los links de todas las provincias. Los 2 archivos generados se llaman [zones.csv](https://github.com/trueuoc/spa_housing_crawler/blob/master/additional_csv/zones.csv) y [links.csv](https://github.com/trueuoc/spa_housing_crawler/blob/master/additional_csv/links.csv) respectivamente, y están contenidos en la carpeta `additional_csv`.