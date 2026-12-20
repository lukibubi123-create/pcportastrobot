# Kyty int22 port status

Updated: 2026-12-21

## Current status: direct-source build, not patch replay

The active implementation/build source is [lukibubi123-create/KytyInt22](https://github.com/lukibubi123-create/KytyInt22), branch `ci/linux-release/u59-windows-20261118-int22`.

The AstroBot-facing bridge and selected int22 adaptations are implemented directly in that fork. Its Windows GitHub Actions workflow builds the `kyty_emulator` target and then links `kyty_gpu.dll` with `tools/hybrid/build_kyty_gpu.py`.

**The numbered patches in `Source/kyty-hybrid/` (0001–0100) are not required to build the current DLL.** They are retained as historical provenance only. Do not replay them onto the int21 tag or run the former 76-candidate sequential patch plan as part of this build.

Relevant KytyInt22 build-infrastructure commits:
- `2a62dc64eb43174cd1afd6044cab1e387735d8db` — toolchain detection in the hybrid build helper.
- `a2b4eca425d0c4dd539df60a8431286bf2f83f2` — invoke vcvars without a nested shell.
- `545293eb24a5cc52c10113c9d843bf298b0225fa` — Windows GitHub Actions workflow for emulator + AstroBot GPU DLL.

## Current working rule

**Feature freeze; build first.** Do not add optional features, import more patches, or continue patch reconciliation until the current workflow has completed and its result has been inspected.

Validation order:
1. Inspect the existing Windows workflow run and identify the exact failing/successful step.
2. On success, inspect the uploaded `KytyInt22-AstroBot-Windows-x64` artifact and verify the DLL and companion files.
3. Run the existing Kyty CTest regression suite; record exactly which targets were built and which tests ran.
4. Launch AstroBot with the generated DLL and perform a smoke test with logs.
5. Treat stable 60 FPS as an unproven long-term goal, not a build acceptance claim.

The local Windows toolchain was individually verified (CMake 4.5.2, Ninja 1.13.2, LLVM/clang-cl/lld-link 23.1.7, VS 18 Build Tools/MSVC 14.52.37025 and Windows SDK 10.0.26100.0). A standalone C++20 clang-cl test passed. This does not establish a full Kyty build.

## Historical patch-port record (not current build instructions)

The remainder of this document records earlier patch inventories, source adaptations, ABI checks and static audits. Keep it for provenance, but do not interpret the old target SHA, patch counts, or outstanding cumulative `git am` work as current blockers. The current source of truth is the KytyInt22 branch above.
