Los DataSources constituyen las estructuras de datos del dominio del problema de las aplicaciones implementadas en SWBForms. En principio, todos los DataSources hacen uso de las siguientes propiedades:

Propiedades:

* name. El nombre del atributo permite identificarlo dentro del DataSource.

* title. El título que será visible al usuario final, por lo general se expresa en lenguaje que permita al usuario final reconocerlo como un dato de su operación.

* type. Tipo de dato. Cada una de las propiedades de un DataSource debe incluir el atributo type. La Sección 3.4 del Manual SWBForms incluye una lista completa de tipos de datos disponibles


A continuación, la Figura 1, muestra una representación del código JavaScript del DataSource Person.

![Figura 1. Se muestra el código JavaScript de un DataSource, en este caso el DataSource Person.](img/datasources2.png)
_**Figura 1**. Se muestra el código JavaScript de un DataSource, en este caso el DataSource Person._

SWBForms facilita el manejo de DataSources por medio de la interfaz DataSources, como se puede observar en la Figura 2. 

![Figura 2. La Ficha Programación permite gestionar los DataSources que conforman cualquier aplicación desarrollada con SWBForms.](img/ds1.png)
_**Figura 2**. La Ficha Programación permite gestionar los DataSources que conforman cualquier aplicación desarrollada con SWBForms._

Para crear un DataSource nuevo o editar uno ya existente, podemos seguir estos pasos:

1. Abre la Ficha Programación.
Usa el mouse para llegar al botón </>  .

2. Abre la lista desplegable DataManager.
Da clic sobre el la lista desplegable DataManager.

3. Selecciona la opción DataSources.
Cuando hagas clic sobre esta opción, se abrirá la pantalla DataSources. 

La Figura 3, muestra cómo se ve esta pantalla.

![Figura 3. Interfaz para gestionar, es decir, crear, modificar y eliminar DataSources.](img/ds2.png)
_**Figura 3**. Interfaz para gestionar, es decir, crear, modificar y eliminar DataSources._

### Crear un DataSource nuevo

Vamos a explicar los campos que debemos capturar para crear un nuevo DataSource.

* **Identificador**, nos permite asignarle un nombre al DataSource a nivel de Sistema, es decir, la manera en que identificará en la estructura de clases estáticas. Es importante evitar el uso de acentos, tildes y espacios en blanco. También es conveniente mencionar que SWBForms recomienda mantener los mismos valores para los campos Identificador y Nombre de Colección, eso no implica que Nombre de Colección no pueda cambiar de valor.

![Figura 4. Crear un DataSource nuevo.](img/ds3.png)
_**Figura 4**. Crear un DataSource nuevo._

* **Descripción**, en este campo podemos agregar un texto que facilite el entendimiento del propósito del DataSource.

* **Nombre de Colección**, es el nombre a nivel de Base de datos del DataSource. Por lo cual es conveniente evitar el uso de acentos, tildes y espacios en blanco. SWBForms sugiere el mismo valor que el Identificador, por lo que se captura automáticamente, al momento de escribir el Identificador.

* **Nombre del Modelo** y **Data Store**, tienen valores predefinidos que sugerimos, enfáticamente, no modificar. Estos campos exponen que sus valores son variables globales de sistema para la base de datos y su conexión, respectivamente.

* **Campo de Despliegue**, nos permite designar la propiedad que se mostrará por default cuando instanciamos un Producto en particular. Nuevamente recomendamos enfáticamente evitar el uso de acentos, tildes y espacios en blanco.

* **Backend**, si marcamos esta casilla, los datos del DataSource se persisten en base de datos, de lo contrario no estarán disponibles ni siquiera en la sesión.

* **Frontend**, si marcamos esta casilla, los datos del DataSource serán visibles a través del menú, de lo contrario, no.

* **Roles de Consulta**, asignamos permisos a los roles que tendrán privilegio de ver los datos del DataSource a través del menú. Sino se asigna ningún role, entonces ningún usuario podrá ver ningún registro.

* **Roles de Creación**, asignamos permisos a los roles que tendrán privilegio de agregar nuevos registros al DataSource. Sino se asigna ningún role, entonces ningún usuario podrá agregar nuevos registros.

* **Roles de Edición**, asignamos permisos a los roles que tendrán privilegio de modificar registros del DataSource. Sino se asigna ningún role, entonces ningún usuario podrá modificar ningún registro.

* **Roles de Eliminación**, asignamos permisos a los roles que tendrán privilegio de agregar nuevos registros al DataSource. Sino se asigna ningún role, entonces ningún usuario podrá eliminar ningún registro.

![](img/datasources5.png)

A continuación, mostramos cómo crear el DataSource Departamento:

![Figura 5. Agregar DataSource.](img/ds4.png)
_**Figura 5**. Agregar un nuevo DataSource._

