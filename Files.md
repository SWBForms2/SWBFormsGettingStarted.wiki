SWBForms cuenta con la flexibilidad de poder editar los archivos de sistema, tanto los que componen la base de ingeniería de SWBForms, como los demás archivos que pertenecen al funcionamiento de la aplicación. La Figura 1, muestra la selección de la carpeta Admin.

![Archivos en carpeta Admin.](img/files1.png)
_**Figura 1.** Archivos en carpeta Admin._

Los archivos de sistema están comprendidos en las carpetas:

* Admin
* ds
* jsp
* API
* WEB-INF

Los archivos de aplicación, se encuentrán en:

* Work

Por supuesto que no existe una delimitación rigurosa en esta clasificación, existen algunos archivos de aplicación que se encontrarán en algunas carpetas de sistema.

### Personalización de la aplicación web

Para personalizar nuestra aplicación con el nombre de la aplicación, modificaremos el archivo app_config.js.

La propiedad eng.config.appName="SWBForms" permite establecer el nuevo nombre para nuestra aplicación.

El archivo app_datasource.js es nuestro archivo para codificar DataSources, Validators, ValueMaps, etc. La Figura 2, muestra el archivo app_datasource.js.

![Archivo app_datasource.js.](img/files2.png)
_**Figura 2.** Archivo app_datasource.js_

### global_base.js

El archivo global_base.js, se ubica dentro de la carpeta WEB-INF y nos permite establecer el nombre de la base de datos y el Data Store o motor de base de datos.

Otra característica importante que encontramos en este archivo es la configuración del servidor de correos para nuestra aplicación web.

![Archivo app_datasource.js.](img/files3.png)
_**Figura 3.** Archivo app_datasource.js_