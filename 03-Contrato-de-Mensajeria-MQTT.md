# 03. Contrato de Mensajería MQTT y Catálogo de Tópicos

Este documento define la especificación de comunicación MQTT sugerida para los firmwares de borde, el broker EMQX y los futuros clientes y servidores MCP.

---

## 1. Jerarquía Canónica de Tópicos

Todos los tópicos del proyecto siguen la siguiente estructura uniforme:

```text
sensorhub/<device_type>/<device_id>/<canal>
```

- **`sensorhub`:** Dominio raíz global.
- **`<device_type>`:** Clase funcional del dispositivo (`dht`, `pir`, `switch`).
- **`<device_id>`:** Identificador físico unívoco del microcontrolador. Derivado de la **dirección MAC Wi-Fi de fábrica** del chip en minúsculas sin separadores (ejemplo: `983dae529858`). Los simuladores usan el mismo formato, con un mismo carácter repetido para distinguirlos de los dispositivos reales (`aaaaaaaaaaaa` DHT, `bbbbbbbbbbbb` PIR, `cccccccccccc` switch); el servidor MCP no acepta ningún otro formato de `device_id`.
- **`<canal>`:**
  - `telemetry`: Datos de sensado, eventos de detección o acuses de estado emitidos por el nodo.
  - `command`: Órdenes remotas recibidas por actuadores.
  - `status`: Presencia y ciclo de vida (LWT) con retención.

---

### Conexión al broker

Todo cliente se autentica con usuario y contraseña al conectarse. Hay un usuario por rol: `esp`, compartido por todos los dispositivos, y `mcp`, para el servidor MCP. Un cliente sin credenciales es rechazado. Además, cada usuario solo publica en los canales de su rol: `esp` en `telemetry` y `status`, y `mcp` en `command`. El detalle está en [[04. Infraestructura y Pipeline|04-Infraestructura-y-Pipeline-EMQX-InfluxDB]], secciones 2.1 y 2.2.

---

## 2. Reglas Globales para Payloads

1. **JSON Estricto:** Todos los cuerpos de mensaje deben ser objetos JSON válidos.
2. **Minúsculas Obligatorias:** Todas las claves y valores textuales se definen exclusivamente en minúsculas (`"state"`, `"on"`, `"off"`, `"online"`, etc.).
3. **Cero Redundancia:** Los campos `device_id` y `device_type` residen en el tópico y **no se incluyen en el payload**.
4. **Timestamp de origen (`ts`):** todo payload generado en vivo por el dispositivo (telemetría, comandos, y el `{"online": true}` publicado al conectar) incluye un campo `ts` con la hora de generación en **epoch de milisegundos** (ej. `1718000000000`). Es la única excepción a la regla anterior en el sentido de que no es un dato del tópico, pero tampoco es redundante: nada más en el mensaje indica cuándo se generó. La única excepción al campo `ts` es el payload del Last Will (`{"online": false}`): se registra una sola vez al conectar y el broker lo publica recién cuando detecta la desconexión, así que cualquier `ts` que llevara reflejaría el momento de conexión, no el de la caída real — ver sección 6.
---

## 3. Catálogo por Dispositivo

| Dispositivo (`device_type`) | Canal | Dirección | QoS | Retain | Acción / Disparo | Payload |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **`dht`** | `telemetry` | ESP ➔ Broker | 1 | ✅ | Lectura periódica | `{"temperature": 22.0, "humidity": 45.0, "ts": 1718000000000}` |
| **`pir`** | `telemetry` | ESP ➔ Broker | 1 | ❌ | Movimiento detectado | `{"motion": true, "ts": 1718000000000}` |
| | `telemetry` | ESP ➔ Broker | 1 | ❌ | Zona despejada / Reposo | `{"motion": false, "ts": 1718000000000}` |
| **`switch`** | `command` | MCP ➔ ESP | 1 | ❌ | Orden: Encender | `{"state": "on", "ts": 1718000000000}` |
| | `command` | MCP ➔ ESP | 1 | ❌ | Orden: Apagar | `{"state": "off", "ts": 1718000000000}` |
| | `telemetry` | ESP ➔ Broker | 1 | ✅ | Estado inicial (`off`) al arrancar, reconexión y confirmación de estado | `{"state": "on", "ts": 1718000000000}` o `{"state": "off", "ts": 1718000000000}` |
| **`*` (todos)** | `status` | ESP/EMQX ➔ Red | 1 | ✅ | Presencia online (ESP) | `{"online": true, "ts": 1718000000000}` |
| **`*` (todos)** | `status` | EMQX ➔ Red | 1 | ✅ | Caída abrupta — Last Will (sin `ts`, ver regla 4 de la sección 2) | `{"online": false}` |

