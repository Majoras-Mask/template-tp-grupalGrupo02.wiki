#Development view

##Diagrama de componentes:

![Diagrama componentes](https://i.imgur.com/1fh3Gh0.png)

###Descripción:

Vemos que ahora el **servidor** puede tener muchos **clientes** conectados a un mismo **Game**, y ahora los componentes **Game** son un módulo aparte, que se valen del **Engine** para lograr su funcionalidad.

* **Client:** Es el responsable de lograr entablar una conexión con el **servidor** y brindarle al usuario de respuestas a sus acciones.

* **Server:** Es quien recibe las conexiones y logra la comunicación entre el **Game** y el **cliente**.

* **Game:** Aquí es donde se define comportamiento utilizando objetos del **Engine** para tal fin.

* **Engine:** Brinda mucha funcionalidad para ser utilizada en la creación de juegos.