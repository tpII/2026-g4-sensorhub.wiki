# Servidor MCP e Integración con LLMs

## 1. El Rol del Protocolo MCP en SensorHub

El **Model Context Protocol (MCP)** es un estándar abierto (impulsado por Anthropic, basado en **JSON-RPC 2.0**) que define un contrato uniforme para que un modelo de lenguaje descubra e invoque capacidades expuestas por un servidor externo, sin que el LLM necesite conocer de antemano los detalles de implementación de cada sistema con el que interactúa.

Un servidor MCP declara sus capacidades a través de tres primitivas (ya introducidas en [[02. Tecnologías y Conceptos Clave|02-Tecnologias-y-Conceptos-Clave]]):

- **Tools (Herramientas):** funciones ejecutables con una firma tipada (se traduce a JSON Schema) que el LLM invoca con argumentos concretos. Es la primitiva que usa SensorHub casi en su totalidad, ya que las acciones sobre los dispositivos (consultar temperatura, prender una luz) son naturalmente llamadas a función.
- **Resources (Recursos):** contenido de solo lectura que el cliente puede adjuntar al contexto del LLM sin que medie una decisión de "ejecución" por parte del modelo. SensorHub expone `sensorhub://device-types`, el catálogo de tipos de dispositivo (ver 06, sección 2.2).
- **Prompts (Plantillas):** flujos de interacción predefinidos que el cliente puede sugerir al usuario. Fuera de alcance por ahora.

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
| Latencia esperada | Síncrona, request/response | Asíncrona por naturaleza (pub/sub) |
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

El código vive en el paquete `MCP/sensorhub_mcp/`, separado en módulos (`mcp_app.py`, `tools/`, `resources.py`, `mqtt_client.py`, `influx_client.py`, `devices.py`, `config.py`, `timeutils.py`, `main.py`) y el paquete `auth/` con la autenticación OAuth (sección 5).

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

En la versión 2 del SDK, el constructor solo recibe lo que describe al servidor; las opciones del transporte se pasan a `mcp.run()` (sección 3.5).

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
- **Anotaciones de la tool** (`ToolAnnotations`): todas las tools actuales declaran `readOnlyHint=True`, `destructiveHint=False`, `idempotentHint=True` y `openWorldHint=False`, más un `title` legible. Los clientes usan estas pistas, por ejemplo, para pedir o no confirmación antes de invocar; van a ser determinantes cuando exista `set_switch_state`, que es destructiva.
- **Errores con `isError`:** una falla de ejecución (dispositivo no registrado, rango de fechas invertido, InfluxDB caído, descripción no identificada) se informa lanzando `ToolError`, que el SDK convierte en un resultado con `isError: true`. Así el modelo sabe que la llamada falló y puede corregirse, en lugar de tomar el mensaje como un dato. "No hay lecturas en ese rango" **no** es un error: es una respuesta válida.
- **Tools asíncronas sin bloquear al servidor:** una función `def` es síncrona: su ejecución no avanza hasta que termina. Una función `async def` es asíncrona: en cada `await` puede quedar en pausa esperando un resultado, y mientras tanto el servidor atiende otras solicitudes. Mientras una tool espera (hasta 2 s por el mensaje retenido, o una consulta a InfluxDB) el servidor tiene que poder atender a otros clientes. Las tools son `async` y el I/O bloqueante se ejecuta en un hilo aparte con `run_blocking` (`anyio.to_thread`). Con la versión 1 del SDK esto era imprescindible, porque ejecutaba las tools síncronas dentro de su bucle de eventos; la versión 2 ya ejecuta las funciones `def` en un hilo, pero las tools siguen siendo `async` porque comparten funciones asíncronas (validación, resolvers).
- El **valor de retorno** es una oración en lenguaje natural, no un JSON crudo: reduce el trabajo de interpretación que le queda al LLM. El SDK además la publica como salida estructurada (`structuredContent` con un campo `result`).
- **Validación del `device_id`:** el `device_id` se inserta dentro del texto de las consultas Flux (y en los tópicos MQTT). Como ese valor lo redacta el LLM a partir del mensaje del usuario, un valor con comillas y operadores de Flux podría cerrar el filtro y agregar instrucciones propias (inyección de consultas): leer datos de otros dispositivos o, dado que el servidor usa el token de administrador, escribir puntos falsos con `to()`. Además del patrón del esquema, `validate_device_id` lleva el id a su forma canónica (minúsculas y MAC sin separadores, `canonical_device_id`), lo valida con `is_safe_device_id` y verifica que esté registrado con el tipo de la tool (`find_registered_device`), de modo que un id desconocido se informa como tal y no como "no hay datos" (ver 06, sección 2.5). Las fechas se convierten a un formato fijo en vez de insertarse tal cual. Como mejora queda usar un token de InfluxDB de solo lectura.

