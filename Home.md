# Integrantes:

| Integrante | Email | Usuario de Github 
|----------|----------|----------|
| Javier Acevedo   | ja.acevedob1@uniandes.edu.co  | Javier-andres-dev
| John Anderson rodriguez |   | Javier-andres-dev
| Javier Acevedo   | ja.acevedob1@uniandes.edu.co  | Javier-andres-dev
| Javier Acevedo   | ja.acevedob1@uniandes.edu.co  | Javier-andres-dev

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

***
# Documentacion 
### Componente Monitor 
Se ha desarrollado y puesto en funcionamiento un componente que monitorea los mensajes emitidos por cada microservicio cada cinco segundos para evaluar su estado de salud.

![image](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/9706a945-94be-4c57-8a3a-10d4c3266bd3)
### Estado de los componentes a travez del ping realizado 

![WhatsApp Image 2024-02-25 at 10 03 19 PM](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/9e5c8eda-9c18-4d74-bde7-f19f88383677)

### Componente  API Gateway
Una API Gateway es el gestor que acepta todas las llamadas API y luego actúa como un proxy, recuperando recursos de las aplicaciones de back-end en nombre de la aplicación del cliente.

![image](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/21679e96-6b45-454e-bfce-d3da38690656)

### Implementacion de RabbitMQ
Comunicación asíncrona utilizando RabbitMQ: Se ha implementado un sistema de comunicación asíncrona utilizando RabbitMQ, lo que permite la transmisión eficiente de mensajes entre los microservicios

![WhatsApp Image 2024-02-25 at 10 03 56 PM](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/717def10-2b7a-49ce-b507-8871d4d1fcb5)
![WhatsApp Image 2024-02-25 at 10 04 48 PM](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/9ae640c9-3133-4b13-b8a9-5244fe9cd156)
````````
### Implementacion de los servicios 
Se ha trabajado en el desarrollo de microservicios como parte del laboratorio de arquitectura.
![image](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/3b985dda-49fe-405e-8af4-3715757d59d4)

### Componentes  Microservicios Eventos Naturales, Eventos seguridad, Notificaciones, Usuarios  
![image](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/6a2ca499-a977-4250-86c1-7de864191320)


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
Se desea que los tiempos de respuesta de nuestro sistema a los comandos y/o consultas ejecutadas no superen
los 5 segundos.

![WhatsApp Image 2024-02-25 at 8 02 28 PM](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/76446e50-835f-44d3-befe-360e0a9d972d)

Video demostracion de experimento [Video de Experimento](https://www.loom.com/share/6f1ce9261e304df2a04282409c9db71e?sid=9d092253-5f3f-428b-9628-fdc898c56fb0) 

