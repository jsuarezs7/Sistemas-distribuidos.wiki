# **Requerimientos Funcionales**
|Código|Descripción|rol|Usuario funcional|
|---|----|--|--|
|RQ-01| Permitir al cliente ingresar los siguientes datos nombre completo (String), numero de cedula (Int) y número de la tarjeta de crédito (Int), después de ingresado los datos se realizará la conexión TCP/IP con el servidor y se visualizará una ventana con 2 botones, “consultar movimientos” y “consultar saldo”. | Cliente / Servidor|Eduin/Nicolas|
|RQ-02|Permitir al cliente conectarse al servidor y mediante un botón que se llamara “consultar movimientos” se abrirá una ventana la cual traerá filtro que contendrá una fecha inicial y una fecha final con el formato (DD/MM/AAAA). Después de que el cliente defina este rango de fechas el servidor realizará la consulta mediante la información asociada al cliente (nombre, cédula, número de tarjeta) el cual traerá los registros de los movimientos en son rangos de fecha previamente definidos. Dentro de los datos que se traerán se encontrará el valor en pesos de movimiento realizado, la fecha en formato (DD/MM/AAAA) del movimiento realizado y a la empresa o persona a la cual se le realizó el movimiento. |Cliente / Servidor|Eduin/Nicolas|
|RQ-03| Permitir al cliente conectarse al servidor y mediante un botón que se llamara “consultar saldo” se abrirá una ventana donde se visualizará el valor del saldo actual en pesos del cliente, esta consulta la realizará asociada a los datos de cliente (nombre, cédula, número de tarjeta).| Cliente / Servidor|Eduin/Nicolas|


# **Requerimientos no Funcionales**
|Código|Descripción|rol|Usuario funcional|
|---|----|--|--|
|RQ-01|La conexión entre el cliente y el servidor debe ser por TCP/IP|Cliente / Servidor |Eduin/Nicolas|
|RQ-02|La información debe persistir, ya sea mediante memoria, archivos binarios o por base de datos.| Cliente |Eduin/Nicolas|
|RQ-03|La aplicación debe ser fácil de usar, con botones y opciones claras.| Cliente |Eduin/Nicolas|