Integración con Elasticsearch para la indexación de datos y búsqueda de información. Se utilizó el API de ElasticSearch ver.6.0.1, se hizo la definición del Schema del índice para soportar el Modelo de Datos utilizado en la aplicación. También se utilizó una herramienta Kibana 6.1.1 que es de ElasticSearch para hacer consultas y cambios al Schema. En la Figura 1, se muestra una parte de la definición del Schema utilizado.

![Figura 1. Definición Schema](img/elastic2.png)
_**Figura 1.** Definición del Schema del Índice_


El API de Elasticsearch utilizado es la de Java en donde se mandaba a Indexar la información, y si esta información en el índice ya existía se actualizaba. En la Figura 2, se muestra una parte de la implementación de el uso de esta API.

![Figura 2. Uso de API para indexar información.](img/elastic1.png)
_**Figura 2.** Uso de API para indexar información._

## Pasos para integrar SWBForms con ElasticSearch

1. Revisar versión del ElasticSsearch ver.6.0.1 a utilizar e incluirla como dependencia de la aplicación. Revisar que sea API para utilizarla en Java. En ña Figura 3, se agregan las dependencias a la aplicación de Elasticsearch.

Puedes descargarlo en: [https://www.elastic.co/es/downloads/elasticsearch](https://www.elastic.co/es/downloads/elasticsearch)

![Figura 3. Dependencias Elasticsearch](img/elastic3.png)

_**Figura 3.** Dependencias Elasticsearch_

2. Generar clase de Java en donde se hace referencia a ésta librería.