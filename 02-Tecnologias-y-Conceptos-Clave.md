# 02. Tecnologías y Conceptos Clave

Esta sección describe las tecnologías centrales del ecosistema, el concepto detrás de cada una y el criterio de selección para SensorHub.

---

## Model Context Protocol (MCP)

Estándar abierto promovido por Anthropic que define cómo los modelos de lenguaje interactúan con herramientas y datos externos. Provee tres primitivas:

- **Tools (Herramientas):** Funciones ejecutables invocadas por el LLM con parámetros estructurados (JSON Schema). Son el mecanismo principal de SensorHub.
- **Resources (Recursos):** Archivos o datos de contexto leídos pasivamente por el LLM.
- **Prompts (Plantillas):** Guías interactivas predefinidas para orientar al usuario.

MCP es el **eje central del proyecto**: el servidor MCP es el único punto de contacto entre el LLM y la infraestructura física. Todo el resto del stack (MQTT, EMQX, InfluxDB) existe para que ese servidor pueda responder consultas y ejecutar comandos de forma confiable.

---

## Mensajería: MQTT y EMQX

### El protocolo: MQTT

Protocolo de red liviano diseñado bajo el patrón **Publicador / Subscriptor (Pub/Sub)**. Todos los clientes se conectan a un servidor central (**Broker**) y se comunican a través de nombres jerárquicos llamados **Tópicos**. Un sensor puede transmitir datos sin saber quién los leerá ni si el receptor está encendido en ese instante.

MQTT incluye mecanismos críticos para IoT:

- **QoS (Quality of Service):** Garantía de entrega. SensorHub utilizara como piso **QoS 1** (*at least once*) para telemetría: asegura que los datos llegan aunque haya inestabilidad de red, aceptando la posibilidad de duplicados (manejados por idempotencia) y **QoS 2** para dispositivos que puedan ser de tipo Toggle, donde se requiera que si o si el mensaje llegue solo una vez. El switch actual no es de tipo Toggle: sus comandos son `on`/`off` explícitos e idempotentes (aplicar `on` dos veces deja el mismo estado), por lo que usa QoS 1 (ver [[03. Contrato de Mensajería MQTT|03-Contrato-de-Mensajeria-MQTT]]).
- **Retain:** El broker guarda la última publicación de un tópico. Cualquier nuevo subscriptor recibe ese valor al instante, ideal para conocer el estado de actuadores o la disponibilidad de dispositivos sin esperar una nueva emisión.
- **Last Will and Testament (LWT):** Al conectarse, cada ESP32 le deja al broker un mensaje preconfigurado (`{"online": false}`) que se publica automáticamente si la conexión TCP se corta de forma inesperada (corte de luz, caída del router). Esto permite detectar dispositivos caídos sin polling activo.

### Opciones de calidad de servicio en MQTT

| QoS | Nombre        | Garantía                                           | Puede haber duplicados |
| --- | ------------- | -------------------------------------------------- | ---------------------- |
| 0   | At most once  | El mensaje se envía una sola vez, sin confirmación | No                     |
| 1   | At least once | El receptor confirma la recepción, si no hay confirmacion se reenvia luego de un tiempo                 | Sí                     |
| 2   | Exactly once  | Se asegura una única entrega, similar al anterior pero consume mas recursos, obligatorio para acciones tipo "toogle"                       | No                     |

### La elección: EMQX 5

EMQX es un broker MQTT de código abierto, empresarial y de alto rendimiento. Se eligió sobre alternativas como Mosquitto por una funcionalidad clave: el **Motor de Reglas (Rule Engine)**.

El Rule Engine de EMQX procesa mensajes en tiempo real con consultas tipo SQL. Esto permite, sin escribir ningún servicio adicional, **filtrar mensajes entrantes y reenviarlos directamente a InfluxDB** mediante llamadas HTTP. La arquitectura resultante elimina un componente entero: no hay necesidad de un proceso intermediario (como Telegraf) entre los sensores y la base de datos.

