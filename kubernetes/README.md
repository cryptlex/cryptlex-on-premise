# Cryptlex On-premise: Kubernetes

Deploy the complete Cryptlex platform (Web API, Web Portals, and Release Server) on Kubernetes with high availability, using the `cryptlex-enterprise` Helm chart. It has all the features of SaaS Cryptlex, and regular chart releases keep you up to date.

This guide is for high-availability deployments on Kubernetes. For single-server deployments, see [Docker Compose](../docker-compose/README.md).

## Architecture

```mermaid
flowchart TB
    clients([Browsers / SDKs]) -- HTTPS --> ingress["Ingress<br>(AWS ALB or HAProxy)"]

    ingress --> api[Web API]
    ingress --> admin[Admin Portal]
    ingress --> customer[Customer Portal]
    ingress --> reseller[Reseller Portal]
    ingress --> release[Release Server]

    api --> db[("PostgreSQL")]
    api --> cache[("Cache<br>(Redis / Valkey)")]
    release --> api
    release --> store[("Filestore<br>(S3-compatible)")]
```

The chart deploys the following workloads:

| Workload        | Purpose                                                | Notes                                                                                       |
| --------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| Web API         | Cryptlex Web API                                       | Replicas set by `webApi.replicaCount`; set it to `3` for production.                        |
| Admin Portal    | Web Portal for your team                               | Enabled by default.                                                                          |
| Customer Portal | Web Portal for your customers                          | Enabled by default.                                                                          |
| Reseller Portal | Web Portal for your resellers                          | Enabled by default.                                                                          |
| Release Server  | Handles upload and download of releases                | Deployed while `services.filestore.enabled` is `true`. Disable it if you don't use [release management](https://cryptlex.com/docs/release-management/overview). |
| PostgreSQL      | Database storing all Cryptlex data                     | Single pod; use an external database for production (see below).                            |
| Redis           | Cache                                                  | Single pod; supports an external Redis-compatible cache such as Valkey instead.             |
| Filestore       | S3-compatible object storage for release files         | Use an external store such as AWS S3; the bundled MinIO runs as a single pod and the MinIO project is in maintenance mode. |
| RabbitMQ        | Message queue                                          | Disabled by default; requires the [RabbitMQ Cluster Operator](https://www.rabbitmq.com/kubernetes/operator/operator-overview) when enabled in-cluster. |

For a highly available deployment, run the Web API with 3 replicas and use externally managed PostgreSQL and Redis; the in-cluster database, cache, and filestore run as single pods, so they are not highly available.

## Requirements

- A Cryptlex license key and Docker Hub credentials with access to the private Cryptlex images. If you are installing for the first time, [contact us](https://cryptlex.com/contact) to schedule a guided installation.
- A Kubernetes 1.28+ cluster with `kubectl` configured to connect to it, and Helm 3. We recommend nodes with at least 2 CPU cores and 4 GB memory.
- A default StorageClass, only needed when running the database or filestore in-cluster.
- If you use an externally managed PostgreSQL, the `pg_trgm` extension must be enabled on the database.
- Five sub-domains for the services, for example:

| Sub-domain (example)                      | Service         |
| ----------------------------------------- | --------------- |
| `cryptlex-api.mycompany.com`              | Web API         |
| `cryptlex-admin-portal.mycompany.com`     | Admin Portal    |
| `cryptlex-customer-portal.mycompany.com`  | Customer Portal |
| `cryptlex-reseller-portal.mycompany.com`  | Reseller Portal |
| `cryptlex-releases.mycompany.com`         | Release Server  |

## Installation

### 1. Install an ingress controller

The chart supports three ingress controllers, selected with `ingress.className`:

| `ingress.className` | Controller                                                                             | Status                                            |
| ------------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------- |
| `alb`               | [AWS Load Balancer Controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/) | Recommended on AWS.                               |
| `haproxy`           | [HAProxy Ingress](https://haproxy-ingress.github.io/)                                  | Recommended everywhere else.                      |
| `nginx`             | [ingress-nginx](https://github.com/kubernetes/ingress-nginx)                            | **Deprecated.** Supported for existing installs only. |

> **Deprecation notice:** The `ingress-nginx` project is [retired and no longer maintained](https://github.com/kubernetes/ingress-nginx), and it no longer receives security fixes. Support for `ingress.className: nginx` remains in the chart so existing deployments keep working, but it will be removed in a future release. New installations should use `alb` or `haproxy`, and existing NGINX deployments should plan a migration. Note that the chart still defaults to `className: nginx` for backward compatibility, so set `ingress.className` explicitly on new installs.

**AWS ALB.** On AWS, we recommend the [AWS Load Balancer Controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/). TLS terminates at the load balancer using an [ACM](https://aws.amazon.com/certificate-manager/) certificate that matches your hosts, so cert-manager is not needed.

**HAProxy.** Install the [HAProxy Ingress](https://haproxy-ingress.github.io/) controller:

```bash
helm repo add haproxy-ingress https://haproxy-ingress.github.io/charts --force-update
helm upgrade --install haproxy-ingress haproxy-ingress/haproxy-ingress \
  --create-namespace --namespace ingress-controller
```

The chart writes `haproxy-ingress.github.io/*` annotations, so use this controller rather than another HAProxy-based one that reads a different annotation prefix.

With HAProxy or NGINX, TLS terminates at the ingress controller, so also install [cert-manager](https://cert-manager.io) to let the chart issue and renew Let's Encrypt SSL certificates for the five domains:

```bash
helm repo add jetstack https://charts.jetstack.io --force-update
helm upgrade --install cert-manager jetstack/cert-manager \
  --create-namespace --namespace cert-manager --atomic \
  --set crds.enabled=true
```

### 2. Configure values

Create a `values.yaml` file. The minimal configuration:

```yaml
imageCredentials:
  username: <docker-username>
  password: <docker-password>

ingress:
  # alb, haproxy, or nginx (deprecated)
  className: alb
  hosts:
    webApiHost: cryptlex-api.mycompany.com
    adminPortalHost: cryptlex-admin-portal.mycompany.com
    customerPortalHost: cryptlex-customer-portal.mycompany.com
    resellerPortalHost: cryptlex-reseller-portal.mycompany.com
    releaseServerHost: cryptlex-releases.mycompany.com

database:
  name: cryptlex
  user: postgres
  password: <strong-password>

filestore:
  accessKey: <access-key>
  secretKey: <secret-key>
  bucket: releases.mycompany.com

webApi:
  # Set to 3 for production.
  replicaCount: 1
  # Appears in email bodies and 2FA secret URLs.
  applicationName: MyCompany
  # The license key for your on-premise Cryptlex server.
  serverLicenseKey: <license-key>
  # Any random string. It only decrypts secrets written before encryption keys were configured
  # (see "Encryption keys"); never change it once set.
  encryptionKey: <random-string>
  # Same value as encryptionKey. Deprecated; will be removed in a future release.
  rsaPassphrase: <random-string>
  # Protects the private keys and other secrets stored in the database. See "Encryption keys".
  encryption:
    envelopeWrites: true
    keys:
      # Generate with `openssl rand -base64 32`, and back it up separately from the database.
      1: <base64-key>
    currentKeyVersion: 1
  # Sender settings so the server can send emails.
  email:
    fromAddress: support@mycompany.com
    fromName: MyCompany Support
    smtp:
      host: <smtp-host>
      port: 587
      username: <smtp-username>
      password: <smtp-password>
```

With HAProxy, set the ingress class and enable cert-manager:

```yaml
ingress:
  className: haproxy

certmanager:
  enabled: true
  issuer:
    email: you@mycompany.com
```

The same applies to the deprecated NGINX controller, with `className: nginx`.

For production, use externally managed PostgreSQL, Redis, and an S3-compatible filestore such as AWS S3:

```yaml
services:
  database:
    external: true
  cache:
    external: true
  filestore:
    external: true

webApi:
  databaseUrl: postgres://<user>:<password>@<hostname>:5432/<database-name>
  redis:
    url: redis://<hostname>:6379

filestore:
  endpoint: s3.<region>.amazonaws.com
  port: 443
  useSsl: true
  region: <s3-region>
```

For all options, including RabbitMQ or AWS SQS, and MaxMind GeoIP, see the chart's default values (after logging in as shown in step 3):

```bash
helm show values oci://registry-1.docker.io/cryptlex/cryptlex-enterprise
```

### 3. Install the chart

The chart is distributed as an OCI artifact from Docker Hub. Log in with the same credentials you use for the Cryptlex images, then install:

```bash
helm registry login registry-1.docker.io --username <docker-username>
helm upgrade --install cryptlex-enterprise --values values.yaml \
  --timeout 10m0s --atomic --create-namespace --namespace cryptlex \
  oci://registry-1.docker.io/cryptlex/cryptlex-enterprise
```

There is no `helm repo add` step. Helm reads an OCI reference directly, and resolves the newest published version unless you pin one with `--version`.

`--atomic` rolls the release back automatically if it does not complete within the timeout.

To keep secrets out of `values.yaml`, for example when deploying from CI, put them in a second values file that is never committed, such as one your CI writes from its secret store:

```yaml
# secrets.yaml
imageCredentials:
  password: "<docker-password>"
webApi:
  databaseUrl: "postgres://<user>:<password>@<hostname>:5432/<database-name>"
  encryptionKey: "<random-string>"
  encryption:
    keys:
      1: "<base64-key>"
  email:
    smtp:
      password: "<smtp-password>"
```

Pass both files; values in later files override earlier ones:

```bash
helm upgrade --install cryptlex-enterprise --values values.yaml --values secrets.yaml \
  --timeout 10m0s --atomic --create-namespace --namespace cryptlex \
  oci://registry-1.docker.io/cryptlex/cryptlex-enterprise
```

Quote each value so YAML keeps it as a string. Avoid `--set` for secrets: Helm splits its value on commas and converts types, which can corrupt passwords and connection strings.

Verify that all pods reach the `Running` state:

```bash
kubectl get pods -n cryptlex
```

### 4. Create DNS records

Get the load balancer address of the ingress:

```bash
kubectl get ingress -n cryptlex
```

At your DNS provider, create the five records from [Requirements](#requirements) as A or CNAME records, all pointing to that address.

With HAProxy or NGINX and cert-manager, the chart issues Let's Encrypt staging certificates first to avoid rate limits. Once they are issued successfully, set `certmanager.issuer.production: true` in your values file and run the `helm upgrade --install` command from step 3 again to switch to trusted production certificates.

### 5. Create your account

Open `https://<adminPortalHost>/auth/signup` in the browser and sign up. Only one account can be created on an on-premise instance.

## Encryption keys

The Web API encrypts the secrets it stores, such as product private keys, SAML certificates, webhook tokens and database passwords, with data keys kept in the database. A key encryption key (KEK), which is never stored in the database, encrypts those data keys.

> **Back up the KEK separately from the database.** Without it, every stored secret is unreadable for good, including your product private keys, so no license could be signed again. A database backup alone is not enough to restore Cryptlex.

### Providers

| `webApi.encryption.provider` | KEK                                                        | Use                     |
| ---------------------------- | ---------------------------------------------------------- | ----------------------- |
| `config` (default)           | `webApi.encryption.keys`, by version                       | Everywhere              |
| `aws-kms`                    | The AWS KMS key in `webApi.encryption.awsKms.keyId`        | On AWS, if you prefer KMS |

With `aws-kms`, the Web API service account's IAM role needs `kms:Encrypt` and `kms:Decrypt` on the key; set `awsKms.region` if it differs from the pod's region. Protect the key from deletion and from being disabled, and turn on automatic key rotation. `awsKms.accessKey` and `awsKms.secretKey` are only needed without an IAM role.

Choose the provider before the first start with `envelopeWrites: true`. Keys wrapped by one provider can't be unwrapped by the other, so don't switch providers on an install that already has data.

### Turning encryption keys on for an existing install

Installs set up before encryption keys were available keep their secrets in the older format until you turn them on. Keep `encryptionKey` and `rsaPassphrase` exactly as they are: they decrypt the existing secrets, which are then converted at startup.

- **One replica:** add `webApi.encryption.keys` and `currentKeyVersion`, set `envelopeWrites: true`, and upgrade once.
- **Several replicas:** upgrade three times, waiting each time until every pod runs the new configuration:
  1. Upgrade to the new chart version with `envelopeWrites: false`.
  2. Add `webApi.encryption.keys` and `currentKeyVersion`, still with `envelopeWrites: false`.
  3. Set `envelopeWrites: true`.

  A pod without the KEK can't read the secrets that pods with `envelopeWrites: true` have converted.

Once it's on, a missing or invalid KEK stops the Web API at startup, and the account can no longer be moved to Cryptlex Cloud. [Contact us](https://cryptlex.com/contact) if you plan a move.

### Rotating a `config` KEK

1. Add version 2 to `webApi.encryption.keys` (`openssl rand -base64 32`), keep `currentKeyVersion: 1`, and upgrade. Wait until every pod runs it.
2. Set `currentKeyVersion: 2` and upgrade again. With one replica, steps 1 and 2 can be one upgrade.
3. Wait for the nightly key rotation job (02:30 UTC) to rewrap the data keys.
4. Check that nothing is still wrapped by version 1. In the Cryptlex database, both must return 0:
   ```sql
   SELECT count(*) FROM "SystemDataEncryptionKeys" WHERE "KekProvider" = 'config' AND "KekId" <> '2';
   SELECT count(*) FROM "DataEncryptionKeys" WHERE "KekProvider" = 'config' AND "KekId" <> '2';
   ```
5. Remove version 1 from `webApi.encryption.keys` and upgrade. Keep a copy of it for as long as you keep backups taken before the rotation: restoring one of them needs it back.

## Secret stores

Instead of passing secrets such as `databaseUrl` in a values file, the Web API can load them at startup from AWS Systems Manager Parameter Store or AWS Secrets Manager, using the Web API service account's IAM role:

```yaml
webApi:
  secretStores:
    awsParameterStore:
      location: /cryptlex/production
    # or
    awsSecretsManager:
      location: cryptlex/production/
```

Store entries are named after the Web API settings under the location, and override the values file:

| Setting              | Parameter Store                              | Secrets Manager                                |
| -------------------- | -------------------------------------------- | ---------------------------------------------- |
| Database URL         | `/cryptlex/production/Database/Url`          | `cryptlex/production/Database/Url`             |
| Redis URL            | `/cryptlex/production/Redis/Url`             | `cryptlex/production/Redis/Url`                |
| KEK version 1        | `/cryptlex/production/Encryption/Keys/1`     | `cryptlex/production/Encryption/Keys/1`        |
| Legacy encryption key | `/cryptlex/production/Encryption/Key`       | `cryptlex/production/Encryption/Key`           |
| SMTP password        | `/cryptlex/production/Smtp/Password`         | `cryptlex/production/Smtp/Password`            |

Names are case-sensitive. A Secrets Manager secret holding a JSON object is split into its keys, so `cryptlex/production/Smtp` = `{"Password": "..."}` works too. Use `SecureString` parameters in Parameter Store.

The IAM role needs `ssm:GetParametersByPath` on the path (Parameter Store), or `secretsmanager:BatchGetSecretValue`, `secretsmanager:ListSecrets` and `secretsmanager:GetSecretValue` (Secrets Manager), plus `kms:Decrypt` on the key that encrypts them. If a store can't be read, or holds nothing under the location, the Web API doesn't start. Secrets are read once at startup, so restart the Web API pods after changing one.

## Background worker (optional)

By default, each Web API pod serves requests and also runs background jobs. Large installs can move background work to separate worker pods:

```yaml
webApi:
  worker:
    enabled: true
    # 0 pauses all background work while the API keeps serving.
    replicaCount: 1
```

Each worker pod activates your server license like a Web API pod, so it uses one more activation. For most installs the gain is small; it pays off with heavy background load.

## Configuring client libraries

By default, Cryptlex SDKs send requests to `api.cryptlex.com`. Point them to your Web API endpoint instead. This is the only integration change; everything else works as described in [Using LexActivator](https://cryptlex.com/docs/node-locked-licenses/using-lexactivator).

**LexActivator**: call `SetCryptlexHost()` (available in all language bindings):

```c
status = SetCryptlexHost("https://cryptlex-api.mycompany.com");
```

**LexFloatServer**: set `cryptlexHost` in its `config.yml`:

```yaml
server:
  cryptlexHost: https://cryptlex-api.mycompany.com
```

## Upgrading

New chart versions are released automatically as Cryptlex service images are updated. To upgrade:

```bash
helm upgrade --install cryptlex-enterprise --values values.yaml \
  --timeout 10m0s --atomic --namespace cryptlex \
  oci://registry-1.docker.io/cryptlex/cryptlex-enterprise
```

Without `--version` this installs the newest published chart. Pin one with `--version <version>` if you want to control when upgrades happen. Published versions are listed on the chart's [Docker Hub tags page](https://hub.docker.com/r/cryptlex/cryptlex-enterprise/tags); sign in with the account that has access to the Cryptlex images. To inspect a specific version:

```bash
helm show chart oci://registry-1.docker.io/cryptlex/cryptlex-enterprise --version <version>
```

> **Note:** The chart pins the in-cluster PostgreSQL version. Once the database has data, moving to a newer major version requires a database migration.

### Version notes

- **3.86.1: recreate personal access tokens.** From 3.86.1, personal access tokens are signed with a new algorithm. Tokens created earlier keep working until a later 3.86 release, named in its release notes, rejects them. After upgrading to 3.86.1, recreate your personal access tokens and update the integrations that use them. Upgrading from a version before 3.86.1 straight to that later release invalidates them at once. Users only need to sign in again.
- **From that later release:** if your values set `webApi.jwtSecret` or `webApi.jwtRsaPublicKey`, remove them; they are no longer used.

## Monitoring

Cryptlex integrates with [OpenTelemetry](https://opentelemetry.io/) to collect logs, metrics, and traces from your instance, which you can export to any OTel-compatible backend (Grafana, Datadog, New Relic, Elastic, Splunk, etc.) to monitor health, set up alerts, and troubleshoot issues.

Configure it under `webApi.openTelemetry`:

```yaml
webApi:
  openTelemetry:
    # OTLP endpoint of your monitoring backend. Logs are always exported once this is set.
    otlpEndpoint: https://otlp.example.com
    # Export metrics.
    enableMetrics: true
    # Export traces.
    enableTraces: false
    # Headers for backend authentication, as a list of key: value entries.
    # The chart sends them to the backend as comma-separated key=value pairs.
    otlpHeaders:
      - api-key: <key>
```

`webApi.newRelic.applicationName` is optional and only needed if your backend is New Relic.

## Support

For assistance, enterprise inquiries, or deployment guidance, [contact us](https://cryptlex.com/contact).

## License

Commercial software. Contact Cryptlex for licensing details.
