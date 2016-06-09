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

Todos los objetos son contenedores, a los cuales se le puede agregar otros objetos. Para la noción de estado, la idea es setearle la propiedad y su valor. Por ejemplo, objeto.setProperty(propiedad, valor). De esta forma, puede mantener muchos estados a la vez, representados por dichas propiedades.

Además se tiene la noción de paso del tiempo, nueva característica de este flamante módulo.

Contamos de condiciones elementales, tales como si un objeto tiene otro objeto, si tiene un valor determinado en una property dada, etc.

Contamos de acciones elementales, tales como settear una property, agregar un objeto, contenedores de acciones, etc.

La idea es crear comandos y a los mismos configurarle la tripla (condición, acción, respuesta). Cuando se ejecute un comando, si matchea, se verificará cual condición se cumple para realizar su acción correspondiente y devolver la respuesta. Solo se ejecuta una acción, correspondiente a la condición que se cumple.
Los timers tienen la misma lógica.
