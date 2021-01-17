SWBForms nos permite la carga de clases de Java al levantar el Servidor de Aplicaciones como Tomcat.

Para hacer esto se tiene que configurar en el Engine la Clase a cargar y crear la clase de Java con lo que se requiere cargar o ejecutar al levantar el servidor de aplicaciones.

**1** - _**Configuración de la Clase a cargar**_:

El archivo que se tiene que configurar es el de **_/WEB-INF/global.js_**

A continuación se muestra la configuración para cargar el Engine desde el inicio y no hasta que se firme en la aplicación un usuario.

```json 
eng.require("/WEB-INF/global_base.js",true);

eng.config.startup = {
	ExtractorInit: {
		class: "ExtractorInitializer"
	}
};
```

En este ejemplo se configura a través de eng.config.startup como un JSON con el nombre de ExtratorInit que es el nombre asociado a la clase que se cargará al iniciar el Tomcat definida como class: "ExtractorInitializer".

**2** - _**Definición de la clase de Java "ExtractorInitializer"**_

```java

import org.semanticwb.datamanager.DataMgr;
import org.semanticwb.datamanager.DataObject;
import org.semanticwb.datamanager.SWBScriptEngine;

import java.util.Date;

public class ExtractorInitializer {

	public ExtractorInitializer(DataObject config) {
		System.out.println("====================================================================================");
		System.out.println("ExtractorInitializer "+new Date());
		System.out.println("====================================================================================");
		SWBScriptEngine eng=DataMgr.getUserScriptEngine("/admin/ds/admin.js", (DataObject)null, false);
		eng.reloadScriptEngine();
		System.out.println("====================================================================================");

	}
}

```  
 

En esta clase lo único que se va a ejecutar al levantar el servidor de aplicaciones es lo que se muestra en el constructor. Manda un mensaje a la consola del Tomcat que se inicia el ExtractorInitializer con la fecha en que se ejecutó y lo único que hace es la de recargar el ScriptEngine. Esto mismo nos permite, en este ejemplo, el de que se ejecuten automáticamente los extractores definidos en la plataforma.

Aquí también el desarrollador podría hacer algún proceso o algo en específico según sea el caso.   
