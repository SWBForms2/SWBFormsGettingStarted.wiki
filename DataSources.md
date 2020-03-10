Los DataSources constituyen las estructuras de datos del dominio del problema.

En principio, todos los DataSources hacen uso de, principalmente, las siguientes propiedades:

Propiedades:

•	name. El nombre del atributo permite identificarlo dentro del DataSource.

•	title. El título que será visible al usuario final, por lo general se expresa en lenguaje que permita al usuario final reconocerlo como un dato de su operación.

•	type. Tipo de dato. Cada una de las propiedades de un DataSource debe incluir el atributo type. La Sección 3.4 del Manual SWBForms incluye una lista completa de tipos de datos disponibles


A continuación, la Figura 1, muestra una representación del código JavaScript del DataSource Person.

![Figura 1. Se muestra el código JavaScript de un DataSource, en este caso el DataSource Person](img/datasources2.png)


SWBForms facilita el manejo de DataSource, por medio de la interfaz DataSources, como se puede observar en la Figura 2. Para crear un DataSource nuevo o editar uno ya existente:

![Figura 2. La Ficha Programación permite gestionar los DataSources que conforman cualquier aplicación desarrollada con SWBForms.](img/datasources1.png)

1.	Abre la ficha Programación.
Usa el mouse para llegar al botón </>  .

2.	Abre la lista desplegable DataManager.
Da clic sobre el la lista desplegable DataManager.

3.	Seleccionar la opción DataSources.
Cuando hagas clic sobre esta opción, se abrirá la pantalla DataSources. 

La Figura 3, muestra cómo se ve esta pantalla.

![Figura 3. Interfaz para gestionar, es decir, crear, modificar y eliminar DataSources](img/datasources3.png)


Crear un DataSource nuevo

Vamos a explicar los campos que debemos capturar para crear un nuevo DataSource.

•	Identificador nos permite asignarle un nombre al DataSource a nivel de Sistema, es decir, la manera en que identificará en la estructura de clases estáticas. Es importante evitar el uso de acentos, tildes y espacios en blanco. También es conveniente mencionar que SWBForms recomienda mantener los mismos valores para los campos Identificador y Nombre de Colección, eso no implica que Nombre de Colección no pueda cambiar de valor.

![Figura 4. Crear un DataSource nuevo.](img/datasources4.png)

•	Descripción, en este campo podemos agregar un texto que facilite el entendimiento del propósito del DataSource.

•	Nombre de Colección es el nombre a nivel de Base de datos del DataSource. Por lo cual es conveniente evitar el uso de acentos, tildes y espacios en blanco.

•	Campo de Despliegue, nos permite designar la propiedad que se mostrará por default cuando instanciamos un Producto en particular. Nuevamente recomendamos enfáticamente evitar el uso de acentos, tildes y espacios en blanco.

•	Backend, Frontend, por el momento vamos a marcar estas casillas, más adelante explicaremos a detalle su funcionamiento.

•	Los Roles para Consulta, Creación, Edición y Eliminación, también lo explicaremos en el Capítulo Seguridad. Momentáneamente vamos a asignarle permisos a todos los roles. Para lo cual, marcamos todas las casillas de la lista desplegable de cada tipo de permiso.

•	Nombre del Modelo y Data Store son valores de solo lectura, estos campos exponen que sus valores son variables globales de sistema.

![](img/datasources5.png)

A continuación, mostramos cómo se vería la creación del DataSource Producto:

![Figura 5. Crear un nuevo DataSource Producto.](img/datasources6.png)

El botón Regresar nos permite ver la lista de DataSources en nuestro sistema.

![Figura 6. Listado de DataSources. Aquí podemos crear modificar o eliminar DataSources.](img/datasources7.png)

Una vez completado el llenado del formulario, hacemos clic en el botón Guardar. SWBForms crea el nuevo DataSource, y muestra un cuadro de diálogo informando que los datos fueron registrados correctamente.

Ahora la pantalla del DataSource Producto muestra tres pestañas más, aparte de la pestaña Información:

•	Propiedades.
Formulario para definir las propiedades y comportamientos del DataSource.

•	Datos.
Muestra un listado tabular de los valores de todas las instancias del DataSource almacenadas en Base de datos. 

•	Importar.
Nos provee un archivo CSV con el layout (estructura) de nuestro DataSource para cargar nuevas instancias del DataSource.

![Figura 7. La pestaña Propiedades nos permite definir las propiedades de un DataSource.](img/datasources8.png)

La siguiente pestaña, Propiedades, nos permite definir las propiedades del DataSource junto con todos sus atributos. Recordemos que, en el paso anterior, asignamos nombreProducto como Campo de Despliegue, ahora es momento de definir esta propiedad. La descripción de cada campo nos ayudará a entenderlos. Si aún siguen sin entenderse, puede consultar el Manual de SWBForms. 

Propiedades:

•	Identificador. El nombre con que se identifica el atributo dentro del DataSource.

•	Título. El título que será visible al usuario final, por lo general se expresa en lenguaje que permita al usuario final reconocerlo como un dato de su operación.

•	Tipo. Tipo de dato. Cada una de las propiedades de un DataSource debe incluir el atributo type. La Sección 3.4 del Manual SWBForms incluye una lista completa de tipos de datos disponibles.

•	Requerido. Especifica si esta propiedad (campo) es obligatorio en un formulario.

•	Orden. Especifica el orden en el que se desplegará la propiedad (campo) en un formulario.

Hacemos clic en el botón   para agregar una nueva propiedad. Cuando terminemos de agregar los atributos principales, damos Enter para guardar los cambios. Esta pantalla no incluye un botón Guardar, en lugar de eso para persistir los cambios realizados, simplemente damos Enter y SWBForms guarda automáticamente todos los cambios realizados.

![Figura 8. Definición de la propiedad nombreProducto.](img/datasources9.png)

Una vez ingresado el Orden, damos Enter y automáticamente, se guardan los cambios.

![Figura 9. No existe un botón guardar, una vez registrada una propiedad, SWBForms los registra automáticamente.](img/datasources10.png)

