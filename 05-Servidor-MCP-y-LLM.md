# Servidor MCP e Integración con LLMs

## 1. El Rol del Protocolo MCP en SensorHub

El **Model Context Protocol (MCP)** es un estándar abierto (impulsado por Anthropic, basado en **JSON-RPC 2.0**) que define un contrato uniforme para que un modelo de lenguaje descubra e invoque capacidades expuestas por un servidor externo, sin que el LLM necesite conocer de antemano los detalles de implementación de cada sistema con el que interactúa.

Un servidor MCP declara sus capacidades a través de tres primitivas (ya introducidas en [[02. Tecnologías y Conceptos Clave|02-Tecnologias-y-Conceptos-Clave]]):

- **Tools (Herramientas):** funciones ejecutables con una firma tipada (se traduce a JSON Schema) que el LLM invoca con argumentos concretos. Es la primitiva que usa SensorHub casi en su totalidad, ya que las acciones sobre el hogar (consultar temperatura, prender una luz) son naturalmente llamadas a función.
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