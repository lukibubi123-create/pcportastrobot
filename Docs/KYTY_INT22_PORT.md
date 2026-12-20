# KytyPS5 int22 port

Status: clean port branch based on AstroHybrid v1.2.33. Only the AstroHybrid runtime integration used by the v1.2.33 DLL is in scope. All AstroHybrid changes after v1.2.33 are excluded.

## Pinned bases

- AstroHybrid source: tag `v1.2.33`, commit `aea611db3bab1c52f15cef29f432860979b4bdd1`
- Original Kyty base used by v1.2.33: `u59-windows-20261024-int21`, commit `744705ee1df4b0acb1af382ff5c32ca4a20aa5f7`
- Target Kyty base: `u59-windows-20261118-int22`, commit `dd9f9901dbafc5419a8f8e98b8bda0eb80492b2c`

## Intended v1.2.33 patch manifest

The v1.2.33 `Source/README.md` says the shipped DLL contains 64 patches and explicitly excludes patch 0062. The directory has 97 files, numbered 0001 through 0097. The count resolves cleanly as:

- Include `0001–0061` (61 patches).
- Exclude `0062` (explicitly not in the release line).
- Include `0063–0065` (3 patches).
- Exclude `0066–0097` (32 files present in the directory, but outside the 64-patch release series).

Thus the README's 64-patch count is internally consistent: 61 + 3 = 64. The 97-file directory is a superset, not evidence that all 97 were linked into the shipped DLL. Patch 0094's filename references int22, which is another warning not to equate directory membership with inclusion in the v1.2.33 runtime.

Before calling the manifest byte-for-byte proven, apply the 64 selected patches to the exact int21 base and verify the resulting tree hash against the provenance hash recorded in the historical README: `766ea2d05fe7a907e7e649ee9db83ed83e4d4b6e`. If the hash does not match, stop and investigate rather than adding later patches to force a match.

## Scope rule

Port only the 64-patch v1.2.33 release series identified above. Do not use any AstroHybrid source or patch added after patch 0065. In particular, exclude later cheats/F10, trophy notifications, scheduler/draw-binding candidates, pipeline/stutter experiments and all other post-v1.2.33 changes.

## Port and validation steps

1. Start from the exact KytyPS5 int22 commit above and initialize its submodules.
2. Verify the 64-patch v1.2.33 manifest against the int21 provenance tree hash.
3. Port those 64 changes onto int22, preserving the AstroHybrid bridge, exports, NID routing and required host/runtime integration.
4. Resolve conflicts in favor of int22's newer Kyty implementation except where v1.2.33 requires AstroHybrid-specific behavior.
5. Audit compiler, PGO, CPU-target and build options for int22; do not assume int21 settings remain correct.
6. Record the applied patch list, final Kyty tree hash and build provenance.
7. Build `kyty_gpu.dll`, run native regression tests, then game smoke tests.

## Performance experiment

Keep the known-good v1.2.33 DLL as the control. Compare it with the int22-based build using identical game build, scene, settings and shader-cache state. Record native/game FPS and frame-time lows separately from generated-frame FPS.
