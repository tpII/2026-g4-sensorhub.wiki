# Bitácora

Registro de avance semanal del proyecto. Las páginas 01 a 05 explican cómo funciona el sistema; acá anotamos qué fuimos haciendo, qué decidimos y con qué nos fuimos encontrando.

## Semana del 1 al 5 de septiembre

La cátedra nos asignó el tema y nos entregó el repositorio ya creado. Fue una semana de lectura, sobre todo para entender el Model Context Protocol, que ninguno conocía: qué son las tools, los resources y los prompts, y cómo hace un cliente para descubrirlos. En paralelo repasamos MQTT y el modelo de publicación y suscripción.

Decidimos arrancar por la documentación antes que por el código. La idea era dejar escritos la arquitectura y el contrato de comunicación para que después las tres partes (firmware, infraestructura y servidor MCP) pudieran avanzar en paralelo sin pisarse.

## Semana del 6 al 12 de septiembre

El 6 armamos la wiki con la navegación y las dos páginas de fundamentos, [[01. Visión y Arquitectura|01-Vision-y-Arquitectura]] y [[02. Tecnologías y Conceptos Clave|02-Tecnologias-y-Conceptos-Clave]]. Ahí quedó definida la arquitectura en cinco capas y la elección de EMQX en lugar de Mosquitto: el motor de reglas de EMQX escribe directo en InfluxDB, y eso nos evita tener que sumar un servicio intermedio al stack.

El 11 publicamos las dos páginas normativas, el [[contrato de mensajería MQTT|03-Contrato-de-Mensajeria-MQTT]] y el [[pipeline de ingesta|04-Infraestructura-y-Pipeline-EMQX-InfluxDB]]. La jerarquía de tópicos quedó como `sensorhub/<device_type>/<device_id>/<canal>`, con el `device_id` sacado de la MAC del chip, así el dispositivo se identifica solo y no hace falta repetir esos datos adentro del payload.

Escribiendo esa página apareció un problema que no habíamos visto. Con QoS 1 y retain activado, si el broker se reinicia el motor de reglas se vuelve a suscribir, recibe el último mensaje retenido y lo escribe en InfluxDB con la hora de ese momento y no la del evento original. En un sensor de movimiento eso es un falso positivo: una detección de hace dos horas queda registrada como si acabara de pasar. Por eso el PIR quedó con retain en false, aunque signifique perder un evento si justo el broker estaba caído en ese momento. La solución de fondo sería mandar el timestamp en el payload, pero eso obliga a sincronizar los ESP contra NTP, así que lo dejamos anotado como mejora para el firmware.

El 12 entregamos el Plan de Proyecto y el video.

## Semana del 13 al 19 de septiembre

El 17 subimos una primera versión del stack, trabajada en una rama aparte y mergeada a `main` con el PR #1. Es una base para ir probando, no la configuración final:

- `docker-compose` con EMQX 5.8 e InfluxDB 2.7, los dos configurándose solos al levantar.
- Un entrypoint que reemplaza las variables de entorno en las plantillas y engancha automáticamente las reglas que encuentre en `broker/templates/rules`, así agregar un dispositivo nuevo no obliga a tocar el `emqx.conf`.
- Las cuatro reglas del motor: `dht`, `pir`, `switch` y `status`.
- Cuatro simuladores en contenedores, para probar todo el camino sin tener el hardware.

Una decisión que tomamos armando las reglas es que el valor numérico lo calcula el motor y no el firmware. Los estados discretos se guardan dos veces, como texto (`state="on"`) y como entero (`value=1i`), porque InfluxDB necesita números para las funciones de agregación. En vez de pedirle al ESP que mande las dos cosas, la regla SQL deriva el entero con un `CASE WHEN` y el payload del dispositivo queda lo más chico posible.

El mismo día publicamos la página del [[servidor MCP|05-Servidor-MCP-y-LLM]]. Definimos ahí las primeras investigaciones sobre el protocolo, los casos de uso general y componentes y tecnologias a utilizar.

## Semana del 20 al 26 de septiembre

Antes de ponernos con la implementación definitiva probamos el protocolo por separado. Armamos un servidor MCP mínimo con FastMCP y datos simulados en memoria, lo verificamos con el MCP Inspector, que permite invocar las tools a mano sin que haya un modelo en el medio, y después lo conectamos a un cliente con un modelo corriendo en local para ver el ciclo entero.

