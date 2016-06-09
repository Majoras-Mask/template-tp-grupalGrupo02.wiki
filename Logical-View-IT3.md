# Vista Lógica del Modelo

## Diagrama global del paquete engine
![Globlal View](http://i.imgur.com/4i6dbEW.png)

Aquí tenemos una vista global de los paquetes y clases de nuestro paquete, a continuación pondremos una vista más detallada sobre paquetes de interés.

## Diagrama del paquete conditions

![Paquete conditions](http://i.imgur.com/RCel8nP.png)

Aquí podemos ver la nueva implementación de las condiciones del engine. Completamente distinta a la anterior.

## Diagrama paquete timer

![Paquete timer](http://i.imgur.com/6JXis2C.png)

Para esta iteración se agregó la noción del tiempo en el engine. Esta clases modelan tal comportamiento.

## Diagrama paquete actions
![Paquete Action](http://i.imgur.com/Bfr4fCh.png)

Aquí podemos ver las distintas acciones. La idea fue hacer acciones lo más elementales posible.

## Diagram paquete values
![Paquete Values](http://i.imgur.com/GUsIMVb.png)

Dos posibles valores. ValueConstant para valores constantes. ValueFromProperty para valores obtenidos de un  property de un objeto en particular.

## Diagrama de secuencia para la ejecución de un comando
![Diagrama de secuencia](http://i.imgur.com/Almq3kV.png)

Para la ejecución de un comando, se itera sobre todos los comandos, hasta que matchea sobre uno de ellos. Luego de esto, el comando verifica cuáles de sus condiciones se cumplen, para ejecutar la acción asociada a esa condición y devolver la respuesta asociada a esa condición.

## Diagrama de secuencia para los timers
![Diagrama de secuencia de timers](http://i.imgur.com/kAIjo0t.png)

Para el manejo del paso del tiempo, la idea es tener un hilo auxiliar que se encargue cada cierto tiempo de llamar al método update del juego. Dentro de este método, se actualizan todos los timers para que si alguno expiró pueda realizarse la ejecución del mismo.
Luego de esto, se chequea las condiciones de victoria y las condiciones de derrota.