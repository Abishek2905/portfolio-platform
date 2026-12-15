# Docker Compose Configuration

This directory contains Docker Compose configuration used to run the Portfolio Platform components in a local development environment.

PORT-16 introduces the PostgreSQL database service. Full orchestration of Web, API, Worker, and PostgreSQL will be implemented in PORT-17.

## 1. Ownership

The platform repository coordinates:

- Portfolio Web.
- Portfolio API.
- Portfolio Worker.
- PostgreSQL.

Component-specific application code, dependency declarations, tests, and Dockerfiles remain in their respective repositories.

This directory owns the local database service definition, environment configuration, persistent storage configuration, readiness checks, and relevant operational documentation.

It does not own SQLAlchemy models, Alembic migrations, application domain schemas, or production database administration.

## 2. Current Status

### Implemented under PORT-16

- PostgreSQL 17 using the official Docker image.
- Environment-driven database initialization.
- Required-variable validation.
- Persistent named storage.
- Localhost-only port publishing.
- PostgreSQL readiness health check.
- Docker Compose startup and shutdown.
- Docker-network connectivity and password-authentication validation.
- DBeaver Community connectivity.
- Data persistence across container recreation.
- Missing-configuration failure diagnostics.

### Not yet implemented

- Combined Web/API/Worker/PostgreSQL Compose configuration.
- API database connections.
- Application domain tables.
- SQLAlchemy or Alembic integration.
- Database schema migrations.
- Production database deployment.
- Automated backup and recovery.
- Database monitoring infrastructure beyond local tools.

The current service can be started independently without the application containers.

## 3. Prerequisites

Required:

- Docker Desktop or compatible Docker Engine.
- Docker Compose V2.
- Git.
- Access to the `portfolio-platform` repository.

Optional:

- DBeaver Community for graphical database management.

No separate PostgreSQL server installation is required on the host.

### Verify Docker

Run from the repository root:

```bash
docker --version
docker compose version
docker info
```

The Docker daemon must be running.

### Verified environment

PORT-16 was locally validated on macOS using Docker Desktop, Docker Compose v2.39.1-desktop.1, PostgreSQL 17.12, and DBeaver Community 26.3.0.

The PostgreSQL server reported the ARM64 architecture during validation.

## 4. Directory Structure

```text
compose/
├── .env.example
├── .env
├── compose.yaml
└── README.md
```

The `.env` file is local-only and ignored by Git.

| File | Responsibility |
|---|---|
| `compose.yaml` | PostgreSQL service configuration |
| `.env.example` | Public, safe configuration template |
| `.env` | Local development environment values and credentials |
| `README.md` | Setup, operation, validation, and troubleshooting |

All documented commands in this guide assume execution from the `portfolio-platform` repository root unless stated otherwise.

## 5. PostgreSQL Service

The Compose configuration defines a service named `postgres`.

### Image

The service uses:

`postgres:17`

This selects the official PostgreSQL image's version 17 major release.

The tag does not pin an exact patch version. Image pulls may retrieve a newer PostgreSQL 17 maintenance release.

PostgreSQL 17.12 was observed during the original local validation.

### Service environment

The PostgreSQL container receives:

- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `POSTGRES_DB`

All three must be present and nonempty.

Docker Compose uses required-variable interpolation with the `:?` modifier to reject missing or empty values.

### Persistent storage

The service mounts a named volume at:

`/var/lib/postgresql/data`

This is the expected PostgreSQL 17 image data directory.

The Compose configuration declares a named volume called `postgres_data`.

With the default Compose project name derived from the `compose` directory, Docker created:

`compose_postgres_data`

The effective volume name may differ if the Compose project name is changed.

### Port configuration

PostgreSQL publishes port 5432 through:

`127.0.0.1:5432`

This allows local desktop applications, such as DBeaver, to connect without publishing the database port on every host network interface.

The binding is intended for local development only.

