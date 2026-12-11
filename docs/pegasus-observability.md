# Pegasus observability prerequisites

The Pegasus observability overlay includes the Tasting Journals dashboard and a Prometheus
scrape job for its in-cluster HTTP Service. Alloy collects pod logs and forwards them to Loki.
The dashboard's Application Logs and Application Errors panels query the app container's
`namespace="tasting-journals"` and `container="app"` streams. The dashboard requires the
deployed application to expose its Prometheus metrics at `/metrics`. Traces require separate
configuration of the app's OTLP exporter; the scrape job does not configure tracing.

## Longhorn monitoring

`apps/base/longhorn-monitoring/` adds a ServiceMonitor for the Longhorn managers (port 9500, job `longhorn-backend`),
a `longhorn` PrometheusRule and a Grafana dashboard (folder Storage). Pegasus includes it from its observability
overlay. Alerts, all sent through Alertmanager:

| Alert | When |
|---|---|
| `LonghornManagerDown` | a manager is not scraped for 5 minutes |
| `LonghornVolumeFaulted` | a volume has no healthy replica (2 minutes) |
| `LonghornVolumeDegraded` | a volume has fewer replicas than requested for 1 hour |
| `LonghornNodeNotReady` | a Longhorn node is not ready (5 minutes) |
| `LonghornDiskNotSchedulable` | a disk cannot take new replicas (10 minutes) |
| `LonghornDiskUsageHigh` / `LonghornDiskUsageCritical` | a disk is over 80% / 90% full |

A volume that requests more replicas than there are Longhorn nodes stays degraded forever. On Pegasus (two workers),
`tasting-journal-db-1` was created with 3 replicas, so `LonghornVolumeDegraded` fires for it until its replica count
is lowered to 2 or a third worker is added. The `longhorn` StorageClass already asks for 1 replica; existing volumes keep
the count they were created with.

The base is not part of the Longhorn HelmRelease on purpose: the ServiceMonitor CRD comes from kube-prometheus-stack,
which waits for Longhorn, so the chart's own `metrics.serviceMonitor` would deadlock a fresh cluster. For the same
reason it carries a small NetworkPolicy: Longhorn's chart only lets its own pods reach the managers, so without
`networkpolicy.yaml` the scrape fails with "context deadline exceeded".

To monitor another cluster, add `../../../../base/longhorn-monitoring` to that cluster's observability overlay (it
needs kube-prometheus-stack and an `externalLabels.cluster` in its Prometheus values). Each cluster keeps its own
metrics and alerts; a central view needs remote_write to a shared Prometheus.

## Temporary Grafana credentials

Until Vault and External Secrets are available, create `grafana-database-credentials` in the
`observability` namespace before reconciling the Grafana database and observability workloads.
Use protected local files containing the database username, database password, Grafana admin
username and Grafana admin password, without trailing newlines. Keep those files outside Git.
The database username must be `grafana`, matching the CloudNativePG cluster's owner.

```sh
kubectl --context pegasus -n observability create secret generic grafana-database-credentials \
  --type=kubernetes.io/basic-auth \
  --from-file=username=/path/to/grafana-db-user \
  --from-file=password=/path/to/grafana-db-password \
  --from-file=GF_DATABASE_USER=/path/to/grafana-db-user \
  --from-file=GF_DATABASE_PASSWORD=/path/to/grafana-db-password \
  --from-file=admin-user=/path/to/grafana-admin-user \
  --from-file=admin-password=/path/to/grafana-admin-password
```

Create the namespace first if it does not exist. This Secret is managed manually, not by Flux;
its values are not stored in this repository. Kubernetes Secret access and backups must be
restricted. Replace the manual setup with Vault and External Secrets when they are available,
and plan credential rotation rather than deleting the Secret while Grafana is using it.

The Pegasus kube-prometheus-stack patch omits the disabled External Secrets HelmRelease
dependency. Existing Longhorn and CloudNativePG installations must be reviewed for Flux
ownership before bootstrapping: Pegasus currently has manually installed releases, which
may conflict with the repository's releases. The overlay alone does not bootstrap Flux or
resolve those ownership conflicts.
