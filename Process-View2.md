# Process View

## Pick element 

![Pick element](http://i.imgur.com/iyjuGP0.png)

La clase Game recibe un input, que va a ser traducida a un command que pueda realizar el jugador. El jugador chequea a ver si la puede realizar, si puede llama al objeto Behavior correspondiente para que realice la acción y este devuelve su respuesta hacia atrás al Player, y del player devuelta al Game.

## Comando no permitido

![Comando no permitido](https://i.imgur.com/PbKLhpn.png)

El jugador va a revisar con su lista interna de posibles comandos a ver si hay un match. En el caso de no haberlo se estará en presencia de una acción inválida y se reflejará como tal.

## Look around

![Look around](http://i.imgur.com/BgItSk6.png)

Aquí, como es un comportamiento propio del jugador y no del componente lo realiza el Behavior.



## What can I do with <item>

![What can I do with <item>](http://i.imgur.com/iyjuGP0.png)

Al igual que el pick, como las acciones las realizan los items, es el item quien realiza la acción mediante el doAction();