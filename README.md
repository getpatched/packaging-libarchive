# GetPatched recipe: libarchive

GetPatched maintains selected, tested security backports for package versions whose normal public support has ended. This repository contains the recipe and evidence inputs; it does not vendor a duplicate upstream source tree.

## Targets

| Target ID | Distribution and pinned source | GetPatched version | Binaries | State |
|---|---|---|---|---|
| `ubuntu-focal-amd64` | Ubuntu 20.04 LTS, public updates; [`3.4.0-2ubuntu1.5`](targets/ubuntu/focal-amd64.json) | `3.4.0-2ubuntu1.5+getpatched1` | `libarchive13`, `libarchive-tools` | [Available through public APT](https://github.com/getpatched/platform/blob/main/docs/public-apt.md) |
| `debian-trixie-amd64` | Debian 13; [`3.7.4-4+deb13u1`](targets/debian/trixie-amd64.json) | `3.7.4-4+deb13u1+getpatched1` | `libarchive13t64`, `libarchive-tools` | Unpublished development build. The Platform release policy has no libarchive entry for Trixie. |

Focal uses immediate public release after verification. Trixie publication requires a reviewed libarchive release entry, an enabled Trixie repository, and current release verification.

## Recipe structure and target support

[package-manifest.json](package-manifest.json) is the package index. It points to one target file per distro, release, and architecture. Each target file holds its exact base, source publication, pinned .dsc and source archives, supported source versions, package version, binary names, patch IDs, and changelog entry. The platform repository's packages.json separately pins the target's build image, snapshot repositories, runner, scan ecosystem, release policy, and whether repository publication is supported.

A target ID names a distribution, release codename, and architecture, such as `ubuntu-focal-amd64` or `debian-trixie-amd64`. The package manifest and platform policy keep each target's source pins, patches, binary names, and test evidence independent. CI verifies amd64 user-space behavior inside Linux containers using the runner's host kernel. No specific kernel version or arm64 target is configured.

The fetched source is the distribution's complete source package, including distro-specific packaging and existing patches. An upstream Git submodule alone would omit that state. Source files are pinned by URL, size, and SHA-256. Signed Debian Sources indexes authenticate the Trixie source-file hashes. The target recipes record the limits of separate uploader and upstream signature verification.

## Patch and version policy

patches/metadata.json records each patch's purpose, checksum, upstream provenance, CVEs, regression tests, and appliesTo targets. An applicability entry may pin one exact source version or express inclusive/exclusive Debian-version bounds. The target's supportedSourceVersions remains an explicit allowlist: a version inside a patch range is not enough to build unless the target lists it and the build and regressions pass. Current patches are pinned to the exact version above.

The output version retains the full distro source version and adds `+getpatched1`. A new patch release from the same base advances the serial (`+getpatched2`); a changed distro source version gets its own reviewed target pin and release policy.

`CVE-2026-4111.patch` backports libarchive's RAR5 filter-block bound check for Ubuntu Focal. Its encoded fixture must time out against the vulnerable baseline and be rejected promptly by the installed patched package; a normal `bsdtar` create/extract consumer check follows. `CVE-2026-16517.patch` is scoped only to Debian Trixie source `3.7.4-4+deb13u1`; it avoids signed overflow in encrypted ZIP size checks. Hosted run [41756486947](https://github.com/getpatched/platform/actions/runs/41756486947) passed the exact-source UBSan proof, full package build/tests, installed baseline and patched regressions, package-aware and OSV before/after scans, Trivy reports, consumer checks, and temporary signed APT client verification. This is development verification only; no binaries or production repository metadata were published. `zstd-test-two-byte-tolerance.patch` is a separate test-only compatibility adjustment for the pinned Focal source; it changes no runtime package code and claims no CVE.

## Sponsorship and licensing

Focal has no sponsor-only binary period. Every active individual GitHub Sponsors tier receives early access to targets explicitly marked sponsor-first; there is no tier allowlist or minimum amount. A one-time sponsorship qualifies only while GitHub reports it active. Organization sponsorships are not yet supported because the service cannot securely map one to a specific GitHub user; organization membership alone never grants access. For sponsor-first targets, access ends when GitHub reports the sponsorship inactive. GetPatched does not permit redistribution of official early-channel binaries before public release; upstream and distribution license rights remain in force.

GetPatched-authored recipes, patches, tests, and documentation are MIT-licensed from day one. Anyone may build from public source and redistribute an independent build under MIT and applicable third-party licenses. The MIT file does not replace upstream or Ubuntu copyright and licensing obligations in the source or compiled package. Preserve LICENSES/ubuntu-source-copyright and comply with each included component's license. The prior full-source snapshot remains on the legacy branch: https://github.com/getpatched/packaging-libarchive/tree/legacy

## Build and verification

To verify Focal locally, use a disposable Ubuntu 24.04 host with Git, Python 3.12, GnuPG, current CA certificates, and BuildKit-enabled Docker with `linux/amd64` support. On other Linux hosts, set `GETPATCHED_CA_BUNDLE` if the system bundle is outside `/etc/ssl/certs/ca-certificates.crt`. Start from a clean checkout and use a new output directory:

    git clone https://github.com/getpatched/platform.git
    git clone --branch getpatched/focal https://github.com/getpatched/packaging-libarchive.git
    python3 platform/scripts/build-package.py --source packaging-libarchive --target ubuntu-focal-amd64 --output build/libarchive

[Package CI](https://github.com/getpatched/packaging-libarchive/actions/workflows/package-ci.yml) runs after pushes to `getpatched/focal` and `getpatched/debian-trixie`. It builds the targets in the pushed commit's manifest. Maintainers can also dispatch the workflow on either branch with `drift` off. The weekly schedule checks source and dependency drift. Job logs are public. Build-input artifacts are retained for 30 days, and test and scan artifacts for 14 days.

Package CI builds from the recipe's pinned sources and runs the configured package tests, compatibility checks, temporary signed APT binary installation, and paired scans. The run leaves production unchanged. [Retained Trixie evidence](https://github.com/getpatched/packaging-libarchive/actions/runs/48878533778#artifacts)

The separate Focal Platform builder above runs installed baseline and patched checks, retains scan evidence, and tests binary installation and source retrieval through a temporary signed APT repository. It leaves production unchanged. Ubuntu Pro/ESM compatibility remains outside the tested scope.
