# Process View

## Pick element 

![Pick element](http://i.imgur.com/BgItSk6.png)

La clase Game recibe un input, que va a ser traducida a un command que pueda realizar el jugador. El jugador chequea a ver si la puede realizar, si puede llama al objeto Behavior correspondiente para que realice la acción y este devuelve su respuesta hacia atrás al Player, y del player devuelta al Game.