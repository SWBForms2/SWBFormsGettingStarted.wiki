## Para instalar SWBForms para utilizarse.

1. Descargar el archivo de despliegue de SWBForms, [SWBForms-1.0-SNAPSHOT.war](https://github.com/SWBForms2/SWBFormsGettingStarted/wiki/SWBForms-1.0-SNAPSHOT.war) 
2. Expandir SWBForms-1.0-SNAPSHOT.war en el sistema de archivos local
3. Descargar el archivo jetty-runner-9.4.27.jar en [https://mvnrepository.com/artifact/org.eclipse.jetty/jetty-runner](https://mvnrepository.com/artifact/org.eclipse.jetty/jetty-runner)
4. Se debe tener instalado y funcionando MongoDB
5. Levantar el servicio de Jetty mediante el siguiente comando:
```java
        java -jar [ruta al archivo]/jetty-runner-9.4.27.jar [ruta al directorio]/SWBForms-1.0-SNAPSHOT
``` 
6. Acceder a la dirección: http://localhost:8080/

Para iniciar sesión utilizar:

     * Usuario: admin@semanticwb.org 
     * Contraseña: admin 


## Para instalar SWBForms en un ambiente local Windows, y montarlo en NetBeans siga los siguientes pasos:

1. Descargar el archivo de despliegue de SWBForms, [SWBForms-1.0-SNAPSHOT.war](https://github.com/SWBForms2/SWBFormsGettingStarted/wiki/SWBForms-1.0-SNAPSHOT.war) 
2. Expandir SWBForms-1.0-SNAPSHOT.war en el sistema de archivos local
3. Crear un archivo de texto y nombrarlo ROOT.xml
4. ROOT.xml debe contener únicamente la siguiente información:
 &lt;Context path="" docBase="C:\MiUbicacion\SWBForms-1.0-SNAPSHOT"/&gt;
5. Este archivo ROOT.xml debe copiarse en el siguiente directorio del servidor de aplicaciones
Tomcat: ApacheTomcat_8/conf/Catalina/localhost/ 
6. Iniciar Tomcat

_7. Crear una cuenta para acceder al ambiente de programación. Escribir_
_http://localhost:8080/utils/createAdminUser.jsp en la barra de direcciones del navegador_
_Web y pulsar la tecla Enter._
_8. Agregar la nueva cuenta en la Base de datos. Escribir_
_http://localhost:8080/utils/importAdmin.jsp en la barra de direcciones del navegador Web y pulsar la tecla Enter._
9. Acceder a la dirección: http://localhost:8080/. Debe mostrarse una pantalla parecida a la mostrada en la Figura 1.
Para iniciar sesión utilizar:

     * Usuario: admin@semanticwb.org 
     * Contraseña: admin 

### Descargar SWBForms desde GitHub

SWBForms es accesible mediante la herramienta de desarrollo colaborativo de software GitHub (https://github.com) en la dirección especifica https://github.com/SWBForms , una vez que se ha ingresado a la página GitHub de SWBForms se puede observar una pantalla como la que se muestra en la figura 12. 

![Figura 1. Pantalla en GitHub de SWBForms.](img/instal1.png)
_**Figura 1**. Pantalla en GitHub de SWBForms._

En la página de github https://github.com/SWBForms que se muestra en la Figura 1, se encuentran el conjunto de herramientas SWBForms y desde esta página pueden ser descargadas para su uso mediante algún IDE como Netbeans. En el caso de Netbeans este proceso se puede realizar de la siguiente forma: 

### Descargando SWBForms mediante Netbeans

Dentro de la pantalla principal de Netbeans se selecciona el menu “Team” (Equipo) y dentro de éste, el submenú “Git”; posteriormente, la opción “Clone” (Clonar).  Como se muestra en la Figura 2.  

![Figura 2. Seleccionando la opción “Clone (Clonar)” dentro del menú principal de Netbeans.](img/instal2.png)
_**Figura 2**. Seleccionando la opción “Clone (Clonar)” dentro del menú principal de Netbeans._

Una vez seleccionada la opción “clone (Clonar)” se muestra una pantalla como en la Figura 3, donde se indica la dirección del repositorio GitHub del proyecto que se desea importar a Netbeans.

![Figura 3. Indicando la dirección del software a descargar desde Github y el lugar donde se almacenará a nivel local.](img/instal3.png)
_**Figura 3**. Indicando la dirección del software a descargar desde Github y el lugar donde se almacenará a nivel local._

Por ejemplo: si se desea descargar la aplicación Web maestra para el desarrollo de proyectos conocida como SWBForms del repositorio principal GitHub de SWBForms (ver figura 4), se ingresa la dirección .git del proyecto a descargar. Esta dirección Web que se obtiene al ingresar a la liga del proyecto dentro del repositorio GitHub en este caso la dirección correspondiente es: https://github.com/SWBForms/SWBForms.git , ver la Figura 5.

![Figura 4. Pantalla de la página GitHub del proyecto SWBForms a descargar y el cuadro que contiene la dirección .git para su descarga, que se obtiene al oprimir el boton “Clone or download”.](img/instal4.png)
_**Figura 4**. Pantalla de la página GitHub del proyecto SWBForms a descargar y el cuadro que contiene la dirección .git para su descarga, que se obtiene al oprimir el boton “Clone or download”._

Una vez que se ha ingresado la URL del proyecto que se desea importar; se especifica -si es el caso- el directorio donde se guardará el código descargado. En la figura 14 se deja el directorio por defecto sugerido por NetBeans. 

Posteriormente, se muestra una pantalla en la que se solicita seleccionar las versiones que se desean instalar de la aplicación que se está descargando, para este ejemplo se dejan las opciones por defecto, ver la Figura 5. 

![Figura 5. Pantalla de selección de versiones a descargar de una aplicación desde GitHub.](img/instal5.png)
_**Figura 5**. Pantalla de selección de versiones a descargar de una aplicación desde GitHub._

Una vez que se seleccionó la opción “Siguiente” se muestra una pantalla donde nuevamente se pide confirmar el nombre de la aplicación y el directorio en el cual será instalada. Dejando las opciones por defecto se comienza con el proceso de descarga de la aplicación y su instalación para su uso mediante NetBeans, ver la Figura 6.

![Figura 6. Conformación del directorio de instalación del proyecto descargado desde GitHub.](img/instal6.png)
_**Figura 6**. Conformación del directorio de instalación del proyecto descargado desde GitHub._

Finalmente, veremos la estructura del proyecto que se ha importado dentro de Netbeans desde GitHub. En este ejemplo, se descargó de GitHub el proyecto SWBForms que es un esqueleto para el desarrollo de aplicaciones Web mediante SWBForms, ver las figuras 7 y 8. 

![Figura 7. Proyecto SWBForms ya importado en Netbeans.](img/test.png)
_**Figura 7**. Proyecto SWBForms ya importado en Netbeans._

![Figura 8. Detalle de la estructura del proyecto SWBForms ya importada en Netbeans.](img/test.png)
_**Figura 8**. Detalle de la estructura del proyecto SWBForms ya importada en Netbeans._

Con esto se concluye el proceso de descarga e instalación de una aplicación mediante GitHub. 