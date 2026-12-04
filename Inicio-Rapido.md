# Inicio rápido

Esta página reúne lo **mínimo** que hay que configurar para levantar SensorHub en cualquiera de sus dos formas de despliegue. El detalle de cada componente está en las páginas 03 a 08; acá solo están los pasos y los valores a completar.

| Despliegue | Cuándo usarlo | Diagrama |
| :--- | :--- | :--- |
| **Solo local** | Todo (nodos, servidor y clientes MCP) en la misma red local. Nada queda publicado en internet. | [Home, despliegue solo local](Home#despliegue-solo-local) |
| **Con tailnet** | Los nodos pueden estar en cualquier red con internet y el MCP se usa desde agentes con modelos cloud (Claude, OpenAI, Antigravity, etc.). | [Home, despliegue con tailnet](Home#despliegue-con-tailnet-exposición-a-internet) |

> **Por qué Docker.** Todo el sistema se levanta con Docker y Docker Compose: el broker, la base de datos, el servidor MCP, el túnel, el cliente de chat e incluso la compilación y el flasheo del firmware (con la imagen oficial de ESP-IDF). Así no hace falta instalar cada herramienta ni lidiar con sus versiones: el único requisito real es Docker.
>
> **Sistema operativo.** La guía está escrita para **Linux**. Como todo corre en contenedores, la mayoría de los comandos funcionan igual en Windows (con Docker Desktop); cambian los comandos propios de la consola (por ejemplo `cp` → `Copy-Item` en PowerShell, `./start.sh` → `.\start.ps1`) y el acceso a los puertos serie para flashear (ver `Firmware/utils/README.md`).

---

## 1. Requisitos

- **Docker Engine con el plugin Compose v2** ([instalación](https://docs.docker.com/engine/install/)), o Docker Desktop en Windows. Verificar con `docker compose version`.
- **git**, para clonar el repositorio.
- **openssl** (o cualquier generador de contraseñas), para generar los secretos.
- **Para los nodos físicos:** placas ESP32 (ESP32, ESP32-C3, etc.) con sus sensores, un cable USB de datos y un smartphone con la app **ESP BLE Provisioning** de Espressif (Android o iOS). Sin placas, se pueden usar los simuladores.
- **Solo para el despliegue con tailnet:** una cuenta de Tailscale (sección 6.1).
- **Solo para el cliente de chat:** un modelo accesible por la Messages API de Anthropic (sección 7).

```bash
git clone https://github.com/tpII/2026-g4-sensorhub.git
cd 2026-g4-sensorhub
```

---

## 2. Generar los secretos

Ningún servicio arranca con contraseñas por defecto para los usuarios MQTT, los usuarios de lectura y de escritura de InfluxDB ni el token del MCP. Conviene generarlos todos al principio y anotarlos, porque varios se repiten en más de un `.env`:

```bash
openssl rand -hex 24   # una vez por cada contraseña: MQTT_ESP_PASSWORD, MQTT_MCP_PASSWORD, INFLUXDB_READER_PASSWORD, INFLUXDB_WRITER_PASSWORD
openssl rand -hex 32   # MCP_AUTH_TOKEN
```

| Secreto | Dónde se usa |
| :--- | :--- |
| `MQTT_ESP_PASSWORD` | `Stack/.env`, `Stack/simuladores-mqtt/.env` y el firmware (`secrets.h`). |
| `MQTT_MCP_PASSWORD` | `Stack/.env` (`MQTT_MCP_PASSWORD`), `MCP/.env` (`MQTT_PASSWORD`) y `Stack/simuladores-mqtt/.env`. |
| `INFLUXDB_WRITER_PASSWORD` | `Stack/.env`. |
| `INFLUXDB_READER_PASSWORD` | `Stack/.env` (`INFLUXDB_READER_PASSWORD`) y `MCP/.env` (`INFLUXDB_PASSWORD`). |
| `MCP_AUTH_TOKEN` | `MCP/.env`, `Stack/cliente-mcp-chat/.env` y cada cliente MCP (header `Authorization: Bearer <token>`). |

---

## 3. Configurar los `.env`

Cada carpeta con un `docker-compose.yml` trae un `.env.example`. Se copia a `.env` y se editan solo las variables de las tablas siguientes; el resto puede quedar con su valor por defecto.

```bash
cp Stack/.env.example Stack/.env
cp MCP/.env.example MCP/.env
# Solo si se usan:
cp Stack/tunel-local/.env.example Stack/tunel-local/.env              # despliegue con tailnet
cp Stack/cliente-mcp-chat/.env.example Stack/cliente-mcp-chat/.env    # cliente de chat
cp Stack/simuladores-mqtt/.env.example Stack/simuladores-mqtt/.env    # simuladores
```

### 3.1. `Stack/.env` (EMQX e InfluxDB)

| Variable | Qué poner |
| :--- | :--- |
| `MQTT_ESP_PASSWORD` | Contraseña de los nodos (sección 2). |
| `MQTT_MCP_PASSWORD` | Contraseña del servidor MCP (sección 2). |
| `INFLUXDB_WRITER_PASSWORD` | Contraseña de la credencial de solo escritura que usa EMQX (mínimo 8 caracteres). |
| `INFLUXDB_READER_PASSWORD` | Contraseña del usuario de solo lectura que usa el MCP (mínimo 8 caracteres). |
| `EMQX_DASHBOARD__DEFAULT_PASSWORD` | Contraseña del Dashboard de EMQX (por defecto `admin`). |
| `INFLUXDB_PASSWORD` | Contraseña del usuario `admin` de InfluxDB (por defecto `adminpassword123`). |
| `INFLUXDB_ADMIN_TOKEN` | Token de administrador de InfluxDB (generar uno con `openssl rand -hex 32`). |

> InfluxDB crea la organización, el bucket, el usuario `admin`, el token y los usuarios de lectura y de escritura **solo en el primer arranque** (con el volumen vacío). Si se cambian después, ver la página [[04. Infraestructura e ingesta EMQX a InfluxDB|04-Infraestructura-y-Pipeline-EMQX-InfluxDB]], sección 2.3.

### 3.2. `MCP/.env` (servidor MCP)

| Variable | Qué poner |
| :--- | :--- |
| `MQTT_PASSWORD` | El mismo valor que `MQTT_MCP_PASSWORD` de `Stack/.env`. |
| `INFLUXDB_PASSWORD` | El mismo valor que `INFLUXDB_READER_PASSWORD` de `Stack/.env`. |
| `MCP_AUTH_TOKEN` | El token del MCP (sección 2). Sin él, el servidor no arranca. |
| `MCP_ALLOWED_HOSTS` | Nombres con los que los clientes llegan al servidor. Agregar al valor por defecto, separado por comas: **local** → `<ip-pc-servidor>:*` (por ejemplo `192.168.0.10:*`); **tailnet** → el host público que da Tailscale Funnel, `<TS_HOSTNAME>.<tailnet>.ts.net` (por ejemplo `sensorhub.tailf54415.ts.net`). |
| `MCP_ALLOWED_ORIGINS` | Solo para clientes que corren en un navegador. **Tailnet:** agregar `https://<TS_HOSTNAME>.<tailnet>.ts.net`. |

**Registro de dispositivos (`MCP/devices.csv`).** Cada nodo real se agrega con una línea `device_type,device_id,friendly_name`, por ejemplo `dht,983dae529858,living`. El `device_id` es la MAC WiFi del ESP en minúsculas y sin separadores: la muestra el monitor serie al arrancar (sección 8). El servidor relee el archivo en cada consulta, así que no hace falta reiniciarlo.

### 3.3. `Stack/tunel-local/.env` (solo despliegue con tailnet)

| Variable | Qué poner |
| :--- | :--- |
| `TS_AUTHKEY` | La *auth key* generada en el panel de Tailscale con el tag `tag:servicios` (sección 6.1). Solo se usa en el primer arranque. |
| `TS_HOSTNAME` | Nombre del nodo en la tailnet; define la URL pública `https://<TS_HOSTNAME>.<tailnet>.ts.net`. Por defecto `sensorhub`. |

### 3.4. `Stack/cliente-mcp-chat/.env` (opcional: cliente de chat)

| Variable | Qué poner |
| :--- | :--- |
| `ANTHROPIC_BASE_URL` | URL del servidor del modelo, **sin** `/v1`. Modelo local con vLLM: `http://<host-del-modelo>:<puerto>` (en la LAN, su IP, por ejemplo `http://192.168.0.20:18020`; en la tailnet, su nombre MagicDNS, por ejemplo `http://pc:18020`, o su IP `100.x` si el contenedor no resuelve el nombre). Para usar la API de Anthropic directamente, **comentar la línea**: una variable vacía no sirve. |
| `ANTHROPIC_API_KEY` | La API key del proveedor, o la del servidor vLLM (`VLLM_API_KEY`). Si el servidor no valida clave, cualquier valor. |
| `ANTHROPIC_MODEL` | Id del modelo. Con vLLM, `GET <ANTHROPIC_BASE_URL>/v1/models` lo lista. |
| `ENABLE_THINKING` | `true` deja que modelos tipo Qwen3 razonen antes de responder (más lento). Por defecto `false`. |
| `MCP_AUTH_TOKEN` | El mismo valor que en `MCP/.env`. |
| `MCP_URL` | Dejar el valor por defecto, `http://sensorhub_mcp:8000/mcp`: el cliente llega al MCP por la red Docker. |

### 3.5. `Stack/simuladores-mqtt/.env` (opcional: simuladores)

Copiar los mismos `MQTT_ESP_*` y `MQTT_MCP_*` de `Stack/.env`. `EXCLUIR_IDS` lista los `device_id` de `devices.csv` que **no** se simulan, separados por comas: los de los nodos físicos.

### 3.6. Firmware (`Firmware/sensorHub/main/`)

```bash
cp Firmware/sensorHub/main/secrets.h.example Firmware/sensorHub/main/secrets.h
```

| Archivo y valor | Qué poner |
| :--- | :--- |
| `secrets.h` → `CONFIG_MQTT_PASSWORD` | El mismo valor que `MQTT_ESP_PASSWORD` de `Stack/.env`. |
| `app_config.h` → `CONFIG_SELECTED_PROTOCOL` | **Local:** `PROTOCOL_MQTT`. **Tailnet:** `PROTOCOL_MQTTS`. |
| `app_config.h` → `CONFIG_BROKER_HOST` | **Local:** la IP de la PC servidor, por ejemplo `"192.168.0.10"` (conviene reservarla en el DHCP del router). **Tailnet:** el host público de Funnel, por ejemplo `"sensorhub.tailf54415.ts.net"` (con MQTTS tiene que ser el nombre, no una IP). |

Las credenciales WiFi no se compilan: se cargan por Bluetooth desde el smartphone (sección 8).

---

## 4. Levantar el stack base

Desde la raíz del repositorio, el script levanta EMQX, InfluxDB, el servidor MCP y el MCP Inspector, en ese orden:

```bash
chmod +x start.sh        # solo la primera vez
./start.sh               # stack base
./start.sh --simuladores # stack base + sensores simulados
./start.sh --logs        # logs en vivo
./start.sh --detener     # detener todo
```

Equivale a `docker compose up -d` en `Stack/` y luego `docker compose up -d --build` en `MCP/`. El stack crea la red `sensorhub_network`, a la que se suman los demás compose (túnel, chat, simuladores), así que siempre se levanta primero.

| Servicio | URL | Para qué |
| :--- | :--- | :--- |
| Servidor MCP | `http://localhost:8000/mcp` | El único necesario para los clientes MCP. |
| MCP Inspector | `http://localhost:6274` | Probar las tools a mano (conectar a `http://sensorhub_mcp:8000/mcp` con el header `Authorization`). |
| Dashboard EMQX | `http://localhost:18083` | Debug: clientes conectados, tópicos, reglas. |
| InfluxDB | `http://localhost:8086` | Debug: explorar los datos guardados. |

---

## 5. Despliegue solo local

Con el stack base arriba y el firmware configurado en modo local (sección 3.6), no hace falta nada más:

- **Nodos:** se conectan a `mqtt://<ip-pc-servidor>:1883`. Tienen que estar en la misma red que la PC servidor.
- **Clientes MCP de la LAN** (Claude Desktop, Claude Code, el Inspector, otro agente): URL `http://<ip-pc-servidor>:8000/mcp` (o `http://localhost:8000/mcp` desde la misma PC) con el header `Authorization: Bearer <MCP_AUTH_TOKEN>`. La IP tiene que estar en `MCP_ALLOWED_HOSTS` (sección 3.2).
- Los agentes con modelos cloud **no** pueden llegar al servidor: para eso está el despliegue con tailnet.
- **Cliente MCP con chat (si se levanto):** `http://localhost:8080` ya apunta al servidor y modelo configurados en el .env

---

## 6. Despliegue con tailnet

Agrega al despliegue local el contenedor `sensorhub_ts_local`, que con **Tailscale Funnel** publica en internet el MCP (`:443`, solo `/mcp`) y el broker (`:10000`, MQTTS) con un certificado válido, sin IP pública ni puertos abiertos en el router.

### 6.1. Crear la cuenta y preparar la tailnet (una sola vez)

1. **Crear la cuenta** en [tailscale.com](https://login.tailscale.com/start) iniciando sesión con una cuenta de Google, Microsoft, GitHub u otro proveedor. El plan gratuito alcanza. Al crearla se crea la *tailnet*, con un nombre del tipo `tailXXXXX.ts.net`: se ve en el panel, en **DNS** (*Tailnet name*).
2. **Habilitar HTTPS:** en el panel, **DNS → HTTPS Certificates → Enable HTTPS**. Funnel lo necesita para emitir el certificado de Let's Encrypt del nodo. MagicDNS viene habilitado por defecto; dejarlo así.
3. **Permitir Funnel:** en **Access controls**, pegar el contenido de [`Stack/tunel-local/tailscale-policy.hujson`](https://github.com/tpII/2026-g4-sensorhub/blob/main/Stack/tunel-local/tailscale-policy.hujson). Define el tag `tag:servicios` y le da el atributo `funnel`.
4. **Generar la auth key:** en **Settings → Keys → Generate auth key**, con el tag `tag:servicios`. Copiarla en `TS_AUTHKEY` de `Stack/tunel-local/.env`.

### 6.2. Levantar el túnel

```bash
cd Stack/tunel-local
docker compose up -d                                   # con el stack base ya levantado
docker exec sensorhub_ts_local tailscale funnel status # muestra la URL pública
```

La primera vez, el DNS público y el certificado pueden tardar unos minutos. La URL pública es `https://<TS_HOSTNAME>.<tailnet>.ts.net` y queda así:

| Servicio | Dirección pública |
| :--- | :--- |
| Servidor MCP | `https://<TS_HOSTNAME>.<tailnet>.ts.net/mcp` |
| Broker (nodos) | `mqtts://<TS_HOSTNAME>.<tailnet>.ts.net:10000` |

Prueba rápida: `curl -i -X POST https://<TS_HOSTNAME>.<tailnet>.ts.net/mcp` tiene que responder `401` (llegó al MCP y pide el token).

Después de levantar el túnel, revisar que ese host esté en `MCP_ALLOWED_HOSTS` y `MCP_ALLOWED_ORIGINS` (sección 3.2) y que el firmware use `PROTOCOL_MQTTS` con ese host (sección 3.6).

### 6.3. Conectar un agente con modelo cloud

En el agente se agrega un **conector MCP personalizado** (en claude.ai: *Settings → Connectors → Add custom connector*) con la URL `https://<TS_HOSTNAME>.<tailnet>.ts.net/mcp` y el header fijo `Authorization: Bearer <MCP_AUTH_TOKEN>` (en claude.ai, en *Request headers*). Otros agentes que admiten servidores MCP remotos por Streamable HTTP se configuran igual.

### 6.4. Otros equipos en la tailnet (opcional)

Si el modelo del cliente de chat corre en otra PC (por ej, por falta de GPU en donde se despliega el resto del stack) (sección 7), se instala Tailscale en esa PC y en el host de la PC servidor para que se vean por la tailnet sin exponer el modelo a internet:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Cada equipo queda accesible desde los demás por su nombre MagicDNS (por ejemplo `pc`) o por su IP `100.x`. Funnel publica solo lo que indica `serve.json` (el MCP y el broker); el resto de la tailnet sigue siendo privada.

---

## 7. Modelo para el cliente de chat (opcional)

El cliente de chat (`Stack/cliente-mcp-chat`, página [[08. Cliente MCP con chat|08-Agente-Local-y-Flujo-de-una-Consulta]]) habla con el modelo usando el SDK de Anthropic, así que necesita un servidor que implemente la **Messages API de Anthropic**. Hay dos opciones:

- **Un modelo propio servido con vLLM.** vLLM implementa la Messages API además de la API de OpenAI. En este proyecto se usó [HyperQwen](https://github.com/syv-ai/HyperQwen), que sirve un modelo Qwen cuantizado sobre vLLM y está pensado para GPU de consumo (una de 24 GB o más, o dos combinadas). Escucha en el puerto `18020`; para que lo alcancen otros equipos, se publica en todas las interfaces con una clave (`BIND=0.0.0.0` y `VLLM_API_KEY` en su `.env`, según su README). **Qué modelo conviene depende del hardware y de la arquitectura de la GPU disponible:** HyperQwen es una opción, pero se puede usar cualquier modelo que vLLM soporte y que entre en la memoria de la GPU.
- **Un modelo cloud.** El cliente puede usar directamente una **API key de Anthropic** (comentando `ANTHROPIC_BASE_URL`), o cualquier proveedor cloud compatible con la Messages API (apuntando `ANTHROPIC_BASE_URL` a su endpoint).

Luego:

```bash
cd Stack/cliente-mcp-chat
docker compose up -d --build   # http://localhost:8080
```

---

## 8. Firmware: flashear y provisionar los nodos

Se compila y flashea con la imagen oficial de ESP-IDF en Docker, desde `Firmware/utils`. El detalle y los errores comunes están en `Firmware/utils/README.md`.

```bash
cd Firmware/utils
cp .env.example .env                                   # valores por defecto (opcional)
ls -la /dev/ttyUSB* /dev/ttyACM*                       # identificar el puerto del ESP
sudo usermod -aG dialout $USER                         # permiso sobre el puerto (una vez; volver a iniciar sesión)

# Compilar y flashear: TARGET = modelo de placa, PORT = puerto, DEVICE_TYPE = dht | pir | switch
TARGET=esp32c3 PORT=/dev/ttyACM0 DEVICE_TYPE=dht docker compose run --rm flasher
TARGET=esp32   PORT=/dev/ttyUSB0 DEVICE_TYPE=switch docker compose run --rm flasher

# Monitor serie (salir con Ctrl + ])
PORT=/dev/ttyACM0 docker compose run --rm monitor
```

**Provisionar el WiFi.** Un nodo sin credenciales se anuncia por Bluetooth como `PROV_<tipo>_<últimos 4 hex de la MAC>` (por ejemplo `PROV_dht_9858`). En la app **ESP BLE Provisioning**: *Provision New Device* → *I don't have a QR code* → elegir el nodo → ingresar la PoP `sensorhub` (`CONFIG_PROV_POP`) → elegir la red WiFi y su contraseña. El nodo se conecta, sincroniza la hora y empieza a publicar. Para volver a configurarlo, mantener presionado el botón BOOT 5 segundos.

**Registrar el nodo.** El monitor serie muestra la MAC al arrancar: agregarla a `MCP/devices.csv` (sección 3.2) con un nombre amigable. Para ver la telemetría que llega al broker (desde la LAN, contra el puerto 1883):

```bash
docker run --rm -it eclipse-mosquitto mosquitto_sub -h <ip-pc-servidor> -u mcp -P "<MQTT_MCP_PASSWORD>" -t "sensorhub/+/+/telemetry" -v
```
