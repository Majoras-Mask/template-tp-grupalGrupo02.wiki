# Diseño

Se ha decidió trabajar esta primera iteración separando el problema en tres módulos distintivos:

* Cliente: Cuyo rol es comunicarse con el servidor y poder jugar a los distintos juegos.

* Server: El server es el nexo entre el cliente y el engine con los juegos. Su tarea es recibir mensajes de cliente, pasarselos al engine, y que la respuesta de éste sea devuelta al cliente.

* Engine: Aquí es donde se encuentran los juegos y su lógica


### Patrones utilizados en Engine

Chain of Responsibility: Se ha utilizado para las distintos comandos que los juegos puedan llegar a soportar. Fue primeramente ideado como una buena idea, ya que se evitaba el uso de ifs anidados, pero en la práctica resultó ser bastante tedioso.

Builder: Cada juego se crea mediante un builder, ya que son varias partes lo que llevan.

Command: Para cada acción que el cliente podría llegar a enviar, se ha decidido utilizar este patrón para agrupar esa generalidad.

Factory Method: Se tenía un factory por cada juego, el cuial llamaba al builder.

Singleton: Ha sido utilizado para que la factory de juegos sea una instancia única.