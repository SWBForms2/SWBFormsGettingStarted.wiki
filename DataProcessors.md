Al igual que otros entornos de programación para aplicaciones web, en SWBForms existe la posibilidad de realizar procesamiento automatizado sobre los datos de las fuentes de datos desde los scripts de SWBForms. Ahora vamos a revisar la primera forma de realizar esto es mediante los llamados dataProcessors. En la Figura 1, se muestra un dataProcessor, una porción de código que que realiza una función específica, sobre una fuente de datos. Los dataProcessors pueden ejecutarse en dos momentos completamente diferenciados. El primero es antes de modificar los datos, por medio del bloque request y, el segundo después de modificar los datos, en el bloque response, que corresponde a los datos que se mostrarán al usuario.

![Figura 1. Ejemplo de la implementación de un dataProcessors.](img/dataprocs1.png)
_**Figura 1**. Ejemplo de la implementación de un dataProcessors._

En el ejemplo, de esta figura, se modifican los campos create y update de la fuente de datos PurchaseOrder (Orden de compra) con la fecha actual siempre que el usuario quiera agregar o actualizar un nueva orden de compra. Este monitoreo de las acciones del usuario se realiza de forma automática y el código del dataProcessor se ejecuta de forma autónoma cuando se detectan las acciones de adición y/o actualización sobre la fuente de datos.


![Figura 2. Efecto del uso de un dataProcessors sobre el campo fecha de creación en el formulario órdenes de compra de la aplicación de venta de productos de conveniencia.](img/dataprocs2.png)
_**Figura 2**. Efecto del uso de un dataProcessors sobre el campo fecha de creación en el formulario órdenes de compra de la aplicación de venta de productos de conveniencia._

Como se puede observar en la Figura 2, el campo fecha de creación no es editable ya que se llena de forma automática con la fecha en la cual se actualiza o da de alta una orden de compra. Esto se logra gracias al dataProcessors de la figura .