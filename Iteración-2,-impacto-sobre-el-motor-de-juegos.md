Los cambios realizados sobre el motor para contemplar los cambios requeridos por la segunda iteración fueron los siguientes:

* Eliminar clases vacías, redundantes, y utilizar una más genérica que englobara los casos posibles.
* Dejar de lado ciertos patrones que nos resultaron convenientes, como por ejemplo, el uso de un Chain of Responsability a la hora de utilizar comandos.
* Para evitar la creación de juegos modificando las clases y componentes del engine, se ha hecho uso de la propiedad Override para generar comportamiento diferente para cada tipo de juego.
* Se ha modificado el server para que se le pueda pasar un juego nuevo, sin necesidad de que el server conozca de él en su implementación.
* Se crearon interfaces nuevas que dictaban comportamiento genérico.
* Creación de métodos builder para ir creando de a poco los juegos.
* Separar cada juego en un módulo aparte y así separarlos del engine.
* Implementación del win condition para que sea propia de un jugador.
* Uso de la interfaz GameBuilder para devolver una instancia de un juego al servidor.
* Agregado interfaz de comportamiento para realizar acciones (Patrón Command).

Para modelar el paso del tiempo (tomándolo a este, no como el tiempo real, sino como cantidad de acciones hechas), se podría modelizar fácilmente aplicando un pequeño contador y un override en el game, para que cada acción realizada lo decremente en uno. Pero la parte negativa es que habría que redefinir un método del game.

Para realizar el movimiento aleatorio del bibliotecario, éste debería conocer todas las habitaciones disponibles en el juego y saber cómo estas están conectadas. Aquí también deberíamos tener un override en el game para soportar ese comportamiento.