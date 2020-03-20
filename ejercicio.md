Como actividad de evaluación sobre el curso de Programación en SWBForms, se le pide al estudiante realizar una aplicación web sobre una tienda de conveniencia.

Implementar en SWBForms un sistema de información para gestionar los recursos de una tienda de conveniencia, como una aplicación web.

La tienda oferta una mezcla de productos de abarrotes, botanas, conservas, perecederos, confitería, bebidas, limpieza del hogar, farmacia, perfumería e higiene personal, en donde sus clientes son personas fisicas residentes en el entorno próximo y con menor frecuencia, personas que visitan la zona. En cuanto a las bebidas, ofrece un surtido de agua embotellada, refrescos, bebidas energéticas, tés, incluso vinos, licores y cervezas.

La tienda cuenta con una estructura organizativa de un lider de tienda y dos encargados de turno. El líder trabajar bajo el esquema de empleado, es decir, no es dueño o socio. Los encargados de turno son los responsables de coordinar y mantener control del  equipo  de  tienda  durante  su  turno,  verifican  que  se  cumplan  los  procesos tal como están establecidos, son responsables de cuidar la merma y supervisar los stocks en retail. El lider, por su parte, es responsable del control de inventarios, contabilidad.

El proceso de prestación del servicio será, en su conjunto, muy sencillo, ya que no se llevará a cabo la transformación de ningún producto en el establecimiento. La parte  más  compleja  será,  por  tanto,  la  gestión  del  stock e inventarios.

El sistema deberá controlar dos puntos de venta y gestionar los inventarios.

Notas de implementación

Se deberá contar con DataSource llamado Producto. Cada vez que se crea un nuevo producto a partir del DataSource Producto estamos creando una instancia de ese DataSource. Un producto tiene nombre de producto, clave de producto, número de lote, costo, precio público, peso, tamaño, color, etc. Todos estos datos son las propiedades del producto y constituyen el estado de ese producto en particular.

Además, se deberá definir un elemento de menú Producto, dentro de la jerarquía Catálogos.

En la Figura 1, se muestra la pantalla principal del cómo se deberá ver, como mínimo, el sistema.

![Pantalla principal del sistema de venta de productos de una tienda de conveniencia.](img/ejercicio1.png)

Para el desarrollo de formularios mediante SWBForms se debe primero entender que en esta plataforma de desarrollo hay una estrecha relación entre el diseño de un formulario y los datos que procesa por dicho formulario, los DataSources.

![Formulario para alta de un producto dentro del sistema de ventas de productos por internet de una tienda de conveniencia.](img/ejercicio2.png)

