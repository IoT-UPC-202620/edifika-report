# Guía de pruebas de integración — Webapp (Angular)

Esta guía documenta los flujos de prueba de integración desde la **webapp de administración** (`FrontEnd` en `http://localhost:4200`) contra el backend local (`http://localhost:8080/api/v1`) y el nodo ESP32 / simulador dual-node, además del guion de validación cruzada **Móvil ↔ ESP32 ↔ Webapp**.

> **Prerrequisito:** tener levantado todo el entorno según [`GUIA-LEVANTAR-SERVICIOS.md`](GUIA-LEVANTAR-SERVICIOS.md):
> - 14 contenedores Docker activos (con `api-gateway` compilado con deduplicación CORS).
> - Simulador `dual_node_sim.py` o ESP32 corriendo (`esp32-32516c` y `esp32-32516c-r` adoptados y en línea).
> - Webapp Angular corriendo en `http://localhost:4200`.

---

## 1. Flujos funcionales por módulo web

### Flujo W1 — Autenticación y restricción por rol (`/login`)

**Objetivo:** confirmar que la webapp solo permite acceso a administradores y rechaza cuentas de residentes.

1. Abre `http://localhost:4200/login`.
2. **Caso negativo (Residente):** ingresa `propietario@edifika.com` con su contraseña y haz clic en **Login to Dashboard**.
   - **Resultado esperado:** permanece en `/login` y muestra el mensaje:
     *"Esta cuenta es de residente. Usa la app móvil Edifika."*
   - No guarda sesión válida ni redirige a `/app/dashboard`.
3. **Caso positivo (Administrador):** ingresa `admin@edifika.com` con su contraseña y haz clic en **Login to Dashboard**.
   - **Resultado esperado:** redirige a `/app/dashboard` sin errores en la consola del navegador (DevTools → Console / Network).

---

### Flujo W2 — Dashboard general y telemetría resumida (`/app/dashboard`)

**Objetivo:** verificar que el dashboard combina los indicadores residenciales/financieros con la telemetría IoT en vivo (sin errores CORS).

1. Revisa la sección superior del Dashboard:
   - **Building Occupancy:** `100%` (`1/1 Units`).
   - **Unpaid Invoices / Financial Performance:** montos formateados según el selector superior **S/ PEN | US$ USD**.
2. Cambia el selector de moneda en la esquina superior derecha entre `S/ PEN` y `US$ USD` y confirma que los montos se recalculan con el tipo de cambio configurado.
3. Desplázate al bloque inferior **Administración / SmartIOT / Telemetría**:
   - **Dispositivos en línea:** `2 / 3` (`1 offline`).
   - Tabla de dispositivos muestra:
     - `esp32-32516c` → `ACTIVE` con temperatura y humedad recientes.
     - `esp32-32516c-r` → `ACTIVE` con temperatura y humedad recientes.
     - `esp32-acc-01` → `OFFLINE`.
   - **Alertas abiertas** cargan sin errores (estado `RAISED`).

---

### Flujo W3 — Unidades y Residentes (`/app/units`)

**Objetivo:** validar la integración con `Residential` e `IAM`.

1. Abre **Units & Residents** en el menú lateral (`/app/units`).
2. Verifica que aparezca **Unit 101** en **Torre A**, estado `Occupied`, piso `1`, área `80 m²`, residente **Propietario Demo** (`OWNER · propietario@edifika.com`).
3. Verifica la disponibilidad de los flujos de creación/asignación:
   - **Add Building** (`POST /residential/buildings`)
   - **Add Unit** (`POST /residential/units`)
   - **Add Resident / Tenant** (`POST /users/residents`)
   - **Assign to Unit** (`POST /residential/residents/assignments`)

---

### Flujo W4 — SmartIOT: Telemetría en vivo (`/app/smart-iot`)

**Objetivo:** comprobar que ambos nodos lógicos (`esp32-32516c` y `esp32-32516c-r`) muestran lecturas, gráficas 24 h, alertas y últimos accesos en vivo.

