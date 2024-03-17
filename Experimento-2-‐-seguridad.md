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

| Estilos de Arquitectura asociados al experimento| Análisis (Atributos de calidad que favorece y desfavorece)| 
|----------|----------|
| Mantenemos el estilo de arquitectura basada en microservicios y comunicación asíncrona para este experimento.   | Desfavorece los escenarios de calidad de seguridad debido a que cada microservicio se puede convertir en un vector de ataque. - Desfavorece la implementación de mecanismos de autenticación y autorización debido a que se requiere mucho más trabajo la implementación en cada microservicio. - Favorece el aislamiento de recursos comprometidos o aislados ya que este estilo permite componentes independientes y fácilmente remplazables. - Favorece la integridad de la información debido a que cada microservicio de nuestro sistema cuenta con su propia base de datos, por tanto si un recurso se ve comprometido puede evitarse que se altere el resto de información.  | 
***
### Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo

Se aplico la táctica de Seguridad Resistir ataques – separando entidades: Separando y manejando diferentes fuentes de datos y unidades de procesamiento en este caso los microservicios en diferentes espacios de ejecución (componente usuario) y diferentes
contenedores, con esto se puede aislar en caso de ataque el componente y evitar así que se
propague el daño causado por mismo.

| Hipótesis de diseño ||
|----------|----------|
| Punto de sensibilidad   | - La decisión de utilizar el componente API Gateway que se muestra en nuestra vista funcional para el control de acceso es el mayor punto de sensibilidad que deseamos probar; por que permitirá identificar si se logra controlar el acceso a los recursos de todos los microservicios de nuestro sistema haciendo frente a modelos de ataque de confidencialidad, enfocando este experimento a validar como nuestro sistema hace frente a ataques de suplantación y elevación de privilegios.- Por tanto este microservicio debe tener registro del tráfico en el sistema, corroborar accesos validando las reglas de autenticación que planteamos y apoyarse en el autenticador para asegurar la comunicación con los demás microservicios, logrando así cumplir con el requisito de calidad asociado. | 
| Historia de arquitectura asociada  | HU1 Como usuario registrado en SportApp, cuando quiero ingresar al sistema quiero que este limite la cantidad de intentos para acceder a mi cuenta para evitar que exista el riesgo de descifrar mi contraseña. Esto debe suceder 100% de las veces.  |
| Nivel de incertidumbre  | Tenemos un nivel de incertidumbre alto, sobre utilizar el componente API Gateway como puerta de entrada a nuestro sistema, por que en el diseño aun no es claro si este componente puede ser remplazado en caso de verse alterado por un intruso y si ademas puede manejar todo el tráfico no autorizado que busca corromper el sistema. - Ademas se debe mencionar que este componente centralizador será quien se va a comunicar con el autenticador y es indispensable que pueda soportar el tráfico en caso de un ataque DOS.  |
***
# Experimento 
Validación de la limitación de intentos de acceso en SportApp

### Propósito del experimento:
Analizar el sistema anteriormente diseñado para observar el comportamiento de este cuando se le ha implementado un táctica de seguridad basa en tokens para el control de accesos y esta siendo expuesta a ataques tipo Tampering donde se alteran los mensajes que buscan escalar privilegios.

### Resultados esperados:
1. El sistema debe resistirse a ataques obligando a los actores “Deportólogo” y “Deportista” a ser autenticados, identificados y autorizados para el uso de los recursos disponibles.
2. Se espera que el actor que este realizando acciones indebidas sea identificado por el sistema.
3. Se espera que los mensajes adulterados sean identificados por parte del sistema para tomar acción sobre la fuente que haya sido corrupta.
4. Se requiere que haya registro del tráfico del sistema antes de la falla, que presenten las acciones de los
usuarios para ser análizados posteriormente.


| Tácticas de Arquitectura asociadas al experimento | Descripción| 
|----------|----------|
| Táctica para detectar ataques mediante verificación de integridad de los mensajes.   | Se espera que la integración de tecnologías como JWT en nuestro sistema permita que se verifique que el tráfico entre componentes de nuestro sistema no sean alterados por intrusos. | 
| Táctica para resistencia de ataques mediante la autenticación de actores. | Se contempla que el sistema cuente con su mecanísmo de autenticación mediante el componente autenticador planteado en la vista funcional, que facilite corroborar los actores válidos de nuestro sistema.  | 
| Táctica de reacción a los ataques mediante la revocación de acceso. | Se espera que nuestro sistema tenga la capacidad de bloquear o revocar de manera definitiva acceso a actores del sistema que se muestren comprometidos ya sean usuarios como otros componentes del sistema. Tener en cuenta que esta acción puede ser manual o automática, pero el resultado es denegar al actor la comunicación. | 


### Recursos requeridos
* Flask (Python)
* Docker (Herramienta Despliegue)
* Load Generator (Herramienta Análisis)
* JSON Web Token (JWT)

