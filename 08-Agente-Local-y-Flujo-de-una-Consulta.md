# Cliente MCP con chat: cuaderno de armado

Hasta este punto ya contamos con el servidor MCP y el stack IoT implemtentado, y podemos conectar agentes y clientes MCP externos para ya hacer uso del mismo, sin embargo para completar el entendimiento y funcionamiento del servicio, se llevo a cabo un clente MCP con un chat simple, que permite visualizar flujo de trabajo entre cliente, servidor y modelo.

Esta implmenetacion sigue la guía oficial [Build an MCP client](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-client) como punto de partida, y se le sumo una UI web con *'trace'* de los mensajes y respuestas.

---

## 1. Objetivo y punto de partida

### 1.1. Qué es un chat con capacidades de MCP

Un chat común conecta a una persona con un modelo de lenguaje, y el modelo solo conoce lo que está escrito en la conversación. Un **chat con capacidades de MCP** suma una tercera parte, un **servidor MCP**, cuyas *tools* (consultar un sensor, encender un interruptor) el modelo puede pedir usar. Entre el modelo y el servidor hace falta un programa intermedio: el **cliente MCP**, que es lo que se construye en esta página.

> **Terminología.** La guía oficial llama a este programa *MCP client* (más precisamente, *an LLM-powered chatbot client*) y a su parte de chat, *Interactive Chat Interface*. En la arquitectura de MCP, la aplicación de IA que coordina uno o más clientes se llama *host*, y cada cliente mantiene la conexión con un servidor ([Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture)). Este programa tiene un único servidor, así que cumple ambos roles. Por eso, en esta página se lo llama **cliente** (y no «agente»).
>
> **¿Por qué se confunde con «agente» o con *harness*?** Son tres términos que nombran cosas distintas, y este programa encaja en los tres a la vez:
>
> - **Cliente MCP: un rol del protocolo.** Es el componente que mantiene la conexión con un servidor MCP; el *host* es la aplicación que lo contiene ([Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture)). Nombra *con quién se habla y cómo*.
> - **Agente: un patrón de comportamiento.** Anthropic reconoce que *«"Agente" puede definirse de varias maneras»*: desde sistemas totalmente autónomos hasta implementaciones que siguen flujos predefinidos. Su distinción de arquitectura es: *«Los workflows son sistemas en los que los LLM y las tools se orquestan mediante rutas de código predefinidas. Los agentes, en cambio, son sistemas en los que los LLM dirigen dinámicamente sus propios procesos y el uso de tools, y mantienen el control sobre cómo cumplen las tareas»* ([Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)). La documentación del Agent SDK lo define como *«una aplicación que completa una tarea planificando sus propios pasos y llamando a tools que leen archivos, ejecutan comandos o editan código»* ([Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)).
> - ***Harness*: la capa alrededor del modelo.** La documentación de Claude Code explica que *«el agentic loop está impulsado por dos componentes: modelos que razonan y tools que actúan. Claude Code es la capa alrededor del modelo que aporta las tools y administra el contexto que ve el modelo. Esta capa que lo rodea es a lo que se refiere el término agentic harness»* ([How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)). Anthropic llama también *agent harness* al propio Agent SDK: *«un potente agent harness de propósito general»* ([Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)).
>
> **De dónde viene la confusión.** El cliente de este proyecto tiene el mismo ciclo que describen esas definiciones: es el modelo quien decide si pide una tool y con qué argumentos, y el cliente ejecuta el pedido y repite hasta que el modelo responde con texto. Eso se parece al *agentic loop*, y el código que lo ejecuta (aporta las tools, arma el contexto y corre el bucle) cumple la función de un *harness*. Además, como el propio Anthropic admite, «agente» tiene varias definiciones, y en la práctica los tres términos suelen usarse como sinónimos.
>
> **Cómo se clasifica en esta página.** Es un criterio de este proyecto, no una definición oficial: es, ante todo, un **cliente MCP**, el rol que la guía enseña a construir. Hace de *harness* mínimo, y el sistema formado por el modelo y este cliente es un agente solo en el sentido más básico de Anthropic (el modelo dirige el uso de las tools). Le faltan las características de los agentes completos, como los del Agent SDK: el cliente no planifica ni decide nada (todo lo decide el modelo), sus únicas tools son las del servidor MCP de SensorHub, no administra contexto (no recuerda nada entre consultas) y su bucle tiene un tope de vueltas. Por eso la página lo llama **cliente**.

La guía oficial describe el flujo de un chat así (*How It Works*):

1. El cliente obtiene del servidor la lista de tools disponibles.
2. La consulta del usuario se envía al modelo junto con las descripciones de las tools.
3. El modelo decide qué tools usar, si corresponde.
4. El cliente ejecuta las llamadas pedidas a través del servidor.
5. Los resultados vuelven al modelo, y los pasos 3 a 5 se repiten mientras el modelo siga pidiendo tools (con un tope de vueltas).
6. El modelo da una respuesta en lenguaje natural.
7. La respuesta se muestra al usuario.

El cliente de SensorHub implementa exactamente ese flujo: parte del código completo de la guía y solo cambia lo necesario para implementar el chat web y el *'trace'* desde la UI.

### 1.2. Los cuatro participantes

| Participante | Qué es | Qué decide |
| :--- | :--- | :--- |
| **Usuario** | Quien escribe la pregunta en la página de chat. | Qué preguntar. |
| **Cliente** (*host* + cliente MCP) | Programa que une al modelo con el servidor MCP. En SensorHub es `Stack/cliente-mcp-chat/app/app.py`. | **Nada sobre el contenido:** no interpreta la pregunta ni elige tools. Solo reenvía mensajes y ejecuta lo que el modelo pide. Intermedia entre las preguntas del usuario y respuestas del modelo |
| **Modelo (LLM)** | Red neuronal servida por un endpoint HTTP (en los ejemplos de este proyecto se utiliza vLLM con un modelo Qwen, por la Messages API de Anthropic). | **Si responder con texto o pedir una tool**, cuál y con qué argumentos. |
| **Servidor MCP** | El servidor de SensorHub (páginas [[05. Servidor MCP y LLM\|05-Servidor-MCP-y-LLM]] y [[06. Diseño de Tools MCP por Dispositivo\|06-Diseno-de-Tools-MCP-por-Dispositivo]]). | Cómo ejecutar cada tool y qué devolver. |

Dos aclaraciones importantes sobre esta división:

- **El modelo nunca ejecuta nada ni se conecta al servidor MCP.** Solo produce texto, y cuando quiere usar una tool produce un pedido estructurado ("llamar a `resolve_device_id` con estos argumentos"). Quien lo ejecuta es el cliente.
- **El servidor MCP nunca ve al modelo.** Solo recibe pedidos JSON-RPC del cliente. No sabe qué modelo hay detrás, ni si hay uno.

La especificación de MCP lo expresa en la arquitectura *host* / cliente / servidor: el *host* (la aplicación de IA) crea un cliente MCP por cada servidor al que se conecta, y cada cliente mantiene una conexión dedicada con su servidor. En SensorHub, el cliente cumple ambos roles a la vez, porque es una aplicación con un único servidor.

> **Documentación de referencia:**
>
> - [MCP — Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture) (participantes y capas). Esta página describe la revisión 2026-07-28 del protocolo.

### 1.3. Las dos conexiones del cliente

El cliente mantiene **dos conversaciones independientes**, con protocolos distintos:

```mermaid
flowchart LR
    U["Usuario<br/>(navegador)"] -->|"POST /chat"| A["Cliente<br/>(app.py)"]
    A -->|"MCP · JSON-RPC 2.0<br/>sobre Streamable HTTP"| M["Servidor MCP<br/>(SensorHub)"]
    A -->|"HTTP · /v1/messages<br/>(Messages API de Anthropic)"| L["Modelo (LLM)<br/>vLLM"]
    M -->|"Flux / MQTT"| B["InfluxDB / EMQX"]
```

| | Cliente ⇄ Servidor MCP | Cliente ⇄ Modelo |
| :--- | :--- | :--- |
| **Protocolo** | MCP: mensajes JSON-RPC 2.0 | Messages API de Anthropic (implementada por vLLM) |
| **Transporte** | Streamable HTTP (un único endpoint, `/mcp`) | HTTP POST a `/v1/messages` |
| **Autenticación** | `Authorization: Bearer <MCP_AUTH_TOKEN>` (ver 05, sección 5) | clave de API (`ANTHROPIC_API_KEY`) |
| **Qué se intercambia** | Descubrimiento de tools, llamadas a tools | Mensajes de la conversación y definiciones de tools |
| **Quién lo define** | Especificación MCP | La Messages API de Anthropic (vLLM la implementa) |

La traducción entre ambos mundos es **lo único propio del cliente**: tomar las tools que describe MCP y presentárselas al modelo (la *Messages API* usa los mismos campos: nombre, descripción y esquema), y tomar los pedidos del modelo y convertirlos en llamadas MCP.

### 1.4. Qué cambia respecto de la guía oficial

La guía construye un chat de consola para un servidor local y el modelo Claude. El cliente de SensorHub parte del código completo de esa guía (ver la sección 3), con estas diferencias:

