# Gaseous

[Gaseous](https://github.com/gaseous-project/gaseous-server) is a game ROM manager that identifies your games, adds their metadata, and plays many of them in the browser.

This stack runs Gaseous with a Tailscale sidecar, as described in [the standard setup](../../documentation/standard-setup.md).

## At a glance

| Item          | Value                              |
| ------------- | ---------------------------------- |
| Web interface | `https://gaseous.<tailnet>.ts.net` |
| Service port  | `80`                               |
| Image         | `gaseousgames/gaseousserver`       |
| Data          | `./gaseous-data/`                  |

## Before you start

Set `DB_PASSWORD` in `.env`, for example to the output of `openssl rand -hex 32`. Compose stops with an error until it is set.

## Deviations from the standard setup

- A second container, `app-gaseous-db` (Compose service `db`), runs MariaDB, because Gaseous needs a MariaDB or MySQL database. It is not on the sidecar's network, and Gaseous reaches it by the name `db`, so leave `TS_ACCEPT_DNS` commented out.
- Gaseous connects to the database as `root`, as in the upstream Compose file, because it creates its database itself.

## First run

Open the web interface, select **Get Started**, and create the administrator account. The first start can take a few minutes while Gaseous sets up the database.

## Configuration

- To add games, upload them in the web interface, or copy them into `./gaseous-data/app/Data/Import/`.
- `PUID` and `PGID` in `compose.yaml` set the owner of the application data.
- MariaDB applies `DB_PASSWORD` only when it creates the database. Changing it in `.env` later does not change the password of an existing database.

## Links

- [Gaseous documentation](https://github.com/gaseous-project/gaseous-server/wiki)
- [Gaseous source code](https://github.com/gaseous-project/gaseous-server)
