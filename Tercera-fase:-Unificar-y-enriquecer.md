## Tercera fase: Unificar y enriquecer

<br />
<p align="center">
<img src="https://blog.schneider-electric.com/wp-content/uploads/2015/07/Data-integration-blog.jpg" width='400' class="centerImage">
</p>
<br />
<br />

> La idea de esta ultima fase reside en unificar cada fichero obtenido en la etapa anterior, a la par que integrando información socio-económica provincial. De este modo, a la salida de esta última fase, se generará el dataset final de **spanish_houses**

<br />

### ¿Cómo funciona esta tercera fase?
Para esta tercera fase, se han añadido datos extraídos de la [agencia tributaria](https://www.agenciatributaria.es/AEAT/Contenidos_Comunes/La_Agencia_Tributaria/Estadisticas/Publicaciones/sites/irpfCodPostal/2016/jrubikf15b9305df2e5d53b0bbd20afaea102233fc84fd9.html) y [eustat](http://www.eustat.eus/bankupx/pxweb/es/spanish/-/PX_2380_rpf_rp22_2p.px#axzz5kVI8ElHo), los cuales pueden encontrarse en los siguientes archivos:

+ [rentas_PV.csv](https://github.com/trueuoc/spa_housing_crawler/blob/master/additional_csv/rentas_PV.csv)
+ [rentas_espanya.csv](https://github.com/trueuoc/spa_housing_crawler/blob/master/additional_csv/rentas_espanya.csv)

Una vez incorporados dichos ficheros, se ha generado un rastreador llamado [main_additional.py](https://github.com/trueuoc/spa_housing_crawler/blob/master/main_additional.py) para recolectar más datos socio-económicos, esta vez del [Instituto Nacional de Estadistica](http://www.ine.es):

+ [addinfo.csv](https://github.com/trueuoc/spa_housing_crawler/blob/master/additional_csv/addinfo.csv)

Finalmente, una vez obtenidos todos los datos adicionales necesarios, por medio del notebook de jupyter [concat all houses files.ipynb](https://github.com/trueuoc/spa_housing_crawler/blob/master/concat%20all%20houses%20files.ipynb) se han integrado los datos de viviendas de todas las provincias extraídas en la etapa anterior, junto con los datos socio-económicos provinciales, creando finalmente el fichero que contiene el dataset definitivo:

+ [spanish_houses.csv](https://github.com/trueuoc/spa_housing_crawler/blob/master/spanish_houses.csv)

<br />

### ¿Por que emplear un notebook de Jupyter para integrar los datos?
Debido a la necesidad de unificar poblaciones mediante su nombre, y no mediante id-s únicos numéricos, el análisis de integración resulta más apropiado llevarlo a cabo con un *notebook* que con un script tradicional.