> **Nota sobre Retain en PIR:** El tópico `pir/telemetry` usa `retain=false`: publica eventos y no un estado, y las tools del PIR los leen de InfluxDB, no del tópico. Ver el punto 6.

---

## 4. Parser de Comandos del Actuador (`switch`)

Para garantizar la seguridad del hardware, el controlador en C debera implementar un contrato estricto:

- **Clave admitida:** Únicamente `"state"`. Nombres alternativos (`"command"`, `"action"`, `"status"`) son rechazados para mantener un estandar de comunicacion y que no haya ambiguedades.
- **Valores admitidos:** Exclusivamente `"on"` o `"off"` en minúsculas.
- **Respuesta ante payloads inválidos:** Si llega un JSON mal formado o con valores no reconocidos (ej. `{"state": "ON"}` o `{"state": "1"}`):
  - El microcontrolador **no conmuta el pin GPIO**.
  - **No emite falso feedback** en el canal de telemetría.
  - Emite un mensaje en el log serial: `ESP_LOGW` ante valores no reconocidos y `ESP_LOGE` si el JSON está mal formado.

Estas reglas podrian extenderse a futuros actuadores de otros tipos, lo importante es mantener un mismo estandar a lo largo de todo el proyecto.

---

## 5. Canal de Disponibilidad (`status` / LWT)

- **Tópico:** `sensorhub/<device_type>/<device_id>/status`
- **QoS:** 1, **Retain:** `true`.
- **Al conectar el ESP32:** Publica `{"online": true, "ts": <epoch_ms>}` — el `ts` es el momento real de conexión.
- **Al desconectarse abruptamente:** El broker EMQX publica el Last Will registrado: `{"online": false}`, **sin `ts`** — ese payload se fija una sola vez al conectar (es lo que el broker va a reenviar tal cual si la sesión se corta), así que cualquier timestamp que llevara reflejaría el momento de conexión, no el de la caída real. La regla de EMQX cubre este caso con `now_timestamp()` (ver sección 6).
- **Utilidad para el MCP:** Permite al servidor MCP conocer la disponibilidad de todos los dispositivos mediante la suscripción a `sensorhub/+/+/status` sin esperar a que un comando falle por timeout. Esto podria servir por ejemplo para un escenario donde se dice "Que temperatura hizo en casa en la ultima hora" y el MCP no envie el comando si por ejemplo ya sabe que el dispositivo no esta online, y podria responder "La temperatura de casa no esta disponible desde hace 4 horas, se pudo cortar la conexion o el suminitro electrico".

---

## 6. Duplicados, Timestamps y Retain: Análisis por Dispositivo

QoS 1 garantiza entrega *al menos una vez*, lo que implica que pueden llegar mensajes duplicados. El impacto real de esos duplicados depende de cuatro variables interrelacionadas: **quién asigna el timestamp**, **cuánto tiempo puede tardar el duplicado en llegar**, **si el tópico tiene Retain activo**, y **qué componente del pipeline es el que falla**.

---

### Variable 1: ¿Dónde se asigna el timestamp?

Hay tres lugares posibles donde puede originarse el timestamp de un punto en InfluxDB:

| Origen | Precisión temporal | Comportamiento con duplicados QoS 1 |
|:---|:---|:---|
| **ESP32** (incluye `ts` en el payload) ← *este pipeline, caso normal* | Alta — hora real de medición | Dos duplicados tienen el mismo `ts` → InfluxDB **sobreescribe** → 1 punto |
| **EMQX** (`now_timestamp('millisecond')` en la regla SQL) ← *este pipeline, solo cuando falta `ts`* | Alta — hora de llegada al broker | Timestamps distintos → **2 puntos separados** |
| **InfluxDB** (sin timestamp en el Line Protocol) | Menor — hora de ingesta | Timestamps distintos → **2 puntos separados** |

