# technitium

A Helm chart for [Technitium DNS Server](https://technitium.com/dns/): recursive and authoritative DNS,
blocklists, encrypted protocols (DoT, DoH, DoQ) and a web console.

## Origin and licence

Restored from the latest available copy of `https://github.com/Bugs5382/helm-technitium-chart` after that
GitHub account disappeared. If it comes back, this will become a proper fork. The chart is MIT licensed,
copyright Shane & Contributors; see [LICENSE](LICENSE).

## Install

```bash
helm repo add darylgraham https://darylgraham.github.io/charts
helm repo update
helm install technitium darylgraham/technitium --namespace dns --create-namespace
```

By default this creates a 2Gi volume, a `LoadBalancer` Service for DNS on port 53 (`technitium-dns`) and a
`ClusterIP` Service for the web console (`technitium-web`).

The pod runs as a non-root user and sets the `net.ipv4.ip_unprivileged_port_start` sysctl so it can listen
on port 53.

### Admin password

The chart generates a password for the `admin` user. Print it with:

```bash
kubectl get secret --namespace dns technitium-admin -o jsonpath="{.data.password}" | base64 --decode; echo
```

Then reach the console at <http://127.0.0.1:5380> through:

```bash
kubectl port-forward --namespace dns svc/technitium-web 5380:5380
```

Resource names above assume the release is called `technitium`. A release name that contains `technitium`
is used as it is (`technitium-primary` gives `technitium-primary-admin`); any other gives
`<release>-technitium-...`.

The generated password is kept across `helm upgrade`. Tools that render with `helm template` (Argo CD, for
example) cannot read the existing Secret and would generate a new one each time, so use your own Secret
there:

```yaml
config:
  existingSecret: technitium-admin-password
  passwordKey: password
```

### Uninstalling and keeping data

`helm uninstall` deletes the volume claim and admin Secret that the chart created, so zones and settings can
be lost. Back them up first.

To keep data independent of the release, create a claim yourself and name it in
`persistence.existingClaim` when you first install.

> [!CAUTION]
> Do not set `persistence.existingClaim` to the claim the chart created (`technitium-config-pvc`) on a
> running release. The claim then leaves the chart's manifest, and the upgrade **deletes it**.

Reinstalling onto existing data keeps the old admin password, while the chart would generate a new Secret
that does not match. Keep the password in your own Secret with `config.existingSecret`.

## Configuration

See [values.yaml](values.yaml) for every key and its default.

| Key | Configures |
|-----|------------|
| `config` | Server settings: node name (`dnsDomain`), admin password or Secret, web console HTTPS, recursion, blocking, forwarders, logging |
| `image` | Server image repository, tag (defaults to the chart `appVersion`) and pull policy |
| `updateStrategy` | Must stay `Recreate`: two pods cannot share the data volume |
| `ports` | Web console ports, and which optional protocols (DoQ, DoT, DoH, DoH3, DoH proxy, DHCP) are exposed |
| `serviceAccount` | Whether to create a ServiceAccount, its name and annotations |
| `ingress` | Ingress for the web console |
| `service` | Type, labels, annotations and IP families of the web and DNS Services |
| `resources` | CPU and memory of the server container |
| `automountServiceAccountToken` | Whether the server pod mounts a ServiceAccount token |
| `enableServiceLinks` | Whether Service environment variables are injected into the server pod |
| `dnsPolicy` | DNS policy of the server pod |
| `dnsConfig` | DNS settings of the server pod |
| `affinity` | Scheduling rules for the server pod |
| `podSecurityContext` | Pod security context, including the port 53 sysctl |
| `securityContext` | Server container security context |
| `persistence` | Data volume: size, storage class, existing claim, or turned off |
| `bootstrap` | Zones created at pod start if missing |
| `cluster` | Technitium clustering. **Read [Clustering](#clustering) first** |

`nameOverride` and `fullnameOverride` change resource names.

Settings under `config` reach the server as `DNS_SERVER_*` environment variables, which Technitium reads
when it first creates its configuration. Change settings on an existing install in the web console.

If you change the admin password in the console and have `bootstrap` zones configured, put the new password
in the admin Secret too. Otherwise, at the next pod start the bootstrap container cannot log in, the pod
never becomes Ready and the DNS Service stops sending it queries.

Write switches under `config` as strings, for example:

```yaml
config:
  enableBlocking: "true"
  forwarders: "1.1.1.1, 8.8.8.8"
  forwarderProtocol: "Udp"
```

### Ingress

```yaml
ingress:
  enabled: true
  className: nginx
  hosts:
    - host: dns.example.com
      paths:
        - path: /
          pathType: Prefix
          port: 5380
```

### Dual-stack Services

Leave these unset to let the cluster decide. To request dual-stack, set them per Service:

```yaml
service:
  web:
    ipFamilyPolicy: PreferDualStack
  dns:
    ipFamilyPolicy: PreferDualStack
    ipFamilies: [IPv4, IPv6]
```

`cluster.frontService` takes the same two keys. Listing two `ipFamilies` needs `ipFamilyPolicy` set to
`PreferDualStack` or `RequireDualStack`; otherwise Kubernetes rejects the Service. Kubernetes does not allow
changing the first family of an existing Service.

### Zones at startup

```yaml
bootstrap:
  zones:
    - lab.example.com
  reverseZones:
    - 192.168.1.0/24
```

Existing zones are left alone.

### Running without persistence

```yaml
persistence:
  enabled: false
```

Everything in `/etc/dns` is lost when the pod is replaced. The admin password and the `bootstrap` zones come
back on each start. Clustering needs persistence.

## Clustering

> [!WARNING]
> **Clustering does not currently protect administrator passwords in transit.** With
> `cluster.autoJoin` on (its default), the setup Job and the joining node send administrator passwords
> **without verifying TLS certificates**, and the Job may send them over **plain HTTP**. Anyone able to
> intercept traffic inside your Kubernetes cluster could read them. Clustering is off by default. Enable it
> only if you trust that network, and use passwords you do not use anywhere else.

Each node is a separate release in the same namespace. Install the primary first.

Primary (`helm install tech-a ...`):

```yaml
config:
  dnsDomain: tech-a.ns.example.local   # must be a name inside cluster.domain
cluster:
  enabled: true
  domain: ns.example.local
  podNetworks:
    - 10.244.0.0/16                    # your cluster's pod CIDR
```

Secondary (`helm install tech-b ...`):

```yaml
config:
  dnsDomain: tech-b.ns.example.local
cluster:
  enabled: true
  domain: ns.example.local             # same as the primary
  primaryReleaseName: tech-a
```

If the primary uses `config.existingSecret`, set `cluster.primaryAdminSecretName` (and
`cluster.primaryAdminPasswordKey` if the key is not `password`) on each secondary. After joining, a
secondary's admin password is replaced by the primary's.

With `cluster.autoJoin: false`, the chart runs no Job; the install notes describe how to initialize and join
from the web console.

`cluster.frontService.enabled: true` on the primary adds one DNS Service in front of all nodes.

### NetworkPolicy

The primary allows zone transfers and NOTIFY from every network in `cluster.podNetworks`, without TSIG, so
**any pod in those networks can transfer every zone**. The chart ships no NetworkPolicy; add your own if
that matters.

### Spread cluster nodes across Kubernetes nodes

Keep nodes of one cluster apart with anti-affinity on each release:

```yaml
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          topologyKey: kubernetes.io/hostname
          labelSelector:
            matchLabels:
              technitium.io/cluster-domain: ns-example-local   # cluster.domain with dots as dashes
```

Use `requiredDuringSchedulingIgnoredDuringExecution` instead to make it a hard rule.
