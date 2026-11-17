# Talos and Cilium (use1)

Source-of-record for **node-level Talos machine config** that is applied **out-of-band**
with `talosctl` (NOT by Argo CD: `cluster/talos/use1/` is not referenced by any Application).

The cluster's full Talos config (`controlplane.yaml`/`secrets.yaml`) is **not** stored in
git. Only targeted, reviewed patches are recorded here so changes are not lost.

## Files

- `oidc-apiserver.patch.yaml`: adds kube-apiserver OIDC flags so humans authenticate via
  the in-cluster Pocket ID IdP. See the header in that file for the canary apply procedure.
- `cilium-cni.patch.yaml`: hands the CNI to Cilium. The flannel to Cilium migration is
  finished; [[Cilium Migration Runbook]] records how it was done.
- `cilium-values-final.yaml`: the helm values that reproduce the live Cilium release.

## Break-glass

Admin access is a client cert in `~/.kube/config` (and `~/.talos/config` for Talos),
both 1-year certs. Renew before the annual expiry with:

```
talosctl config new <out> --nodes 10.1.50.30   # mint fresh os:admin talosconfig
talosctl kubeconfig --force                     # regenerate admin kubeconfig
```

Control planes: 10.1.50.31 / .32 / .33  (VIP/endpoint 10.1.50.30).
