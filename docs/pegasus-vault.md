# Pegasus and Vault

Pegasus consumes the Vault that runs on Atlantis (`https://vault.ninhu.xyz`). Pegasus is
rebuilt often, so everything that is cluster-specific lives in Vault configuration
(`homelab-vault-config`) and is recreated by a short rebuild flow.

## What Pegasus consumes

| Piece | Location |
| --- | --- |
| Flux Kustomization `secrets` | `clusters/non-prod/pegasus/secrets.yaml` |
| SecretStore, ExternalSecret, CA secret | `apps/overlays/non-prod/pegasus/secrets/` |
| External Secrets operator | `apps/overlays/non-prod/pegasus/infrastructure/kustomization.yaml` |

- Vault auth mount: `kubernetes-pegasus`, role `app-cert-manager`, policy `app-pegasus-cert-manager`.
- The `cert-manager-vault` SecretStore authenticates as the `cert-manager` ServiceAccount.
- The `cloudflare-api-token` ExternalSecret reads `secret/apps/pegasus/cert-manager/cloudflare`
  (property `api-token`) into the `cloudflare-api-token-secret` Secret.

## Rebuild flow

1. Rebuild Pegasus and let Flux bootstrap it.
2. In `homelab-vault-config`, with a Vault token that may apply (`TF_VAR_vault_token`):

   ```bash
   export VAULT_ADDR=https://vault.ninhu.xyz
   export VAULT_CACERT=$HOME/vault-ca.crt
   export TF_VAR_cluster_credentials=$(scripts/cluster-credentials.sh pegasus pegasus)
   make plan
   make apply
   ```

   This creates the reviewer ServiceAccount on the new cluster and updates the
   `kubernetes-pegasus` mount with the new API CA and a fresh 30 day reviewer token.
3. Flux reconciles `secrets`; the SecretStore becomes `Valid` and the ExternalSecret syncs.

Vault data survives Pegasus rebuilds because it lives on Atlantis. Only the reviewer token
and cluster CA change.

## One-time: store the Cloudflare token

```bash
vault kv put secret/apps/pegasus/cert-manager/cloudflare api-token=-
```

Paste the token, then press Ctrl-D, so it never appears in shell history.

## Verify

```bash
kubectl --context pegasus -n cert-manager get secretstore,externalsecret
kubectl --context pegasus -n cert-manager get secret cloudflare-api-token-secret
```

## Vault CA renewal

`vault-ca.crt` is the public CA of the Atlantis Vault certificate chain. It currently expires
on **2027-03-10**. To refresh it:

```bash
kubectl --context atlantis -n vault get secret vault-ca -o jsonpath='{.data.ca\.crt}' | base64 -d \
  | tee apps/overlays/non-prod/pegasus/secrets/vault-ca.crt > apps/overlays/non-prod/pegasus/observability/vault-ca.crt
```

Both copies must change together: the `secrets` overlay (SecretStore trust) and the `observability`
overlay (the Prometheus scrape). Commit them; the generators pick them up.

## Monitoring Vault

Pegasus's Prometheus scrapes `https://vault.ninhu.xyz/v1/sys/metrics?format=prometheus` (the
Vault listener allows unauthenticated metrics) through the `vault` ScrapeConfig in
`apps/overlays/non-prod/pegasus/observability/vault-monitoring.yaml`. Alerts:

- `VaultDown`: the scrape fails for 2 minutes. This also fires when Vault is sealed and refuses metrics.
- `VaultSealed`: `vault_core_unsealed` is below 1 for 1 minute.

Check it with:

```bash
kubectl --context pegasus -n observability port-forward svc/kube-prometheus-stack-prometheus 9090 &
curl -s 'localhost:9090/api/v1/query?query=up{job="vault"}'
```
