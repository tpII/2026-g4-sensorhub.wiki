# 07. Firmwares y Dispositivos ESP32

Este describe el firmware `Firmwares/sensorHub`: de qué partes se compone, por qué está armado así y qué hace cada una, siguiendo el **orden en que se ejecuta** desde que el ESP32 se enciende hasta que queda publicando datos o escuchando comandos.

No pretende documentar cada función del código. Se explican las que son centrales para entender el flujo, con sus parámetros; para el resto, la sección [Referencias](#11-referencias) enlaza la documentación oficial de cada librería.

> Para la lista completa de variables configurables (WiFi, broker, pines, intervalos) ver el `README.md` del firmware en `Firmwares/sensorHub/README.md`. Para compilar y flashear, ver `Firmwares/utils/README.md`.

---

## 1. Entorno de Desarrollo y Hardware de Referencia

- **Framework**: ESP-IDF v5.5 (C sobre FreeRTOS). El build exige ESP-IDF 5.x: con otra versión falla en CMake y en compilación.
- **Toolchain**: imagen Docker oficial `espressif/idf:v5.5.6`, usada por los scripts de `Firmwares/utils/`.
- **Cliente MQTT**: componente oficial `esp-mqtt` (`mqtt_client.h`), que viene incluido en ESP-IDF.
- **Hardware principal**: ESP32-C3 SuperMini y ESP32. El mismo código fuente sirve para todos los tipos de dispositivo y todos los chips: el tipo (`dht`, `pir`, `switch`) y el chip (`TARGET`) se eligen en **tiempo de compilación**.

---

## 2. ¿Por qué FreeRTOS?

ESP-IDF está construido sobre **FreeRTOS**, un sistema operativo de tiempo real (RTOS) para microcontroladores. No es una elección opcional del proyecto: el driver de WiFi, la pila TCP/IP y el cliente MQTT de ESP-IDF ya corren como tareas de FreeRTOS. Lo que sí es una decisión del proyecto es **aprovecharlo** en lugar de escribir todo dentro de un único `while(1)`.

Un firmware IoT tiene que hacer varias cosas "al mismo tiempo": mantener el WiFi, responder al keep-alive del broker, reconectar si algo se cae, leer un sensor cada N segundos y reaccionar a una interrupción. Con un solo bucle, cualquier espera (por ejemplo, la lectura del DHT, que tarda varios milisegundos) bloquea todo lo demás. Con FreeRTOS:

- **Cada responsabilidad es una tarea** (*task*) independiente, con su propia pila y prioridad. La tarea del DHT puede dormir 10 segundos sin afectar a la tarea de MQTT.
- **El scheduler** reparte la CPU entre las tareas listas para ejecutarse, priorizando las de mayor prioridad.
- **Esperar no consume CPU**: `vTaskDelay`, `xEventGroupWaitBits` o `ulTaskNotifyTake` bloquean la tarea y le ceden el procesador a otras, en lugar de hacer *busy-waiting*.
- **Hay primitivas de sincronización** para que las tareas y las interrupciones se avisen entre sí de forma segura.

### Conceptos de FreeRTOS que aparecen en el firmware

| Concepto | Qué es | Dónde se usa |
| :--- | :--- | :--- |
| **Task** | Función con su propia pila que el scheduler ejecuta de forma concurrente. Normalmente contiene un bucle infinito. | `dht_task`, `pir_task` |
| **Tick** | Unidad de tiempo del scheduler. `pdMS_TO_TICKS(ms)` convierte milisegundos a ticks. | Todos los `vTaskDelay` |
| **`vTaskDelay(ticks)`** | Bloquea la tarea actual durante `ticks`, liberando la CPU. | Devices |
| **Event Group** | Conjunto de bits (flags) que una tarea puede setear y otra esperar. Sirve para señalizar estados como "WiFi conectado". | `wifi_mgr.c`, `mqtt_mgr.c` |
| **Task Notification** | Mecanismo liviano para que una ISR u otra tarea "despierte" a una tarea concreta. | `pir_device.c` |
| **ISR** | *Interrupt Service Routine*: función que el hardware ejecuta ante un evento (por ejemplo, un flanco en un GPIO). Debe ser muy corta. | `pir_device.c` |
| **`BaseType_t`, `pdPASS`, `pdTRUE`, `pdFALSE`** | Tipo entero nativo del puerto y macros de resultado de FreeRTOS (`pdPASS` = `pdTRUE` = 1). | Retornos de `xTaskCreate` |

---

## 3. Mapa del Proyecto

El código sigue el principio de responsabilidad única: `main.c` solo orquesta, cada `*_mgr` encapsula un subsistema y cada device encapsula un periférico.

> **¿Qué significa `mgr`?** Es la abreviatura de **manager** (gestor). Un `*_mgr` es un módulo que es dueño de un subsistema (sistema, WiFi o MQTT), lo inicializa y expone una API mínima para que el resto del firmware lo use sin conocer sus detalles.

```text
Firmwares/sensorHub/
├── CMakeLists.txt             # Proyecto ESP-IDF; propaga DEVICE_TYPE al build
├── sdkconfig.defaults         # Opciones de Kconfig del proyecto: particiones y bundle de CAs (ver 4.3)
└── main/
    ├── CMakeLists.txt         # Fuentes, dependencias y chequeo de versión de ESP-IDF
    ├── idf_component.yml      # Dependencias externas (esp-idf-lib/dht)
    ├── app_config.h           # Configuración global: broker, protocolo, tópicos, usuario MQTT
    ├── secrets.h.example      # Plantilla de credenciales (WiFi y contraseña MQTT)
    ├── secrets.h              # Credenciales reales: ignorado por Git, se crea desde el .example
    ├── main.c                 # Punto de entrada: app_main()
    ├── system_mgr.h / .c      # NVS, servicio de ISR de GPIO, identidad y tópicos
    ├── wifi_mgr.h / .c        # Conexión WiFi en modo estación con reconexión automática
    ├── time_mgr.h / .c        # Sincronización horaria por SNTP (campo "ts" de los payloads)
    ├── led_mgr.h / .c         # LED de estado: WiFi y actividad MQTT
    ├── mqtt_mgr.h / .c        # Cliente MQTT: conexión, LWT, publish, subscribe
    ├── sensor_service.h / .c  # Despachador: arranca el device según el tipo compilado
    └── devices/
        ├── dht_device.h / .c     # Temperatura y humedad (DHT11 / DHT22)
        ├── pir_device.h / .c     # Movimiento (PIR) por interrupción
        └── switch_device.h / .c  # Actuador on/off (LED, relé) controlado por MQTT
```

### Descripción de cada archivo

| Archivo | Responsabilidad | Componentes principales |
| :--- | :--- | :--- |
| `CMakeLists.txt` (raíz) | Declara el proyecto ESP-IDF. | `project(sensorHub)`; copia `-DDEVICE_TYPE` a una variable de entorno para que llegue al componente `main`. |
| `main/CMakeLists.txt` | Registra el componente `main`. | `idf_component_register(SRCS ... REQUIRES ...)`; aborta si ESP-IDF no es 5.x; define `CONFIG_DEVICE_TYPE` a partir de `DEVICE_TYPE`. |
| `main/idf_component.yml` | Dependencias que descarga el *IDF Component Manager*. | `esp-idf-lib/dht` (queda en `managed_components/`). |
| `app_config.h` | Parámetros globales, independientes del sensor. | Incluye `secrets.h`; `CONFIG_WIFI_MAX_TX_POWER`, `CONFIG_SELECTED_PROTOCOL`, `CONFIG_BROKER_URI` (se arma con el protocolo y el host), `CONFIG_MQTT_USERNAME`, `CONFIG_MQTT_TOPIC_PREFIX`, `CONFIG_NTP_SERVER`, `CONFIG_STATUS_LED_PIN/ACTIVE_LEVEL` (por chip). Verifica que el build haya definido `CONFIG_DEVICE_TYPE`. |
| `secrets.h` | Credenciales, fuera del control de versiones. | `CONFIG_WIFI_SSID`, `CONFIG_WIFI_PASS`, `CONFIG_MQTT_PASSWORD`. Se crea copiando `secrets.h.example`; si falta, `app_config.h` corta la compilación con un `#error`. |
| `main.c` | Orquestador del arranque. | `app_main()`. |
| `system_mgr.c` | Inicialización base del sistema e identidad. | `system_init()`, `system_get_device_id()`, `system_get_telemetry_topic()`, `system_get_command_topic()`, `system_get_status_topic()`. |
| `wifi_mgr.c` | Conexión WiFi STA. | `wifi_mgr_init()`, `wifi_mgr_wait_connected()`, `wifi_event_handler()` (privado). |
| `time_mgr.c` | Hora real por SNTP. | `time_mgr_init()`, `time_mgr_is_synced()`, `time_mgr_now_ms()`. |
| `led_mgr.c` | LED de estado. | `led_mgr_init()`, `led_mgr_set_wifi_connected()`, `led_mgr_notify_activity()`, `led_task()` (privada). |
| `mqtt_mgr.c` | Cliente MQTT y presencia (LWT). | `mqtt_mgr_init()`, `mqtt_mgr_wait_connected()`, `mqtt_mgr_publish_with_flags()`, `mqtt_mgr_subscribe()`, `mqtt_mgr_set_on_message_callback()`, `mqtt_event_handler()` (privado). |
| `sensor_service.c` | Despacha al device correcto. | `sensor_service_start()`. |
| `devices/*.h` | Configuración de hardware y MQTT de cada device. | Pines por `TARGET` (`CONFIG_DHT_PIN`, `CONFIG_PIR_PIN`, `CONFIG_SWITCH_PIN`), niveles activos, intervalo de muestreo, QoS y retain de sus canales (`CONFIG_<DEVICE>_TELEMETRY_QOS/RETAIN`, `CONFIG_SWITCH_COMMAND_QOS`). |
| `devices/*.c` | Lógica de cada device. | `dht_device_start()`, `pir_device_start()`, `switch_device_start()` y sus tareas o callbacks. |

---

## 4. Antes de `app_main`: compilación y arranque

### 4.1. Un firmware, varios dispositivos

El tipo de dispositivo se fija al compilar:

```bash
idf.py -DDEVICE_TYPE=pir build      # o DEVICE_TYPE=pir en el .env de Firmwares/utils
```

1. El `CMakeLists.txt` raíz recibe `DEVICE_TYPE` y lo pasa como variable de entorno.
2. `main/CMakeLists.txt` lo convierte en la macro de C `CONFIG_DEVICE_TYPE="pir"` con `target_compile_definitions`.
3. No hay valor por defecto: si el build no define `DEVICE_TYPE`, `app_config.h` corta la compilación con un `#error`. Así no se puede flashear un tipo por descuido. Los servicios `flasher` y `build` de `Firmwares/utils` hacen el mismo chequeo antes de compilar.

Los tres devices se compilan siempre; `CONFIG_DEVICE_TYPE` solo decide cuál se **arranca** (ver sección 5.5). Los pines dependen del chip (`TARGET`), que ESP-IDF expone como `CONFIG_IDF_TARGET_ESP32C3`, `CONFIG_IDF_TARGET_ESP32`, etc.

### 4.2. Qué pasa al encender el microcontrolador

`main.c` no tiene una función `main()`: el punto de entrada de una aplicación ESP-IDF es **`app_main()`**, por convención del framework.

1. El **bootloader** de primera etapa (en ROM) carga el bootloader de segunda etapa desde la flash.
2. El bootloader de segunda etapa carga la aplicación y le pasa el control.
3. El código de arranque de ESP-IDF inicializa memoria, relojes y periféricos básicos, y arranca el **scheduler de FreeRTOS**.
4. ESP-IDF crea una tarea llamada `main` que ejecuta `app_main()`.
5. Cuando `app_main()` retorna, esa tarea se elimina, pero el scheduler y el resto de las tareas siguen ejecutándose. Por eso `app_main` del proyecto no termina en un `while(1)`.

### 4.3. Credenciales y opciones de compilación

**Credenciales (`secrets.h`).** El SSID y la contraseña del WiFi y la contraseña MQTT viven en `main/secrets.h`, que Git ignora y que `app_config.h` incluye; en el repositorio solo se versiona `secrets.h.example`, con marcadores. Antes de compilar por primera vez:

```bash
cp main/secrets.h.example main/secrets.h   # y completar las tres credenciales
```

El usuario MQTT (`CONFIG_MQTT_USERNAME`, `"esp"`) no es secreto y queda en `app_config.h`. Usuario y contraseña son los mismos para todos los dispositivos (ver [[04. Infraestructura y Pipeline|04-Infraestructura-y-Pipeline-EMQX-InfluxDB]], sección 2.1).

**Opciones de Kconfig (`sdkconfig.defaults`).** El proyecto fija dos opciones que difieren del default de ESP-IDF, las dos a raíz de usar MQTTS, que suma TLS y el bundle de CAs al binario:

| Opción | Para qué |
| :--- | :--- |
| `CONFIG_PARTITION_TABLE_SINGLE_APP_LARGE=y` | Tabla de particiones con una sola aplicación de 1,5 MB en lugar de 1 MB: con el bundle completo el binario no entraba en 1 MB, y con el reducido ocupaba el 97 %, sin margen para crecer. Entra en el flash de 2 MB del ESP32-C3 SuperMini. |
| `CONFIG_MBEDTLS_CERTIFICATE_BUNDLE_DEFAULT_CMN=y` | Bundle de CAs raíz reducido a las más comunes, en lugar del completo. Incluye ISRG Root X1, la raíz de Let's Encrypt contra la que se valida el certificado del broker. |

ESP-IDF genera el `sdkconfig` a partir de `sdkconfig.defaults` **solo cuando no existe** (o al cambiar el target): `fullclean` no lo borra. Después de modificar `sdkconfig.defaults` hay que borrar `sdkconfig` para que se apliquen los cambios.

---

## 5. Recorrido en Orden de Ejecución

`app_main()` en `main.c` ejecuta cinco pasos en secuencia. Todos salvo la sincronización horaria (paso 3, que no es fatal) usan `ESP_ERROR_CHECK(...)`:

> **`ESP_ERROR_CHECK(x)`**: macro de ESP-IDF que evalúa `x` (un `esp_err_t`) y, si no es `ESP_OK`, imprime el error, el archivo y la línea, y **aborta**. Abortar provoca un reinicio del chip. En este firmware eso significa que cualquier falla en el arranque se "reintenta" reiniciando el dispositivo.

```text
app_main()
 ├─ 1. system_init()             NVS, servicio ISR, device_id, tópicos
 │     led_mgr_init()            LED de estado: parpadea cada 1 s hasta que haya WiFi
 ├─ 2. wifi_mgr_init()           arranca el WiFi (asíncrono)
 │     wifi_mgr_wait_connected(60 s)
 ├─ 3. time_mgr_init(15 s)       arranca SNTP y espera la primera sincronización (no fatal)
 ├─ 4. mqtt_mgr_init(device_id)  configura y arranca el cliente MQTT (asíncrono)
 │     mqtt_mgr_wait_connected(10 s)
 └─ 5. sensor_service_start()    crea la tarea / registra el callback del device
       (app_main retorna; el firmware sigue en las otras tareas)
```

### 5.1. `system_init()`: base del sistema e identidad

Definida en `system_mgr.c`. Se ejecuta primero porque WiFi y MQTT dependen de lo que prepara.

**a) NVS (Non-Volatile Storage).** Es una partición de la flash organizada como almacén clave-valor. El driver de WiFi la necesita para guardar su configuración y datos de calibración RF, así que debe estar lista antes de `esp_wifi_init()`.

