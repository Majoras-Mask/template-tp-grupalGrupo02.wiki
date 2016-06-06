# Builder
Se ha utilizado este patrón para crear de a poco los juegos. Agregar un jugador, agregar un cuarto.

### Ventajas
* Define una interfaz común para la creación de clases concretas.
* Para distintos juegos vamos implementando distintas formas de creación de los objetos.
* Bueno para la creación simple de objetos complejos

### Desventajas
* Si lo que se intenta crear es muy diferente uno de otro, tal vez se necesiten demasiados métodos distintos.
* Es aplicable a objetos que tienen una forma de creación similar.


# Factory Method
Se ha utilizado este patrón para la creación de los juegos. Ya que todos tienen métodos similares necesarios.

### Ventajas
* Sirve para la creación de los juegos.
* Evita duplicación de código.
* Define una forma abstracta de instanciación de un objeto.

### Desventajas
* Cada clase distinta debe implementar su constructor.
* Suele ser utilizada con el patrón builder para mayor abstracción.
* Todos los objetos creados deben seguir la misma estructura definida por el creador.



# Command
Se ha utilizado este patrón para realizar las acciones de los jugadores, utilizando una misma interfaz común a ellas.

### Ventajas
* Ejecutar una operación a un objeto sin tener que utilizar ifs.
* Crea una interfaz común para las clases que utilicen este patrón.
* Permite extender el modelo sin necesidad de modificar clases ya existentes.

### Desventajas
* A simple vista uno no puede saber qué acción se va a realizar. Depende del objeto pasado