### Internal service discovery

Other containers attached to the same Compose network can reach PostgreSQL using:

- Host: `postgres`
- Port: `5432`

The service name is used for internal container DNS resolution.

The host-side published port is not required for communication between services on the same Docker network.

Full application integration belongs to PORT-17.

### Readiness health check

The service uses PostgreSQL's `pg_isready` utility.

The command checks the configured database username, database name, and TCP loopback interface within the container.

The configured health-check timing is:

| Setting | Value |
|---|---|
| Interval | 10 seconds |
| Timeout | 5 seconds |
| Retries | 5 |
| Start period | 30 seconds |

The startup grace period does not force PostgreSQL to wait 30 seconds before becoming healthy.

A passing readiness check indicates that PostgreSQL is accepting connections.

It does not establish that a supplied password is valid or that application-specific queries can execute.

Authentication and SQL execution were tested separately.

## 6. Environment Configuration

### Create the local environment file

From the repository root:

```bash
cp compose/.env.example compose/.env
```

Edit `compose/.env` using a text editor.

Set the development database name, username, and a strong, unique password.

### Required variables

| Variable | Purpose |
|---|---|
| `POSTGRES_USER` | PostgreSQL initialization role |
| `POSTGRES_PASSWORD` | Password for that role |
| `POSTGRES_DB` | Database created during first initialization |

The tracked `.env.example` provides non-secret example values and a password placeholder.

The placeholder `REPLACE_WITH_LOCAL_PASSWORD` must not be used as an actual password.

Docker Compose only checks whether required values are absent or empty. It does not check password strength or detect unreplaced placeholders.

### Protect local credentials

The root `.gitignore` includes rules for local `.env` files.

Verify:

```bash
git check-ignore -v compose/.env
```

The expected result identifies the root `.gitignore` rule excluding `compose/.env`.

The local `.env` must not appear in the final committed changes.

Do not share actual database passwords in screenshots, logs, pull requests, or documentation.

### Important initialization behavior

The official PostgreSQL Docker image applies its database initialization environment variables when the data directory is empty.

When an initialized named volume is reused, changing `.env` does not automatically recreate the database, rename users, or update passwords.

Do not delete an existing volume merely to apply a configuration change.

### Development account

The actual PORT-16 validation environment used:

- Database: `PORTFOLIO_DEV_DB`
- Username: `postgres`

The role `postgres` is privileged.

This initial environment establishes the development database foundation. A least-privileged application account should be introduced before application-level database access is deployed beyond this isolated setup.

## 7. Validate the Compose Configuration

Run:

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml config --quiet
```

Expected: no error output and exit code `0`.

To inspect the exit code:

```bash
echo "Exit code: $?"
```

Run the exit-code check immediately after the Compose command.

### Why use --quiet?

The standard Docker Compose configuration output can contain resolved environment values, including the database password.

The `--quiet` option validates the configuration without printing those values.

### Negative configuration test

To verify that missing environment configuration fails before the database starts, run:

```bash
env -u POSTGRES_USER -u POSTGRES_PASSWORD -u POSTGRES_DB \
  docker compose --env-file /dev/null \
  -f compose/compose.yaml config --quiet

echo "Exit code: $?"
```

Expected: a diagnostic identifying a required missing variable and a nonzero exit code.

During PORT-16 validation, the missing `POSTGRES_USER` setting produced an actionable error and exit code `1`.

This command does not modify `compose/.env` or permanently unset variables in the calling shell.

## 8. Start PostgreSQL

From the repository root:

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml up -d postgres
```

On the first execution, Docker may download the PostgreSQL image.

Compose creates the required network, volume, and service container.

### Initial observed resources

PORT-16 produced:

| Resource | Observed name |
|---|---|
| Service container | `compose-postgres-1` |
| Docker network | `compose_default` |
| Docker volume | `compose_postgres_data` |
| Image | `postgres:17` |

