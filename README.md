# helm-clamav

A small, self-contained Helm chart for [ClamAV](https://www.clamav.net/) that
uses the **official `clamav/clamav` image** from Cisco-Talos.

The official image runs the **freshclam daemon and clamd in a single
container**, so the signature database updates itself automatically — there is
no need for a freshclam init container, sidecar, or CronJob. The chart also
supports mounting a volume (e.g. NFS) to scan and configuring a custom
namespace.

- Image: [`clamav/clamav`](https://hub.docker.com/r/clamav/clamav)
- Docs: <https://docs.clamav.net/manual/Installing/Docker.html>

## Requirements

- Kubernetes 1.21+
- Helm 3.x
- **Memory:** ClamAV loads the signature DB (~1.2 GB+) into RAM. The official
  docs recommend **~4 GB**; 2 GB may be insufficient. Defaults: request `2Gi`,
  limit `4Gi`.

## Install

```bash
helm install clamav ./helm-clamav -n clamav --create-namespace
```

Or with custom values:

```bash
helm install clamav ./helm-clamav -f my-values.yaml
```

On first start, `clamd` must load the database into RAM (and may wait for the
first `freshclam` run), so the pod can take several minutes to become Ready.
The `startupProbe` allows up to ~10 minutes by default.

## Configuration

| Key | Default | Description |
| --- | --- | --- |
| `image.repository` | `clamav/clamav` | Official image (no third-party fork). |
| `image.tag` | `"1.4"` | Feature tag (ships a preloaded DB). |
| `image.pullPolicy` | `IfNotPresent` | Pull policy. |
| `namespace.name` | `clamav` | Namespace for all resources. |
| `namespace.create` | `true` | Whether the chart creates the namespace. |
| `replicaCount` | `1` | Number of replicas. |
| `timezone` | `UTC` | `TZ` env value. |
| `service.type` | `ClusterIP` | Service type. |
| `service.port` | `3310` | clamd TCP port. |
| `env.FRESHCLAM_CHECKS` | `"24"` | DB update checks per day (~hourly). |
| `env.CLAMD_STARTUP_TIMEOUT` | `"1800"` | Seconds to wait for clamd to start. |
| `env.CLAMAV_NO_MILTERD` | `"true"` | Disable the milter daemon. |
| `extraEnv` | `[]` | Extra env entries (`[]v1.EnvVar`). |
| `clamd.overrideConfig` | `true` | Mount a custom `/etc/clamav/clamd.conf`. |
| `clamd.config` | see values | Raw `clamd.conf` contents. |
| `resources` | req `2Gi`/`250m`, lim `4Gi`/`1` | Pod resources. |
| `securityContext` | seccomp + no privesc | Container security context. |
| `podSecurityContext` | `{}` | Pod security context. |
| `startupProbe` / `readinessProbe` / `livenessProbe` | enabled | Use `clamdcheck.sh`. |
| `scanData.enabled` | `false` | Mount a volume to scan. |
| `scanData.mountPath` | `/scandata` | Where the scan volume is mounted. |
| `scanData.readOnly` | `true` | Mount read-only. |
| `scanData.nfs.server` / `scanData.nfs.path` | `nfs.example.local` / `/export/scan-data` | NFS source. |
| `nodeSelector` / `tolerations` / `affinity` | `{}` | Scheduling. |

### Scanning files

Mount the data you want to scan with `scanData`, then:

```bash
kubectl exec -n clamav deploy/clamav -- \
  clamdscan --multiscan --fdpass -i /scandata/<your-folder>
```

Test detection with the standard [EICAR](https://www.eicar.org/download-anti-malware-testfile/)
file: drop it into a mounted folder and scan.

### Using NFS: what to prepare and how to verify

Set these values:

```yaml
scanData:
  enabled: true
  mountPath: /scandata
  readOnly: true
  nfs:
    server: "nfs.example.local" # your NFS server IP/hostname
    path: "/export/scan-data"   # your exported NFS path
```

How to find the correct NFS `server` and `path` from existing storage:

1. List PVs and identify the target one:

```bash
kubectl get pv -o wide
```

2. Inspect the PV and read `spec.nfs.server` + `spec.nfs.path`:

```bash
kubectl get pv <pv-name> -o yaml
```

3. If you start from a PVC, resolve PV first:

```bash
kubectl get pvc -A
kubectl get pvc -n <namespace> <pvc-name> -o jsonpath='{.spec.volumeName}{"\n"}'
kubectl get pv <volume-name> -o yaml
```

Quick runtime checks after deploy:

```bash
kubectl get pods -n <clamav-namespace>
kubectl exec -n <clamav-namespace> deploy/clamav -- ls -la /scandata
kubectl exec -n <clamav-namespace> deploy/clamav -- clamdscan --multiscan --fdpass -i /scandata/<target-folder>
```

### Not using NFS: how to change values

Disable the built-in NFS mount and provide your own volume via
`extraVolumes`/`extraVolumeMounts` (example with PVC):

```yaml
scanData:
  enabled: false
extraVolumes:
  - name: scan-data
    persistentVolumeClaim:
      claimName: my-pvc
extraVolumeMounts:
  - name: scan-data
    mountPath: /scandata
    readOnly: true
```

You can also use other volume types (`hostPath`, `configMap`, `emptyDir`, etc.)
in `extraVolumes` as needed by your environment.

## Rootless (hardening)

By default the image entrypoint `/init` starts as root to `chown
/var/lib/clamav`, then `clamd` drops to the `clamav` user (set in
`clamd.conf`). To run as a true non-root user, use the image entrypoint
`/init-unprivileged` and set `securityContext.runAsUser` to the `clamav` uid.
See the [non-root section of the docs](https://docs.clamav.net/manual/Installing/Docker.html).

## ArgoCD

This is a standard Helm chart, so point an ArgoCD `Application` at it with a
Helm source, or render it (`helm template`) into a raw-manifest repo if your
ApplicationSet uses a git directory generator.

## Source

<https://github.com/ncmink/helm-clamav>

## License

- This chart is licensed under the [MIT License](./LICENSE).
- ClamAV itself is licensed under GPLv2 by Cisco-Talos.
