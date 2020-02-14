El equipo de cómputo que correrá la plataforma SWBForms debe cubrir con los siguientes
requerimientos:
 JDK 8
 Servicio MongoDB corriendo en el puerto 27017.
 Apache Tomcat 8 o superior
 Navegador web (referentemente Chrome)
También es importante conocer el puerto configurado Tomcat, regularmente es el 8080.
Para instalar SWBForms en un ambiente local Windows siga los siguientes pasos:
1. Descargar el archivo de despliegue de SWBForms, SWBForms-1.0-SNAPSHOT.war,
disponible en https://github.com/SWBForms2
2. Expandir SWBForms-SNAPSHOT.war en el sistema de archivos local
3. Crear un archivo de texto y nombrarlo ROOT.xml
4. ROOT.xml debe contener únicamente la siguiente información:
<Context path="" docBase="C:\MiUbicacion\SWBForms-1.0-SNAPSHOT"/>
5. Este archivo ROOT.xml debe copiarse en el siguiente directorio del servidor de aplicaciones
Tomcat: ApacheTomcat_8/conf/Catalina/localhost/
6. Iniciar Tomcat
7. Crear una cuenta para acceder al ambiente de programación. Escribir
http://localhost:8080/utils/createAdminUser.jsp en la barra de direcciones del navegador
web y pulsar la tecla Enter.
8. Agregar la nueva cuenta en la Base de datos. Escribir
http://localhost:8080/utils/importAdmin.jsp en la barra de direcciones del navegador web
y pulsar la tecla Enter.
9. Acceder a la dirección: http://localhost:8080/admin. Debe mostrarse una pantalla parecida
a la mostrada en la Figura 1.
Para iniciar sesión podemos hacer uso de la cuenta que creamos en los pasos 7 y 8
Usuario: admin@infotec.mx
Contraseña: swbforms
