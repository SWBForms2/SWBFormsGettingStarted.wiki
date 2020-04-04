La generación de PDFs se puede realizar integrando el JasperReports, para lo cual requerimos la version desarrollo del Github (https://github.com/SWBForms2)

Ya con el proyecto montado, hay que integrar las dependencias de Jasper al archivo `SWBFormsWeb/pom.xml`


```XML
<dependency>
<groupId>net.sf.jasperreports</groupId>
    <artifactId>jasperreports</artifactId>
    <version>6.9.0</version>
</dependency>      
<dependency>
    <groupId>net.sf.jasperreports</groupId>
    <artifactId>jasperreports-fonts</artifactId>
    <version>6.9.0</version>
</dependency>
```

Se recomienda generar 2 directorios en la carpeta `/work` 

    /work/jrxml
    
para contendrá el código del reporte de Jasper con extensión .jrxml, y otro

    /work/reportes

para contendrá los jsp que generaran el reporte, en el caso de que requiera características muy específicas.


Para que SWBForms acepte las peticiones a estos nuevos directorios es necesario agregar las rutas al archivo 'SWBFormsWeb/src/main/webapp/WEB-INF/global_base.js' la línea, en el apartado de 'eng.routes':

```javascript
eng.routes["global"] = {
    ...
    routeList: [
        ...
        {routePath: "work/reportes/*", jspMapTo: "/work/reportes/", isRestricted: "true"}
    ]
};

```

>Si se desea que se tenga acceso desde el menu de files hay que modificar el archivo `/admin/jsp/prog_bar.jsp` y el archivo `/admin/jsp/editor.jsp` para agregar las rutas

Ejemplo de jsp '/work/reportes'

```jsp
<%@page import="java.util.Collections"%>
<%@page import="java.util.ArrayList"%>
<%@page import="java.util.List"%>
<%@page import="java.util.Comparator"%>
<%@page import="java.text.SimpleDateFormat"%>
<%@page import="java.text.DecimalFormat"%>
<%@page import="java.util.Calendar"%>
<%@page import="java.io.InputStream"%>
<%@page import="java.io.ByteArrayInputStream"%>
<%@page import="net.sf.jasperreports.engine.data.JsonDataSource"%>
<%@page import="net.sf.jasperreports.engine.JREmptyDataSource"%>
<%@page import="org.semanticwb.datamanager.DataList"%>
<%@page import="org.semanticwb.datamanager.SWBDataSource"%>
<%@page import="org.semanticwb.datamanager.DataMgr"%>
<%@page import="java.util.Enumeration"%>
<%@page import="org.semanticwb.datamanager.DataObject"%>
<%@page import="org.semanticwb.datamanager.SWBScriptEngine"%>
<%@page import="net.sf.jasperreports.engine.JREllipse"%>
<%@page import="java.io.FileInputStream"%>
<%@page import="java.io.FileOutputStream"%>
<%@page import="java.io.File"%>
<%@page import="org.semanticwb.datamanager.datastore.DataStoreMongo"%>
<%@page import="net.sf.jasperreports.engine.JasperRunManager"%>
<%@page import="java.io.IOException"%>
<%@page import="java.util.HashMap"%>
<%@page import="java.util.Map"%>
<%@page import="javax.servlet.*"%>
<%@page import="javax.servlet.http.*"%>
<%@page import="net.sf.jasperreports.engine.JRDataSource"%>
<%@page import="net.sf.jasperreports.engine.JRException"%>
<%@page import="net.sf.jasperreports.engine.JasperCompileManager"%>
<%@page import="net.sf.jasperreports.engine.JasperPrint"%>
<%@page import="net.sf.jasperreports.engine.JasperReport"%>
<%@page trimDirectiveWhitespaces="true" %>
<%@page contentType="text/html" pageEncoding="UTF-8"%>
<%!
    public boolean GetReport(HttpServletResponse response, InputStream report, Map<String, Object> params, JRDataSource dataSource, String fileName) {	
        try {
            JasperReport jasper = JasperCompileManager.compileReport(report);

            response.setContentType("application/pdf");
            response.setHeader("Content-disposition", "attachment; filename=" + fileName + ".pdf");
            byte[] bytes= JasperRunManager.runReportToPdf(jasper, params, dataSource);

            ServletOutputStream outStream = response.getOutputStream();
            outStream.write(bytes, 0, bytes.length);

            response.getOutputStream().flush();
            response.getOutputStream().close();
            return true;
        } catch (JRException ex) {
            ex.printStackTrace();
            return false;
        } catch (IOException ex) {
            ex.printStackTrace();
            return false;

        }
    }
%>

<%
    String method = request.getMethod();
    if (method.equals("POST") || true) {
        SWBScriptEngine eng = DataMgr.initPlatform("/admin/ds/admin.js", session);
        DataObject user = eng.getUser();    

        SWBDataSource dsUsers = eng.getDataSource("User");
        DataObject query;
        DataList qResponse;   
        
        Map<String, Object> params = new HashMap<>();
        
        String fileName = "usuarios";
        String reporteJRXML = "";
        FileInputStream jrxml = null;
        jrxml = new FileInputStream(DataMgr.getApplicationPath() + "/work/jrxml/" + fileName + ".jrxml");
     
        params.put("fullname", user.getString("fullname","---"));

        query = new DataObject();
        query.addSubObject("data").addParam("active","true");
        qResponse = dsUsers.fetch(query).getDataObject("response").getDataList("data");
        
        List<String> users= new ArrayList();
        for(int i = 0; i < qResponse.size(); i++){
           users.add(qResponse.getDataObject(i).getString("email"));
        }
        
        params.put("users",users);
        String url = request.getRequestURL().toString();
        String baseURL = url.substring(0, url.length() - request.getRequestURI().length()) + request.getContextPath() + "/";
        params.put("logo_url", baseURL + "work/logo.png");        
        params.put("cntx",request.getContextPath());
        
        if (jrxml == null) {
            InputStream io = new ByteArrayInputStream(reporteJRXML.getBytes("UTF-8"));
            GetReport(response, io, params, new JREmptyDataSource(1), fileName);
        } else {
            GetReport(response, jrxml, params, new JREmptyDataSource(1), fileName);
        }
    }
%>
```

Ejemplo de jrxml '/work/jrxml'

```xml

<?xml version="1.0" encoding="UTF-8"?>
<!-- Created with Jaspersoft Studio version 6.2.0.final using JasperReports Library version 6.2.0  -->
<!-- 2016-01-12T12:42:09 -->
<jasperReport xmlns="http://jasperreports.sourceforge.net/jasperreports" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://jasperreports.sourceforge.net/jasperreports http://jasperreports.sourceforge.net/xsd/jasperreport.xsd" name="Blank_A4" pageWidth="595" pageHeight="842" whenNoDataType="AllSectionsNoDetail" columnWidth="555" leftMargin="20" rightMargin="20" topMargin="20" bottomMargin="20" uuid="0d8318ac-465f-4747-a8c9-0585d6545d14">
	<property name="com.jaspersoft.studio.data.defaultdataadapter" value="One Empty Record"/>
	<scriptlet name="Hello" class="com.sadakar.jasper.Test4">
		<scriptletDescription><![CDATA[]]></scriptletDescription>
	</scriptlet>
	<queryString>
		<![CDATA[]]>
	</queryString>
	<background>
		<band splitType="Stretch"/>
	</background>
	<summary>
		<band height="160" splitType="Stretch">
			<textField>
				<reportElement x="0" y="40" width="336" height="30" uuid="479fad6f-a3d4-44ea-b96e-dfe8d0db83d9"/>
				<textFieldExpression><![CDATA[$P{Hello_SCRIPTLET}.hello()]]></textFieldExpression>
			</textField>
		</band>
	</summary>
</jasperReport>
```