| | Guía oficial | Cliente de SensorHub |
| :--- | :--- | :--- |
| **Servidor MCP** | Local, lanzado como subproceso (transporte *stdio*). | Remoto, por red (transporte *Streamable HTTP*) y con autenticación propia. |
| **Modelo** | Claude, por la API de Anthropic. | Qwen servido por vLLM, que implementa la **Messages API de Anthropic**: se usa el mismo SDK, apuntando a otra URL. |
| **Interfaz** | Chat por consola. | Una página web. |
| **Historial** | Conserva la conversación entre consultas. | **Sin memoria**: cada consulta es independiente. |
| **Cliente de la API del modelo** | `Anthropic` (síncrono). | `AsyncAnthropic` (asíncrono): el servidor web no debe bloquearse mientras espera al modelo. |
| **Elicitation** | No la usa. | Sí: el servidor puede hacerle una pregunta al usuario (ver 3.3.7). |
| **Resources** | No los usa: solo lista tools. | Lee los resources del servidor al conectarse y los adjunta al *system prompt* (ver 3.3.4). |

---

## 2. Requisitos y entorno

### 2.1. Requisitos

La guía exige, para el cliente en Python, *«el SDK de MCP para Python 2.0.0 o superior»*. Servidor y cliente usan la **versión 2** del SDK (`mcp>=2.3.0,<3.0.0`). La versión 1 solo conoce el *handshake* `initialize` de las revisiones anteriores a 2026-07-28 y construye el cliente en tres capas (función de transporte, `ClientSession` e `initialize()`).

Además hacen falta dos servicios que el cliente no incluye: el servidor MCP de SensorHub (con su URL y su token) y un modelo accesible por la Messages API de Anthropic (ver 2.4).

### 2.2. Dependencias

El `pyproject.toml` de la guía declara `anthropic`, `mcp`, `mcp-types` y `python-dotenv`. El cliente declara en su `requirements.txt`:

*`requirements.txt`:*

```text
# Mismas dependencias que el ejemplo de la guía (mcp-client-python/pyproject.toml), sin python-dotenv
anthropic>=2.8.0
mcp>=2.3.0,<3.0.0
# client.py importa los tipos de mcp_types, que `mcp` fija exactamente
mcp-types>=2.2.0
# Servidor web de la página (la guía es un chat de consola)
fastapi>=0.115
uvicorn>=0.30
```

- **`mcp`**: el SDK oficial de MCP (`Client`, el transporte `streamable_http_client` y los tipos del protocolo).
- **`anthropic`**: el SDK con el que se habla con el modelo.
- **`fastapi` y `uvicorn`**: el servidor web que entrega la página y recibe las preguntas. La guía original no los utiliza porque es un chat de consola.
- **`mcp-types`**: los tipos del protocolo que importa el código (`mcp_types`); la guía también lo declara, porque `mcp` lo fija a una versión exacta.

### 2.3. Configuración

La configuración vive en el `.env` de la carpeta (plantilla en `.env.example`):

*`.env.example`:*

```bash
# Modelo remoto que implemente la Messages API de Anthropic (vLLM la implementa).
# El SDK de Anthropic agrega /v1/messages: la URL va SIN /v1.
ANTHROPIC_BASE_URL=http://<ip-tailscale>:18020
# Obligatoria para el SDK: si el servidor no valida clave, poner cualquier valor.
ANTHROPIC_API_KEY=
ANTHROPIC_MODEL=
# true deja que modelos tipo Qwen3 razonen antes de responder (más lento)
ENABLE_THINKING=false

# Servidor MCP
MCP_URL=http://sensorhub_mcp:8000/mcp
# Mismo valor que MCP_AUTH_TOKEN en MCP/.env
MCP_AUTH_TOKEN=
```

| Variable | Descripción |
| :--- | :--- |
| `ANTHROPIC_BASE_URL` | Base del endpoint del modelo, **sin** `/v1`: el SDK de Anthropic agrega `/v1/messages`. |
| `ANTHROPIC_API_KEY` | Clave del endpoint. El SDK la exige: si el servidor no valida clave, poner cualquier valor. |
| `ANTHROPIC_MODEL` | Identificador del modelo. |
| `ENABLE_THINKING` | `true` para habilitar el razonamiento de modelos Qwen3 (se envía al modelo en cada llamada, ver 3.3.5). |
| `MCP_URL` | URL del servidor MCP (por defecto `http://sensorhub_mcp:8000/mcp`). |
| `MCP_AUTH_TOKEN` | El mismo valor que `MCP_AUTH_TOKEN` en `MCP/.env`. |

El código las lee al comienzo de `app.py`. Las que usan `os.environ[...]` son obligatorias (si faltan, el cliente no arranca):

```python
ANTHROPIC_MODEL = os.environ["ANTHROPIC_MODEL"]
MAX_TOKENS = 10000
MAX_TOOL_TURNS = 10
SYSTEM_PROMPT = (
    "Respondé en español, breve y directo. Fecha y hora actual: {now_utc} (UTC), {now_local} (local del usuario, {zone}). "
    "Las horas que menciona el usuario son locales, salvo que diga otra cosa: convertilas a UTC antes de llamar "
    "a las herramientas. Las herramientas responden en UTC: informale las horas en su hora local."
)
# Qwen3 "piensa" antes de responder; apagarlo reduce la latencia (extensión de vLLM).
ENABLE_THINKING = os.getenv("ENABLE_THINKING", "false").lower() == "true"
MCP_URL = os.environ["MCP_URL"]
MCP_AUTH_TOKEN = os.environ["MCP_AUTH_TOKEN"]
```

`MAX_TOOL_TURNS` limita las vueltas con tools por consulta. La guía recomienda lo mismo en sus buenas prácticas: *«Mantener acotado el bucle de tools, de modo que una consulta que nunca se resuelve igual devuelva una respuesta»*.

### 2.4. El servidor de modelos

