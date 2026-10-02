# Servidor MCP e Integración con LLMs

## 1. El Rol del Protocolo MCP en SensorHub

El **Model Context Protocol (MCP)** es un estándar abierto (impulsado por Anthropic, basado en **JSON-RPC 2.0**) que define un contrato uniforme para que un modelo de lenguaje descubra e invoque capacidades expuestas por un servidor externo, sin que el LLM necesite conocer de antemano los detalles de implementación de cada sistema con el que interactúa.

Un servidor MCP declara sus capacidades a través de tres primitivas (ya introducidas en [[02. Tecnologías y Conceptos Clave|02-Tecnologias-y-Conceptos-Clave]]):

- **Tools (Herramientas):** funciones ejecutables con una firma tipada (se traduce a JSON Schema) que el LLM invoca con argumentos concretos. Es la primitiva que usa SensorHub casi en su totalidad, ya que las acciones sobre los dispositivos (consultar temperatura, prender una luz) son naturalmente llamadas a función.
- **Resources (Recursos):** contenido de solo lectura (archivos, documentos, snapshots de datos) que el cliente puede adjuntar al contexto del LLM sin que medie una decisión de "ejecución" por parte del modelo. Aún no se usa en la implementación actual, pero es candidato natural para exponer, por ejemplo, un catálogo de dispositivos activos o la documentación de tópicos MQTT.
- **Prompts (Plantillas):** flujos de interacción predefinidos que el cliente puede sugerir al usuario. Fuera de alcance por ahora.

El cliente (el chat/asistente de IA) y el servidor MCP se comunican sobre un **transporte**:

- **`stdio`**: el cliente lanza el servidor como **subproceso propio** y le habla por su stdin/stdout. Por diseño, esto solo tiene sentido cuando cliente y servidor corren en la **misma máquina** — no hay red de por medio, el cliente literalmente ejecuta el binario/script del servidor y controla su ciclo de vida (lo crea, lo mata). No es una opción viable si el servidor corre en otra PC, en un contenedor remoto, o se quiere exponer a internet para que distintos clientes se conecten.
- **Streamable HTTP**: el servidor corre como proceso de red persistente, independiente de cualquier cliente, escuchando en un host:puerto. Un cliente se conecta por HTTP como a cualquier API, sin importar si está en la misma máquina o no.

SensorHub usa **Streamable HTTP** porque el servidor corre como un contenedor de larga duración dentro del mismo stack de Docker Compose que EMQX e InfluxDB — no en la misma máquina que el agente/cliente MCP, y potencialmente con varios clientes conectándose a lo largo del tiempo. `stdio` quedaría descartado de entrada en ese escenario, incluso sin considerar otras ventajas de HTTP.

