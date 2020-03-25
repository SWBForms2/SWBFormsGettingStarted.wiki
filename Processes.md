Un proceso es una actividad o una función que se realiza por algún motivo de negocio específico. **SWBForms** permite, de una manera ágil y ordenada, sistematizar procesos. Cada proceso debe nombrarse comenzando con un verbo y terminando con un sustantivo, por ejemplo "Solicitar Automóvil". Los nombres deben ser cortos, pero contener suficiente información para que el usuario final pueda comprender fácilmente lo que hacen. En general, cada proceso realiza solo una actividad, por lo que la mayoría de los analistas de sistemas evitan usar la palabra "y" en los nombres de los procesos porque sugiere que el proceso realiza varias actividades. Además, cada proceso debe tener al menos un flujo de datos de entrada y al menos un flujo de datos de salida.
 
Todo un sistema de información puede visualizarse como un proceso de alto nivel. Un proceso puede dividirse aún más, en componentes más pequeños. El proceso de nivel más bajo puede ser una función simple.

**SWBForms** permite implementar los procesos de negocio por medio de **Process Manager**, definiendo las funciones con la ayuda de flujos de datos de entrada y salida. Los procesos de **SWBForms** son máquinas de estado que transforman el valor de los datos de los procesos de negocio en una intefaz agradable y fácilmente usable. La Figura 1, muestra la pantalla principal de operación del proceso de negocio Solicitudes de Auto.

![Figura 1. Process Manager.](img/process0.png)
_**Figura 1**. Intefaz de operación del proceso de negocio Solicitudes de Auto._

En la Figura 2, se puede apreciar la interfaz de **Process Manager**. Aquí, se muestra el listado de procesos de negocio del sistema, en su faceta de implementación. Cada proceso tiene un identificador único, un nombre, una descripción, al menos un flujo de datos de entrada y al menos un flujo de datos de salida.

![Figura 2. Process Manager.](img/process1.png)
_**Figura 2**. Process Manager._

Un flujo de datos es una única pieza de dato, por ejemplo fecha de inicio, o un conjunto de varias piezas de dato, por ejemplo un nueva solicitud de auto. Cada flujo de datos debe nombrarse con un sustantivo. La descripción de un flujo de datos enumera exactamente qué elementos de datos contiene el flujo. Por ejemplo, el flujo de datos de Solicitud de Automóvil, puede enumerar el automóvil, la fecha de inicio, fecha de entrega y destino como sus elementos de datos. Los flujos de datos son el pegamento que mantiene unidos los procesos. Un extremo de cada flujo de datos siempre vendrá o irá a un proceso, con la flecha que muestra la dirección dentro o fuera del proceso. Los flujos de datos definen qué entradas ingresan en cada proceso y qué salidas produce cada proceso.

Cada proceso debe crear al menos un flujo de datos de salida, porque si no hay salida, el proceso no hace nada.

![Figura 3. Process Manager.](img/process2.png)
_**Figura 3**. Gestión de procesos con Process Manager. Aquí se aprecia tanto la vista de usuario final como la del programador._

En **SWBForms**, los flujos de datos de entrada se definen a través de formularios asociados a DataSources y los flujos de salida, son estados finales. La Figura 4, muestra que el proceso **Solicitud de Auto**, tiene asociado el **DataSource PrestamosAuto**.

![Figura 4. Proceso Solicitud de auto.](img/process3.png)
_**Figura 4**. Proceso Solicitud de Auto._

Process Manager, solicita un DataSource para generar el flujo de datos de entrada en base a él, de lo contrario es imposible producir una salida sin entrada.

Una vez creado el proceso, SWBForms muestra tres pestañas adicionales a la pestaña Información, Estados, Transiciones y Diagrama, como se puede apreciar en la Figura 4.

## Definición de Estados y Transiciones

Todos los procesos tienen un estado en un instante dado; el estado es el resultado de acciones previas realizadas por el proceso mismo. Un estado es una condición durante la vida de un proceso en la cual satisface alguna condición, realiza alguna acción, o espera un evento. El estado de un proceso puede ser caracterizado por el valor de una o más de las propiedades del DataSource subyacente. Mirando el estado de un proceso podemos conocer cuál es su situación. Es decir, estar en un estado depende de la existencia de un enlace a otro estado.

### Definición de Estados

La pestaña Estados nos permite definir los estados de la máquina de estados que compone el proceso de negocio. En un momento dado, puede resultar un poco confuso para los demás miembros del equipo de desarrollo, es por esta razón que sugerimos no omitir la descripción detallada de cada estado.

Los estados definidos en este apartado, no son ajenos al DataSource subyacente al proceso de negocio, tan es así, que se debe especificiar en la columna DataSource y la propiedad que lo almacenará. La Figura 5, muestra que el DataSource es PrestamoAuto y su propiedad Estatus almacenará el estado actual de cada instancia del proceso.

![Figura 5. El DataSource subyacente del proceso, también se establece en la pestaña de Estados.](img/process7.png)
_**Figura 5**. El DataSource subyacente del proceso, también se establece en la pestaña de Estados._

