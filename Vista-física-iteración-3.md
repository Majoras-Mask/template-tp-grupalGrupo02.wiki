# Vista física

El sistema está dividido en dos partes, el cliente que se conecta al servidor por medio del par \<ip> \<puerto>. El servidor puede tener varios puertos distintos escuchando. Además es el encargado de cargar un juego desde un jar. Una vez que el servidor recibe una instrucción de algún cliente, se conecta con el juego asignado a ese puerto para que atienda las peticiones recibidas por parte de estos.

### Cliente

El cliente establecerá una conexión con el servidor, con la misión de intercambiar mensajes. Realiza estas acciones mediante el uso de una consola. Un cambio que se ha realizado, como novedad en esta entrega, es que el cliente puede recibir mensajes de parte del servidor sin necesidad de mandar mensajes, útil para ver los mensajes de los otros clientes conectados al mismo juego.

### Servidor

El servidor es el encargado de recibir mensajes de todos los clientes, mandar mensajes correspondientes según lo que reciba. También va a ser el encargado de cargar un juego desde un archivo del tipo "*.jar".
Notar que hay un único servidor para todos los clientes.

## Diagrama con vista a un posible futuro

Ya que la vista física propone mostrar el modelo físicamente, y ya que en esta entrega se ha trabajado todo con local host, este gráfico no tendría mucho sentido. Es por eso, que a continuación mostramos un posible gráfico de como podría estar implementado el juego, si no fuera porque estamos trabajando en una misma máquina.
Un cliente se conectaría a la red para conectarse con un servidor remoto. El servidor tendría en una base los juegos, los cuales hacen uso del módulo engine.

A continuación el diagrama posible para esta idea:

### Diagrama

![Vista Física](http://i.imgur.com/RO4jl85.png)

