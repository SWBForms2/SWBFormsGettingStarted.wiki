Esta plataforma permite hacer uso de notificaciones vía correo electrónico. Para configurar las notificaciones lo único que se tendría que hacer es configurar el servidor de correo electrónico. Soporta servidores de correo electrónico de tipo SMTP o IMAP. En la Figura 1 se muestra la configuración del servidor de correo electrónico. Aquí podemos ver como ejemplo en la configuración el servidor de Gmail.

![Figura 1. Configuración Servidor de Correo](img/notificacion1.png)
_**Figura 1.** Configuración Servidor de Correo_ 

La configuración se tiene que hacer en el archivo global_base.js, que se encuentra dentro de la carpeta "/WEB_INF". En el siguiente segmento de código JSON podemos ver la configuración del servidor de correo.

```json
eng.config = {
    baseDatasource: "/WEB-INF/global.js",
    appName: "SWBForms",
    dsCache: true,
    mail: {
        from: "xxx@gmail.com",
        fromName: "Name",
        host: "smtp.gmail.com",
        user: "xxx@gmail.com",
        passwd: "password",
        port:465,
        transport: "smtps", //smtp, smtps        
        ssltrust: "*",
        starttls: "true"           
    },     
/*    
    startup: {
        cloudino: {
            class: "io.cloudino.Loader",
            dataSourcePath: "/admin/js/cloudino.js",
            port: 9494,
        }
    }
*/    
};
```
Las propiedades a configurar son "**from**" en donde se configura la cuenta de correo a utilizar para el envío de notificaciones. "**fromName**" es en donde se configura el nombre de la cuenta que podría ser "Administrador". En "**host**" se configura el servidor de correo a utilizar. En "**user**" se configura el usuario de la cuenta. En "**passwd**" se configura la contraseña del "**user**" para que se puedan enviar las notificaciones a través de esta cuenta. En "**port**" el puerto que se utiliza para el envío de correos. En "**transport**" se configura el tipo de transporte que utiliza el servidor.También se configura si se utiliza "**ssltrust**" y "**starttls**".  

```json
mail: {
        from: "xxx@gmail.com",
        fromName: "Name",
        host: "smtp.gmail.com",
        user: "xxx@gmail.com",
        passwd: "password",
        port:465,
        transport: "smtps", //smtp, smtps        
        ssltrust: "*",
        starttls: "true"           
    },     
``` 

### Uso del API de SWBForms para el envío de notificaciones

Para utilizar la funcionalidad de envío de correo electrónico es a través de engine . En el siguiente segmento de código se muestra el uso de esta funcionalidad dentro de un DataService. Después de procesar los datos y hacer la persistencia se ejecuta el DataService en donde se hace ésta notificación.

### Ejemplo con JavaScript en un DataService

```javascript
function(request, response, dataSource, action, trxParams){
    //your code
    //Encode SHA
    var enc=this.utils.encodeSHA("Hola Mundo");
  	print("Hola Mundo:"+enc);
  
    this.utils.sendMail("correo@gmail.com", "Asunto", "Contenido del mensaje del correo electrónico");
  
}
``` 

### Ejemplo con Java en un JSP 

```java
    String contextPath = request.getContextPath();     
    final SWBScriptEngine eng = DataMgr.initPlatform("/admin/ds/admin.js", session);
    final HttpServletRequest req=request;
    DataObject user = eng.getUser();
    eng.getUtils().sendHtmlMail(user.getString("mail"), "Asunto", "Contenido del mensaje");
```

 