```sql
-- Ejemplo de regla en EMQX: capturar telemetría DHT (temp y humendad) y enviarla a InfluxDB
SELECT
  nth(2, split(topic, '/')) as device_type,
  nth(3, split(topic, '/')) as device_id,
  payload.temperature as temperature,
  payload.humidity as humidity
FROM "sensorhub/dht/+/telemetry"
```

> Como se puede notar la informacion como tipo de dispositvio e id vendran del topico mismo, y la data propia del cuerpo del mensaje que puede cambiar entre tipo de dispositivo, vendra en el propio payload.

---

## Persistencia: TSDB e InfluxDB

### El concepto: TSDB (Time-Series Database)

Una base de datos de series temporales está optimizada para almacenar flujos de datos indexados por marcas de tiempo (*timestamps*). A diferencia de una base relacional, su modelo de datos prioriza la escritura masiva y continua de lecturas, y las consultas por rango temporal con agregaciones (promedios, máximos, tendencias).

### La elección: InfluxDB v2

InfluxDB v2 organiza los datos en tres dimensiones:

- **Measurement:** La colección lógica (por ej. `dht_telemetry` para datos de sensor DHT).
- **Tags:** Metadatos indexados y estables (ej. `device_type`, `device_id`). Se usan para filtrar y agrupar.
- **Fields:** Las lecturas dinámicas (ej. `temperature`, `humidity`, `state`).

Los datos se escriben mediante **Line Protocol**, un formato de texto plano que la API HTTP de InfluxDB acepta directamente:

```text
dht_telemetry,device_type=dht,device_id=983dae529858 temperature=22.5,humidity=48.0
```

Se eligió InfluxDB porque **EMQX puede escribir en ella directamente** a través del Rule Engine y un conector HTTP (InfluxDB acepta Line Protocol por HTTP; se usa su endpoint de escritura compatible con v1, ver [[04. Infraestructura e ingesta EMQX a InfluxDB|04-Infraestructura-y-Pipeline-EMQX-InfluxDB]], sección 2.3), sin intermediarios. La combinación EMQX + InfluxDB reemplaza lo que normalmente requeriría un servicio dedicado de ingesta, reduciendo la complejidad operativa del stack.

---
---

## Firmware de los nodos: ESP-IDF y FreeRTOS

### El framework: ESP-IDF

**ESP-IDF** (*Espressif IoT Development Framework*) es el framework oficial de Espressif para los chips ESP32, en C. Trae los drivers del hardware, la pila WiFi y TCP/IP, TLS, Bluetooth y componentes listos para IoT (cliente MQTT, provisioning, SNTP), y se compila con CMake. Está construido sobre **FreeRTOS**, un sistema operativo de tiempo real: el firmware no es un único lazo infinito, sino un conjunto de **tareas** independientes, cada una con su pila y su prioridad, que el *scheduler* reparte en la CPU. Así la tarea del DHT puede dormir 10 segundos sin frenar el keep-alive de MQTT, y esperar un evento no consume CPU. El proyecto usa ESP-IDF v5.5 (página 07, sección 2).

### El diseño del firmware

- **Un solo firmware para los tres nodos.** `dht`, `pir` y `switch` comparten el mismo código; el tipo se elige al compilar (`DEVICE_TYPE=dht`) y solo decide qué *device* se arranca. Agregar un tipo nuevo es sumar un módulo en `devices/` y una línea en el despachador `sensor_service.c`.
- **Un módulo por responsabilidad:** `wifi_mgr` (conexión y reconexión WiFi), `prov_mgr` (credenciales por Bluetooth), `time_mgr` (hora por SNTP), `mqtt_mgr` (cliente MQTT, LWT y reconexión), `led_mgr` y `button_mgr` (LED de estado y botón de reset) y `devices/*` (lectura del sensor o manejo del relé).
- **Arranque secuencial y tareas en paralelo.** `app_main()` inicializa en orden (sistema → WiFi → hora → MQTT → *device*) y retorna; desde ahí el nodo vive en sus tareas de FreeRTOS: la del cliente MQTT, la del sensor (`dht_task`, `pir_task`) o el callback de comandos del switch, y las del LED y el botón.
- **Identidad sin configuración:** el `device_id` de cada nodo es su MAC WiFi, única de fábrica, así que el mismo binario sirve para cualquier placa.

