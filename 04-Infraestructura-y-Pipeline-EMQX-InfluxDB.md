# Infraestructura y Pipeline EMQX - InfluxDB

En este documento detallamos la arquitectura de despliegue, el aprovisionamiento seguro de configuración y el pipeline de ingesta en tiempo real que transforma eventos MQTT en registros analíticos de series temporales.

---

## 1. Topología del Stack Docker Compose

La infraestructura se despliega mediante Docker Compose, aislando la red de servicios y definiendo una clara frontera de persistencia:

### Principio de Broker Efímero vs. TSDB Persistente

Hemos adoptado una decisión de diseño deliberada respecto a la persistencia:

- **EMQX es efímero**: No montamos volúmenes de base de datos interna para EMQX. Toda su configuración de conectores y reglas se inyecta al iniciar el contenedor. Si el contenedor se destruye o actualiza, se recrea idéntico sin arrastrar estados residuales, sesiones sucias o retenciones desactualizadas. Toda la configuracion de emqx se carga inicialmente desde un template de un archivo de configuracion versionado.
- **InfluxDB es el único punto de persistencia**: El almacenamiento de métricas, telemetría y eventos de ciclo de vida (LWT) reside exclusivamente en el volumen persistente de InfluxDB.

---

## 2. Inicialización y Bootstrap Cero-Secretos

Para mantener los repositorios de código libres de credenciales sensibles (meramente una buena practica, no obligatorio para los fines experimentales del proyecto) y a la vez permitir un aprovisionamiento 100% automatizado de EMQX al levantar el entorno, se implamentara un esquema de plantillas:

> ⚠️ "Cero-secretos" se refiere al mecanismo (nada se hardcodea en las plantillas versionadas, todo llega por variable de entorno), no a que no haya valores por defecto visibles. `.env.example`, el `README.md` del Stack y el `docker-compose.yml` publican a propósito un token y credenciales de ejemplo para que el entorno de desarrollo levante sin pasos manuales; son valores de desarrollo, no secretos de producción. La excepción son las contraseñas de los clientes MQTT (sección 2.1) y las de los usuarios de lectura y de escritura de InfluxDB (sección 2.3): esas no tienen valor por defecto.

1. **Variables de Entorno (`.env`)**: Define variables como `INFLUXDB_ADMIN_TOKEN`, `INFLUXDB_ORG`, `INFLUXDB_BUCKET`, las credenciales del dashboard de EMQX (`EMQX_DASHBOARD__DEFAULT_USERNAME` / `PASSWORD`) y las de los clientes MQTT (`MQTT_ESP_*` y `MQTT_MCP_*`) y las del usuario de solo lectura de InfluxDB (`INFLUXDB_READER_*`) y de la credencial de escritura de EMQX (`INFLUXDB_WRITER_*`, sección 2.3). Este archivo se excluye de Git (`.gitignore`).
2. **Plantilla de Configuración (`emqx.conf.template`)**: Contiene la definición declarativa de EMQX 5, incluyendo el conector HTTP hacia InfluxDB y la autenticación de clientes.
3. **Script de Bootstrap (`docker-entrypoint.sh`)**: Antes de iniciar el servicio de EMQX, sustituye las variables de entorno de la plantilla y deposita el archivo consolidado `emqx.conf` en la ruta de ejecución del broker. También genera el archivo con los usuarios MQTT (sección 2.1) y la ACL `acl.conf` a partir de `acl.conf.template` (sección 2.2).

### 2.1. Autenticación de clientes MQTT

EMQX exige usuario y contraseña a todo cliente, en todos sus listeners (TCP, TLS y WebSockets). Un cliente sin credenciales, con un usuario que no existe o con una contraseña incorrecta es rechazado en el `CONNECT` (códigos de retorno 4 y 5 de MQTT 3.1.1).

Hay dos usuarios fijos, uno por rol:

| Usuario | Variables en `Stack/.env` | Lo usan |
| :--- | :--- | :--- |
| `esp` | `MQTT_ESP_USERNAME` / `MQTT_ESP_PASSWORD` | Todos los ESP32 (ver [[07. Firmwares y Dispositivos ESP32\|07-Firmwares-y-Dispositivos-ESP32]], sección 5.4) y los simuladores de dispositivos |
| `mcp` | `MQTT_MCP_USERNAME` / `MQTT_MCP_PASSWORD` | El servidor MCP (ver [[05. Servidor MCP y LLM\|05-Servidor-MCP-y-LLM]], sección 3.4) y el simulador que manda comandos al switch |

