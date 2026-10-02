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

### Análisis por dispositivo

#### Switch (actuador)

Los comandos al switch son **idempotentes por naturaleza**: ejecutar `{"state": "off"}` N veces seguidas produce el mismo estado que ejecutarlo una sola vez. El firmware simplemente escribe el mismo nivel lógico en el pin GPIO.

El switch debe tener **Retain en su canal de telemetría** (`switch/telemetry`): el último estado confirmado por hardware queda disponible para cualquier cliente que se suscriba, lo cual es deseable para que el servidor MCP pueda conocer el estado actual sin esperar una nueva emisión.

| Escenario | Resultado |
|:---|:--- |
| Duplicado QoS 1 llega tarde | Pin ya estaba en ese estado → sin efecto. Feedback duplicado en InfluxDB (punto extra en mismo estado, redundante pero no afecta la serie temporal) |
| Rule Engine re-suscribe → recibe retain | Último estado de switch escrito en InfluxDB con timestamp actual → desfase temporal, pero el valor sigue siendo el estado real del pin |

---

#### DHT (sensor de temperatura/humedad)

Publica periódicamente cada N segundos. Los duplicados son menos problemáticos porque la serie es densa.

| Opción | Pros | Contras |
|:---|:---|:---|
| **Retain=true** | Nuevo suscriptor obtiene último valor inmediatamente | EMQX restart → retransmisión de lectura vieja con timestamp actual → punto temporalmente incorrecto en la serie. En una serie densa, el impacto es mínimo |
| **Retain=false** ← recomendado | Sin puntos temporalmente incorrectos por retransmisión | Nuevo suscriptor debe esperar el próximo ciclo de emisión (hasta 10s), aceptable para sensor periodico |
| **Timestamp en payload** (mejor opcion) | Duplicados QoS 1 se sobreescriben en InfluxDB | Requiere NTP en el ESP32, agrega complejidad al firmware |

**Conclusión:** a diferencia de switch y status, el "pro" de `Retain=true` ("nuevo suscriptor obtiene el último valor inmediatamente") nunca llega a usarse en este stack: el camino de lectura implementado para DHT no se suscribe al tópico MQTT, consulta InfluxDB directamente ([[05. Servidor MCP y LLM|05-Servidor-MCP-y-LLM]], `get_current_temperature`), que ya guarda su propio timestamp confiable por cada medición. Y si en el futuro algo *sí* leyera por suscripción MQTT directa en lugar de InfluxDB, hacerlo contra el tópico retenido sería riesgoso: el payload no lleva timestamp, así que una lectura de hace 10 horas (dispositivo caído) se entregaría como si fuera el valor actual, sin ninguna señal de que está vieja. Es decir: `Retain=true` en DHT no tiene ningún beneficio real hoy, y sí mantiene el riesgo (aunque menor, por ser serie densa) de escribir un punto con timestamp incorrecto si EMQX se reinicia. Por eso DHT pasa a `Retain=false`, igual que PIR.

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