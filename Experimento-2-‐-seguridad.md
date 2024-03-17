# Integrantes:

| Integrante | Email | Usuario de Github 
|----------|----------|----------|
| Javier Acevedo   | ja.acevedob1@uniandes.edu.co  | Javier-andres-dev
| John Anderson rodriguez | ja.rodriguezc12@uniandes.edu.co  | a-rodriguez-c
| Yojan Stiben Hungria   | ys.hungria@uniandes.edu.co  | yshungria-uniandes
| Andrés Rivera   | ja.riverara12@uniandes.edu.co  | Rivand-Jey
| juan david ardila cruz  | jd.ardila12@uniandes.edu.co  | jdardila12

***
# Arquitectura Base 
### Vista de despliegue
![image](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/142359247/373078a4-0a6d-4d00-8627-56cb8c7bfade)


### Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo

Se aplico la táctica de Seguridad Resistir ataques – separando entidades: Separando y manejando diferentes fuentes de datos y unidades de procesamiento en este caso los microservicios en diferentes espacios de ejecución (componente usuario) y diferentes
contenedores, con esto se puede aislar en caso de ataque el componente y evitar así que se
propague el daño causado por mismo.
***
# Experimento 
Validación de la limitación de intentos de acceso en SportApp

### Propósito del experimento:
El propósito de este experimento es verificar la efectividad de la limitación de intentos de acceso en SportApp para los usuarios registrados. Se busca garantizar que el sistema limite correctamente la cantidad de intentos de acceso a las cuentas de usuario, evitando así el riesgo de descifrar contraseñas. Este experimento se enfocará en validar que la limitación de intentos de acceso ocurra de manera consistente en el 100% de los casos.

### Resultados esperados:
1. Se espera que el sistema limite la cantidad de intentos de acceso para cada cuenta de usuario registrada.
2. La limitación de intentos de acceso debe ocurrir de manera efectiva en el 100% de los casos.
3. Los usuarios deben recibir una notificación o mensaje de error cuando alcancen el límite de intentos de acceso.
4. El sistema debe mantener la integridad y la confidencialidad de las contraseñas y los datos de los usuarios durante el proceso de limitación de intentos de acceso.
5. Se debe registrar adecuadamente cada intento de acceso, incluso aquellos que sean bloqueados debido a la limitación de intentos.
### Recursos requeridos
* Flask (Python)
* RabbitMQ (Broker)
* Docker (Herramienta Despliegue)
* Load Generator (Herramienta Análisis)
### Elementos de arquitectura involucrados
* ASR-01.
* Vista Funcional
* Modelo Funcional.
* Se desea probar el diseño basado en microservicios como mayor punto de sensibilidad y la comunicación asíncrona con el uso del broker

| Microservicio| Proposito| Tecnología Usada |
|--------------|----------|------------------|
| API Gateway  | Gestiona la interacción los eventos generados | Flask |
| Eventos Naturales | Recibe y envía las notificaciones naturales | Flask |
| Eventos Seguridad | Recibe y envía las notificaciones de seguridad | Flask |
| Notificaciones | Recibe y envía las notificaciones a los usuarios | Flask |
| Monitor | Verifica la salud de cada componente | Flask |
| Usuario | Microservicio que recibe las notificaciones | Flask |
| RabbitMQ | Broker de mensajería | Erlang |
| Locust | Tests sobre varios endpoints simultáneamente y establecer la carga prevista sobre cada endpoint | Python |
| Token | Proporciona y valida tokens de acceso para autenticación | Flask |
***
# Documentacion 
### Componente Monitor 
Se ha desarrollado y puesto en funcionamiento un componente que monitorea los mensajes emitidos por cada microservicio cada cinco segundos para evaluar su estado de salud.
``````
`def monitor(micro):`
    `while True:`
        `try:`
            `url_micro_seguridad = f'http://{micro}/ping'`
            `response = requests.get(url_micro_seguridad)`
            `print(f'{micro} {response.text}')`
        `except requests.exceptions.RequestException as e:`
            `print(f'{micro} no disponible')`
        `time.sleep(5)`
