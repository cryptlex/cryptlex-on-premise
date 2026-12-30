# Cryptlex On-premise: Docker Compose

Self-host the complete Cryptlex platform (Web API, Web Portals, Release Server, database, cache, and file store) on a single server using Docker Compose. It has all the features of SaaS Cryptlex, and regular releases keep you up to date.

This guide is for single-server deployments. For high-availability deployments, see [Kubernetes](../kubernetes/README.md).

## Architecture

```mermaid
flowchart TB
    clients([Browsers / SDKs]) -- "HTTPS (443), HTTP (80) redirects to HTTPS" --> proxy["reverse-proxy<br>(Traefik)"]

    proxy --> api[web-api]
    proxy --> admin[admin-portal]
    proxy --> customer[customer-portal]
    proxy --> reseller[reseller-portal]
    proxy --> release[release-server]

    api --> db[("database<br>(PostgreSQL)")]
    api --> cache[("cache<br>(Valkey)")]
    release --> api
    release --> store[("filestore<br>(MinIO)")]
```

`docker-compose.yml` defines the following services:

| Service           | Purpose                                                |
| ----------------- | ------------------------------------------------------ |
| `web-api`         | Cryptlex Web API                                       |
| `admin-portal`    | Admin Portal                                           |
| `customer-portal` | Customer Portal                                        |
| `reseller-portal` | Reseller Portal                                        |
| `release-server`  | Handles upload and download of releases                |
| `database`        | PostgreSQL database storing all Cryptlex data          |
| `cache`           | Valkey (Redis-compatible) cache                        |
| `filestore`       | MinIO, S3-compatible object storage for release files  |
| `reverse-proxy`   | Traefik, routes traffic and manages SSL certificates   |

If you don't use [release management](https://cryptlex.com/docs/release-management/overview), you can comment out the `release-server` and `filestore` services in `docker-compose.yml`.

## Requirements