De eso sacamos dos cosas. La primera es que la descripción de cada tool es lo único que ve el modelo para decidir: no lee el código, lee el docstring y el esquema de parámetros. Dos tools con descripciones parecidas lo hacen elegir mal aunque estén bien programadas. La segunda es que conviene pensar bien los errores. Si la tool devuelve un error que además aclara qué valores sí son válidos, el modelo se corrige solo en el intento siguiente en vez de trasladarle el problema al usuario.

También dejamos armado el conjunto de consultas con el que vamos a medir la tasa de acierto. Preferimos definirlo ahora y no al final, porque después íbamos a terminar eligiendo las preguntas que ya sabemos que funcionan.

## Semana del 28 de septiembre al 4 de octubre

Se corrigieron errores menores en la wiki y de documentacion.

Comenzando a trabajar sobre los componentes del MCP a implementar, surgio la necesidad de repasar las decisiones tomadas respecto al MQTT, especificamente sobre `retain` y por qué DHT, PIR, switch y status necesitaban decisiones distintas. Terminamos agregando un campo `ts` (milisegundos) a todos los payloads para tener una fuente confiable del tiempo de los mensajes MQTT. Terminamos agregando un campo `ts`, con las reglas de EMQX extrayéndolo como timestamp explícito del punto en InfluxDB (y con un respaldo a la hora del propio broker para el único caso que no puede traer `ts` propio, el Last Will). Con eso implementado, el motivo original para que DHT tuviera `retain=false` deja de aplicar, así que lo volvimos a `true`. Lo verificamos contra el stack ya levantado: el timestamp que publica el simulador y el que termina guardado en InfluxDB coinciden al milisegundo. Quedó toda esta decisión documentada en la página 03, dispositivo por dispositivo, incluyendo qué pasa en cada caso si se cae el broker, si se cae InfluxDB, o si simplemente la red está lenta.

El analisis anterior surgio por el hecho de saber si una tool tenia que preguntar al influx para tener un dato, o con simplemente suscribirse a un topico y obtener el resultado gracias al retain podia servir (solo en un caso acotado de consultas). Esa misma discusión nos llevó derecho al diseño del servidor MCP. Nos preguntamos si convenía usar tools genéricas (algo como "ejecutar query a Influx" o "publicar en un tópico") en vez de una tool específica por cada pregunta, y la conclusión fue que no: una tool genérica le da al modelo una capacidad mucho más amplia que la que necesita, es más fácil de usar mal especialmente cuando hay texto no confiable de por medio, y de todas formas termina necesitando la misma lógica particular por tipo de dispositivo que ya identificamos para `retain`/`ts`. A partir de esa conclusión armamos una propuesta inicial de catálogo de tools, una por tipo de pregunta y por dispositivo, y un esquema para que el usuario pueda nombrar un dispositivo por un nombre amigable en vez de tener que conocer su `device_id` real, con una tool de resolución que responda explícitamente que no identifica el dispositivo antes que arriesgar una respuesta sobre el equivocado. Quedó todo en una página nueva de la wiki, la 06.