Las cuatro reglas (`dht`, `pir`, `switch`, `status`) extraen `coalesce(payload.ts, now_timestamp('millisecond'))` y lo escriben como timestamp explícito del Line Protocol, con `precision=ms`. En la práctica esto combina las dos primeras filas: el caso normal es la primera fila (el payload trae su `ts`, puesto por el dispositivo al momento de generar el mensaje, mientras su reloj esté sincronizado), y la segunda fila queda como respaldo para los casos en que no hay `ts` disponible: el Last Will de `status` (ver sección 5) y los mensajes de un dispositivo cuyo reloj todavía no sincronizó por SNTP (ver más abajo). La tercera fila (sin ningún timestamp, InfluxDB asignando por su cuenta) ya no ocurre en ningún caso de este pipeline.

Importante: los simuladores Python usan el reloj del propio contenedor Docker (`time.time()`) para generar `ts`, no un servidor NTP dedicado — razonable para este entorno de desarrollo, porque Docker Desktop/el host ya sincronizan su reloj por su cuenta. El firmware real del ESP32, que no tiene reloj de tiempo real propio con batería en la mayoría de las placas de desarrollo, sincroniza su hora por SNTP al arrancar (módulo `time_mgr`, ver [[07. Firmwares y Dispositivos ESP32|07-Firmwares-y-Dispositivos-ESP32]], sección 5.3). Mientras el reloj no esté sincronizado, el firmware omite `ts` en vez de mandar una hora de 1970, y la regla cae en `now_timestamp()` igual que con el Last Will.

---

### Variable 2: ¿Cuánto puede tardar un duplicado?

Un duplicado de QoS 1 no siempre llega en milisegundos. Puede demorarse mucho más si:

- El ESP32 no recibió el `PUBACK` y reintenta tras un intervalo de backoff.
- EMQX se reinicia y al volver a conectarse el ESP32 reenvía mensajes encolados localmente.
Los mensajes retenidos no generan duplicados en InfluxDB: el motor de reglas no es un suscriptor. Una regla `SELECT ... FROM "sensorhub/dht/+/telemetry"` se evalúa cada vez que un cliente *publica* en ese tópico, y los retenidos solo se entregan a quien se suscribe. Por eso un mensaje retenido se escribe una sola vez, cuando se publica.

---

### Variable 3: Retain activo en el tópico

El flag `retain=true` hace que EMQX guarde el último mensaje del tópico y lo entregue a cada cliente que se suscriba después (por ejemplo, el MCP cuando lee el estado actual por MQTT).

EMQX guarda los retenidos en disco (`retainer.backend.storage_type = disc` en `emqx.conf.template`), dentro del directorio de datos del contenedor (`/opt/emqx/data`), sin volumen hacia el host. Se conservan tanto si se corta la conexión de un dispositivo como si se reinicia EMQX (`docker restart` o `docker compose restart`). Solo se pierden si se elimina el contenedor (`docker compose down`).

Esto tiene implicancias muy distintas según el dispositivo:

---

### Variable 4: Qué componente falla — EMQX, InfluxDB o la red

El análisis de arriba asume mensajes que, tarde o temprano, recorren todo el pipeline. Pero el punto exacto donde algo falla también cambia el resultado — caerse el broker no es lo mismo que caerse la base de datos, y una red simplemente lenta (sin que nada se caiga) genera su propio tipo de desfase.

- **Se cae EMQX (el broker):** el publish del dispositivo no llega a destino mientras dura la caída. Qué pasa con ese mensaje depende de si el cliente MQTT del dispositivo guarda en una cola local los mensajes QoS 1 no confirmados mientras está desconectado (comportamiento que varía según la librería/firmware, y está acotado por un límite de tamaño de cola). Si se guarda y se reenvía al reconectar, ese reenvío llega más tarde — y sin timestamp propio en el payload, se registra con la hora de reconexión, no con la hora real del evento. Si el cliente no guarda nada mientras está desconectado, el mensaje se pierde directamente.
- **Se cae InfluxDB:** a diferencia del caso anterior, EMQX sigue recibiendo y procesando el mensaje MQTT con total normalidad — la caída de Influx no afecta en nada la recepción ni la evaluación de la regla SQL. El fallo ocurre un paso después, en la acción HTTP de escritura. El conector configurado en `broker/templates/emqx.conf.template` no define `resource_opts` explícitos para esa acción, por lo que corre con el comportamiento por defecto de EMQX para un bridge HTTP: buffer y reintento automático, pero acotados en tiempo y memoria (no indefinidos). Si la caída de Influx dura más que esa ventana, ese punto se pierde silenciosamente — el mensaje MQTT se procesó bien, pero su escritura final nunca se concreta.
- **No se cae nada, pero la red está lenta:** no hay pérdida ni reintento — el mensaje simplemente demora en llegar. Sin timestamp en el payload, el punto en InfluxDB queda con la hora de llegada, no con la hora real del evento, y el desfase es exactamente igual a la demora de red. No hay ningún techo garantizado por el protocolo para esa demora: QoS 1 asegura entrega *eventual*, no entrega *rápida*.
- **Retain=true + timestamp en el payload, combinados:** un nuevo suscriptor (o un cliente que lea directo del tópico MQTT en vez de consultar InfluxDB) obtendría el último mensaje conocido junto con el momento real en que se generó — en lugar de un dato sin forma de saber qué tan viejo es. Esto es relevante puntualmente durante una caída de InfluxDB, ya que ofrece una vía de consulta alternativa que no depende de la base de datos.

