## Elementos de SWBForms 

Vamos a ver los elementos básicos de SWBForms. Al iniciar sesión en SWBForms aparece una pantalla inicial como esta:

![Figura 1. SWBForms.](img/basics1.png)
_**Figura 1**. SWBForms._

Empezaremos con los componentes fundamentales, de esta forma conoceremos los nombres de los diferentes elementos y será más fácil entender el resto del manual. La pantalla anterior puede no coincidir exactamente con la que ves en tu computadora, ya que eso depende de la distribución del war.

### Área de menú

Contiene la estructura de opciones que se agregan desde la paleta Programación. Cuando agregamos opciones de menú se visualizan en esta área, una vez refrescada la pantalla.

![Figura 2. SWBForms.](img/basics2.png)
_**Figura 2**. Partes de SWBForms: Menú principal, Área de trabajo, Ficha de Programación._

### Área de trabajo

Esta área muestra la funcionalidad de la aplicación accedida mediante las opciones del menú. Esta área y la de menú, representa el punto focal para un usuario final. Proveé la interfaz para realizar la operación que enmarca el propósito de la aplicación implementada.

### La Ficha de Programación

Para acceder a la ficha Programación debes contar con el rol Programador (Programmer). SWBForms, despliega la ficha Programación, haciendo clic en el botón **</>** que se encuentra en la parte superior derecha de la pantalla. Contiene elementos como: Menús, DataManager, Documentación y Archivos. Para cerrar la ficha Programación y volver al área de trabajo hacemos clic nuevamente en el ícono anterior.

### Iniciar una nueva aplicación

Para iniciar, lo primero que necesitamos entender es, qué es exactamente un DataSource. SWBForms es una plataforma orientada a los datos, así que los DataSources representan la piedra angular del desarrollo de cualquier aplicación web basada en SWBForms.

Para la implementación de menú de usuario, formularios (Formas) y listados tabulares (Grids), lo primero es contar con un DataSource.

Un DataSource representa un concepto o entidad, como los sustantivos en un dominio. Cada DataSource es un modelo que describe una cantidad de propiedades y comportamientos.  A partir de un DataSource, se puede definir un conjunto de cualquier tamaño de instancias.

Pongamos un ejemplo para ilustrar lo antes dicho, supongamos un DataSource llamado Producto. Cada vez que se crea un nuevo producto a partir del DataSource Producto estamos creando una instancia de ese DataSource. Un producto tiene: nombre del producto, clave de producto, número de lote, costo, precio público, peso, tamaño, color, etc. Todos estos datos son las propiedades del producto y constituyen el estado de ese producto en particular.

![Figura 3. DataObject.](img/basics3.png)
_**Figura 3**. DataSources en SWBForm._

### Base de Datos MongoDB

Como base de datos para el desarrollo de aplicaciones Web mediante SWBForms se utilizará en este manual MongoDB aunque SWBForms puede ser usado con otras bases d datos. Para instalar MongoDB para su uso con SWBForms se debe de descargar el archivo ZIP de la versión de MongoDB más reciente, en este caso, a la fecha de realización del manual se instaló la versión 3.6.2 de 64 bits para Windows. La última versión de mongoDB puede ser bajada de la pagina: https://www.mongodb.com/download-center#enterprise , ver figura 9. Una vez que se ha descargado la carpeta comprimida de la versión de MongoDB que se desea instalar (version archive) como se muestra en la Figura 10, se descomprime en una directorio en la maquina en que se haya instalado el servidor de aplicaciones Apache Tomcat. Previo a inicializar la operación de la base de datos MongoDB, se requiere crear el directorio db, que es el directorio por defecto en el cual se almacenan los datos en MongoDB; para crear el directorio se puede usar el siguiente comando: md \data\db . Finalmente, para inicializar la operación de la base de datos MongoDB, se ejecuta desde la línea de comandos el ejecutable mongod.exe que se encuentra dentro de la carpeta descomprimida de mongoDB, en la subcarpeta bin.