# 06. Diseño de Tools MCP por Dispositivo

> **Estado:** esta página nació como propuesta de diseño para orientar el desarrollo del servidor MCP. Hoy están implementadas `resolve_device_id` (sección 2), las tres tools de DHT (sección 3.1) y el Resource de tipos de dispositivo (sección 2.2); el resto del catálogo sigue siendo una propuesta. Cómo se implementan con los mecanismos del estándar MCP (esquemas, anotaciones, `isError`, elicitation) está en [[05. Servidor MCP y LLM|05-Servidor-MCP-y-LLM]], sección 3.

Antes de listar tools concretas, conviene fijar dos criterios de diseño que van a repetirse en todo el catálogo: cuándo conviene una tool específica por dispositivo en vez de una genérica, y cuándo conviene separar tools por la forma de la respuesta en vez de por el tipo de dato.

---

## 1. Cómo encarar el diseño de las tools

### 1.1. Tools específicas por dispositivo, no genéricas por tipo de dato

Una tool genérica del estilo `get_sensor_data(device_type, device_id, field)` obliga al LLM a adivinar detalles internos del Stack que no le pertenecen: el nombre exacto del measurement en InfluxDB (`dht_telemetry`, `pir_telemetry`...), el nombre del field (`temperature`, `motion`...), y qué combinaciones de esos dos parámetros son válidas. Esto es justamente el tipo de detalle de implementación que una tool bien diseñada tiene que esconder — el **docstring** de cada tool es lo único que el LLM lee para decidir cuándo y cómo invocarla (ver [[05. Servidor MCP y LLM|05-Servidor-MCP-y-LLM]], sección 3.2), y un docstring que tiene que cubrir combinaciones condicionales de parámetros es un docstring más fácil de interpretar mal.

Hay además una razón específica de este proyecto: como se documentó en la sección 4 de esa misma página, cada tipo de dispositivo tiene una estrategia de lectura distinta según su `retain`/`ts` (DHT y switch pueden leer primero por MQTT y comparar `ts`; PIR no, porque mantiene `retain=false` — ver [[03. Contrato de Mensajería MQTT|03-Contrato-de-Mensajeria-MQTT]], sección 6). Una tool genérica necesitaría ese branching interno por tipo de dispositivo de todas formas — no se ahorra complejidad de implementación, solo se la esconde detrás de un nombre menos descriptivo para el LLM.

El costo de ir específico es que la cantidad de tools crece con la cantidad de dispositivos, y el schema de *todas* las tools se manda en cada contexto de conversación. Si eso se vuelve un problema de escala, la palanca no es volver a lo genérico, sino sacar del catálogo de Tools lo que no es realmente una acción invocable con argumentos concretos — por ejemplo, un listado de dispositivos activos es candidato natural a **Resource** en vez de Tool (ver [[05. Servidor MCP y LLM|05-Servidor-MCP-y-LLM]], sección 1), no a una tool más.

### 1.2. Una tool por forma de respuesta, no por "modo" dentro de la misma tool

Dentro de un mismo dispositivo, preguntas como "¿cuál es la temperatura ahora?", "¿qué temperatura hizo a las 15hs de ayer?" y "¿cómo varió la temperatura entre las 10 y las 18hs?" **no deberían ser una sola tool con un parámetro `mode`**, aunque las tres hablen del mismo dato. La razón es que la forma de la respuesta es distinta en cada caso:

- Las primeras dos devuelven **un valor puntual con su hora** — encajan en el patrón ya elegido para `get_current_climate`: una oración en lenguaje natural, no un JSON crudo (reduce el trabajo de interpretación que le queda al LLM).
- La tercera devuelve **una tendencia sobre un rango** — forzarla a la forma "una oración con un valor" no tiene sentido; lo que corresponde ahí es un resumen (mínimo, máximo, cuándo, cómo varió), no un intento de "dibujar un gráfico" desde el servidor MCP. Si el cliente MCP soportara contenido enriquecido, la serie cruda sería candidata a exponerse como **Resource** en vez de forzarla por el camino de Tool+texto.

