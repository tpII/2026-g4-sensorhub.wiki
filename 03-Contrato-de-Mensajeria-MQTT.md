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
- **`<device_id>`:** Identificador físico unívoco del microcontrolador. Derivado de la **dirección MAC Wi-Fi de fábrica** del chip en minúsculas sin separadores (ejemplo: `983dae529858`).
- **`<canal>`:**
  - `telemetry`: Datos de sensado, eventos de detección o acuses de estado emitidos por el nodo.
  - `command`: Órdenes remotas recibidas por actuadores.
  - `status`: Presencia y ciclo de vida (LWT) con retención.

---

## 2. Reglas Globales para Payloads

1. **JSON Estricto:** Todos los cuerpos de mensaje deben ser objetos JSON válidos.
2. **Minúsculas Obligatorias:** Todas las claves y valores textuales se definen exclusivamente en minúsculas (`"state"`, `"on"`, `"off"`, `"online"`, etc.).
3. **Cero Redundancia:** Los campos `device_id` y `device_type` residen en el tópico y **no se incluyen en el payload**.
---

## 3. Catálogo por Dispositivo

| Dispositivo (`device_type`) | Canal | Dirección | QoS | Retain | Acción / Disparo | Payload |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **`dht`** | `telemetry` | ESP ➔ Broker | 1 | ❌ | Lectura periódica | `{"temperature": 22.0, "humidity": 45.0}` |
| **`pir`** | `telemetry` | ESP ➔ Broker | 1 | ❌ | Movimiento detectado | `{"motion": true}` |
| | `telemetry` | ESP ➔ Broker | 1 | ❌ | Zona despejada / Reposo | `{"motion": false}` |
| **`switch`** | `command` | MCP ➔ ESP | 1 | ❌ | Orden: Encender | `{"state": "on"}` |
| | `command` | MCP ➔ ESP | 1 | ❌ | Orden: Apagar | `{"state": "off"}` |
| | `telemetry` | ESP ➔ Broker | 1 | ✅ | Confirmación física de estado | `{"state": "on"}` o `{"state": "off"}` |
| **`*` (todos)** | `status` | ESP/EMQX ➔ Red | 1 | ✅ | Presencia online / caída (LWT) | `{"online": true}` o `{"online": false}` |

> **Nota sobre Retain en PIR:** El tópico `pir/telemetry` usa `retain=false` de forma deliberada. Al ser eventos esporádicos y time-sensitive, activar retain provocaría que tras un reinicio de EMQX el Rule Engine reciba y re-procese el último evento con el timestamp de ingesta actual, generando un falso positivo en InfluxDB. Ver análisis completo en el punto 6.

---

## 4. Parser de Comandos del Actuador (`switch`)

Para garantizar la seguridad del hardware, el controlador en C debera implementar un contrato estricto:

- **Clave admitida:** Únicamente `"state"`. Nombres alternativos (`"command"`, `"action"`, `"status"`) son rechazados para mantener un estandar de comunicacion y que no haya ambiguedades.
- **Valores admitidos:** Exclusivamente `"on"` o `"off"` en minúsculas.
- **Respuesta ante payloads inválidos:** Si llega un JSON mal formado o con valores no reconocidos (ej. `{"state": "ON"}` o `{"state": "1"}`):
  - El microcontrolador **no conmuta el pin GPIO**.
  - **No emite falso feedback** en el canal de telemetría.
  - Emite un mensaje de advertencia en el log serial (`ESP_LOGW`).

Estas reglas podrian extenderse a futuros actuadores de otros tipos, lo importante es mantener un mismo estandar a lo largo de todo el proyecto.

---

## 5. Canal de Disponibilidad (`status` / LWT)

- **Tópico:** `sensorhub/<device_type>/<device_id>/status`
- **QoS:** 1, **Retain:** `true`.
- **Al conectar el ESP32:** Publica `{"online": true}`.
- **Al desconectarse abruptamente:** El broker EMQX publica el Last Will registrado: `{"online": false}`.
- **Utilidad para el MCP:** Permite al servidor MCP conocer la disponibilidad de todos los dispositivos mediante la suscripción a `sensorhub/+/+/status` sin esperar a que un comando falle por timeout. Esto podria servir por ejemplo para un escenario donde se dice "Que temperatura hizo en casa en la ultima hora" y el MCP no envie el comando si por ejemplo ya sabe que el dispositivo no esta online, y podria responder "La temperatura de casa no esta disponible desde hace 4 horas, se pudo cortar la conexion o el suminitro electrico".

---

