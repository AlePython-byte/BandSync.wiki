# Requerimientos Funcionales

BandSync tiene **15 requerimientos funcionales** que describen el comportamiento observable del sistema. Están alineados directamente con las historias de usuario.

---

## Tabla Completa

| Código | Nombre | Descripción |
|--------|--------|-------------|
| RF-001 | Registro y gestión de bandas | El sistema permite crear bandas con perfil completo, asignando automáticamente rol `ADMIN_BANDA` al fundador y generando un código de invitación único. |
| RF-002 | Incorporación polimórfica de artistas | El modelo implementa la jerarquía `Persona→Artista→Vocalista/Instrumentista/Productor`, persistiendo el tipo con discriminador en MongoDB y validando atributos específicos de cada subtipo. |
| RF-003 | Autenticación con JWT y roles | El sistema autentica usuarios con correo/contraseña, retorna JWT con claims de rol (`ADMIN_BANDA`, `INTEGRANTE`, `MANAGER`) y expiración de 8 horas. |
| RF-004 | Programación y seguimiento de ensayos | Permite crear ensayos con fecha, sala y setlist, notificar integrantes y registrar confirmaciones de asistencia por integrante. |
| RF-005 | Registro de shows y eventos | Permite registrar shows con venue, fecha, tipo (apertura/headliner/festival), tarifa y ciclo de vida: `PENDIENTE→CONFIRMADO→REALIZADO→CANCELADO`. |
| RF-006 | Generación polimórfica de contratos | Implementa la jerarquía `Contrato (abstracta)→ContratoShow/ContratoGrabacion/ContratoPatrocinio`, con cálculo polimórfico de montos y condiciones por tipo. |
| RF-007 | Generación y exportación del rider técnico | Permite crear riders técnicos por show (sonido, iluminación, hospitalidad), clonar riders anteriores y exportar en PDF enviable al venue. |
| RF-008 | Registro y distribución de pagos | Permite registrar pagos por show, descontar gastos y distribuir el neto entre integrantes según porcentajes configurados, con notificación individual. |
| RF-009 | Control de gastos operativos | Permite registrar gastos por categoría, adjuntar comprobantes y generar balance mensual ingresos vs gastos de la banda. |
| RF-010 | Gestión del repertorio de canciones | Permite crear canciones con estado (`IDEA/EN_DESARROLLO/LISTA/DESCARTADA`), adjuntar archivos demo y armar setlists por show. |
| RF-011 | Perfil público de la banda | Genera un perfil público con URL única (`/banda/[slug]`) configurable por el admin, con control granular de qué información es visible externamente. |
| RF-012 | Sistema de notificaciones y alertas | Envía notificaciones por correo: recordatorios de ensayos (48h), shows (7 días), vencimientos de contratos (30 días) y pagos pendientes. |
| RF-013 | Historial de actividad de la banda | Expone historial paginado y filtrable de shows, ensayos y contratos, con métricas: total de shows, ciudades visitadas y ensayos en el último año. |
| RF-014 | Verificación de exclusividades en patrocinios | Al registrar un `ContratoPatrocinio`, el sistema valida que no existan exclusividades en conflicto con contratos de patrocinio activos (en estado `FIRMADO`). |
| RF-015 | Reporte financiero exportable | Genera reportes de período con ingresos (shows + patrocinios), gastos por categoría, utilidad neta y detalle por integrante, exportable en CSV y PDF. |

---

## Detalle por Requerimiento

### RF-001 — Registro y Gestión de Bandas
> El sistema permite crear bandas con perfil completo, asignando automáticamente rol `ADMIN_BANDA` al fundador y generando un código de invitación único.

**Endpoint relacionado:** `POST /api/bandas`
**HU relacionada:** HU-001

---

### RF-002 — Incorporación Polimórfica de Artistas
> El modelo implementa la jerarquía `Persona→Artista→Vocalista/Instrumentista/Productor/Manager`, persistiendo el tipo con discriminador `_class` en MongoDB y validando atributos específicos de cada subtipo.

**Endpoint relacionado:** `POST /api/auth/registro`
**HU relacionada:** HU-002
**Nota técnica:** Cada subclase usa `@TypeAlias` para el discriminador de tipo en MongoDB.

---

