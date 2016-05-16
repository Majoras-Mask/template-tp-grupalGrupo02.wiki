#Scenarios

##Diagrama de Casos de uso:

![](http://i.imgur.com/HccnQ9S.png)

###Actores:
 
1. **Server:** Actor que interactua constantemente entre los juegos y los distintos clientes que están en dichos juegos, es el principal receptor de todos los casos de uso.

2. **Client:** Actor que representa cliente que interactua con el server, es el principal disparador de todos los casos de uso.

###Casos de uso:

1. **Load game:** Carga el juego especificado en un puerto a escuchar.

2. **Exit:** Sale del  juego.

3. **Play game:** El cliente interactua con el player, en este caso jugando un juego cargado previamente en un puerto.


4. **Help:** Ayuda a los comandos del juego.

5. **Connect:** Se connecta a una direccion ip:port
