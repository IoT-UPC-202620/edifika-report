# Guía de pruebas de integración — App Móvil (Flutter)

Esta guía documenta paso a paso cómo validar todos los flujos de integración desde la **app móvil** (`Edifika-MobileApp`) contra el backend local (`Edifika-ApiGateway :8080`), el `edge-gateway` y el nodo ESP32 de doble identidad (físico o simulador `dual_node_sim.py`).

> **Prerrequisito:** tener levantados los servicios según [`GUIA-LEVANTAR-SERVICIOS.md`](GUIA-LEVANTAR-SERVICIOS.md) (14 contenedores Docker en marcha, `EDGE_SYNC_BASE_URL=http://access:8089`, simulador o ESP32 corriendo, `adb reverse tcp:8080 tcp:8080` y APK instalada en el teléfono).

---

## 1. Actores, nodos y tarjetas de referencia

| Elemento | Identificador / Referencia | Rol / Uso en las pruebas |
|---|---|---|
| Edificio / Unidad | **Torre A** (`buildingId: 12`) · **Depto 101** (`unitId: 44`) | Residencia sembrada |
| Administrador | `admin@edifika.com` · Tarjeta `0A680056` | Gestión IoT, adopción, lista blanca |
| Propietario | `propietario@edifika.com` · Tarjeta `4DA9719E` | Titular de reserva de sala, LED RGB, participantes, pagos |
| Inquilino | `inquilino@edifika.com` · Tarjeta `04C0FFEE` | Participante invitado en lista blanca de la sala |
| Nodo 1 (Entrada) | `esp32-32516c` (**Puerta gimnasio**, código `7892`) | Puerta principal: acceso libre, clima cuando la sala está libre |
| Nodo 2 (Sala) | `esp32-32516c-r` (**Sala recreativa**, código `8539`) | Espacio reservable: lista blanca + LED RGB + lecturas mientras está reservada |

*(Las contraseñas de desarrollo se obtienen del entorno local / propiedades de IAM; no se documentan en texto plano.)*

### Comando para simular un pase de tarjeta RFID

Si usas `dual_node_sim.py` en lugar del ESP32 físico, puedes simular el pase de cualquier tarjeta desde otra terminal PowerShell:

```powershell
# Propietario
docker exec edifika-iot-platform-mosquitto-1 mosquitto_pub -t edifika-sim/esp32-32516c/control -m "tap 4DA9719E"

# Inquilino
docker exec edifika-iot-platform-mosquitto-1 mosquitto_pub -t edifika-sim/esp32-32516c/control -m "tap 04C0FFEE"
```

---

## 2. Flujos de prueba desde el rol Propietario / Residente

### Flujo M1 — Inicio de sesión, carga de residencia y resiliencia sin Notifications

**Objetivo:** confirmar que un residente inicia sesión, obtiene su edificio/unidad desde `Residential` (`/residential/residents/me`) y que la pantalla de Inicio carga aunque el microservicio opcional `notification` esté apagado.

1. Abre la app **Edifika** en el teléfono e inicia sesión con `propietario@edifika.com`.
2. Observa la pantalla **Inicio**.

**Resultado esperado:**
- Encabezado muestra **Torre A · Departamento 101**.
- La campana de notificaciones muestra **`0 sin leer`** (sin error 500 ni pantalla rota pese a que `notification` no corre sin Firebase).
- La barra inferior muestra **6 pestañas** para `OWNER`: `Inicio`, `Cuenta`, `Reservas`, `Anuncios`, `Comunidad`, `Accesos` *(para `TENANT` son 5 pestañas, sin `Cuenta`)*.

---

### Flujo M2 — Vista "Mis accesos" en modo libre (Nodo 1: Entrada)

**Objetivo:** verificar el estado de puertas, tarjetas y validación RFID antes de reservar la sala.

1. Toca la pestaña **Accesos**.
2. Revisa la lista de **Puertas** y **Mis tarjetas**.
3. Pasa la tarjeta del propietario (`4DA9719E`) o del inquilino (`04C0FFEE`) en el lector / simulador.

