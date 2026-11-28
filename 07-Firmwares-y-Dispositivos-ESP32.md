# 07. Firmwares y Dispositivos ESP32

Este describe el firmware `Firmware/sensorHub`: de qué partes se compone, por qué está armado así y qué hace cada una, siguiendo el **orden en que se ejecuta** desde que el ESP32 se enciende hasta que queda publicando datos o escuchando comandos.

No pretende documentar cada función del código. Se explican las que son centrales para entender el flujo, con sus parámetros; para el resto, la sección [Referencias](#12-referencias) enlaza la documentación oficial de cada librería.

> Para la lista completa de variables configurables (WiFi, broker, pines, intervalos) ver el `README.md` del firmware en `Firmware/sensorHub/README.md`. Para compilar y flashear, ver `Firmware/utils/README.md`.

---

## 1. Entorno de Desarrollo y Hardware de Referencia

- **Framework**: ESP-IDF v5.5 (C sobre FreeRTOS). El build exige ESP-IDF 5.x: con otra versión falla en CMake y en compilación.
- **Toolchain**: imagen Docker oficial `espressif/idf:v5.5.6`, usada por los scripts de `Firmware/utils/`.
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
| **Task** | Función con su propia pila que el scheduler ejecuta de forma concurrente. Normalmente contiene un bucle infinito. | `dht_task`, `pir_task`, `led_task`, `button_task` |
| **Tick** | Unidad de tiempo del scheduler. `pdMS_TO_TICKS(ms)` convierte milisegundos a ticks. | Todos los `vTaskDelay` |
| **`vTaskDelay(ticks)`** | Bloquea la tarea actual durante `ticks`, liberando la CPU. | Devices |
| **Event Group** | Conjunto de bits (flags) que una tarea puede setear y otra esperar. Sirve para señalizar estados como "WiFi conectado". | `wifi_mgr.c`, `mqtt_mgr.c` |
| **Task Notification** | Mecanismo liviano para que una ISR u otra tarea "despierte" a una tarea concreta. | `pir_device.c`, `button_mgr.c`, `led_mgr.c` |
| **ISR** | *Interrupt Service Routine*: función que el hardware ejecuta ante un evento (por ejemplo, un flanco en un GPIO). Debe ser muy corta. | `pir_device.c`, `button_mgr.c` |
| **Sección crítica** (`taskENTER_CRITICAL` / `taskEXIT_CRITICAL`) | Bloque que ninguna otra tarea ni interrupción puede interrumpir; protege variables que leen y escriben varias tareas. | `led_mgr.c` (modo del LED) |
| **`BaseType_t`, `pdPASS`, `pdTRUE`, `pdFALSE`** | Tipo entero nativo del puerto y macros de resultado de FreeRTOS (`pdPASS` = `pdTRUE` = 1). | Retornos de `xTaskCreate` |

---

## 3. Mapa del Proyecto

El código sigue el principio de responsabilidad única: `main.c` solo orquesta, cada `*_mgr` encapsula un subsistema y cada device encapsula un periférico.

> **¿Qué significa `mgr`?** Es la abreviatura de **manager** (gestor). Un `*_mgr` es un módulo que es dueño de un subsistema (sistema, WiFi o MQTT), lo inicializa y expone una API mínima para que el resto del firmware lo use sin conocer sus detalles.

```text
Firmware/sensorHub/
├── CMakeLists.txt             # Proyecto ESP-IDF; propaga DEVICE_TYPE al build
├── sdkconfig.defaults         # Opciones de Kconfig del proyecto: particiones, bundle de CAs y Bluetooth (ver 4.3)
└── main/
    ├── CMakeLists.txt         # Fuentes, dependencias y chequeo de versión de ESP-IDF
    ├── idf_component.yml      # Dependencias externas (esp-idf-lib/dht)
    ├── app_config.h           # Configuración global: broker, protocolo, tópicos, usuario MQTT, provisioning, pines de LED y botón
    ├── secrets.h.example      # Plantilla de credenciales (contraseña MQTT)
    ├── secrets.h              # Credenciales reales: ignorado por Git, se crea desde el .example
    ├── main.c                 # Punto de entrada: app_main()
    ├── system_mgr.h / .c      # NVS, servicio de ISR de GPIO, identidad y tópicos
    ├── wifi_mgr.h / .c        # Conexión WiFi en modo estación con reconexión automática
    ├── prov_mgr.h / .c        # Provisioning WiFi por BLE (sin credenciales guardadas)
    ├── button_mgr.h / .c      # Botón de reset: mantenerlo 5 s borra las credenciales WiFi
    ├── time_mgr.h / .c        # Sincronización horaria por SNTP (campo "ts" de los payloads)
    ├── led_mgr.h / .c         # LED de estado: modos INICIANDO, ESPERANDO_ACCION, EXITO y NORMAL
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
| `app_config.h` | Parámetros globales, independientes del sensor. | Incluye `secrets.h`; `CONFIG_WIFI_MAX_TX_POWER`, `CONFIG_SELECTED_PROTOCOL`, `CONFIG_BROKER_URI` (se arma con el protocolo y el host), `CONFIG_MQTT_USERNAME`, `CONFIG_MQTT_TOPIC_PREFIX`, `CONFIG_NTP_SERVER`, `CONFIG_PROV_BLE_NAME_PREFIX` y `CONFIG_PROV_POP` (provisioning), `CONFIG_STATUS_LED_PIN/ACTIVE_LEVEL` y `CONFIG_RESET_BUTTON_PIN/ACTIVE_LEVEL/HOLD_MS` (por chip). Verifica que el build haya definido `CONFIG_DEVICE_TYPE`. |
| `secrets.h` | Credenciales, fuera del control de versiones. | `CONFIG_MQTT_PASSWORD`. Se crea copiando `secrets.h.example`; si falta, `app_config.h` corta la compilación con un `#error`. Las credenciales WiFi no se compilan: se cargan por BLE (sección 11). |
| `main.c` | Orquestador del arranque. | `app_main()`, `restart_on_failure()` (privada). |
| `system_mgr.c` | Inicialización base del sistema e identidad. | `system_init()`, `system_get_device_id()`, `system_get_telemetry_topic()`, `system_get_command_topic()`, `system_get_status_topic()`. |
| `wifi_mgr.c` | Conexión WiFi STA. | `wifi_mgr_init()`, `wifi_mgr_connect()`, `wifi_mgr_wait_connected()`, `wifi_mgr_erase_credentials()`, `wifi_mgr_apply_tx_power()`, `wifi_event_handler()` (privado). |
| `prov_mgr.c` | Provisioning WiFi por BLE. | `prov_mgr_run()`, `prov_event_handler()` (privado). |
| `button_mgr.c` | Botón de reset de credenciales. | `button_mgr_init()`, `button_mgr_is_held()`, `button_isr()` y `button_task()` (privadas). |
| `time_mgr.c` | Hora real por SNTP. | `time_mgr_init()`, `time_mgr_is_synced()`, `time_mgr_now_ms()`. |
| `led_mgr.h` / `led_mgr.c` | LED de estado. El `.h` define los modos (`led_mode_t`) y sus tiempos (`CONFIG_LED_*`). | `led_mgr_init()`, `led_mgr_set_mode()`, `led_mgr_set_override()`, `led_mgr_clear_override()`, `led_mgr_notify_activity()`, `led_task()` (privada). |
| `mqtt_mgr.c` | Cliente MQTT y presencia (LWT). | `mqtt_mgr_init()`, `mqtt_mgr_wait_connected()`, `mqtt_mgr_publish_with_flags()`, `mqtt_mgr_subscribe()`, `mqtt_mgr_set_on_message_callback()`, `mqtt_mgr_set_on_connect_callback()`, `mqtt_event_handler()` (privado). |
| `sensor_service.c` | Despacha al device correcto. | `sensor_service_start()`. |
| `devices/*.h` | Configuración de hardware y MQTT de cada device. | Pines por `TARGET` (`CONFIG_DHT_PIN`, `CONFIG_PIR_PIN`, `CONFIG_SWITCH_PIN`), niveles activos, intervalo de muestreo, QoS y retain de sus canales (`CONFIG_<DEVICE>_TELEMETRY_QOS/RETAIN`, `CONFIG_SWITCH_COMMAND_QOS`). |
| `devices/*.c` | Lógica de cada device. | `dht_device_start()`, `pir_device_start()`, `switch_device_start()` y sus tareas o callbacks. |

---

## 4. Antes de `app_main`: compilación y arranque

### 4.1. Un firmware, varios dispositivos

El tipo de dispositivo se fija al compilar:

```bash
idf.py -DDEVICE_TYPE=pir build      # o DEVICE_TYPE=pir en el .env de Firmware/utils
```

1. El `CMakeLists.txt` raíz recibe `DEVICE_TYPE` y lo pasa como variable de entorno.
2. `main/CMakeLists.txt` lo convierte en la macro de C `CONFIG_DEVICE_TYPE="pir"` con `target_compile_definitions`.
3. No hay valor por defecto: si el build no define `DEVICE_TYPE`, `app_config.h` corta la compilación con un `#error`. Así no se puede flashear un tipo por descuido. Los servicios `flasher` y `build` de `Firmware/utils` hacen el mismo chequeo antes de compilar.

Los tres devices se compilan siempre; `CONFIG_DEVICE_TYPE` solo decide cuál se **arranca** (ver sección 5.5). Los pines dependen del chip (`TARGET`), que ESP-IDF expone como `CONFIG_IDF_TARGET_ESP32C3`, `CONFIG_IDF_TARGET_ESP32`, etc.

### 4.2. Qué pasa al encender el microcontrolador

`main.c` no tiene una función `main()`: el punto de entrada de una aplicación ESP-IDF es **`app_main()`**, por convención del framework.

1. El **bootloader** de primera etapa (en ROM) carga el bootloader de segunda etapa desde la flash.
2. El bootloader de segunda etapa carga la aplicación y le pasa el control.
3. El código de arranque de ESP-IDF inicializa memoria, relojes y periféricos básicos, y arranca el **scheduler de FreeRTOS**.
4. ESP-IDF crea una tarea llamada `main` que ejecuta `app_main()`.
5. Cuando `app_main()` retorna, esa tarea se elimina, pero el scheduler y el resto de las tareas siguen ejecutándose. Por eso `app_main` del proyecto no termina en un `while(1)`.

### 4.3. Credenciales y opciones de compilación

**Credenciales (`secrets.h`).** La contraseña MQTT vive en `main/secrets.h`, que Git ignora y que `app_config.h` incluye; en el repositorio solo se versiona `secrets.h.example`, con marcadores. Antes de compilar por primera vez:

```bash
cp main/secrets.h.example main/secrets.h   # y completar la contraseña MQTT
```

El SSID y la contraseña del WiFi ya no se compilan: se cargan en cada equipo por Bluetooth con el provisioning (sección 11) y los guarda el driver WiFi en NVS. Así un mismo binario sirve para cualquier red.

El usuario MQTT (`CONFIG_MQTT_USERNAME`, `"esp"`) no es secreto y queda en `app_config.h`. Usuario y contraseña son los mismos para todos los dispositivos (por simplicidad de los fines demostrativos del proyecto, en produccion cada esp podria tener su contraseña), y el broker solo le permite a ese usuario publicar en `telemetry` y `status` (ver [[04. Infraestructura y Pipeline|04-Infraestructura-y-Pipeline-EMQX-InfluxDB]], secciones 2.1 y 2.2).

**Opciones de Kconfig (`sdkconfig.defaults`).** El proyecto fija solo las opciones que difieren del default de ESP-IDF. Las dos primeras surgen de usar MQTTS, que suma TLS y el bundle de CAs al binario; el resto, del provisioning por BLE (sección 11). La columna *Referencia* indica de dónde sale cada valor: la documentación de ESP-IDF, el ejemplo oficial de provisioning o, cuando no hay una recomendación oficial, una decisión del proyecto. La descripción de cada opción está en la [referencia de Kconfig](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/kconfig-reference.html).

| Opción | Qué hace | Por qué en este proyecto | Referencia |
| :--- | :--- | :--- | :--- |
| [`CONFIG_PARTITION_TABLE_SINGLE_APP_LARGE=y`](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/kconfig-reference.html#config-partition-table-type) | Usa la tabla de particiones predefinida *Single factory app (large), no OTA*: una sola aplicación, con una partición más grande que la de la tabla por defecto. | Con TLS y el bundle de CAs el binario no entraba en la partición por defecto, o lo hacía sin margen para crecer. Como indica la documentación, esta tabla **no admite actualizaciones OTA**; el proyecto no las usa. | [Partition Tables](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-guides/partition-tables.html) |
| [`CONFIG_MBEDTLS_CERTIFICATE_BUNDLE_DEFAULT_CMN=y`](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/kconfig-reference.html#config-mbedtls-default-certificate-bundle) | Incluye en el binario solo las CAs raíz más usadas, en lugar del bundle completo de Mozilla. | Ocupa bastante menos y sigue incluyendo ISRG Root X1, la raíz de Let's Encrypt contra la que se valida el certificado del broker. | [ESP x509 Certificate Bundle](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/protocols/esp_crt_bundle.html) |
| [`CONFIG_BT_ENABLED=y`](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/kconfig-reference.html#config-bt-enabled) | Habilita Bluetooth. | El provisioning usa BLE como transporte. | [ejemplo `wifi_prov_mgr`](https://github.com/espressif/esp-idf/tree/v5.5.6/examples/provisioning/wifi_prov_mgr) |
| [`CONFIG_BT_NIMBLE_ENABLED=y`](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/kconfig-reference.html#config-bt-host) | Elige **NimBLE** como *host* de Bluetooth (la otra opción es Bluedroid). | NimBLE solo soporta BLE, que es lo único que se usa, y requiere menos heap y flash que Bluedroid. | [ejemplo `wifi_prov_mgr`](https://github.com/espressif/esp-idf/tree/v5.5.6/examples/provisioning/wifi_prov_mgr) · [Bluetooth LE Overview, sección *Hosts*](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-guides/ble/overview.html) |
| [`CONFIG_BTDM_CTRL_MODE_BLE_ONLY=y`](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32/api-reference/kconfig-reference.html#config-btdm-ctrl-mode) | Solo existe en el ESP32 clásico, cuyo controlador soporta Bluetooth clásico y BLE: lo deja solo en modo BLE. En los demás chips se ignora. | No se usa Bluetooth clásico. | [ejemplo `wifi_prov_mgr`](https://github.com/espressif/esp-idf/tree/v5.5.6/examples/provisioning/wifi_prov_mgr) |
| [`CONFIG_BT_NIMBLE_MAX_CONNECTIONS=1`](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/kconfig-reference.html#config-bt-nimble-max-connections) | Cantidad máxima de conexiones BLE simultáneas del host. | La única conexión es la de la app durante el provisioning. | [Minimizing Binary Size, sección *Bluetooth NimBLE*](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-guides/performance/size.html) |
| [`CONFIG_BTDM_CTRL_BLE_MAX_CONN=1`](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32/api-reference/kconfig-reference.html#config-btdm-ctrl-ble-max-conn) | Lo mismo, en el controlador del ESP32 clásico. En los demás chips se ignora. | La ayuda de `CONFIG_BT_NIMBLE_MAX_CONNECTIONS` indica que en el ESP32 se configuren juntas. | [Minimizing Binary Size, sección *Bluetooth NimBLE*](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-guides/performance/size.html) |
| [`CONFIG_BT_NIMBLE_ROLE_CENTRAL=n`](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/kconfig-reference.html#config-bt-nimble-role-central) | Quita el rol *central* (iniciar conexiones hacia otros dispositivos). | El ESP nunca se conecta a otro dispositivo: es la app la que se conecta a él. | [Minimizing Binary Size, sección *Bluetooth NimBLE*](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-guides/performance/size.html) |
| [`CONFIG_BT_NIMBLE_ROLE_OBSERVER=n`](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/kconfig-reference.html#config-bt-nimble-role-observer) | Quita el rol *observer* (escanear anuncios de otros dispositivos). | El ESP solo anuncia; no escanea dispositivos BLE. | [Minimizing Binary Size, sección *Bluetooth NimBLE*](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-guides/performance/size.html) |
| [`CONFIG_BT_NIMBLE_LOG_LEVEL_WARNING=y`](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/kconfig-reference.html#config-bt-nimble-log-level) | Baja los logs de NimBLE a advertencias y errores. | Menos texto en el binario y en el monitor serie. | [Minimizing Binary Size, sección *Bluetooth NimBLE*](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-guides/performance/size.html) |
| [`CONFIG_BT_NIMBLE_SECURITY_ENABLE=n`](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/kconfig-reference.html#config-bt-nimble-security-enable) | Quita el *Security Manager* de NimBLE (pairing y bonding BLE). | Decisión del proyecto. La sesión ya la cifra la capa de provisioning (Security 1 con la PoP); `protocomm` solo pediría pairing con `CONFIG_WIFI_PROV_BLE_FORCE_ENCRYPTION`, que está desactivado por defecto. Si la app no lograra conectarse, es la primera opción a revertir. | Propia · [README del ejemplo `wifi_prov_mgr`](https://github.com/espressif/esp-idf/blob/v5.5.6/examples/provisioning/wifi_prov_mgr/README.md) (sobre `FORCE_ENCRYPTION`) |
| [`CONFIG_BT_NIMBLE_50_FEATURE_SUPPORT=n`](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/kconfig-reference.html#config-bt-nimble-50-feature-support) | Quita las funciones de BLE 5 (PHY de 2M y *coded*, advertising extendido). | Decisión del proyecto: el provisioning funciona con BLE 4.2 (advertising legacy), lo que además mantiene la compatibilidad con celulares más viejos. | Propia |

ESP-IDF genera el `sdkconfig` a partir de `sdkconfig.defaults` **solo cuando no existe** (o al cambiar el target): `fullclean` no lo borra. Después de modificar `sdkconfig.defaults` hay que borrar `sdkconfig` para que se apliquen los cambios. Por ejemplo, un `sdkconfig` generado antes del provisioning no tiene Bluetooth: `prov_mgr.c` lo detecta y corta la compilación con un `#error` que lo explica, en lugar de fallar en el linker.

---

## 5. Recorrido en Orden de Ejecución

`app_main()` en `main.c` ejecuta cinco pasos en secuencia. Las inicializaciones usan `ESP_ERROR_CHECK(...)`; las esperas de conexión de WiFi y MQTT, `restart_on_failure()`; la sincronización horaria (paso 3) no es fatal:

> **`ESP_ERROR_CHECK(x)`**: macro de ESP-IDF que evalúa `x` (un `esp_err_t`) y, si no es `ESP_OK`, imprime el error, el archivo y la línea, y **aborta**. Abortar provoca un reinicio del chip. En este firmware eso significa que cualquier falla en el arranque se "reintenta" reiniciando el dispositivo.
>
> **`restart_on_failure(reason)`**: función privada de `main.c` que registra el motivo y reinicia con `esp_restart()`. A diferencia de `ESP_ERROR_CHECK`, antes de reiniciar espera mientras el botón de reset esté presionado (`button_mgr_is_held()`), para que un timeout no corte el borrado de credenciales (ver 11.4).

```text
app_main()
 ├─ 1. system_init()             NVS, servicio ISR, device_id, tópicos
 │     led_mgr_init()            LED de estado (modo INICIANDO)
 │     button_mgr_init()         botón de reset de credenciales (por interrupción)
 ├─ 2. wifi_mgr_init()           pila de red y driver WiFi, sin arrancarlo
 │     prov_mgr_run()            sin credenciales: provisioning BLE y reinicio (no retorna)
 │     wifi_mgr_connect()        arranca el WiFi en modo STA (asíncrono)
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

### 5.2. WiFi: `wifi_mgr_init()`, provisioning y `wifi_mgr_connect()`

Definidas en `wifi_mgr.c`. Configuran el ESP32 como **estación** (STA, cliente de un router). La inicialización y la conexión están separadas porque en el medio puede correr el provisioning:

1. **`wifi_mgr_init()`** prepara la pila de red y el driver WiFi, sin arrancarlo.
2. **`prov_mgr_run()`** (`prov_mgr.c`) se fija si hay credenciales guardadas. Si no las hay, corre el provisioning por BLE y al terminar reinicia el chip, así que no retorna. Si las hay, libera la memoria del stack Bluetooth (no se usa en ejecución normal) y retorna. El detalle está en la sección 11.
3. **`wifi_mgr_connect()`** arranca el WiFi y la conexión. Retorna enseguida: la conexión real ocurre de forma **asíncrona**, guiada por eventos.

**`wifi_mgr_init()`:**

| Llamada | Para qué |
| :--- | :--- |
| `xEventGroupCreate()` | Crea `wifi_event_group`, donde el bit `WIFI_CONNECTED_BIT` indica "conectado y con IP". |
| `esp_netif_init()` | Inicializa la capa de red (pila TCP/IP lwIP). |
| `esp_event_loop_create_default()` | Crea el **event loop por defecto** del sistema, por donde WiFi, IP y el provisioning publican sus eventos. |
| `esp_netif_create_default_wifi_sta()` | Crea la interfaz de red de la estación WiFi (cliente DHCP incluido). |
| `esp_wifi_init(&cfg)` | Inicializa el driver con `WIFI_INIT_CONFIG_DEFAULT()`, una macro con la configuración estándar de buffers y tareas. El driver carga de NVS la configuración guardada, incluidos el SSID y la contraseña que dejó el provisioning. |

**`wifi_mgr_connect()`:**

| Llamada | Para qué |
| :--- | :--- |
| `esp_event_handler_instance_register(...)` ×2 | Registra `wifi_event_handler` para todos los eventos `WIFI_EVENT` y para `IP_EVENT_STA_GOT_IP`. Se registra recién acá, y no en `wifi_mgr_init()`, para que no reaccione a los eventos del WiFi durante el provisioning. |
| `led_mgr_set_mode(LED_MODE_INICIANDO)` | LED en parpadeo lento mientras conecta. |
| `esp_wifi_set_mode(WIFI_MODE_STA)` | Modo estación. No hace falta `esp_wifi_set_config()`: el SSID y la contraseña ya están cargados desde NVS. |
| `esp_wifi_start()` | Arranca el driver. Genera el evento `WIFI_EVENT_STA_START`. |
| `wifi_mgr_apply_tx_power()` → `esp_wifi_set_max_tx_power(CONFIG_WIFI_MAX_TX_POWER)` | Solo si `CONFIG_WIFI_MAX_TX_POWER` no es `0`. Limita la potencia de transmisión (unidad: 0,25 dBm; `44` = 11 dBm). Algunas placas ESP32-C3 SuperMini clon, por su antena o su alimentación, no logran autenticar con la potencia máxima: el log muestra `Desconectado (reason=2)` (`WIFI_REASON_AUTH_EXPIRE`, el router no responde a la autenticación). Bajar la potencia suele resolverlo. |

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
  LED → EXITO                                      LED → INICIANDO
  "Conectado a WiFi y con IP"                      log del reason
                                                   esp_wifi_connect()  (reintenta)
```

Hay dos detalles importantes:

- Estar asociado al router no alcanza: el bit se setea recién con **`IP_EVENT_STA_GOT_IP`**, cuando DHCP asignó una IP. Sin IP no se puede abrir una conexión TCP al broker.
- Ante una desconexión, el handler reintenta **indefinidamente** y sin reiniciar el chip. El `reason` del evento (`wifi_event_sta_disconnected_t`) indica la causa (contraseña incorrecta, AP no encontrado, etc.) y queda en el log.

**`wifi_mgr_wait_connected(timeout_ticks)`** bloquea con `xEventGroupWaitBits()` hasta que se active `WIFI_CONNECTED_BIT` o venza el plazo; devuelve `ESP_OK` o `ESP_ERR_TIMEOUT`. Mismo patrón que `mqtt_mgr_wait_connected()`.

**De vuelta en `app_main`**, `wifi_mgr_wait_connected(pdMS_TO_TICKS(60000))` espera la IP. No hay sondeo: la tarea `main` queda bloqueada sin consumir CPU, lo que deja a las tareas de WiFi completar la conexión, y se despierta en cuanto llega `IP_EVENT_STA_GOT_IP`. Si pasa 1 minuto sin IP, devuelve `ESP_ERR_TIMEOUT` y `restart_on_failure()` **reinicia** el chip: si el router estaba apagado, el nodo simplemente vuelve a intentar desde cero; si el driver o la placa quedaron en un estado inconsistente, el reinicio lo recupera. Este timeout aplica solo al arranque: una vez conectado, las caídas de WiFi las maneja el handler reintentando sin reiniciar.

**LED de estado y botón de reset.** El LED muestra en qué etapa está la conexión sin necesidad del monitor serie: parpadeo lento mientras conecta (`INICIANDO`), tres pulsos rápidos al obtener IP (`EXITO`) y después apagado con un destello por cada mensaje MQTT (`NORMAL`). El botón BOOT, mantenido 5 s, borra las credenciales y vuelve al provisioning. Los dos se describen en la sección 11.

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
| `broker.address.uri` | `CONFIG_BROKER_URI` | URI completa, por ejemplo `mqtts://<hostname-del-broker>:10000` (configuración actual: el hostname de Tailscale Funnel, `sensorhub.tailf54415.ts.net`, puerto 10000) o `mqtt://192.168.0.190:1883` (broker en la LAN, sin TLS). El esquema (`mqtt`, `mqtts`, `ws`, `wss`) define el transporte. Con `mqtts` el host tiene que ser el hostname y no una IP, porque el certificado del broker está emitido para ese nombre. |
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
  3. Si hay un callback de conexión registrado con `mqtt_mgr_set_on_connect_callback()`, lo invoca (el switch lo usa para republicar su estado actual retenido tras una reconexión o reinicio del broker).
  4. Si hay un tópico guardado en `s_subscribed_topic`, se vuelve a suscribir. Esto es lo que hace que el switch recupere su suscripción tras una reconexión.
  5. Setea `MQTT_CONNECTED_BIT`.
- **`MQTT_EVENT_DISCONNECTED`**: `is_connected = false` y limpia el bit. `esp-mqtt` reintenta solo.
- **`MQTT_EVENT_DATA`**: llegó un mensaje en un tópico suscrito. Se reenvía al callback registrado con `mqtt_mgr_set_on_message_callback()` (`s_msg_callback`).
- **`MQTT_EVENT_ERROR`**: se registra en el log el tipo de error.

**d) Espera de conexión.** De vuelta en `app_main`, `mqtt_mgr_wait_connected(pdMS_TO_TICKS(10000))` bloquea hasta que llegue `MQTT_EVENT_CONNECTED` o pasen 10 segundos. Si vence el plazo devuelve `ESP_ERR_TIMEOUT` y `restart_on_failure()` **reinicia** el chip. Es lo que pasa si la contraseña MQTT no coincide con la del broker: el broker rechaza el `CONNECT`, `esp-mqtt` registra un `MQTT_EVENT_ERROR` y el nodo se reinicia cada 10 segundos.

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
| `mqtt_mgr_set_on_connect_callback(cb)` | Registra la función invocada en cada `MQTT_EVENT_CONNECTED` (útil para que el actuador republique su estado actual al reconectarse). Su tipo es `mqtt_connect_callback_t`: `void (*)(void)`. |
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
- **Estado inicial y reconexión**: al arrancar fija la salida en nivel inactivo (`off`) y publica inmediatamente `{"state":"off","ts":...}` retenido en `telemetry` antes de suscribirse a `command`, para que el broker e InfluxDB reflejen el estado real tras un reinicio. Además mantiene el estado lógico en memoria (`s_current_state`) y registra un callback de conexión en `mqtt_mgr` (`on_mqtt_connected`) para republicar el estado actual ante reconexiones o reinicios del broker.
- **Suscripción a comandos**: QoS 1 (`CONFIG_SWITCH_COMMAND_QOS`). Todas estas constantes están en `switch_device.h`.
- **Idempotencia**: aplicar `on` dos veces deja el mismo estado y repite el mismo feedback, por lo que los duplicados de QoS 1 no causan problemas.

A diferencia del DHT y el PIR, **no crea una tarea propia**: reacciona a mensajes MQTT.

**`switch_device_start()`:**

1. Configura el pin:
   - `gpio_reset_pin()` limpia cualquier configuración previa (pulls, función alternativa).
   - `gpio_set_direction(pin, GPIO_MODE_OUTPUT)` lo deja como salida *push-pull*: el ESP32 fija activamente el nivel.
   - `gpio_set_level(pin, !CONFIG_SWITCH_ACTIVE_LEVEL)` lo arranca en el nivel inactivo, es decir, apagado (`s_current_state = false`).
2. Publica el estado inicial (`"off"`) en `telemetry` con `publish_switch_state(false)` (QoS 1 y retain) antes de suscribirse a `command`.
3. Registra `on_switch_command` con `mqtt_mgr_set_on_message_callback()` y `on_mqtt_connected` con `mqtt_mgr_set_on_connect_callback()`.
4. Se suscribe al tópico `command` con `mqtt_mgr_subscribe(cmd_topic, 1)`. El tópico queda guardado y se vuelve a suscribir solo en cada reconexión.

**`on_switch_command(topic, topic_len, data, data_len)`**, que se ejecuta en la tarea de `esp-mqtt` cada vez que llega un mensaje:

1. Copia `topic` y `data` a buffers locales terminados en `\0`, porque `esp-mqtt` los entrega como bytes con longitud, sin terminador.
2. Descarta el mensaje si el tópico no es exactamente el de comandos del dispositivo.
3. Parsea el JSON y valida que `state` exista, sea string y valga `"on"` u `"off"`.
4. Traduce el estado lógico al nivel físico según `CONFIG_SWITCH_ACTIVE_LEVEL`, lo aplica con `gpio_set_level()` y actualiza `s_current_state`. En el ESP32-C3 SuperMini, el LED integrado del GPIO 8 enciende con 0 (*active-low*).
5. Publica el feedback mediante `publish_switch_state()` y libera el JSON del comando.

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
| Switch | `CONFIG_SWITCH_PIN` | GPIO 13 | GPIO 8 | GPIO 2 | En el C3 SuperMini es el LED integrado. Nivel activo por defecto: 0 (*active-low*) en todos los chips (`CONFIG_SWITCH_ACTIVE_LEVEL`). |
| LED de estado | `CONFIG_STATUS_LED_PIN` (`app_config.h`) | GPIO 2 | GPIO 8 | Deshabilitado | LED integrado de la placa. En el C3 es el mismo pin que el switch, así que en los nodos `switch` del C3 el LED de estado se deshabilita. |
| Botón de reset | `CONFIG_RESET_BUTTON_PIN` (`app_config.h`) | GPIO 0 | GPIO 9 | S2/S3: 0 · C6/H2: 9 | Botón BOOT integrado, *active-low*. Es un pin de arranque: presionado durante el reset, el chip entra en modo de descarga de firmware. |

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
| `button_task` | `button_mgr_init()` | Bloqueada hasta la interrupción del botón de reset. Prioridad 3, mayor que la de `main`. |
| `nimble_host` y tareas del controlador BLE | `wifi_prov_mgr_start_provisioning()` | Solo durante el provisioning: con credenciales guardadas el stack BLE no se inicia. |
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
  ├─► invoca callback on_connect si hay uno registrado (switch republica su estado actual)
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
5. **Fallas en el arranque**: si algún paso de `app_main` falla (por ejemplo, el broker no responde en 10 s), `ESP_ERROR_CHECK` o `restart_on_failure()` reinician el chip y el arranque completo se repite.
6. **Credenciales WiFi incorrectas**: el provisioning prueba la conexión antes de guardarlas como válidas y, si falla, permite corregirlas desde la app sin reiniciar. Si una red deja de existir o cambia su contraseña, el botón de reset vuelve al provisioning (sección 11).

---

## 11. Provisioning WiFi, Botón de Reset y LED de Estado

### 11.1. Por qué provisioning por BLE

Con el SSID y la contraseña en `secrets.h`, cambiar de red obligaba a recompilar y flashear cada placa. El provisioning permite cargarlos en ejecucion desde un smartphone, que es un caso de uso mas practico en la realidad, con el mismo binario para cualquier red.

Una primera idea fue un **portal cautivo por SoftAP**: el ESP abre una red WiFi propia, el celular se conecta y el sistema le muestra un formulario web para cargar la red. Tiene la ventaja de no requerir ninguna app, pero es más complejo de construir: hay que implementar un servidor DNS que redirija al portal, un servidor HTTP con la interfaz del formulario, la validación de los datos, el guardado en NVS y qué hacer si las credenciales no funcionan. Además, si la red del portal es abierta, la contraseña viaja sin cifrar.

Se optó por **BLE con la app de Espressif**, usando el componente oficial `wifi_provisioning` de ESP-IDF, que ya resuelve el protocolo con la app, el escaneo de redes, la prueba de conexión (le informa a la app si falló) y el guardado de las credenciales, con la sesión cifrada mediante *Proof of Possession*. El firmware solo lo configura y reacciona a sus eventos. A cambio, el usuario tiene que instalar la app y el firmware suma el stack de Bluetooth. La app tampoco permite agregar campos propios además de SSID y contraseña; para este proyecto no hacen falta.

### 11.2. Flujo de uso

1. El equipo arranca **sin credenciales** y se anuncia por BLE como `PROV_<tipo>_<últimos 4 hex de la MAC>` (por ejemplo `PROV_dht_9858`). El LED queda en `ESPERANDO_ACCION`. El log serie muestra el nombre, la PoP y el payload para armar un código QR.
2. En la app: *Provision New Device* → *I don't have a QR code* (o escanear el QR), elegir el dispositivo e ingresar la PoP (`CONFIG_PROV_POP`, `sensorhub` por defecto). En los ajustes de la app, *Encrypted communication* debe quedar en *Secured* (Security 1). La app necesita Bluetooth y, en muchos Android, la ubicación activada. Al conectarse, el LED hace `EXITO` y queda apagado.
3. La app lista las redes que escaneó el equipo; se elige una y se ingresa la contraseña. El LED pasa a `INICIANDO` mientras el equipo prueba la conexión:
   - Si falla, la app muestra el motivo (contraseña incorrecta o red no encontrada), el LED vuelve a `ESPERANDO_ACCION` y se puede reintentar sin reiniciar.
   - Si conecta, el LED hace `EXITO` y el equipo se reinicia.
4. Arranca con las credenciales guardadas y sigue el recorrido normal de la sección 5.

### 11.3. Implementación: `prov_mgr_run()`

Definida en `prov_mgr.c`. Usa el componente `wifi_provisioning` de ESP-IDF, que implementa el protocolo con la app (sobre `protocomm`), el escaneo de redes, la prueba de conexión y el guardado de las credenciales.

| Llamada | Para qué |
| :--- | :--- |
| `wifi_prov_mgr_init(config)` | Inicializa el *manager* con el esquema BLE (`wifi_prov_scheme_ble`) y el handler `WIFI_PROV_SCHEME_BLE_EVENT_HANDLER_FREE_BTDM`, que libera la memoria de Bluetooth cuando el provisioning termina o no hace falta. |
| `wifi_prov_mgr_is_provisioned(&provisioned)` | Indica si el driver WiFi tiene credenciales guardadas. |
| `wifi_prov_mgr_deinit()` | Solo si ya hay credenciales: desinicializa el manager, lo que libera la memoria de Bluetooth, y `prov_mgr_run()` retorna. |
| `esp_event_handler_instance_register(...)` ×2 | Registra `prov_event_handler` para los eventos `WIFI_PROV_EVENT` y `PROTOCOMM_TRANSPORT_BLE_EVENT`. |
| `wifi_prov_mgr_start_provisioning(WIFI_PROV_SECURITY_1, CONFIG_PROV_POP, service_name, NULL)` | Arranca el anuncio BLE con el nombre `service_name` y la sesión Security 1 con la PoP. También arranca el WiFi para escanear redes. |
| `wifi_mgr_apply_tx_power()` | Aplica el límite de potencia de TX antes de que el manager pruebe la conexión (las placas que no autentican a potencia máxima también fallarían acá). |
| `xEventGroupWaitBits(...)` → `esp_restart()` | Espera el fin del provisioning, deja terminar el patrón `EXITO` del LED y reinicia. |

> **`wifi_prov_mgr_start_provisioning(security, wifi_prov_sec_params, service_name, service_key)`**
> - `security`: versión de seguridad de la sesión. Security 1 hace un intercambio de claves X25519, autentica con la PoP y cifra con AES-CTR.
> - `wifi_prov_sec_params`: para Security 1, la PoP como `const char *`.
> - `service_name`: nombre con el que se anuncia por BLE. La app, por defecto, solo lista los que empiezan con `PROV_`.
> - `service_key`: solo para SoftAP (contraseña de la red); con BLE, `NULL`.

**Eventos (`prov_event_handler`):**

| Evento | Acción |
| :--- | :--- |
| `PROTOCOMM_TRANSPORT_BLE_CONNECTED` | La app se conectó: LED → `EXITO`. |
| `PROTOCOMM_TRANSPORT_BLE_DISCONNECTED` | La app se desconectó: LED → `ESPERANDO_ACCION` (salvo que el provisioning ya haya terminado). |
| `WIFI_PROV_CRED_RECV` | Llegaron SSID y contraseña: LED → `INICIANDO` mientras prueba la conexión. |
| `WIFI_PROV_CRED_FAIL` | No pudo conectar (`WIFI_PROV_STA_AUTH_ERROR` o `WIFI_PROV_STA_AP_NOT_FOUND`): `wifi_prov_mgr_reset_sm_state_on_failure()` permite que la app mande credenciales nuevas sin reiniciar. LED → `ESPERANDO_ACCION`. |
| `WIFI_PROV_CRED_SUCCESS` | Conectó: LED → `EXITO`. El manager detiene el provisioning solo. |
| `WIFI_PROV_END` | Fin del provisioning: despierta a `prov_mgr_run()`, que reinicia. |

**Dónde quedan las credenciales.** El manager las guarda con el almacenamiento propio del driver WiFi en NVS, al recibirlas y antes de probarlas. Si se corta la energía justo mientras prueba unas incorrectas, el equipo arranca con esas; en ese caso se recupera con el botón de reset (11.4).

**Bluetooth.** El stack BLE es la parte más pesada del provisioning. Se usa **NimBLE**, más liviano que Bluedroid, y se lo recorta en `sdkconfig.defaults` a lo que usa el provisioning (ver 4.3): solo rol periférico (el ESP anuncia y la app se conecta), una conexión, advertising legacy y sin *Security Manager*. El pairing BLE no hace falta porque la sesión ya la cifra Security 1; `protocomm` solo lo usaría con `CONFIG_WIFI_PROV_BLE_FORCE_ENCRYPTION`, que está desactivado.

### 11.4. Botón de reset de credenciales (`button_mgr.c`)

Mantener presionado el botón BOOT `CONFIG_RESET_BUTTON_HOLD_MS` (5 s) borra las credenciales WiFi y reinicia en modo provisioning. Mientras se mantiene, el LED parpadea una vez por segundo (`INICIANDO`), lo que permite contar los segundos; al cumplirse hace `EXITO` y reinicia. Soltarlo antes cancela.

```text
 Flanco de presión en el GPIO
        │
        ▼
 button_isr()  ── vTaskNotifyGiveFromISR() ──►  button_task (bloqueada en ulTaskNotifyTake)
  (contexto ISR)                                        │
                                                       ▼
                                       ¿sigue presionado? (descarta rebotes)
                                       LED → override INICIANDO
                                       lee el pin cada 20 ms durante 5 s
                                          │                          │
                                       se soltó                   se cumplió
                                          ▼                          ▼
                                   quita el override        esp_wifi_restore()
                                                            LED → override EXITO
                                                            esp_restart()
```

- **Por interrupción**: la interrupción solo marca el inicio de la pulsación. El tiempo se mide leyendo el pin cada 20 ms mientras está presionado, porque hay que detectar si se soltó antes de los 5 s. Fuera de una pulsación, el pin no se lee.
- **Borrado**: `wifi_mgr_erase_credentials()` llama a `esp_wifi_restore()`, que restaura la configuración WiFi de fábrica en NVS, incluidos el SSID y la contraseña.
- **Prioridad**: `button_task` tiene prioridad 3, mayor que la tarea `main` (1), para responder aunque el arranque esté ocupado.
- **Sin carrera con los reinicios del arranque**: `button_mgr_is_held()` vale `true` desde que se presiona hasta que se suelta, o hasta el reinicio si se completó. `restart_on_failure()` (sección 5) espera mientras valga `true`. Sin esto, si el WiFi o MQTT llegaban a su timeout durante la pulsación, el chip se reiniciaba sin borrar las credenciales.
- **Pin de arranque**: BOOT es GPIO 9 en el C3 y GPIO 0 en el ESP32. Si está presionado durante el reset o al enchufar, el chip entra en modo de descarga de firmware en lugar de arrancar la aplicación: hay que presionarlo con el equipo ya funcionando.

### 11.5. LED de estado (`led_mgr.c`)

El LED muestra el estado de la placa sin necesidad del monitor serie. Tiene cuatro modos (`led_mode_t`), con tiempos configurables en `led_mgr.h` (`CONFIG_LED_*`):

| Modo | Patrón (default) | Cuándo |
| :--- | :--- | :--- |
| `INICIANDO` | Parpadeo lento: 500 ms encendido / 500 ms apagado | Conectando al WiFi (arranque o tras una caída); botón de reset presionado |
| `ESPERANDO_ACCION` | Parpadeo rápido: 250 ms / 250 ms | Provisioning sin la app conectada; credenciales rechazadas |
| `EXITO` | 3 pulsos de 150 ms / 183 ms (~1 s) y pasa solo a `NORMAL` | WiFi conectado; la app se conectó por BLE; credenciales borradas |
| `NORMAL` | Apagado, con un destello de 50 ms por mensaje MQTT enviado o recibido | Funcionamiento normal |

**Dos capas de modo.** El modo visible sale de:

- **Modo del sistema**: lo fijan `wifi_mgr`, `prov_mgr` y el resto con `led_mgr_set_mode()`. Pedir el modo en curso no reinicia el patrón (el WiFi avisa una desconexión en cada reintento).
- **Override**: lo impone el botón con `led_mgr_set_override()` mientras está presionado. Al quitarlo con `led_mgr_clear_override()` vuelve a verse el modo del sistema, aunque haya cambiado durante la pulsación.

Las dos variables se leen y escriben dentro de una **sección crítica**, porque las modifican tareas distintas (el event loop, `mqtt_task`, `button_task`).

**Una sola tarea maneja el GPIO.** `led_task` es la única que toca el pin; los demás módulos solo cambian el modo y le avisan con una notificación de tarea (`xTaskNotify`), así nunca se bloquean esperando al LED. Hay dos avisos: cambio de modo y actividad MQTT. La tarea ejecuta el comportamiento del modo actual:

| Función | Modos | Comportamiento |
| :--- | :--- | :--- |
| `show_continuous_blink()` | `INICIANDO`, `ESPERANDO_ACCION` | Prende y apaga en bucle. Cada espera se corta si llega un aviso de cambio de modo (`sleep_unless_mode_changes()`), así el LED reacciona enseguida en lugar de terminar el ciclo. |
| `show_success()` | `EXITO` | Hace los pulsos completos, sin interrupciones, y vuelve a `NORMAL`, salvo que mientras tanto se haya pedido otro modo. |
| `show_normal()` | `NORMAL` | Apagado y bloqueada hasta el próximo aviso; si es de actividad MQTT, da un destello. |

El pin y el nivel activo se definen por chip en `app_config.h` (`CONFIG_STATUS_LED_PIN`, `CONFIG_STATUS_LED_ACTIVE_LEVEL`). El LED queda **deshabilitado** si el chip no tiene un LED simple definido (`GPIO_NUM_NC`; las placas S2/S3/C6/H2 traen un LED RGB direccionable) o si el nodo es un `switch` cuyo actuador usa el mismo pin, como en el C3 SuperMini. En ese caso el LED muestra el estado del switch y no el de la conexión.

---

## 12. Referencias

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
- **Provisioning WiFi**: [Wi-Fi Provisioning](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/provisioning/wifi_provisioning.html) · [Protocol Communication (`protocomm`, Security 1)](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/provisioning/protocomm.html)
- **Bluetooth LE (NimBLE)**: [NimBLE-based Host APIs](https://docs.espressif.com/projects/esp-idf/en/v5.5.6/esp32c3/api-reference/bluetooth/nimble/index.html)

Librerías externas:

- **cJSON**: [github.com/DaveGamble/cJSON](https://github.com/DaveGamble/cJSON)
- **esp-idf-lib/dht**: [Documentación](https://esp-idf-lib.github.io/dht/) · [Registro de componentes](https://components.espressif.com/components/esp-idf-lib/dht)
- **Imagen Docker de ESP-IDF**: [hub.docker.com/r/espressif/idf](https://hub.docker.com/r/espressif/idf)
- **App ESP BLE Provisioning**: [Android](https://github.com/espressif/esp-idf-provisioning-android) · [iOS](https://github.com/espressif/esp-idf-provisioning-ios)
