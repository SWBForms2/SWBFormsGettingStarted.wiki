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

### Carpeta Admin

Aquí se encuentran archivos de login.jsp, passwordRecovery.jsp, register.jsp y validator.jsp. Estos son utilizados para la validación de las credenciales del usuario, para la recuperación de contraseña del usuario, para el registro de nuevos usuarios y para validaciónes.

### Personalización de la aplicación web

Para personalizar nuestra aplicación con el nombre de la aplicación, modificaremos el archivo app_config.js que se localiza dentro de la carpeta "Admin/ds".
* La propiedad **_modelid="SWBForms"** sirve para indicar el nombre del modelo o base de datos a utilizar.
* La propiedad **_dataStore="mongodb"** sirve para configurar el tipo de DataStore que se utilizará, en este caso se indica que la base de datos es de tipo MongoDB.
* La propiedad **roles**, sirve para definir los roes que se utilizaran dentro de la aplicación.
* La propiedad **eng.config.appURL="https://github.com/SWBForms2"** es una liga a la aplicación.
* La propiedad **eng.config.appName="SWBForms"** permite establecer el nuevo nombre para nuestra aplicación.
* La propiedad **eng.config.appSkin="skin-blue"** sirve para indicar el color de la interfaz, puede ser skin-green o skin-blue.
* La propiedad **eng.config.version=1.0** es para indicar la versión de la aplicación.
* La propiedad **eng.config.compileDS=false** sirve para compilar la definición de "admin_db.js" de la aplicación definida del modelo en los DataSorces.

También se pueden configurar otros parámetros de la aplicación. Como el tipo de autenticación del usuario, esta podría ser "DEFAULT" o "LDAP", si es de tipo "LDAP" se tendrían que configurar los parámetros que se describen en el mismo archivo. En la Figura 2 se muestra el contenido de este archivo.

![Archivo app_config.ds.](img/files2.png)
_**Figura 2.** Archivo app_config.ds._

El archivo app_catalogs.js se encuentran definiciones de Validators y de catálogos. Aquí se pueden agregar más Validators o catálogos según se requiera.

El archivo app_datasource.js es nuestro archivo para codificar DataSources, Validators, ValueMaps, etc. La Figura 3, muestra el archivo app_datasource.js.

![Archivo app_datasource.js.](img/files3.png)
_**Figura 3.** Archivo app_datasource.js_

Archivos que se encuentran dentro de la carpeta de Admin/jsp son los que se utilizan para el funcionamiento de la aplicación.

### Carpeta API

Contiene el archivo de getData.jsp que nos permite obtener datos a través de un token de autenticación, un topic y tipo de contenido de la forma siguiente: 

* GET **_/api/getData/[Authentication Token]/[Topic]/[Content_Type]_**

### Carpeta Utils

Contiene archivos que nos brindan utilerías como permitir una sesión sin usuario para revisar configuraciones de la aplicación en general, también existen herramientas para la creación de un usuario administrador, exportación e importación de datos de la aplicación y de datos de la administración. Existen herramientas de monitoreo y de revisión de threads. En la Figura 4 se muestra el listado de archivos dentro de esta carpeta.

![Carpeta Utils.](img/files4.png)
_**Figura 4.** Lista de archivos en la carpeta Utils_

### Carpeta WEB-INF

Contiene archivos de configuración de la aplicación Web, como el archivo web.xml, global_base.js, global.js, admindb.json y un jar que tiene librerías utilizadas para la interfaz de la aplicación.

### Archivo global_base.js

El archivo global_base.js, se ubica dentro de la carpeta WEB-INF y nos permite establecer el nombre de la base de datos y el tipo de Data Store o motor de base de datos.

Otra característica importante que encontramos en este archivo es la configuración del servidor de correos para nuestra aplicación web.

![Archivo global_base.js.](img/files5.png)
_**Figura 5.** Archivo global_base.js_

En este mismo archivo se define las bases de datos que se van a utilizar, es decir, el DataStore, puede ser uno o varios.

`//******* DataStores ***************
eng.dataStores["mongodb"] = {
    host: "localhost",
    port: 27017,
    //clientURI="mongodb://user1:pwd1@host1/?authSource=db1&ssl=true",                              //Connection by clientURI
    //clientURI: "mongodb://XXXXXXXX.documents.azure.com:10255/?ssl=true&replicaSet=globaldb",      //CosmosDB  Microsoft
    //envHost="host";                                                                               //host defined by enviroment variable
    //envPort="port";                                                                               //port defined by enviroment variable
    //envClientURI="clientURI";                                                                     //clientURI defined by enviroment variable
    class: "org.semanticwb.datamanager.datastore.DataStoreMongo",
};

//******* DataStores ***************
eng.dataStores["embedmongodb"] = {
    host: "localhost",
    port: 27017,
    dbPath: "{appPath}/../embedmongo",
    dbDataPath: "{appPath}/../embedmongo/data",  
    class: "org.semanticwb.datamanager.datastore.DataStoreEmbedMongo"
};`
