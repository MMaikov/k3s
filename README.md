# K3s Homelab

A self-hosted, single-node Kubernetes cluster running on Proxmox VE, designed around declarative infrastructure, GitOps, automated TLS certificate management and minimal external dependencies.

The project serves as a personal homelab and an experimental platform for learning Kubernetes, networking, infrastructure automation and cloud-native application deployment.

## Server Hardware

The homelab runs on a single physical server hosting Proxmox VE, providing virtualized compute, networking and storage infrastructure.

| Component             | Specification                                            |
| --------------------- | -------------------------------------------------------- |
| Processor             | AMD Ryzen 7 5700G                                        |
| Motherboard           | Gigabyte B550 DS3H                                       |
| Memory                | 64 GB DDR4 RAM                                           |
| Network adapter       | Axagon 2.5 GbE PCIe (Realtek RTL8125)                    |
| Storage controller    | LSI 9211-8i SAS/SATA HBA (6 Gbps, P20 firmware, IT mode) |
| Storage connectivity  | 2 × SFF-8087 to SATA breakout cables                     |
| Storage drives        | 2 × 4 TB, 2 × 6 TB and 2 × 8 TB 3.5-inch HDDs            |
| Storage configuration | ZFS pool with 3 mirrored vdevs                           |
| Storage capacity      | 36 TB raw / 16.22 TiB usable                             |
| UPS                   | Eaton 5E Gen2 (900 VA / 480 W, USB, IEC)                 |

The server originally ran TrueNAS SCALE as a bare-metal NAS before migrating to Proxmox VE to support a broader range of self-hosted services and virtualized workloads. TrueNAS SCALE now runs as a dedicated virtual machine, retaining its role as the storage management platform.

The ZFS storage pool consists of three mirrored vdevs of varying capacities. Initially built around a pair of 4 TB drives, the pool was incrementally expanded with 8 TB and 6 TB mirrored pairs, alongside the introduction of a dedicated SAS/SATA HBA.

Power protection is provided by an uninterruptible power supply (UPS) to mitigate power interruptions.

## Technology Stack

| Component              | Technology             |
| ---------------------- | ---------------------- |
| Hypervisor             | Proxmox VE             |
| Operating system       | Debian 13              |
| Kubernetes             | K3s                    |
| Container runtime      | containerd             |
| Router and firewall    | OPNsense               |
| Dynamic DNS            | Duck DNS               |
| Ingress controller     | Traefik                |
| Application routing    | Kubernetes Gateway API |
| Certificate management | cert-manager           |
| Certificate authority  | Let's Encrypt          |
| Secret management      | Sealed Secrets         |
| Continuous delivery    | Argo CD                |
| Version control        | GitHub                 |

## Architecture

```mermaid
flowchart TD
    Client[Internet / LAN Clients]
    DNS[Duck DNS]
    Router[OPNsense]
    Git[GitHub Repository]

    Client -->|DNS Resolution| DNS
    Client -->|HTTPS| Router
    Router -->|DDNS Updates| DNS

    subgraph Proxmox["Proxmox VE"]
        subgraph VM["Debian 13 VM"]
            subgraph K3s["K3s Cluster"]
                Gateway[Traefik Gateway]
                ArgoCD[Argo CD]
                CertManager[cert-manager]
                Webhook[Duck DNS Webhook]
                SealedSecrets[Sealed Secrets]

                subgraph Applications["Application Namespaces"]
                    Nginx[Nginx]
                    Apps[Future Applications]
                end

                Gateway --> Nginx
                Gateway --> Apps
                ArgoCD --> Applications
                ArgoCD --> SealedSecrets
                SealedSecrets -->|Kubernetes Secrets| Applications
                CertManager --> Webhook
                CertManager -->|TLS Secret| Gateway
            end
        end
    end

    Router -->|TCP 80 / 443| Gateway
    Git -->|GitOps Reconciliation| ArgoCD
    Webhook -->|DNS-01 Challenge| DNS
```

## Design Principles

- **Minimal infrastructure overhead** — Debian and K3s provide a lightweight alternative to a conventional Kubernetes installation.
- **Declarative configuration** — application resources are defined as Kubernetes manifests stored in Git.
- **GitOps** — Argo CD reconciles application state against the repository.
- **Application isolation** — each logical application stack receives its own Kubernetes namespace.
- **Standard APIs** — Kubernetes Gateway API is used instead of controller-specific routing resources.
- **Automated HTTPS** — cert-manager manages a shared wildcard TLS certificate.
- **Encrypted secrets** — sensitive application configuration can be stored in Git using Sealed Secrets.
- **Minimal external dependencies** — infrastructure components are self-hosted wherever practical.
- **Replaceable infrastructure** — the cluster is designed with reproducibility and eventual automated provisioning in mind.

## Repository Structure

```text
.
├── apps/
│   └── nginx/
│       ├── deployment.yaml
│       ├── httproute.yaml
│       └── service.yaml
├── bootstrap/
│   ├── applicationset.yaml
│   └── sealing-cert.pem
├── LICENSE
└── README.md
```

| Directory    | Purpose                                                     |
| ------------ | ----------------------------------------------------------- |
| `apps/`      | Declarative application manifests                           |
| `bootstrap/` | Initial GitOps configuration and public sealing certificate |

Each directory under `apps/` represents an independent application stack.

## Networking

OPNsense runs as a virtual machine on Proxmox VE and provides routing, firewalling, dynamic DNS and NAT.

