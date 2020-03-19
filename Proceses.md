Un proceso es una actividad o una función que se realiza por algún motivo de negocio específico. SWBForms permite computarizados los procesos. Cada proceso debe nombrarse comenzando con un verbo y terminando con un sustantivo (por ejemplo, "Prestar automóvil"). Los nombres deben ser cortos, pero contener suficiente información para que el usuario pueda comprender fácilmente lo que hacen. En general, cada proceso realiza solo una actividad, por lo que la mayoría de los analistas de sistemas evitan usar la palabra "y" en los nombres de los procesos porque sugiere que el proceso realiza varias actividades. Además, cada proceso debe tener al menos un flujo de datos de entrada y al menos un flujo de datos de salida.
 
Todo un sistema de información puede visualizarse como un proceso de alto nivel. Un proceso puede dividirse aún más, en componentes más pequeños. El proceso de nivel más bajo puede ser una función simple.

SWBForms permite implementar los procesos de negocio por medio de Process Manager, definiendo las funciones con la ayuda de flujos de datos de entrada y salida. Los procesos de SWBForms son máquinas de estado que transforman el valor de los datos.

![Figura 1. Procesos.](img/process1.png)

En la Figura 1, se puede apreciar la interfaz de Process Manager. Aquí, se muestra el listado de procesos de negocio del sistema. Cada proceso tiene un identificador único, un nombre, una descripción, al menos un flujo de datos de entrada y al menos un flujo de datos de salida.

Un flujo de datos es una única pieza de dato, por ejemplo fecha de inicio, o un conjunto de varias piezas de dato, por ejemplo un nueva solicitud de auto. Cada flujo de datos debe nombrarse con un sustantivo. La descripción de un flujo de datos enumera exactamente qué elementos de datos contiene el flujo. Por ejemplo, el flujo de datos de Solicitud de Automóvil, puede enumerar el automóvil, la fecha de inicio, fecha de entrega y destino como sus elementos de datos. Los flujos de datos son el pegamento que mantiene unidos los procesos. Un extremo de cada flujo de datos siempre vendrá o irá a un proceso, con la flecha que muestra la dirección dentro o fuera del proceso. Los flujos de datos definen qué entradas ingresan en cada proceso y qué salidas produce cada proceso.

Cada proceso debe crear al menos un flujo de datos de salida, porque si no hay salida, el proceso no hace nada.

![Figura 2. Process Manager.](img/process2.png)

En SWBForms, los flujos de datos de entrada se definen a través de formularios asociados a DataSources y los flujos de salida, son estados finales. La Figura 3, muestra que el proceso Solicitud de auto, tiene asociado el DataSource PrestamosAuto.

![Figura 3. Proceso Solicitud de auto.](img/process3.png)

Process Manager, solicita un DataSource como flujo de datos de entrada, de lo contrario es imposible producir una salida sin entrada.

Una vez creado el proceso, SWBForms muestra tres pestañas adicionales a la pestaña Información, Estados, Transiciones y Diagrama, como se puede apreciar en la Figura 3.

Definición de Estados

La pestaña Estados



Definición de Transiciones

La pestaña Transiciones