`def health_check(micros):`
    `for micro in micros:`
        `thread = threading.Thread(target=monitor, args=(micro,))`
        `thread.daemon = True`
        `thread.start()`
``````
### Estado de salud de los componentes a travez del ping realizado 

![WhatsApp Image 2024-02-25 at 10 03 19 PM](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/9e5c8eda-9c18-4d74-bde7-f19f88383677)

### Componente  API Gateway
Una API Gateway es el gestor que acepta todas las llamadas API y luego actúa como un proxy, recuperando recursos de las aplicaciones de back-end en nombre de la aplicación del cliente.
``````
app = Flask(__name__)

# MONITOREO DE MICRO-SERVICIOS
micros = ['localhost:8081', 'localhost:8082', 'localhost:8083', 'localhost:8084']
# micros = ['micro-seguridad:5000', 'micro-naturales:5000', 'micro-notificaciones:5000', 'micro-usuarios:5000']
health_check(micros)

@app.route('/ping')
def health_check():
    return "ok"

@app.route('/seguridad')
def micro_seguridad():
    try:
        return requests.get('http://micro-seguridad:5000/').text
    except requests.exceptions.RequestException as e:
        return "micro-seguridad:5000 is down"

@app.route('/naturales')
def micro_naturales():
    try:
        return requests.get('http://micro-naturales:5000/').text
    except requests.exceptions.RequestException as e:
        return "micro-naturales:5000 is down"


@app.route('/notificaciones')
def micro_notificaciones():
    try:
        return requests.get('http://micro-notificaciones:5000/').text
    except requests.exceptions.RequestException as e:
        return "micro-notificaciones:5000 is down"
@app.route('/usuarios')
def micro_usuarios():
    try:
        return requests.get('http://micro-usuarios:5000/').text
    except requests.exceptions.RequestException as e:
        return "micro-usuarios:5000 is down"

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0', port=5004)
``````
### Implementacion de RabbitMQ
Comunicación asíncrona utilizando RabbitMQ: Se ha implementado un sistema de comunicación asíncrona utilizando RabbitMQ, lo que permite la transmisión eficiente de mensajes entre los microservicios

![WhatsApp Image 2024-02-25 at 10 03 56 PM](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/717def10-2b7a-49ce-b507-8871d4d1fcb5)
![WhatsApp Image 2024-02-25 at 10 04 48 PM](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/9ae640c9-3133-4b13-b8a9-5244fe9cd156)

### Implementacion de los servicios 
Se ha trabajado en el desarrollo de microservicios como parte del laboratorio de arquitectura.
![image](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/3b985dda-49fe-405e-8af4-3715757d59d4)


### Componentes  Microservicios Eventos Naturales, Eventos seguridad, Notificaciones, Usuarios
``````
app = Flask(__name__)

# Conexión a Redis
cache = redis.Redis(host='redis', port=6379)
# Función para establecer conexión con RabbitMQ
def conectar_rabbitmq():
    while True:
        try:
            connection = pika.BlockingConnection(pika.ConnectionParameters('rabbitmq'))
            return connection
        except pika.exceptions.AMQPConnectionError:
            print("Error de conexión con RabbitMQ. Reintentando en 5 segundos...")
            time.sleep(5)
# Conexión a RabbitMQ
connection = conectar_rabbitmq()
channel = connection.channel()
channel.exchange_declare(exchange='events', exchange_type='topic')
@app.route('/eventos-naturales', methods=['POST'])
def eventos_naturales():
    data = request.get_json()
    # Procesar el evento
    event_data = {
        'event_type': data['event_type'],
        'location': data['location'],
        'severity': data['severity'],
    }
    # Almacenar el evento en Redis
    cache.rpush('eventos_naturales', json.dumps(event_data))
    # Publicar el evento en RabbitMQ
    channel.basic_publish(exchange='events', routing_key='naturales', body=json.dumps(event_data))
    return jsonify({'message': 'Evento publicado'}), 200