These names depend on the Compose project name and are not guaranteed for every checkout.

### Verify startup

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml ps
```

Expected:

- Container running.
- Health status eventually healthy.
- Published port `127.0.0.1:5432->5432/tcp`.

A temporary `health: starting` status is normal.

### View database logs

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml logs --tail=100 postgres
```

Use logs to investigate startup or authentication failures.

Avoid publishing logs containing sensitive information.

## 9. SQL Connectivity Validation

PostgreSQL includes the `psql` command-line client.

### Check the PostgreSQL server version

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml exec postgres sh -c \
  'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
  -P pager=off -c "SELECT version();"'
```

Expected: PostgreSQL version information and one result row.

The initial validated version was PostgreSQL 17.12.

### Why use a container shell?

The variables in `compose/.env` are consumed by Docker Compose and provided to the PostgreSQL service.

They are not automatically exported into your macOS terminal's environment.

Using a shell inside the container allows the container's environment variables to be expanded there.

The single quotes prevent the host shell from expanding them first.

### Important limitation

A connection initiated from inside the PostgreSQL container may use local authentication rules that do not require password verification.

Therefore, local `psql` success establishes database accessibility and SQL execution but does not independently establish password authentication for external clients.

## 10. Verify Network Password Authentication

For representative application-network validation, run a temporary PostgreSQL client container on the same Docker network.

This is closer to how a future FastAPI service will connect.

The following commands use the Compose project network named `compose_default`, as observed during PORT-16 testing.

If the Compose project name changes, identify the current network before executing these commands.

### Incorrect-password test

```bash
docker run --rm \
  --network compose_default \
  --env-file compose/.env \
  postgres:17 \
  sh -c 'PGPASSWORD="intentionally_invalid_test_password" \
  psql -h postgres -p 5432 \
  -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
  -P pager=off -c "SELECT 1;"'

echo "Exit code: $?"
```

Expected:

- Authentication failure.
- A nonzero exit code.
- No successful SQL result.

The PORT-16 validation produced a password-authentication error and exit code `2`.

### Correct-password test

```bash
docker run --rm \
  --network compose_default \
  --env-file compose/.env \
  postgres:17 \
  sh -c 'PGPASSWORD="$POSTGRES_PASSWORD" \
  psql -h postgres -p 5432 \
  -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
  -P pager=off \
  -c "SELECT current_database(), current_user;"'

echo "Exit code: $?"
```

Expected:

- Successful connection.
- Configured database and username returned.
- Exit code `0`.

The PORT-16 validation succeeded.

Both commands automatically remove their temporary client containers through `--rm`.

The correct-password test uses the development password inside a temporary container. Do not enable shell tracing or publish command environments containing secrets.

### Observed authentication distinction

An intentionally incorrect password was accepted by a loopback connection initiated inside the PostgreSQL server container.

A connection from a separate Docker container correctly rejected the same incorrect password.

This is consistent with PostgreSQL applying different authentication rules based on the connection source.

Network-facing password enforcement was validated using the separate-container approach.

## 11. Connect Using DBeaver Community

DBeaver Community is an optional graphical database client.

It was successfully used during PORT-16 validation.

Download:

https://dbeaver.io/download/

### Connection configuration

Create a PostgreSQL connection using:

| Field | Value |
|---|---|
| Database type | PostgreSQL |
| Host | `127.0.0.1` |
| Port | `5432` |
| Database | Value from `POSTGRES_DB` |
| Username | Value from `POSTGRES_USER` |
| Password | Value from `POSTGRES_PASSWORD` |
| SSL | Disabled for local-only development |

The PostgreSQL JDBC driver may need to be downloaded during first-time DBeaver setup.

### Validate the connection

Use DBeaver's Test Connection action.

Once connected:

1. Expand the PostgreSQL connection.
2. Expand the configured database.
3. Expand `Schemas`.
4. Select `public`.
5. Inspect its tables and other database objects.

During PORT-16 validation, DBeaver successfully retrieved a test record from the `public.persistence_data` table.

That temporary table was subsequently removed.

### DBeaver versus Docker Desktop

Docker Desktop is used for:

- Container lifecycle.
- Container state.
- Container logs.
- Container CPU and memory information.
- Docker volumes and networking.

DBeaver is used for:

- SQL queries.
- Database inspection.
- Tables and schema browsing.
- SQL troubleshooting.
- Database connection verification.

Neither tool replaces PostgreSQL's actual database server.

## 12. Persistent Storage

The PostgreSQL service uses a named Docker volume.

The logical name in the Compose configuration is:

`postgres_data`

During PORT-16 validation, Docker created:

`compose_postgres_data`

The volume is mounted at:

`/var/lib/postgresql/data`

### Why a named volume?

A named volume stores PostgreSQL database files independently of the container's writable layer.

When the container is recreated, the same named volume can be reattached.

This is essential for local database persistence.

### Persistence validation performed

During PORT-16 validation:

1. A temporary table named `persistence_data` was created.
2. A record with `id = 1` and `message = hello` was inserted.
3. The record was retrieved successfully.
4. The PostgreSQL container was forcibly recreated.
5. The recreated container became healthy.
6. The same record remained available.
7. The temporary table was removed after validation.

This verified persistent data storage across container recreation.

### Recreate the container

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml up -d --force-recreate postgres
```

