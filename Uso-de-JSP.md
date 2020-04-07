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
<%@page import="java.util.Date"%>
<%@page import="java.util.Locale"%>
<%@page import="org.semanticwb.datamanager.SWBDataSource"%>
<%@page import="org.semanticwb.datamanager.DataList"%>
<%@page import="org.semanticwb.datamanager.DataObject"%>
<%@page import="org.semanticwb.datamanager.SWBScriptEngine"%>
<%@page import="org.semanticwb.datamanager.DataMgr"%>
<%@page contentType="text/html" pageEncoding="UTF-8"%>
<%
        SWBScriptEngine eng = DataMgr.initPlatform("/admin/ds/datasources.js", session);
%>
<html>
    <body> 
        <h1>Listado de usuarios</h1>
<%
        DataObject query;
        DataList qResponse;
        
        SWBDataSource dsUsers = eng.getDataSource("User");
        
        query = new DataObject();
        DataObject ex = new DataObject();
        ex.addParam("$exists","true");
        query.addSubObject("data"). addParam("email", ex);
        qResponse = dsUsers.fetch(query).getDataObject("response").getDataList("data");
%>        
        <ul>
<%
        for (int i=0; i<qResponse.size();i++){
            DataObject usu = qResponse.getDataObject(i);
%> 
<li>
    Nombre:<%=usu.getString("fullname")%>
    Dirección:<%=usu.getString("address","N/A")%>  
    Cumpleaños:<%=usu.getDateFormated("birthday",new Date(),"dd MMMM yyyy",new Locale("es", "MX"))%>
</li>
<%
        }
%> 
        </ul>
    </body>
</html>
```