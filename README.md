# qbeast-ace-engine

ACE engine that deploys a **Qbeast workspace** into a Cloudera Anywhere Cloud (AWC)
cluster: the **USE** optimization backend and its **MCP server**, and the **Qbeast
portal**. They are two Helm releases driven by Flux from a single `EngineInstance`.

> **Status: draft.** First written against the `starrocks-ace-engine` sample, then
> aligned with Cloudera's Anywhere Cloud Ecosystem Technical Preview guidance.
> Onboarding is an assisted experience in the Technical Preview, so go through the
> Cloudera contact. Some assumptions are still unverified. See
> [Open questions](#open-questions-for-the-awc-team).

|                      | Name                                                  |
| -------------------- | ----------------------------------------------------- |
| Engine               | `qbeast-ace-engine`                                   |
| Blueprint / instance | `qbeast-ace-blueprint` / `qbeast-ace-workspace`       |
| Version              | 1.4.0-rc.11 · USE release 0.10.2: USE `aws-use-v0.10.12`, portal `v0.8.8` · charts use-endpoint 1.26.0, portal 1.8.2, all through the registry gate |
| API                  | `ecosystem.awc.cloudera.com/v1alpha10` (Engine, catalogs, Capability, Blueprint) |

---

## How this maps onto the crossplane-saas domain model

In `crossplane-saas`, a tenant has environments, and an environment has workspaces.
AWC collapses that: **the AWC cluster is the environment, and one `EngineInstance` is
one workspace.**

| crossplane-saas                              | Here                                  |
| -------------------------------------------- | ------------------------------------- |
| Environment: network, k8scluster, access, gateway, monitoring | AWC platform — deleted     |
| Environment: `portal` stack                  | Moves down into the instance          |
| Workspace: `use`                             | Kept                                  |
| Workspace: `influxdbv2`                      | Dropped: USE's streaming insights are off, and the portal hides them |
| Workspace: `warehouse`, `access`             | **Cannot port** — no cloud provisioning on AWC |
| Workspace: `polaris`, `hivemetastore`, `postgresql` | Cloudera's Harmony Catalog (the `harmonyCatalog` dependency; `catalogUri` / `catalogWarehouse` settings as a fallback) |
| Workspace: S3 warehouse                      | A user-supplied bucket (`warehouseBucket`) |
| Workspace: `gateway`                         | AWC `HTTPRoute` + `default-awc` Gateway |
| Workspace: `coder`, `eventlog`, `sparkhistoryserver` | Dropped for v1                |
| Workspace: `wsinit`                          | **Not ported — needs review**         |

Because there is exactly one workspace per cluster, the portal's `config.json` no
longer needs Crossplane to observe N workspace statuses. The engine template renders
it statically from `.Metadata.Name`, `.Metadata.Namespace` and `.Cluster.DomainName`.

---

## Prerequisites

From the guide's *Prerequisites* and *Step 5* sections:

- **ACE operator installed** on the cluster, arranged through the Cloudera contact.
- **`Cluster/default`** with `spec.domainName` set. The Anywhere Cloud Console creates it
  in the full flow. On a standalone cluster you create it yourself. The template
  reads `.Cluster.DomainName` for the portal URL and `HTTPRoute`, so rendering fails
  at reconcile time without it.
- **A Blueprint is required.** In the Technical Preview the Console only lists
  Blueprint-defined services in its deployment wizard. Applying
  `examples/instance.yaml` directly is the guide's "Path B", for development and
  testing only.

---

## What gets deployed

```
EngineInstance
  └─ ace-operator renders
       ├─ HelmRepository ×2            (use-endpoint, portal)
       ├─ HelmRelease  <name>-use       (USE + MCP server, license Secret qbeast-license)
       ├─ HelmRelease  <name>-portal    dependsOn use
       ├─ AuthConfig   default          (Ambient mesh, AWC auth ON)
       ├─ HTTPRoute    <name>-portal    https://<name>.<domain>      →  <name>-portal:80     (Knox SSO)
       └─ HTTPRoute    <name>-mcp       https://<name>-mcp.<domain>  →  <name>-use-mcp:8080  (Knox JWT)
```

The charts are installed by Flux objects in the template, not by the `v1alpha10`
`spec.releases` field. Admission warns about this ("legacy chart-install
manifests"). The operator's releases always pull with the Cloudera registry secret,
while `registryPullSecret` lets the same engine pull from another registry, as the
ghcr.io test setup does.

**Public endpoints.** Both routes hang off the AWC ingress gateway `default-awc`, and
Knox authenticates every request:

- **Portal**: `x-topology-name: knox-cdpauth`. The browser is sent to Cloudera's Knox
  SSO and comes back with a cookie, the same as the Trino UI.
- **MCP**: `x-topology-name: knox-jwtauth`. Clients send a JWT issued by the control
  plane Knox (`knox-tokenexchange`) as `Authorization: Bearer …`. The Knox SSO
  cookie is accepted too. The MCP server runs without its own OIDC.
- **MCP sign-in with Knox** (`mcpKnoxOAuth`, on by default since 1.3.6): MCP clients (Claude
  Code, qbeast-shell) connect with no token and sign in through the browser. The MCP
  server becomes the OAuth authorization server (USE Knox mode, Qbeast-io/USE#1965):
  `/authorize` runs behind `knox-cdpauth`, so Knox SSO logs the user in, and the
  server hands the client the user's Knox token, checked by Knox at `knoxAuthUrl`.
  The template adds the `/authorize` route rule and lists `/.well-known/*`,
  `/register` and `/token` in the namespace's `AuthConfig.notPaths`, since clients
  call them before they hold a token. MCP sessions then belong to the Knox user.
  USE has Knox mode since Qbeast-io/USE#1964 (`aws-use-v0.10.7`). Set it to `false`
  to accept pasted Knox tokens only. See Known gaps #14.
- **Jar injection** (`:jars-use` in qbeast-shell, `useJars` over MCP): each Spark
  pod's init container downloads the bundle from the MCP service inside the cluster
  (`MCP_JARS_BASE_URL`, `GET /jars/<handle>`) with a bundle download token, not a
  Knox token. Requests between pods go through the namespace's waypoint, which
  applies the same Knox check, so the template always lists `/jars/*` in
  `AuthConfig.notPaths`, whatever `mcpKnoxOAuth` is. Without it, Knox answers 401 and
  the pods stay in `Init:Error`. The MCP server checks the download token itself.
  See Known gaps #14.
- Hostnames stay one label under the cluster domain, because the gateway's wildcard
  certificate (`*.<domain>`) covers no deeper names. external-dns publishes them.
  The certificate comes from "Cloudera AWC Internal CA", which browsers and MCP
  clients do not trust by default.

Every release sets `fullnameOverride` so service names are deterministic:

| Service                 | Port  | Purpose                        |
| ----------------------- | ----- | ------------------------------ |
| `<name>-use`            | 15002 | Spark Connect (gRPC)           |
| `<name>-use`            | 4040  | Spark UI                       |
| `<name>-use-mcp`        | 8080  | MCP server (public via HTTPRoute) |
| `<name>-portal`         | 80    | Portal UI (public via HTTPRoute) |

Only the portal and the MCP server are reachable from outside the cluster, through
their HTTPRoutes. The `qbeast-workspace` capability exports just those two public URLs,
`portal` and `mcp`, both required since 1.3.12. Spark Connect (15002) is a ClusterIP
Service for the portal: since 1.3.12 the capability no longer exports it, so other
engines can't bind to it.

**Usage billing.** Since 1.3.12 USE reports usage (`use.usageMetrics`) every 10 minutes
to Qbeast's production usage API, `https://usage-api.qbeasthq.com/`, with tenant ID the
AWC organization (the cluster domain's second label, e.g. `qbeastv2`) and workspace ID
`<cluster>/<blueprint instance>`. Every report carries the license key the customer
entered on the portal, which attributes it to a license. The cluster needs outbound
HTTPS to that host.

**Insights and license.** USE's streaming insights are off (use-endpoint's default),
and the portal hides them (`config.insights.enabled: false`, `INSIGHTS_ENABLED`). The
use-endpoint chart creates an empty `qbeast-license` Secret. The customer enters the
license key on the portal's license page, which stores it there. Up to 1.3.11 the
portal also offered the key from the Console's registry login (`license.pullSecretName:
awc-console-registry-creds`, where the registry gate's password was the license key).
1.3.12 drops that: once Cloudera's registry serves the images, that Secret holds only
registry credentials, which the portal shouldn't be able to read.

---

## Catalog from a Harmony Catalog

The engine works on Iceberg tables in a **Harmony Catalog**, Cloudera's Polaris engine
(`harmony-catalog-plugin`, formerly `polaris-plugin`). The `catalog*` settings name it,
in one of two ways:

| | Cluster-local URL | Published URL |
|---|---|---|
| `catalogUri` | `http://<instance>.<namespace>.svc.cluster.local:8181/api/catalog` | `https://<instance>-api.<cluster>.<domain>/api/catalog` |
| `catalogWarehouse` | the catalog name (`defaultCatalogName`, e.g. `harmony_catalog`) | same |
| `catalogCredential` | empty | a Console access key, `client_id:client_secret` |
| `catalogOAuthServerUri` | empty | `https://console.<console domain>/api/v1/auth/access-keys/token` |
| Caller Ranger sees | the USE service account's SPIFFE ID | the access key's principal (e.g. `admin`) |
| Works | on the catalog's cluster | from any cluster (verified from qbeastv2-03, 2026-11-20) |

The Console shows the cluster-local values on the catalog's deployment (the
`harmonyCatalog` value it provides); the published hostname is in the Harmony Catalog's
Ranger onboarding config (`baseUrl`).

**Access keys for the published URL.** Create one in the Console's API docs (AWC Auth ›
Access Keys › *Provision access key credentials*,
`POST /api/v1/auth/access-keys/credentials`, authenticated with your Console session). It
returns `client_id` and `client_secret`, and its principal is the user who created it.
USE's Iceberg REST client exchanges it at `POST /api/v1/auth/access-keys/token`
(`client_credentials` grant, form-encoded, `expires_in` 3600 s) and refreshes the token
itself. Knox's JWT check in front of the catalog accepts that token. To check a key by
hand, with `client_id:client_secret` in the clipboard:

```bash
C=$(pbpaste)
T=$(curl -s -u "$C" -X POST https://console.<console domain>/api/v1/auth/access-keys/token \
  -d grant_type=client_credentials | python3 -c 'import sys,json; print(json.load(sys.stdin)["access_token"])')
curl -s -w ' HTTP %{http_code}\n' -H "Authorization: Bearer $T" \
  https://<instance>-api.<cluster>.<domain>/api/catalog/v1/<catalog>/namespaces
```

`catalogCredential` is rendered into the HelmRelease values and the Spark configuration
in plain text. The use-endpoint chart can read it from a Secret
(`metastore.rest.credentialSecretRef`), but the engine doesn't create one yet.

**Since 1.4.0 the engine depends on the Harmony Catalog**: one `ref` dependency,
`harmonyCatalog` on `harmony-catalog-plugin` (≥ 2.0.0-b.49), the version bundled here.
The blueprint lists the catalog and the Unified Data
Fabric it references (`udf-plugin` ≥ 2.0.0-b.122, which meets the catalog's own `ref`)
as `reuseOnly` instances. When an eligible deployment exists, the Console requires it
to be reused rather than creating a duplicate; if none is eligible, ACE may deploy a
new instance. When `harmonyCatalog` is bound, the engine builds the catalog's
cluster-local URL and warehouse from the `harmonyCatalog` value it provides, with no
credential, and ignores the `catalog*` settings.

- **A `ref` is required.** The ACE operator keeps the Engine `Pending` until a
  `harmony-catalog-plugin` instance exists on the same cluster, so 1.4.0 deploys only
  next to a Harmony Catalog.
- **No Cloudera metering.** `metering.enabled: false` turns off Cloudera's usage billing
  of the engine, which the Engine CRD otherwise turns on. Cloudera asked for it. Qbeast's
  own usage reports (`usageMetrics`) are unchanged.
- **The Console resolves these engines only in Cloudera's marketplace.** From Qbeast's
  marketplace the blueprint's `udf` and `harmony-catalog` instances come back with no
  engine and no compatible version (`No compatible engine versions found`), whatever the
  floors. Every Cloudera blueprint resolves the same names. 1.4.0 is meant to be synced
  into Cloudera's marketplace from registry.qbeast.cloud.
- **Publishing needs Cloudera's engines in the namespace.** `awc-marketplace publish`
  checks that every blueprint instance's engine exists at its `minimumVersion`, so
  `udf-plugin:2.0.0-b.122` and `harmony-catalog-plugin:2.0.0-b.49` are copied into
  Qbeast's namespaces. The gate doesn't serve them: they aren't in the catalog.

Earlier versions:

- 1.4.0-rc.5–rc.7 had two refs, `harmony` (≥ b.22) and `udf` (≥ b.19), and Cloudera
  billing on.
- 1.3.6–1.3.15 declared no dependency; the `catalog*` settings named the catalog.
- 1.3.0–1.3.1 had the `ref` and the instances. The Console offered no existing instance
  to pick: it looks the blueprint's instances up in Qbeast's marketplace catalog
  (`blueprint instance references engine missing from catalog`).
- 1.3.2–1.3.5 had an `optional` dependency (`harmonyCatalog`; the Engine admission
  webhook refuses non-camelCase names such as `harmony-catalog`). The cluster's ACE
  operator still keeps the Engine `Pending` until `harmony-catalog-plugin` is installed
  on the same cluster (`waiting for referenced objects`), so Qbeast deployed only next to
  a Harmony Catalog.

- **The catalog can be on another cluster.** Use its published URL with an access key.
  Cloudera says AWC networking also routes cluster-local names between clusters managed
  by the same Console, but on qbeastv2 (2026-11-19) the catalog's cluster-local name
  didn't resolve from another cluster (`UnknownHostException`). The published hostname
  now resolves inside the VPC and serves a Let's Encrypt certificate.
- **The mesh does the authentication** on the cluster-local URL. Polaris runs
  `polaris.authentication.type=trusted-header`: it takes the caller from
  `x-awc-username` / `x-awc-source-workload-id`, which Knox's ext-authz sets at the
  catalog namespace's waypoint from the caller's mesh identity. USE sends no OAuth
  credential: leave `catalogCredential` empty, and the use-endpoint chart renders none.
- **Ranger has to grant the USE service account.** Polaris authorizes through Ranger
  (service `udf_harmony_catalog`, from the `udf-plugin` instance the catalog
  references). Nothing grants Qbeast by default: until three policies exist, USE and
  the MCP get `Forbidden … LIST_NAMESPACES`. See *Ranger policies for the Harmony
  Catalog* below.
- **Table files come through AWC storage (ABS).** The catalog hands out table locations
  only; USE reads and writes the files through S3A. The engine declares one optional
  storage purpose, `warehouse` (read, write, list, delete). Bind the Harmony Catalog's
  bucket to it on the Console's Storage tab: abs-operator grants the instance access
  through proxinator, ABS's S3 proxy on every node, and writes `<instance>-s3-credentials`
  (`endpoint`, `region`, `access_key_id`, `secret_access_key`). Harmony reaches the same
  bucket the same way (`polaris.file-io.type=s3-proxy`). The template reads the bucket
  with `.S3.Bucket "warehouse"` and gives every Spark JVM (USE driver, MCP server and
  shell pods, executors) the Secret's values as `AWS_ACCESS_KEY_ID`,
  `AWS_SECRET_ACCESS_KEY`, `ABS_S3_ENDPOINT` and `ABS_S3_REGION`; S3A takes the endpoint
  and region as `${env.ABS_S3_ENDPOINT}` / `${env.ABS_S3_REGION}`, path-style. ABS
  rotates the key in place, and environment variables keep the old one until the pod
  restarts: mounting the Secret as files, as Harmony does, needs a use-endpoint chart
  change. Left unbound, `warehouseBucket`, `storageRegion` and `storageAuthType` apply
  and USE goes to S3 directly.
- **Don't trust `x-awc-username` in our own services.** Only the waypoints that run
  Knox's ext-authz set it. If USE or the portal ever needs the caller's identity, read
  `x-awc-source-workload-id`, which the platform sets.

### Ranger policies for the Harmony Catalog

Verified on qbeastv2-harmony-v5-cluster (2026-11-19, engine 1.3.8, Harmony Catalog
`harmony-catalog-plugin` 2.0.0-b.62).

**Who calls the catalog.** The USE backend, the MCP server and its shell pods all run
as the instance's `<instance>-use` service account. Polaris sees that as the SPIFFE ID
`spiffe://default-mesh/ns/<engine namespace>/sa/<instance>-use`, for example
`spiffe://default-mesh/ns/c00a-qbeastv2-04-4a1de3/sa/qbeastv2-04-inst-qbeast-ace-workspace-use`.
The Console names the namespace `c00a-<instance>-<hash>`, so the ID changes with every
deployment. Through the published URL with an access key, the caller is the key's
principal instead (e.g. `admin`), which stays the same across deployments.

**Who to grant.** Either:

- **Group `public`.** It matches every principal, so it survives redeployments. The
  catch: every workload that can reach the catalog gets the same rights. Good for a
  demo or a test cluster.
- **The SPIFFE ID as a Ranger user,** typed in full. Ranger has no wildcards in user
  names, and SPIFFE IDs aren't in LDAP, so they belong to no group. Redo the grant after
  each redeployment.

**Three policies, one per resource level.** In the Ranger UI, open service
`udf_harmony_catalog` and click **Add New Policy** three times. Ranger matches a request
only against policies whose resource stops at the same level, so a
`catalog / * / *` policy doesn't cover listing the catalog's namespaces.

| Policy name (suggested) | Realm | Catalog | Namespace | Table | Covers, for example |
|---|---|---|---|---|---|
| `qbeast harmony catalog` | `*` | `harmony_catalog` | level **None** | — | `LIST_NAMESPACES`, creating a namespace |
| `qbeast harmony namespace` | `*` | `harmony_catalog` | `*` | level **None** | `LOAD_NAMESPACE_METADATA`, listing tables, creating a table |
| `qbeast harmony` | `*` | `harmony_catalog` | `*` | `*` | reading, committing and dropping tables |

In each one, add the grantee under Allow Rules, then **Add Permissions** → Select All.
The realm is `HARMONY_CATALOG` and the catalog is the Harmony Catalog's
`defaultCatalogName`. Leave Cloudera's own `harmony-catalog-default-catalog-create`
policy alone: it grants the catalog's bootstrap job realm-level rights only, and
Harmony's onboarding writes it.

**Ranger UI pitfalls.**

- Change the level dropdown (**None** → **Catalog** → …) before filling in Allow Rules:
  changing it clears the groups and users already entered.
- Click **✓** in the permissions popup. Otherwise the permissions aren't attached and
  the cell still reads *Add Permissions*.
- *Failed to save policy form* with
  `RangerCSRFPreventionFilter: Missing header or invalid Header value` in the
  ranger-admin log means a stale CSRF token: reload the page and fill in the form again.

**Checking it.** The catalog reloads policies every ~30 s and logs
`Switched policy engine to [<version>]`. From the USE pod:

```bash
kubectl -n <engine namespace> exec deploy/<instance>-use -- \
  curl -s -w ' HTTP %{http_code}\n' \
  http://<catalog instance>.<catalog namespace>.svc.cluster.local:8181/api/catalog/v1/<catalog>/namespaces
```

`HTTP 200` with the namespaces means the catalog-level grant works. The portal lists
tables only in namespace `default`, from a summary the backend rebuilds about every
10 minutes. A grant, a new table or a Qbeast conversion therefore shows up in the
portal only after the next rebuild, and after the portal's own cache of the table's
properties expires.

Engines up to 0.7.0 took the catalog from Cloudera's HMS (`hms`, `hive-metastore-plugin`)
and the bucket from Ozone (`ozone`, `ozone-engine`); Known gaps 8, 11, 12, 13 and 15
date from then.

---

## Prepare and publish

The engine and blueprint are published to Qbeast's own namespaces on GHCR. Consoles
reach them, and the images and charts, through the Qbeast registry gate (QTIP-107) with
a license key:

| Namespace | Gate | Key |
| --- | --- | --- |
| `qbeast-io/awc-marketplace-dev` | devel gate (`registry-gate-controlplane-development-…run.app`): every artifact | dev-signed |
| `qbeast-io/awc-marketplace` | `registry.qbeast.cloud`: images and charts of final product release BOMs, and what the release workflow published | production-signed |

The catalogs in this directory name `registry.qbeast.cloud`, the production gate.
Publishing with `--metadata-only` keeps the registry the catalogs name, so before a
publish to the dev namespace both catalogs must name the devel gate; the release workflow
rewrites them in its checkout. By hand:

```bash
export GATE_REGISTRY="registry-gate-controlplane-development-430045322237.europe-west1.run.app"
yq -i '.spec.images[].registry = strenv(GATE_REGISTRY)' imagecatalog.yaml
yq -i '.spec.charts[].registry = strenv(GATE_REGISTRY)' chartcatalog.yaml
```

```bash
export REGISTRY="ghcr.io"
export NAMESPACE="qbeast-io/awc-marketplace-dev"
```

Publishing resolves every image and chart in `imagecatalog.yaml` and
`chartcatalog.yaml` by digest, even when it doesn't copy them, so each must be
reachable from the publishing machine. Log in to `ghcr.io` with a token that has
`read:packages` and `write:packages`, and to the gate with a license key
(`awc-marketplace` reads `~/.docker/config.json`):

```bash
crane auth login registry-gate-controlplane-development-430045322237.europe-west1.run.app \
    -u license --password-stdin < /path/to/license-key
```

The release workflow (`.github/workflows/marketplace-release.yml`) does the same with the
`REGISTRY_GATE_LICENSE_KEY` secret (dev key) for the dev namespace, and with
`REGISTRY_GATE_PRODUCTION_LICENSE_KEY` (an internal production-signed registry key) on
`registry.qbeast.cloud` for the production namespace. It releases to the production
namespace from `main` only.

Warm the gate before a cluster installs a new release. The gate forwards to an Artifact
Registry remote repository that caches `ghcr.io/qbeast-io` and copies a layer only on its
first pull, so the first install would otherwise wait while about 2 GB of USE layers are
copied. `scripts/warm-gate.sh` pulls every layer of the catalogs' images and charts, all
platforms, through the gate and discards them. The release workflow runs it before
publishing, so an artifact the gate cannot serve also stops the release:

```bash
../scripts/warm-gate.sh
```

`charts.yaml` lists the same charts at their sources, for the Cloudera tooling that
mirrors them into its internal registry. The guide only describes it next to an
`Operator` CR, so whether it covers an Engine's `chartCatalog` is unconfirmed.

Publishing a blueprint checks that each instance's engine is in the **same namespace**
at exactly its `minimumVersion` tag (`awc-marketplace/docs/reference/blueprint.md`,
*Registry rule*). This blueprint lists Qbeast, `harmony-catalog-plugin`, and
`udf-plugin`, so copy the two Cloudera engine manifests (metadata only: no images or
charts, and not added to our catalog) from Cloudera's marketplace,
`docker-dev.repository.cloudera.com/cloudera/awc/marketplace/v2/int`, at the floors
used by the Blueprint:

```bash
crane copy docker-dev.repository.cloudera.com/cloudera/awc/marketplace/v2/int/engines/harmony-catalog-plugin:2.0.0-b.49 \
    ghcr.io/qbeast-io/awc-marketplace-dev/engines/harmony-catalog-plugin:2.0.0-b.49
crane copy docker-dev.repository.cloudera.com/cloudera/awc/marketplace/v2/int/engines/udf-plugin:2.0.0-b.122 \
    ghcr.io/qbeast-io/awc-marketplace-dev/engines/udf-plugin:2.0.0-b.122
```

That needs a login to Cloudera's registry (the Console's, in `awc-console-registry-creds`),
and the new GHCR packages need the same Actions access for this repository as the others.
Whether partners are meant to do this is a question for Cloudera.

Then publish. `--metadata-only` publishes the engine without copying its images and
charts, so its BOM keeps their registry gate coordinates. Without it, the
images (about 3.3 GB) and charts are copied into `${NAMESPACE}/images` and
`${NAMESPACE}/charts`:

```bash
./publish.sh --metadata-only "${REGISTRY}" "${NAMESPACE}"
```

Register the namespace in the AWC Console with Cloudera's
[awc-oci-register](https://github.com/agupta-git/awc-oci-register), the customer-side
step until CCF can link registries at GA. With `auth.kind: basic` and the customer's
license key, it adds the gate to `awc-console-registry-creds` in `awc-core` and
`auth-config-operator-system`, appends `<gate>/qbeast-io/awc-marketplace-dev` to
`MARKETPLACE_REGISTRIES` in `awc-taikun-secrets`, and restarts `awc-console`
(`test/qbeast-ace-engine/marketplace/awc-oci-register-gate-dev.yaml`):

```yaml
registryHost: registry-gate-controlplane-development-430045322237.europe-west1.run.app
marketplacePrefix: qbeast-io/awc-marketplace-dev
auth:
  kind: basic
  username: license
  passwordFile: /path/to/license-key
```

A customer registers the production namespace the same way, with their registry license
key: `registryHost: registry.qbeast.cloud`, `marketplacePrefix: qbeast-io/awc-marketplace`.

A reflector copies `awc-console-registry-creds` into the workload namespaces. The
engine pulls the charts and the images with it.

---

## Configuration

The Console form is generated from `engine.yaml` `configSchema`. Nothing is
mandatory at the schema level (every key has a default), but **the engine will not do
useful work without a catalog and a warehouse bucket.** This bundle declares
`harmonyCatalog` as a required `ref`, so a missing Harmony Catalog prevents the
EngineInstance from becoming ready; the `catalog*` values do not bypass that required
dependency. When the dependency is bound, the engine uses its cluster-local endpoint
and ignores the `catalog*` settings.

| Key                      | Default     | Notes                                       |
| ------------------------ | ----------- | ------------------------------------------- |
| `cloudProvider`          | `aws`       | aws / gcp / azure                           |
| `catalogUri`             | —           | Iceberg REST catalog URI, e.g. `http://<catalog>.<ns>.svc.cluster.local:8181/api/catalog` |
| `catalogWarehouse`       | —           | REST warehouse (the Polaris catalog name) |
| `catalogCredential`      | —           | `client_id:client_secret`, only for a catalog that asks for one. For a Harmony Catalog: empty on its cluster-local URL, a Console access key on its published URL |
| `catalogOAuthServerUri`  | —           | Token endpoint for `catalogCredential`; empty uses `<catalogUri>/v1/oauth/tokens`. For a Harmony Catalog's published URL: `https://console.<console domain>/api/v1/auth/access-keys/token` |
| `catalogScope`           | —           | OAuth2 scope sent with `catalogCredential`; empty uses `PRINCIPAL_ROLE:ALL` |
| `warehouseBucket`        | —           | object storage holding the tables (`s3://bucket/prefix`), when no bucket is bound to the `warehouse` purpose on the Storage tab |
| `storageRegion`          | `us-east-1` | region of the warehouse bucket              |
| `storageAuthType`        | `chain`     | `chain` = pod identity (IRSA), `static` = the key pair below |
| `irsaRoleArn`            | —           | binds an IAM role to the USE service account (`chain`) |
| `storageAccessKeyId` / `storageSecretAccessKey` | — | key pair (`static`). See Known gaps #2 |
| `driverMemory` / `driverHeapMemory` / `driverCores` | 10Gi / 7g / 2 | Qbeast backend (USE): its pod (the Spark driver) and the JVM heap inside it |
| `executorMemory` / `executorMemoryOverhead` / `executorCores` | 16g / 8g / 2 | Qbeast backend executors |
| `executorMinInstances` / `executorMaxInstances` | 1 / 3 | Qbeast backend dynamic allocation range |
| `mcpDriverMemory` / `mcpDriverMemoryOverhead` / `mcpDriverCores` | 8g / 1g / 2 | each MCP session's driver (shell pod). The `default` ComputeEngineProfile |
| `mcpExecutorMemory` / `mcpExecutorMemoryOverhead` / `mcpExecutorCores` | 24g / 4g / 4 | MCP session executors. Same profile |
| `mcpMinExecutors` / `mcpMaxExecutors` | 0 / 3 | MCP session dynamic allocation range |
| `executorPvcEnabled`     | `true`      | Two scratch PVCs (shuffle, spill) per executor, Qbeast backend and MCP sessions, created and deleted with it. `false` uses the node's disk (emptyDir), which a large run can fill, getting the node's pods evicted |
| `executorStorageClass`   | `block-storage` | StorageClass of those PVCs. Empty also means `block-storage`, AWC's EBS class: Spark only creates an on-demand PVC for a named class (crossplane-saas #1264), and instances created before 1.3.13 keep an empty value on upgrade |
| `executorPvcSize`        | `20Gi`      | Size of each executor PVC |
| `mcpKnoxOAuth`           | `true`      | MCP clients sign in through Knox SSO (OAuth flow) instead of pasting a token. `false` accepts pasted Knox tokens only |
| `knoxAuthUrl`            | `http://knox.knox.svc.cluster.local:8443/gateway/knox-jwtauth/auth/api/v1/extauthz` | Knox endpoint the MCP server asks to check tokens (with `mcpKnoxOAuth`) |
| `mcpAllowedRedirectUris` | —           | OAuth redirect URI prefixes accepted besides loopback ones, comma-separated (with `mcpKnoxOAuth`), e.g. `https://claude.ai/api/mcp/auth_callback` |

---

## Known gaps

These are real and deliberate — do not ship without addressing them.

**1. Resolved: InfluxDB token generation.** The engine no longer deploys InfluxDB
(#19), so it generates no InfluxDB token.

**2. Static object storage credentials.** `storageAuthType: static` puts an access
key and secret into `EngineInstance.spec.config`, which is an ordinary Kubernetes
object. Prefer `chain` + `irsaRoleArn`. The guide does not describe a write-only or
secret-typed `configSchema` field.

**3. Resolved: the portal's `kind`.** Portal v0.8.5 has an `awc` kind
(qbeast-portal #765) and a `rest` metastore type (#767), which the engine now sends.

**4. Portal status is hardcoded `ready: true`.** With no Crossplane XR to observe,
the template has nothing to derive real status from. The portal will always show the
workspace as healthy even while USE is crash-looping. Portal's `externalConfigMap`
mode is the escape hatch if something in-cluster can maintain the ConfigMap.

**5. `wsinit` is not ported.** If workspace bootstrap does anything USE depends on,
this engine is incomplete. Needs a decision.

**6. Private images.** `ghcr.io/qbeast-io/use` and `/qbeast-portal` are private. The
catalogs point at the Qbeast registry gate instead, which serves them to a license key
the customer registers in the Console (*Prepare and publish*). `registry.qbeast.cloud`
serves only released artifacts, so once the catalogs point at it, a catalog bump waits
for the product release that names it. The devel gate serves everything to a dev key.

**RBAC.** `role.yaml` is a `Role` and `RoleBinding` with no namespace, like Cloudera's
engines: ace-hub merges their rules into each instance namespace's engine Role. The
platform refuses a `ClusterRole` that writes core or other platform API groups
cluster-wide (`engine RBAC validation failed`, on qbeastv2 since 2026-11). The Role
covers the template's objects and everything the charts create, including the rules of
the charts' own Roles, which the creator has to hold. A `ClusterRole` with only
`customresourcedefinitions` (no binding, as Cloudera's `postgres-plugin` and `udf-plugin`
do) lets Helm install use-endpoint's ComputeEngineProfile CRD; ace-hub merges it into
the instance's engine ClusterRole.

Both HelmReleases set `serviceAccountName` to the instance's service account: the
platform's Kyverno policy `awc-guard-helmrelease-sa` refuses a HelmRelease without it in
an engine namespace (Flux would install as `helm-controller`, which is cluster admin). So
Helm runs with the engine's roles only. The USE release installs the CRD
(`crds: CreateReplace`). Kyverno's `awc-guard-crd-owner` lets an engine write CRDs only
in its own, non-platform API group (`mcp.qbeast.io` qualifies) and only the ones it owns;
`awc-stamp-crd-owner` labels the CRD with its owner on create, so every Qbeast instance
on the cluster shares it. 1.3.5 and 1.3.6 skipped the CRD (`crds: Skip`) and had no
profile.

**MCP compute profile.** The USE release renders a `default` ComputeEngineProfile from
the `mcp*` settings, which the MCP server applies to every new session. Like Qbeast's
SaaS, CPU requests sit 750m under the cores, so a pod sized to a node's vCPUs fits next
to the system daemonsets. The profile sets no `nodeRole`: AWC nodes carry no
`qbeast.io/role` label. Up to 1.3.9 the defaults were the internal SaaS workspace's: an
MCP executor of 8 cores asked for 7.25 vCPU and 51 GiB, which fits no 8-vCPU AWC node
since the platform's daemonsets already request about 1.2 vCPU on each.

**Sizing (since 1.3.10).** The defaults target 5 worker nodes of 8 vCPU / 64 GiB
(r6a.2xlarge) and tables of about 50 GB. Measured on qbeastv2-05, Cloudera's platform
pods request about 1.2 vCPU / 1.7 GiB per node plus 12 vCPU / 20 GiB spread over the
workers, which leaves about 21 vCPU and 275 GiB on 5 nodes. CPU, not memory, is the
limit.

| Workload | Pods (CPU / memory requested) | Range |
| --- | --- | --- |
| Qbeast backend | driver 2 / 10Gi, 1-3 executors of 2 / 24Gi | 2-8 vCPU |
| MCP server and portal | 1 / 3Gi, 0.1 / 0.2Gi | 1.1 vCPU |
| Each MCP session | driver 1.25 / 9Gi, 0-3 executors of 3.25 / 28Gi | 1.25-11 vCPU |

The backend optimizes a few tables in the background, so 3 executors are enough.
An MCP session also stops at 3 executors (4 in 1.3.10): on qbeastv2-demo the 4th never
found a node with 3.25 vCPU free, because what the platform and the backend leave is
split across nodes. It stayed Pending until Spark dropped the request. Backend and one
MCP query at full width together request about 20 vCPU. Add 2 nodes per extra
concurrent MCP session, or raise the `*MaxExecutors` settings on bigger nodes.

**7. Resolved: `use-endpoint` ships a CRD** (`computeengineprofile-crd.yaml`). Skipped in 1.3.5–1.3.6, installed again since 1.3.7 through the engine's ClusterRole (see *RBAC* above). This draft sets
`install.crds: CreateReplace` / `upgrade.crds: CreateReplace` on the HelmRelease.
Whether helm-controller's service account has `apiextensions` rights on an AWC
workload cluster is unverified. If it doesn't, the guide's `Operator` CRD is the
ACE-native alternative. It renders a chart and applies it with Server-Side Apply,
and it refuses CRD upgrades that would drop a served API version
(`CRDSchemaBreakingChange`). That would mean splitting the CRD out of
`use-endpoint`. Note that `Operator` does not enforce Helm hook ordering.

**8. The Hive 4 metastore client is only in recent USE images.** Spark base images
built from 2026-10-08 on (qbeast-cloud #1357) ship the Hive 4.0.1 client in
`/opt/spark/jars/hive-metastore/4.0.1`, off the classpath. Delta and Hudi with `hms`
use it by default (use-endpoint's `metastore.hive.transportMode: http`). Older USE
images such as `aws-use-v0.8.4` lack it: set `hiveClientJarsPath: maven` and Spark
downloads the client when the driver starts. That took about 9 minutes in
`test/qbeast-ace-engine/cle-mesh` and needs internet access. Only metadata calls were tested
(`SHOW DATABASES`). Reading and writing a Delta / Qbeast table through this client is
still unverified. For Iceberg over Thrift, an init container still downloads the
19 MB `hive-standalone-metastore-common` jar from Maven Central at every start, and
each MCP session has to inject it; the REST catalog avoids both. The Iceberg path
sets both the `hive.metastore.*` and `metastore.*` spellings of the transport
settings, because which one Iceberg's client reads hasn't been checked.

**9. The blueprint pins its Kubernetes version, and shares the engine's version.**
`hardwareTiers[].cluster.kubernetesVersion` is pinned to `"v1.34.3"`, the version
this Taikun install runs, so it must follow Taikun's supported versions. Cloudera's
blueprints also use constraints (`">= v1.33.5"`), but whether the Console resolves
one when it creates a cluster hasn't been tried. Neither engines nor blueprints
carry a version in `v1alpha10`, and publishing the blueprint requires the engine at
exactly the instance's `minimumVersion` tag, so `publish.sh` publishes both under
that `minimumVersion`. Shipping an engine fix without raising the floor needs a
different version for each.

**10. `ace-hub` owns Cloudera's EngineInstances.** The control plane applies their
spec with server-side apply and reverts edits made on the cluster within a minute.
Changing their config (for example HMS's `enableRestCatalog`, which switches this
engine's Iceberg catalog to REST) has to go through the Anywhere Cloud console. A cluster-side edit also left the HMS HelmRelease stalled on
qbeast-cle-cluster: its chart cannot patch the completed `dba-job` (immutable
template), so every config change needs that Job deleted first.

**11. Ranger has to grant the USE service account.** HMS enforces Ranger service
`udf_hive` on USE's calls. Without a policy, USE lists a table but cannot load it
(`Permission denied: user [qbeast-use] does not have [SELECT] privilege`), and it
also needs `update` and `alter` to commit optimizations. Service accounts are not
Ranger users, so the grant needs group `public` or a Ranger user created by hand.
Verified on qbeast-cle-cluster: after the grant, USE registered and streamed
`default.qbeast_use_check`, a table created from Trino.

**12. USE only discovers tables in `default`.** Iceberg's `SparkSessionCatalog`
sends schema operations (list, exists, create) to Spark's own catalog, which is in
memory here. Tables in other HMS schemas are reachable by name but never listed.
Giving Spark's own catalog an isolated Hive 4 client
(`spark.sql.hive.metastore.jars=path`) would fix it, along with #13.

**13. MCP sessions fail against HMS with USE images before USE#1960.** USE's MCP
shell called `enableHiveSupport()` (`ClassicSparkShellSession`) unconditionally,
overriding `spark.sql.catalogImplementation=in-memory`. Spark's built-in Hive 2.3
layer then meets the injected Hive 4 client and fails with `NoSuchMethodError` on
`RetryingMetaStoreClient.getProxy`. The REST modes (in-memory too) had the same
problem. USE#1960 (in main since 2026-10-09) skips `enableHiveSupport()` when
spark-defaults set `in-memory`.

**14. `AuthConfig.notPaths` open paths for the whole namespace.** They match on path
only, so `/jars/*` (always) and, with `mcpKnoxOAuth`, `/.well-known/*`, `/register` and
`/token` skip Knox on every host of the namespace, the portal's too, and for requests
between pods. On `/jars/*`, the MCP server still requires the bundle download token to
download and a ticket created behind Knox to upload; creating an upload (`POST /jars`)
doesn't match and keeps Knox. And there is one `AuthConfig` (`default`) per
namespace: two instances in the same namespace render it both, so they must agree on
`mcpKnoxOAuth`, or each reconcile undoes the other's `notPaths`. The Engine API has no
per-route way to skip Knox. The OAuth paths were verified on qbeast-cle-integ-cluster01
with Claude Code and qbeast-shell (USE image built from Qbeast-io/USE#1965), `/jars/*`
on qbeast-03 with `aws-use-v0.10.8` (a session started with an injected bundle).

**15. HMS's Iceberg REST catalog needs fixes on Cloudera's side.** Found on
qbeast-cle-integ-cluster01 (HMS with `enableRestCatalog`), where Iceberg tables were
created and auto-optimized through REST once these were in place:

- With REST, HMS writes the Iceberg metadata itself, inside a proxy-user `doAs`. Hadoop
  then stops expanding `${env.*}` and system properties, so S3A's default
  `fs.s3a.buffer.dir` (`${env.LOCAL_DIRS:-${hadoop.tmp.dir}}/s3a`) is not a path and
  every create or commit fails with `URISyntaxException: Relative path in absolute
  URI`. Fixed by adding `fs.s3a.fast.upload.buffer=bytebuffer` to the HMS
  `core-site.xml`. The hive-metastore-plugin has no setting for it, so the test patched
  its ConfigMap by hand (HelmRelease suspended).
- Ranger `udf_hive` checks Iceberg commits against the storage-handler resource:
  the USE service account needs **RW Storage** on `storage-type=iceberg`,
  `storage-url=*`, in addition to the database/table/column grants (#11).
- REST `loadTable` calls reach HMS as `ugi=hive`, not as the caller, so Ranger does
  not check those reads per user.

Unrelated to the engine but met on the same cluster: the Ozone engine's defaults
(20Gi datanodes, 5 GB containers, EC) stop accepting writes after a few hours, with
`Container creation failed, due to disk out of space` on nearly empty disks. Ozone
reserves the full container size per open container. Larger datanode volumes or
`ozone.scm.container.size: 1GB` (Ozone `ozoneConfig`) avoid it.

---

## Open questions for the AWC team

### Answered

- **Can an `Engine` depend on another engine?** Yes. `spec.dependencies` entries name
  another **Engine** with `type: auto` (operator-managed private child), `ref`
  (user picks an existing instance) or `optional`. The dependent reads the
  exports through `.Dependencies.<dep>.<provides>.<field>`. The engine tried it for
  Cloudera's `harmony-catalog-plugin` and dropped it (see *Catalog from a Harmony
  Catalog*). Object
  storage has a platform capability, `s3-storage`, provided by `ozone-engine`.
- **Multiple objects and health checks?** Yes. `template` is a multi-document stream
  and `healthChecks` is a list. For resources without `status.conditions[]`,
  `expression:` takes a CEL check against `resource`. CEL syntax errors are
  rejected when the Engine is admitted.
- **Template language?** Go templates with conditionals (`{{- if .Dependencies.auth }}`)
  and helpers such as `randAlphaNum`. On `v1alpha10` (dumped on qbeast-cle-cluster)
  the context has `.Chart`, `.Cluster`, `.Config`, `.Dependencies`, `.Image`,
  `.Metadata`, `.Platform`, `.Releases`, `.ServiceAccountName` and `.Tolerations`.
  The template uses sprig's `list`, `append`, `index`, `dir`, `base`, `lower` and
  `fail`.
- **Kubernetes version format.** `hardwareTiers[].cluster.kubernetesVersion` is
  required: without it the Console fails a deploy with `cannot resolve kubernetes
  version from hardware tier`. Cloudera's blueprints in the Console's database use
  either a `v`-prefixed version (`"v1.34.3"`, the Lakehouse ones) or a constraint
  (`">= v1.33.5"`). The CLI's lint accepts both. See Known gaps #9.
- **Who sizes the control plane?** The blueprint, with a `category: master` node
  group. Without one Taikun created three `t3.small` (2 GiB) control-plane nodes,
  and kubespray failed on them with SSH and `sudo` timeouts. Cloudera's CDE and
  CSA blueprints declare one; `blueprint.yaml` asks for one node of 4 CPU / 16Gi.
- **Which field names a blueprint in the Console?** `spec.ui.displayName`, not
  `outcome` or the marketplace catalog's `displayName`; without it the tile has no
  title. Found in the Console's database on qbeast-awc-1-2: every Cloudera
  blueprint sets `ui.displayName`, and some add `ui.about`, `ui.aboutUrl` and
  `ui.tierInfo.<tier>.{displayName,description}`.
- **How does a partner registry reach the Console before GA?** The customer's admin
  runs Cloudera's `awc-oci-register` with the partner's registry details, until
  registry linking lands in CCF at GA (Cloudera, 2026-10-27). It patches the same
  two secrets as *Prepare and publish* describes. The Console doesn't read a
  registry anonymously, and a reflector copies the pull secret into the workload
  namespaces. Still to check on a deploy: the engine's pods pull through the registry gate with it.
- **Who holds the pull credentials?** The partner: one credential per customer or a
  shared one, whichever fits. The customer gets the partner's registry and a
  credential for it. Cloudera won't host partner images. Its own registry,
  `container.repository.cloudera.com`, is an API Gateway (realm `ecr-proxy-prod`)
  that checks a long-lived username and password in front of ECR, so customers never
  handle ECR's 12-hour tokens.

### Still open

Answers to these change the design, not just the values.

1. **How do an engine's Ranger policies get created?** (Known gaps #11.) Also: on
   qbeast-cle-cluster, Cloudera's Trino engine polls Ranger service `udf_trino`,
   which nobody created, so every Trino query was denied until it was created by
   hand. USE runs as `<name>-use` in
   HMS and needs access in Ranger's `udf_hive` service. UDF has an
   `AuthzSecurityBootstrap` resource; is that the intended way for an engine to ship
   default policies? With the Harmony Catalog, the same question applies to
   `udf_harmony_catalog` (*Ranger policies for the Harmony Catalog*). Its principal is
   the engine's SPIFFE ID, whose namespace changes with every deployment. How should a
   partner engine get an identity that a Ranger grant can name once? Or can USE pass on
   the caller's identity (`x-awc-username`) instead of its own?
2. **Which Hive client does Cloudera recommend for Spark against HMS over HTTP?**
   Known gaps #8. This engine uses Apache Hive 4.0.1's against Cloudera Hive
   3.1.3000. Is binary Thrift, or HMS's Iceberg REST catalog, an option a
   blueprint can require instead?
3. **Is `randAlphaNum "<seed>" <n>` deterministic per seed and instance?** No longer
   needed here: Known gaps #1 relied on it until InfluxDB was removed.
4. **Is `landing-page` a platform-provided Capability?** Admission checks `provides`
   entries against the Capability schema, so it has to exist on the cluster. This
   repo doesn't define it.
5. **Does `charts.yaml` apply to an Engine's `chartCatalog`,** or only to `Operator`?
6. **Licensing/entitlement** for a paid marketplace listing. Cloudera expects the
   blueprint partner to own the pricing, as well as the images and their pull
   credentials (2026-10-27).
---

## Verifying the manifests

All the cross-file identifier links plus the RBAC superset check pass as written.
The tooling does not enforce these links, so re-run the checks after any rename:

```bash
# configSchema keys ↔ .Config.* references
diff <(yq '.spec.configSchema.properties|keys|.[]' engine.yaml | sort) \
     <(yq '.spec.template' engine.yaml | grep -o '\.Config\.[A-Za-z0-9]*' | sed 's/\.Config\.//' | sort -u)

# charts.yaml ↔ chartcatalog.yaml (name + version)
diff <(yq '.charts[] | .name + " " + .version' charts.yaml | sort) \
     <(yq '.spec.charts[] | (.repository | split("/") | .[-1]) + " " + .version' chartcatalog.yaml | sort)
```

API version: `ecosystem.awc.cloudera.com/v1alpha10`, what qbeast-cle-cluster serves.
The guide describes `v1alpha9`.

To check mesh compatibility on a live AWC cluster (namespace bootstrap, identity,
gRPC, HMS, Ozone, Spark's Hive client), run `test/qbeast-ace-engine/cle-mesh/run.sh`. See
`test/qbeast-ace-engine/cle-mesh/README.md`. To deploy the engine on qbeast-cle-cluster (Path B), see
`test/qbeast-ace-engine/cle-deploy/README.md`.

## Registry gate file

Customers pull through the registry gate (`registry.qbeast.cloud`,
[QTIP-107](https://app.notion.com/p/qbeastanalytics/QTIP-107-Gated-OCI-registries-40f3cb1ec3de80979882cb346a695d29)),
which serves only what its artifact files name. The USE images and charts come from the
release BOMs. The marketplace artifacts of this directory are not in a BOM, so
`gate-artifacts.sh` lists them: every tag of the engine, the blueprint, the catalog and any
chart copy under the namespace, with its current digest.

```bash
./gate-artifacts.sh ghcr.io qbeast-io/awc-marketplace-dev            # print the file
./gate-artifacts.sh ghcr.io qbeast-io/awc-marketplace \
    --upload gs://qbeast-registry-gate-artifacts/marketplace-awc.json
```

Run it after **every** publish to a namespace the gate serves. `catalog:latest` moves on
each publish, and the gate refuses a tag whose digest is not the one in the file. Until the
file is rewritten and the gate has reloaded it (five minutes at most), the console cannot
read the new catalog.

A push that is not followed by this script is not served. That is how the production
namespace stays limited to what a release workflow published.

The production gate reads `marketplace-awc.json` only once `infrastructure-saas` lists it in
the gate's `artifact_files` (`fluxcd/infrastructure/production/registry-gate`). Add it after
the first production release has written the file: a listed file that does not exist stops
the gate's reload.
