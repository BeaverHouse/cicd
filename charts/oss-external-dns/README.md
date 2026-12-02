# OSS - ExternalDNS

ExternalDNS automatically manages DNS records for Kubernetes resources with the 3rd party DNS provider.
In this project, we will use AWS Route 53.

This configuration is deployed via Argo CD ApplicationSet.
Currently, it is deployed on the cloud cluster, but it can be deployed on any other environment.

## Configuration

- **Provider**: AWS Route 53
- **Sources**: HTTPRoute resources
- **Policy**: sync (automatic DNS record management)
- **CNAME Preference** (`--aws-prefer-cname`): Uses CNAME records when possible for better performance.
- **TXT Record Prefix** (`--txt-prefix`): Required whenever CNAME preference is enabled — a TXT record cannot share the same name as a CNAME record, so ExternalDNS needs a prefix to place its ownership TXT record alongside the CNAME.
  - The prefix must also **differ per cluster**. ExternalDNS uses TXT records to decide what it owns, so a shared prefix causes one cluster to delete records managed by another.

## Domains Supported

- `haulrest.me`
- `tinyclover.com`
- `batorment.com` (apex instance)

## Apex Instance

A second release, `external-dns-apex`, manages records at a zone apex such as `batorment.com`. It exists because of the TXT prefix:

- ExternalDNS puts the prefix in front of the first label of a record's name. With `oke-external-dns-`, the ownership record of `batorment.com` would be `oke-external-dns-a-batorment.com`, a name outside the zone, so the apex record would be created without an owner and never updated or removed.
- A prefix that ends in the record type and a period, `oke-external-dns-%{record_type}.`, keeps it inside: `oke-external-dns-a.batorment.com`.
- The prefix of a running instance cannot change, because every record it already owns would lose its owner.

The apex instance reads `values/values-oke.yaml` and then `values/values-oke-apex.yaml`, and uses the AWS credentials secret of the first instance. Add further apex domains to its `domainFilters`. The AWS credentials must be allowed to change every listed hosted zone.

## How to use

ExternalDNS reads hostnames directly from the `spec.hostnames` field of an HTTPRoute — no annotation is required.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: some-domain-httproute
spec:
  hostnames:
    - some-domain.haulrest.me
```

For provider-specific behavior (e.g. Route 53 weighted routing), add annotations on the HTTPRoute:

```yaml
metadata:
  annotations:
    external-dns.kubernetes.io/set-identifier: "some-cluster"
    external-dns.kubernetes.io/aws-weight: "100"
```

## References

- [ExternalDNS GitHub](https://github.com/kubernetes-sigs/external-dns)
- [AWS Route 53 provider guide](https://github.com/kubernetes-sigs/external-dns/blob/master/docs/tutorials/aws.md)
- [Helm chart](https://github.com/kubernetes-sigs/external-dns/tree/master/charts/external-dns)
