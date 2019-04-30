## updateTask
url: 

kind: POST

params: Task( 
        private Long id;
	private EnumStateTask state;
	private EnumTopicTask topic;
	private EnumKindTask kind;	
	private String title;
	private String description;
	private Double price;
	private Long creator;
	private Long resolver;)

Funcionality: Si la id existe en base de datos --> Actualiza la tarea
              Si la id es nula o no existe --> Crea una nueva tarea




## getAllTask
url: /tasks

kind: GET

params:

Funcionality:Obtiene todas las tareas


## getAllTask
url: /tasks

kind: GET

params:

Funcionality:Obtiene todas las tareas