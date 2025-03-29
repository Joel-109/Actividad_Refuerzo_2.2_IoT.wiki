# Entendimiento del Diseño

## Problemática:
La entidad escogida para la realización del proyecto corresponde a un McDonald’s, donde se identificó una necesidad de automatización en la atención al cliente en el momento en el que se realiza el pedido, debido a que el alto flujo de personas en el restaurante puede influir el tiempo de espera en fila para solicitar su pedido.

## Sistema IoT:
En lo que concierne al sistema IoT que se va a desarrollar, a continuación se resumen los componentes, junto con sus respectivas funciones en el diseño planteado. 
- Botón pulsador: Indica la presencia del usuario en una mesa.
- Micrófono: Permite la captura de la orden del usuario por voz.
- Pantalla LED de 7 pulgadas: Es controlada por el empleado de servicio al cliente en caja, su función es facilitar la visualización de los pedidos de los usuarios.
- Raspberry pi: Actúa como el eje de comunicación central entre la adquisición de las órdenes del cliente de manera remota, el sistema de monitoreo de las ordenes y el sistema de Inteligencia Artificial para el procesamiento del lenguaje y creación de ordenes.
- Servidores en Nube IA: Son los encargados de transformar la información adquirida del usuario (voz) en lenguaje natural y creación de pedidos. 
- Esp32 (WROOM-32): Es un microcontrolador que permitirá establecer sensores, actuadores y una conexión con la raspberry pi en las mesas del restaurante.

De esta manera, la distribución de los componentes en el sistema se adecuará de la siguiente forma:

- Mesas: Cada mesa poseerá un micrófono, un botón pulsador y una bocina, que serán manipulados por una esp32.
- Servicio en Caja: En las cajas de servicio del restaurante se encontrará la pantalla led y una raspberry pi.
- Nube: En este lugar se ubican los servidores de procesamiento de lenguaje natural y generación de pedidos.

En cuanto a la justificación de la distribución de los pedidos, se identificó la necesidad de un sistema embebido que tuviera la capacidad de recibir señales, tales como la voz y la presencia del usuario, para la solicitud de pedidos de manera remota. De este modo, la esp32 resultó efectiva, debido a que contiene las características necesarias para la percepción de dichas señales y su costo es bajo al ser un microcontrolador de gama media, facilitando el diseño al considerar una adquisición de información de forma independiente , es decir, una esp32 con sus respectivos actuadores y sensores por mesa.

Por otra parte, la implementación de la raspberry pi habilita el uso de una pantalla led, la creación de un servidor web, la comunicación con otros microcontroladores de forma remota y la conexión con servidores en la nube, dando la posibilidad de incluir conexiones con servicios de Inteligencia Artificial, como el procesamiento de lenguaje natural. En este orden de ideas, se encuentra una raspberry pi y una pantalla led por caja, debido a que el empleado necesitará monitorear las órdenes solicitadas por los usuarios.

## Ecosistema IoT:
En lo que respecta al ecosistema IoT de la solución propuesta, se localizan los siguientes módulos:

**Sistema Embebido:** La esp32 será la encargada de procesar la información adquirida y transmitirla de manera inalámbrica a la raspberry pi, la que redirigirá la información a la nube .

**Módulo Sensorial:** En este apartado se encuentran los micrófonos y botones, que permiten capturar la presencia del usuario en una mesa, junto con la orden que desea por voz.
Módulo de Actuación: Dada la confirmación de una orden por medio de la raspberry pi , la esp32 utilizará la bocina para transmitir al usuario una señal auditiva, que corresponderá a un ticket de pago, con el fin de hacer que se dirija a la caja.

**Sistema Monitoreo:**
La pantalla led y la raspberry trabajarán de forma conjunta, para lograr la visualización de las órdenes en curso.
Sistema en Nube:
Se centra en el procesamiento del mensaje (voz) enviado de la raspberry pi, mediante la implementación de Modelos de Procesamiento de Lenguaje Natural (PLN) para la creación de ordenes.

**Topología:**
La topología identificada corresponde a la topología estrella, debido a que van a haber múltiples dispositivos terminales conectados con un enlace (inalámbrico) directo a un dispositivo intermedio, que corresponderá a la raspberry pi.


# Protocolos Internet
Protocolos de red relevantes para IoT
En IoT se utilizan distintos protocolos dadas las especificaciones de cada sistema, en muchos casos es para optimizar los recursos usados en los dispositivos embebidos, los protocolos de IoT más relevantes actualmente son:

- MQtt (Message Query Telemetry Protocol): Este es un protocolo ligero basado en publicación suscripción (pub/sub), siendo diseñado para dispositivos con recursos limitados y redes de bajo ancho de banda
- CoAP (Constrained Application Protocol): Este es un protocolo web optimizado para dispositivos con capacidades limitadas, que a diferencia de HTTP, que utiliza TCP, este utiliza UDP con el modelo solicitud respuesta.
- HTTP (Hypertext Transfer Protocol): Protocolo estándar para la web, pero no esta optimizado para reducir los recursos en dispositivos IoT, sin embargo es uno de los más utilizados, debido a su alta estandarización, y gran cantidad de librerías que lo soportan.
- AMQP (Advanced Message Queuing Protocol): Este es un protocolo robusto para mensajería a nivel empresarial, sin embargo suele ser bastante pesado para dispositivos IoT
- DDS (Data Distribution Service): protocolo de alto rendimiento para IoT industrial, pero es mucho más complejo que todos los otros protocolos, y no es tan liviano a comparación del protocolo MQTT

