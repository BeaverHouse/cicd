<p align="center">
  <a href="https://github.com/BeaverHouse/cicd">
    <img src="logo.png" alt="Logo" width="100">
  </a>

  <p align="center">
    Multi-arch Docker build + various K8s manifests to deploy hybrid cloud infrastructure
    <br>
    <br>
    <a href="https://github.com/BeaverHouse/cicd/issues">Bug Report</a>
    |
    <a href="https://github.com/BeaverHouse/cicd/issues">Request</a>
  </p>

  <p align="center">
    <a href="https://kubernetes.io/">
      <img src="https://img.shields.io/badge/Kubernetes-blue.svg?style=flat&logo=Kubernetes&logoColor=white" alt="Kubernetes">
    </a>
    <a href="https://helm.sh/">
      <img src="https://img.shields.io/badge/Helm-gray.svg?style=flat&logo=Helm&logoColor=white" alt="Helm">
    </a>
    <a href="https://argoproj.github.io/cd/">
      <img src="https://img.shields.io/badge/Argo CD-orange.svg?style=flat&logo=Argo&logoColor=white" alt="Argo CD">
    </a>
    <a href="./LICENSE">
      <img src="https://img.shields.io/github/license/BeaverHouse/cicd" alt="License">
    </a>
  </p>
</p>

<!-- Content -->

<br>

## Overview

GitOps infrastructure repository for managing Kubernetes clusters with Argo CD.
Manages multiple clusters (OKE Cloud, Home Server) using a declarative, Git-driven approach.

## Public by Design

This repository is public on purpose. It is the real configuration of the clusters I run, published to show my Kubernetes work and stack as they are. Nothing in it is a secret, and [AGENTS.md](AGENTS.md) holds the rule that keeps it so.

## Architecture Overview

```mermaid
graph TD
    repo["GitHub Repository<br/>(this repo)"]
    argocd["Argo CD (Home Server)<br/>GitHub OAuth + Dex"]

    repo -->|"watches for changes"| argocd

    subgraph oke ["OKE Cluster (Cloud)"]
        oke_core[Core components]
        oke_oss[Opensource - Bifrost + @]
        oke_apps[Tiny Clover apps]
    end

    subgraph home ["Home Server (K3s)"]
        home_core[Core components]
        home_argocd[Argo CD]
    end

    argocd --> oke
    argocd --> home
```

## Directory Structure

```
.
├── .github/workflows/     # GitHub Actions (multi-arch Docker build)
├── argocd/
│   ├── applications/      # Argo CD Applications (single-cluster)
│   └── applicationsets/   # Argo CD ApplicationSets (multi-cluster)
├── charts/
│   ├── app-clustersecrets/  # Cluster-wide secret management
│   ├── app-game-web/        # Game sites' web frontends (BA Torment)
│   ├── app-jobs/            # Background jobs (CronJob, Job)
│   ├── app-tiny-clover/     # Application suite
│   ├── oss-argocd/          # Argo CD configuration
│   ├── oss-bifrost/         # LLM gateway
│   ├── oss-cert-manager/    # TLS certificate management
│   ├── oss-eso/             # External Secrets Operator
│   ├── oss-external-dns/    # Automatic DNS management
│   ├── oss-metallb/         # Bare-metal load balancer
│   ├── oss-metrics-server/  # Kubernetes metrics
│   └── oss-nginx-gateway/   # NGINX Gateway Fabric
├── docs/                  # Historical setup documentation
└── templates/
    ├── backend-go/        # Shared Helm chart for backend services
    └── frontend-static/   # Shared Helm chart for static web frontends
```

## Key Patterns

### GitOps with Argo CD

All deployments are managed declaratively through Argo CD using a combination of **Applications**, **ApplicationSets**, and the **App of Apps** pattern.  
See [argocd/README.md](argocd/README.md) for details.

### Secret Management

Secrets are never stored in Git. Instead:

1. Secrets are stored in a **third-party secret manager**
2. **External Secrets Operator** syncs them into Kubernetes via `ClusterSecretStore`
3. Each service declares needed secrets via `ExternalSecret` resources

### Networking Stack

- **Gateway API** (not legacy Ingress) with NGINX Gateway Fabric
- **cert-manager** for automatic TLS via Let's Encrypt DNS01 challenge (Route 53)
- **ExternalDNS** for automatic DNS record management in Route 53

### CI/CD Pipeline

GitHub Actions workflow (`docker-build.yml`) handles:

1. Multi-architecture Docker builds (AMD64 + ARM64)
2. Push to GHCR (`ghcr.io/beaverhouse/<repo>`)
3. Auto-update Helm values with new image tags: every `charts/app-*/values/*.yaml` block whose `image.repository` is the built image gets the new `image.tag`
4. Argo CD detects the change and syncs automatically

Run it by hand with the repository name, or let a repository build itself on its own events by calling it as a reusable workflow:

```yaml
jobs:
  docker-build:
    permissions:
      contents: write
      packages: write
    uses: BeaverHouse/cicd/.github/workflows/docker-build.yml@main
    with:
      repository: ${{ github.event.repository.name }}
      ref: ${{ github.sha }}
    secrets:
      GH_PAT_ORGANIZATION: ${{ secrets.GH_PAT_ORGANIZATION }}
```

## Quick Start

### Creating a New Backend Service

For a Go backend, add the service as another alias of the `backend-go` chart in the umbrella chart it belongs to (for example `charts/app-tiny-clover/Chart.yaml`), then add a values block under the same alias in that chart's values file.

For any other service, create a new chart, either with `backend-go` as the starter or from scratch:

```bash
helm create charts/<chart-name> -p $PWD/templates/backend-go
helm create charts/<chart-name>
```

The [backend-go](templates/backend-go/) chart provides:

- Dual port support (API + MCP)
- ExternalSecret integration
- Gateway API HTTPRoute
- HPA configuration

### Creating a New Static Web Frontend

1. Create `charts/app-<name>/Chart.yaml` with the [frontend-static](templates/frontend-static/) chart as a dependency, and `charts/app-<name>/values/oke.yaml` with the image, settings and hostname. [app-game-web](charts/app-game-web/) is the example; a further site of a product that has a chart is one more dependency in it.
2. Add an HTTPS listener for the hostname, and an HTTP one for the redirect, to the Gateway in `charts/app-tiny-clover/templates/gateway.yaml`. cert-manager issues the certificate named in the listener.
3. Make sure ExternalDNS manages the domain, or create the record by hand for a zone apex such as `example.com`. See [oss-external-dns](charts/oss-external-dns/README.md).
4. Add `argocd/applicationsets/app-<name>.yaml`, with the `custom-image` namespace label so that the GHCR pull secret is created.
5. Call the build workflow from the frontend's repository, as shown in [CI/CD Pipeline](#cicd-pipeline).

### Deployment Order (Bootstrap)

For a fresh cluster setup:

1. **Argo CD** (installed on operations cluster)
2. **External Secrets Operator** + secret provider token
3. **app-clustersecrets** (ClusterSecretStore + GHCR Secret)
4. **cert-manager** + ClusterIssuer
5. **NGINX Gateway Fabric** + Gateway API CRDs
6. **ExternalDNS** (if using Route 53 or other DNS provider)
7. **Metrics Server**
8. Application workloads

### Domains

| Domain             | Service                                              |
| ------------------ | ---------------------------------------------------- |
| `*.haulrest.me`    | Personal domain & services                           |
| `*.tinyclover.com` | Tiny Clover services, usually used as public product |
| `batorment.com`    | BA Torment web frontend                              |