> 📖 **Documentación de referencia:**
>
> - [Especificación Model Context Protocol](https://modelcontextprotocol.io/)
> - [MCP Python SDK (paquete `mcp`)](https://github.com/modelcontextprotocol/python-sdk)

Dentro de la [[arquitectura general del proyecto|Home]], el servidor MCP ocupa la **Capa 2**: es el único punto de contacto entre el LLM y el resto de la infraestructura física. Esto tiene una consecuencia directa de diseño — el servidor MCP debe comportarse como un *traductor* entre dos mundos con semánticas muy distintas:

| | Mundo LLM (MCP) | Mundo Físico (MQTT / TSDB) |
| :--- | :--- | :--- |
| Unidad de interacción | Llamada a función (`tool_call`) con argumentos JSON | Mensaje pub/sub en un tópico jerárquico |
| Latencia esperada | Síncrona, request/response | Asíncrona por naturaleza (pub/sub) |
| Fuente de verdad | La respuesta de la tool | InfluxDB (histórico) / confirmación por `telemetry` (estado actual de un actuador) |

---

## 2. Dos Caminos de Integración: Lectura y Comando

Siguiendo los escenarios descriptos en [[01. Visión y Arquitectura|01-Vision-y-Arquitectura]], el servidor MCP necesita hablar con **dos backends distintos** según el tipo de tool que se invoque:

### Camino de Lectura (Query Path)

Para preguntas como *"¿cuál es la temperatura del living?"*, la tool correspondiente ejecuta una **consulta Flux contra InfluxDB** y devuelve el resultado formateado en lenguaje natural. No hay interacción con el broker: el dato ya fue persistido por el pipeline EMQX → InfluxDB descripto en [[04. Infraestructura y Pipeline EMQX-InfluxDB|04-Infraestructura-y-Pipeline-EMQX-InfluxDB]].

### Camino de Comando (Command Path)

Para acciones como *"apagá la luz de la oficina"*, la tool debe **publicar en MQTT** sobre el canal `command` del dispositivo y esperar de forma síncrona la confirmación física en el canal `telemetry` (ver Escenario B en [[01-Vision-y-Arquitectura]]) antes de responderle al LLM.

---

## 3. Componentes de un Servidor MCP en Python (FastMCP)

La implementación usa el SDK oficial de Python (`mcp`), específicamente la clase de alto nivel `FastMCP`, que evita tener que manejar el protocolo JSON-RPC a mano. Tomando como referencia el `server.py` actual del proyecto, un servidor MCP en Python se arma con estas piezas:

### 3.1. Instancia del servidor

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("SensorHub", host=MCP_HOST, port=MCP_PORT)
mcp.settings.streamable_http_path = MCP_HTTP_PATH
```

Es el objeto central: registra las tools, gestiona el ciclo de vida y expone la configuración del transporte (host, puerto y path del endpoint HTTP, en este caso `/mcp`).

### 3.2. Definición de Tools

```python
@mcp.tool()
def get_current_temperature(device_id: str) -> str:
    """
    Obtiene la temperatura actual ... para un sensor DHT dado su ID exacto.
    Args:
        device_id: Identificador exacto del sensor.
    """
    ...
```

- El **decorador** `@mcp.tool()` registra la función como una capacidad invocable por el LLM.
- Los **type hints** de los parámetros (`device_id: str`) se traducen automáticamente a **JSON Schema**, que es lo que el LLM recibe para saber qué argumentos puede pasar.
- El **docstring** se convierte en la descripción de la tool: es el texto que el LLM lee para decidir *cuándo* usarla, por lo que su redacción es tan importante como el código en sí.
- El **valor de retorno** (en este caso un `str` en lenguaje natural, no un JSON crudo) es lo que el modelo recibe como resultado de la ejecución. Este patrón — devolver una oración ya formateada en vez de datos crudos — reduce el trabajo de interpretación que le queda al LLM.

### 3.3. Clientes hacia los backends del stack

El servidor mantiene helpers de conexión hacia los dos sistemas con los que necesita hablar (ver sección 2):

```python
def get_influx_client() -> InfluxDBClient: ...
def get_mqtt_client(client_id: str = "mcp_client") -> mqtt.Client: ...
```

- `InfluxDBClient` (paquete `influxdb-client`): ejecuta las consultas Flux contra el bucket de InfluxDB para el camino de lectura.
- `paho.mqtt.client` (paquete `paho-mqtt`): cliente MQTT ya inicializado, pensado para publicar comandos y suscribirse a confirmaciones de actuadores en el camino de comando.

### 3.4. Configuración por variables de entorno

Siguiendo el mismo esquema de parametirzado como en los demas componentes del stack, toda la configuración se carga con `python-dotenv` desde un archivo `.env` (excluido de Git), versionado con `.env.example` documentando las claves esperadas:

| Variable | Propósito |
| :--- | :--- |
| `MQTT_BROKER_HOST` / `MQTT_BROKER_PORT` | Dirección del broker EMQX |
| `INFLUXDB_URL` / `TOKEN` / `ORG` / `BUCKET` | Credenciales y ubicación de la base de series temporales |
| `MCP_HOST` / `MCP_PORT` / `MCP_HTTP_PATH` | Bind del servidor MCP y path del endpoint Streamable HTTP |

### 3.5. Punto de entrada y transporte

```python
if __name__ == "__main__":
    mcp.run(transport="streamable-http")
```

Arranca el servidor HTTP embebido del SDK, exponiendo el endpoint MCP en `http://<MCP_HOST>:<MCP_PORT><MCP_HTTP_PATH>` (por defecto `/mcp`), listo para que un cliente compatible (por ejemplo un chat con soporte MCP) se conecte.

---

## 4. Por qué las decisiones de Retain, QoS y Timestamp del Stack condicionan el diseño de cada Tool

Las decisiones documentadas en [[03. Contrato de Mensajería MQTT|03-Contrato-de-Mensajeria-MQTT]] (sección 6: qué topics tienen `retain`, qué payloads llevan `ts`) no son un detalle de infraestructura aislado del servidor MCP — determinan directamente **qué le conviene hacer a cada tool** para resolver una consulta. No es lo mismo diseñar una tool de lectura cuando el único dato confiable vive en InfluxDB, que cuando el propio broker ya guarda "el último valor conocido, con su hora real" accesible por una simple suscripción.

### El caso concreto de `get_current_temperature`

Cuando se diseñó originalmente esta tool (ver sección 3.2), el tópico `dht/telemetry` tenía `retain=false` y el payload no llevaba `ts`. En ese contexto, consultar InfluxDB era la única opción razonable:

- Sin `retain`, suscribirse al tópico no garantizaba recibir nada — el dispositivo solo publica cada N segundos, y un suscriptor nuevo podía quedarse esperando sin ningún valor.
- Aunque hubiera tenido `retain`, sin `ts` en el payload no había forma de saber si ese último valor retenido tenía 2 segundos o 10 horas (ver el análisis completo en 03, sección 6, subsección DHT).

InfluxDB, en cambio, sí guardaba un timestamp confiable por cada escritura — por eso la tool consulta Influx y devuelve ese timestamp junto con el valor, en vez de asumir que el dato es "actual".

### Qué cambia ahora que DHT tiene `retain=true` y `ts` en el payload

Con la decisión actual (DHT con `retain=true`, payload con `ts` real en milisegundos), el cálculo para esta tool — y para cualquier tool de lectura equivalente que se agregue a futuro — cambia: ahora **sí tiene sentido que la tool intente primero la suscripción MQTT** antes de ir a InfluxDB:

1. Suscribirse (o hacer un `MQTT_SUBSCRIBE` puntual) a `sensorhub/dht/<device_id>/telemetry` — gracias a `retain=true`, el broker entrega inmediatamente el último mensaje conocido, sin esperar a que el dispositivo publique de nuevo.
2. Leer el `ts` de ese mensaje y compararlo contra la hora actual. Si la diferencia es razonable (por ejemplo, del orden del intervalo de publicación esperado), se puede responder con ese valor sin tocar InfluxDB — menor latencia, un servicio menos de por medio (ver el análisis de qué pasa si InfluxDB está caído, en 03 sección 6, Variable 4).
3. Si el `ts` resulta demasiado viejo (dispositivo caído, nada retenido todavía, o la diferencia supera un umbral razonable), o si la consulta necesita algo que un solo valor no puede dar (un promedio, un rango histórico, "¿cuánto subió en la última hora?"), ahí sí corresponde caer a InfluxDB — que sigue siendo la única fuente para ese tipo de preguntas.

Este orden está invertido respecto al diseño original a propósito: antes, ir primero por MQTT no tenía ningún sentido (no había nada confiable que leer ahí); ahora, es la vía más barata y más rápida para el caso común ("¿cuál es la temperatura ahora?"), y InfluxDB queda como respaldo para lo que un simple "último valor" no puede responder.

### Por qué esto no es automático para cualquier tool

Esta misma lógica **no aplica igual a todas las tools** — depende pura y exclusivamente de qué `retain`/`ts` tiene el tópico del que esa tool necesita leer (ver el "Resumen de decisiones por dispositivo" en 03, sección 6):

- Una tool que preguntara *"¿cuál fue el último movimiento del PIR?"* no podría aplicar este mismo patrón hoy: `pir/telemetry` mantiene `retain=false`, así que no hay nada retenido para leer por suscripción. Esa tool seguiría dependiendo de InfluxDB (o, alternativamente, de mantener un último valor en memoria del propio proceso del servidor MCP si se suscribe de forma persistente al tópico desde que arranca).
- Una tool sobre el estado del switch (`switch/telemetry`, `retain=true` desde siempre, y ya con `ts`) sí podría aplicar el mismo patrón que `get_current_temperature`.
- Una tool sobre disponibilidad (`status`, `retain=true`) también podría — con la salvedad de que la mitad "offline" de ese canal (el Last Will) no trae `ts` propio, así que esa rama específica debería interpretarse con la hora de recepción del mensaje en el propio servidor MCP, no con un campo del payload (ver 03, sección 6, subsección Status).

En resumen: antes de decidir cómo debe leer una tool nueva, hay que mirar primero qué garantías tiene el tópico MQTT del que depende — `retain`, QoS y si el payload trae `ts` — porque esas tres decisiones, tomadas en el Stack, son las que determinan si "leer por MQTT" es una opción válida o si InfluxDB sigue siendo la única fuente confiable.
