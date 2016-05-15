##Logical view

El sistema se compone por el servidor, el cliente y los juegos. Los juegos tienen un juegador, contenedores,y objetos, los que tienen cierto comportamiento en base al comando ingresado. Por ejemplo en el juego Fetch Quest el comando "pick stick" agregara el objeto stick al inventario del juegador, mientras que en el juego del Acertijo, el comando "leave wolf", situa el lobo en una isla. Ademas se tienen movimientos validos, condicion de victoria.


![Diagrama Server](http://i.imgur.com/DjlL2QU.png?1)

Los comandos de los juegos se procesan con el patron Chain of responsibility

