# Kyty int22 workflow: direct-source build and validation

This document describes the current operational workflow. It supersedes the former numbered-patch replay procedure.

## Source of truth

- AstroBot integration and game-side files: `lukibubi123-create/pcportastrobot`, branch `kyty-int22-port`.
- Kyty implementation and `kyty_gpu.dll` build: `lukibubi123-create/KytyInt22`, branch `ci/linux-release/u59-windows-20261118-int22`.
- Upstream int21 tag and the numbered `Source/kyty-hybrid/*.patch` files are historical reference material, not the current build base/input.

## Patch-series policy

The 0001–0100 files in `Source/kyty-hybrid/` are retained for provenance and audit history. **Do not apply them to an int21 checkout to create the current int22 build.** Selected changes have already been implemented or adapted directly in the KytyInt22 source branch. This does not assert that every historical patch was merged; incompatible, superseded, platform-specific and optional changes were not necessarily carried over.

The previous 76-candidate patch replay plan and its per-patch apply/CI validation rules are historical. They are no longer the current engineering task.

## Current build procedure

Use the KytyInt22 branch's workflow:

1. Check the existing Windows Actions run before starting another run.
2. Workflow checks out submodules and configures the Windows x64 MSVC environment, Python, LLVM/clang-cl, Ninja, glslang and Qt.
3. CMake configures Release with IPO and clang-cl.
4. Build `kyty_emulator`.
5. Run `python tools/hybrid/build_kyty_gpu.py _Build/windows _Build/hybrid`.
6. Verify `kyty_gpu.dll` and inspect the uploaded `KytyInt22-AstroBot-Windows-x64` artifact.

The helper reuses compile/link metadata from the configured Ninja build, compiles the hybrid bridge and hybrid memory object with the matching flags, and links the DLL from the emulator objects. The workflow definition and helper are maintained in KytyInt22, not copied into this repository as a second build system.

## Validation after compilation

- Run the existing Kyty regression tests with the configured CTest build. Record the exact test list and result; do not imply tests passed merely because the DLL linked.
- Perform an AstroBot launch/smoke test using the produced DLL and inspect logs.
- A successful build or unit-test suite does not establish complete game compatibility, long-session stability or 60 FPS.

## Current working rule

**Feature freeze. Build and validate the existing source state first.** No more feature patches, patch imports or optional enhancements until the Windows build result and first runtime smoke test have been reviewed.

For current status and handoff, see [KYTY-INT22-PORT-STATUS.md](KYTY-INT22-PORT-STATUS.md) and [AI_HANDOFF_KYTY_INT22.md](../Docs/AI_HANDOFF_KYTY_INT22.md).