- A Cryptlex license key and access to the private Docker images. If you are installing for the first time, [contact us](https://cryptlex.com/contact) to schedule a guided installation.
- A Linux server with:
  - Docker 20.10.22 or higher
  - dual-core CPU (quad-core recommended for higher volumes)
  - 6 GB memory
  - 20 GB+ storage (grows with the number of licenses and activations)
- Ports 80 and 443 reachable from the internet, required by Let's Encrypt to issue SSL certificates. To use your own certificates instead, see [Custom SSL certificates](#custom-ssl-certificates).

## Installation

### 1. Create DNS records

Create five A or CNAME records at your DNS provider, all pointing to the IP address or hostname of your server:

| Sub-domain (example)                     | Service         |
| ---------------------------------------- | --------------- |
| `cryptlex-api.mycompany.com`             | Web API         |
| `cryptlex-admin-portal.mycompany.com`    | Admin Portal    |
| `cryptlex-customer-portal.mycompany.com` | Customer Portal |
| `cryptlex-reseller-portal.mycompany.com` | Reseller Portal |
| `cryptlex-releases.mycompany.com`        | Release Server  |

### 2. Clone the repository

```bash
git clone https://github.com/cryptlex/cryptlex-on-premise
cd cryptlex-on-premise/docker-compose
chmod 600 acme.json
```

Run all commands in this guide from the `docker-compose` directory.

`acme.json` stores the Let's Encrypt SSL certificates; Traefik requires it to have `600` permissions.

### 3. Configure environment variables

**`.env`**

| Variable                                            | Description                                                 |
| --------------------------------------------------- | ----------------------------------------------------------- |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Database name and credentials.                              |
| `EMAIL`                                             | Email address for SSL certificate notifications.            |
| `WEB_API_DOMAIN`, `ADMIN_PORTAL_DOMAIN`, `CUSTOMER_PORTAL_DOMAIN`, `RESELLER_PORTAL_DOMAIN`, `RELEASE_SERVER_DOMAIN` | The five domains created in step 1.                         |
| `FILE_STORE_ACCESS_KEY`, `FILE_STORE_SECRET_KEY`    | Credentials for the file store.                             |
| `GOOGLE_CLIENT_ID`                                  | Optional, only needed to enable Google SSO.                 |
| `MAXMIND_ACCOUNT_ID`, `MAXMIND_LICENSE_KEY`         | Optional, MaxMind credentials for GeoIP.                    |

**`web-api.env`**

| Variable                  | Description                                                                                      |
| ------------------------- | ------------------------------------------------------------------------------------------------ |
| `ENCRYPTION_KEYS_1`       | Key encryption key (KEK): the master key that protects the private keys and other secrets stored in the database. Generate it with `openssl rand -base64 32`. **Back it up separately from the database:** without it, every stored secret, including your product private keys, is unreadable for good. |
| `ENCRYPTION_CURRENTKEYVERSION` | `1`: the KEK version used for new keys.                                                      |
| `ENCRYPTION_ENVELOPEWRITES` | `true`: encrypt secrets with the KEK.                                                          |
| `ENCRYPTION_KEY`          | Any random string. It only decrypts secrets written before the KEK was configured; never change it once set. Deprecated; will be removed in a future release. |
| `RSA_PASSPHRASE`          | Same value as `ENCRYPTION_KEY`. Deprecated; will be removed in a future release.                 |
| `APPLICATION_LICENSE_KEY` | The license key for your on-premise Cryptlex server.                                             |
| `DATARETENTION_ACTIVATIONEVENTS` | Optional, how long activation events are kept before they're deleted: `<n>d`, `<n>m` or `<n>y`. Default `2y`. |
| `DATARETENTION_RELEASEDOWNLOADEVENTS` | Optional, how long release download events are kept, in the same format. Default `2y`. |
| `DATARETENTION_SKIPPEDACTIVATIONEVENTTYPES` | Optional, set to `updated` to stop recording "updated" activation events. |
| `FORWARDEDHEADERS_FORWARDLIMIT` | Number of proxies in front of the Web API: `1` for Traefik alone. Change it only if you [use another proxy in front of Traefik](#using-another-proxy-in-front-of-traefik). Always set it; a future release will default to `1`. |

Additionally, configure the `SMTP_*` and `EMAIL_*` sender settings so the server can send emails.

**`release-server.env`**

| Variable                                 | Description                                                       |
| ---------------------------------------- | ----------------------------------------------------------------- |
| `FILE_STORE_BUCKET`                      | Name of the bucket where release files are stored.                |
| `FILE_STORE_REGION`, `FILE_STORE_USE_SSL` | Only change these if you use AWS S3 instead of the bundled MinIO. |

### 4. Start the services

Log in to Docker Hub with the account that has access to the Cryptlex images, then start the stack:

```bash
docker login -u $DOCKER_USERNAME
docker compose up -d
```

Check the logs for any errors:

```bash
docker compose logs -t -f
```

Traefik automatically obtains SSL certificates for the five domains, stores them in `acme.json`, and routes traffic to the respective containers.

> **Note:** `docker-compose.yml` pins the PostgreSQL version. Once the database has data, moving to a newer major version requires a database migration.

### 5. Create your account

Open `https://<ADMIN_PORTAL_DOMAIN>/auth/signup` in the browser and sign up. Only one account can be created on an on-premise instance.

## Custom SSL certificates

To use your own SSL certificates instead of Let's Encrypt, follow the steps in [ssl/README](ssl/README).

## Using another proxy in front of Traefik

The Web API uses the client's IP address for rate limiting, IP and country restrictions, activation records, and audit logs. The default setup handles this when clients connect directly to Traefik.

If there is another proxy in front, such as Cloudflare or a corporate load balancer, Traefik passes on that proxy's IP address instead of the client's. To fix this:

1. By default, Traefik ignores the client IP address sent by the proxy in front of it. Tell Traefik to trust that proxy by adding this line under `reverse-proxy` → `command` in `docker-compose.yml`. Replace the example with all of your proxy's IP ranges; Cloudflare lists its ranges at [cloudflare.com/ips](https://www.cloudflare.com/ips/).

   ```yaml
   - --entrypoints.websecure.forwardedHeaders.trustedIPs=173.245.48.0/20,103.21.244.0/22
   ```

2. Set the number of proxies, including Traefik, in `web-api.env`:

   ```bash
   FORWARDEDHEADERS_FORWARDLIMIT=2
   ```

3. Run `docker compose up -d`.

Never set the limit higher than the number of proxies: clients could then fake their IP address. To check the setup, activate a license and confirm that the activation shows the client's public IP address in the Admin Portal.

## Configuring client libraries

By default, Cryptlex SDKs send requests to `api.cryptlex.com`. Point them to your on-premise Web API endpoint instead. This is the only integration change; everything else works as described in [Using LexActivator](https://cryptlex.com/docs/node-locked-licenses/using-lexactivator).

**LexActivator**: call `SetCryptlexHost()` (available in all language bindings):

```c
status = SetCryptlexHost("https://cryptlex-api.mycompany.com");
```

**LexFloatServer**: set `cryptlexHost` in its `config.yml`:

```yaml
server:
  cryptlexHost: https://cryptlex-api.mycompany.com
```

## Updating

From the `docker-compose` directory:

```bash
./update.sh
```

The script pulls the latest images and restarts the updated services; average downtime is under a minute. Check the logs afterwards with `docker compose logs -t -f`.

### Turning on the KEK for an existing install

Installs set up before the KEK was available keep their secrets in the older format until it is turned on.

1. Make sure you're on the latest version: run `./update.sh` and wait until it finishes.
2. Add `ENCRYPTION_KEYS_1` (generate it with `openssl rand -base64 32` and back it up separately from the database), `ENCRYPTION_CURRENTKEYVERSION=1` and `ENCRYPTION_ENVELOPEWRITES=true` to `web-api.env`. Keep `ENCRYPTION_KEY` and `RSA_PASSPHRASE` exactly as they are.
3. Run `docker compose up -d`.

The existing secrets are converted at startup. From then on, a missing or invalid KEK stops the Web API at startup.

### Rotating the key encryption key (KEK)

Add `ENCRYPTION_KEYS_2` to `web-api.env` (generate it with `openssl rand -base64 32` and back it up), set `ENCRYPTION_CURRENTKEYVERSION=2`, and run `docker compose up -d`. Keep `ENCRYPTION_KEYS_1`: backups taken before the rotation need it.

## Monitoring

Cryptlex integrates with [OpenTelemetry](https://opentelemetry.io/) to collect logs, metrics, and traces from your instance, which you can export to any OTel-compatible backend (Grafana, Datadog, New Relic, Elastic, Splunk, etc.) to monitor health, set up alerts, and troubleshoot issues.

To enable it, uncomment and set the following variables in `web-api.env`:

| Variable                       | Description                                                            |
| ------------------------------ | ---------------------------------------------------------------------- |
| `OTEL_EXPORTER_OTLP_ENDPOINT`  | OTLP endpoint of your monitoring backend. Logs are always exported once this is set. |
| `OTEL_ENABLEMETRICS`           | Set to `true` to export metrics.                                       |
| `OTEL_ENABLETRACES`            | Set to `true` to export traces.                                        |
| `OTEL_EXPORTER_OTLP_HEADERS`   | Headers for backend authentication, as comma-separated `key=value` pairs. |

### Log redaction

Exported log lines include the client's IP address in the `client.address` attribute. To shorten it, or hide other attributes, before export, set these in `web-api.env`:

| Variable                        | Description                                                            |
| ------------------------------- | ---------------------------------------------------------------------- |
| `LOGGING_REDACTION_ANONYMIZEIP` | Optional, comma-separated log attribute names whose IP address is shortened before export: IPv4 to `/24`, IPv6 to `/48`. For example `client.address`. A value that isn't an IP address is replaced with `[Redacted]`. |
| `LOGGING_REDACTION_REDACT`      | Optional, comma-separated log attribute names whose value is replaced with `[Redacted]` before export. |

- Listed values are also replaced wherever they appear in the log message.
- Exception messages and stack traces are not redacted.
- An attribute listed under both settings stops the Web API from starting.
- Console output is unchanged: it prints only the message text, not attributes such as `client.address`.

### Client IP addresses in stored records

To store shortened client IP addresses in the database as well, turn on `anonymizeIpAddress` on a license, or on a license template so new licenses copy it. Activations, activation events and release downloads of that license then store the IP shortened (IPv4 to `/24`, IPv6 to `/48`). The location (country, region, city) is still stored, and IP allow and deny lists and country rules still check the full address. Turning it on doesn't change records that are already stored.

## Support

For assistance, enterprise inquiries, or deployment guidance, [contact us](https://cryptlex.com/contact).

## License

Commercial software. Contact Cryptlex for licensing details.