---

### Análisis por dispositivo

#### Switch (actuador)

Los comandos al switch son **idempotentes por naturaleza**: ejecutar `{"state": "off"}` N veces seguidas produce el mismo estado que ejecutarlo una sola vez. El firmware simplemente escribe el mismo nivel lógico en el pin GPIO.

El switch debe tener **Retain en su canal de telemetría** (`switch/telemetry`): el último estado confirmado por hardware queda disponible para cualquier cliente que se suscriba, lo cual es deseable para que el servidor MCP pueda conocer el estado actual sin esperar una nueva emisión.

> **Estado inicial al arrancar y reconexión:** al iniciar, el switch fija la salida en nivel inactivo (`off`) y publica inmediatamente `{"state": "off", "ts": ...}` con `retain=true` en `telemetry` antes de suscribirse a `command`. De este modo, si la placa se reinicia estando encendida, el mensaje retenido en el broker y el registro en InfluxDB pasan a reflejar el estado real (`off`) sin esperar un nuevo comando. Además, en cada reconexión al broker republica su estado lógico actual (`on` u `off`). Esto agrega en InfluxDB un punto con el mismo estado; `count_switch_toggles` cuenta transiciones, no puntos, así que no lo cuenta como un cambio.

| Escenario | Resultado |
|:---|:--- |
| Duplicado QoS 1 llega tarde | Pin ya estaba en ese estado → sin efecto. Feedback duplicado en InfluxDB (punto extra en mismo estado, redundante pero no afecta la serie temporal) |

**Qué pasa según qué componente falla (ver Variable 4):**

- **Se cae EMQX:** el comando (`switch/command`) no llega al dispositivo mientras dura la caída — el MCP queda esperando la confirmación síncrona en `telemetry` (Escenario B de [[01-Vision-y-Arquitectura]]) y no la recibe, lo que dispararía un timeout del lado del MCP. Al volver el broker, el switch no re-ejecuta nada solo, porque nunca recibió el comando — haría falta reenviarlo explícitamente.- **Se cae InfluxDB:** el camino de comando funciona igual, porque no depende de Influx — el switch conmuta, publica el acuse en `telemetry`, y el MCP recibe la confirmación con normalidad. Lo único afectado es el registro histórico: ese cambio de estado no queda escrito en la medición `switch_telemetry` mientras dure la caída (más allá de la ventana de buffer/reintento del conector).
- **Red lenta sin caídas:** el Escenario B espera de forma síncrona la confirmación en `telemetry` antes de responderle al LLM. Si la red está lenta, esa espera se alarga — pudiendo superar el timeout que tenga configurado el MCP, aunque el switch sí haya conmutado correctamente. La confirmación llegaría "tarde" desde la perspectiva del MCP, aunque sea válida.
- **Retain=true + timestamp, combinados (ya implementados):** cualquier cliente nuevo (no solo el que mandó el último comando) puede conocer el último estado confirmado junto con el momento real en que se confirmó — útil en particular si Influx estuviera caído en ese momento y alguien quisiera preguntar "¿en qué estado quedó la luz?" sin depender de la base de datos.

---

#### DHT (sensor de temperatura/humedad)

Publica periódicamente cada N segundos. Los duplicados son menos problemáticos porque la serie es densa.

