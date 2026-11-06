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

El código vive en el paquete `MCP/sensorhub_mcp/`, separado en módulos (`mcp_app.py`, `tools/`, `resources.py`, `mqtt_client.py`, `influx_client.py`, `devices.py`, `config.py`, `timeutils.py`, `main.py`) y el paquete `auth/`, que verifica los tokens de Keycloak (sección 5).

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
| `MCP_AUTH_ENABLED` | Verificación de tokens (por defecto `true`; con `false` el servidor queda abierto, solo para desarrollo). Ver sección 5 |
| `MCP_PUBLIC_URL` | URL pública sin path. Con `MCP_HTTP_PATH` forma el recurso protegido, que es la audiencia que tienen que traer los tokens |
| `AUTH_PUBLIC_URL` / `KC_REALM` | URL pública de Keycloak y realm del MCP. El `docker-compose.yml` arma con ellos el emisor esperado (`MCP_AUTH_ISSUER`) y la URL interna de las claves públicas (`MCP_AUTH_JWKS_URL`) |
| `KC_ADMIN_USERNAME` / `KC_ADMIN_PASSWORD` / `KC_DB_PASSWORD` | Administrador de Keycloak y contraseña de su base. Los usa Keycloak, no el servidor MCP (sección 5.5) |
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

## 5. Autenticación del servidor MCP (OAuth 2.1 con Keycloak)

### 5.1. Por qué hace falta

Para usar SensorHub desde modelos en la nube (claude.ai, ChatGPT), el servidor MCP tiene que ser alcanzable desde internet. Sin autenticación, cualquiera que conozca la URL podría consultar los sensores y, sobre todo, operar los actuadores (`set_switch_state`). Hacía falta algo que cumpliera estos requisitos:

- **Funcionar con los clientes MCP remotos** (claude.ai, ChatGPT, Claude Code, MCP Inspector). Se conectan solo con la URL del servidor y esperan el flujo OAuth que define la especificación de MCP: no aceptan otra forma de autenticarse.
- **Usuarios dados de alta por un administrador**, sin registro abierto. Quien tiene un usuario habilitado tiene acceso a todas las tools.
- **Que la autenticación no sea código del servidor MCP.** El eje del proyecto es el servidor MCP y sus tools. La autenticación es una exigencia de los clientes y una protección para las tools, no una funcionalidad del proyecto, así que no conviene mantener código de seguridad propio.