- `nvs_flash_init()`: inicializa la partición NVS por defecto.
- Si devuelve `ESP_ERR_NVS_NO_FREE_PAGES` (partición llena) o `ESP_ERR_NVS_NEW_VERSION_FOUND` (formato de otra versión de ESP-IDF), se borra con `nvs_flash_erase()` y se reintenta.

**b) Servicio de ISR de GPIO.** Se instala una sola vez para todo el firmware, porque es un recurso global; cada device que necesite interrupciones solo agrega su handler por pin.

- `gpio_install_isr_service(int intr_alloc_flags)`: instala el servicio que despacha las interrupciones de GPIO a handlers individuales. Se llama con `0` (flags por defecto).

**c) Identidad del dispositivo (`s_device_id`).** Es siempre la MAC WiFi del chip en hexadecimal, en minúsculas y sin separadores (por ejemplo, `983dae529858`), que es única por fábrica y no requiere aprovisionamiento manual.

- `esp_read_mac(uint8_t *mac, esp_mac_type_t type)`: lee la MAC de 6 bytes; se usa `ESP_MAC_WIFI_STA`.

**d) Tópicos MQTT.** Se arman una sola vez con `snprintf` y se guardan en buffers estáticos (`s_telemetry_topic`, `s_command_topic`, `s_status_topic`), con el formato del [[contrato de mensajería|03-Contrato-de-Mensajeria-MQTT]]:

