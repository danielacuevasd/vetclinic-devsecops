# Línea base de seguridad (antes de corregir)

**Fecha:** 21-12-2026 · **Código analizado:** aplicación tal como venía de `clinica-veterinaria` (commit `8b69640`), solo con el CI agregado.

Esta medición es el **"antes"** del proyecto. Se tomó antes de corregir cualquier hallazgo, para poder comparar en el Paso 6 ("de X hallazgos a Y").

## Herramientas

| Herramienta | Qué revisa | Dónde corre |
|---|---|---|
| gitleaks 8.30.1 | Secretos en **todo el historial** de git | `security.yml` · job gitleaks |
| Trivy 0.77.0 (repo) | Dependencias Maven (CVE), Dockerfiles (configuración), secretos | `security.yml` · job trivy-fs |
| Trivy 0.77.0 (imagen) | Paquetes del sistema operativo de la imagen + librerías del jar | `ci.yml` · job docker-build |
| CodeQL (`security-extended`) | Análisis estático del código Java (SAST) | `security.yml` · job codeql |

Los workflows están en **modo informe**: publican los resultados en *Security → Code scanning* y en el *Summary* de cada ejecución, pero no bloquean el pipeline.

## Resultados

| Herramienta | CRITICAL | HIGH | MEDIUM | LOW | Total |
|---|---:|---:|---:|---:|---:|
| gitleaks: secretos en el historial | – | – | – | – | **63** (24 en el código actual) |
| Trivy repo: vulnerabilidades en dependencias | 145 | 372 | 488 | 77 | **1.082** (85 CVE únicos) |
| Trivy repo: configuración de Dockerfiles | 0 | 12 | 0 | 12 | **24** |
| Trivy imágenes: sistema operativo (Alpine) | 0 | 228 | 264 | 156 | **648** (54 por imagen) |
| Trivy imágenes: librerías del jar | 145 | 372 | 488 | 77 | **1.082** (las mismas del repo) |
| CodeQL: código Java | – | 1 | 18 | – | **19** |

> Los 1.082 hallazgos de dependencias suman los 12 servicios; muchos CVE se repiten porque todos usan las mismas librerías. Por eso el indicador más útil es **85 CVE únicos (13 CRITICAL, 29 HIGH, 36 MEDIUM, 7 LOW)**.
>
> CodeQL clasifica por puntaje *security-severity*: `java/spring-disabled-csrf-protection` = 8.8 (HIGH) y `java/log-injection` = 6.1 (MEDIUM).

### Detalle por herramienta

**gitleaks**: [`gitleaks-hallazgos.csv`](gitleaks-hallazgos.csv) (valores censurados)

| Regla | Hallazgos | Qué encontró |
|---|---:|---|
| `compose-env-password` | 31 | `admin123` como contraseña de root de MySQL en `docker-compose.yml` |
| `spring-datasource-password` | 28 | `vet_pass` en los `application*.yml` de los 10 servicios con base de datos |
| `spring-jwt-secret` | 2 | Clave JWT de tutorial en `ms-auth` |
| `sql-bcrypt-seed` | 2 | Hash bcrypt del usuario `admin` en migraciones Flyway de `ms-auth` |

⚠️ **Con las reglas por defecto, gitleaks reportó 0 hallazgos.** Las contraseñas cortas (`admin123`) y la clave JWT en hexadecimal no coinciden con sus patrones. Por eso se agregaron reglas propias en [`.gitleaks.toml`](../../.gitleaks.toml). Lección: un escáner sin configurar puede dar una falsa sensación de seguridad.

**Trivy, dependencias**: [`trivy-fs-cves.csv`](trivy-fs-cves.csv). Casi todo viene de las versiones que fija Spring Boot 4.0.6:

| Paquete (CRITICAL/HIGH) | Versión | CVE únicos |
|---|---|---:|
| tomcat-embed-core | 11.0.21 | 12 |
| jackson-databind | 2.21.2 | 5 |
| bcprov-jdk18on | 1.81 | 4 |
| spring-webmvc | 7.0.7 | 4 |
| jackson-core | 2.21.2 | 3 |
| micrometer-core, spring-data-commons, snappy-java | – | 2 c/u |
| guava, httpcore5, freemarker, commons-fileupload, lz4-java, spring-kafka, spring-expression | – | 1 c/u |

Solo 2 de los 85 CVE no tienen versión corregida.

**Trivy, Dockerfiles**: [`trivy-fs-misconfig.csv`](trivy-fs-misconfig.csv). En las 12 imágenes: `DS-0002` el contenedor corre como root (HIGH) y `DS-0026` no hay HEALTHCHECK (LOW).

**Trivy, imágenes**: [`trivy-images.md`](trivy-images.md). La imagen base `eclipse-temurin:21-jre-alpine` aporta 54 CVE del sistema operativo (19 HIGH) a cada imagen.

**CodeQL**: [`codeql.md`](codeql.md)
- `java/log-injection` (18): se escriben en los logs datos que vienen de la petición sin limpiarlos.
- `java/spring-disabled-csrf-protection` (1): `ms-auth/.../SecurityConfig.java`. En una API sin estado que usa JWT en cabecera, desactivar CSRF es habitual; se revisará y documentará en la Fase 4.

## Cruce con el diagnóstico manual

| # | Hallazgo del diagnóstico | ¿Lo detectó alguna herramienta? |
|---|---|---|
| 1 | Gateway sin validar JWT; 10 servicios sin autenticación | ❌ No. Es un problema de diseño; lo cubrirá el DAST (Fase 2) |
| 2 | Puertos 9081–9090 publicados (se salta el Gateway) | ❌ No (Trivy no analiza docker-compose) |
| 3 | Clave JWT versionada | ✅ gitleaks, **solo con regla propia** |
| 4 | MySQL como root en todos los servicios | 🟡 Parcial: gitleaks ve la contraseña de root, no el uso de root |
| 5 | Contenedores como root | ✅ Trivy `DS-0002` |
| 6 | Kafka sin cifrado ni autenticación | ❌ No |
| 7 | Contraseñas de desarrollo versionadas | ✅ gitleaks, **solo con reglas propias** |
| 8 | Builds con `-DskipTests` | ✔️ Corregido en el Paso 1 |
| 9 | Eureka y Swagger expuestos; `show-sql: true` | ❌ No |
| 10 | Sin CI | ✔️ Corregido en el Paso 1 |

**Hallazgos nuevos que aportaron las herramientas:**

| # | Hallazgo | Fuente | Severidad |
|---|---|---|---|
| 11 | Dependencias vulnerables (85 CVE únicos; Spring Boot 4.0.6 desactualizado) | Trivy | CRITICAL |
| 12 | Imagen base Alpine con 54 CVE del sistema operativo | Trivy | HIGH |
| 13 | Inyección en logs (18 puntos) | CodeQL | MEDIUM |
| 14 | CSRF desactivado en ms-auth (a justificar) | CodeQL | Revisar |
| 15 | Credenciales por defecto `admin` / `admin123` creadas por migración y publicadas en el README | gitleaks + revisión | HIGH |
| 16 | Sin HEALTHCHECK en las imágenes | Trivy | LOW |

**Conclusión:** de los 8 hallazgos del diagnóstico que siguen abiertos, las herramientas automáticas detectaron 3 por completo y 1 en parte, y 2 de ellos solo después de configurarlas. Los problemas de arquitectura (autenticación, exposición de red, Kafka) requieren revisión manual y pruebas dinámicas. A cambio, las herramientas encontraron 6 problemas que la revisión manual no había visto, sobre todo en dependencias.

## Cómo reproducir

Correr los workflows **CI** y **Security** (también con *Run workflow*) y revisar el *Summary* de cada ejecución o *Security → Code scanning*. En local:

```bash
gitleaks git . --redact
```

```bash
trivy fs . --scanners vuln,misconfig,secret
```
