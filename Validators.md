Típicamente, antes de enviar un formulario, SWBForms valida de manera automática los valores del formulario de acuerdo a ciertas restricciones que obedecen a reglas de negocio. Estas restricciones se pueden especificar para cada elemento del formulario. Estas restricciones se conocen como Validators en SWBForms. La validación de estas restricciones, del lado del cliente, puede detectar muchos errores de entrada comunes antes de enviar los datos al servidor, mejorando la capacidad de respuesta de la aplicación y simplificando la programación del lado del servidor. 

Existen dos maneras de realizar la validación de restricciones en un formulario, el primero es cuando un campo validado pierde el foco por acción del usuario y el segundo cuando el usuario intenta enviar los datos del formulario. En cada uno de los casos, SWBForms valida automáticamente los valores del formulario y:

*  Envía el formulario
*  Aparecen mensajes de error en cualquier elemento cuyos valores causaron errores de validación.

La etiqueta eng.validator permite definir restricciones en los valores y el formato de los valores que un usuario puede introducir en un campo. Por ejemplo, en la Figura 1, se muestra un script del uso de la etiqueta eng.validators que se aplica para restringir lo valores posibles de un campo de correo electrónico y define un mensaje de error si el usuario no cumple con las reglas de formación de una dirección de correo electrónico. Para indicar los valores y el formato de un campo se hace uso de expresiones regulares.

![Figura 1. Ejemplo de uso de la etiqueta eng.validators.](img/validator1.png)
_**Figura 1.** Ejemplo de uso de la etiqueta eng.validators._

Una vez definido un Validator (Validador), este puede ser utilizado en la definición de cualquier campo que tenga la misma restricción, como se muestra en la Figura 2, en donde se utiliza este mismo validador creado, con la instrucción de la figura 73, al campo email de la clase Clientes.

![Figura 2. Utilización del Validator en la definición de una clase en SWBForms.](img/validator2.png)
_**Figura 2.** Utilización del Validator en la definición de una clase en SWBForms._

La validación más común de un campo de entrada del formulario es garantizar que un campo requerido no esté vacío cuando se envía el formulario. En tal caso, no hace falta usar un Validator, puede especificarse que es requerido utilizando la propiedad required.

required: true|false		Indica si el campo debe contener un valor no vacío o no.

SWBForms a través de la plataforma permite agregar validaciones de una forma sencilla, esta es por medio del Menu del Programador. En la siguiente imagen se muestra en dónde se pueden agregar las validaciones dentro del menú Data Manager / Validators.

![Figura 3. Lista de validaciones existentes y definición de nuevas validaciones.](img/validator3.png)
_**Figura 3.** Lista de validaciones existentes y definición de nuevas validaciones._

Existen una lista de validaciones predefinidas con el fin de hacer más fácil su uso como un tipo de dato en específico, como un número o una cadena, que cumpla también con una expresión regular o que se encuentre un valor en dentro de cierto rango.

![Figura 4. Lista de validaciones predefinidas.](img/validator4.png)
_**Figura 4.** Lista de validaciones predefinidas._

También SWBForms permite agregar validaciones de tipo "custom" o "serverCustom" en donde uno puede agregar validaciones específicas y no sólo un dato, sino también que cumpla con alguna regla de negocio según sea el caso.

**Server Validators**

Las validaciones de este tipo se validan del lado del servidor cuando el formulario es enviado. Estas validaciones se ejecutan antes de hacer la persistencia. Al agregarlas se selecciona la opción de tipo "serverCustom", esto quiere decir que se evaluarán del lado del servidor.

![Figura 5. Tipo de validación ServerCustom.](img/validator5.png)
_**Figura 5.** Tipo de validación ServerCustom._

Después de poner el tipo de validación se define el mensaje de error a desplegar en caso de que el dato recibido no cumpla con la validación. También se puede agregar una descripción de la validación agregada. En el detalle se agrega la función que es en donde se evalúa la validación.