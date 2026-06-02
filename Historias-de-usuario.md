#  Historias de Usuario

BandSync tiene **15 historias de usuario** que cubren todos los módulos del sistema. Cada historia sigue el formato estándar con rol, acción, beneficio, criterios de aceptación y prioridad **Wolfren**.

---

## Índice Rápido

| Código | Título | Prioridad |
|--------|--------|-----------|
| [HU-001](#hu-001---registro-de-banda) | Registro de banda | ALTA |
| [HU-002](#hu-002---incorporación-de-integrantes-con-rol-específico) | Incorporación de integrantes con rol específico |  ALTA |
| [HU-003](#hu-003---programación-de-ensayo) | Programación de ensayo | 🔴 ALTA |
| [HU-004](#hu-004---registro-de-show-o-presentación) | Registro de show o presentación |  ALTA |
| [HU-005](#hu-005---generación-de-rider-técnico) | Generación de rider técnico |  MEDIA |
| [HU-006](#hu-006---creación-de-contrato-de-show) | Creación de contrato de show |  ALTA |
| [HU-007](#hu-007---creación-de-contrato-de-grabación) | Creación de contrato de grabación |  MEDIA |
| [HU-008](#hu-008---registro-de-contrato-de-patrocinio) | Registro de contrato de patrocinio |  MEDIA |
| [HU-009](#hu-009---registro-y-distribución-de-pagos-por-show) | Registro y distribución de pagos por show |  ALTA |
| [HU-010](#hu-010---control-de-gastos-de-la-banda) | Control de gastos de la banda |  MEDIA |
| [HU-011](#hu-011---gestión-del-repertorio-de-canciones) | Gestión del repertorio de canciones |  MEDIA |
| [HU-012](#hu-012---historial-de-actividad-de-la-banda) | Historial de actividad de la banda |  BAJA |
| [HU-013](#hu-013---perfil-público-de-la-banda) | Perfil público de la banda |  BAJA |
| [HU-014](#hu-014---notificaciones-y-recordatorios) | Notificaciones y recordatorios |  MEDIA |
| [HU-015](#hu-015---reporte-financiero-de-la-banda) | Reporte financiero de la banda |  MEDIA |

---

## HU-001 - Registro de Banda

| Campo | Detalle |
|-------|---------|
| **Como** | músico fundador |
| **Quiero** | registrar mi banda en la plataforma con su nombre, género musical e integrantes iniciales |
| **Para** | tener un espacio centralizado para gestionar toda la actividad de la banda |
| **Prioridad (Wolfren)** |  ALTA |

### Criterios de Aceptación

1. El formulario requiere nombre de banda, género(s) musical(es), ciudad base y correo de contacto.
2. El músico fundador queda automáticamente asignado como `ADMIN_BANDA`.
3. El sistema valida que no exista otra banda con el mismo nombre en la misma ciudad.
4. Al crear la banda se genera un código de invitación único para agregar integrantes.

---

## HU-002 - Incorporación de Integrantes con Rol Específico

| Campo | Detalle |
|-------|---------|
| **Como** | admin de banda |
| **Quiero** | invitar integrantes y asignarles su tipo (Vocalista, Instrumentista o Productor) |
| **Para** | tener el line-up documentado con los atributos correctos para cada rol musical |
| **Prioridad (Wolfren)** |  ALTA |

### Criterios de Aceptación

1. El admin envía invitación por correo con el código de banda; el invitado selecciona su tipo al registrarse.
2. Vocalista requiere: registro de tessitura y géneros que interpreta.
3. Instrumentista requiere: lista de instrumentos que toca y si es titular o sesionista.
4. Productor requiere: tipo de producción (mezcla, masterización, composición) y DAW principal.

---

## HU-003 - Programación de Ensayo

| Campo | Detalle |
|-------|---------|
| **Como** | admin de banda |
| **Quiero** | agendar un ensayo indicando fecha, duración, sala y temas a practicar |
| **Para** | organizar los ensayos y asegurar que todos los integrantes estén alineados |
| **Prioridad (Wolfren)** |  ALTA |

### Criterios de Aceptación

1. El ensayo incluye fecha, hora, duración estimada, dirección de la sala y lista de canciones a trabajar.
2. Al crear el ensayo, el sistema notifica a todos los integrantes activos por correo.
3. Cada integrante puede confirmar o declinar asistencia; el sistema muestra el conteo de confirmaciones.

---

## HU-004 - Registro de Show o Presentación

| Campo | Detalle |
|-------|---------|
| **Como** | admin de banda / manager |
| **Quiero** | registrar un show con venue, fecha, tipo de evento y condiciones de pago |
| **Para** | llevar el control de las presentaciones y sus compromisos contractuales |
| **Prioridad (Wolfren)** |  ALTA |

### Criterios de Aceptación

1. El show requiere: nombre del evento, venue, ciudad, fecha, tipo (`APERTURA` / `HEADLINER` / `FESTIVAL`) y tarifa acordada.
2. Al registrar el show se puede adjuntar o generar un `ContratoShow` desde la plataforma.
3. El show queda en estado `PENDIENTE` hasta que el contrato sea firmado digitalmente.

---

## HU-005 - Generación de Rider Técnico

| Campo | Detalle |
|-------|---------|
| **Como** | admin de banda |
| **Quiero** | crear el rider técnico de la banda para un show específico |
| **Para** | enviar al venue los requerimientos de sonido, iluminación y hospitalidad de forma estandarizada |
| **Prioridad (Wolfren)** |  MEDIA |

### Criterios de Aceptación

1. El rider incluye secciones: sonido (monitores, canales, backline), iluminación y hospitalidad (catering, camerino).
2. Se puede clonar el rider de un show anterior y ajustar los detalles.
3. El rider se puede exportar como PDF y enviar directamente al correo del venue desde la plataforma.

---

## HU-006 - Creación de Contrato de Show

| Campo | Detalle |
|-------|---------|
| **Como** | admin de banda / manager |
| **Quiero** | generar un contrato de show con las condiciones económicas y técnicas acordadas |
| **Para** | formalizar el compromiso con el venue y proteger los derechos de la banda |
| **Prioridad (Wolfren)** |  ALTA |

### Criterios de Aceptación

1. El `ContratoShow` incluye: tarifa, porcentaje de anticipo, cláusulas de cancelación y rider técnico asociado.
2. El sistema calcula automáticamente el monto de anticipo y el saldo pendiente.
3. El contrato puede ser enviado al venue para firma digital; queda en estado `ENVIADO` hasta recibir respuesta.

---

## HU-007 - Creación de Contrato de Grabación

| Campo | Detalle |
|-------|---------|
| **Como** | admin de banda |
| **Quiero** | registrar un contrato de grabación con un estudio o sello discográfico |
| **Para** | documentar los derechos, regalías y compromisos de producción pactados |
| **Prioridad (Wolfren)** |  MEDIA |

### Criterios de Aceptación

1. El `ContratoGrabacion` incluye: número de tracks, fecha límite de entrega, porcentaje de regalías y derechos de master.
2. Se puede asociar a uno o varios Productores de la banda como responsables del proyecto.
3. El contrato registra el estado de entrega de cada track (`PENDIENTE` / `EN PROGRESO` / `ENTREGADO`).

---

## HU-008 - Registro de Contrato de Patrocinio

| Campo | Detalle |
|-------|---------|
| **Como** | manager |
| **Quiero** | registrar un contrato de patrocinio con una marca o empresa |
| **Para** | controlar las obligaciones de imagen y los beneficios económicos pactados con patrocinadores |
| **Prioridad (Wolfren)** |  MEDIA |

### Criterios de Aceptación

1. El `ContratoPatrocinio` incluye: marca patrocinadora, monto, vigencia, obligaciones de imagen y exclusividades.
2. El sistema alerta al admin 30 días antes del vencimiento del contrato de patrocinio.
3. Se pueden registrar múltiples patrocinios activos simultáneamente, verificando que no haya exclusividades en conflicto.

---

## HU-009 - Registro y Distribución de Pagos por Show

| Campo | Detalle |
|-------|---------|
| **Como** | admin de banda |
| **Quiero** | registrar el pago recibido por un show y distribuirlo entre los integrantes según porcentajes acordados |
| **Para** | mantener transparencia financiera dentro de la banda y evitar conflictos por dinero |
| **Prioridad (Wolfren)** |  ALTA |

### Criterios de Aceptación

1. El admin ingresa el monto bruto recibido; el sistema descuenta gastos de producción registrados.
2. La distribución se calcula según los porcentajes configurados por integrante (pueden ser distintos por show).
3. Cada integrante recibe una notificación con el detalle de su pago y puede marcar si lo recibió.

---

## HU-010 - Control de Gastos de la Banda

| Campo | Detalle |
|-------|---------|
| **Como** | admin de banda |
| **Quiero** | registrar los gastos operativos de la banda (ensayos, transporte, equipos, promoción) |
| **Para** | conocer el balance real de ingresos vs gastos y tomar mejores decisiones financieras |
| **Prioridad (Wolfren)** |  MEDIA |

### Criterios de Aceptación

1. El gasto incluye: categoría (`ensayo` / `transporte` / `equipo` / `marketing` / `otro`), monto, fecha y quién lo pagó.
2. El sistema muestra el balance mensual: ingresos por shows vs gastos totales.
3. Se pueden adjuntar fotos de recibos o facturas al registro del gasto.

---

## HU-011 - Gestión del Repertorio de Canciones

| Campo | Detalle |
|-------|---------|
| **Como** | integrante de banda |
| **Quiero** | agregar y organizar las canciones del repertorio de la banda con su estado de desarrollo |
| **Para** | saber en qué punto está cada canción y qué falta para tenerla lista para shows o grabación |
| **Prioridad (Wolfren)** |  MEDIA |

### Criterios de Aceptación

1. Cada canción tiene: título, duración, estado (`IDEA` / `EN_DESARROLLO` / `LISTA` / `DESCARTADA`) y autor(es).
2. Se pueden adjuntar archivos de audio demo, letras o cifrados.
3. El admin puede armar setlists para shows específicos seleccionando canciones del repertorio.

---

## HU-012 - Historial de Actividad de la Banda

| Campo | Detalle |
|-------|---------|
| **Como** | integrante de banda |
| **Quiero** | consultar el historial completo de shows, ensayos y contratos de la banda |
| **Para** | tener visibilidad del recorrido y logros de la banda en un solo lugar |
| **Prioridad (Wolfren)** |  BAJA |

### Criterios de Aceptación

1. El historial muestra shows realizados, ensayos completados y contratos firmados, ordenados cronológicamente.
2. Se puede filtrar por tipo de actividad y por rango de fechas.
3. El historial incluye métricas: shows totales, ciudades visitadas y ensayos en el último año.

---

## HU-013 - Perfil Público de la Banda

| Campo | Detalle |
|-------|---------|
| **Como** | admin de banda |
| **Quiero** | configurar el perfil público de la banda visible para venues y promotores |
| **Para** | presentar la banda profesionalmente para atraer shows y patrocinios |
| **Prioridad (Wolfren)** |  BAJA |

### Criterios de Aceptación

1. El perfil muestra: nombre, género, ciudad, foto/logo, biografía, links de redes sociales y shows pasados destacados.
2. El admin elige qué información es pública y cuál permanece privada.
3. El perfil genera una URL única tipo `bandsync.com/banda/[nombre-banda]` compartible.

---

## HU-014 - Notificaciones y Recordatorios

| Campo | Detalle |
|-------|---------|
| **Como** | integrante de banda |
| **Quiero** | recibir alertas sobre próximos ensayos, shows, pagos pendientes y vencimientos de contratos |
| **Para** | no perder fechas importantes ni compromisos de la banda |
| **Prioridad (Wolfren)** |  MEDIA |

### Criterios de Aceptación

1. El sistema envía recordatorio 48 horas antes de ensayos y 7 días antes de un show.
2. Se alerta al admin cuando un contrato está por vencer en los próximos 30 días.
3. Cada usuario puede configurar sus preferencias de notificación (correo / en plataforma / ambos).

---

## HU-015 - Reporte Financiero de la Banda

| Campo | Detalle |
|-------|---------|
| **Como** | admin de banda / manager |
| **Quiero** | generar un reporte financiero del período seleccionado con ingresos, gastos y utilidad por integrante |
| **Para** | tener una visión clara de la salud económica de la banda para tomar decisiones |
| **Prioridad (Wolfren)** |  MEDIA |

### Criterios de Aceptación

1. El reporte agrupa ingresos por shows y patrocinios, y gastos por categoría, en el período elegido.
2. Muestra la utilidad neta de la banda y el detalle de lo que corresponde a cada integrante.
3. El reporte se puede exportar en formato CSV o PDF.

---

* [Home](Home) | [Requerimientos Funcionales ](Requerimientos-Funcionales)*
