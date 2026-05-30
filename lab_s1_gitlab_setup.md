# Laboratorio S1 — GitLab CE + GitLab Runner en Docker

**Curso:** Ingeniería de Software I  
**Unidad:** 3 — Gestión ágil de sprints con Scrum  
**Sesión:** 1 — 31 de mayo, 2026  
**Duración:** 1 hora  
**Docente:** Ing. Bonnier Nilss Mamani Larico

---

## Objetivo

Levantar un entorno GitLab Community Edition on-premise usando Docker Compose y registrar un GitLab Runner para la ejecución de pipelines CI/CD.

---

## Requisitos previos

| Herramienta | Versión |
|---|---|
| Docker Desktop / Docker Engine | 26.x o superior |
| Docker Compose | v2.x |
| Git | 2.x |
| Navegador web | Chrome o Firefox |

---

## Arquitectura del entorno

```
┌─────────────────────────────────────┐
│         Docker Compose              │
│                                     │
│  ┌─────────────┐  ┌──────────────┐  │
│  │  gitlab-ce  │  │gitlab-runner │  │
│  │  :8080      │◄─│  (polling)   │  │
│  │  :8443      │  │              │  │
│  │  :2222      │  └──────────────┘  │
│  └─────────────┘                    │
└─────────────────────────────────────┘
```

El runner hace **polling** hacia GitLab — no al revés. Por eso la URL de registro apunta a GitLab usando `host-gateway`.

---

## Estructura del repositorio

Clonar el repositorio del curso y trabajar desde la raíz:

```bash
git clone http://localhost:8080/<usuario>/sigb-upeu.git
cd sigb-upeu
```

Todos los archivos de infraestructura viven en la raíz del repo.

---

## Paso 1 — Crear directorios de datos persistentes

Desde la raíz del repo:

```bash
mkdir -p gitlab/config
mkdir -p gitlab/logs
mkdir -p gitlab/data
mkdir -p runner/config
```

Agregar estos directorios al `.gitignore`:

```bash
echo "gitlab/" >> .gitignore
echo "runner/" >> .gitignore
echo "sonarqube/" >> .gitignore
echo "dependency-check-cache/" >> .gitignore
```

---

## Paso 2 — Crear docker-compose.yml

En la raíz del repo crear `docker-compose.yml`:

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
```

---

## Paso 3 — Levantar los contenedores

```bash
docker compose up -d
```

Verificar el estado:

```bash
docker compose ps
```

GitLab tarda entre 3 y 5 minutos en iniciar. Esperar hasta que el estado sea `healthy`.

Para monitorear el arranque:

```bash
docker compose logs -f gitlab
```

---

## Paso 4 — Obtener contraseña inicial de root

```bash
docker exec gitlab-ce cat /etc/gitlab/initial_root_password
```

Abrir `http://localhost:8080` e iniciar sesión con:
- **Usuario:** `root`
- **Contraseña:** la obtenida en el comando anterior

> **Importante:** cambiar la contraseña inmediatamente en `Preferences > Password`. La contraseña inicial se elimina automáticamente a las 24 horas.

---

## Paso 5 — Crear un proyecto en GitLab

1. Ir a `http://localhost:8080`
2. Clic en **New Project > Create blank project**
3. Nombre: `sigb-upeu`
4. Visibilidad: **Private**
5. Clic en **Create project**
6. Copiar la URL del repositorio

---

## Paso 6 — Registrar el GitLab Runner

En GitLab navegar a **Settings > CI/CD > Runners** dentro del proyecto y copiar el **token de registro**.

Ejecutar:

```bash
docker exec -it gitlab-runner gitlab-runner register
```

Ingresar los valores cuando los solicite:

| Campo | Valor |
|---|---|
| GitLab instance URL | `http://host-gateway:8080` |
| Registration token | (el token copiado del proyecto) |
| Description | `docker-runner` |
| Tags | (dejar vacío, Enter) |
| Executor | `docker` |
| Default Docker image | `python:3.11-slim` |

> **¿Por qué `host-gateway`?** El runner corre dentro de Docker. Si usara `localhost` apuntaría a sí mismo. `host-gateway` le permite alcanzar el GitLab que también está en Docker en la misma máquina.

Verificar que el runner aparezca como activo en **Settings > CI/CD > Runners**.

---

## Entregables

| N. | Evidencia | Puntos |
|---|---|---|
| 1 | Captura de `docker compose ps` con ambos contenedores corriendo | 5 |
| 2 | Captura de GitLab en `http://localhost:8080` con sesión iniciada | 5 |
| 3 | Proyecto creado en GitLab | 5 |
| 4 | Runner registrado y activo en Settings > Runners | 5 |
| **Total** | | **20** |

---

## Solución de problemas

| Problema | Solución |
|---|---|
| GitLab tarda mucho | Esperar 5 min. Verificar con `docker compose logs gitlab \| tail -20` |
| No abre `localhost:8080` | Verificar que el puerto no esté ocupado con `netstat -an \| grep 8080` |
| Runner no conecta a GitLab | Usar `host-gateway`, no `localhost` |
| Error `permission denied` en docker.sock | En Linux: `sudo chmod 666 /var/run/docker.sock` |

---

## Referencias

- GitLab Documentation. (2024). *Install GitLab using Docker*. https://docs.gitlab.com/ee/install/docker.html
- GitLab Documentation. (2024). *GitLab Runner in Docker*. https://docs.gitlab.com/runner/install/docker.html