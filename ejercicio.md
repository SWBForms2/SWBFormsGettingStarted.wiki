Como actividad de evaluación sobre el curso de Programación en SWBForms, se le pide al estudiante realizar una aplicación web sobre una tienda de conveniencia.

Implementar en SWBForms un sistema de información para gestionar los recursos de una tienda de conveniencia, como una aplicación web.

La tienda oferta una variedad de productos de abarrotes, botanas, conservas, perecederos, confitería, bebidas, limpieza del hogar, farmacia, perfumería e higiene personal, en donde sus clientes son personas fisicas residentes en el entorno próximo y con menor frecuencia, personas que visitan la zona. En cuanto a las bebidas, ofrece un surtido de agua embotellada, refrescos, bebidas energéticas, tés, incluso vinos, licores y cervezas. La tienda cuenta con una bodega para el almacenamiento de todos estos productos.

La tienda cuenta con una estructura organizativa de un lider de tienda y dos encargados de turno. El líder trabajar bajo el esquema de empleado, es decir, no es dueño o socio. Los encargados de turno son los responsables de coordinar y mantener control del  equipo  de  tienda  durante  su  turno,  verifican  que  se  cumplan  los  procesos tal como están establecidos, son responsables de cuidar la merma y supervisar los stocks en retail. El lider, por su parte, es responsable del control de inventarios, contabilidad.

Los proveedores hacen la entrega de mercancía y un encargado de turno es responsable de verificar la mercancia contra la factura que el proveedor entregue.

El lider de tienda  es responsable de la  marcación  de  la  mercancía  de  acuerdo  a  la  política  interna  de  la tienda en cuanto a la codificación e identificación de sus productos. Podrá rechazar mercancia y será devuelta al proveedor y descontada de la factura recibida.

El proceso de prestación del servicio será, en su conjunto, muy sencillo, ya que no se llevará a cabo la transformación de ningún producto en el establecimiento. La parte  más  compleja  será,  por  tanto,  la  gestión  del  stock e inventarios.

El sistema deberá controlar dos terminales de punto de venta (POS, Point of sale terminal) que se vinculará con los inventarios. Una terminal Punto de venta, hace referencia a los dispositivo y tecnologías que ayudan en las tareas de gestión de un establecimiento comercial de venta al público, el cual, se compone de una pantalla que muestra los detalles de las referencias y precios de los artículos vendidos; una impresora que permite la creación del recibo ticket o factura de venta; un  datafono electrónico que permitirá recibir los pagos con tarjetas de crédito y debito, lo que le brindará a los clientes diferentes formas de pago. Adicionalmente, las terminales punto de venta, como ya se mencionó al inicio del párrafo, actualizan los cambios en el nivel de existencias de mercancías (Stock In Retail) en la base de datos.

El sistema contará con un lector de código de barras el cual nos elimina cualquier tipo de error humano de digitación y como si fuera poco este dispositivo será el que se encargará del descargue o levantamiento de la mercancía en el inventario general y lo suma a la lista de faltantes que será la información que salga lista para realizar próximo pedidos.

En resumen, las terminales punto de venta estarán integradas al sistema, mientras que los demás dispositivos.





















El lider deberá cargar los layouts de la mercancía recibda, estos layout deberán contener toda la información sobre la mercancía surtida, precio venta, cantidadnuevos inventarios surtidos.

El sistema contará con un reporte de Estado de Resultados, como se muestra en la siguiente figura.

![Reporte Estado de resultados.](img/ejercicio3.png)

El sistema contará con los reportes contables que se ilustran en la siguiente figura.

![Reporte contables.](img/ejercicio4.png)

Notas de implementación

Se deberá contar con DataSource llamado Producto. Cada vez que se crea un nuevo producto a partir del DataSource Producto estamos creando una instancia de ese DataSource. Un producto tiene nombre de producto, clave de producto, número de lote, costo, precio público, peso, tamaño, color, etc. Todos estos datos son las propiedades del producto y constituyen el estado de ese producto en particular.

Además, se deberá definir un elemento de menú Producto, dentro de la jerarquía Catálogos.

En la Figura 1, se muestra la pantalla principal del cómo se deberá ver, como mínimo, el sistema.

![Pantalla principal del sistema de venta de productos de una tienda de conveniencia.](img/ejercicio1.png)

Para el desarrollo de formularios mediante SWBForms se debe primero entender que en esta plataforma de desarrollo hay una estrecha relación entre el diseño de un formulario y los datos que procesa por dicho formulario, los DataSources.

![Formulario para alta de un producto dentro del sistema de ventas de productos por internet de una tienda de conveniencia.](img/ejercicio2.png)

Las implementaciones de integración de los dispositivos impresora de tickets y el datafono que forman parte de cada una de las terminales punto de venta, quedan fuera del alcance de este ejercicio. En tanto, se puede simular su funcionamiento con mensajes a consola. Lo mismo con la caja registradora (cajón del dinero), es posible simular su funcionamiento.

Para el caso del dispositivo lector de código de barras, no hay necesidad de ninguna simulación, ya que la finalidad de este dispositivo es simplemente optimizar la captura.

