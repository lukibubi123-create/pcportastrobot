# AstroHybrid 1.2.33 — archive and reproduction notes

This branch is pinned to the original AstroHybrid source commit for release `v1.2.33`.

## Source identity

- Upstream repository: https://github.com/imnotsharingmyname/pcportastrobot
- Upstream release: https://github.com/imnotsharingmyname/pcportastrobot/releases/tag/v1.2.33
- Source commit: `aea611db3bab1c52f15cef29f432860979b4bdd1`
- This archive branch: `astrohybrid-1.2.33`
- Kyty GPU runtime base reported by the upstream maintainer: Jetsku/KytyPS5, tag `u59-windows-20261024-int21`, commit `744705ee`.
- Kyty source: https://github.com/Jetsku/KytyPS5/tree/744705ee

The Kyty reference above identifies the reported upstream base. AstroHybrid's own patches are in `Source/kyty-hybrid/`, `Source/kyty-hybrid-linux/`, `Source/hybrid/patches/`, and related patch directories in this source tree.

## Original release binaries

The upstream v1.2.33 release published these ready-to-run packages. They are still hosted by the upstream project; this repository branch does **not** contain copies of the large binary archives.

| Platform | File | Size | SHA-256 |
|---|---|---:|---|
| Windows x64 | [AstroBotPC-AstroHybrid-1.2.33-Windows-x64.zip](https://github.com/imnotsharingmyname/pcportastrobot/releases/download/v1.2.33/AstroBotPC-AstroHybrid-1.2.33-Windows-x64.zip) | 312,467,494 bytes | `ca4f7cd9a0610079418cc1af3107ab9ecb58e4a5dd5615afa058ae039145a00e` |
| Linux x64 | [AstroBotPC-AstroHybrid-1.2.33-Linux-x64.tar.gz](https://github.com/imnotsharingmyname/pcportastrobot/releases/download/v1.2.33/AstroBotPC-AstroHybrid-1.2.33-Linux-x64.tar.gz) | 147,707,346 bytes | `204068b6c83154b899efd00fe1995842e75f0c91111213fef545df7d42c7fa11` |

These SHA-256 values are the GitHub Release API asset digests for the exact upstream release files. Verify a downloaded file before using it:

- Windows (PowerShell): `Get-FileHash .\AstroBotPC-AstroHybrid-1.2.33-Windows-x64.zip -Algorithm SHA256`
- Linux: `sha256sum AstroBotPC-AstroHybrid-1.2.33-Linux-x64.tar.gz`

The upstream release page also provides `.sha256` sidecar files.

## Dependencies captured in source

- The .NET Framework 4.8 launcher has `AstroHybrid.App/packages.lock.json`, with NuGet package versions and content hashes.
- The Avalonia project targets .NET 8 and declares Avalonia packages in its project file.
- Linux native build requirements and packaging steps are recorded in `.github/workflows/build-linux.yml` and `Tools/linux/`.
- Kyty/AnyPS5 patch sources and build helper scripts are versioned in `Source/` and `Tools/`.

## Reproduction caveats

A source checkout plus lockfiles is not the same thing as a byte-for-byte reproducible binary build. Native build dependencies, SDK/toolchain versions, downloaded third-party source archives, compiler flags, and PGO profile data must also be retained and pinned to reproduce the original executable exactly. The historical release archives above are the authoritative ready-to-run snapshots.

The current GitHub connector can create source files and branches but cannot upload multi-hundred-megabyte release assets. Therefore the original ZIP/TAR.GZ files have **not** been copied into this fork; their exact upstream URLs, sizes, and SHA-256 digests are recorded here instead.
