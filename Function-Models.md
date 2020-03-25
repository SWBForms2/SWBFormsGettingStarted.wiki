Las cuatro partes principales de un modelo funcional son:

* **Proceso**: los procesos implican los métodos de los objetos que deben implementarse.

* **Actores**: los actores son los objetos en el modelo de objetos.

* **Almacenes de datos**: son objetos en el modelo de objeto o atributos de objetos. 

* **Flujos de datos**: los flujos de datos hacia o desde los actores representan operaciones en o por objetos. Los flujos de datos hacia o desde los almacenes de datos representan consultas o actualizaciones.

En Functional Model Diagram se describen los modelos funcionales de los procesos de negocio y la interacción del sistema de información con su entorno. En el desarrollo de sistemas orientados a objetos, se utilizan dos tipos de modelos para describir la funcionalidad de un sistema de información: casos de uso y diagramas de actividad. SWBForms emplea casos de uso para identificar los procesos de negocio de un sistema de información. Figura 1.

![Figura 1. Identificación de procesos de negocio con casos de uso.](img/fd1.png)
_**Figura 1**. Identificación de procesos de negocio con casos de uso._

Los Casos de Uso se utilizan para describir las funciones básicas del sistema de información. Los diagramas de actividad admiten el modelado lógico de procesos y flujos de datos de negocio. Ambos se pueden usar para describir el sistema actual tal como está y el sistema futuro que se está desarrollando. Este menú describe los procesos de negocio y el modelado funcional como un medio para documentar y comprender los requisitos y para comprender el comportamiento funcional o externo del sistema.

Los Diagramas de Actividades y los Casos de Uso son modelos lógicos, describen las actividades del Dominio del Negocio sin sugerir cómo se llevan a cabo. Los modelos lógicos a veces se denominan modelos de dominio del problema. La lectura de un diagrama de caso de uso o actividad, en principio, no debe indicar si una actividad es computarizada o manual, si se recopila información en papel o en la Web, o si la información se coloca en un archivador o en base de datos. Estos detalles físicos se definen durante el diseño, cuando los modelos lógicos se refinan en modelos físicos. Estos modelos proporcionan información necesaria para construir el sistema y eventualmente variarán en la medida que se realicen cambios en la implementación. Al centrarse primero en las actividades lógicas, los analistas pueden centrarse en cómo debe funcionar el negocio sin distraerse con los detalles de implementación.

SWBForms describe, de manera automática, los procesos de negocio utilizando diagramas de caso de uso. Figura 2.

![Figura 2. SWBForms genera de manera automática el Functional Model Diagram para manejar los departamentos.](img/fd2.png)
_**Figura 2**. SWBForms genera de manera automática el Functional Model Diagram para manejar los departamentos._

Los procesos de negocio de Administración son:

* **Gestión de Usuarios** (Ver, agregar, modificar, eliminar, asignar permisos)
* **Bitácora de cambios**

Los procesos de negocio de Catálogos son todos los que aparecen en el menú Catálogos del Menú principal

Por último, los procesos de negocio orientados a máquinas de estado que se implementan a través de Process Manager en la Ficha Programador de SWBForms.