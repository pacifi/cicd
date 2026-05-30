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
┌──────────────────────────────────────────┐
│            Docker Compose                │
│                                          │
│  ┌─────────────┐      ┌───────────────┐  │
│  │  gitlab-ce  │◄─────│ gitlab-runner │  │
│  │  gitlab.local│     │  (polling)    │  │
│  └─────────────┘      └───────────────┘  │
│                                          │
│            red: devops-net               │
└──────────────────────────────────────────┘
```

El runner hace **polling** hacia GitLab — no al revés.

---

## Paso 1 — Configurar el archivo hosts

**Linux / Mac:**

```bash
echo "127.0.0.1 gitlab.local" | sudo tee -a /etc/hosts
```

**Windows** (PowerShell como Administrador):

```powershell
Add-Content -Path "C:\Windows\System32\drivers\etc\hosts" -Value "127.0.0.1 gitlab.local"
```

---

## Paso 2 — Crear directorios de datos persistentes

Desde la raíz del repo:

```bash
mkdir -p gitlab/config gitlab/logs gitlab/data
mkdir -p runner/config
```

Agregar al `.gitignore`:

```bash
echo "gitlab/" >> .gitignore
echo "runner/" >> .gitignore
echo "sonarqube/" >> .gitignore
echo "dependency-check-cache/" >> .gitignore
```

---

## Paso 3 — Crear docker-compose.yml

En la raíz del repo:

```yaml
services:

  gitlab:
    image: gitlab/gitlab-ce:latest
    container_name: gitlab-ce
    restart: unless-stopped
    hostname: gitlab.local
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'http://gitlab.local'
        gitlab_rails['gitlab_shell_ssh_port'] = 2222
        gitlab_rails['time_zone'] = 'America/Lima'
        puma['worker_processes'] = 2
        sidekiq['concurrency'] = 5
        prometheus_monitoring['enable'] = false
    ports:
      - '80:80'
      - '443:443'
      - '2222:22'
    volumes:
      - ./gitlab/config:/etc/gitlab
      - ./gitlab/logs:/var/log/gitlab
      - ./gitlab/data:/var/opt/gitlab
    shm_size: '256m'
    networks:
      - devops-net

  gitlab-runner:
    image: gitlab/gitlab-runner:latest
    container_name: gitlab-runner
    restart: unless-stopped
    extra_hosts:
      - "gitlab.local:host-gateway"
    volumes:
      - ./runner/config:/etc/gitlab-runner
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - devops-net

networks:
  devops-net:
    name: devops-net
    driver: bridge
```

---

## Paso 4 — Levantar los contenedores

```bash
docker network create devops-net
docker compose up -d
```

Verificar el estado:

```bash
docker compose ps
```

GitLab está listo cuando aparece en los logs:

```bash
docker compose logs -f gitlab
# Esperar hasta ver: ==> /var/log/gitlab/nginx/current <==
```

---

## Paso 5 — Obtener contraseña inicial de root

```bash
docker exec gitlab-ce grep 'Password:' /etc/gitlab/initial_root_password
```

Abrir `http://gitlab.local` e iniciar sesión con:
- **Usuario:** `root`
- **Contraseña:** la obtenida en el comando anterior

> Cambiar la contraseña inmediatamente en `Preferences > Password`. Expira en 24 horas.

---

## Paso 6 — Crear un proyecto en GitLab

1. Ir a `http://gitlab.local`
2. Clic en **New Project > Create blank project**
3. Nombre: `sigb-upeu`
4. Visibilidad: **Private**
5. Inicializar con README: sí
6. Clic en **Create project**

---

## Paso 7 — Registrar el GitLab Runner

En GitLab ir a **Admin Area > Runners > Create instance runner**.

1. Seleccionar plataforma **Linux**
2. Copiar el token generado (formato `glrt-XXXXXXXXX`)
3. Ejecutar el registro desde la terminal:

```bash
docker exec -it gitlab-runner gitlab-runner register \
  --url http://gitlab.local \
  --token glrt-XXXXXXXXX
```

Cuando solicite los valores:

| Campo | Valor |
|---|---|
| GitLab instance URL | `http://gitlab.local` (Enter para confirmar) |
| Executor | `docker` |
| Default Docker image | `python:3.11-slim` |

Verificar que el runner aparezca como **Online** en **Admin Area > Runners**.

---

## Entregables

| N. | Evidencia | Puntos |
|---|---|---|
| 1 | Captura de `docker compose ps` con ambos contenedores corriendo | 5 |
| 2 | Captura de `http://gitlab.local` con sesión iniciada | 5 |
| 3 | Proyecto `sigb-upeu` creado en GitLab | 5 |
| 4 | Runner registrado y Online en Admin Area > Runners | 5 |
| **Total** | | **20** |

---

## Comandos útiles

```bash
# Ver estado de servicios internos de GitLab
docker exec gitlab-ce gitlab-ctl status

# Ver uso de recursos
docker stats gitlab-ce --no-stream

# Reiniciar GitLab
docker compose restart gitlab-ce

# Detener todo
docker compose down
```

---

## Solución de problemas

| Problema | Solución |
|---|---|
| `http://gitlab.local` no carga | Verificar que `/etc/hosts` tenga `127.0.0.1 gitlab.local` |
| Error 502 Bad Gateway | GitLab todavía iniciando — esperar 3-5 minutos |
| Runner: `is not valid` al registrar | Verificar que `extra_hosts: gitlab.local:host-gateway` esté en el compose |
| Runner nunca contacta GitLab | Verificar que ambos contenedores estén en la red `devops-net` |
| `permission denied` en docker.sock | En Linux: `sudo chmod 666 /var/run/docker.sock` |

---

## Referencias

- GitLab Documentation. (2024). *Install GitLab using Docker*. https://docs.gitlab.com/ee/install/docker.html
- GitLab Documentation. (2024). *GitLab Runner in Docker*. https://docs.gitlab.com/runner/install/docker.html