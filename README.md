# 🐳 Dockhand: Interfaz moderna para gestión de Docker

[![GitHub](https://img.shields.io/badge/GitHub-Finsys/dockhand-blue?style=for-the-badge&logo=github)](https://github.com/Finsys/dockhand)
[![Docker](https://img.shields.io/badge/Docker-GHCR-blue?style=for-the-badge&logo=docker)](https://github.com/Finsys/dockhand/pkgs/container/dockhand)
[![License](https://img.shields.io/badge/License-BSL%201.1-blue?style=for-the-badge)](https://github.com/Finsys/dockhand/blob/main/LICENSE.txt)

## 📋 Descripción general

Dockhand es una aplicación moderna y eficiente de gestión de Docker que proporciona administración de contenedores en tiempo real, orquestación de stacks Compose y soporte multi-entorno. Todo en un paquete ligero, seguro y centrado en la privacidad.

El proyecto está desarrollado por Finsys y se distribuye bajo la licencia Business Source License 1.1 (BSL 1.1), que permite uso gratuito para laboratorios caseros, organizaciones sin ánimo de lucro, instituciones educativas, freelancers y entornos de desarrollo, pruebas, staging, CI/CD, evaluación, demos y formación sin límite de usuarios ni entornos. El uso en producción en organizaciones con empleados requiere una licencia comercial.

Combina una interfaz visual completa con capacidades avanzadas como despliegue desde Git con webhooks, backups programados con Restic, escaneo de vulnerabilidades con Grype y Trivy, y terminal interactivo integrado, todo sobre una base de sistema operativo Wolfi endurecida.

## ✨ Características principales

- Gestión de contenedores: iniciar, detener, reiniciar y monitorizar contenedores en tiempo real con métricas de CPU, memoria y disco por host.
- Stacks Compose: editor visual para despliegues Docker Compose con edición YAML lado a lado, variables de entorno y gráfico de dependencias de servicios, redes y secretos.
- Integración Git: desplegar stacks desde repositorios Git con webhooks y sincronización automática.
- Multi-entorno: gestionar hosts Docker locales y remotos desde una única interfaz, conectando vía socket, agente o TCP directo.
- Terminal y logs: acceso a shell interactivo y streaming de logs en tiempo real con terminal junto a los logs.
- Navegador de archivos: explorar, subir, descargar y editar archivos dentro de contenedores y volúmenes.
- Backups: destinos Restic con backup programado, restauración, verificación y operaciones de poda.
- Autenticación: SSO vía OIDC, usuarios locales y RBAC opcional en versión Enterprise.
- Escaneo de vulnerabilidades: resultados CVE por imagen usando Grype y Trivy.
- Programación de tareas: automatización estilo cron para poda, actualizaciones y limpieza.
- Registro de actividad: auditoría de cada acción en todos los entornos.
- Gráfico de red: visualizar cómo se conectan los servicios entre stacks.

## 📋 Requisitos del sistema

- Docker Engine
- Docker Compose (v2 como plugin o v5.5.1 standalone)
- Acceso al socket de Docker (`/var/run/docker.sock`) o endpoint TCP remoto
- Arquitectura compatible: amd64 (x86_64) o arm64 (aarch64)
- Mínimo 512 MB RAM disponibles para la aplicación
- Puerto 3000 libre para la interfaz web (configurable vía variable `PORT`)

## 🐳 Instalación

### Despliegue con Docker Compose (SQLite)

La forma más sencilla es usar la imagen oficial con base de datos SQLite integrada.

Crea un archivo `docker-compose.yaml` con el siguiente contenido:

```yaml
version: 3.8
services:
  dockhand:
    image: ghcr.io/finsys/dockhand:latest
    container_name: dockhand
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./data:/app/data
      - ./stacks:/home/dockhand/.dockhand/stacks
    environment:
      - PUID=1001
      - PGID=1001
      - TZ=Europe/Madrid
    healthcheck:
      test: ["CMD", "curl", "-fs", "http://localhost:3000/"]
      interval: 30s
      timeout: 10s
      start_period: 5s
      retries: 3
volumes:
  data:
  stacks:
```

### Despliegue con Docker Compose (PostgreSQL)

Para entornos que requieran PostgreSQL, el proyecto proporciona un archivo `docker-compose-postgresql.yaml` de referencia. El esquema requiere un servicio `postgres` y configurar las variables de conexión en Dockhand:

```yaml
version: 3.8
services:
  dockhand:
    image: ghcr.io/finsys/dockhand:latest
    container_name: dockhand
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - ./stacks:/home/dockhand/.dockhand/stacks
    environment:
      - PUID=1001
      - PGID=1001
      - TZ=Europe/Madrid
      - DATABASE_URL=postgresql://dockhand:password@postgres:5432/dockhand
    depends_on:
      - postgres
    healthcheck:
      test: ["CMD", "curl", "-fs", "http://localhost:3000/"]
      interval: 30s
      timeout: 10s
      start_period: 5s
      retries: 3
  postgres:
    image: postgres:16-alpine
    container_name: dockhand-postgres
    restart: unless-stopped
    volumes:
      - postgres_data:/var/lib/postgresql/data
    environment:
      - POSTGRES_USER=dockhand
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=dockhand
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U dockhand"]
      interval: 10s
      timeout: 5s
      retries: 5
volumes:
  postgres_data:
  stacks:
```

### Iniciar la aplicación

Ejecuta Docker Compose en el directorio donde guardaste el archivo:

```bash
docker compose up -d
```

## ⚙️ Configuración

1. **Puerto de la aplicación**: `PORT=3000` (valor por defecto).
2. **Interfaz de escucha**: `HOST=0.0.0.0`.
3. **Directorio de datos persistentes**: `DATA_DIR=/app/data`.
4. **Home del usuario dockhand**: `HOME=/home/dockhand`.
5. **User ID del usuario dockhand**: `PUID=1001`.
6. **Group ID del usuario dockhand**: `PGID=1001`.
7. **HTTPS**: `HTTPS_MODE=off` (establece `on` para habilitar HTTPS; requiere certificados TLS).
8. **Base de datos**: `DATABASE_URL=` (opcional; usa SQLite si no se define).
9. **Zona horaria**: `TZ=UTC` para logs y programaciones.
10. **Montaje del socket Docker**: para gestionar el host local, monta el socket de Docker en modo solo lectura:
    ```yaml
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
    ```
11. **Persistencia de stacks y datos**: los stacks desplegados desde Git y la configuración de entornos se guardan en `/home/dockhand/.dockhand/stacks`. La base de datos SQLite (o PostgreSQL) reside en `/app/data`. Ambas rutas deben montarse en volúmenes persistentes:
    ```yaml
    volumes:
      - ./data:/app/data
      - ./stacks:/home/dockhand/.dockhand/stacks
    ```
12. **Usuario y permisos**: la imagen crea el usuario `dockhand` (UID 1001, GID 1001). Las variables `PUID` y `PGID` permiten ajustar los IDs para coincidir con los del host y evitar problemas de permisos en volúmenes montados.

## 🚀 Primeros pasos

1. Crea el archivo `docker-compose.yaml` con el contenido de la sección Instalación.
2. Ejecuta `docker compose up -d` para iniciar los contenedores.
3. Accede a la interfaz web en `http://IP_DEL_HOST:3000` tras iniciar los contenedores.
4. La primera vez se mostrará un asistente de configuración inicial para crear el usuario administrador y configurar el primer entorno Docker.
5. (Opcional) Para habilitar HTTPS, establece la variable de entorno `HTTPS_MODE=on` y proporciona certificados TLS mediante volúmenes o variables según la documentación oficial.

## 💡 Casos de uso

- Administración centralizada de múltiples hosts Docker (locales y remotos) desde una sola UI.
- Despliegue y orquestación de aplicaciones multi-contenedor mediante stacks Compose con editor visual.
- Gestión de flujos de trabajo GitOps: despliegue automático de stacks desde repositorios Git con webhooks.
- Acceso remoto seguro a terminal y logs de contenedores sin exponer puertos SSH adicionales.
- Exploración y manipulación de archivos en contenedores y volúmenes sin necesidad de `exec` manual.
- Políticas de backup automatizadas con Restic para volúmenes y bases de datos.
- Escaneo continuo de vulnerabilidades en imágenes con Grype y Trivy.
- Auditoría completa de acciones mediante registro de actividad.
- Automatización de mantenimiento: poda de imágenes, actualizaciones y limpieza programada.

## 🔒 Acceso remoto seguro (opcional)

Para habilitar HTTPS, establece la variable de entorno `HTTPS_MODE=on` y proporciona certificados TLS mediante volúmenes o variables según la documentación oficial. El healthcheck interno adapta su comprobación a HTTP o HTTPS según este valor.

## 🛠️ Gestión y mantenimiento

### Actualización de imagen

Descarga la última imagen y reinicia el contenedor:

```bash
docker compose pull
docker compose up -d
```

### Backup de la base de datos SQLite

Copia el archivo de base de datos desde el volumen de datos:

```bash
docker compose exec dockhand cp /app/data/dockhand.db /app/data/dockhand.backup.$(date +%F).db
```

O desde el host si usas bind mount:

```bash
cp ./data/dockhand.db ./data/dockhand.backup.$(date +%F).db
```

### Backup de configuración y stacks

Los stacks y configuración de entornos están en el volumen `stacks`:

```bash
tar -czf dockhand-stacks-backup-$(date +%F).tar.gz ./stacks
```

### Restauración

Detén la aplicación, restaura los archivos y reinicia:

```bash
docker compose down
# Restaurar data/dockhand.db y stacks/
docker compose up -d
```

### Limpieza de imágenes no usadas

Dockhand incluye programador de tareas (cron) para poda automática. También puede ejecutarse manualmente desde la UI en la sección Schedules o vía API.

### Logs de la aplicación

Consulta los logs del contenedor para diagnóstico:

```bash
docker compose logs -f dockhand
```

### Stack técnico

- Wolfi OS (base endurecida vía apko)
- Node.js 24.18.1 (runtime de producción, sustituye a Bun por estabilidad mTLS)
- SvelteKit 2 / Svelte 5 (frontend)
- shadcn-svelte + TailwindCSS (UI)
- Bun (runtime de desarrollo y testing)
- Drizzle ORM (SQLite y PostgreSQL)
- better-sqlite3 (driver SQLite nativo)
- postgres.js (driver PostgreSQL)
- Docker CLI, docker-compose, buildx (incluidos en la imagen)
- Restic (backups)
- Grype y Trivy (escaneo de vulnerabilidades)
- Go 1.26 (collector worker)
- OpenSSH client + git (despliegue desde Git)
- Tini (init system)

## 📝 Licencia

Este proyecto está distribuido bajo la licencia **Business Source License 1.1 (BSL 1.1)**.

Permite uso gratuito para laboratorios caseros, organizaciones sin ánimo de lucro, instituciones educativas, freelancers y entornos de desarrollo, pruebas, staging, CI/CD, evaluación, demos y formación sin límite de usuarios ni entornos. El uso en producción en organizaciones con empleados requiere una licencia comercial.

Más información: https://github.com/Finsys/dockhand/blob/main/LICENSE.txt

---

> 📖 Este README está basado en el artículo: **Dockhand: Interfaz moderna para gestión de Docker**  
> 🔗 [Leer el post completo](https://genbyte.blogspot.com/2026/12/dockhand-interfaz-moderna-para-gestion.html)