## 6. Duplicados, Timestamps y Retain: Análisis por Dispositivo

QoS 1 garantiza entrega *al menos una vez*, lo que implica que pueden llegar mensajes duplicados. El impacto real de esos duplicados depende de tres variables interrelacionadas: **quién asigna el timestamp**, **cuánto tiempo puede tardar el duplicado en llegar**, y **si el tópico tiene Retain activo**.

---

### Variable 1: ¿Dónde se asigna el timestamp?

Hay tres lugares posibles donde puede originarse el timestamp de un punto en InfluxDB:

| Origen | Precisión temporal | Comportamiento con duplicados QoS 1 |
|:---|:---|:---|
| **ESP32** (incluye timestamp en el payload) | Alta — hora real de medición | Dos duplicados tienen el mismo timestamp → InfluxDB **sobreescribe** → 1 punto |
| **EMQX** (`now_timestamp()` en la regla SQL) | Alta — hora de llegada al broker | Timestamps distintos → **2 puntos separados** |
| **InfluxDB** (sin timestamp en el Line Protocol) ← *este pipeline* | Menor — hora de ingesta | Timestamps distintos → **2 puntos separados** |

La mejor opcion seria la primera pero requeriria que los dispositivos ESP definan la hora con un servidor NTP.
La opcion 3 es la que no requeriria hacer nada, y en condiciones ideales funcionaria tan bien como la primera, pero en caso de errores de red o servicios caidos la cosa peude cambiar completamente.

---

### Variable 2: ¿Cuánto puede tardar un duplicado?

Un duplicado de QoS 1 no siempre llega en milisegundos. Puede demorarse mucho más si:

- El ESP32 no recibió el `PUBACK` y reintenta tras un intervalo de backoff.
- EMQX se reinicia y al volver a conectarse el ESP32 reenvía mensajes encolados localmente.
- **El caso más crítico con Retain:** EMQX reinicia → el Rule Engine re-suscribe al tópico → el broker le entrega el **último mensaje retenido** → ese mensaje se escribe en InfluxDB **con timestamp de ahora**, aunque el evento ocurrió hace horas.

>Este ultimo caso por ejemplo seria inaceptable para un dispositivo PIR.

---

### Variable 3: Retain activo en el tópico

El flag `retain=true` hace que EMQX almacene el último mensaje del tópico y lo entregue a cualquier nuevo suscriptor (incluyendo el Rule Engine al reconectarse). Esto tiene implicancias muy distintas según el dispositivo:

---

### Variable 4: Qué componente falla — EMQX, InfluxDB o la red

El análisis de arriba asume mensajes que, tarde o temprano, recorren todo el pipeline. Pero el punto exacto donde algo falla también cambia el resultado — caerse el broker no es lo mismo que caerse la base de datos, y una red simplemente lenta (sin que nada se caiga) genera su propio tipo de desfase.

- **Se cae EMQX (el broker):** el publish del dispositivo no llega a destino mientras dura la caída. Qué pasa con ese mensaje depende de si el cliente MQTT del dispositivo guarda en una cola local los mensajes QoS 1 no confirmados mientras está desconectado (comportamiento que varía según la librería/firmware, y está acotado por un límite de tamaño de cola). Si se guarda y se reenvía al reconectar, ese reenvío llega más tarde — y sin timestamp propio en el payload, se registra con la hora de reconexión, no con la hora real del evento. Si el cliente no guarda nada mientras está desconectado, el mensaje se pierde directamente.
- **Se cae InfluxDB:** a diferencia del caso anterior, EMQX sigue recibiendo y procesando el mensaje MQTT con total normalidad — la caída de Influx no afecta en nada la recepción ni la evaluación de la regla SQL. El fallo ocurre un paso después, en la acción HTTP de escritura. El conector configurado en `broker/templates/emqx.conf.template` no define `resource_opts` explícitos para esa acción, por lo que corre con el comportamiento por defecto de EMQX para un bridge HTTP: buffer y reintento automático, pero acotados en tiempo y memoria (no indefinidos). Si la caída de Influx dura más que esa ventana, ese punto se pierde silenciosamente — el mensaje MQTT se procesó bien, pero su escritura final nunca se concreta.
- **No se cae nada, pero la red está lenta:** no hay pérdida ni reintento — el mensaje simplemente demora en llegar. Sin timestamp en el payload, el punto en InfluxDB queda con la hora de llegada, no con la hora real del evento, y el desfase es exactamente igual a la demora de red. No hay ningún techo garantizado por el protocolo para esa demora: QoS 1 asegura entrega *eventual*, no entrega *rápida*.
- **Retain=true + timestamp en el payload, combinados:** un nuevo suscriptor (o un cliente que lea directo del tópico MQTT en vez de consultar InfluxDB) obtendría el último mensaje conocido junto con el momento real en que se generó — en lugar de un dato sin forma de saber qué tan viejo es. Esto es relevante puntualmente durante una caída de InfluxDB, ya que ofrece una vía de consulta alternativa que no depende de la base de datos. Además, cambia lo descrito en la Variable 2 sobre el reinicio de EMQX: si el mensaje retenido lleva su propio timestamp, el reproceso de ese mensaje al reconectar el Rule Engine reescribe el **mismo punto histórico** en InfluxDB (mismas tags, mismo timestamp — se sobreescribe sin generar un dato nuevo), en vez de registrar un evento con la hora de "ahora" como ocurre hoy sin timestamp.