This replaces the service container while preserving its existing named volume.

### Persistence behavior

| Operation | Expected data behavior |
|---|---|
| Container stop | Preserved |
| Container restart | Preserved |
| Container recreation | Preserved if the named volume is reused |
| `docker compose down` | Named volume preserved by default |
| `docker compose down -v` | Named volume removed |
| Explicit Docker volume deletion | Data can be permanently lost |

### Important warning

Do not use `down -v` or Docker volume-pruning commands unless intentionally resetting and discarding the development database.

A named volume is not a backup.

Backup, restoration, and recovery procedures are outside PORT-16.

## 13. Stop, Restart, and Remove Containers

### Stop PostgreSQL without removing its container

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml stop postgres
```

Inspect the stopped container:

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml ps -a
```

During validation, PostgreSQL stopped cleanly with exit code `0`.

### Restart the existing container

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml start postgres
```

Verify:

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml ps
```

The service should return to a healthy state.

### Remove the service container while preserving data

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml down
```

This normally removes the Compose containers and network but retains the named volume.

The database can subsequently be started again using `up -d`.

### Destructive reset

The `down -v` option removes Compose-managed named volumes.

This can permanently delete local PostgreSQL data.

Do not use it as a routine cleanup operation.

## 14. Troubleshooting

### Docker daemon unavailable

Check:

```bash
docker info
```

Ensure Docker Desktop or the appropriate Docker daemon is running.

### Missing environment variable

Verify that the required variables are present in `compose/.env`.

Use:

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml config --quiet
```

The required-variable expressions provide diagnostics when a setting is missing or empty.

### Password placeholder not replaced

If `POSTGRES_PASSWORD` still contains the example placeholder, change it before initializing the database.

Compose does not automatically distinguish placeholder text from a real password.

### Password authentication fails

Verify:

- Correct username.
- Correct password.
- Correct database name.
- Correct TCP hostname and port.
- Whether the database volume was initialized using different credentials.

Remember that changing `.env` does not automatically update passwords in an already initialized database.

### Incorrect password works inside the database container

Local connections may use PostgreSQL authentication rules that permit trusted access.

Test authentication from a separate Docker container on the Compose network.

Do not interpret an internal loopback connection as proof that externally reachable connections are unauthenticated.

### Port 5432 is already in use

Check whether another local PostgreSQL installation or container is using port 5432.

The host-side published port may need to change if it is occupied.

