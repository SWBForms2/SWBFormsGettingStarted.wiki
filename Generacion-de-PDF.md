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

>Si se desea que se tenga acceso desde el menú _files_ hay que modificar el archivo `/admin/jsp/prog_bar.jsp` y el archivo `/admin/jsp/editor.jsp` para agregar las rutas

Para este ejemplo se agrega una elemento nuevo en el menú 

![Figura 1. Alta de opción en el menú.](img/pdfmenu.png)

y se agregan los siguientes archivos

Ejemplo de jsp '/work/reportes/usuario.jsp'

```jsp
<%@page import="java.util.Collections"%><%@page import="java.util.ArrayList"%><%@page import="java.util.List"%><%@page import="java.util.Comparator"%><%@page import="java.text.SimpleDateFormat"%>
<%@page import="java.text.DecimalFormat"%><%@page import="java.util.Calendar"%><%@page import="java.io.InputStream"%><%@page import="java.io.ByteArrayInputStream"%>
<%@page import="net.sf.jasperreports.engine.data.JsonDataSource"%><%@page import="net.sf.jasperreports.engine.JREmptyDataSource"%><%@page import="org.semanticwb.datamanager.DataList"%>
<%@page import="org.semanticwb.datamanager.SWBDataSource"%><%@page import="org.semanticwb.datamanager.DataMgr"%><%@page import="java.util.Enumeration"%>
<%@page import="org.semanticwb.datamanager.DataObject"%><%@page import="org.semanticwb.datamanager.SWBScriptEngine"%><%@page import="net.sf.jasperreports.engine.JREllipse"%>
<%@page import="java.io.FileInputStream"%><%@page import="java.io.FileOutputStream"%><%@page import="java.io.File"%><%@page import="org.semanticwb.datamanager.datastore.DataStoreMongo"%>
<%@page import="net.sf.jasperreports.engine.JasperRunManager"%><%@page import="java.io.IOException"%><%@page import="java.util.HashMap"%><%@page import="java.util.Map"%>
<%@page import="javax.servlet.*"%><%@page import="javax.servlet.http.*"%><%@page import="net.sf.jasperreports.engine.JRDataSource"%><%@page import="net.sf.jasperreports.engine.JRException"%>
<%@page import="net.sf.jasperreports.engine.JasperCompileManager"%><%@page import="net.sf.jasperreports.engine.JasperPrint"%><%@page import="net.sf.jasperreports.engine.JasperReport"%>
<%@page trimDirectiveWhitespaces="true" %>
<%@page contentType="text/html" pageEncoding="UTF-8"%>
<%!
    public boolean GetReport(HttpServletResponse response, InputStream report, Map<String, Object> params, JRDataSource dataSource, String fileName) {
        try {
            JasperReport jasper = JasperCompileManager.compileReport(report);

            response.setContentType("application/pdf");
            response.setHeader("Content-disposition", "attachment; filename=" + fileName + ".pdf");
            byte[] bytes = JasperRunManager.runReportToPdf(jasper, params, dataSource);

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

        String fileName = "usuario";
        String reporteJRXML = "";
        FileInputStream jrxml = null;
        jrxml = new FileInputStream(DataMgr.getApplicationPath() + "/work/jrxml/" + fileName + ".jrxml");

        query = new DataObject();
        query.addSubObject("data").addParam("email", eng.getUser().getString("email"));
        qResponse = dsUsers.fetch(query).getDataObject("response").getDataList("data");

        if (qResponse.size() > 0) {
            DataObject u = qResponse.getDataObject(0);
            params.put("fullname", u.getString("fullname"));
            params.put("birthday", u.getString("birthday"));
            params.put("address", u.getString("address"));
            params.put("updated", u.getISODate("updated"));
        }
        if (jrxml == null) {
            InputStream io = new ByteArrayInputStream(reporteJRXML.getBytes("UTF-8"));
            GetReport(response, io, params, new JREmptyDataSource(1), fileName);
        } else {
            GetReport(response, jrxml, params, new JREmptyDataSource(1), fileName);
        }
    }
%>
```