**Resultado esperado:**
- Cada puerta muestra su estado de acceso (**Puedes entrar** / **Sin acceso ahora**), modo (**Acceso libre**) y conexión (**En línea** en `Puerta gimnasio` y `Sala recreativa`).
- El botón **Reservar sala** aparece **únicamente** en **Sala recreativa** (nodos con sufijo `-r`), nunca en la entrada principal (`Puerta gimnasio`).
- En **Mis tarjetas** figura `Tarjeta ****719E` (`Activa`); si una tarjeta estuviera suspendida, se muestra el motivo en rojo debajo.
- En el log del simulador/ESP32, el intento sale bajo `esp32-32516c/access` y responde `GRANTED` (`lockMs: 5000`); la temperatura y humedad se publican bajo `esp32-32516c/readings`.

---

### Flujo M3 — Reservar la Sala recreativa y conmutación a doble nodo (`-r`)

**Objetivo:** comprobar que al reservar la sala desde el móvil, la placa cambia inmediatamente de identidad saliente de `esp32-32516c` a `esp32-32516c-r`, manteniendo ambos heartbeats en línea.

1. En **Accesos**, toca **Reservar sala** en la tarjeta de **Sala recreativa**.
2. Selecciona una duración (por ejemplo, **1 hora**).

**Resultado esperado:**
- Aparece confirmación con el número de reserva (`Sala recreativa reservada (#N)`).
- La tarjeta de **Sala recreativa** cambia a **Reservada** con el horario (`Tu reserva: ...`), despliega la **paleta de colores del LED RGB** y el botón **Participantes**.
- Aparece la sección **Mis reservas de sala** listando la reserva activa.
- En el simulador / ESP32:
  - Llega `<- esp32-32516c-r mode {"mode": "RESERVED"}` y responde `ack OK`.
  - Log: `** Sala RESERVADA: la placa publica como esp32-32516c-r`.
  - A partir de ese instante, **todas las lecturas** (`temperature`, `humidity`) y los intentos de tarjeta se publican bajo `esp32-32516c-r/*`.
  - **Ambos nodos** (`esp32-32516c` y `esp32-32516c-r`) siguen enviando `heartbeat` cada 10 s para no marcarse desconectados.

---

### Flujo M4 — Control del LED RGB durante la reserva

**Objetivo:** confirmar que el titular controla el color del LED RGB en tiempo real.

1. En la tarjeta de **Sala recreativa** (con tu reserva activa), toca el botón del color **Verde** (`#00FF00`) — u otro color de la paleta.

**Resultado esperado:**
- El backend envía el comando al nodo `-r` y el simulador/ESP32 registra:
  - `<- esp32-32516c-r rgb {"color": "#00FF00"}`
  - `** LED RGB = #00FF00`
  - `-> esp32-32516c-r/ack {"status": "OK"}`
- El siguiente `heartbeat` de `esp32-32516c-r` reporta `"mode": "RESERVED", "color": "#00FF00"`.

---

### Flujo M5 — Lista blanca de participantes (Propietario)

**Objetivo:** verificar que durante la reserva solo ingresan el titular y los participantes autorizados, con sincronización inmediata hacia el `edge-gateway`.

1. **Antes de invitar:** pasa la tarjeta del inquilino (`04C0FFEE`) en el lector / simulador.
   - **Esperado:** se publica en `esp32-32516c-r/access` y el edge responde **`DENIED` (`reason: "not_authorized"`)**.
2. **Validar titular:** pasa la tarjeta del propietario (`4DA9719E`).
   - **Esperado:** responde **`GRANTED`**.
3. **Agregar participante:** en la app, toca **Participantes** (desde la tarjeta de Sala recreativa o desde *Mis reservas de sala*) → toca **Agregar participante** → selecciona **Inquilino Demo**.
   - **Esperado:** la lista muestra `Participantes (1)` con `Inquilino Demo` y el `edge-gateway` sincroniza automáticamente la autorización (~50 ms).
4. **Probar acceso autorizado:** pasa nuevamente la tarjeta `04C0FFEE`.
   - **Esperado:** responde **`GRANTED`** (`name: "Inquilino Demo"`, `lockMs: 5000`).
5. **Quitar participante:** en la pantalla **Participantes**, toca el botón **Quitar a Inquilino Demo**.
   - **Esperado:** aparece el aviso *"Inquilino Demo ya no puede entrar a la sala."* y el contador vuelve a `Participantes (0)`.
6. **Confirmar revocación:** pasa otra vez la tarjeta `04C0FFEE`.
   - **Esperado:** vuelve a responder **`DENIED` (`not_authorized`)**.

