# Diagrama de estados

1 Request--> 2.Assigned --> 3 InProgress --> 4 Finalice --> 5 Reclamation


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
         2. Cambia la tarea ha estado "Assigned". 

      No te deja solicitar una tarea cuando
         1. No existe la tarea.
         2. Estado incorrecto de la tarea.
         3. No estas logueado, ni has validado email, ni teléfono.






