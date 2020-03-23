## Primeros pasos

* Contar con un ambiente de desarrollo para montar los proyectos, se recomienda el uso de NetBeans.
* Descargar los proyectos de [https://github.com/SWBForms2](https://github.com/SWBForms2)
    *  SWBFormsWeb
    *  SWBFormsStatic
    *  SWBFormsCore
    *  SWBDataManager
* Montarlos en nuestro IDE de desarrollo cada uno, ya que el proyecto principal SWBFormsWeb tiene dependencias hacia los otros tres proyectos.
* Construir los proyectos SWBFormsStatic, SWBFormsCore, SWBDataManager con dependencias para que Maven descargue las librerías que lo componen; al final construir con dependencias el proyecto SWBFormsWeb.
* El la carpeta Target generada al construir el proyecto SWBFormsWeb, se encontrará un archivo .war, ese se debe desplegar en el Tomcat.
* A través del navegador se podrá visualizar el SWBForms
