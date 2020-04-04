Si se desea implementar funcionalidades no incluidas una opción simple es el uso de JSP

Para eso se configura un elemento del tipo **URL Content** de la opción **Menus** apuntando a el JSP ubicado en la carpeta `work`

El JSP básico seria el siguiente:

```jsp
<%@page import="org.semanticwb.datamanager.SWBScriptEngine"%>
<%@page import="org.semanticwb.datamanager.DataMgr"%>
<%@page contentType="text/html" pageEncoding="UTF-8"%>
<%
SWBScriptEngine eng = DataMgr.initPlatform("/admin/ds/datasources.js", session);
%>
<html>
    <body> 
    </body>
</html>
``` 
debe contener la estructura mínima de una pagina HTML ya que son accesados mediante un `IFRAME´

A continuación un JSP que muestra el listado de usuarios
```jsp

```