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

---
