# Keycloak Setup

Este proyecto contiene la configuración para ejecutar Keycloak con Docker Compose.

## Requisitos

- Docker
- Docker Compose

## Inicio rápido

1. Copia `.env.example` a `.env` y completa las contraseñas:

   ```bash
   cp .env.example .env
   ```

2. Inicia Keycloak:

   ```bash
   docker-compose up -d
   ```

> Las credenciales ya no están hardcodeadas en `docker-compose.yml`: se leen de
> variables de entorno (`.env` en local, panel de Coolify en el servidor).

## Acceso

Una vez que Keycloak esté corriendo, puedes acceder a:

- **Consola de administración**: http://localhost:8002
- **Usuario administrador**: el valor de `KEYCLOAK_ADMIN` (por defecto `admin`)
- **Contraseña**: el valor de `KEYCLOAK_ADMIN_PASSWORD`

## Comandos útiles

- **Iniciar Keycloak**: `docker-compose up -d`
- **Detener Keycloak**: `docker-compose down`
- **Ver logs**: `docker-compose logs -f keycloak`
- **Reiniciar**: `docker-compose restart keycloak`

## Despliegue en Coolify

Para desplegar este proyecto en Coolify:

1. **Sube el proyecto a GitHub**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Keycloak setup"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
   git push -u origin main
   ```

2. **En Coolify**:
   - Crea un nuevo proyecto
   - Selecciona "GitHub" como fuente
   - Conecta tu repositorio
   - Coolify detectará automáticamente el `docker-compose.yml`
   - Configura las variables de entorno necesarias (puedes usar `.env.example` como referencia)

3. **Variables de entorno en Coolify** (Project > Environment Variables).
   Coolify detecta los `${...}` del `docker-compose.yml` y los muestra editables.

   Requeridas (sin valor por defecto):

   | Variable | Descripción |
   |---|---|
   | `KEYCLOAK_ADMIN_PASSWORD` | Contraseña del admin de Keycloak |
   | `POSTGRES_PASSWORD` | Contraseña de PostgreSQL (la usan ambos servicios) |

   Opcionales (tienen valor por defecto en el compose):

   | Variable | Default |
   |---|---|
   | `KEYCLOAK_ADMIN` | `admin` |
   | `POSTGRES_USER` | `keycloak` |
   | `POSTGRES_DB` | `keycloak` |
   | `KC_HOSTNAME_URL` | `https://auth.minoil.com.bo` |
   | `KC_HOSTNAME_ADMIN_URL` | `https://auth.minoil.com.bo` |
   | `KC_PROXY` | `edge` |
   | `KC_HOSTNAME_STRICT` | `true` |
   | `KC_HOSTNAME_STRICT_HTTPS` | `true` |
   | `KC_HTTP_ENABLED` | `false` |

   ⚠️ `POSTGRES_PASSWORD` solo se aplica al crear la base por primera vez. Si ya
   desplegaste con la contraseña vieja, cambiarla en Coolify no la cambia dentro
   del volumen `postgres_data`: hay que cambiarla con `ALTER USER` en Postgres o
   borrar el volumen (se pierden los datos).

## Nota de seguridad

⚠️ **IMPORTANTE**: 
- Nunca commitees el archivo `.env` (ya está en `.gitignore`)
- Cambia todas las contraseñas por defecto antes de usar en producción
- Configura `KC_HOSTNAME_URL` con tu dominio si tienes SSL/HTTPS
- Considera usar `KC_HOSTNAME_STRICT=true` y `KC_HOSTNAME_STRICT_HTTPS=true` en producción