Para acceder al formulario para crear nuevos DataSources, seleccionamos el botón +, como se ilustra en la Figura 3. Una vez completado el llenado del formulario, hacemos clic en el botón Guardar. SWBForms crea el nuevo DataSource, y muestra un cuadro de diálogo informando que los datos fueron registrados correctamente. El botón Regresar nos permite volver a la lista de DataSources actualizada con el nuevo DataSource que acabamos de crear en nuestro sistema.

![Figura 6. Crear el DataSource Departamento.](img/ds5.png)
_**Figura 6**. Crear el DataSource Departamento._

Ahora la pantalla del DataSource Departamento, muestra tres pestañas más, aparte de la pestaña Información. La Figura 7, muestra estas pestañas:

* **Propiedades**. Formulario para definir las propiedades y comportamientos del DataSource.

* **Índices**. Permite gestionar índices al DataSource para mejorar el desempeño en base de datos

* **Datos**. Muestra un listado tabular de los datos almacenos del DataSource en base de datos. Además permite agregar nuevos, modificarlos y eliminar registros.

* **Importar**. Nos provee una interfaz de usuario para cargar archivos CSV con el layout (estructura) de nuestro DataSource para cargar nuevos registros a la base de datos.

![Figura 7. La pestaña Propiedades nos permite definir las propiedades de un DataSource.](img/ds6.png)
_**Figura 7**. La pestaña Propiedades nos permite definir las propiedades de un DataSource._

La siguiente pestaña, Propiedades, nos permite definir las propiedades del DataSource junto con todos sus atributos. Recordemos que, en el paso anterior, asignamos nombreProducto como Campo de Despliegue, ahora es momento de definir esta propiedad. La descripción de cada campo nos ayudará a entenderlos. Si aún siguen sin entenderse, puede consultar el Manual de SWBForms. 

![Figura 8. Gestionar las propiedades de DataSource.](img/ds7.png)
_**Figura 8**. Gestionar las propiedades de DataSource._

Hacemos clic en el botón + ,vease la Figura 8, para agregar una nueva propiedad. Cuando terminemos de agregar los atributos principales, damos Enter para guardar los cambios. Esta pantalla no incluye un botón Guardar, en lugar de eso para persistir los cambios realizados, simplemente damos Enter y SWBForms guarda automáticamente todos los cambios realizados.

Propiedades:

* **Identificador**. El nombre con que se identifica el atributo dentro del DataSource.

* **Título**. El título que será visible al usuario final, por lo general se expresa en lenguaje que permita al usuario final reconocerlo como un dato de su operación.

* **Tipo**. Tipo de dato. Cada una de las propiedades de un DataSource debe incluir el atributo type. El tipo de dato determina el tipo de campo que se desplegará en el formulario.

* **Longitud**. Tamaño máximo de los valores de la propiedad

* **Descripción**. Una breve descripción del propósito de la propiedad.

* **Ejemplo**. Un caso de ejemplo para ilustrar los posibles valores de la propiedad.

* **Requerido**. Especifica si esta propiedad (campo) es obligatorio en un formulario.

* **Orden**. Especifica el lugar en el que se desplegará la propiedad (campo) en un formulario.

![Figura 9. Definición de la propiedad nombreProducto.](img/ds8.png)
_**Figura 9**. Definición de la propiedad nombreProducto._

Una vez ingresado el Orden, damos Enter y automáticamente, se guardan los cambios.

![Figura 10. No existe un botón guardar, una vez registrada una propiedad, SWBForms los registra automáticamente.](img/ds9.png)
_**Figura 10**. No existe un botón guardar, una vez registrada una propiedad, SWBForms los registra automáticamente._

La pestaña Índices, nos permite definir índices de base de datos. Para el caso particular de MongoDB, los índices son “estructuras de datos especiales que almacenan una pequeña porción de los datos de la colección de tal forma que sea fácil de recorrer. El índice almacena el valor de un campo específico o de un conjunto de campos, ordenados por el valor de dichos campos. El orden de cada una de las entradas del índice permite realizar consultas de igualdad o rango de manera eficiente. Es así como la documentación de MongoDB define los índices. MongoDB genera los índices en forma de Árboles-B balanceados. Esto incrementa la velocidad a la hora de buscar y devolver resultados ya ordenados.

![Figura 11. Administración de índices para el DataSource.](img/ds10.png)
_**Figura 11**. Administración de índices para el DataSource._

La pestaña Datos, presenta la vista de los datos del DataSource, almacenados en la base de datos. Permite crear nuevos registros, modificar o eliminar los existentes.

![Figura 12. Datos del DataSource.](img/ds11.png)
_**Figura 12**. Datos del DataSource._

La pestaña Importar, presenta una interfaz de usuario para importar datos al DataSource.

![Figura 13. Importar registros.](img/ds12.png)
_**Figura 13**. Importar registros._