Por que MQTT es adecuado para nuestra aplicación.
MQTT es ideal para nuestro sistema de pedidos, en el que los dispositivos ESP32 se comunica con la raspberry pi central, esto se basa en los siguientes puntos:

- Ligereza: Su bajo consumo de recursos es perfecto para la EP32,con la memoria y el procesamiento limitado que tienen.
Modelo de publicación Suscripción: Permite que cada ESP32 publique eventos de pulsación de botones, y el raspberry Pi se suscriba para recibir notificaciones, facilitando escalabilidad, y comunicación entre los dispositivos
- Confiabilidad: Los niveles de QoS aseguran la entrega de mensajes, que son cruciales para la interacción en tiempo real entre los dispositivos y poder ajustar la confiabilidad del protocolo y el rendimiento de este.
- Comunicación Bidireccional Soporta mensajes de dispositivo a servidor y viceversa, lo que podría facilitar el control de los sensores, o mensajes de sincronización que deban ser enviados de el servidor a la ESP32

## Implementación de MQTT

- En Raspberry Pi: En la raspberry PI se planea Instalar Mosquitto, un broker MQtt de código abierto. [1]
- En ESP32: Se emplea el IDE de Arduino con la biblioteca PubSubClient para conectar el ESP32 al broker, suscribirse a temas, como la acción de presionar un botón, y este publicara eventos de pulsación de botones[2].
- En la raspberry PI como cliente: En la raspberry PI también vamos a tener un MQTT client, que va a estar subscrito al evento de pulsación de botones, y va a iniciar la conexión a través de TCP con la ESP32, el cliente que la raspberry PI va a utilizar será rumqttc [3].

## Protocolos adicionales

Para complementar el sistema, se usarán otros protocolos según las necesidades específicas:

- Transmisión de Audio: Se empleara TCP (Transmission Control Protocol) Para la transferencia de audio en tiempo real entre el ESP32 y la raspberry PI, garantizando una entrega confiable, para que no hayan pérdidas de datos y continua, para que la ESP32 pueda ir reproduciendo el audio en tiempo real. 

- Comunicación con la nube: Se utilizara HTTP para enviar audio a servicios de IA a la nube y recibir respuestas tambien de Audio, o de texto, de servidores de IA en la nube, se utiliza HTTP ya que es el protocolo que está más estandarizado, lo que lo hace fácil de utilizar e integrar con servicios de IA en la nube que soportan este protocolo

# Diseño del Componente de Conectividad

# Simulación

## Componentes Simulados

| Dispositivo en Packet Tracer | Simula en la vida real             | Función                                                        |
|------------------------------|------------------------------------|----------------------------------------------------------------|
| **IoT Server (Server-PT)**   | Raspberry Pi (procesamiento local) | Recibe solicitudes desde las tablets, procesa y reenvía a IA  |
| **Router Local (2911)**      | Módulo WiFi de la Raspberry Pi     | Conecta la Raspberry Pi al router de Internet y tablets       |
| **Access Point**             | Punto de acceso WiFi de la RPi     | Permite la conexión WiFi de las ESP32 (tablets)               |
| **TabletPC-PT**              | ESP32 (1 por mesa)                 | Simula la interacción del usuario por voz con el sistema      |
| **Router Internet (2901)**   | Internet                           | Conecta el restaurante con los servidores de IA (simulados)   |
| **AI NLP Server (Server-PT)**| Servidor de NLP en la nube         | Simula el procesamiento de lenguaje natural                   |
| **AI Response Server (Server-PT)** | Servidor de audio/respuesta    | Simula la generación de la respuesta hablada desde la IA      |



## Topología General

![Imagen Packet Tracer](https://github.com/Joel-109/Actividad_Refuerzo_2.2_IoT/blob/main/Recursos/Red_Simulada.png)



## Conexiones

- **Tablets → Access Point (WiFi)**: Representa la conexión ESP32 ↔ Raspberry Pi.
- **Access Point → Router Local**: Unión del punto de acceso con el router (módulo WiFi).
- **Router Local → IoT Server**: Conexión directa cableada.
- **Router Local → Router Internet**: Simula la salida a Internet.
- **Router Internet → Servidores IA**: Conexión a los servidores simulados de NLP y Respuesta.


## Supuestos de la Simulación

- Cada ESP32 es simulada por una Tablet conectada por WiFi.
- La lógica de IA no se simula, solo la **conectividad HTTP**.
- La Raspberry Pi está representada por tres elementos:
  - **Access Point** (WiFi local),
  - **Router Local** (módulo de red)
  - **IoT Server** (procesamiento y conexión HTTP)
- Todos los dispositivos usan IPs estáticas.
- No se simula NAT, firewall ni cifrado.
- Los servidores IA están en una red separada, simulando Internet.


## Resultados Esperados

- El IoT Server puede hacer `ping` y solicitudes HTTP exitosas a los servidores IA.
- Las tablets pueden comunicarse con el IoT Server a través de la red local.
- Se demuestra la viabilidad de comunicación entre la Raspberry Pi (IoT Server) y los servidores IA

![](https://github.com/Joel-109/Actividad_Refuerzo_2.2_IoT/blob/main/Recursos/Comunicacion_HTTP.png)



Simulación desarrollada con **Cisco Packet Tracer** para fines académicos.

# Referencias

[1. Introducción a MQTT - SparkFun Learn](https://learn.sparkfun.com/tutorials/introduction-to-mqtt/all).
[2. Publicación y Suscripción MQTT con ESP32 - Random Nerd Tutorials](https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/).
[3. rumqttc](https://github.com/bytebeamio/rumqtt/tree/main/rumqttc)
