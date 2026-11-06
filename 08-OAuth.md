# 08. OAuth: Seguridad del Servidor MCP

Esta página reúne todo lo relacionado con la autenticación del servidor MCP: por qué hace falta, cómo funciona el flujo, qué se implementó en el servidor y qué papel cumple Keycloak. El eje del proyecto es el servidor MCP ([[05. Servidor MCP y LLM|05-Servidor-MCP-y-LLM]]); Keycloak es solo la herramienta que permite tener la autenticación que exigen los clientes MCP y proteger así las tools, en especial las que operan actuadores.

---

## 1. Por qué hace falta

Para usar SensorHub desde modelos en la nube (claude.ai, ChatGPT), el servidor MCP tiene que ser alcanzable desde internet (la forma de exponerlo es una decisión de arquitectura que excede a esta documentación; ver los README de `Stack/sv-publico` y `Stack/tunel-local` del repositorio). Sin autenticación, cualquiera que conozca la URL podría consultar los sensores y operar los actuadores.

Por eso la emisión de tokens se delega en **[Keycloak](https://www.keycloak.org/)** y el servidor MCP solo los **verifica**.

---

## 2. Cómo funciona

### 2.1. OAuth 2.1 y la especificación de MCP

OAuth es el protocolo estándar para que una aplicación (el *cliente*) obtenga acceso a un recurso en nombre de un usuario sin conocer su contraseña. Participan cuatro partes:

| Parte | En SensorHub |
| :--- | :--- |
| **Usuario** | Quien tiene una cuenta en el realm `sensorhub` de Keycloak |
| **Cliente** | claude.ai, ChatGPT, Claude Code, MCP Inspector |
| **Servidor de autorización** | Keycloak: identifica al usuario y emite los tokens |
| **Servidor de recursos** | El servidor MCP: verifica el token en cada pedido |

OAuth 2.1 ([borrador IETF](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)) consolida OAuth 2.0 con las buenas prácticas de seguridad posteriores: **PKCE obligatorio** ([RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636)), sin los flujos *implicit* y *password*, `redirect_uri` exacta y tokens fuera de la URL.

La [especificación de autorización de MCP](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) pide al servidor MCP lo siguiente:

- Publicar sus *Protected Resource Metadata* ([RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728)), que indican qué servidor de autorización usar. Ante un pedido sin token, responder `401` con un `WWW-Authenticate` que apunte a esos metadatos. Así el cliente descubre solo cómo autenticarse, y al usuario le alcanza con la URL del servidor.
- Verificar que cada token haya sido emitido **para él** (la *audiencia*, [RFC 8707](https://datatracker.ietf.org/doc/html/rfc8707)) y no aceptar tokens emitidos para otro servicio.
- Recibir el token solo en el encabezado `Authorization: Bearer <token>`, nunca en la URL.

El servidor de autorización (Keycloak) publica sus propios metadatos ([RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414)) y permite que el cliente se registre solo ([*Dynamic Client Registration*](https://datatracker.ietf.org/doc/html/rfc7591), DCR).

### 2.2. Flujo completo

```mermaid
sequenceDiagram
    participant C as Cliente (claude.ai / ChatGPT)
    participant U as Usuario (navegador)
    participant M as Servidor MCP
    participant K as Keycloak (realm sensorhub)
    C->>M: POST /mcp (sin token)
    M-->>C: 401 + WWW-Authenticate (resource_metadata)
    C->>M: GET /.well-known/oauth-protected-resource/mcp
    M-->>C: authorization_servers = realm sensorhub
    C->>K: metadatos (RFC 8414) y registro (DCR)
    K-->>C: client_id
    C->>U: abre el login de Keycloak (PKCE)
    U->>K: usuario y contraseña + consentimiento
    K-->>U: 302 a la redirect_uri del cliente con el código
    U->>C: código de autorización
    C->>K: canje del código (+ code_verifier)
    K-->>C: access token (15 min) + refresh token
    C->>M: POST /mcp con Authorization: Bearer ...
    M->>M: verifica firma, emisor, vencimiento y audiencia
```

1. El cliente llama al endpoint MCP sin token y recibe `401` con la ubicación de los metadatos del recurso.
2. Los metadatos lo mandan a Keycloak, donde se registra solo.
3. Abre el login de Keycloak en el navegador. El usuario inicia sesión y, la primera vez, acepta la pantalla de consentimiento, que muestra qué cliente pide acceso.
4. El cliente canjea el código por los tokens.
5. Con el access token llama al servidor MCP, que lo verifica **sin consultar a Keycloak**: solo necesita sus claves públicas.
6. Cuando el access token vence, el cliente pide otro a Keycloak con el refresh token, sin volver a pedir login.

### 2.3. Qué se ve desde afuera

Con `U` como la URL base del servidor MCP:

```bash
U=https://mcp.sensorhub.wgr.com.ar
```

**Pedido sin token.** El servidor responde `401` e indica dónde están los metadatos. Lo mismo ocurre con un token inválido, vencido o emitido para otro servicio:

```bash
curl -si -X POST "$U/mcp" \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

```http
HTTP/2 401
www-authenticate: Bearer error="invalid_token", error_description="Authentication required", resource_metadata="https://mcp.sensorhub.wgr.com.ar/.well-known/oauth-protected-resource/mcp"
```

**Protected Resource Metadata.** Es lo único del flujo que publica el servidor MCP. Dice cuál es el recurso protegido y que lo protege el realm `sensorhub`:

```bash
curl -s "$U/.well-known/oauth-protected-resource/mcp"
```

```json
{
  "resource": "https://mcp.sensorhub.wgr.com.ar/mcp",
  "authorization_servers": ["https://auth.sensorhub.wgr.com.ar/realms/sensorhub"],
  "bearer_methods_supported": ["header"]
}
```

Desde ahí, todo lo demás (metadatos del servidor de autorización, registro, login, tokens) lo atiende Keycloak.

---

## 3. Qué se implementó en el servidor MCP

El servidor MCP **no tiene pantalla de login, no conoce a los usuarios y no guarda tokens ni sesiones**. Su parte es un verificador de tokens, en el paquete `MCP/sensorhub_mcp/auth/` (dos archivos), más el cableado en `mcp_app.py`, `main.py` y `config.py`.

### 3.1. Cableado en `mcp_app.py`

```python
from .auth import build_token_verifier, oauth_server_options

token_verifier = build_token_verifier()
mcp = MCPServer(name="SensorHub", instructions=INSTRUCTIONS, lifespan=lifespan,
                **oauth_server_options(token_verifier))
```

Con la autenticación desactivada, `build_token_verifier()` devuelve `None` y `oauth_server_options(None)` devuelve un diccionario vacío: el servidor queda abierto y no publica ningún metadato de OAuth. Con ella activada, el SDK de MCP monta lo que corresponde al servidor de recursos: exige token en los pedidos al endpoint MCP, responde el `401` con `WWW-Authenticate` y publica los *Protected Resource Metadata*.

### 3.2. `auth/__init__.py`: configuración del SDK

- **`build_token_verifier()`** arma el verificador con tres datos: el emisor esperado (`MCP_AUTH_ISSUER`), de dónde bajar las claves públicas (`MCP_AUTH_JWKS_URL`, por defecto el JWKS del emisor) y el recurso protegido (`MCP_PUBLIC_URL` + `MCP_HTTP_PATH`). Si falta `MCP_PUBLIC_URL` o `MCP_AUTH_ISSUER`, lanza `AuthConfigError` y **el servidor no arranca**: una configuración incompleta no deja el servidor abierto por error.
- **`oauth_server_options()`** devuelve los argumentos de `MCPServer`: el verificador (`token_verifier`) y `AuthSettings` con el emisor, la URL del recurso y `validate_token_resource=True`. Esta opción hace que el SDK compruebe en cada llamada que el token sea para este endpoint (RFC 8707).

### 3.3. `auth/verifier.py`: `KeycloakTokenVerifier`

Keycloak firma los access tokens como **JWT con RS256** y publica sus claves públicas (JWKS). En cada pedido, el verificador:

```python
signing_key = self._jwks.get_signing_key_from_jwt(token)
jwt.decode(token, signing_key.key,
           algorithms=["RS256"], issuer=self.issuer, audience=self.resource_url,
           options={"require": ["exp", "iat", "iss", "aud", "sub"]})
```

| Comprobación | Qué evita |
| :--- | :--- |
| **Firma** con la clave pública de Keycloak | Tokens fabricados o alterados |
| **Algoritmo fijo en RS256** | Aceptar tokens firmados con `none` o con HS256 usando la clave pública como secreto |
| **Emisor** (`iss`) = el realm configurado | Tokens de otro Keycloak u otro realm |
| **Vencimiento** (`exp`) | Tokens viejos |
| **Audiencia** (`aud`) = el endpoint MCP | Tokens emitidos para otro servicio del mismo realm (*token passthrough*) |
| **Claims obligatorios** (`exp`, `iat`, `iss`, `aud`, `sub`) | Tokens incompletos |
| **`typ` = `Bearer`** | Usar un ID token como access token |

Cualquier falla devuelve `None`, y el SDK responde `401`. Esto incluye no poder bajar el JWKS: ante la duda, el servidor **rechaza**.

Otros detalles:

- **Claves en caché.** Se piden una vez y se guardan una hora; si llega un token firmado con una clave desconocida (Keycloak rotó sus claves), se vuelven a pedir. `PyJWKClient` es síncrono, así que la verificación corre en un hilo aparte (`anyio.to_thread`) para no bloquear al servidor.
- **Sin estado.** No se guarda nada: cualquier réplica puede verificar cualquier token y un reinicio no desconecta a nadie.
- **No depende de que Keycloak esté arriba para arrancar.** Las claves se piden con el primer token, no al iniciar.
- **Qué devuelve.** Un `AccessToken` del SDK con el cliente (`azp`), los scopes, el vencimiento y el sujeto (`sub`). Las tools hoy no lo usan: la autorización es todo o nada.
- **Dependencia nueva:** `PyJWT[crypto]` (`requirements.txt`), que trae RS256.

### 3.4. Configuración

| Variable | Dónde | Propósito |
| :--- | :--- | :--- |
| `MCP_AUTH_ENABLED` | `MCP/.env` | `true` por defecto. Con `false` el servidor queda abierto, solo para desarrollo |
| `MCP_PUBLIC_URL` | `MCP/.env` | URL pública del servidor, sin path. Con `MCP_HTTP_PATH` es la audiencia que tienen que traer los tokens |
| `AUTH_PUBLIC_URL`, `KC_REALM` | `MCP/.env` | URL pública de Keycloak y su realm. El `docker-compose.yml` arma con ellos `MCP_AUTH_ISSUER` (`AUTH_PUBLIC_URL/realms/KC_REALM`) |
| `MCP_AUTH_JWKS_URL` | `docker-compose.yml` | Las claves públicas se bajan por la red interna (`http://sensorhub_keycloak:8080/realms/<realm>/protocol/openid-connect/certs`), sin pasar por el dominio público |

Al arrancar, `main.py` registra en el log `Autenticación: OAuth 2.1 con Keycloak (issuer ...)`. Que la desactivación sea explícita (y que `MCP_AUTH_ENABLED` valga `true` por defecto) evita que olvidar la variable deje el servidor expuesto.

---

## 4. Keycloak

Keycloak corre en el mismo `MCP/docker-compose.yml`, con su propia base Postgres. Su configuración completa, paso a paso, está en [`MCP/keycloak/configurar-keycloak.md`](https://github.com/tpII/2026-g4-sensorhub/blob/main/MCP/keycloak/configurar-keycloak.md) del repositorio.

| Servicio | Qué hace |
| :--- | :--- |
| `keycloak-db` | Postgres en el volumen `sensorhub_keycloak_db`: guarda los clientes registrados, los usuarios, las sesiones y las claves de firma |
| `keycloak` | El servidor de autorización. Hacia internet se publica por Traefik en `AUTH_PUBLIC_URL`; la consola de administración responde solo en la máquina del servidor (`http://localhost:8081`) |

### 4.1. El realm `sensorhub`

La configuración del realm está versionada en `MCP/keycloak/realm-sensorhub.json`. Keycloak arranca con `--import-realm`: **la primera vez**, con la base vacía, crea el realm con todo configurado; si ya existe, no lo toca. Las URLs dependientes del entorno (`${AUTH_PUBLIC_URL}` y `${MCP_RESOURCE_URL}`) se completan con el `.env`. El JSON incluye un usuario de demostración (`demo`) para poder probar al instante: como el archivo está en el repositorio, hay que cambiarle la contraseña o borrarlo antes de exponer el servicio. Los demás usuarios los da de alta un administrador desde la consola.

Qué trae configurado el realm:

| Aspecto | Configuración | Motivo |
| :--- | :--- | :--- |
| **Audiencia** | Client scope por defecto `sensorhub-mcp`, con un mapper que agrega `aud` = endpoint MCP | Keycloak no pone esa audiencia por su cuenta, y sin ella el servidor MCP rechaza todos los tokens. Como el scope es por defecto, lo reciben también los clientes que se registran solos |
| **Registro de clientes (DCR)** | Anónimo y abierto: se quitó la política *Trusted Hosts* | Los clientes MCP no traen un `client_id` de este servidor: se registran solos la primera vez, y el objetivo es que cualquier cliente pueda conectarse |
| **Consentimiento** | Obligatorio para los clientes registrados | Cada cliente nuevo muestra su nombre y qué pide, antes de recibir acceso. Es la defensa principal frente al registro abierto |
| **PKCE `S256`** | Obligatorio para todos los clientes (*client policy*) | Lo exige OAuth 2.1 |
| **Usuarios** | Sin registro propio ni recuperación de contraseña. Sin roles | Quien tiene un usuario habilitado accede a todas las tools |
| **Fuerza bruta** | Tras 5 contraseñas incorrectas, espera creciente de hasta 15 min | Protege el login, que queda en internet |
| **Vencimientos** | Access token de 15 min; sesión de hasta 90 días (30 de inactividad); el refresh token vale lo que la sesión | Tokens de acceso de vida corta, sin que los conectores pidan login seguido |
| **Emisor fijo** | *Frontend URL* del realm = `AUTH_PUBLIC_URL`, y Keycloak sin hostname global (`KC_HOSTNAME_STRICT=false`) | El emisor de los tokens es siempre `https://<dominio-auth>/realms/sensorhub`. Con un hostname global, el realm `master` (el de la consola) también usaría el dominio público, que Traefik no publica, y la consola local no cargaría |

### 4.2. Qué se publica de Keycloak

Traefik solo deja pasar al dominio de Keycloak lo necesario para el flujo: el realm `sensorhub`, los archivos estáticos del login y los metadatos de RFC 8414. **La consola de administración y el realm `master` no se publican en internet.**

---

## 5. Alternativas evaluadas

| Alternativa | Por qué no |
| :--- | :--- |
| **Token secreto en el path de la URL** (`https://dominio/<token>/mcp`) | Era lo más simple y funciona con cualquier cliente, pero la credencial *es* la URL: para cambiarla hay que editar el conector en cada cliente. Además, la URL queda en historiales y logs, y la especificación prohíbe llevar el token en la URL. No es un mecanismo del estándar |
| **Token fijo en el encabezado `Authorization`** | Los clientes en la nube no lo obtienen así: siguen el descubrimiento y el flujo OAuth |
| **Servidor de autorización dentro del propio servidor MCP** | El SDK ofrece `OAuthAuthorizationServerProvider` para hacerlo, pero obliga a mantener en el proyecto la pantalla de login, la protección contra fuerza bruta, la emisión y revocación de tokens, el registro de clientes y la gestión de usuarios. La [documentación del SDK](https://py.sdk.modelcontextprotocol.io/run/authorization/) recomienda separar los dos servidores |
| **Keycloak** (elegida) | Implementa lo que pide la especificación de MCP (metadatos, DCR, PKCE, JWT con claves publicadas) y tiene una [guía oficial para MCP](https://www.keycloak.org/securing-apps/mcp-authz-server). Se configura sin código, permite varios usuarios y cerrar sesiones o revocar clientes desde su consola. A cambio suma dos contenedores al compose |

---

## 6. Otras medidas de seguridad del servidor

Además de la autenticación, el servidor aplica estas medidas, documentadas en sus propias secciones:

- **Protección contra DNS rebinding:** validación de los encabezados `Host` y `Origin` ([[05. Servidor MCP y LLM|05-Servidor-MCP-y-LLM]], sección 3.1). El dominio público tiene que figurar en `MCP_ALLOWED_HOSTS` y `MCP_ALLOWED_ORIGINS`.
- **Validación del `device_id`:** evita la inyección de consultas Flux ([[05. Servidor MCP y LLM|05-Servidor-MCP-y-LLM]], sección 3.2).
- **Credenciales del servidor hacia el broker:** el MCP se conecta a EMQX con su propio usuario MQTT ([[04. Infraestructura y Pipeline|04-Infraestructura-y-Pipeline-EMQX-InfluxDB]], sección 2.1).

---

## 7. Limitaciones y pendientes

- **Revocación con demora.** Al deshabilitar un usuario o cerrar sus sesiones, ya no puede renovar tokens, pero el access token que tenga sigue valiendo hasta que vence (15 minutos como máximo), porque el servidor MCP no consulta a Keycloak en cada pedido.
- **Sin permisos por tool.** Todos los usuarios pueden usar todas las tools. Si hiciera falta, por ejemplo, un usuario de solo lectura, se podría definir un scope en Keycloak y exigirlo en las tools que operan actuadores.
- **Registro abierto.** Cualquiera puede registrar un cliente con cualquier nombre. La defensa es el consentimiento: hay que rechazar los pedidos que no se iniciaron desde un cliente propio y revisar de vez en cuando los clientes registrados.
- **DCR está marcado como obsoleto.** La revisión 2026-07-28 de la especificación recomienda CIMD (*Client ID Metadata Documents*) y mantiene DCR solo por compatibilidad. claude.ai y ChatGPT siguen usando DCR, y los metadatos del realm no declaran soporte de CIMD.
- **Configuración fija al importar.** El JSON solo se aplica al crear el realm. Si después se cambia `AUTH_PUBLIC_URL` o `MCP_PUBLIC_URL`, hay que actualizar la *Frontend URL* y la audiencia desde la consola, o borrar el volumen y volver a importar.
- **Una instancia de Keycloak.** El servidor MCP puede correr en varias réplicas, pero Keycloak corre en una sola. Si se cae, los tokens ya emitidos siguen funcionando hasta vencer, pero no se pueden iniciar sesiones nuevas ni renovar tokens.

> 📖 **Documentación de referencia:**
>
> - [Especificación MCP 2026-07-28 — Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) y [Security Best Practices](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices)
> - [Keycloak como servidor de autorización de MCP](https://www.keycloak.org/securing-apps/mcp-authz-server) y [registro de clientes en Keycloak](https://www.keycloak.org/securing-apps/client-registration)
> - [SDK de Python v2 — Authorization](https://py.sdk.modelcontextprotocol.io/run/authorization/)
> - [Claude — Authentication for connectors](https://claude.com/docs/connectors/building/authentication)
> - [OpenAI Apps SDK — Authentication](https://developers.openai.com/apps-sdk/build/auth)
> - [OAuth 2.1 (borrador IETF)](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/), [RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728), [RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414), [RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591), [RFC 8707](https://datatracker.ietf.org/doc/html/rfc8707), [RFC 7636 (PKCE)](https://datatracker.ietf.org/doc/html/rfc7636)
