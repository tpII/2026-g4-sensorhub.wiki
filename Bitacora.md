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