```text
<CONFIG_MQTT_TOPIC_PREFIX>/<CONFIG_DEVICE_TYPE>/<device_id>/<canal>
sensorhub/dht/983dae529858/telemetry
sensorhub/switch/983dae529858/command
sensorhub/pir/983dae529858/status
```

El resto del firmware obtiene estos valores con los getters `system_get_*()`, sin volver a construirlos.

### 5.2. `wifi_mgr_init()`: conexión WiFi

Definida en `wifi_mgr.c`. Configura el ESP32 como **estación** (STA, cliente de un router) y arranca la conexión. Retorna enseguida: la conexión real ocurre de forma **asíncrona**, guiada por eventos.

**Inicialización (en orden):**

| Llamada | Para qué |
| :--- | :--- |
| `xEventGroupCreate()` | Crea `wifi_event_group`, donde el bit `WIFI_CONNECTED_BIT` indica "conectado y con IP". |
| `esp_netif_init()` | Inicializa la capa de red (pila TCP/IP lwIP). |
| `esp_event_loop_create_default()` | Crea el **event loop por defecto** del sistema, por donde WiFi e IP publican sus eventos. |
| `esp_netif_create_default_wifi_sta()` | Crea la interfaz de red de la estación WiFi (cliente DHCP incluido). |
| `esp_wifi_init(&cfg)` | Inicializa el driver con `WIFI_INIT_CONFIG_DEFAULT()`, una macro con la configuración estándar de buffers y tareas. |
| `esp_event_handler_instance_register(...)` ×2 | Registra `wifi_event_handler` para todos los eventos `WIFI_EVENT` y para `IP_EVENT_STA_GOT_IP`. |
| `esp_wifi_set_mode(WIFI_MODE_STA)` | Modo estación. |
| `esp_wifi_set_config(WIFI_IF_STA, &wifi_config)` | Carga SSID y contraseña desde `secrets.h` (incluido por `app_config.h`). |
| `esp_wifi_start()` | Arranca el driver. Genera el evento `WIFI_EVENT_STA_START`. |
| `esp_wifi_set_max_tx_power(CONFIG_WIFI_MAX_TX_POWER)` | Solo si `CONFIG_WIFI_MAX_TX_POWER` no es `0`. Limita la potencia de transmisión (unidad: 0,25 dBm; `44` = 11 dBm). Algunas placas ESP32-C3 SuperMini clon, por su antena o su alimentación, no logran autenticar con la potencia máxima: el log muestra `Desconectado (reason=2)` (`WIFI_REASON_AUTH_EXPIRE`, el router no responde a la autenticación). Bajar la potencia suele resolverlo. |

> **`esp_event_handler_instance_register(event_base, event_id, event_handler, event_handler_arg, instance)`**
> - `event_base`: familia del evento (`WIFI_EVENT`, `IP_EVENT`).
> - `event_id`: evento concreto, o `ESP_EVENT_ANY_ID` para todos los de esa familia.
> - `event_handler`: función a llamar, con firma `void handler(void *arg, esp_event_base_t base, int32_t id, void *event_data)`.
> - `event_handler_arg`: puntero que se le pasa al handler como `arg` (acá `NULL`).
> - `instance`: salida opcional para poder desregistrarlo después (acá `NULL`).

**Flujo de eventos** (lo ejecuta la tarea del event loop, no `app_main`):

```text
esp_wifi_start()
     │
     ▼
WIFI_EVENT_STA_START ──────────► esp_wifi_connect()
                                       │
             ┌─────────────────────────┴───────────────────────┐
             ▼                                                 ▼
IP_EVENT_STA_GOT_IP                              WIFI_EVENT_STA_DISCONNECTED
  set WIFI_CONNECTED_BIT                           clear WIFI_CONNECTED_BIT
  "Conectado a WiFi y con IP"                      log del reason
                                                   esp_wifi_connect()  (reintenta)
```

Hay dos detalles importantes:

- Estar asociado al router no alcanza: el bit se setea recién con **`IP_EVENT_STA_GOT_IP`**, cuando DHCP asignó una IP. Sin IP no se puede abrir una conexión TCP al broker.
- Ante una desconexión, el handler reintenta **indefinidamente** y sin reiniciar el chip. El `reason` del evento (`wifi_event_sta_disconnected_t`) indica la causa (contraseña incorrecta, AP no encontrado, etc.) y queda en el log.

**`wifi_mgr_wait_connected(timeout_ticks)`** bloquea con `xEventGroupWaitBits()` hasta que se active `WIFI_CONNECTED_BIT` o venza el plazo; devuelve `ESP_OK` o `ESP_ERR_TIMEOUT`. Mismo patrón que `mqtt_mgr_wait_connected()`.

**De vuelta en `app_main`**, `wifi_mgr_wait_connected(pdMS_TO_TICKS(60000))` espera la IP. No hay sondeo: la tarea `main` queda bloqueada sin consumir CPU, lo que deja a las tareas de WiFi completar la conexión, y se despierta en cuanto llega `IP_EVENT_STA_GOT_IP`. Si pasa 1 minuto sin IP, devuelve `ESP_ERR_TIMEOUT` y el `ESP_ERROR_CHECK` **reinicia** el chip: si el router estaba apagado, el nodo simplemente vuelve a intentar desde cero; si el driver o la placa quedaron en un estado inconsistente, el reinicio lo recupera. Este timeout aplica solo al arranque: una vez conectado, las caídas de WiFi las maneja el handler reintentando sin reiniciar.

**LED de estado (`led_mgr`).** Sirve para conocer el estado de la placa sin el monitor serie. Se inicia justo después de `system_init()`, y `wifi_mgr` y `mqtt_mgr` le avisan los eventos:

| Estado | Patrón | Quién lo avisa |
| :--- | :--- | :--- |
| Sin WiFi (arrancando o tras una caída) | Parpadeo de 1 vez por segundo (500 ms encendido / 500 ms apagado) | `WIFI_EVENT_STA_DISCONNECTED` → `led_mgr_set_wifi_connected(false)` |
| Se conecta al WiFi (obtiene IP) | 3 parpadeos en ~1 s (150 ms encendido / 183 ms apagado) y queda apagado | `IP_EVENT_STA_GOT_IP` → `led_mgr_set_wifi_connected(true)` |
| Mensaje MQTT enviado o recibido | Destello corto de 50 ms | `mqtt_mgr_publish_with_flags()`, el `{"online":true}` y `MQTT_EVENT_DATA` → `led_mgr_notify_activity()` |

El pin y el nivel activo se definen por chip en `app_config.h` (`CONFIG_STATUS_LED_PIN`, `CONFIG_STATUS_LED_ACTIVE_LEVEL`). Los parpadeos los hace una tarea propia (`led_task`) que espera **notificaciones de tarea** (`xTaskNotify` / `xTaskNotifyWait`): así, quien avisa nunca se bloquea esperando al LED; en particular, el handler de eventos del WiFi y la tarea de MQTT. Sin WiFi, la espera tiene un timeout de 500 ms que marca el ritmo del parpadeo; con WiFi, la tarea duerme hasta el próximo evento.

El LED queda **deshabilitado** en dos casos: si el chip no tiene un LED simple definido (`GPIO_NUM_NC`; las placas S2/S3/C6/H2 traen un LED RGB direccionable) o si el nodo es un `switch` cuyo actuador usa el mismo pin (en el C3 SuperMini y el DevKit ESP32, el LED integrado es justamente el pin del switch por defecto). En ese caso el LED muestra el estado del switch y no el de la conexión.

### 5.3. `time_mgr_init()`: sincronización horaria (SNTP)

Definida en `time_mgr.c`. El ESP32 no tiene un reloj de tiempo real con batería: al arrancar su hora es 1970. Para que el campo `ts` de los payloads (regla 4 del [[contrato de mensajería|03-Contrato-de-Mensajeria-MQTT]]) sea confiable, el firmware sincroniza la hora por **SNTP** contra `CONFIG_NTP_SERVER` (`pool.ntp.org` por defecto, en `app_config.h`). Necesita IP, por eso va después del WiFi; y va antes de MQTT para que el primer `{"online":true}` ya salga con `ts`.

| Llamada | Para qué |
| :--- | :--- |
| `ESP_NETIF_SNTP_DEFAULT_CONFIG(server)` | Macro con la configuración por defecto de SNTP para un servidor. |
| `esp_netif_sntp_init(&config)` | Arranca el cliente SNTP. Queda corriendo en segundo plano y resincroniza periódicamente (cada 1 h, `CONFIG_LWIP_SNTP_UPDATE_DELAY` en `sdkconfig`). |
| `esp_netif_sntp_sync_wait(timeout)` | Bloquea hasta la primera sincronización o hasta el timeout (15 s). Devuelve `ESP_OK` o `ESP_ERR_TIMEOUT`. |

**No es fatal.** A diferencia del WiFi y MQTT, `app_main` no envuelve esta llamada en `ESP_ERROR_CHECK`: si no hay respuesta del servidor NTP, el nodo sigue funcionando y SNTP sigue reintentando en segundo plano.

**API para los devices:**

- `time_mgr_now_ms()`: hora actual en epoch de milisegundos (con `gettimeofday()`), o `0` si el reloj todavía no está sincronizado.
- `time_mgr_is_synced()`: considera sincronizado el reloj si marca una fecha posterior al 1/1/2024; antes de la primera sincronización marca 1970.

Cada device (y el `{"online":true}` de `mqtt_mgr`) agrega `ts` al payload **solo si** `time_mgr_now_ms()` devuelve un valor válido. Si no, lo omite y la regla de EMQX usa `now_timestamp()` por el `coalesce()`, el mismo respaldo que ya cubre al Last Will. Nunca se publica un `ts` de 1970.

### 5.4. `mqtt_mgr_init(client_id)`: cliente MQTT

Definida en `mqtt_mgr.c`. Recibe como `client_id` el `device_id`, así cada nodo tiene una identidad única ante el broker. Según el estándar MQTT, si se conecta un cliente con un `client_id` ya en uso, el broker desconecta al anterior; como `esp-mqtt` reconecta automáticamente, dos nodos con el mismo ID se expulsarían entre sí en bucle.

**a) Configuración: `esp_mqtt_client_config_t mqtt_cfg`.** Es la estructura con la que se configura el cliente de `esp-mqtt`. Campos usados:

| Campo | Valor | Significado |
| :--- | :--- | :--- |
| `broker.address.uri` | `CONFIG_BROKER_URI` | URI completa, por ejemplo `mqtts://<dominio-del-broker>:443` (configuración actual) o `mqtt://192.168.0.190:1883` (broker en la LAN, sin TLS). El esquema (`mqtt`, `mqtts`, `ws`, `wss`) define el transporte. Con `mqtts` el host tiene que ser el dominio y no una IP, porque el certificado del broker está emitido para ese nombre. |
| `credentials.client_id` | `device_id` | Identificador del cliente MQTT. |
| `credentials.username` / `credentials.authentication.password` | `CONFIG_MQTT_USERNAME/PASSWORD` | Usuario `esp` y su contraseña (de `secrets.h`). El código solo los carga si el usuario no está vacío, pero el broker exige credenciales, así que siempre tienen que estar. |
| `session.last_will.topic` | tópico `status` | Tópico del **Last Will and Testament** (LWT). |
| `session.last_will.msg` / `msg_len` | `{"online":false}` / `16` | Mensaje que el broker publicará en nombre del nodo si se desconecta sin avisar. |
| `session.last_will.qos` / `retain` | `1` / `1` | Entrega garantizada y retenida: quien se suscriba después ve que el nodo está offline. |
| `broker.verification.crt_bundle_attach` | `esp_crt_bundle_attach` | Solo con `MQTTS` o `WSS`: valida el certificado del broker contra el bundle de CAs raíz incluido en ESP-IDF (el reducido, ver 4.3). |

**b) Creación y arranque:**

| Llamada | Para qué |
| :--- | :--- |
| `xEventGroupCreate()` | Crea `s_mqtt_event_group`, con el bit `MQTT_CONNECTED_BIT`. Si ya existía, limpia el bit. |
| `esp_mqtt_client_init(&mqtt_cfg)` | Crea el cliente y devuelve un `esp_mqtt_client_handle_t` (o `NULL` si falla). |
| `esp_mqtt_client_register_event(client, ESP_EVENT_ANY_ID, mqtt_event_handler, NULL)` | Registra el handler para todos los eventos del cliente. Parámetros: cliente, evento (o todos), función, argumento para el handler. |
| `esp_mqtt_client_start(client)` | Crea la tarea interna de `esp-mqtt` y empieza a conectar. Retorna enseguida. |

**c) Eventos (`mqtt_event_handler`).** Se ejecuta en la tarea interna de `esp-mqtt`:

- **`MQTT_EVENT_CONNECTED`**:
  1. Marca `is_connected = true`.
  2. Publica `{"online":true,"ts":<epoch_ms>}` en el tópico `status`, con QoS 1 y retain, que reemplaza al LWT retenido de una caída anterior. El `ts` se omite si el reloj todavía no está sincronizado (ver 5.3).
  3. Si hay un tópico guardado en `s_subscribed_topic`, se vuelve a suscribir. Esto es lo que hace que el switch recupere su suscripción tras una reconexión.
  4. Setea `MQTT_CONNECTED_BIT`.
- **`MQTT_EVENT_DISCONNECTED`**: `is_connected = false` y limpia el bit. `esp-mqtt` reintenta solo.
- **`MQTT_EVENT_DATA`**: llegó un mensaje en un tópico suscrito. Se reenvía al callback registrado con `mqtt_mgr_set_on_message_callback()` (`s_msg_callback`).
- **`MQTT_EVENT_ERROR`**: se registra en el log el tipo de error.

**d) Espera de conexión.** De vuelta en `app_main`, `mqtt_mgr_wait_connected(pdMS_TO_TICKS(10000))` bloquea hasta que llegue `MQTT_EVENT_CONNECTED` o pasen 10 segundos. Si vence el plazo devuelve `ESP_ERR_TIMEOUT` y, por el `ESP_ERROR_CHECK`, el chip se **reinicia**. Es lo que pasa si la contraseña MQTT no coincide con la del broker: el broker rechaza el `CONNECT`, `esp-mqtt` registra un `MQTT_EVENT_ERROR` y el nodo se reinicia cada 10 segundos.

> **`xEventGroupWaitBits(xEventGroup, uxBitsToWaitFor, xClearOnExit, xWaitForAllBits, xTicksToWait)`**
> - `xEventGroup`: el event group (`s_mqtt_event_group`).
> - `uxBitsToWaitFor`: bits a esperar (`MQTT_CONNECTED_BIT`).
> - `xClearOnExit`: si es `pdTRUE`, borra los bits al salir. Acá `pdFALSE`, porque el bit representa un estado que otros pueden consultar.
> - `xWaitForAllBits`: `pdTRUE` espera todos los bits; `pdFALSE`, cualquiera.
> - `xTicksToWait`: tiempo máximo de espera.
> - Retorna el valor de los bits al salir; si el bit no está, fue por timeout.

**e) API de publicación y suscripción** que usan los devices:

| Función | Comportamiento |
| :--- | :--- |
| `mqtt_mgr_publish_with_flags(topic, data, qos, retain)` | Publica con QoS y retain explícitos. Devuelve `ESP_ERR_INVALID_STATE` si no hay conexión. No hay una variante con valores por defecto: cada device pasa los suyos, definidos en su header según el catálogo de la página 03 (Contrato de Mensajería MQTT). |
| `mqtt_mgr_subscribe(topic, qos)` | Guarda el tópico para re-suscribir en cada reconexión y, si hay conexión, se suscribe. |
| `mqtt_mgr_set_on_message_callback(cb)` | Registra la función que recibe los mensajes entrantes. Su tipo es `mqtt_msg_callback_t`: `void (*)(const char *topic, int topic_len, const char *data, int data_len)`. |
| `mqtt_mgr_is_connected()` | Devuelve el estado de conexión. |

Por debajo, todas usan:

> **`esp_mqtt_client_publish(client, topic, data, len, qos, retain)`**: con `len = 0` calcula la longitud con `strlen(data)`. Devuelve el `msg_id` del mensaje (`0` en QoS 0) o `-1` si falla.
>
> **`esp_mqtt_client_subscribe(client, topic, qos)`**: devuelve el `msg_id` de la suscripción o `-1` si falla.

### 5.5. `sensor_service_start()`: despacho del dispositivo

Definida en `sensor_service.c`. Compara `system_get_device_type()` con `"dht"`, `"pir"` y `"switch"` y llama al `*_device_start()` correspondiente. Si el tipo no existe devuelve `ESP_ERR_NOT_SUPPORTED`, y `app_main` aborta.

Este es el único punto que conoce todos los devices: agregar un sensor nuevo implica crear su módulo en `devices/`, agregarlo a `main/CMakeLists.txt` y sumar una rama acá.

Después de esta llamada, `app_main` retorna y el firmware queda funcionando sobre las tareas que se describen en la próxima sección.

---

## 6. Dispositivos

### 6.1. Crear una tarea: `xTaskCreate`

Los devices de sensado (DHT y PIR) crean su propia tarea en su función `*_device_start()`:

```c
BaseType_t ret = xTaskCreate(dht_task, "dht_task", 4096, NULL, 5, NULL);
return (ret == pdPASS) ? ESP_OK : ESP_FAIL;
```