Un estado simple es aquél sin subestructura. No tener subestructura significa que el estado se puede representar internamente con un valor numérico entero o literal, esto se establece en la propiedad Valor del mismo estado, la Figura 6 muestra la columna Valor.

![Figura 6. Transiciones de un proceso de negocio.](img/process4.png)
_**Figura 6**. En la columna Valor se han establecido los valores de cada estado como valores literales: SOLICITADO, APROBADO, VALIDADO, RECOGIDO, ENTREGADO, CANCELADO Y RECHAZADO, respectivamente._

### La pestaña Transiciones

Cada estado define una acción o actividad, es por esta razón que se conocen como estados de acción o estados de actividad. Cuando se completa la acción o la actividad de un estado, el flujo de control pasa inmediatamente al siguiente estado. Este flujo se especifica con transiciones que muestran el camino de un estado al siguiente. En SWBForms, las transiciones se definen como una línea dirigida, como se muestra en la Figura 7.

![Figura 7. Transiciones de un proceso de negocio.](img/process5.png)
_**Figura 7**. Transiciones de un proceso de negocio._

Una transición tiene un estado origen, un evento de transición, un guardián, un efecto y
un estado destino. Antes de salir del estado origen, ocurre la actividad de salida. Cuando
ocurre el disparo de la transición, se puede realizar una prueba con una condición guardián
para determinar si se toma la transición. Una transición tomada da como resultado
un efecto. Por último, se ejecuta la actividad de entrada del objetivo.

![Figura 8. Transición terminal.](img/process8.png)
_**Figura 8**. Transición terminal._

Si finalizan las actividades en un estado, entonces el resultado se conoce como transición de terminación. Este es el caso para la transición Entregar Auto, su estado destino es Entregado y no existe ninguna transición que lo tenga como estado origen. La Figura 8, ilustra este hecho. Algo análogo ocurre con las transiciones iniciales, no poseen estado origen.

![Figura 9. Transición terminal.](img/process10.png)
_**Figura 9.** Una transición tiene un estado origen, un evento de transición, un guardián, un efecto y
un estado destino._

Como se ilustra en la Figura 9, para agregar una nueva transición, hacemos clic en el botón + . Algo parecido es necesario realizar para agregar una nueva acción a una transición existente. Es importante diferenciar cuando queremos crear una acción de una transición, la Figura 10 lo ilustra.

![Figura 10. Agregar una nueva acción.](img/process9.png)
_**Figura 10**. Agregar una nueva acción._

### Diagrama de estados

La pestaña Diagrama muestra el diagrama de estados del proceso de negocio. Los Statechart también conocidos como Diagramas de Estado o Diagramas de Transición de Estado, muestran el comportamiento dinámico del proceso de negocio. El uso más efectivo de los Diagramas de Estado es definir los estados de un proceso. Las transiciones de estado de una alarma pueden ser críticas para comprender el comportamiento general del proceso de negocio.

![Figura 11. Diagrama de Estados del Proceso de negocio Solicitud de Auto.](img/process6.png)
_**Figura 11**. Diagrama de Estados del Proceso de negocio Solicitud de Auto._

Las líneas dirigidas que representan las transiciones se rotulan con el nombre de la transición, evento opcional de disparo y el efecto.

### Restricciones y Condiciones

Al diseñar o mapear procesos con símbolos, por ejemplo BPMN, existen algunos que tienen un significado importante que abordaremos en esta sección, los símbolos de toma de decisiones, almacenamiento en base de datos, etc.

Como ya mencionamos, las transiciones desde un estado al siguiente se denotan por líneas con flechas. Una transición puede tener un disparador, un guardián y un efecto.

![Figura 12. Implementación de validadores de evento en las transiciones de estado.](img/process11.png)
_**Figura 12**. Implementación de validadores de evento en las transiciones de estado._

Típicamente, en SWBForms los disparadores son un eventos, un cambio en alguna condición, o el paso del tiempo; en SWBForms implementamos los disparadores por medio del DataProcessor del estado actual.

![Figura 13. Formulario de la transiciones de estado.](img/process12.png)
_**Figura 13**. Formulario de la transiciones de estado._

Los guardianes son condiciones que deben ser verdaderas para que el disparador cause la transición; en SWBForms podemos implementarlos por medio de JavaScript que se agrega al formulario de la transición. Otra posibilidad, es utilizar el DataProcessor del estado actual y realizar algún tipo de lógica contra el estado siguiente.

![Figura 14. Implementación de guardas de las transiciones de estado.](img/process13.png)
_**Figura 14**. Implementación de guardas de las transiciones de estado._

Los efectos son acciones que se invocarán directamente como resultado de la transición, sobre la instancia misma del DataSource, estos se implementan por medio del DataService del estado actual.

![Figura 15. Implementación de efecto de las transiciones de estado.](img/process14.png)
_**Figura 15**. Implementación de efecto de las transiciones de estado._

La implementación específica de cada uno de estos artefactos, se encuentran en este mismo Wiki, pueden ser consultadas para elaborarlos, en las siguientes ligas: [DataProcessors](/SWBForms2/SWBFormsGettingStarted/wiki/DataProcessors), [DataServices](/SWBForms2/SWBFormsGettingStarted/wiki/DataServices).
