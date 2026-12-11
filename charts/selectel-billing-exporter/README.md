# selectel-billing-exporter

Helm chart for [selectel-billing-exporter](https://github.com/mxssl/selectel-billing-exporter),
a Prometheus exporter for the Selectel cloud billing balance.

## Install

```sh
helm repo add mxssl https://mxssl.github.io/helm-charts
helm repo update

helm upgrade \
  --install selectel-billing-exporter \
  --create-namespace \
  --namespace selectel-billing-exporter \
  --set token="<YOUR-SELECTEL-API-TOKEN>" \
  --version 1.1.0 \
  mxssl/selectel-billing-exporter
```

To keep the token out of Helm values, create the Secret yourself and reference it:

```sh
kubectl -n selectel-billing-exporter create secret generic selectel-token \
  --from-literal=token="<YOUR-SELECTEL-API-TOKEN>"

helm upgrade --install selectel-billing-exporter mxssl/selectel-billing-exporter \
  --namespace selectel-billing-exporter \
  --set existingSecret.name=selectel-token
```

`metrics.enabled=true` (the default) creates a `ServiceMonitor` and needs the
Prometheus Operator CRDs. Set `metrics.enabled=false` if they are not installed.

## Values

| Key                                        | Default                           | Description                                              |
| ------------------------------------------ | --------------------------------- | -------------------------------------------------------- |
| `token`                                    | `""`                              | Selectel API token; stored in a Secret created by the chart |
| `existingSecret.name`                      | `""`                              | Existing Secret with the token (overrides `token`)       |
| `existingSecret.key`                       | `token`                           | Key in the existing Secret                               |
| `image.repository`                         | `mxssl/selectel-billing-exporter` | Image repository                                         |
| `image.tag`                                | chart `appVersion`                | Image tag                                                |
| `containerPort`                            | `8080`                            | Port the exporter listens on (sets `LISTEN_ADDR`)        |
| `service.type`                             | `ClusterIP`                       | Service type                                             |
| `service.port`                             | `80`                              | Service port                                             |
| `podSecurityContext`                       | nonroot, `RuntimeDefault` seccomp | Pod security context                                     |
| `securityContext`                          | read-only root FS, drop ALL       | Container security context                               |
| `metrics.enabled`                          | `true`                            | Create a `ServiceMonitor`                                |
| `metrics.serviceMonitor.interval`          | `60s`                             | Scrape interval                                          |
| `metrics.serviceMonitor.scrapeTimeout`     | `""`                              | Scrape timeout                                           |
| `metrics.serviceMonitor.namespace`         | release namespace                 | Namespace for the `ServiceMonitor`                       |
| `metrics.serviceMonitor.additionalLabels`  | `{}`                              | Extra `ServiceMonitor` labels                            |
| `resources`                                | 10m/32Mi requests, 100m/64Mi limits | Container resources                                   |

## Upgrading to 1.1.0

- The default image is now `1.3.0`. The exporter listens on port `8080` as a
  non-root user and the chart sets `LISTEN_ADDR` to match `containerPort`.
- The token is now stored in a Secret instead of being passed as a plain env value.
  Installing without `token` or `existingSecret.name` fails.
- Fixed: the Service `targetPort` pointed to a nonexistent `http` port, and the
  `ServiceMonitor` selector did not match the Service. Both now work.
