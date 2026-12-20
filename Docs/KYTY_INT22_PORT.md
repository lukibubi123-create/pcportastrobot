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

**Not yet independently verified:** running `git am` on a clean int21 checkout and checking whether the resulting `HEAD^{tree}` equals that hash. The GitHub API does not expose that unpushed resulting tree object, and this workspace cannot clone GitHub directly; I have therefore not claimed a successful reproduction.

The next decisive test must run the README's exact command on a clean clone of the pinned int21 commit, then record:
- whether all 97 patches apply cleanly;
- the resulting commit count;
- `git rev-parse HEAD^{tree}`;
- whether it equals `766ea2d05fe7a907e7e649ee9db83ed83e4d4b6e`.

If it matches, the shipped-source recipe is the 97-patch series and the “64 / 0062 excluded” prose is stale or wrong. If it does not, test the explicitly stated 64-patch selection and any documented historical alternative; do not guess a subset.

## Port scope and rules

Port the exact v1.2.33 source state once its manifest is resolved. Do not bring in AstroHybrid changes committed after v1.2.33 (for example the v1.2.35 cheat/F10 and trophy integration). Note that int22-related backports already present in the v1.2.33 patch directory, such as 0094, belong to the v1.2.33 source state and must be considered.

Start the port from KytyPS5 int22 commit `dd9f9901dbafc5419a8f8e98b8bda0eb80492b2c`. Preserve the v1.2.33 AstroHybrid bridge, exports, NID routing and build integration while preferring int22's newer upstream implementations where conflicts occur. Audit compiler, PGO, CPU-target and build options rather than assuming int21 settings remain correct.

Record the exact applied manifest, final Kyty tree hash and DLL build provenance. Keep the known-good v1.2.33 DLL as the performance control; compare native/game FPS and frame-time lows separately from generated-frame FPS.
