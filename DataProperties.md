En este capítulo, se explicarán las capacidades para el desarrollo de formularios de SWBForms mediante la explicación del desarrollo de una aplicación Web de una tienda de venta de productos de conveniencia (como una tienda OXXO). En la figura 1, se muestra  la pantalla principal de este sistema que servirá de base para mostrar todas las capacidades que SWBForms tiene para el desarrollo de aplicaciones Web.

![Figura 1. Pantalla principal del sistema de venta de productos de una tienda de conveniencia (aplicación web ejemplo desarrollado en este manual)](img/dataprop1.png)

Un elemento clave para el desarrollo de aplicaciones es la creación de formularios que permitan al usuario introducir información al sistema. 

![Figura 2. Formulario para alta de un producto dentro del sistema de ventas de productos por internet de una tienda de conveniencia.](img/dataprop2.png)

Para el desarrollo de formularios mediante SWBForms se debe primero entender que en esta plataforma de desarrollo hay una estrecha relación entre el diseño de un formulario y los datos que procesa por dicho formulario, dichos datos se almacenan en fuentes de datos (datasources). Es así como el primer paso para la creación de un formulario mediante SWBForms es la creación de las fuentes de datos. Una fuente de datos es un  almacén de datos asociados lógicamente. A nivel de lógica de programación una fuente de datos es una clase de objetos por lo que a  lo largo de este manual usaremos indistintamente el término clase o fuente de datos. A nivel de programación se trabaja con clases para el almacenamiento de información en SWBForms y a nivel de almacenamiento se trabaja  con datos la transformación entre objetos y datos se realiza mediante una capa especial de SWBForms conocida como datamanager. La creación de una clase para el almacenamiento de datos se realiza en SWBForms mediante la instrucción eng.dataSources.Todas las definiciones de las fuentes de datos se almacenan en SWBForms en un archivo especial llamado datasources.js. Por ejemplo en la aplicación modelo que se explica a lo largo de este manual se requiere almacenar la información de los usuarios del sistema de venta de productos de conveniencia, por lo que es necesario crear una clase para dicha información. La figura 39 muestra la definición de la clase Person que se usa para almacenar la información de los usuarios del sistema.

![Figura 3. Ejemplo de la definición de la clase Person en SWBForms](img/dataprop3.png)

Una vez creada una fuente de datos es posible crear un formulario que procese dichos datos. Los formularios en SWBForms se crean como archivos .jsp con una estructura de código mínima como se muestra en el ejemplo de la figura 40. Una aplicación SWBForms se compone fundamentales de archivos .jsp y archivos javascript. 

![Figura 4. Estructura mínima de un documento JSP para la creación de formularios mediante SWBForms.](img/dataprop4.png)

Para comenzar a crear un formulario mediante SWBForms se debe de incluir las siguientes líneas de código dentro de la etiqueta <head> de un archivo JSP, ver la Figura 5.

![Figura 5. Etiquetas iniciales para la creación de un formulario en SWBForms.](img/dataprop5.png)

Las etiquetas de la figura 41 indican por un lado los scripts de referencia para el uso de SWBForms y la ubicación del archivo de definición de las fuente de datos dentro de la estructura de la aplicación que se está desarrollando. En este ejemplo el archivo de configuración de las fuentes de datos (datasources.js) se encuentra en la dirección /work/jsp/datasources.js. 

Adicionalmente dentro de la etiqueta <body> del documento JSP se adicionan las siguientes líneas de de código, ver la Figura 6: 

![Figura 6. Definición del objetos de control para el manejo de usuarios y fuentes de datos.  ](img/dataprop6.png)

Las líneas de código de la figura 42 permiten definir el objeto user para el manejo de las sesiones de usuario, el objeto engine para el manejo de las fuentes de datos y la clase específica que se utilizara en el formulario (clase: Product). 

Para ejemplificar cómo se crea un formulario para una fuente de datos, consideremos la creación de un formulario para la alta y edición de los productos que vende una tienda de conveniencia. Para crear este formulario y en general cualquier formulario en SWBForms se hace uso de la etiqueta eng.createForm  dentro de la definición de un script dentro de la etiqueta <body> en el documento JSP como se muestra en la Figura 7.

![Figura 7. Ejemplo de uso de la instrucción eng.createForm para la creación de un formulario en SWBForms.](img/dataprop7.png)

Como se puede observar en la Figura 7, la instrucción eng.createForm termina en la última instrucción donde se define como dataSource asociado al mismo formulario, en este ejemplo, la clase Product. 

Etiqueta fields

En la Figura 8, se puede observar adicionalmente la operación de la etiqueta fields que define qué campos serán visibles dentro de un formulario de los definidos en la fuente de datos asociada al formulario.

![Figura 8. Uso de campo fields para la definición de los campos a desplegar en un formulario. ](img/dataprop8.png)

Si la etiqueta fields es omitida, el formulario tendrá como campos todos los datos definidos en la fuente de datos asociada al formulario, en este ejemplo “Product”, ver figura 43 y 45. En la figura 45 se muestra la definición completa de la clase Product que se ocupa para almacenar los datos de los productos que se comercializan en el sistema de conveniencia que se desarrolla a lo largo de este manual.

