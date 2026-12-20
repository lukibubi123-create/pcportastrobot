# KytyPS5 int22 port

Status: port work is pinned to the AstroHybrid v1.2.33 source state. Do not import any AstroHybrid source changes made after v1.2.33.

## Pinned bases

- AstroHybrid source: tag `v1.2.33`, commit `aea611db3bab1c52f15cef29f432860979b4bdd1`
- Original Kyty base documented by AstroHybrid: `u59-windows-20261024-int21`, commit `744705ee1df4b0acb1af382ff5c32ca4a20aa5f7`
- Target Kyty base: `u59-windows-20261118-int22`, commit `dd9f9901dbafc5419a8f8e98b8bda0eb80492b2c`

## Patch-count investigation: README is internally contradictory

At the immutable AstroHybrid v1.2.33 tag:

- `Source/kyty-hybrid/` contains 97 patch files, numbered 0001–0097.
- The same tag's `Source/README.md` table says “64 patches; 0062 is not in this release line”.
- But its reproducible command is literally:
  `git am --keep-cr <this repo>/Source/kyty-hybrid/*.patch`
- Immediately after that command, it claims the resulting tree hash is:
  `766ea2d05fe7a907e7e649ee9db83ed83e4d4b6e`

Those instructions select all 97 files, not 64. The README's prose count/exclusion and its actual wildcard build recipe therefore conflict. My earlier interpretation that 0001–0061 plus 0063–0065 were the shipped 64 is **not established and should not be used**.

Additional evidence that directory membership matters: patch 0094 is present at the v1.2.33 tag and is explicitly an adapted backport of two Kyty int22 commits for eager write readbacks. So it is not safe to dismiss 0066–0097 as post-v1.2.33 additions merely from their numbers or names.

Patch 0062 itself is a real, non-empty 9-line change to `systemOverlay.cpp`. Therefore the statement that it is “not in this release line” is also incompatible with blindly applying the wildcard, unless the historical build used a different, unrecorded patch selection.

## What is and is not proven

**Proven from the tagged source:**
1. There are 97 patch files.
2. The README says 64 in its summary.
3. The README's exact application command expands to all 97 files.
4. The README associates that command with tree hash `766ea2d05fe7a907e7e649ee9db83ed83e4d4b6e`.

**CI test performed on a clean checkout of the pinned int21 commit:**

- All 97 patch files applied successfully with `git am --keep-cr`.
- Resulting commit count: `97`.
- Resulting tree: `41636065e05e0b1ec023e4ebcb72f46a15439d4f`.
- This does **not** match the README hash `766ea2d05fe7a907e7e649ee9db83ed83e4d4b6e`.
- The proposed 64-file subset (0001–0061 and 0063–0065) also applies, but produces tree `35354e0a7a6bb94c828476337dad9b855208dfba`, not the README hash.

So the all-97 series is mechanically applicable, but the README's provenance hash is not reproduced. The 64-patch interpretation is not validated either. The workflow now treats successful application of all 97 as the pass criterion and emits a warning for the unresolved hash discrepancy; it no longer conflates that discrepancy with a patch-application failure.

The next decisive test must determine why the README hash differs (including checking the exact historical patch manifest and Git/submodule state), then record:
- whether all 97 patches apply cleanly;
- the resulting commit count;
- `git rev-parse HEAD^{tree}`;
- whether it equals `766ea2d05fe7a907e7e649ee9db83ed83e4d4b6e`.

If it matches, the shipped-source recipe is the 97-patch series and the “64 / 0062 excluded” prose is stale or wrong. If it does not, test the explicitly stated 64-patch selection and any documented historical alternative; do not guess a subset.

## Port scope and rules

Port the exact v1.2.33 source state once its manifest is resolved. Do not bring in AstroHybrid changes committed after v1.2.33 (for example the v1.2.35 cheat/F10 and trophy integration). Note that int22-related backports already present in the v1.2.33 patch directory, such as 0094, belong to the v1.2.33 source state and must be considered.

Start the port from KytyPS5 int22 commit `dd9f9901dbafc5419a8f8e98b8bda0eb80492b2c`. Preserve the v1.2.33 AstroHybrid bridge, exports, NID routing and build integration while preferring int22's newer upstream implementations where conflicts occur. Audit compiler, PGO, CPU-target and build options rather than assuming int21 settings remain correct.

Record the exact applied manifest, final Kyty tree hash and DLL build provenance. Keep the known-good v1.2.33 DLL as the performance control; compare native/game FPS and frame-time lows separately from generated-frame FPS.


## Current active int22 patch series (2026-12-20)

The original v1.2.33 directory still contains 97 patch files. The active int22 series is **95 patches**:
- `0068-linux-throttle-the-idle-flush-GPU-timeline-query.patch` is excluded as Linux/RADV-specific.
- `0028-feat-hybrid-opt-in-DLSS-Super-Resolution-for-the-gam.patch` is retained in the fork for provenance but excluded from the active series. It is not Linux-specific; it is superseded/conflicting because int22 already has `renderer/dlss.cpp/.h`, NGX loading/extension handling, and a PSSR-to-DLSS path in `renderPssr.cpp`. Patch 0028 adds a second implementation at the same paths and its own notes identify a `VK_NVX_binary_import` device-creation/address-window blocker. Reworking its game-specific shader hook against int22's existing NGX wrapper would be a separate feature port and is not safe to treat as a mechanical patch.

Patch 0002's malformed texture-memo hunk was corrected after run #34 exposed it; the corrected patch passes local `git apply --check` and `git am` after patch 0001, and its resulting tree matches the previous local application.

The workflow `.github/workflows/verify-v1233-kyty-patches.yml` now:
- checks out the adapted patch artifacts from this fork's `kyty-int22-port` branch;
- compares filenames against the immutable v1.2.33 patch manifest;
- applies the selected 95 patches to the pinned int22 commit;
- is manual-dispatch only until all patches have been locally checked sequentially.

The historical 97-patch/int21 experiments above are not validation of the current int22 port. Do not trigger the workflow yet. Patch 0002 and the rest of the numeric series still need to be adapted and checked locally.
