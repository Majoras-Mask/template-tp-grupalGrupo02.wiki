##Process view

###Server
Este proceso obtiene los comandos del cliente y los procesa, creando el ambiente, el thread para un juego, ayuda sobre los comandos o salir del thread mismo.
Cada juego se creará en un thread nuevo, y lo guardará ya que por este se comunicará con el cliente. Server quedará en espera del proximo comando. Al terminar el uso del servidor, éste interrumpe todos los threads creados.

![proceso del server](http://i.imgur.com/6Duyc2e.png)

###Cliente

![proceso del cliente](http://i.imgur.com/BIxXNN7.png)