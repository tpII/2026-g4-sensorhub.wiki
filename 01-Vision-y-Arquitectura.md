# 01. Visión y Arquitectura del Proyecto

## Propósito Central

SensorHub es un proyecto experimental que busca conectar dos mundos tecnologicamente muy diferentes:

1. **La computación física y el Internet de las Cosas (IoT):** Microcontroladores de bajo consumo, sensores analógicos y digitales, buses asíncronos y protocolos de red de borde.
2. **Los Modelos de Lenguaje (LLM) y Agentes Inteligentes:** Sistemas de razonamiento en lenguaje natural capaces de interpretar intenciones humanas, sintetizar información compleja y tomar decisiones contextuales.

Para que un modelo de lenguaje pueda operar sobre un hogar, laboratorio o industria, requiere una interfaz estandarizada, determinística y segura. Esa interfaz es el **Model Context Protocol (MCP)**.

---

## Principios Rectores de Arquitectura

Algunas premisas para el desarrollo del proyecto, particularmente en el stack Firmware <--> MQTT <--> TSDB:

### 1. Desacoplamiento de los sensores

Los microcontroladores solo interactúan con tópicos estandarizados en el broker MQTT. Si el servidor MCP o el modelo de lenguaje están apagados, los sensores continúan midiendo y registrando en la base de datos sin afectación.

### 2. Fuente Única de Verdad (Single Source of Truth)

La identidad y la clase funcional de un dispositivo residiran exclusivamente en la estructura del tópico MQTT por ejemplo: (`raiz/<device_type>/<device_id>/<canal>`). Los cuerpos de mensaje seran en formato JSON y contendran la informacion propiamente de cada sensor.

### 3. Broker Efímero vs. Persistencia en la Base de Datos

Base de datos de serie temporales como fuente de "memoria" para el MCP.
El broker sera 100% libre de estado (*stateless*). Puede destruirse o recrearse en frío en cualquier momento sin perder historia ni requerir almacenamiento. Toda la persistencia de series temporales, confirmaciones de actuadores y eventos de ciclo de vida recae en el **InfluxDB**, el cual si tendra almacenamiento persistente.

### 4. Escalablidad

La arquitectura del proyecto y el diseño del Firmware de los ESP asi como del broker soporta diferentes **tipos** de dispositivo, donde por cada uno pueden existir multiples instancias (**device_id**), la estructura de los topicos es un reflejo de esto.

---

## Flujo de Información de Punta a Punta

### Escenario A: Telemetría Climática y Eventos de Presencia

1. El sensor **DHT** lee temperatura y humedad cada N segundos.
2. El firmware genera un payload en JSON tipo `{"temperature": 22.0, "humidity": 45.0}` y lo publica con en `sensorhub/dht/<id>/telemetry`.
3. El motor de reglas de **EMQX** interceptara la publicación, extrae los identificadores del tópico mediante funciones SQL, construye la línea en Line Protocol y realiza una petición HTTP interna contra InfluxDB.
4. **InfluxDB** indexa los tags `device_type` y `device_id` y guarda los campos numéricos en la serie.
5. Cuando el usuario le consulta al LLM: *"¿Cuál fue la temperatura promedio del living en la última semana?"*, el LLM ejecuta la herramienta MCP correspondiente, la cual realiza una consulta Flux a InfluxDB y le devuelve los datos consolidados.

### Escenario B (Extension opcional): Conmutación de un Actuador con Confirmación Física

1. El usuario solicita al LLM: *"Apaga la luz de la oficina"*.
2. El LLM invoca la herramienta MCP, podria ser algo como: `set_switch_state(device_id="ID-DEL-ESP", state="off")`.
3. El servidor MCP publica en `sensorhub/switch/ID-DEL-ESP/command` el payload `{"state": "off"}` y aguarda de forma síncrona la respuesta en el canal de telemetría.
4. El microcontrolador conmuta físicamente el GPIO asignado (nivel bajo por ejemplo), verifica el pin y emite su acuse en `sensorhub/switch/ID-DEL-ESP/telemetry`: `{"state": "off"}`. Esto nos da un feedback de respuesta de que efectivamente el ESP actuo y no simplemente una respuesta de recibido del broker de que envio el mensaje pero sin saber si actuo o no.
5. El servidor MCP recibe la confirmación y le informa al LLM que la luz se apagó con certeza absoluta.
6. Simultáneamente, la regla de EMQX guarda en InfluxDB el nuevo estado en la medición correspondiente con `state="off"` y `value=0`, para registrar de forma historica el estado del switch en el tiempo.

---