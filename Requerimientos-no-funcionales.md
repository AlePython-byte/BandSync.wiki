#  Requerimientos No Funcionales

BandSync tiene **15 requerimientos no funcionales** que establecen los atributos de calidad del sistema, organizados por categoría.

---

## Resumen por Categoría

| Categoría | Códigos |
|-----------|---------|
|  Rendimiento | RNF-001, RNF-009 |
|  Escalabilidad | RNF-002 |
|  Seguridad | RNF-003, RNF-004 |
|  Disponibilidad | RNF-005 |
|  Mantenibilidad | RNF-006 |
|  Portabilidad | RNF-007 |
|  Interoperabilidad | RNF-008 |
|  Confiabilidad | RNF-010 |
|  Trazabilidad | RNF-011 |
|  Usabilidad | RNF-012 |
|  Privacidad | RNF-013 |
|  Eficiencia | RNF-014 |
|  Compatibilidad | RNF-015 |

---

## Tabla Completa

| Código | Categoría | Nombre | Descripción |
|--------|-----------|--------|-------------|
| RNF-001 |  Rendimiento | Tiempo de respuesta | El 95% de las peticiones REST deben responder en menos de 500 ms con hasta 200 usuarios concurrentes. |
| RNF-002 |  Escalabilidad | Capacidad del sistema | Soportar hasta 5,000 bandas registradas, 50,000 usuarios y 1,000 contratos activos sin degradación. |
| RNF-003 |  Seguridad | Autenticación y autorización | Todos los endpoints protegidos requieren JWT válido; el acceso a recursos se restringe por rol en cada petición. |
| RNF-004 |  Seguridad | Cifrado de credenciales | Contraseñas almacenadas con BCrypt (salt ≥ 12); comunicación cifrada con HTTPS/TLS 1.2 en producción. |
| RNF-005 |  Disponibilidad | Uptime del sistema | Disponibilidad mínima del 99.5% mensual, excluyendo ventanas de mantenimiento notificadas con 48 h de anticipación. |
| RNF-006 |  Mantenibilidad | Cobertura de pruebas | Cobertura de pruebas unitarias e integración ≥ 75% del código backend, medida con JaCoCo en el pipeline CI. |
| RNF-007 |  Portabilidad | Contenerización | La aplicación debe funcionar con Docker Compose levantando Spring Boot y MongoDB sin configuración adicional del host. |
| RNF-008 |  Interoperabilidad | API documentada con OpenAPI | Todos los endpoints documentados con OpenAPI 3.0 (Swagger UI) accesible en `/swagger-ui.html` en desarrollo. |
| RNF-009 |  Rendimiento | Indexación en MongoDB | Índices compuestos en campos de búsqueda frecuente: `banda_id+fecha` en ensayos/shows, `estado` en contratos. |
| RNF-010 |  Confiabilidad | Manejo estructurado de errores | Respuestas de error en JSON con código HTTP apropiado, mensaje descriptivo, campo de detalle y timestamp ISO-8601. |
| RNF-011 |  Trazabilidad | Auditoría con logs | Registro con SLF4J/Logback de: autenticaciones, creación y cambios de estado en contratos y pagos. |
| RNF-012 |  Usabilidad | Interfaz responsiva | La interfaz frontend debe ser funcional en pantallas desde 360 px (móvil) hasta 1920 px (escritorio). |
| RNF-013 |  Privacidad | Aislamiento de datos por banda | Un usuario solo puede acceder a los datos de la banda a la que pertenece; acceso cruzado bloqueado a nivel de servicio. |
| RNF-014 |  Eficiencia | Paginación de consultas | Todos los endpoints que retornan listas implementan paginación con parámetros `page` y `size` (máximo 50 registros). |
| RNF-015 |  Compatibilidad | Versiones tecnológicas | El sistema debe funcionar con Java 21, Spring Boot 3.x y MongoDB 6.x o superior. |

---

## Detalle por Requerimiento

### RNF-001 — Tiempo de Respuesta
> El 95% de las peticiones REST deben responder en menos de **500 ms** con hasta 200 usuarios concurrentes.

**Implementación:** Índices en MongoDB, consultas optimizadas con Spring Data, conexión pool configurada.

---

### RNF-002 — Capacidad del Sistema
> Soportar hasta **5,000 bandas**, **50,000 usuarios** y **1,000 contratos activos** sin degradación de rendimiento.

**Implementación:** MongoDB Atlas con réplica set, escalado horizontal disponible en plan pago.

---

