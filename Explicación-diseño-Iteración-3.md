# Diseño iteración 3

## Cliente

La gran diferencia en el cliente con respecto a las entregas anteriores es que ahora puede recibir mensajes del servidor de forma asincrónica. Antes sólo recibía luego de enviar un mensaje.
Con la necesidad de implementar multijugadores, este cambio se vio muy necesario para poder lograr que se sepa qué es lo que va ocurriendo en los juegos a medida que éste se va desarrollando.

## Servidor

El motivo de cambio del servidor ha sido el mismo que el del cliente, la necesidad de implementar capacidad multijugador nos obligó a realizar cambios.
Ahora el servidor puede aceptar más de un cliente conectado a un mismo juego. Y además es el encargado de enviar los mensajes de un cliente a los demás.

## Engine

Éste ha sido el módulo que más cambios ha sufrido. Debido al fuerte acoplamiento del anterior modelo, se ha decidido por un refactor total sobre lo anterior.
Ahora, a diferencia del anterior, se tienen los objetos más genéricos. Se le agregó la noción de estado.
Se favoreció la composición de pequeños métodos por sobre crear unos nuevos.
Además se tiene la noción de paso del tiempo, nueva característica de este flamante módulo.