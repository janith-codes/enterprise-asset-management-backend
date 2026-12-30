# Local SQL Server

A SQL Server 2022 Developer Edition container for local development, defined in
[`infrastructure/docker/compose.yaml`](../../infrastructure/docker/compose.yaml).

> [!WARNING]
> **Local development only.** This setup uses the `sa` login, a self-signed TLS certificate and a
> password stored in a local file. None of that is acceptable in a shared or production
> environment. See [Development versus production](#development-versus-production).

## Contents

- [What you get](#what-you-get)
- [Prerequisites](#prerequisites)
- [Environment variables](#environment-variables)
- [Start](#start)
- [Stop and shut down](#stop-and-shut-down)
- [Persistent data](#persistent-data)
- [Recovery model](#recovery-model)
- [Connection string](#connection-string)
- [Testing the connection](#testing-the-connection)
- [Troubleshooting](#troubleshooting)
- [Rotating the SA password](#rotating-the-sa-password)
- [Development versus production](#development-versus-production)

## What you get

| | |
| --- | --- |
| Image | `mcr.microsoft.com/mssql/server:2022-CU28-ubuntu-22.04` (official Microsoft image, pinned) |
| Edition | Developer (`MSSQL_PID=Developer`): full feature set, licensed for development and test only |
| Container | `eam-sqlserver` |
| Database | `EamDb`, created empty by the one-shot `eam-sqlserver-init` task |
| Recovery model | `SIMPLE` on `EamDb`, set by the same task ([why](#recovery-model)) |
| Port | `127.0.0.1:1433` (loopback only) |
| Data volume | `eam-sqlserver-data` mounted at `/var/opt/mssql` |
| Memory | Container limit 3 GiB; SQL Server capped at 2560 MB inside it |
| Health check | `sqlcmd … -Q "SELECT 1"` every 10 s |

The database starts **empty**. Module schemas (`organization`, `identity`, `assets`,
`maintenance`) and tables are created by each module's EF Core migrations, not by this container.

## Prerequisites

- **Docker Desktop** running with the WSL 2 / Linux engine, and at least 4 GB of memory available to it
- **Docker Compose v2** (bundled with Docker Desktop)
- Port **1433** free on `127.0.0.1`, or a different port set in `.env`
- About **2.2 GB** of disk for the image, plus whatever the database grows to

## Environment variables

Credentials are never stored in `compose.yaml`. Compose reads them from
`infrastructure/docker/.env`, which is git-ignored.

```powershell
cd infrastructure/docker
Copy-Item .env.example .env
```

Then edit `.env`:

| Variable | Required | Notes |
| --- | --- | --- |
| `ACCEPT_EULA` | yes | Set to `Y` to accept the SQL Server license terms |
| `MSSQL_SA_PASSWORD` | yes | At least 8 characters from three of: upper case, lower case, digits, symbols. Use 20+ random characters |
| `MSSQL_HOST_PORT` | no | Host port on `127.0.0.1`; defaults to `1433` |

To generate a strong password in PowerShell (no characters that need escaping):

```powershell
$chars = 'ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz23456789!%*-_+.@'
-join (1..32 | ForEach-Object { $chars[[Security.Cryptography.RandomNumberGenerator]::GetInt32($chars.Length)] })
```

> [!NOTE]
> `RandomNumberGenerator.GetInt32` needs PowerShell 7. On Windows PowerShell 5.1, use a password
> manager to generate the password instead.

If either required variable is missing, `docker compose` stops with an error naming it, before
any container starts.

## Start

From `infrastructure/docker`:

```powershell
docker compose up -d
```

Compose starts `eam-sqlserver`, waits for its health check to pass, then runs `eam-sqlserver-init`
once to create `EamDb` if it does not exist yet and set its recovery model to `SIMPLE`. The task is
idempotent: it runs on every `up` and changes nothing when the database is already in that state.
On a warm machine this takes about 10 seconds.

The task prints one line when it succeeds:

```
EAM_INIT_OK EamDb ready: recovery model SIMPLE (retries: 1)
```

### How the init task handles startup and failures

The health check only proves SQL Server answers on `master`. Right after a restart, `ALTER
DATABASE [EamDb]` can fail for a few seconds even though `sys.databases` already reports `EamDb`
as `ONLINE`. The server sends `Msg 5011` followed by `Msg 5069`; inside `TRY/CATCH` the error
number is `5069`. The task handles this as follows:

| Situation | Behavior |
| --- | --- |
| `CREATE DATABASE` fails | Fails at once with `Msg 50001` after the server's own error (for example `5170`/`1802`) |
| Login lacks `ALTER ANY DATABASE` | Fails at once with `Msg 50002`; never retried |
| `ALTER DATABASE` raises `5069` and `EamDb` is `ONLINE` or `RECOVERING` | Retried once per second, logging `Retry N: error 5069 (...)` |
| Any other error number, or `EamDb` in any other state | Re-thrown at once |
| Still failing after 60 seconds | Re-thrown; the task exits non-zero |
| Recovery model not `SIMPLE` after the loop | Fails with `Msg 50003` |

Every wait is bounded:

| Limit | Value |
| --- | --- |
| Lock wait per statement | `SET LOCK_TIMEOUT 5000` (5 s) |
| Retry window | 60 s, measured on the server clock |
| Login timeout | 30 s (`sqlcmd -l 30`) |
| Whole batch | 90 s (`sqlcmd -t 90`) |

`sqlcmd` exits with code 0 after a query timeout, so a timeout alone would look like success. The
task therefore reports success only when `sqlcmd` exits 0 **and** the output contains the
`EAM_INIT_OK` line, which the batch prints as its very last statement. Anything else makes the
container exit non-zero, so `docker compose ps -a` never shows `Exited (0)` for a failed run.

```powershell
docker compose ps -a
```

Expected:

```
NAME                 STATUS                      PORTS
eam-sqlserver        Up 30 seconds (healthy)     127.0.0.1:1433->1433/tcp
eam-sqlserver-init   Exited (0) 20 seconds ago
```

`eam-sqlserver-init` showing **Exited (0)** is correct: it is a one-shot task.

## Stop and shut down

| Command | Containers | Data |
| --- | --- | --- |
| `docker compose stop` | stopped, kept | kept |
| `docker compose down` | removed | **kept** in the `eam-sqlserver-data` volume |
| `docker compose down -v` | removed | **deleted permanently** |

`restart: unless-stopped` brings SQL Server back after a Docker Desktop restart, unless you
stopped it yourself.

## Persistent data

All SQL Server files (`master`, `EamDb`, logs, the generated certificate) live in the named volume
`eam-sqlserver-data`. It survives `docker compose down`, container recreation and image updates.

```powershell
docker volume inspect eam-sqlserver-data
```

To start again from a clean, empty server:

```powershell
docker compose down -v
docker compose up -d
```

> [!CAUTION]
> `down -v` deletes every database in the container. There is no undo.

## Recovery model

`EamDb` uses the **`SIMPLE`** recovery model. **This is a local development setting only.**

New databases inherit `FULL` recovery from the `model` database. Under `FULL`, the transaction log
is only truncated by transaction log backups. This container has no backups, so under `FULL` the
log file would keep growing as migrations and test data are applied, until it fills the disk or
the volume. Under `SIMPLE`, SQL Server reuses log space automatically at each checkpoint.

The trade-off: `SIMPLE` allows no point-in-time restore. That is acceptable here, where the data
is disposable and can be recreated with `docker compose down -v`.

The init task reapplies `SIMPLE` on every `docker compose up`, so a manual change to `FULL` is
reverted on the next start. To check the current setting:

```powershell
docker exec eam-sqlserver /bin/bash -c 'SQLCMDPASSWORD=$MSSQL_SA_PASSWORD /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -C -d EamDb -h -1 -W -Q ''SELECT recovery_model_desc FROM sys.databases WHERE database_id = DB_ID();'''
```

> [!IMPORTANT]
> Production databases must use **`FULL`** recovery with scheduled full, differential and
> transaction log backups (or a managed service that provides them), so data can be restored to a
> point in time.

## Connection string

For local development:

```
Server=localhost,1433;Database=EamDb;User Id=sa;Password=<MSSQL_SA_PASSWORD>;Encrypt=True;TrustServerCertificate=True
```

- **`Encrypt=True`**: traffic is encrypted with TLS. Do not set `Encrypt=False`; there is no reason
  to turn encryption off, even locally.
- **`TrustServerCertificate=True`**: the container generates a **self-signed** certificate, which
  no client can validate against a certificate authority. This setting accepts it without
  validation. It is acceptable **only** for a local container on `localhost`.

> [!IMPORTANT]
> The API does not read a connection string yet. When it does, keep the value out of
> `appsettings*.json` and store it with user secrets:
>
> ```powershell
> dotnet user-secrets --project src/Bootstrapper/Eam.Api set "ConnectionStrings:EamDb" "<connection string>"
> ```

## Testing the connection

### From inside the container (no client install needed)

The image ships `sqlcmd` (tools18). `-C` trusts the self-signed certificate. The password is read
from the container's own environment, so it never appears on your command line. The quoting below
works in both Windows PowerShell 5.1 and PowerShell 7:

```powershell
docker exec eam-sqlserver /bin/bash -c 'SQLCMDPASSWORD=$MSSQL_SA_PASSWORD /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -C -d EamDb -Q ''SELECT @@VERSION; SELECT DB_NAME() AS CurrentDb;'''
```

### From the host

- **Rider / DataGrip:** add a *Microsoft SQL Server* data source with host `localhost`, port `1433`,
  user `sa`, database `EamDb`. If the connection test reports an untrusted certificate, set the
  driver property `trustServerCertificate` to `true` (Advanced tab).
- **sqlcmd on Windows** (if installed): `sqlcmd -S localhost,1433 -U sa -d EamDb -C`
- **Windows PowerShell 5.1**, using the built-in .NET SqlClient:

  ```powershell
  $cs = 'Server=127.0.0.1,1433;Database=EamDb;User Id=sa;Password=<password>;Encrypt=True;TrustServerCertificate=True'
  $cn = New-Object System.Data.SqlClient.SqlConnection $cs
  $cn.Open(); $cn.ServerVersion; $cn.Close()
  ```

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| `required variable MSSQL_SA_PASSWORD is missing a value` | No `.env`, or the value is empty. Create it from `.env.example`. |
| `Bind for 127.0.0.1:1433 failed: port is already allocated` | Another SQL Server (a local Windows install or another container) uses 1433. Stop it, or set `MSSQL_HOST_PORT=14330` in `.env` and use `localhost,14330`. |
| Container restarts; logs end with password or complexity errors | The SA password does not meet SQL Server's policy. Use a longer password with mixed character types, then `docker compose down -v` (the first start never completed) and start again. |
| Logs show `sqlservr: Operation not permitted`, exit code 126 | The `NET_BIND_SERVICE` capability or file capabilities were removed. The `sqlservr` binary needs `cap_net_bind_service`; keep `cap_add: NET_BIND_SERVICE` and do not add `no-new-privileges` to this service. |
| Stays `health: starting` or turns `unhealthy` | Run `docker logs eam-sqlserver`. Common causes: not enough memory for Docker Desktop, or `.env` changed after the volume was created (see the next section). |
| Container exits with code 137 | Out of memory. Give Docker Desktop more memory; SQL Server needs at least 2 GB. |
| `Login failed for user 'sa'` | Wrong password, or `.env` no longer matches the password stored in the volume. |
| `The certificate chain was issued by an authority that is not trusted` | The client validates the certificate. Add `TrustServerCertificate=True` (local only) or `-C` for `sqlcmd`. |
| `eam-sqlserver-init` exited with a non-zero code | Run `docker logs eam-sqlserver-init`. `Msg 50001`: `CREATE DATABASE` failed (the server's error is printed above it, for example a leftover `EamDb.mdf` file or a full disk). `Msg 50002`: the login lacks permission. `Retry … 5069` lines ending in failure after 60 s: `EamDb` stayed unavailable, for example in single-user mode with another connection open; check `docker logs eam-sqlserver`. `no EAM_INIT_OK marker`: the batch hit the 90 s query timeout. Re-running `docker compose up -d` repeats the task safely. |

## Rotating the SA password

`MSSQL_SA_PASSWORD` is applied when the data volume is **first** initialized. Editing `.env`
later does not change the password stored in the database; it only changes what the health check
and init task use, so they would start failing. Rotate in this order:

1. With the container running, change the password inside SQL Server. In PowerShell (5.1 or 7):

   ```powershell
   $old = '<current password>'
   $new = '<new password>'
   $cn = New-Object System.Data.SqlClient.SqlConnection "Server=127.0.0.1,1433;User Id=sa;Password=$old;Encrypt=True;TrustServerCertificate=True;Pooling=False"
   $cn.Open()
   $cmd = $cn.CreateCommand()
   $cmd.CommandText = "ALTER LOGIN sa WITH PASSWORD = N'$($new.Replace("'", "''"))';"
   [void]$cmd.ExecuteNonQuery()
   $cn.Dispose()
   ```

   `Pooling=False` matters when you test logins in the same PowerShell session: a pooled
   connection keeps working after the password changes, and a failed login is cached for a few
   seconds, so pooled checks give misleading results.

2. Put the same new password in `infrastructure/docker/.env`.
3. Recreate the containers so they pick up the new environment: `docker compose up -d --force-recreate`.
4. Update any stored connection strings (for example in `dotnet user-secrets`).

If the database holds nothing worth keeping, `docker compose down -v`, edit `.env`, and
`docker compose up -d` is simpler.

## Development versus production

| Concern | This local setup | Production |
| --- | --- | --- |
| Hosting | Container on a developer machine | Managed SQL (for example Azure SQL) or a hardened, patched server |
| Edition | Developer (not licensed for production) | Standard / Enterprise, or a managed service |
| Login | `sa` | A dedicated least-privilege login per application; `sa` disabled or never used |
| Secret storage | `.env` file on disk, git-ignored | Secret store (for example Azure Key Vault) or managed identity; never in files |
| TLS certificate | Self-signed; `TrustServerCertificate=True` | Certificate from a trusted CA; `Encrypt=True` (or `Strict`) and `TrustServerCertificate=False` |
| Network | `127.0.0.1` only | Private network or private endpoint; firewall restricted to the application |
| Schema changes | EF Core migrations run by developers | Reviewed migration bundles run by the deployment pipeline |
| Recovery model | `SIMPLE`: log space reused automatically, no point-in-time restore | `FULL` with transaction log backups for point-in-time restore |
| Backups | None; data is disposable | Automated backups with tested restores |
| Memory and CPU | 3 GiB container limit | Sized for the workload and monitored |
