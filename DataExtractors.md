SWBForms cuenta con DataExtractors que permiten calendarizar procesos de recuperación de datos desde un DataSource para almacenarlo, transformarlo o procesarlo en alguna lógica requerida por el sistema de información.

![Figura 1. DataExtractors](img/dextractor1.png)
**Figura 1**. DataExtractors.

A continuación, se describen cada una de las propiedades de un DataExtractor:

Propiedades:

* **Identificador**, nos permite asignarle un identificador al DataExtractor. Es importante evitar el uso de acentos, tildes y espacios en blanco.
* **Descripción**, en este campo podemos agregar un texto que facilite el entendimiento del propósito del DataSource.
* **ScriptEngine**, contexto del DataExtractor.
* **DataSource**, fuente de extracción de datos.
* **Tiempo Inicial**, tiempo inicial de ejecución del DataExtractor.
* **Unidad Inicial**, unidad de tiempo del tiempo inicial de ejecución.
* **Tiempo**, frecuencia de ejecución del DataExtractor.
* **Unidad**, unidad de tiempo de la frecuencia de ejecución del DataExtractor.
* **Start**, el código de esta sección se ejecutará al iniciarse por primera vez el DataExtractor.
* **Extract**, este código ejecuta el proceso de extracción, transformación y cualquier otro procesamiento, cada _Tiempo Unidad_ transcurridos. 
* **Stop**, este código se ejecutará al desactivarse el DataExtractor.

![Figura 2. Import-Data](img/dextractor2.png)
**Figura 2**. Interfaz para definir DataExtractors.

![Figura 3. Import-Data](img/dextractor3.png)
**Figura 3**. La consola muestra los mensajes que envía un DataExtractor cada 10 segundos.

![Figura 4. Import-Data](img/dextractor4.png)
**Figura 4**. Para detener el DataExtractor, se desactiva. Al momento de que el DataStore lo detecta, se ejecuta el código en la sección Stop.