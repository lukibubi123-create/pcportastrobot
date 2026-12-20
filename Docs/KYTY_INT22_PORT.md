# KytyPS5 int22 port

Status: the historical patch-port investigation below is retained for provenance. **It is no longer the build procedure.** The current integration is developed directly in the KytyInt22 fork and built from that fork's source tree.

## Current decision: build the KytyInt22 fork directly

The active source of truth for the AstroBot GPU runtime is now:

- Repository: [lukibubi123-create/KytyInt22](https://github.com/lukibubi123-create/KytyInt22)
- Branch: `ci/linux-release/u59-windows-20261118-int22`
- Build workflow: [Build Kyty emulator and AstroBot GPU DLL](https://github.com/lukibubi123-create/KytyInt22/actions/workflows/build-kyty-gpu.yml)
- Latest known build-infrastructure commit when this decision was recorded: `545293eb24a5cc52c10113c9d843bf298b0225fa`

The AstroBot-facing bridge and selected int22 adaptations are implemented directly in that Kyty fork. The Windows workflow builds `kyty_emulator`, then links `kyty_gpu.dll` from the emulator's object files plus `src/hybrid/kytyGpuBridge.cpp` and the hybrid-specific `src/kernel/memory.cpp` object using `tools/hybrid/build_kyty_gpu.py`.

**The numbered `Source/kyty-hybrid/*.patch` files are no longer required to produce the current DLL.** Keep them as historical provenance and as a record of where earlier changes originated; do not replay them onto the old int21 base as part of the current build. The previous 76-candidate cumulative patch workflow, its patch-count accounting and its apply failures describe the abandoned migration route, not a prerequisite for the direct-source build.

This does not mean every historical patch was merged. Some changes are already present or superseded in int22, some target incompatible legacy DLSS/NGX or old draw-preparation paths, some are platform-specific, and some were optional. The current task is to compile and validate the existing KytyInt22 source state without adding features or importing more patches. Revisit individual historical changes only after the current DLL has built and been tested.

The original v1.2.33 patch-count, tree-hash and source-review sections below are therefore historical investigation notes. They must not be interpreted as the active build instructions or as proof that the old patch stack was applied or built.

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


## Current int22 patch dispositions (updated 2026-12-20)

The original v1.2.33 directory still contains 97 patch files. The previously documented candidate set is now stale after the later source review. The **provisional** int22 disposition is:

- **76 candidate patches** for sequential application, pending cumulative apply/build validation.
- **15 deferred:** 0028/0070 (DLSS/XeSS PSSR integration), 0029/0030/0031/0033/0040/0052/0055/0071/0089 (dependent DLSS/FrameGen stack), 0050/0051 (FSR SDK upscaler still targets legacy DLSS/NGX hooks, not int22 PSSR), and 0076/0084 (draw-prep concurrency rewrite against int22's batched worker path).
- **1 subsumed:** 0072's Windows/runtime guard is folded into the adapted 0070 artifact; it is not a standalone patch. Because 0070 is deferred, 0072 is also skipped as subsumed.
- **4 already present:** 0011's draw-prep worker priority is superseded by int22's Common::HelperPriority implementation; 0094's eager write-readback switch and both read/write learning paths already exist in int22; 0095's BDA store-log overflow capacity/tail-download/fingerprint implementation already exists in int22; 0097's CPU reservation scaling is implemented through ReserveRules, ComputeCoreBudget and KYTY_CPU_RESERVE_SCALE.
- **1 excluded:** 0068 is Linux/RADV-specific.

This accounts for all 96 Windows-relevant dispositions plus the single Linux-specific exclusion. Keep every original patch file in the fork for provenance and numeric order. Do not silently skip any other patch; the VMA, texture-memo and buffer-GC dependency clusters have received additional source-level rebasing, but the full stack is not yet validated.

The workflow .github/workflows/verify-v1233-kyty-patches.yml verifies the 97-file manifest and these dispositions, then applies the 76 candidate patches to pinned int22 commit dd9f9901dbafc5419a8f8e98b8bda0eb80492b2c. It checks the int22 PSSR implementation for deferred 0070, CoreBudget for 0097, and eager-readback markers for 0094 plus BDA store-log overflow markers for 0095. The latest confirmed run (#62, 50651660494) failed at patch 0013 before the build. Subsequent source-review edits have not triggered another workflow run. Do not claim the stack is applied or built.

The current execution workspace does not contain the historical source ZIP (`/mnt/data` is empty), and a local clone attempt failed because GitHub DNS/network access is unavailable. The GitHub connector can inspect individual public files, but no local cumulative `git apply`, Windows build, or runtime validation has been performed in this continuation. Do not trigger Actions as a substitute for that missing validation.

The next decisive step is to use a real local/cloud checkout of the pinned int22 commit, reconcile any remaining patch conflicts, apply the 76 candidates sequentially, record the resulting commit count and tree hash, then run the Windows build and targeted runtime tests. The historical 97-patch/int21 experiments above are not validation of the current int22 port.


## Source-review corrections (2026-12-20)

- **0005:** fixed the lazy resolver's C-linkage forward declaration and moved both event-proxy handle checks under the proxy mutex to avoid racing proxy shutdown.
- **0058/0061:** rebased the VRAM pressure-relief hunks onto int22's allocation fallback flow and the later cooldown patch. The size estimate now matches the later est_image_bytes path. The VMA hunk sequence 0043 → 0058 → 0061 → 0065 → 0073 → 0093 was replayed against the pinned vma.cpp; all hunks matched in order.
- **0075:** rebased the fast-slot optimization on 0001's SlotRef/SlotEntry helpers. Removed redundant modulo rewrites of already-computed memo_slot indices and retained the seqlock ReadHint helper while adding an empty-slot early reject. Patches 0001 → 0075 replay successfully on textureBindingMemo.cpp and .h.
- **0042 controller output:** Pad APIs now snapshot the `GameController*` under `g_router_mutex` and release it before HID I/O; per-port state is rechecked under the controller mutex. This avoids long global-lock holds without racing the player map.
- **0047 GPU selection:** adapted `ANYPS5_GPU` matching to int22's Vulkan discovery; explicit `KYTY_GPU_INDEX` wins, malformed index strings fall back to auto, and a name miss preserves the OpenXR headset fallback.
- **0049/0054 controller settings and gyro:** `ASTROHYBRID_TRIGGER_STRENGTH` now affects only adaptive-trigger intensity (not speaker volume) and invalid values default to 100%. Switch-only gyro bias learning now permits a stable nonzero offset up to 0.15 rad/s, so the reported ~5 deg/s factory offset can actually be learned.
- **0050/0051 FSR SDK:** deferred after source replay showed their `dlss.cpp`, `render.h`, `renderDraw.cpp`, and CMake hunks require the legacy `Dlss::Requested`/NGX path. int22 uses `RenderExecutor::ProcessPssr`; this needs a PSSR-specific FSR integration, not line-offset edits.
- **0034 controller preference:** fixed disconnect fallback so a remaining controller of the preferred family is promoted to player one before falling back to another family. The controller/window patch replays on int22.
- **0061/0093:** rebased the absurd-draw guards around int22's PassCensus calls and emitter template. The VMA budget fallback now follows int22's actual single system-memory fallback block: retry without the budget flag, then without device-local preference. The VMA and renderDraw hunks replay.
- **0075/0077/0079/0080/0081/0083/0085:** source-level replays pass for texture-binding memo, memory tracker, shader descriptor reuse, buffer prefetch, descriptor reuse arrays, stream alignment and bounded buffer-cache GC.
- **0080/0085:** rebased the prefetch split to the actual int22 function location. The bounded GC candidate patch now also bounds the asynchronous-download path by dirty_count, preserves int22's KeptOutOfCollection and GPU-modified-range filters, and uses the bounded span for the synchronous path. Patches 0024 → 0080 → 0085 replay successfully on bufferCache.cpp.
- **0094:** classified as already present in the pinned int22 source. The KYTY_READBACK_EAGER_WRITES switch and both non-side and side-path NoteEagerRead gates are already present; the workflow now verifies these markers and skips the redundant patch.
- **0076/0084 draw-prep concurrency changes deferred:** their hunks target the old single-worker loop and ReadyHead path. int22 uses `RunPreparationWorkerBatched`, PrepStats hooks and Bookkeep/m_ready_run handover state; adapting these requires a concurrency-level rewrite, not a context-only patch.
- **DLSS/FrameGen stack deferred:** 0030's renderDraw hunk requires `Dlss::Requested`, `NoteDlssTargets` and `TryDlssUpscale`, none of which exist in pinned int22's PSSR-based renderer. The same dependency blocks 0031, 0033, 0040, 0052, 0055, 0071 and 0089; 0029 is documentation for that unavailable DLSS path. Kept 0032's custom FPS-limit patch: its 0017 → 0018 → 0019 → 0020 → 0032 videoOut sequence replays cleanly.
- **0018/0036/0090:** rebased the fullscreen and rumble configuration hunks onto the expanded renderer options. The bridge series 0003 → 0013 → 0018 → 0022 → 0023 → 0035 → 0036 → 0090 replays successfully. Added a shutdown-state check under the pad-audio mutex so a concurrent queue call cannot reopen streams after ApiShutdown has closed them; bounded sample rates/channels and sanitized non-finite samples before HID output. The motion relay also tracks Controller::GetActiveControllerId() and resets its quaternion baseline on a controller swap, avoiding a synthetic angular-velocity spike.
- **0095:** classified as already present in pinned int22. Verified the 262144-entry log, 4096-entry stable prefix, lazy tail fetch, and codegen fingerprint/version markers across bufferCache and faultManager sources.
- These are targeted source-level hunk replays and code reviews, **not** a complete git am, compile, test or runtime proof. Complete the remaining review before triggering one cumulative validation run.

## Historical sequential CI attempts (pre-review edits)

- Run #56 (`50650545870`) checked out the pinned base and manifest, then failed at the ABI 1.4 pad-output patch (git-am sequence item 12; file `0013`). The bridge hunk's context/offset needed rebasing; no build was started.
- The ABI 1.4 patch was corrected: trigger effects are no longer cleared on every unchanged poll, the trigger loop braces are fixed, and the ABI-size hunk and all hunk counts/offsets were reconciled. This remains unverified until the next workflow apply succeeds.
- Run #57 (`50650986908`) and the subsequent queued validation are in progress/pending; inspect their actual patch and build results before updating the disposition ledger further.


### Follow-up on ABI 1.4 patch validation (2026-12-20)

- Runs #58 (`50651055493`) and #59 (`50651242190`) still used earlier revisions of patch 0013 and failed at the final `ApiInit` hunk. Their artifacts show that the pinned base's `ApiInit` condition itself matches the intended replacement; the actual issue was inconsistent new-file hunk offsets after the inserted relay code.
- Recomputed the cumulative offsets from the preceding hunks: `Relay` log hunk starts at new line 286, the pad-publish hunk at new line 312, and the `ApiInit` hunk at new line 454. Corrected the patch accordingly; the final hunk has 2 old/2 new lines.
- Run #60 (`50651358015`) is validating this corrected revision. Await its actual apply result before proceeding.
