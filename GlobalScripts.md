GlobalScript te permite definir funciones en un ámbito global, consecuentemente, pueden ser invocadas directamente en DataExtractors, DataProcessors y DataServices.

![Figura 1. GlobalScript.](img/gscript1.png)
_**Figura 1**. GlobalScript._

Todos los GlobalScripts tienen una propiedad llamada **ScriptEngine**, la cual representa el contexto de ejecución, típicamente este es datasources.js. Los DataExtractors también tienen el contexto ScriptEngine, en cambio, DataProcessor y DataService, no. 

![Figura 2. GlobalScript.](img/gscript3.png)
_**Figura 2**. Definición de un GlobalScript._

GlobalScript permite definir objetos JSON y funciones JavaScript.

![Figura 3. GlobalScript](img/gscript2.png)
_**Figura 3**. Ejemplo completo de la definición del GlobalScript bitcoinHandler._