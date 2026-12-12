# windmill

![Version: 4.0.340](https://img.shields.io/badge/Version-4.0.340-informational?style=flat-square) ![Type: application](https://img.shields.io/badge/Type-application-informational?style=flat-square) ![AppVersion: 1.891.0](https://img.shields.io/badge/AppVersion-1.891.0-informational?style=flat-square)

Windmill - Code-first platform for workflows, apps and AI agents

**Homepage:** <https://www.windmill.dev/>

## Maintainers

| Name | Email | Url |
| ---- | ------ | --- |
| windmill | <ruben@windmill.dev> | <https://www.windmill.dev/> |

## Source Code

* <https://github.com/windmill-labs/windmill-helm-charts.git>

## Requirements

| Repository | Name | Version |
|------------|------|---------|
| https://charts.min.io/ | minio | 5.4.0 |

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| enterprise.createKubernetesAutoscalingRolesAndBindings | bool | `false` | Create RBAC Roles and RoleBindings needed for native k8s autoscaling integration. |
| enterprise.enabled | bool | `false` | enable Windmill Enterprise, requires license key. |
| enterprise.enabledS3DistributedCache | bool | `false` |  |
| enterprise.licenseKey | string | `""` | enterprise license key. (Recommended to avoid: It is recommended to pass it from the Instance settings UI instead) |
| enterprise.licenseKeySecretKey | string | `"licenseKey"` | name of the key in secret storing the enterprise license key. The default key is 'licenseKey' |
| enterprise.licenseKeySecretName | string | `""` | name of the secret storing the enterprise license key, take precedence over licenseKey string. |
| enterprise.metricsAddr | string | `"true"` | Bind address for metrics server. Sets METRICS_ADDR environment variable. |
| enterprise.s3CacheBucket | string | `""` | S3 bucket to use for dependency cache. Sets S3_CACHE_BUCKET environment variable in worker container |
| enterprise.samlMetadata | string | `""` | SAML Metadata URL/Content to enable SAML SSO (Can be set in the Instance Settings UI which is the recommended method) |
| enterprise.scimToken | string | `""` | SCIM token (Can be set in the instance settings UI which is the recommended method) |
| enterprise.scimTokenSecretKey | string | `"scimToken"` | name of the key in secret storing the SCIM token. The default key of the SCIM token is 'scimToken' |
| enterprise.scimTokenSecretName | string | `""` | name of the secret storing the SCIM token, takes precedence over SCIM token string. |
| extraDeploy | list | `[]` | Support for deploying additional arbitrary resources. Use for External Secrets, etc. |
| httproute.appParentRefs | list | `[]` | override parentRefs for the windmill app httproute (falls back to parentRefs) |
| httproute.enabled | bool | `false` | enable/disable creation of a httproute resource (experimental) |
| httproute.hubParentRefs | list | `[]` | override parentRefs for the windmill hub httproute (falls back to parentRefs) |
| httproute.parentRefs | list | `[]` | default parentRefs for all httproutes |
| httproute.publicAppDomainParentRefs | list | `[]` | override parentRefs for the publicAppDomain httproute (falls back to parentRefs) |
| httproute.secondaryApiDomainParentRefs | list | `[]` | override parentRefs for the secondaryApiDomain httproute (falls back to parentRefs) |
| httproute.secondaryBaseDomainParentRefs | list | `[]` | override parentRefs for the secondaryBaseDomain httproute (falls back to parentRefs) |
| httproute.sessionPersistence | object | `{}` | Gateway API `sessionPersistence` for the httproute rules backed by the app and hub, e.g. `{type: Cookie, cookie: {name: route}}` for sticky sessions. Not applied to windmill-extra or the indexer, whose cookie would overwrite the app's on the same hostname. `lifetimeType: Permanent` also requires `absoluteTimeout`. Requires the Gateway API experimental CRDs and a Gateway controller that implements it. Empty (default) renders nothing. |
| hub-postgresql.auth.database | string | `"windmillhub"` |  |
| hub-postgresql.auth.postgresPassword | string | `"windmill"` |  |
| hub-postgresql.auth.postgresUser | string | `"postgres"` |  |
| hub-postgresql.enabled | bool | `false` | enabled included Postgres container for demo purposes |
| hub-postgresql.persistence | object | `{"accessMode":"ReadWriteOnce","enabled":false,"size":"50Gi","storageClass":""}` | persistence configuration for PostgreSQL data |
| hub-postgresql.persistence.accessMode | string | `"ReadWriteOnce"` | access mode for the PVC |
| hub-postgresql.persistence.enabled | bool | `false` | enable persistence using PVC |
| hub-postgresql.persistence.size | string | `"50Gi"` | size of the PVC |
| hub-postgresql.persistence.storageClass | string | `""` | storage class for the PVC (leave empty for default) |
| hub-postgresql.resources.limits.memory | string | `"2Gi"` |  |
| hub.affinity | object | `{}` | Affinity rules to apply to the pods |
| hub.annotations | object | `{}` | Annotations to apply to the pods |
| hub.apiSecret | string | `""` | API secret for the hub. Optional, only set if you want to restrict access to the hub. |
| hub.apiSecretSecretKey | string | `"apiSecret"` | name of the key in secret storing the API secret. The default key of the api secret is 'apiSecret' |
| hub.apiSecretSecretName | string | `""` | name of the secret storing the API secret, take precedence over apiSecret |
| hub.appAccessibleUrl | string | `""` | URL the hub renders in the browser for links pointing back to the Windmill app (PUBLIC_APP_ACCESSIBLE_URL). When unset, the hub falls back to `appUrl`. Set this to your external URL when `appUrl` is an internal cluster URL. |
| hub.appUrl | string | `""` | URL the hub uses for server-side requests to the Windmill app (PUBLIC_APP_URL). Defaults to `{windmill.baseProtocol}://{windmill.baseDomain}`. Set to an internal cluster URL (e.g. `http://windmill-app:8000`) to avoid TLS validation issues when the external ingress uses a self-signed certificate. |
| hub.baseDomain | string | `"hub.windmill"` | you also need to set the cookieDomain to the root domain in the app configuration |
| hub.baseProtocol | string | `"http"` | protocol as shown in browser, change to https etc based on your endpoint/ingress configuration, this variable and `baseDomain` are used as part of the BASE_URL environment variable in app and worker container |
| hub.containerSecurityContext | object | `{}` |  |
| hub.databaseSecret | bool | `false` | whether to create a secret containing the value of databaseUrl |
| hub.databaseUrl | string | `"postgres://postgres:windmill@windmill-hub-postgresql/windmillhub?sslmode=disable"` | Postgres URI, pods will crashloop if database is unreachable, sets DATABASE_URL environment variable in app and worker container |
| hub.databaseUrlAsFile | bool | `false` | read the database URI from a file and set DATABASE_URL_FILE instead of injecting DATABASE_URL into the environment, the hub's half of windmill.databaseUrlAsFile. Separate because the hub is a separately versioned image: enable it only on hub 2.12.0 or later, since an older one reads DATABASE_URL only and would start with no database configured at all. Mounts hub.databaseUrlSecretName at windmill.databaseUrlFilePath; without a secret, supply the file yourself with a hub.volumes entry. |
| hub.databaseUrlSecretKey | string | `"url"` | name of the key in secret storing the database URI. The default key of the url is 'url' |
| hub.databaseUrlSecretName | string | `""` | name of the secret storing the database URI, take precedence over databaseUrl. |
| hub.dnsConfig | object | `{}` | Custom DNS configuration for the pods. Falls back to windmill.dnsConfig when unset |
| hub.dnsPolicy | string | `""` | DNS policy for the pods. Valid options are "ClusterFirst", "Default", "ClusterFirstWithHostNet", "None". Falls back to windmill.dnsPolicy when unset |
| hub.enabled | bool | `false` | enable Windmill Hub, requires Windmill Enterprise and license key |
| hub.extraContainers | list | `[]` | Extra sidecar containers |
| hub.extraEnv | list | `[]` | Extra environment variables to apply to the pods |
| hub.image | string | `""` | image |
| hub.initContainers | list | `[]` | Extra init containers |
| hub.labels | object | `{}` | Annotations to apply to the pods |
| hub.licenseKey | string | `""` | enterprise license key, deprecated use the enterprise values instead |
| hub.nodeSelector | object | `{}` | Node selector to use for scheduling the pods |
| hub.podSecurityContext | object | `{"runAsNonRoot":false,"runAsUser":0}` | Security context to apply to the pods |
| hub.podSecurityContext.runAsNonRoot | bool | `false` | run explicitly as a non-root user. The default is false. |
| hub.podSecurityContext.runAsUser | int | `0` | run as user. The default is 0 for root user |
| hub.replicas | int | `1` | replicas for the hub |
| hub.resources | object | `{"limits":{"memory":"2Gi"}}` | Resource limits and requests for the pods |
| hub.securityContext | string | `nil` | legacy, use podSecurityContext instead |
| hub.serviceAccount.name | string | `""` | Name of an existing ServiceAccount to use for the hub pods. If empty, falls back to the chart's main ServiceAccount (see `serviceAccount` at the top level). Set this to bind a dedicated SA for IRSA (EKS) / Workload Identity (GKE). |
| hub.tag | string | `"2.18.0"` |  |
| hub.tolerations | list | `[]` | Tolerations to apply to the pods |
| hub.volumeMounts | list | `[]` | volumeMounts |
| hub.volumes | list | `[]` | volumes |
| ingress.annotations | object | `{}` |  |
| ingress.className | string | `""` |  |
| ingress.enabled | bool | `true` | enable/disable included ingress resource |
| ingress.secondaryApi.annotations | object | `{}` | annotations for the API ingress. Replaces `ingress.annotations`, it does not merge with them. |
| ingress.secondaryApi.className | string | `""` | ingress class for the API ingress. Falls back to `ingress.className`. |
| ingress.secondaryApi.separateIngress | bool | `false` | render `windmill.secondaryApiDomain` as its own Ingress resource instead of an extra host on the main one. Required to route the API domain through a different ingress class, controller entrypoint or LoadBalancer IP, which is what allows firewalling API traffic separately from UI traffic. The Gateway API path already does this through `httproute.secondaryApiDomainParentRefs`. |
| ingress.secondaryApi.tls | list | `[]` | TLS config for the API ingress. When empty, entries of `ingress.tls` listing the API domain are carried over. |
| ingress.tls | list | `[]` | TLS config for the ingress resource. Useful when using cert-manager and nginx-ingress |
| minio.auth.rootPassword | string | `"windmill"` |  |
| minio.auth.rootUser | string | `"windmill"` |  |
| minio.enabled | bool | `false` | enabled included Minio operator for s3 resource demo purposes |
| minio.fullnameOverride | string | `"windmill-minio"` |  |
| minio.mode | string | `"standalone"` |  |
| minio.primary.enabled | bool | `true` |  |
| postgresql.auth.database | string | `"windmill"` |  |
| postgresql.auth.postgresPassword | string | `"windmill"` |  |
| postgresql.auth.postgresUser | string | `"postgres"` |  |
| postgresql.enabled | bool | `true` | enabled included Postgres container for demo purposes only using cloudnative-pg |
| postgresql.persistence | object | `{"accessMode":"ReadWriteOnce","enabled":false,"size":"50Gi","storageClass":""}` | persistence configuration for PostgreSQL data |
| postgresql.persistence.accessMode | string | `"ReadWriteOnce"` | access mode for the PVC |
| postgresql.persistence.enabled | bool | `false` | enable persistence using PVC |
| postgresql.persistence.size | string | `"50Gi"` | size of the PVC |
| postgresql.persistence.storageClass | string | `""` | storage class for the PVC (leave empty for default) |
| postgresql.resources.limits.memory | string | `"2Gi"` |  |
| serviceAccount.annotations | object | `{}` |  |
| serviceAccount.automountServiceAccountToken | string | `nil` |  |
| serviceAccount.create | bool | `true` |  |
| serviceAccount.name | string | `""` |  |
| windmill.app.affinity | object | `{}` | Affinity rules to apply to the pods |
| windmill.app.annotations | object | `{}` | Annotations to apply to the pods |
| windmill.app.autoscaling.enabled | bool | `false` | enable or disable autoscaling |
| windmill.app.autoscaling.maxReplicas | int | `10` | maximum autoscaler replicas |
| windmill.app.autoscaling.targetCPUUtilizationPercentage | int | `80` | target CPU utilization |
| windmill.app.containerSecurityContext | object | `{}` |  |
| windmill.app.dnsConfig | object | `{}` | Custom DNS configuration for the pods. Falls back to windmill.dnsConfig when unset |
| windmill.app.dnsPolicy | string | `""` | DNS policy for the pods. Valid options are "ClusterFirst", "Default", "ClusterFirstWithHostNet", "None". Falls back to windmill.dnsPolicy when unset |
| windmill.app.extraContainers | list | `[]` | Extra sidecar containers |
| windmill.app.extraEnv | list | `[]` | Extra environment variables to apply to the pods |
| windmill.app.hostAliases | list | `[]` | Host aliases to apply to the pods (overrides global hostAliases if set) |
| windmill.app.initContainers | list | `[]` | Init containers |
| windmill.app.labels | object | `{}` | Annotations to apply to the pods |
| windmill.app.nodeSelector | object | `{}` | Node selector to use for scheduling the pods |
| windmill.app.podDisruptionBudget.enabled | bool | `true` | Create a PodDisruptionBudget so node drains (cluster autoscaler scale-down, node pool upgrades, `kubectl drain`) evict the app pods one at a time instead of all at once. Only created when the app can run 2 or more pods. Disable it if you already have a PodDisruptionBudget covering the app pods: Kubernetes refuses to evict a pod covered by two of them. |
| windmill.app.podDisruptionBudget.maxUnavailable | int | `1` | How many app pods a drain may take down at once (a number or a percentage) |
| windmill.app.podDisruptionBudget.unhealthyPodEvictionPolicy | string | `"AlwaysAllow"` | Lets a drain evict app pods that are not Ready even when the budget is used up, so a crashlooping pod cannot block it. Only set on Kubernetes 1.27+. Set to "" to leave it out. |
| windmill.app.podSecurityContext | object | `{"runAsNonRoot":false,"runAsUser":0}` | Security context to apply to the pods |
| windmill.app.podSecurityContext.runAsNonRoot | bool | `false` | run explicitly as a non-root user. The default is false. |
| windmill.app.podSecurityContext.runAsUser | int | `0` | run as user. The default is 0 for root user |
| windmill.app.resources | object | `{"limits":{"memory":"2Gi"}}` | Resource limits and requests for the pods |
| windmill.app.securityContext | object | `{}` | legacy, use podSecurityContext instead |
| windmill.app.service.annotations | object | `{}` | Annotations to apply to the service |
| windmill.app.serviceAccountName | string | `""` | Optional, leave empty for a standard install: the app then runs as the chart's main ServiceAccount (see `serviceAccount` at the top level). Set it to the name of an existing ServiceAccount to give the app (server) pods their own. The deployment-scaler RoleBinding (enterprise.createKubernetesAutoscalingRolesAndBindings) follows this account. The chart does not create it: pre-create it or add it through extraDeploy. |
| windmill.app.smtpService | object | `{"annotations":{},"enabled":false}` | smtp service configuration for email triggers |
| windmill.app.smtpService.annotations | object | `{}` | annotations to apply to the service |
| windmill.app.smtpService.enabled | bool | `false` | whether to expose the smtp port of the app using a load balancer service |
| windmill.app.smtpTls | object | `{"acme":{"dnsProvider":"dns_cf","dnsSecretName":"","domain":"","enabled":false,"image":"neilpang/acme.sh","imageTag":"latest","keyLength":2048,"nodeSelector":{},"renewBeforeDays":30,"resources":{"limits":{"cpu":"200m","memory":"128Mi"},"requests":{"cpu":"50m","memory":"64Mi"}},"schedule":"0 3 * * *","server":"https://acme-v02.api.letsencrypt.org/directory","serviceAccountName":"","tolerations":[]},"certSecretKey":"tls.crt","certSecretName":"","enabled":false,"keySecretKey":"tls.key"}` | SMTP TLS certificate configuration for the inbound email server (port 2525). Mount a TLS certificate from a Kubernetes Secret so acme.sh / cert-manager issued certs are used instead of the auto-generated self-signed certificate. The private key must be in PKCS#8 PEM format (openssl pkcs8 -topk8 -nocrypt -in key.pem -out key_pkcs8.pem). Certificates are hot-reloaded from disk every 12 hours (no restart needed on renewal). |
| windmill.app.smtpTls.acme | object | `{"dnsProvider":"dns_cf","dnsSecretName":"","domain":"","enabled":false,"image":"neilpang/acme.sh","imageTag":"latest","keyLength":2048,"nodeSelector":{},"renewBeforeDays":30,"resources":{"limits":{"cpu":"200m","memory":"128Mi"},"requests":{"cpu":"50m","memory":"64Mi"}},"schedule":"0 3 * * *","server":"https://acme-v02.api.letsencrypt.org/directory","serviceAccountName":"","tolerations":[]}` | Automated certificate issuance/renewal via acme.sh with DNS-01 challenge. Stores the cert in the same K8s Secret referenced by certSecretName above. |
| windmill.app.smtpTls.acme.dnsProvider | string | `"dns_cf"` | acme.sh DNS plugin name (e.g., dns_cf, dns_aws, dns_gd) |
| windmill.app.smtpTls.acme.dnsSecretName | string | `""` | name of an existing Secret containing DNS provider credentials (e.g., CF_Token, CF_Zone_ID) |
| windmill.app.smtpTls.acme.domain | string | `""` | domain to issue the certificate for (e.g., mx.example.com) |
| windmill.app.smtpTls.acme.enabled | bool | `false` | enable the acme.sh CronJob for automatic cert issuance/renewal |
| windmill.app.smtpTls.acme.image | string | `"neilpang/acme.sh"` | acme.sh container image |
| windmill.app.smtpTls.acme.imageTag | string | `"latest"` | acme.sh container image tag |
| windmill.app.smtpTls.acme.keyLength | int | `2048` | RSA key length for the certificate |
| windmill.app.smtpTls.acme.nodeSelector | object | `{}` | node selector for the CronJob pod |
| windmill.app.smtpTls.acme.renewBeforeDays | int | `30` | only renew when fewer than this many days remain before expiry |
| windmill.app.smtpTls.acme.resources | object | `{"limits":{"cpu":"200m","memory":"128Mi"},"requests":{"cpu":"50m","memory":"64Mi"}}` | resource limits and requests for the CronJob pod |
| windmill.app.smtpTls.acme.schedule | string | `"0 3 * * *"` | cron schedule for the renewal check (default: daily at 03:00 UTC) |
| windmill.app.smtpTls.acme.server | string | `"https://acme-v02.api.letsencrypt.org/directory"` | ACME server URL (default: Let's Encrypt production) |
| windmill.app.smtpTls.acme.serviceAccountName | string | `""` | Optional, leave empty to run the acme.sh CronJob as the chart's main ServiceAccount. Set it to the name of an existing ServiceAccount to give the job its own. The Role that lets the job write the certificate Secret is bound to this account. |
| windmill.app.smtpTls.acme.tolerations | list | `[]` | tolerations for the CronJob pod |
| windmill.app.smtpTls.certSecretKey | string | `"tls.crt"` | key in the Secret for the certificate PEM file |
| windmill.app.smtpTls.certSecretName | string | `""` | name of the Kubernetes Secret containing the certificate and key |
| windmill.app.smtpTls.enabled | bool | `false` | enable mounting a TLS certificate for the SMTP server |
| windmill.app.smtpTls.keySecretKey | string | `"tls.key"` | key in the Secret for the private key PEM file (must be PKCS#8 format) |
| windmill.app.tolerations | list | `[]` | Tolerations to apply to the pods |
| windmill.app.topologySpreadConstraints | list | `[{"labelSelector":{"matchLabels":{"app":"windmill-app"}},"maxSkew":1,"topologyKey":"kubernetes.io/hostname","whenUnsatisfiable":"ScheduleAnyway"}]` | Topology spread constraints. The default prefers a different node for each app pod, so losing one node does not take every app pod down. `ScheduleAnyway` keeps it a preference: pods still schedule when they cannot be spread (single node, not enough capacity). Set your own list to replace it, or `[]` to drop it. |
| windmill.app.volumeMounts | list | `[]` |  |
| windmill.app.volumes | list | `[]` | volumes |
| windmill.appReplicas | int | `2` | replica for the application app |
| windmill.baseDomain | string | `"windmill"` | domain as shown in browser. url of ths service is at: {baseProtocol}://{baseDomain} |
| windmill.baseProtocol | string | `"http"` | protocol as shown in browser, change to https etc based on your endpoint/ingress configuration, this variable and `baseDomain` are used as part of the BASE_URL environment variable in app and worker container |
| windmill.clientIpHeader | string | `""` | pins the header the app reads the client address from, such as `CF-Connecting-IP` or `CloudFront-Viewer-Address` (sets CLIENT_IP_HEADER on the app). Usually left empty and managed on the Client IP instance settings page instead (Windmill 1.892.0+); a value set here wins over the page. It is read instead of X-Forwarded-For, only from a trusted proxy, and it applies to IP allowlists too. A load balancer passes a client's own header through, so behind Cloudflare set it only once the origin accepts nothing but your zone: see "Cloudflare with the instance IP allowlist" below. |
| windmill.cookieDomain | string | `""` | domain to use for the cookies. Use it if windmill is hosted on a subdomain and you need to share the cookies with the hub for instance |
| windmill.databaseSecret | bool | `false` | whether to create a secret containing the value of databaseUrl |
| windmill.databaseUrl | string | `"postgres://postgres:windmill@windmill-postgresql/windmill?sslmode=disable"` | Postgres URI, pods will crashloop if database is unreachable, sets DATABASE_URL environment variable in app and worker container |
| windmill.databaseUrlAsFile | bool | `false` | read the database URI from a file and set DATABASE_URL_FILE instead of injecting DATABASE_URL into the environment, so the connection string never appears in the pod spec. With databaseUrlSecretName or databaseSecret set, the chart mounts that secret at databaseUrlFilePath; without either, supply the file yourself with a per-component volume (an init container that decrypts it, a CSI driver, Vault Agent). Applies to the app, workers, indexer and operator; the hub has its own hub.databaseUrlAsFile, since it is a separately versioned image. |
| windmill.databaseUrlFileMode | int | `292` | file mode of the mounted database URI, in octal. 0400 requires the pod to run as the owner of the projected file, so set an fsGroup matching runAsUser alongside it. |
| windmill.databaseUrlFilePath | string | `"/run/secrets/windmill/database-url"` | path the database URI is mounted at when databaseUrlAsFile is enabled. Its directory is the mount point, so keep it on a path of its own. Keep it out of /etc, /usr, /bin and /lib: nsjail exposes those worker directories to jobs, so a job could read the file there. |
| windmill.databaseUrlSecretKey | string | `"url"` | name of the key in existing secret storing the database URI. The default key of the url is 'url' |
| windmill.databaseUrlSecretName | string | `""` | name of the existing secret storing the database URI, take precedence over databaseUrl. |
| windmill.disableUnsharePid | bool | `false` | Some systems like Bottlerocket AMI have max_user_namespaces=0 which prevents unshare from working. |
| windmill.dnsConfig | object | `{}` | DNS configuration for all Windmill pods. When dnsPolicy is "None", nameservers must include at least one resolver. Per-component dnsConfig replaces this value entirely (no deep merge) |
| windmill.dnsPolicy | string | `""` | DNS policy for all Windmill pods (app, workers, indexer, operator, extra, hub). Valid options are "ClusterFirst", "Default", "ClusterFirstWithHostNet", "None". Can be overridden per component or per worker group |
| windmill.exposeHostDocker | bool | `false` | SECURITY RISK: mounts the host node's Docker socket into the worker, giving any user who can run a script root-equivalent control of the node's Docker daemon (and typically the cluster). Trusted, single-tenant use only — never enable for untrusted or multi-tenant workloads. Prefer a dedicated docker worker group with the rootless podman runtime (CONTAINER_RUNTIME=podman on a *-full image, run as a non-root user) instead. |
| windmill.extraReplicas | int | `1` | replicas for windmill-extra (LSP, Multiplayer, Debugger). Set to 0 to disable. |
| windmill.hostAliases | list | `[]` | host aliases for all pods (can be overridden by individual worker groups) |
| windmill.image | string | `""` | windmill image tag, will use the Acorresponding ee or ce image from ghcr if not defined. Do not include tag in the image name. |
| windmill.imagePullPolicy | string | `"Always"` | image pull policy for the app, worker, lsp and multiplayer containers |
| windmill.imagePullSecrets | string | `""` | image pull secrets for windmill.  by default no image pull secrets will be configured. |
| windmill.indexer.affinity | object | `{}` | Affinity rules to apply to the pods |
| windmill.indexer.annotations | object | `{}` | Annotations to apply to the pods |
| windmill.indexer.containerSecurityContext | object | `{}` |  |
| windmill.indexer.dnsConfig | object | `{}` | Custom DNS configuration for the pods. Falls back to windmill.dnsConfig when unset |
| windmill.indexer.dnsPolicy | string | `""` | DNS policy for the pods. Valid options are "ClusterFirst", "Default", "ClusterFirstWithHostNet", "None". Falls back to windmill.dnsPolicy when unset |
| windmill.indexer.enabled | bool | `true` | enable or disable indexer |
| windmill.indexer.extraContainers | list | `[]` | Extra sidecar containers |
| windmill.indexer.extraEnv | list | `[]` | Extra environment variables to apply to the pods |
| windmill.indexer.initContainers | list | `[]` | Extra init containers |
| windmill.indexer.labels | object | `{}` | Annotations to apply to the pods |
| windmill.indexer.livenessProbe | object | `{}` | Optional, leave empty for a standard install. Timing overrides for the indexer liveness probe, merged over the defaults (periodSeconds: 10, timeoutSeconds: 5, failureThreshold: 6). Raise timeoutSeconds/failureThreshold when a busy indexer is restarted for answering slowly while it indexes. The probe handler is fixed and cannot be overridden here. |
| windmill.indexer.nodeSelector | object | `{}` | Node selector to use for scheduling the pods |
| windmill.indexer.podSecurityContext | object | `{"runAsNonRoot":false,"runAsUser":0}` | Security context to apply to the pods |
| windmill.indexer.podSecurityContext.runAsNonRoot | bool | `false` | run explicitly as a non-root user. The default is false. |
| windmill.indexer.podSecurityContext.runAsUser | int | `0` | run as user. The default is 0 for root user |
| windmill.indexer.progressDeadlineSeconds | int | `1800` | How long a rollout may take before Kubernetes reports ProgressDeadlineExceeded. The incoming pod waits for the outgoing one to hand over the index write lock and then loads the index from object storage, so raise this further if your index is large enough that upgrades still time out. |
| windmill.indexer.readinessProbe | object | `{}` | Optional, leave empty for a standard install. Timing overrides for the indexer readiness probe, merged over the defaults (timeoutSeconds: 1, successThreshold: 1, failureThreshold: 1, initialDelaySeconds: 5, periodSeconds: 5). Raise timeoutSeconds/failureThreshold when a busy indexer answers slowly and flaps out of the Service. The probe handler is fixed and cannot be overridden here. |
| windmill.indexer.resources | object | `{"limits":{"ephemeral-storage":"50Gi","memory":"2Gi"}}` | Resource limits and requests for the pods |
| windmill.indexer.securityContext | string | `nil` | legacy, use podSecurityContext instead |
| windmill.indexer.serviceAccountName | string | `""` | Optional, leave empty for a standard install: the indexer then runs as the chart's main ServiceAccount (see `serviceAccount` at the top level). Set it to the name of an existing ServiceAccount to give the indexer pods their own. |
| windmill.indexer.tolerations | list | `[]` | Tolerations to apply to the pods |
| windmill.indexer.volumeMounts | list | `[]` | Extra volume mounts to add to the container |
| windmill.indexer.volumes | list | `[]` | Extra volumes to add to the pods |
| windmill.instanceEventsWebhook | string | `""` | send instance events to a webhook. Can be hooked back to windmill |
| windmill.multiplayerReplicas | int | `1` | replicas for the multiplayer containers used by the app (ee only and ignored if enterprise not enabled) |
| windmill.npmConfigRegistry | string | `""` | pass the npm for private registries |
| windmill.openaiAzureBasePath | string | `""` | configure a custom openai base path for azure |
| windmill.operator.affinity | object | `{}` | Affinity rules to apply to the pods |
| windmill.operator.annotations | object | `{}` | Annotations to apply to the pods |
| windmill.operator.containerSecurityContext | object | `{}` | Security context to apply to the container |
| windmill.operator.dnsConfig | object | `{}` | Custom DNS configuration for the pods. Falls back to windmill.dnsConfig when unset |
| windmill.operator.dnsPolicy | string | `""` | DNS policy for the pods. Valid options are "ClusterFirst", "Default", "ClusterFirstWithHostNet", "None". Falls back to windmill.dnsPolicy when unset |
| windmill.operator.enabled | bool | `false` | enable the Windmill Kubernetes operator |
| windmill.operator.extraContainers | list | `[]` | Extra sidecar containers |
| windmill.operator.extraEnv | list | `[]` | Extra environment variables to apply to the pods |
| windmill.operator.labels | object | `{}` | Labels to apply to the pods |
| windmill.operator.nodeSelector | object | `{}` | Node selector to use for scheduling the pods |
| windmill.operator.podSecurityContext | object | `{}` | Security context to apply to the pods |
| windmill.operator.replicas | int | `1` | number of operator replicas (typically 1) |
| windmill.operator.resources | object | `{"limits":{"memory":"512Mi"},"requests":{"cpu":"100m","memory":"256Mi"}}` | Resource limits and requests for the pods |
| windmill.operator.serviceAccountName | string | `""` | Optional, leave empty for a standard install: the operator then runs as the chart's main ServiceAccount (see `serviceAccount` at the top level). Set it to the name of an existing ServiceAccount to give the operator pods their own. The operator Role (read ConfigMaps and Secrets, write events) is bound to this account. |
| windmill.operator.tolerations | list | `[]` | Tolerations to apply to the pods |
| windmill.operator.volumeMounts | list | `[]` | Extra volume mounts to add to the container |
| windmill.operator.volumes | list | `[]` | Extra volumes to add to the pods |
| windmill.pipExtraIndexUrl | string | `""` | pass the extra index url to pip for private registries |
| windmill.pipIndexUrl | string | `""` | pass the index url to pip for private registries |
| windmill.pipTrustedHost | string | `""` | pass the trusted host to pip for private registries |
| windmill.publicAppDomain | string | `""` | domain to use for the public app. Use it for extra security so that custom apps cannot force the user to do custom api call on the main app |
| windmill.rustLog | string | `"info"` | rust log level, set to debug for more information etc, sets RUST_LOG environment variable in app and worker container |
| windmill.secondaryApiDomain | string | `""` | domain to use for the secondary api. Can be useful to have a secondary api domain that bypass a CDN like Cloudflare or similar. |
| windmill.secondaryBaseDomain | string | `""` | secondary domain that duplicates all ingress routes from baseDomain. Useful for having multiple domains point to the same services. |
| windmill.tag | string | `""` | windmill app image tag, will use the App version if not defined |
| windmill.trustCloudflare | bool | `false` | pins trusting Cloudflare's published IP ranges (sets TRUST_CLOUDFLARE on the app). Usually left false and managed on the Client IP instance settings page instead (Windmill 1.892.0+); true here wins over the page. Needed only when traffic reaches the cluster through Cloudflare, or Cloudflare's edge address is recorded as every client's. |
| windmill.trustedProxies | string | `""` | pins the proxies whose X-Forwarded-For the app believes, as a comma-separated list of IPs, CIDRs, hostnames or `private` (sets TRUSTED_PROXIES on the app). Usually left empty and managed on the Client IP instance settings page instead (Windmill 1.892.0+); a value set here wins over the page, which then shows it read-only. With neither set, loopback and the private ranges are trusted, so client addresses work out of the box, but any pod on the private network (a Windmill job included) can then name its own client address. See "Client IP behind the ingress" below. |
| windmill.windmillExtra.affinity | object | `{}` | Affinity rules to apply to the pods |
| windmill.windmillExtra.annotations | object | `{}` | Annotations to apply to the pods |
| windmill.windmillExtra.containerSecurityContext | object | `{}` | Security context to apply to the container |
| windmill.windmillExtra.debugAllowedOrigins | string | `""` | comma-separated allowlist of browser Origins permitted to open debug WebSockets (cross-site WebSocket hijacking hardening). Empty = rely on signed-token verification only; set to your external URL(s), e.g. "https://windmill.example.com", to also reject cross-origin handshakes. |
| windmill.windmillExtra.dnsConfig | object | `{}` | Custom DNS configuration for the pods. Falls back to windmill.dnsConfig when unset |
| windmill.windmillExtra.dnsPolicy | string | `""` | DNS policy for the pods. Valid options are "ClusterFirst", "Default", "ClusterFirstWithHostNet", "None". Falls back to windmill.dnsPolicy when unset |
| windmill.windmillExtra.enableDebugger | bool | `true` | enable Debugger for debugging scripts |
| windmill.windmillExtra.enableGateway | bool | `true` | enable Gateway reverse proxy (routes /ws/*, /ws_mp/*, /ws_debug/* via a single port) |
| windmill.windmillExtra.enableLsp | bool | `true` | enable LSP (Language Server Protocol) for code completion |
| windmill.windmillExtra.enableNsjail | string | follows `enterprise.nsjail` | run debugger and language server sessions in nsjail sandboxes. Leave unset to follow `enterprise.nsjail`. The container then needs the rights nsjail requires (for example `containerSecurityContext.privileged: true`); without them every session fails to start. |
| windmill.windmillExtra.extraEnv | list | `[]` | Extra environment variables to apply to the pods |
| windmill.windmillExtra.image | string | `""` | custom image (defaults to ghcr.io/windmill-labs/windmill-extra) |
| windmill.windmillExtra.labels | object | `{}` | Labels to apply to the pods |
| windmill.windmillExtra.nodeSelector | object | `{}` | Node selector to use for scheduling the pods |
| windmill.windmillExtra.podSecurityContext | object | `{"runAsNonRoot":false,"runAsUser":0}` | Security context to apply to the pods |
| windmill.windmillExtra.requireSignedDebugRequests | bool | `true` | require signed debug requests (JWT tokens for debug sessions). Do NOT disable on internet-reachable deployments: it exposes an unauthenticated code-execution debugger. |
| windmill.windmillExtra.requireSignedMultiplayerRequests | bool | `true` | require signed multiplayer requests (JWT tokens for collaborative editing sessions). Keep enabled in production. |
| windmill.windmillExtra.resources | object | `{"limits":{"memory":"1Gi"}}` | Resource limits and requests for the pods |
| windmill.windmillExtra.securityContext | object | `{}` | legacy, use podSecurityContext instead |
| windmill.windmillExtra.service.annotations | object | `{}` | Annotations to apply to the service |
| windmill.windmillExtra.tag | string | `""` | custom image tag. Falls back to windmill.tag (then the chart appVersion) when not set. |
| windmill.windmillExtra.tolerations | list | `[]` | Tolerations to apply to the pods |
| windmill.windmillExtra.windmillBaseUrl | string | `""` | Set to your external URL (e.g. "https://windmill.example.com") if the debugger fails with token verification errors. |
| windmill.workerGroupsRequireServiceAccount | bool | `false` | Optional hardening, off by default and not needed for a standard install. When true, fail the render when a deployed worker group has no serviceAccountName of its own, instead of letting it inherit the global service account. Turn this on when the global service account carries anything workers must not hold: a cloud identity (EKS IRSA, GKE Workload Identity) or the Roles this chart binds to it (deployment scaler, operator, SMTP ACME job), which include reading the namespace's Secrets. Jobs run arbitrary user code with the worker pod's service account. |
| windmill.workerGroups[0].affinity | object | `{}` | Affinity rules to apply to the pods |
| windmill.workerGroups[0].annotations | object | `{}` | Annotations to apply to the pods |
| windmill.workerGroups[0].automountServiceAccountToken | string | `nil` | Optional, leave unset for a standard install: the ServiceAccount's own setting then applies. Set to false to keep the Kubernetes API token out of this worker group's pods, true to force it in. Workers do not call the Kubernetes API, but a projected cloud identity token (IRSA, Workload Identity) is mounted separately and is unaffected. |
| windmill.workerGroups[0].autoscalingManaged | bool | `false` | `replicas` value above is ignored and the deployment is rendered regardless. |
| windmill.workerGroups[0].baseUrl | string | `""` | {windmill.baseProtocol}://{windmill.baseDomain} when not set. |
| windmill.workerGroups[0].command | list | `[]` | command override |
| windmill.workerGroups[0].containerSecurityContext | object | `{}` | Security context to apply to the pod |
| windmill.workerGroups[0].controller | string | `"Deployment"` | Controller to use. Valid options are "Deployment" and "StatefulSet" |
| windmill.workerGroups[0].databaseUrlSecretKey | string | `""` | Key within databaseUrlSecretName holding the database URL. Defaults to "url" when not set. |
| windmill.workerGroups[0].databaseUrlSecretName | string | `""` | windmill.databaseUrlSecretName. |
| windmill.workerGroups[0].deploymentAnnotations | object | `{}` | Annotations to apply to the controller (Deployment/StatefulSet) itself |
| windmill.workerGroups[0].disableUnsharePid | bool | `false` | Set to true for nodes where user namespaces are disabled (e.g., Bottlerocket AMI with max_user_namespaces=0). |
| windmill.workerGroups[0].dnsConfig | object | `{}` | Useful for pods with VPN sidecars that need to resolve external DNS names. Falls back to windmill.dnsConfig when unset |
| windmill.workerGroups[0].dnsPolicy | string | `""` | Set to "None" when using custom dnsConfig (e.g., for VPN sidecars or custom DNS resolution). Falls back to windmill.dnsPolicy when unset |
| windmill.workerGroups[0].exposeHostDocker | bool | `false` | SECURITY RISK: mounts the host node's Docker socket into this worker group, giving any script author root-equivalent control of the node's Docker daemon. Trusted, single-tenant use only. Prefer the rootless podman runtime (CONTAINER_RUNTIME=podman on a *-full image, non-root) instead. |
| windmill.workerGroups[0].extraContainers | list | `[]` | Extra sidecar containers |
| windmill.workerGroups[0].extraEnv | list | `[]` | value: "/tmp" |
| windmill.workerGroups[0].hostAliases | list | `[]` | Host aliases to apply to the pods (overrides global hostAliases if set) |
| windmill.workerGroups[0].image | string | `""` | Falls back to windmill.image when not set. |
| windmill.workerGroups[0].initContainers | list | `[]` | Init containers |
| windmill.workerGroups[0].isolationSecurity | string | `""` | Both turn nsjail on for the group (see `jobIsolation` for `userNamespaces`). A job that exceeds the memory limit takes the worker down unless the nodes' kubelet sets `singleProcessOOMKill: true`. See "Running nsjail without privileged workers" in the README. |
| windmill.workerGroups[0].jobIsolation | string | `""` | `unshare` runs each job in its own user and PID namespace instead, without nsjail: jobs cannot see the worker or each other, but get no filesystem, network or resource sandbox. |
| windmill.workerGroups[0].labels | object | `{}` | Labels to apply to the pods |
| windmill.workerGroups[0].localhostProfiles | object | `{}` | A layer without a profile is `Unconfined`, since the runtime default blocks nsjail. |
| windmill.workerGroups[0].mode | string | `"worker"` | `worker`, or `agent` for an agent worker (set AGENT_TOKEN and BASE_INTERNAL_URL in extraEnv). An agent group gets no database url, as env var or as file. |
| windmill.workerGroups[0].name | string | `"default"` |  |
| windmill.workerGroups[0].nodeSelector | object | `{}` | Node selector to use for scheduling the pods |
| windmill.workerGroups[0].podSecurityContext | object | `{"runAsNonRoot":false,"runAsUser":0}` | Security context to apply to the container |
| windmill.workerGroups[0].podSecurityContext.runAsNonRoot | bool | `false` | run explicitly as a non-root user. The default is false. |
| windmill.workerGroups[0].podSecurityContext.runAsUser | int | `0` | run as user. The default is 0 for root user |
| windmill.workerGroups[0].privileged | bool | `true` | A group that sandboxes its jobs with nsjail can use `isolationSecurity` below instead. |
| windmill.workerGroups[0].replicas | int | `3` |  |
| windmill.workerGroups[0].resources | object | `{"limits":{"memory":"2Gi"}}` | Resource limits and requests for the pods |
| windmill.workerGroups[0].serviceAccountName | string | `""` | Falls back to the global service account when not set, unless windmill.workerGroupsRequireServiceAccount is on, which fails the render instead. |
| windmill.workerGroups[0].tag | string | `""` | Falls back to windmill.tag (then the chart appVersion) when not set. |
| windmill.workerGroups[0].terminationGracePeriodSeconds | int | `604800` | If a job is being ran, the container will wait for it to finish before terminating until this grace period |
| windmill.workerGroups[0].tolerations | list | `[]` | Tolerations to apply to the pods |
| windmill.workerGroups[0].topologySpreadConstraints | list | `[]` |  |
| windmill.workerGroups[0].volumeClaimTemplates | list | `[]` | Volume claim templates. Only applies when controller is "StatefulSet" |
| windmill.workerGroups[0].volumeMounts | list | `[]` |  |
| windmill.workerGroups[0].volumes | list | `[]` |  |
| windmill.workerGroups[1].affinity | object | `{}` | Affinity rules to apply to the pods |
| windmill.workerGroups[1].annotations | object | `{}` | Annotations to apply to the pods |
| windmill.workerGroups[1].automountServiceAccountToken | string | `nil` | Optional, leave unset for a standard install: the ServiceAccount's own setting then applies. Set to false to keep the Kubernetes API token out of this worker group's pods. |
| windmill.workerGroups[1].autoscalingManaged | bool | `false` | `replicas` value above is ignored and the deployment is rendered regardless. |
| windmill.workerGroups[1].baseUrl | string | `""` | {windmill.baseProtocol}://{windmill.baseDomain} when not set. |
| windmill.workerGroups[1].containerSecurityContext | object | `{}` | Security context to apply to the pod |
| windmill.workerGroups[1].controller | string | `"Deployment"` | Controller to use. Valid options are "Deployment" and "StatefulSet" |
| windmill.workerGroups[1].databaseUrlSecretKey | string | `""` | Key within databaseUrlSecretName holding the database URL. Defaults to "url" when not set. |
| windmill.workerGroups[1].databaseUrlSecretName | string | `""` | windmill.databaseUrlSecretName. |
| windmill.workerGroups[1].deploymentAnnotations | object | `{}` | Annotations to apply to the controller (Deployment/StatefulSet) itself |
| windmill.workerGroups[1].disableUnsharePid | bool | `false` | Set to true for nodes where user namespaces are disabled (e.g., Bottlerocket AMI with max_user_namespaces=0). |
| windmill.workerGroups[1].exposeHostDocker | bool | `false` | SECURITY RISK: mounts the host node's Docker socket into this worker group, giving any script author root-equivalent control of the node's Docker daemon. Trusted, single-tenant use only. Prefer the rootless podman runtime (CONTAINER_RUNTIME=podman on a *-full image, non-root) instead. |
| windmill.workerGroups[1].extraContainers | list | `[]` | Extra sidecar containers |
| windmill.workerGroups[1].extraEnv | list | `[{"name":"NATIVE_MODE","value":"true"},{"name":"SLEEP_QUEUE","value":"200"}]` | Extra environment variables to apply to the pods |
| windmill.workerGroups[1].hostAliases | list | `[]` | Host aliases to apply to the pods (overrides global hostAliases if set) |
| windmill.workerGroups[1].image | string | `""` | Falls back to windmill.image when not set. |
| windmill.workerGroups[1].labels | object | `{}` | Labels to apply to the pods |
| windmill.workerGroups[1].mode | string | `"worker"` |  |
| windmill.workerGroups[1].name | string | `"native"` |  |
| windmill.workerGroups[1].nodeSelector | object | `{}` | Node selector to use for scheduling the pods |
| windmill.workerGroups[1].podSecurityContext | object | `{"runAsNonRoot":false,"runAsUser":0}` | Security context to apply to the container |
| windmill.workerGroups[1].podSecurityContext.runAsNonRoot | bool | `false` | run explicitly as a non-root user. The default is false. |
| windmill.workerGroups[1].podSecurityContext.runAsUser | int | `0` | run as user. The default is 0 for root user |
| windmill.workerGroups[1].privileged | bool | `false` | Not needed for native workers as they use a different memory management and isolation mechanism. |
| windmill.workerGroups[1].replicas | int | `1` |  |
| windmill.workerGroups[1].resources | object | `{"limits":{"memory":"2Gi"}}` | Resource limits and requests for the pods |
| windmill.workerGroups[1].serviceAccountName | string | `""` | Falls back to the global service account when not set, unless windmill.workerGroupsRequireServiceAccount is on, which fails the render instead. |
| windmill.workerGroups[1].tag | string | `""` | Falls back to windmill.tag (then the chart appVersion) when not set. |
| windmill.workerGroups[1].tolerations | list | `[]` | Tolerations to apply to the pods |
| windmill.workerGroups[1].topologySpreadConstraints | list | `[]` |  |
| windmill.workerGroups[1].volumeClaimTemplates | list | `[]` | Volume claim templates. Only applies when controller is "StatefulSet" |
| windmill.workerGroups[1].volumeMounts | list | `[]` |  |
| windmill.workerGroups[1].volumes | list | `[]` |  |
| windmill.workerGroups[2].affinity | object | `{}` | Affinity rules to apply to the pods |
| windmill.workerGroups[2].annotations | object | `{}` | Annotations to apply to the pods |
| windmill.workerGroups[2].automountServiceAccountToken | string | `nil` | Optional, leave unset for a standard install: the ServiceAccount's own setting then applies. Set to false to keep the Kubernetes API token out of this worker group's pods. |
| windmill.workerGroups[2].baseUrl | string | `""` | {windmill.baseProtocol}://{windmill.baseDomain} when not set. |
| windmill.workerGroups[2].command | list | `[]` | command override |
| windmill.workerGroups[2].containerSecurityContext | object | `{}` | Security context to apply to the pod |
| windmill.workerGroups[2].controller | string | `"Deployment"` | Controller to use. Valid options are "Deployment" and "StatefulSet" |
| windmill.workerGroups[2].databaseUrlSecretKey | string | `""` | Key within databaseUrlSecretName holding the database URL. Defaults to "url" when not set. |
| windmill.workerGroups[2].databaseUrlSecretName | string | `""` | windmill.databaseUrlSecretName. |
| windmill.workerGroups[2].disableUnsharePid | bool | `false` | Set to true for nodes where user namespaces are disabled (e.g., Bottlerocket AMI with max_user_namespaces=0). |
| windmill.workerGroups[2].exposeHostDocker | bool | `false` | SECURITY RISK: mounts the host node's Docker socket into this worker group, giving any script author root-equivalent control of the node's Docker daemon. Trusted, single-tenant use only. Prefer the rootless podman runtime (CONTAINER_RUNTIME=podman on a *-full image, non-root) instead. |
| windmill.workerGroups[2].extraContainers | list | `[]` | Extra sidecar containers |
| windmill.workerGroups[2].extraEnv | list | `[]` | Extra environment variables to apply to the pods |
| windmill.workerGroups[2].hostAliases | list | `[]` | Host aliases to apply to the pods (overrides global hostAliases if set) |
| windmill.workerGroups[2].image | string | `""` | Falls back to windmill.image when not set. |
| windmill.workerGroups[2].labels | object | `{}` | Labels to apply to the pods |
| windmill.workerGroups[2].mode | string | `"worker"` |  |
| windmill.workerGroups[2].name | string | `"gpu"` |  |
| windmill.workerGroups[2].nodeSelector | object | `{}` | Node selector to use for scheduling the pods |
| windmill.workerGroups[2].podSecurityContext | object | `{"runAsNonRoot":false,"runAsUser":0}` | Security context to apply to the container |
| windmill.workerGroups[2].podSecurityContext.runAsNonRoot | bool | `false` | run explicitly as a non-root user. The default is false. |
| windmill.workerGroups[2].podSecurityContext.runAsUser | int | `0` | run as user. The default is 0 for root user |
| windmill.workerGroups[2].privileged | bool | `true` | Needed to use proper OOM killer on k8s v1.32+ and use unshare pid for security reasons. |
| windmill.workerGroups[2].replicas | int | `0` |  |
| windmill.workerGroups[2].resources | object | `{"limits":{"memory":"2Gi"}}` | Resource limits and requests for the pods |
| windmill.workerGroups[2].serviceAccountName | string | `""` | Falls back to the global service account when not set, unless windmill.workerGroupsRequireServiceAccount is on, which fails the render instead. |
| windmill.workerGroups[2].tag | string | `""` | Falls back to windmill.tag (then the chart appVersion) when not set. |
| windmill.workerGroups[2].tolerations | list | `[]` | Tolerations to apply to the pods |
| windmill.workerGroups[2].topologySpreadConstraints | list | `[]` |  |
| windmill.workerGroups[2].volumeClaimTemplates | list | `[]` | Volume claim templates. Only applies when controller is "StatefulSet" |
| windmill.workerGroups[2].volumeMounts | list | `[]` |  |
| windmill.workerGroups[2].volumes | list | `[]` |  |

## Keeping the PostgreSQL password secret

If you would prefer to keep the PostgreSQL password or connection string out of the Helm values, there are two different possible approaches:

1. Use `windmill.databaseUrlSecretName` to point at a Secret with a `url` key or another key set with `windmill.databaseUrlSecretKey` that contains the entire database connection string.

2. Use `windmill.databaseUrl` with [Dependent Environment Variables](https://kubernetes.io/docs/tasks/inject-data-application/define-interdependent-environment-variables/) together with `windmill.app.extraEnv` and `windmill.workers.extraEnv`.

An example of the second approach might use Helm values similar to this:

```yaml
windmill:
  databaseUrl: "postgres://windmill:$(DATABASE_PASSWORD)@windmill-postgres/windmill?sslmode=require"

  workers:
    extraEnv:
    - name: DATABASE_PASSWORD
      valueFrom:
        secretKeyRef:
          name: windmill-postgres
          key: password

  app:
    extraEnv:
    - name: DATABASE_PASSWORD
      valueFrom:
        secretKeyRef:
          name: windmill-postgres
          key: password
```

## Keeping the connection string out of the environment

Both approaches above still surface the connection string as a `DATABASE_URL` environment variable in the pod spec, which some compliance baselines disallow regardless of where the value came from. Set `windmill.databaseUrlAsFile` to mount the secret as a file and pass `DATABASE_URL_FILE` instead, so no component renders `DATABASE_URL` at all:

```yaml
windmill:
  databaseUrlSecretName: windmill-database-url
  databaseUrlSecretKey: url
  databaseUrlAsFile: true
```

The secret is projected at `windmill.databaseUrlFilePath` (`/run/secrets/windmill/database-url` by default), read-only, with mode `windmill.databaseUrlFileMode`.

Keep that path out of `/etc`, `/usr`, `/bin`, `/lib` and `/lib64`. nsjail builds each job's filesystem from those worker directories, so a file mounted under one of them is readable by any job, which defeats the isolation on a worker group that runs nsjail. Worker groups in `mode: agent` get no database url at all, as environment variable or as file.

That still consumes a Kubernetes Secret, which lives in etcd unless the cluster encrypts Secrets at rest. To keep the connection string out of etcd entirely, leave `databaseUrlSecretName` and `databaseSecret` unset so the chart mounts nothing of its own, and deliver the file with a volume of your own: the [Secrets Store CSI driver](https://secrets-store-csi-driver.sigs.k8s.io/) without secret syncing, or Vault Agent injection, both write it to a tmpfs in the pod without creating a Secret object. External Secrets is not one of these: it materialises a Kubernetes Secret, so it belongs in the first form above.

This applies to the app, worker groups, indexer and operator. The hub has a switch of its own,
`hub.databaseUrlAsFile`, because it is a separately versioned image: set it only on hub 2.12.0
or later, since an earlier one reads `DATABASE_URL` from the environment only and would start
with no database configured at all. It projects `hub.databaseUrlSecretName`, its own database
being a different one from the server's.

If the connection string has to be decrypted or fetched by your own tooling first, point `windmill.databaseUrlFilePath` at a shared `emptyDir` and render it from an init container, which is also how Vault Agent and the CSI driver deliver secrets:

```yaml
windmill:
  databaseUrlAsFile: true
  databaseUrlFilePath: /run/secrets/windmill/database-url
  app:
    volumes:
      - name: dsn
        emptyDir:
          medium: Memory
    volumeMounts:
      - name: dsn
        mountPath: /run/secrets/windmill
    initContainers:
      - name: decrypt-dsn
        image: <an image carrying your secret tooling>
        command: ["sh", "-c", "sops -d /enc/db.enc > /run/secrets/windmill/database-url"]
        volumeMounts:
          - name: dsn
            mountPath: /run/secrets/windmill
```

Repeat the volume keys for each component you run. With no `databaseUrlSecretName` and no `databaseSecret` the chart mounts nothing of its own at that path, so the volume you supply is the only one there.

If the database credential itself is what you want to eliminate, an AWS RDS or Azure Postgres instance can authenticate the pod's own workload identity instead. Set the password component of the connection string to the sentinel `iamrds` (with `AWS_REGION`) or `entraid` (with `AZURE_TENANT_ID`, `AZURE_CLIENT_ID` and `AZURE_FEDERATED_TOKEN_FILE`) and Windmill Enterprise mints a short-lived token per connection, leaving no long-lived secret to protect.

## Client IP behind the ingress

**Most installs need nothing from this section.** Windmill records a request's client address in audit logs, keys its login rate limit on it, and checks it against token IP allowlists and the instance IP allowlist. With nothing configured, the app believes `X-Forwarded-For` from loopback and the private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `fc00::/7`), where an ingress controller, a Gateway or a cloud load balancer reaches the pods from. So ingress-nginx, Traefik, an AWS ALB or a GKE/Azure load balancer in front of the chart resolves real client addresses out of the box.

**Configure it on the Client IP page.** From Windmill 1.892.0, the trusted proxies, Trust Cloudflare and the client IP header are instance settings, edited under Instance settings → Authentication → Client IP and applied live on every pod, with no restart or `helm upgrade`. The page shows the address recorded for your own request, what is trusted, and any peer sending forwarding headers that is not, with a button to trust it. A peer that is not trusted is also logged once an hour.

**Or manage them as code with the operator.** They are ordinary instance settings, so with `windmill.operator.enabled` they go in `windmill.operator.instanceSpec.global_settings` with the rest of your instance config, the instance IP allowlist included:

```yaml
windmill:
  operator:
    enabled: true
    instanceSpec:
      global_settings:
        base_url: "https://windmill.example.com"
        trusted_proxies: "10.0.0.0/20,10.0.16.0/20"
        trust_cloudflare: false
        # client_ip_header: "CloudFront-Viewer-Address"
        instance_ip_allowlist:
          enabled: true
          allowed: ["203.0.113.0/24"]
          exempt:
            - category: webhooks
```

The operator syncs the whole spec: a setting edited on the page is overwritten, or removed if the spec leaves it out, on the next sync, so let one of the two own these keys. A synced allowlist still needs trust naming your actual proxies, but it skips the page's lockout check (there is no request to check it against), so make sure `allowed` covers the addresses you reach Windmill from.

**Or pin them from Helm.** `windmill.trustedProxies` and `windmill.trustCloudflare: true` set `TRUSTED_PROXIES` and `TRUST_CLOUDFLARE` on the app. A variable that is set wins over both the page and the operator, key by key, and the page shows its value read-only. Use them to have trust in place before the first login, or on Windmill versions before 1.892.0, where they are the only way. Leave them unset to manage trust from the page or the operator. `windmill.clientIpHeader` sets `CLIENT_IP_HEADER` the same way.

Set something only in these cases:

- **Cloudflare in front of the cluster.** Turn on Trust Cloudflare (or pin `windmill.trustCloudflare: true`). Cloudflare's ranges are public, so they are never trusted by default; without it, a Cloudflare edge address is recorded as every client's. It applies to audit logs and login rate limits only: IP allowlists behind Cloudflare see the edge, because any Cloudflare customer's Worker sends from the same ranges and can set `CF-Connecting-IP` when it calls an origin directly. For the same reason, never add Cloudflare's ranges to the trusted proxies (the page refuses them). To use an IP allowlist behind Cloudflare, see [Cloudflare with the instance IP allowlist](#cloudflare-with-the-instance-ip-allowlist).
- **Restricting trust to your actual proxies (recommended with token IP allowlists, required for the instance IP allowlist).** The default trusts every private address, so any pod on the cluster network, a Windmill job included, can name its own client address, an allowlisted one included. A leaked IP-restricted token stays restricted for an outsider, not for someone who can run a job. List the addresses your traffic arrives from as trusted proxies on the page (the app logs a warning and the page shows one until you do), or pin them:

  ```yaml
  windmill:
    # AWS Load Balancer Controller (target-type ip): the ALB's subnets
    trustedProxies: "10.0.0.0/20,10.0.16.0/20"
    # ingress-nginx or Traefik: the pod CIDR their pods get addresses from, e.g.
    # trustedProxies: "10.244.0.0/16"
  ```

- **A CDN that sends the client in a header of its own** (CloudFront's `CloudFront-Viewer-Address`, an nginx `X-Real-IP`). Set that header as the client IP header on the page, so only it is read from a trusted proxy.
- **A load balancer in front of ingress-nginx.** ingress-nginx replaces `X-Forwarded-For` with its own peer unless told to keep it: set `use-forwarded-headers: "true"` and `proxy-real-ip-cidr` to the load balancer's ranges in its ConfigMap.

### Instance IP allowlist

On Enterprise, the same page can refuse every `/api/` request from an address outside a list, with exemptions for webhooks, HTTP routes, push callbacks, public apps, health checks and agent workers. It can be turned on only once the trusted proxies name your actual proxies rather than the private-range default, and the page refuses a save that would leave out your own address.

That check covers saves on the page, not a `helm upgrade` or an operator sync: changing a pinned `windmill.trustedProxies` or the synced trust while the list is on can make your own requests resolve to an address outside it, so open the Client IP page after such a rollout. If you are locked out, turn the list off from the chart and restart the app pods:

```yaml
windmill:
  app:
    extraEnv:
      - name: INSTANCE_IP_ALLOWLIST_DISABLED
        value: "true"
```

Remove it once the list is fixed.

### Cloudflare with the instance IP allowlist

Trust Cloudflare alone does not make IP allowlists work behind Cloudflare: they still see Cloudflare's edge, so an instance IP allowlist refuses every request. Naming `CF-Connecting-IP` as the client IP header fixes that only if the origin can tell your zone's traffic from anyone else's. The header is read from a trusted proxy, and your load balancer or ingress is that proxy: it passes along whatever header a client sent. A client reaching the origin directly, or any Cloudflare customer's Worker (which a firewall limited to Cloudflare's ranges lets in), could then name an allowlisted address.

Make the origin accept only your zone, then name the header:

1. **Cloudflare:** turn on per-hostname [authenticated origin pulls](https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/) with a client certificate from your own CA. Cloudflare's default origin-pull certificate is shared by every Cloudflare customer, so it proves nothing about your zone.
2. **Origin:** require that certificate on every path to the instance:
   - AWS Load Balancer Controller: an ALB trust store holding your CA, then
     `alb.ingress.kubernetes.io/mutual-authentication: '[{"port": 443, "mode": "verify", "trustStore": "<trust store ARN>"}]'`.
     It is a listener setting, so every host in the same ALB group must come through Cloudflare with origin pulls on.
   - ingress-nginx: `nginx.ingress.kubernetes.io/auth-tls-secret` (a Secret holding your CA's `ca.crt`), `auth-tls-verify-client: "on"`.
   Remove any other route to the app, such as a second ingress or a host that is not proxied.
3. **Windmill:** set the client IP header to `CF-Connecting-IP` on the page, or pin it:

   ```yaml
   windmill:
     trustedProxies: "10.0.0.0/20,10.0.16.0/20" # your load balancer's or ingress's addresses
     clientIpHeader: "CF-Connecting-IP"
   ```

Clients that reach Cloudflare over IPv6 arrive with their IPv6 address, so list those in the allowlist too.

## Service accounts

**Most installs need nothing from this section.** By default the chart creates one service account (`serviceAccount`) and every pod runs as it. If you attach no cloud identity to that account and enable none of the three features in the table below, it carries no permissions, and the settings described here can all stay at their defaults.

Read on if the main service account carries a cloud identity (EKS IRSA, GKE Workload Identity, Azure Workload Identity) or one of the chart's Roles, and you do not want jobs to be able to use it.

Jobs run arbitrary user code inside the worker pods, with whatever the worker pod's service account can do. The main service account is the subject of the Roles the chart creates:

| Role | Created when | Grants |
|------|--------------|--------|
| `windmill-operator` | `windmill.operator.enabled` | get/list/watch on the namespace's ConfigMaps and Secrets |
| `windmill-deployment-scaler-role` | `enterprise.createKubernetesAutoscalingRolesAndBindings` | get/patch on Deployments |
| `windmill-smtp-tls-acme` | `windmill.app.smtpTls.acme.enabled` | get/create/update/patch on Secrets |

A worker group that inherits the main service account inherits those grants, and any cloud identity annotated onto it (EKS IRSA, GKE Workload Identity, Azure Workload Identity). Two settings keep the two apart.

**Give the server pods their own account.** `windmill.app.serviceAccountName`, `windmill.indexer.serviceAccountName`, `windmill.operator.serviceAccountName` and `windmill.app.smtpTls.acme.serviceAccountName` each name an existing ServiceAccount for that component, falling back to the main one when empty. Each RoleBinding follows the component that uses it: the operator Role binds to the operator's account, the deployment scaler to the app's, the ACME Role to the ACME job's. The chart only creates the main service account; create the others yourself or through `extraDeploy`.

**Make worker groups fail closed.** With `windmill.workerGroupsRequireServiceAccount: true`, a deployed worker group (one with replicas, or `autoscalingManaged`) that has no `serviceAccountName` fails the render with an error naming the group, instead of silently running as the main account. A group added later cannot inherit the server's identity by omission.

```yaml
serviceAccount:
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/windmill-server

windmill:
  workerGroupsRequireServiceAccount: true
  workerGroups:
    - name: "default"
      replicas: 3
      serviceAccountName: windmill-worker
      automountServiceAccountToken: false
    - name: "native"
      replicas: 1
      serviceAccountName: windmill-worker
      automountServiceAccountToken: false
      extraEnv:
        - name: "NATIVE_MODE"
          value: "true"
        - name: "SLEEP_QUEUE"
          value: "200"

extraDeploy:
  - apiVersion: v1
    kind: ServiceAccount
    metadata:
      name: windmill-worker
```

The check is on the value being set, not on what it names: a group that explicitly names the main service account passes. `automountServiceAccountToken: false` on a worker group keeps the Kubernetes API token out of its pods altogether; workers do not call the Kubernetes API. It does not remove a cloud identity token, which the platform's webhook projects as a separate volume, so a worker that needs no cloud identity should run as an account without those annotations.

`windmill-extra` (LSP, multiplayer) sets no service account and runs as the namespace's `default` one. The hub follows `hub.serviceAccount.name`.

