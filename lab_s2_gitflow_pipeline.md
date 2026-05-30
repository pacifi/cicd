# Laboratorio S2 — Git Flow + Pipeline CI/CD Básico

**Curso:** Ingeniería de Software I  
**Unidad:** 3 — Gestión ágil de sprints con Scrum  
**Sesión:** 2 — 07 de junio, 2026  
**Duración:** 1 hora  
**Docente:** Ing. Bonnier Nilss Mamani Larico

---

## Objetivo

Aplicar Git Flow como estrategia de ramificación en el proyecto del equipo y configurar un pipeline CI/CD básico en GitLab que se ejecute automáticamente al hacer push.

---

## Prerequisito

Entorno del Laboratorio S1 funcionando: GitLab CE corriendo en `http://localhost:8080` con el runner registrado y activo.

---

## Git Flow — Conceptos clave

```
main          ──●──────────────────────────●── (producción)
                 \                         /
develop       ────●──────────────────────●──── (integración)
                   \          \          /
feature/HU-01       ●──●──●    \        /
                              \        /
feature/HU-02                  ●──●──●
```

| Rama | Propósito |
|---|---|
| `main` | Código en producción, estable |
| `develop` | Integración continua del equipo |
| `feature/HU-XX` | Una rama por historia de usuario |
| `hotfix/XX` | Correcciones urgentes en producción |

---

## Paso 1 — Configurar ramas base desde la raíz del repo

```bash
# Desde la raíz del repo clonado
git checkout -b develop
git push origin develop

# Establecer develop como rama por defecto en GitLab:
# Settings > Repository > Default branch > develop
```

---

## Paso 2 — Flujo de trabajo por Historia de Usuario

```bash
# Siempre partir desde develop actualizado
git checkout develop
git pull origin develop
git checkout -b feature/HU-01-catalogo-busqueda

# Trabajar en la HU...
git add .
git commit -m "feat(HU-01): implementar búsqueda por título en catálogo"
git push origin feature/HU-01-catalogo-busqueda
```

Convención de commits:

| Prefijo | Uso |
|---|---|
| `feat:` | Nueva funcionalidad |
| `fix:` | Corrección de error |
| `test:` | Agregar o corregir tests |
| `docs:` | Documentación |
| `refactor:` | Refactorización sin cambio funcional |

---

## Paso 3 — Merge Request en GitLab

1. En GitLab ir a **Merge Requests > New Merge Request**
2. Source branch: `feature/HU-01-catalogo-busqueda`
3. Target branch: `develop`
4. Completar título y descripción
5. Asignar a un compañero para revisión
6. Clic en **Create Merge Request**

> El pipeline se ejecutará automáticamente al crear el Merge Request.

---

## Paso 4 — Crear .gitlab-ci.yml en la raíz del repo

```yaml
stages:
  - build
  - test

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
  cache:
    paths:
      - .pip-cache/

test:
  stage: test
  image: python:3.11-slim
  script:
    - pip install -r requirements.txt
    - python -m pytest tests/ -v --tb=short
```

---

## Adaptación por stack

### Node.js / Angular

```yaml
build:
  stage: build
  image: node:20-slim
  script:
    - npm ci
    - npm run build

test:
  stage: test
  image: node:20-slim
  script:
    - npm ci
    - npm test -- --watchAll=false
```

### Java (Maven)

```yaml
build:
  stage: build
  image: maven:3.9-eclipse-temurin-17
  script:
    - mvn clean package -DskipTests

test:
  stage: test
  image: maven:3.9-eclipse-temurin-17
  script:
    - mvn test
```

### Flutter

```yaml
build:
  stage: build
  image: ghcr.io/cirruslabs/flutter:stable
  script:
    - flutter pub get
    - flutter build apk --debug

test:
  stage: test
  image: ghcr.io/cirruslabs/flutter:stable
  script:
    - flutter pub get
    - flutter test
```

---

## Paso 5 — Verificar el pipeline

1. Hacer push del `.gitlab-ci.yml` desde la raíz del repo
2. En GitLab ir a **CI/CD > Pipelines**
3. Verificar que los stages `build` y `test` pasen en verde
4. Revisar los logs de cada job haciendo clic en él

---

## Entregables

| N. | Evidencia | Puntos |
|---|---|---|
| 1 | Ramas `main` y `develop` creadas en GitLab | 3 |
| 2 | Al menos 1 rama `feature/HU-XX` con commits | 4 |
| 3 | Merge Request creado de feature hacia develop | 4 |
| 4 | `.gitlab-ci.yml` en la raíz del repo adaptado al stack | 4 |
| 5 | Pipeline ejecutado con stages en verde | 5 |
| **Total** | | **20** |

---

## Solución de problemas

| Problema | Solución |
|---|---|
| Pipeline en estado `pending` | Verificar que el runner esté activo en Settings > Runners |
| Job falla en `build` | Revisar logs — probablemente falta `requirements.txt` o `package.json` en la raíz |
| Push rechazado | Verificar ramas protegidas en Settings > Repository > Protected branches |
| Error de autenticación al clonar | Usar token: Settings > Access Tokens > Create |

---

## Referencias

- Driessen, V. (2010). *A successful Git branching model*. https://nvie.com/posts/a-successful-git-branching-model/
- GitLab Documentation. (2024). *GitLab CI/CD pipeline configuration reference*. https://docs.gitlab.com/ee/ci/yaml/