### Elementos de arquitectura involucrados
* [HU1](https://github.com/a-rodriguez-c/laboratorio-sportapp/wiki/Historias-de-arquitectura-Sprint-2).
* Vista Funcional
* Modelo Funcional.


| Microservicio| Proposito| Tecnología Usada |
|--------------|----------|------------------|
| API Gateway  | Se espera que disminuya la superficie de ataque de vulnerabilidades, Toda comunicación del sistema debe autenticarse por medio de este componente y su lógica, Debe validar la comunicación por medio del componente autenticador. | Flask - JWT - Auth0 |
| Autenticador | Valida la identidad de los actores del sistema.   - Identifica intrusos o mensajes corruptos en el tráfico del sistema.  - Permite bloquear o revocar acceso de actores corruptos o intrusos en el sistema. | Flask - JWT - Auth0 |
| Eventos Seguridad | Recibe y envía las notificaciones de seguridad | Flask |
| Notificaciones | Recibe y envía las notificaciones a los usuarios | Flask |
| Monitor | Verifica la salud de cada componente | Flask |
| Usuario | Microservicio que recibe las notificaciones | Flask |
| RabbitMQ | Broker de mensajería | Erlang |
| Locust | Tests sobre varios endpoints simultáneamente y establecer la carga prevista sobre cada endpoint | Python |
| Token | Proporciona y valida tokens de acceso para autenticación | Flask |
***

# Documentacion 
### ApiGateway

La API Gateway gestiona las llamadas API y luego actúa como un proxy, recuperando recursos de las aplicaciones de back-end en nombre de la aplicación del cliente.
``````
dfrom flask import Flask, jsonify, request
from flask_sqlalchemy import SQLAlchemy
from flask_jwt_extended import create_access_token, JWTManager, decode_token
import requests
from logger import logger

app = Flask(__name__)
app.config['JWT_SECRET_KEY'] = "super-secret"

# MONITOREO DE MICRO-SERVICIOS
micros = ['localhost:8081', 'localhost:8082', 'localhost:8083', 'localhost:8084']

blacklist = set()
ips_tries = {}
``````
### ApiGateway  - Conector revocar acceso

Es un módulo/función dentro del componente que permite revocar acceso de actores del sistema.
``````

def blacklisted(ip, reason):
    if ip in blacklist:
        if reason == 'excessive_tries':
            logger.error(f'cliente IP: {ip} - bloqueado por exceso de intentos de acceso no autorizados')
        if reason == 'escalation_privileges':
            logger.error(f'cliente IP: {ip} - bloqueado por intento de escalación de privilegios')
        return True
    return False


def excessive_tries(ip):
    if ip in ips_tries:
        ips_tries[ip] += 1
    if ip not in ips_tries:
        ips_tries[ip] = 1
    if ips_tries[ip] > 5:
        blacklist.add(ip)
        logger.error(f'cliente IP: {ip} - bloqueado por exceso de intentos de acceso no autorizados')
        return True
    return False


def get_user_role(username):
    try:
        resp = requests.get(f'http://127.0.0.1:5000/users/{username}')
        if resp.status_code == 200:
            user_json = resp.json()
            return user_json['role']
        else:
            logger.error(f'Error al obtener el rol del usuario: {resp.status_code} - {resp.text}')
            return None
    except Exception as e:
        logger.warning(f'Error al obtener el rol del usuario: {e}')
        return None

``````
### ApiGateway  - Conector de autenticación
Es un módulo/función dentro del componente Autenticador que permite validar la identidad de los actores del sistema.
``````

def middleware_authentication():
    logger.info("middleware_authentication")
    token = request.headers.get('Authorization')
    ip_address = request.remote_addr

    if blacklisted(ip_address, 'excessive_tries'):
        return jsonify({"mensaje": "usuario no autorizado"}), 403

    if token is None:
        return jsonify({"mensaje": "usuario no identificado"}), 401
    try:
        token_decoded = decode_token(token[7:])

        if token_decoded['role'] != 'admin' and token_decoded['role'] != 'user':
            blacklist.add(ip_address)
            return jsonify({"mensaje": "usuario no autorizado"}), 403

    except Exception as e:
        if e == 'Signature has expired':
            return jsonify({"mensaje": "token expirado"}), 401

        if excessive_tries(ip_address):
            return jsonify({"mensaje": "usuario no autorizado"}), 403

        logger.warning(f'cliente IP: {ip_address} - error al decodificar token: {e}')
        return jsonify({"mensaje": "usuario no autorizado"}), 403
``````
### ApiGateway  - Conector lógico de routing
Es un módulo/función dentro del componente del API Gateway que permite enrutar el tráfico después de validar su identidad por medio del JWT y del autenticador

``````

def middleware_authorization():
    logger.info("middleware_authorization")
    token = request.headers.get('Authorization')
    ip_address = request.remote_addr

    try:
        token_decoded = decode_token(token[7:])
        role = get_user_role(token_decoded['user'])
        if role is None:
            logger.error(f'cliente IP: {ip_address} - error al obtener el rol del usuario')
            return jsonify({"mensaje": "usuario no autorizado"}), 403

        if role != token_decoded['role']:
            if blacklisted(ip_address, 'escalation_privileges'):
                return jsonify({"mensaje": "usuario no autorizado"}), 403

            blacklist.add(ip_address)
            logger.error(f'cliente IP: {ip_address} - bloqueado por intento de escalación de privilegios')
            return jsonify({"mensaje": "usuario no autorizado"}), 403

    except Exception as e:
        if e == 'Signature has expired':
            return jsonify({"mensaje": "token expirado"}), 401

        logger.warning(f'cliente IP: {ip_address} - error al validar autorización de usuario: {e}')
        return jsonify({"mensaje": "usuario no autorizado"}), 403


app.before_request(middleware_authentication)
app.before_request(middleware_authorization)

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
    jwt = JWTManager(app)
    app.run(port=5004)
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



