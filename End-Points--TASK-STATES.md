# Diagrama de estados

1 Request--> 2 InProgress --> 3 Finalice --> 4 Reclamation

Cuando un usuario crea una tarea se pone en estado -->  "Request". <br />
El resto de usuario pueden empezar a solicitar resolver la tarea. <br />
El usuario creador empieza a confirmar quien puede resolver la tarea. <br />
De los aceptados el primero en empezar a resolverla se la "queda". <br />
Tendra 30sec-1min para cancelar, en ese momento se realiza el cobro. <br />
Luego tendra ¿1 día? para resovler la tarea si no lo logra sera penalizado. <br />
Una vez acabada la tarea, 2 días de periodo de reclamación. <br />
Una vez finalizado el plazo se entrega el dinero.

## requestForTask

url: /tasks/requests/{idTask}

kind: POST

params: {id} --> El id de la tarea que se va a solicitar

Funcionality: 

      Solicitar una tarea que se quiere resolver. 
         1. Si devuelve 200 OK la tarea ha sido solicitada. Y estas pendiente de ser aceptado.

      No te deja solicitar una tarea cuando
         1. No existe la tarea
         2. Estado incorrecto de la tarea
         3. No estas logueado, ni has validado email, ni teléfono.


## chooseRequest

url:  /tasks/requests/{idTask}/{idUsuario}

kind: POST

params: {idTask} --> El id de la tarea que se va a solicitar.<br />
        {idUsuario} --> El id del usuario elegido para resolver la tarea.

Funcionality: 
     
      Se elige que usuario quiere que resuelva la tarea.
         1. Si devuelve 200 OK la tarea ha sido asignada correctamente.
         2. NOTA: Se puede asignar la tarea a todos los usuarios que quieras, el que empiece a resolverla antes se la queda.

      No te deja solicitar una tarea cuando
         1. No existe la tarea.
         2. Estado incorrecto de la tarea.
         3. No estas logueado, ni has validado email, ni teléfono.

## startResolve

url:  /tasks/inProgess/{idTask}

kind: POST

params: {idTask} --> El id de la tarea que se va a solicitar.
     
Funcionality: 
     
     El usuario seleccionado empieza a resolver la tarea.
         1. Si devuelve 200 OK la tarea ha sido puesta en progreso correctamente.
         2. Cambia la tarea ha estado "Finalice". 

      No te deja empezar una tarea cuando
         1. No existe la tarea.
         2. Estado incorrecto de la tarea.
         3. No estas logueado, ni has validado email, ni teléfono.
         4. No tiene dinero el usuario pagador --> ¿La tarea rechazada y penalización?

     El usuario que empieza la tarea tendrá un minuto para cancelar la tarea. 



## finalice

url:  /tasks/finalice/{idTask}

kind: POST

params: 
  1. {idTask} --> El id de la tarea que se va a finalizar.
  2. Contenido necesario para resolver una tarea.
   
Funcionality: 
     
     El usuario seleccionado empieza a resolver la tarea.
         1. Si devuelve 200 OK la tarea ha sido puesta en progreso correctamente.
         2. Cambia la tarea ha estado "InProgress". 

      No te deja empezar una tarea cuando
         1. No existe la tarea.
         2. Estado incorrecto de la tarea.
         3. No estas logueado, ni has validado email, ni teléfono.
         4. Contenido insuficiente.

     El usuario que empieza la tarea tendrá un minuto para cancelar la tarea. 




