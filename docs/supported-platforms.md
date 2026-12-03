# Supported Platforms

This page distinguishes three different questions that are easy to conflate:
what the `nise` CLI is *released* for, what developing Nise itself is
*supported* on, and what CI actually *exercises* on every push and pull
request. A platform only belongs in the third list if a CI job genuinely runs
on it — this page does not claim testing that does not happen.

## Release platforms

The release target is Linux, macOS, and Windows, each on amd64 and arm64 —
six binaries per release:

| OS | amd64 | arm64 |
|---|---|---|
| Linux | yes | yes |
| macOS | yes | yes |
| Windows | yes | yes |

`.goreleaser.yaml` builds exactly these six, and
`.github/workflows/release.yml` runs it when a `v*` tag is pushed. Every
binary is static (`CGO_ENABLED=0`) and built with `-trimpath` and the commit's
timestamp, so two builds of one tag are byte-identical and a checksum somebody
else computes means something.

The Homebrew tap serves four of the six — macOS and Linux on both
architectures — because Homebrew does not run on Windows; it installs the
same release archives, not a separate build (see
[cli-and-distribution.md](cli-and-distribution.md#the-homebrew-tap)).

This table and the configuration are checked against each other:
`test/release` fails if the release builds a pair this page does not promise,
or promises one it does not build. A table nobody verifies is a table that
eventually lies.

Run the cross-compile locally before tagging:

```sh
make release-snapshot
```

CI does not build all six on every push; see [checks.md](checks.md) for why.

## Development-supported platforms

Building and testing Nise itself — not a generated application — is supported
on Linux, macOS, and Windows:

- The pinned toolchain (Go, Node, pnpm; see [toolchain.md](toolchain.md)) runs
  natively on all three.
- `nise dev` requires a container runtime for PostgreSQL, which is the one
  supporting service the development loop does not run on the host.
  Docker and Podman both satisfy this on Linux; Docker Desktop satisfies it on
  macOS and Windows. Nise does not pin a specific container runtime version
  (see toolchain.md).
- The maintainer's day-to-day development environment is Linux — it is the
  environment the exact verified versions in `docs/toolchain.md` (Go 1.27.4,
  Node 26.14.0, pnpm 12.25.1, Docker 29.6.2, Podman 5.8.4) were captured on —
  but Linux is not the *only* supported development platform. macOS and
  Windows contributors are expected to work, subject to the CI caveat below:
  a contributor's own macOS or Windows machine has not been verified against
  the exact patch versions in toolchain.md the way the Linux reference
  environment has.
- The `Makefile` targets (`make check` and its parts) are written in POSIX
  `/bin/sh` with no bash-only builtins specifically so they work unmodified
  on Linux and macOS. They are not asserted to run under Windows' default
  `cmd.exe` or PowerShell; a Windows contributor uses a POSIX shell (WSL,
  Git Bash, or similar) to run `make` targets locally. This is a development-
  workflow detail, independent of Windows being a CI-exercised and
  release-target OS in its own right.

## What CI exercises

`.github/workflows/ci.yml`'s `test` job runs on exactly these GitHub-hosted
runners:

| Runner label | OS | Architecture |
|---|---|---|
| `ubuntu-latest` | Linux | amd64 |
| `macos-latest` | macOS | arm64 (Apple Silicon) |
| `windows-latest` | Windows | amd64 |

This is three of the six release-target combinations. CI does **not** *run
tests* on Linux/arm64, macOS/amd64 (Intel), or Windows/arm64 — no job executes
a test binary on those three.

They are, however, **built**. `make release-snapshot` cross-compiles all six,
and the release workflow does the same before drafting a release, so a build
constraint or an import that only resolves on one platform fails before
anything is published. What remains uncovered is runtime behavior on those
three: a cross-compiled binary that builds but misbehaves on Windows/arm64
would not be caught by anything here. That is stated rather than closed —
GitHub offers no hosted runner for two of the three.

The `lint`, `generation-diff`, `docs-check`, and PostgreSQL migration-matrix
jobs run on `ubuntu-latest` only. The first three are static-analysis and
file-content checks whose result does not depend on OS or architecture. The
migration job is a service integration check: it provisions PostgreSQL 17.12
and proves the generated clean-install and supported-upgrade paths, not host-OS
portability.

## Verification

- `.github/workflows/ci.yml`'s `test` job `strategy.matrix.os` lists exactly
  `ubuntu-latest`, `macos-latest`, `windows-latest` — matching the table
  above.
- `make check` runs unmodified in a POSIX `/bin/sh` on Linux and macOS (the
  two platforms this task's agent had available to verify directly).
- `test/release` reads `.goreleaser.yaml` and the release table above and
  fails if they disagree.
- `make release-snapshot` was run: six archives, each containing the binary,
  `LICENSE`, and `README.md`, plus one SPDX bill of materials per archive and
  a `checksums.txt` covering all twelve files. The Linux/amd64 binary is
  statically linked and reports its stamped version; the macOS and Windows
  binaries are Mach-O and PE32+ respectively. Two consecutive runs produced
  identical checksums. `sha256sum --check` passes on all twelve and fails
  after a single appended byte.