> **`xTaskCreate(pvTaskCode, pcName, usStackDepth, pvParameters, uxPriority, pxCreatedTask)`**
> - `pvTaskCode`: función de la tarea, con firma `void tarea(void *pvParameters)`. No debe retornar: o tiene un bucle infinito o se elimina con `vTaskDelete(NULL)`.
> - `pcName`: nombre descriptivo, útil para depurar (aparece en logs y en las herramientas de análisis de tareas).
> - `usStackDepth`: tamaño de la pila. **En ESP-IDF se expresa en bytes** (en FreeRTOS estándar son *words*). `4096` alcanza para el manejo de JSON y logs con formato.
> - `pvParameters`: puntero que recibe la tarea como argumento (acá `NULL`).
> - `uxPriority`: prioridad. Más alto significa más prioritario; la tarea *idle* tiene 0. Se usa `5`, la misma prioridad que la tarea de `esp-mqtt` por defecto.
> - `pxCreatedTask`: salida opcional con el `TaskHandle_t` de la tarea creada (acá `NULL`).
> - Retorna `pdPASS` si la creó, o `errCOULD_NOT_ALLOCATE_REQUIRED_MEMORY` si no hubo memoria para la pila.

El retorno se traduce de `pdPASS` a `ESP_OK` para que `app_main` maneje este error con el mismo `ESP_ERROR_CHECK` que el resto.

### 6.2. Payloads JSON con cJSON

Los tres devices arman y leen JSON con **cJSON**, la librería incluida en ESP-IDF como componente `json`. El patrón para generar un payload es siempre el mismo:

```c
cJSON *root = cJSON_CreateObject();                 // {}
cJSON_AddNumberToObject(root, "temperature", 23.5); // {"temperature":23.5}
char *json_str = cJSON_PrintUnformatted(root);      // texto sin espacios (memoria dinámica)
mqtt_mgr_publish_with_flags(topic, json_str, qos, retain);
cJSON_free(json_str);                               // libera el texto
cJSON_Delete(root);                                 // libera el árbol completo
```

| Función | Qué hace |
| :--- | :--- |
| `cJSON_CreateObject()` | Crea un objeto JSON vacío. |
| `cJSON_AddNumberToObject(obj, name, double)` / `cJSON_AddBoolToObject(obj, name, bool)` / `cJSON_AddStringToObject(obj, name, str)` | Agregan un campo al objeto. |
| `cJSON_PrintUnformatted(obj)` | Serializa a texto compacto. Reserva memoria que hay que liberar con `cJSON_free()`. |
| `cJSON_Parse(text)` | Convierte texto en un árbol JSON. Devuelve `NULL` si el texto no es JSON válido. |
| `cJSON_GetObjectItem(obj, name)` | Busca un campo. Devuelve un puntero dentro del árbol: no se libera por separado. |
| `cJSON_IsString(item)` | Verifica el tipo de un campo. |
| `cJSON_Delete(obj)` | Libera el árbol y todos sus hijos. |

Liberar siempre ambas cosas (texto y árbol) es importante: estas funciones se ejecutan en bucle durante días, y una pérdida de memoria pequeña termina agotando el heap.

### 6.3. Sensor de temperatura y humedad: DHT11 / DHT22 (`dht_device.c`)

- **Patrón**: telemetría periódica, cada `CONFIG_SAMPLE_INTERVAL_MS` (10 s por defecto).
- **Librería**: `esp-idf-lib/dht`, declarada en `idf_component.yml`.
- **Payload**: `{"temperature":23.5,"humidity":46.0,"ts":1718000000000}` en el tópico `telemetry` (`ts` solo si la hora está sincronizada, ver 5.3).
- **MQTT**: QoS 1 y **retain** (`CONFIG_DHT_TELEMETRY_QOS` / `CONFIG_DHT_TELEMETRY_RETAIN` en `dht_device.h`), para que un nuevo suscriptor reciba la última lectura sin esperar el próximo ciclo.

**Configuración del pin.** Solo se llama a `gpio_set_pull_mode(CONFIG_DHT_PIN, GPIO_PULLUP_ONLY)`. El DHT usa un bus de **un solo cable** que debe reposar en nivel alto, por eso necesita pull-up. El resto (dirección del pin) lo maneja la librería en cada lectura: lo pone como salida *open-drain* para enviar el pulso de inicio y después como entrada para leer la respuesta.

**Flujo de `dht_task`:**

1. Elige el tipo de sensor según `CONFIG_SENSOR_TYPE`: `DHT_TYPE_DHT11`, o `DHT_TYPE_AM2301` para el DHT22 (la librería agrupa DHT21, DHT22, AM2302 y AM2321 bajo ese nombre).
2. Espera 1 s (`vTaskDelay`) para que el sensor se estabilice después del encendido.
3. En bucle:
   1. Lee el sensor con `dht_read_data()`, que entrega los valores en décimas como enteros.
   2. Los divide por `10.0` y arma el JSON.
   3. Publica si MQTT está conectado; si no, descarta la lectura y lo registra en el log.
   4. Libera la memoria y duerme `CONFIG_SAMPLE_INTERVAL_MS`.

> **`dht_read_data(dht_sensor_type_t sensor_type, gpio_num_t pin, int16_t *humidity, int16_t *temperature)`**
> - `sensor_type`: modelo del sensor (`DHT_TYPE_DHT11`, `DHT_TYPE_AM2301`, `DHT_TYPE_SI7021`).
> - `pin`: GPIO donde está conectada la línea de datos.
> - `humidity` / `temperature`: punteros de salida, en **décimas** de % y de °C (por ejemplo, `234` = 23,4 °C).
> - Retorna `ESP_OK` si la lectura fue válida (incluye verificación de checksum).

**Por qué enteros y no `float`.** El sensor transmite sus valores en décimas, y la librería también ofrece `dht_read_float_data()`, que solo los divide por 10 y devuelve un `float`. Pero `23.4` no tiene representación exacta en `float` (queda `23.3999996…`), y cJSON lo imprimiría con todos sus dígitos: `{"temperature":23.3999996185303}`. Leyendo el entero y dividiendo por `10.0` en `double`, cJSON imprime `23.4` sin necesidad de redondear ni truncar.

### 6.4. Sensor de movimiento: PIR (`pir_device.c`)

- **Patrón**: por eventos. Solo publica cuando cambia el estado, así no satura la red mientras no hay movimiento.
- **Payload**: `{"motion":true,"ts":...}` al detectar y `{"motion":false,"ts":...}` al cesar, en el tópico `telemetry` (`ts` solo si la hora está sincronizada, ver 5.3). Las reglas de EMQX agregan el valor numérico antes de guardar en InfluxDB.
- **MQTT**: QoS 1 y **sin retain** (`CONFIG_PIR_TELEMETRY_QOS` / `CONFIG_PIR_TELEMETRY_RETAIN` en `pir_device.h`), ver la justificación en la sección 6 de [[03. Contrato de Mensajería MQTT|03-Contrato-de-Mensajeria-MQTT]].

**Configuración del pin** con `gpio_config(&io_conf)`, que configura todo el pin en una sola llamada a partir de una estructura `gpio_config_t`:

