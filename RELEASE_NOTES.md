# Kubernetes v1.37.3 — ReadyStack release `v1.37.3-CE-ubuntu24.04-r3`

Generated 2026-12-04 from this release's build records and strategy. Statements that come from a single record name it in brackets; the others come from this release's strategy and build log.

## Release

- **Image:** `readystack/kubernetes:v1.37.3-CE-ubuntu24.04-r3` (linux/amd64). Index digest `sha256:8b8db8726e7470948d7c854ff3c08a4bd28f9f457db522f693d02487da1b4598` [`docs/provenance/LOCKED_DIGEST.txt`].
- **Image manifest digest:** `sha256:48cd89ecbe5dc75edfc56702caf5e9840dfc019faa4151ec250f39ebe6f7457a` [`TARGET_DIGEST.txt`].
- **Upstream:** Kubernetes v1.37.3 built from source at `v1.37.3` of https://github.com/kubernetes/kubernetes — upstream notes: https://github.com/kubernetes/kubernetes/releases/tag/v1.37.3 [`docs/provenance/BUILD_RECIPE.json`].
- **Base image:** `ubuntu:24.04`; runtime user `kube`.
- **Build:** `source-rebuild-go`, compiled offline with `--network=none`.
- **Supersedes:** ReadyStack release `v1.37.3-CE-ubuntu24.04-r2`.

## What changed in this release

