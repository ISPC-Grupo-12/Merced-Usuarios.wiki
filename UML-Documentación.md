![UML_gestor_usuarios drawio](https://github.com/user-attachments/assets/88a3ab65-7f8f-4e90-b43b-8eba9821d6e4)

# Objetivo del diagrama de clases
La creacion de este diagrama tiene la intención de guiar y estructurar el modelo de POO que sera utlizado para crear un sistema de consola en python. En el se presentan diferentes clases con sus respectivos atributos, métodos y relaciones. El sistema de consola esta basado en un programa para la gestion de usuarios de la tienda de ropa Merced basados en su rol. 


## Clases y sus responsabilidades
### Menu
* Responsabilidad: actúa como interfaz entre el usuario y el sistema. Controla el flujo del programa según el tipo de usuario.
* Atributos: 
     * usuario_actual: usuario actualmente logeado.

     * gestor: instancia de Gestor_usuario, encargada de la lógica de datos.

     * validador: instancia de Validador, utilizada para validar los input del usuario. 
* Métodos:
     * mostrar_menu(opciones): muestra dinámicamente un menú según el rol.

     * menu_principal(): lógica principal del sistema.

     * menu_admin(): opciones específicas para usuarios administradores.

     * menu_estandar(): opciones específicas para usuarios estándar.

### Usuario
* Responsabilidad: representa a las personas registradas en el sistema
* Atributos:
     * id: identificador único.

     * nombre: dato personal del usuario. 

     * apellido: dato personal del usuario. 

     * email: dato de acceso del usuario. 

     * contraseña: dato de acceso del usuario, debera tener un minimo de 6 caracteres, 1 letra y 1 numero. 

     * dni: dato personal del usuario. 

     * rol: define el rol actual del usuario (admin o estándar) y por ende cuales seran sus opciones de acceso.
* Métodos:
     * es_admin(): verifica si el usuario tiene rol de administrador.

     * validar_login(email, contraseña): comprueba si las credenciales coinciden con alguna registrada.

### Gestor_usuario
* Responsabilidad: controla la gestión de datos de usuarios. Permite crear, modificar, buscar y eliminar (CRUD).
* Atributos:
     * usuarios: lista que contiene todas las instancias de Usuario.
* Métodos:
     * registrar_usuario(nombre,apellido,email,contraseña,dni): recibe todos los datos necesarios para crear un usuario con su respectiva clase.

     * login_usuario(email, contraseña): comprueba las si credenciales existen y son correctas, devuelve el usuario.

     * buscar_usuario(id): devuelve datos de un usuario específico basado en su id.

     * listar_usuarios(): devuelve un listado de todos los usuarios registrados.

     * eliminar_usuario(id): elimina a un usuario por su id.

     * modificar_datos(id, dato_opcion, dato_valor): permite actualizar algun dato del alumno a la vez (nombre, apellido, contraseña), recibe su id para localizar el cambio, el numero de la opcion elegida que son equivalentes a cada dato que se puede modificar y el nuevo valor del dato.

     * modificar_rol(id, rol): cambia el rol de un usuario.

### Validador
* Responsabilidad: realiza validaciones de input para verificar que se reciben datos con el formato esperado.
* Métodos:
     * validar_opcion(min, max): verifica que la opción ingresada esté dentro del rango válido.

     * validar_email(email): comprueba si el formato del correo es válido.

     * validar_contraseña(contraseña): valida que la contraseña tenga un minimo de 6 caracteres, 1 letra y 1 numero.

     * validar_dni(dni): verifica el formato y longitud del DNI.

     * validar_str(cadena): asegura que el campo no esté vacío ni contenga caracteres inválidos.

## Relaciones entre las clases
### Menu a Usuario: es una relación 1 a 1 donde el menu mantiene el usuario activo.
### Menu a Gestor_usuario: es una relación 1 a 1 donde el menu utiliza los métodos del Gestor.
### Menu a Validador: es una relación 1 a 1 donde el menu utiliza los metodos del validador a la hora de modificar u crear los datos.
### Gestor_usuario a Usuario: es una relación 1 a 1 o muchos donde el Gestor gestiona todos los usuarios registrados en el sistema.

# Observaciones finales
* No se crearon las clases Usuario_admin ni Usuario_estándar con una relación de herencia a la clase Usuario debido a: no presentan diferencias estructurales (comparten metodos y atributos), la implementacion del atributo **rol** que evito la extencion inecesaria de codigo ya que permite distinguir y limitar el acceso de los usuarios segun sus roles.
* La clase Usuario actúa como modelo de datos, mientras que Gestor_usuario es el controlador lógico.
* Menu representa la capa de interacción con el usuario y los metodos posibles diferirá segun el rol del usuario actual.
