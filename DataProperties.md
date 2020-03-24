Para la implementación de formularios en SWBForms, es importante aprovechar todas las ventajas disponibles en SWBForms. Los formularios se definen en base al DataSource subyacente. A nivel de programación, se trabaja con clases de objetos y, a nivel de almacenamiento, se trabaja  con datos. La transformación entre objetos y datos se realiza mediante una capa especial de SWBForms conocida como Datamanager.
Entonces, el primer paso para la creación de un formulario mediante SWBForms, es la creación del DataSource. Para ello, se crea uno nuevo como se explica en la sección anterior, DataSources.. 

Una vez creado el DataSource, es posible visualizar todas las propiedades que lo componen en Data Manager > DataSources > DataProperties.

![Figura 1. Ejemplo de uso de la instrucción eng.createForm para la creación de un formulario en SWBForms.](img/dataprop24.png)
_**Figura 1**. Ejemplo de uso de la instrucción eng.createForm para la creación de un formulario en SWBForms._

Es posible modificar los atributos de una propiedad, haciendo doble clic en cualquier punto del renglón sombreado.

![Figura 2. Modificar una propiedad.](img/dataprop25.png)
_**Figura 2**. Modificar una propiedad._

Lo mismo para el caso de los atributos extendidos, expandimos el cuadro deslizable, como se muestra en la Figura 3 y hacemos doble clic en el atributo a modificar. Para el caso de agregar uno nuevo, empleamos el botón + con el que ya estamos familiarizados.

![Figura 3. Modificar los atributos extendidos de una propiedad.](img/dataprop26.png)
_**Figura 3**. Modificar los atributos extendidos de una propiedad._

Para ejemplificar cómo se crean los formularios asociados a DataSources, consideremos la creación de un formulario para gestionar los departamentos de la organización. Para crear este formulario y en general cualquier formulario en SWBForms se hace uso de la etiqueta eng.createForm.

![Figura 4. Ejemplo de uso de la instrucción eng.createForm para la creación de un formulario en SWBForms.](img/dataprop7.png)
_**Figura 4**. Ejemplo de uso de la instrucción eng.createForm para la creación de un formulario en SWBForms._

Como se puede observar en la Figura 4, la instrucción eng.createForm termina en la última instrucción donde se define el dataSource asociado al formulario, en este ejemplo, Departamento. 

### Etiqueta fields

En la Figura 5, se puede observar adicionalmente la operación de la etiqueta fields que define qué campos serán visibles dentro de un formulario de los definidos en la fuente de datos asociada al formulario.

![Figura 5. Uso de campo fields para la definición de los campos a desplegar en un formulario.](img/dataprop8.png)
_**Figura 5**. Uso de campo fields para la definición de los campos a desplegar en un formulario._

Si la etiqueta fields es omitida, el formulario tendrá como campos todos los datos definidos en la fuente de datos asociada al formulario, en este ejemplo “Product”, ver figura 43 y 45. En la figura 45 se muestra la definición completa de la clase Product que se ocupa para almacenar los datos de los productos que se comercializan en el sistema de conveniencia que se desarrolla a lo largo de este manual.

![Figura 6. Definición del DataSource Product.](img/dataprop9.png)
_**Figura 6**. Definición del DataSource Product._

### Etiqueta links

La etiqueta links permite asociar diversas fuentes de datos en un mismo formulario, de esta forma por ejemplo con el código de la figura 46 es posible vincular las fuentes de datos Product, OptionalProductData y ProductPrice. Con esta vinculación se puede manejar en distintas fuentes de datos información relacionada como la información de un producto, obteniéndose con esto una mayor flexibilidad en el desarrollo de aplicaciones Web.

![Figura 7. Uso de la etiqueta links para la vinculación de múltiples fuentes de datos.](img/dataprop10.png)
_**Figura 7**. Uso de la etiqueta links para la vinculación de múltiples fuentes de datos._

En las figuras 8 y 9 se puede apreciar la integración del código previamente comentado que en su conjunto permite la creación del formulario de la figura 38. Este formulario permite  el alta y edición de los datos de los productos que se venden en una tienda de conveniencia. 

![](img/dataprop11.png)
![](img/dataprop12.png)
_**Figura 8**. Código completo para la creación del formulario de alta y edición de productos de la tienda de conveniencia, parte 1._

### stype

Como se puede observar en las figuras 9, 11 y 12, podemos observar el uso de la etiqueta stype la cual tiene varias funciones dentro de SWBForms. La primera de ellas es permitir que se visualicen múltiples formularios dentro de una pantalla mediante pestañas (las pestañas son elementos visuales que permiten intercambiar entre múltiples formularios en una misma página, ver figura 49),

