# Guía: ESP32 + Edge Gateway en una PC remota, backend en la laptop vía Cloudflare Tunnel

Guía en **Windows PowerShell** para separar Edifika en dos máquinas:

- **Laptop (casa):** el backend completo (`Edifika-IoT-Platform/docker-compose.full.yml`) publicado con Cloudflare Tunnel.
- **PC del edificio:** solo Mosquitto, el Edge Gateway y el ESP32 conectado por USB. Hace el papel de la Raspberry Pi.

```text
┌──────────── PC DEL EDIFICIO ─────────────────────────────┐            ┌──────────── LAPTOP (CASA) ───────────────┐
│                                                          │            │                                          │
│ ESP32 ─Wi-Fi/MQTT :1883─▶ Mosquitto ─▶ Edge Gateway :8000│            │                                          │
│                                          │        │      │            │                                          │
│                     HTTPS (sync) ────────┘        │      │            │                                          │
│                                                   │      │            │                                          │
│      AMQP ─▶ host.docker.internal:5672            │      │            │                                          │
│               └─ cloudflared access tcp ◀─────────┘      │            │                                          │
└───────────────────────┬──────────────────────────────────┘            │                                          │
                        │  https://<api>.trycloudflare.com  ──────────▶ │ cloudflared ─▶ API Gateway :8080 ─▶ access :8089
                        │  https://<amqp>.trycloudflare.com ──────────▶ │ cloudflared ─▶ RabbitMQ :5672 ─▶ microservicios
                        └──────────────────────────────────────────────▶└──────────────────────────────────────────┘
```

Puntos clave del diseño:

- **El ESP32 nunca sale a internet.** Habla por MQTT con el Mosquitto de la PC del edificio, en la red local.
- **El Edge es el único que habla con la laptop**, por dos canales distintos:

  | Canal | Variable del Edge | Destino | Cómo cruza internet |
  |---|---|---|---|
  | Sincronización de caché (HTTP) | `EDGE_SYNC_BASE_URL` + `EDGE_SYNC_API_KEY` | `GET /api/v1/edge/sync` en IoT Access Management | Túnel **HTTP** del API Gateway (8080), que enruta `/api/v1/edge/**` a `access` y deja pasar el `Authorization` |
  | Eventos y órdenes (AMQP) | `EDGE_AMQP_URL` | RabbitMQ: publica en `edifika.events`, consume de `edifika.edge.commands` | Túnel **TCP** de 5672 + `cloudflared access tcp` en la PC del edificio |

- **AMQP necesita `cloudflared` en los dos lados.** Un túnel TCP de Cloudflare no acepta conexiones directas: el cliente debe correr `cloudflared access tcp`, que abre un puerto local y lo reenvía por el túnel. El contenedor del Edge se conecta a ese puerto vía `host.docker.internal`. Es el mismo patrón que ya se probó para MQTT en `Edifika-IoT-Platform/EXPOSICION-CLOUDFLARE.md`.
- **El MQTT no se tuneliza.** El broker de los ESP32 es el local de la PC del edificio.

---

## Parte A: Laptop (backend)

### A.1 Levantar el backend sin el Edge

En este escenario el Edge **no** corre en la laptop: no actives el perfil `edge`.

```powershell
Set-Location C:\Users\nanak\Dev\iot\Edifika-IoT-Platform
docker compose -f docker-compose.full.yml up -d
docker ps --format "table {{.Names}}\t{{.Status}}"
```

Espera a que `postgres` y `rabbitmq` estén `healthy` y los servicios Java en `Up` (~30–60 s).
Si un `edge-gateway` local quedó corriendo de antes, detenlo, porque usaría el mismo `GATEWAY_ID`:

```powershell
docker compose -f docker-compose.full.yml --profile edge stop edge-gateway
```

### A.2 Registrar el Edge Gateway y obtener su API key

La API key se entrega **una sola vez**, al registrar el gateway (detalle en `Edifika-IoT-Platform/DESPLIEGUE.md`, paso 1.4).
Si ya lo registraste antes y tienes la key en `Edifika-IoT-Platform/.env` (`GATEWAY_API_KEY`), sáltate este paso.

```powershell
$api = "http://localhost:8080"

# 1) Token de administrador
$token = (Invoke-RestMethod -Method Post "$api/api/v1/authentication/sign-in" -ContentType "application/json" `
  -Body '{"email":"admin@edifika.com","password":"Edifika#2026"}').token
