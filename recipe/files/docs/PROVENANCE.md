# Provenance — Kubernetes (`v1.37.3-CE-ubuntu24.04-r2`)

Every item below is copied from a record in this archive; the record is named in brackets.

## Source

- Upstream repository: https://github.com/kubernetes/kubernetes
- Revision built: `v1.37.3` (commit `f81a9c5f95912fd97b7c8aa4966301aeae84a253`)
- Source tree: `5c9f1987524c00f18180060cbbbdc35bc4773cde73f239de33771feb49772fb7` over 31263 files [`docs/provenance/SOURCE_TREE_HASH.json`]
- Community Edition only: enterprise code is removed or refused before the build (CE audit at acquire).

## Build

- Method: `source-rebuild-go`; base image `ubuntu:24.04`
- Compiled with `--network=none` from vendored source, dependencies and base images; BuildKit pinned to `moby/buildkit:v0.31.2` (shipped in `toolchain/`).
- SOURCE_DATE_EPOCH: `1796190750` [`SOURCE_DATE_EPOCH.txt`]
- Frozen inputs: [`docs/provenance/FREEZE_MANIFEST.json`], build recipe: [`docs/provenance/BUILD_RECIPE.json`].

## Output

- Published image: `readystack/kubernetes:v1.37.3-CE-ubuntu24.04-r2` — index digest `sha256:d67ff3611688323698cfa7cd2a32734d392ed4afa6f79dc79eb58a8fb6220c8a` [`docs/provenance/LOCKED_DIGEST.txt`]
- linux/amd64 image digest `sha256:9cd243cce7a3076c552d1078281ebe1ca38ace080b073c7cae0700fc57d929e4` — reproduced from this archive before publishing [`docs/provenance/REPRO_VERIFICATION.json`].

## Attestations and signature

- SBOM + SLSA provenance attached to the image: attached: an SPDX SBOM and SLSA v1 provenance [`docs/provenance/SCOUT_VERDICT.json`]
- cosign signature by the ReadyStack release key: verified before publishing. Check it: `cosign verify --key https://readystack.dev/keys/cosign.pub readystack/kubernetes:v1.37.3-CE-ubuntu24.04-r2`

## Pinned inputs, and why

- 53 pinned inputs, each with where it came from, why this one, how it was checked and when it was decided: `docs/PINS.md` [`docs/provenance/PINS.json`] (upstream source 2, base and build images 3, image digests 2, dependency versions readystack sets 16, components from other repositories 7, pins in the kit's dockerfiles 20, readystack's build engine 1, dependencies upstream chose 2).

## Build trail

- How this release passed through the ReadyStack harness, record by record (every chain, drive, stage, review round, defect and check, each naming the record it is copied from): `ReadyStack-kubernetes-v1.37.3-CE-ubuntu24.04-r2.trail.json`, published beside this archive and signed with the release key (`ReadyStack-kubernetes-v1.37.3-CE-ubuntu24.04-r2.trail.json.sigstore`), and readable at https://readystack.dev/products/kubernetes/trail/v1.37.3-CE-ubuntu24.04-r2.