**Cómo se cargan.** EMQX usa su autenticador por contraseña con la base interna (`built_in_database`), declarado en `emqx.conf.template`. Esa base admite un archivo de arranque (`bootstrap_file`) con los usuarios a importar. El entrypoint lo genera en cada arranque a partir de las cuatro variables, en formato CSV y con las contraseñas en texto plano (`bootstrap_type = plain`); EMQX las guarda hasheadas (SHA-256 con sal). El archivo queda con permisos `600` dentro del contenedor.

**Validaciones.** Si falta alguna de las cuatro variables, el entrypoint aborta y el broker no arranca; además, el `docker-compose.yml` no define valores por defecto para las contraseñas, así que `docker compose up` falla antes si no están en `.env`. Las contraseñas no pueden tener comas, comillas ni saltos de línea (romperían el CSV) y los dos usuarios tienen que ser distintos.

**Cambio de contraseña.** Como el broker es efímero (sección 1), la base de usuarios no persiste: cada vez que el contenedor se recrea vuelve a cargarse desde `.env`. Para cambiar una contraseña alcanza con editarla en `Stack/.env`, ejecutar `docker compose up -d` (Compose recrea el contenedor al cambiar una variable) y actualizarla en los clientes.

### 2.2. Autorización por tópico (ACL)

Cada usuario solo puede publicar en los tópicos de su rol. Las reglas están en `broker/templates/acl.conf.template` (fuente `file` de EMQX); el entrypoint reemplaza los nombres de usuario de `.env` y genera `acl.conf` en cada arranque:

| Usuario | Puede publicar en | Puede suscribirse a |
| :--- | :--- | :--- |
| `esp` | `sensorhub/+/+/telemetry` y `sensorhub/+/+/status` (incluye el LWT) | cualquier tópico |
| `mcp` | `sensorhub/+/+/command` | cualquier tópico |

Todo lo demás se rechaza (`no_match = deny`). Así, con la contraseña de los ESP no se pueden mandar comandos a los switches, y con la del MCP no se puede falsificar telemetría ni disponibilidad. Una publicación rechazada se descarta sin desconectar al cliente (`deny_action = ignore`).

### 2.3. Usuarios de InfluxDB

- **Admin:** el arranque en frío (`DOCKER_INFLUXDB_INIT_*`) crea el usuario `admin`, la org, el bucket y el token de administrador `INFLUXDB_ADMIN_TOKEN`. EMQX no lo recibe.
- **Solo escritura para EMQX:** el script `Stack/influxdb/init/02-usuario-escritura.sh` crea en el arranque en frío la credencial de compatibilidad v1 `INFLUXDB_WRITER_USERNAME` (`emqx_writer`), con permiso únicamente de escritura sobre el bucket. Su usuario y contraseña se definen en `.env`, sin depender de un token generado al azar. El motor de reglas escribe con ella (sección 3).
- **Solo lectura para el MCP:** en el mismo arranque en frío, el script `Stack/influxdb/init/01-usuario-lectura.sh` (montado en `/docker-entrypoint-initdb.d`) crea `INFLUXDB_READER_USERNAME` (`mcp_reader`) como *miembro* de la org, no *owner*. Un miembro puede consultar, pero InfluxDB le rechaza escribir, borrar y crear buckets o tokens, y no le muestra los tokens existentes. El MCP se autentica con este usuario y contraseña (ver [[05. Servidor MCP y LLM|05-Servidor-MCP-y-LLM]], sección 3.4). Se usa usuario y contraseña, y no un token de solo lectura, porque InfluxDB no permite fijar el valor de un token: lo genera al azar, y no habría forma de dejarlo configurado de antemano en el `.env` del MCP.

Los scripts de `/docker-entrypoint-initdb.d` corren solo si el volumen está vacío. Sobre un volumen ya inicializado, cada uno se crea a mano con `docker exec sensorhub_influxdb /docker-entrypoint-initdb.d/<script>`.

---

## 3. Pipeline de Ingesta en Tres Etapas (EMQX 5)

El motor de reglas de EMQX 5 procesa cada mensaje entrante en memoria a través de tres componentes desacoplados:

### Etapa 1: Conector HTTP (HTTP Connector)

Define un pool de conexiones HTTP persistentes hacia InfluxDB 2.7. La escritura usa su endpoint compatible con v1 (`/write`), con la credencial de solo escritura (sección 2.3):

- **URL Base**: `http://sensorhub_influxdb:8086`
- **Headers de Autorización**: `Authorization: Basic ${INFLUXDB_WRITER_AUTH}`
- **Gestión de Conexiones**: Keep-alive y reintentos automáticos en caso de indisponibilidad temporal del motor de base de datos.

