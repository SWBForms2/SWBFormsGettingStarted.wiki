Soporte para la autenticación de usuarios del Directorio Activo. Esto nos permite que a través de una configuración sencilla de la aplicación se pueda utilizar la base de datos de usuarios del Directorio Activo.

En el momento que el usuario entre a la aplicación ligada al LDAP, automáticamente verificará sus credenciales y si son correctas se replicarán los datos básicos del usuario a la base de datos local para que a través de esta se le asignen roles específicos para que pueda interactuar con las diferentes secciones de la aplicación desarrollada. En la Figura 1 se muestra la configuración que se debe de hacer para conectarse al LDAP. Aquí se determinan la información que se quiera replicar del usuario a la base de datos local.


![Figura 1. Configuración LDAP](img/ldap1.png)
_**Figura 1.** Configuración LDAP_