Una tool con parámetros condicionales (`start`/`end` que solo aplican si `mode="range"`, un `timestamp` que solo aplica si `mode="at"`) es exactamente el tipo de schema ambiguo que hace que el LLM mande argumentos de más o de menos. La recomendación es separar por forma de respuesta y, si hay lógica de consulta Flux compartida entre tools (por ejemplo, el filtro por `device_id` y `_measurement` es igual para "último valor" y "valor en un momento"), reutilizarla en una función interna de Python — eso sí es una buena idea, pero es reutilización de código, no una fusión de la interfaz MCP expuesta.

### 1.3. ¿Y si documentamos todo con Resources y exponemos tools genéricas de acceso directo?

Una alternativa que vale la pena descartar explícitamente, no solo por omisión: si se documentara bien con **Resources** cómo se arman los tópicos, qué devuelve cada payload y cómo armar una query de Influx, ¿no alcanzaría con tres tools genéricas — `influx_query(flux)`, `publicar_topico(topic, payload)`, `suscribir_topico(topic)` — en vez de todo el catálogo de la sección 3?

La respuesta corta es que no, y la razón no es que el LLM no vaya a saber usarlas — con buenos Resources, probablemente la mayoría de las veces sí. El problema es otro: hay una diferencia entre **ayudar al LLM a interpretar el sistema** (ahí los Resources son exactamente la herramienta correcta) y **darle una capacidad de ejecución sin restricciones** (ahí buena documentación no alcanza, porque el problema no es de interpretación).

