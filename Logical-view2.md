#Logical view

###Paquete Behavior:

![behavior](http://i.imgur.com/uToIdIO.png)

En este paquete tenemos los distintos comportamientos genéricos, como es Pick, LookAround, Drop, Cross.

###Paquete Game:

![game](http://i.imgur.com/ki0nBPL.png)

En este paquete se modela la condición de victoria, derrota, estado del juego.

###Paquete GameComponent:

![componentInterface](http://i.imgur.com/PoQeb8f.png)

En este paquete se modelan los componentes del juego, puede ser un componente simple o un contenedor, se le puede agregar comportamiento.

###Paquete Player:

![PlayerInterface](http://i.imgur.com/TgJm4A8.png)

En este paquete se tiene el jugador con su inventario, el jugador sabe en que habitacion esta, que objetos tiene el mismo, su propio limite y las cosas que puede hacer.

###Paquete Rule:

![Rule](http://i.imgur.com/jt9svLk.png)

En este paquete están las reglas del juego, con esto se sabe si se satisfacen las reglas del juego para determinado objetivo.

###Paquete Scenario:
![BuildScenario](http://i.imgur.com/55RxIvy.png)

En este paquete se crea el escenario para el juego nuevo introducido durante la clase.