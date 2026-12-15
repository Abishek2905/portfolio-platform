# Portfolio Platform

Cross-repository orchestration and system-level integration for the Portfolio Platform.

## 1. Purpose

This repository owns the configuration and tooling required to run and validate the Portfolio Platform as an integrated system.

It coordinates independently maintained application components without becoming a shared application-code repository.

The platform is developed incrementally. Each component remains independently maintainable, while this repository establishes the infrastructure and configuration needed to run those components together.

## 2. Repository Architecture

The platform consists of four repositories:

| Repository | Responsibility |
|---|---|
| `portfolio-web` | Next.js frontend application |
| `portfolio-api` | FastAPI backend application |
| `portfolio-worker` | Python background-processing component |
| `portfolio-platform` | Cross-repository orchestration and system-level integration |

PostgreSQL provides the local relational database foundation introduced under PORT-16.

Each application repository independently owns its source code, dependencies, tests, and component-specific build configuration.

### Current architecture

The following components have standalone Docker images:

- Portfolio Web — Next.js standalone runtime.
- Portfolio API — FastAPI runtime.
- Portfolio Worker — Python module runtime.

The platform repository now contains the PostgreSQL Docker Compose service definition.

Full integration of Web, API, Worker, and PostgreSQL is not yet implemented. That work belongs to PORT-17 and subsequent integration tasks.

### Database architecture

Local development uses PostgreSQL in Docker.

Future cloud deployment may use a managed PostgreSQL provider, such as Supabase, but no production database provider has been selected or configured as part of PORT-16.

The intended architecture keeps application database access independent of the infrastructure provider.

Application schemas, migrations, and domain models will be implemented in their respective future work items.

Local development credentials and data must remain separate from any future production database.

## 3. Repository Responsibilities

This repository owns:

- Docker Compose configuration for integrated local development.
- Service coordination and container networking.
- Platform-level environment configuration and documentation.
- Local startup, shutdown, and reset procedures.
- Cross-component integration and system-level validation assets.
- Local PostgreSQL service configuration.
- PostgreSQL development storage and readiness configuration.

This repository does not own:

- Frontend application components.
- Backend business logic or API implementation.
- Worker business logic.
- Shared application/domain models.
- Component-specific dependency declarations or Dockerfiles.
- Database schema definitions and migrations owned by the API.
- Production database hosting or operations.

These boundaries keep the application repositories independently maintainable.

### Component ownership

| Concern | Owner |
|---|---|
| Web application Dockerfile | `portfolio-web` |
| API application Dockerfile | `portfolio-api` |
| Worker application Dockerfile | `portfolio-worker` |
| Local database service | `portfolio-platform` |
| Integrated Docker Compose orchestration | `portfolio-platform` |
| API database models and migrations | Future API/database implementation |
| Production database deployment | Future deployment work |

PORT-16 establishes PostgreSQL as a development service. It does not introduce application tables or persistence logic.

## 4. Prerequisites

### Repository development

- Git for version control.
- A text editor for inspecting and modifying configuration files.

### Local PostgreSQL development

- Docker Desktop or a compatible Docker Engine.
- Docker Compose V2.
- Sufficient local disk space for the PostgreSQL image and persistent volume.

No separate PostgreSQL server installation is required on the host machine.

The official PostgreSQL container image includes the PostgreSQL server and `psql` client.

### Optional graphical database management

DBeaver Community can be installed to inspect databases, execute SQL, and troubleshoot local connections.

DBeaver is not required to start PostgreSQL or run the Docker Compose configuration.

Official download:

https://dbeaver.io/download/

### Verify tools

```bash
git --version
docker --version
docker compose version
docker info
```

The Docker daemon must be available before starting the database.

### Verified development environment

PORT-16 was validated using:

- macOS on an ARM64 development machine.
- Docker Desktop.
- Docker Compose v2.39.1-desktop.1.
- PostgreSQL 17.12 from the `postgres:17` image.
- DBeaver Community 26.3.0.

These are recorded validation versions, not strict minimum requirements for all developers.

Linux and Windows configurations have not been independently validated as part of PORT-16.

## 5. Clone the Repository

Clone the repository:

```bash
git clone https://github.com/Abishek2905/portfolio-platform.git
cd portfolio-platform
```

