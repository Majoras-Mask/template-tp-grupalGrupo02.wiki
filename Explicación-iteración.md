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

Para crear un juego dado, debemos generar un jar que contenga una clase GameBuilder, que se encargue de generar el juego correspondiente.

Para la creación de un juego propio contamos con el GameConcrete, las distintas acciones, condiciones y comandos disponibles.

### Objetos
Para la creación de un objeto en el juego se debe hacer lo siguiente:

    ObjectInterface objeto = new ObjectConcrete("Descripcion_Objeto");
    game.addObject(objeto);

Para el agregado de jugadores, se usa el mismo comando, pero se debe indicarle al juego que es un jugador para que lo contemple en el listado de jugadores disponibles para la ejecución de comandos.

    ObjectInterface player1 = new ObjectConcrete("player1");
    ObjectInterface player2 = new ObjectConcrete("player2");
    game.addPlayer(player1);
    game.addPlayer(player2);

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
Tenemos dos tipos de comandos.
* CommandConcrete: Por ejemplo

        Command command = new CommandConcrete("comando exacto");
        game.addCommand(command);

    Para ejecutar un comando de este estilo, el usuario debe ingresar exactamente "comando exacto". Caso contrario, no se producirá el match.
* CommandConcreteRegex: En este tipo de comandos, el usuario podría ejecutar "aaaa comando exacto bbb", y matchearía igual, considerando el ejemplo anterior.
    El objetivo principal de este comando es poder utilizar expresiones para luego operar con objetos, ejemplo:

        Command command = new CommandConcreteRegex("pick (objeto)");
        game.addCommand(command);

    De esta forma, cuando seteamos las condiciones y acciones, las haremos en base a "(objeto)" y podremos codificarlo solo una vez, en lugar de estar especificando "pick llave", "pick manzana", etc.


La forma de operar con los comandos es haciendo uso del siguiente método:

`void setCondition(Condition condition, Element toExecute, Value response)`

Se puede llamar muchas veces a este método. 

La idea es la siguiente: Por cada condición ingresada se verificará si se cumple, en cuyo caso se ejecutará el elemento "toExecute", y se devolverá al usuario la respuesta "response". Una vez que se cumple una condición, deja de analizarse las restantes condiciones. 
Si no se cumple ninguna "condition", no se ejecutará ninguna acción, devolviendole al usuario un mensaje predeterminado de que no se pudo realizar la ejecución.

Para un ejemplo integrador, hagamos que si el bibliotecarió está dormido, se lo despierte.
    
    /* Creación del comando */
    Command command = new CommandConcrete("despertar bibliotecario");
    game.addCommand(command);

    /* Creación de condición */
    Value bibliotecario = new ValueConstant("bibliotecario");
    Value propertyBibliotecario = new ValueConstant("dormido");
    Value valueDormido = new ValueConstant("si");
    Value valueNoDormido = new ValueConstant("no");
    Condition condition = new ConditionPropertyEquals(bibliotecario, propertyBibliotecario, valueDormido);
    Condition conditionAlwaysTrue = new ConditionAlwaysTrue();

    /* Creación de acción */
    Action action = new ActionSetProperty(bibliotecario, propertyBibliotecario, valueNoDormido);
    Action nullAction = new ActionNull();

    /* Respuesta a devolver en caso de que se lo despierte */
    Value response = new ValueConstant("Despertaste al bibliotecario. Bien hecho ;)");
    Value responseYaDespierto = new ValueConstant("Ya estaba despierto.");

    /* Configuración del comando */
    command.setCondition(
        condition,
        action,
        response
    );
    /* Para el caso de que esté despierto, devolvemos un mensaje amigable */
    command.setCondition(
        conditionAlwaysTrue,
        nullAction,
        responseYaDespierto
    );

### Timers
Por el momento tenemos solo dos tipos de timers implementados.
* TimerConcrete: Es un timer que se ejecuta luego de que haya pasado una cierta cantidad de tiempo especificado. Luego de esto, este timer deja de servir.
* PeriodicTimer: Este timer es periodico, es decir que se ejecuta cada cierta cantidad de tiempo especificado. Nunca deja de servir este timer.

El mecanismo de uso de los timers es idéntico a los comandos. Se especifica una condición, una acción, y una respuesta que será una notificación enviada a todos los jugadores.

Ejemplo de uso, despertamos al bibliotecario despues de 2 segundos(2000 milisegundos):

    /* Creación del timer */
    Timer timer = new TimerConcrete(2000);
    game.addTimer(timer);

    /* Creación de condición */
    Condition conditionAlwaysTrue = new ConditionAlwaysTrue();

    /* Creación de acción */
    Action action = new ActionSetProperty(bibliotecario, propertyBibliotecario, valueNoDormido);

    /* Respuesta a devolver en caso de que se lo despierte */
    Value response = new ValueConstant("Atención todos!. Se despertó el bibliotecario");

    /* Configuración del comando */
    timer.setCondition(
        conditionAlwaysTrue,
        action,
        response
    );

