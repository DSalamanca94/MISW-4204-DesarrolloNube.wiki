## Arquitectura del proyecto

### Diagrama Contexto

![digrama contexto drawio](https://github.com/DSalamanca94/MISW-4204-DesarrolloNube/assets/124503862/741b80de-825c-4523-8764-56e7cfec6323)

### Diagrama funcional

![ArquitecturaWeb](https://github.com/DSalamanca94/MISW-4204-DesarrolloNube/assets/124537880/44dcd7d8-486c-420a-9539-25d44eddc0da)

### Informacion de la Arquitectura

Para la arquitectura de la solución se dispuso de un modelo de servicios que centra las solicitudes a través del uso de un API. 
- El aplicativo es recibe solicitudes de registro que son procesadas y almacenadas por un gestor de usuarios
- Permite el login a través del uso de credenciales y devuelve un token de seguridad para identificar al usuario dentro del sistema
- Recibe solicitudes de transformación de archivos las cuales son almacenadas y llevadas a una cola de procesos para su transformación correspondiente.
- Es capaz de procesar solicitudes de status para devolver links de descargas de los archivos previamente cargados o procesados, además de mostrar el estado del proceso.

La arquitectura busca beneficiar la escalabilidad permitiéndole al sistema trabajar de forma síncrona en la transformación de procesos por medio de la cola de tareas
