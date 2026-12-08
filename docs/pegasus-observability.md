# Pegasus observability prerequisites

The Pegasus observability overlay includes the Tasting Journals dashboard and a Prometheus
scrape job for its in-cluster HTTP Service. Alloy collects pod logs and forwards them to Loki.
The dashboard's Application Logs and Application Errors panels query the app container's
`namespace="tasting-journals"` and `container="app"` streams. The dashboard requires the
deployed application to expose its Prometheus metrics at `/metrics`. Traces require separate
configuration of the app's OTLP exporter; the scrape job does not configure tracing.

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
