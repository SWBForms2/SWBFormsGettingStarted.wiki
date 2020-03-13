En este capítulo, veremos cómo construir una jerarquía de menús funcional para las aplicaciones web.

![Figura 1. Menú de la aplicación web](img/menu1.png)

Como mencionamos anteriormente, la interfaz para acceder a las funcionalidades de una aplicación implementada en SWBForms es el Menú.

Para implementar el Menú principal, haremos uso de la opción Menús en la Ficha Programación. Esta funcionalidad está implementada por recursos automáticos o implementados directamente por nosotros.

![Figura 2. Menús ene la Ficha de Programación](img/menu.png)

Las opciones del Menú principal, están íntimamente relacionados con los DataSources de las aplicaciones. En el caso concreto de nuestra aplicación hipotética sobre Préstamo de automóviles, sería los DataSources Automóviles, AutoVersiones y Marcas.

Existen varios tipos de opciones para configurar cada elemento del menú:

•	Head. Define el elemento del menú como un ancla para una estructura compleja de elementos de menú
•	Group Menu. Nos permite crear un nuevo grupo para organizar convenientemente la jerarquía de opciones.
•	URL Content. Nos re direcciona a un recurso abandonando la pantalla inicial. Este recurso puede ser, por ejemplo, una JSP interna o una página web externa.
•	Ajax Content. Define un recurso como una pestaña del elemento de menú padre. A su vez, el elemento padre debe ser de tipo SC Grid Detail o SC Form. Siendo el tipo SC Grid Detail el más popular por su simplicidad.
•	IFrame Content. Es análogo a Ajax Content con la diferencia de que la invocación no es asíncrona.
•	SC Grid. Define una lista tabular con el contenido del DataSource. 
•	SC Grid Detail. Define una lista tabular con el contenido del DataSource, agregando el comportamiento de drill down sobre cada fila para acceder a información detallada de la instancia del DataSource.
•	SC Fulltext Search Detail. Define una lista tabular cuyo DataSource asociado se encuentra indexado en al menos una propiedad. En principio no muestra ningún registro, hasta que se escribe un texto para filtrar los registros que cumplen con ese valor.
•	SC Search Detail. Define una lista tabular cuyo DataSource asociado no necesariamente, se encuentra indexado. En principio no muestra ningún registro, hasta que se filtran los registros que cumplen con las condiciones indicadas en el formulario de filtrado.
•	SC Form. Define un formulario con el DataSource especificado.
•	Process Tray

Supongamos que deseamos agregar el catálogo de Departamentos al menú Catálogos del Menú principal. Veamos a continuación, cómo se ve este menú:

![Figura 1. Queremos agregar el elemento de menú Productos bajo Catálogos.](img/menu1.png)

Menú SC Grid Detail

El tipo de Menú SC Grid Detail, es uno de los más utilizados por su funcionalidad. Resulta muy conveniente cuando deseamos mostrar una lista inicial de registros de algún DataSource y acceder al detalle de uno de ellos, en particular. Esto representa una operación Drill Down.

A continuación, mostramos cómo quedaría definido el elemento de menú Departamentos, dentro de Catálogos.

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

Clase del ícono. Define la clase CSS del ícono que queremos que aparezca a la izquierda. Debe ser una clase de font awesome.

Roles de Acceso. Roles de usuario que tienen permiso de ver el listado tabular que despliega este tipo de menú. De lo contrario, se verá vacío.

Script de Acceso.

Estatus.

ScriptEngine.

Data Source. DataSource de referencia del elemento de menú. En este caso concreto, Producto.

Características del Grid.

Propiedades del Grid. Define las propiedades del DataSource visibles en el Grid.

Propiedades Extendidas del Grid.

JScript Adicional al Grid.

Propiedades de la Forma. Define las propiedades del DataSource visibles en el formulario.

Propiedades Extendidas de la Forma. Atributos extendidos para mejorar la vista de las propiedades del formulario. Estos atributos comprenden vista y comportamiento.

JScript Adicionales a la Forma. Corportamiento adicional del formulario.
Ruta Archivo de Caja de Contexto
Caja de Ayuda.
Roles de Creación. Asigna el o los roles que tendrán permiso de crear nuevas instancias del DataSource

Roles de Edición. Asigna el o los roles que tendrán permiso de editar las instancias del DataSource.

Roles de Eliminación. Asigna el o los roles que tendrán permiso de eliminar instancias del DataSource.


Comportamiento adicional del Grid.Atributos extendidos para mejorar la vista de las propiedades anteriores.









Una vez terminada la definición del elemento de menú, hacemos clic en el botón Guardar. Para verificar los cambios recientemente realizados, será necesario refrescar, para lo cual podemos recargar la página con el mouse o pulsar la tecla F5.

![Figura 4. Menú Productos listo!](img/menu4.png)
