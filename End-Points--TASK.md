## getAllTask
url: /tasks

kind: GET

params: PASARLE LOS FILTROS

Funcionality:

    Obtiene todas las tareas
       1. No hace falta estar logueado.
       2. Obtener solo las tareas en estado "REQUEST"
       3. Ver como realizar los filtros.

Returns: List<Task>
  
## getTask
url: /tasks/{idTask}

kind: GET

params: {idTask} --> Id de la tarea

Funcionality:

    Obtiene todas las tareas
       1. No hace falta estar logueado.
       2. Obtener solo la tarea si esta en estado "REQUEST"

Returns: Task

## createTask / updateTask 
url: 

kind: POST

params: Task

Funcionality: 

      200 OK  --> Create new Task


Return: The Task create

## updateTask 
url: 

kind: POST

params: Task

Funcionality: 

       200 OK  --> update the task

Returns: Task
