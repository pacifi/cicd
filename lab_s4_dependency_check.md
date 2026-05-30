# Laboratorio S4 — OWASP Dependency-Check en el pipeline CI/CD

**Curso:** Ingeniería de Software I  
**Unidad:** 3 — Gestión ágil de sprints con Scrum  
**Sesión:** 4 — 21 de junio, 2026  
**Duración:** 1 hora  
**Docente:** Ing. Bonnier Nilss Mamani Larico

---

## Objetivo

Integrar OWASP Dependency-Check al pipeline para análisis de composición de software (SCA), detectando dependencias con vulnerabilidades conocidas (CVEs).

---

## Prerequisito

Pipeline del Laboratorio S3 funcionando con stages `build`, `test` y `sonar` en verde.

---

## ¿Qué es SCA?

El **Análisis de Composición de Software (SCA)** escanea las dependencias del proyecto (librerías de terceros) contra la base de datos de vulnerabilidades conocidas NVD.

| Herramienta | Tipo de análisis |
|---|---|
| SonarQube | Calidad del código propio (SAST) |
| OWASP Dependency-Check | Vulnerabilidades en dependencias (SCA) |

```
requirements.txt / package.json / pom.xml
        │
        ▼
  Dependency-Check
        │
        ▼
  NVD (National Vulnerability Database)
        │
        ▼
  Reporte: dependencias vulnerables + severidad (CVSS)
```

> Dependency-Check descarga la base de datos NVD la primera vez. Puede tardar varios minutos — las siguientes ejecuciones usan caché.

---

## Paso 1 — Crear directorio de caché

Desde la raíz del repo:

```bash
mkdir -p dependency-check-cache
```

> Ya está en `.gitignore` si seguiste el Laboratorio S1.

---

## Paso 2 — Actualizar docker-compose.yml

Agregar el volumen de caché al servicio `gitlab-runner` en `docker-compose.yml`:

```yaml
  gitlab-runner:
    image: gitlab/gitlab-runner:latest
    container_name: gitlab-runner
    restart: unless-stopped
    volumes:
      - ./runner/config:/etc/gitlab-runner
      - /var/run/docker.sock:/var/run/docker.sock
      - ./dependency-check-cache:/tmp/dependency-check-cache
```

Reiniciar el runner:

```bash
docker compose up -d gitlab-runner
```

---

## Paso 3 — Actualizar .gitlab-ci.yml en la raíz del repo

```yaml
stages:
  - build
  - test
  - sonar
  - sca

workflow:
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"
    - if: $CI_COMMIT_BRANCH =~ /^feature\/.*/
    - if: $CI_MERGE_REQUEST_ID

# --- stages build, test, sonar (del laboratorio anterior) ---

dependency-check:
  stage: sca
  image: owasp/dependency-check:latest
  script:
    - /usr/share/dependency-check/bin/dependency-check.sh
      --project "sigb-upeu"
      --scan .
      --format HTML
      --format JSON
      --out reports/
      --data /tmp/dependency-check-cache
  artifacts:
    paths:
      - reports/
    expire_in: 1 week
    when: always
  cache:
    key: dependency-check-db
    paths:
      - /tmp/dependency-check-cache
  allow_failure: true
```

> `allow_failure: true` permite que el pipeline continúe aunque se encuentren vulnerabilidades. En producción real se usaría `--failOnCVSS 7` para fallar ante vulnerabilidades de severidad alta.

---

## Paso 4 — Ver el reporte

1. En GitLab ir al pipeline y esperar que el stage `sca` termine
2. En el job `dependency-check` ir a **Browse** en la sección de artefactos
3. Descargar `reports/dependency-check-report.html` y abrirlo en el navegador

| Columna | Significado |
|---|---|
| Dependency | Nombre y versión de la librería |
| CVE | Identificador de la vulnerabilidad |
| CVSS Score | 0-3.9 bajo / 4-6.9 medio / 7-8.9 alto / 9-10 crítico |
| Evidence | Por qué se identificó esa dependencia |

---

## Paso 5 — Actuar ante una vulnerabilidad

1. Identificar la dependencia afectada y su CVE
2. Buscar el CVE en `https://nvd.nist.gov/vuln/detail/<CVE-ID>`
3. Actualizar la dependencia a la versión parcheada en `requirements.txt` / `package.json` / `pom.xml`
4. Hacer push y verificar que el reporte ya no muestre esa vulnerabilidad

---

## Adaptación por stack

### Python

```yaml
dependency-check:
  script:
    - /usr/share/dependency-check/bin/dependency-check.sh
      --project "sigb-upeu"
      --scan requirements.txt
      --format HTML --format JSON
      --out reports/
      --data /tmp/dependency-check-cache
```

### Node.js

```yaml
dependency-check:
  script:
    - /usr/share/dependency-check/bin/dependency-check.sh
      --project "sigb-upeu"
      --scan package.json
      --format HTML --format JSON
      --out reports/
      --data /tmp/dependency-check-cache
```

### Java (Maven)

```yaml
dependency-check:
  image: maven:3.9-eclipse-temurin-17
  script:
    - mvn org.owasp:dependency-check-maven:check
      -Dformat=HTML
      -Dformat=JSON
  artifacts:
    paths:
      - target/dependency-check-report.html
```

---

## Pipeline completo al finalizar la Unidad 3

```
push / merge request
        │
        ▼
   ┌─────────┐
   │  build  │  Compilar / instalar dependencias
   └────┬────┘
        │
        ▼
   ┌─────────┐
   │  test   │  Pruebas unitarias + cobertura
   └────┬────┘
        │
        ▼
   ┌─────────┐
   │  sonar  │  Calidad de código + SAST
   └────┬────┘
        │
        ▼
   ┌─────────┐
   │   sca   │  Vulnerabilidades en dependencias
   └─────────┘
```

---

## Entregables

| N. | Evidencia | Puntos |
|---|---|---|
| 1 | Stage `sca` ejecutado (verde o con artefactos si `allow_failure`) | 5 |
| 2 | Reporte HTML de Dependency-Check descargado y abierto | 5 |
| 3 | Identificar al menos 1 dependencia con CVE (si existe) | 4 |
| 4 | Pipeline completo con los 4 stages funcionando | 6 |
| **Total** | | **20** |

---

## Solución de problemas

| Problema | Solución |
|---|---|
| Job tarda mucho (primera vez) | Normal — descargando base de datos NVD. Esperar 10-15 min |
| Error de conexión a NVD | Verificar conexión a internet desde el contenedor runner |
| Reporte vacío | Verificar que `--scan` apunte al archivo de dependencias correcto |
| Artefactos no aparecen | Revisar que `when: always` esté en la sección `artifacts` |

---

## Referencias

- OWASP Foundation. (2024). *OWASP Dependency-Check*. https://owasp.org/www-project-dependency-check/
- NIST. (2024). *National Vulnerability Database*. https://nvd.nist.gov/
- GitLab Documentation. (2024). *Job artifacts*. https://docs.gitlab.com/ee/ci/jobs/job_artifacts.html