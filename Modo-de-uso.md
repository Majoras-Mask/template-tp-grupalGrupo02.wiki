# Cliente

Una vez iniciado el cliente, uno va a poder unirse a un juego mediante el comando:

`connect 127.0.0.1:<PORT>`

Y ahí se podrá interactuar con el juego mediante comandos.
Para salir del juego, se utiliza el siguiente comando:

`exit game`


# Servidor

Con el server iniciado se pueden cargar los juegos mediante el comando:

`load game <GAME_NAME>`

Para cerrar el servidor, se utiliza:

`exit`

# Motor

El servidor va a levantar un motor por cada juego, y va a ser el encargado de la comunicación entre un juego y el server.
Para saber cuáles son los comandos soportados por tal juego, el cliente puede preguntar mediante el comando:

`help`
