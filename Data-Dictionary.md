Un diccionario de datos es un conjunto de definiciones  que contiene las características lógicas y puntuales de los datos que se van a utilizar en el sistema que se programa, incluyendo nombre, descripción, alias, esquema al que pertenece, contenido y organización.

En el diccionario de datos se encuentra la lista de todos los elementos que forman parte del flujo de datos de todo el sistema implementado en SWBForms. Los elementos más importantes son flujos de datos, Store (almacén de datos) y procesos. El diccionario de datos guarda los detalles y descripción de todos estos elementos.

Store o Data Store, es el almacén de datos que compone el punto de partida para el modelo de datos y es el enlace principal entre el modelo de procesos de negocio y el modelo de datos.

Si los analistas desean conocer cuántos caracteres abarca un determinado dato o qué propiedad emplea para mostrarse en la aplicación, o dónde se utiliza, encontrarán las respuestas en el diccionario de datos generado de manera automática y de forma apropiada por SWBForms. La Figura 1, muestra el Data Dictionary de nuestra aplicación.

![Figura 1. Data Dictionary de la Aplicación Solicitud de Autos.](img/dd1.png)
_**Figura 1**. Data Dictionary de la Aplicación Solicitud de Autos._

El diccionario de datos, auxilia a los analistas que participan en la determinación de los requerimientos de sistemas para verificar su trazo.

El diccionario tiene dos tipos de descripciones para el flujo de datos del sistema, son los datos elementales y estructura de datos.

Dato elemental: son los bloques básicos para todos los demás datos del sistema. Por si mismos no le dan un significado suficiente al usuario, es decir, no tienen una descomposición significativa. Son las propiedades de los DataSources. Dos ejemplos serían Nombre y Seguro social.

Cuando se han identificado los datos elementales, en la definición de las propiedades de un DataSource, se debe agregar una descripción acerca del significado de cada una de estas propiedades.

Para ello, recordemos que contamos con la sección DataProperties, que nos despliega el listado de todas las propiedades de los DataSources del sistema. Vease la Figura 2.

![Figura 2. SWBForms genera de manera automática el Data Dictionary de la Aplicación Solicitud de Autos.](img/dd2.png)
_**Figura 2**. SWBForms genera de manera automática el Data Dictionary de la Aplicación Solicitud de Autos._

Cada entrada en el diccionario consiste de un conjunto de detalles que describen los datos utilizados o producidos por el sistema.