### Etapa 2: Reglas SQL de Segmentación

Las reglas SQL capturan los mensajes entrantes filtrando por el patrón de tópicos y desestructuran la jerarquía para inferir los metadatos de las etiquetas (tags) sin forzar a los dispositivos a duplicar información en el cuerpo JSON:

Por ejemplo para el sensor de temperatura y humedad podria ser algo como:

```sql
-- Regla para telemetría ambiental (DHT)
SELECT
    nth(2, split(topic, '/')) as device_type,
    nth(3, split(topic, '/')) as device_id,
    payload.temperature as temperature,
    payload.humidity as humidity
FROM
    "sensorhub/dht/+/telemetry"
```

Las funciones `split(topic, '/')` y `nth(índice, lista)` permiten extraer de forma determinista el tipo de dispositivo y su identificador físico o lógico a partir de la ruta del tópico MQTT.

### Etapa 3: Acción HTTP y Generador de Line Protocol

La acción asociada al conector HTTP construye dinámicamente el payload en formato InfluxDB Line Protocol antes de emitir la petición `POST /write?db=...&precision=ms`.

La sintaxis de Line Protocol seguira la estructura:

```
<measurement>,<tag_key>=<tag_value> <field_key>=<field_value> [<timestamp_ms>]
```

---

## 4. Estrategia de Representación Dual (Dual Representation)

### Diagnóstico del Problema

Para no registrar los estados discretos en InfluxDB únicamente como cadenas de texto (ej. `state="on"`) o valores booleanos puros. Se debe establecer un estándar de **doble representación de estado** tanto en los payloads de los firmwares como en el mapeo de Line Protocol:

| Canal / Métrica | Atributo Semántico (Lectura / LLM) | Atributo Numérico TSDB (Agregación / Gráficos) | Line Protocol Generado |
| :--- | :--- | :--- | :--- |
| **Switch** | `state="on"` / `state="off"` (String) | `value=1i` / `value=0i` (Integer) | `switch_telemetry,device_id=sw01 state="on",value=1i` |
| **PIR** | `motion=true` / `motion=false` (Boolean) | `value=1i` / `value=0i` (Integer) | `pir_telemetry,device_id=pir01 motion=true,value=1i` |
| **LWT / Status** | `online=true` / `online=false` (Boolean) | `value=1i` / `value=0i` (Integer) | `device_status,device_id=esp32 online=false,value=0i` |

> En InfluxDB Line Protocol, el sufijo `i` indica de manera estricta que el valor es un entero (`integer`), evitando conversiones implícitas a flotante.

Esta convencion nos permitira hacer uso luego quizas desde el MCP de las funciones analíticas de series temporales (`mean()`, `movingAverage()`, `integral()`) que requieren tipos de datos numéricos (enteros o flotantes). Por lo que se podrian pedir al LLM funciones de este tipo para hacer un analisis mas profundo de ciertas metricas o valores.

---

## 5. Mapeo Completo de Reglas y Line Protocol

Habiendo definido con anterioridad el [[contrato de mensajería MQTT|03-Contrato-de-Mensajeria-MQTT]] que se utilizará, a continuación se resume el mapeo implementado en el motor de reglas de EMQX para su envío a InfluxDB:

