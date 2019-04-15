# Spanish Housing crawler:

<br />
<p align="center">
<img src="https://github.com/trueuoc/spa_housing_crawler/blob/master/assets/image.png" width='400' class="centerImage">
</p>
<br />

Este proyecto ha sido desarrollado por **Marcos Rullan** y **Haritz Laboa**, en el marco de la asignatura Ciclo y vida de los Datos del máster de Ciencia de Datos de la UOC.

En él se ha implementado un rastreador mediante **Scrapy** que, mediante la técnica de *web scraping* obtiene información sobre venta y alquiler de viviendas de España. Mayormente, los datos se han extraído del portal **idealista.com**. 

Dada la enorme cantidad de viviendas que hay en el portal, y dada también la clara motivación académica del proyecto, se ha buscado practicar un scraping respetuoso que no generase en ningún momento una gran cantidad de tráfico en poco tiempo. Por ello, se ha optado por implementar el rastreador de forma modular con 3 fases que pueden ser ejecutadas en momentos distintos:

<br />

+ [1.fase: Obtención de links](https://github.com/trueuoc/spa_housing_crawler/wiki/Primera-fase:-Obtención-de-links)
+ [2.fase: Captura de datos](https://github.com/trueuoc/spa_housing_crawler/wiki/Segunda-fase:-Captura-de-datos)
+ [3.fase: Unificar y enriquecer](https://github.com/trueuoc/spa_housing_crawler/wiki/Tercera-fase:-Unificar-y-enriquecer)
+ [Anexo: Medidas contra bloqueo permanente](https://github.com/trueuoc/spa_housing_crawler/wiki/Medidas-contra-bloqueo-permanente)