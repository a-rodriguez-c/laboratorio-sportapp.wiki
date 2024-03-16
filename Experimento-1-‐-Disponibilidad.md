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
![image](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/7fbd305b-5e42-411a-840f-ee64caff846d)
### Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo
Al tener un numero impar de servicios que se ejecuten en paralelo, estos estarán conectados con un validador el cual identifica potenciales fallas en el sistema. Al ser una funcionalidad tan crítica como lo es notificar al usuario con sobre su integridad física, este debe tener nodos de ejecución funcionado en paralelo para tener respaldo y entregar la información al usuario sin fallas. Se reduce el acoplamiento entre los componentes.

***
# Experimento 
### Propósito del experimento
Validar la arquitectura de la solución propuesta sobre el [ASR-01](https://github.com/Javier-andres-dev/Arquitectura_Agil_Grupo23/issues/16) verificando que la disponibilidad del sistema se mantiene sobre los límites  stablecidos, enfocando el análisis sobre la decisión de utilizar una comunicación asíncrona y observando como esta decisión puede alterar los resultados esperados de disponibilidad sobre este diseño.
### Resultados esperados
* Se espera que el diseño facilite la escalabilidad para ello el experimento debe mostrar cómo se puede escalar de forma horizontal los componentes diseñados.
* Se requiere que la escalabilidad del sistema no altere la funcionalidad, por tanto, los resultados de los comandos y consultas deben ser los mismos antes y después de escalar cualquiera de los componentes.
* Se espera que el sistema pueda remplazar un componente que este entregando resultados erróneos, en un tiempo no mayor a los 600 milisegundos.
* Se desea que los tiempos de respuesta de nuestro sistema a los comandos y/o consultas ejecutadas no superen los 5 segundos.
* Se desea que el MTBF (tiempo medio entre fallas) para una concurrencia de 10.000 usuarios sea inferior a 5 horas.
* Se desea que el MTTR (tiempo medio de reparación) para una concurrencia de 10.000 no supere los 600 milisegundos.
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

| Microservicio| Proposito| Tecnología Usada
|----------|----------|----------|
| API Gateway   | Gestiona la interaccion los eventos generados  | Flask
| Eventos Naturales   | Recibe y envia las notificaciones naturales  | Flask
| Eventos Seguridad| Recibe y envia las notificaciones seguridad | Flask
| Notificaciones   | Recibe y envia las notificaciones a los usuarios | Flask
| Monitor | Verifica la salud de cada componente   | Flask
| Usuario | Microservicios que recibe las notificaciones   | Flask
| RabbitMQ, | Broker de mensajería   | Erlang
| Locust | Tests sobre varios endpoints simultaneamente y establecer la carga prevista sobre cada endpoint   | Python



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
***
### Video demostracion de experimento 
[Video de Experimento](https://www.loom.com/share/6f1ce9261e304df2a04282409c9db71e?sid=9d092253-5f3f-428b-9628-fdc898c56fb0) 

### Documento 

[Experimentacion -Semana 5.pptx](https://github.com/a-rodriguez-c/laboratorio-sportapp/files/14399409/Experimentacion.-Semana.5.pptx)

***

## Conclusiones 

### Confirmación de la hipótesis de diseño
La hipótesis de diseño no fue confirmada, ya que el sistema no logró alcanzar los 600,000 eventos por segundo esperados bajo la carga simulada de 10,000 usuarios simultáneos. Porque nuestro sistema al menos en el laboratorio no está escalando como quisiéramos. También algunas fallas se han ido presentando en cuanto a conexión debido precisamente porque el sistema no escala, entonces ya vemos que el porcentaje de fallas se acerca al 10%, sin embargo, para no escalar tanto el porcentaje de fallas es bastante bajo y se logró ver en cada uno de los eventos que se iban generando.

### Explicación de las decisiones de arquitectura favorables al resultado
No se mencionan explícitamente decisiones de arquitectura que hayan contribuido a la confirmación de la hipótesis. Sin embargo, podrían haberse tomado medidas como la implementación de microservicios y la utilización de RabbitMQ para la comunicación asíncrona, que en teoría deberían haber favorecido la escalabilidad del sistema. Sin embargo, en este caso, parece que estas decisiones no fueron suficientes para alcanzar los objetivos de rendimiento.

### Explicación de los resultados no favorables y cambios propuestos en el diseño
Los resultados no favorables podrían deberse a limitaciones en la arquitectura del sistema o a factores externos como la capacidad de los recursos subyacentes (por ejemplo, la capacidad de procesamiento y memoria del hardware). Para mejorar el diseño y abordar estos problemas, podrían considerarse las siguientes modificaciones:

### Optimización de los microservicios
Revisar y optimizar el código de los microservicios para mejorar su eficiencia y rendimiento.
Escalado horizontal: Implementar estrategias de escalado horizontal para distribuir la carga de trabajo entre múltiples instancias de los microservicios, lo que podría mejorar la capacidad del sistema para manejar cargas de trabajo más pesadas.

### Mejora de la infraestructura subyacente
Actualizar o mejorar la infraestructura subyacente, como aumentar la capacidad de procesamiento, la memoria o el ancho de banda de la red, para permitir un mejor rendimiento del sistema.

### Optimización de RabbitMQ
Revisar la configuración y la implementación de RabbitMQ para garantizar un rendimiento óptimo y minimizar la latencia en la comunicación entre los microservicios.

### Pruebas adicionales y ajustes iterativos
Realizar más pruebas bajo diferentes condiciones de carga y ajustar iterativamente el diseño y la configuración del sistema en función de los resultados obtenidos.



