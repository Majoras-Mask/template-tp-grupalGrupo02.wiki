# Vista física

El sistema está dividido en dos partes, el cliente que se conecta al servidor por medio del par <ip><puerto> y el servidor. El servidor puede tener varios puertos distintos escuchando. Además es el encargado de cargar un juego desde un jar. Una vez que el servidor recibe una instrucción de algún cliente, se conecta con el juego asignado a ese puerto para que atienda las peticiones recibidas por parte de los clientes.

### Cliente

El cliente va a estar estableciendo una conexión con el servidor. Y se van a ir intercambiando mensajes el uno con el otro. Va a poder interactuar mediante una consola. Un cambio que se ha realizado es que ahora el cliente puede recibir mensajes de parte del servidor sin necesidad de mandar primero un mensaje.

### Servidor

El servidor va a ser el encargado de recibir mensajes de todos los clientes, y mandar mensajes correspondientes según lo que reciba. También va a ser el encargado de cargar un juego desde un archivo del tipo *.jar
Notar que hay un único servidor para todos los clientes.

## Diagrama con vista a un posible futuro

Ya que la vista física propone mostrar el modelo físicamente, y ya que en esta entrega se ha trabajado todo con local host, este gráfico no tendría mucho sentido. Es por eso, que a continuación mostramos un posible gráfico de como podría estar implementado el juego, si no fuera porque estamos trabajando en una misma máquina.
Un cliente se conectaría a la red para conectarse con un servidor remoto. El servidor tendría en una base los juegos, los cuales hacen uso del módulo engine.

A continuación el diagrama posible para esta idea:

### Diagrama

![Vista Física](http://i.imgur.com/RO4jl85.png)