| Campo | Valor | Por qué |
| :--- | :--- | :--- |
| `pin_bit_mask` | `1ULL << CONFIG_PIR_PIN` | Máscara de bits con los pines a configurar (puede ser más de uno). |
| `mode` | `GPIO_MODE_INPUT` | El ESP32 solo lee la salida del sensor. |
| `pull_down_en` / `pull_up_en` | El opuesto al nivel activo | Con `CONFIG_PIR_ACTIVE_LEVEL = 1` (lo habitual en HC-SR501 y AM312) se activa pull-down, para que el pin repose en 0 y no quede flotando. Con nivel activo 0, pull-up. |
| `intr_type` | `GPIO_INTR_ANYEDGE` | Genera una interrupción en el flanco de subida y en el de bajada, es decir, al empezar y al terminar la detección. |

**Interrupción y tarea.** El PIR no consulta el pin periódicamente (*polling*): la tarea duerme hasta que el hardware avisa que hubo un cambio.

```text
 Flanco en el GPIO
        │
        ▼
 pir_isr_handler()  ── vTaskNotifyGiveFromISR() ──►  pir_task (bloqueada en ulTaskNotifyTake)
   (contexto ISR)                                            │
                                                            ▼
                                             espera 200 ms sin flancos (antirrebote)
                                             lee el nivel con gpio_get_level()
                                             si cambió → publica {"motion": ...}
```

1. `pir_task` registra el handler con `gpio_isr_handler_add(CONFIG_PIR_PIN, pir_isr_handler, xTaskGetCurrentTaskHandle())`. Le pasa su propio *handle* como argumento para que la ISR sepa a qué tarea avisar.
2. En el primer ciclo lee el nivel sin esperar, para publicar el estado inicial al arrancar.
3. Después se bloquea en `ulTaskNotifyTake(pdTRUE, portMAX_DELAY)` sin consumir CPU.
4. Ante un flanco, la ISR la despierta. La tarea espera hasta que pasen `PIR_DEBOUNCE_MS` (200 ms) **sin ningún flanco nuevo**: repite `ulTaskNotifyTake(pdTRUE, pdMS_TO_TICKS(PIR_DEBOUNCE_MS))` mientras siga recibiendo notificaciones. Así, un pulso más corto que 200 ms (ruido de alimentación o del cableado) se ignora: al terminar la espera, el nivel volvió al estado anterior y no se publica nada. Los PIR comerciales mantienen su salida por segundos, por lo que un cambio real nunca dura tan poco.
5. Lee el pin y publica solo si el nivel difiere de `last_state`. Así, varios flancos de ruido producen una sola publicación.

La ISR hace lo mínimo indispensable porque se ejecuta interrumpiendo cualquier otra cosa: no puede bloquearse, ni loguear, ni publicar por MQTT. Toda la lógica queda en la tarea.

> **`gpio_isr_handler_add(gpio_num_t gpio_num, gpio_isr_t isr_handler, void *args)`**: asocia un handler a un pin. Requiere que el servicio de ISR esté instalado (se hace en `system_init()`). `args` se pasa al handler.
>
> **`vTaskNotifyGiveFromISR(TaskHandle_t xTaskToNotify, BaseType_t *pxHigherPriorityTaskWoken)`**: incrementa el contador de notificación de la tarea, despertándola si estaba esperando. La segunda variable indica si la tarea despertada tiene más prioridad que la interrumpida.
>
> **`portYIELD_FROM_ISR(xHigherPriorityTaskWoken)`**: si la tarea despertada es más prioritaria, el scheduler la ejecuta apenas termina la ISR en vez de esperar al próximo tick.
>
> **`ulTaskNotifyTake(BaseType_t xClearCountOnExit, TickType_t xTicksToWait)`**: espera una notificación. Con `xClearCountOnExit = pdTRUE` pone el contador en 0 al salir. `portMAX_DELAY` espera indefinidamente; `0` no espera (solo consume lo pendiente).
>
> **`IRAM_ATTR`**: ubica la función en la RAM interna en lugar de la flash, para que la ISR pueda ejecutarse incluso mientras el caché de la flash está deshabilitado (por ejemplo, durante una escritura en NVS).

### 6.5. Actuador: Switch (`switch_device.c`)

- **Patrón**: receptivo a comandos. Escucha el tópico `command` y confirma el estado aplicado en `telemetry`.
- **Comando**: `{"state":"on"}` o `{"state":"off"}`, en minúsculas. Cualquier otro valor de `state` se rechaza; los campos adicionales (como el `ts` que incluye el MCP) se ignoran.
- **Feedback**: `{"state":"on"|"off","ts":...}` (`ts` solo si la hora está sincronizada, ver 5.3) con QoS 1 y **retain** (`CONFIG_SWITCH_TELEMETRY_QOS` / `CONFIG_SWITCH_TELEMETRY_RETAIN`), para que cualquier cliente que se conecte después conozca el estado actual sin esperar un cambio.
- **Suscripción a comandos**: QoS 1 (`CONFIG_SWITCH_COMMAND_QOS`). Todas estas constantes están en `switch_device.h`.
- **Idempotencia**: aplicar `on` dos veces deja el mismo estado y repite el mismo feedback, por lo que los duplicados de QoS 1 no causan problemas.

A diferencia del DHT y el PIR, **no crea una tarea propia**: reacciona a mensajes MQTT.

**`switch_device_start()`:**

1. Configura el pin:
   - `gpio_reset_pin()` limpia cualquier configuración previa (pulls, función alternativa).
   - `gpio_set_direction(pin, GPIO_MODE_OUTPUT)` lo deja como salida *push-pull*: el ESP32 fija activamente el nivel.
   - `gpio_set_level(pin, !CONFIG_SWITCH_ACTIVE_LEVEL)` lo arranca en el nivel inactivo, es decir, apagado.
2. Registra `on_switch_command` con `mqtt_mgr_set_on_message_callback()`.
3. Se suscribe al tópico `command` con `mqtt_mgr_subscribe(cmd_topic, 1)`. El tópico queda guardado y se vuelve a suscribir solo en cada reconexión.

**`on_switch_command(topic, topic_len, data, data_len)`**, que se ejecuta en la tarea de `esp-mqtt` cada vez que llega un mensaje:

1. Copia `topic` y `data` a buffers locales terminados en `\0`, porque `esp-mqtt` los entrega como bytes con longitud, sin terminador.
2. Descarta el mensaje si el tópico no es exactamente el de comandos del dispositivo.
3. Parsea el JSON y valida que `state` exista, sea string y valga `"on"` u `"off"`.
4. Traduce el estado lógico al nivel físico según `CONFIG_SWITCH_ACTIVE_LEVEL` y lo aplica con `gpio_set_level()`. En el ESP32-C3 SuperMini, el LED integrado del GPIO 8 enciende con 0 (*active-low*).
5. Publica el feedback y libera los objetos cJSON.

> **`gpio_set_level(gpio_num_t gpio_num, uint32_t level)`**: fija el nivel de un pin de salida (0 o 1).
>
> **`gpio_get_level(gpio_num_t gpio_num)`**: lee el nivel de un pin de entrada.

---

## 7. Mapa de Pines