1. Abre **SmartIOT** (`/app/smart-iot`).
2. Verifica la sección **Telemetría en vivo**:
   - Tarjeta **Puerta gimnasio** (`esp32-32516c`): badge `Real` + `En línea`, valores de **Temperatura** y **Humedad**, y gráfica de tendencia.
   - Tarjeta **Sala recreativa** (`esp32-32516c-r`): badge `Real` + `En línea`, valores de **Temperatura** y **Humedad** actualizándose mientras hay reserva activa.
   - Tarjeta **Puerta piscina** (`esp32-acc-01`): `Sin conexión`.
3. Verifica **Alertas abiertas** y **Últimos accesos**:
   - En **Últimos accesos** deben aparecer los eventos recientes con tarjeta enmascarada (`****FFEE`, `****719E`), dispositivo (`esp32-32516c` / `esp32-32516c-r`) y resultado (**Acceso concedido** / **No autorizado**).
4. En **Sistemas inteligentes**, verifica la tarjeta **Control de accesos** (muestra conteo real de denegados y el último registro) junto a las tarjetas demo de **Iluminaria** y **Riego automático**.
5. Haz clic en el botón de refresco (ícono circular) y confirma **0 errores en consola** y **0 respuestas HTTP ≥ 400**.

---

### Flujo W5 — Control de accesos: bitácora de denegados (`/app/smart-iot/access-control`)

**Objetivo:** confirmar que cada intento denegado en la placa física o el simulador se refleja en la bitácora web en tiempo real.

1. Desde SmartIOT, haz clic en **Ver denegados** o navega a `/app/smart-iot/access-control`.
2. Anota el total actual (`Total: N`).
3. Con la **Sala recreativa reservada** y sin `Inquilino Demo` en la lista blanca (o con una tarjeta no registrada), dispara un intento desde el simulador:
   ```powershell
   docker exec edifika-iot-platform-mosquitto-1 mosquitto_pub -t edifika-sim/esp32-32516c/control -m "tap 04C0FFEE"
   ```
4. Recarga la vista (`/app/smart-iot/access-control`).

**Resultado esperado:**
- El contador incrementa a `Total: N + 1`.
- La primera fila de la tabla muestra `Inquilino Demo` · **`No autorizado`** · `esp32-32516c-r` · fecha y hora actual.

---

### Flujo W6 — Gestión de Tarjetas RFID (`/app/smart-iot/cards`)

**Objetivo:** verificar resolución dinámica de edificio (`Torre A`), listado de tarjetas, gestión de estado y enrolamiento desde lector en línea.

1. Desde Control de accesos haz clic en **Gestionar tarjetas de acceso →** (o entra a `/app/smart-iot/cards`).
2. Verifica el encabezado y estado inicial:
   - Subtítulo muestra el edificio real: *"Tarjetas RFID registradas en **Torre A**..."* (no `buildingId=1`).
   - El botón **Leer tarjeta en un lector** está **habilitado** (detecta los lectores `ACTIVE` con capacidad `RFID`).
   - La lista muestra las tarjetas activas (`Total: 3`):
     - `Administrador Edifika` (`UID 0A680056`) — `Activa`
     - `Inquilino Demo` (`UID 04C0FFEE`) — `Activa`
     - `Propietario Demo` (`UID 4DA9719E`) — `Activa`
3. Prueba los filtros segmentados: **Todas**, **Activas**, **Inactivas**.
4. **Probar cambio de estado (opcional):** haz clic sobre una tarjeta → **Suspender** → confirma que cambia a chip `Suspendida` → vuelve a pulsar **Reactivar** para dejarla `Activa`.
5. **Probar flujo de enrolamiento (opcional):**
   - Haz clic en **Leer tarjeta en un lector** → elige `Puerta gimnasio` o `Sala recreativa`.
   - Verifica que inicia el conteo regresivo de 60 s (`Esperando tarjeta en el lector…`).
   - Cancela con **Cancelar modo registro** (o acerca una tarjeta nueva para capturar su UID y asociarla a un usuario).

