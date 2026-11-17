# n8n

`argocd/applications/use1/n8n.yaml` deploys [n8n](https://n8n.io) for day-to-day
automations at `https://n8n.vngenterprise.com`. Its overlay is
`applications/n8n/overlays/use1`. The host is split by Traefik:

- Internal Traefik (10.1.50.176) serves everything: the editor, the REST API and
  test webhooks. The NetBird DNS zone `vngenterprise.com` points the host there,
  so LAN and NetBird clients always get the full app.
- External Traefik serves the same host publicly through Cloudflare
  (`cloudflare-only` middleware, record managed by `cloudflare-ddns`), but routes
  only `/webhook/` (production webhooks). Every other path returns 404.

n8n runs one replica with Recreate in regular mode, so schedules fire once.
CloudNativePG cluster `n8n-db` stores workflows, credentials and 14 days of
execution history. External Secrets reads `encryption_key` from OpenBao
`kv/n8n/use1` into `N8N_ENCRYPTION_KEY`. Keep the key with any database backup,
because every stored credential is encrypted with it. The database has no
off-cluster backup yet.

Egress is open to the public internet on 80 and 443 for the APIs workflows call,
but private ranges (LAN, cluster and NetBird) are blocked, so workflows cannot
reach internal services. Add a rule to `networkpolicy.yaml` for one that must.

The first visit to the editor creates the owner account.
