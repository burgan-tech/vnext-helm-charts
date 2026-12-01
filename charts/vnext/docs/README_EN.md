# vNext Workflow Orchestration Platform - Helm Chart

A comprehensive Helm chart for deploying the vNext microservices-based workflow orchestration system on Kubernetes. Includes built-in observability, service mesh (Dapr), secrets management (Vault), and high availability features.

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Installation](#installation)
- [Configuration](#configuration)
  - [Global Configuration](#global-configuration)
  - [Core Services](#core-services)
  - [Infrastructure Components](#infrastructure-components)
  - [Observability Stack](#observability-stack)
  - [Development Tools](#development-tools)
- [Using an External Vault](#using-an-external-vault)
- [Using an External Redis](#using-an-external-redis)
- [Using Kafka for Pub/Sub](#using-kafka-for-pubsub)
- [Using an External OpenTelemetry Collector](#using-an-external-opentelemetry-collector)
- [Ingress Configuration](#ingress-configuration)
- [Autoscaling](#autoscaling)
- [Security](#security)
- [Monitoring and Health Checks](#monitoring-and-health-checks)
- [Troubleshooting](#troubleshooting)
- [Upgrade and Rollback](#upgrade-and-rollback)
- [Uninstallation](#uninstallation)
- [Parameters Reference](#parameters-reference)

## Architecture Overview

The vNext platform consists of the following core components:

| Component         | Description                                                    |
| ----------------- | -------------------------------------------------------------- |
| **Orchestrator**  | Main workflow orchestration engine managing workflow execution  |
| **Execution**     | Workflow execution engine processing workflow tasks             |
| **Worker-Inbox**  | Receives messages from the orchestrator                        |
| **Worker-Outbox** | Sends messages to the orchestrator                             |
| **Initializer**   | Runs database migrations and initialization (init job)         |

Infrastructure and supporting services:

| Component                   | Description                                                         |
| --------------------------- | ------------------------------------------------------------------- |
| **Dapr**                    | Distributed Application Runtime for service mesh, pub/sub, state    |
| **Redis Sentinel**          | High-availability Redis for caching and state storage               |
| **PostgreSQL**              | Primary relational database                                         |
| **HashiCorp Vault**         | Secrets management                                                  |
| **OpenTelemetry Collector** | Telemetry data collection and export                                |
| **Prometheus + Grafana**    | Metrics collection and visualization                                |

### Deployment Flow

1. Vault initializer job configures Vault (secret engine, policies, etc.)
2. PostgreSQL and Redis Sentinel are provisioned
3. Init job runs database migrations
4. Core services start with Dapr sidecars
5. Observability stack collects metrics and traces

## Prerequisites

- Kubernetes cluster v1.24+
- Helm v3.10+
- `kubectl` configured for the target cluster
- Sufficient cluster resources (minimum 4 CPU, 8 GB RAM recommended)
- A StorageClass provisioner for persistent volumes (if persistence is enabled)

## Quick Start

```bash
# Add chart dependencies
helm dependency build

# Install with default values
helm install vnext . -n vnext --create-namespace --timeout 20m

# Wait for all pods to be ready
kubectl wait --for=condition=ready pod -n vnext --all --timeout=300s

# Check deployment status
helm status vnext -n vnext
```

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/burgan-tech/vnext-helm-charts.git
cd vnext-helm-charts
```

### 2. Build Dependencies

```bash
helm dependency build
```

### 3. Customize Values

Create a custom values file for your environment:

```bash
cp values.yaml my-values.yaml
```

Edit `my-values.yaml` with your environment-specific settings.

### 4. Install the Chart

```bash
helm install vnext . \
  -n vnext \
  --create-namespace \
  --timeout 20m \
  -f my-values.yaml
```

### 5. Verify Installation

```bash
kubectl get pods -n vnext
kubectl get svc -n vnext
helm status vnext -n vnext
```

## Configuration

### Global Configuration

Global settings are shared across all components under the `global` key.

#### Application Domain

```yaml
global:
  appDomain: "core"
```

The `appDomain` value is used for generating Dapr app IDs and service discovery. Each deployment must have a unique `appDomain` (e.g., `"banking"`, `"contract"`, `"core"`).

#### Image Pull Configuration

```yaml
global:
  imagePullPolicy: IfNotPresent
  imagePullSecrets:
    - name: regcred
```

#### .NET Runtime Settings

Common environment variables applied to all .NET services:

```yaml
global:
  dotnetEnv:
    DOTNET_NUGET_SIGNATURE_VERIFICATION: "false"
    DOTNET_USE_POLLING_FILE_WATCHER: "0"
    DOTNET_RUNNING_IN_CONTAINER: "true"
    DOTNET_SYSTEM_GLOBALIZATION_INVARIANT: "1"
    ASPNETCORE_ENVIRONMENT: "Development"
```

> **Note:** For production, set `ASPNETCORE_ENVIRONMENT` to `"Production"`.

#### Database Configuration

```yaml
global:
  database:
    connectionString: "Host=vnext-postgres-headless;Port=5432;Database=vNext_WorkflowDb;Username=vnext;Password=changeme;"
    clickhouse:
      enabled: false
      connectionString: ""
```

> **Note:** When Vault is enabled (`Vault__Enabled: "true"`), connection strings are retrieved from Vault secrets instead of the ConfigMap.

**ClickHouse Integration:** Optional ClickHouse support is available for workflow analytics. ClickHouse is not included in this chart; it must be deployed separately and configured here.

```yaml
global:
  database:
    clickhouse:
      enabled: true
      connectionString: "Host=clickhouse.analytics.svc;Port=8123;Database=workflow_analytics;Username=default;Password=your-password;"
```

#### Dapr Configuration

Global settings for Dapr service mesh integration:

```yaml
global:
  dapr:
    enabled: true
    protocol: "http"
    placementHost: "dapr-placement:50005"
    httpPort: "42110"
    grpcPort: "42111"
```

#### Dapr Resiliency

The chart ships two Dapr `Resiliency` policies out of the box (rendered automatically, no configuration required). Each installs a circuit breaker that fast-fails cross-service invocations instead of stacking timeouts, and is scoped to a single sidecar:

| Resiliency | Scoped to (sidecar) | Protects call | App ID pattern |
|------------|---------------------|---------------|----------------|
| `vnext-orchestration-resiliency` | Orchestrator | Orchestration → Execution task invocation | `vnext-<appDomain>-app` → `vnext-<appDomain>-execution-app` |
| `vnext-inbox-resiliency` | Worker-Inbox | Inbox → Orchestration forwards | `vnext-<appDomain>-worker-inbox-app` → `vnext-<appDomain>-app` |

Both use `invocationBreaker`: 5 consecutive failures open the circuit for 30s, then a single probe request decides whether to close it. No retry or timeout policy is applied on purpose — retry/timeout ownership stays in the application layer. App IDs are derived from `global.appDomain`.

#### Event-Driven Pub/Sub and Subscriptions

For event-driven workflows you can declare additional Dapr pub/sub components and topic subscriptions from values. Both are rendered as Dapr resources **scoped to the orchestrator (`vnext-<appDomain>-app`) sidecar**.

```yaml
global:
  # Pub/sub components — the `name` is used verbatim as the Dapr component name.
  pubsubComponents:
    - name: kafka-events
      spec:
        type: pubsub.kafka
        version: v1
        metadata:
          - name: brokers
            value: "kafka:9092"
          - name: authType
            value: none

  # Subscriptions (Dapr Subscription v2alpha1). `pubsubname` must match a pubsubComponents[].name.
  subscriptionComponents:
    - name: order-created-sub
      spec:
        pubsubname: kafka-events
        topic: order.created
        routes:
          default: /events/order-created
          # rules:
          #   - match: 'event.type == "priority"'
          #     path: /events/order-created-priority
        # deadLetterTopic: order.created.DLQ
        # metadata:
        #   rawPayload: "true"
```

Both lists default to `[]` (nothing rendered). This mirrors the existing `global.notificationComponents` pattern for dynamic notification bindings.

#### Dapr Conversation Components (AI/LLM)

Workflows can call LLM/AI providers (OpenAI, Anthropic, AWS Bedrock, etc.) through Dapr's [Conversation](https://docs.dapr.io/developing-applications/building-blocks/conversation/) building block via the workflow runtime's `DaprConversationTask`. Declare the providers from values; each entry renders a Dapr Component **scoped to the execution (`vnext-<appDomain>-execution-app`) sidecar only**, since the conversation task runs inside the Execution API. This keeps provider API keys off every other sidecar.

```yaml
global:
  # Conversation components — the `name` is what a workflow's DaprConversationTask references
  # via its `componentName`. Supply API keys through secretKeyRef, not inline values.
  conversationComponents:
    - name: openai
      spec:
        type: conversation.openai
        version: v1
        metadata:
          - name: key
            secretKeyRef:
              name: vnext-secret
              key: openai-api-key
          - name: model
            value: gpt-4o-mini
      auth:
        secretStore: vnext-secret
    - name: anthropic
      spec:
        type: conversation.anthropic
        version: v1
        metadata:
          - name: key
            secretKeyRef:
              name: vnext-secret
              key: anthropic-api-key
          - name: model
            value: claude-3-5-sonnet-20240620
      auth:
        secretStore: vnext-secret
```

The list defaults to `[]` (nothing rendered). Requires Dapr 1.15+ (the bundled Dapr subchart satisfies this). `spec.metadata` and `auth` are passed through verbatim, so any provider-specific metadata and `secretKeyRef` structures are supported.

#### Blob Storage Bindings (x-storage)

Master-schema fields marked `x-storage` can offload file bytes to an object store through Dapr output bindings. Declare the bindings from `global.blobStorageComponents`; each entry renders a Dapr Component scoped to the **orchestrator (`vnext-<appDomain>-app`) sidecar only**, the only host that writes and reads file objects. The `name` is what a schema's `x-storage.binding` references. Credentials go through `secretKeyRef`, never inline values.

```yaml
global:
  blobStorageComponents:
    - name: vnext-blob-s3
      spec:
        type: bindings.aws.s3
        version: v1
        metadata:
          - name: bucket
            value: tts-bucket
          - name: region
            value: us-east-1
          - name: accessKey
            secretKeyRef: { name: vnext-secret, key: blob-s3-access-key }
          - name: secretKey
            secretKeyRef: { name: vnext-secret, key: blob-s3-secret-key }
      auth:
        secretStore: vnext-secret
```

The list defaults to `[]` (nothing rendered).

For an S3-compatible on-premise store (MinIO, a bank S3 endpoint) also set `endpoint` and `forcePathStyle: "true"` in `metadata`.

Runtime settings that go with the bindings, under `orchestrator.appEnvConfig`:

```yaml
orchestrator:
  appEnvConfig:
    # A stored handle is trusted only when its component is declared by the flow's own master schema
    # or listed here. List every blob binding whose handles may cross flows (SubFlow input/output
    # mappings copying a handle into a flow that declares a different binding).
    FileStorage__AllowedBindings__0: "vnext-blob-s3"
    # Prefix for every object key; keeps runtime objects apart in a shared bucket. Never change it
    # after the first write.
    FileStorage__KeyPrefix: "vnext-runtime/"
```

Without `AllowedBindings` (default: empty) a flow can only carry and read handles of the bindings its own master schema declares; a handle copied from a flow with a different binding is rejected with 400 (`Instance:100048`) on write and 404 on read.

#### Telemetry Configuration

```yaml
global:
  telemetry:
    enabled: true
    protocol: "grpc"
    external:
      enabled: false
      endpoint: ""
```

#### Resource Defaults

`global.resources.default` is **empty on purpose**. Sizing resolves to the first non-empty
source of: `<component>.resources` → `global.resources.default` → the chart's measured
`<component>.resourcesFallback`. A value here would permanently shadow the per-component
measured fallbacks, because Helm map-merge cannot clear a non-empty chart default.

```yaml
global:
  resources:
    default: {}
```

Set `global.resources.default` only when you deliberately want **one** size for every
component. That is rarely right: the orchestrator's measured RSS is ~530Mi while the
outbox worker's is ~115Mi, so a single value over-provisions the workers roughly 4x and
still leaves the orchestrator requesting less than it uses.

Prefer a sizing profile — see [SIZING_PROFILES.md](SIZING_PROFILES.md). The chart's own
defaults are nonprod-sized; production installs pass
`-f profiles/values-{low,normal,high}.yaml`. Full precedence rules are in
[RESOURCE_TUNING.md](RESOURCE_TUNING.md).

#### Health Probe Defaults

```yaml
global:
  probes:
    liveness:
      initialDelaySeconds: 35
      periodSeconds: 10
      failureThreshold: 5
      timeoutSeconds: 30
    readiness:
      initialDelaySeconds: 35
      periodSeconds: 10
      failureThreshold: 5
      successThreshold: 2
      timeoutSeconds: 30
```

#### Security Context

```yaml
global:
  securityContext:
    capabilities:
      drop:
        - ALL
    readOnlyRootFilesystem: true
    runAsNonRoot: false
```

### Core Services

#### Orchestrator

Main workflow orchestration engine:

```yaml
orchestrator:
  enabled: true
  replicaCount: 1
  image:
    repository: ghcr.io/burgan-tech/vnext/orchestrator
    tag: ""          # defaults to appVersion
    pullPolicy: ""   # uses global.imagePullPolicy if empty
  dapr:
    enabled: true
    appId: ""        # auto-generated: vnext-<appDomain>-app
    appPort: "5000"
  service:
    type: ClusterIP
    port: 5000
  appEnvConfig:
    Vault__Enabled: "true"
    Logging__LogLevel__Default: "Debug"
    SignalR__AppId: "http://localhost:6203"
```

##### Initializer (Init Job)

A sub-component of the orchestrator that runs database migrations and initialization:

```yaml
orchestrator:
  initializer:
    enabled: true
    image:
      repository: ghcr.io/burgan-tech/vnext/init
      tag: ""
    service:
      type: ClusterIP
      port: 3000
    envConfig:
      VNEXT_COMPONENT_VERSION: "0.0.21"
      NPM_REGISTRY: "https://registry.npmjs.org/"
    ingress:
      enabled: false
      className: ""
      annotations: {}
      hosts:
        - host: initializer.example.local
          paths:
            - path: /
              pathType: Prefix
      tls: []
```

#### Execution

Workflow execution engine that processes tasks. Supports notification API integration:

```yaml
execution:
  enabled: true
  replicaCount: 1
  image:
    repository: ghcr.io/burgan-tech/vnext/execution
    tag: ""
    pullPolicy: ""
  notificationBinding:
    url: ""          # notification API endpoint (e.g., "http://mockoon:3001/api/notification/send")
  dapr:
    enabled: true
    appId: ""
    appPort: "5000"
  appEnvConfig:
    Vault__Enabled: "true"
    Logging__LogLevel__Default: "Debug"
```

#### Worker-Inbox

Receives messages from the orchestrator:

```yaml
worker-inbox:
  enabled: true
  replicaCount: 1
  image:
    repository: ghcr.io/burgan-tech/vnext/inbox
    tag: ""
    pullPolicy: ""
  dapr:
    enabled: true
    appId: ""
    appPort: "5000"
  appEnvConfig:
    Vault__Enabled: "true"
    Logging__LogLevel__Default: "Debug"
    SignalR__AppId: "http://localhost:6203"
```

#### Worker-Outbox

Sends messages to the orchestrator:

```yaml
worker-outbox:
  enabled: true
  replicaCount: 1
  image:
    repository: ghcr.io/burgan-tech/vnext/outbox
    tag: ""
    pullPolicy: ""
  dapr:
    enabled: true
    appId: ""
    appPort: "5000"
  appEnvConfig:
    Vault__Enabled: "true"
    Logging__LogLevel__Default: "Debug"
    SignalR__AppId: "http://localhost:6203"
```

#### Python Runtime (opt-in)

Runs the domain's own Python handlers for PythonTask (task type `23`). The orchestrator calls it
directly over Dapr service invocation (`POST v1/invoke`, contract version 1); no vNext service
carries Python. Disabled by default — a domain without Python tasks deploys nothing.

```yaml
pythonRuntime:
  enabled: true
  image:
    # The DOMAIN's image, built FROM ghcr.io/burgan-tech/vnext/python-runtime:<version>
    # with its handlers and pinned requirements. Required; there is no appVersion default.
    repository: registry.example.com/core/python-runtime
    tag: "1.4.0"
  replicaCount: 1
  config:
    handlersPackage: handlers
    maxWorkers: 4
  networkPolicy:
    enabled: true      # ingress only from this release's orchestrator pods
```

Enabling it also sets `Workflow__PythonRuntime__AppId` on the orchestrator to the runtime's app-id
(`vnext-<appDomain>-python-runtime-app`, or `pythonRuntime.dapr.appId`). While it is disabled every
Python task fails with 503. The pod runs as UID 65532 with a read-only root filesystem, a writable
`/tmp` (`tmpSizeLimit`), no service-account token and health probes on `/v1/health`. Rendering fails
when the image repository or its tag/digest is missing. Handler authoring and the contract:
`docs/runtime/python-task.md` in the vnext repository.

#### Custom Environment Variables

All services support `extraEnvConfig` for adding custom environment variables:

```yaml
orchestrator:
  extraEnvConfig:
    MY_CUSTOM_VAR: "value"
    ANOTHER_VAR: "another-value"
```

### Infrastructure Components

#### PostgreSQL

Bundled PostgreSQL database:

```yaml
postgres:
  enabled: true
  replicaCount: 1
  image:
    repository: docker.io/library/postgres
    tag: "18.0"
    imagePullPolicy: Always
  auth:
    username: "admin"
    password: "admin"
    database: "vNext_WorkflowDb"
    existingSecret: ""       # use an existing secret
  persistence:
    enabled: true
    size: 8Gi
    storageClass: ""
    accessModes:
      - ReadWriteOnce
```

##### PostgreSQL Performance Tuning

```yaml
postgres:
  config:
    postgresqlMaxConnections: 2048
    postgresqlSharedBuffers: 128MB
    postgresqlEffectiveCacheSize: 4GB
    postgresqlWorkMem: 4MB
    postgresqlMaintenanceWorkMem: 64MB
    postgresqlWalBuffers: 16MB
    postgresqlCheckpointCompletionTarget: 0.7
    postgresqlRandomPageCost: 1.1
    postgresqlLogStatement: "none"
    postgresqlLogMinDurationStatement: -1
```

##### PostgreSQL Metrics Exporter

```yaml
postgres:
  metrics:
    image:
      registry: quay.io
      repository: prometheuscommunity/postgres-exporter
      tag: "v0.18.1"
```

#### Redis Sentinel

High-availability Redis cluster:

```yaml
redis-sentinel:
  enabled: true
  replicaCount: 1
  redis:
    password: ""
    persistence:
      enabled: true
      size: 8Gi
      storageClass: ""
      accessMode: ReadWriteOnce
    maxMemory: "2560mb"
    maxMemoryPolicy: "noeviction"
```

##### Redis Security

```yaml
redis-sentinel:
  securityContext:
    runAsNonRoot: true
    runAsUser: 999
    runAsGroup: 999
    fsGroup: 999
  auth:
    existingSecret: ""
    redis:
      passwordKey: "redis-password"
    sentinel:
      passwordKey: "sentinel-password"
```

##### Redis Resource Limits

```yaml
redis-sentinel:
  resources:
    redis:
      limits:
        cpu: 1000m
        memory: 3Gi
      requests:
        cpu: 100m
        memory: 256Mi
    sentinel:
      limits:
        cpu: 200m
        memory: 256Mi
      requests:
        cpu: 50m
        memory: 64Mi
  metrics:
    enabled: true
```

#### HashiCorp Vault

```yaml
vault:
  enabled: true
  server:
    secretShares: 5
    secretThreshold: 3
  injector:
    enabled: true
  global:
    openshift: false
```

#### Dapr

Distributed Application Runtime configuration:

```yaml
dapr:
  enabled: true
  global:
    logAsJson: true
    ha:
      enabled: false
      replicaCount: "3"
    prometheus:
      enabled: true
      port: "9090"
    mtls:
      enabled: true
      workloadCertTTL: 24h
      allowedClockSkew: 15m
  runAsNonRoot: true
```

##### Dapr Sub-Components

```yaml
dapr:
  dapr_operator:
    watchInterval: "3m"
  dapr_scheduler:
    affinity: ...               # zone-aware anti-affinity
  dapr_placement:
    runAsNonRoot: true
    enableMetrics: true
  dapr_sentry:
    tls:
      root:
        ttl: 8760h             # 1 year
      issuer:
        ttl: 2160h             # 90 days
```

### Observability Stack

#### OpenTelemetry Collector

```yaml
opentelemetry-collector:
  enabled: true
  mode: deployment
  image:
    repository: "ghcr.io/open-telemetry/opentelemetry-collector-releases/opentelemetry-collector-k8s"
  configMap:
    create: false
    existingName: "opentelemetry-collector-config"
```

> **Note:** Collector configuration is provided via a ConfigMap created by the chart (`opentelemetry-collector-config`).

#### Prometheus + Grafana (kube-prometheus-stack)

```yaml
kube-prometheus-stack:
  enabled: true
  alertmanager:
    enabled: false
  nodeExporter:
    enabled: false
  prometheus:
    prometheusSpec:
      additionalScrapeConfigsSecret:
        enabled: true
        name: "vnext-prometheus-scrape-config"
        key: "additional-scrape-configs.yaml"
  grafana:
    defaultDashboardsEnabled: false
    sidecar:
      dashboards:
        enabled: true
        label: grafana_dashboard
        labelValue: "1"
        searchNamespace: ALL
```

Additional Prometheus scrape configuration is created as a secret by the chart. Grafana dashboards are automatically discovered from all namespaces via sidecar.

#### Dapr Dashboard

```yaml
dapr-dashboard:
  enabled: true
```

### Development Tools

These are optional tools useful during development. **Disable them in production.**

#### pgAdmin

PostgreSQL administration tool:

```yaml
pgAdmin:
  enabled: false
  auth:
    email: "admin@example.com"
    password: "admin"
  persistence:
    enabled: true
    storageClass: ""
    size: 5Gi
```

#### RedisInsight

Redis monitoring and administration tool:

```yaml
redisInsight:
  enabled: false
```

#### Mockoon (API Mocking)

Lightweight API mocking server for development and testing:

```yaml
mockoon:
  enabled: false
  service:
    port: 3001
```

#### OpenObserve

Open-source observability platform:

```yaml
openobserve:
  enabled: false
  auth:
    username: "admin@example.com"
    password: "admin"
```

## Using an External Vault

To connect to an existing Vault instance instead of the bundled one:

```yaml
global:
  externalVault:
    enabled: true
    address: "https://vault.example.com:8200"
    secretEngineName: ""      # auto-generated if empty (vnext-<appDomain>-engine)
    vaultToken: "your-token"

vault:
  enabled: false              # disable bundled Vault
```

## Using an External Redis

To connect to an existing Redis instance:

```yaml
global:
  externalRedis:
    endpoint: "redis.example.com:6379"

redis-sentinel:
  enabled: false              # disable bundled Redis
```

### Native Redis for the runtime's own cache and locks (runtime ≥ 0.0.108)

The orchestrator and the db-migrator connect to Redis directly for the runtime's own cache and locks
(component cache, function caches, status/transition/resource locks, schema-migration lock). The chart
renders the connection into their ConfigMaps from the same Redis the Dapr components use: Sentinel mode,
`vnext.redisEndpoint` as the sentinel list (bundled `redis-sentinel` or `global.externalRedis.endpoint`),
`global.nativeRedis.sentinelMasterName` as the master. Passwords come from Vault: the runtime maps the
`redis-password` / `sentinel-password` keys of `workflow-secret` — the keys the Dapr components already
use — so no new secret is needed. Domain-facing caches (State Store task, CacheAside task, function
`cache` blocks) stay on the Dapr state component, which must remain deployed.

```yaml
global:
  nativeRedis:
    cacheProvider: "redis"      # "dapr" = deprecated escape hatch, same value on every host
    lockProvider: "redis"
    sentinelMasterName: "mymaster"
    username: ""                # Redis ACL user, if the server uses one
```

## Using Kafka for Pub/Sub

The runtime's own pub/sub (instance events, outbox, inbox) runs on Redis by default. Set
`global.dapr.pubsub.type: "kafka"` to move it to Kafka:

```yaml
global:
  dapr:
    pubsub:
      type: "kafka"                       # "redis" (default) or "kafka"; anything else fails the render
  externalKafka:
    endpoint: "kafka-1:9093,kafka-2:9093" # -> brokers
    auth:
      useSecretEngine: true               # read saslUsername / saslPassword from the secret store
      secret:
        name: vnext-secret
        usernameKey: kafka-username
        passwordKey: kafka-password
    metadata:                             # extra pubsub.kafka metadata, per host
      orchestrator:
        - { name: consumerID, value: "vnext.core.production.orchestrator" }
        - { name: saslMechanism, value: "SHA-512" }
      execution:
        - { name: consumerID, value: "vnext.core.production.execution" }
      inbox:
        - { name: consumerID, value: "vnext.core.production.worker-inbox" }
      outbox:
        - { name: consumerID, value: "vnext.core.production.worker-outbox" }
```

- The chart renders four `pubsub.kafka` components, `<fullname>-pubsub-orchestrator`, `-execution`,
  `-worker-inbox` and `-worker-outbox`, each scoped to its own host's sidecar, and points that host's
  `DAPR_PUBSUB_STORE_NAME` at it. The orchestrator's broadcast store (`<fullname>-pubsub-broadcast`)
  stays on Redis.
- `brokers`, `authType` (always `password`, i.e. SASL), `saslUsername` and `saslPassword` come from
  `endpoint` and `auth`; listing them under `metadata` fails the render. Any other Dapr Kafka metadata
  (`saslMechanism`, `disableTls`, `caCert`, `clientID` …) goes under `metadata.<host>` as `{name, value}`
  or `{name, secretKeyRef}`. Names are case-sensitive, and an entry whose value is `""` is skipped.
- **Topics and consumer groups.** From runtime 0.0.100 every runtime topic is
  `vnext.{appDomain}.{environment}.{event}.v{n}` (`{environment}` = `ASPNETCORE_ENVIRONMENT` lower-cased),
  and the broker grants each domain's user `vnext.{appDomain}.*` on topics and consumer groups. The
  chart sets neither `consumerID` nor `consumerGroup`; the deployment pipeline supplies them per host.
  The group each host joins must sit inside that prefix and differ per host. When `consumerGroup` is
  set it wins and Dapr ignores `consumerID`. Left unset, Dapr uses the host's app-id
  (`vnext-core-app` …) as the group, which the ACL refuses.

## Using an External OpenTelemetry Collector

```yaml
global:
  telemetry:
    enabled: true
    external:
      enabled: true
      endpoint: "http://otel-collector.observability.svc:4317"

opentelemetry-collector:
  enabled: false              # disable bundled collector
```

## Ingress Configuration

Enable ingress to expose services externally:

```yaml
orchestrator:
  ingress:
    enabled: true
    className: "nginx"
    annotations:
      cert-manager.io/cluster-issuer: letsencrypt-prod
    hosts:
      - host: orchestrator.example.com
        paths:
          - path: /
            pathType: Prefix
    tls:
      - secretName: orchestrator-tls
        hosts:
          - orchestrator.example.com
```

The initializer service also supports its own ingress:

```yaml
orchestrator:
  initializer:
    ingress:
      enabled: true
      className: "nginx"
      hosts:
        - host: initializer.example.com
          paths:
            - path: /
              pathType: Prefix
```

## Autoscaling

Enable Horizontal Pod Autoscaler (HPA) for core services:

```yaml
orchestrator:
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 10
    targetCPUUtilizationPercentage: 80
    targetMemoryUtilizationPercentage: 80
```

The same structure applies to `execution`, `worker-inbox`, and `worker-outbox`.

**`replicaCount` is ignored while autoscaling is enabled.** Each Deployment omits
`replicas` entirely in that case, so the HPA owns the scale and `helm upgrade` will not
reset it. `minReplicas` therefore *is* your floor — setting both `replicaCount: 10` and
`autoscaling.minReplicas: 5` gives you a floor of 5, not 10.

HPA also needs resource **requests** to be present to compute utilisation; with
`resources`, `global.resources.default` and `resourcesFallback` all empty, no `resources`
block is rendered and CPU-based autoscaling silently cannot work.

Ready-made replica and resource sets for both cases are in
[SIZING_PROFILES.md](SIZING_PROFILES.md).

## Security

### mTLS

Dapr mTLS is enabled by default for service-to-service communication:

```yaml
dapr:
  global:
    mtls:
      enabled: true
      workloadCertTTL: 24h
      allowedClockSkew: 15m
```

### Container Security Context

Default security context applied to all containers:

```yaml
global:
  securityContext:
    capabilities:
      drop:
        - ALL
    readOnlyRootFilesystem: true
    runAsNonRoot: false
```

### Service Account

```yaml
serviceAccount:
  create: true
  automount: true
  annotations: {}
```

### Production Checklist

- [ ] Set `ASPNETCORE_ENVIRONMENT` to `"Production"` (default: `"Development"`)
- [ ] Set `Logging__LogLevel__Default` to `"Information"` or higher (default: `"Debug"`)
- [ ] Change all default passwords (PostgreSQL, Redis, pgAdmin, OpenObserve)
- [ ] Ensure Dapr mTLS is enabled
- [ ] Configure TLS/HTTPS for ingress
- [ ] Set `runAsNonRoot: true` where possible
- [ ] Use Vault for all sensitive configuration
- [ ] Disable development tools (`pgAdmin`, `redisInsight`, `mockoon`, `openobserve`)
- [ ] Apply a sizing profile: `-f profiles/values-{low,normal,high}.yaml` — the chart's own defaults are nonprod-sized ([SIZING_PROFILES.md](SIZING_PROFILES.md))
- [ ] Set `redis-sentinel.replicaCount: 3` **and** `redis-sentinel.sentinel.quorum: 2` — a single node cannot fail over
- [ ] Check the Redis connection budget — a per-host sum, since each sidecar loads only the components it is scoped to ([SIZING_PROFILES.md](SIZING_PROFILES.md))
- [ ] Give `daprd` resources via `podAnnotations` — a BestEffort sidecar is a known latency source
- [ ] Manage PostgreSQL password via `existingSecret`

## Monitoring and Health Checks

### Health Endpoints

| Service       | Liveness  | Readiness |
| ------------- | --------- | --------- |
| Orchestrator  | `/live`   | `/ready`  |
| Execution     | `/live`   | `/ready`  |
| Worker-Inbox  | `/health` | `/health` |
| Worker-Outbox | `/health` | `/health` |

### Useful Commands

```bash
# Check pod status
kubectl get pods -n vnext

# View orchestrator logs
kubectl logs -n vnext -l app.kubernetes.io/component=orchestrator -f

# View execution logs
kubectl logs -n vnext -l app.kubernetes.io/component=execution -f

# Check all resources
kubectl get all -n vnext

# View Dapr components
kubectl get components -n vnext

# Check resource usage
kubectl top pods -n vnext
```

### Accessing Services via Port-Forward

```bash
# Orchestrator
kubectl port-forward -n vnext svc/<release>-orchestrator 5000:5000

# Grafana
kubectl port-forward -n vnext svc/<release>-grafana 3000:80

# Prometheus
kubectl port-forward -n vnext svc/<release>-kube-prometheus-stack-prometheus 9090:9090

# Vault
kubectl port-forward -n vnext svc/<release>-vault 8200:8200

# Dapr Dashboard
kubectl port-forward -n vnext svc/dapr-dashboard 8080:8080

# pgAdmin
kubectl port-forward -n vnext svc/<release>-pgadmin 8080:80

# RedisInsight
kubectl port-forward -n vnext svc/<release>-redisinsight 8001:8001

# OpenObserve
kubectl port-forward -n vnext svc/<release>-openobserve 5080:5080
```

## Troubleshooting

### Pods Not Starting

```bash
kubectl describe pod <pod-name> -n vnext
kubectl logs <pod-name> -n vnext --all-containers
```

### Database Connection Issues

```bash
kubectl exec -n vnext -it <postgres-pod> -- psql -U admin -d vNext_WorkflowDb
```

### Redis Connection Issues

```bash
kubectl exec -n vnext -it <redis-pod> -- redis-cli ping
```

### Dapr Sidecar Issues

```bash
kubectl logs <pod-name> -c daprd -n vnext
kubectl get components,configurations -n vnext
```

### Resource Constraints

```bash
kubectl describe pod <pod-name> -n vnext | grep -i "insufficient\|exceed"
kubectl get events -n vnext --sort-by='.lastTimestamp' | tail -20
```

### Vault Connection Issues

```bash
# Check Vault status
kubectl exec -n vnext -it <vault-pod> -- vault status

# View Vault logs
kubectl logs -n vnext -l app.kubernetes.io/name=vault
```

## Upgrade and Rollback

### Upgrade

```bash
# Update dependencies
helm dependency update

# Upgrade the release
helm upgrade vnext . -n vnext --timeout 20m -f my-values.yaml

# View upgrade history
helm history vnext -n vnext
```

### Upgrading to chart 1.0.123 (runtime 0.0.100)

- Runtime topic names change to `vnext.{appDomain}.{environment}.*`. Messages left on the old topics are
  not consumed, and outbox rows written before the upgrade keep the old topic name: **drain the outbox
  before rolling out**. Under Kafka, see [Using Kafka for Pub/Sub](#using-kafka-for-pubsub).
- The Orchestration → Execution gRPC transport was removed from the runtime. `execution.grpcPort`,
  `Kestrel__GrpcPort` and `orchestrator.appEnvConfig.ExecutionApi__Transport` are gone; an override that
  still sets them has no effect. `execution.dapr.protocol` must stay `"http"`.

### Rollback

```bash
# Rollback to previous revision
helm rollback vnext -n vnext

# Rollback to a specific revision
helm rollback vnext 2 -n vnext
```

## Uninstallation

```bash
# Uninstall the release (all resources will be deleted)
helm uninstall vnext -n vnext

# Delete PVCs if you want to remove persistent data
kubectl delete pvc --all -n vnext

# Optionally delete the namespace
kubectl delete namespace vnext
```

> **Warning:** Uninstallation will delete all deployed resources. PVCs are not deleted automatically; remove them manually if you want to clean up persistent data.

## Parameters Reference

### Global Parameters

| Parameter | Description | Default |
|---|---|---|
| `global.appDomain` | Domain for Dapr app IDs and service discovery | `"core"` |
| `global.imagePullPolicy` | Default image pull policy | `IfNotPresent` |
| `global.imagePullSecrets` | Image pull secrets | `[]` |
| `global.externalVault.enabled` | Use an external Vault | `false` |
| `global.externalVault.address` | External Vault address | `""` |
| `global.externalVault.secretEngineName` | Vault secret engine name | `""` |
| `global.externalVault.vaultToken` | Vault access token | `""` |
| `global.dotnetEnv.ASPNETCORE_ENVIRONMENT` | .NET environment setting | `"Development"` |
| `global.dapr.enabled` | Enable Dapr globally | `true` |
| `global.dapr.protocol` | Dapr communication protocol | `"http"` |
| `global.telemetry.enabled` | Enable telemetry | `true` |
| `global.telemetry.external.enabled` | Use external collector | `false` |
| `global.telemetry.external.endpoint` | External collector endpoint | `""` |
| `global.database.connectionString` | PostgreSQL connection string | `"Host=vnext-postgres-headless;..."` |
| `global.database.clickhouse.enabled` | ClickHouse integration | `false` |
| `global.externalRedis.endpoint` | External Redis endpoint | `""` |
| `global.nativeRedis.cacheProvider` / `lockProvider` | Runtime's own cache / locks: `redis` (native, runtime ≥ 0.0.108) or `dapr` (deprecated) | `"redis"` |
| `global.nativeRedis.sentinelMasterName` | Sentinel master the native connection asks for; keep equal to the Dapr components' `mymaster` | `"mymaster"` |
| `global.nativeRedis.username` | Redis ACL user for the native connection (empty = default user) | `""` |
| `global.nativeRedis.password` / `sentinelPassword` | Only when the component's `Vault__Enabled` is `"false"`; with Vault the runtime reads `redis-password` / `sentinel-password` from `workflow-secret` | `""` |
| `global.dapr.pubsub.type` | Broker for the runtime pub/sub: `redis` or `kafka` | `"redis"` |
| `global.externalKafka.endpoint` | Kafka brokers (comma-separated) | `""` |
| `global.externalKafka.auth.*` | SASL credentials, inline or from the secret store | – |
| `global.externalKafka.metadata.<host>` | Extra `pubsub.kafka` metadata per host (`orchestrator`, `execution`, `inbox`, `outbox`) | `[]` |
| `global.resources.default` | One-size override for every component. Empty by default so the per-component `resourcesFallback` applies; see [SIZING_PROFILES.md](SIZING_PROFILES.md) | `{}` |
| `global.dapr.redis.poolSize` | Shared Redis client pool per component; override per kind under `state`/`lock`/`pubsub` | `10` |
| `global.dapr.redis.pubsub.concurrency` | Bound on in-flight pub/sub handler invocations | `5` |
| `redis-sentinel.redis.network.maxClients` | Redis `maxclients` ceiling (`""` keeps Redis's own 10000) | `1000` |

### Service Parameters

| Parameter | Description | Default |
|---|---|---|
| `orchestrator.enabled` | Enable the orchestrator | `true` |
| `orchestrator.replicaCount` | Number of replicas | `1` |
| `orchestrator.image.repository` | Image repository | `ghcr.io/burgan-tech/vnext/orchestrator` |
| `orchestrator.image.tag` | Image tag (defaults to appVersion) | `""` |
| `orchestrator.dapr.enabled` | Enable Dapr sidecar | `true` |
| `orchestrator.dapr.appPort` | Application port | `"5000"` |
| `orchestrator.service.type` | Service type | `ClusterIP` |
| `orchestrator.service.port` | Service port | `5000` |
| `orchestrator.ingress.enabled` | Enable ingress | `false` |
| `orchestrator.autoscaling.enabled` | Enable HPA | `false` |
| `orchestrator.initializer.enabled` | Enable init job | `true` |
| `orchestrator.initializer.envConfig.VNEXT_COMPONENT_VERSION` | vNext component version | `"0.0.18"` |
| `execution.enabled` | Enable execution | `true` |
| `execution.notificationBinding.url` | Notification API URL | `""` |
| `worker-inbox.enabled` | Enable worker-inbox | `true` |
| `worker-outbox.enabled` | Enable worker-outbox | `true` |

### Infrastructure Parameters

| Parameter | Description | Default |
|---|---|---|
| `postgres.enabled` | Enable PostgreSQL | `true` |
| `postgres.auth.username` | Database username | `"admin"` |
| `postgres.auth.password` | Database password | `"admin"` |
| `postgres.auth.database` | Database name | `"vNext_WorkflowDb"` |
| `postgres.persistence.enabled` | Enable persistence | `true` |
| `postgres.persistence.size` | Volume size | `8Gi` |
| `redis-sentinel.enabled` | Enable Redis Sentinel | `true` |
| `redis-sentinel.replicaCount` | Number of replicas | `1` |
| `redis-sentinel.redis.password` | Redis password | `""` |
| `redis-sentinel.redis.persistence.size` | Volume size | `8Gi` |
| `vault.enabled` | Enable Vault | `true` |
| `dapr.enabled` | Enable Dapr | `true` |
| `dapr.global.ha.enabled` | High availability | `false` |
| `dapr.global.mtls.enabled` | mTLS | `true` |

### Observability Parameters

| Parameter | Description | Default |
|---|---|---|
| `opentelemetry-collector.enabled` | Enable OTel Collector | `true` |
| `kube-prometheus-stack.enabled` | Enable Prometheus + Grafana | `true` |
| `dapr-dashboard.enabled` | Enable Dapr Dashboard | `true` |

### Development Tools Parameters

| Parameter | Description | Default |
|---|---|---|
| `pgAdmin.enabled` | Enable pgAdmin | `false` |
| `pgAdmin.auth.email` | pgAdmin email | `"admin@example.com"` |
| `pgAdmin.auth.password` | pgAdmin password | `"admin"` |
| `redisInsight.enabled` | Enable RedisInsight | `false` |
| `mockoon.enabled` | Enable Mockoon | `false` |
| `mockoon.service.port` | Mockoon port | `3001` |
| `openobserve.enabled` | Enable OpenObserve | `false` |
| `openobserve.auth.username` | OpenObserve username | `"admin@example.com"` |
| `openobserve.auth.password` | OpenObserve password | `"admin"` |

## Support

- **Maintainer:** Mustafa Fidan
- **Email:** [mrmustafafidan@gmail.com](mailto:mrmustafafidan@gmail.com)
- **Issues:** [https://github.com/burgan-tech/vnext-helm-charts/issues](https://github.com/burgan-tech/vnext-helm-charts/issues)
