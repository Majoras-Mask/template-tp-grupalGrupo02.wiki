# Explicación iteración 3

## Cliente
Para levantar un cliente debemos:

`> java -jar client.jar`

Una vez hecho esto, los comandos que tenemos disponibles son:
* help: Para ver los comandos disponibles del cliente.
* connect: Para conectarse a un juego. Por ejemplo, connect 127.0.0.1:8000
* exit: Para salir

Cuando nos conectemos al juego, se nos asignará un id de jugador. Si el juego está lleno, se imprimirá un mensaje al cliente, desconectandolo del servidor para que intente nuevamente más tarde.
Un comando que podemos ejecutar en la mayoria de los juegos es `help` para ver una breve ayuda del juego en cuestión.

## Servidor
Para levantar un servidor debemos:

`> java -jar server.jar`
Una vez hecho esto, los comandos que tenemos disponibles son:
* load game: El modo de uso de load game es el siguiente:
`> load game`

`Server> Please provide a path to a game Jar.`

`> tp3.jar`

* close port: Para cerrar un puerto dado.
* exit: Para finalizar la ejecución del servidor.

## Engine

