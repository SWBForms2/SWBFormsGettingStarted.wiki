Los FormProcessors facilitan la validación de un formularios, permitiendo implementar funciones complejas que satisfagan las restricciones definidas en las reglas de negocio de la aplicación web. Tienen una lógica de funcionamiento muy parecida a los DataProcessor, en el sentido de que cuentan con la misma arquitectura que los DataProcessor pero se ejecutan antes de que sean enviados al servidor por un submit.

![Figura 1. FormProcessor del DataSource Departamento](img/formp1.png)

Los FormProcessors intervienen en dos tiempos muy específicos para realizar la validación:

* **Init**. Al inicio, cuando se carga el formulario en el cliente.
* **Change**. Cada vez que se modifica un campo del formulario.

![Figura 2. FormProcessor del DataSource Departamento](img/formp1.png)