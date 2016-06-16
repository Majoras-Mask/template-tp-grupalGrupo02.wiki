# Explicación iteración 3

## Cliente
Para levantar un cliente debemos:

`> java -jar client.jar`

Una vez hecho esto, los comandos que tenemos disponibles son:
* help: Para ver los comandos disponibles del cliente.
* connect: Para conectarse a un juego. Por ejemplo, connect 127.0.0.1:8000
* exit: Para salir

Cuando nos conectemos al juego, se nos asignará un id de jugador. Si el juego está lleno, se imprimirá un mensaje al cliente, desconectandolo del servidor para que intente nuevamente más tarde.
Un comando que podemos ejecutar en la mayoria de los juegos es `help` para ver una breve ayuda del juego en cuestión.

## Servidor
Para levantar un servidor debemos:

`> java -jar server.jar`

Una vez hecho esto, los comandos que tenemos disponibles son:
* load game: El modo de uso de load game es el siguiente:

`> load game`

`Server> Please provide a path to a game Jar.`

`> tp3.jar`

* close port: Para cerrar un puerto dado.
* exit: Para finalizar la ejecución del servidor.

## Engine

Para la creación de un juego propio contamos con el GameConcrete, las distintas acciones, condiciones y comandos disponibles.

### Objetos
Para la creación de un objeto en el juego se debe hacer lo siguiente:

    ObjectInterface objeto = new ObjectConcrete("Descripcion_Objeto");
    game.addObject(objeto);

Para el agregado de jugadores, se usa el mismo comando, pero se debe indicarle al juego que es un jugador para que lo contemple en el listado de jugadores disponibles para la ejecución de comandos.

    ObjectInterface player = new ObjectConcrete("player1");
    game.addPlayer(player);

### Acciones
Hay distintos tipos de acciones, la idea fue tratar de que fuesen lo más elementales posibles.
Por ejemplo, tenemos ActionSetProperty cuyo objetivo es setearle un estado a un objeto cualquiera.
    
    Value descripcionObjeto = new ValueConstant("bibliotecario");
    Value propertyObjeto = new ValueConstant("dormido");
    Value valuePropertyObjeto = new ValueConstant("si");
    Action action = new ActionSetProperty(descripcionObjeto, propertyObjeto, valuePropertyObjeto)

Cuando se ejecute dicha acción, se le establecerá la propiedad "dormido" al bibliotecario con un valor de "si". Esta acción, puede ser usada en los timers o comandos.

### Condiciones
Las condiciones son objetos que tienen un valor de verdad, True o false. En base al resultado que devuelvan, la idea es basarnos en esto, para luego en los timers o comandos, ejecutar las acciones correspondientes.
Ejemplo, ConditionPropertyEquals.

    Value descripcionObjeto = new ValueConstant("bibliotecario");
    Value propertyObjeto = new ValueConstant("dormido");
    Value valuePropertyObjeto = new ValueConstant("si");
    Condition estaDormido = new ConditionPropertyEquals(descripcionObjeto, propertyObjeto, valuePropertyObjeto);

### Values
La idea de estos objetos es darle un poco de flexibilidad al que arme un juego.
Tenemos:
* ValueConstant: Devuelve el string que se le haya seteado.
* ValueFromProperty: Devuelve el valor de la propiedad especificada de un objeto determinado. El objetivo de esto es que por ejemplo, si tenemos que player["room"] = "sotano", podamos aplicar alguna acción sobre el objeto habitación, en este caso las acciones serían aplicadas a "sotano", pero dependerá del valor dado.
* ValueGetDescription: Obtiene la descripción del objeto. Esto es utilizado cuando utilizamos comandos de tipo regex, para obtener el valor real del objeto. Por ejemplo

        Value value = new ValueGetDescription(new ValueConstant("(objeto)"));

    Si el comando era del estilo "pick (objeto)", y se ejecuta pick llave, value será igual a llave.
* ValuePrintItems: Devuelve una impresión de los items contenidos en un objeto dado. Utilizado por ejemplo para ver los items del jugador, en el look around, etc.

### Comandos