Duck DNS provides public DNS resolution for the homelab. OPNsense automatically updates the public IPv4 record when the WAN address changes.

Incoming HTTP and HTTPS traffic is forwarded to the K3s node, where Traefik handles application routing through Kubernetes Gateway API.

NAT reflection allows internal clients to access applications using the same public hostnames as external clients.

### Application Routing

Applications share a single Gateway and use individual HTTPRoute resources to define their hostnames and backend services.

```mermaid
flowchart TD
    Client[HTTPS Client]
    Gateway[Traefik Gateway]
    Client --> Gateway
    Gateway --> Route1[Nginx HTTPRoute]
    Gateway --> Route2[Application HTTPRoute]
    Route1 --> Service1[Nginx ClusterIP Service]
    Route2 --> Service2[Application ClusterIP Service]
    Service1 --> Pod1[Nginx Pod]
    Service2 --> Pod2[Application Pod]
```

This eliminates the need for individual NodePorts, public IP addresses or port forwarding rules for each application.

## TLS Certificate Management

TLS certificates are managed automatically by cert-manager using Let's Encrypt DNS-01 challenges.

A shared wildcard certificate allows multiple applications to use trusted HTTPS without requiring individual certificates.

The DNS-01 validation method does not require exposing an HTTP endpoint to the certificate authority.

The generated certificate is stored as a Kubernetes TLS Secret and referenced by the Traefik Gateway HTTPS listener.

### Duck DNS Webhook Fix

During the initial certificate management setup, a bug was discovered in the third-party Duck DNS cert-manager webhook.

The webhook successfully created DNS TXT records for ACME validation, but its cleanup operation inadvertently cleared the domain's IPv4 record.

The issue was traced to a missing `txt` query parameter in the Duck DNS API request.

The original cleanup request effectively contained:

```text
&clear=true
```

The corrected request contains:

```text
&txt=&clear=true
```

An existing upstream pull request addressing the issue was reviewed, built and deployed locally.

- Original project: [csp33/cert-manager-duckdns-webhook](https://github.com/csp33/cert-manager-duckdns-webhook)
- Patched branch: [aertje/cert-manager-duckdns-webhook — fix_txt_clear](https://github.com/aertje/cert-manager-duckdns-webhook/tree/fix_txt_clear)
- Patched commit: `bf19ffc`

The patched container image was imported directly into the K3s containerd image store.

The fix was validated using Let's Encrypt staging certificate requests, confirming that DNS-01 challenge cleanup no longer removes the IPv4 record.

## GitOps

Argo CD provides declarative application deployment and continuous reconciliation.

An ApplicationSet uses the Git directory generator to discover application directories under `apps/`.

Each discovered directory produces an Argo CD Application targeting a namespace derived from the directory name.

```mermaid
flowchart LR
    Git[GitHub Repository]
    AppSet[ApplicationSet]
    App1[Nginx Application]
    App2[Future Application]
    NS1[Nginx Namespace]
    NS2[Application Namespace]

    Git --> AppSet
    AppSet --> App1
    AppSet --> App2
    App1 --> NS1
    App2 --> NS2
```

This avoids maintaining individual Argo CD Application manifests for every workload.

### Deployment Workflow

1. Create an application directory under `apps/`.
2. Define the required Kubernetes resources.
3. Commit and push the changes.
4. Argo CD discovers and reconciles the application.

Automated synchronization, pruning and self-healing allow Git to act as the source of truth for managed workloads.

### Bootstrap

Once Argo CD and the required infrastructure components are installed, register the ApplicationSet:

```bash
kubectl apply -f https://raw.githubusercontent.com/MMaikov/k3s/main/bootstrap/applicationset.yaml
```

Verify application discovery:

```bash
kubectl get applicationsets -n argocd
kubectl get applications -n argocd
```

## Secret Management

Sealed Secrets provides encrypted secret management without requiring an external secrets backend.

Secrets are encrypted using the cluster's public sealing certificate and can be committed to the repository as SealedSecret resources.

The Sealed Secrets controller decrypts these resources inside the cluster and creates standard Kubernetes Secrets.

### Creating a Sealed Secret

The public sealing certificate is located at:

```text
bootstrap/sealing-cert.pem
```

Generate an encrypted secret using `kubeseal`:

```bash
read -rs -p "Secret value: " SECRET_VALUE
echo

printf '%s' "$SECRET_VALUE" |
  kubectl create secret generic app-credentials \
    --namespace myapp \
    --from-file=password=/dev/stdin \
    --dry-run=client -o yaml |
  kubeseal \
    --cert bootstrap/sealing-cert.pem \
    --format yaml > apps/myapp/sealed-secret.yaml

unset SECRET_VALUE
```

The resulting SealedSecret can be committed to Git and deployed through Argo CD.

Plaintext credentials, private sealing keys, TLS private keys and Kubernetes administrator credentials must not be committed to the repository.

## Applications

| Application | Description                                                                                       |
| ----------- | ------------------------------------------------------------------------------------------------- |
| Nginx       | Initial workload for validating Kubernetes deployment, Gateway API routing and HTTPS connectivity |
| Caddy       | Test workload for validating Argo CD application discovery and automated reconciliation           |

## Useful Commands

```bash
# Cluster status
kubectl get nodes

# All running workloads
kubectl get pods -A

# Gateway API resources
kubectl get gateway,httproute -A

# Certificate status
kubectl get certificate -A

# GitOps application status
kubectl get applications -n argocd

# Resource consumption
kubectl top nodes
kubectl top pods -A
```
