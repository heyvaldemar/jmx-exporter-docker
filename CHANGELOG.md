# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
The images are tagged by jmx_exporter release; these versions describe the
image and the pipeline that builds it.

## [Unreleased]

### Fixed

- **The links on the Docker Hub page work.** Docker Hub does not know this repository, so `LICENSE`, `SECURITY.md` and every other relative link of the README led to a 404 there. The publish workflow now sends them written out in full, and `tests/docker-hub-page.py` fails when a link leads nowhere or when the page would be longer than the 25,000 bytes Docker Hub keeps.

### Security

- **`debian:trixie-slim` was rebuilt upstream**; the pin moved from `sha256:8aa5a7bf5a19…` to `sha256:353279db7fe2…`. Same tag, a rebuilt base: the usual shape of a security fix in a base layer. The published tags carry it once the image is rebuilt, tested and signed from this commit.

## [1.0.5] - 2026-12-08

### Added

- **SLSA Build L3 provenance on every published digest.** After the build job has signed a line's index digest and attached the SBOMs and the VEX, `slsa-github-generator` (a reusable workflow GitHub runs in its own job, with its own identity, so the job that builds cannot reach the key that signs the provenance) attaches provenance to it as a signed attestation, and a job on a fresh runner with no login and no secret checks it with `slsa-verifier verify-image` for this repository and `main`. It runs after the tags are named: a failure moves no tag and fails the run. Images published before this release carry the signature, SBOMs and VEX but no provenance, and are not changed. `scripts/verify-release.sh` and the README give the command.
- **A VEX with decisions.** `vex/decisions.json` holds three standing rules and `scripts/make-vex.py` applies them: every finding the scanner reports is `affected`, with the action that follows (no fix exists yet; a fix exists in the distribution, which the Monday rebuild installs; a fix exists in a component built from a pinned release, which moves with a pull request). Nothing is called `not_affected`: the exporter and Debian's Java runtime are part of what a chart runs, and no check that runs on every image shows a package out of reach. None is left `under_investigation` (a test plants every severity, fix state and package kind). Until now the VEX said `under_investigation` for all 185 findings of 7 December.

### Changed

- `scripts/verify-release.sh` verifies the provenance too (the rehearsal skips it, for a copy has none) and fails when a finding is left `under_investigation`.

### Security

