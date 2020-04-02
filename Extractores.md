Estos Extractores de datos se pueden definir a través de la misma herramienta y ser ejecutados cada determinado tiempo. Permitiendo recuperar información de servicios REST y actualizar información en la aplicación dependiendo de la información obtenida. En la siguiente liga se encuentra una mejor explicación de la definición y uso de los extractores.

[Explicación de los Extractores de datos o DataExtractors](/SWBForms2/SWBFormsGettingStarted/wiki/DataExtractors)

La forma en que se definen es a través de la misma herramienta en el "Menú del Programador" en la sección del DataManager y seleccionar "DataExtractors". Se mostrará una lista de los existentes y en la parte inferior en "**+**" al darle clic se agregara uno a la lista. Tendrás que capturar el Identificador, Descripción, DataSource, Tiempo Inicial, Unidad Inicial, Tiempo y Unidad. También se puede activar sí se marca la casilla de "Active". En la Figura 1 se muestra la lista de DataExtractors.

![Figura 1. Lista de DataExtractors](img/pa_extractor1.png)
_**Figura 1.** Lista de DataExtractors_

Cada DataExtractor cuenta con tres secciones "**Start**","**Extract**" y "**Stop**". En Start es en donde se define que va hacer el extractor cuando se activa. En Extract se define qué tarea se va a ejecutar cada determinado tiempo. En el Stop es lo que va hacer el Extractor cuando se desactiva. En la Figura 2 se muestran las diferentes secciones del DataExtractor que se deben de implementar, dando la funcionalidad que se requiera.

![Figura 2. Diferentes secciones del DataExtractor](img/pa_extractor2.png)
_**Figura 2.** Diferentes secciones del DataExtractor_

### Usos de los DataExtractors

Algunos ejemplos en lo que se podrían utilizar:

1. Actualización de Catálogos
2. Extracción de datos para la toma de desiciones
3. Actualización de estatus de registros dependiendo la información recibida.