### Conectividad: provisioning por BLE y hora por NTP

Dos componentes de ESP-IDF completan el nodo:

- **Provisioning WiFi por BLE.** Las credenciales WiFi no se compilan: un nodo sin credenciales se anuncia por Bluetooth y se configura desde el celular con la app **ESP BLE Provisioning** de Espressif, en una sesión cifrada protegida por una clave (*Proof of Possession*). Así el mismo binario sirve para cualquier red (página 07, sección 11).
- **Hora por NTP.** Al conectarse, el nodo sincroniza el reloj con `pool.ntp.org` por SNTP, para poner la marca de tiempo `ts` en cada mensaje (página 03). La hora de la medición la pone el nodo, no el broker ni la base de datos.

---

## Tecnologías complementarias

Además del bloque principal (firmware de los nodos con ESP-IDF, EMQX, InfluxDB y servidor MCP), el proyecto usa estas herramientas de apoyo:

| Tecnología | Qué es | Dónde y por qué se usa |
| :--- | :--- | :--- |
| **Docker y Docker Compose** | Contenedores y su orquestación declarativa en un archivo YAML. | Todo el sistema se levanta con un `docker-compose.yml` por bloque (`Stack/`, `MCP/`, túnel, chat, simuladores) y el firmware se compila y flashea con la imagen oficial de ESP-IDF (`Firmware/utils`). Evita instalar cada herramienta y fija sus versiones; la red `sensorhub_network` comunica los contenedores por nombre. |
| **Tailscale** | VPN sobre WireGuard que une equipos en una red privada (*tailnet*), con nombres por MagicDNS. | Une la PC servidor con otros equipos, como la PC del modelo, sin abrir puertos. |
| **Tailscale Funnel** | Función de Tailscale que publica en internet un servicio de un nodo, con certificado de Let's Encrypt. | Expone el MCP (`:443`) y el broker MQTTS (`:10000`) sin IP pública (`Stack/tunel-local`), para nodos remotos y agentes con modelos cloud. |
| **vLLM** | Servidor de inferencia de modelos de lenguaje que implementa las APIs de OpenAI y la Messages API de Anthropic. | Sirve el modelo local del cliente de chat. |
| **HyperQwen y Qwen** | Proyecto que sirve modelos Qwen cuantizados sobre vLLM en GPU de consumo. | Es el modelo local usado en las pruebas del cliente de chat (página 08). |
| **SDK de Anthropic (Python)** | Cliente oficial de la Messages API. | El cliente de chat lo usa para hablar con el modelo, local (vLLM) o cloud. |
| **FastAPI y uvicorn** | Framework web en Python y su servidor ASGI. | uvicorn sirve el endpoint HTTP del servidor MCP; FastAPI y uvicorn sirven la página y la API del cliente de chat. |
| **MCP Inspector** | Herramienta oficial de MCP con interfaz web. | Prueba las tools del servidor a mano, sin un modelo de por medio (solo en `127.0.0.1:6274`). |
| **paho-mqtt** | Cliente MQTT para Python. | Lo usan el servidor MCP y los simuladores de sensores (`Stack/simuladores-mqtt`). |
| **Eclipse Mosquitto (`mosquitto_sub`)** | Cliente de línea de comandos de MQTT. | Verificar a mano los mensajes que llegan al broker. |
| **draw.io** | Editor de diagramas. | Diagramas de red de la wiki (`drawio/`). |
