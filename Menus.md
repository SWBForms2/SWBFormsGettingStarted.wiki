En este capítulo, veremos cómo construir una jerarquía de menú funcional para la aplicación hipotética que venimos trabajando.

Como mencionamos anteriormente, la interfaz para acceder a la funcionalidad de una aplicación implementada en SWBForms. Para ello, haremos uso de la opción Menús de la ficha Programación. Esta funcionalidad está implementada por recursos automáticos o implementados directamente por nosotros.

Los recursos automáticos están íntimamente relacionados con los DataSources definidos para nuestra aplicación. En el caso concreto de nuestra aplicación hipotética, serían los DataSources Producto y TipoProducto.

Existen varios tipos de opciones para configurar cada elemento del menú:

•	Head. Define el elemento del menú como un ancla para una estructura compleja de elementos de menú
•	Group Menu. Nos permite crear un nuevo grupo para organizar convenientemente la jerarquía de opciones.
•	URL Content. Nos re direcciona a un recurso abandonando la pantalla inicial. Este recurso puede ser, por ejemplo, una JSP interna o una página web externa.
•	Ajax Content. Define un recurso como una pestaña del elemento de menú padre. A su vez, el elemento padre debe ser de tipo SC Grid Detail o SC Form. Siendo el tipo SC Grid Detail el más popular por su simplicidad.
•	IFrame Content. Es análogo a Ajax Content con la diferencia de que la invocación no es asíncrona.
•	SC Grid. Define una lista tabular con el contenido del DataSource. 
•	SC Grid Detail. Define una lista tabular con el contenido del DataSource, agregando el comportamiento de drill down sobre cada fila para acceder a información detallada de la instancia del DataSource.
•	SC Form. Define un formulario con el DataSource especificado.

Supongamos que deseamos agregar el catálogo de Productos al menú principal. Veamos a continuación cómo se ve este menú:

![Figura 1. Queremos agregar el elemento de menú Productos bajo Catálogos.](img/menu1.png)

Menú SC Grid Detail

El tipo de Menú SC Grid Detail, es uno de los más utilizados por su funcionalidad. Resulta muy conveniente cuando deseamos mostrar una lista inicial de instancia de algún DataSource y acceder al detalle de uno en particular bajo la operación Dril Down.

A continuación, mostramos cómo quedaría definido el elemento de menú Producto, dentro de la jerarquía Catálogos.

Vamos a explicar los campos que debemos capturar para crear un nuevo DataSource.

![Figura 2. Crear nuevo elemento de menu. Parte 1.](img/menu2.png)
![Figura 3. Crear nuevo elemento de menu. Parte 2.](img/menu3.png)

Identificador. El nombre con que se identifica el atributo dentro del DataSource.
Nombre. Título con que se muestra el recurso para Producto.
Padre. Elemento padre de este elemento del Menú.
Sub Nombre. Subtítulo del recurso para Producto.
Orden. Posición del elemento Menú dentro de la jerarquía Padre.
Extra URLParams. Parámetros adicionales enviados al recurso para Producto.
Tipo. Tipo de elemento de menú.
Ícono. Ícono del elemento menú.
Clase del ícono. Clase CSS del ícono.
Roles de Acceso. 
Data Source. DataSource de referencia del elemento de menú. En este caso concreto, Producto.
Propiedades del Grid. Define las propiedades del DataSource visibles en el Grid.
Propiedades Extendidas del Grid.
Atributos extendidos para mejorar la vista de las propiedades anteriores.
JScript Adicional al Grid.
Comportamiento adicional del Grid.

Propiedades de la Forma. Define las propiedades del DataSource visibles en el formulario.

Propiedades Extendidas de la Forma. Atributos extendidos para mejorar la vista de las propiedades del formulario. Estos atributos comprenden vista y comportamiento.

JScript Adicionales a la Forma. Corportamiento adicional del formulario.

Roles de Creación. Asigna el o los roles que tendrán permiso de crear nuevas instancias del DataSource

Roles de Edición. Asigna el o los roles que tendrán permiso de editar las instancias del DataSource.

Roles de Eliminación. Asigna el o los roles que tendrán permiso de eliminar instancias del DataSource.

Una vez terminada la definición del elemento de menú, hacemos clic en el botón Guardar. Para verificar los cambios recientemente realizados, será necesario refrescar, para lo cual podemos recargar la página con el mouse o pulsar la tecla F5.

![Figura 4. Menú Productos listo!](img/menu4.png)
