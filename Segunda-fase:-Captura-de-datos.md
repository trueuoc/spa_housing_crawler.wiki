## Segunda fase: Captura de datos

<br />
<p align="center">
<img src="https://nhg.secure.footprint.net/-/media/Articles/Green-building-house-Development-Environmental-Conservation-Magnifier-Scrutiny.jpg?t=20170613T101854Z" width='400' class="centerImage">
</p>
<br />
<br />

> El cometido principal de esta 2ª fase es capturar la información de las viviendas en alquiler y venta del portal **idealista.com**. Por cada provincia se genera un archivo csv ([houses_bizkaia.csv](https://github.com/trueuoc/spa_housing_crawler/blob/master/province_houses/houses_bizkaia.csv), [houses_madrid.csv](https://github.com/trueuoc/spa_housing_crawler/blob/master/province_houses/houses_madrid.csv), ...)

### ¿Por qué son necesario estos archivos (houses_bizkaia.csv ...) ?

El dataset **spanish_houses** finalmente se compone integrando toda la información contenida en estos archivos csv provinciales.

### ¿Cómo funciona esta segunda fase?

Una vez se dispone ya del archivo **links.csv**, en esta segunda fase se selecciona una provincia (o varias) y para dicha(s) provincias, se accede a todos los enlaces que contienen las listas de los anuncios. De este modo, tras recorrer estas listas, se almacenan los links de los anuncios, y finalmente, se accede a cada anuncio y se *parsea* el contenido de interés.

<br />
<p align="center">
    <img src="https://github.com/trueuoc/spa_housing_crawler/blob/master/assets/ad.png" width='350' class="centerImage">
</p>
<br />

+ El rastreador que se encarga de recorrer todas las páginas de cada listado de anuncios, acceder luego a cada anuncio, y parsear finalmente la información de interés se puede hallar en el archivo [houses.py](https://github.com/trueuoc/spa_housing_crawler/blob/master/spa_housing_crawler/spiders/houses.py), contenido en la carpeta `spiders`.

Para ejecutar dicho rastreador, se ha escrito un script llamado [main_houses.py](https://github.com/trueuoc/spa_housing_crawler/blob/master/main_houses.py) que automatiza el proceso de leer el fichero *links.csv* y lanzar un rastreador por cada enlace de listados de anuncios. Además, se ha implementado un selector basado en interfaz gráfica para seleccionar la o las provincias de las que se quiera obtener información.

<br />
<p align="center">
    <img src="https://github.com/trueuoc/spa_housing_crawler/blob/master/assets/provinces.png" width='250' class="centerImage">
</p>
<br />

El script [main_houses.py](https://github.com/trueuoc/spa_housing_crawler/blob/master/main_houses.py), como salida, genera una serie de archivos csv (uno por cada provincia seleccionada) que contienen ya información de las casas. Éstos se almacenan en la carpeta `province_houses`.