@app.route('/eventos-naturales', methods=['GET'])
def get_eventos_naturales():
    events = []
    for event in cache.lrange('eventos_naturales', 0, -1):
        events.append(json.loads(event.decode('utf-8')))
    return jsonify(events), 200

# Función para procesar eventos recibidos de RabbitMQ
def callback(ch, method, properties, body):
    event_data = json.loads(body)
    # Procesar el evento recibido
    print("Evento recibido:", event_data)
# Configurar RabbitMQ para leer eventos
channel.queue_declare(queue='eventos_naturales_queue')
channel.queue_bind(exchange='events', queue='eventos_naturales_queue', routing_key='naturales')
channel.basic_consume(queue='eventos_naturales_queue', on_message_callback=callback, auto_ack=True)
@app.route('/', methods=['GET'])
def index():
    return 'Servicio de eventos naturales'

@app.route('/ping', methods=['GET'])
def ping():
    return 'ok'

if __name__ == '__main__':
    app.run(debug=True, host='0.0.0.0')
``````
***
## Pruebas y resultados 
Para la validacion de la hipotesis de la arquitectura de microservicios realizada se implemento la herramienta Load Generator el cual es un sistema que se utiliza para simular la carga para realizar pruebas de rendimiento. 

Se realizaron pruebas que fueron de 1 a 10.000 peticiones y se lograron los siguientes resultados 

### Desafíos de escalabilidad
Se ha identificado un desafío en la escalabilidad del sistema, ya que no se lograron los resultados esperados en términos de rendimiento bajo cargas de trabajo elevadas.

### Fallas de conexión
Se han experimentado fallas de conexión debido a la capacidad limitada del sistema, lo que ha llevado a un porcentaje de fallos cercano al 10%.

Intentamos simular hasta 10,000 usuarios simultáneos, pero no alcanzamos los 600,000 eventos por segundo que esperábamos. Lo cual indica que nuestro Sistema  no está escalando como esperábamos en el entorno de laboratorio.
![WhatsApp Image 2024-02-25 at 8 52 10 PM](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/ce1d9065-4c57-425f-82e5-650f7abc6f89)

![WhatsApp Image 2024-02-25 at 8 51 58 PM](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/9e828e3e-6508-445f-862a-e9bfa1dc59a9)

![WhatsApp Image 2024-02-25 at 7 58 53 PM](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/1c2e8f98-7338-4541-a71e-e534763df3bc)

![WhatsApp Image 2024-02-25 at 8 02 28 PM](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/76446e50-835f-44d3-befe-360e0a9d972d)

### Análisis del Sistema con táctica de seguridad basada en Tocken

Durante el experimento se obtuvieron los siguientes resultados: 

![image](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/142359247/5b526059-2c6a-4a26-9f8a-13840749b267)
En el laboratorio se ha añadido una capa adicional de autorización y autenticación al servicio de API Gateway. Este proceso incluyó la creación de una lista de usuarios, que abarca tanto deportólogos como deportistas, y la implementación de un sistema de inicio de sesión que genera tokens JWT según las especificaciones previamente establecidas en Historia de Usuatio. Se ha destacado una estrategia para enfrentar posibles ataques, que consiste en identificar a los actores del sistema; aquellos usuarios que no posean un token válido recibirán un mensaje de autorización. Para simular el acceso de usuarios registrados, se empleó la herramienta Locust, la cual permitió registrar las actividades de los usuarios en los registros del sistema. Asimismo, se ha propuesto una táctica para detectar posibles ataques mediante la verificación de la integridad de los mensajes, utilizando JWT como mecanismo de autenticación. Por último, se realizó una evaluación de la firma del token, incluyendo intentos deliberados de modificar el rol dentro del token, con el objetivo de evaluar la capacidad del sistema para resistir intentos de escalado de privilegios.

 
![image](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/142359247/bb9c5c25-9d5c-4273-b17d-b4687a44f53e)