### 3.3. Clientes hacia los backends del stack

- `InfluxDBClient` (paquete `influxdb-client`, en `influx_client.py`): ejecuta las consultas Flux contra el bucket de InfluxDB. Se crea una vez en el lifespan; las consultas reutilizadas por las tools (`query_latest_climate`, `query_field_aggregate`, `query_latest_telemetry`) reciben ese cliente como primer argumento.
- `paho.mqtt.client` (paquete `paho-mqtt`, en `mqtt_client.py`): hoy se usa para leer mensajes retenidos con `fetch_mqtt_retained` (sección 4); más adelante servirá también para publicar comandos y esperar la confirmación de los actuadores en el camino de comando. Todos los clientes se crean con `get_mqtt_client()`, que les carga el usuario y la contraseña del MCP (`username_pw_set`), porque el broker rechaza conexiones sin credenciales ([[04. Infraestructura y Pipeline|04-Infraestructura-y-Pipeline-EMQX-InfluxDB]], sección 2.1).

Ambas bibliotecas son síncronas; por eso las tools las ejecutan con `run_blocking` (sección 3.2).

### 3.4. Configuración por variables de entorno

Siguiendo el mismo esquema de parametrizado que los demás componentes del stack, toda la configuración se carga con `python-dotenv` desde un archivo `.env` (excluido de Git), versionado con `.env.example` documentando las claves esperadas:

| Variable | Propósito |
| :--- | :--- |
| `MQTT_BROKER_HOST` / `MQTT_BROKER_PORT` | Dirección del broker EMQX |
| `MQTT_USERNAME` / `MQTT_PASSWORD` | Usuario MQTT del MCP (por defecto `mcp`): los mismos `MQTT_MCP_USERNAME` / `MQTT_MCP_PASSWORD` de `Stack/.env`. La contraseña es obligatoria: el `docker-compose.yml` no levanta el contenedor sin ella |
| `INFLUXDB_URL` / `TOKEN` / `ORG` / `BUCKET` | Credenciales y ubicación de la base de series temporales |
| `MCP_HOST` / `MCP_PORT` / `MCP_HTTP_PATH` | Bind del servidor MCP y path del endpoint Streamable HTTP |
| `MCP_STATELESS_HTTP` | Modo stateless para clientes de revisiones anteriores a 2026-07-28 (por defecto `false`; ver sección 3.1) |
| `MCP_ALLOWED_HOSTS` / `MCP_ALLOWED_ORIGINS` | Hosts y orígenes aceptados (protección contra DNS rebinding); admiten el comodín de puerto `host:*`. Para exponer el servidor con un túnel hay que agregar su dominio |
| `MCP_AUTH_ENABLED` | Autenticación OAuth (por defecto `true`; con `false` el servidor queda abierto, solo para desarrollo). Ver sección 5 |
| `MCP_PUBLIC_URL` | URL pública sin path: *issuer* de OAuth y, con `MCP_HTTP_PATH`, el recurso protegido |
| `MCP_AUTH_PASSWORD` / `MCP_AUTH_SECRET` | Contraseña de la pantalla de login y clave de firma de tokens y clientes (sección 5.5) |
| `DEVICE_REGISTRY_PATH` (opcional) | Ruta del registro de dispositivos; por defecto, `devices.csv` en la raíz de `MCP/` |

