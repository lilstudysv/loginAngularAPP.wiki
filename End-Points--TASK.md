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

      Si devuelve 200 OK  
            1. Si la id de la tarea existe en base de datos --> Actualiza la tarea
            2. Si la id es nula o no existe --> Crea una nueva tarea

Returns: Task