The repository contains configuration, documentation, and orchestration assets.

It does not require a Python, Node.js, or application dependency installation to run the local PostgreSQL service.

### Prepare the PostgreSQL environment

Create a local configuration file using the tracked template:

```bash
cp compose/.env.example compose/.env
```

Edit `compose/.env` and replace the example password placeholder with a strong, unique development password.

The local environment file must never be committed to Git.

Detailed instructions are provided in:

[Docker Compose Configuration](compose/README.md)

### Validate the Compose configuration

From the repository root:

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml config --quiet
```

A successful validation exits with code `0`.

The `--quiet` flag avoids printing interpolated environment values, which could otherwise expose the configured database password.

### Start PostgreSQL

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml up -d postgres
```

### Check service status

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml ps
```

The PostgreSQL service should eventually report a healthy status.

A temporary `health: starting` status is normal during initialization.

## 6. Repository Structure

```text
portfolio-platform/
├── .gitignore
├── README.md
└── compose/
    ├── .env.example
    ├── .env             # Local only; ignored by Git
    ├── compose.yaml
    └── README.md
```

The tracked repository does not contain the local `.env` file.

### File responsibilities

| File | Purpose |
|---|---|
| `.gitignore` | Excludes local environment files and other non-versioned artifacts |
| `README.md` | Documents platform architecture, responsibilities, and current setup |
| `compose/README.md` | Detailed PostgreSQL and future Compose orchestration documentation |
| `compose/compose.yaml` | Docker Compose service configuration |
| `compose/.env.example` | Safe template for required development configuration |
| `compose/.env` | Local credentials and settings, excluded from Git |

The `compose/` directory will later expand to coordinate the independently maintained application containers.

## 7. Configuration and Secrets

Platform configuration is environment-driven.

### PostgreSQL configuration

PORT-16 introduces three required PostgreSQL settings:

| Variable | Purpose |
|---|---|
| `POSTGRES_USER` | PostgreSQL initialization username |
| `POSTGRES_PASSWORD` | PostgreSQL initialization password |
| `POSTGRES_DB` | Initial development database name |

These values are supplied from `compose/.env`.

The Compose configuration uses required-variable interpolation to reject missing or empty values.

### Configuration template

The tracked `compose/.env.example` file contains development-only example values.

The password placeholder must be replaced before PostgreSQL is started.

A nonempty placeholder is not automatically rejected by Compose, so developers must verify that their actual `.env` contains an appropriate password.

### Secret handling

- Do not commit passwords, access tokens, API keys, or other secrets.
- Do not commit `compose/.env`.
- Do not paste actual database credentials into issue trackers or pull requests.
- Avoid sharing unredacted output from `docker compose config`, because resolved environment values may include secrets.
- Use `docker compose config --quiet` when only configuration validation is required.
- Use different credentials for local development and future cloud environments.

The repository's `.gitignore` excludes local `.env` files while permitting `.env.example`.

This prevents ordinary Git staging of untracked local configuration files but is not a substitute for proper secret management.

### Database initialization behavior

The official PostgreSQL image uses `POSTGRES_USER`, `POSTGRES_PASSWORD`, and `POSTGRES_DB` during initial database setup when its data directory is empty.

Changing those environment variables after the database volume has been initialized does not automatically rename the existing database, change database roles, or update an existing role's password.

Existing database configuration must be changed through appropriate PostgreSQL administration procedures.

Do not delete the volume merely to apply a configuration change unless an intentional reset is required.

### Database accounts

The local environment validated during PORT-16 used the `postgres` account.

This is acceptable for the initial isolated development foundation but is not intended as the final least-privileged application account.

Future application database access should use an appropriately scoped database role.

## 8. Current Validation

### Repository checks

Inspect the working tree:

```bash
git status --short
git ls-files
```

Verify local credential exclusion:

```bash
git check-ignore -v compose/.env
```

Verify tracked changes for whitespace issues:

```bash
git diff --check
```

For newly staged files, use:

```bash
git diff --cached --check
```

Note that `git diff --check` does not inspect untracked files.

### PostgreSQL Compose validation

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml config --quiet
```

Expected result: exit code `0`.

### PostgreSQL startup and readiness

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml up -d postgres

docker compose --env-file compose/.env \
  -f compose/compose.yaml ps
