# Static Frontend Template

Austin Lee's standardized Helm chart template for a static web frontend: an unprivileged nginx image that serves a folder of files.

## Image Contract

- Listens on HTTP port `8080` (`service.port`)
- Answers `GET /healthz` with 200
- Runs as a non-root user
- Writes its settings from environment variables into the static files when the container starts

## Features

- **Deployment**: two replicas, replaced one at a time without dropping below two
- **Service**: ClusterIP on the image's port
- **ExternalSecret Integration**: Optional settings from GitLab Variables (ClusterSecretStore), given to the container as environment variables
- **Gateway API Support**: HTTPRoute for the site, and an optional second route that redirects HTTP to HTTPS

## Configuration

### Settings

```yaml
env:
  - name: NEXT_PUBLIC_API_URL
    value: "https://api.example.com"

externalSecret:
  enabled: true
  data:
    - secretKey: "NEXT_PUBLIC_CDN_URL"
      remoteRef:
        key: "SOME_SECRET_IN_GITLAB"
```

A change to `env` rolls the Deployment by itself. A changed secret reaches the site only after a restart:

```bash
kubectl rollout restart deployment/<name> -n <namespace>
```

### HTTPRoute (Gateway API)

```yaml
httproute:
  enabled: true
  hostnames:
    - your-site.example.com
  parentRefs:
    - name: your-gateway-name
      namespace: your-gateway-namespace
      sectionName: https-listener-name
  redirectParentRefs:
    - name: your-gateway-name
      namespace: your-gateway-namespace
      sectionName: http-listener-name
```

### Image Pull Secrets

An umbrella chart can list secrets once under `global.imagePullSecrets`. The chart uses them together with its own `imagePullSecrets`, without duplicates.

```yaml
global:
  imagePullSecrets:
    - name: ghcr-secret
```

## Dependencies

- **Gateway API**: Required for HTTPRoute functionality
- **External Secrets Operator**: Required for ExternalSecret functionality
- **ExternalDNS**: Required for automatic DNS route updates
- **GitLab ClusterSecretStore**: Required for secret management

## License

MIT License - Austin Lee
