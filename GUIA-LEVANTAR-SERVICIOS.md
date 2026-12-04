# Guía para levantar todos los servicios de Edifika

Guía rápida en **Windows PowerShell** para levantar y verificar todo el ecosistema Edifika desde `C:\Users\nanak\Dev\iot`:

1. **Backend + Infraestructura + Edge Gateway** (14 contenedores Docker)
2. **Nodo IoT de doble identidad** (simulador Python, ESP32 físico o Wokwi)
3. **Webapp de administración** (Angular en `:4200`)
4. **App móvil** (Flutter conectada por USB/ADB)

```text
ESP32 / Simulador ──MQTT :1883──▶ Mosquitto ──▶ Edge Gateway :8000 ──AMQP──▶ RabbitMQ ──▶ Microservicios
                                                     └──HTTP sync──▶ Access :8089
Webapp (:4200) / App móvil (adb :8080) ──HTTP──▶ API Gateway :8080 ──▶ Microservicios (:8081–8090) ──▶ PostgreSQL :5432
```

---

## Mapa de servicios y puertos

| Servicio | Puerto | Descripción |
|---|---|---|
| `postgres` | `5432` | PostgreSQL 17 / TimescaleDB (bases de todos los microservicios) |
| `rabbitmq` | `5672` / `15672` | Broker AMQP (panel web en `http://localhost:15672`) |
| `mosquitto` | `1883` | Broker MQTT para placas ESP32 / simulador |
| `edge-gateway` | `8000` | Gateway local IoT (perfil `edge`, requiere `GATEWAY_API_KEY` en `.env`) |
| `api-gateway` | **`8080`** | Punto de entrada único `/api/v1/**` |
| `iam` | `8081` | Autenticación, JWT, usuarios y roles |
| `residential` | `8082` | Edificios, unidades y residentes |
| `reservation` | `8083` | Áreas comunes y reservas |
| `payment` | `8084` | Deudas y pagos (`simulated` por defecto; opcional Culqi) |
| `communications` | `8085` | Comunicados |
| `forum` | `8086` | Foro / Community Wall |
| `notification` | `8087` | *(Opcional, perfil `notifications`)* requiere `FIREBASE_CREDENTIALS` |
| `report` | `8088` | Reportes |
| `access` | `8089` | Control de acceso IoT, tarjetas RFID y reservas de puerta |
| `telemetry` | `8090` | Lecturas de sensores y alertas IoT |
| **Webapp (Angular)** | **`4200`** | Panel web de administración (`FrontEnd/`) |

---

## Requisitos previos

- **Docker Desktop** abierto y corriendo.
- **`mise`** con las versiones del proyecto ya instaladas (`mise ls`):
  - `node@26.13.0` (Webapp)
  - `flutter@3.38.10` (App móvil)
  - `arduino-cli@1.5.1` (Firmware ESP32)
  - `python@3.12.16` (Simulador dual-node)
- **Android SDK (`adb`)** para instalar y probar la app móvil en el teléfono por USB.
- Archivo `Edifika-IoT-Platform/.env` creado (a partir de `.env.example`) con `GATEWAY_API_KEY` configurado.

---

## Paso 1: Levantar todo el backend en Docker

> **Importante:** si tu `Edifika-IoT-Platform/.env` tiene un `EDGE_SYNC_BASE_URL` apuntando a un túnel temporal de Cloudflare ya caído, definir `$env:EDGE_SYNC_BASE_URL = "http://access:8089"` en la sesión de PowerShell lo sobreescribe sin modificar `.env`.

```powershell
Set-Location C:\Users\nanak\Dev\iot\Edifika-IoT-Platform

$env:EDGE_SYNC_BASE_URL = "http://access:8089"
docker compose -f docker-compose.full.yml --profile edge up -d
```

### Verificar que los 14 contenedores estén arriba

