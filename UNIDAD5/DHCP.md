	El cliente obtiene su configuracion en cuatro pasos, DORA: Discover, Offer,         Request y Acknowledge El primer mensaje es un broadcast. 
	El servicio entrega IP, mascara, puesta de enlace y DNS
### Para que sirve DHCP
	DHCP es un servicio que asigna dirrecciones IP automaticamente a los de la red 
	Evita configuracion cada equipo a mano y los conflictos por direcciones 
	duplicadas.

| Paso | Mensaje    | Quien lo envia     | Que hace                            |
| ---- | ---------- | ------------------ | ----------------------------------- |
| 1    | Discover   | Cliente(broadcast) | Busca un servidor DHCP en la red    |
| 2    | Offer      | Servicio           | Ofrece una direccion IP disponible  |
| 3    | Request    | Cliente(broadcast) | Pide la direccion ofrecida          |
| 4    | Ackowledge | Servidor           | Confirma y entrega la configuracion |
### Tiempo de consecion
	la direccion se entrega en prestamo por un tiempo de concesion, no de forma         permamente, el cliente renueva a la mitad del tiempo; en Windows, ipconfig          /release libera la dirrecion e ipconfig /renew pide otra.

### El pool de direcciones
	el servidor reparte direcciones de un pool(rango) y entrega con ellas la mascara la puerta de enlace y el DNS las dirrecciones fijas de servidores, impresoras y routers se excluyen del pool, o se reservan por direccion DNS

### Puertas y relevos de DHCP
	DHCP usa UDP: el sevidor escucha en el puerto 67 y el cliente en el 68 El broadcast no cruzan routes: un rputer con IP helper-address reenvia las solicitudes a un servidor en otra red(realy).

