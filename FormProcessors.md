Los FormProcessors facilitan la validación de un formulario, permitiendo implementar funciones complejas que satisfagan las restricciones definidas en las reglas de negocio de la aplicación web. Tienen una lógica de funcionamiento muy parecida a los DataProcessor, en el sentido de que cuentan con la misma arquitectura que los DataProcessor pero se ejecutan antes de que sean enviados al servidor por un submit.

![Figura 1. FormProcessor del DataSource Departamento.](img/formp1.png)
_**Figura 1**. FormProcessor del DataSource Departamento._

Los FormProcessors intervienen en dos tiempos muy específicos para realizar la validación:

* **Init**. Al inicio, cuando se carga el formulario en el cliente.
* **Change**. Cada vez que se modifica un campo del formulario.

![Figura 2. FormProcessor del DataSource Departamento.](img/formp2.png)
_**Figura 2**. FormProcessor del DataSource Departamento._

* **request.data.propertyName**. Permite establecer valores iniciales a cualquier propiedad que aparezca en el formulario. Ejemplo:

	`request.data.nombre = "Departamento de Recursos Humanos";`

* **request.data._hints**. Permite mostrar indicaciones que se muestran a un lado de los campos del formulario, asociados a las propiedades del DataSource, que aquí se especifican. Ejemplo:

	`request.data._hints = {"nombre":"Ver las directivas de nombrado"};`

* **request.data._errors**. Permite mostrar mensajes de error en los campos del formulario, asociados a las propiedades del DataSource, que aquí se especifican. Si lo definimos en un FormProcessor de inicio, al momento de cargarse el formulario, aparecerán los mensajes de error en esos campos. Ejemplo:

	`request.data._errors = {
					"nombre":"Nombre de departamento incorrecto", 
					"clave":"La clave de departamento debe ser alfanumérica"
				};`

* **request.data._enabled**. Permite activa o desactivar los campos del formulario, asociados a las propiedades del DataSource, que aquí se especifican. Ejemplo:

	`request.data._enabled = {"nombre":false};  // Desactiva el campo nombre`

* **request.data._visible**. Permite mostrar/ocultar los campos del formulario, asociados a las propiedades del DataSource, que aquí se especifican. Ejemplo:

	`request.data._visible = {"nombre":false};  // Oculta el campo nombre`

* **request.data._msg**. Permite mostrar mensajes generales, es decir, no están asociados directamente a ningún campo en el formulario. Ejemplo:

	`request.data._msg = "Hola mundo";`