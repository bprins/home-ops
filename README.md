# 🏠 home-ops

My home Kubernetes cluster, run the GitOps way. A 3-node [Talos Linux](https://www.talos.dev/) cluster kept in sync by [Flux](https://fluxcd.io/).

This repository is based on [@onedr0p](https://github.com/onedr0p)'s [cluster template](https://github.com/onedr0p/cluster-template).

## Stack

- **OS**: [Talos Linux](https://www.talos.dev/), machine config managed with [topf](https://github.com/postfinance/topf)
- **GitOps**: [Flux CD](https://fluxcd.io/) via the [Flux Operator](https://github.com/controlplaneio-fluxcd/flux-operator)
- **Secrets**: [SOPS](https://github.com/getsops/sops) + [age](https://github.com/FiloSottile/age); secrets are committed encrypted, mostly as `*.sops.yaml` (`talos/topf.yaml` encrypts only its `secretDomain` field)
- **Tooling**: [mise](https://mise.jdx.dev/) for pinned CLI tools, [Task](https://taskfile.dev/) for automation
- **Updates**: [Renovate](https://www.mend.io/renovate) opens PRs for Helm charts, container images, Flux and kustomize sources, GitHub Actions and the mise toolchain ([.renovaterc.json5](.renovaterc.json5))
- **CI / review**: [flate](https://github.com/home-operations/flate) renders the whole repo on every PR, and a self-hosted [kritika](https://github.com/home-operations/kritika) reviews it

## Components

| Area | Components |
| --- | --- |
| Networking | [Cilium](https://cilium.io/) (CNI), [CoreDNS](https://coredns.io/), [Envoy Gateway](https://gateway.envoyproxy.io/) (Gateway API), [cert-manager](https://cert-manager.io/), [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/) |
| DNS | [external-dns](https://kubernetes-sigs.github.io/external-dns/) for Cloudflare, plus [external-dns-unifi-webhook](https://github.com/home-operations/external-dns-unifi-webhook) for the UniFi console |
| Storage | [rook-ceph](https://rook.io/) (`CephBlockPool` + `CephFilesystem`), [snapshot-controller](https://github.com/kubernetes-csi/external-snapshotter) |
| Data | [CloudNativePG](https://cloudnative-pg.io/) for Postgres, [kopiur](https://github.com/home-operations/kopiur) for PVC backups |
| Observability | [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack), [Grafana operator](https://grafana.github.io/grafana-operator/), [VictoriaLogs](https://docs.victoriametrics.com/victorialogs/), [blackbox-exporter](https://github.com/prometheus/blackbox_exporter), [smartctl-exporter](https://github.com/prometheus-community/smartctl_exporter), [prometheus-adapter](https://github.com/kubernetes-sigs/prometheus-adapter), [silence-operator](https://github.com/giantswarm/silence-operator), [gatus-sidecar](https://github.com/home-operations/gatus-sidecar), an [OhmGraphite](https://github.com/nickbabcock/OhmGraphite) scrape of a Windows host |
| Cluster | [metrics-server](https://github.com/kubernetes-sigs/metrics-server), [generic-device-plugin](https://github.com/squat/generic-device-plugin), [reloader](https://github.com/stakater/Reloader), [spegel](https://github.com/spegel-org/spegel) (peer-to-peer image mirror), a read-only service account for the Hermes agent |
| Apps | [Atuin](https://atuin.sh/), [ntfy](https://ntfy.sh/), price-patrol, [Home Assistant](https://www.home-assistant.io/) (routed to an external host), [Radarr](https://radarr.video/), [Prowlarr](https://prowlarr.com/), [qBittorrent](https://www.qbittorrent.org/) behind [gluetun](https://github.com/qdm12/gluetun) (PIA), [qui](https://getqui.com/), echo (test backend) |

## How traffic gets in

There are two Envoy Gateways in the `network` namespace, both serving the same `*.${SECRET_DOMAIN}` wildcard certificate from cert-manager:

- **`envoy-external`**: public. Cloudflare reaches it through the `cloudflared` tunnel. external-dns publishes a proxied Cloudflare record, pointing at the tunnel, for every HTTPRoute attached to this Gateway. The Gateway carries the label `external-dns.home.arpa/enabled=true`, and that label is what external-dns filters on.
- **`envoy-internal`**: LAN only. Nothing about it is published to Cloudflare.

`unifi-dns` writes a record to the UniFi console for every HTTPRoute on either Gateway, so LAN clients resolve all hostnames straight to the Gateway IPs without going through Cloudflare. In-cluster CoreDNS forwards `${SECRET_DOMAIN}` to the console as well.

To expose an app, attach its HTTPRoute to `envoy-internal`. Attach it to `envoy-external` as well only if it should be public.

## Repository structure

Follows a three-layer pattern:

```
.
├── bootstrap/            # One-shot cluster bring-up (helmfile: CRDs + core releases)
├── kubernetes/
│   ├── apps/             # Applications, grouped by namespace
│   │   └── <namespace>/
│   │       ├── kustomization.yaml     # Lists each unit's ks.yaml
│   │       └── <unit>/
│   │           ├── ks.yaml            # Flux Kustomization
│   │           └── app/               # HelmRelease + OCIRepository + extras
│   ├── components/       # Reusable Kustomize components (see below)
│   └── flux/             # Flux config (cluster kustomization, HelmRepositories)
├── scripts/              # Bootstrap helper scripts
├── talos/                # Talos machine config (topf + SOPS)
├── .taskfiles/           # Task definitions (bootstrap:*, talos:*)
├── Taskfile.yaml         # Task entrypoint
└── .mise.toml            # Pinned CLI toolchain
```

A _unit_ is one Flux Kustomization. Most hold a single app under `app/` (e.g. `apps/network/envoy-gateway/`), but a unit can group several related apps in named sibling directories instead (e.g. `apps/network/external/` covers `external-dns` and `cloudflared`).

`kubernetes/components/` holds reusable components:

- `common/` — namespace plus the SOPS-encrypted cluster secrets and age key
- `alerts/` — Flux notification `Provider` and `Alert` that send Flux events to Alertmanager
- `repos/app-template` — shared `OCIRepository` for the app-template chart
- `zeroscaler/` — HPA that scales an app between 0 and 1 replicas on `probe_success{job="nfs_probe"}`, so apps that mount the NAS stop while it is unreachable. Add it to the app's `ks.yaml` under `spec.components` and set `postBuild.substitute.APP` to the workload name. Optional overrides: `CONTROLLER` (default `StatefulSet`), `ZEROSCALER_METRIC_NAME` (default `probe_success`), `ZEROSCALER_JOB_NAME` (default `nfs_probe`)

The first three are referenced from the namespace-level `kustomization.yaml`.

## Prerequisites

- [mise](https://mise.jdx.dev/) to install the CLI tools the tasks need (`task`, `kubectl`, `flux`, `helm`, `helmfile`, `talosctl`, `topf`, `sops`, `yq`):

    ```sh
    mise trust
    mise install
    ```

- `age.key`, the age private key for the recipient in `.sops.yaml`. It is the one thing that cannot be recovered from this repository: without it, no secret here (including the Talos secrets bundle) can be decrypted.

The local files below are git-ignored. `.mise.toml` and `Taskfile.yaml` point `SOPS_AGE_KEY_FILE`, `KUBECONFIG` and `TALOSCONFIG` at exactly these paths, so tasks fail their preconditions if the files are anywhere else:

| File | Created by | Needed for |
| --- | --- | --- |
| `age.key` | you (keep a copy outside the repo) | everything that decrypts secrets, including all topf tasks |
| `kubeconfig` | `task bootstrap:talos`, or `topf kubeconfig > ../kubeconfig` from `talos/` | `kubectl`, `flux`, `task reconcile`, `task bootstrap:apps` |
| `talos/talosconfig` | `task bootstrap:talos` or `task talos:talosconfig` | `talosctl` and `task talos:upgrade-k8s` |

## Usage

Bootstrap (initial cluster bring-up, nodes booted into Talos maintenance mode):

```sh
task bootstrap:talos   # generate secrets, apply Talos config, bootstrap etcd,
                       # write kubeconfig and talosconfig
task bootstrap:apps    # namespaces + SOPS secrets + CRDs, then Cilium, CoreDNS, spegel,
                       # cert-manager and Flux; Flux takes over from there
```

Day-to-day:

```sh
task reconcile                          # force Flux to sync with the repo
task talos:nodes                        # list nodes and their state
task talos:render                       # render Talos machine configs to talos/rendered
task talos:diff                         # show pending config changes (dry run)
task talos:apply                        # apply Talos config to all nodes
task talos:apply-node NODE=<host>       # apply Talos config to one node (e.g. talos00)
task talos:upgrade                      # upgrade Talos on all nodes, one at a time
task talos:upgrade-node NODE=<host>     # upgrade Talos on one node
task talos:upgrade-k8s                  # upgrade the Kubernetes version
task talos:talosconfig                  # (re)write talos/talosconfig for talosctl
```

Task definitions live in [.taskfiles/](.taskfiles); run `task` with no arguments to list them.

> [!WARNING]
> `task talos:reset` destroys the cluster and returns every node to maintenance mode, wiping the `STATE` and `EPHEMERAL` partitions. It prompts before running.

## Disaster recovery

The cluster can be rebuilt from this repository plus `age.key`. These must exist outside the cluster:

- `age.key`
- the TrueNAS SFTP target holding the kopiur backup repository
- the Cloudflare account and tunnel, and the UniFi console (their credentials are in the repository, encrypted)

Before you start, check that the kopiur repository on TrueNAS still holds recent snapshots for the apps below. The restore cannot tell "no snapshot" apart from "first install".

Rebuild:

1. Boot the nodes into Talos maintenance mode, then run `task bootstrap:talos` and `task bootstrap:apps`.
2. Flux reconciles everything else in dependency order. rook-ceph-cluster waits for snapshot-controller, and each `backup/` unit waits for rook-ceph-cluster and the kopiur repository.
3. Atuin, ntfy and price-patrol get their PVC from a kopiur `Restore` populator, which fills it from the latest snapshot before the app starts. If no snapshot is found, their `Restore` uses `onMissingSnapshot: Continue` and the app starts on an **empty** volume without failing. Check that the data came back.
4. Grafana is backed up (`grafana-operator/backup/`), but grafana-operator creates `grafana-pvc` without a `Restore` data source, so it comes back empty. Restore it from kopiur by hand. Dashboards and datasources are CRs in git and come back regardless.

Everything else comes back empty, including kritika's Postgres database and Prometheus/VictoriaLogs history.
