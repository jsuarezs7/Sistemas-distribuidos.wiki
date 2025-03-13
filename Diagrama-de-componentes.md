![Componentes](https://github.com/user-attachments/assets/d4233e5c-15e9-4c72-b3d2-69cb8ccf5691)

**Cliente **

* Interfaz gráfica para el cliente.
* Conexión al balanceador de carga.
* Realiza operaciones como registrar cliente, consultar saldo, consultar movimientos, registrar compra y pago.

**Servidor**
* Permite conectar a los clientes.
* Procesa las operaciones de registrar cliente, consultar saldo, consultar movimientos, registrar compra y pago.
* Conecta la base de datos para almacenar la información de los clientes y tarjetas de crédito.
* Monitoreo del estado en que se encuentra(activo/inactivo) y cuántos clientes tiene conectados.

**Balanceador**
* Distribuye las solicitudes del cliente y servidores.
* Monitorea el estado de los servidores, si está activo o inactivo.
* Redirige al cliente al servidor con menos carga.
* Redirige al cliente a otro servidor por si en el que estaba hubo alguna falla.
* Ventana de reconexión
* Ventana que permite al servidor reconectarse si se cae.
* Redireccionador
* Redirige el tráfico entre el cliente y el servidor asignado.

