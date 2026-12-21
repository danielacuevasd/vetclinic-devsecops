# VetClinic DevSecOps

[![CI](https://github.com/danielacuevasd/vetclinic-devsecops/actions/workflows/ci.yml/badge.svg)](https://github.com/danielacuevasd/vetclinic-devsecops/actions/workflows/ci.yml)

Evolución del proyecto [clinica-veterinaria](https://github.com/danielacuevasd/clinica-veterinaria) (ramo Desarrollo FullStack I) hacia un enfoque **DevSecOps**: se mantiene la misma aplicación de microservicios y se le integran prácticas de seguridad, automatización y despliegue en la nube (Azure). El historial de commits del proyecto original se conserva.

## Plan de trabajo

| Fase | Contenido | Estado |
|---|---|---|
| Diagnóstico | Revisión de seguridad del repo original (10 hallazgos) | ✅ |
| Fase 1 · Paso 1 | Repo nuevo + CI de build y tests (hallazgos 8 y 10) | ✅ |
| Fase 1 · Paso 2 | Escaneo de línea base: gitleaks, Trivy, CodeQL ([resultados](security/baseline/README.md)) | ✅ |
| Fase 1 · Pasos 3–5 | Secretos fuera del repo, JWT en el Gateway, mínimo privilegio en MySQL y contenedores | ⏳ |
| Fase 1 · Paso 6 | Re-escaneo y comparación antes/después | ⏳ |
| Fase 2 | DAST con OWASP ZAP en el pipeline | ⏳ |
| Fase 3 | Infraestructura en Azure con Terraform (Container Apps, Key Vault, Managed Identity) | ⏳ |
| Fase 4 | Hardening de la aplicación | ⏳ |

## Integración continua

El workflow [`.github/workflows/ci.yml`](.github/workflows/ci.yml) se ejecuta en cada push y en cada pull request hacia `main`:

1. **Build y tests** (`mvn verify`) de los 12 servicios en paralelo mediante una matriz. Se ejecutan los 126 tests que antes se omitían con `-DskipTests`.
   - Los servicios con base de datos reciben un MySQL efímero con **su propia base y un usuario sin privilegios de root**, porque los tests `contextLoads` levantan el contexto completo de Spring y Flyway.
   - Los reportes de Surefire y la cobertura de JaCoCo quedan como artefactos del workflow.
2. **Imagen Docker** de cada servicio (solo se construye, no se publica), una vez que pasan los tests.
3. **CI OK**: un único check que resume el resultado, para exigirlo en la protección de la rama `main`.

## Escaneos de seguridad

| Escaneo | Herramienta | Workflow |
|---|---|---|
| Secretos en todo el historial de git | gitleaks (con reglas propias en [`.gitleaks.toml`](.gitleaks.toml)) | `security.yml` |
| Vulnerabilidades en dependencias, Dockerfiles y secretos | Trivy (repo) | `security.yml` |
| Vulnerabilidades en las imágenes (SO + jar) | Trivy (imagen) | `ci.yml` |
| Análisis estático del código Java | CodeQL (`security-extended`) | `security.yml` |

Los resultados se publican en **Security → Code scanning** y en el *Summary* de cada ejecución. Por ahora están en **modo informe** (no bloquean); el bloqueo para HIGH/CRITICAL se activará en el Paso 6. Además, `security.yml` corre cada lunes para detectar CVE nuevos aunque el código no cambie.

**Línea base (21-12-2026):** 63 secretos en el historial, 85 CVE únicos en dependencias (13 CRITICAL), 648 CVE del sistema operativo en las imágenes, 24 problemas en Dockerfiles y 19 alertas de CodeQL. Detalle en [`security/baseline/`](security/baseline/README.md).

Medidas de seguridad del propio pipeline:
- `GITHUB_TOKEN` con permiso de solo lectura (`contents: read`).
- Actions fijadas por SHA de commit (no por etiqueta), actualizadas por Dependabot.
- `persist-credentials: false` en el checkout.
- Binarios de gitleaks y Trivy descargados con verificación de checksum.
- Maven descarga desde el espejo oficial de Maven Central en Google ([`.github/maven-settings.xml`](.github/maven-settings.xml)) para evitar bloqueos por límite de solicitudes (HTTP 429).

Para correr los tests de un servicio en local se necesita un MySQL accesible; por ejemplo:

```bash
docker run -d --name mysql-test -e MYSQL_RANDOM_ROOT_PASSWORD=yes -e MYSQL_DATABASE=db_citas -e MYSQL_USER=test -e MYSQL_PASSWORD=test -p 3306:3306 mysql:8.0
```

```bash
cd ms-citas && SPRING_DATASOURCE_URL="jdbc:mysql://127.0.0.1:3306/db_citas?allowPublicKeyRetrieval=true&useSSL=false" SPRING_DATASOURCE_USERNAME=test SPRING_DATASOURCE_PASSWORD=test EUREKA_CLIENT_ENABLED=false ./mvnw verify
```

---

## Sistema de Gestión - Clínica Veterinaria (aplicación base)

Proyecto Desarrollo FullStack I. Sistema de gestión veterinaria con arquitectura de microservicios.

## Stack tecnológico

- Java 21 / Spring Boot 4.0.6
- MySQL 8 (Docker)
- Apache Kafka (mensajería asíncrona)
- Eureka (Service Discovery)
- API Gateway
- OpenFeign (comunicación síncrona)
- JWT + Spring Security
- Flyway (migraciones SQL)
- Lombok

## Microservicios

| Servicio | Puerto | Descripción |
|---|--------|---|
| eureka-server | 9761   | Service Discovery |
| api-gateway | 9080   | Enrutamiento centralizado |
| ms-auth | 9081   | Autenticación JWT |
| ms-usuarios | 9082   | Gestión de dueños |
| ms-mascotas | 9083   | Gestión de mascotas e historial |
| ms-veterinarios | 9084   | Gestión de veterinarios y horarios |
| ms-citas | 9085   | Agendamiento de citas |
| ms-consultas | 9086   | Registro de consultas |
| ms-tratamientos | 9087   | Gestión de tratamientos |
| ms-inventario | 9088   | Control de stock de medicamentos |
| ms-facturacion | 9089   | Emisión de facturas |
| ms-notificaciones | 9090   | Notificaciones a dueños |

## Requisitos previos

- Docker Desktop instalado y corriendo
- Java 21
- IntelliJ IDEA
- Postman (para pruebas)

## Cómo levantar el proyecto

Todo el sistema (MySQL, Eureka, API Gateway, Kafka y los 10 microservicios) se levanta con un solo comando, usando Docker Compose.

**1. Ubicarse en la raíz del proyecto:**
```bash
cd clinica-veterinaria
```

**2. Levantar todo el sistema:**
```bash
docker-compose up --build
```

La primera vez puede tardar varios minutos mientras se construyen las 12 imágenes (Maven descarga dependencias y compila cada microservicio). Las siguientes veces es más rápido gracias al cache de Docker.

**3. Verificar que todo esté arriba (en otra terminal):**
```bash
docker ps -a
```

Todos los servicios deben mostrar estado `Up`, y `mysql-docker` debe mostrar `(healthy)`.

**4. Verificar Eureka:**
Abrir [http://localhost:9761](http://localhost:9761) — deben aparecer registrados: API-GATEWAY, MS-AUTH, MS-USUARIOS, MS-MASCOTAS, MS-VETERINARIOS, MS-CITAS, MS-CONSULTAS, MS-TRATAMIENTOS, MS-INVENTARIO, MS-FACTURACION, MS-NOTIFICACIONES.

**5. Documentación interactiva (Swagger) de cada microservicio:**

| Microservicio | Swagger UI |
|---|---|
| ms-auth | http://localhost:9081/swagger-ui.html |
| ms-usuarios | http://localhost:9082/swagger-ui.html |
| ms-mascotas | http://localhost:9083/swagger-ui.html |
| ms-veterinarios | http://localhost:9084/swagger-ui.html |
| ms-citas | http://localhost:9085/swagger-ui.html |
| ms-consultas | http://localhost:9086/swagger-ui.html |
| ms-tratamientos | http://localhost:9087/swagger-ui.html |
| ms-inventario | http://localhost:9088/swagger-ui.html |
| ms-facturacion | http://localhost:9089/swagger-ui.html |
| ms-notificaciones | http://localhost:9090/swagger-ui.html |

**6. Probar a través del API Gateway:**
Todas las peticiones deben ir a `http://localhost:9080`, por ejemplo:
```
GET  http://localhost:9080/usuarios
GET  http://localhost:9080/mascotas
POST http://localhost:9080/auth/login   (body: {"username":"admin","password":"admin123"})
```

**7. Detener el sistema:**
```bash
docker-compose down        # detiene los contenedores, conserva los datos
docker-compose down -v     # detiene y borra los datos (reinicio limpio)
```

### Notas sobre el entorno

- Si el puerto 3306 ya está en uso en tu máquina (por ejemplo, un MySQL instalado de forma nativa), `docker-compose.yml` ya expone el MySQL del proyecto en el puerto **3406** externamente — esto no afecta a los microservicios, que se conectan internamente por el nombre del contenedor (`mysql-local`) en el puerto 3306 de la red Docker.
- Las 10 bases de datos se crean automáticamente la primera vez que arranca `mysql-local`, mediante el script `mysql-init/01-create-databases.sql`.
- Si necesitas levantar un microservicio individual fuera de Docker (por ejemplo desde IntelliJ para depurar), recuerda detener su contenedor equivalente primero para evitar conflicto de puertos.

### Levantar por tandas (RAM limitada)

Si la máquina no tiene RAM suficiente para levantar los 12 servicios a la vez, se puede levantar por partes. Ejemplo para probar el flujo de citas (ms-citas → ms-usuarios / ms-mascotas / ms-veterinarios):

**1. Base común (dejar arriba siempre):**
```bash
docker compose up -d eureka-server mysql api-gateway
```
Esperar ~30-40s y confirmar en [http://localhost:9761](http://localhost:9761) que `EUREKA-SERVER` y `API-GATEWAY` estén `UP`.

**2. Levantar los servicios de esta tanda:**
```bash
docker compose up -d ms-usuarios ms-mascotas ms-veterinarios ms-citas
```

**3. Verificar en Eureka que los 4 se registraron correctamente**, luego probar con Postman contra `http://localhost:9080`.

**4. Al terminar, bajar solo estos 4 antes de levantar otra tanda:**
```bash
docker compose stop ms-usuarios ms-mascotas ms-veterinarios ms-citas
```

**5. Para liberar RAM completamente (no solo pausar):**
```bash
docker compose rm -f ms-usuarios ms-mascotas ms-veterinarios ms-citas
```

**6. Al terminar todas las pruebas, bajar todo:**
```bash
docker compose down
```

### Perfiles de Spring (dev / prod)

Cada microservicio tiene dos perfiles de configuración:
- **dev** (activo por defecto): usado en Docker Compose y en ejecución local desde IntelliJ.
- **prod**: usa variables de entorno (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, etc.) para despliegues remotos (Railway, Render).

## Flujos principales

**Comunicación síncrona (Feign):**

| Origen | Destino | Propósito |
|---|---|---|
| ms-citas | ms-veterinarios | Verificar que el veterinario existe y está disponible |
| ms-citas | ms-mascotas | Verificar que la mascota existe y pertenece al dueño indicado |
| ms-citas | ms-usuarios | Verificar que el dueño existe y está activo |
| ms-consultas | ms-mascotas | Verificar que la mascota existe y está activa |
| ms-consultas | ms-veterinarios | Verificar que el veterinario existe y está activo |
| ms-usuarios | ms-mascotas | Verificar que el dueño no tenga mascotas activas antes de eliminarlo |
| ms-tratamientos | ms-inventario | Verificar stock del medicamento y descontarlo al crear el tratamiento |
| ms-facturacion | ms-usuarios | Verificar que el dueño existe y está activo antes de facturar |

**Comunicación asíncrona (Kafka):**
- ms-consultas publica `consulta.registrada`
- ms-tratamientos, ms-inventario, ms-facturacion y ms-notificaciones consumen `consulta.registrada`

## Roles

| Rol | Descripción |
|---|---|
| ADMIN | Acceso total al sistema |
| VETERINARIO | Consultas, tratamientos, citas |
| DUENO | Sus mascotas, citas y facturas |

## Diagramas Entidad-Relación (DER)

> Las relaciones entre microservicios son lógicas, no físicas, siguiendo el principio de base de datos independiente por microservicio.

### ms-auth
```mermaid
erDiagram
    USUARIOS {
        BIGINT id PK
        VARCHAR username "NOT NULL UNIQUE"
        VARCHAR password "NOT NULL"
        ENUM rol "ADMIN | VETERINARIO | DUENO"
        BOOLEAN activo "DEFAULT TRUE"
        DATETIME created_at "DEFAULT NOW"
    }
```

### ms-usuarios
```mermaid
erDiagram
    DUENOS {
        BIGINT id PK
        VARCHAR nombre "NOT NULL"
        VARCHAR apellido "NOT NULL"
        VARCHAR email "NOT NULL UNIQUE"
        VARCHAR telefono "NULLABLE"
        VARCHAR rut "NOT NULL UNIQUE"
        BOOLEAN activo "DEFAULT TRUE"
        DATETIME created_at "DEFAULT NOW"
    }
```

### ms-mascotas
```mermaid
erDiagram
    MASCOTAS {
        BIGINT id PK
        VARCHAR nombre "NOT NULL"
        VARCHAR especie "NOT NULL"
        VARCHAR raza "NULLABLE"
        DATE fecha_nacimiento "NULLABLE"
        BIGINT id_dueno "NOT NULL (ref ms-usuarios)"
        BOOLEAN activo "DEFAULT TRUE"
        DATETIME created_at "DEFAULT NOW"
    }
    HISTORIAL_MEDICO {
        BIGINT id PK
        BIGINT id_mascota "NOT NULL FK"
        VARCHAR descripcion "NOT NULL"
        DATE fecha "NOT NULL"
    }
    MASCOTAS ||--o{ HISTORIAL_MEDICO : "tiene"
```

### ms-veterinarios
```mermaid
erDiagram
    VETERINARIOS {
        BIGINT id PK
        VARCHAR nombre "NOT NULL"
        VARCHAR apellido "NOT NULL"
        VARCHAR especialidad "NOT NULL"
        VARCHAR email "NOT NULL UNIQUE"
        VARCHAR telefono "NULLABLE"
        BOOLEAN disponible "DEFAULT TRUE"
        BOOLEAN activo "DEFAULT TRUE"
        DATETIME created_at "DEFAULT NOW"
    }
    HORARIOS {
        BIGINT id PK
        BIGINT id_veterinario "NOT NULL FK"
        VARCHAR dia_semana "NOT NULL"
        TIME hora_inicio "NOT NULL"
        TIME hora_fin "NOT NULL"
    }
    VETERINARIOS ||--o{ HORARIOS : "tiene"
```

### ms-citas
```mermaid
erDiagram
    CITAS {
        BIGINT id PK
        BIGINT id_mascota "NOT NULL (ref ms-mascotas)"
        BIGINT id_veterinario "NOT NULL (ref ms-veterinarios)"
        BIGINT id_dueno "NOT NULL (ref ms-usuarios)"
        DATETIME fecha_hora "NOT NULL"
        VARCHAR motivo "NULLABLE"
        ENUM estado "PENDIENTE | CONFIRMADA | CANCELADA"
        DATETIME created_at "DEFAULT NOW"
    }
```

### ms-consultas
```mermaid
erDiagram
    CONSULTAS {
        BIGINT id PK
        BIGINT id_cita "NOT NULL (ref ms-citas)"
        BIGINT id_mascota "NOT NULL (ref ms-mascotas)"
        BIGINT id_veterinario "NOT NULL (ref ms-veterinarios)"
        BIGINT id_dueno "NOT NULL (ref ms-usuarios)"
        VARCHAR diagnostico "NOT NULL"
        DECIMAL peso "NULLABLE"
        DECIMAL temperatura "NULLABLE"
        TEXT observaciones "NULLABLE"
        DATETIME fecha "DEFAULT NOW"
    }
```

### ms-tratamientos
```mermaid
erDiagram
    TRATAMIENTOS {
        BIGINT id PK
        BIGINT id_consulta "NOT NULL (ref ms-consultas)"
        BIGINT id_mascota "NOT NULL (ref ms-mascotas)"
        VARCHAR medicamento "NOT NULL"
        VARCHAR dosis "NOT NULL"
        VARCHAR frecuencia "NOT NULL"
        INT duracion_dias "NOT NULL"
        TEXT indicaciones "NULLABLE"
        DATETIME created_at "DEFAULT NOW"
    }
```

### ms-inventario
```mermaid
erDiagram
    MEDICAMENTOS {
        BIGINT id PK
        VARCHAR nombre "NOT NULL UNIQUE"
        INT stock "NOT NULL DEFAULT 0"
        VARCHAR unidad "NOT NULL"
        DECIMAL precio_unitario "NOT NULL"
        BOOLEAN activo "DEFAULT TRUE"
        DATETIME created_at "DEFAULT NOW"
    }
    MOVIMIENTOS_STOCK {
        BIGINT id PK
        BIGINT id_medicamento "NOT NULL FK"
        ENUM tipo "ENTRADA | SALIDA"
        INT cantidad "NOT NULL"
        VARCHAR motivo "NULLABLE"
        DATETIME fecha "DEFAULT NOW"
    }
    MEDICAMENTOS ||--o{ MOVIMIENTOS_STOCK : "registra"
```

### ms-facturacion
```mermaid
erDiagram
    FACTURAS {
        BIGINT id PK
        BIGINT id_consulta "NOT NULL (ref ms-consultas)"
        BIGINT id_mascota "NOT NULL (ref ms-mascotas)"
        BIGINT id_dueno "NOT NULL (ref ms-usuarios)"
        DECIMAL total "NOT NULL DEFAULT 0"
        ENUM estado "PENDIENTE | PAGADA | ANULADA"
        TEXT observaciones "NULLABLE"
        DATETIME created_at "DEFAULT NOW"
    }
```

### ms-notificaciones
```mermaid
erDiagram
    NOTIFICACIONES {
        BIGINT id PK
        VARCHAR tipo "CONSULTA_REGISTRADA | CITA_CONFIRMADA"
        BIGINT id_destinatario "NOT NULL (ref ms-usuarios)"
        VARCHAR mensaje "NOT NULL"
        BOOLEAN enviado "DEFAULT FALSE"
        DATETIME fecha_envio "DEFAULT NOW"
    }
```