---

### Flujo M6 — Otros flujos de residente (Pagos, Anuncios y Áreas Comunes)

| Módulo | Pasos | Resultado esperado |
|---|---|---|
| **Cuenta → Deudas y Pagos** | Entrar a **Cuenta**, abrir una deuda pendiente y probar pago con **Tarjeta** (en modo simulado muestra banner *"Modo de prueba"* y manda token `sim_<tarjeta>`), **Voucher** o **Transferencia** | Tarjeta confirma el pago; Voucher/Transferencia quedan en estado *"En revisión"*; un intento duplicado (409) muestra mensaje claro sin romper la pantalla. |
| **Anuncios** | Abrir pestaña **Anuncios** y marcar uno como leído | No muestra archivados, ordena del más reciente al más antiguo y persiste lectura (si el endpoint de lecturas devuelve 404, conserva el estado de sesión). |
| **Reservas** | Abrir pestaña **Reservas** → nueva reserva de área común | Consulta disponibilidad del servidor y lista solo las reservas del residente. |

---

## 3. Flujos de prueba desde el rol Administrador (Móvil)

### Flujo M7 — Gestión IoT y participantes desde el detalle del dispositivo

**Objetivo:** confirmar que el administrador visualiza el estado real de ambos nodos y puede administrar la lista blanca de una reserva activa hecha por un residente.

1. Cierra sesión de propietario (en **Inicio**, toca el avatar de la derecha → **Cerrar sesión**).
2. Inicia sesión con `admin@edifika.com`.
3. En la pantalla de administración, toca **Gestión IoT**.
4. Verifica el resumen superior: **En línea: 2** (`Puerta gimnasio` y `Sala recreativa`), **Sin conexión: 1** (`Puerta piscina`, placa antigua) y **Gateway · Torre A** (`En línea`).
5. Desplázate y abre **Sala recreativa**.
6. Verifica que muestre:
   - Estado **Reservada** (*"La puerta ya tiene una reserva activa."*).
   - **Color del LED** coincidente con el elegido por el propietario (p. ej. **Verde**).
   - Lecturas de temperatura y humedad publicadas bajo la sala.
7. Desplázate hasta el bloque de acceso y toca **Participantes de la reserva #N**.
8. Toca **Agregar participante** → selecciona **Inquilino Demo**.
9. Pasa la tarjeta `04C0FFEE` en el lector / simulador.

**Resultado esperado:**
- La vista de participantes abre en pantalla completa (sin barra de residente) mostrando `Titular: Propietario Demo` y `Participantes (1)`.
- Al pasar `04C0FFEE`, el simulador/ESP32 concede acceso (`GRANTED`, `name: "Inquilino Demo"`).

---

### Flujo M8 — Fin o cancelación de reserva (retorno a Nodo 1)

**Objetivo:** verificar que al terminar o cancelar la reserva de la sala, la placa vuelve a operar como puerta de entrada principal.

1. Espera a que venza la reserva o cancélala desde el detalle / API (`DELETE /api/v1/iot/reservations/{id}`).
2. Observa el log del simulador / ESP32 y pasa la tarjeta `04C0FFEE`.

**Resultado esperado:**
- Llega `<- esp32-32516c-r mode {"mode": "FREE_ACCESS"}` y el LED RGB se apaga.
- Log: `** Sala libre: la placa publica como esp32-32516c`.
- Las lecturas de clima y los intentos RFID vuelven a publicarse bajo `esp32-32516c/*`, y el inquilino entra normalmente por la entrada principal (`GRANTED`).

---

## 4. Pruebas automatizadas de la app móvil

```powershell
Set-Location C:\Users\nanak\Dev\iot\Edifika-MobileApp\edifika_mobile

# Análisis estático
mise exec flutter@3.38.10 -- flutter analyze

# Tests de las pantallas y cubits de acceso/participantes
mise exec flutter@3.38.10 -- flutter test test/presentation/my_access_screen_test.dart test/features/reservation_participants_test.dart

# Suite completa
mise exec flutter@3.38.10 -- flutter test
```

*(Nota: los tests propios de la feature pasan al 100 %; en `main` existían 6 fallos previos en `test/admin_iot_navigation_test.dart` ajenos a estos cambios.)*
