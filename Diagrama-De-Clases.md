![Servidor TCP_IP](https://github.com/user-attachments/assets/552a842e-bb7c-40b0-9502-a304c4c45eea)

**Clase: Server**

**Atributos:**
* server_id (int)
* port (int)

**Métodos:**
* iniciar_servidor(server_id: int, port: int) Inicia el servidor y lo pone a la escucha de conexiones en el puerto indicado. Usa un socket y maneja conexiones mediante hilos.

**Clase: Socket**

**Atributos:**
* socket_obj (objeto de tipo socket)

**Métodos:**
* bind(address: str, port: int)
* listen(backlog: int)
* accept()
* recv(buffer_size: int)
* sendall(data: bytes)
* close()

**Clase: Threading**

**Métodos:**
* Thread(target: function, args: tuple) Crea un hilo para ejecutar la función objetivo con los parámetros especificados.

**Clase: handle_client**

**Métodos:**
* handle_client(client_socket: socket, server_id: int) Recibe la conexión del cliente, procesa el mensaje y envía una respuesta.

**Clase: Balanceador**

**Atributos:**
* SERVERS (lista de tuplas): Contiene las direcciones IP y puertos de los servidores disponibles.
* current_server (entero): Índice del servidor en uso para redirigir las conexiones (implementación de Round Robin).

**Métodos:**
* iniciar_balanceador(): Inicia el balanceador, configura el socket y escucha las conexiones de los clientes. Cuando se acepta una conexión, crea un hilo para manejarla.
* balanceador_cliente(cliente_socket): Maneja la conexión de cada cliente. Selecciona un servidor disponible, redirige la conexión al servidor y se asegura de reenviar los datos entre el cliente y el servidor.

**Clase: Socket**

**Atributos:**
* socket_obj (objeto de tipo socket): Representa la conexión de un cliente o servidor.
* Métodos:
* bind(address, port): Asocia la dirección IP y puerto a un socket.
* listen(backlog): Pone el socket a la espera de conexiones.
* accept(): Acepta una conexión entrante de un cliente.
* connect(address): Se conecta al servidor especificado en la dirección IP y puerto dados.
* recv(buffer_size): Recibe los datos de la conexión.
* sendall(data): Envía los datos al cliente o servidor.
* close(): Cierra la conexión del socket.

**Clase: Threading**

**Métodos:**
* Thread(target, args): Crea un hilo para ejecutar una función determinada con los parámetros proporcionados.

**Clase: Forward**

**Métodos:**
* forward(source, destination): Reenvía los datos entre el cliente y el servidor. Se ejecuta en hilos separados para enviar datos en ambas direcciones.

**Clase: TarjetaView**

**Atributos:**
* master (ventana principal de la interfaz)
* controlador (referencia al controlador asociado)
* Campos de entrada para cédula, número de tarjeta, fechas, etc.

**Métodos:**
* __init__(self, master, controlador): Constructor de la vista.
* mostrar_alerta_desconexion(): Muestra una alerta si el servidor se desconecta.
* obtener_datos(): Obtiene los datos de la interfaz (cédula, tarjeta, fechas).
* actualizar_total_compras(): Actualiza el total de compras en la interfaz.
* actualizar_historial(): Muestra el historial de compras.
* actualizar_notificaciones(): Actualiza las notificaciones en la interfaz.
* limpiar_campos(): Limpia los campos de la vista.

**Clase: TarjetaViewCliente2**
Hereda de TarjetaView.

**Métodos:**
* __init__(self, master, controlador): Modifica la interfaz para el Cliente 2, ocultando botones innecesarios y actualizando la funcionalidad de consulta.

**Clase: TarjetaController**

**Atributos:**
* view (referencia a la vista asociada)
* sock (socket para el cliente 1)
* sock2 (socket para el cliente 2)
* servidor_activo (booleano para verificar si el servidor está activo)
* cliente_conectado (booleano para verificar si el cliente 1 está conectado)
* cliente2_conectado (booleano para verificar si el cliente 2 está conectado)
* servidor_thread (hilo para el servidor)

**Métodos:**
* __init__(self, view): Constructor del controlador.
* handle_client(): Procesa las solicitudes de los clientes.
* conectar_cliente(): Conecta al cliente 1 al servidor.
* desconectar_cliente(): Desconecta al cliente 1.
* conectar_cliente2(): Conecta al cliente 2 al servidor.
* desconectar_cliente2(): Desconecta al cliente 2.
* ejecutar_consulta(): Ejecuta la consulta para el cliente 1, obtiene y muestra las compras.
* ejecutar_consulta_cliente2(): Ejecuta la consulta para el cliente 2.
* reconectar_servidor(): Reconecta al servidor y al cliente después de una desconexión.