---

### Análisis por dispositivo

#### Switch (actuador)

Los comandos al switch son **idempotentes por naturaleza**: ejecutar `{"state": "off"}` N veces seguidas produce el mismo estado que ejecutarlo una sola vez. El firmware simplemente escribe el mismo nivel lógico en el pin GPIO.

El switch debe tener **Retain en su canal de telemetría** (`switch/telemetry`): el último estado confirmado por hardware queda disponible para cualquier cliente que se suscriba, lo cual es deseable para que el servidor MCP pueda conocer el estado actual sin esperar una nueva emisión.

| Escenario | Resultado |
|:---|:--- |
| Duplicado QoS 1 llega tarde | Pin ya estaba en ese estado → sin efecto. Feedback duplicado en InfluxDB (punto extra en mismo estado, redundante pero no afecta la serie temporal) |
| Rule Engine re-suscribe → recibe retain | Último estado de switch escrito en InfluxDB con timestamp actual → desfase temporal, pero el valor sigue siendo el estado real del pin |

**Qué pasa según qué componente falla (ver Variable 4):**

- **Se cae EMQX:** el comando (`switch/command`) no llega al dispositivo mientras dura la caída — el MCP queda esperando la confirmación síncrona en `telemetry` (Escenario B de [[01-Vision-y-Arquitectura]]) y no la recibe, lo que dispararía un timeout del lado del MCP. Al volver el broker, el switch no re-ejecuta nada solo, porque nunca recibió el comando — haría falta reenviarlo explícitamente.
- **Se cae InfluxDB:** el camino de comando funciona igual, porque no depende de Influx — el switch conmuta, publica el acuse en `telemetry`, y el MCP recibe la confirmación con normalidad. Lo único afectado es el registro histórico: ese cambio de estado no queda escrito en la medición `switch_telemetry` mientras dure la caída (más allá de la ventana de buffer/reintento del conector).
- **Red lenta sin caídas:** el Escenario B espera de forma síncrona la confirmación en `telemetry` antes de responderle al LLM. Si la red está lenta, esa espera se alarga — pudiendo superar el timeout que tenga configurado el MCP, aunque el switch sí haya conmutado correctamente. La confirmación llegaría "tarde" desde la perspectiva del MCP, aunque sea válida.
- **Retain=true + timestamp, combinados (hipotético):** permitiría a cualquier cliente nuevo (no solo al que mandó el último comando) conocer el último estado confirmado junto con el momento real en que se confirmó — útil en particular si Influx estuviera caído en ese momento y alguien quisiera preguntar "¿en qué estado quedó la luz?" sin depender de la base de datos.

---

#### DHT (sensor de temperatura/humedad)

Publica periódicamente cada N segundos. Los duplicados son menos problemáticos porque la serie es densa.

| Opción | Pros | Contras |
|:---|:---|:---|
| **Retain=true** | Nuevo suscriptor obtiene último valor inmediatamente | EMQX restart → retransmisión de lectura vieja con timestamp actual → punto temporalmente incorrecto en la serie. En una serie densa, el impacto es mínimo |
| **Retain=false** ← recomendado | Sin puntos temporalmente incorrectos por retransmisión | Nuevo suscriptor debe esperar el próximo ciclo de emisión (hasta 10s), aceptable para sensor periodico |
| **Timestamp en payload** (mejor opcion) | Duplicados QoS 1 se sobreescriben en InfluxDB | Requiere NTP en el ESP32, agrega complejidad al firmware |