### RF-003 — Autenticación con JWT y Roles
> El sistema autentica usuarios con correo/contraseña, retorna JWT con claims de rol (`ADMIN_BANDA`, `INTEGRANTE`, `MANAGER`) y expiración de 8 horas.

**Endpoint relacionado:** `POST /api/auth/login`
**Algoritmo de firma:** HMAC-SHA256

---

### RF-004 — Programación y Seguimiento de Ensayos
> Permite crear ensayos con fecha, sala y setlist, notificar integrantes y registrar confirmaciones de asistencia por integrante.

**Endpoints relacionados:** `POST /api/bandas/{id}/ensayos`, `POST /api/ensayos/{id}/confirmar`
**HU relacionada:** HU-003

---

### RF-005 — Registro de Shows y Eventos
> Permite registrar shows con venue, fecha, tipo y ciclo de vida: `PENDIENTE→CONFIRMADO→REALIZADO→CANCELADO`.

**Endpoints relacionados:** `POST /api/bandas/{id}/shows`, `PATCH /api/shows/{id}/estado`
**HU relacionada:** HU-004

---

### RF-006 — Generación Polimórfica de Contratos
> Implementa la jerarquía `Contrato (abstracta)→ContratoShow/ContratoGrabacion/ContratoPatrocinio`, con el método polimórfico `calcularMontoFinal()`.

**Endpoints relacionados:** `POST /api/bandas/{id}/contratos/show`, `/grabacion`, `/patrocinio`
**HU relacionadas:** HU-006, HU-007, HU-008

**Lógica de cálculo polimórfico:**
- `ContratoShow.calcularMontoFinal()` → retorna `tarifaBase`
- `ContratoGrabacion.calcularMontoFinal()` → retorna `numTracks × pctRegalias × 1000`
- `ContratoPatrocinio.calcularMontoFinal()` → retorna `montoPatrocinio`

---

### RF-007 — Generación y Exportación del Rider Técnico
> Permite crear riders técnicos por show, clonar riders anteriores y exportar en PDF usando iText 7.

**Endpoints relacionados:** `POST /api/riders`, `GET /api/riders/{id}/pdf`, `POST /api/riders/{id}/clonar`
**HU relacionada:** HU-005

---

### RF-008 — Registro y Distribución de Pagos
> Permite registrar pagos por show, descontar gastos y distribuir el neto entre integrantes según porcentajes. La suma de porcentajes debe ser exactamente 100%.

**Endpoint relacionado:** `POST /api/bandas/{id}/pagos`
**HU relacionada:** HU-009

---

### RF-009 — Control de Gastos Operativos
> Permite registrar gastos por categoría y generar balance mensual.

**HU relacionada:** HU-010

---

### RF-010 — Gestión del Repertorio de Canciones
> Permite crear canciones con estados y armar setlists por show.

**Endpoints relacionados:** `POST /api/bandas/{id}/canciones`, `PATCH /api/canciones/{id}/estado`
**HU relacionada:** HU-011

---

### RF-011 — Perfil Público de la Banda
> Genera perfil público con URL única configurable por el admin.

**HU relacionada:** HU-013

---

### RF-012 — Sistema de Notificaciones y Alertas
> Envía correos automáticos usando Resend API para recordatorios y alertas.

**HU relacionada:** HU-014

---

### RF-013 — Historial de Actividad de la Banda
> Retorna historial paginado con métricas agregadas.

**Endpoint relacionado:** `GET /api/bandas/{id}/historial`
**HU relacionada:** HU-012

---

### RF-014 — Verificación de Exclusividades en Patrocinios
> Valida conflictos de exclusividad al crear un `ContratoPatrocinio` nuevo contra los patrocinios en estado `FIRMADO`.

**HU relacionada:** HU-008
**Excepción lanzada:** `ConflictoExclusividadException` (HTTP 409)

---

### RF-015 — Reporte Financiero Exportable
> Genera reporte de período con ingresos, gastos, utilidad neta y distribución por artista.

**Endpoint relacionado:** `GET /api/bandas/{id}/reportes/financiero?inicio=YYYY-MM-DD&fin=YYYY-MM-DD`
**HU relacionada:** HU-015

---

* [Historias de Usuario](Historias-de-Usuario) | [Requerimientos No Funcionales ](Requerimientos-No-Funcionales)*
