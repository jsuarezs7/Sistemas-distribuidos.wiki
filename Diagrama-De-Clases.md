![Servidor TCP_IP](https://github.com/user-attachments/assets/552a842e-bb7c-40b0-9502-a304c4c45eea)

Clase: Server

Atributos:
server_id (int)
port (int)
Métodos:
iniciar_servidor(server_id: int, port: int)
Inicia el servidor y lo pone a la escucha de conexiones en el puerto indicado. Usa un socket y maneja conexiones mediante hilos.
Clase: Socket

Atributos:
socket_obj (objeto de tipo socket)
Métodos:
bind(address: str, port: int)
listen(backlog: int)
accept()
recv(buffer_size: int)
sendall(data: bytes)
close()
Clase: Threading

Métodos:
Thread(target: function, args: tuple)
Crea un hilo para ejecutar la función objetivo con los parámetros especificados.
Clase: handle_client

Métodos:
handle_client(client_socket: socket, server_id: int)
Recibe la conexión del cliente, procesa el mensaje y envía una respuesta.