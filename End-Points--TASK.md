



## getAllTask
url: /tasks

kind: GET

params: PASARLE LOS FILTROS

Funcionality:

    Obtiene todas las tareas
       1. No hace falta estar logueado.
       2. Obtener solo las tareas en estado "REQUEST"
       3. Ver como realizar los filtros.

## createTask / updateTask 
url: 

kind: POST

params: Task()

Funcionality: Si la id existe en base de datos --> Actualiza la tarea
              Si la id es nula o no existe --> Crea una nueva tarea

