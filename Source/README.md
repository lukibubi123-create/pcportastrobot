# Source of the files in the AstroHybrid download

AstroHybrid's binaries are built from two GPL-2.0 projects plus this repository. This page records
the source and build procedure for each program file. The Kyty GPU runtime now comes from the direct
KytyInt22 fork build; the old Kyty patch series is retained as historical provenance only. The
original release provenance is recorded below. The canonical AnyPS5 series now also
contains two ZAR compatibility patches; these require rebuilding the runtime and are not supplied by
rerunning game setup with an older download. See [the ZAR guide](../Docs/ZAR.md).

| File in the download | Built from |
|---|---|
| `Build\\RunHybrid\\kyty_gpu.dll` | Current development source: [KytyInt22](https://github.com/lukibubi123-create/KytyInt22), branch `ci/linux-release/u59-windows-20261118-int22`, built directly from that source tree. Historical shipped int21 provenance is documented below. |
| `Build\RunHybrid\libs\*.prx`, `astrohybrid_host.dll`, `tools\relinker.exe` | AnyPS5, upstream `main` commit `319621ba2e578bd053b0baba2877fe70520e0737` + `Source/anyps5/*.patch` (32 patches) |
| `AstroHybrid.exe` | `AstroHybrid.App/` in this repository |
| `nvngx_dlss.dll`, `nvngx_dlssg.dll`, `sl.*.dll`, `NvLowLatencyVk.dll` | NVIDIA runtime files, unmodified (DLSS SDK / Streamline 2.14.16), under the licences in `licenses/` |
| `Build\RunHybrid\anyps5-fonts\*` | Noto fonts, unmodified (SIL Open Font License) |

The game executable (`AstroBot*.exe`) is not in the download: the setup converts each player's own dump.

## Kyty GPU runtime (`kyty_gpu.dll`)

### Current development build: direct KytyInt22 source

The active Kyty source of truth is [lukibubi123-create/KytyInt22](https://github.com/lukibubi123-create/KytyInt22), branch `ci/linux-release/u59-windows-20261118-int22`. Its source tree already contains the AstroBot-facing hybrid bridge and the selected int22 adaptations. The DLL is linked directly from this branch's emulator build objects; **the numbered patch series is not applied during this build**.

- [Windows build workflow](https://github.com/lukibubi123-create/KytyInt22/actions/workflows/build-kyty-gpu.yml)
- [KytyInt22 integration/build notes](https://github.com/lukibubi123-create/KytyInt22/blob/docs/astrobot-direct-kyty-integration/docs/ASTROBOT-INT22-INTEGRATION.md)
- Branch build-infrastructure commit when this procedure was recorded: `545293eb24a5cc52c10113c9d843bf298b0225fa`.

The workflow checks out submodules, sets up the Windows x64 MSVC environment, clang-cl/LLVM, Ninja, glslang, Python and Qt, configures Release with IPO, builds `kyty_emulator`, then runs:

```powershell
python tools/hybrid/build_kyty_gpu.py _Build/windows _Build/hybrid
```

The helper reads the Ninja build metadata, compiles `src/hybrid/kytyGpuBridge.cpp` and the hybrid-specific `src/kernel/memory.cpp` object with the configured compiler flags, replaces the emulator's memory object in the link set, and links `kyty_gpu.dll` using `src/hybrid/kyty_gpu.def`. It also stages `libwinpthread-1.dll` when present. The workflow uploads the DLL, PDB, import library, emulator executable and optional runtime DLL as the `KytyInt22-AstroBot-Windows-x64` artifact.

**Do not use the int21 patch replay below to build the current int22 DLL.** The current task is to validate the existing KytyInt22 branch as-is. No additional feature patches are being imported before the first full build and runtime checks.

### Historical int21 release provenance (not the current build recipe)

The original shipped DLL was documented as based on KytyPS5 tag `u59-windows-20261024-int21`, commit `744705ee1df4b0acb1af382ff5c32ca4a20aa5f7`, plus a historically described patch selection. The v1.2.33 source README's “64 patches / 0062 excluded” summary conflicts with its wildcard command, which selects all 97 files. Applying all 97 and the proposed 64-file subset both produced tree hashes different from the documented release tree hash. That discrepancy remains historical provenance work; it does not block the direct int22 source build.

The numbered files in `Source/kyty-hybrid/` (0001–0100) and the older `Source/hybrid/patches/` subset are retained for auditability: they record the origin and intent of earlier changes. They are **not** a required input to the current KytyInt22 build. Do not apply the 100-file glob to an int21 checkout and treat it as equivalent to the current fork.

The old instructions to clone the int21 tag, run `git am`, configure the old PGO profile and provide optional NGX/FSR/XeSS SDK paths describe historical builds only. They are not instructions for the current branch.

## AnyPS5 system libraries and relinker

Base: https://github.com/boykopovar/AnyPS5, commit `319621ba2e578bd053b0baba2877fe70520e0737` (on `main`).
The original download used patches 0001–0027. Build the current runtime with all 29 patches in
`Source/anyps5`, including:

- `0028-fix-app0-archive-odx-fallback.patch`: root-relative archive lookup and exact-first `.odxb` fallback.
- `0029-feat-libc-archive-stdio-streams.patch`: read-only libc archive streams and regression tests.

```
git clone https://github.com/boykopovar/AnyPS5.git anyps5
cd anyps5
git checkout -b astrobot-zar 319621ba2e578bd053b0baba2877fe70520e0737
git submodule update --init --recursive
git am --keep-cr <this repo>/Source/anyps5/*.patch
git rev-parse HEAD^{tree}
```

Apply patches in filename order. `Tools/build.ps1` uses this canonical series, not the older
`Source/patches` subset. The build script fetches sources directly from public GitHub.

Build with WinLibs GCC 15.2.0 (posix-seh UCRT) as `Tools/build.ps1` does: configure with Ninja in
Release, build everything and the `libs` target. `core/relinker/relinker.exe` is the relinker; the
`libs` target produces the `.prx` system libraries, `libAstroHybridHost.prx` is shipped as
`astrohybrid_host.dll`. `Tools/hybrid/make_run_hybrid.py` shows how the game folder is laid out.
`libSceAgc.prx`, `libSceAgcDriver.prx` and `libSceVideoOut.prx` in the download are not AnyPS5's own
builds: they are small forwarder shims made by `make_run_hybrid.py` that hand graphics to `kyty_gpu.dll`.
Installing AnyPS5's real ones makes the game stop with `DisplayWindow: Couldn't create window`.
The older `Source/patches` folder holds a historical 26-patch subset; it does not include the new ZAR fixes.

Focused regression tests after a configured build:

```
ctest --test-dir Build/anyps5 -R "app_archive|archive_stdio" --output-on-failure
python -m unittest discover -s Tests -p "test_zar_layout.py" -v
```

For a focused Linux build using actual libc/kernel implementations, GCC 13+ and system `libzstd`:

```
python3 Tests/run_zar_native.py
python3 Tests/run_zar_native.py --zarchive-source ../ZArchive-master --work-dir work/zar-native-supplied
```

This runner does not stub archive or stdio behavior. It runs lookup, stdio and kernel regressions
against either the pinned dependency or the supplied ZArchive checkout. It omits the kernel `mmap`
mode on Linux: that mode tests an explicit refusal using the guest terminate handler, but the
standalone native exception bridge aborts instead of reaching that handler. The original CTest
mode remains available in the full runtime build; it has not been validated here.

A full Windows build and a game smoke test remain necessary to validate the deployed libraries.

### AstroBot frame-time and VRAM follow-ups

The latest int22 findings have been reviewed against the canonical int21 patch
series. The following follow-up patches are part of the AstroBot build source:

- `0098-perf-pipeline-prefetch-default-on.patch`: enable the existing graphics
  pipeline prefetch queue by default; `KYTY_PIPELINE_PREFETCH=0` opts out.
- `0099-perf-compute-pipeline-prewarm-on-shader-replay.patch`: prewarm replayed
  compute pipelines when shader precompile/replay or a prepared pipeline list is
  active; `KYTY_PIPELINE_PREWARM_COMPUTE=0` opts out.
- `0100-fix-vram-reentrant-pressure-eviction-bounded-candidates.patch`: allow
  pressure eviction to reuse the current thread's texture-cache lock ownership
  and replace heap-backed OOM candidate collection with a bounded stack array.

The existing patches already cover the related buffer system-memory fallback
(0048), sparse/native image fallback (0043), and initial clean-image pressure
eviction (0053/0058). Patch 0100 closes the remaining re-entrancy and OOM-path
allocation gaps in that eviction flow. These are source patches against the
pinned int21 build base; they are not cherry-picked int22 commit objects.
