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