### 3.5. Punto de entrada y transporte (`main.py`)

```python
from . import resources, tools  # registran resources y tools al importarse
from .mcp_app import HTTP_TRANSPORT_OPTIONS, mcp

def main() -> None:
    mcp.run(transport="streamable-http", **HTTP_TRANSPORT_OPTIONS)
```

Se ejecuta con `python -m sensorhub_mcp` (o como contenedor, ver `MCP/README.md`). Importar `resources` y `tools` antes de `mcp.run()` es lo que los registra: sin ese import, ninguno quedaría expuesto aunque el código exista. `mcp.run()` arranca el servidor HTTP embebido del SDK, exponiendo el endpoint MCP en `http://<MCP_HOST>:<MCP_PORT><MCP_HTTP_PATH>` (por defecto `/mcp`).

### 3.6. Resource y elicitation

- **Resource `sensorhub://device-types`** (`resources.py`): catálogo fijo de tipos de dispositivo (qué mide cada uno y qué tools lo consultan), en JSON. Es contexto de solo lectura, no una acción con argumentos, por eso es un Resource y no una tool (06, sección 2.2). Los `device_id` concretos **no** se exponen así: crecen con cada dispositivo y se resuelven con `resolve_device_id`.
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
- Una tool sobre disponibilidad (`status`, `retain=true`) también podría — con la salvedad de que la mitad "offline" de ese canal (el Last Will) no trae `ts` propio, así que esa rama específica debería interpretarse con la hora de recepción del mensaje en el propio servidor MCP, no con un campo del payload (ver 03, sección 6, subsección Status).

En resumen: antes de decidir cómo debe leer una tool nueva, hay que mirar primero qué garantías tiene el tópico MQTT del que depende — `retain`, QoS y si el payload trae `ts` — porque esas tres decisiones, tomadas en el Stack, son las que determinan si "leer por MQTT" es una opción válida o si InfluxDB sigue siendo la única fuente confiable.

---

## 5. Autenticación del servidor MCP (OAuth 2.1)

### 5.1. Por qué hace falta

Para usar SensorHub desde modelos en la nube (claude.ai, ChatGPT), el servidor MCP tiene que ser alcanzable desde internet. Sin autenticación, cualquiera que conozca la URL podría consultar los sensores y, sobre todo, operar los actuadores (`set_switch_state`). Hacía falta algo que cumpliera estos requisitos:

- **Funcionar con claude.ai y ChatGPT**, que se conectan como "conectores" remotos.
- **Un solo usuario**, sin permisos ni roles: quien entra tiene acceso a todas las tools.
- **Arranque en frío solo con el `.env`**, sin base de datos ni volumen.
- **Logica separada del resto del servidor**, para poder reemplazarlo o desactivarlo sin tocar las tools.

### 5.2. Qué dice el estándar:

**Qué es OAuth 2.1.** OAuth es el protocolo estándar para que una aplicación (el *cliente*) obtenga acceso a un recurso en nombre de un usuario sin conocer su contraseña. Es lo que se usa, por ejemplo, al "iniciar sesión con Google" en otra aplicación. Participan cuatro partes:

- El **usuario**, dueño del recurso.
- El **cliente**, que quiere usar el recurso: acá, claude.ai o ChatGPT.
- El **servidor de autorización**, que identifica al usuario y emite los tokens.
- El **servidor de recursos**, que recibe los pedidos y verifica el token: acá, el servidor MCP.

En el flujo *authorization code*, el que se usa acá:

1. El cliente manda al usuario al servidor de autorización.
2. El usuario inicia sesión ahí.
3. El cliente recibe un código y lo canjea por un **access token**.
4. Con ese token, el cliente llama al servidor de recursos.

El access token vence pronto; para obtener otro sin pedir login de nuevo, el cliente usa un **refresh token**. La contraseña nunca pasa por el cliente.

OAuth 2.1 ([borrador IETF](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)) no es un protocolo nuevo. Consolida OAuth 2.0 ([RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749)) con las buenas prácticas de seguridad publicadas después:

