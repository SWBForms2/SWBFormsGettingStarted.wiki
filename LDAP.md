Soporte para la autenticación de usuarios del Directorio Activo. Esto nos permite que a través de una configuración sencilla de la aplicación el poder utilizar la base de datos de usuarios del Directorio Activo. Es muy importante señalar para qué funcione adecuadamente, que el servidor de la aplicación tenga acceso o se conecte con el servidor del Directorio Activo. 

En el momento que el usuario entre a la aplicación ligada al LDAP, automáticamente verificará sus credenciales y si son correctas se replicarán los datos básicos del usuario a la base de datos local para que a través de esta se le asignen roles específicos para que pueda interactuar con las diferentes secciones de la aplicación desarrollada. En la Figura 1 se muestra la configuración que se debe de hacer para conectarse al LDAP. Aquí se determinan la información que se quiera replicar del usuario a la base de datos local.


![Figura 1. Configuración LDAP](img/ldap1.png)
_**Figura 1.** Configuración LDAP_


A continuación se muestra dónde se tiene que realizar la configuración del LDAP para poder utilizar esta característica del SWBForms. El archivo a modificar es app_config.js que se localiza en [directorio del SWBForms]/admin/ds/app_config.js

En esta propiedad "eng.config.AUTH_TYPE" se define el tipo de Autenticación; la de defecto (DEFAULT) que es directo a la base de datos local o la de Directorio Activo (LDAP)  

```json
eng.config.AUTH_TYPE="DEFAULT"; //DEFAULT, LDAP 
```

Cuando es de tipo "LDAP" se tiene que configurar las siguientes propiedades en este mismo archivo. La clase del Context a utilizar se define en la propiedad de "**INITIAL_CONTEXT_FACTORY**". En la propiedad de "**PROVIDER_URL**" se define el servidor, en este caso se puso "_**ldap://[IP Server]**_", las demás configuraciones serán de acuerdo al servidor del Directorio Activo propio.  

```json 
// IF AUTH_TYPE == LDAP
eng.config.LDAP={
    INITIAL_CONTEXT_FACTORY:"com.sun.jndi.ldap.LdapCtxFactory",
    PROVIDER_URL:"ldap://192.168.97.22",
    SEARCH_NAME:"DC=infotec,DC=mx",
    OBJECT_CLASS:"person",
    SECURITY_AUTHENTICATION:"Simple",
    REFERRAL:"follow",
    SYNCUSER:true,
    USER_FULLNAME:"name",  //cn, 
    USER_NAME:"givenName",
    USER_SNAME:"sn",
    USER_LASTNAME:"extensionAttribute3",
    USER_SECONDLASTNAME:"extensionAttribute4",
    USER_EMAIL:"mail",
    USER_THUMBNAIL:"thumbnailPhoto",
    //USER_EXTATTR1:"extensionAttribute3",
    //USER_EXTATTR2:"extensionAttribute4",
    USER_EXTATTR3:"extensionAttribute6",
    USER_EXTATTR4:"extensionAttribute5",
    USER_EXTATTR5:"extensionAttribute7"
};
```

Para las propiedades que empiezan con "USER_", son propiamente los datos del usuario que se van a mapear con la información que viene del Directorio Activo. Se le indica que propiedad del usuario corresponde a que propiedad del Directorio Activo. Estas dependerán de cómo están configuradas en el servidor del Directorio Activo. Se debe de tener conocimiento de la propiedades definidas en el servidor local. Para esta configuración, en _**USER_LASTNAME**_ se utiliza la propiedad extendida propia de este directorio activo **_extensionAttribute3_**  y para **_USER_SECONDLASTNAME_** se utilizó **_extensionAttribute4_**. Esta configuración no es común para todos.