# CatalogoGalacticoApi

API REST de catálogo galáctico (personajes, cartas, planetas, eventos y reportes) hecha con **ASP.NET Core 9**, **EF Core + MySQL**, **JWT**, **Serilog**, **Docker** y desplegada en **Render**.

- **URL en Render:** https://catalogogalactico-api-1-0.onrender.com
- **Health Check en Render:** https://catalogogalactico-api-1-0.onrender.com/health
- **Imagen pública en Docker Hub:** `sergiofabianguerra/catalogogalactico-api:1.0`

Hay dos formas de correrla:

- **Opción A – Local:** MySQL instalado en tu máquina + `dotnet run`. Ideal para programar, depurar y probar en los laboratorios.
- **Opción B – Docker:** API y MySQL en contenedores con `docker compose`. Así se despliega.

---

## Opción A – Correr en local

### 1. Crear la base de datos y el usuario en MySQL

Con el usuario `root`:

```sql
CREATE DATABASE catalogo_galactico_db CHARACTER SET utf8mb4;

CREATE USER 'catalogo_user'@'localhost' IDENTIFIED BY 'ElijanUnaClaveSegura';

GRANT ALL PRIVILEGES ON catalogo_galactico_db.* TO 'catalogo_user'@'localhost';
FLUSH PRIVILEGES;
```

Revisar que entras con el usuario nuevo y que no hay tablas:

```bash
mysql -u catalogo_user -p catalogo_galactico_db
SHOW TABLES;
```

### 2. Clonar y restaurar paquetes

```powershell
git clone https://github.com/sfgg19/CatalogoGalacticoWebApi.git
cd CatalogoGalacticoWebApi
dotnet restore
```

Si los paquetes no se instalan bien, estos son los comandos:

```powershell
dotnet add package Pomelo.EntityFrameworkCore.MySql --version 9.0.0
dotnet add package Microsoft.EntityFrameworkCore.Design --version 9.0.0
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer --version 9.0.0
dotnet add package Serilog.AspNetCore --version 9.0.0
dotnet build
```

### 3. Guardar los secretos con Secret Manager

Los secretos **nunca** van en `appsettings.json` (ese archivo se sube a git).

```powershell
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Port=3306;Database=catalogo_galactico_db;User=catalogo_user;Password=SU_CLAVE"
```

Genera **dos claves distintas** de 32 bytes (256 bits) en Base64:

Windows (PowerShell):
```powershell
$bytes = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
[Convert]::ToBase64String($bytes)
```

macOS y Linux:
```bash
openssl rand -base64 32
```

Guárdalas junto con las credenciales del primer administrador:

```powershell
dotnet user-secrets set "Cifrado:Clave" "PEGA_AQUI_LA_PRIMERA_CLAVE"
dotnet user-secrets set "Jwt:Clave" "PEGA_AQUI_LA_SEGUNDA_CLAVE"
dotnet user-secrets set "SeedAdmin:Email" "admin@catalogogalactico.com"
dotnet user-secrets set "SeedAdmin:Password" "AdminGalactico2026!"
dotnet user-secrets list
```

### 4. Versión de MySQL

En `appsettings.json` verifica la versión de MySQL instalada (`SELECT VERSION();`):

```json
"MySql": { "Version": "8.0.36" }
```

### 5. Correr la API

```powershell
dotnet run
```

Al arrancar, la API:

1. **Aplica las migraciones pendientes** (crea las tablas). No hace falta correr `dotnet ef database update`.
2. **Crea el primer Administrador** con `SeedAdmin:Email` / `SeedAdmin:Password`, si no existe ningún personaje con rol `Administrador`.

Swagger (solo en Development): revisa el puerto en consola (ej. `http://localhost:5000/swagger` o `https://localhost:7xxx/swagger`).

### Migraciones con EF (cuando cambies los modelos)

```powershell
dotnet tool install --global dotnet-ef --version 9.0.0
dotnet ef --version

dotnet ef migrations add NombreDelCambio
dotnet ef database update
```

Si `database update` falla por la conexión:
```powershell
dotnet ef database update --connection "Server=127.0.0.1;Port=3306;Database=catalogo_galactico_db;Uid=catalogo_user;Password=TUCLAVE;SslMode=none"
```

---

## Opción B – Docker paso a paso

### Paso 0. Requisitos

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows/macOS) o Docker Engine + plugin Compose (Linux).
- Comprobar:

```powershell
docker --version
docker compose version
```

### Paso 1. Entender los archivos

| Archivo | Para qué sirve |
|---|---|
| [Dockerfile](Dockerfile) | Receta multi-etapa (`.NET 9.0`) para construir la imagen de la API. |
| [.dockerignore](.dockerignore) | Lo que **no** se copia a la imagen (`bin/`, `obj/`, `logs/`, `.git/`, `.env`...). |
| [docker-compose.yml](docker-compose.yml) | Levanta la API + MySQL 8.4 juntos, con red, volúmenes y variables. |
| [.env.example](.env.example) | Plantilla de los secretos. Se copia a `.env`, que **no** se sube a git. |

### Paso 2. Cómo está hecho el Dockerfile