| Opción | Pros | Contras |
|:---|:---|:---|
| **Retain=true** ← decisión actual | Nuevo suscriptor obtiene último valor inmediatamente, junto con su `ts` real | Ninguno relevante |
| **Retain=false** | — | Nuevo suscriptor debe esperar el próximo ciclo de emisión (hasta 10s) |
| **Timestamp en payload** ← implementado | Duplicados QoS 1 se sobreescriben en InfluxDB; habilita lectura directa por MQTT sin ambigüedad de antigüedad | Depende de que el reloj del dispositivo sea confiable (NTP en firmware real; reloj del contenedor en los simuladores) |

**Decisión:** DHT usa `Retain=true` porque, junto con el `ts` del payload, permite que la tool de lectura consulte el último valor conocido directamente por MQTT, con su hora real, y use InfluxDB como respaldo. Así quedó implementado en `get_current_climate` — ver la sección 4 de [[05. Servidor MCP y LLM|05-Servidor-MCP-y-LLM]].

**Qué pasa según qué componente falla (ver Variable 4):**

- **Se cae EMQX:** la lectura periódica que correspondía a esa ventana se pierde o se retrasa según si el cliente encola mensajes mientras está desconectado. Al tratarse de una serie densa (nueva lectura cada pocos segundos), perder o desplazar una lectura puntual tiene un impacto bajo frente a PIR o switch.
- **Se cae InfluxDB:** el ESP32 sigue publicando con normalidad y EMQX sigue procesando cada mensaje — lo único que se pierde son las escrituras a Influx durante la ventana de caída, generando un hueco en la serie histórica sin afectar al dispositivo ni al broker.
- **Red lenta sin caídas:** cada lectura individual podría llegar con cierto desfase respecto al momento real de la medición, pero al repetirse cada pocos segundos, el impacto de un desfase puntual queda diluido en la densidad de la serie — a diferencia de PIR, donde cada mensaje es el único registro de ese evento.
- **Retain=true + timestamp, combinados (ya implementados):** un cliente que lea directo del tópico (en vez de consultar Influx) obtiene la última lectura junto con el momento real en que se tomó — relevante puntualmente durante una caída de Influx. Para DHT este beneficio es menor que para switch o PIR, porque el próximo ciclo de publicación (a los pocos segundos) ya resuelve el hueco por sí solo.

---

#### PIR (sensor de movimiento)

Es el caso **más crítico**: emite solo cuando hay un evento (movimiento detectado / zona despejada). Los mensajes son esporádicos y altamente significativos en términos temporales.

Las tools del PIR (`had_motion_in_range`, `count_motion_events`, `get_last_motion_event`) consultan la serie de eventos en InfluxDB, no el tópico, así que no necesitan un retenido.

| Opción | Pros | Contras |
|:---|:---|:---|
| **Retain=false** ← decisión actual | Un suscriptor solo recibe eventos nuevos, nunca uno pasado al suscribirse | El último evento no se puede consultar por MQTT |
| **Retain=true** | Último evento disponible para nuevos suscriptores, con su hora real gracias a `ts` | Sin uso en las tools actuales |
| **Timestamp en payload** ← implementado | InfluxDB sobreescribe el duplicado con el mismo timestamp original | Depende de que el reloj del dispositivo sea confiable (NTP en firmware real; reloj del contenedor en los simuladores) |

**Qué pasa según qué componente falla (ver Variable 4):**

- **Se cae EMQX:** el evento de movimiento no llega al broker durante la caída. Si el cliente lo encola localmente y lo reenvía al reconectar, llega tarde — pero ahora, con `ts` en el payload, se registra en InfluxDB con la hora real de detección, no con la hora de reconexión. Si el cliente no encola nada mientras está desconectado, el evento se pierde directamente (esto no cambia con `ts`).
- **Se cae InfluxDB:** el mensaje MQTT se procesa con normalidad — EMQX no depende de Influx para recibir el mensaje ni para evaluar la regla. Lo que falla es la escritura HTTP del punto resultante. Mientras dure la caída (más allá de la ventana de buffer/reintento por defecto del conector), esos eventos de movimiento no quedan registrados en la serie histórica, aunque llegaron al broker a tiempo.
- **Red lenta sin caídas:** con `ts` en el payload, el punto en InfluxDB queda ubicado en la hora real de detección sin importar cuánto tardó en llegar — el desfase de red deja de trasladarse al dato. Esto es justo lo que cambia frente al estado anterior a esta decisión.
- **Retain=true + timestamp:** con `retain=true`, la pregunta "¿cuál fue el último movimiento y a qué hora?" se podría responder por MQTT sin pasar por Influx. Con `retain=false` ese camino no existe y depende de InfluxDB.

