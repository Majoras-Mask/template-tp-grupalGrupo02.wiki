##Logical view

El sistema se compone por el servidor, el cliente y los juegos. Los juegos tienen un juegador, contenedores,y objetos, los que tienen cierto comportamiento en base al comando ingresado. Por ejemplo en el juego Fetch Quest el comando "pick stick" agregará el objeto stick al inventario del juegador, mientras que en el juego del Acertijo, el comando "leave wolf", situa el lobo en una isla. Ademas se tienen movimientos validos, condición de victoria.


![Diagrama Server](http://i.imgur.com/DjlL2QU.png?1)

Los comandos de los juegos se procesan con el patron Chain of responsibility. A su vez se utilizó el patron Command para diseñar la acción que quiera llevar a cabo cada cliente, ya sea "pick stick" o "open door", el Chain of responsibility los procesa y utiliza el respectivo Command para devolver la respuesta. Finalmente al momento de la creación de un juego se implementó un Factory Method el cual llama un Builder para la construcción de cada juego.

El cliente cumple la función de comunicarse con el servidor y poder jugar a los distintos juegos. Mientras que el server es el nexo entre el cliente y el engine con los juegos. Su tarea es recibir mensajes de cliente, pasarselos al engine, y que la respuesta de éste sea devuelta al cliente y a su vez el engine es donde se encuentran los juegos y su lógica.