> 📖 **Documentación de referencia:**
> - [EMQX Rule Engine — SQL Syntax](https://docs.emqx.com/en/emqx/latest/data-integration/rule-sql-syntax.html): sintaxis completa del `SELECT`, funciones integradas (`nth`, `split`, `topic`, etc.) y patrones de tópicos.
> - [InfluxDB v2 — Line Protocol](https://docs.influxdata.com/influxdb/v2/reference/syntax/line-protocol/): especificación del formato measurement/tags/fields/timestamp.

El motor de reglas de EMQX funciona como un pipeline de procesamiento en tiempo real: cada mensaje que llega al broker pasa por una evaluación SQL. Si el tópico del mensaje coincide con el patrón definido en el `FROM`, la regla se activa, extrae los campos indicados en el `SELECT`, y los pasa a una acción configurada — en este caso, una escritura HTTP a la API de InfluxDB usando el Line Protocol.

La regla para DHT tiene dos responsabilidades:

1. **Extraer la identidad del dispositivo desde el tópico**, no desde el payload. Siguiendo el principio de *cero redundancia* del contrato MQTT, el `device_id` vive en la jerarquía del tópico (`sensorhub/dht/<device_id>/telemetry`). La función `nth(3, split(topic, '/'))` parte el tópico por `/` y toma el tercer segmento (índice base 1), que corresponde al `device_id`. Esto evita que el firmware tenga que incluir su propia MAC en cada payload.

2. **Extraer los campos de medición desde el payload JSON**. `payload.temperature` y `payload.humidity` acceden directamente a las claves del objeto JSON publicado por el ESP32.

---

Para persisitir el estado de los sensores y que puedan ser consumidos por el MCP entonces vamos a tener que aplicar los siguientes mapeos para cada dispositivo y/o canal:

### 1. Telemetría DHT (`sensorhub/dht/+/telemetry`)

>El + dentro de un topico es un comodin para matchear con cualquier ID de dispositivo.

- **SQL**:

  ```sql
  SELECT nth(2, split(topic, '/')) as device_type, nth(3, split(topic, '/')) as device_id,
         payload.temperature as temperature, payload.humidity as humidity,
         coalesce(payload.ts, now_timestamp('millisecond')) as ts
  FROM "sensorhub/dht/+/telemetry"
  ```

- **Line Protocol**:

  ```
  dht_telemetry,device_type=${device_type},device_id=${device_id} temperature=${temperature},humidity=${humidity} ${ts}
  ```

  Las variables `${device_type}`, `${device_id}`, `${temperature}`, `${humidity}` y `${ts}` son sustituidas por los valores extraídos en el SQL. El resultado es un punto de InfluxDB donde `device_id` y `device_type` son **tags** (indexados, usados para filtrar) y `temperature` / `humidity` son **fields** (los valores numéricos de la medición). El timestamp es el `ts` que trae el payload (epoch en milisegundos, puesto por el dispositivo); si el payload no lo trae, `coalesce` lo reemplaza por la hora de llegada al broker (`now_timestamp('millisecond')`). Por eso la URL de escritura usa `precision=ms`. Las reglas reales también extraen `clientid as client_id`, que no se usa en el Line Protocol.


### 2. Telemetría PIR (`sensorhub/pir/+/telemetry`)

El `value` numérico **no se lee del payload** (el firmware solo publica `motion` y `ts`): la regla lo calcula en el propio `SELECT` mediante un `CASE WHEN`, evitando que el dispositivo tenga que publicar un campo redundante.

- **SQL**:

  ```sql
  SELECT nth(2, split(topic, '/')) as device_type, nth(3, split(topic, '/')) as device_id,
         payload.motion as motion,
         (CASE WHEN payload.motion = true THEN 1 ELSE 0 END) as value,
         coalesce(payload.ts, now_timestamp('millisecond')) as ts
  FROM "sensorhub/pir/+/telemetry"
  ```

- **Line Protocol**:

  ```
  pir_telemetry,device_type=${device_type},device_id=${device_id} motion=${motion},value=${value}i ${ts}
  ```

### 3. Telemetría Switch (`sensorhub/switch/+/telemetry`)

Mismo criterio que en PIR: `value` se deriva de `state` dentro de la regla, no viene en el payload del firmware.

- **SQL**:

  ```sql
  SELECT nth(2, split(topic, '/')) as device_type, nth(3, split(topic, '/')) as device_id,
         payload.state as state,
         (CASE WHEN payload.state = 'on' THEN 1 ELSE 0 END) as value,
         coalesce(payload.ts, now_timestamp('millisecond')) as ts
  FROM "sensorhub/switch/+/telemetry"
  ```

- **Line Protocol**:

  ```
  switch_telemetry,device_type=${device_type},device_id=${device_id} state="${state}",value=${value}i ${ts}
  ```

### 4. Estado de Conexión y LWT (`sensorhub/+/+/status`)

- **SQL**:

  ```sql
  SELECT nth(2, split(topic, '/')) as device_type, nth(3, split(topic, '/')) as device_id,
         payload.online as online,
         (CASE WHEN payload.online = true THEN 1 ELSE 0 END) as value,
         coalesce(payload.ts, now_timestamp('millisecond')) as ts
  FROM "sensorhub/+/+/status"
  ```

- **Line Protocol**:

  ```
  device_status,device_type=${device_type},device_id=${device_id} online=${online},value=${value}i ${ts}
  ```

Con esta arquitectura, cualquier desconexión física de un nodo (detectada por el broker MQTT mediante LWT) se transforma inmediatamente en un punto de datos `online=false,value=0i` dentro de InfluxDB, permitiendo auditar la disponibilidad histórica de los sensores sin depender de la retención interna del broker.