- Upstream version unchanged (v1.37.3); ReadyStack rebuild.
- Minimum dependency versions ReadyStack enforces on top of upstream (raised only where upstream's own version was lower); shipped versions from the SBOM [`docs/sbom/SBOM.json`]:
  - `golang.org/x/net` raised from upstream's `v0.57.0` to at least `v0.62.0` (shipped: `v0.62.0`)
  - `golang.org/x/crypto` raised from upstream's `v0.54.0` to at least `v0.56.0` (shipped: `v0.58.0`)
  - `golang.org/x/text` raised from upstream's `v0.40.0` to at least `v0.41.0` (shipped: `v0.43.0`)
  - `golang.org/x/mod` raised from upstream's `v0.37.0` to at least `v0.40.0` (shipped: `v0.41.0`)
  - `google.golang.org/grpc` raised from upstream's `v1.82.1` to at least `v1.83.2` (shipped: `v1.83.2`)
  - `go.etcd.io/etcd/client/pkg/v3` raised from upstream's `v3.7.0` to at least `v3.7.2` (shipped: `v3.7.2`)
  - `go.etcd.io/etcd/client/v3` raised from upstream's `v3.7.0` to at least `v3.7.2` (shipped: `v3.7.2`)
  - `go.etcd.io/etcd/api/v3` raised from upstream's `v3.7.0` to at least `v3.7.2` (shipped: `v3.7.2`)
  - `github.com/moby/sys/user` at least `v0.4.1` (shipped: `v0.4.1`)
  - `github.com/klauspost/compress` at least `v1.20.2` (shipped: `v1.20.2`)
  - `go.opentelemetry.io/otel` raised from upstream's `v1.44.0` to at least `v1.47.0` (shipped: `v1.47.0`)
  - `go.opentelemetry.io/otel/trace` raised from upstream's `v1.44.0` to at least `v1.47.0` (shipped: `v1.47.0`)
  - `go.opentelemetry.io/otel/sdk` raised from upstream's `v1.44.0` to at least `v1.47.0` (shipped: `v1.47.0`)
  - `go.opentelemetry.io/otel/metric` raised from upstream's `v1.44.0` to at least `v1.47.0` (shipped: `v1.47.0`)
  - `go.opentelemetry.io/otel/exporters/otlp/otlptrace` raised from upstream's `v1.44.0` to at least `v1.47.0` (shipped: `v1.43.0`)
  - `go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc` raised from upstream's `v1.44.0` to at least `v1.47.0` (shipped: `v1.43.0`)
- Kubernetes v1.37.3 is unchanged from the release this supersedes (v1.37.3-CE-ubuntu24.04-r2); this release rebuilds it. Changes: libssl3t64 moves from 3.0.13-0ubuntu3.17 to 3.0.13-0ubuntu3.18 (USN-9466-1); openssl moves from 3.0.13-0ubuntu3.17 to 3.0.13-0ubuntu3.18 (USN-9466-1). Settings, ports and data volumes are those of v1.37.3-CE-ubuntu24.04-r2: replace the container with this image on the same volumes.

## Security status at release (measured 2026-12-04)

- **Docker Scout:** 0 fixable critical/high vulnerabilities; runs as `999` (non-root); SBOM + provenance attestations present (SPDX SBOM + SLSA v1) [`docs/provenance/SCOUT_VERDICT.json`].
- **OSV cross-check:** no fixable critical/high vulnerability beyond Docker Scout's findings.
- **Signature:** cosign signature verified by ReadyStack's release gate before publishing; check it yourself with `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/kubernetes:v1.37.3-CE-ubuntu24.04-r3` (signatures are recorded in the public Sigstore transparency log).
- **ReadyStack release check at release:** passed (ReadyStack's own test, not a Docker Scout grade). Vulnerabilities are disclosed every day and the image never changes, so it is re-checked daily, beside Docker Scout's own dated grade, at https://readystack.dev/queue.
- **Before exposing this service:** The single-node mode runs with --privileged and root, like every containerised Kubernetes node: a Pod that escapes its container is root in a privileged container. Run workloads you trust, or use the default control-plane mode, which needs neither.
- **Before exposing this service:** admin.conf and super-admin.conf under /var/lib/kubernetes grant full control of the cluster; super-admin.conf is in system:masters and bypasses RBAC. Keep the volume private.
- **Before exposing this service:** Port 6443 is the API server; publish it only where clients need it (-p 127.0.0.1:6443:6443 for local use).

## Reproducibility

Rebuilds offline from this archive to the identical image digest `sha256:48cd89ecbe5dc75edfc56702caf5e9840dfc019faa4151ec250f39ebe6f7457a`: run `./BUILD_OFFLINE.sh`, then `./VERIFY_OFFLINE.sh` (add `--online` to confirm the Docker Hub tag holds the same digest). Before publishing, ReadyStack rebuilt the kit with `./BUILD_OFFLINE.sh` and compared the result with the published digest [`docs/provenance/REPRO_VERIFICATION.json`], then ran `./BUILD_OFFLINE.sh` and `./VERIFY_OFFLINE.sh` from this archive (without `--online`).

## Validation

- 13 of 13 use cases passed (13 authored) against the running image [`docs/validation/test-results.json`].

## Known issues

- **low** (ReadyStack package): Security report: sbom/SBOM.json (SPDX packages): otlptrace and otlptracegrpc are v1.43.0 in etcd, v1.46.0 in containerd and crictl, v1.47.0 in the Kubernetes binaries; go.opentelemetry.io/otel is v1.47.0 everywhere… [`RSD-kubernetes-d2f13fcfc8`]
- **low** (ReadyStack package): Security report: sbom/SBOM.json (SPDX packages): otlptrace and otlptracegrpc are v1.43.0 in etcd, v1.46.0 in containerd and crictl, v1.47.0 in the Kubernetes binaries; go.opentelemetry.io/otel is v1.47.0 everywhere… [`RSD-kubernetes-7d78236e5d`]
- Open review finding about these release notes (they are rendered from the defects ledger, and the next review checks them again): sbom/SBOM.json (SPDX packages): otlptrace and otlptracegrpc are v1.43.0 in etcd, v1.46.0 in containerd and crictl, v1.47.0 in the Kubernetes binaries; go.opentelemetry.io/otel is v1.47.0 everywhere… [`RSD-kubernetes-d3121f1e22`]
- Open review finding about these release notes (they are rendered from the defects ledger, and the next review checks them again): sbom/SBOM.json (SPDX packages): otlptrace and otlptracegrpc are v1.43.0 in etcd, v1.46.0 in containerd and crictl, v1.47.0 in the Kubernetes binaries; go.opentelemetry.io/otel is v1.47.0 everywhere… [`RSD-kubernetes-f902252bb7`]

## Defects fixed

- 11 problems found before release and fixed before it shipped (11 by review); each is listed in `docs/defects/defects.json`.

## Verify this archive

```
sha256sum -c CHECKSUMS.sha256
./BUILD_OFFLINE.sh && ./VERIFY_OFFLINE.sh --online
cosign verify --key https://readystack.dev/keys/cosign.pub readystack/kubernetes:v1.37.3-CE-ubuntu24.04-r3
```

ReadyStack records every signature in the public Sigstore transparency log (Rekor), so the command needs no extra flags.