- **El daño de un error no es el mismo.** `set_switch_state(device_id, state)` solo puede prender o apagar un switch puntual — si el LLM se equivoca, el daño queda acotado a eso. Una tool genérica `publicar_topico(topic, payload)` puede publicar cualquier payload en cualquier tópico, incluyendo `sensorhub/dht/<cualquier_id>/telemetry` (inyectar una lectura falsa que la regla de EMQX va a escribir en InfluxDB como si viniera del sensor real) o `sensorhub/+/+/status` (falsificar disponibilidad). No es que el LLM "no debería" hacer eso — es que la tool genérica no tiene ninguna restricción estructural que lo impida, más allá de que el modelo se porte bien según lo que leyó. Esto importa en particular porque las tools de un servidor MCP son un blanco conocido de **prompt injection**: si el LLM procesa en algún momento texto de una fuente no confiable que contenga instrucciones escondidas, una tool genérica de publish/query ofrece una superficie de ataque mucho mayor que una tool específica. Lo mismo del lado de lectura con `influx_query(flux)`: Flux tiene funciones destructivas, y una tool que ejecuta Flux arbitrario con el token de administrador del Stack (ver la nota sobre ese token en [Stack/README.md](https://github.com/tpII/2026-g4-sensorhub/blob/main/Stack/README.md)) es un riesgo categóricamente distinto a una tool que solo puede correr un `last()` sobre un measurement fijo.
- **La validación pasa de ocurrir una vez en código a tener que repetirse en cada inferencia.** Con `state: Literal["on", "off"]`, el SDK de MCP rechaza un argumento inválido antes de que nada llegue al broker — es una validación determinística. Con una tool genérica, esa misma validación depende de que el LLM recuerde y aplique correctamente, en cada llamada, lo que leyó en el Resource — es la misma clase de tarea probabilística que cualquier otra generación de texto del modelo, con la misma tasa de error de fondo. Buenos Resources bajan la frecuencia de errores, pero no cambian la naturaleza del problema.
- **"Suscribir tópico" ni siquiera encaja en la forma de una Tool.** Según la tabla de la sección 1 de [[05. Servidor MCP y LLM|05-Servidor-MCP-y-LLM]], una tool es una llamada síncrona de *request/response* — el LLM llama, espera, recibe una respuesta, termina. Suscribirse a un tópico MQTT es asíncrono y de duración indefinida: no hay un único valor de retorno que darle al LLM después de "suscribirme". No es un problema de diseño de esa tool puntual, es un desencaje con la primitiva misma. Lo que sí tiene sentido es que el *servidor* MCP mantenga una suscripción persistente internamente (cachear el último valor de cada tópico en memoria) y que sean las tools de lectura las que usen ese caché — que es, en esencia, el patrón "MQTT primero" ya descripto en la sección 4 de 05. "Publicar" sí se mapea razonablemente a una tool (es petición→confirmación); "suscribir" no. En la implementación actual se optó por una variante más simple que el caché: `fetch_mqtt_retained` (en `mqtt_client.py`) se suscribe en cada llamada y recibe el mensaje retenido de forma prácticamente inmediata, con un límite de espera de 2 s, sin mantener estado entre llamadas (ver 05, sección 4).

**Dónde sí tiene sentido una tool más flexible:** como complemento del catálogo específico, no como reemplazo — una tool de **solo lectura**, acotada (idealmente con un token de permisos de solo lectura, o restringida a un subconjunto seguro de Flux sin funciones destructivas), para preguntas analíticas que el catálogo de la sección 3 no anticipó (por ejemplo, *"¿cuál fue la temperatura promedio los martes del mes pasado?"*). Ningún catálogo finito de tools específicas puede anticipar todas las preguntas posibles, y ahí una vía de escape más genérica, documentada con Resources, es razonable. El lado de comandos (cualquier tool que pueda escribir hacia un dispositivo real) debería quedar siempre en tools específicas y tipadas — ahí el costo de un error no es "una respuesta rara", es una acción física no deseada.

---

## 2. De la pregunta del usuario al `device_id`: tipos de dispositivo y nombres amigables

Todo el catálogo de la sección 3 da por sentado que la tool recibe un `device_id` ya resuelto. En la práctica, nadie le va a preguntar al LLM *"¿qué temperatura mide el sensor `dht_simulado`?"* — va a preguntar *"¿qué temperatura hay en el living?"*. Falta una pieza entre la pregunta del usuario y el `device_id` que espera cada tool, y esa pieza tiene dos partes con tratamiento distinto.

### 2.1. El problema

No tendría sentido pedirle al usuario que indique el `device_id` exacto (es un identificador interno, pensado para el Stack, no para una persona). Tampoco sería razonable pedirle que indique el `device_type` exacto (que el usuario tenga que saber que decir "dht" en vez de "sensor de temperatura" es, otra vez, exponerle un detalle de implementación que no le pertenece — el mismo argumento de la sección 1.1, aplicado ahora a la entrada en vez de a la tool en sí). El usuario debería poder referirse a un dispositivo por lo que es o por dónde está ("el sensor de la cocina", "la luz de la oficina"), y que el sistema se encargue de traducir eso a lo que las tools necesitan.

### 2.2. Catálogo de tipos de dispositivo: Resource, no Tool

Los tipos de dispositivo (`dht`, `pir`, `switch`, y `status` como canal transversal) son un catálogo chico, fijo y que cambia con poca frecuencia — agregar un tipo de dispositivo nuevo es un evento raro, no algo que pase todos los días. Es exactamente el perfil de dato que ya se identificó como candidato a **Resource** en la sección 1.1: documentar, para cada `device_type`, qué mide o qué hace y con qué nombre se lo identifica internamente (`dht` → sensor de temperatura/humedad ambiente; `pir` → sensor de movimiento/presencia; `switch` → actuador de relé/iluminación). Con ese Resource en contexto, el LLM puede mapear *"¿hay alguien en la cocina?"* al concepto de `pir` sin que el usuario haya dicho esa palabra en ningún momento, y sin que el usuario necesite saberlo tampoco. **Implementado** como el Resource `sensorhub://device-types` (`resources.py`). Como no todos los clientes adjuntan Resources al contexto, los tipos también figuran como `enum` (con su descripción) en el parámetro `device_type` de `resolve_device_id`.

### 2.3. Nombres amigables de `device_id`: un registro del lado del servidor, no un Resource

El `device_id` es un caso distinto al de los tipos de dispositivo, y por eso no debería resolverse de la misma manera. A diferencia de los cuatro `device_type` fijos, la cantidad de `device_id` crece con cada dispositivo físico que se agregue — es exactamente el tipo de dato que, como ya se señaló en 1.1, **no conviene** volcar entero en el contexto del LLM (puede llegar a ser grande, y es información interna que no aporta nada a la conversación salvo en el momento puntual de resolver una referencia).

La propuesta es un registro simple que asocia un nombre amigable (`"living"`, `"cocina"`) con el `device_id` real. Quedó implementado como el archivo `MCP/devices.csv`, con tres columnas: `device_type`, `device_id` y `friendly_name`; el tipo permite filtrar el registro cuando el LLM informa `device_type`. Por ahora, ese archivo se completa a mano cuando se agrega un dispositivo nuevo; a futuro, podría poblarse automáticamente como parte de un flujo de aprovisionamiento al registrar el dispositivo — pero eso queda fuera de alcance por ahora (ver sección 4).

Ese registro **no se le pasa al LLM** — vive del lado del servidor MCP, que es quien tiene acceso directo al archivo. Lo que se expone es una tool dedicada a la resolución, por ejemplo `resolve_device_id(description: str, device_type: str | None = None) -> str`:

- Recibe una descripción en lenguaje libre (lo que el usuario dijo, tal como el LLM lo extrajo — "cocina", "el de la oficina", lo que sea) y, opcionalmente, un `device_type` — que el LLM puede completar apoyándose en el Resource de 2.2, sin que el usuario lo haya dicho explícitamente. Ese hint sirve para desambiguar si el mismo nombre amigable existe para más de un tipo de dispositivo (por ejemplo, una "cocina" con DHT y otra con PIR).
- Hace la búsqueda de similitud contra el registro **del lado del servidor**, no pidiéndole al LLM que elija entre una lista — alcanza con una técnica liviana y determinística (por ejemplo `difflib.get_close_matches` de la librería estándar de Python, o una distancia de edición), no hace falta otra llamada a un LLM para esto. Lo implementado se detalla en la sección 2.4.
- Si hay una coincidencia suficientemente buena, devuelve el `device_id` correspondiente.
- Si no hay ninguna coincidencia razonable, **no debería devolver la mejor opción disponible aunque sea mala** — debería devolver una señal explícita de "no identifico a qué dispositivo te referís" para que el LLM se lo pregunte de nuevo al usuario. En la implementación, esa señal es un resultado con `isError: true` (no un texto que el modelo pueda confundir con un `device_id`) y, si el cliente soporta **elicitation**, el propio servidor le pide al usuario que elija entre los dispositivos registrados antes de responder (ver 05, sección 3.6). Esto es el mismo principio que ya apareció con la disponibilidad de dispositivos (sección 3.4): preferir una falta de respuesta explícita a una respuesta confiada pero equivocada — devolver silenciosamente el dispositivo equivocado es peor que decir que no se encontró ninguno, porque el usuario no tendría ninguna señal de que la respuesta final es sobre el dispositivo que no quería.

La forma de uso recomendada es que el LLM encadene dos llamadas — primero `resolve_device_id` para obtener el `device_id`, después la tool de datos correspondiente con ese `device_id` — en vez de que cada tool del catálogo de la sección 3 reciba una descripción libre y haga la resolución por su cuenta. Así la lógica de resolución queda en un solo lugar, reutilizable para los cuatro tipos de dispositivo (y también para el lado de comandos del switch), y cada tool de datos conserva el contrato simple de "recibe un `device_id` válido" que ya se estableció en la sección 1.2 — la ambigüedad de "no sé a qué dispositivo te referís" es un tipo de falla distinto al de "no hay datos para este dispositivo", y conviene que se resuelva en un paso separado en vez de mezclarse dentro de cada tool de lectura.

### 2.4. Normalización de la descripción y umbral de similitud

La resolución reparte el trabajo en dos partes. El LLM hace la parte **semántica**: lee el mensaje completo del usuario y extrae, como argumento `description`, cómo se refirió al dispositivo ("cocina", "el de la oficina"). El servidor nunca ve el mensaje original, solo ese argumento. El servidor hace la parte **mecánica**, de forma determinística, antes de comparar contra el registro (`devices.py`):

1. `normalize_device_description` pasa la descripción a minúsculas y descarta artículos y preposiciones sueltos (`el`, `la`, `los`, `las`, `de`, `del`, `un`, `una`). Así, "el de la oficina" se compara como "oficina" y no pierde similitud por las palabras de relleno.
2. `match_device_id` acepta primero una coincidencia exacta con un `device_id` registrado (sin distinguir mayúsculas y aceptando una MAC escrita con separadores, ver sección 2.5) y, si no la hay, busca el nombre amigable más parecido con `difflib.get_close_matches` y un umbral de **0,9**. Si ninguno lo alcanza, devuelve vacío y la tool responde que no identifica el dispositivo (sección 2.3).

**Por qué la normalización no se delega al LLM.** Se evaluó pedirle al modelo, desde el docstring, que envíe la descripción ya en minúsculas y sin artículos, y eliminar `normalize_device_description`. Se descartó con el mismo criterio de la sección 1.3: lo que puede resolverse una vez en código no conviene que dependa de cada inferencia. El modelo puede no cumplir la instrucción, y cada cliente usa un modelo distinto (local o por API); la función se comporta igual con cualquiera, no agrega latencia ni dependencias, y evita que una descripción como "el de la Cocina" termine en un falso "no identifico el dispositivo". El docstring sí puede reforzar *qué* extraer (solo el nombre del lugar o del dispositivo), pero como complemento de la normalización, no como reemplazo.

**Cómo se calcula la similitud.** `difflib` compara caracteres, no palabras: `ratio()` vale `2·M / T`, donde M es la cantidad de caracteres coincidentes (en orden) y T la suma de los largos de ambos textos. No es la proporción simple M / largo: "cina" frente a "cocina" tiene M = 4 y T = 10, o sea 0,8 y no 4/6 ≈ 0,67. Por eso una subcadena del nombre registrado puntúa más alto de lo que sugiere la intuición.

**Por qué 0,9 y no el valor por defecto de `difflib` (0,6).** Completar cuando tengamos una muestra mas grande y hagamos mas pruebas

**Limitación conocida.** Si el modelo enviara la frase completa del usuario ("qué temperatura hace en la cocina") en lugar del nombre, la similitud quedaría por debajo del umbral y la tool respondería que no identifica el dispositivo: falla de forma segura, pero falla. Una mejora posible es comparar también cada palabra de la descripción contra los nombres registrados. La evaluación de la tasa de acierto (selección de tools y argumentos) debería medir este caso.

### 2.5. Cuando el usuario da el `device_id` directamente

El usuario también puede nombrar un dispositivo por su `device_id` ("¿qué temperatura marca el 983dae529858?"). En ese caso no hace falta pasar por `resolve_device_id`: el modelo puede reconocer el id por su formato y llamar directamente a la tool de datos, ahorrando una llamada. Para que eso sea posible y seguro se tomaron tres decisiones:

1. **El formato se describe en los docstrings.** Las tools de datos y `resolve_device_id` indican que el `device_id` es la dirección MAC del dispositivo (12 caracteres hexadecimales, con o sin `:`), y que si el usuario nombró el dispositivo por un lugar o un apodo hay que resolverlo primero. Si el modelo igual llama a `resolve_device_id` con un id, la búsqueda lo reconoce como coincidencia exacta y lo devuelve tal cual.
2. **El servidor lleva el id a su forma canónica.** Los tópicos MQTT y los tags de InfluxDB distinguen mayúsculas, y el contrato fija el `device_id` en minúsculas y sin separadores ([[03. Contrato de Mensajería MQTT|03-Contrato-de-Mensajeria-MQTT]], sección 1). `canonical_device_id` convierte cualquier variante (`983DAE529858`, `98:3D:AE:52:98:58`, `98-3d-ae-52-98-58`) a `983dae529858` antes de armar tópicos o consultas. Como las MAC son únicas, no hay riesgo de que dos dispositivos distintos colisionen al ignorar mayúsculas.
3. **Las tools de datos verifican que el id esté registrado.** Saltear `resolve_device_id` no es peligroso en términos de seguridad, porque la validación de formato (`is_safe_device_id`) sigue protegiendo tópicos y consultas. El riesgo es de exactitud: que el modelo pase un nombre ("living") o el id de otro tipo de dispositivo como si fuera un `device_id` válido. Sin una verificación de existencia, la tool respondería "no se encontraron lecturas para el sensor 'living'", que el modelo podría transmitir al usuario como si el sensor existiera y no tuviera datos. Por eso cada tool verifica con `find_registered_device` que el id esté registrado con el tipo correcto y, si no lo está, responde con `isError: true` que no corresponde a ningún dispositivo de ese tipo y sugiere usar `resolve_device_id`. Así se mantiene separada la falla "no sé qué dispositivo es" de la falla "no hay datos" (sección 2.3).

La existencia se verifica contra `devices.csv` y no contra InfluxDB o el broker. El registro es lo único que define qué dispositivos están **registrados**; InfluxDB y el broker solo dicen si un dispositivo **publicó alguna vez** (un sensor recién instalado todavía no tiene datos, y el broker pierde los mensajes retenidos al reiniciarse). Leer el CSV en cada llamada cuesta microsegundos, por lo que no hace falta un caché.

---

## 3. Catálogo de preguntas y tools propuestas por dispositivo

Para cada dispositivo: qué preguntas en lenguaje natural podría hacer un usuario, qué tool respondería cada una, y de dónde vendría el dato (siguiendo las decisiones de `retain`/`ts` ya documentadas en [[03. Contrato de Mensajería MQTT|03-Contrato-de-Mensajeria-MQTT]]). Todas asumen que el `device_id` ya fue resuelto según la sección 2.

### 3.1. DHT (temperatura / humedad)

| Pregunta en lenguaje natural | Tool propuesta | Fuente / estrategia | Nota |
|:---|:---|:---|:---|
| "¿Qué temperatura hay en el living?" / "¿cuánta humedad hay?" | `get_current_climate(device_id)` | MQTT (`retain=true` + `ts`) primero, InfluxDB `last()` como respaldo — ver 05, sección 4 | Temperatura y humedad vienen en el **mismo payload** (ver 03, Catálogo), así que conviene una sola tool que devuelva ambas, no dos tools separadas que terminarían leyendo el mismo punto dos veces |
| "¿Qué temperatura hizo ayer a las 15hs?" | `get_climate_at(device_id, timestamp)` | InfluxDB, última lectura dentro de los 60 s *anteriores* al timestamp pedido (`CLIMATE_AT_WINDOW_SECONDS`); si no hay ninguna, se informa en vez de devolver un dato más viejo | Puede compartir la función interna de armado de query con la tool anterior; la diferencia es solo el ancla temporal |
| "¿Cómo varió la temperatura entre las 10 y las 18hs?" / "¿cuál fue la máxima de hoy?" | `get_climate_trend(device_id, start, end)` | InfluxDB, agregando con `max()`/`min()`/`mean()` sobre el rango — Flux ya los da sin necesitar traer la serie completa | Devuelve un resumen en lenguaje natural de la tendencia, no un intento de graficar desde el servidor MCP (ver 1.2) |
| "¿Hace cuánto no reporta el sensor del living?" | — (no es una tool de DHT) | Delega en la tool de disponibilidad de `status` (sección 3.4) | Cruce explícito: antes de responder sobre el valor, conviene chequear disponibilidad — ver también la sección 5 de 03 |
| "¿Qué sensores de temperatura hay instalados?" | — (candidato a Resource, no a Tool) | Catálogo de dispositivos | No es una acción con argumentos concretos — ver 1.1 |

### 3.2. PIR (movimiento)

| Pregunta en lenguaje natural | Tool propuesta | Fuente / estrategia | Nota |
|:---|:---|:---|:---|
| "¿Hay alguien en movimiento en la cocina ahora?" | `get_last_motion_state(device_id)` | Solo InfluxDB `last()` sobre el field `motion` | A diferencia de DHT, PIR mantiene `retain=false` (ver 03, sección 6) — la estrategia "MQTT primero" de 05 sección 4 **no aplica** acá, no hay nada retenido para leer |
| "¿Hubo movimiento en la última hora?" | `had_motion_in_range(device_id, start, end)` | InfluxDB, filtrando `_value == true` dentro del rango y verificando si hay al menos un punto | Esta pregunta no es lo mismo que "¿cuál es el último estado?" — el último valor puede ser `false` aunque haya habido un evento `true` en el medio del rango. Necesita una tool distinta, no una reutilización de `get_last_motion_state` |
| "¿Cuándo fue la última vez que hubo movimiento?" | `get_last_motion_event(device_id)` | InfluxDB, filtrando primero `motion == true` y después `last()` | Distinta de `get_last_motion_state`: esa devuelve el último punto sea `true` o `false`; esta filtra por `true` antes de tomar el último — son preguntas que suenan parecidas en lenguaje natural pero requieren queries distintas |
| "¿Cuántas veces entró alguien a la cocina hoy?" | `count_motion_events(device_id, start, end)` | InfluxDB, contando transiciones `false→true` en el rango (no solo contar puntos `true`, porque el sensor podría repetir `true` mientras hay movimiento continuo, según cómo esté implementado el firmware) | Tool de agregación distinta a todas las anteriores |

### 3.3. Switch (actuador)

| Pregunta en lenguaje natural | Tool propuesta | Fuente / estrategia | Nota |
|:---|:---|:---|:---|
| "Prendé/apagá la luz de la oficina" | `set_switch_state(device_id, state)` | Camino de Comando — publica en `command` y espera la confirmación síncrona en `telemetry` (Escenario B, ver [[01. Visión y Arquitectura\|01-Vision-y-Arquitectura]]) | No es una tool de lectura — es la única tool de este catálogo que escribe/comanda, no solo consulta |
| "¿Está prendida la luz de la oficina?" | `get_switch_state(device_id)` | MQTT (`retain=true` + `ts`) primero, InfluxDB como respaldo — switch sí puede aplicar el patrón de 05 sección 4 | Mismo patrón que DHT, a diferencia de PIR |
| "¿Cuánto tiempo estuvo encendida la luz hoy?" | `get_switch_on_duration(device_id, start, end)` | InfluxDB, recorriendo las transiciones `on`/`off` en el rango y sumando duraciones | Requiere procesar una secuencia de cambios de estado, no un único valor — más parecido en forma a la tool de tendencia de DHT que a `get_switch_state` |
| "¿Cuántas veces se prendió la luz hoy?" | `count_switch_toggles(device_id, start, end)` | InfluxDB, contando transiciones `off→on` en el rango | Mismo patrón que `count_motion_events` de PIR — ambas son "contar transiciones en un rango", podrían compartir una función interna de ayuda aunque sean tools distintas por dispositivo |

### 3.4. Status (LWT / disponibilidad)

| Pregunta en lenguaje natural | Tool propuesta | Fuente / estrategia | Nota |
|:---|:---|:---|:---|
| "¿Está disponible el sensor de la cocina?" / "¿hace cuánto no responde?" | `get_device_availability(device_type, device_id)` | MQTT (`retain=true`) primero. La mitad "online" trae `ts` real; la mitad "offline" (Last Will) no, así que para esa rama corresponde usar la hora de recepción del mensaje en el propio servidor MCP, no un campo del payload — ver 03, sección 6, subsección Status | Es la única tool de este catálogo pensada más para ser **consultada por las otras tools que por el usuario directamente** |
| (ninguna pregunta directa — es un chequeo interno) | — | `get_device_availability` llamada *dentro* de las demás tools antes de responder | Esto es lo que ya anticipaba la sección 5 de 03: que el MCP pueda responder *"la temperatura de casa no está disponible desde hace 4 horas"* en vez de devolver un dato viejo sin avisar — para que eso funcione, cada tool de lectura (DHT, PIR, switch) debería consultar disponibilidad antes de formular su respuesta final, no solo cuando el usuario pregunta por disponibilidad explícitamente |

---

## 4. Qué queda abierto

Este catálogo es un punto de partida, no una lista cerrada. Cosas a decidir antes de implementar las tools que faltan:

- Si `get_device_availability` se llama *siempre* desde las demás tools (agregando una consulta extra a cada respuesta) o solo cuando el valor encontrado parece sospechosamente viejo — es un trade-off entre certeza y latencia/cantidad de llamadas por consulta.
- Cómo se define "sospechosamente viejo" para PIR, que puede estar horas sin publicar sin que eso signifique nada raro. Para DHT ya está definido (ver abajo).
- Si las tools de conteo/duración (`count_motion_events`, `get_switch_on_duration`, `count_switch_toggles`) necesitan una función de ayuda compartida para "recorrer transiciones en un rango", dado que las tres resuelven variantes del mismo problema.
- Cómo y cuándo se migra el registro manual de nombres amigables (sección 2.3) a un flujo de aprovisionamiento que lo complete solo al registrar un dispositivo nuevo — hoy se asume carga manual.

Ya resuelto en la implementación:

- **Algoritmo y umbral de `resolve_device_id`:** normalización de la descripción en el servidor, `difflib` y umbral de 0,9 (sección 2.4).
- **Antigüedad aceptable para DHT:** `get_current_climate` advierte que el dato puede no ser actual si el `ts` del mensaje retenido supera los 30 s (`MQTT_STALE_AFTER_SECONDS`), y `get_climate_at` busca lecturas en los 60 s previos al instante pedido (`CLIMATE_AT_WINDOW_SECONDS`).
