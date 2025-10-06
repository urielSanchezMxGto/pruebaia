1 Leer el archivo DML DLL ejemplos.sql del repositorio https://github.com/Inube-Java/OracleDB.git, es publico y es de mi propiedad, es un archivo de script sql de Oracle xe 21.3
2 El modelo de base de datos contiene 4 tablas, clientes, teléfonos, facturas y pagos
3 El modelo de base de datos contiene 4 tablas de bitácora de las tablas anteriores
4 crea una vista donde estén los clientes con sus teléfonos
5 crea una vista donde estén las facturas con sus pagos
6 crea una función donde se obtenga el folio de la factura el cual es un consecutivo por año, el año se obtiene del campo fecha_factura de la tabla factura, el consecutivo se obtiene por secuencia por año
7 crea una función que por factura indique cual es el monto total de pagos y cuanto es el monto faltante de pago
8 crea un procedimiento almacenado que inserte una factura, validando que si existe un error haga rolback
9 crea un procedimiento almacenado que inserte un pago de factura, validando que si existe error haga rolback
10 crea un trigger para las tablas clientes, teléfonos, facturas, pagos que va ha ser de tipo after insert y update, haga el llenado de la bitácora correspondiente, en las tablas de bitácoras la fecha de creación es la del sistema cuando sea insert, fecha modificación se llena con la fecha del sistema cuando sea update, el campo accion es el tipo de operación insert o update, y el campo ip se llena con la ip donde se hizo la peticion
11 crea un trigger para las tablas clientes, teléfonos y pagos que va a hacer de tipo before, en los cuales las llaves primarias se obtendrán de secuencias
12 crea un trigger para la tabla facturas de tipo before, en el cual la llave primaria se obtendrá de secuencia y el folio se obtendrá de la función que creaste y el campo anio se obtiene del campo fecha_factura
