Otra forma alternativa de realizar el procesamiento de fuentes de datos de forma automática son los dataServices. Al igual que los dataProccessors, realizan el procesamiento de los datos de una fuente de datos de forma automática. La diferencia es que se ejecutan al final del movimiento en la base de datos. En el ejemplo de la Figura 1, se implementa un dataService que permite actualizar las existencias en el inventario de productos una vez que se ha surtido una orden de compra en la aplicación de venta de productos de una tienda de conveniencia.

![Figura 1. Ejemplo de la implementación de un dataService.](img/dataserv1.png)
_**Figura 1**. Ejemplo de la implementación de un dataService._

El dataServices de la Figura 2, es utilizada de forma asociada al formulario de 120 para actualizar las existencias de productos en la aplicación desarrollada en el presente manual.

![Figura 2. Ejemplo de la implementación de un dataService.](img/dataserv2.png)
_**Figura 2**. Ejemplo de la implementación de un dataService._

Finalmentem en la Figura 3, se ve el efecto del dataService de la figura 119 al actualizar las existencias de productos de una tienda de conveniencia. 

![Figura 3. Ejemplo de la implementación de un dataService.](img/dataserv2.png)
_**Figura 3**. Ejemplo de la implementación de un dataService._