### RNF-003 — Autenticación y Autorización
> Todos los endpoints protegidos requieren JWT válido. El acceso se restringe por rol (`ADMIN_BANDA`, `INTEGRANTE`, `MANAGER`) en cada petición con `@PreAuthorize`.

**Implementación:** `JwtAuthenticationFilter` + Spring Security + `@PreAuthorize` en controllers.

---

### RNF-004 — Cifrado de Credenciales
> Contraseñas almacenadas con **BCrypt** (cost factor 12). Comunicación con **HTTPS/TLS 1.2+** en producción.

**Implementación:** `BCryptPasswordEncoder(12)` en `SecurityConfig`. TLS gestionado por el servidor de producción.

---

### RNF-005 — Uptime del Sistema
> Disponibilidad mínima del **99.5% mensual**, excluyendo mantenimientos notificados con 48h de anticipación.

**Implementación:** MongoDB Atlas garantiza 99.95% SLA. Docker con `restart: unless-stopped`.

---

### RNF-006 — Cobertura de Pruebas
> Cobertura ≥ **75%** del código backend medida con **JaCoCo**.

**Implementación:** Tests unitarios con JUnit 5 + Mockito, tests de integración con `@SpringBootTest`.

---

### RNF-007 — Contenerización
> La aplicación debe levantarse con `docker compose up` sin configuración adicional del host.

**Implementación:** `Dockerfile` multi-stage + `docker-compose.yml` con servicios `bandsync-api`, `mongodb` y `mongo-express`.

---

### RNF-008 — API Documentada con OpenAPI
> Todos los endpoints documentados con **OpenAPI 3.0** (Swagger UI) con autorización Bearer JWT.

**Acceso:** `http://localhost:8080/swagger-ui.html`
**Implementación:** Springdoc OpenAPI 2.7.0 + `OpenApiConfig` con `SecurityScheme` de tipo `HTTP bearer`.

---

### RNF-009 — Indexación en MongoDB
> Índices compuestos en campos de búsqueda frecuente para optimizar consultas.

**Implementación:** `@CompoundIndex` en entidades `Show`, `Ensayo` y `Contrato` con campos `bandaId` + `fecha`/`estado`.

---

### RNF-010 — Manejo Estructurado de Errores
> Respuestas de error en JSON con código HTTP, mensaje descriptivo y timestamp ISO-8601.

**Implementación:** `GlobalExceptionHandler` con `@RestControllerAdvice`. Jerarquía de excepciones:
```
RuntimeException
└── BandSyncException
    ├── ResourceNotFoundException (404)
    ├── CredencialesInvalidasException (401)
    ├── OperacionNoPermitidaException (403)
    ├── ConflictoExclusividadException (409)
    ├── CorreoYaRegistradoException (409)
    ├── BandaYaExisteException (409)
    ├── CodigoInvitacionInvalidoException (400)
    └── EstadoInvalidoException (400)
```

---

### RNF-011 — Auditoría con Logs
> Registro con SLF4J/Logback de autenticaciones y cambios de estado en contratos y pagos.

**Implementación:** `@Slf4j` (Lombok) en services y `GlobalExceptionHandler`. Nivel configurable en `application.properties`.

---

### RNF-012 — Interfaz Responsiva
> Funcional en pantallas desde **360 px** (móvil) hasta **1920 px** (escritorio).

**Implementación:** Tailwind CSS con clases responsivas (`sm:`, `md:`, `lg:`). Sidebar como drawer en móvil.

---

### RNF-013 — Aislamiento de Datos por Banda
> Un usuario solo puede acceder a los datos de su propia banda. Acceso cruzado bloqueado a nivel de service.

**Implementación:** Todos los services validan que el `bandaId` del recurso coincida con el `bandaId` del JWT del usuario autenticado.

---

### RNF-014 — Paginación de Consultas
> Todos los endpoints de listas implementan paginación con `page` y `size` (máximo **50 registros** por página).

**Implementación:** `Pageable` de Spring Data en repositories. Respuestas con `Page<T>` incluyendo metadatos de paginación.

---

### RNF-015 — Versiones Tecnológicas
> El sistema funciona con **Java 21**, **Spring Boot 3.x** y **MongoDB 6.x** o superior.

**Versiones exactas usadas:**
- Java: 21 LTS (Oracle JDK)
- Spring Boot: 3.5.14
- MongoDB: 6.x (Atlas)
- Springdoc OpenAPI: 2.7.0
- jjwt: 0.12.6
- iText: 8.0.4

---

* [Requerimientos Funcionales](Requerimientos-Funcionales) | [Home ](Home)*
