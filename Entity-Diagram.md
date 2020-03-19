El propósito de un Entity Diagram (Diagrama de Entidad) es describir las clases que conforman el modelo de un determinado sistema. Dado el carácter de refinamiento iterativo que caracteriza un desarrollo orientado a objetos, el Entity Diagram va a ser creado y refinado durante las fases de análisis y diseño, y es reflejado en la implementación del sistema.

Un Entity Diagram, también conocido como Modelo Entidad Relación o Diagrama Entidad Relación, es un tipo de diagrama de flujo que ilustra cómo los DataSources, tales como personas o conceptos, se relacionan entre sí dentro de un sistema implementado en SWBForms.

![Diagrama de Entidad.](img/ed4.png)

Los Entity Diagram nos pueden ayudar a diseñar o depurar los sistemas de información implementados en SWBForms. Los Entity Diagram se generan de manera automática, empleando símbolos UML, tales como rectángulos y líneas de conexión para representar la interconexión de entidades, relaciones y sus propiedades. Reflejando la estructura gramatical y emplean entidades como sustantivos y relaciones como verbos.

![Diagrama de Entidad de la Aplicación Solicitud de Autos.](img/ed1.png)

Cada una de las clases del Entity Diagram es mapeada a un DataSource y cada atributo de clase se mapea a una propiedad en el DataSource.

Se puede decir que existen tres perspectivas diferentes desde las cuales se pueden utilizar los Entity Diagram:

• Conceptual: El diagrama de clase representa los conceptos en el dominio del
problema que se está estudiando. Este modelo debe crearse con la mayor
independencia posible de la implementación final del sistema.

• Especificación: El diagrama de clase refleja las interfaces de las clases, pero no su
implementación. Aquí las clases aparecen más cercanas a los tipos de datos, ya que
un tipo representa una interfaz que puede tener muchas implementaciones
diferentes.

• Implementación: Esta vista representa las clases tal cual aparecen en el entorno de
implementación.

Los Entity Diagram de SWBForms pueden utilizarse en cualquiera de las tres perspectivas
presentadas, como se muestra en la Figura 2.

![Diagrama de Entidad de la Aplicación Solicitud de Autos.](img/ed2.png)

Las asociaciones representan las relaciones más generales entre clases, es decir, las relaciones con menor contenido semántico. Para UML una asociación va a describir un conjunto de vínculos entre las instancias de las clases.

La forma en que SWBForms representa las asociaciones binarias es mediante una línea que
conecta las dos clases (DataSources). Las asociaciones bidireccionales, tienen una punta de flecha en cada extremo de la asociación. 

SWBForms modela asociaciones unidireccionales entre clases (DataSources), indicando de forma explícita el sentido de la asociación mediante una punta de flecha al final de la línea de asociación. Esto es lo que se denomina en UML navegabilidad, y en nuestro ejemplo de la Figura 3, significa que un préstamo de auto tiene la responsabilidad de decir a que Usuario está asociado, pero un Usuario no tiene la responsabilidad de decir que préstamos ha realizado.

![Asociación unidireccional entre PrestamosAuto y User.](img/ed3.png)