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
    api --> cache[("Cache<br>(Valkey)")]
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
| Valkey          | Cache                                                  | Single pod; supports an external Valkey or Redis instead.                                   |
| Filestore       | S3-compatible object storage for release files         | Use an external store such as AWS S3; the bundled MinIO runs as a single pod and the MinIO project is in maintenance mode. |

For a highly available deployment, run the Web API with 3 replicas and use externally managed PostgreSQL and Valkey or Redis; the in-cluster database, cache, and filestore run as single pods, so they are not highly available.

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
  # (see "Encryption keys"); never change it once set. Deprecated; will be removed in a future release.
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
  # Number of proxies in front of the Web API, including the ingress controller. See "Client IP addresses".
  forwardedHeaders:
    forwardLimit: 1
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

For production, use externally managed PostgreSQL, Valkey or Redis, and an S3-compatible filestore such as AWS S3:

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

For all options, including AWS SQS and MaxMind GeoIP, see the chart's default values (after logging in as shown in step 3):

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

The Web API encrypts the secrets it stores, such as product private keys, SAML certificates, webhook tokens, etc., with data keys kept in the database. Those data keys are encrypted by a master key, the key encryption key (KEK), which is never stored in the database.

> **Back up the KEK separately from the database.** Without it, every stored secret is unreadable for good, including your product private keys, so no license could be signed again. A database backup alone is not enough to restore Cryptlex.

### Providers

| `webApi.encryption.provider` | KEK                                                        | Use                     |
| ---------------------------- | ---------------------------------------------------------- | ----------------------- |
| `config` (default)           | `webApi.encryption.keys`, by version                       | Everywhere              |
| `aws-kms`                    | The AWS KMS key in `webApi.encryption.awsKms.keyId`        | On AWS, if you prefer KMS |

With `aws-kms`, the Web API service account's IAM role needs `kms:Encrypt` and `kms:Decrypt` on the key; set `awsKms.region` if it differs from the pod's region. Protect the key from deletion and from being disabled, and turn on automatic key rotation. `awsKms.accessKey` and `awsKms.secretKey` are only needed without an IAM role.

Choose the provider before the first start with `envelopeWrites: true`. Keys wrapped by one provider can't be unwrapped by the other, so don't switch providers on an install that already has data.

With `envelopeWrites: true`, a missing or invalid KEK stops the Web API at startup, and the account can no longer be moved to Cryptlex Cloud. [Contact us](https://cryptlex.com/contact) if you plan a move.

### Turning on encryption keys for an existing install

Installs set up before encryption keys were available keep their secrets in the older format until you turn them on. Keep `encryptionKey` and `rsaPassphrase` exactly as they are: they decrypt the existing secrets, which are then converted at startup. With `aws-kms`, set `provider` and `awsKms` in place of `keys` below.

1. Upgrade to chart version 3.22.0 or later, keeping `envelopeWrites: false` (the default). Wait until the deployment is updated.
2. Add `webApi.encryption.keys` and `currentKeyVersion`, set `envelopeWrites: true`, and upgrade.

### Rotating a `config` key encryption key (KEK)

1. Add version 2 to `webApi.encryption.keys` (`openssl rand -base64 32`), keep `currentKeyVersion: 1`, and upgrade. Wait until every pod runs it.
2. Set `currentKeyVersion: 2` and upgrade again. With one replica, steps 1 and 2 can be one upgrade.

Keep version 1 in `webApi.encryption.keys`: backups taken before the rotation need it.

## Data retention

Activation events and release download events older than their retention period are deleted. Periods are `<n>d`, `<n>m` or `<n>y`; an empty or invalid value uses the default of `2y`:

```yaml
webApi:
  dataRetention:
    activationEvents: "2y"
    releaseDownloadEvents: "2y"
    # Set to "updated" to stop recording "updated" activation events.
    skippedActivationEventTypes: ""
```

## Client IP addresses

The Web API uses the client's IP address for rate limiting, IP and country restrictions, activation records, and audit logs. It reads the address from the `X-Forwarded-For` header set by your ingress controller. Set `webApi.forwardedHeaders.forwardLimit` to `1` when the ingress controller is the only proxy.

Always set this value. A future release will default to `1`, so installs with more proxies need the correct value before then.

If there is another proxy in front of the ingress controller, such as Cloudflare or a corporate load balancer, configure the ingress controller to trust that proxy and keep its `X-Forwarded-For` header. Then set `forwardLimit` to the total number of proxies that add an address to the header:

```yaml
webApi:
  forwardedHeaders:
    # Cloudflare -> ingress controller -> Web API
    forwardLimit: 2

ingress:
  # Only accept traffic from the proxy in front. Replace the example with all of its IP ranges.
  inboundCidrs:
    - 173.245.48.0/20
    - 103.21.244.0/22
```

Always restrict access when `forwardLimit` is higher than `1`. Otherwise, clients that connect directly to the ingress controller can fake their IP address. `inboundCidrs` applies to all five domains, so they must all go through that proxy. It works with ALB and HAProxy; with NGINX, use a firewall or security group instead.

If the value is too low, every client appears to have the proxy's IP address. If it is too high, clients can fake theirs. To check it, activate a license and confirm that the activation shows the client's public IP address in the Admin Portal.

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

### Log redaction

Exported log lines include the client's IP address in the `client.address` attribute. To shorten it, or hide other attributes, before export, list the attribute names under `webApi.logging.redaction`:

```yaml
webApi:
  logging:
    redaction:
      # Comma-separated attribute names whose IP address is shortened: IPv4 to /24, IPv6 to /48.
      # A value that isn't an IP address is replaced with [Redacted].
      anonymizeIp: "client.address"
      # Comma-separated attribute names whose value is replaced with [Redacted].
      redact: ""
```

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