![Figura 9. Definición de la fuente de datos Product.](img/dataprop9.png)

Etiqueta links

La etiqueta links permite asociar diversas fuentes de datos en un mismo formulario, de esta forma por ejemplo con el código de la figura 46 es posible vincular las fuentes de datos Product, OptionalProductData y ProductPrice. Con esta vinculación se puede manejar en distintas fuentes de datos información relacionada como la información de un producto, obteniéndose con esto una mayor flexibilidad en el desarrollo de aplicaciones Web.

![Figura 10. Uso de la etiqueta links para la vinculación de múltiples fuentes de datos ](img/dataprop10.png)

En las figuras 11 y 12 se puede apreciar la integración del código previamente comentado que en su conjunto permite la creación del formulario de la figura 38. Este formulario permite  el alta y edición de los datos de los productos que se venden en una tienda de conveniencia. 

![Figura 11. Código completo para la creación del formulario de alta y edición de productos de la tienda de conveniencia, parte 1. ](img/dataprop11.png)
![Figura 12. Código completo para la creación del formulario de alta y edición de productos de la tienda de conveniencia, parte 2. ](img/dataprop12.png)

stype

Comoi se puede observar en las figuras 9, 11 y 12, podemos observar el uso de la etiqueta stype la cual tiene varias funciones dentro de SWBForms.  La primera de ellas es permitir que se visualicen múltiples formularios dentro de una pantalla mediante pestañas (las pestañas o tabs en inglés son elementos visuales que permiten intercambiar entre múltiples formularios en una misma página, ver figura 49),

![Figura 13. Múltiples pestañas o tabs en un formulario, se resaltan las pestañas en rojo.](img/dataprop13.png)

Para desarrollar una pantalla como la que se muestra en la figura 49 que corresponde a la pantalla de alta y modificación de un producto de una tienda de conveniencia se hace uso de una instrucción stype como se indica en la Figura 14. 

![Figura 14. Instrucción stype para la creación de una pestaña dentro de un formulario para el  manejo de múltiples formularios.](img/dataprop14.png)

El código completo que permite implementar el formulario mostrado en la figura 49 se muestra en las figuras 11 y 12, donde se puede apreciar el uso de la etiqueta stype: “tab” en dos ocasiones para generar dos pestañas adicionales que junto con la definición del formulario inicial permiten visualizar 3 formularios en una misma página web. 

Otro de los usos de la etiqueta stype es permitir que una fuente de datos proporcione datos e información a otro formulario. Esto se realiza mediante la etiqueta stype: “select” como se observa en la Figura 15. 

![Figura 15. Definición de la fuente de datos CDFI y sus fuentes asociadas (CFDIType, CFDIDivision, CFDIGroup y CFDIClass) .](img/dataprop15.png)

En el código de la Figura 16, el dataSource ProductPrice tiene únicamente un campo llamado list que es alimentado con la información del dataSource ProductPriceList y visualizado en forma de tabla en la Figura 17. Observese que, únicamente se están mostrando los campos Lista de precio y valor ya que en el código de la Figura 12, se indica que únicamente se visualicen dichos campos y no todos mediante la etiqueta fields.

Tipos de datos

En SWBForms se usan los siguientes tipos de datos que se indican mediante la etiqueta  type como se puede observar por ejemplo el código de la figura 51. 
 
●	int
●	string
●	float
●	boolean
●	text
●	date
●	select
●	double
●	long

Modificadores de datos

SWBForms proporciona los siguientes modificadores para los campos dentro de un formulario a nivel de formato y configuración.  
●	header
●	rowSpacer
●	length : Define la longitud                                                            
●	required
●	defaultValue
●	defaultDynamicValue
●	emptyCellValue
●	multiple                          
●	multipleAppearance     [ picklist | grid]
●	disabled
●	canEdit     	
●	readOnly
●	useTextField
●	prompt		funciona como un tooltip
●	mask
●	hint
●	showHint
●	showHintInField  	[true|false]
●	editorType      [spinner (SpinnerItem)| TextItem ], defaultValue,min,max
●	writeStackedIcons	[true|false]
●	format
●	titleOrientation   top | left
●	startRow             true| false  Iniciar nuevo renglón
●	endRow
●	numCols           Distribución de campos en un formulario  valores posibles 4,6
●	colSpan
●	width
●	autoComplete
●	depentSelect
●	isUnique
●	title




















Atributos extendidos de DataSources

El cuadro de diálogo de Atributos Extendidos nos permite gestionar de entre una amplia lista de atributos extendidos.

![Figura 1. Definición de atributos extendidos para la propiedad nombreProducto.](img/dataprop100.png)

Los atributos extendidos menos comprendidos son stype y dataSource. A continuación, revisaremos para qué sirven estos atributos extendidos.

Estos atributos se empelan para referenciar instancias de otro DataSource desde el DataSource que estamos definiendo. El resultado final es que SWBForms construye una lista desplegable para 

![Figura 2. Definición de dos atributos extendidos, stype y dataSource.](img/dataprop200.png)

seleccionar uno o varias instancias del DataSource referenciado.

![test](img/dataprop300.png)
