# Seedkeepers local development platform

This repository contains the four backing services required by the Sprint I
walking skeleton. Docker Compose starts PostgreSQL, Redis, RabbitMQ and
Keycloak. The four Spring Boot applications run separately on the host using
their Gradle wrappers. This setup is for local development and demonstration;
it is not a production deployment.

## Requirements

Install Java 21, Git, Docker Desktop (Linux containers), and HTTPie. Allocate
at least four CPUs and 6 GB of memory to Docker. Start Docker Desktop before
running the commands below. No global Gradle installation is required.

## Configure the local issuer hostname

Open an elevated PowerShell window and inspect the Windows hosts file. If no
conflicting entry exists, append the following line. This makes the browser,
Edge, and the resource servers use the same Keycloak issuer hostname.

```powershell
Get-Content C:\Windows\System32\drivers\etc\hosts
Add-Content C:\Windows\System32\drivers\etc\hosts '127.0.0.1 keycloak'
ping -4 keycloak
```

Do not append a second entry if the correct mapping already exists. Resolve
any conflicting mapping first. The issuer must be exactly
`http://keycloak:8080/realms/Seedkeepers` in every application.

## Start the platform

From the deployment repository root, run the following commands. Do not run
them from an unrelated Compose project or while the old Polar containers own
the same ports. Stop conflicting old containers rather than deleting their data.

```powershell
Set-Location docker
docker compose config
docker compose up -d
docker compose ps
```

| Component | Host address or port | Purpose |
|---|---|---|
| PostgreSQL | localhost:5432 | Business-service databases |
| Redis | localhost:6379 | Edge sessions and rate limiting |
| RabbitMQ | localhost:5672 | Reservation event transport |
| RabbitMQ UI | http://localhost:15672 | Exchange/queue inspection |
| Keycloak | http://keycloak:8080 | OIDC identity provider |

The database initialization script creates `catalog`, `transaction` and
`germination` on first startup. Flyway creates the tables when each business
application starts. The committed realm file imports the required roles,
users and clients automatically. No manual creation in the Keycloak console
is required. The Compose port mappings bind the infrastructure to loopback.

## Verify the platform

```powershell
docker exec postgres psql -U user -c '\l'
docker exec redis redis-cli ping
$issuer = 'http://keycloak:8080/realms/Seedkeepers'
Invoke-RestMethod "$issuer/.well-known/openid-configuration" |
  Select-Object issuer,authorization_endpoint,token_endpoint,jwks_uri
```

Expect all three databases, a Redis `PONG`, and the exact issuer in the OIDC
discovery document. If a container is still initializing, inspect its logs:

```powershell
docker compose logs postgres --tail 100
docker compose logs keycloak --tail 100
```

The development PostgreSQL and RabbitMQ credentials are `user`/`password`.
The Keycloak administration console uses `admin`/`password`. Development
users are `maya`, `milo` and `lena`, all with password `password`. Open the
Keycloak console to inspect the imported Seedkeepers realm, member and
librarian roles, and the edge-service and seedkeepers-test clients. The
confidential client secret in the committed realm matches the Edge
configuration and is disposable. Never commit personal credentials, real
access tokens or production secrets.

## Shutdown and reset

Stop each host application with Ctrl+C before stopping Compose. To stop the
platform without explicitly removing volumes, run `docker compose down` from
the docker directory. If you need to recreate a completely fresh local demo
and have confirmed that the data is disposable, use the following commands.
They delete this Compose project's data volumes and recreate the databases
and realm. Never run this against another project's or a shared database.

```powershell
docker compose down -v
docker compose up -d
```

When changing a migration in a database used by another teammate, create a
new Flyway migration instead of deleting or editing the applied migration.
