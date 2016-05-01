# Temple Quest

* Los cofres, nichos oscuros, esqueletos y plantas, como pueden contener otros elementos, podríamos decir que son "contenedores de objetos". Lo que equivaldría a los cofres de la primera entrega.
* Los fragmentos de barro podrían ser tomados como el stick de la otra entrega, un elemento que puede ser agarrado por el jugador.
* Las plantas venenosas, al interactuar nos dejarán un estado envenenado, similar al de los cofres con veneno dentro. Lo mismo con su antídoto. El cual removería la condición negativa.
* El mono, que al hablarle se una a nuestro inventario, notar que este mono va a funcionar como una llave en el primer nivel, debido a que sin el no se abriría la puerta.
* La siguiente habitación descripta, es una combinación de los juegos Hanoi, con el enigma del lobo, la cabra y la col.
* Uno de los discos del Hanoi funcionarían como una llave.
* La soga tiene las mismas condiciones que la barca en el enigma, no se puede llevar mas de un componente por vez.
* También se tiene la condición de que no se puede dejar al mono en la orilla con una pieza de los pilares, ya que se la robaría y huiría.
* Hablarle al arqueólogo funcionaría como hablarle al ladrón, pero en vez de sacarnos todos los items, nos sacaría solo el disco y nos dejaría vivir.
* Al estar envenenado, si decidimos salir por la última puerta, moriríamos, perdiendo el juego. Tal y como sucede en el Treasure Quest.

# Cambios necesarios para soportar el juego

Con el código tal cuál se ha presentado en la primera entrega tendríamos ciertas partes fáciles (mono, recovecos, esqueletos, arqueólogo, entre otros), y otras partes que para soportarlas deberíamos modificar el código, ya que no son lo suficientemente genéricos (ejemplo, hanoi es un juego aparte en la primer entrega).

### Problemas

* El hanoi y el problema de la oveja son juegos aparte. Deberíamos generalizar para poder lograrlo con componentes y comportamientos, más que como una clase aislada con la lógica. Habría que hacer que los discos de Hanoi y los animales sean objetos pickeables.

* Ciertos comportamientos de los items nos obligaría a crear nuevas clases. Se ha pensado que es mejor tener polimorfismo por composición más que por herencia para salvar este problema.

### Soluciones

* Para la creación de cuartos con objetos, ya está implementado, ya que uno puede crear un objeto Room, e ir agregandole objetos componentes. Se debe crear una clase que herede del comportamiento genérico de ZorkTypeGame. Redefiniendo la condición de victoria (checkIfFinished), establecemos cuando es que el juego se ha ganado.