- **cosign moves from v2.6.1 to v2.6.6** wherever the pipeline installs it: the publish workflow, the signing and SBOM and VEX actions, and the rehearsal. v2.6.6 fixes two medium advisories about the old attestation format ([GHSA-vv3j-mww7-7h5p](https://github.com/sigstore/cosign/security/advisories/GHSA-vv3j-mww7-7h5p), [GHSA-m887-h3mp-ww97](https://github.com/sigstore/cosign/security/advisories/GHSA-m887-h3mp-ww97)). Still the v2 line: signatures stay tag-based on Docker Hub.

## [1.0.4] - 2026-12-02

### Added

- SPDX and CycloneDX SBOMs for each architecture, and an OpenVEX document for each architecture and for the index, attached to every published image as cosign attestations signed by the publish workflow's identity. The VEX starts honest: every finding nobody has reviewed is `under_investigation`; `vex/decisions.json` holds the reviews. The same as heyvaldemar/aws-kubectl-docker 2.3.3.
- `scripts/verify-release.sh`, the README's verification commands as a script, and a test that fails when the README and the script disagree. A rehearsal workflow runs the SBOM and VEX steps on a copy of the published image on every pull request that changes them.
- No image, tag or contract changes: the attestations are added beside the signature after the tags are named, and a failure to attach them fails the job without moving a tag. Each architecture's image also gets its own signature.

### Security

- **`debian:trixie-slim` was rebuilt upstream**; the pin moved from `sha256:a72b4433de1c…` to `sha256:8aa5a7bf5a19…`. Same tag, a rebuilt base: the usual shape of a security fix in a base layer. The published tags carry it once the image is rebuilt, tested and signed from this commit.

## [1.0.3] - 2026-11-15

### Changed

- **A tag never names an unsigned image.** The build pushes the image by digest, with no tag (`push-by-digest=true`). The signing action signs it, attests it, checks that the signature is on Docker Hub and verifies as this workflow, and only then points the tags at it, with `docker buildx imagetools create --prefer-index=false`, which copies the index as it is, so each tag names the signed digest. Until 1.0.2 the tags moved with the push: anything that failed between the push and the signature left them on an unsigned image for a while. A run that cannot sign now names nothing, and every tag keeps naming what it named. The signing test shows it: with signing failing, `latest` stays on the earlier run's signed image and a tag new in that run never appears. The same as heyvaldemar/aws-kubectl-docker 2.3.2.
- **Cosign is installed before anything is pushed.** The build job installs cosign v2.6.1 before the push, and the signing action finds it there; a failed install fails the job before even the untagged image is pushed.

## [1.0.2] - 2026-11-15

### Added

- **Every tag a run pushes is read back from Docker Hub after signing.** For each one the run resolves the digest the tag names now, and requires that digest's cosign signature (`sha256-<digest>.sig`, HTTP 200) and a `cosign verify` that passes: for the digest this run pushed, as this run's exact workflow identity and commit; for a digest another run has moved the tag to since, as this repository's publish workflow on any ref. A missing signature fails the job. A digest this run built is then signed again; a digest it did not build never is. It also runs after a push refused half way: the build reports no digest then, so the tags it had already moved are reported and fail the job, but are not signed. What it found goes to the run summary (`scripts/verify-published.sh`).
- **The signing steps are shown each failure they exist for, before anything is published.** Signing, attesting and reading back are one action, `.github/actions/sign-attest-verify`, the same as in heyvaldemar/aws-kubectl-docker 2.3.1. The build job runs it after its push, and a new `signing` job runs it six times on throwaway images in a registry on the runner, signed with keys made there. The cases: nothing planted; the real attestation step failing (the job has no OIDC token, so the step fails before it contacts anything; the image is signed before the failure, and the job still fails); signing failing; signing skipped without an error, where the read-back alone fails the job and signs the digest; a tag another run moved to an image signed by a stranger's key (the job fails, and that image is left as it is); and a push that stopped half way (the job fails, nothing is signed). Nothing reaches Docker Hub, GitHub's attestation store or Sigstore's public log. The build waits for it, and so does the required check.

### Changed

- **`SECURITY.md` and the image's `org.opencontainers.image.authors` label give the public contact address**, and `SECURITY.md` links GitHub's form for a private vulnerability report directly. The label reaches the published images with the next weekly rebuild; nothing else in them changes.

### Fixed

- **Signing no longer depends on the build attestation.** The cosign steps came after `actions/attest-build-provenance` and ran only if it succeeded: the order in which heyvaldemar/aws-kubectl-docker shipped an unsigned image on 2 November 2026, when Rekor, Sigstore's transparency log, answered its attestation 502 and three of its tags named that image for 37 hours. No run here hit it. The pushed digest is now signed first, then attested; a failed attestation still fails the job, after the signature exists. It is signed once, not once per tag (the signature belongs to the digest either way), and a failed attempt is tried again twice. The step that verified every tag's signature came after signing with the same condition, so it would have been skipped too; the read-back below replaces it.
- **The daily pin check no longer reports an index pushed again over the same builds as drift.** `freshness.yml` compared each pinned base digest with the digest its tag names now and failed on any difference, so a publisher pushing the index again over the very same images (a platform added, an attestation rewritten) turned it red for an image that had not changed. It now also compares the builds this image is made from under both digests: linux/amd64 alone when every stage from that base is built on the runner (`--platform=$BUILDPLATFORM` or `${BUILDPLATFORM}`), linux/amd64 and linux/arm64 when any stage is built for each published platform, as the fleet's triage judges a re-pushed base. The same builds pass with a notice naming both digests; a new build, or one that cannot be read, still fails.

## [1.0.1] - 2026-11-05

### Changed

- **Debian's 2026-11-04 `debian:trixie-slim` repush is the base.** The pin moves from `sha256:f6b08b09…` to `sha256:a72b4433…`. jmx_exporter 1.7.0, the Maven build image and the recorded checksums stay as they were.

## [1.0.0] - 2026-11-02

### Added

- **heyvaldemar/jmx-exporter: Prometheus's JMX exporter 1.7.0 on Debian 13 and Debian's OpenJDK 21, rebuilt every week.** Tags `1.7.0`, `1.7`, `1` and `latest`; `linux/amd64` and `linux/arm64`. `bitnami/jmx-exporter` has published only `latest` since August 2025, built on Photon OS, and its versioned tags stopped at `1.4.0-debian-12-r0`.
- **A drop-in for bitnami/jmx-exporter, checked on every build** against `bitnamilegacy/jmx-exporter:1.4.0-debian-12-r0`: user `1001`, the working directory `/opt/bitnami/jmx-exporter` with both jars and every example configuration, the same entrypoint, command, exposed port, `PATH`, `HOME` and build `SHELL`, Java at `/opt/bitnami/java`, every executable on its `PATH` or a reason in `tests/drop-in-absent.tsv`, and both images run with the charts' command line and securityContext against the same Java process, giving the same metric names.
- **Bitnami's own Kafka chart on kind**: its JMX exporter sidecar runs this image and reports the messages written to a topic before anything is published.
- **jmx_exporter built from source** at the commit its release tag names, with every Maven artifact the build resolves checked against a recorded SHA-512 (`maven/`).
- **No fixable critical or high finding**: `scripts/cve-gate.sh` refuses an image that carries one, in Debian's packages or in the libraries inside the jars.
- **A contract with the published image**: nothing a chart used under a tag disappears from it without a line in `tests/contract-removed.tsv`.
- **Every digest signed** with cosign, keyless, and every tag's signature verified after signing; SBOM, SLSA provenance and a GitHub build attestation; Trivy on the published image; CVE counts against the images it replaces after every publish.
- **Every test shown the breaks it exists for**: sixteen planted violations in `tests/plants.tsv`, run in CI before anything is published.

[Unreleased]: https://github.com/heyvaldemar/jmx-exporter-docker/compare/v1.0.4...HEAD
[1.0.4]: https://github.com/heyvaldemar/jmx-exporter-docker/releases/tag/v1.0.4
[1.0.3]: https://github.com/heyvaldemar/jmx-exporter-docker/releases/tag/v1.0.3
[1.0.2]: https://github.com/heyvaldemar/jmx-exporter-docker/releases/tag/v1.0.2
[1.0.1]: https://github.com/heyvaldemar/jmx-exporter-docker/releases/tag/v1.0.1
[1.0.0]: https://github.com/heyvaldemar/jmx-exporter-docker/releases/tag/v1.0.0