- **PKCE** ([RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636)) pasa a ser obligatorio en el flujo *authorization code*: evita que alguien que intercepte el código pueda canjearlo.
- Se eliminan dos flujos inseguros: *implicit*, que entregaba el token directamente en la URL, y *password*, en el que el cliente recibía la contraseña del usuario.
- La `redirect_uri` tiene que coincidir exactamente con la registrada.
- Los tokens no pueden viajar en la URL.

Siguiendo la [especificación de autorización de MCP](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization), que es la que implementan los clientes. Sus puntos centrales:

- La autorización se basa en **OAuth 2.1**. El servidor MCP es un *servidor de recursos*: solo acepta *access tokens* emitidos por un *servidor de autorización*.
- El servidor MCP **debe** publicar sus *Protected Resource Metadata* ([RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728)). Ese documento indica qué servidor de autorización usar. Ante un pedido sin token, el servidor responde `401` con un encabezado `WWW-Authenticate` que apunta a esos metadatos. Así el cliente descubre solo cómo autenticarse, y al usuario le alcanza con la URL del servidor.
- El servidor de autorización publica sus propios metadatos ([RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414)): dónde están `/authorize`, `/token` y `/register`, y qué métodos soporta.
- El cliente obtiene un `client_id` con uno de tres mecanismos: *Client ID Metadata Documents* (CIMD, recomendado), registro previo o *Dynamic Client Registration* (DCR, [RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591)).
- El código de autorización se protege con **PKCE** (`S256`). El cliente indica para qué servidor quiere el token con el parámetro `resource` ([RFC 8707](https://datatracker.ietf.org/doc/html/rfc8707)).
- El servidor **debe** verificar que cada token fue emitido para él (la *audiencia*) y **no debe** aceptar ni reenviar tokens emitidos para otro (ver [*Token Passthrough*](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices#token-passthrough) en las buenas prácticas de seguridad).
- El token viaja en cada pedido en el encabezado `Authorization: Bearer <token>`. La especificación lo dice explícitamente: *"Access tokens MUST NOT be included in the URI query string"*.

**Cómo responde el servidor de SensorHub.** Estos son los pasos del descubrimiento probados con `curl` contra el servidor actual. Para correrlos se define la URL base:

```bash
# Contra el servidor público
U=https://mcp.sensorhub.wgr.com.ar
# o contra el contenedor local (las URLs de las respuestas igual salen con MCP_PUBLIC_URL)
U=http://localhost:8000
```

1. **Pedido sin token → `401`.** El encabezado `WWW-Authenticate` indica dónde están los metadatos del recurso:

   ```bash
   curl -si -X POST "$U/mcp" \
     -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
   ```

   ```http
   HTTP/1.1 401 Unauthorized
   content-type: application/json
   www-authenticate: Bearer error="invalid_token", error_description="Authentication required", resource_metadata="https://mcp.sensorhub.wgr.com.ar/.well-known/oauth-protected-resource/mcp"

   {"error": "invalid_token", "error_description": "Authentication required"}
   ```

   Un token inválido o vencido (`-H 'Authorization: Bearer abc.def'`) recibe la misma respuesta.

2. **Protected Resource Metadata (RFC 9728).** Dice cuál es el recurso protegido, qué servidor de autorización lo protege y que el token va solo en el encabezado:

   ```bash
   curl -s "$U/.well-known/oauth-protected-resource/mcp"
   ```

   ```json
   {
     "resource": "https://mcp.sensorhub.wgr.com.ar/mcp",
     "authorization_servers": ["https://mcp.sensorhub.wgr.com.ar"],
     "bearer_methods_supported": ["header"]
   }
   ```

   El servidor de autorización es el mismo dominio, porque está embebido en el servidor MCP (sección 5.3).

3. **Metadatos del servidor de autorización (RFC 8414).** Con ellos el cliente sabe a dónde mandar cada paso y que se exige PKCE `S256`:

   ```bash
   curl -s "$U/.well-known/oauth-authorization-server"
   ```

   ```json
   {
     "issuer": "https://mcp.sensorhub.wgr.com.ar",
     "authorization_endpoint": "https://mcp.sensorhub.wgr.com.ar/authorize",
     "token_endpoint": "https://mcp.sensorhub.wgr.com.ar/token",
     "registration_endpoint": "https://mcp.sensorhub.wgr.com.ar/register",
     "response_types_supported": ["code"],
     "grant_types_supported": ["authorization_code", "refresh_token"],
     "token_endpoint_auth_methods_supported": ["client_secret_post", "client_secret_basic"],
     "code_challenge_methods_supported": ["S256"]
   }
   ```

4. **Registro del cliente (DCR, RFC 7591).** El cliente se da de alta solo. El `client_id` que devuelve el servidor contiene los datos del cliente firmados (sección 5.5):

   ```bash
   curl -s -X POST "$U/register" -H 'Content-Type: application/json' \
     -d '{"client_name":"prueba curl","redirect_uris":["http://localhost:9999/callback"],"token_endpoint_auth_method":"none"}'
   ```

   ```json
   {
     "client_name": "prueba curl",
     "redirect_uris": ["http://localhost:9999/callback"],
     "token_endpoint_auth_method": "none",
     "grant_types": ["authorization_code", "refresh_token"],
     "response_types": ["code"],
     "application_type": "native",
     "client_id": "eNo9j9FqgjEMhV9l5Fr4EdFhX0VGiW22BmtT2lRQ8d2X_hvm7pBz…Kw1b_N3PZxB75oxFynuLdR9_6kqZUw3KMxZO5619CB0",
     "client_id_issued_at": 1793565631
   }
   ```

5. **Autorización.** Con el `client_id` y un desafío PKCE, `/authorize` redirige a la pantalla de login. Desde ahí sigue el navegador (sección 5.4):

   ```bash
   CID='<client_id del paso 4>'
   VERIFIER=$(openssl rand -base64 48 | tr '+/' '-_' | tr -d '=\n')
   CHALLENGE=$(printf %s "$VERIFIER" | openssl dgst -sha256 -binary | openssl base64 -A | tr '+/' '-_' | tr -d '=')
   curl -si -G "$U/authorize" \
     --data-urlencode "client_id=$CID" --data-urlencode response_type=code \
     --data-urlencode redirect_uri=http://localhost:9999/callback \
     --data-urlencode "code_challenge=$CHALLENGE" --data-urlencode code_challenge_method=S256 \
     --data-urlencode state=xyz --data-urlencode resource=https://mcp.sensorhub.wgr.com.ar/mcp
   ```

   ```http
   HTTP/1.1 302 Found
   cache-control: no-store
   location: https://mcp.sensorhub.wgr.com.ar/oauth/login?request=ekoZGnjTNLNCwtgl-whYPESNU7ahpwRxXwetK4sKQZI
   ```

   Con un `resource` distinto del endpoint MCP no se muestra el login: el servidor devuelve el error al cliente, como indica OAuth, redirigiendo a su `redirect_uri`:

   ```http
   HTTP/1.1 302 Found
   location: http://localhost:9999/callback?error=invalid_target&error_description=Recurso+desconocido%3A+https%3A%2F%2Fotro.ejemplo.com%2Fmcp&state=xyz
   ```


### 5.3. Alternativas evaluadas

| Alternativa | Por qué no |
| :--- | :--- |
| **Token secreto en el path de la URL** (p. ej. `https://dominio/<token>/mcp`) | Era lo más simple de implementar y funciona con cualquier cliente. Lo descartamos porque la credencial *es* la URL: para cambiar el token hay que editar la URL del conector en cada cliente. Además, la URL queda en historiales, logs de proxies y capturas de pantalla, y va en contra del espíritu de la especificación, que prohíbe llevar el token en la URL (sección 5.2). No es un mecanismo del estándar. |
| **Token fijo en el encabezado `Authorization`** | Respeta el transporte del token, pero los clientes en la nube no lo obtienen así: siguen el descubrimiento y el flujo OAuth de la sección 5.2. |
| **Servidor de autorización aparte** (Keycloak, Authelia, etc.) | Es la separación que propone la especificación, y la [documentación del SDK](https://py.sdk.modelcontextprotocol.io/run/authorization/) la recomienda para servidores nuevos: el servidor MCP solo verifica tokens (`TokenVerifier`). Para un único usuario sumaba un servicio más, con su propia base de datos o volumen y su configuración, sin ninguna ventaja funcional. |
| **Servidor de autorización embebido** (elegida) | El SDK oficial ofrece la interfaz `OAuthAuthorizationServerProvider`. Con ella, el SDK monta los endpoints estándar (metadatos, `/authorize`, `/token`, `/register`) y valida PKCE, `redirect_uri` y la autenticación del cliente. Nuestro código solo decide qué emitir y qué aceptar. Todo queda en el paquete `auth/`, y `mcp_app.py` solo lo conecta. |

### 5.4. Flujo

```mermaid
sequenceDiagram
    participant C as Cliente (claude.ai / ChatGPT)
    participant U as Usuario (navegador)
    participant S as Servidor MCP SensorHub
    C->>S: POST /mcp (sin token)
    S-->>C: 401 + WWW-Authenticate (resource_metadata)
    C->>S: GET /.well-known/oauth-protected-resource/mcp y /.well-known/oauth-authorization-server
    C->>S: POST /register (DCR)
    S-->>C: client_id firmado
    C->>U: abre /authorize (PKCE + resource)
    U->>S: GET /authorize → redirige a /oauth/login
    U->>S: POST /oauth/login (contraseña)
    S-->>U: 302 a la redirect_uri del cliente con el código
    U->>C: código de autorización
    C->>S: POST /token (código + code_verifier)
    S-->>C: access token (1 h) + refresh token (30 días)
    C->>S: POST /mcp con Authorization: Bearer ...
```

1. El cliente llama al endpoint sin token y recibe `401` con la ubicación de los metadatos.
2. Lee los metadatos y se registra solo en `/register`.
3. Abre en el navegador la página de `/authorize`, que redirige a la pantalla de login.
4. Con la contraseña correcta, el servidor emite un código de autorización de un solo uso (5 min) y vuelve al cliente.
5. El cliente canjea el código en `/token` y obtiene los tokens.
6. Cuando vence el *access token*, el cliente usa el *refresh token* para pedir otro sin volver a pedir login.

### 5.5. Decisiones de diseño

- **Un usuario y sin scopes.** No hay permisos que diferenciar, así que los tokens dan acceso a todas las tools. Todos se emiten a nombre del mismo sujeto (`sensorhub-admin`).
- **Pantalla de login propia (`login.py`).** El SDK no trae pantalla de login: el paso en el que el usuario se identifica queda a cargo de cada servidor. La pantalla muestra el nombre del cliente y el sitio al que va a volver. Como el registro es abierto, cualquiera puede registrar un cliente con cualquier nombre. Ver el destino real permite reconocer un pedido que no inició uno mismo, el riesgo que la especificación describe en [*Confused Deputy*](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices#confused-deputy-problem). La página se sirve con encabezados que impiden incrustarla en otro sitio y guardarla en caché.
- **Fuerza bruta acotada.** Contraseña de 12 caracteres como mínimo, demora de 1 s tras cada error, intentos atendidos de a uno y como máximo 5 por pedido de login. Las comparaciones son de tiempo constante (`hmac.compare_digest`).
- **Sin estado: tokens y clientes firmados.** Los *access* y *refresh tokens* no se guardan: llevan sus datos (tipo, vencimiento, cliente) firmados con HMAC-SHA256, y el servidor los verifica recalculando la firma. Con el registro de clientes pasa lo mismo: el `client_id` que entrega `/register` contiene los datos del cliente (nombre, `redirect_uris`) comprimidos y firmados, y el `client_secret` se deriva de él. Así el servidor arranca en frío solo con el `.env`, y un reinicio o una recreación del contenedor no desconecta ningún conector. Los tokens no son JWT porque el único que los verifica es este mismo servidor; un formato propio simple alcanza y evita otra dependencia.
- **Contraseña y secreto separados.** Hay dos valores con efectos distintos:
  - La clave que firma los tokens se deriva de `MCP_AUTH_SECRET` **y** de `MCP_AUTH_PASSWORD`. Al cambiar la contraseña, todos los tokens dejan de valer y los clientes piden login otra vez.
  - La clave que firma los clientes depende solo del secreto. Por eso los conectores siguen registrados y no hace falta tocar su URL, que era el requisito principal.
  - Cambiar `MCP_AUTH_SECRET` invalida también los clientes, y hay que volver a agregar los conectores.
  - El servidor no arranca si el secreto tiene menos de 32 caracteres o coincide con la contraseña.
- **Audiencia del token (RFC 8707).** El único recurso que protege el servidor es su endpoint MCP (`MCP_PUBLIC_URL` + `MCP_HTTP_PATH`). `/authorize` rechaza con `invalid_target` un pedido para otro recurso, y el SDK verifica en cada llamada que el token sea para este endpoint (`validate_token_resource`), como exige la especificación.
- **Vencimientos.** El *access token* dura 1 hora: OAuth 2.1 recomienda tokens de acceso de vida corta. El *refresh token* dura 30 días, para no pedir login cada hora. El código de autorización dura 5 minutos y el pedido de login 10.
- **Lo único en memoria.** Los pedidos de login pendientes y los códigos de autorización viven minutos, así que se guardan en memoria. Si el servidor se reinicia en medio de un login, solo hay que reintentarlo.
- **Desactivable para desarrollo.** Con `MCP_AUTH_ENABLED=false` no se monta ninguna ruta de OAuth y el servidor queda abierto, como antes. Viene activada por defecto, para que olvidarse la variable no deje el servidor expuesto.

### 5.6. Limitaciones y pendientes

- **Sin revocación individual.** Como los tokens no se guardan, no se pueden revocar de a uno, y el endpoint `/revoke` está deshabilitado. Para cortar todas las sesiones se cambia la contraseña.
- **Una sola réplica.** Los códigos de autorización viven en la memoria del proceso. Con varias réplicas detrás de un balanceador, el canje podría caer en otra réplica y fallar.
- **DCR está marcado como obsoleto.** En la revisión 2026-07-28, la especificación recomienda CIMD y mantiene DCR solo por compatibilidad. El proveedor embebido del SDK (v2.3.0) implementa DCR, y claude.ai y ChatGPT lo siguen aceptando. Si los clientes dejaran de usarlo, habría que sumar CIMD.
- **Proveedor embebido.** La documentación del SDK aclara que `auth_server_provider` es anterior a la separación entre servidor de autorización y de recursos, y recomienda esa separación para servidores nuevos. Como todo está en el paquete `auth/`, pasar a un servidor de autorización externo implicaría reemplazar ese paquete por un `TokenVerifier`, sin tocar las tools.
- **Parámetro `iss` en la respuesta ([RFC 9207](https://datatracker.ietf.org/doc/html/rfc9207)).** Los metadatos no declaran `authorization_response_iss_parameter_supported`. ChatGPT lo pide y, si falta, usa una URL de retorno específica por conector, que el servidor acepta igual porque registra la que el cliente declare. Queda como mejora.

> 📖 **Documentación de referencia:**
>
> - [Especificación MCP 2026-07-28 — Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) y [Security Best Practices](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices)
> - [SDK de Python v2 — Authorization](https://py.sdk.modelcontextprotocol.io/run/authorization/)
> - [Claude — Authentication for connectors](https://claude.com/docs/connectors/building/authentication)
> - [OpenAI Apps SDK — Authentication](https://developers.openai.com/apps-sdk/build/auth)
> - [OAuth 2.1 (borrador IETF)](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/), [RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728), [RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414), [RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591), [RFC 8707](https://datatracker.ietf.org/doc/html/rfc8707), [RFC 7636 (PKCE)](https://datatracker.ietf.org/doc/html/rfc7636)