![Figura 9. Múltiples pestañas o tabs en un formulario, se resaltan las pestañas en rojo.](img/dataprop123.png)
_**Figura 9**. Múltiples pestañas o tabs en un formulario, se resaltan las pestañas en rojo._

Para desarrollar una pantalla como la que se muestra en la figura 49 que corresponde a la pantalla de alta y modificación de un producto de una tienda de conveniencia se hace uso de una instrucción stype como se indica en la Figura 14. 

![Figura 10. Instrucción stype para la creación de una pestaña dentro de un formulario para el  manejo de múltiples formularios.](img/dataprop14.png)
_**Figura 10**. Instrucción stype para la creación de una pestaña dentro de un formulario para el  manejo de múltiples formularios._

El código completo que permite implementar el formulario mostrado en la figura 49 se muestra en las figuras 11 y 12, donde se puede apreciar el uso de la etiqueta stype: “tab” en dos ocasiones para generar dos pestañas adicionales que junto con la definición del formulario inicial permiten visualizar 3 formularios en una misma página web. 

Otro de los usos de la etiqueta stype es permitir que una fuente de datos proporcione datos e información a otro formulario. Esto se realiza mediante la etiqueta stype: “select” como se observa en la Figura 15. 

![Figura 11. Definición de la fuente de datos CDFI y sus fuentes asociadas (CFDIType, CFDIDivision, CFDIGroup y CFDIClass).](img/dataprop15.png)
_**Figura 11**. Definición de la fuente de datos CDFI y sus fuentes asociadas (CFDIType, CFDIDivision, CFDIGroup y CFDIClass)._

En el código de la Figura 16, el dataSource ProductPrice tiene únicamente un campo llamado list que es alimentado con la información del dataSource ProductPriceList y visualizado en forma de tabla en la Figura 17. Observese que, únicamente se están mostrando los campos Lista de precio y valor ya que en el código de la Figura 12, se indica que únicamente se visualicen dichos campos y no todos mediante la etiqueta fields.

### Tipos de datos primitivos

En SWBForms se usan los siguientes tipos de datos que se indican mediante la etiqueta  type como se puede observar por ejemplo el código de la figura 51. 
 
* **int**
* **string**
* **float**
* **boolean**
* **text**
* **date**
* **select**
* **double**
* **long**

### Modificadores de datos

SWBForms proporciona los siguientes modificadores para los campos dentro de un formulario a nivel de formato y configuración:

* **header**
* **rowSpacer**
* **length**. Define la longitud máxima que puede tener una propiedad de tipo string
* **required**
* **defaultValue**
* **defaultDynamicValue
* **emptyCellValue**
* **multiple**
* **multipleAppearance**. [ _picklist _| _grid_]
* **disabled**
* **canEdit**
* **readOnly**
* **useTextField**
* **prompt**. Funciona como un tooltip
* **mask**
* **hint**
* **showHint**
* **showHintInField**. [_true_|_false_]
* **editorType**. [_spinner_ (SpinnerItem)| _TextItem_ ], defaultValue,min,max
* **writeStackedIcons**. [_true_|_false_]
* **format**
* **titleOrientation**. [_top _| _left_]
* **startRow**. Iniciar nuevo renglón [_true_| _false_]  
* **endRow**
* **numCols**. Distribución de campos en un formulario  valores posibles 4,6
* **colSpan**
* **width**
* **autoComplete**
* **depentSelect**
* **isUnique**
* **title**

### Atributos extendidos de DataSources

El cuadro de diálogo de Atributos Extendidos nos permite gestionar de entre una amplia lista de atributos extendidos.

![Figura 12. Definición de atributos extendidos para la propiedad nombreProducto.](img/dataprop22.png)
_**Figura 12**. Definición de atributos extendidos para la propiedad nombreProducto._

Los atributos extendidos más complejos son stype y dataSource. A continuación, revisaremos para qué sirven estos atributos extendidos.

Estos atributos se emplean para referenciar instancias de otro DataSource desde el DataSource que estamos definiendo. El resultado final es que SWBForms construye una lista desplegable para 

![Figura 13. Definición de dos atributos extendidos, stype y dataSource.](img/dataprop200.png)
_**Figura 13**. Definición de dos atributos extendidos, stype y dataSource._

seleccionar uno o varias instancias del DataSource referenciado.

![Figura 14.](img/dataprop300.png)