The PostgreSQL container can continue to use port 5432 internally.

If the host port changes, update the DBeaver connection accordingly.

### PostgreSQL is running but unhealthy

Inspect:

```bash
docker compose --env-file compose/.env \
  -f compose/compose.yaml ps

docker compose --env-file compose/.env \
  -f compose/compose.yaml logs --tail=100 postgres
```

Investigate initialization errors, configuration problems, data-directory issues, and readiness failures.

### Database does not exist

Confirm `POSTGRES_DB` and the actual database names.

If the named volume was previously initialized, changing `POSTGRES_DB` in `.env` does not automatically create another database.

### DBeaver cannot connect

Verify:

- PostgreSQL is running.
- Container health is healthy.
- Host is `127.0.0.1`.
- Port matches the published host port.
- Username and database are correct.
- Password matches the initialized PostgreSQL role.
- The PostgreSQL JDBC driver is installed.

Also check whether the connection is accidentally targeting another local PostgreSQL server.

### Data disappeared after a reset

Determine whether the named volume was removed or the Compose project name changed.

A different Compose project name can cause Docker to create a differently named volume.

Review available volumes before deleting or recreating data.

### PostgreSQL outputs an interactive pager

Use the `psql` option:

`-P pager=off`

If already inside a pager such as `less`, press `q` to exit.

### Temporary SQL test objects

The PORT-16 persistence validation used a table named `persistence_data`.

The table was removed after successful testing.

Do not treat it as an application schema or reintroduce it as a permanent project table.

## 15. Security Considerations

The local PostgreSQL setup incorporates:

- Localhost-only host port publishing.
- Nonempty required configuration values.
- A local environment file excluded from Git.
- PostgreSQL password authentication for separate-container connections.
- Explicit database readiness checks.
- Separate development and future production environments.

These measures are appropriate for establishing the local development baseline.

They do not provide complete production security hardening.

### Remaining security considerations

Future implementation should address:

- Least-privileged application database roles.
- Production secret management.
- TLS for remote database connections where required.
- Network restrictions.
- Backup and recovery.
- Database patch management.
- Audit and monitoring requirements.
- Production deployment configuration.

Do not expose the development PostgreSQL service directly to the public internet.

## 16. PORT-16 Validation Summary

The following checks passed during local implementation:

| Validation | Result |
|---|---|
| Docker Compose configuration parsing | PASS |
| Required environment variable interpolation | PASS |
| PostgreSQL image pull | PASS |
| PostgreSQL container startup | PASS |
| Container health check | PASS |
| Localhost-only port binding | PASS |
| Named volume creation | PASS |
| Docker network creation | PASS |
| PostgreSQL SQL execution | PASS |
| PostgreSQL version verification | PASS — 17.12 |
| Separate-container DNS resolution | PASS |
| Incorrect-password rejection over Docker network | PASS |
| Correct-password authentication | PASS |
| SQL insert and retrieval | PASS |
| Persistence after container recreation | PASS |
| DBeaver connection and data retrieval | PASS |
| Temporary test-table cleanup | PASS |
| Graceful container shutdown | PASS |
| Container restart and health recovery | PASS |
| Missing required configuration error | PASS |
| Git exclusion of local `.env` | PASS |

### Limitations

These are local development validation results.

No production database has been deployed.

No application-level database integration, schema migration, backup/restore workflow, or automated CI database test suite was validated under PORT-16.

## 17. Next Implementation Stage

PORT-17 will extend local Docker Compose orchestration to include:

- Portfolio Web.
- Portfolio API.
- Portfolio Worker.
- PostgreSQL.

The PostgreSQL service introduced under PORT-16 will form part of that integrated setup.

Application database schemas, models, migrations, and domain-level persistence will be implemented separately.

Until then, PostgreSQL remains a standalone local development service.

Engineering progress is tracked through Jira, GitHub pull requests, and the existing Portfolio Platform Confluence roadmap.
