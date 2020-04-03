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

    /work/reporte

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

Si se desea que se tenga acceso desde el menu de files hay que modificar el archivo `/admin/jsp/prog_bar.jsp` y el archivo `/admin/jsp/editor.jsp` para agregar las rutas
