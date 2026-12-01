# vNext Workflow Orchestration Platform - Helm Chart

Kubernetes üzerinde vNext mikro servis tabanlı iş akışı orkestrasyon sistemini dağıtmak için kapsamlı bir Helm chart. Yerleşik gözlemlenebilirlik, servis mesh (Dapr), gizli bilgi yönetimi (Vault) ve yüksek erişilebilirlik özellikleri içerir.

## İçindekiler

- [Mimari Genel Bakış](#mimari-genel-bakış)
- [Ön Gereksinimler](#ön-gereksinimler)
- [Hızlı Başlangıç](#hızlı-başlangıç)
- [Kurulum](#kurulum)
- [Yapılandırma](#yapılandırma)
  - [Global Yapılandırma](#global-yapılandırma)
  - [Çekirdek Servisler](#çekirdek-servisler)
  - [Altyapı Bileşenleri](#altyapı-bileşenleri)
  - [Gözlemlenebilirlik Bileşenleri](#gözlemlenebilirlik-bileşenleri)
  - [Geliştirme Araçları](#geliştirme-araçları)
- [Harici Vault Kullanımı](#harici-vault-kullanımı)
- [Harici Redis Kullanımı](#harici-redis-kullanımı)
- [Pub/Sub için Kafka Kullanımı](#pubsub-için-kafka-kullanımı)
- [Harici OpenTelemetry Collector Kullanımı](#harici-opentelemetry-collector-kullanımı)
- [Ingress Yapılandırması](#ingress-yapılandırması)
- [Otomatik Ölçeklendirme](#otomatik-ölçeklendirme)
- [Güvenlik](#güvenlik)
- [İzleme ve Sağlık Kontrolleri](#izleme-ve-sağlık-kontrolleri)
- [Sorun Giderme](#sorun-giderme)
- [Güncelleme ve Geri Alma](#güncelleme-ve-geri-alma)
- [Kaldırma](#kaldırma)
- [Parametreler Referansı](#parametreler-referansı)

## Mimari Genel Bakış

vNext platformu aşağıdaki çekirdek bileşenlerden oluşur:

| Bileşen           | Açıklama                                                               |
| ----------------- | ---------------------------------------------------------------------- |
| **Orchestrator**  | İş akışı yürütmesini yöneten ana orkestrasyon motoru                   |
| **Execution**     | İş akışı görevlerini işleyen yürütme motoru                            |
| **Worker-Inbox**  | Orchestrator'dan mesaj alan servis                                     |
| **Worker-Outbox** | Orchestrator'a mesaj gönderen servis                                   |
| **Initializer**   | Veritabanı migrasyonlarını ve başlangıç ayarlarını çalıştıran init job |

Altyapı ve destekleyici servisler:

| Bileşen                     | Açıklama                                                                    |
| --------------------------- | --------------------------------------------------------------------------- |
| **Dapr**                    | Servis mesh, pub/sub, state management için dağıtık uygulama çalışma zamanı |
| **Redis Sentinel**          | Önbellek ve state yönetimi için yüksek erişilebilir Redis                   |
| **PostgreSQL**              | Ana ilişkisel veritabanı                                                    |
| **HashiCorp Vault**         | Gizli bilgi yönetimi                                                        |
| **OpenTelemetry Collector** | Telemetri verisi toplama ve dışa aktarma                                    |
| **Prometheus + Grafana**    | Metrik toplama ve görselleştirme                                            |

### Dağıtım Akışı

1. Vault initializer job'ı Vault'u yapılandırır (secret engine, policy vb.)
2. PostgreSQL ve Redis Sentinel hazırlanır
3. Init job veritabanı migrasyonlarını çalıştırır
4. Çekirdek servisler Dapr sidecar'ları ile başlar
5. Gözlemlenebilirlik bileşenleri metrik ve trace verisi toplar

## Ön Gereksinimler

- Kubernetes cluster v1.24+
- Helm v3.10+
- Hedef cluster için yapılandırılmış `kubectl`
- Yeterli cluster kaynakları (minimum 4 CPU, 8 GB RAM önerilir)
- Kalıcı diskler için bir StorageClass provisioner (persistence etkinse)

## Hızlı Başlangıç

```bash
# Chart bağımlılıklarını indir
helm dependency build

# Varsayılan değerlerle kur
helm install vnext . -n vnext --create-namespace --timeout 20m

# Tüm pod'ların hazır olmasını bekle
kubectl wait --for=condition=ready pod -n vnext --all --timeout=300s

# Dağıtım durumunu kontrol et
helm status vnext -n vnext
```

## Kurulum

### 1. Repository'yi Klonla

```bash
git clone https://github.com/burgan-tech/vnext-helm-charts.git
cd vnext-helm-charts
```

### 2. Bağımlılıkları İndir

```bash
helm dependency build
```

### 3. Değerleri Özelleştir

Ortamınıza özel bir values dosyası oluşturun:

```bash
cp values.yaml my-values.yaml
```

`my-values.yaml` dosyasını ortamınıza uygun şekilde düzenleyin.

### 4. Chart'ı Kur

```bash
helm install vnext . \
  -n vnext \
  --create-namespace \
  --timeout 20m \
  -f my-values.yaml
```

### 5. Kurulumu Doğrula

```bash
kubectl get pods -n vnext
kubectl get svc -n vnext
helm status vnext -n vnext
```

## Yapılandırma

### Global Yapılandırma

Global ayarlar `global` anahtarı altında tüm bileşenler tarafından paylaşılır.

#### Uygulama Domain'i

```yaml
global:
  appDomain: "core"
```

`appDomain` değeri Dapr uygulama kimliklerini ve servis keşfini oluşturmak için kullanılır. Her dağıtımın benzersiz bir `appDomain` değerine sahip olması gerekir (örn. `"banking"`, `"contract"`, `"core"`).

#### Image Pull Yapılandırması

```yaml
global:
  imagePullPolicy: IfNotPresent
  imagePullSecrets:
    - name: regcred
```

#### .NET Çalışma Zamanı Ayarları

Tüm .NET servislerine uygulanan ortak ortam değişkenleri:

```yaml
global:
  dotnetEnv:
    DOTNET_NUGET_SIGNATURE_VERIFICATION: "false"
    DOTNET_USE_POLLING_FILE_WATCHER: "0"
    DOTNET_RUNNING_IN_CONTAINER: "true"
    DOTNET_SYSTEM_GLOBALIZATION_INVARIANT: "1"
    ASPNETCORE_ENVIRONMENT: "Development"
```

> **Not:** Üretim ortamı için `ASPNETCORE_ENVIRONMENT` değerini `"Production"` olarak ayarlayın.

#### Veritabanı Yapılandırması

```yaml
global:
  database:
    connectionString: "Host=vnext-postgres-headless;Port=5432;Database=vNext_WorkflowDb;Username=vnext;Password=changeme;"
    clickhouse:
      enabled: false
      connectionString: ""
```

> **Not:** Vault etkinken (`Vault__Enabled: "true"`), bağlantı dizeleri ConfigMap yerine Vault secret'larından alınır.

**ClickHouse Entegrasyonu:** İş akışı analitiği için isteğe bağlı ClickHouse desteği mevcuttur. ClickHouse bu chart'a dahil değildir; ayrı olarak dağıtılmalı ve bağlantı bilgisi burada yapılandırılmalıdır.

```yaml
global:
  database:
    clickhouse:
      enabled: true
      connectionString: "Host=clickhouse.analytics.svc;Port=8123;Database=workflow_analytics;Username=default;Password=your-password;"
```

#### Dapr Yapılandırması

Dapr servis mesh entegrasyonu için global ayarlar:

```yaml
global:
  dapr:
    enabled: true
    protocol: "http"
    placementHost: "dapr-placement:50005"
    httpPort: "42110"
    grpcPort: "42111"
```

#### Dapr Resiliency (Dayanıklılık)

Chart, kutudan çıktığı gibi iki Dapr `Resiliency` politikasıyla gelir (otomatik oluşturulur, yapılandırma gerektirmez). Her biri, servisler arası çağrılarda zaman aşımlarının üst üste binmesi yerine devreyi hızlıca açan bir circuit breaker kurar ve tek bir sidecar'a scope'lanır:

| Resiliency | Scope (sidecar) | Korunan çağrı | App ID deseni |
|------------|-----------------|---------------|---------------|
| `vnext-orchestration-resiliency` | Orchestrator | Orchestration → Execution task çağrısı | `vnext-<appDomain>-app` → `vnext-<appDomain>-execution-app` |
| `vnext-inbox-resiliency` | Worker-Inbox | Inbox → Orchestration yönlendirmeleri | `vnext-<appDomain>-worker-inbox-app` → `vnext-<appDomain>-app` |

İkisi de `invocationBreaker` kullanır: 5 ardışık hata devreyi 30 saniye açar, ardından tek bir prob isteği devrenin kapanıp kapanmayacağına karar verir. Bilinçli olarak retry veya timeout politikası uygulanmaz — retry/timeout sorumluluğu uygulama katmanında kalır. App ID'ler `global.appDomain` değerinden türetilir.

#### Olay Tabanlı Pub/Sub ve Subscription'lar

Olay tabanlı (event-driven) workflow'lar için değerler üzerinden ek Dapr pub/sub bileşenleri ve topic subscription'ları tanımlayabilirsiniz. İkisi de **orchestrator (`vnext-<appDomain>-app`) sidecar'ına scope'lanmış** Dapr kaynakları olarak oluşturulur.

```yaml
global:
  # Pub/sub bileşenleri — `name` değeri Dapr bileşen adı olarak birebir kullanılır.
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

  # Subscription'lar (Dapr Subscription v2alpha1). `pubsubname`, pubsubComponents[].name ile eşleşmelidir.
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

Her iki liste de varsayılan olarak `[]`'dir (hiçbir kaynak oluşturulmaz). Bu, dinamik notification binding'leri için mevcut `global.notificationComponents` desenini takip eder.

#### Dapr Conversation Bileşenleri (AI/LLM)

Workflow'lar, workflow runtime'ındaki `DaprConversationTask` aracılığıyla Dapr'ın [Conversation](https://docs.dapr.io/developing-applications/building-blocks/conversation/) yapı taşını kullanarak LLM/AI sağlayıcılarını (OpenAI, Anthropic, AWS Bedrock vb.) çağırabilir. Sağlayıcıları değerler üzerinden tanımlarsınız; her giriş, **yalnızca execution (`vnext-<appDomain>-execution-app`) sidecar'ına scope'lanmış** bir Dapr Component olarak oluşturulur, çünkü conversation task'ı Execution API içinde çalışır. Böylece sağlayıcı API anahtarları diğer sidecar'lara açılmaz.

```yaml
global:
  # Conversation bileşenleri — `name`, bir workflow'un DaprConversationTask'ının `componentName`
  # ile referans verdiği değerdir. API anahtarlarını inline value yerine secretKeyRef ile verin.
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

Liste varsayılan olarak `[]`'dir (hiçbir kaynak oluşturulmaz). Dapr 1.15+ gerektirir (paketlenmiş Dapr subchart bunu karşılar). `spec.metadata` ve `auth` birebir aktarılır; bu nedenle sağlayıcıya özgü tüm metadata ve `secretKeyRef` yapıları desteklenir.

#### Blob Depolama Bağlayıcıları (x-storage)

`x-storage` ile işaretlenmiş master-şema alanları, dosya içeriğini Dapr output binding'leri üzerinden bir nesne deposuna taşıyabilir. Bağlayıcıları `global.blobStorageComponents` altında tanımlayın; her kayıt yalnızca **orchestrator (`vnext-<appDomain>-app`) sidecar'ına** kapsamlı bir Dapr Component üretir, çünkü dosya nesnelerini yazan ve okuyan tek host odur. `name` değeri, bir şemanın `x-storage.binding` alanında referans verdiği addır. Kimlik bilgileri satır içi değer olarak değil, `secretKeyRef` ile verilmelidir.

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

Liste varsayılan olarak `[]`'dir (hiçbir kaynak oluşturulmaz).

Kurum içi S3 uyumlu bir depoda (MinIO, bankanın S3 ucu) `metadata`'ya `endpoint` ve `forcePathStyle: "true"` da eklenmelidir.

Binding'lerle birlikte verilen runtime ayarları (`orchestrator.appEnvConfig` altında):

```yaml
orchestrator:
  appEnvConfig:
    # Saklı bir handle'a yalnız component'i akışın kendi master şemasında tanımlıysa ya da burada
    # listelenmişse güvenilir. Handle'ı akışlar arasında taşınabilecek her blob binding'ini listeleyin
    # (farklı binding tanımlayan akışa handle kopyalayan SubFlow girdi/çıktı eşlemeleri).
    FileStorage__AllowedBindings__0: "vnext-blob-s3"
    # Her nesne anahtarının öneki; paylaşılan bir kovada runtime nesnelerini ayırır. İlk yazımdan sonra
    # değiştirilmemelidir.
    FileStorage__KeyPrefix: "vnext-runtime/"
```

`AllowedBindings` boşsa (varsayılan) bir akış yalnız kendi master şemasının tanımladığı binding'lerin handle'larını taşıyıp okuyabilir; farklı binding'li bir akıştan kopyalanan handle yazmada 400 (`Instance:100048`), okumada 404 alır.

#### Telemetri Yapılandırması

```yaml
global:
  telemetry:
    enabled: true
    protocol: "grpc"
    external:
      enabled: false
      endpoint: ""
```

#### Varsayılan Kaynak Limitleri

`global.resources.default` **bilinçli olarak boştur**. Boyutlandırma şu sırayla boş olmayan
ilk kaynağa göre çözülür: `<component>.resources` → `global.resources.default` → chart'ın
ölçülmüş `<component>.resourcesFallback` değerleri. Buraya değer yazmak bileşen bazlı
ölçülmüş fallback'leri kalıcı gölgeler: Helm map-merge boş olmayan varsayılanı temizleyemez.

```yaml
global:
  resources:
    default: {}
```

`global.resources.default` yalnızca her bileşen için **tek** bir boyut istediğinizde
kullanılır ve bu genellikle doğru değildir: orchestrator'ın ölçülmüş RSS'i ~530Mi, outbox
worker'ın ~115Mi'dir. Tek bir değer worker'lara ~4 kat fazla ayırırken orchestrator'ı
kullandığından az istekte bırakır.

Bunun yerine boyutlandırma profili kullanın — bkz.
[SIZING_PROFILES.md](SIZING_PROFILES.md). Chart varsayılanları nonprod ölçeğindedir;
production kurulumları `-f profiles/values-{low,normal,high}.yaml` geçirir. Öncelik
kurallarının tamamı [RESOURCE_TUNING.md](RESOURCE_TUNING.md) içindedir.

#### Varsayılan Sağlık Probe Ayarları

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

#### Güvenlik Bağlamı

```yaml
global:
  securityContext:
    capabilities:
      drop:
        - ALL
    readOnlyRootFilesystem: true
    runAsNonRoot: false
```

### Çekirdek Servisler

#### Orchestrator

Ana iş akışı orkestrasyon motoru:

```yaml
orchestrator:
  enabled: true
  replicaCount: 1
  image:
    repository: ghcr.io/burgan-tech/vnext/orchestrator
    tag: ""          # varsayılan olarak appVersion kullanılır
    pullPolicy: ""   # boşsa global.imagePullPolicy kullanılır
  dapr:
    enabled: true
    appId: ""        # otomatik oluşturulur: vnext-<appDomain>-app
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

Orchestrator'ın alt bileşeni olarak çalışan, veritabanı migrasyonları ve başlangıç ayarlarını yapan init job:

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

İş akışı görevlerini işleyen yürütme motoru. Bildirim API'si ile entegrasyon desteği sunar:

```yaml
execution:
  enabled: true
  replicaCount: 1
  image:
    repository: ghcr.io/burgan-tech/vnext/execution
    tag: ""
    pullPolicy: ""
  notificationBinding:
    url: ""          # bildirim API endpoint'i (örn. "http://mockoon:3001/api/notification/send")
  dapr:
    enabled: true
    appId: ""
    appPort: "5000"
  appEnvConfig:
    Vault__Enabled: "true"
    Logging__LogLevel__Default: "Debug"
```

#### Worker-Inbox

Orchestrator'dan mesaj alan servis:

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

Orchestrator'a mesaj gönderen servis:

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

#### Python Runtime (isteğe bağlı)

PythonTask (task tipi `23`) için domain'in kendi Python handler'larını çalıştırır. Orchestrator onu
Dapr service invocation ile doğrudan çağırır (`POST v1/invoke`, contract sürümü 1); hiçbir vNext
servisi Python taşımaz. Varsayılan olarak kapalıdır — Python task'ı olmayan bir domain ek bir şey
deploy etmez.

```yaml
pythonRuntime:
  enabled: true
  image:
    # DOMAIN'in image'ı: FROM ghcr.io/burgan-tech/vnext/python-runtime:<sürüm> üzerine
    # handler'lar ve sabitlenmiş requirement'lar. Zorunlu; appVersion varsayılanı yoktur.
    repository: registry.example.com/core/python-runtime
    tag: "1.4.0"
  replicaCount: 1
  config:
    handlersPackage: handlers
    maxWorkers: 4
  networkPolicy:
    enabled: true      # yalnızca bu release'in orchestrator pod'larından ingress
```

Açıldığında orchestrator'a runtime'ın app-id'si `Workflow__PythonRuntime__AppId` olarak verilir
(`vnext-<appDomain>-python-runtime-app` ya da `pythonRuntime.dapr.appId`). Kapalıyken her Python task'ı
503 ile düşer. Pod UID 65532 ile, salt-okunur kök dosya sistemi, yazılabilir `/tmp` (`tmpSizeLimit`),
service-account token'ı olmadan ve `/v1/health` probe'larıyla çalışır. Image repository'si ya da
tag/digest'i eksikse render başarısız olur. Handler yazımı ve contract: vnext reposunda
`docs/runtime/python-task.md`.

#### Özel Ortam Değişkenleri

Tüm servisler `extraEnvConfig` ile özel ortam değişkenleri eklemeyi destekler:

```yaml
orchestrator:
  extraEnvConfig:
    MY_CUSTOM_VAR: "value"
    ANOTHER_VAR: "another-value"
```

### Altyapı Bileşenleri

#### PostgreSQL

Chart'a dahil olan PostgreSQL veritabanı:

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
    existingSecret: ""       # mevcut secret kullanmak için
  persistence:
    enabled: true
    size: 8Gi
    storageClass: ""
    accessModes:
      - ReadWriteOnce
```

##### PostgreSQL Performans Ayarları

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

##### PostgreSQL Metrik Exporter

```yaml
postgres:
  metrics:
    image:
      registry: quay.io
      repository: prometheuscommunity/postgres-exporter
      tag: "v0.18.1"
```

#### Redis Sentinel

Yüksek erişilebilir Redis cluster:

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

##### Redis Güvenlik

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

##### Redis Kaynak Limitleri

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

Dağıtık uygulama çalışma zamanı yapılandırması:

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

##### Dapr Alt Bileşenleri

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
        ttl: 8760h             # 1 yıl
      issuer:
        ttl: 2160h             # 90 gün
```

### Gözlemlenebilirlik Bileşenleri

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

> **Not:** Collector yapılandırması chart tarafından oluşturulan ConfigMap üzerinden sağlanır (`opentelemetry-collector-config`).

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

Prometheus ek scrape yapılandırması chart tarafından bir secret olarak oluşturulur. Grafana dashboard'ları sidecar aracılığıyla tüm namespace'lerden otomatik olarak keşfedilir.

#### Dapr Dashboard

```yaml
dapr-dashboard:
  enabled: true
```

### Geliştirme Araçları

Geliştirme sürecinde faydalı olan isteğe bağlı araçlardır. **Üretim ortamında devre dışı bırakılmalıdır.**

#### pgAdmin

PostgreSQL yönetim aracı:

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

Redis izleme ve yönetim aracı:

```yaml
redisInsight:
  enabled: false
```

#### Mockoon (API Mocklama)

Geliştirme ve test için hafif API mocklama sunucusu:

```yaml
mockoon:
  enabled: false
  service:
    port: 3001
```

#### OpenObserve

Açık kaynaklı gözlemlenebilirlik platformu:

```yaml
openobserve:
  enabled: false
  auth:
    username: "admin@example.com"
    password: "admin"
```

## Harici Vault Kullanımı

Yerleşik Vault yerine mevcut bir Vault sunucusuna bağlanmak için:

```yaml
global:
  externalVault:
    enabled: true
    address: "https://vault.example.com:8200"
    secretEngineName: ""      # boş bırakılırsa otomatik oluşturulur (vnext-<appDomain>-engine)
    vaultToken: "your-token"

vault:
  enabled: false              # yerleşik Vault'u devre dışı bırak
```

## Harici Redis Kullanımı

Mevcut bir Redis sunucusuna bağlanmak için:

```yaml
global:
  externalRedis:
    endpoint: "redis.example.com:6379"

redis-sentinel:
  enabled: false              # yerleşik Redis'i devre dışı bırak
```

### Runtime'ın kendi cache ve lock'ları için native Redis (runtime ≥ 0.0.108)

Orchestrator ve db-migrator, runtime'ın kendi cache ve lock'ları için (component cache, function
cache'leri, status/transition/resource lock'ları, şema migration lock'u) Redis'e doğrudan bağlanır. Chart
bağlantıyı, Dapr bileşenlerinin kullandığı Redis'ten türetip bu iki bileşenin ConfigMap'ine yazar:
Sentinel modu, sentinel listesi olarak `vnext.redisEndpoint` (bundled `redis-sentinel` ya da
`global.externalRedis.endpoint`), master olarak `global.nativeRedis.sentinelMasterName`. Şifreler
Vault'tan gelir: runtime, `workflow-secret` içindeki `redis-password` / `sentinel-password` anahtarlarını
(Dapr bileşenlerinin zaten kullandığı anahtarlar) okur; yeni bir secret gerekmez. Domain'e açık cache'ler
(State Store task, CacheAside task, function `cache` blokları) Dapr state bileşeninde kalır; bu bileşen
kurulu kalmalıdır.

```yaml
global:
  nativeRedis:
    cacheProvider: "redis"      # "dapr" = deprecated kaçış yolu, her host'ta aynı değer
    lockProvider: "redis"
    sentinelMasterName: "mymaster"
    username: ""                # sunucu ACL kullanıcısı kullanıyorsa
```

## Pub/Sub için Kafka Kullanımı

Runtime'ın kendi pub/sub'ı (instance event'leri, outbox, inbox) varsayılan olarak Redis üzerinde çalışır.
Kafka'ya geçmek için `global.dapr.pubsub.type: "kafka"` verilir:

```yaml
global:
  dapr:
    pubsub:
      type: "kafka"                       # "redis" (varsayılan) veya "kafka"; başka değer render'ı durdurur
  externalKafka:
    endpoint: "kafka-1:9093,kafka-2:9093" # -> brokers
    auth:
      useSecretEngine: true               # saslUsername / saslPassword secret store'dan okunur
      secret:
        name: vnext-secret
        usernameKey: kafka-username
        passwordKey: kafka-password
    metadata:                             # host başına ek pubsub.kafka metadata'sı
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

- Chart dört `pubsub.kafka` component'i üretir: `<fullname>-pubsub-orchestrator`, `-execution`,
  `-worker-inbox` ve `-worker-outbox`. Her biri yalnız kendi host'unun sidecar'ına scope'lanır ve o
  host'un `DAPR_PUBSUB_STORE_NAME` değeri bu component'i gösterir. Orchestrator'ın broadcast store'u
  (`<fullname>-pubsub-broadcast`) Redis'te kalır.
- `brokers`, `authType` (her zaman `password`, yani SASL), `saslUsername` ve `saslPassword` değerleri
  `endpoint` ve `auth` alanlarından gelir; `metadata` altında yazılırlarsa render hata verir. Diğer Dapr
  Kafka metadata'sı (`saslMechanism`, `disableTls`, `caCert`, `clientID` …) `metadata.<host>` altında
  `{name, value}` veya `{name, secretKeyRef}` olarak verilir. İsimler büyük-küçük harf duyarlıdır;
  değeri `""` olan girdi atlanır.
- **Topic'ler ve consumer group'lar.** Runtime 0.0.100'den itibaren tüm runtime topic'leri
  `vnext.{appDomain}.{environment}.{event}.v{n}` biçimindedir (`{environment}` = küçük harfli
  `ASPNETCORE_ENVIRONMENT`). Broker her domain kullanıcısına topic ve consumer group'larda
  `vnext.{appDomain}.*` yetkisi verir. Chart `consumerID` ve `consumerGroup` set etmez; değerleri deployment
  pipeline'ı her host için verir. Her host'un katıldığı group bu prefix içinde olmalı ve host'lar arasında
  farklı olmalıdır. `consumerGroup` verilirse önceliklidir; Dapr `consumerID`'yi yok sayar. Hiçbiri
  verilmezse Dapr host'un app-id'sini (`vnext-core-app` …) group olarak kullanır ve ACL bunu reddeder.

## Harici OpenTelemetry Collector Kullanımı

```yaml
global:
  telemetry:
    enabled: true
    external:
      enabled: true
      endpoint: "http://otel-collector.observability.svc:4317"

opentelemetry-collector:
  enabled: false              # yerleşik collector'ı devre dışı bırak
```

## Ingress Yapılandırması

Servisleri dışarıya açmak için ingress'i etkinleştirin:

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

Initializer servisi için de ayrı ingress yapılandırması mevcuttur:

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

## Otomatik Ölçeklendirme

Çekirdek servisler için Horizontal Pod Autoscaler (HPA) etkinleştirme:

```yaml
orchestrator:
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 10
    targetCPUUtilizationPercentage: 80
    targetMemoryUtilizationPercentage: 80
```

Aynı yapı `execution`, `worker-inbox` ve `worker-outbox` servisleri için de geçerlidir.

**Autoscaling açıkken `replicaCount` yok sayılır.** Bu durumda her Deployment `replicas`
alanını tamamen atlar; ölçeği HPA yönetir ve `helm upgrade` bunu sıfırlamaz. Yani taban
değeriniz `minReplicas`'tır — hem `replicaCount: 10` hem `autoscaling.minReplicas: 5`
yazarsanız tabanınız 10 değil 5 olur.

HPA'nın kullanım oranını hesaplayabilmesi için kaynak **request**'lerinin bulunması da
gerekir; `resources`, `global.resources.default` ve `resourcesFallback` üçü de boşsa hiç
`resources` bloğu render edilmez ve CPU tabanlı ölçekleme sessizce çalışmaz.

Her iki durum için hazır replika ve kaynak setleri
[SIZING_PROFILES.md](SIZING_PROFILES.md) içindedir.

## Güvenlik

### mTLS

Servisler arası iletişim için Dapr mTLS varsayılan olarak etkindir:

```yaml
dapr:
  global:
    mtls:
      enabled: true
      workloadCertTTL: 24h
      allowedClockSkew: 15m
```

### Konteyner Güvenlik Bağlamı

Tüm konteynerlere uygulanan varsayılan güvenlik bağlamı:

```yaml
global:
  securityContext:
    capabilities:
      drop:
        - ALL
    readOnlyRootFilesystem: true
    runAsNonRoot: false
```

### Servis Hesabı

```yaml
serviceAccount:
  create: true
  automount: true
  annotations: {}
```

### Üretim Kontrol Listesi

- [ ] `ASPNETCORE_ENVIRONMENT` değerini `"Production"` olarak ayarlayın (varsayılan: `"Development"`)
- [ ] `Logging__LogLevel__Default` değerini `"Information"` veya üstü yapın (varsayılan: `"Debug"`)
- [ ] Tüm varsayılan şifreleri değiştirin (PostgreSQL, Redis, pgAdmin, OpenObserve)
- [ ] Dapr mTLS'nin etkin olduğundan emin olun
- [ ] Ingress için TLS/HTTPS yapılandırın
- [ ] Mümkün olan yerlerde `runAsNonRoot: true` ayarlayın
- [ ] Tüm hassas yapılandırmalar için Vault kullanın
- [ ] Geliştirme araçlarını devre dışı bırakın (`pgAdmin`, `redisInsight`, `mockoon`, `openobserve`)
- [ ] Bir boyutlandırma profili uygulayın: `-f profiles/values-{low,normal,high}.yaml` — chart varsayılanları nonprod ölçeğindedir ([SIZING_PROFILES.md](SIZING_PROFILES.md))
- [ ] `redis-sentinel.replicaCount: 3` **ve** `redis-sentinel.sentinel.quorum: 2` ayarlayın — tek düğüm failover yapamaz
- [ ] Redis bağlantı bütçesini kontrol edin — her sidecar yalnızca scope'landığı bileşenleri yüklediği için host bazlı toplamdır ([SIZING_PROFILES.md](SIZING_PROFILES.md))
- [ ] `daprd`'ye `podAnnotations` ile kaynak verin — BestEffort sidecar bilinen bir gecikme kaynağıdır
- [ ] PostgreSQL şifresini `existingSecret` üzerinden yönetin

## İzleme ve Sağlık Kontrolleri

### Sağlık Endpoint'leri

| Servis        | Liveness  | Readiness |
| ------------- | --------- | --------- |
| Orchestrator  | `/live`   | `/ready`  |
| Execution     | `/live`   | `/ready`  |
| Worker-Inbox  | `/health` | `/health` |
| Worker-Outbox | `/health` | `/health` |

### Faydalı Komutlar

```bash
# Pod durumunu kontrol et
kubectl get pods -n vnext

# Orchestrator loglarını görüntüle
kubectl logs -n vnext -l app.kubernetes.io/component=orchestrator -f

# Execution loglarını görüntüle
kubectl logs -n vnext -l app.kubernetes.io/component=execution -f

# Tüm kaynakları kontrol et
kubectl get all -n vnext

# Dapr bileşenlerini görüntüle
kubectl get components -n vnext

# Kaynak kullanımını kontrol et
kubectl top pods -n vnext
```

### Port-Forward ile Servislere Erişim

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

## Sorun Giderme

### Pod'lar Başlamıyor

```bash
kubectl describe pod <pod-adi> -n vnext
kubectl logs <pod-adi> -n vnext --all-containers
```

### Veritabanı Bağlantı Sorunları

```bash
kubectl exec -n vnext -it <postgres-pod> -- psql -U admin -d vNext_WorkflowDb
```

### Redis Bağlantı Sorunları

```bash
kubectl exec -n vnext -it <redis-pod> -- redis-cli ping
```

### Dapr Sidecar Sorunları

```bash
kubectl logs <pod-adi> -c daprd -n vnext
kubectl get components,configurations -n vnext
```

### Kaynak Kısıtlamaları

```bash
kubectl describe pod <pod-adi> -n vnext | grep -i "insufficient\|exceed"
kubectl get events -n vnext --sort-by='.lastTimestamp' | tail -20
```

### Vault Bağlantı Sorunları

```bash
# Vault durumunu kontrol et
kubectl exec -n vnext -it <vault-pod> -- vault status

# Vault loglarını görüntüle
kubectl logs -n vnext -l app.kubernetes.io/name=vault
```

## Güncelleme ve Geri Alma

### Güncelleme

```bash
# Bağımlılıkları güncelle
helm dependency update

# Release'i güncelle
helm upgrade vnext . -n vnext --timeout 20m -f my-values.yaml

# Güncelleme geçmişini görüntüle
helm history vnext -n vnext
```

### Chart 1.0.123'e (runtime 0.0.100) güncelleme

- Runtime topic adları `vnext.{appDomain}.{environment}.*` olarak değişir. Eski topic'lerde kalan mesajlar
  tüketilmez; güncellemeden önce yazılmış outbox satırları eski topic adını taşır: **rollout'tan önce
  outbox'ı boşaltın**. Kafka kullanılıyorsa bkz. [Pub/Sub için Kafka Kullanımı](#pubsub-için-kafka-kullanımı).
- Orchestration → Execution gRPC transport'u runtime'dan kaldırıldı. `execution.grpcPort`,
  `Kestrel__GrpcPort` ve `orchestrator.appEnvConfig.ExecutionApi__Transport` artık yok; bunları set eden
  bir override etkisizdir. `execution.dapr.protocol` `"http"` kalmalıdır.

### Geri Alma

```bash
# Bir önceki sürüme geri dön
helm rollback vnext -n vnext

# Belirli bir sürüme geri dön
helm rollback vnext 2 -n vnext
```

## Kaldırma

```bash
# Release'i kaldır (tüm kaynaklar silinecektir)
helm uninstall vnext -n vnext

# Kalıcı verileri de silmek istiyorsanız PVC'leri silin
kubectl delete pvc --all -n vnext

# İsteğe bağlı olarak namespace'i silin
kubectl delete namespace vnext
```

> **Uyarı:** Kaldırma işlemi dağıtılan tüm kaynakları silecektir. PVC'ler otomatik olarak silinmez; kalıcı verileri temizlemek istiyorsanız bunları manuel olarak kaldırın.

## Parametreler Referansı

### Global Parametreler

| Parametre | Açıklama | Varsayılan |
|---|---|---|
| `global.appDomain` | Dapr uygulama kimliği ve servis keşfi için domain | `"core"` |
| `global.imagePullPolicy` | Varsayılan image pull policy | `IfNotPresent` |
| `global.imagePullSecrets` | Image pull secret'ları | `[]` |
| `global.externalVault.enabled` | Harici Vault kullanımı | `false` |
| `global.externalVault.address` | Harici Vault adresi | `""` |
| `global.externalVault.secretEngineName` | Vault secret engine adı | `""` |
| `global.externalVault.vaultToken` | Vault erişim token'ı | `""` |
| `global.dotnetEnv.ASPNETCORE_ENVIRONMENT` | .NET ortam ayarı | `"Development"` |
| `global.dapr.enabled` | Global Dapr etkinleştirme | `true` |
| `global.dapr.protocol` | Dapr iletişim protokolü | `"http"` |
| `global.telemetry.enabled` | Telemetri etkinleştirme | `true` |
| `global.telemetry.external.enabled` | Harici collector kullanımı | `false` |
| `global.telemetry.external.endpoint` | Harici collector endpoint'i | `""` |
| `global.database.connectionString` | PostgreSQL bağlantı dizesi | `"Host=vnext-postgres-headless;..."` |
| `global.database.clickhouse.enabled` | ClickHouse entegrasyonu | `false` |
| `global.externalRedis.endpoint` | Harici Redis endpoint'i | `""` |
| `global.nativeRedis.cacheProvider` / `lockProvider` | Runtime'ın kendi cache / lock'ları: `redis` (native, runtime ≥ 0.0.108) veya `dapr` (deprecated) | `"redis"` |
| `global.nativeRedis.sentinelMasterName` | Native bağlantının sorduğu Sentinel master adı; Dapr bileşenlerindeki `mymaster` ile aynı kalmalı | `"mymaster"` |
| `global.nativeRedis.username` | Native bağlantı için Redis ACL kullanıcısı (boş = default kullanıcı) | `""` |
| `global.nativeRedis.password` / `sentinelPassword` | Yalnız bileşenin `Vault__Enabled` değeri `"false"` iken; Vault açıkken runtime `workflow-secret` içindeki `redis-password` / `sentinel-password` anahtarlarını okur | `""` |
| `global.dapr.pubsub.type` | Runtime pub/sub broker'ı: `redis` veya `kafka` | `"redis"` |
| `global.externalKafka.endpoint` | Kafka broker'ları (virgülle ayrılmış) | `""` |
| `global.externalKafka.auth.*` | SASL kimlik bilgileri, doğrudan veya secret store'dan | – |
| `global.externalKafka.metadata.<host>` | Host başına ek `pubsub.kafka` metadata'sı (`orchestrator`, `execution`, `inbox`, `outbox`) | `[]` |
| `global.resources.default` | Tüm bileşenler için tek boyut. Varsayılan boştur, bileşen bazlı `resourcesFallback` uygulanır; bkz. [SIZING_PROFILES.md](SIZING_PROFILES.md) | `{}` |
| `global.dapr.redis.poolSize` | Bileşen başına paylaşılan Redis client pool'u; `state`/`lock`/`pubsub` altında kind bazlı override edilebilir | `10` |
| `global.dapr.redis.pubsub.concurrency` | Eşzamanlı pub/sub handler çağrısı üst sınırı | `5` |
| `redis-sentinel.redis.network.maxClients` | Redis `maxclients` üst sınırı (`""` Redis'in kendi 10000 değerini korur) | `1000` |

### Servis Parametreleri

| Parametre | Açıklama | Varsayılan |
|---|---|---|
| `orchestrator.enabled` | Orchestrator'ı etkinleştir | `true` |
| `orchestrator.replicaCount` | Replika sayısı | `1` |
| `orchestrator.image.repository` | Image repository | `ghcr.io/burgan-tech/vnext/orchestrator` |
| `orchestrator.image.tag` | Image tag (boşsa appVersion) | `""` |
| `orchestrator.dapr.enabled` | Dapr sidecar etkinleştir | `true` |
| `orchestrator.dapr.appPort` | Uygulama portu | `"5000"` |
| `orchestrator.service.type` | Servis tipi | `ClusterIP` |
| `orchestrator.service.port` | Servis portu | `5000` |
| `orchestrator.ingress.enabled` | Ingress etkinleştir | `false` |
| `orchestrator.autoscaling.enabled` | HPA etkinleştir | `false` |
| `orchestrator.initializer.enabled` | Init job'ı etkinleştir | `true` |
| `orchestrator.initializer.envConfig.VNEXT_COMPONENT_VERSION` | vNext bileşen sürümü | `"0.0.18"` |
| `execution.enabled` | Execution'ı etkinleştir | `true` |
| `execution.notificationBinding.url` | Bildirim API URL'si | `""` |
| `worker-inbox.enabled` | Worker-Inbox'ı etkinleştir | `true` |
| `worker-outbox.enabled` | Worker-Outbox'ı etkinleştir | `true` |

### Altyapı Parametreleri

| Parametre | Açıklama | Varsayılan |
|---|---|---|
| `postgres.enabled` | PostgreSQL'i etkinleştir | `true` |
| `postgres.auth.username` | Veritabanı kullanıcısı | `"admin"` |
| `postgres.auth.password` | Veritabanı şifresi | `"admin"` |
| `postgres.auth.database` | Veritabanı adı | `"vNext_WorkflowDb"` |
| `postgres.persistence.enabled` | Kalıcı disk | `true` |
| `postgres.persistence.size` | Disk boyutu | `8Gi` |
| `redis-sentinel.enabled` | Redis Sentinel'i etkinleştir | `true` |
| `redis-sentinel.replicaCount` | Replika sayısı | `1` |
| `redis-sentinel.redis.password` | Redis şifresi | `""` |
| `redis-sentinel.redis.persistence.size` | Disk boyutu | `8Gi` |
| `vault.enabled` | Vault'u etkinleştir | `true` |
| `dapr.enabled` | Dapr'ı etkinleştir | `true` |
| `dapr.global.ha.enabled` | Yüksek erişilebilirlik | `false` |
| `dapr.global.mtls.enabled` | mTLS | `true` |

### Gözlemlenebilirlik Parametreleri

| Parametre | Açıklama | Varsayılan |
|---|---|---|
| `opentelemetry-collector.enabled` | OTel Collector'ı etkinleştir | `true` |
| `kube-prometheus-stack.enabled` | Prometheus + Grafana'yı etkinleştir | `true` |
| `dapr-dashboard.enabled` | Dapr Dashboard'u etkinleştir | `true` |

### Geliştirme Araçları Parametreleri

| Parametre | Açıklama | Varsayılan |
|---|---|---|
| `pgAdmin.enabled` | pgAdmin'i etkinleştir | `false` |
| `pgAdmin.auth.email` | pgAdmin e-posta | `"admin@example.com"` |
| `pgAdmin.auth.password` | pgAdmin şifresi | `"admin"` |
| `redisInsight.enabled` | RedisInsight'ı etkinleştir | `false` |
| `mockoon.enabled` | Mockoon'u etkinleştir | `false` |
| `mockoon.service.port` | Mockoon portu | `3001` |
| `openobserve.enabled` | OpenObserve'u etkinleştir | `false` |
| `openobserve.auth.username` | OpenObserve kullanıcı | `"admin@example.com"` |
| `openobserve.auth.password` | OpenObserve şifresi | `"admin"` |

## Destek

- **Bakımcı:** Mustafa Fidan
- **E-posta:** [mrmustafafidan@gmail.com](mailto:mrmustafafidan@gmail.com)
- **Sorunlar:** [https://github.com/burgan-tech/vnext-helm-charts/issues](https://github.com/burgan-tech/vnext-helm-charts/issues)