El 3 de octubre mergeamos la primera implementación del servidor (PR #3): `resolve_device_id` y las tres tools del DHT (`get_current_climate`, `get_climate_at`, `get_climate_trend`), con el código separado en módulos y el MCP Inspector sumado al `docker-compose` para probar sin modelo.



## Semana del 5 al 11 de octubre

Redaccion de informe de avance y entrega.

## Semana del 12 al 18 de octubre

Con la entrega del informe de avance continuamos avanzando sobre el servidor MCP.

Revisando qué pasaría si el usuario da el `device_id` directamente y el modelo saltea `resolve_device_id`, invocamos las tools a mano (sin modelo) con un nombre en lugar de un id. Sin una verificación de existencia, con `device_id="living"` la tool respondería "no hay lecturas para el sensor 'living'", como si el sensor existiera. No lo vimos ocurrir con un modelo, pero uno que confundiera un nombre con un id le transmitiría al usuario esa respuesta engañosa. Por eso cada tool verifica que el id esté registrado en `devices.csv` y, si no, responde que no corresponde a ningún dispositivo. Elegimos validar contra el registro y no contra InfluxDB o el broker porque estos solo dicen si un dispositivo publicó alguna vez, no si está registrado. Además, el servidor lleva el id a su forma canónica (minúsculas, MAC sin `:`), porque los tópicos MQTT distinguen mayúsculas ([MQTT 3.1.1, sección 4.7.3](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html)) y el contrato de la página 03 fija los ids en minúsculas. Con eso, el modelo puede usar directamente un id que dé el usuario sin pasar por `resolve_device_id` (página 06, sección 2.5).

A continuacion de esto, se realizo una revision del servidor primitivo desarrollado para la primer entrega, en busca de discrepancias contra la especificación de MCP. En base a esto se aplicaron los siguientes cambios y correcciones:

- Los errores se devolvían como respuestas exitosas. La especificación pide informarlos con `isError: true` ([Tools, manejo de errores](https://modelcontextprotocol.io/specification/2025-06-18/server/tools)) para que el modelo sepa que falló; ahora se lanzan como `ToolError`.
- Las tools eran funciones síncronas y el SDK las ejecutaba dentro de su bucle de eventos: mientras una esperaba el mensaje retenido (hasta 2 s), el servidor no atendía a nadie más. Las pasamos a `async` con el acceso a MQTT e InfluxDB en un hilo aparte. Tres llamadas concurrentes pasarian de unos 6 s a 2 s.
- Los parámetros llegaban al modelo sin descripción, porque la sección `Args:` del docstring no se publica en el esquema. Ahora cada parámetro lleva su descripción y sus restricciones en el JSON Schema, y el SDK rechaza argumentos inválidos antes de llegar al código.
- Agregamos anotaciones de solo lectura a las tools, un `lifespan` para crear una sola vez el cliente de InfluxDB, el Resource de tipos de dispositivo que ya planteaba la página 06 y elicitation para que `resolve_device_id` le pregunte al usuario en vez de devolver una pregunta como resultado ([Elicitation](https://modelcontextprotocol.io/specification/2025-06-18/client/elicitation)).
- Activamos la validación de `Host` y `Origin`: la especificación exige validar `Origin` contra ataques de DNS rebinding ([Transports, Security Warning](https://modelcontextprotocol.io/specification/2025-06-18/basic/transports)), y el SDK la activaba por su cuenta únicamente cuando el servidor escucha en `localhost`, no en `0.0.0.0` como el contenedor.

Todo quedó documentado en la página 05, sección 3.

Decidimos migrar a la v2 del SDK: la v1 quedó solo en mantenimiento, con correcciones críticas y de seguridad ([documentación del SDK](https://py.sdk.modelcontextprotocol.io/)), y no queríamos construir sobre una línea que ya no recibe mejoras. Según la [guía de migración](https://py.sdk.modelcontextprotocol.io/migration/), la clase `FastMCP` de la v1 pasó a llamarse `MCPServer`, y las opciones del transporte (puerto, ruta, seguridad) se pasan a `mcp.run()` en lugar del constructor.

La v2 implementa la revisión 2026-07-28 de la especificación ([cambios](https://modelcontextprotocol.io/specification/2026-07-28/changelog)), que afecta a dos partes del servidor:

- **Registros:** la revisión declara obsoleto el logging por el protocolo (SEP-2577) y recomienda `stderr` u OpenTelemetry. Por eso el servidor no lo usa y registra con el módulo `logging` de Python, en lugar de los `print` de la versión primitiva.
- **Preguntas al usuario (elicitation):** el protocolo pasa a ser sin estado y la elicitation se resuelve con el patrón *multi round-trip*: el servidor responde que necesita un dato (`InputRequiredResult`), el cliente se lo pregunta al usuario y reintenta la llamada con la respuesta, sin necesidad de una sesión. Implementamos la elicitation de `resolve_device_id` con los *resolvers* del SDK, que eligen solos el mecanismo según la versión del protocolo que negocia el cliente: *multi round-trip* con la 2026-07-28 y una solicitud `elicitation/create` con las anteriores. Así el servidor sigue atendiendo a clientes de revisiones anteriores, desde la 2024-11-05. La probamos con clientes de ambas generaciones.

El detalle está en la página 05, secciones 3 y 3.6.

## Semana del 19 al 25 de octubre

Implementacion del firmware: En las primeras semanas del proyecto, antes de establecer algunos de las primeros objetivos y decisiones ya se habia comenzado a trabajar en una versión inicial del firmware local, sin incorporar al repositorio, donde ya se tenia definida la estructura de los topicos y los tipos de dispositivo, pero era anterior a varias decisiones claves que se tomaron después: el `ts` en los payloads con la hora sincronizada por NTP, y el QoS y el `retain` definidos por dispositivo según la página 03. Esta semana se retomó el desarrollo del firmware para los 3 dispositivos (compartido) y se alineó con el resto de la propuesta: cada dispositivo declara su propio QoS y `retain`, los nodos sincronizan la hora por SNTP al arrancar, y todos los mensajes salen con `ts` en el payload. También se sumaron respuestas visuales con el LED de la placa, para conocer el estado sin tener el monitor serie conectado (si está conectado al WiFi y cuándo envía o recibe un mensaje MQTT), y se mejoraron los logs. El detalle de la implementación quedó en la página [[07. Firmwares y Dispositivos ESP32|07-Firmwares-y-Dispositivos-ESP32]].

Con el firmware terminado se armaron los tres ESP en una protoboard, cada uno con un dispositivo asignado (DHT, PIR y un switch con un relé), y se verificó que los tópicos se publican correctamente contra el stack.

Una de las dificultades mas interesantes que aparecio durante el proceso:

- Algunas placas ESP32-C3 SuperMini, sobre todo las de menor calidad, tardaban mucho en conectarse al WiFi o no lo lograban: el log mostraba que el router no respondía a la autenticación. El problema era la potencia de transmisión de la antena, porque estas placas no transmiten bien a la potencia máxima. Se dejó configurable en el firmware y, al bajarla, las placas empezaron a conectarse enseguida.


![Los tres ESP armados en la protoboard: ESP32-C3 con PIR, ESP32 con switch y relé, y ESP32-C3 con DHT](images/protoboard-firmware-2026-10.png)

A la izquierda podemos notar un esp32c3 super-mini, haciendo de nodo PIR, en medio un ESP32s, haciendo de switch conectado al relay. Y por ulitmo en la parte derecha de la imagen otro esp32c3 conectado al DHT11 para nodo sensor de temperatura y humedad.

Respecto al nodo switch: se decidió dejarlo implementado en esta instancia porque, gracias a la estructura del firmware (principio de responsabilidad única y facilidad para sumar nuevos dispositivos), incorporarlo solo requirió crear su módulo en devices/, registrarlo en el CMakeLists.txt y agregar una línea en el despachador sensor_service.c, sin modificar el resto del firmware. Solo se requirio agregar una suscripcion en el manejador de mqtt (todos los demas dispositivos solo publican) y unos pocos cambios mas.

## Semana del 26 de octubre al 1 de noviembre

**Publicación del MCP y del broker en internet.** Expusimos el servidor MCP (HTTPS) y el broker (MQTTS) con un dominio propio, sin hostearlos en la máquina con IP pública. Esa máquina solo recibe el puerto 443, mira el nombre de dominio de cada conexión (SNI) y la reenvía, sin descifrarla, por un túnel hasta la PC donde corre el stack. Ahí Traefik termina el TLS, con certificados de Let's Encrypt, y le entrega HTTP al MCP, y MQTT plano a EMQX. Esta parte no está en la wiki ya que es una decision de arquitectura que excede al enfoque del proyecto, cada uno puede implementar su servidor y decidir como y donde exponerlo como quiera.

- Arrancamos con un túnel WireGuard propio y lo cambiamos por Tailscale, que asigna solo las IPs y los nombres de cada máquina y permite restringir con una política qué puede hablar con qué.
- Los certificados se piden con desafio DNS usando un token de cloudflare (servidor de DNS).

**Autenticación en el broker.** Como el broker quedó accesible desde internet, EMQX (MQTT no la UI) ahora exige usuario y contraseña: un usuario compartido por todos los ESP y otro para el MCP, cargados desde `.env` al arrancar. No hay permisos por tópico, no se requieren implementar para este proyecto tampoco. Detalle en la página [[04. Infraestructura y Pipeline|04-Infraestructura-y-Pipeline-EMQX-InfluxDB]], sección 2.1.

**Firmware.** La contraseña MQTT se define en un `secrets.h` fuera del repositorio. El firmware se conecta por MQTTS al dominio del broker; con TLS el binario no entraba en la partición de la aplicación, así que pasamos a una partición más grande y a un bundle de CAs reducido. Detalle en la página [[07. Firmwares y Dispositivos ESP32|07-Firmwares-y-Dispositivos-ESP32]], secciones 4.1, 4.3 y 5.4.

**Provisioning WiFi por BLE.** Las credenciales WiFi dejaron de compilarse en el firmware: cada equipo sin credenciales se anuncia por Bluetooth y se configura desde el celular con la app ESP BLE Provisioning de Espressif, así un mismo binario sirve para cualquier red. Un botón de reset (mantener BOOT 5 s) borra las credenciales para volver a configurar el equipo, y un LED de estado muestra cada etapa sin necesidad del monitor serie. Detalle en la página [[07. Firmwares y Dispositivos ESP32|07-Firmwares-y-Dispositivos-ESP32]], sección 11.

## Semana del 2 al 8 de noviembre

**Autenticación en el MCP.** Con el servidor MCP accesible desde internet, agregamos autenticación con un token fijo: un único secreto, declarado en el `.env` del MCP (`MCP_AUTH_TOKEN`), que el servidor exige en cada pedido como `Authorization: Bearer <token>`. Los conectores personalizados de claude.ai permiten cargar encabezados fijos (*Request headers*) para servidores que se autentican con una API key o un bearer token en lugar de OAuth, así que no hace falta montar un servidor de autorización. Se implementa con un middleware (`auth.py`) y sin guardar usuarios ni sesiones. Evaluamos antes OAuth 2.1 delegado en Keycloak, pero lo descartamos por la complejidad que agregaba para un proyecto de este alcance (otro servicio con su base de datos, dominio público propio y configuración del realm), también se evaluo poner el token en el path de la URL, se descarto rapidamente porque no es buena práctica y cambiarlo obliga a cambiar la URL del conector. Como contrapartida de la decision tomada, el token es compartido, no vence y no distingue usuarios: para rotarlo se cambia el `.env` y se actualiza cada cliente.

**Publicación del MCP y del broker en internet Pt 2.** Se modifico la implementacion anterior que requeria de 1 computadora con IP publica, aunque habia quedado funcionando correctamente, implicaba un punto de falla extra en todo el sistema. Se simplifico por levantar en el mismo cliente de tailscale la opcion de "Funnel" que permite exponer servicios a internet usando un dominio asignado por Tailscale, y con terminacion TLS por el mismo cliente (otra simplificacion que no debemos manejar), la desventaja es que solo se cuentan con 3 posibles puertos (443, 8443 y 10000) y un unico hostname, por lo que no se puede utilizar un proxy inverso como en la implementacion anterior para diferenciar servicios por virtualHost. Sin embargo como solo debemos exponer el MQTT para el firmware y el MCP para los agentes cloud, se definio el 443 para el MCP y el 10000 para el MQTTs (terminacion TLS en el cliente tailscale con reenvio al EMQX por el 1883 MQTT).

**Redaccion del informe de avance.**

## Semana del 16 al 22 de noviembre

**Disponibilidad del sensor en las tools del PIR.** Detectamos que las tools del PIR podían responder "no hubo movimiento" aunque el sensor hubiera estado apagado o sin conexión parte del rango, y esa respuesta es engañosa: sin datos no hay forma de saber si hubo moviemientos o no. Lo mismo pasa con el conteo de eventos y con la última detección (pudo haber movimientos posteriores sin registrar). Ahora las tres tools consultan, además de `pir_telemetry`, `device_status.online` del mismo dispositivo y calculan los intervalos en que no estuvo online.

Detalle en la página [[06. Diseño de Tools MCP por Dispositivo|06-Diseno-de-Tools-MCP-por-Dispositivo]], sección 3.2.

## Semana del 23 al 29 de noviembre

**Cliente MCP con chat web.** Para mostrar el recorrido completo de una consulta entre el usuario, el modelo y el servidor MCP, implementamos un cliente MCP propio con una página de chat que muestra cada mensaje que entra o sale (`trace`). Decisiones principales:

- **Partir de la guía oficial.** Tomamos el ejemplo completo de [Build an MCP client](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-client) y le hicimos solo los cambios mínimos: transporte Streamable HTTP con el token del MCP en lugar de *stdio*, página web con FastAPI en lugar del chat de consola, el registro de cada mensaje y las `instructions` del servidor en el *system prompt*.
- **Modelo propio servido por vLLM.** Usamos un modelo Qwen servido por vLLM, que implementa la Messages API de Anthropic, así que se usa el mismo SDK de Anthropic de la guía apuntando a otra URL.
- **Revisión 2026-07-28 de MCP**, con la versión 2 del SDK de Python: sin sesión ni `initialize`, así que el cliente abre una conexión nueva en cada consulta y no guarda nada entre consultas.
- ***Elicitation*.** Si una tool necesita que el usuario elija entre varios dispositivos, la página muestra la pregunta con un botón por opción. Cada consulta tiene su propio identificador, para que dos chats en paralelo no mezclen sus preguntas.

Resultado: el cliente funciona de punta a punta. Lo probamos con consultas sin tools, con un error de tool, con una elicitation respondida y con una cancelada, y con dos consultas simultáneas que preguntaban a la vez.

**Código y despliegue.** El cliente está en la carpeta nueva `Stack/cliente-mcp-chat/` (`app/app.py`, `app/index.html` y su `docker-compose.yml`). Es un compose aparte, no forma parte del Stack base: se une a la red `sensorhub_network`, así que primero se levantan el Stack y el MCP. Después se completa el `.env` (URL y modelo de vLLM y token del MCP), se ejecuta `docker compose up -d --build` y la página queda en `http://localhost:8080`.

El detalle (cada cambio respecto de la guía, cómo funciona la elicitation y un ejemplo completo paso a paso) está en la página [[08. Cliente MCP con chat|08-Agente-Local-y-Flujo-de-una-Consulta]].

**Tools de conexión y disponibilidad de dispositivos.** La página 06 proponía desde el principio una tool para el canal `status`, que había quedado sin implementar. La sumamos, pero separada en dos según la forma de la respuesta y la fuente de la que lee, siguiendo el criterio de la sección 1.2: `is_device_online` responde si un dispositivo está conectado en este momento, y `get_device_availability` responde si estuvo conectado durante un período pasado, listando los intervalos en que no lo estuvo.

- **La del estado actual no consulta InfluxDB.** El canal `status` tiene `retain=true`, así que el broker entrega el último mensaje de presencia apenas uno se suscribe: es la vía más barata y no hace falta la base de datos. El payload `{"online":true}` trae `ts` y permite informar desde cuándo está conectado; el Last Will no lo lleva por contrato, así que esa rama responde sin hora.
- **La del rango sí la consulta.** Un único valor retenido no puede decir qué pasó entre dos momentos: esa tool consulta la serie `device_status.online` en InfluxDB y reutiliza `availability_gaps`, la misma función que ya usaban las tools del PIR para calcular sus intervalos fuera de línea.
- **Reutilización.** `offline_lines` se movió de `tools/pir.py` a `tools/status.py`, porque no tenía nada de específico del PIR. Las tools del PIR la siguen usando para avisar en qué intervalos no puede asegurarse su respuesta, y la tool de rango la usa como respuesta en sí misma.
- **Transversales a los tipos de dispositivo.** Son las únicas dos tools del catálogo que no son específicas de un tipo: `status` es un canal común a los tres, así que `validate_device_id` acepta cualquiera y el registro de dispositivos devuelve la fila completa, necesaria para armar el tópico MQTT.

Detalle en la página [[06. Diseño de Tools MCP por Dispositivo|06-Diseno-de-Tools-MCP-por-Dispositivo]], sección 3.4.

**Script de medición de latencia.** Incorporamos al repositorio el script `MCP/medir_latencia.py`, utilizado para relevar las mediciones de latencia presentadas en el informe de avance 2. Permite ejecutar llamadas repetidas a las distintas tools del servidor MCP contra el endpoint indicado (local o expuesto) y reporta los tiempos mínimo, máximo y promedio en milisegundos.

**Permisos por tópico en el broker.** Sumamos una ACL a EMQX: `esp` solo puede publicar en `telemetry` y `status`, `mcp` solo en `command`, y los dos pueden suscribirse a cualquier tópico. Todo lo demás se rechaza. Con esto, la contraseña de los ESP ya no alcanza para mandar comandos a los switches. Detalle en la página [[04. Infraestructura y Pipeline|04-Infraestructura-y-Pipeline-EMQX-InfluxDB]], sección 2.2.

**Usuario de solo lectura en InfluxDB.** El MCP consultaba con el token de administrador. Ahora, en el arranque en frío, se crea también el usuario `mcp_reader`, de solo lectura, y el MCP se autentica con él. Detalle en la página [[04. Infraestructura y Pipeline|04-Infraestructura-y-Pipeline-EMQX-InfluxDB]], sección 2.3.

**Estado inicial del switch al arrancar y al reconectar.** Resolvimos la limitación que había quedado anotada en las páginas 03 y 07: el switch arrancaba apagado pero no publicaba su estado hasta recibir el primer comando, así que si la placa se reiniciaba con la carga encendida, el mensaje retenido del broker (y lo que leía `get_switch_state`) seguía diciendo `on` aunque la salida estuviera apagada. Cambios principales:

- **Publicación inicial.** Al iniciar, el firmware fija la salida en nivel inactivo y publica `{"state":"off","ts":...}` retenido en `telemetry` antes de suscribirse a `command`, así el broker e InfluxDB reflejan el estado real sin esperar un comando.
- **Republicación tras reconectar.** El switch guarda su estado lógico en memoria (`s_current_state`) y `mqtt_mgr` suma `mqtt_mgr_set_on_connect_callback()`, que se invoca en cada conexión al broker. El switch lo usa para volver a publicar su estado actual si se cayó la conexión o se reinició EMQX.
- **Simulador alineado.** `simulador_switch.py` replica el mismo comportamiento: publica `off` al arrancar y su estado actual en cada reconexión. Se quitó del README de los simuladores la aclaración de que el switch no publicaba su estado al arrancar.

Detalle en la página [[07. Firmwares y Dispositivos ESP32|07-Firmwares-y-Dispositivos-ESP32]] y en la tabla de tópicos de la página [[03. Contrato de Mensajería MQTT|03-Contrato-de-Mensajeria-MQTT]].

**Se agrego retain en emqx** lo que simplifica algunos analisis tomados respecto al retain, se editaron algunas secciones puntuales de la pagina 03 de la wiki. Ademas se corrigio un error de analisis donde se dio a entender que un reinicio del broker re-publicaba los topicos en el motor de reglas, y esto no era asi (fue un error de analisis inicial de la investigacion de EQMX que se arrastro pasandose por alto hasta ahora), lo cual simplifico tambien varias consideraciones tomadas alrededor de esto, el cambio en el funcionamiento del sistema sigue siendo el mismo y tampoco se afecto el codigo

**Envio de Resources del cliente MCP al modelo** Problema encontrado: Realizando pruebas para el informe sobre el cliente MCP, probamos el pedido «prende la demo» con el modelo local y el cliente MCP propio. En el registro de dispositivos hay tres dispositivos físicos con la misma descripción, «demo»: el switch, el PIR y el DHT.

Como se ve en el registro de la página, el cliente primero le envía `tools/list` al servidor MCP para pedirle la lista de tools con sus descripciones, y se la pasa al modelo junto con el mensaje «prende la demo». El modelo decide llamar a `resolve_device_id`, lo cual es correcto porque no le indicamos un `device_id` sino una descripción. Sin embargo, aunque usamos el verbo «prende», el modelo no infirio correctamente que se trataba de un switch: llamó a la tool sin `device_type`, y el servidor tuvo que hacer una *elicitation* para que el usuario eligiera entre los tres dispositivos «demo».

![Primera prueba: el modelo llama a resolve_device_id solo con la descripción "demo", sin device_type](images/chat-prende-demo-sin-resources-2026-11.png)

En un principio pensamos que el modelo local no era lo bastante bueno, comparado con otros modelos cloud que habíamos probado como para inferir el tipo. Pero al analizar los mensajes del registro notamos que los resources no aparecían en ningún lado: el cliente solo llamaba a `list_tools()`, nunca a `list_resources()` ni a `read_resource()`. El resource `sensorhub://device-types` existe justamente para que el modelo conozca los tipos de dispositivo y qué hace cada uno, y así pueda inferir el tipo a partir del vocabulario del usuario y pasárselo a `resolve_device_id`. Las `instructions` del servidor lo mencionan, pero el modelo no tenía forma de leerlo. El problema no era del modelo sino del contexto que le llegaba.

Según la especificación, los resources los controla la aplicación (no el modelo), y una de las formas que propone es la inclusión automática de contexto. Como el resource es chico y fijo, el cliente ahora lo lee al conectarse y lo adjunta al *system prompt*. Repetimos la prueba con el mismo mensaje:

![Segunda prueba: con el resource en el contexto, el modelo llama a resolve_device_id con device_type "switch"](images/chat-prende-demo-con-resources-2026-11.png)

Ahora el modelo tiene contexto suficiente: e infiere que, por la acción «prende», el tipo que mejor encaja es `switch`, y se lo pasa a `resolve_device_id`. Con eso el servidor encuentra un único dispositivo «demo» y ya no hace falta la *elicitation*. En el registro aparece el paso nuevo `mcp_resources`.

Detalle de la decisión y del código en la página [[08. Cliente MCP con chat|08-Agente-Local-y-Flujo-de-una-Consulta]], sección 3.3.4.

## Semana del 30 de noviembre al 6 de diciembre

**Disponibilidad del switch en sus tools de lectura.** Las tools del switch tenían el mismo problema que ya habíamos corregido en las del PIR: podían informar un conteo de encendidos, un tiempo encendido o un último estado aunque el dispositivo hubiera estado sin conexión. Ahora `get_switch_on_duration`, `count_switch_toggles` y `get_switch_state` consultan `device_status.online` dentro de la propia tool, sin llamar a las tools de disponibilidad, y si hubo cortes los listan y aclaran qué no puede asegurarse. En las dos primeras se revisa el rango pedido; en `get_switch_state`, desde la hora del último estado hasta ahora.

Detalle en la página [[06. Diseño de Tools MCP por Dispositivo|06-Diseno-de-Tools-MCP-por-Dispositivo]], sección 3.3.

**Usuario de escritura en InfluxDB para EMQX.** El motor de reglas de EMQX todavía escribía con el token de administrador. Ahora usa una credencial propia, `emqx_writer`, que solo puede escribir en el bucket y que se crea en el arranque en frío con `Stack/influxdb/init/02-usuario-escritura.sh`. Su usuario y contraseña se definen en `.env` (`INFLUXDB_WRITER_USERNAME` y `INFLUXDB_WRITER_PASSWORD`, esta última obligatoria). Con esto, el token de administrador queda fuera tanto de EMQX como del servidor MCP.

Detalle en la página [[04. Infraestructura y Pipeline|04-Infraestructura-y-Pipeline-EMQX-InfluxDB]], sección 2.3.

**Disponibilidad errónea en placas reutilizadas.** Al preguntar cuántos movimientos hubo en un rango, el servidor MCP informó que el PIR había estado desconectado 3 minutos, cuando en InfluxDB figuraba un corte de solo 27 segundos. La placa se había usado antes como switch, así que su `device_id` tenía dos series en `device_status`, una por `device_type`. La consulta del estado previo al rango filtraba solo por `device_id`, devolvía un resultado por serie y el código se quedaba con el último que recorría: un `online=false` viejo del switch. Ahora `query_state_series` une las series con `group()` y las ordena por hora antes de tomar el último estado.

Detalle en la página [[06. Diseño de Tools MCP por Dispositivo|06-Diseno-de-Tools-MCP-por-Dispositivo]], sección 3.2.

**Zona horaria en el cliente MCP.** El *system prompt* del cliente solo informaba la hora UTC, así que el modelo tomaba como UTC las horas que escribía el usuario y consultaba un rango corrido tres horas (en el caso probado, informó 0 movimientos donde había 4). Ahora la página envía el desfase horario del navegador, y el *system prompt* incluye la hora UTC y la local, con la indicación de convertir a UTC al llamar a las tools y responder en hora local.

Detalle en la página [[08. Cliente MCP con chat|08-Agente-Local-y-Flujo-de-una-Consulta]], sección 3.3.4.
