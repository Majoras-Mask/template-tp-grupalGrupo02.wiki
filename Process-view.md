##Process view

###Server

Este proceso obtiene los comandos del cliente y los procesa, creando el ambiente, el thread para un juego, ayuda sobre los comandos o salir del thread mismo.
Cada juego se creará en un thread nuevo, y lo guardará ya que por este medio se comunicará con el cliente. El Server quedará en espera del proximo comando. Al terminar el uso del servidor con el comando exit, éste interrumpe el thread creado.

![proceso del server](http://i.imgur.com/6Duyc2e.png)

###Cliente

Un proceso que envia comandos y se enfoca en la parte de thread en donde luego se envian los comandos para el juego.

![proceso del cliente](http://i.imgur.com/BIxXNN7.png)