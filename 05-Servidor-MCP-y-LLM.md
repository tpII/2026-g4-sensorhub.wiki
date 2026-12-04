# Servidor MCP e Integración con LLMs

## 1. El Rol del Protocolo MCP en SensorHub

El **Model Context Protocol (MCP)** es un estándar abierto (impulsado por Anthropic, basado en **JSON-RPC 2.0**) que define un contrato uniforme para que un modelo de lenguaje descubra e invoque capacidades expuestas por un servidor externo, sin que el LLM necesite conocer de antemano los detalles de implementación de cada sistema con el que interactúa.

JSON-RPC (JavaScript Object Notation - Remote Procedure Call) es un protocolo ligero y sin estado de llamada a procedimientos remotos que utiliza JSON para transmitir los mensajes. Permite que una aplicación llame a funciones o métodos ubicados en otro servidor o sistema como si fueran locales

Un servidor MCP declara sus capacidades a través de tres primitivas (ya introducidas en [[02. Tecnologías y Conceptos Clave|02-Tecnologias-y-Conceptos-Clave]]):

- **Tools (Herramientas):** funciones ejecutables con una firma tipada (se traduce a JSON Schema) que el LLM invoca con argumentos concretos. Es la primitiva que usa SensorHub casi en su totalidad, ya que las acciones sobre los dispositivos (consultar temperatura, prender una luz) son naturalmente llamadas a función.
- **Resources (Recursos):** contenido de solo lectura que el cliente puede adjuntar al contexto del LLM sin que medie una decisión de "ejecución" por parte del modelo. SensorHub por ejemplo, expone `sensorhub://device-types`, el catálogo de tipos de dispositivo (ver 06, sección 2.2).
- **Prompts (Plantillas):** flujos de interacción predefinidos que el cliente puede sugerir al usuario. No implementado en este proyecto.

Además de las primitivas, el protocolo ofrece mecanismos que el servidor también usa: **instructions** (guía general que el cliente entrega al modelo al conectarse), **elicitation** (el servidor le pide un dato al usuario durante una tool) y **anotaciones de tools** (pistas sobre si una tool es de solo lectura, idempotente o destructiva). Ver sección 3. El servidor sigue la revisión **2026-07-28** de la especificación, que hace al protocolo sin estado, introduce el patrón *multi round-trip* para pedir datos al cliente y declara obsoleto el *logging* por el protocolo; también atiende a clientes de revisiones anteriores.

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
| Latencia esperada | Síncrona, request/response | Asíncrona (pub/sub) |
| Fuente de verdad | La respuesta de la tool | InfluxDB (histórico) / confirmación por `telemetry` (estado actual de un actuador) |

---

## 2. Dos Caminos de Integración: Lectura y Comando

Siguiendo los escenarios descriptos en [[01. Visión y Arquitectura|01-Vision-y-Arquitectura]], el servidor MCP necesita hablar con **dos backends distintos** según el tipo de tool que se invoque:

### Camino de Lectura (Query Path)

Para preguntas históricas o de agregación (*"¿qué temperatura hizo ayer a las 15hs?"*, *"¿cuál fue la máxima de hoy?"*), la tool correspondiente ejecuta una **consulta Flux contra InfluxDB** y devuelve el resultado formateado en lenguaje natural: el dato ya fue persistido por el pipeline EMQX → InfluxDB descripto en [[04. Infraestructura y Pipeline EMQX-InfluxDB|04-Infraestructura-y-Pipeline-EMQX-InfluxDB]].

Para el valor **actual** de un tópico con `retain=true` (*"¿cuál es la temperatura del living?"*), la tool lee primero el último mensaje retenido directamente del broker y usa InfluxDB solo como respaldo. El porqué de ese orden está en la sección 4.

### Camino de Comando (Command Path)

Para acciones como *"apagá la luz de la oficina"*, la tool debe **publicar en MQTT** sobre el canal `command` del dispositivo y esperar de forma síncrona la confirmación física en el canal `telemetry` (ver Escenario B en [[01-Vision-y-Arquitectura]]) antes de responderle al LLM.

---

## 3. Componentes de un Servidor MCP en Python (SDK oficial, v2)

La implementación usa el **SDK oficial de Python de MCP, versión 2** (paquete `mcp`, fijado en `requirements.txt` como `mcp>=2.3.0,<3.0.0`), y en particular su clase de alto nivel `MCPServer` (`from mcp.server.mcpserver import MCPServer`), que evita tener que manejar el protocolo JSON-RPC a mano.

