#Development view

##Diagrama de componentes:

![](http://i.imgur.com/lHfvhD9.png)

###Descripción:

**Client:** tiene la responsabilidad de interactuar con el jugador, y mandar mensajes al server.

**Server:** recibe lo que el cliente mandó, lo manda al Game respectivo y este le devuelve la respuesta al servidor, que a su vez se la devuelve al cliente.

**Games:** todo lo relacionado con los juegos, componentes, chains, commands.