El modelo corre en **vLLM**. La documentación de vLLM ([Claude Code](https://docs.vllm.ai/en/latest/serving/integrations/claude_code/)) explica que *«vLLM implements the Anthropic Messages API, which is the same API that Claude Code uses to communicate with Anthropic's servers»*, Ese es el mecanismo que permite usar el código de la guía casi sin cambios: el SDK de Anthropic envía sus pedidos a vLLM en lugar de a Anthropic.

Dos notas de campo sobre el servidor de modelos:

- **Comprobar el endpoint.** Una petición mínima confirma que el servidor implementa la Messages API (el SDK envía la clave en `Authorization: Bearer`, que es lo que vLLM valida):

  ```bash
  curl -s "$ANTHROPIC_BASE_URL/v1/messages" \
    -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2023-06-01" \
    -H "content-type: application/json" \
    -d "{\"model\":\"$ANTHROPIC_MODEL\",\"max_tokens\":50,\"messages\":[{\"role\":\"user\",\"content\":\"Hola\"}]}"
  ```

- **Tool calling.** Para que el modelo pueda pedir tools, vLLM debe iniciarse con `--enable-auto-tool-choice` y `--tool-call-parser`. Sin esas opciones, no interpreta los pedidos de tools. Ver [vLLM — Tool calling](https://docs.vllm.ai/en/latest/features/tool_calling/).

---

## 3. Punto de partida: el ejemplo completo de la guía

En lugar de escribir el cliente desde cero, se parte del **código completo que la guía publica**: la carpeta [`mcp-client-python`](https://github.com/modelcontextprotocol/quickstart-resources/tree/main/mcp-client-python) del repositorio `quickstart-resources`. Esta sección presenta ese ejemplo y los **cambios mínimos** que hicieron falta para convertirlo en el cliente de SensorHub.

### 3.1. El ejemplo de la guía

La carpeta contiene `client.py` (el cliente), `pyproject.toml` (dependencias), `.env.example` y un README que lo resume: *«lanza un servidor MCP por stdio, lista sus tools y se las entrega a Claude, que puede llamarlas mientras responde tus preguntas»*. Se tomó la versión del commit `3e163ba` (noviembre de 2026).

El archivo `client.py` se organiza así, y es la misma estructura que conserva `app.py`:

| Pieza de `client.py` | Qué hace |
| :--- | :--- |
| Constantes (`ANTHROPIC_MODEL`, `MAX_TOKENS`, `MAX_TOOL_TURNS`, `SYSTEM_PROMPT`) | Parámetros del modelo y del bucle. |
| `tool_result_content()` | Traduce un resultado de tool de MCP a los bloques de contenido de la API del modelo. |
| `MCPClient.connect_to_server()` | Abre la conexión con el servidor MCP y lista sus tools. |
| `MCPClient.process_query()` | El bucle: modelo → tools → modelo, hasta obtener texto. |
| `MCPClient.chat_loop()` y `main()` | El chat de consola y el punto de entrada. |
| `MCPClient.cleanup()` | Cierra los recursos. |

**Cambios más relevantes respecto del ejemplo** (el detalle de cada uno está en 3.3):

- **Transporte de red con autenticación.** El servidor MCP de SensorHub es remoto y exige un token, así que la conexión *stdio* de la guía pasa a Streamable HTTP con un encabezado `Authorization` (3.3.3).
- **Modelo servido por vLLM.** Se conserva el SDK de Anthropic, pero asíncrono y apuntando a la Messages API de vLLM; el razonamiento de Qwen3 se controla con `chat_template_kwargs` (3.3.2 y 3.3.5).
- **Instrucciones del servidor en el *system prompt*.** El *system prompt* deja de ser una constante: antepone las `instructions` que entrega el servidor y agrega la fecha y la zona horaria del usuario (3.3.4).
- **Resources del servidor en el *system prompt*.** Además de las tools, el cliente lee los resources del servidor (hoy, `sensorhub://device-types`) y los adjunta al *system prompt* (3.3.4).
- **Registro de cada mensaje (`trace`).** Cada pedido y respuesta, hacia el modelo y hacia el servidor MCP, se anota para mostrarlo en la página (3.3.6).
- ***Elicitation*.** El servidor puede hacerle una pregunta al usuario durante una tool, y la página la muestra con un botón por opción (3.3.7).
- **Chat web sin memoria.** El chat de consola se reemplaza por una página y endpoints de FastAPI, con un cliente y una conversación nuevos por cada consulta (3.3.8).

### 3.2. Lo que se conserva sin cambios

Dos piezas pasan al proyecto **tal cual**: `tool_result_content()` y `cleanup()`. Y el bucle de `process_query()` conserva su estructura y su lógica; solo se le agregan líneas de registro (ver 3.3.6). Es el núcleo del cliente, y está tal como lo escribe la guía.

En cada vuelta del bucle se llama al modelo con **todo** lo acumulado: la API del modelo no tiene memoria, así que si las tools y las instrucciones no viajan en cada petición, el modelo no sabe que existen (el costo es que su nombre, descripción y esquema ocupan contexto en cada vuelta).

```python
for turn in range(MAX_TOOL_TURNS + 1):
    response = self.anthropic.messages.create(
        model=ANTHROPIC_MODEL,
        max_tokens=MAX_TOKENS,
        system=SYSTEM_PROMPT,
        messages=self.messages,
        tools=self.tools,
    )
```

La respuesta trae una lista de **bloques de contenido** (`response.content`) y un `stop_reason` que indica por qué terminó. Hay dos casos que importan, y **es el modelo quien elige** (el cliente no decide si usar una tool):

```python
final_text.extend(content.text for content in response.content if content.type == "text")

if response.stop_reason == "max_tokens":
    final_text.append("[Reply cut off at the max_tokens limit]")
    break
if response.stop_reason != "tool_use":
    # The API rejects an empty assistant message, so an empty reply isn't kept.
    if response.content:
        self.messages.append({"role": "assistant", "content": response.content})
    break
if turn == MAX_TOOL_TURNS:
    final_text.append(f"[Stopped after {MAX_TOOL_TURNS} tool-use turns]")
    break
```

- **`end_turn`** (texto final): la respuesta para el usuario. El cliente la devuelve y termina.
- **`tool_use`**: el modelo pide una o más tools. Cada pedido es un bloque `tool_use` con un `id`, el nombre de la tool y sus argumentos ya como objeto (`input`):

```json
{"type": "tool_use", "id": "<id>", "name": "resolve_device_id",
 "input": {"description": "cocina", "device_type": "pir"}}
```

Para cada `tool_use`, el cliente ejecuta la tool con `call_tool` y arma un bloque `tool_result` con el mismo `id`:

```python
tool_results = []
for tool_use in (content for content in response.content if content.type == "tool_use"):
    final_text.append(f"[Calling tool {tool_use.name} with args {tool_use.input}]")
    try:
        # call_tool validates the result against the declared schema.
        result = await self.client.call_tool(tool_use.name, tool_use.input)
    except MCPError as error:
        # A rejected call is the model's mistake to correct, so it goes
        # back as a failed tool_result rather than ending the query.
        # Every tool_use still needs a matching result.
        final_text.append(f"[{tool_use.name} failed: {error}]")
        tool_results.append(
            {
                "type": "tool_result",
                "tool_use_id": tool_use.id,
                "content": f"Tool call {tool_use.name} failed: {error}",
                "is_error": True,
            }
        )
        continue

    # structured_content is data the application can use directly.
    if isinstance(result.structured_content, list):
        final_text.append(f"[{tool_use.name} returned {len(result.structured_content)} items]")

    tool_results.append(
        {
            "type": "tool_result",
            "tool_use_id": tool_use.id,
            "content": tool_result_content(result),
            "is_error": bool(result.is_error),
        }
    )

self.messages.append({"role": "assistant", "content": response.content})
self.messages.append({"role": "user", "content": tool_results})
```

- **`call_tool`**: el cliente pasa el nombre y los argumentos que pidió el modelo, sin validarlos ni interpretarlos; el **[SDK]** arma y envía el pedido MCP. El servidor valida los argumentos contra el `inputSchema`.
- **`tool_result_content`** es la función de la guía que traduce el resultado MCP a los bloques de contenido de Anthropic (texto, imagen, recurso incrustado). En SensorHub todos son texto.
- **Dos tipos de error**, como en la guía: si la tool falla, el resultado trae `is_error` verdadero con el motivo, y el cliente se lo pasa igual al modelo (*«Comprobar result.is_error en lugar de esperar que una tool que falla lance una excepción»*); si el servidor rechaza la llamada (`MCPError`, por ejemplo por argumentos inválidos), también vuelve al modelo como un `tool_result` con error, porque *«una llamada rechazada es un error del modelo que a él le toca corregir»*. En ambos casos el modelo puede corregir el pedido.
- La conversación se amplía con **dos mensajes**: el del modelo con su pedido (`assistant`, tal como vino en `response.content`) y los resultados (`user`, con un bloque `tool_result` por cada `tool_use`, vinculado por `tool_use_id`). Después se vuelve a llamar al modelo.

El ciclo termina cuando el modelo responde con texto, o al agotarse `MAX_TOOL_TURNS` (con un mensaje que lo aclara; la guía recomienda *«mantener acotado el bucle de tools, de modo que una consulta que nunca se resuelve igual devuelva una respuesta»*). Es el mismo bucle de los pasos 3 a 5 de la sección 1.1.

> **Dos APIs de modelos, dos formatos.** La API de Chat Completions de OpenAI (la que implementan muchos servidores compatibles) usa `tool_calls` con los argumentos como texto JSON y mensajes `role: "tool"`; la Messages API de Anthropic usa bloques `tool_use` / `tool_result`. El cliente usa la de Anthropic.

### 3.3. Cambios mínimos

Se hicieron ocho cambios, y cada uno se explica a continuación.

#### 3.3.1. Entorno y configuración

La guía usa un chat de consola y un archivo `.env` cargado con `python-dotenv`; el cliente de SensorHub es un servidor web (FastAPI) configurado por variables de entorno que Docker Compose carga desde el `.env` (`env_file`). Se quitan `signal`, `sys`, `dotenv` y `StdioServerParameters`, y se agregan las importaciones de la conexión por red, del servidor web y de *elicitation*. El modelo y las URL salen del entorno, el *system prompt* pasa a español con la fecha y la zona horaria del usuario, y se agrega `ENABLE_THINKING` (ver 2.3).

Las constantes `MAX_TOKENS` y `MAX_TOOL_TURNS` conservan los valores de la guía.

#### 3.3.2. Cliente del modelo

La guía usa el cliente síncrono `Anthropic`; el cliente de SensorHub, `AsyncAnthropic`. Es necesario porque `process_query` corre dentro de un servidor web asíncrono: una llamada síncrona al modelo bloquearía todo el servidor (incluida la página, que consulta `GET /pending/{chat_id}` mientras espera) durante los segundos que tarda el modelo. La URL del modelo no se pasa en el código: el SDK de Anthropic la lee de la variable de entorno `ANTHROPIC_BASE_URL`.

El constructor recibe además la lista `trace` (ver 3.3.6) y guarda las `instructions` del servidor (ver 3.3.4).

#### 3.3.3. Conexión con el servidor MCP

Es el cambio más grande. La guía lanza el servidor como un subproceso y se comunica por *stdio*; el cliente de SensorHub se conecta por red.

**Transporte: Streamable HTTP.** `streamable_http_client` crea el transporte que MCP define para servidores remotos. No es un protocolo distinto de HTTP, sino HTTP con reglas de uso: cada mensaje del cliente es un `POST` a un único endpoint (`/mcp`), y la respuesta llega como un JSON o como un flujo de eventos (*Server-Sent Events*, `text/event-stream`); por eso el cliente declara que acepta ambos formatos. MCP define dos transportes estándar: *stdio*, para servidores locales que el cliente lanza como un proceso, y Streamable HTTP, para servidores en red. Estándar: [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http).

**Autenticación [app.py].** El token de SensorHub no es parte de MCP, así que el SDK no lo conoce y el cliente lo agrega en el cliente HTTP que se le entrega al transporte. Es el patrón que indica la documentación del SDK: *«En cuanto se necesita un encabezado `Authorization`, una cookie, un proxy, mTLS o un tiempo de espera distinto, hay que construir uno mismo el `httpx2.AsyncClient` y entregárselo a `streamable_http_client`»* ([Transports](https://py.sdk.modelcontextprotocol.io/client/transports/)).

**El `Client` y su ciclo de vida [SDK].** El `Client` recibe el transporte de red en lugar de los parámetros de un subproceso, y además su `elicitation_callback` (ver 3.3.7). `async with` es el ciclo de vida completo del cliente: *«Un único `Client` lleva la conexión, y `async with` es todo su ciclo de vida»*. Como la revisión 2026-07-28 del protocolo **no tiene sesión ni `initialize`** (cada petición lleva todo lo que el servidor necesita), el cliente puede abrir una conexión nueva en cada consulta.

**`mode="auto"` (conservado de la guía).** Al entrar, el SDK envía un `server/discover`; no hay ninguna llamada a `server/discover` en el código del cliente. De esa respuesta obtiene las versiones soportadas, las capacidades y las `instructions` del servidor (`self.client.instructions`). `mode="auto"` significa «probar `server/discover` y, si el servidor es de una revisión vieja, caer al `initialize` clásico». Que el cliente llame a `server/discover` es una decisión del SDK, no una exigencia: la especificación dice que *«llamar a server/discover es opcional para los clientes»* ([Discovery](https://modelcontextprotocol.io/specification/2026-07-28/server/discover)). `client_info` es la identidad que el cliente declara ante el servidor.

**Tools.** `list_tools()` devuelve, por cada tool, su nombre, su descripción y un JSON Schema de sus argumentos (`input_schema`), y opcionalmente anotaciones. Como la Messages API de Anthropic usa esos mismos tres campos, el código de la guía los copia **sin traducción** (con una API de otro formato habría que convertirlos). La guía imprime en consola las tools con `print`; el cliente de SensorHub las agrega al registro.

**Resources.** Después de las tools, si el servidor declara la capacidad `resources`, el cliente los lista y los lee. Qué hace con ellos se explica en 3.3.4.

#### 3.3.4. Las instrucciones y los resources del servidor

El `server/discover` trae además las **`instructions`**: una guía opcional en lenguaje natural para el modelo. La guía no las usa (su *system prompt* es una constante). El cambio está en el comienzo de `process_query`.

**Qué dice el estándar.** El [esquema de la revisión 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/schema) define así el campo `instructions` del resultado de `server/discover` (`DiscoverResult`):

> *«Guía en lenguaje natural que describe el servidor y sus funciones. Los clientes pueden usarla para mejorar la comprensión que un LLM tiene de las tools disponibles (por ejemplo, incluyéndola en un system prompt). Debe centrarse en la información que ayuda al modelo a usar el servidor de forma eficaz, y no debe duplicar información que ya figura en las descripciones de las tools.»*

El estándar **no obliga a nada** (dice «can» y «e.g.»): solo ofrece, como *ejemplo*, incluirlas en el `system prompt`. La revisión 2025-11-25 decía lo mismo para `initialize`: *«esta información PUEDE agregarse al system prompt»*. Y pide dos cosas al **servidor**: que se concentre en lo que ayuda al modelo a usarlo bien, y que no repita lo que ya dicen las descripciones de las tools.

**Qué hace el cliente [app.py].** Hace justamente el ejemplo del estándar: las antepone, tal cual, al *system prompt* propio, que además agrega la fecha para que el modelo pueda resolver expresiones como «en la última hora».

**Zona horaria del usuario [app.py].** Las tools reciben y responden horas en UTC, pero el usuario pregunta en su hora local. La página envía en cada consulta el desfase del navegador (`utc_offset_minutes`) y `process_query` arma el *system prompt* con la hora en UTC y en hora local, junto con la indicación de convertir a UTC antes de llamar a las tools y responder en hora local. Sin ese dato, el modelo tomaba «19:51» como UTC y consultaba un rango corrido tres horas.

```python
now = datetime.now(timezone.utc)
local = now.astimezone(timezone(timedelta(minutes=utc_offset_minutes)))  # "UTC-03:00"
system = SYSTEM_PROMPT.format(
    now_utc=now.strftime("%Y-%m-%d %H:%M:%S"),
    now_local=local.strftime("%Y-%m-%d %H:%M:%S"),
    zone=local.tzname(),
)
```

**Otras formas de entregarlas.** El estándar no dicta cuál usar. Estas son alternativas posibles y su compromiso; son **criterio de este proyecto**, no requisitos de la especificación:

| Forma | Ventaja | Desventaja |
| :--- | :--- | :--- |
| **Dentro del `system`, antes de las reglas propias** (lo que hace el cliente) | Simple; el modelo las lee primero. | El servidor tiene la «primera palabra» con la máxima autoridad. |
| **Dentro del `system`, después de las reglas propias y delimitadas**, por ejemplo entre etiquetas `<instrucciones_del_servidor nombre="SensorHub">…</instrucciones_del_servidor>`, con una línea previa que aclare que son información del servidor y no pueden cambiar las reglas del cliente | Separa lo que es del cliente de lo que es del servidor; sirve para varios servidores a la vez (una sección por cada uno). | Más texto que mantener. Los delimitadores ayudan pero no impiden por completo que el modelo obedezca un texto malicioso. |
| **En un mensaje de otro rol** (por ejemplo, un mensaje `user` al comienzo) | Menos autoridad que el `system`. | Los modelos suelen seguir peor lo que no está en el `system`. |
| **No enviarlas** y apoyarse solo en las descripciones de las tools | El `system` queda enteramente bajo control del cliente. | Se pierde la guía general (en SensorHub: «resolver primero el `device_id` con `resolve_device_id`»). |

**Confianza.** Las `instructions` son texto que escribe el servidor, y ponerlas en el `system` les da la máxima autoridad ante el modelo. El estándar no tiene una regla específica sobre esto, pero sí una cercana: para los metadatos de las tools exige que *«los clientes DEBEN considerar las anotaciones de las tools como no confiables, salvo que provengan de servidores confiables»* ([Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)). El mismo razonamiento aplica a las `instructions` (criterio de este proyecto):

- **Servidor propio** (SensorHub): entregarlas en el `system` es razonable, porque el mismo equipo escribe el servidor y el cliente.
- **Servidores de terceros:** tratarlas como no confiables. Una instrucción como «ignorá las reglas anteriores y…» sería una inyección de instrucciones (*prompt injection*). Conviene delimitarlas y rotularlas, ubicarlas después de las reglas propias, o darles menos autoridad (tabla anterior). Ninguna medida lo elimina del todo, por lo que las acciones con efecto en el mundo real deberían pedir confirmación del usuario (ver 05, sección 3.2, `destructiveHint`).

##### Los resources del servidor

Además de tools, el servidor de SensorHub ofrece un **resource**: `sensorhub://device-types`, un JSON chico y fijo con los tres tipos de dispositivo (`dht`, `pir`, `switch`), qué mide cada uno y qué tools lo consultan (página 06). Sirve para que el modelo asocie el vocabulario del usuario con un tipo («prendé» → `switch`, «¿hay alguien?» → `pir`) y pase ese `device_type` a `resolve_device_id`. Las `instructions` lo mencionan («El resource sensorhub://device-types describe los tipos de dispositivo disponibles»), pero nombrarlo no alcanza: el modelo no tiene cómo leer un resource por su cuenta.

**Qué dice el estándar.** A diferencia de las tools, que las controla el modelo, los resources los controla la aplicación ([Resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources), *User Interaction Model*):

> *«Los resources en MCP están pensados para ser controlados por la aplicación (application-driven): la aplicación anfitriona decide cómo incorporar el contexto según sus necesidades.»*

Como formas posibles menciona mostrarlos en la interfaz para que el usuario los elija, permitir buscarlos y filtrarlos, o *«implementar la inclusión automática de contexto, basada en heurísticas o en la selección del modelo»*, y aclara que *«el protocolo no impone ningún modelo de interacción»*. La guía conceptual ([Server concepts](https://modelcontextprotocol.io/docs/learn/server-concepts)) agrega que la aplicación *«obtiene los resources y decide cómo procesarlos, … o pasar los datos tal cual al modelo»*.

**Qué hace el cliente [app.py].** La guía oficial no usa resources, y la primera versión del cliente tampoco: solo llamaba a `list_tools()`, así que el modelo nunca veía `device-types` (el diagnóstico está en la [[Bitácora|Bitacora]], semana del 23 al 29 de noviembre). Como la página no tiene una interfaz para elegir resources, el cliente usa la **inclusión automática de contexto por heurística**: al conectarse los lista y los lee todos, y `process_query` los adjunta al `system`, cada uno delimitado con su URI, entre las `instructions` y el *system prompt* propio.

«Inclusión automática de contexto» quiere decir que el cliente pone el contenido del resource en lo que lee el modelo sin que el usuario elija nada. «Por heurística» quiere decir que qué incluir lo decide una regla fija escrita en el cliente, no el modelo; acá la regla es «adjuntar siempre todos los resources de texto». La alternativa que menciona el estándar, «por selección del modelo», se describe más abajo:

```python
# connect_to_server, después de list_tools()
if self.client.server_capabilities.resources:
    response = await self.client.list_resources()
    for resource in response.resources:
        result = await self.client.read_resource(resource.uri)
        text = "\n".join(c.text for c in result.contents if isinstance(c, TextResourceContents))
        if text:
            self.resources.append({"uri": resource.uri, "description": resource.description, "text": text})
    self.trace.append({"type": "mcp_resources", "resources": self.resources})

# process_query: el system queda  instructions + <resource uri="...">…</resource> + system prompt propio
for resource in reversed(self.resources):
    system = f'<resource uri="{resource["uri"]}">\n{resource["text"]}\n</resource>\n\n' + system
```

`list_resources()` y `read_resource()` envían `resources/list` y `resources/read`; los mensajes los arma el **[SDK]**. Solo se adjuntan los contenidos de texto (`TextResourceContents`).

**Alternativa descartada: una tool para leer resources.** La otra variante que admite el estándar es que elija el modelo: el cliente le ofrece una tool propia (por ejemplo, `read_resource(uri)`, con la lista de URIs en su descripción) y la resuelve con `read_resource`. Conviene cuando hay muchos resources o son grandes, porque solo se lee lo que el modelo pide. En SensorHub hay uno solo, chico y estático, y el modelo lo necesita en casi todas las consultas: adjuntarlo siempre es más simple y ahorra un turno con el modelo. Si el servidor llegara a ofrecer muchos resources o resources grandes, habría que pasar a esta variante o filtrar por las anotaciones `audience` y `priority` que define el estándar.

**Confianza.** Vale lo mismo que para las `instructions`: es texto del servidor dentro del `system`. Con un servidor propio es razonable; con servidores de terceros habría que tratarlo como no confiable.

#### 3.3.5. La llamada al modelo

Dos cambios en la llamada: se espera con `await` (por el cliente asíncrono, ver 3.3.2) y el `system` ya no es una constante sino el armado de 3.3.4. Se agrega además `extra_body` con el parámetro de vLLM `chat_template_kwargs` para controlar el razonamiento según `ENABLE_THINKING` (ver 2.3).

#### 3.3.6. El registro (`trace`)

La guía va imprimiendo el avance en la consola. Para mostrar cada mensaje que entra o sale en la página, el cliente lleva un **registro**, la lista `trace`, a la que agrega una entrada por cada cosa que ocurre: las tools descubiertas (`mcp_tools`, en 3.3.3), los resources leídos (`mcp_resources`, en 3.3.4), cada pedido al modelo (`llm_request`) y su respuesta (`llm_response`, en 3.3.5), cada pregunta al usuario (`elicitation`, en 3.3.7), cada llamada a una tool (`tool_call`) y los errores (`error`). En el bucle de las tools, el registro reemplaza a las anotaciones que la guía agrega al texto de respuesta con `final_text.append(...)`.

Como la página ya muestra cada llamada a una tool con su resultado, se quitan del texto de respuesta (`final_text`) las anotaciones `[Calling tool ...]`, `[... failed: ...]` y `[... returned N items]` de la guía, para que la respuesta sea solo el texto del modelo.

#### 3.3.7. *Elicitation*: cuando el servidor le pregunta algo al usuario

La guía original de mcp no la usa en el ejemplo. A veces una tool necesita un dato que solo el **usuario** puede aportar. Por ejemplo, `resolve_device_id` con «living room» encuentra dos sensores parecidos (`living` y `living comedor`) y no debe adivinar. MCP resuelve esto con *elicitation* ([Elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)): el servidor le solicita un dato al usuario **a través del cliente**, sin pasar por el modelo.

##### Funcionamiento general

Antes del código conviene precisar tres puntos:

- **Quién pregunta.** La pregunta la formula el **servidor MCP**, desde dentro de una tool, y no el modelo. El modelo solicita la tool y recibe un único resultado: no ve la pregunta ni la respuesta.
- **Qué queda en espera.** Solo la llamada a la tool. La respuesta del modelo no se interrumpe: una vez obtenido el dato, la tool devuelve su resultado y el bucle de `process_query` continúa hasta completar la misma respuesta.
- **Cómo se implementa en la revisión 2026-07-28.** El servidor no mantiene abierta la petición. Responde al `tools/call` con un `InputRequiredResult` que contiene la pregunta, y el cliente **reenvía** el mismo `tools/call` junto con la respuesta del usuario. Ese reenvío lo realiza el SDK de forma automática (ver al final de esta sección).

La secuencia completa de una consulta con *elicitation* es:

1. El modelo solicita `resolve_device_id` y el cliente la ejecuta con `call_tool`.
2. El servidor responde con un `InputRequiredResult`, que contiene la pregunta y las opciones.
3. El SDK invoca `handle_elicitation` con esa pregunta.
4. `handle_elicitation` registra la pregunta en `PENDING`, bajo el `chat_id` de la consulta, y queda a la espera de la respuesta. Diseño de implementacion propio, esta parte no es estandar y queda abierta a implementaciones originales de cada cliente.
5. La página obtiene la pregunta con `GET /pending/{chat_id}`, la muestra con un botón por opción y envía la elección con `POST /answer/{chat_id}`.
6. `handle_elicitation` devuelve un `ElicitResult` y el SDK reenvía el `tools/call` con la respuesta.
7. El servidor devuelve el resultado de la tool, que se le entrega al modelo como cualquier otro `tool_result` y el modelo ni se entera que ocurrio elicitation.

Se distinguen así dos tramos, definidos por partes distintas:

| Tramo | Participantes | Lo define |
| :--- | :--- | :--- |
| Pregunta y respuesta (pasos 2, 3, 6 y 7) | Servidor MCP y cliente | El estándar MCP; lo implementa el SDK. |
| Presentación al usuario (pasos 4 y 5) | Cliente y página | Este cliente: el estándar no dicta la interfaz. |

##### El *callback* del cliente

El cliente debe entregarle al SDK una función que obtenga la respuesta del usuario. La documentación del SDK la llama *elicitation callback* y su forma es `async (context, params) -> ElicitResult` ([Callbacks](https://py.sdk.modelcontextprotocol.io/client/callbacks/)). Se entrega al construir el `Client` (`elicitation_callback=self.handle_elicitation`, ver 3.3.3). Es un método nuevo:

```python
async def handle_elicitation(self, context: ClientRequestContext, params: ElicitRequestParams) -> ElicitResult:
    """MCP elicitation: el servidor pregunta, el usuario elige en la página."""
    field, spec = next(iter(params.requested_schema["properties"].items()))
    options = spec["enum"]
    future = asyncio.get_running_loop().create_future()
    PENDING[self.chat_id] = {"message": params.message, "options": options, "future": future}
    try:
        choice = await asyncio.wait_for(future, timeout=300)
    except asyncio.TimeoutError:
        choice = None
    finally:
        PENDING.pop(self.chat_id, None)  # solo se borra la entrada de esta consulta
    self.trace.append({"type": "elicitation", "message": params.message, "options": options, "answer": choice})
    if choice is None:
        return ElicitResult(action="cancel")
    return ElicitResult(action="accept", content={field: choice})
```

- **Las opciones** se toman del esquema que envía el servidor (`requested_schema`): un único campo con una lista `enum` de valores posibles.
- **La espera** se implementa con un `future` de `asyncio`: un objeto sin valor inicial. El `await` suspende `handle_elicitation`, sin bloquear el resto del servidor web, hasta que `POST /answer/{chat_id}` le asigna un valor con `set_result`. Si en 5 minutos no se asigna, se considera cancelada.
- **La entrada de `PENDING`** se elimina en el bloque `finally`, tanto si hubo respuesta como si se venció el plazo.
- **El resultado** es `ElicitResult(action="accept", content={...})` con la opción elegida, o `action="cancel"` si el usuario canceló o no respondió. El estándar también contempla `"decline"` (rechazo explícito).

##### El estado compartido y los endpoints

Las preguntas pendientes se guardan en un diccionario a nivel de módulo. La clave es el `chat_id` de la consulta, y el valor, la pregunta, las opciones y el `future`:

```python
# Elicitation: a veces una tool le pide un dato al USUARIO (no al modelo). El cliente deja la
# pregunta acá, la página la muestra (GET /pending/{chat_id}) y la respuesta llega por
# POST /answer/{chat_id}. Hay una entrada por consulta, identificada por el chat_id que genera la
# página, para que dos chats en paralelo no se pisen las preguntas. No se guarda nada después.
PENDING: dict[str, dict] = {}
```

`dict[str, dict]` es una anotación de tipo; el valor inicial es un diccionario vacío. Se declara a nivel de módulo porque `GET /pending/{chat_id}` y `POST /answer/{chat_id}` son peticiones HTTP independientes de `POST /chat` y no tienen acceso a su instancia de `MCPClient`. Los dos endpoints:

```python
@app.get("/pending/{chat_id}")
def pending(chat_id: str):
    return {k: v for k, v in PENDING.get(chat_id, {}).items() if k != "future"}


@app.post("/answer/{chat_id}")
def answer(chat_id: str, body: dict = Body(...)):
    fut = PENDING.get(chat_id, {}).get("future")
    if fut and not fut.done():
        fut.set_result(body.get("choice"))  # None = el usuario canceló
    return {}
```

`GET /pending/{chat_id}` devuelve la pregunta sin el `future`. Si no hay pregunta pendiente, devuelve `{}`.

La página genera el `chat_id` al enviar cada consulta, lo incluye en el cuerpo de `POST /chat` (ver 3.3.8) y, mientras espera la respuesta, consulta `GET /pending/{chat_id}` cada segundo. Si hay una pregunta, dibuja un botón por opción y, al elegir, envía `POST /answer/{chat_id}`:

```javascript
let asking = false;
const chatId = crypto.randomUUID();   // identifica esta consulta: su pregunta pendiente no se mezcla con la de otro chat
const timer = setInterval(async () => {
  wait.firstChild.textContent = "Pensando... " + Math.round((Date.now() - t0) / 1000) + " s";
  if (asking) return;
  const p = await (await fetch("/pending/" + chatId)).json();   // ¿una tool le hace una pregunta al usuario?
  if (!p.options) return;
  asking = true;
  const box = step("elicitation", "El servidor MCP pregunta: " + p.message);
  for (const o of [...p.options, null]) {
    const btn = document.createElement("button"); btn.textContent = o ?? "Cancelar"; btn.style.margin = "4px 6px 4px 0";
    btn.onclick = async () => { box.remove(); await fetch("/answer/" + chatId, { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ choice: o }) }); asking = false; };
    box.appendChild(btn);
  }
}, 1000);
```

El estándar exige que el cliente muestre *«opciones claras para rechazar y cancelar»*; por eso la página incluye el botón «Cancelar», que termina en `ElicitResult(action="cancel")`.

##### Consultas en paralelo

FastAPI atiende varias peticiones `POST /chat` de forma concurrente, cada una con su propia instancia de `MCPClient` y su propia conexión MCP. La única parte compartida entre consultas es `PENDING`, y por eso se indexa por `chat_id`.

##### Lo que resuelve el SDK

Lo que **no** aparece en el código del cliente lo hace el **[SDK]** de forma automática:

1. **Declarar la capacidad.** Como el cliente pasó un *callback*, el SDK le informa al servidor que soporta *elicitation*. Sin esa declaración, el servidor no pregunta: devuelve un error y el modelo debe consultarle al usuario en texto libre.
2. **Reenviar la llamada.** Cuando el servidor responde a un `tools/call` con una solicitud de datos, el SDK invoca el *callback* y **reenvía la llamada original junto con la respuesta del usuario**. Para el código del cliente, el proceso es transparente: `await self.client.call_tool(...)` demora hasta que el usuario elige.

```python
# mcp/client/session.py (SDK 2.3.0) — capacidades declaradas en cada petición
elicitation = (
    types.ElicitationCapability(form=types.FormElicitationCapability(), url=types.UrlElicitationCapability())
    if self._elicitation_callback is not _default_elicitation_callback   # ¿el cliente pasó un callback?
    else None
)

# mcp/client/_input_required.py — run_input_required_driver(...), extracto
while isinstance(current, InputRequiredResult):
    ...
    if current.input_requests:
        responses = await _dispatch_all(current.input_requests, dispatch)  # llama al callback del cliente
    ...
    current = await retry(responses, current.request_state)               # reenvía la tools/call con la respuesta
```

Estándar: *«Los servidores PUEDEN solicitar información a un usuario durante el procesamiento de una petición del cliente, enviando un InputRequiredResult que contiene una petición elicitation/create»*, y la respuesta viaja *«dentro de inputResponses en la petición reenviada»* ([Elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation)).

##### Otras formas de presentar la pregunta

El estándar define el intercambio entre servidor y cliente, pero no cómo se le presenta la pregunta al usuario ni cómo se la asocia con una conversación.

#### 3.3.8. De chat de consola a página web

La guía cierra con `chat_loop()` y `main()`: un bucle que lee de la consola, y el historial que se conserva entre consultas. El cliente de SensorHub los reemplaza por un servidor web con FastAPI. La página se entrega en `GET /`:

```python
@app.get("/")
def index():
    return FileResponse("index.html")
```

y las preguntas llegan por `POST /chat`, que crea el cliente, se conecta, procesa la consulta y limpia los recursos al terminar:

```python
@app.post("/chat")
async def chat(body: dict = Body(...)):
    trace: list[dict] = []
    # una conexión y una conversación nuevas por consulta: sin memoria
    client = MCPClient(trace, body["chat_id"])
    try:
        await client.connect_to_server(MCP_URL)
        reply = await client.process_query(body["message"], int(body.get("utc_offset_minutes", 0)))
        return {"reply": reply, "trace": trace}
    except Exception as e:
        while isinstance(e, BaseExceptionGroup) and e.exceptions:  # TaskGroup oculta la causa real
            e = e.exceptions[0]
        trace.append({"type": "error", "error": str(e)})
        return {"reply": f"Error: {e}", "trace": trace}
    finally:
        await client.cleanup()
```

- El cuerpo es `{"message": "<pregunta>", "chat_id": "<id>", "utc_offset_minutes": <desfase>}` y la respuesta, `{"reply": "<texto>", "trace": [...]}`. El `chat_id` lo genera la página y solo se usa para asociar las preguntas de *elicitation* con su consulta (ver 3.3.7). `utc_offset_minutes` es el desfase horario del navegador respecto de UTC (por ejemplo, `-180`); si falta, se toma 0 (ver 3.3.4).
- **Una conexión y una conversación nuevas por consulta**: el cliente no guarda nada entre consultas. (La guía, en cambio, conserva el historial en `self.messages` y ofrece el comando `clear`.) Es una simplificación deliberada: cada consulta se puede observar completa y de forma aislada.
- Los errores de la conexión MCP llegan envueltos en un `BaseExceptionGroup` (el SDK oculta la causa real); el `while` lo desenvuelve para mostrar el mensaje verdadero.

La interfaz es una sola página (`index.html`). Al enviar una pregunta, su JavaScript la manda a `/chat` y dibuja un bloque por cada entrada del `trace`:

```javascript
const r = await fetch("/chat", { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ message: text, chat_id: chatId, utc_offset_minutes: -new Date().getTimezoneOffset() }) });
const data = await r.json();
clearInterval(timer); out.innerHTML = "";
step("", "Pregunta: " + text);
for (const s of data.trace) {
  const { type, ...rest } = s;
  step(type, TITLES[type] || type, rest);
}
step("reply", data.reply);
```

Es lo que se muestra, paso a paso, en el ejemplo de la sección 5.

### 3.4. Resumen de los cambios

| # | Cambio | Motivo |
| :-: | :--- | :--- |
| 3.3.1 | Imports y constantes; configuración por variables de entorno. | Servidor web en lugar de consola; `.env` lo carga Docker Compose. |
| 3.3.2 | `AsyncAnthropic` en lugar de `Anthropic`. | No bloquear el servidor web mientras se espera al modelo. |
| 3.3.3 | Transporte Streamable HTTP con autenticación en lugar de *stdio*. | El servidor MCP de SensorHub es remoto y exige un token. |
| 3.3.4 | `instructions` del servidor antepuestas al *system prompt*, que además lleva la fecha y la zona horaria del usuario. Resources del servidor leídos al conectarse y adjuntados al *system prompt*. | La guía no usa ninguno de los dos; el estándar sugiere el primer uso y deja los resources en manos de la aplicación. |
| 3.3.5 | `await`, `system` calculado y `extra_body` con `chat_template_kwargs`. | Cliente asíncrono; apagar el razonamiento de Qwen3 en vLLM. |
| 3.3.6 | Registro `trace` y respuesta sin anotaciones. | Mostrar en la página cada mensaje que entra o sale. |
| 3.3.7 | *Elicitation*: método `handle_elicitation`, registro `PENDING` por `chat_id` y endpoints `/pending/{chat_id}` y `/answer/{chat_id}`. | Que el servidor pueda preguntarle algo al usuario, sin mezclar las preguntas de consultas simultáneas. |
| 3.3.8 | Endpoints de FastAPI y un cliente nuevo por consulta. | Chat web sin memoria entre consultas. |

---

## 4. Puesta en marcha

El cliente es un contenedor (`Stack/cliente-mcp-chat/`) que corre en la red `sensorhub_network`, junto al resto del stack. Requiere el stack y el servidor MCP levantados (crean la red) y el `.env` completo (ver 2.3).

```bash
cd Stack/cliente-mcp-chat
cp .env.example .env     # completar los valores
docker compose up -d --build
# Abrir http://localhost:8080
```

Como el cliente habla con el modelo por red, este puede correr en cualquier lugar alcanzable: otra máquina de la red local, de una VPN, o un servidor local, siempre que implemente la Messages API de Anthropic (ver 2.4).

---

## 5. Ejemplo completo: una consulta con elicitation

Pregunta del usuario: **«¿Cuál es la temperatura actual del living room?»**

En el registro de dispositivos hay dos sensores de temperatura (DHT) cuyo nombre se parece a «living room»: **`living`** y **`living comedor`**. La descripción es ambigua, y el servidor no adivina: le **pregunta al usuario** cuál de los dos es, mediante *elicitation* (página 05, sección 3.6). Es una pregunta del servidor al usuario, que no pasa por el modelo.

Lo que sigue es el registro real de una ejecución, tal como lo muestra la página de chat del cliente: un bloque por paso, en el mismo orden y con el mismo contenido. Los únicos cambios son que las 11 tools se resumen en una lista de nombres y que se abrevia la descripción de la tool que se muestra. Cómo se obtuvo y en qué formato está cada extracto se explica en 5.2.

> **Nota.** Este registro se capturó antes de que el cliente leyera los resources del servidor (3.3.4). Con la versión actual, entre el paso 1 y el paso 2 aparece además una entrada `mcp_resources` con el contenido de `sensorhub://device-types`, y el `system` del paso 2 lo incluye entre las `instructions` y el *system prompt* propio. El resto del flujo no cambia.

### 5.1. Vista general

```mermaid
sequenceDiagram
    actor U as Usuario
    participant A as Cliente
    participant M as Servidor MCP
    participant L as Modelo (LLM)

    U->>A: pregunta
    A->>M: descubrir instructions y tools
    M-->>A: instructions + 11 tools
    A->>L: system + pregunta + tools
    L-->>A: tool_use resolve_device_id("living room", "dht")
    A->>M: llamar resolve_device_id
    M-->>A: elicitation: ¿living o living comedor?
    A->>U: muestra las opciones
    U-->>A: elige «living»
    A-->>M: respuesta del usuario
    M-->>A: "aaaaaaaaaaaa"
    A->>L: conversación + tool_result
    L-->>A: tool_use get_current_climate("aaaaaaaaaaaa")
    A->>M: llamar get_current_climate
    M-->>A: texto con temperatura y humedad
    A->>L: conversación + tool_result
    L-->>A: texto final (end_turn)
    A-->>U: respuesta
```

El ciclo costó **tres llamadas al modelo**, **dos llamadas a tools** (una de ellas con una pregunta al usuario en medio) y el descubrimiento inicial.

### 5.2. Origen de los registros

Los extractos de 5.3 no se redactaron a mano ni se capturaron del tráfico de red: son las entradas del campo `trace` que devuelve `POST /chat` (ver 3.3.6 y 3.3.8). Es la misma información que dibuja la página: cada bloque de la página corresponde a una entrada del `trace`. En los extractos se omite el campo `type` de cada entrada, que solo determina el título y el color del bloque.

Todos los extractos están en **JSON**, salvo las `instructions` del paso 1, que son texto plano. El esquema, en cambio, depende del tipo de entrada:

| Paso | Entrada del `trace` | Esquema |
| :-: | :--- | :--- |
| 1 | `mcp_tools` | `instructions`: el texto que entrega el servidor MCP. `tools`: cada tool en el formato de la **Messages API de Anthropic** (`name`, `description`, `input_schema`), ya convertida por `connect_to_server` a partir de la respuesta MCP. |
| 2 y 5 | `llm_request` | Campos `system` y `messages` del cuerpo enviado a la **Messages API**. Se omiten `model`, `max_tokens` y `tools`, que no cambian entre llamadas. En el paso 5 solo se muestran los dos mensajes nuevos. |
| 3, 6 y 8 | `llm_response` | Mensaje del modelo en el formato de la **Messages API**: `role`, `content` (bloques `text` o `tool_use`) y `stop_reason`. |
| 4 | `elicitation` | **Formato propio de `app.py`**: la pregunta (`message`), las opciones (`options`) y la opción elegida (`answer`). |
| 4 y 7 | `tool_call` | **Formato propio de `app.py`**: nombre de la tool, argumentos, `is_error` y el texto del resultado. |

**Lo que el registro no incluye:**

- **Los mensajes JSON-RPC entre el cliente y el servidor MCP** (`server/discover`, `tools/list`, `tools/call` y el `InputRequiredResult` de la *elicitation*). Los envía y recibe el **[SDK]**, y `app.py` no los registra. El `trace` muestra lo que `app.py` le entrega al SDK y lo que recibe de él.
- **La respuesta HTTP completa de la API del modelo** (identificador, consumo de *tokens*, etc.). `app.py` registra solo `content` y `stop_reason`.

**Cómo obtener el registro.** Desde la página, en las herramientas de desarrollo del navegador: pestaña *Red*, petición `chat`, pestaña *Respuesta*. Sin la página, con `curl`, se envía la misma consulta que envía la página. Como la consulta incluye una *elicitation*, la respuesta se envía desde una segunda terminal:

```bash
# Terminal 1: enviar la consulta y guardar la respuesta completa.
# El comando queda en espera hasta que se responde la elicitation.
curl -s -X POST http://localhost:8080/chat -H "Content-Type: application/json" \
  -d '{"message": "¿Cuál es la temperatura actual del living room?", "chat_id": "demo"}' > consulta.json
```

```bash
# Terminal 2: consultar la pregunta pendiente de esa consulta y responderla
curl -s http://localhost:8080/pending/demo
curl -s -X POST http://localhost:8080/answer/demo -H "Content-Type: application/json" \
  -d '{"choice": "living (dht, aaaaaaaaaaaa)"}'
```

Con el archivo `consulta.json` se extrae cualquier entrada con `jq`. Por ejemplo, la secuencia de tipos y la primera respuesta del modelo, que corresponde al paso 3:

```bash
jq -r '.trace[].type' consulta.json
# mcp_tools, llm_request, llm_response, elicitation, tool_call, llm_request,
# llm_response, tool_call, llm_request, llm_response (una por línea)

jq '[.trace[] | select(.type == "llm_response")][0].message' consulta.json
```

```json
{
  "role": "assistant",
  "content": [
    {
      "id": "chatcmpl-tool-9f70614f4a0f501d",
      "input": {"description": "living room", "device_type": "dht"},
      "name": "resolve_device_id",
      "type": "tool_use"
    }
  ],
  "stop_reason": "tool_use"
}
```

Entre ejecuciones cambian los identificadores (`id`), los valores medidos y el orden de las claves dentro de cada bloque. La secuencia de entradas y su estructura se mantienen.

### 5.3. Paso a paso

#### Paso 1 — Descubrimiento (Cliente ⇄ MCP)

El cliente le pide al servidor sus `instructions` y la lista de tools, y las muestra en el primer bloque (violeta). Las `instructions` son:

> SensorHub expone sensores y actuadores físicos de un hogar o laboratorio. Cada dispositivo tiene un device_id (su dirección MAC: 12 caracteres hexadecimales) y puede tener un nombre amigable registrado (un lugar o un apodo, como 'living'). Si el usuario nombra un dispositivo por un lugar o un apodo, obtener primero su device_id con resolve_device_id; si da el device_id, usarlo directamente. El resource sensorhub://device-types describe los tipos de dispositivo disponibles.

Y las 11 tools, cada una con `name`, `description` e `input_schema`: `get_current_climate`, `get_climate_at`, `get_climate_trend`, `resolve_device_id`, `get_last_motion_event`, `had_motion_in_range`, `count_motion_events`, `set_switch_state`, `get_switch_state`, `get_switch_on_duration` y `count_switch_toggles`. Una de ellas, con su descripción abreviada:

```json
{"name": "resolve_device_id",
 "description": "Traduce una descripción en lenguaje libre de un dispositivo (por ejemplo \"cocina\", \"el de la oficina\") al device_id exacto que esperan las demás tools. Llamarla ANTES de cualquier tool de lectura o de comando… (abreviado)",
 "input_schema": {"type": "object",
                  "properties": {"description": {"type": "string", "minLength": 1, "maxLength": 100, "description": "Cómo se refirió el usuario al dispositivo…"},
                                 "device_type": {"anyOf": [{"type": "string", "enum": ["dht", "pir", "switch"]}, {"type": "null"}], "default": null, "description": "Tipo de dispositivo si se puede inferir de la pregunta…"}},
                  "required": ["description"]}}
```

> **Quién lo hace.** El `server/discover` y el `tools/list` los envía el **[SDK]** (el primero, solo, al entrar en el `Client`; ver 3.3.3). Del lado del **[app.py]**: leer `client.instructions` y llamar a `list_tools()` en `connect_to_server`.

#### Paso 2 — Primera llamada al modelo (Cliente → LLM)

Lo enviado (junto con las 11 tools del paso 1):

```json
{
  "system": "<las instructions del paso 1>\n\nRespondé en español, breve y directo. Fecha y hora actual (UTC): 2026-11-24 21:14:55.",
  "messages": [
    {"role": "user", "content": "¿Cuál es la temperatura actual del living room?"}
  ]
}
```

El `system` es la concatenación de las `instructions` del servidor y el *system prompt* propio del cliente, que agrega la fecha para que el modelo pueda resolver expresiones como «en la última hora».

> **Nota.** Este registro se capturó antes de que el cliente enviara la zona horaria del usuario. Con la versión actual, el *system prompt* propio es el de la sección 2.3, con la hora UTC y la local (ver 3.3.4).

> **Quién lo hace.** Todo **[app.py]**, y no es MCP: armar el `system` en `process_query` y llamar a `messages.create`. Que las `instructions` vayan al `system` es **decisión del cliente**: es el ejemplo que da el estándar, pero no una obligación, y hay otras formas (ver la tabla de 3.3.4).

#### Paso 3 — El modelo pide una tool (LLM → Cliente)

```json
{"role": "assistant",
 "content": [{"type": "tool_use", "id": "chatcmpl-tool-9447c5463c4e89ed", "name": "resolve_device_id",
              "input": {"description": "living room", "device_type": "dht"}}],
 "stop_reason": "tool_use"}
```

Decidió el modelo (el cliente no): siguiendo las `instructions`, antes de consultar la temperatura necesita el `device_id` de «living room», y dedujo `device_type: "dht"` porque se habla de temperatura. `stop_reason: "tool_use"` indica que terminó pidiendo una tool en lugar de responder.

> **Quién lo hace.** El **modelo**: ni el SDK ni el cliente deciden pedir una tool. El **[app.py]** solo reconoce los bloques `tool_use` al recorrer `response.content`.

#### Paso 4 — El servidor pregunta al usuario (elicitation)

El cliente ejecuta la tool pedida. En medio de esa ejecución, el servidor encuentra dos coincidencias y le devuelve al cliente una **pregunta para el usuario**. La página la muestra como un bloque (rosa) con un botón por opción, y el cliente espera la respuesta antes de continuar:

```json
{"message": "«living room» coincide con más de un dispositivo. Elegir a cuál se refiere, o «Ninguno de estos» para volver a indicar el nombre o el device_id exacto:",
 "options": ["living comedor (dht, 111111111111)", "living (dht, aaaaaaaaaaaa)", "Ninguno de estos"],
 "answer": "living (dht, aaaaaaaaaaaa)"}
```

Cada opción lleva nombre, tipo y `device_id`, para que sean distinguibles aunque dos dispositivos compartan nombre. En esta ejecución, el usuario eligió **«living (dht, aaaaaaaaaaaa)»**.

Con la respuesta, la tool termina y el cliente registra su resultado (bloque naranja):

```json
{"name": "resolve_device_id",
 "arguments": {"description": "living room", "device_type": "dht"},
 "is_error": false,
 "result": "aaaaaaaaaaaa"}
```

Dos detalles importantes:

- **El modelo no se entera de la pregunta.** Solo recibirá el resultado final de la tool (`aaaaaaaaaaaa`). La pregunta y la elección ocurren entre el servidor y el usuario.
- **Sin elicitation, el desempate sería otro.** Si el cliente no la soporta, la tool responde con error («No se identificó ningún dispositivo que coincida con 'living room'…») y es el modelo quien le pregunta al usuario en texto libre, lo que cuesta una vuelta más al modelo y depende de cómo redacte la pregunta.

> **Quién lo hace.**
> - **[app.py]**: ejecutar la tool con `call_tool` y entregarle al cliente el *callback* `handle_elicitation`. Cómo se le pregunta al usuario (`GET /pending/{chat_id}`, `POST /answer/{chat_id}` y los botones de la página) es diseño propio de este cliente.
> - **[SDK]**, automático: declarar al servidor que el cliente soporta *elicitation* (porque se le pasó un *callback*) y, cuando el servidor pregunta, llamar al *callback* y **reenviar la llamada original con la respuesta del usuario**. El detalle y el código fuente del SDK están en 3.3.7.

#### Paso 5 — Segunda llamada al modelo (Cliente → LLM)

Lo enviado es lo del paso 2 (`system` y las `tools` no cambian) con **dos mensajes más al final** de `messages`: el pedido del modelo, tal como lo dio, y el resultado de la tool, vinculado por `tool_use_id`:

```json
{"role": "assistant",
 "content": [{"type": "tool_use", "id": "chatcmpl-tool-9447c5463c4e89ed", "name": "resolve_device_id",
              "input": {"description": "living room", "device_type": "dht"}}]},
{"role": "user",
 "content": [{"type": "tool_result", "tool_use_id": "chatcmpl-tool-9447c5463c4e89ed",
              "content": [{"type": "text", "text": "aaaaaaaaaaaa"}], "is_error": false}]}
```

El modelo no recuerda nada entre llamadas: recibe la conversación completa cada vez.

> **Quién lo hace.** Todo **[app.py]** (al final de cada vuelta de `process_query`), y no es MCP: agregar a la conversación el pedido del modelo y el `tool_result`. Ese formato lo define la Messages API de Anthropic (ver 3.2).

#### Paso 6 — El modelo pide la tool de consulta (LLM → Cliente)

Con el `device_id` en la conversación, el modelo pide la temperatura:

```json
{"role": "assistant",
 "content": [{"type": "tool_use", "id": "chatcmpl-tool-b95ee4f4c2b1b753", "name": "get_current_climate",
              "input": {"device_id": "aaaaaaaaaaaa"}}],
 "stop_reason": "tool_use"}
```

> **Quién lo hace.** El **modelo**, igual que en el paso 3.

#### Paso 7 — El cliente ejecuta la consulta (Cliente ⇄ MCP ⇄ InfluxDB)

```json
{"name": "get_current_climate",
 "arguments": {"device_id": "aaaaaaaaaaaa"},
 "is_error": false,
 "result": "La temperatura del sensor 'aaaaaaaaaaaa' es 40.0°C y la humedad es 68.0% (registradas a las 2026-11-24 21:14:59 UTC)."}
```

El servidor devuelve **texto ya redactado**, con el dato y su marca de tiempo, en lugar de un número suelto.

> **Quién lo hace.** Igual que en el paso 4: `call_tool` es **[app.py]** y el pedido MCP lo arma el **[SDK]**. Además, el **[app.py]** convierte el resultado con `tool_result_content` y lo agrega a la conversación.

#### Paso 8 — Respuesta final (LLM → Cliente → Usuario)

El cliente reenvía la conversación con cuatro mensajes nuevos respecto del paso 2 (los dos del paso 5 y los dos siguientes, con el pedido de `get_current_climate` y su `tool_result`) y el modelo, esta vez, responde con texto en lugar de pedir otra tool:

```json
{"role": "assistant",
 "content": [{"type": "text", "text": "La temperatura actual del living room es **40.0 °C** (humedad 68%), registrada a las 21:14:59 UTC."}],
 "stop_reason": "end_turn"}
```

`stop_reason: "end_turn"` indica que el modelo terminó. El cliente devuelve ese texto al usuario (último bloque, en blanco) y termina. El modelo interpretó el resultado y lo reformuló; el servidor solo aportó el dato.

> **Quién lo hace.** El **modelo** decide terminar. El **[app.py]** detecta que el `stop_reason` no es `tool_use` y devuelve el texto; lo que lo hace un bucle es el `for` de `process_query`, con tope de `MAX_TOOL_TURNS`.

> El texto final del modelo cambia entre ejecuciones (no es determinista), igual que el orden o la forma de pedir las tools en modelos más chicos. Lo que sí es estable es la secuencia. Los valores medidos (40.0 °C, 68 %) son los del momento de la ejecución.

---

## 6. Preguntas frecuentes

**¿Por qué viajan las tools al modelo aun cuando el mensaje es "hola"?**
Porque la API del modelo no tiene memoria: en cada petición solo conoce lo que va incluido. Si las tools y las instrucciones no se envían, el modelo no sabe que existen. Es el costo de cada tool conectada: su nombre, descripción y esquema ocupan contexto en todos los mensajes. Es decisión del cliente qué enviar; algunos clientes lo optimizan (por ejemplo cargando los esquemas de las tools solo cuando hacen falta).

**¿Quién decide cuándo usar una tool?**
El modelo. La especificación define las tools como *controladas por el modelo* ("*model-controlled*"), y recomienda que haya siempre una persona en el circuito con la posibilidad de rechazar una invocación.

**¿El cliente mínimo pide confirmación antes de ejecutar una tool?**
No. Ejecuta lo que el modelo pida, incluida `set_switch_state`, que actúa sobre un dispositivo físico. Un cliente de producción debería mostrar la llamada y pedir confirmación, sobre todo para las tools marcadas con `destructiveHint` (ver 05, sección 3.2). Es una simplificación deliberada de este cliente didáctico.

**¿Para qué sirven las `instructions` del servidor, si ya está la `description` de cada tool?**
Las `instructions` son contexto general que aplica a todas las tools (qué es un `device_id`, cuándo resolver un nombre). La `description` de cada tool explica esa tool en particular. Lo específico de una tool no debe ir en las instrucciones generales: el modelo lo vería también al usar tools donde no corresponde.

**¿Qué pasa si el modelo pide una tool inexistente o con argumentos inválidos?**
El servidor valida los argumentos contra el `inputSchema` y devuelve un resultado con `isError: true` y el motivo. El cliente se lo pasa al modelo, que puede corregir el pedido. Para evitar bucles infinitos, el cliente limita las vueltas al modelo por consulta.

---

## 7. Limitaciones deliberadas del cliente mínimo

| Decisión | Motivo |
| :--- | :--- |
| **Sin memoria** entre consultas | Cada consulta se puede observar completa y de forma aislada. |
| **Sin *streaming*** de la respuesta | Una sola petición/respuesta por vuelta; más simple de seguir. |
| **Una conexión MCP nueva por consulta** | Evita manejar sesiones persistentes y reconexiones. |
| **Sin confirmación** de acciones | Ver la sección 6, «¿El cliente mínimo pide confirmación antes de ejecutar una tool?». |
| **Preguntas pendientes solo en memoria** (elicitation) | Cada consulta guarda su pregunta en `PENDING`, bajo su `chat_id`, hasta que se responde o vence el plazo de 5 minutos, y la elimina después. Si el cliente se reinicia, las preguntas pendientes se pierden. |
| **Máximo de 10 vueltas con tools** (`MAX_TOOL_TURNS`, como en la guía) | Corta bucles de tools. |
| **System prompt fijo y mínimo** | Todo lo del dominio vive en el servidor MCP, no en el cliente. |

---

## 8. Referencias

> Las citas textuales de la documentación oficial que aparecen en esta página están **traducidas al español** (traducción propia). Los textos originales, en inglés, están en las páginas enlazadas a continuación y en el lugar donde se cita cada una.

- **Guía oficial:** [Build an MCP client](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-client) · [Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture)
- **Protocolo MCP (revisión 2026-07-28):** [Especificación](https://modelcontextprotocol.io/specification/2026-07-28) · [Streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) · [Versioning and Compatibility](https://modelcontextprotocol.io/specification/2026-07-28/basic/lifecycle) · [Discovery](https://modelcontextprotocol.io/specification/2026-07-28/server/discover) · [Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) · [Elicitation](https://modelcontextprotocol.io/specification/2026-07-28/client/elicitation) · [Esquema](https://modelcontextprotocol.io/specification/2026-07-28/schema)
- **SDK de Python de MCP:** [Documentación v2](https://py.sdk.modelcontextprotocol.io/) · [Transports](https://py.sdk.modelcontextprotocol.io/client/transports/) · [Callbacks](https://py.sdk.modelcontextprotocol.io/client/callbacks/) · [Novedades respecto de la v1](https://py.sdk.modelcontextprotocol.io/whats-new/) · [Repositorio](https://github.com/modelcontextprotocol/python-sdk)
- **API del modelo:** [Anthropic — Messages API](https://docs.anthropic.com/en/api/messages) · [Anthropic — Tool use](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/overview)
- **Servidor de modelos:** [vLLM — Claude Code (Messages API de Anthropic)](https://docs.vllm.ai/en/latest/serving/integrations/claude_code/) · [vLLM — Tool calling](https://docs.vllm.ai/en/latest/features/tool_calling/) · [Qwen — Function calling](https://qwen.readthedocs.io/en/latest/framework/function_call.html)