Ejemplo de jrxml '/work/jrxml/usuario.jrxml'

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- Created with Jaspersoft Studio version 6.9.0.final using JasperReports Library version 6.9.0-cb8f9004be492ccc537180b49c026951f4220bf3  -->
<jasperReport xmlns="http://jasperreports.sourceforge.net/jasperreports" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://jasperreports.sourceforge.net/jasperreports http://jasperreports.sourceforge.net/xsd/jasperreport.xsd" name="reporte_usuarios" pageWidth="595" pageHeight="842" columnWidth="555" leftMargin="20" rightMargin="20" topMargin="30" bottomMargin="30" uuid="ae388952-1fc0-472a-9e2d-4c3c84e8feff">
	<property name="com.jaspersoft.studio.data.defaultdataadapter" value="One Empty Record"/>
	<parameter name="fullname" class="java.lang.String"/>
	<parameter name="birthday" class="java.lang.String"/>
	<parameter name="address" class="java.lang.String"/>
	<parameter name="updated" class="java.lang.String"/>
	<title>
		<band height="40" splitType="Stretch">
			<staticText>
				<reportElement key="" x="0" y="0" width="460" height="30" uuid="1768da7b-f82d-42ac-b74e-e5f1c3d55526">
					<property name="com.jaspersoft.studio.element.name" value="title"/>
				</reportElement>
				<text><![CDATA[Datos del usuario activo]]></text>
			</staticText>
		</band>
	</title>
	<detail>
		<band height="110" splitType="Stretch">
			<staticText>
				<reportElement x="0" y="0" width="90" height="20" uuid="61dbefb5-f131-42a7-8797-3a32632b83f9"/>
				<text><![CDATA[Nombre:]]></text>
			</staticText>
			<textField>
				<reportElement x="100" y="0" width="100" height="20" uuid="e02988b1-eb06-47a9-89b3-7337e8a22a99"/>
				<textFieldExpression><![CDATA[$P{fullname}]]></textFieldExpression>
			</textField>
			<staticText>
				<reportElement x="0" y="30" width="90" height="20" uuid="61dbefb5-f131-42a7-8797-3a32632b83f9"/>
				<text><![CDATA[Nacimiento:]]></text>
			</staticText>
			<textField>
				<reportElement x="100" y="30" width="100" height="20" uuid="dde406de-e2c6-4ada-8e4b-30e36be88912"/>
				<textFieldExpression><![CDATA[$P{birthday}]]></textFieldExpression>
			</textField>
			<staticText>
				<reportElement x="0" y="60" width="90" height="20" uuid="61dbefb5-f131-42a7-8797-3a32632b83f9"/>
				<text><![CDATA[Direccion:]]></text>
			</staticText>
			<textField>
				<reportElement x="100" y="60" width="100" height="20" uuid="3b333994-c4b7-4779-8e7c-0e1e058ab7cf"/>
				<textFieldExpression><![CDATA[$P{address}]]></textFieldExpression>
			</textField>
			<staticText>
				<reportElement x="0" y="90" width="90" height="20" uuid="61dbefb5-f131-42a7-8797-3a32632b83f9"/>
				<text><![CDATA[Actualización:]]></text>
			</staticText>
			<textField>
				<reportElement x="100" y="90" width="100" height="20" uuid="687de523-1a36-4882-8c58-9da109e187f1"/>
				<textFieldExpression><![CDATA[$P{updated}]]></textFieldExpression>
			</textField>
		</band>
	</detail>
</jasperReport>

```

<!-- 
Esto podría servir si se desea mandar todo como objetos dentro del hashmap de parámetros pero hay que probarlo
https://stackoverflow.com/questions/46509414/how-to-iterate-a-list-and-print-its-content-one-by-one-in-each-groupfooter

-->


![Figura 2. Ejemplo de PDF generado.](img/pdfejemplo.png)
