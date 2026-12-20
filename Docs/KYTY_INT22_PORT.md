# KytyPS5 int22 port

Status: clean port branch based on AstroHybrid v1.2.33. Only the v1.2.33 AstroHybrid runtime integration is in scope; every AstroHybrid change after v1.2.33 is excluded.

## Pinned bases

- AstroHybrid source: tag `v1.2.33`, commit `aea611db3bab1c52f15cef29f432860979b4bdd1`
- Original Kyty base used by v1.2.33: `u59-windows-20261024-int21`, commit `744705ee1df4b0acb1af382ff5c32ca4a20aa5f7`
- Target Kyty base: `u59-windows-20261118-int22`, commit `dd9f9901dbafc5419a8f8e98b8bda0eb80492b2c`

## Scope rule

Port only the AstroHybrid Kyty integration represented by the v1.2.33 release. Do not use any AstroHybrid source or patch added in v1.2.34 or later. This excludes later changes such as gameplay cheats/F10, trophy notifications, scheduler/draw-binding candidates, and later pipeline/stutter experiments.

## Patch manifest discrepancy to resolve before applying

The v1.2.33 `Source/README.md` says the shipped DLL was built with 64 patches and that patch 0062 is not in the release line. However, the `Source/kyty-hybrid` directory at the v1.2.33 tag contains 97 `.patch` files. The patch files are identical to the corresponding first 97 files in the later fork, but file presence does not prove that every file was applied to the shipped DLL.

Therefore, first reconstruct the exact 64-patch applied series and verify it against the v1.2.33 source provenance/tree hash. Do not blindly run `git am Source/kyty-hybrid/*.patch`. Record the exact applied filenames and resulting tree hash before rebasing that series onto int22.

## Port and validation steps

1. Start from the exact KytyPS5 int22 commit above and initialize submodules.
2. Reconstruct and apply only the exact AstroHybrid v1.2.33 patch series.
3. Port the bridge, exports, NID routing, and other integration required by the v1.2.33 host.
4. Resolve conflicts in favor of int22's newer Kyty implementation except where v1.2.33 requires AstroHybrid-specific behavior.
5. Audit compiler, PGO, CPU-target and build options for int22; do not assume int21 settings remain correct.
6. Record the applied patch list, final Kyty tree hash and build provenance.
7. Build `kyty_gpu.dll`, run native regression tests, then game smoke tests.

## Performance experiment

Keep the known-good v1.2.33 DLL as the control. Compare it with the int22-based build using identical game build, scene, settings and shader-cache state. Record native/game FPS and frame-time lows separately from generated-frame FPS.