**Sobre el nombre FastMCP.** FastMCP nació como proyecto aparte; su primera versión se incorporó al SDK oficial y, en la versión 1 del SDK, la clase de alto nivel se llamaba `FastMCP` (`mcp.server.fastmcp`). En la versión 2 esa clase pasó a llamarse `MCPServer` y el módulo `mcp.server.fastmcp` ya no existe. El proyecto FastMCP original siguió por su cuenta como paquete independiente (`fastmcp`, documentado en gofastmcp.com) y tiene otra API: **su documentación no aplica a este servidor**. El proyecto usó la versión 1 del SDK hasta la migración a la 2.

> 📖 **Referencias correctas para este servidor:**
>
> - [Documentación del SDK de Python, v2](https://py.sdk.modelcontextprotocol.io/) y [guía de migración v1 → v2](https://py.sdk.modelcontextprotocol.io/migration/)
> - [Especificación MCP 2026-07-28, cambios respecto de la anterior](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
> - [Transporte Streamable HTTP, advertencia de seguridad (validación de `Origin`)](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports#security-warning)

El código vive en el paquete `MCP/sensorhub_mcp/`, separado en módulos (`mcp_app.py`, `tools/`, `resources.py`, `mqtt_client.py`, `influx_client.py`, `devices.py`, `config.py`, `timeutils.py`, `main.py`) y `auth.py`, que verifica el token fijo de acceso (sección 5).

### 3.1. Instancia del servidor (`mcp_app.py`)

```python
mcp = MCPServer(name="SensorHub", instructions=INSTRUCTIONS, lifespan=lifespan)

HTTP_TRANSPORT_OPTIONS = {
    "host": MCP_HOST, "port": MCP_PORT, "streamable_http_path": MCP_HTTP_PATH,
    "stateless_http": MCP_STATELESS_HTTP,
    "transport_security": TransportSecuritySettings(
        enable_dns_rebinding_protection=True,
        allowed_hosts=MCP_ALLOWED_HOSTS,
        allowed_origins=MCP_ALLOWED_ORIGINS,
    ),
}
```

En la versión 2 del SDK, el constructor solo recibe lo que describe al servidor; las opciones del transporte se pasan al armar la aplicación HTTP (sección 3.5).

- **`instructions`:** texto que el cliente le entrega al modelo al conectarse, con el contexto que vale para todas las tools (qué es un `device_id`, cuándo usar `resolve_device_id`, que existe el Resource de tipos). Es el lugar estándar para esa guía, en vez de repetirla en cada docstring.
- **`lifespan`:** hook de arranque y cierre del servidor. Crea una sola vez el cliente de InfluxDB (con su pool de conexiones HTTP) al iniciar y lo cierra al apagar; las tools lo obtienen desde el contexto (`ctx.request_context.lifespan_context`). El cliente MQTT, en cambio, se sigue creando por llamada a propósito (sección 4).
- **`transport_security`:** la especificación de Streamable HTTP exige validar el encabezado `Origin` para evitar ataques de *DNS rebinding* (que una página web maliciosa abierta en el navegador le hable al servidor local). El SDK activa esa protección por su cuenta solo cuando el servidor escucha en `localhost`; como el contenedor escucha en `0.0.0.0`, se activa explícitamente con listas configurables de hosts y orígenes. Un `Host` no permitido recibe 421 y un `Origin` no permitido, 403.
- **`stateless_http`:** la revisión 2026-07-28 del protocolo ya es sin estado. Para los clientes de revisiones anteriores (que usan el *handshake* `initialize` y una sesión), esta opción hace que cada petición se atienda sin sesión, lo que permite correr varias réplicas detrás de un balanceador. Está desactivada por defecto porque, sin sesión, esos clientes no pueden recibir elicitation (sección 3.6).
- **Registros (*logs*):** la revisión 2026-07-28 declara obsoleta la capacidad `logging` del protocolo (SEP-2577) y recomienda escribir en `stderr` o usar OpenTelemetry. El servidor usa el módulo `logging` de Python, cuya salida se ve con `docker logs sensorhub_mcp`. La versión primitiva escribía con `print` (los datos de arranque, la falla de conexión al *broker* y los errores de InfluxDB); con `logging` cada mensaje lleva su fecha, su nivel (`INFO`, `WARNING`, `ERROR`) y el módulo que lo emitió, y los niveles se pueden filtrar sin tocar el código. Además, el módulo `logging` de Python escribe en `stderr` por defecto, y Docker junta `stdout` y `stderr` en `docker logs`; por eso lo que hace el servidor ya cumple la recomendación de la especificación, sin código adicional.

### 3.2. Definición de Tools (`tools/`)

```python
@mcp.tool(annotations=read_only("Clima actual de un sensor"))
async def get_current_climate(device_id: DeviceIdParam, ctx: Context) -> str:
    """
    Obtiene la temperatura y la humedad actuales de un sensor DHT, con la
    hora de la lectura. Si el usuario dio el device_id del sensor, usarlo
    directamente; si nombró el sensor por un lugar o un apodo ("el living"),
    llamar primero a resolve_device_id.
    """
    device_id = await validate_device_id(device_id, "dht", "sensor DHT")
    retained = await run_blocking(fetch_mqtt_retained, f"sensorhub/dht/{device_id}/telemetry")
    ...
```

- El **decorador** `@mcp.tool()` registra la función como una capacidad invocable por el LLM, y el **docstring** se convierte en la descripción de la tool: es el texto que el LLM lee para decidir *cuándo* usarla.
- **Parámetros descritos en el esquema:** cada parámetro se declara con `Annotated[tipo, Field(description=..., ...)]` (los tipos compartidos están en `tools/common.py`). Así la descripción de cada parámetro y sus restricciones viajan en el **JSON Schema** que recibe el modelo, y el SDK rechaza argumentos inválidos antes de ejecutar la tool: el `device_id` tiene un patrón que excluye comillas y operadores, `device_type` es un `enum` (`dht`, `pir`, `switch`) y las fechas son de tipo `datetime` (formato `date-time`, ISO 8601). La sección `Args:` del docstring no cumple ese papel: no se publica como descripción de los parámetros.
- **Anotaciones de la tool** (`ToolAnnotations`): las tools de consulta (todas menos una) declaran `readOnlyHint=True`, `destructiveHint=False`, `idempotentHint=True` y `openWorldHint=False`, más un `title` legible (helper `read_only`). `set_switch_state`, que cambia el estado de un actuador, declara `readOnlyHint=False` y `destructiveHint=True` (helper `actuator_command`); sigue siendo idempotente porque fija un estado explícito (`on`/`off`). Los clientes usan estas pistas, por ejemplo, para pedir o no confirmación antes de invocar: son determinantes en la tool destructiva.
- **Errores con `isError`:** una falla de ejecución (dispositivo no registrado, rango de fechas invertido, InfluxDB caído, descripción no identificada) se informa lanzando `ToolError`, que el SDK convierte en un resultado con `isError: true`. Así el modelo sabe que la llamada falló y puede corregirse, en lugar de tomar el mensaje como un dato. "No hay lecturas en ese rango" **no** es un error: es una respuesta válida.
- **Tools asíncronas sin bloquear al servidor:** una función `def` es síncrona: su ejecución no avanza hasta que termina. Una función `async def` es asíncrona: en cada `await` puede quedar en pausa esperando un resultado, y mientras tanto el servidor atiende otras solicitudes. Mientras una tool espera (hasta 2 s por el mensaje retenido, o una consulta a InfluxDB) el servidor tiene que poder atender a otros clientes. Las tools son `async` y el I/O bloqueante se ejecuta en un hilo aparte con `run_blocking` (`anyio.to_thread`). Con la versión 1 del SDK esto era imprescindible, porque ejecutaba las tools síncronas dentro de su bucle de eventos; la versión 2 ya ejecuta las funciones `def` en un hilo, pero las tools siguen siendo `async` porque comparten funciones asíncronas (validación, resolvers).
- El **valor de retorno** es una oración en lenguaje natural, no un JSON crudo: reduce el trabajo de interpretación que le queda al LLM. El SDK además la publica como salida estructurada (`structuredContent` con un campo `result`); el formato completo de las respuestas se explica en 3.2.1.
- **Validación del `device_id`:** el `device_id` se inserta dentro del texto de las consultas Flux (y en los tópicos MQTT). Como ese valor lo redacta el LLM a partir del mensaje del usuario, un valor con comillas y operadores de Flux podría cerrar el filtro y agregar instrucciones propias (inyección de consultas): por ejemplo, leer datos de otros dispositivos. Escribir puntos falsos con `to()` no sería posible, porque el servidor se autentica con un usuario de solo lectura (`mcp_reader`, sección 3.4). Además del patrón del esquema, `validate_device_id` lleva el id a su forma canónica (minúsculas y MAC sin separadores, `canonical_device_id`), lo valida con `is_safe_device_id` (exactamente 12 caracteres hexadecimales en minúsculas: no hay excepciones para los ids de los dispositivos simulados, que usan el mismo formato) y verifica que esté registrado con el tipo de la tool (`find_registered_device`), de modo que un id desconocido se informa como tal y no como "no hay datos" (ver 06, sección 2.5). Las fechas se convierten a un formato fijo en vez de insertarse tal cual.

#### 3.2.1. Formato de las respuestas según el protocolo

Lo que sigue se contrastó con la especificación MCP en su última revisión, **2026-07-28** ([Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)). Las palabras DEBE, DEBERÍA y PUEDE traducen los términos normativos de la especificación (RFC 2119).

**Qué define el protocolo en el resultado de `tools/call`**

| Campo | Qué es | Regla de la especificación |
|---|---|---|
| `content` | Contenido **no estructurado**: lista de bloques (`text`, `image`, `audio`, enlaces o recursos embebidos). Es lo que lee el LLM. | Puede tener varios ítems de distintos tipos. |
| `structuredContent` | Contenido **estructurado**: un valor JSON producido por el servidor para que lo procese código, no el modelo. | Debe cumplir el `outputSchema` de la tool si lo tiene. En esta revisión puede ser cualquier valor JSON; en la anterior (2025-06-18) tenía que ser un objeto. |
| `outputSchema` (en `tools/list`) | JSON Schema opcional de la salida estructurada. | El servidor **DEBE** devolver resultados estructurados que lo cumplan; el cliente **DEBERÍA** validarlos. |
| `isError` | Marca que la ejecución de la tool falló. | Los errores de ejecución se informan acá, no como error del protocolo. |
| `resultType` | Indica que el resultado está completo (`"complete"`) o que el servidor necesita más datos del cliente (`InputRequiredResult`). | Nuevo en esta revisión. |

- **Compatibilidad hacia atrás:** una tool que devuelve contenido estructurado **DEBERÍA** devolver además el JSON serializado en un bloque `text` de `content`, para los clientes que no entienden `structuredContent`.
- **Dos tipos de error:** los *errores de protocolo* (tool desconocida, pedido mal formado, falla del servidor) se devuelven como errores JSON-RPC (`"error": {"code": -32602, ...}`). Los *errores de ejecución* (falla de una API, entrada inválida, regla de negocio) se devuelven dentro del resultado con `isError: true`, y el cliente **DEBERÍA** pasárselos al modelo para que se corrija.

**Cómo lo cumple SensorHub**

- Las tools devuelven un `str` (una oración). Como la tool declara un retorno de tipo `str`, el SDK lo publica en `content` (bloque `text`) y lo envuelve en `structuredContent` como `{"result": "<la oración>"}`. El `outputSchema` que publica en `tools/list` es:

  ```json
  {"type": "object", "properties": {"result": {"type": "string", "title": "Result"}}, "required": ["result"], "title": "get_switch_stateOutput"}
  ```

  El texto de `content` y el de `structuredContent.result` son el mismo, lo que cumple la regla de compatibilidad hacia atrás.
- Las fallas de ejecución lanzan `ToolError`, que el SDK convierte en un resultado con `isError: true` (sin `structuredContent`, solo el mensaje en `content`).

**Ejemplos reales** (respuestas del servidor a `tools/call`, con el encabezado `MCP-Protocol-Version: 2026-07-28`; se omite `_meta.serverInfo`, que el SDK agrega en algunas respuestas):

*Éxito*: `get_switch_state` con `device_id = cccccccccccc` (el switch simulado):

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {"type": "text", "text": "El switch 'cccccccccccc' está apagado ('off', confirmado a las 2026-11-07 22:07:43 UTC)."}
    ],
    "isError": false,
    "resultType": "complete",
    "structuredContent": {
      "result": "El switch 'cccccccccccc' está apagado ('off', confirmado a las 2026-11-07 22:07:43 UTC)."
    }
  }
}
```

*Error de ejecución*: `get_switch_state` con un `device_id` que no está registrado. El mensaje le dice al modelo cómo corregirse (llamar a `resolve_device_id`):

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {"type": "text", "text": "Error executing tool get_switch_state: 'zzzz' no corresponde a ningún actuador switch registrado. Si el usuario nombró el dispositivo por un lugar o un apodo, obtener primero el device_id con resolve_device_id."}
    ],
    "isError": true,
    "resultType": "complete"
  }
}
```