```powershell
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

Debes ver `healthy` en `postgres`, `rabbitmq`, `mosquitto` y `edge-gateway`, y `Up` en el resto (espera ~30–60 s a que terminen de arrancar los servicios Java).

### Reconstruir un servicio puntual tras cambios de código

```powershell
# Ejemplo: reconstruir solo api-gateway
docker compose -f docker-compose.full.yml up -d --build --no-deps api-gateway
```

> **Notas del stack:**
> - **Pagos:** por defecto arranca con `PAYMENT_GATEWAY_PROVIDER=simulated`. Para pagos reales con Culqi, agrega `PAYMENT_GATEWAY_PROVIDER=culqi` y `CULQI_SECRET_KEY=sk_...` en `.env`.
> - **Notificaciones (opcional):** solo si tienes credenciales de Firebase, agrega `--profile notifications` al comando `docker compose`.
> - **Seed de IAM en BD vacía:** en `main`, las contraseñas semilla vienen vacías por defecto; en una base nueva define `SEED_ADMIN_PASSWORD` y `SEED_OWNER_PASSWORD` en el entorno.

---

## Paso 2: Levantar el nodo IoT (doble nodo: entrada + sala)

### Opción A — Simulador sin hardware (`dual_node_sim.py`)

Simula una placa ESP32 con dos identidades sobre la misma MAC (`esp32-32516c` entrada + `esp32-32516c-r` sala recreativa):

```powershell
Set-Location C:\Users\nanak\Dev\iot\firmware

# Solo la primera vez: crear venv e instalar paho-mqtt
mise exec python@3.12.16 -- python -m venv .venv
.\.venv\Scripts\pip install paho-mqtt

# Ejecutar el simulador (MAC de la placa real: códigos 7892 y 8539)
.\.venv\Scripts\python -u tools\dual_node_sim.py --mac 28:05:A5:32:51:6C
```

Para simular el pase de una tarjeta RFID desde otra terminal (o escribir `tap <UID>` directo en la consola del simulador):

```powershell
# Tarjeta del inquilino (04C0FFEE) o del propietario (4DA9719E)
docker exec edifika-iot-platform-mosquitto-1 mosquitto_pub -t edifika-sim/esp32-32516c/control -m "tap 04C0FFEE"
```

### Opción B — Compilar / flashear el ESP32 físico

```powershell
Set-Location C:\Users\nanak\Dev\iot\firmware

# Compilar
mise exec arduino-cli@1.5.1 -- arduino-cli compile -b esp32:esp32:esp32 .