- **Multi-etapa:** compila con `mcr.microsoft.com/dotnet/sdk:9.0` y ejecuta solo con `mcr.microsoft.com/dotnet/aspnet:9.0`.
- **Caché de capas:** copia primero `CatalogoGalacticoApi.csproj` y corre `dotnet restore` antes de copiar el resto del código.
- **Usuario no administrador:** crea `/app/logs` con permisos para `$APP_UID` y corre con `USER $APP_UID`.
- **Puerto explícito:** `ASPNETCORE_HTTP_PORTS=8080` y `EXPOSE 8080`.
- **HEALTHCHECK:** consulta `GET /health` cada 15s usando `bash` y `/dev/tcp/127.0.0.1/8080`.

### Paso 3. Crear el archivo `.env` con tus secretos

Windows (PowerShell):
```powershell
Copy-Item .env.example .env
```

macOS / Linux:
```bash
cp .env.example .env
```

Reemplaza los valores en `.env` (`MYSQL_ROOT_PASSWORD`, `MYSQL_PASSWORD`, `JWT_CLAVE`, `CIFRADO_CLAVE`, `SEED_ADMIN_EMAIL`, `SEED_ADMIN_PASSWORD`, `CORS_ORIGEN`).

> **Ojo:** si guardas datos cifrados con una `CIFRADO_CLAVE` y luego la cambias, esos datos ya no se pueden descifrar.

### Paso 4. Construir la imagen

```powershell
docker build -t catalogogalactico-api:1.0 .
```

### Paso 5. Levantar todo con Docker Compose

```powershell
docker compose up -d --build
```

Qué pasa en orden:
1. Arranca `db` (MySQL 8.4) y crea `catalogo_galactico_db` y `catalogo_user` con las claves del `.env`.
2. Compose espera a que `db` pase su healthcheck (`condition: service_healthy`).
3. Arranca `api`: aplica migraciones, crea el administrador inicial y escucha en el puerto `8080`.

Revisar el estado (espera a que `api` diga `healthy`):

```powershell
docker compose ps
```

### Paso 6. Probar

```powershell
curl http://localhost:8080/health
```

Login con el admin del `.env`:

```powershell
curl -X POST http://localhost:8080/api/auth/login `
  -H "Content-Type: application/json" `
  -d '{"email":"admin@catalogogalactico.com","password":"TU_ADMIN_PASSWORD"}'
```

> En Docker la API corre en `Production`, por lo que Swagger no se habilita.

### Paso 7. Logs y depuración

```powershell
docker compose logs -f api            # logs en vivo de la API
docker compose logs db                # logs de MySQL
docker compose exec api ls /app/logs  # archivos de log de Serilog (volumen api_logs)
docker compose exec db mysql -u catalogo_user -p catalogo_galactico_db
```

Desde tu máquina, MySQL del contenedor está en el puerto **3307** (para no chocar con tu MySQL local en el `3306`).

### Paso 8. Detener y limpiar

```powershell
docker compose down       # detiene y borra contenedores (mantiene volúmenes)
docker compose down -v    # además borra volúmenes: base de datos y logs desde cero
```

### Paso 9. Publicar la imagen en Docker Hub

```powershell
docker login
docker tag catalogogalactico-api:latest sergiofabianguerra/catalogogalactico-api:1.0
docker push sergiofabianguerra/catalogogalactico-api:1.0
```

### Paso 10. Detrás de un proxy (Render / Nginx)

Por seguridad, la API ignora `X-Forwarded-For` salvo para las redes configuradas:

```yaml
environment:
  ProxyConfiable__Redes__0: "10.0.0.0/8"
```

### Problemas comunes

| Síntoma | Causa / solución |
|---|---|
| `Bind for 0.0.0.0:3307 failed: port is already allocated` | Ya hay otro servicio en ese puerto. Cambia el puerto en `docker-compose.yml` o detén el otro contenedor. |
| `Access denied for user 'catalogo_user'` | El volumen se creó con otra clave. Ejecuta `docker compose down -v` y vuelve a levantar. |
| La API queda `unhealthy` | Revisa `docker compose logs api` para ver el error de arranque. |
| Render tarda en responder la primera vez | En el plan Free de Render el servicio se duerme tras 15 minutos de inactividad y tarda ~1 minuto en despertar. |

---

## Endpoints

| Método | Ruta | Quién |
|---|---|---|
| GET | `/health` | Cualquiera (sin rate limiting) |
| POST | `/api/auth/login` | Cualquiera (máx. 5 intentos por minuto por IP) |
| GET | `/api/auth/yo` | Con token |
| GET | `/api/personajes`, `/api/personajes/ranking` | Con token (coordenadas ocultas) |
| GET / PUT | `/api/personajes/{id}` | El propio usuario o Administrador |
| GET | `/api/personajes/{id}/eventos` | El propio usuario o Administrador |
| POST / DELETE | `/api/personajes[/{id}]` | Administrador |
| GET | `/api/cartas`, `/api/cartas/{id}` | Con token |
| POST / PUT | `/api/cartas[/{id}]` | El propio dueño o Administrador |
| GET | `/api/planetas`, `/api/planetas/{id}` | Con token |
| POST / PUT / DELETE | `/api/planetas[/{id}]` | Administrador |
| GET | `/api/eventos`, `/api/eventos/{id}`, `/api/eventos/{id}/mvp` | Con token |
| POST / PUT | `/api/eventos[/{id}]`, `/api/eventos/{id}/simular-batalla` | Administrador |
| GET | `/api/reportes/planetas/mas-activos` | Con token |
| GET | `/api/diagnostico/error` | Administrador (prueba de `ProblemDetails` 500) |
