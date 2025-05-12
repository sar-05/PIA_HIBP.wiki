# Have I Been Pwned datos de todos las brechas de datos
Primero para extraer los datos se usó el API Have I Been Pwned para obtener los datos de todas las brechas de datos, obteniendo solo las claves: Name, PwnCount, BreachDate y DataClasses. Se limpiaron los años de BreachDate, se manejaron los casos en los que hubiera valores nulos, y se organizó el orden en que venían los años en la lista final. 

Los datos extraídos fueron almacenados en un archivo de texto. 
* El primero es un diccionario con la clave del nombre y el valor del número de cuentas que han sido parte de esa filtración. 
* El segundo es una lista de tuplas ordenada de menor a mayor de los años, los años como el primer elemento y la frecuencia como segundo elemento. 
* El tercero es un diccionario con claves de los tipos de datos que han sido filtrados y el valor el número de veces que ha sido filtrado por cada breach que le ha pasado a una brecha en el sistema.

Validaciones implementadas y transformaciones realizadas
* Se validó si la respuesta fue exitosa (status_code == 200) antes de procesar los datos.
* Se incluyeron excepciones específicas (ConnectionError y Timeout) para detectar fallos de red o lentitud en la respuesta de la API y manejarlos para que no se cierre el programa.
* Transformaciones realizadas: conversión de fechas completas a solo el año, conteo de tipos de datos y fechas usando Counter, y organización y escritura de los datos procesados en un archivo de texto limpio.