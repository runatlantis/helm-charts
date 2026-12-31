# Atlantis

[Atlantis](https://www.runatlantis.io/) is a tool for safe collaboration on [Terraform](https://www.terraform.io/) repositories.

## Maintainers

| Name | Email | URL |
| ---- | ------ | --- |
| lkysow |  |  |
| jamengual |  |  |
| chenrui333 |  |  |
| nitrocode |  |  |
| genpage |  |  |
| gmartinez-sisti |  |  |

## Links

- [Introduction](#introduction)
- [Prerequisites](#prerequisites)
- [Usage](#usage)
  - [Install Helm Chart](#install-helm-chart)
- [Required Configuration](#required-configuration)
- [Additional manifests](#additional-manifests)
- [Trusting additional CA certificates](#trusting-additional-ca-certificates)
- [Security context](#security-context)
- [Values](#values)
- [Upgrading](#upgrading)
- [Testing the Deployment](#testing-the-deployment)
- [Update documentation](#update-documentation)
- [Run unit tests](#run-unit-tests)

## Introduction

This chart creates a single pod in a StatefulSet running Atlantis. Atlantis persists Terraform [plan files](https://www.terraform.io/docs/commands/plan.html) and [lockfiles](https://www.terraform.io/docs/state/locking.html) to disk for the duration of a Pull/Merge Request. These files are stored in a PersistentVolumeClaim to survive Pod failures.

## Prerequisites

- Kubernetes 1.9+
- PersistentVolume support

## Usage

The chart is distributed as an [OCI Artifact](https://helm.sh/docs/topics/registries/) as well as via a traditional [Helm Repository](https://helm.sh/docs/topics/chart_repository/).

- OCI Artifact: `oci://ghcr.io/runatlantis/charts/atlantis`
- Helm Repository: `https://runatlantis.github.io/helm-charts` with chart `atlantis`

The installation instructions use the OCI registry. Refer to the [`helm repo`](https://helm.sh/docs/helm/helm_repo/) command documentation for information on installing charts via the traditional repository.

### Install Helm Chart

```console
helm install [RELEASE_NAME] oci://ghcr.io/runatlantis/charts/atlantis
```

## Required Configuration

In order for Atlantis to start and run successfully:

1. At least one of the following sets of credentials must be defined:
    - `github`
    - `gitea`
    - `gitlab`
    - `bitbucket`
    - `azuredevops`

    Refer to [values.yaml](/charts/atlantis/values.yaml) for detailed examples.
    They can also be provided directly through a Kubernetes `Secret`, use the variable `vcsSecretName` to reference it.

1. Supply a value for `orgAllowlist`, e.g. `github.com/myorg/*`.

1. Set `defaultTFVersion`, e.g. `1.5.7`, so Atlantis downloads that version (for OpenTofu, also set `defaultTFDistribution: opentofu`). The default image includes neither, and Atlantis exits at startup without one. The chart refuses to render if the version is missing and no other value could provide the version or the binary.

## Additional manifests

It is possible to add additional manifests into a deployment, to extend the chart. One of the reason is to deploy a manifest specific to a cloud provider ( BackendConfig on GKE for example ).

```yaml
extraManifests:
  - apiVersion: cloud.google.com/v1beta1
    kind: BackendConfig
    metadata:
      name: ".Release.Name-test"
    spec:
      securityPolicy:
        name: "gcp-cloud-armor-policy-test"
```

## High Availability and Sticky Sessions

When running multiple replicas, enable sticky sessions to keep the browser session (including WebSocket upgrades) routed to the same Atlantis pod.

- Service-level stickiness (ClientIP):

```yaml
service:
  sessionAffinity: ClientIP
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 10800
```

- If using NGINX Ingress, consider cookie-based affinity and longer WS timeouts:

```yaml
ingress:
  annotations:
    nginx.ingress.kubernetes.io/affinity: "cookie"
    nginx.ingress.kubernetes.io/affinity-mode: "persistent"
    nginx.ingress.kubernetes.io/session-cookie-name: "route"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
```

- If using Gateway API, you can enable cookie persistence via an extra manifest (controller support required):

```yaml
extraManifests:
  - apiVersion: gateway.networking.x-k8s.io/v1alpha1
    kind: XBackendTrafficPolicy
    metadata:
      name: atlantis-session-persistence
      namespace: ".Release.Namespace"
    spec:
      targetRefs:
        - group: ""
          kind: Service
          name: atlantis
      sessionPersistence:
        type: Cookie
        sessionName: atlantis-session
        idleTimeout: 1h
        absoluteTimeout: 24h
        cookieConfig:
          lifetimeType: Session
```

Optionally, set `service.internalTrafficPolicy: Local` or `Cluster` depending on your environment and how you want internal routing handled.

## Authenticating the Web UI with OIDC

Atlantis itself only ships HTTP Basic Auth (`basicAuth`) for the web UI. To put the UI behind an OIDC identity provider (Okta, Google, Entra ID, Keycloak, ...) you have two common options.

### Option 1: OIDC at the ingress / load balancer

If your ingress controller can perform OIDC itself, this is the least moving parts. For example, the AWS Load Balancer Controller can authenticate directly on the ALB via the `alb.ingress.kubernetes.io/auth-*` annotations. A full ALB IngressGroup example (one Ingress for the VCS webhooks, one for the OIDC-protected UI) is in [#346](https://github.com/runatlantis/helm-charts/issues/346).

### Option 2: An [oauth2-proxy](https://github.com/oauth2-proxy/oauth2-proxy) sidecar

This is portable across ingress controllers and clouds. The proxy runs alongside Atlantis, terminates the OIDC flow, and forwards authenticated requests to Atlantis on `localhost`.

The key thing to get right is that **VCS webhooks must not go through the auth proxy** — the webhook sender cannot complete an interactive login. So:

- Keep the default `service` port pointed at Atlantis (`targetPort: 4141`) and send webhooks there directly.
- Add an extra service port that targets the proxy, and route only the browser-facing UI host/path to it.

Run the proxy as a native sidecar (`initContainers` with `restartPolicy: Always`, supported since the chart version that allows `restartPolicy` on containers) so it shares the Pod lifecycle, or as a plain `extraContainers` entry on older versions:

```yaml
# Expose the proxy on a second service port; webhooks keep using the default port -> 4141.
service:
  extraPorts:
    - name: atlantis-ui
      port: 8080
      protocol: TCP
      targetPort: oauth2-proxy

# Native sidecar (requires restartPolicy support). Use extraContainers instead on older charts.
initContainers:
  - name: oauth2-proxy
    # renovate: image=oauth2-proxy/oauth2-proxy
    image: quay.io/oauth2-proxy/oauth2-proxy:v7.15.3-alpine
    restartPolicy: Always
    args:
      - --config=/etc/oauth2-proxy/oauth2-proxy.cfg
    env:
      - name: OAUTH2_PROXY_CLIENT_ID
        valueFrom:
          secretKeyRef:
            name: atlantis-oidc
            key: client-id
      - name: OAUTH2_PROXY_CLIENT_SECRET
        valueFrom:
          secretKeyRef:
            name: atlantis-oidc
            key: client-secret
      # 32-byte cookie secret, e.g. `openssl rand -base64 32 | head -c 32 | base64`
      - name: OAUTH2_PROXY_COOKIE_SECRET
        valueFrom:
          secretKeyRef:
            name: atlantis-oidc
            key: cookie-secret
    ports:
      - name: oauth2-proxy
        containerPort: 4180
        protocol: TCP
    volumeMounts:
      - name: oauth2-proxy-config
        mountPath: /etc/oauth2-proxy
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      runAsNonRoot: true
      capabilities:
        drop: [ALL]

extraVolumes:
  - name: oauth2-proxy-config
    configMap:
      name: oauth2-proxy-config
```

Provide the proxy config via your own ConfigMap (here through `extraManifests`). The example below targets Okta; swap `oidc_issuer_url` for your provider:

```yaml
extraManifests:
  - apiVersion: v1
    kind: ConfigMap
    metadata:
      name: oauth2-proxy-config
    data:
      oauth2-proxy.cfg: |
        provider="oidc"
        oidc_issuer_url="https://<your-org>.okta.com"
        # Atlantis listens on the service targetPort (4141 by default).
        upstreams=["http://localhost:4141"]
        http_address=":4180"
        redirect_url="https://atlantis.example.com/oauth2/callback"
        email_domains="*"
        cookie_secure="true"
        reverse_proxy="true"
        skip_provider_button="true"
        code_challenge_method="S256"
        # Optionally restrict access to specific IdP groups:
        # oidc_groups_claim="groups"
        # allowed_groups=["atlantis-admins"]
```

Then point the browser-facing Ingress host at the `atlantis-ui` service port (`8080`) while the webhook URL configured in your VCS continues to hit the default port. If you prefer a single port instead, route everything through the proxy and let webhooks bypass auth with `skip_auth_routes=["POST=^/events$"]`.

## Trusting additional CA certificates

To keep the public CAs and append your own, see the [custom CA certificates guide](guides/custom-ca-certificates.md).

## Security context

The chart defaults to a security context that satisfies most of the Kubernetes [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) `restricted` profile:

- The container drops all capabilities and disallows privilege escalation. Container runtimes grant around a dozen capabilities by default and allow privilege escalation, so both are real restrictions; Atlantis is an HTTP server that shells out to Terraform and needs neither.
- Both the pod and the container request the `RuntimeDefault` seccomp profile. Unless your kubelet runs with `--seccomp-default`, containers are otherwise `Unconfined`.

The pod has pinned `runAsUser: 100` since long before this, and that is unchanged. `runAsNonRoot` is deliberately left unset: the uid is already a non-root value, so asserting it adds nothing at runtime, while it would make the rendered manifest invalid for anyone who overrides `statefulSet.securityContext.runAsUser` to `0`.

If a custom `repoConfig` workflow turns out to need a capability, override `containerSecurityContext.capabilities` to add it back. Writing outside the paths Atlantis owns is the case most likely to need one, since container runtimes grant `DAC_OVERRIDE` by default and this drops it.

To run with `readOnlyRootFilesystem`, see the [read-only root filesystem guide](guides/read-only-root-filesystem.md).

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| affinity | object | `{}` |  |
| allowDraftPRs | bool | `false` | Enables atlantis to run on a draft Pull Requests. |
| allowForkPRs | bool | `false` | Enables atlantis to run on a fork Pull Requests. |
| api | object | `{}` | Optionally specify an API secret to enable the API. Check values.yaml for examples. |
| apiSecretName | string | `""` | If managing secrets outside the chart for the API secret, use this variable to reference the secret name. The key containing the secret must be called 'apisecret'. |
| atlantisDataDirectory | string | `"/atlantis-data"` | Path to the data directory for the volumeMount. |
| atlantisUrl | string | `""` | An option to override the atlantis url, if not using an ingress, set it to the external IP. When unset and the ingress is enabled, it is derived from the first entry of ingress.hosts or from ingress.host. Check values.yaml for examples. |
| aws | object | `{}` | To specify AWS credentials to be mapped to ~/.aws or to aws.directory. Check values.yaml for examples. |
| awsSecretName | string | `""` | To reference an already existing Secret object with AWS credentials |
| azuredevops | object | `{}` | If using Azure DevOps, please enter your values as follows. The 'hostname' key is exclusive to self-hosted Azure DevOps Server installations. The chart will perform the base64 encoding for you for values that are stored in secrets. Check values.yaml for examples. |
| basicAuth | object | `{"password":"","username":""}` | Optionally specify an username and a password for basic authentication. |
| basicAuthSecretName | string | `""` | If managing secrets outside the chart for the Basic Auth secret, use this variable to reference the secret name. |
| bitbucket | object | `{}` | If using Bitbucket, there are two approaches: Bitbucket Server, deployed in your own infrastructure and Cloud available at (https://Bitbucket.org). The chart will perform the base64 encoding for you for values that are stored in secrets. Check values.yaml for examples. |
| command | list | `[]` | Override the command field of the Atlantis container. |
| commonLabels | object | `{}` | Common Labels for all resources created by this chart. |
| config | string | `""` | Override atlantis main configuration by config map, ref: https://www.runatlantis.io/docs/using-slack-hooks.html#configuring-atlantis. Check values.yaml for examples. |
| containerPort | int | `0` | [optional] Define the port you would like atlantis to run on. When 0, the value of service.targetPort is used. |
| containerSecurityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"seccompProfile":{"type":"RuntimeDefault"}}` | Security context for the atlantis container. `readOnlyRootFilesystem` is left off by default because Atlantis writes to its home directory at runtime (`~/.git-credentials`, `~/.gitconfig`). Setting it to true is supported and the StatefulSet then mounts emptyDir volumes at /home/atlantis and /tmp for you -- see guides/read-only-root-filesystem.md in the chart. |
| customPem | string | `""` | Allows to override the /etc/ssl/certs/ca-certificates.cer with your custom one. You have to create a secret with the specified name. |
| dataStorage | string | `""` | DEPRECATED - Disk space available to check out repositories. Example: 5Gi. |
| defaultTFDistribution | string | `"terraform"` | Sets the default terraform distribution to use. Can be set to terraform or opentofu. |
| defaultTFVersion | string | `""` | Sets the default terraform version to be used in atlantis server. Required with the default image, which does not include Terraform or OpenTofu, unless the version or the binary is provided another way. Check values.yaml for examples. |
| disableApply | bool | `false` | Disables running `atlantis apply` regardless of which flags are sent with it. |
| disableApplyAll | bool | `false` | Disables running `atlantis apply` without any flags. |
| disableRepoLocking | bool | `false` | Stops atlantis locking projects and or workspaces when running terraform. |
| dnsConfig | object | `{}` | Optionally specify dnsConfig for the Atlantis pod. May be an object, or a string with Go template directives that renders to an object (evaluated via tpl). Check values.yaml for examples. |
| dnsPolicy | string | `"ClusterFirst"` | Optionally specify dnsPolicy parameter to specify a DNS policy for a pod Check https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/#pod-s-dns-policy |
| enableDiffMarkdownFormat | bool | `false` | Use Diff Markdown Format for color coding diffs. |
| enableKubernetesBackend | bool | `false` | Optionally deploy rbac to allow for the serviceAccount to manage terraform state via the kubernetes backend. |
| environment | object | `{}` | Environment values to add to the Atlantis pod. Check values.yaml for examples. |
| environmentRaw | list | `[]` | Optionally specify additional environment variables in raw yaml format. Useful to specify variables refering to k8s objects. Check values.yaml for examples. |
| environmentSecrets | list | `[]` | Optionally specify additional environment variables to be populated from Kubernetes secrets. Useful for passing in TF_VAR_foo or other secret environment variables from Kubernetes secrets. Set `secretKeyRef.optional: true` to let the pod start even if the secret or the key does not exist. Check values.yaml for examples. |
| extraAnnotations | object | `{}` | These annotations will be added to all the resources. Check values.yaml for examples. |
| extraArgs | list | `[]` | Optionally specify extra arguments for the Atlantis pod. Check values.yaml for examples. |
| extraContainers | list | `[]` | Optionally specify extra containers for the Atlantis pod. May be a list, or a string with Go template directives that renders to a list (evaluated via tpl). Check values.yaml for examples. |
| extraManifests | list | `[]` | Optionally specify additional manifests to be created. Check values.yaml for examples. |
| extraPath | string | `""` | Additional path (`:` separated) that will be appended to the system `PATH` environment variable. |
| extraVolumeMounts | list | `[]` | Optionally specify additional volume mounts for the container. Check values.yaml for examples. |
| extraVolumes | list | `[]` | Optionally specify additional volumes for the pod. May be a list, or a string with Go template directives that renders to a list (evaluated via tpl). Check values.yaml for examples. |
| fullnameOverride | string | `""` | Provide a name to substitute for the full names of resources. |
| gitconfig | string | `""` | When referencing Terraform modules in private repositories, it may be helpful (necessary?) to use redirection in a .gitconfig. Check values.yaml for examples. |
| gitconfigReadOnly | bool | `true` | When true gitconfig file is mounted as read only. When false, the gitconfig value will be copied to '/home/atlantis/.gitconfig' before starting the atlantis process, instead of being mounted as a file. |
| gitconfigSecretName | string | `""` | If managing secrets outside the chart for the gitconfig, use this variable to reference the secret name |
| gitea | object | `{}` | If using Gitea, please enter your values as follows. The 'baseUrl' key is exclusive to self-hosted Gitea installations. The chart will perform the base64 encoding for you for values that are stored in secrets. Check values.yaml for examples. |
| github | object | `{}` | If using GitHub, please enter your values as follows. The chart will perform the base64 encoding for values that are stored in secrets. The 'hostname' key is exclusive to GitHub Enterprise installations. The 'org' key is used to restrict which GitHub org Atlantis will respond to. Check values.yaml for examples. |
| githubApp | object | `{}` | If using a GitHub App, please enter your values as follows. The chart will perform the base64 encoding for you for values that are stored in secrets. installationId is necessary when there are multiple installs of the Github App. Check values.yaml for examples. |
| gitlab | object | `{}` | If using GitLab, please enter your values as follows. The 'hostname' key is exclusive to GitLab Enterprise installations. The chart will perform the base64 encoding for you for values that are stored in secrets. Check values.yaml for examples. |
| googleServiceAccountSecrets | list | `[]` | Optionally specify google service account credentials as Kubernetes secrets. If you are using the terraform google provider you can specify the credentials as "${file("/var/secrets/some-secret-name/key.json")}". Check values.yaml for examples. |
| hidePrevPlanComments | bool | `false` | Enables atlantis to hide previous plan comments. |
| hideUnchangedPlanComments | bool | `false` | Enables atlantis to hide no-changes plan comments from the pull request. |
| hostAliases | list | `[]` | Optionally specify hostAliases for the Atlantis pod. Check values.yaml for examples. |
| hostNetwork | bool | `false` |  |
| image.pullPolicy | string | `"Always"` |  |
| image.repository | string | `"ghcr.io/runatlantis/atlantis"` |  |
| image.tag | string | `""` | If not set appVersion field from Chart.yaml is used |
| imagePullSecrets | list | `[]` | Optionally specify an array of imagePullSecrets. Secrets must be manually created in the namespace. ref: https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/. Check values.yaml for examples. |
| ingress.annotations | object | `{}` | Check values.yaml for examples. |
| ingress.enabled | bool | `true` |  |
| ingress.host | string | `""` |  |
| ingress.hosts | list | `[]` | Used when several hosts are required. Check values.yaml for examples. |
| ingress.ingressClassName | string | `nil` |  |
| ingress.labels | object | `{}` |  |
| ingress.path | string | `"/*"` | Use / for nginx. |
| ingress.pathType | string | `"ImplementationSpecific"` |  |
| ingress.paths | list | `[]` | Used when several paths under the same host, with different backend services, are required. Check values.yaml for examples. |
| ingress.tls | list | `[]` | Check values.yaml for examples. |
| initConfig.containerSecurityContext | object | `{}` | Security context for the container. |
| initConfig.enabled | bool | `false` | Install providers/plugins into a path shared with the Atlantis pod. |
| initConfig.image | string | `"alpine:latest"` |  |
| initConfig.pullPolicy | string | `"IfNotPresent"` |  |
| initConfig.resources | object | `{}` | Resources for the init-config container, e.g. when a ResourceQuota requires every container to set cpu and memory. Check values.yaml for examples. |
| initConfig.script | string | Check values.yaml. | Script to run on the init container. |
| initConfig.sharedDir | string | `"/plugins"` | SharedDir is set as env var INIT_SHARED_DIR. |
| initConfig.sharedDirReadOnly | bool | `true` |  |
| initConfig.sizeLimit | string | `"300Mi"` | Size for the shared volume. |
| initConfig.workDir | string | `"/tmp"` |  |
| initContainers | list | `[]` | Optionally specify init containers manifests to be added to the Atlantis pod. Check values.yaml for examples. May be a list, or a string with Go template directives that renders to a list (evaluated via tpl). |
| lifecycle | object | `{}` | Set lifecycle hooks. https://kubernetes.io/docs/tasks/configure-pod-container/attach-handler-lifecycle-event/. |
| livenessProbe.enabled | bool | `true` |  |
| livenessProbe.failureThreshold | int | `5` |  |
| livenessProbe.initialDelaySeconds | int | `5` |  |
| livenessProbe.path | string | `"/healthz"` | HTTP path for the liveness probe. |
| livenessProbe.periodSeconds | int | `60` | We only need to check every 60s since Atlantis is not a high-throughput service. |
| livenessProbe.scheme | string | `"HTTP"` |  |
| livenessProbe.successThreshold | int | `1` |  |
| livenessProbe.timeoutSeconds | int | `5` |  |
| loadEnvFromConfigMaps | list | `[]` | Optionally specify additional Kubernetes ConfigMaps to load environment variables from. All key-value pairs within these ConfigMaps will be set as environment variables. Note that any variables set here will be ignored if also defined in the env block of the atlantis statefulset. For example, providing ATLANTIS_ALLOW_FORK_PRS here and defining a value for allowForkPRs will result in the allowForkPRs value being used. Entries are either a ConfigMap name or an object with a `name` and an `optional` flag. Set `optional: true` to let the pod start even if the ConfigMap does not exist. Check values.yaml for examples. |
| loadEnvFromSecrets | list | `[]` | Optionally specify additional Kubernetes secrets to load environment variables from. All key-value pairs within these secrets will be set as environment variables. Note that any variables set here will be ignored if also defined in the env block of the atlantis statefulset. For example, providing ATLANTIS_GH_USER here and defining a value for github.user will result in the github.user value being used. Entries are either a secret name or an object with a `name` and an `optional` flag. Set `optional: true` to let the pod start even if the secret does not exist. Check values.yaml for examples. |
| lockingDbType | string | `""` | Set the desired Locking DB type Accepts boltdb or redis. |
| logLevel | string | `""` | Specify the log level for Atlantis. Accepts: debug, info, warn, or error. |
| nameOverride | string | `""` | Provide a name to substitute for the name of the chart. |
| netrc | string | `""` | When referencing Terraform modules in private repositories or registries (such as Artfactory) configuing a .netrc file for authentication may be required. Check values.yaml for examples. |
| netrcSecretName | string | `""` | If managing secrets outside the chart for the netrc file, use this variable to reference the secret name |
| nodeSelector | object | `{}` |  |
| orgAllowlist | string | `"<replace-me>"` | Replace this with your own repo allowlist. |
| orgWhitelist | string | `"<deprecated>"` | Deprecated in favor of orgAllowlist. |
| podDisruptionBudget.annotations | object | `{}` | Additional annotations to add to the PodDisruptionBudget. |
| podDisruptionBudget.enabled | bool | `false` | Whether to create a PodDisruptionBudget for Atlantis. |
| podDisruptionBudget.labels | object | `{}` | Additional labels to add to the PodDisruptionBudget. |
| podDisruptionBudget.maxUnavailable | string | `""` | Maximum number or percentage of pods that can be unavailable. When set, it takes precedence over minAvailable. Mutually exclusive with minAvailable. |
| podDisruptionBudget.minAvailable | int | `1` | Minimum number or percentage of pods that must remain available. Used when maxUnavailable is not set. Mutually exclusive with maxUnavailable. |
| podMonitor | object | `{"enabled":false,"interval":"30s","metricRelabeling":[]}` | Enable this if you're using Google Managed Prometheus. |
| podTemplate.annotations | object | `{}` | Annotations for the Atlantis pod. Values may contain Go template directives (evaluated via tpl). Check values.yaml for examples. |
| podTemplate.labels | object | `{}` |  |
| readinessProbe.enabled | bool | `true` |  |
| readinessProbe.failureThreshold | int | `5` |  |
| readinessProbe.initialDelaySeconds | int | `5` |  |
| readinessProbe.path | string | `"/healthz"` | HTTP path for the readiness probe. `/readyz` (Atlantis v0.44.0+) also checks the locking backend, e.g. Redis, and returns 503 when it is unreachable. |
| readinessProbe.periodSeconds | int | `60` |  |
| readinessProbe.scheme | string | `"HTTP"` |  |
| readinessProbe.successThreshold | int | `1` |  |
| readinessProbe.timeoutSeconds | int | `5` |  |
| redis | object | `{}` | Configure Redis Locking DB. lockingDbType value must be redis for the config to take effect. Check values.yaml for examples. |
| redisSecretName | string | `""` | When managing secrets outside the chart for the Redis secret, use this variable to reference the secret name. |
| redisSecretPasswordKey | string | `"password"` | Key within the existing Redis secret that contains the password value. |
| replicaCount | int | `1` | Replica count for Atlantis pods. |
| repoConfig | string | `""` | Use Server Side Repo Config, ref: https://www.runatlantis.io/docs/server-side-repo-config.html. Check values.yaml for examples. |
| resources | object | `{}` | Resources for Atlantis. Check values.yaml for examples. |
| route.main.additionalRules | list | `[]` |  |
| route.main.annotations | object | `{}` |  |
| route.main.apiVersion | string | `"gateway.networking.k8s.io/v1"` | Set the route apiVersion, e.g. gateway.networking.k8s.io/v1 or gateway.networking.k8s.io/v1alpha2 |
| route.main.enabled | bool | `false` | Enables or disables the route |
| route.main.filters | list | `[]` |  |
| route.main.hostnames | list | `[]` |  |
| route.main.httpsRedirect | bool | `false` |  |
| route.main.kind | string | `"HTTPRoute"` | Set the route kind |
| route.main.labels | object | `{}` |  |
| route.main.matches[0].path.type | string | `"PathPrefix"` |  |
| route.main.matches[0].path.value | string | `"/"` |  |
| route.main.parentRefs | list | `[]` |  |
| secret.annotations | object | `{}` | Annotations for the Secrets. Check values.yaml for examples. |
| service.annotations | object | `{}` |  |
| service.externalTrafficPolicy | string | `nil` |  |
| service.extraPorts | list | `[]` | [optional] Additional ports to expose on the service, e.g. for an auth proxy sidecar. Each entry is a standard Service port object. |
| service.internalTrafficPolicy | string | `nil` | [optional] Internal traffic policy for the Service. One of: Cluster, Local. |
| service.loadBalancerIP | string | `nil` |  |
| service.loadBalancerSourceRanges | list | `[]` |  |
| service.nodePort | string | `nil` |  |
| service.port | int | `80` |  |
| service.portName | string | `"atlantis"` |  |
| service.sessionAffinity | string | `nil` | [optional] Kubernetes Service sessionAffinity setting. One of: ClientIP, None. |
| service.sessionAffinityConfig | object | `nil` | [optional] Kubernetes Service sessionAffinityConfig. Only applicable when sessionAffinity=ClientIP. |
| service.targetPort | int | `4141` | [optional] Define the port you would like atlantis to run on. Defaults to 4141. |
| service.type | string | `"NodePort"` |  |
| serviceAccount.annotations | object | `{}` | Annotations for the Service Account. Check values.yaml for examples. |
| serviceAccount.create | bool | `true` | Specifies whether a ServiceAccount should be created. |
| serviceAccount.mount | bool | `true` | Set the `automountServiceAccountToken` field on the pod template spec. If false, no kubernetes service account token will be mounted to the pod. |
| serviceAccount.name | string | `nil` | The name of the ServiceAccount to use. If not set and create is true, a name is generated using the fullname template. |
| serviceAccountSecrets | object | `{}` | To keep backwards compatibility only. Deprecated (see googleServiceAccountSecrets). To be used for mounting credential files (when using google provider). Check values.yaml for examples. |
| servicemonitor.additionalLabels | object | `{}` | Prometheus ServiceMonitor labels. |
| servicemonitor.auth.basicAuth | object | `{"enabled":false}` | If auth is enabled on Atlantis, use one of the following mechanism. |
| servicemonitor.auth.basicAuth.enabled | bool | `false` | Authentication from the secret generated with the basicAuth values,   or from basicAuthSecretName when it is set.   This will reference the username and password keys of that secret. |
| servicemonitor.auth.externalSecret.enabled | bool | `false` | Authentication based on an external secret |
| servicemonitor.auth.externalSecret.keys | object | `{}` | Check values.yaml for examples. |
| servicemonitor.auth.externalSecret.name | string | `""` |  |
| servicemonitor.enabled | bool | `false` | To enable a Prometheus servicemonitor, set enabled to true,   and enable the metrics in this file's repoConfig   by setting a value for metrics.prometheus.endpoint. |
| servicemonitor.interval | string | `"30s"` |  |
| servicemonitor.metricRelabelings | list | `[]` | Optional metric relabelings to drop or modify metrics. |
| servicemonitor.path | string | `"/metrics"` |  |
| sharePlanDir | string | `""` | Path to a directory to store Terraform plan files, decoupled from the data directory. When unset, plan files stay in the data directory and ATLANTIS_SHARE_PLAN_DIR is not set. When sharePlanDirVolumeClaim.enabled is true and this is unset, defaults to /atlantis-plans. |
| sharePlanDirVolumeClaim.accessModes | list | `["ReadWriteMany"]` | Access modes for the sharePlanDir volume. Use ReadWriteMany for multi-replica deployments. |
| sharePlanDirVolumeClaim.enabled | bool | `false` | Enable a separate PersistentVolumeClaim mounted at sharePlanDir. When true and sharePlanDir is unset, sharePlanDir defaults to /atlantis-plans. |
| sharePlanDirVolumeClaim.storage | string | `"5Gi"` | Disk space available for plan file storage. |
| sharePlanDirVolumeClaim.storageClassName | string | `""` | Storage class name (if possible, use a resizable one). |
| sharePlanDirVolumeClaim.volumeAttributesClassName | string | `""` | Volume attributes class name. |
| statefulSet.annotations | object | `{}` |  |
| statefulSet.labels | object | `{}` |  |
| statefulSet.priorityClassName | string | `""` |  |
| statefulSet.runtimeClassName | string | `""` | Name of the [RuntimeClass](https://kubernetes.io/docs/concepts/containers/runtime-class/) used to run the pod, e.g. `sysbox-runc`. |
| statefulSet.securityContext.fsGroup | int | `1000` |  |
| statefulSet.securityContext.fsGroupChangePolicy | string | `"OnRootMismatch"` |  |
| statefulSet.securityContext.runAsUser | int | `100` | It is not recommended to run atlantis as root. |
| statefulSet.securityContext.seccompProfile.type | string | `"RuntimeDefault"` |  |
| statefulSet.shareProcessNamespace | bool | `false` | Option to share process namespace with atlantis container. |
| statefulSet.updateStrategy | object | `{}` |  |
| storageClassName | string | `""` | DEPRECATED - Storage class name for Atlantis disk. |
| terminationGracePeriodSeconds | int | `3600` | Termination grace period in seconds. On SIGTERM, Atlantis stops accepting new pull request commands and waits for the running ones to finish, then exits. Anything still running after this time is killed, which can leave state locks behind or an apply half done, so keep it longer than your longest apply. An idle Atlantis exits right away. Set to null to use the Kubernetes default (30 seconds). |
| terraformrc | string | `""` | Terraform CLI configuration file mounted at `~/.terraformrc`, e.g. to authenticate with private module registries or to use a provider network mirror. OpenTofu also reads this file when `~/.tofurc` does not exist. Do not combine with `--tfe-token` (`ATLANTIS_TFE_TOKEN`): Atlantis then writes its own `~/.terraformrc` and fails to start if the file has different contents. Add a `credentials` block here instead. Check values.yaml for examples. |
| terraformrcSecretName | string | `""` | If managing secrets outside the chart for the terraformrc file, use this variable to reference the secret name. Mutually exclusive with `terraformrc`. The key containing the file contents must be called 'terraformrc'. |
| test.annotations | object | `{}` |  |
| test.enabled | bool | `true` | Enables test container. |
| test.image | string | `"bats/bats"` |  |
| test.imageTag | string | `"1.9.0"` |  |
| tlsSecretName | string | `""` | TLS Secret Name for Atlantis pod. |
| tolerations | list | `[]` |  |
| topologySpreadConstraints | list | `[]` | You can use topology spread constraints to control how Pods are spread across your cluster among failure-domains such as regions, zones, nodes, and other user-defined topology domains. (requires Kubernetes >= 1.19). Check values.yaml for examples. |
| vcsSecretName | string | `""` | If managing secrets outside the chart for the webhook, use this variable to reference the secret name |
| volumeClaim.accessModes[0] | string | `"ReadWriteOnce"` |  |
| volumeClaim.dataStorage | string | `"5Gi"` | Disk space available to check out repositories. |
| volumeClaim.enabled | bool | `true` |  |
| volumeClaim.storageClassName | string | `""` | Storage class name (if possible, use a resizable one). |
| volumeClaim.volumeAttributesClassName | string | `""` | Volume attributes class name. |
| webhook_ingress.annotations | object | `{}` | Check values.yaml for examples. |
| webhook_ingress.enabled | bool | `false` | When true creates a secondary webhook. |
| webhook_ingress.host | string | `""` |  |
| webhook_ingress.hosts | list | `[]` | Used when several hosts are required. Check values.yaml for examples. |
| webhook_ingress.ingressClassName | string | `nil` |  |
| webhook_ingress.labels | object | `{}` |  |
| webhook_ingress.path | string | `"/*"` | Use / for nginx. |
| webhook_ingress.pathType | string | `"ImplementationSpecific"` |  |
| webhook_ingress.paths | list | `[]` | Used when several paths under the same host, with different backend services, are required. Check values.yaml for examples. |
| webhook_ingress.tls | list | `[]` | TLS configuration. Check values.yaml for examples. |

## Upgrading

See the [upgrading guide](guides/upgrading.md) for notes on upgrading between major versions.

## Testing the Deployment

To perform a smoke test of the deployment (i.e. ensure that the Atlantis UI is up and running):

1. Install the chart. Supply your own values file or use `test-values.yaml`, which has a minimal set of values required in order for Atlantis to start.

    ```bash
    helm install -f test-values.yaml my-atlantis oci://ghcr.io/runatlantis/charts/atlantis --debug
    ```

1. Run the tests:

    ```bash
    helm test my-atlantis
    ```

## Update documentation

Documentation is auto-generated using [helm-docs](https://github.com/norwoodj/helm-docs).

To update run the following (from the root path of the repository):

1. If required, update `charts/atlantis/README.md.gotmpl`
2. Run `make docs`

## Run unit tests

From the root of the repository, run:

```sh
make unit-test-run-atlantis
```