---

#### Status (LWT)

El canal `status` ya usa `retain=true` por construcción (ver sección 5) — es el único de los cuatro donde el propio mecanismo de LWT no tiene sentido sin retain. El análisis acá es distinto al resto porque quien publica el mensaje de caída no es el dispositivo, sino el propio broker al detectar la desconexión.

- **Se cae EMQX:** mientras el broker está caído, nadie puede publicar ni consultar disponibilidad — el mecanismo completo de `status`/LWT vive adentro de EMQX. Si fue un reinicio, el broker vuelve con los `status` retenidos (ver Variable 3) y cada dispositivo que reconecta publica `{"online": true}`. Un dispositivo que se apagó o perdió la red mientras EMQX estaba caído no reconecta y tampoco dispara su Last Will, porque su sesión ya no existe en el broker: su retenido sigue diciendo `{"online": true}`, con el `ts` de su última conexión, hasta que vuelva a conectarse.
- **Se cae InfluxDB:** el canal MQTT de disponibilidad sigue funcionando con normalidad — retain sigue entregando el último estado conocido a cualquier suscriptor sin pasar por Influx. Lo único afectado es el registro histórico de altas/bajas en la medición `device_status`, que no se escribe mientras dure la caída.
- **Red lenta sin caídas:** a diferencia de los otros dispositivos, el `online: false` no lo publica el dispositivo (que podría demorarse en la red) sino el broker mismo, apenas detecta que la sesión se perdió (por cierre de conexión o por vencimiento del keepalive configurado). Una vez que el broker toma esa decisión, la publicación del LWT es inmediata — no se acumula demora de red adicional como en los mensajes que sí viajan desde el dispositivo.
- **Timestamp en el payload:** implementado solo para la mitad "online" de este canal — `{"online": true, "ts": ...}` lleva la hora real de conexión. La mitad "offline" (el Last Will) no puede llevar un `ts` propio y confiable, porque su payload se fija una sola vez al conectar (ver sección 5); la regla cubre ese caso con `now_timestamp('millisecond')` en vez de `payload.ts`, que es una aproximación razonable porque el broker publica el Last Will apenas detecta la caída, sin acumular demora de red adicional. Con esto, el MCP ya podría responder algo como "no está disponible desde hace 4 horas" con una hora concreta en vez de inferirla indirectamente — complementario al uso que ya describe la sección 5.

---

### Resumen de decisiones por dispositivo

| Dispositivo | Retain | Justificación |
|:---|:---:|:---|
| **`dht`** | ✅ Sí | Último valor disponible para un nuevo suscriptor, con su hora real |
| **`pir`** | ❌ No | Eventos esporádicos; las tools los consultan en InfluxDB, no en el tópico, guardar el ultimo valor de un sensor de movimiento que al detectar movimiento solo pone el GPIO en true durante 3 segundos, no tiene sentido ya que casi siempre que se consulte se lo va a encontrar en false. El ultimo movimiento debe ir a buscarse por tanto siempre a la base, y no al topico |
| **`switch/telemetry`** | ✅ Sí | Necesario para conocer el estado actual del actuador sin esperar un nuevo evento |
| **`status` (LWT)** | ✅ Sí | Por definición: el LWT necesita retain para que cualquier cliente conozca la disponibilidad actual |

**Decisión sobre el timestamp:** se agregó un campo `ts` (epoch en milisegundos) a todos los payloads generados en vivo por los dispositivos — telemetría de `dht`/`pir`/`switch`, comandos de `switch/command`, y el `{"online": true}` de `status`. La única excepción es el Last Will (`{"online": false}`), que no puede llevar un `ts` propio y confiable porque su contenido se fija una sola vez al conectar (ver sección 5). Las cuatro reglas de EMQX extraen `coalesce(payload.ts, now_timestamp('millisecond'))` y lo usan como timestamp explícito del Line Protocol, con `precision=ms` en la URL de escritura — ver detalle en la Variable 1. Los simuladores generan `ts` con el reloj del propio contenedor; el firmware del ESP32 lo genera con su reloj sincronizado por SNTP, y lo omite mientras no haya sincronizado (ver Variable 1).

---