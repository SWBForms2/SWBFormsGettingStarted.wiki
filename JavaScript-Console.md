Aquí están los comandos de consola que los programadores pueden encontrar de utilidad para tenerlos a la mano durante su tiempo de codificación.

•	JSON.stringify(eng)
•	seng
•	seng.getDataSource("DataSourceName").fetch()
•	seng.getDataSource("DataSourceName").fetch().response.data
•	seng.getDataSource("DataSourceName").fetch().response.data.size()
•	seng.getDataSource("DataSourceName").fetch().response.data[0]
•	seng.getDataSource("DataSourceName").fetch().response.data[0].propertyName

![Figura 1. JavaScript Console](img/jsc1.png)

Por ejemplo, para nuestro caso, ejecuté el siguiente comando:

seng.getDataSource("Marcas").fetch().response.data

El resultado, es el siguiente. También lo mostramos en la Figura 2.

[
	{"_id":"_suri:SWBForms:Marcas:5d432bb0b56ec55ae3726262", "nombre":"VolksWagen"},
	{"_id":"_suri:SWBForms:Marcas:5d432bb6b56ec55ae3726263", "nombre":"Jeep"},
	{"_id":"_suri:SWBForms:Marcas:5d432bbbb56ec55ae3726264", "nombre":"Mercedes Benz"},
	{"_id":"_suri:SWBForms:Marcas:5d432bc0b56ec55ae3726265", "nombre":"Audi"},
	{"_id":"_suri:SWBForms:Marcas:5d432bc3b56ec55ae3726266", "nombre":"Nissan"},
	{"_id":"_suri:SWBForms:Marcas:5d432bc8b56ec55ae3726267", "nombre":"Chevolet"}
]

![Figura 2. JavaScript Console](img/jsc2.png)
