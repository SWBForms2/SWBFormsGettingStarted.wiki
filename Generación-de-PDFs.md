Necesidades para reportes con Jasper en SWBForms
1.- Agregar dependencias Maven de Jasper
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
<!--
2.- Agregar una carpeta con nombre jrxml (sugerido) a la altura de admin, para guardar el código del reporte de Jasper con extensión .jrxml.

3.- Modificar el archivo admin/jsp/prog_bar.jsp para agregar un link de acceso al menú de desarrollador. En azul se muestra el código a agregar en el archivo.
…
<li><a href="editor?id=work&iframe=true" data-history="#editor_work" data-target=".content-wrapper" data-load="ajax"><i class="fa fa-gear"></i>Work</a></li>
<li><a href="editor?id=jrxml&iframe=true" data-history="#editor_work" data-target=".content-wrapper" data-load="ajax"><i class="fa fa-gear"></i>Jrxml</a></li>
<ul>
…
4.- Agregar al archivo admin/jsp/editor.jsp la ruta de la carpeta jrxml
…
else if (id.equals("utils")) {
        dir = config.getServletContext().getRealPath("/") + "/utils/";
    } else if (id.equals("jrxml")) {
        dir = config.getServletContext().getRealPath("/") + "/jrxml/";
    }
…

5.- Para mejorar la estructura del proyecto se crea la carpeta admin/jsp/reportes que almacenará cada jsp del reporte, en el caso de que requiera características muy específicas.


6.- Para que SWBForms acepte las llamadas y se pueda tomar la implementación de la seguridad que Forms provee, se agrega al archivo global_base.js la línea, en el apartado de eng.routes:

…
        {routePath: "admin/*", jspMapTo: "/admin/jsp/", isRestricted: "true"},
        {routePath: "admin/reportes/*", jspMapTo: "/admin/jsp/reportes/", isRestricted: "true"},
…

-->