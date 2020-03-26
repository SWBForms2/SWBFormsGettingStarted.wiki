Soporte para el manejo de múltiples perfiles para un mismo usuario. Esto es que un mismo usuario puede contar con varios perfiles o roles y en base a esto la aplicación mostrará variantes del menú de acuerdo al perfil seleccionado. En la Figura 1 se muestra la solicitud de las credenciales del usuario.

![Solicitud de Credenciales de Acceso](images/multiple1.png)
_**Figura 1.** Solicitud de Credenciales de Acceso_ 

Después de la validación si el usuario cuenta con múltiples perfiles se despliegan y se tendría que seleccionar uno. En la Figura 2, se muestra las diferentes opciones de perfiles.

![Selección de Perfil](images/multiple2.png)
_**Figura 2.** Selección de Perfil_

Para que la aplicación se comporte de esta manera se modificó el Login y se agregó una relación de usuario-rol para definir los perfiles. En la Figura3, se muestra un ejemplo de definición de los diferentes perfiles asociados a un mismo usuario.

![Definición de Perfiles](images/multiple3.png)
_**Figura 3.** Definición de Perfiles_