**Verificación de cumplimiento**

| Requisito de la especificación | Evidencia en las respuestas |
|---|---|
| `content` con bloques tipados | `content[0].type = "text"` en los dos casos |
| `structuredContent` conforme al `outputSchema` | `{"result": <string>}` cumple el esquema `{"result": string}` (requerido) |
| JSON serializado también en `content` por compatibilidad | El bloque `text` repite el mismo mensaje que `structuredContent.result` |
| Errores de ejecución con `isError: true` | El caso 2 |
| Errores de protocolo como errores JSON-RPC | Un pedido sin las claves obligatorias de `_meta` devuelve `"error": {"code": -32602, ...}`. **Excepción:** llamar a una tool inexistente devuelve un resultado con `isError: true` y el texto `Unknown tool: <nombre>`, en lugar del error JSON-RPC que describe la especificación. Es el comportamiento del SDK (v2.3.0), no del código de SensorHub, y no afecta a las tools propias. |

### 3.3. Clientes hacia los backends del stack

- `InfluxDBClient` (paquete `influxdb-client`, en `influx_client.py`): ejecuta las consultas Flux contra el bucket de InfluxDB. Se autentica con el usuario de solo lectura (`INFLUXDB_USERNAME` / `INFLUXDB_PASSWORD`, ver [[04. Infraestructura y Pipeline|04-Infraestructura-y-Pipeline-EMQX-InfluxDB]], sección 2.3): la biblioteca abre una sesión en la primera consulta y se reutiliza. La sesión vence tras 60 minutos sin uso (u otro valor definido) y la biblioteca no vuelve a abrirla sola, así que `_query` descarta la cookie ante un `401` y reintenta una vez. Se crea una vez en el lifespan; las consultas reutilizadas por las tools (`query_latest_climate`, `query_field_aggregate`, `query_latest_telemetry`) reciben ese cliente como primer argumento.
- `paho.mqtt.client` (paquete `paho-mqtt`, en `mqtt_client.py`): se usa para leer mensajes retenidos con `fetch_mqtt_retained` (sección 4) y para publicar comandos y esperar la confirmación de los actuadores con `publish_command_and_wait_feedback` (camino de comando, usado por `set_switch_state`). Todos los clientes se crean con `get_mqtt_client()`, que les carga el usuario y la contraseña del MCP (`username_pw_set`), porque el broker rechaza conexiones sin credenciales ([[04. Infraestructura y Pipeline|04-Infraestructura-y-Pipeline-EMQX-InfluxDB]], sección 2.1).

