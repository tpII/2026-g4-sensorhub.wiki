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

Se eligió InfluxDB porque **EMQX puede escribir en ella de forma nativa** a través del Rule Engine, sin intermediarios. La combinación EMQX + InfluxDB reemplaza lo que normalmente requeriría un servicio dedicado de ingesta, reduciendo la complejidad operativa del stack.

---

---

## Autenticación: OAuth 2.1 y Keycloak

### El concepto: OAuth 2.1

OAuth es el protocolo estándar para que una aplicación obtenga acceso a un recurso en nombre de un usuario sin conocer su contraseña: el usuario inicia sesión en un *servidor de autorización*, que le entrega a la aplicación un token, y el servicio protegido (*servidor de recursos*) solo verifica ese token. OAuth 2.1 consolida OAuth 2.0 con sus buenas prácticas de seguridad, como PKCE obligatorio.

La especificación de MCP adopta OAuth 2.1 para los servidores remotos, y los clientes MCP en la nube (claude.ai, ChatGPT) solo se conectan a un servidor protegido siguiendo ese flujo.

### La elección: Keycloak

Keycloak es un servidor de autorización de código abierto. En SensorHub cumple un rol auxiliar: existe porque los clientes MCP exigen OAuth y para que nadie sin usuario pueda invocar las tools. Registra a los clientes, muestra el login y emite los tokens; el servidor MCP solo verifica que cada token sea válido y haya sido emitido para él.

Se eligió Keycloak porque implementa lo que pide la especificación de MCP sin escribir código (registro dinámico de clientes, PKCE, metadatos estándar), y así el código del proyecto sigue concentrado en el servidor MCP y sus tools. El detalle está en [[05. Servidor MCP y LLM|05-Servidor-MCP-y-LLM]], sección 5.