---

### Flujo W7 — Verificación del resto de módulos web

| Ruta | Qué verificar |
|---|---|
| `/app/common-areas` | Carga de áreas comunes y calendario de reservas sin errores HTTP ni de consola. |
| `/app/finance` | Resumen financiero (`Total Revenue`, `Pending Dues`, `Arrears`), tabla de saldos y cambio de moneda `S/ PEN` ↔ `US$ USD`. |
| `/app/community-wall` | Publicaciones del foro con avatar de iniciales y rol del autor, más gestión de anuncios. |
| `/app/documentation` | Centro de documentación y reglamentos. |
| `/app/smart-iot/lighting` | Vista **Iluminaria (Demo)** con tabla de encendidos ficticios (8 registros). |
| `/app/smart-iot/irrigation` | Vista **Riego automático (Demo)** con tabla de activaciones ficticias. |
| `/app/settings` | Datos de la cuenta de administrador (`admin@edifika.com`) y preferencias. |

---

## 2. Guion de prueba cruzada completa (Móvil ↔ ESP32/Simulador ↔ Webapp)

Ideal para validar la integración de punta a punta antes de una demostración (duración ~5 minutos):

1. **Estado inicial (Webapp):** abre `/app/smart-iot` y confirma que `Puerta gimnasio` (`esp32-32516c`) y `Sala recreativa` (`esp32-32516c-r`) figuran **En línea**.
2. **Reserva (Móvil — Propietario):** en la pestaña **Accesos**, reserva **Sala recreativa** por 1 hora y cambia el LED RGB a **Verde (`#00FF00`)**.
3. **Verificación de doble nodo (Simulador / ESP32):** confirma en logs que las lecturas de temperatura y humedad pasaron a `esp32-32516c-r/readings` y el LED cambió a `#00FF00`.
4. **Intento denegado (Simulador → Webapp):** pasa la tarjeta `04C0FFEE` (inquilino aún sin invitar) → el lector deniega (`not_authorized`) → recarga `/app/smart-iot/access-control` en la webapp y verifica que aparece `Inquilino Demo · No autorizado · esp32-32516c-r`.
5. **Autorización en lista blanca (Móvil — Propietario o Admin):** agrega a **Inquilino Demo** en **Participantes** de la reserva activa.
6. **Acceso concedido (Simulador → Webapp):** vuelve a pasar `04C0FFEE` → el lector concede acceso (`GRANTED`) → recarga `/app/smart-iot` y verifica `esp32-32516c-r · ****FFEE · Acceso concedido` en **Últimos accesos**.
7. **Tarjetas (Webapp):** abre `/app/smart-iot/cards` y confirma que las 3 tarjetas de Torre A están activas y el botón de lectura en lector está habilitado.

---

## 3. Pruebas automatizadas de la Webapp

### Build y tests unitarios (Karma + Jasmine en Edge Headless)

```powershell
Set-Location C:\Users\nanak\Dev\iot\FrontEnd

# Compilación de producción
mise exec node@26.13.0 -- npm run build

# Tests unitarios (30/30 deben pasar)
$env:CHROME_BIN = "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe"
mise exec node@26.13.0 -- npx ng test --watch=false --browsers=ChromeHeadless
```

### Checklist rápido de calidad en DevTools (al probar manualmente)

- **Console:** `0` errores (en particular, cero errores de CORS tipo `multiple values 'http://localhost:4200, http://localhost:4200'`).
- **Network:** todas las llamadas a `http://localhost:8080/api/v1/*` devuelven `200`/`201`/`204` (salvo pruebas negativas explícitas).
- **Webapp en Vercel:** repetir el Flujo W1, W2, W4, W5 y W6 apuntando a la URL pública de Vercel y revisar en **Network** que `Access-Control-Allow-Origin` tenga un único valor (o que las peticiones salgan al mismo origen `/api/v1/*` si usas rewrite en `vercel.json`).