Ambas bibliotecas son síncronas; por eso las tools las ejecutan con `run_blocking` (sección 3.2).

### 3.4. Configuración por variables de entorno

Siguiendo el mismo esquema de parametrizado que los demás componentes del stack, toda la configuración se carga con `python-dotenv` desde un archivo `.env` (excluido de Git), versionado con `.env.example` documentando las claves esperadas:

| Variable | Propósito |
| :--- | :--- |
| `MQTT_BROKER_HOST` / `MQTT_BROKER_PORT` | Dirección del broker EMQX |
| `MQTT_USERNAME` / `MQTT_PASSWORD` | Usuario MQTT del MCP (por defecto `mcp`): los mismos `MQTT_MCP_USERNAME` / `MQTT_MCP_PASSWORD` de `Stack/.env`. La contraseña es obligatoria: el `docker-compose.yml` no levanta el contenedor sin ella |
| `INFLUXDB_URL` / `ORG` / `BUCKET` | Ubicación de la base de series temporales |
| `INFLUXDB_USERNAME` / `INFLUXDB_PASSWORD` | Usuario de solo lectura de InfluxDB (por defecto `mcp_reader`): los mismos `INFLUXDB_READER_USERNAME` / `INFLUXDB_READER_PASSWORD` de `Stack/.env`. La contraseña es obligatoria, igual que la MQTT |
| `MCP_HOST` / `MCP_PORT` / `MCP_HTTP_PATH` | Bind del servidor MCP y path del endpoint Streamable HTTP |
| `MCP_STATELESS_HTTP` | Modo stateless para clientes de revisiones anteriores a 2026-07-28 (por defecto `false`; ver sección 3.1) |
| `MCP_ALLOWED_HOSTS` / `MCP_ALLOWED_ORIGINS` | Hosts y orígenes aceptados (protección contra DNS rebinding); admiten el comodín de puerto `host:*`. Para exponer el servidor con un túnel hay que agregar su dominio |
| `MCP_AUTH_TOKEN` | Token fijo que los clientes envían como `Authorization: Bearer <token>`. Obligatorio: el servidor no arranca sin él (sección 5) |
| `DEVICE_REGISTRY_PATH` (opcional) | Ruta del registro de dispositivos; por defecto, `devices.csv` en la raíz de `MCP/` |