Los pines se definen en el `.h` de cada device y dependen del `TARGET` de compilación.

| Device | Macro | ESP32 | ESP32-C3 | Otros | Notas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| DHT | `CONFIG_DHT_PIN` | GPIO 4 | GPIO 3 | S2/S3: 4 · C6: 3 · H2: 2 | En el C3 se eligió un pin libre de JTAG. |
| PIR | `CONFIG_PIR_PIN` | GPIO 5 | GPIO 5 | GPIO 5 | Igual en todos los chips. |
| Switch | `CONFIG_SWITCH_PIN` | GPIO 2 | GPIO 8 | GPIO 2 | En el C3 SuperMini es el LED integrado (*active-low*); en el DevKit ESP32, *active-high*. |
| LED de estado | `CONFIG_STATUS_LED_PIN` (`app_config.h`) | GPIO 2 | GPIO 8 | Deshabilitado | Mismo LED integrado que el switch: en los nodos `switch` el LED de estado se deshabilita. |

---

## 8. Tareas en Ejecución

Una vez terminado el arranque, las tareas principales que quedan corriendo son:

| Tarea | Creada por | Qué hace en este firmware |
| :--- | :--- | :--- |
| `main` | ESP-IDF | Ejecuta `app_main()` y se elimina al terminar. |
| `sys_evt` | `esp_event_loop_create_default()` | Event loop por defecto: ejecuta `wifi_event_handler`. |
| `wifi`, `tiT` | Driver WiFi y pila lwIP | Radio y TCP/IP. |
| `mqtt_task` | `esp_mqtt_client_start()` | Conexión, keep-alive y reconexión MQTT. Ejecuta `mqtt_event_handler` y, por lo tanto, el callback del switch. |
| `dht_task` | `dht_device_start()` | Solo en builds `dht`. |
| `pir_task` | `pir_device_start()` | Solo en builds `pir`. |
| `led_task` | `led_mgr_init()` | Patrones del LED de estado. No existe si el LED está deshabilitado. |
| `IDLE` | FreeRTOS | Se ejecuta cuando ninguna otra tarea está lista. |

Como el callback del switch corre dentro de `mqtt_task`, no debe bloquearse por mucho tiempo: mientras se ejecuta, el cliente MQTT no procesa otros mensajes ni el keep-alive.

---

## 9. Ciclo de Vida y Registro de Disponibilidad (LWT)

El broker sabe en todo momento si un nodo está operativo, sin sondeos activos, gracias al **Last Will and Testament**:

```text
[Arranque ESP32]
       │
       ▼
mqtt_mgr_init(): esp_mqtt_client_config_t con
  session.last_will.topic  = "sensorhub/<tipo>/<id>/status"
  session.last_will.msg    = {"online":false}
  session.last_will.qos    = 1, retain = 1
       │
       ▼
esp_mqtt_client_start()
       │
       ▼
MQTT_EVENT_CONNECTED
  ├─► publica {"online":true} en .../status (QoS 1, retain)
  └─► re-suscribe a .../command si hay un tópico registrado (switch)
       │
       ▼
[Operación normal]
       │
       ├─► Corte de energía o caída de WiFi
       ▼
El broker deja de recibir el keep-alive y publica el LWT {"online":false}
en .../status, que EMQX lleva a InfluxDB
```

`esp-mqtt` usa un keep-alive de 120 s por defecto. El broker considera muerto al cliente tras 1,5 intervalos sin tráfico, así que el LWT puede tardar hasta unos 3 minutos en publicarse después de un corte.

---

## 10. Resiliencia y Reconexión Automática

1. **Reconexión WiFi**: `wifi_event_handler` llama a `esp_wifi_connect()` en cada `WIFI_EVENT_STA_DISCONNECTED`, de forma indefinida y sin reiniciar el chip.
2. **Reconexión MQTT**: `esp-mqtt` reintenta automáticamente a intervalo fijo (`reconnect_timeout_ms`, 10 s por defecto). Mientras no hay conexión, los devices descartan las publicaciones (`mqtt_mgr_publish_with_flags` devuelve `ESP_ERR_INVALID_STATE`).
3. **Re-suscripción en cada conexión**: la suscripción se repite dentro de `MQTT_EVENT_CONNECTED`. Como el broker EMQX es efímero, si se reinicia, todos los nodos restablecen sus canales de escucha sin intervención manual.
4. **Presencia actualizada en cada conexión**: `{"online":true}` se republica en cada `MQTT_EVENT_CONNECTED`, reemplazando el LWT retenido.
5. **Fallas en el arranque**: si algún paso de `app_main` falla (por ejemplo, el broker no responde en 10 s), `ESP_ERROR_CHECK` reinicia el chip y el arranque completo se repite.

---

## 11. Referencias

Documentación oficial de ESP-IDF v5.5.6 (las páginas están para ESP32-C3; el selector de la web permite cambiar de chip):

- **Arranque de la aplicación** (bootloader, `app_main`): [Application Startup Flow](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-guides/startup.html)
- **Sistema de build** (CMake, componentes): [Build System](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-guides/build-system.html)
- **Gestor de componentes** (`idf_component.yml`): [IDF Component Manager](https://docs.espressif.com/projects/idf-component-manager/en/latest/)
- **FreeRTOS en ESP-IDF**: [Overview](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/system/freertos.html) · [API de tareas, event groups y notificaciones](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/system/freertos_idf.html)
- **FreeRTOS** (kernel original): [freertos.org](https://www.freertos.org/)
- **Manejo de errores** (`esp_err_t`, `ESP_ERROR_CHECK`): [Error Handling](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-guides/error-handling.html)
- **Logging** (`ESP_LOGI`, `ESP_LOGW`, `ESP_LOGE`): [Logging Library](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/system/log.html)
- **NVS**: [Non-Volatile Storage Library](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/storage/nvs_flash.html)
- **MAC y utilidades del sistema** (`esp_read_mac`): [Miscellaneous System APIs](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/system/misc_system_api.html)
- **Event loop** (`esp_event`): [Event Loop Library](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/system/esp_event.html)
- **WiFi**: [Wi-Fi Driver (guía y eventos)](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-guides/wifi.html) · [API `esp_wifi`](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/network/esp_wifi.html) · [`esp_netif`](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/network/esp_netif.html)
- **MQTT** (`esp-mqtt`): [ESP-MQTT](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/protocols/mqtt.html)
- **TLS** (bundle de certificados): [ESP x509 Certificate Bundle](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/protocols/esp_crt_bundle.html)
- **GPIO** (configuración, interrupciones): [GPIO & RTC GPIO](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/peripherals/gpio.html)

Librerías externas:

- **cJSON**: [github.com/DaveGamble/cJSON](https://github.com/DaveGamble/cJSON)
- **esp-idf-lib/dht**: [Documentación](https://esp-idf-lib.github.io/dht/) · [Registro de componentes](https://components.espressif.com/components/esp-idf-lib/dht)
- **Imagen Docker de ESP-IDF**: [hub.docker.com/r/espressif/idf](https://hub.docker.com/r/espressif/idf)