$auth = @{ Authorization = "Bearer $token" }

# 2) Edificio (si no tienes uno). Anota su id.
Invoke-RestMethod -Method Post "$api/api/v1/residential/buildings" -Headers $auth -ContentType "application/json" `
  -Body '{"name":"Torre A","address":"Av. Principal 123","district":"Miraflores","city":"Lima"}'

# 3) Registrar el gateway. gatewayCode = GATEWAY_ID que usará la PC del edificio.
Invoke-RestMethod -Method Post "$api/api/v1/iot/gateways" -Headers $auth -ContentType "application/json" `
  -Body '{"gatewayCode":"edge-gateway-01","buildingId":<idBuilding>,"name":"Gateway Torre A"}'
# → { "gatewayId": ..., "gatewayCode": "edge-gateway-01", "apiKey": "..." }   ← guarda apiKey
```

Si la perdiste, rótala con `POST /api/v1/iot/gateways/{id}/rotate-api-key`.

### A.3 Abrir los dos túneles

Cada uno en su propia terminal, y déjalas abiertas:

```powershell
# Terminal 1: API Gateway (lo usan también la web y la app)
cloudflared tunnel --no-autoupdate --url http://localhost:8080

# Terminal 2: RabbitMQ AMQP (lo usa el Edge)
cloudflared tunnel --no-autoupdate --url tcp://localhost:5672
```

Anota las dos URLs `https://<palabras>.trycloudflare.com` que imprimen:

- `<HOST_API>` → túnel del 8080
- `<HOST_AMQP>` → túnel del 5672

> Las Quick Tunnels cambian de URL **cada vez que reinicias `cloudflared`**. Si pasa, actualiza la configuración
> de la PC del edificio (B.2 y B.3). Para URLs fijas usa un *Named Tunnel* (sección 5 de `EXPOSICION-CLOUDFLARE.md`).

### A.4 Verificar desde la laptop

```powershell
# Se espera 401: el túnel llega al API Gateway y este exige credenciales
Invoke-WebRequest https://<HOST_API>/api/v1/edge/sync -SkipHttpErrorCheck | Select-Object StatusCode
```

---

## Parte B: PC del edificio (Edge Gateway)

Requisitos: Docker Desktop, `cloudflared` (`winget install --id Cloudflare.cloudflared -e`) y el repo
`Edifika-Microservice-IoT-Gateway` clonado. Esta PC no necesita el resto de repos.

### B.1 Abrir el acceso TCP a RabbitMQ

En una terminal que quede abierta:

```powershell
cloudflared access tcp --hostname <HOST_AMQP> --url localhost:5672
```

`<HOST_AMQP>` va **sin** `https://`. Esto deja RabbitMQ de la laptop disponible en `localhost:5672` de esta PC.
Desde los contenedores se llega como `host.docker.internal:5672`.

Prueba rápida de que el puerto responde:

```powershell
Test-NetConnection localhost -Port 5672
```

### B.2 Configurar el `.env` del Edge

```powershell
Set-Location <ruta>\Edifika-Microservice-IoT-Gateway
Copy-Item .env.example .env
```

Edita `.env`:

```dotenv
GATEWAY_ID=edge-gateway-01                     # igual al gatewayCode registrado en A.2
SERVICE_TOKEN=<token para la API local del Edge, invéntalo>
TIMEZONE=America/Lima
MQTT_HOST=mosquitto                            # broker local de esta PC
SYNC_BASE_URL=https://<HOST_API>               # API Gateway de la laptop, sin "/" al final
SYNC_API_KEY=<apiKey de A.2>
AMQP_URL=amqp://edifika:edifika-dev@host.docker.internal:5672/
```

Las credenciales de `AMQP_URL` son `RABBITMQ_USER` / `RABBITMQ_PASSWORD` del `.env` de la laptop
(por defecto `edifika` / `edifika-dev`, no `guest`).

### B.3 Levantar Mosquitto y el Edge

```powershell
docker compose --profile broker up --build -d
docker compose ps
```

No actives `cloud-local`: RabbitMQ está en la laptop. Este compose también arranca `mock-cloud`, porque el Edge
depende de él para iniciar. Queda encendido pero sin uso, ya que `SYNC_BASE_URL` apunta a la laptop.

Si cambias el `.env` (por ejemplo, porque cambió la URL de un túnel), recrea el Edge:

```powershell
docker compose up -d --force-recreate edge-gateway
```

### B.4 Verificar la conexión con el backend

```powershell
docker compose logs -f edge-gateway
```

Lo que debes ver:

- `Connected to MQTT broker mosquitto:1883`
- `Cache synchronised to version ...` → el sync HTTP con la laptop funciona.
- Sin errores de `pika` / AMQP → RabbitMQ conectado.

```powershell
Invoke-RestMethod http://localhost:8000/health
```

En la laptop, en el panel de RabbitMQ (`http://localhost:15672`, `edifika` / `edifika-dev`), pestaña **Connections**,
debe aparecer la conexión del Edge. En **Queues** debe existir `edge.edge-gateway-01.commands`.

### B.5 Firewall para el ESP32

El ESP32 entra a Mosquitto por la IP local de esta PC. En PowerShell **como administrador**:

```powershell
New-NetFirewallRule -DisplayName "Edifika MQTT 1883" -Direction Inbound -Protocol TCP -LocalPort 1883 -Action Allow -Profile Private,Public
```

---

## Parte C: ESP32 (conectado a la PC del edificio)

### C.1 IP de la PC del edificio

```powershell
ipconfig
```

Usa la **Dirección IPv4** del adaptador Wi-Fi (no `vEthernet`). El ESP32 y esta PC deben estar en la misma red
Wi-Fi de **2.4 GHz**, y la red no debe aislar a los clientes entre sí (las redes de invitados suelen hacerlo).

### C.2 `Secrets.h`

En el repo `firmware`, crea `src\config\Secrets.h` a partir de `Secrets.example.h` si no existe:

```cpp
constexpr const char* WIFI_SSID = "<red 2.4 GHz del edificio>";
constexpr const char* WIFI_PASSWORD = "<contraseña>";
constexpr const char* MQTT_BROKER_HOST = "<IPv4 de la PC del edificio>";   // NO la laptop ni un túnel
constexpr uint16_t MQTT_BROKER_PORT = 1883;
```

### C.3 Compilar, flashear y monitor

```powershell
Set-Location <ruta>\firmware

# Solo la primera vez
mise exec arduino-cli@1.5.1 -- arduino-cli core update-index
mise exec arduino-cli@1.5.1 -- arduino-cli core install esp32:esp32
mise exec arduino-cli@1.5.1 -- arduino-cli lib install ArduinoJson "DHT sensor library" "Adafruit Unified Sensor" "Adafruit SSD1306" "Adafruit GFX Library" MFRC522 "LiquidCrystal I2C" ESP32Servo HX711 PubSubClient

mise exec arduino-cli@1.5.1 -- arduino-cli board list                                  # ver el COM
mise exec arduino-cli@1.5.1 -- arduino-cli compile -b esp32:esp32:esp32 .
mise exec arduino-cli@1.5.1 -- arduino-cli upload -p COM3 -b esp32:esp32:esp32 .
mise exec arduino-cli@1.5.1 -- arduino-cli monitor -p COM3 -c baudrate=115200
```

Notas:

- Si la subida se queda en `Connecting....`, mantén presionado **BOOT**.
- Cierra el monitor antes de volver a flashear.
- Si no entra en la partición, agrega `--board-options PartitionScheme=huge_app`.

En el monitor verás los dos nodos lógicos con sus códigos de emparejamiento:

```text
Nodo entrada esp32-xxxxxx    MAC XX:XX:XX:XX:XX:XX  codigo NNNN
Nodo sala    esp32-xxxxxx-r  MAC XX:XX:XX:XX:XX:XX  codigo NNNN
```

---

## Parte D: Adoptar el nodo y probar de punta a punta

1. **Descubrimiento.** Al conectarse, el ESP32 se anuncia (`announce`). El Edge lo deja **pendiente** y publica
   `DeviceDiscovered` en RabbitMQ, que llega a IoT Access Management en la laptop. La OLED muestra `Sin registrar`
   con los códigos `E <código>` y `S <código>`.
2. **Adopción desde la nube.** Desde la Web Application (módulo IoT, dispositivos descubiertos), adopta los dos
   nodos con el código que muestra la OLED. También puedes registrarlos por API con `POST /api/v1/iot/devices`
   (ejemplo en el `README.md` del repo `firmware`).
