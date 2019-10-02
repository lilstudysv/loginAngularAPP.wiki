## getAll
url: /tasks

kind: GET

params: PASARLE LOS FILTROS

Funcionality:

    Obtiene todas las tareas
       1. No hace falta estar logueado.
       2. Obtener solo las tareas en estado "REQUEST"
       3. Ver como realizar los filtros.

Returns: List<Task>
  
## get
url: /tasks/{idTask}

kind: GET

params: {idTask} --> Id de la tarea

Funcionality:

    Obtiene todas las tareas
       1. No hace falta estar logueado.
       2. Obtener solo la tarea si esta en estado "REQUEST"

Return: Task

## create 
url: /tasks

kind: POST

params: Task

Funcionality: 

      200 OK  --> Create new Task
      406 Not Acceptable --> When validation is not rigth

Return: The Task create

## update 
url: /tasks

kind: PUT

params: Task

Funcionality: 

       200 OK  --> Update the task
       406 Not Acceptable --> When validation is not rigth

Return: Task

## update 
url: /delete

kind: DELETE

params: Task

Funcionality: 

       200 OK  --> Delete the task
       406 Not Acceptable --> When validation is not rigth

Return: Task
