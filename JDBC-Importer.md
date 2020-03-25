JDBC Importer nos permite conectarnos a una base de datos relacional por medio de JDBC para importar:

* La definición esquemática de las tablas seleccionadas
* Los datos de cada tabla

![Figura 1. JDBC-Importer.](img/utils3.png)
_**Figura 1**. JDBC Importer._

De esta manera, SWBForms mapea cada una de las tablas con un nuevo DataSource específico creado al instante listo para almacenar los datos, en caso de haber marcado la casilla Datos.

En el caso de que alguna tabla seleccionada, vease la Figura 2, esté relacionada con una o varias tablas, por medio de referencias foráneas, que tal vez no estén seleccionadas también, SWBForms automáticamente las identifica e importa para conservar la integridad referencial.

![Figura 2. Esquema de la base de datos relacional.](img/utils5.png)
_**Figura 2**. Esquema de la base de datos relacional._

Adicionalmente, SWBForms respeta los primary keys definidos originalmente, conservando sus nombres y valores y sus restricciones o constraints. Cabe señalar que, SWBForms maneja internamente un identificador que funciona como primary key, denominado _id.

Es decir, SWBForms traspasa las referencias primarias en los primary keys de la base de datos relacional, a los primary keys en los nuevos DataSources, conservando las referencias relacionales con las otras tablas, de manera análoga.