Por eso la autenticación se delega en **[Keycloak](https://www.keycloak.org/)**, un servidor de autorización de código abierto, y el servidor MCP solo verifica los tokens que emite.

### 5.2. Qué dice el estándar

**Qué es OAuth 2.1.** OAuth es el protocolo estándar para que una aplicación (el *cliente*) obtenga acceso a un recurso en nombre de un usuario sin conocer su contraseña. Es lo que se usa, por ejemplo, al "iniciar sesión con Google" en otra aplicación. Participan cuatro partes:

- El **usuario**, dueño del recurso.
- El **cliente**, que quiere usar el recurso: acá, claude.ai o ChatGPT.
- El **servidor de autorización**, que identifica al usuario y emite los tokens: acá, Keycloak.
- El **servidor de recursos**, que recibe los pedidos y verifica el token: acá, el servidor MCP.

En el flujo *authorization code*, el que se usa acá:

1. El cliente manda al usuario al servidor de autorización.
2. El usuario inicia sesión ahí.
3. El cliente recibe un código y lo canjea por un **access token**.
4. Con ese token, el cliente llama al servidor de recursos.

El access token vence pronto; para obtener otro sin pedir login de nuevo, el cliente usa un **refresh token**. La contraseña nunca pasa por el cliente ni por el servidor MCP.

OAuth 2.1 ([borrador IETF](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)) no es un protocolo nuevo. Consolida OAuth 2.0 ([RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749)) con las buenas prácticas de seguridad publicadas después:

- **PKCE** ([RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636)) pasa a ser obligatorio en el flujo *authorization code*: evita que alguien que intercepte el código pueda canjearlo.
- Se eliminan dos flujos inseguros: *implicit*, que entregaba el token directamente en la URL, y *password*, en el que el cliente recibía la contraseña del usuario.
- La `redirect_uri` tiene que coincidir exactamente con la registrada.
- Los tokens no pueden viajar en la URL.

La [especificación de autorización de MCP](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization), que es la que implementan los clientes, se apoya en OAuth 2.1. Sus puntos centrales:

- El servidor MCP es un *servidor de recursos*: solo acepta *access tokens* emitidos por un *servidor de autorización*.
- El servidor MCP **debe** publicar sus *Protected Resource Metadata* ([RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728)). Ese documento indica qué servidor de autorización usar. Ante un pedido sin token, el servidor responde `401` con un encabezado `WWW-Authenticate` que apunta a esos metadatos. Así el cliente descubre solo cómo autenticarse, y al usuario le alcanza con la URL del servidor.
- El servidor de autorización publica sus propios metadatos ([RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414)): dónde están los endpoints de autorización, de tokens y de registro, y qué métodos soporta.
- El cliente obtiene un `client_id` con uno de tres mecanismos: *Client ID Metadata Documents* (CIMD, recomendado), registro previo o *Dynamic Client Registration* (DCR, [RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591)).
- El código de autorización se protege con **PKCE** (`S256`). El cliente indica para qué servidor quiere el token con el parámetro `resource` ([RFC 8707](https://datatracker.ietf.org/doc/html/rfc8707)).
- El servidor MCP **debe** verificar que cada token fue emitido para él (la *audiencia*) y **no debe** aceptar ni reenviar tokens emitidos para otro (ver [*Token Passthrough*](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices#token-passthrough) en las buenas prácticas de seguridad).
- El token viaja en cada pedido en el encabezado `Authorization: Bearer <token>`. La especificación lo dice explícitamente: *"Access tokens MUST NOT be included in the URI query string"*.

**Cómo responde SensorHub.** Estos son los pasos del descubrimiento probados con `curl` contra el servidor actual. Para correrlos se definen las URLs base del servidor MCP y de Keycloak:

```bash
U=https://mcp.sensorhub.wgr.com.ar
A=https://auth.sensorhub.wgr.com.ar
```

1. **Pedido sin token → `401`.** El servidor MCP responde con el encabezado `WWW-Authenticate`, que indica dónde están los metadatos del recurso:

   ```bash
   curl -si -X POST "$U/mcp" \
     -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
   ```

   ```http
   HTTP/2 401
   www-authenticate: Bearer error="invalid_token", error_description="Authentication required", resource_metadata="https://mcp.sensorhub.wgr.com.ar/.well-known/oauth-protected-resource/mcp"

   {"error": "invalid_token", "error_description": "Authentication required"}
   ```

   Un token inválido, vencido o emitido para otro servicio (`-H 'Authorization: Bearer abc.def'`) recibe la misma respuesta.

2. **Protected Resource Metadata (RFC 9728).** Es lo único del flujo que publica el servidor MCP. Dice cuál es el recurso protegido, que lo protege el realm `sensorhub` de Keycloak y que el token va solo en el encabezado:

   ```bash
   curl -s "$U/.well-known/oauth-protected-resource/mcp"
   ```

   ```json
   {
     "resource": "https://mcp.sensorhub.wgr.com.ar/mcp",
     "authorization_servers": ["https://auth.sensorhub.wgr.com.ar/realms/sensorhub"],
     "bearer_methods_supported": ["header"]
   }
   ```

   Desde acá, el cliente habla con Keycloak.

3. **Metadatos del servidor de autorización (RFC 8414).** Keycloak los publica en la ruta de RFC 8414. Con ellos el cliente sabe a dónde mandar cada paso (extracto):

   ```bash
   curl -s "$A/.well-known/oauth-authorization-server/realms/sensorhub"
   ```

   ```json
   {
     "issuer": "https://auth.sensorhub.wgr.com.ar/realms/sensorhub",
     "authorization_endpoint": "https://auth.sensorhub.wgr.com.ar/realms/sensorhub/protocol/openid-connect/auth",
     "token_endpoint": "https://auth.sensorhub.wgr.com.ar/realms/sensorhub/protocol/openid-connect/token",
     "registration_endpoint": "https://auth.sensorhub.wgr.com.ar/realms/sensorhub/clients-registrations/openid-connect",
     "jwks_uri": "https://auth.sensorhub.wgr.com.ar/realms/sensorhub/protocol/openid-connect/certs",
     "code_challenge_methods_supported": ["plain", "S256"],
     "authorization_response_iss_parameter_supported": true
   }
   ```

   Los metadatos listan todo lo que Keycloak sabe hacer (también los flujos *implicit* y *password*, y PKCE `plain`). Lo que aplica a los clientes de SensorHub lo fija la configuración del realm: un cliente que se registra solo queda con *authorization code* y *refresh token*, y la política del realm exige PKCE `S256` (sección 5.5).

4. **Registro del cliente (DCR, RFC 7591).** El cliente se da de alta solo, sin credenciales (extracto):

   ```bash
   curl -s -X POST "$A/realms/sensorhub/clients-registrations/openid-connect" -H 'Content-Type: application/json' \
     -d '{"client_name":"prueba curl","redirect_uris":["http://localhost:9999/callback"],"token_endpoint_auth_method":"none"}'
   ```

   ```json
   {
     "client_id": "f4329e30-c003-4ea3-8498-2729ddedbe79",
     "client_name": "prueba curl",
     "redirect_uris": ["http://localhost:9999/callback"],
     "token_endpoint_auth_method": "none",
     "grant_types": ["authorization_code", "refresh_token"],
     "registration_access_token": "eyJhbGciOiJIUzUxMiIs…"
   }
   ```

   Un cliente de prueba como este se borra con el `registration_access_token` de la respuesta: `curl -X DELETE -H "Authorization: Bearer <registration_access_token>" "$A/realms/sensorhub/clients-registrations/openid-connect/<client_id>"` (responde `204`).

5. **Autorización.** Con el `client_id` y un desafío PKCE, el endpoint de autorización muestra la pantalla de login de Keycloak. Desde ahí sigue el navegador (sección 5.4):

   ```bash
   CID='<client_id del paso 4>'
   VERIFIER=$(openssl rand -base64 48 | tr '+/' '-_' | tr -d '=\n')
   CHALLENGE=$(printf %s "$VERIFIER" | openssl dgst -sha256 -binary | openssl base64 -A | tr '+/' '-_' | tr -d '=')
   curl -si -G "$A/realms/sensorhub/protocol/openid-connect/auth" \
     --data-urlencode "client_id=$CID" --data-urlencode response_type=code \
     --data-urlencode redirect_uri=http://localhost:9999/callback \
     --data-urlencode "code_challenge=$CHALLENGE" --data-urlencode code_challenge_method=S256 \
     --data-urlencode state=xyz --data-urlencode scope=openid
   ```

   ```http
   HTTP/2 200
       <title>Inicia sesión en SensorHub</title>
   ```

   Sin el desafío PKCE no se muestra el login: Keycloak devuelve el error al cliente, como indica OAuth, redirigiendo a su `redirect_uri` (y con el parámetro `iss` de [RFC 9207](https://datatracker.ietf.org/doc/html/rfc9207)):

   ```http
   HTTP/2 302
   location: http://localhost:9999/callback?error=invalid_request&error_description=Missing+parameter%3A+code_challenge_method&state=xyz&iss=https%3A%2F%2Fauth.sensorhub.wgr.com.ar%2Frealms%2Fsensorhub
   ```

### 5.3. Alternativas evaluadas

| Alternativa | Por qué no |
| :--- | :--- |
| **Token secreto en el path de la URL** (p. ej. `https://dominio/<token>/mcp`) | Era lo más simple de implementar y funciona con cualquier cliente. Lo descartamos porque la credencial *es* la URL: para cambiar el token hay que editar la URL del conector en cada cliente. Además, la URL queda en historiales, logs de proxies y capturas de pantalla, y va en contra del espíritu de la especificación, que prohíbe llevar el token en la URL (sección 5.2). No es un mecanismo del estándar. |
| **Token fijo en el encabezado `Authorization`** | Respeta el transporte del token, pero los clientes en la nube no lo obtienen así: siguen el descubrimiento y el flujo OAuth de la sección 5.2. |
| **Servidor de autorización dentro del servidor MCP** | El SDK ofrece la interfaz `OAuthAuthorizationServerProvider` para que el propio servidor MCP emita los tokens. Obliga a escribir y mantener dentro del proyecto todo lo que rodea al login: la pantalla, la protección contra fuerza bruta, la emisión y la revocación de tokens, el registro de clientes y la gestión de usuarios. Eso desvía el foco de las tools, y la [documentación del SDK](https://py.sdk.modelcontextprotocol.io/run/authorization/) recomienda separar los dos servidores en los proyectos nuevos. |
| **Keycloak como servidor de autorización** (elegida) | Implementa lo que pide la especificación de MCP (metadatos RFC 8414, DCR, PKCE, tokens JWT con claves publicadas) y tiene una [guía oficial para usarlo con MCP](https://www.keycloak.org/securing-apps/mcp-authz-server). Se configura sin código, permite varios usuarios, cerrar sesiones y revocar clientes desde su consola, y deja al servidor MCP como servidor de recursos, que es la separación que propone la especificación. A cambio suma dos contenedores al compose (Keycloak y su base Postgres). |

### 5.4. Arquitectura y flujo

Keycloak y su base corren en el mismo `docker-compose.yml` que el servidor MCP (`MCP/`). Hacia internet, Traefik publica de Keycloak solo lo necesario para el flujo: el realm `sensorhub`, los archivos estáticos del login y los metadatos de RFC 8414. La consola de administración y el realm `master` no se publican: la consola responde solo en la máquina del servidor (`http://localhost:8081`).

```mermaid
sequenceDiagram
    participant C as Cliente (claude.ai / ChatGPT)
    participant U as Usuario (navegador)
    participant M as Servidor MCP
    participant K as Keycloak (realm sensorhub)
    C->>M: POST /mcp (sin token)
    M-->>C: 401 + WWW-Authenticate (resource_metadata)
    C->>M: GET /.well-known/oauth-protected-resource/mcp
    M-->>C: authorization_servers = realm sensorhub
    C->>K: GET metadatos (RFC 8414)
    C->>K: POST clients-registrations (DCR)
    K-->>C: client_id
    C->>U: abre el endpoint de autorización (PKCE)
    U->>K: login (usuario y contraseña) + consentimiento
    K-->>U: 302 a la redirect_uri del cliente con el código
    U->>C: código de autorización
    C->>K: POST token (código + code_verifier)
    K-->>C: access token (15 min) + refresh token
    C->>M: POST /mcp con Authorization: Bearer ...
    M->>M: verifica firma (JWKS), emisor, vencimiento y audiencia
```

1. El cliente llama al endpoint MCP sin token y recibe `401` con la ubicación de los metadatos del recurso.
2. Los metadatos lo mandan a Keycloak, donde se registra solo.
3. Abre en el navegador la página de autorización de Keycloak. El usuario inicia sesión y, la primera vez, acepta la pantalla de consentimiento, que muestra qué cliente pide acceso.
4. El cliente canjea el código en Keycloak y obtiene los tokens.
5. Con el access token llama al servidor MCP, que lo verifica sin consultar a Keycloak: solo necesita sus claves públicas.
6. Cuando vence el access token, el cliente pide otro a Keycloak con el refresh token, sin volver a pedir login.

### 5.5. Decisiones de diseño

**En el servidor MCP (paquete `auth/`).** Es solo un verificador de tokens: no guarda nada, no tiene pantalla de login ni conoce a los usuarios.

- **Verificación local de JWT.** Keycloak firma los access tokens como JWT (RS256). En cada pedido, `KeycloakTokenVerifier` (`verifier.py`) verifica la firma con las claves públicas del realm (JWKS), que el emisor (`iss`) sea el realm configurado, que no haya vencido y que la audiencia (`aud`) sea el endpoint MCP. El algoritmo está fijado en RS256, para no aceptar tokens firmados de otra forma (por ejemplo, `none`).
- **Claves por la red interna.** El JWKS se baja de `http://sensorhub_keycloak:8080/...`, sin pasar por el dominio público, y se guarda en caché una hora. Si llega un token firmado con una clave desconocida, se vuelve a pedir: así se acompaña la rotación de claves de Keycloak.
- **Sin estado.** Como el servidor no guarda tokens ni sesiones, cualquier réplica puede verificar cualquier token, y un reinicio no desconecta a nadie.
- **Metadatos y audiencia con el SDK.** El SDK publica los *Protected Resource Metadata* y comprueba en cada llamada que el token sea para este endpoint (`validate_token_resource`), a partir de `AuthSettings` en `auth/__init__.py`.
- **Desactivable para desarrollo.** Con `MCP_AUTH_ENABLED=false` el servidor queda abierto. Viene activada por defecto, para que olvidarse la variable no deje el servidor expuesto.

**En Keycloak (realm `sensorhub`).** La configuración está versionada en `MCP/keycloak/realm-sensorhub.json` y Keycloak la importa la primera vez que arranca, con las URLs tomadas del `.env`. Si el realm ya existe, no lo toca. La guía paso a paso está en `MCP/keycloak/configurar-keycloak.md` del repositorio.

- **Un realm dedicado al MCP, sin roles.** No hay registro de usuarios ni recuperación de contraseña: los usuarios los crea un administrador desde la consola, y todo usuario habilitado tiene acceso a todas las tools. Para quitar el acceso se deshabilita el usuario.
- **Audiencia por client scope.** Keycloak no pone la URL del MCP en `aud` y no usa el parámetro `resource` de RFC 8707 para elegirla. Por eso el realm tiene un client scope por defecto, `sensorhub-mcp`, con un mapper que agrega `aud` = endpoint MCP a los tokens de todos los clientes, incluidos los que se registran solos.
- **Emisor fijo.** La *Frontend URL* del realm es `AUTH_PUBLIC_URL`, así el emisor de los tokens es siempre `https://<dominio-auth>/realms/sensorhub`, sin importar por dónde llegue el pedido. Keycloak no tiene un hostname global (`KC_HOSTNAME_STRICT=false`): con uno, el realm `master` también usaría el dominio público, que Traefik no publica, y la consola local no cargaría.
- **Registro dinámico abierto, con consentimiento.** Cualquier cliente MCP puede registrarse (se quitó la política *Trusted Hosts*), pero un cliente registrado no obtiene nada sin un usuario del realm. Cada cliente nuevo muestra una pantalla de consentimiento con su nombre (el riesgo que la especificación describe como [*Confused Deputy*](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices#confused-deputy-problem)), y las políticas de fábrica limitan la cantidad de clientes (200) y los scopes y mappers que pueden pedir.
- **PKCE `S256` obligatorio** para todos los clientes, con una *client policy* del realm.
- **Fuerza bruta.** Tras 5 contraseñas incorrectas, Keycloak bloquea al usuario con una espera creciente de hasta 15 minutos.
- **Vencimientos.** El access token dura 15 minutos: OAuth 2.1 recomienda tokens de acceso de vida corta. La sesión dura hasta 90 días, con 30 de inactividad, y el refresh token vale lo que la sesión, para que los conectores no pidan login seguido.
- **Base persistente.** Keycloak guarda en Postgres (volumen `sensorhub_keycloak_db`) los clientes registrados, las sesiones, los usuarios y las claves de firma. Sin ella, cada reinicio obligaría a volver a agregar los conectores, porque claude.ai y ChatGPT guardan el `client_id` que obtuvieron al registrarse.

### 5.6. Limitaciones y pendientes

- **Revocación con demora.** Al deshabilitar un usuario o cerrar sus sesiones, ya no puede renovar tokens, pero el access token que tenga sigue valiendo hasta que vence (15 minutos como máximo), porque el servidor MCP no consulta a Keycloak en cada pedido.
- **Sin permisos por tool.** Todos los usuarios pueden usar todas las tools. Si hiciera falta, por ejemplo, un usuario de solo lectura, se podría definir un scope en Keycloak y hacer que el servidor MCP lo exija en las tools que operan actuadores.
- **Registro abierto.** Cualquiera puede registrar un cliente con cualquier nombre. La defensa es el consentimiento: hay que rechazar los pedidos que no se iniciaron desde un cliente propio y revisar de vez en cuando los clientes registrados.
- **DCR está marcado como obsoleto.** En la revisión 2026-07-28, la especificación recomienda CIMD y mantiene DCR solo por compatibilidad. claude.ai y ChatGPT siguen usando DCR, y los metadatos del realm no declaran soporte de CIMD. Si los clientes dejaran de usar DCR, habría que ver si Keycloak lo incorpora.
- **Configuración fija al importar.** El JSON del realm solo se aplica al crearlo. Si cambian `AUTH_PUBLIC_URL` o `MCP_PUBLIC_URL`, hay que actualizar la *Frontend URL* y la audiencia desde la consola (o borrar el volumen y volver a importar).
- **Una instancia de Keycloak.** El servidor MCP puede correr en varias réplicas, pero Keycloak corre en una sola. Si se cae, los tokens ya emitidos siguen funcionando hasta vencer, pero no se pueden iniciar sesiones nuevas ni renovar tokens.

> 📖 **Documentación de referencia:**
>
> - [Especificación MCP 2026-07-28 — Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) y [Security Best Practices](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices)
> - [Keycloak como servidor de autorización de MCP](https://www.keycloak.org/securing-apps/mcp-authz-server) y [registro de clientes en Keycloak](https://www.keycloak.org/securing-apps/client-registration)
> - [SDK de Python v2 — Authorization](https://py.sdk.modelcontextprotocol.io/run/authorization/)
> - [Claude — Authentication for connectors](https://claude.com/docs/connectors/building/authentication)
> - [OpenAI Apps SDK — Authentication](https://developers.openai.com/apps-sdk/build/auth)
> - [OAuth 2.1 (borrador IETF)](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/), [RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728), [RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414), [RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591), [RFC 8707](https://datatracker.ietf.org/doc/html/rfc8707), [RFC 7636 (PKCE)](https://datatracker.ietf.org/doc/html/rfc7636), [RFC 9207](https://datatracker.ietf.org/doc/html/rfc9207)