```

Expected:

- PostgreSQL container running.
- Healthy status after initialization.
- Host port published at `127.0.0.1:5432`.
- Persistent named volume available.

### SQL execution

The PostgreSQL `psql` client was used to execute queries and verify database connectivity.

The database returned PostgreSQL version 17.12 during PORT-16 validation.

### Network authentication

A separate temporary PostgreSQL client container connected through the Compose network using the hostname `postgres`.

Validated:

- Docker service-name resolution.
- Successful authentication using the correct password.
- Rejection of an intentionally incorrect password.
- Successful SQL execution after authentication.

The negative authentication test returned exit code `2`, and the successful test returned exit code `0`.

Connections made from within the PostgreSQL container itself may use local trust authentication. Such connections are not sufficient evidence of password enforcement for external clients.

### Persistence

A temporary table named `persistence_data` was created, populated, and queried.

The PostgreSQL container was then forcibly recreated while retaining the named volume.

The previously inserted record remained available after recreation.

The temporary table was subsequently removed through DBeaver.

This verifies persistence across container recreation, not database backup and recovery.

### DBeaver connectivity

DBeaver Community successfully connected to the localhost PostgreSQL service and retrieved the temporary test data.

The database was accessible through the `public` schema.

### Shutdown and restart

The PostgreSQL container was stopped using Docker Compose.

The process exited with code `0`.

After restarting the service, PostgreSQL returned to a healthy state.

### Configuration failure diagnostics

A missing required environment variable caused Docker Compose validation to fail with a descriptive message and exit code `1`.

### Validation scope

PORT-16 validates local PostgreSQL setup and operation.

It does not validate:

- Application database models.
- Schema migrations.
- Web/API/Worker integration.
- Cloud database deployment.
- Production access control.
- Database backups and disaster recovery.
- Multi-user workloads or performance.

Detailed commands and troubleshooting procedures are documented in `compose/README.md`.

## 9. Planned Integration

The implementation sequence is:

1. **Application containerization — completed through PORT-13, PORT-14, and PORT-15.**
2. **Local PostgreSQL configuration — implemented and locally validated under PORT-16.**
3. **Docker Compose service orchestration — planned under PORT-17.**
4. API health validation.
5. Web-to-API connectivity verification.
6. Integrated setup documentation and acceptance testing.

### Next integration stage

PORT-17 will introduce integrated orchestration for the existing components.

The PostgreSQL service defined in PORT-16 provides the database foundation for that work.

Database models and migration management remain separate implementation concerns.

### Future managed database hosting

A managed PostgreSQL provider may be selected during deployment planning.

Supabase is a possible option, but PORT-16 does not require a Supabase project, Supabase CLI, Supabase SDK, or cloud database connection.

The platform should retain portable PostgreSQL connectivity wherever practical.

Local and production databases will use separate credentials and data.

## 10. Project Tracking

Engineering work is tracked in Jira under the Portfolio Platform project.

Related issues:

- [PORT-3 — Integrated local Portfolio Platform environment](https://abishekmugunthan29.atlassian.net/browse/PORT-3)
- [PORT-13 — Containerize portfolio-api](https://abishekmugunthan29.atlassian.net/browse/PORT-13)
- [PORT-14 — Containerize portfolio-web](https://abishekmugunthan29.atlassian.net/browse/PORT-14)
- [PORT-15 — Containerize portfolio-worker](https://abishekmugunthan29.atlassian.net/browse/PORT-15)
- [PORT-16 — Configure local PostgreSQL service](https://abishekmugunthan29.atlassian.net/browse/PORT-16)
- [PORT-17 — Integrated Docker Compose orchestration](https://abishekmugunthan29.atlassian.net/browse/PORT-17)

Implementation decisions and validation evidence are recorded in Jira comments, GitHub pull requests, and the existing Portfolio Platform V1 Implementation Roadmap in Confluence.

[Portfolio Platform — V1 Implementation Roadmap](https://abishekmugunthan29.atlassian.net/wiki/spaces/~61ab1b6c744c4d00694353ae/pages/10944621)

This README describes the implemented local PostgreSQL foundation and the platform's intended ownership boundaries.

It does not claim that the complete integrated application stack or production infrastructure has been deployed.
