# BandSync — Wiki del Proyecto

Bienvenido a la wiki oficial de **BandSync**, la plataforma de gestión para bandas musicales independientes.

---

## Contenido de la Wiki

| Página | Descripción |
|--------|-------------|
| [Historias de Usuario](Historias-de-Usuario) | Las 15 HU con criterios de aceptación y prioridad Wolfren |
| [Requerimientos Funcionales](Requerimientos-Funcionales) | Los 15 RF del sistema |
| [Requerimientos No Funcionales](Requerimientos-No-Funcionales) | Los 15 RNF por categoría de calidad |

---

## Descripción del Proyecto

**BandSync** es una plataforma web diseñada para que bandas y artistas musicales independientes gestionen de forma centralizada su actividad profesional: integrantes, ensayos, shows, contratos, riders técnicos y pagos por presentación.

El sistema aplica Programación Orientada a Objetos con herencia y polimorfismo en dos jerarquías principales:

- **Jerarquía de Artistas:** `Persona` (abstracta) → `Artista` → `Vocalista` / `Instrumentista` / `Productor` / `Manager`
- **Jerarquía de Contratos:** `Contrato` (abstracta) → `ContratoShow` / `ContratoGrabacion` / `ContratoPatrocinio`

---

## Stack Tecnológico

| Componente | Tecnología |
|-----------|------------|
| Lenguaje | Java 21 |
| Framework | Spring Boot 3.x |
| Base de Datos | MongoDB Atlas |
| Seguridad | Spring Security + JWT |
| Frontend | React + Vite + Tailwind CSS |
| Correos | Resend API |
| Contenedores | Docker + Docker Compose |
| Documentación API | Springdoc OpenAPI (Swagger UI) |

---

## Roles del Sistema

| Rol | Descripción |
|-----|-------------|
| `ADMIN_BANDA` | Gestiona todos los aspectos de la banda |
| `INTEGRANTE` | Puede confirmar ensayos y consultar historial |
| `MANAGER` | Gestiona contratos de patrocinio y reportes financieros |

---

