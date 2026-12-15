# frpc — homelab edge tunnel

Host-level systemd unit that publishes the homelab Gateway and SSH to a
public VPS (`47.250.55.24`). Single point of ingress for the
`*.62a.quanianitis.com` namespace.

## Why frpc lives on the host (not in k8s)

frpc dials a **ClusterIP** as its `localIP`. If frpc were a Pod, it would
depend on the cluster networking it is meant to publish — a circular
dependency that bricks the edge whenever the cluster is half-up
(node reboot, CNI restart, Gateway redeploy). Keeping frpc as a host
systemd unit means: as long as the kernel is up and the Service
ClusterIP is reachable on the cni bridge, external traffic flows.

Don't migrate this into the cluster without solving the bootstrap loop
first.

## Topology

```
Internet ─▶ VPS (47.250.55.24:443)
                 │  frps
                 │  TCP passthrough
                 ▼
            frpc (this host, systemd)
                 │  dials ClusterIP :443
                 ▼
        Envoy Gateway data-plane Pod
        Service gateway/envoy-gateway-public-<hash>
        ClusterIP: 10.43.190.154  (controller-allocated, see below)
                 │  Gateway listener terminates TLS (cert-manager)
                 ▼
            HTTPRoutes → backend Services
```

A second proxy (`ssh`) exposes VPS:2222 → 127.0.0.1:22.

## Files

| File | Purpose |
|------|---------|
| `frpc.toml` | Canonical config. **Source of truth.** Edit here and `make configure`. |
| `frpc.service` | systemd unit; runs as `frp` user with `ProtectSystem=strict`. |
| `setup.sh` | One-shot installer: downloads frpc binary, creates `frp` user, prepares `/etc/frp`. |
| `Makefile` | `setup`, `install`, `configure`, `secret`, `secret-rotate`, `restart`, `logs`, `status`, `uninstall`. |

Live deploy state on the host:

- Binary: `/usr/local/bin/frpc`
- Config: `/etc/frp/frpc.toml` (owned `frp:frp`, mode `640`)
- Token: `/etc/frp/frpc.env` (sourced via `EnvironmentFile`, mode `600`)
- Unit:  `/etc/systemd/system/frpc.service`

## The ClusterIP contract (read this before touching the Gateway)

`frpc.toml` hard-codes `localIP = 10.43.190.154`. This is the ClusterIP
of `Service gateway/envoy-gateway-public-<hash>`, which is **owned and
allocated by the envoy-gateway controller**, not declared in git. The
Gateway-API spec has no `clusterIP` field on Gateway/EnvoyProxy, so we
pinned it manually.

### How the pin was set

1. Scale `cilium-operator` and the gateway-api controller out of the
   reconcile race:
   ```sh
   kubectl -n gateway scale deploy envoy-gateway --replicas=0
   ```
2. Snapshot the live Service:
   ```sh
   kubectl -n gateway get svc envoy-gateway-public-1e7f3513 \
     -o yaml > /tmp/eg-public-svc-before.yaml
   ```
3. Delete it (the owning Gateway stays; only the Service is recreated).
4. Reapply a manifest with **`spec.clusterIP: 10.43.201.212`** explicit,
   plus the same `ownerReferences`, labels, ports
   (`30269` nodePort, `30631` healthCheckNodePort).
5. Scale the controller back to `replicas=1`. It adopts the existing
   Service rather than recreating it.

The pinned manifest was kept at `/tmp/eg-public-svc-pinned.yaml` on the
homelab host (never in git — operator-owned object), so it did not survive
the reboot that preceded 2026-12-14. That manual pin is now **gone**: when
the Service was recreated the controller allocated a fresh ClusterIP
(`10.43.201.212` → `10.43.190.154`) and a new nodePort (`30269` → `31080`).
`frpc.toml` tracks the live controller-allocated value instead. Treat the
procedure above as history, and the "re-pin" below as the actual workflow.

### When the pin breaks

The pin is preserved across pod restarts, controller restarts, helm
upgrades that don't recreate the Service, and node reboots. It is
**lost** if:

- The `public` Gateway is deleted and recreated (Service gets a new
  ownerRef and the controller allocates a fresh ClusterIP).
- The `gateway` namespace is recreated.
- envoy-gateway is uninstalled and reinstalled.

If you see external traffic time out after any of those, re-pin:

```sh
# 1. Read whatever ClusterIP the controller allocated
NEW_IP=$(kubectl -n gateway get svc \
  -l gateway.envoyproxy.io/owning-gateway-name=public \
  -o jsonpath='{.items[0].spec.clusterIP}')

# 2. Update frpc.toml in this repo
sed -i "s/localIP = \"10\.43\.[0-9.]*\"/localIP = \"${NEW_IP}\"/" frpc.toml

# 3. Push the config to the host
make configure
```

Or, if you want the previous IP back, redo the scale-delete-apply-scale
dance above.

## Day-to-day operations

```sh
make configure       # edited frpc.toml? push it and restart
make secret-rotate   # pull new FRP_AUTH_TOKEN from 1Password, restart
make status          # systemctl status frpc
make logs            # journalctl -u frpc -f
```

## Diagnostic checklist

External traffic to `*.62a.quanianitis.com` failing? Walk the chain:

```sh
# 1. Is frpc running on the host?
systemctl is-active frpc

# 2. Does its local target answer?
curl -sk --resolve argocd.62a.quanianitis.com:443:10.43.190.154 \
  https://argocd.62a.quanianitis.com/ -o /dev/null -w '%{http_code}\n'
# Expect 401 (Envoy + OIDC reachable). `--resolve` only applies to the port
# named inside it — a mismatched port silently bypasses the override.

# 3. Does the VPS-side frps see the tunnel?
ssh root@47.250.55.24 'systemctl is-active frps; ss -lntp | grep -E ":(443|7000) "'
# frps binds :443 only AFTER the gateway-https proxy registers. Seeing
# :7000 without :443 means frps refused it — check that frps.toml
# allowPorts contains { start = 443, end = 443 }, then `systemctl restart frps`.

# 4. End-to-end via the VPS
curl -sI https://argocd.62a.quanianitis.com/ | head -5
```

Step 2 failing while pods are healthy = ClusterIP drifted; re-pin.
Step 2 working and step 4 failing = frps/frpc tunnel, check the token
and `journalctl -u frpc`.

If `ssh -p 2222 <vps>` connects but HTTPS does not, the tunnel
half-registered: frps accepted `ssh` and refused `gateway-https`. That is
always `allowPorts` on the server — a refused proxy does not stop frps from
starting, and the client logs it as `start proxy success` only when allowed.

## What this README does not cover

- VPS-side frps config — lives on `root@47.250.55.24`, see
  `/etc/frp/frps.toml` on that host.
- TLS termination — handled inside the cluster by cert-manager +
  Envoy Gateway listener. frps/frpc are TCP passthrough only.
- DNS — the **wildcard** A records `*` in `62a.quanianitis.com` and
  `*` in `api.quanianitis.com` point at the VPS IP, managed in
  Cloudflare, not in this repo. Keep them DNS-only (grey cloud):
  orange-cloud proxying breaks frp's TCP passthrough and the SSH tunnel.
- The auth token — `op://quanianitis.com/frp-auth-token/password`. There is
  no vault named `Homelab`, so the `OP_ITEM` default in the Makefile fails,
  and `op` is not installed on this host; write `/etc/frp/frpc.env` from the
  Mac instead.
