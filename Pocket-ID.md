# Pocket ID

`argocd/applications/use1/pocket-id.yaml` deploys [Pocket ID](https://github.com/pocket-id/pocket-id),
the passkey-only OIDC provider for every app login (Grafana, Argo CD, OpenBao,
kubectl, NetBird, Wasabi), at `https://id.vngenterprise.com`. Its overlay is
`applications/pocket-id/overlays/use1`.

The route is public through external Traefik, limited by the `cloudflare-only`
middleware to Cloudflare edges, the pod CIDR, and the LAN. `cloudflare-ddns`
manages the proxied `id.vngenterprise.com` record.

Pocket ID runs one replica with Recreate, because multi-instance support is not
released yet (pocket-id/pocket-id#1549). Uploaded logos and profile pictures are
stored in Postgres (`FILE_BACKEND=database`), so the pod keeps no state on disk.

CloudNativePG cluster `pocket-id-db` (one instance, Longhorn) generates
`pocket-id-db-app`, whose `uri` is the database connection string. External
Secrets reads `encryption_key` from OpenBao `kv/pocket-id/use1` into the
`pocket-id` Secret. Keep that key with any database backup: Pocket ID encrypts
stored secrets with it. The database archives WAL and takes base backups at
03:00 and 15:00 UTC to the Wasabi bucket `cnpg-pocket-id-use1` (30 day
retention, Wasabi us-east-2), using the `svc-pocket-id` key from OpenBao `kv/pocket-id/backup`.

The first person to open `https://id.vngenterprise.com/setup` becomes the admin,
so finish setup right after the first deploy.

```bash
kubectl --context use1-oidc -n argocd get application pocket-id
kubectl --context use1-oidc -n pocket-id get pods,clusters,externalsecrets
kubectl --context use1-oidc -n pocket-id logs deploy/pocket-id
```