**Conclusión:** a diferencia de switch y status, el "pro" de `Retain=true` ("nuevo suscriptor obtiene el último valor inmediatamente") nunca llega a usarse en este stack: el camino de lectura implementado para DHT no se suscribe al tópico MQTT, consulta InfluxDB directamente ([[05. Servidor MCP y LLM|05-Servidor-MCP-y-LLM]], `get_current_temperature`), que ya guarda su propio timestamp confiable por cada medición. Y si en el futuro algo *sí* leyera por suscripción MQTT directa en lugar de InfluxDB, hacerlo contra el tópico retenido sería riesgoso: el payload no lleva timestamp, así que una lectura de hace 10 horas (dispositivo caído) se entregaría como si fuera el valor actual, sin ninguna señal de que está vieja. Es decir: `Retain=true` en DHT no tiene ningún beneficio real hoy, y sí mantiene el riesgo (aunque menor, por ser serie densa) de escribir un punto con timestamp incorrecto si EMQX se reinicia. Por eso DHT pasa a `Retain=false`, igual que PIR.

**Qué pasa según qué componente falla (ver Variable 4):**

- **Se cae EMQX:** la lectura periódica que correspondía a esa ventana se pierde o se retrasa según si el cliente encola mensajes mientras está desconectado. Al tratarse de una serie densa (nueva lectura cada pocos segundos), perder o desplazar una lectura puntual tiene un impacto bajo frente a PIR o switch.
- **Se cae InfluxDB:** el ESP32 sigue publicando con normalidad y EMQX sigue procesando cada mensaje — lo único que se pierde son las escrituras a Influx durante la ventana de caída, generando un hueco en la serie histórica sin afectar al dispositivo ni al broker.
- **Red lenta sin caídas:** cada lectura individual podría llegar con cierto desfase respecto al momento real de la medición, pero al repetirse cada pocos segundos, el impacto de un desfase puntual queda diluido en la densidad de la serie — a diferencia de PIR, donde cada mensaje es el único registro de ese evento.
- **Retain=true + timestamp, combinados (hipotético):** un cliente que leyera directo del tópico (en vez de consultar Influx) obtendría la última lectura junto con el momento real en que se tomó — relevante puntualmente durante una caída de Influx. Para DHT este beneficio es menor que para switch o PIR, porque el próximo ciclo de publicación (a los pocos segundos) ya resuelve el hueco por sí solo.

---

#### PIR (sensor de movimiento)

Es el caso **más crítico**: emite solo cuando hay un evento (movimiento detectado / zona despejada). Los mensajes son esporádicos y altamente significativos en términos temporales.

**Con Retain=true:**

```
T+0h  → PIR detecta movimiento → publica motion=true (retain=true)
T+2h  → EMQX se reinicia
T+2h  → Rule Engine re-suscribe → recibe el retain → escribe en InfluxDB
         InfluxDB guarda: motion=true @ T+2h  ← DATO INCORRECTO
```

Una consulta "¿hubo movimiento en la última hora?" devolvería `true` aunque el evento ocurrió hace 2 horas. Para un sistema de detección de presencia esto es **un falso positivo**.

**Con Retain=false:**

```
T+0h  → PIR detecta movimiento → publica motion=true (retain=false)
T+2h  → EMQX se reinicia → Rule Engine re-suscribe → no recibe nada
```

Contrapartida: si el broker estaba caído exactamente cuando se detectó el evento, ese evento se pierde (limitación inherente de QoS 1 sin broker disponible).

| Opción | Pros | Contras |
|:---|:---|:---|
| **Retain=false** ← recomendado | Sin falsos positivos por retransmisión tardía | Eventos perdidos si el broker estaba offline en el momento exacto, inaceptable para sistemas criticos o de seguridad por ejemplo |
| **Retain=true** | Último estado disponible para nuevos suscriptores | Falsos positivos con timestamp incorrecto tras reinicios del broker |
| **Timestamp en payload** (opción futura) | InfluxDB sobreescribe el duplicado con el mismo timestamp original | Requiere NTP; el LLM/MCP podría necesitar interpretar el timestamp del payload, no el de InfluxDB |

**Qué pasa según qué componente falla (ver Variable 4):**