Se lleva a cabo un ejercicio de tampering con el propósito de examinar la respuesta del sistema ante la alteración de la integridad de los mensajes. Se emplea un token de usuario falso, suponiendo que un hacker ha obtenido el token pero no la firma válida. Se intenta modificar el rol del usuario en el token para simular un intento de escalado de privilegios. No obstante, al intentar ejecutar una acción con el token modificado, el sistema bloquea al usuario y registra el intento fallido en los registros. Posteriormente, se repite el mismo proceso de tampering utilizando un token válido, asumiendo que el hacker ha obtenido la clave secreta para la firma del token. A pesar de que el token cuenta con una firma válida, el sistema sigue bloqueando el intento de escalado de privilegios y registra la acción fallida en los registros. Este ejercicio ilustra cómo el sistema implementa estrategias de seguridad para resistir a los ataques, incluso cuando se intenta manipular los tokens de manera maliciosa.

![image](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/142359247/99315b06-256b-4461-a63d-b1853c3e36a6)
![image](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/142359247/eb75ee7a-e2a8-4b43-af58-ff42d0f77981)

Se presentan imágenes que evidencian usuarios bloqueados debido a fallos en el proceso de autenticación, lo cual confirma la efectividad del experimento realizado. Estas imágenes reflejan el correcto funcionamiento de las medidas de seguridad implementadas, mostrando cómo el sistema responde adecuadamente ante intentos de acceso no autorizados o manipulaciones maliciosas. La visualización de usuarios bloqueados proporciona una validación visual adicional de la robustez del sistema frente a potenciales amenazas y resalta la importancia de implementar estrategias de seguridad efectivas en entornos informáticos.

***
### Video demostracion de experimento 
[Video de Experimento] https://www.youtube.com/watch?v=Wnk1_HzoCAw 

### Documento 

[Cuaderno de trabajo 1 - semana 8 (1).pptx](https://github.com/a-rodriguez-c/laboratorio-sportapp/files/14625771/Cuaderno.de.trabajo.1.-.semana.8.1.pptx)

***
## Conclusiones del Experimento de Seguridad

1. **Efectividad de la táctica de seguridad basada en Token**: El experimento demuestra que la implementación de una táctica de seguridad basada en tokens ha fortalecido el sistema, resistiendo con éxito los ataques de tipo Tampering. Esto sugiere que la estrategia de autenticación mediante tokens JWT es efectiva para controlar el acceso al sistema y protegerlo contra intentos de manipulación maliciosa.

2. **Importancia del componente API Gateway**: El componente API Gateway juega un papel crucial en la arquitectura del sistema, ya que actúa como la puerta de entrada al sistema. La implementación de lógica de autenticación en el API Gateway ha demostrado ser efectiva para controlar el acceso a los microservicios y detectar actividades sospechosas, como los ataques de suplantación de identidad.

3. **Utilidad de herramientas de análisis y evaluación**: El uso de herramientas como Locust y JWT_Tool ha sido fundamental para simular y evaluar diferentes escenarios de ataque. Estas herramientas permiten detectar vulnerabilidades en el sistema y verificar la efectividad de las medidas de seguridad implementadas.

4. **Necesidad de mantener la integridad del sistema**: Los resultados del experimento resaltan la importancia de mantener la integridad del sistema frente a posibles ataques. La detección y bloqueo de intentos de manipulación de tokens, incluso cuando estos tienen una firma válida, demuestra la robustez del sistema en la protección de la seguridad y la privacidad de los usuarios.

5. **Recomendaciones para futuros diseños**: Basado en los resultados obtenidos, se pueden sugerir algunas recomendaciones para futuros diseños de sistemas de seguridad, como la implementación de capas adicionales de autenticación y autorización, así como la utilización de herramientas de análisis para evaluar continuamente la seguridad del sistema.