3. **Sincronización.** El Edge recibe el dispositivo en el siguiente sync (≤ 60 s, o antes si la nube envía
   `SyncRequested` por AMQP). La OLED cambia a `ok` en ese nodo.

   > No registres el nodo con la API local del Edge (`POST localhost:8000/api/v1/devices`). Ese registro es
   > solo local y la nube no lo conocería.

4. **Tarjeta.** Registra la tarjeta RFID del residente desde la web o la app. El UID aparece en el monitor
   serie al pasarla: `Tarjeta: 4DA9719E`. Tras el siguiente sync, el Edge la tiene en caché.
5. **Prueba.** Pasa la tarjeta:
   - **En el nodo:** `Validando...`, luego `Acceso concedido` y se abre el relé. La decisión la toma el Edge localmente.
   - **En la laptop:** el evento de acceso llega por AMQP a IoT Access Management y aparece en la auditoría de
     accesos de la web. Las lecturas de temperatura y humedad llegan a IoT Telemetry.

Para revisar en la PC del edificio lo que decidió el Edge y lo que tiene pendiente de enviar:

```powershell
$h = @{ Authorization = "Bearer <SERVICE_TOKEN del .env>" }
Invoke-RestMethod http://localhost:8000/api/v1/devices -Headers $h
Invoke-RestMethod http://localhost:8000/api/v1/access-attempts -Headers $h
Invoke-RestMethod http://localhost:8000/api/v1/outbox -Headers $h     # eventos aún no confirmados por RabbitMQ
```

### Prueba de resiliencia (opcional)

Cierra la terminal de `cloudflared access tcp` (B.1) y pasa una tarjeta ya sincronizada:

- La puerta **sigue abriendo**, porque el Edge decide con su caché.
- Los eventos se acumulan en la outbox.
- Al reabrir `cloudflared access tcp`, el Edge los entrega a RabbitMQ sin duplicados.

---

## Problemas frecuentes

| Síntoma | Causa probable | Qué hacer |
|---|---|---|
| Logs del Edge: sync con `HTTP 401` | `SYNC_API_KEY` incorrecta o `GATEWAY_ID` distinto del `gatewayCode` | Revisa B.2; rota la key si hace falta (A.2) |
| Logs del Edge: sync con error de conexión o `HTTP 530`/`502` | Cambió la URL del túnel del API o la laptop está apagada | Actualiza `SYNC_BASE_URL` y recrea el Edge |
| Errores de `pika` / `Connection refused` a `host.docker.internal:5672` | `cloudflared access tcp` no está corriendo o cambió `<HOST_AMQP>` | Reabre B.1 con el hostname actual |
| Error de AMQP `ACCESS_REFUSED` | Usuario o contraseña de RabbitMQ | Usa los de `RABBITMQ_USER` / `RABBITMQ_PASSWORD` de la laptop |
| El nodo nunca sale de `Sin registrar` | No se adoptó en la nube o el sync aún no corre | Parte D, pasos 2 y 3; revisa que el sync funcione (B.4) |
| Monitor: `sin conexion con el broker` | IP mal en `Secrets.h`, firewall o redes distintas | C.1, C.2 y B.5 |
| `Gateway no disponible` en la OLED | El Edge no respondió en 5 s | `docker compose logs edge-gateway`; ¿Mosquitto está arriba (`--profile broker`)? |
| `Acceso denegado` con tarjeta registrada | La tarjeta aún no llegó a la caché | Espera el sync y revisa `GET localhost:8000/api/v1/credentials` |

---

## Seguridad

Esto es para pruebas y demos:

- Las URLs de Quick Tunnel son públicas. Cualquiera que tenga `<HOST_AMQP>` y corra `cloudflared access tcp`
  llega a RabbitMQ, protegido solo por usuario y contraseña. Cambia `RABBITMQ_PASSWORD` si lo dejarás expuesto
  más que unas horas, y cierra los túneles al terminar.
- El `.env` del Edge contiene la API key del gateway: no lo subas al repositorio (ya está en `.gitignore`).

---

## Apagar

PC del edificio:

```powershell
Set-Location <ruta>\Edifika-Microservice-IoT-Gateway
docker compose --profile broker down          # agrega -v para borrar la caché SQLite y el estado de Mosquitto
# y cierra la terminal de "cloudflared access tcp"
```

Laptop:

```powershell
Get-Process cloudflared | Stop-Process
Set-Location C:\Users\nanak\Dev\iot\Edifika-IoT-Platform
docker compose -f docker-compose.full.yml down
```
