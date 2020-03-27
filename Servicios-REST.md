Se implementaron estos servicios REST con anotaciones Jersey, utilizado para la entrega de resultados a través de consultas. En la Figura 1 podemos ver el uso de estas anotaciones para la definición del servicio. En ésta misma implementación el servicio ofrecido era la de la búsqueda. 

![Figura 1. Definición servicio REST](img/rest1.png)
_**Figura 1.** Definición servicio REST_

En la Figura 2 se muestra cómo se configuraba el peso de las propiedades más significativas en la búsqueda de información. También se manejaban una serie de parámetros adicionales para especializar la búsqueda, así como la configuración del filtrado de información.

![Figura 2. Configuración del peso de propiedades](img/rest2.png)
_**Figura 2.** Configuración del peso de propiedades_

También se utilizó como EndPoint OAI-PMH (Open Archive Initiative-Protocol for Metadata Harvesting) para exponer datos para su extracción. En estas dos implementaciones se utilizó la definición del índice de ElasticSearch que se hace referencia en esta documentación. En la Figura 3 se muestra una parte de la implementación de este servicio de EndPoint OAI-PMH.

![Figura 3. Implementación EndPoint OAI-PMH](img/rest3.png)
_**Figura 3.** Implementación EndPoint OAI-PMH_