# Bienvenido a la Wiki de SensorHub

**SensorHub** es una plataforma integral de **Internet de las Cosas (IoT)** diseñada específicamente para interactuar de forma segura, bidireccional y en lenguaje natural con **Modelos de Lenguaje (LLM)** mediante el estándar abierto **Model Context Protocol (MCP)**.

La plataforma permite a agentes de inteligencia artificial:
1. **Consultar telemetría ambiental** en tiempo real e histórica (temperatura, humedad, clima).
2. **Monitorear eventos reactivos de seguridad y presencia** (detección de movimiento mediante sensores PIR).
3. **Comandar actuadores físicos** (relés, llaves de luz, electrodomésticos) con confirmación de ejecución en hardware real.
4. **Verificar la salud y disponibilidad de la flota de dispositivos** en tiempo real mediante *Last Will and Testament (LWT)*.

5. La idea de esta plataforma es que sea facilmente **escalable** para poder seguir agregando diferentes dispositivos a futuro

---

## Arquitectura General del Sistema

El ecosistema se estructura en 5 capas claramente desacopladas:

```mermaid
flowchart TD
    C1["**Capa 1: Interfaz de Usuario**<br/>Chat LLM / Asistente de IA (Claude, etc.)"]

    C2["**Capa 2: Servidor MCP**<br/>Tools: resolve_device_id · get_current_climate · get_climate_at · get_climate_trend ···"]

    C3["**Capa 3: Persistencia TSDB**<br/>InfluxDB v2<br/>(Almacenamiento con series temporales)"]

    C4["**Capa 4: Broker de Mensajes**<br/>EMQX 5<br/>(Motor de reglas sin estado)"]

    subgraph C5["Capa 5: Nodos de Borde (ESP32)"]
        direction LR
        dht["dht<br/>Sensor Temp/Humedad"]
        pir["pir<br/>Sensor de Movimiento"]
        sw["switch<br/>Actuador de Relé /<br/>Iluminación (con Feedback)"]
        mas["···"]
    end

    C1 -->|" "| C2
    C2 -->|"Flux Query"| C3
    C2 -->|"MQTT Pub/Sub"| C4
    C4 -->|"Reglas SQL → HTTP Write (Line Protocol)"| C3
    C4 -->|"Tópicos MQTT"| C5
```

### Diagramas de red del ecosistema con herramientas agregadas para pruebas y testeo del sistema en diferentes entornos

El diagrama anterior muestra las capas; los dos siguientes muestran la red completa en cada forma de desplegar el sistema: cada equipo y contenedor con su dirección o nombre de host, sus puertos y el protocolo de cada conexión. En los dos, los componentes en gris son herramientas **opcionales** de desarrollo y demo.

#### Despliegue solo local

Todo el sistema en una misma red local (en el ejemplo, `192.168.0.0/24`): el stack completo en una PC servidor (`192.168.0.10`), los nodos con su IP de esa red, y la PC con GPU que sirve el modelo (`192.168.0.20`). Los nodos se conectan con MQTT sin TLS a `mqtt://192.168.0.10:1883` y los clientes MCP de la LAN usan `http://192.168.0.10:8000/mcp`. No hay nada publicado en internet: los nodos tienen que estar en la misma red que el broker y el MCP no se puede usar desde modelos cloud. Las IP son de ejemplo.

![Despliegue solo local de SensorHub en la red 192.168.0.0/24: nodos ESP32, PC servidor con EMQX, InfluxDB y servidor MCP, PC con GPU con vLLM y un cliente MCP en la LAN](images/red-sensorhub-local.png)

#### Despliegue con tailnet (exposición a internet)

Los componentes en violeta (Tailscale) son el **requerimiento para exponer a internet el MCP y el broker**: del lado del broker, permiten que los sensores estén en cualquier lugar fuera de la red local del broker (`mqtts://sensorhub.tailf54415.ts.net:10000`); del lado del servidor MCP, permiten consumirlo desde agentes con modelos cloud como Claude, OpenAI o Antigravity (`https://sensorhub.tailf54415.ts.net/mcp`). Cada servicio aparece con su nombre en la tailnet `tailf54415.ts.net`; el cliente de chat y el MCP Inspector siguen solo en `127.0.0.1`, porque no se exponen.

![Despliegue de SensorHub con tailnet: Tailscale Funnel publica el MCP y el broker en sensorhub.tailf54415.ts.net, los nodos se conectan desde cualquier red y los agentes cloud consumen el MCP](images/red-sensorhub-tailnet.png)

Fuentes draw.io: [`drawio/sensorhub-local.drawio.html`](drawio/sensorhub-local.drawio.html) y [`drawio/sensorhub-tailnet.drawio.html`](drawio/sensorhub-tailnet.drawio.html).
 
---
