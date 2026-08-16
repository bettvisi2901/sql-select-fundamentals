# sql-select-fundamentals
¿Por qué es mala práctica usar SELECT * en producción?
Usar SELECT * significa pedirle a la base de datos que traiga todas las columnas de una tabla. Esto es perjudicial porque Baja el rendimiento, es decir, La base de datos procesa y transfiere datos innecesarios a través de la red, volviéndola mas lenta , y si en el futuro agregas, eliminas o cambias el orden de las columnas en la tabla, el código de tu aplicación puede fallar al no recibir exactamente lo que esperaba.

¿Por qué son importantes los alias para un stakeholder no técnico?
Los alias sirven para cambiar el nombre técnico de una columna por un nombre amigable en el reporte final. Son importantes porque permiten que personas de otras áreas entiendan los datos al instante, sin necesidad de saber programar.  Esto se condice con la premisa que los datos deben ser accesibles para quien los requiere. Sino estamos haciendo mal nuestro trabajo.
Si un analista de finanzas ve el resultado de una consulta técnica, se encuentra con  total_amount 150000, lo que puede ser confuso,  Al aplicar un alias, transformamos el código técnico en lenguaje de negocios, y el analista ve Total Facturado en Pesos150000 lo que le resulta mas entendible a simple vista.
