SWBForms cuenta con la facilidad de exportar las aplicaciones desarrolladas hacia otros ambientes como por ejemplo podrían ser ambientes de integración y pruebas o para implantación en ambientes productivos. La Figura 1, muestra cómo acceder a esta interfaz en la Ficha Programación. Para tales efectos, seleccionamos los DataSources de la caja de selección múltiple App DataSources.

![Figura 1. Export-Data](img/utils1.png)
**Figura 1**. Export-Data

Pero SWBForms va más allá, no solo permite exportar los DataSources de nuestra aplicación web sino también los cambios hechos a nivel sistema, es decir, cualquier cambio que hagamos en la ingeniería base de SWBForms, en nuestro ambiente local de desarrollo, lo podemos replicar en otros ambientes, como por ejemplo, un ambiente de desarrollo e integración. De esta forma, los cambios hechos a nivel sistema son fácilmente portados a otros ambientes. A continuación, se listan los artefactos de sistema, que podemos exportar. La Figura 2, muestra los archivos seleccionados en las listas desplegables de selección.:

* DataExtractor
* DataProcessor
* DataService
* DataSource
* DataSourceFields
* DataSourceFieldsExt
* DataSourceIndex
* DataSourceIndexFields
* FormProcessor
* GlobalScript
* Page
* PageProps
* SWBF_Process
* SWBF_ProcessLog
* SWBF_State
* SWBF_Transition
* SWBF_TransitionStates
* ScriptDataSourceField
* Validator
* ValidatorExt
* ValueMap
* ValueMapValues

![Figura 2. Datos exportados exitosamente.](img/utils6.png)
**Figura 2**. Datos exportados exitosamente.

Para seleccionar varios archivo bastará seleccionarlos con el mouse y arrastra con el botón presionado. En caso de querer seleccionar archivos que no están contiguos, se pueden seleccionar con el mouse, manteniendo oprimido el botón Ctrl. En caso de querer quitar la selección de un archivo, basta con seleccionarlo, nuevamente, con el mouse manteniendo el botón Ctrl presionado.