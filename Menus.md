En este capítulo, veremos cómo construir una jerarquía de menús funcional para las aplicaciones web.

![Figura 1. Menú de la aplicación web](img/menu1.png)

Como mencionamos anteriormente, la interfaz para acceder a las funcionalidades de una aplicación implementada en SWBForms es el Menú.

Para implementar el Menú principal, haremos uso de la opción Menús en la Ficha Programación. Esta funcionalidad está implementada por recursos automáticos o implementados directamente por nosotros.

![Figura 2. Menús ene la Ficha de Programación](img/menu.png)

Las opciones del Menú principal, están íntimamente relacionados con los DataSources de las aplicaciones. En el caso concreto de nuestra aplicación hipotética sobre Préstamo de automóviles, sería los DataSources Automóviles, AutoVersiones y Marcas.

Existen varios tipos de opciones para configurar cada elemento del menú:

*	**Head**. Define el elemento del menú como un ancla para una estructura compleja de elementos de menú.
* 	**Group Menu**. Nos permite crear un nuevo grupo para organizar convenientemente la jerarquía de opciones.
* 	**URL Content**. Nos re direcciona a un recurso abandonando la pantalla inicial. Este recurso puede ser, por ejemplo, una JSP interna o una página web externa.
* 	**Ajax Content**. Define un recurso como una pestaña del elemento de menú padre. A su vez, el elemento padre debe ser de tipo SC Grid Detail o SC Form. Siendo el tipo SC Grid Detail el más popular por su simplicidad.
* 	**IFrame Content**. Es análogo a Ajax Content con la diferencia de que la invocación no es asíncrona.
*	**SC Grid**. Define una lista tabular con el contenido del DataSource. 
* 	**SC Grid Detail**. Define una lista tabular con el contenido del DataSource, agregando el comportamiento de drill down sobre cada fila para acceder a información detallada de la instancia del DataSource.
* 	**SC Fulltext Search Detail**. Define una lista tabular cuyo DataSource asociado se encuentra indexado en al menos una propiedad. En principio no muestra ningún registro, hasta que se escribe un texto para filtrar los registros que cumplen con ese valor.
* 	**SC Search Detail**. Define una lista tabular cuyo DataSource asociado no necesariamente, se encuentra indexado. En principio no muestra ningún registro, hasta que se filtran los registros que cumplen con las condiciones indicadas en el formulario de filtrado.
* 	**SC Form**. Define un formulario con el DataSource especificado.
* 	**Process Tray**. Permite definir un punto de acceso para gestionar una máquina de estados implementada a través de un proceso de negocio. En el apartado _Process Manager > Proceses_, revisaremos cómo implementar procesos de negocio.

Supongamos que deseamos agregar el catálogo de Departamentos al menú Catálogos del Menú principal. Veamos a continuación, cómo se ve este menú:

![Figura 1. Queremos agregar el elemento de menú Productos bajo Catálogos.](img/menu1.png)

### Menú SC Grid Detail

El tipo de Menú SC Grid Detail, es uno de los más utilizados por su funcionalidad. Resulta muy conveniente cuando deseamos mostrar una lista inicial de registros de algún DataSource y acceder al detalle de uno de ellos, en particular. Esto representa una operación Drill Down.

A continuación, mostramos cómo quedaría definido el elemento de menú Departamentos, dentro de Catálogos.

Vamos a explicar los campos que debemos capturar para crear un nuevo DataSource.

![Figura 2. Crear nuevo elemento de menu. Parte 1.](img/menu2.png)

Identificador. El nombre con que se identifica el atributo dentro del DataSource, por esta razón, debemos evitar usar signos ortográficos y espacios.

**Nombre**. Título con que se muestra el recurso para gestionar los registros del DataSource subyacente.

**Padre**. Elemento padre de este elemento del Menú.

**Sub Nombre**. Subtítulo que aparecerá a continuación del nombre, en el área de trabajo.

**Orden**. Posición que ocupará dentro del Menú principal relativo al Padre.

**Extra URLParams**. Parámetros adicionales enviados al recurso que gestiona el DataSource de este elemento de menú.

**Tipo**. Tipo de elemento de menú.

**Clase del ícono**. Define la clase CSS del ícono que queremos que aparezca a la izquierda de la opción de menú. Debe ser una clase de font awesome.

**Roles de Acceso**. Roles de usuario que tienen permiso de ver el listado tabular que despliega este tipo de menú. De lo contrario, se verá vacío.

**Script de Acceso**. Código que se ejecuta al iniciar el recurso que gestiona el DataSource de este elemento de menú.

**Estatus**. Estado de este elemento de menú. La opción Activa, es la opción típica para una opción de menú. La opción Inactiva provoca que este elemento de menú, no esté disponible. La opción Oculta es muy interesante, porque permite que aparezca el recurso que gestiona el DataSource de este elemento de menú pero se accede desde otra posición distinta al Menú principal.

**ScriptEngine**. Archivo JS en el que se encuentra definido el DataSource.

**DataSource**. DataSource de referencia de este elemento de menú.

**Características del Grid**. Permite agregar nuevos registros o editar los existentes del DataSource subyacente.

**Propiedades del Grid**. Define las propiedades del DataSource visibles en el listado tabular (grid).

**Propiedades Extendidas del Grid**. Permite definir atributos extras para las propiedades visibles en el Grid. Estos atributos comprenden vista y comportamiento.

**JScript Adicional al Grid**. Aquí podemos agregar commportamiento exta que se ejecutará al cargarse el Grid.

**Propiedades de la Forma**. Define las propiedades del DataSource visibles en el formulario.

**Propiedades Extendidas de la Forma**. Permite definir atributos extras para mejorar la vista de las propiedades del formulario o agregar comportamientos específicos.

**JScript Adicionales a la Forma**. Corportamiento adicional del formulario.

**Ruta Archivo de Caja de Contexto**. Path relativo a un archivo jsp.

**Caja de Ayuda**. Texto de ayuda, se despliega en un recuadro color azul.

**Roles de Creación**. Asigna el o los roles que tendrán permiso de crear nuevas instancias del DataSource

**Roles de Edición**. Asigna el o los roles que tendrán permiso de editar las instancias del DataSource.

**Roles de Eliminación**. Asigna el o los roles que tendrán permiso de eliminar instancias del DataSource.

**Comportamiento adicional del Grid**. Atributos extendidos para mejorar la vista de las propiedades anteriores.

Una vez terminada la definición del elemento de menú, hacemos clic en el botón Guardar. Para verificar los cambios recientemente realizados, será necesario refrescar, para lo cual podemos recargar la página con el mouse o pulsar la tecla F5.

![Figura 3. Menú Departamentos!](img/menu1.png)

![Figura 4. Gris que lista los registros del DataSource subyacente!](img/menu6.png)

![Figura 5. Formulario para crear y modificar los registros del DataSource subyacente!](img/menu7.png)