# Subir a la placa (reemplaza COM3 por el puerto real)
mise exec arduino-cli@1.5.1 -- arduino-cli upload -p COM3 -b esp32:esp32:esp32 .
```

### Opción C — Simulación en Wokwi (sin backend)

Sube todos los archivos de `firmware/wokwi/` a un proyecto ESP32 en Wokwi. Comandos en el Monitor serie: `ayuda`, `reservar [#RRGGBB]`, `libre`, `color #RRGGBB`, `invitar <uid>`, `quitar <uid>`, `tarjetas`.

---

## Paso 3: Levantar la Webapp (Angular)

```powershell
Set-Location C:\Users\nanak\Dev\iot\FrontEnd

# Solo si faltan paquetes tras un git pull
mise exec node@26.13.0 -- npx -y pnpm install --frozen-lockfile --config.strict-dep-builds=false

# Levantar en http://localhost:4200 (apunta a http://localhost:8080/api/v1)
mise exec node@26.13.0 -- npm start -- --port 4200 --host localhost
```

Abre `http://localhost:4200` e inicia sesión con la cuenta de **administrador** (la webapp bloquea cuentas de residente).

### Pruebas de la Webapp

```powershell
Set-Location C:\Users\nanak\Dev\iot\FrontEnd

# Build de producción
mise exec node@26.13.0 -- npm run build

# Tests unitarios (usando Microsoft Edge headless)
$env:CHROME_BIN = "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"
mise exec node@26.13.0 -- npx ng test --watch=false --browsers=ChromeHeadless
```

> **Si se despliega en Vercel:**
> - **Mismo origen (sin CORS):** cambia en `FrontEnd/vercel.json` el rewrite de `/api/v1/:path*` para que apunte a `https://<tu-api-gateway>/api/v1/:path*`.
> - **Llamada directa al ApiGateway:** asegúrate de tener `CORS_ALLOWED_ORIGINS` con tu dominio de Vercel (o `https://*.vercel.app`) y el filtro deduplicador de CORS en `Edifika-ApiGateway`.

---

## Paso 4: Levantar e instalar la App Móvil (Flutter + ADB)

1. Conecta el teléfono por USB con **Depuración USB** activada y la pantalla desbloqueada.
2. Verifica conexión y redirige el puerto del API Gateway al teléfono:

```powershell
adb devices -l
adb reverse tcp:8080 tcp:8080
```

3. Compila e instala la APK apuntando al Gateway local:

```powershell
Set-Location C:\Users\nanak\Dev\iot\Edifika-MobileApp\edifika_mobile

mise exec flutter@3.38.10 -- flutter build apk --debug --dart-define=API_BASE_URL=http://localhost:8080/api/v1
adb install -r build\app\outputs\flutter-apk\app-debug.apk
```

4. *(Opcional)* Correr tests y análisis estático de Flutter:

```powershell
Set-Location C:\Users\nanak\Dev\iot\Edifika-MobileApp\edifika_mobile
mise exec flutter@3.38.10 -- flutter analyze
mise exec flutter@3.38.10 -- flutter test

# Si modificas modelos freezed/json_serializable:
mise exec flutter@3.38.10 -- dart run build_runner build --force-jit --delete-conflicting-outputs
```

---

## Verificación rápida del entorno completo

```powershell
# 1. Contenedores arriba
docker ps --format "table {{.Names}}\t{{.Status}}"

# 2. Sincronización del Edge Gateway (debe mostrar "Cache synchronised")
docker logs edifika-iot-platform-edge-gateway-1 --tail 15

# 3. API Gateway respondiendo (401/403 indica que está vivo y protegido)
curl.exe -s -o NUL -w "api-gateway: %{http_code}\n" http://localhost:8080/api/v1/iot/devices

# 4. Webapp respondiendo (200)
curl.exe -s -o NUL -w "webapp: %{http_code}\n" http://localhost:4200/
```

---

## Apagar todos los servicios

1. Detén el simulador (`Ctrl+C`) y la webapp (`Ctrl+C`) en sus terminales.
2. Baja el stack de Docker (mantiene los volúmenes y datos de PostgreSQL):

```powershell
Set-Location C:\Users\nanak\Dev\iot\Edifika-IoT-Platform
docker compose -f docker-compose.full.yml --profile edge down
```

*(Opcional)* Quitar el túnel USB de ADB:

```powershell
adb reverse --remove tcp:8080
```

---

## Problemas frecuentes y solución rápida

| Síntoma | Causa | Solución |
|---|---|---|
| `edge-gateway` no sincroniza dispositivos/tarjetas | `EDGE_SYNC_BASE_URL` en `.env` apunta a un túnel de Cloudflare caído | Arranca con `$env:EDGE_SYNC_BASE_URL = "http://access:8089"` antes de `docker compose up -d` |
| Microservicios fallan al primer arranque | Arrancaron antes de que Postgres/RabbitMQ estuvieran listos | Reinicia los microservicios: `docker compose -f docker-compose.full.yml restart iam residential access telemetry payment` |
| Error CORS duplicado en SmartIOT (`multiple values 'http://localhost:4200, http://localhost:4200'`) | El Gateway y los microservicios IoT agregan `Access-Control-Allow-Origin` a la vez | Reconstruye `api-gateway` con el filtro deduplicador en `CorsConfig.java` (`--build --no-deps api-gateway`) |
| `Cannot find module '@tailwindcss/postcss'` en `FrontEnd` | `node_modules` desactualizado tras `git pull` | Ejecuta `mise exec node@26.13.0 -- npx -y pnpm install --frozen-lockfile --config.strict-dep-builds=false` |
| `ng test` no encuentra Chrome | Chrome no está instalado en la ruta por defecto | Define `$env:CHROME_BIN = "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"` |
| `flutter build_runner` falla con error de build hooks | Bug AOT de Dart con `build_runner` | Agrega `--force-jit` al comando |
| La app móvil no conecta al backend desde el teléfono | Se desconectó el cable USB y se perdió el forward | Vuelve a ejecutar `adb reverse tcp:8080 tcp:8080` |

---

## Guías de pruebas de integración

Una vez levantados los servicios, sigue las guías paso a paso para probar todos los flujos:

- **App móvil + ESP32/Simulador:** [`GUIA-PRUEBAS-MOVIL.md`](GUIA-PRUEBAS-MOVIL.md)
- **Webapp + Backend + Prueba cruzada completa:** [`GUIA-PRUEBAS-WEBAPP.md`](GUIA-PRUEBAS-WEBAPP.md)
