## Integrantes:

| Integrante | Email | Usuario de Github 
|----------|----------|----------|
| Javier Acevedo   | ja.acevedob1@uniandes.edu.co  | Javier-andres-dev
| Javier Acevedo   | ja.acevedob1@uniandes.edu.co  | Javier-andres-dev
| Javier Acevedo   | ja.acevedob1@uniandes.edu.co  | Javier-andres-dev
| Javier Acevedo   | ja.acevedob1@uniandes.edu.co  | Javier-andres-dev

***
## Arquitectura Base 
### Vista de despliegue
![image](https://github.com/a-rodriguez-c/laboratorio-sportapp/assets/139194961/7fbd305b-5e42-411a-840f-ee64caff846d)
### Razonamiento sobre las principales decisiones de arquitectura tomadas en este modelo
Al tener un numero impar de servicios que se ejecuten en paralelo, estos estarán conectados con un validador el cual identifica potenciales fallas en el sistema. Al ser una funcionalidad tan crítica como lo es notificar al usuario con sobre su integridad física, este debe tener nodos de ejecución funcionado en paralelo para tener respaldo y entregar la información al usuario sin fallas. Se reduce el acoplamiento entre los componentes.

## Experimento 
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


## Documentacion 

## Pruebas y resultados 
Para la validacion de la hipotesis de la arquitectura de microservicios realizada se implemento la herramienta Load Generator el cual es un sistema que se utiliza para simular la carga para realizar pruebas de rendimiento. 

Se realizaron pruebas que fueron de 1 a 10.000 peticiones 

