## Arquitectura del proyecto

### Diagrama Contexto

![digrama contexto drawio](https://github.com/DSalamanca94/MISW-4204-DesarrolloNube/assets/124503862/741b80de-825c-4523-8764-56e7cfec6323)

### Diagrama funcional

![ArquitecturaWeb](https://github.com/DSalamanca94/MISW-4204-DesarrolloNube/assets/124537880/44dcd7d8-486c-420a-9539-25d44eddc0da)

### Diagrama Auto-scaling (componentes)
<img width="431" alt="11" src="https://github.com/DSalamanca94/MISW-4204-DesarrolloNube/assets/124537880/d43b64aa-776d-4962-8558-26f1c1c3c9a2">

### Diagrama Auto-scaling (despliegue)
<img width="476" alt="22" src="https://github.com/DSalamanca94/MISW-4204-DesarrolloNube/assets/124537880/2542308a-e612-4fe4-85ff-01828d2036c8">

### Diagrama Auto-scaling - Pub/Sub (despliegue) 
<img width="366" alt="Captura de pantalla 2023-11-19 201824" src="https://github.com/DSalamanca94/MISW-4204-DesarrolloNube/assets/124537880/f816e80e-8da6-4131-869d-5566770a9208">

### Diagrama Auto-scaling - Pub/Sub - Cloud Run (despliegue) 
<img width="394" alt="Captura de pantalla 2023-12-01 195039" src="https://github.com/DSalamanca94/MISW-4204-DesarrolloNube/assets/124537880/754338cd-183e-471a-a517-21570275af0a">
 
### Informacion de la Arquitectura

Para la arquitectura de la solución se dispuso de un modelo de servicios que centra las solicitudes a través del uso de un API. 
- El aplicativo es recibe solicitudes de registro que son procesadas y almacenadas por un gestor de usuarios
- Permite el login a través del uso de credenciales y devuelve un token de seguridad para identificar al usuario dentro del sistema
- Recibe solicitudes de transformación de archivos las cuales son almacenadas y llevadas a una cola de procesos para su transformación correspondiente.
- Es capaz de procesar solicitudes de status para devolver links de descargas de los archivos previamente cargados o procesados, además de mostrar el estado del proceso.

La arquitectura busca beneficiar la escalabilidad permitiéndole al sistema trabajar de forma síncrona en la transformación de procesos por medio de la cola de tareas

### Tecnologias Empleadas
* Python
* Postmant
* Docker


### Librerias
* amqp==5.1.1
* aniso8601==9.0.1
* APScheduler==3.10.4
* async-timeout==4.0.3
* billiard==4.1.0
* blinker==1.6.3
* **celery**==5.3.4
* click==8.1.7
* click-didyoumean==0.3.0
* click-plugins==1.1.1
* click-repl==0.3.0
* colorama==0.4.6
* **ffmpeg-python**==0.2.0
* **Flask**==2.3.3
* Flask-APScheduler==1.13.0
* Flask-Cors==4.0.0
* **Flask-JWT-Extended**==4.5.3
* **Flask-RESTful**==0.3.10
* **Flask-SQLAlchemy**==3.1.1
* future==0.18.3
* greenlet==3.0.0
* install==1.3.5
* itsdangerous==2.1.2
* Jinja2==3.1.2
* kombu==5.3.2
* MarkupSafe==2.1.3
* marshmallow==3.20.1
* marshmallow-sqlalchemy==0.29.0
* packaging==23.2
* prompt-toolkit==3.0.39
* PyJWT==2.8.0
* python-dateutil==2.8.2
* pytz==2023.3.post1
* redis==5.0.1
* six==1.16.0
* **SQLAlchemy**==2.0.22
* typing_extensions==4.8.0
* tzdata==2023.3
* tzlocal==5.1
* vine==5.0.0
* wcwidth==0.2.8
* Werkzeug==3.0.0

### Blockers

* Uso de Redis en un mismo contenedor de Docker.
* Uso de Colas de Mensaje.
* Creacion de Microservicios que esten sincronizados.

### Siguientes Pasos

* Implementar el servicio de conversion.
* Conectar los ervicios para que esten comunicdos.

