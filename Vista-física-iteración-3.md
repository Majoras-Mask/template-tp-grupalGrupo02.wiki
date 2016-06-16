# Vista física

El sistema está dividido en dos partes, el cliente que se conecta al servidor por medio del par <ip><puerto> y el servidor. El servidor puede tener varios puertos distintos escuchando. Además es el encargado de cargar un juego desde un jar. Una vez que el servidor recibe una instrucción de algún cliente, se conecta con el juego asignado a ese puerto para que atienda las peticiones recibidas por parte de los clientes.

Ya que la vista física propone mostrar el modelo físicamente, y ya que en esta entrega se ha trabajado todo con local host, este gráfico no tendría mucho sentido. Es por eso, que a continuación mostramos un posible gráfico de como podría estar implementado el juego, si no fuera porque estamos trabajando en una misma máquina.
Un cliente se conectaría a la red para conectarse con un servidor remoto. El servidor tendría en una base los juegos, los cuales hacen uso del módulo engine.

A continuación el diagrama posible para esta idea:

![Vista Física](http://i.imgur.com/RO4jl85.png)