### 3.5. Punto de entrada y transporte (`main.py`)

```python
import uvicorn

from . import resources, tools  # registran resources y tools al importarse
from .auth import BearerTokenMiddleware
from .mcp_app import HTTP_TRANSPORT_OPTIONS, mcp

def main() -> None:
    options = {k: v for k, v in HTTP_TRANSPORT_OPTIONS.items() if k != "port"}
    app = mcp.streamable_http_app(**options)
    app.add_middleware(BearerTokenMiddleware)   # exige el token en cada pedido
    uvicorn.run(app, host=MCP_HOST, port=MCP_PORT)
```

Se ejecuta con `python -m sensorhub_mcp` (o como contenedor, ver `MCP/README.md`). Importar `resources` y `tools` antes de armar la aplicación es lo que los registra: sin ese import, ninguno quedaría expuesto aunque el código exista. `uvicorn.run()` arranca el servidor HTTP con la aplicación del SDK (envuelta con el middleware de autenticación, sección 5), exponiendo el endpoint MCP en `http://<MCP_HOST>:<MCP_PORT><MCP_HTTP_PATH>` (por defecto `/mcp`).

### 3.6. Resource y elicitation

- **Resource `sensorhub://device-types`** (`resources.py`): catálogo fijo de tipos de dispositivo (qué mide cada uno y qué tools lo consultan), en JSON. Es contexto de solo lectura, no una acción con argumentos, por eso es un Resource y no una tool (06, sección 2.2). Los `device_id` concretos **no** se exponen así: crecen con cada dispositivo y se resuelven con `resolve_device_id`.

  **Por qué el nombre lleva `sensorhub://`.** El estándar exige que cada resource se identifique con una URI (*«Each resource is uniquely identified by a URI»*, [Resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources)) y que los esquemas propios respeten el [RFC 3986](https://datatracker.ietf.org/doc/html/rfc3986). Por eso el nombre lleva un esquema propio, `sensorhub:`, que indica que el contenido se obtiene pidiéndoselo a este servidor; un nombre sin esquema como `device-types` no sería una URI válida. Las tools, en cambio, se identifican por un nombre simple (`name`), no por una URI.
- **Elicitation en `resolve_device_id`, con resolvers:** si la descripción no coincide con ningún dispositivo y el cliente soporta elicitation, se le pide al usuario que elija entre los dispositivos registrados (un campo con `enum` de nombres amigables). Se implementa con el mecanismo de **resolvers** del SDK v2: un parámetro de la tool anotado `Annotated[ElicitationResult[Any], Resolve(_resolve_description)]` (que no forma parte del esquema que ve el modelo) se completa ejecutando antes el resolver, que devuelve el `device_id` si lo encuentra o un pedido `Elicit(mensaje, esquema)` si hace falta preguntar. El SDK elige el transporte según el protocolo negociado:
  - **Revisión 2026-07-28:** patrón *multi round-trip*. El servidor responde con un `InputRequiredResult` que lleva la pregunta; el cliente consulta al usuario y reintenta la llamada con la respuesta. No necesita sesión.
  - **Revisiones anteriores:** el servidor envía una solicitud `elicitation/create` durante la llamada, lo que requiere sesión (no funciona en modo stateless).

  Si el usuario elige, la tool devuelve ese `device_id`; si el cliente no soporta elicitation o el usuario rechaza o cancela, la tool responde con `isError` y el modelo le pregunta al usuario. Es el mecanismo estándar para pedir un dato al usuario desde el servidor, en lugar de devolver una pregunta como si fuera un resultado.

---

## 4. Por qué las decisiones de Retain, QoS y Timestamp del Stack condicionan el diseño de cada Tool

Las decisiones documentadas en [[03. Contrato de Mensajería MQTT|03-Contrato-de-Mensajeria-MQTT]] (sección 6: qué topics tienen `retain`, qué payloads llevan `ts`) no son un detalle de infraestructura aislado del servidor MCP — determinan directamente **qué le conviene hacer a cada tool** para resolver una consulta. No es lo mismo diseñar una tool de lectura cuando el único dato confiable vive en InfluxDB, que cuando el propio broker ya guarda "el último valor conocido, con su hora real" accesible por una simple suscripción.

### El caso concreto de la lectura del valor actual (`get_current_climate`)

En el diseño inicial de esta tool, que solo devolvía la temperatura, el tópico `dht/telemetry` tenía `retain=false` y el payload no llevaba `ts`. En ese contexto, consultar InfluxDB era la única opción razonable:

- Sin `retain`, suscribirse al tópico no garantizaba recibir nada — el dispositivo solo publica cada N segundos, y un suscriptor nuevo podía quedarse esperando sin ningún valor.
- Aunque hubiera tenido `retain`, sin `ts` en el payload no había forma de saber si ese último valor retenido tenía 2 segundos o 10 horas (ver el análisis completo en 03, sección 6, subsección DHT).

InfluxDB, en cambio, sí guardaba un timestamp confiable por cada escritura — por eso la tool consulta Influx y devuelve ese timestamp junto con el valor, en vez de asumir que el dato es "actual".

### Qué cambia ahora que DHT tiene `retain=true` y `ts` en el payload

Con la decisión actual (DHT con `retain=true`, payload con `ts` real en milisegundos), el cálculo para esta tool — y para cualquier tool de lectura equivalente que se agregue a futuro — cambia: ahora **sí tiene sentido que la tool intente primero la suscripción MQTT** antes de ir a InfluxDB:

1. Suscribirse (o hacer un `MQTT_SUBSCRIBE` puntual) a `sensorhub/dht/<device_id>/telemetry` — gracias a `retain=true`, el broker entrega inmediatamente el último mensaje conocido, sin esperar a que el dispositivo publique de nuevo.
2. Leer el `ts` de ese mensaje y compararlo contra la hora actual. Si la diferencia es razonable (por ejemplo, del orden del intervalo de publicación esperado), se puede responder con ese valor sin tocar InfluxDB — menor latencia, un servicio menos de por medio (ver el análisis de qué pasa si InfluxDB está caído, en 03 sección 6, Variable 4).
3. Si el `ts` resulta demasiado viejo (dispositivo caído, nada retenido todavía, o la diferencia supera un umbral razonable), o si la consulta necesita algo que un solo valor no puede dar (un promedio, un rango histórico, "¿cuánto subió en la última hora?"), ahí sí corresponde caer a InfluxDB — que sigue siendo la única fuente para ese tipo de preguntas.

Este orden está invertido respecto al diseño original a propósito: antes, ir primero por MQTT no tenía ningún sentido (no había nada confiable que leer ahí); ahora, es la vía más barata y más rápida para el caso común ("¿cuál es la temperatura ahora?"), y InfluxDB queda como respaldo para lo que un simple "último valor" no puede responder.

**Cómo quedó implementado.** `get_current_climate` devuelve temperatura y humedad juntas, porque vienen en el mismo payload (ver 06, sección 3.1), y aplica el orden descripto arriba con estos valores concretos:

- `fetch_mqtt_retained` se suscribe al tópico en cada llamada y espera el mensaje retenido como máximo 2 s (`MQTT_SUBSCRIBE_TIMEOUT_SECONDS`). Si no llega, o si el payload no trae `temperature`, `humidity` y `ts`, la tool consulta el último punto en InfluxDB (últimas 24 h).
- Si el mensaje retenido llega pero su `ts` tiene más de 30 s (`MQTT_STALE_AFTER_SECONDS`), la tool **no** cae a InfluxDB: devuelve ese valor con su hora y agrega la advertencia de que el sensor podría estar desconectado. InfluxDB tendría el mismo último punto, así que consultarlo no daría un dato más nuevo; lo útil es avisar la antigüedad.

Medido sobre el stack local con los simuladores, la lectura por mensaje retenido responde con una mediana de ≈ 4,5 ms, contra ≈ 16 a 44 ms de las tools que consultan InfluxDB.

### Por qué esto no es automático para cualquier tool

Esta misma lógica **no aplica igual a todas las tools** — depende pura y exclusivamente de qué `retain`/`ts` tiene el tópico del que esa tool necesita leer (ver el "Resumen de decisiones por dispositivo" en 03, sección 6):

- Una tool que preguntara *"¿cuál fue el último movimiento del PIR?"* no podría aplicar este mismo patrón hoy: `pir/telemetry` mantiene `retain=false`, así que no hay nada retenido para leer por suscripción. Esa tool seguiría dependiendo de InfluxDB (o, alternativamente, de mantener un último valor en memoria del propio proceso del servidor MCP si se suscribe de forma persistente al tópico desde que arranca).
- Una tool sobre el estado del switch (`switch/telemetry`, `retain=true` desde siempre, y ya con `ts`) sí podría aplicar el mismo patrón que `get_current_climate`.
- Una tool sobre disponibilidad (`status`, `retain=true`) también puede, y es lo que hace `is_device_online` (ver 06, sección 3.4): lee el mensaje retenido y no consulta InfluxDB. La salvedad es la mitad "offline" del canal, porque el Last Will no trae `ts` propio (ver 03, sección 6, subsección Status). Se evaluó usar la hora de recepción del mensaje en el propio servidor MCP, pero al tratarse de un mensaje *retenido* esa hora es la de la consulta y no la de la caída, así que la tool informa que el dispositivo no está conectado sin dar una hora. Para saber desde cuándo hay que ir a la serie histórica, que es lo que hace `get_device_availability`.

En resumen: antes de decidir cómo debe leer una tool nueva, hay que mirar primero qué garantías tiene el tópico MQTT del que depende — `retain`, QoS y si el payload trae `ts` — porque esas tres decisiones, tomadas en el Stack, son las que determinan si "leer por MQTT" es una opción válida o si InfluxDB sigue siendo la única fuente confiable.

---

## 5. Autenticación

El servidor exige un token fijo en cada pedido: `Authorization: Bearer <MCP_AUTH_TOKEN>`. Es un único secreto compartido, declarado en el `.env` del MCP; sin él, o con uno distinto, el servidor responde `401`. Con el servidor accesible desde internet, la URL sola no alcanza para invocar las tools.

- **Implementación (`auth.py`):** un middleware ASGI que compara el token con `hmac.compare_digest` (comparación en tiempo constante). Por eso `main.py` arma la aplicación HTTP con `mcp.streamable_http_app()` y la sirve con uvicorn, en lugar de usar `mcp.run()`: es la forma de envolverla con el middleware. No hay metadatos de OAuth, login, usuarios ni sesiones.
- **Clientes:** claude.ai permite cargar encabezados fijos (*Request headers*) en un conector personalizado, para servidores que se autentican con una API key o un bearer token en lugar de OAuth ([documentación](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp)). Claude Code lo recibe con `--header`, y el MCP Inspector, en *Custom Headers*.
- **Generación y rotación:** `openssl rand -hex 32`. Para rotarlo, se cambia `MCP_AUTH_TOKEN` en `MCP/.env`, se recrea el contenedor y se actualiza en cada cliente.
- **Limitaciones:** el token es compartido (no distingue usuarios), no vence y no hay permisos por tool: quien lo tenga puede invocar todas, incluidas las que operan actuadores. Va solo en el `.env` (ignorado por Git) y en la configuración del conector, y siempre sobre HTTPS (Tailscale Funnel termina el TLS; ver la Bitácora).

### 5.1. Qué es un middleware ASGI y cómo se usa acá

**ASGI** es la interfaz estándar de Python entre un servidor web asíncrono (acá, uvicorn) y la aplicación que atiende los pedidos (acá, la aplicación Starlette que devuelve `mcp.streamable_http_app()`). Una aplicación ASGI es una función `async` que recibe `scope` (datos del pedido, como los headers), `receive` (para leer el cuerpo) y `send` (para responder).

Un **middleware ASGI** es una aplicación ASGI que envuelve a otra: recibe el pedido antes que ella y decide si lo deja pasar (`await self.app(scope, receive, send)`) o si responde él mismo sin llamarla. En SensorHub, `BearerTokenMiddleware` envuelve a la aplicación del servidor MCP y ejecuta este recorrido en cada pedido HTTP:

```text
cliente → uvicorn → BearerTokenMiddleware ──(token correcto)──→ aplicación MCP (tools, resources)
                          │
                          └─(falta o es incorrecto)──→ responde 401 y el pedido no llega al MCP
```

Así la verificación del token queda en un solo lugar (`auth.py`), se aplica a todas las rutas del servidor y las tools no saben que existe.

### 5.2. Respaldo en la documentación

La implementación sigue los patrones de la documentación oficial de Starlette y del SDK de MCP:

- **El SDK devuelve una aplicación ASGI.** Según la [documentación del SDK de Python (Add to an existing app)](https://py.sdk.modelcontextprotocol.io/run/asgi/), `mcp.streamable_http_app()` devuelve una aplicación Starlette, y cualquier servidor ASGI (uvicorn, Hypercorn) puede hospedarla. Es lo que hace `main.py`.
- **Middleware HTTP = middleware de Starlette.** La [página de middleware del SDK](https://py.sdk.modelcontextprotocol.io/advanced/middleware/) aclara que el middleware propio del SDK corre sobre los mensajes MCP, después del transporte (y está marcado como provisional), y que el middleware de Starlette sobre `streamable_http_app()` es el que ve el pedido HTTP. El token se verifica a nivel HTTP, por eso se usa el segundo.
- **Forma del middleware.** La documentación de Starlette ([Writing pure ASGI middleware](https://starlette.dev/middleware/#writing-pure-asgi-middleware)) define la clase con `__init__(self, app)` y `async def __call__(self, scope, receive, send)`. El ejemplo [Sending eager responses](https://starlette.dev/middleware/#sending-eager-responses) muestra el patrón que usa `auth.py`: ignorar lo que no es HTTP (`scope["type"] != "http"`) y responder sin llamar a la aplicación interna.

```python
# Ejemplo de la documentación de Starlette (Sending eager responses)
class RedirectsMiddleware:
    def __init__(self, app, path_mapping: dict):
        self.app = app
        self.path_mapping = path_mapping

    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":
            await self.app(scope, receive, send)
            return

        url = URL(scope=scope)
        if url.path in self.path_mapping:
            url = url.replace(path=self.path_mapping[url.path])
            response = RedirectResponse(url, status_code=301)
            await response(scope, receive, send)
            return

        await self.app(scope, receive, send)
```

**Lo que la documentación no cubre.** Ni el SDK ni Starlette traen un ejemplo de token fijo; lo que hicimos es combinar los dos patrones anteriores. Además, el mecanismo propio del SDK para autenticar (`token_verifier` junto con `AuthSettings`) está pensado para OAuth: exige un `issuer_url` y publica los metadatos de recurso protegido, y el `401` los anuncia en `WWW-Authenticate`. Por eso no lo usamos. La [especificación de autorización de MCP](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) dice que la autorización es *OPTIONAL*, y que las implementaciones sobre HTTP *Deberian* seguir su flujo OAuth. Un token fijo es una desviación consciente de esa recomendación, que se apoya en que claude.ai permite cargar encabezados fijos en los conectores personalizados. Lo que sí respeta de la especificación: los tokens viajan en el header `Authorization` (nunca en la URL, que la especificación prohíbe) y un token inválido recibe `401`.