- **Se cae EMQX:** el evento de movimiento no llega al broker durante la caída. Si el cliente lo encola localmente y lo reenvía al reconectar, llega tarde y, sin timestamp propio, se registraría con la hora de reconexión — un evento mal ubicado temporalmente, no uno perdido. Si el cliente no encola nada mientras está desconectado, el evento se pierde directamente.
- **Se cae InfluxDB:** el mensaje MQTT se procesa con normalidad — EMQX no depende de Influx para recibir el mensaje ni para evaluar la regla. Lo que falla es la escritura HTTP del punto resultante. Mientras dure la caída (más allá de la ventana de buffer/reintento por defecto del conector), esos eventos de movimiento no quedan registrados en la serie histórica, aunque llegaron al broker a tiempo.
- **Red lenta sin caídas:** el desfase entre la detección real y el registro final es exactamente la demora de red. Sin timestamp propio no hay forma de distinguir "llegó tarde por la red" de "ocurrió tarde", y no existe una cota superior garantizada para esa demora — a diferencia de DHT, acá cada mensaje es el único registro de ese evento puntual, no hay una próxima lectura que lo compense.
- **Retain=true + timestamp, combinados (hipotético):** resolvería dos cosas a la vez. Primero, daría acceso directo (sin pasar por Influx) a "cuál fue el último movimiento registrado y a qué hora", útil específicamente durante una caída de Influx. Segundo, cambiaría el comportamiento descrito más arriba sobre el reinicio de EMQX: como el reproceso del mensaje retenido llevaría su propio timestamp original, la reescritura en Influx caería sobre el mismo punto histórico (se sobreescribe sin generar un dato nuevo) en lugar de registrar un evento con la hora de "ahora" — el escenario de "DATO INCORRECTO" descripto arriba dejaría de producirse bajo esa configuración.

---

#### Status (LWT)

El canal `status` ya usa `retain=true` por construcción (ver sección 5) — es el único de los cuatro donde el propio mecanismo de LWT no tiene sentido sin retain. El análisis acá es distinto al resto porque quien publica el mensaje de caída no es el dispositivo, sino el propio broker al detectar la desconexión.

- **Se cae EMQX:** mientras el broker está caído, nadie puede publicar ni consultar disponibilidad — el mecanismo completo de `status`/LWT vive adentro de EMQX. Al volver a levantarse, cada dispositivo que logre reconectar publica `{"online": true}` de nuevo; los que sigan sin poder conectar quedan, para cualquier nuevo suscriptor, en el último estado que haya quedado retenido antes de la caída (que podría ser `true`, si el dispositivo nunca llegó a desconectarse "visiblemente" para el broker antes de que este cayera).
- **Se cae InfluxDB:** el canal MQTT de disponibilidad sigue funcionando con normalidad — retain sigue entregando el último estado conocido a cualquier suscriptor sin pasar por Influx. Lo único afectado es el registro histórico de altas/bajas en la medición `device_status`, que no se escribe mientras dure la caída.
- **Red lenta sin caídas:** a diferencia de los otros dispositivos, el `online: false` no lo publica el dispositivo (que podría demorarse en la red) sino el broker mismo, apenas detecta que la sesión se perdió (por cierre de conexión o por vencimiento del keepalive configurado). Una vez que el broker toma esa decisión, la publicación del LWT es inmediata — no se acumula demora de red adicional como en los mensajes que sí viajan desde el dispositivo.
- **Timestamp en el payload (hipotético):** permitiría saber no solo si un dispositivo está online u offline, sino desde qué momento exacto — complementario al uso que ya describe la sección 5 para que el MCP pueda responder algo como "no está disponible desde hace 4 horas" con una hora concreta, en vez de inferirla indirectamente.

---

### Resumen de decisiones por dispositivo

| Dispositivo | Retain recomendado | Justificación |
|:---|:---:|:---|
| **`dht`** | ❌ No | El camino de lectura implementado consulta InfluxDB (con su propio timestamp), no el tópico MQTT — el beneficio de retain ("último valor para un nuevo suscriptor") nunca se usa. Mantenerlo solo deja el riesgo de un punto con timestamp incorrecto si EMQX reinicia, sin ninguna contrapartida real |
| **`pir`** | ❌ No | Eventos esporádicos y time-sensitive — un falso positivo desfasado es un error real para el sistema de presencia |
| **`switch/telemetry`** | ✅ Sí | Necesario para conocer el estado actual del actuador sin esperar un nuevo evento |
| **`status` (LWT)** | ✅ Sí | Por definición: el LWT necesita retain para que cualquier cliente conozca la disponibilidad actual |

Conclusion: Si no se agrega timestamp en el payload en un principio, el tiempo sera el de ingesta de influx, en consiciones normales y entorno de prueba local, funcionara todo con precision acorde. En un entorno real no siempre es fiable. Por lo que agregar una conexion a servidor NTP en el firmware y enviar timestamp en el payload seria una implementacion altamente recomendable a aplicar en el firmware de los dispositivos.

---