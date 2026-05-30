# Laboratorio S3 — SonarQube integrado al pipeline CI/CD

**Curso:** Ingeniería de Software I  
**Unidad:** 3 — Gestión ágil de sprints con Scrum  
**Sesión:** 3 — 14 de junio, 2026  
**Duración:** 1 hora  
**Docente:** Ing. Bonnier Nilss Mamani Larico

---

## Objetivo

Agregar SonarQube Community Edition al `docker-compose.yml` del repo e integrarlo al pipeline para análisis automático de calidad de código: cobertura, vulnerabilidades y code smells.

---

## Prerequisito

Pipeline del Laboratorio S2 funcionando con stages `build` y `test` en verde.

---

## ¿Qué analiza SonarQube Community?

| Categoría | Qué detecta |
|---|---|
| Bugs | Errores lógicos probables en el código |
| Vulnerabilidades | Problemas de seguridad (SAST básico) |
| Code Smells | Código difícil de mantener |
| Coverage | Porcentaje de código cubierto por tests |
| Duplicaciones | Bloques de código repetido |

---

## Paso 1 — Crear directorios de datos de SonarQube

Desde la raíz del repo:

```bash
mkdir -p sonarqube/data
mkdir -p sonarqube/extensions
mkdir -p sonarqube/logs
mkdir -p sonarqube/db
```

> Estos directorios ya están en `.gitignore` si seguiste el Laboratorio S1.

**Linux únicamente** — ajustar parámetro del kernel (una sola vez):

```bash
sudo sysctl -w vm.max_map_count=262144
```

---

## Paso 2 — Actualizar docker-compose.yml

Editar `docker-compose.yml` en la raíz del repo agregando SonarQube y su base de datos:

```yaml
services:

  gitlab:
    image: gitlab/gitlab-ce:latest
    container_name: gitlab-ce
    restart: unless-stopped
    hostname: gitlab.local
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://localhost:8080'
        gitlab_rails['gitlab_shell_ssh_port'] = 2222
    ports:
      - '8080:80'
      - '8443:443'
      - '2222:22'
    volumes:
      - ./gitlab/config:/etc/gitlab
      - ./gitlab/logs:/var/log/gitlab
      - ./gitlab/data:/var/opt/gitlab
    shm_size: '256m'

  gitlab-runner:
    image: gitlab/gitlab-runner:latest
    container_name: gitlab-runner
    restart: unless-stopped
    volumes:
      - ./runner/config:/etc/gitlab-runner
      - /var/run/docker.sock:/var/run/docker.sock

  sonarqube:
    image: sonarqube:community
    container_name: sonarqube
    restart: unless-stopped
    depends_on:
      - sonar-db
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://sonar-db:5432/sonar
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: sonar
    ports:
      - '9000:9000'
    volumes:
      - ./sonarqube/data:/opt/sonarqube/data
      - ./sonarqube/extensions:/opt/sonarqube/extensions
      - ./sonarqube/logs:/opt/sonarqube/logs

  sonar-db:
    image: postgres:15
    container_name: sonar-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: sonar
      POSTGRES_DB: sonar
    volumes:
      - ./sonarqube/db:/var/lib/postgresql/data
```

Levantar el entorno actualizado:

```bash
docker compose up -d
```

Abrir `http://localhost:9000` (credenciales iniciales: `admin` / `admin`). SonarQube pedirá cambiar la contraseña al primer inicio.

---

## Paso 3 — Crear proyecto en SonarQube y obtener token

1. Ir a **Projects > Create project manually**
2. **Project key:** `sigb-upeu`
3. **Display name:** `SIGB-UPeU`
4. Clic en **Set Up > With GitLab CI**
5. Generar el token de análisis y copiarlo

---

## Paso 4 — Configurar variables en GitLab

En el proyecto GitLab ir a **Settings > CI/CD > Variables**:

| Variable | Valor | Enmascarada |
|---|---|---|
| `SONAR_HOST_URL` | `http://host-gateway:9000` | No |
| `SONAR_TOKEN` | (token generado en SonarQube) | Sí |

---

## Paso 5 — Actualizar .gitlab-ci.yml en la raíz del repo

```yaml
stages:
  - build
  - test
  - sonar

workflow:
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"
    - if: $CI_COMMIT_BRANCH =~ /^feature\/.*/
    - if: $CI_MERGE_REQUEST_ID

# --- EJEMPLO PYTHON ---
build:
  stage: build
  image: python:3.11-slim
  script:
    - pip install -r requirements.txt

test:
  stage: test
  image: python:3.11-slim
  script:
    - pip install -r requirements.txt pytest pytest-cov
    - pytest tests/ --cov=. --cov-report=xml:coverage.xml -v
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage.xml
    paths:
      - coverage.xml

sonar:
  stage: sonar
  image: sonarsource/sonar-scanner-cli:latest
  script:
    - sonar-scanner
      -Dsonar.projectKey=sigb-upeu
      -Dsonar.sources=.
      -Dsonar.python.coverage.reportPaths=coverage.xml
      -Dsonar.host.url=$SONAR_HOST_URL
      -Dsonar.token=$SONAR_TOKEN
  dependencies:
    - test
```

---

## Adaptación por stack

### Node.js / Angular

```yaml
test:
  image: node:20-slim
  script:
    - npm ci
    - npm test -- --coverage --watchAll=false --coverageReporters=lcov
  artifacts:
    paths:
      - coverage/lcov.info

sonar:
  image: sonarsource/sonar-scanner-cli:latest
  script:
    - sonar-scanner
      -Dsonar.projectKey=sigb-upeu
      -Dsonar.sources=src
      -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info
      -Dsonar.host.url=$SONAR_HOST_URL
      -Dsonar.token=$SONAR_TOKEN
```

### Java (Maven)

```yaml
test:
  image: maven:3.9-eclipse-temurin-17
  script:
    - mvn verify sonar:sonar
      -Dsonar.projectKey=sigb-upeu
      -Dsonar.host.url=$SONAR_HOST_URL
      -Dsonar.token=$SONAR_TOKEN
```

---

## Entregables

| N. | Evidencia | Puntos |
|---|---|---|
| 1 | `docker compose ps` con SonarQube corriendo | 3 |
| 2 | Proyecto creado en SonarQube con token configurado | 3 |
| 3 | Variables configuradas en GitLab CI/CD | 3 |
| 4 | Stage `sonar` en verde en el pipeline | 6 |
| 5 | Captura del dashboard de SonarQube con resultados | 5 |
| **Total** | | **20** |

---

## Solución de problemas

| Problema | Solución |
|---|---|
| SonarQube no inicia en Linux | Ejecutar `sudo sysctl -w vm.max_map_count=262144` |
| Stage sonar falla con `connection refused` | Verificar que `SONAR_HOST_URL` use `host-gateway`, no `localhost` |
| Token inválido | Regenerar en SonarQube > My Account > Security |
| Coverage no aparece en SonarQube | Verificar que `coverage.xml` se genere en el stage `test` |

---

## Referencias

- SonarSource S.A. (2024). *SonarQube Documentation*. https://docs.sonarsource.com/sonarqube/
- SonarSource S.A. (2024). *SonarScanner for GitLab CI*. https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/scanners/gitlab-cicd/