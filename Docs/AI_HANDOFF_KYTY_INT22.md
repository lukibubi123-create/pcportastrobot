# AI handoff: AstroHybrid v1.2.33 → Kyty int22

This file is an operational handoff for continuing the port in a later ChatGPT context. Treat it as the source of truth for current task state; do not assume earlier chat summaries are complete.

> **Current operational state — 2026-12-21 (supersedes the historical patch-port plan below):**
>
> The active task is no longer to port/replay the AstroHybrid numbered patch series onto an int22 checkout. The selected AstroBot-facing changes are implemented directly in the separate `lukibubi123-create/KytyInt22` fork, branch `ci/linux-release/u59-windows-20261118-int22`. That fork is the source of truth for the current `kyty_gpu.dll`.
>
> **Do not apply `Source/kyty-hybrid/*.patch` (0001–0100) as a build prerequisite.** Those files remain in this repository as historical provenance and for understanding individual changes; they are not the operational build input. The earlier 76-candidate / 15-deferred patch accounting, sequential `git am` plan, patch-apply CI and its failure records describe the abandoned migration approach. They are not current blockers and must not be presented as the current next step.
>
> The KytyInt22 branch contains the bridge, int22 adaptations and the build helper. Its Windows workflow builds `kyty_emulator`, then runs `tools/hybrid/build_kyty_gpu.py` to link `kyty_gpu.dll`. The workflow was added in commit `545293eb24a5cc52c10113c9d843bf298b0225fa`; the build helper was added in commits `2a62dc64eb43174cd1afd6044cab1e387735d8db` and `a2b4eca425d0c4dd539df60a8431286bf2f83f2`.
>
> **Feature freeze:** no more feature work, patch imports, rebases or optional nice-to-haves until the current Windows build finishes and its result is reviewed. Next steps are: inspect the existing workflow run; if successful, inspect/download the DLL artifact; run the existing Kyty regression tests; then perform an AstroBot launch/smoke test. A successful compile or unit-test run is not proof of game compatibility or stable 60 FPS.
>
> Keep the repositories separate: pcportastrobot remains the game integration/documentation repository; KytyInt22 is the implementation/build repository. Do not switch back to the old int21 worktree for this build.
>
> Current direct-build documentation: [KytyInt22 integration guide](https://github.com/lukibubi123-create/KytyInt22/blob/docs/astrobot-direct-kyty-integration/docs/ASTROBOT-INT22-INTEGRATION.md). Historical source/patch provenance remains below for reference only.


## Historical goal (superseded)

Historical goal: port the Windows-relevant AstroHybrid v1.2.33 Kyty patch stack onto KytyPS5 int22. This patch-replay objective has been superseded by direct development in the KytyInt22 fork as described above.

## Historical patch-port state — superseded

This section supersedes older progress notes below where they disagree.

- Original directory: 97 numbered patches. Current dispositions: **76 candidates**, **15 deferred** (0028/0029/0030/0031/0033/0040/0050/0051/0052/0055/0070/0071/0076/0084/0089), **1 subsumed** (0072), **4 already present** (0011/0094/0095/0097), **1 Linux-only exclusion** (0068).
- 0005: lazy resolver C linkage corrected; event-proxy handle checks moved under the proxy mutex.
- VMA dependency chain 0043 → 0058 → 0061 → 0065 → 0073 → 0093 has been replayed against pinned int22 vma.cpp; all hunks matched in order.
- Texture memo chain 0001 → 0075 now applies in order after rebasing 0075 onto the SlotRef/SlotEntry helpers.
- Buffer-cache chain 0024 → 0080 → 0085 now applies in order. The bounded-GC patch includes the asynchronous-download path and preserves int22's exclusion filters.
- 0094 is already present in pinned int22: its live switch and both eager-readback gates exist in bufferCache.cpp; workflow skips it and verifies those markers.
- 0095 is already present in pinned int22: the 262144-entry BDA log, 4096-entry stable prefix, lazy tail fetch and codegen fingerprint/version markers exist; workflow skips it and verifies them.
- DLSS/FrameGen stack 0029/0030/0031/0033/0040/0052/0055/0071/0089 is deferred: 0030 depends on DLSS/PSSR symbols absent from int22's PSSR renderer. Patch 0032 remains in the candidate stack; 0017→0018→0019→0020→0032 replays cleanly.
- 0076/0084 draw-prep concurrency patches are deferred: int22's batched worker loop and Bookkeep handover are materially different from the simpler upstream loop these patches target.
- 0042's pad APIs now capture player pointers under `g_router_mutex` and perform HID work after releasing it; controller port-state checks close the validation/close race.
- 0047's `ANYPS5_GPU` filter is rebased to int22's Vulkan discovery and keeps the OpenXR headset fallback on a name miss. `KYTY_GPU_INDEX` parsing now rejects malformed strings instead of silently selecting GPU 0.
- 0049 now scopes the strength override to `TriggerEffectIntensity`; speaker-volume scaling is unaffected. 0054's stillness learner is Switch-only and accepts stable offsets through 0.15 rad/s, covering the ~5 deg/s offset described by the patch.
- 0050/0051 are now deferred: their FSR integration points depend on legacy DLSS/NGX APIs absent from int22's PSSR renderer. Source replay fails in `dlss.cpp`, `render.h`, `renderDraw.cpp`, and `CMakeLists.txt`; rework against PSSR rather than forcing the old hunks.
- 0034's preferred-pad disconnect path now promotes another still-connected preferred-family pad; only when none remains does it choose a fallback.
- 0061/0093 are adapted: draw guards preserve PassCensus, and the VMA budget fallback clears the budget flag before its unrestricted retry.
- 0075/0077/0079/0080/0081/0083/0085 source-level patch replays pass.
- 0018/0036 were rebased onto the expanded renderer options. The bridge chain through 0090 now replays; the pad-audio queue checks shutdown under its mutex, rejects implausible sample-rate/channel counts, and sanitizes non-finite samples before HID output. The motion relay resets its quaternion baseline when Controller::GetActiveControllerId() changes.
- These are source-level checks, not a full cumulative git am, Windows build, tests or runtime validation. Latest confirmed Actions run #62 (50651660494) failed at patch 0013 before build. The recent edits have not triggered another run. Finish the code review, then run one cumulative validation.
- Do not use the older 92-candidate/2-already-present figures or old run #60 status in the historical notes as current state.

## Historical repositories and pinned revisions

- Target fork: https://github.com/lukibubi123-create/pcportastrobot
- Working branch: `kyty-int22-port`
- Original AstroHybrid repository: https://github.com/imnotsharingmyname/pcportastrobot
- AstroHybrid v1.2.33 source commit: `aea611db3bab1c52f15cef29f432860979b4bdd1`
- Kyty int22 tag: `u59-windows-20261118-int22`
- Kyty int22 commit: `dd9f9901dbafc5419a8f8e98b8bda0eb80492b2c`

Historical archive note: an earlier session recorded an uploaded int22 source ZIP with SHA-256 `b2a7df79397cd0645f472e2f2658923380556b74bbc24b84ade321413fcfafa6`; its embedded Git HEAD was `c9ece9dc3faac2c1418d851c04e0655157050618`, not the pinned tag commit above. **That ZIP is not present in the current execution workspace** (`/mnt/data` is empty), so do not rely on the historical path or claim it is currently available. Individual public GitHub files can still be inspected through the connected repository. A local `git clone` attempt in this runtime failed because GitHub DNS/network access is unavailable; no local cumulative `git apply` or build can currently be run.

## Historical patch manifest and scope

The v1.2.33 `Source/kyty-hybrid/` directory contains 97 numbered patch files (0001–0097). There are **96 Windows-relevant patch dispositions**. Current static review has identified:
- `0068-linux-throttle-the-idle-flush-GPU-timeline-query.patch`: Linux/RADV-specific; excluded.
- `0028-feat-hybrid-opt-in-DLSS-Super-Resolution-for-the-gam.patch`: Windows-relevant but deferred/blocked because it conflicts with int22's existing NGX/DLSS/PSSR implementation.
- `0070-feat-hybrid-opt-in-Intel-XeSS-Super-Resolution-for-t.patch`: deferred pending a semantic rewrite from AstroHybrid's old DLSS/FSR draw path to int22's PSSR request path.
- `0072-fix-xess-guard-windows.h-and-XeSS-runtime-loader-wit.patch`: subsumed into the Windows/runtime guard folded into the adapted 0070 artifact; it is not a standalone patch.
- `0097-perf-scale-small-cpu-reservation.patch`: already present in the pinned int22 base through `ReserveRules`/`ComputeCoreBudget` and `KYTY_CPU_RESERVE_SCALE`.

The **provisional** sequential application set is therefore 76 patches, with 15 deferred (0028, 0029, 0030, 0031, 0033, 0040, 0050, 0051, 0052, 0055, 0070, 0071, 0076, 0084, 0089), 1 subsumed (0072), 4 already present (0011, 0094, 0095, 0097), and 1 Linux-specific exclusion (0068). Keep all 97 original files for provenance and numeric order. This 76-candidate count is a disposition update, not proof that the 78 patches apply; do not dispatch the workflow until local sequential validation is possible. Do not import post-v1.2.33 AstroHybrid changes.

## Former per-patch procedure (not current)

For every in-scope patch, in numeric order:

1. Fetch the exact original patch from the pinned AstroHybrid commit `aea611db3bab1c52f15cef29f432860979b4bdd1` (not the moving default branch).
2. Inspect every target file and relevant surrounding code from the clean int22 base/current cumulative port state.
3. Classify the patch: already present upstream; cleanly applicable; needs semantic adaptation; obsolete/not relevant; or explicitly deferred/blocked (with a reason). Only the Linux-specific 0068 is excluded from Windows scope.
4. If adaptation is needed, preserve int22's newer implementation and transfer only the intended AstroHybrid behaviour.
5. Apply/test locally against the real source state using `git apply --check` / `git am --3way` as appropriate. Then inspect the resulting diff and compile-sensitive details. Never infer success from line numbers or a visually plausible hunk.
6. Apply sequentially to a clean working tree so later patches are tested against the cumulative earlier changes.
7. Record the result, rationale, touched paths and validation in the port log.
8. Only after a meaningful verified batch should changes be committed/pushed and CI run. Never use repeated CI runs as a substitute for source comparison.

CI must fail immediately if any selected patch fails. The only permitted non-applied dispositions are the explicitly counted categories above: Linux exclusion 0068; deferred 0028/0029/0030/0031/0033/0040/0052/0055/0070/0071/0076/0084/0089; subsumed 0072; already-present 0011/0094/0095/0097. The workflow must verify and report each separately. Never silently skip a patch or use a misleading expected commit count.

## Historical patch-port verification record

### Patch 0001

Original file:
`Source/kyty-hybrid/0001-perf-texture-memo-ASTROHYBRID_OPT_1-raises-the-bindi.patch`

Target file:
`src/graphics/host_gpu/renderer/pipeline/textureBindingMemo.cpp`

The int22 implementation has `Common::StaticOnce` initialization in `TextureBindingMemo::SlotCount()`, and already contains the final `return slots;`. The previous adapted patch was malformed: it tried to add/duplicate the return line and had stale hunk context/line anchor, causing the int22 CI workflow to fail at patch 0001.

A replacement patch was generated from the actual int22 ZIP source, preserving the `Common::StaticOnce` code and only changing the fallback from 4096 to 32768 when `ASTROHYBRID_OPT_1=1`. The explicit `KYTY_TEXTURE_MEMO_SLOTS` override remains higher priority. The helper is placed immediately before `SlotCount()`.

Local verification performed:
- Clean source file taken from the uploaded int22 ZIP.
- Rebuilt email patch with context from int22's actual `ReportRevalidateMismatch()` and `SlotCount()`.
- `git apply --check /tmp/0001-int22.patch` returned `PATCH_CHECK=PASS`.
- `git am --keep-cr /tmp/0001-int22.patch` succeeded on a clean checkout of the ZIP's embedded snapshot HEAD `c9ece9dc3faac2c1418d851c04e0655157050618`.
- The resulting commit diff changes only the intended fallback logic and adds the environment toggle helper.

The corrected patch has been written to the user's branch:
- Patch commit: `5dd68e28a17661eebebf71c487bfb62d992254d6`
- File: `Source/kyty-hybrid/0001-perf-texture-memo-ASTROHYBRID_OPT_1-raises-the-bindi.patch`

Important qualification: this validates patch 0001 against the source snapshot ZIP (whose file content matches the independently fetched int22 target file); it is not a full build and does not validate the remaining 95 patches. The full series has NOT yet been applied or validated on int22.


### Patch 0002

Original:
`Source/kyty-hybrid/0002-perf-page-manager-ASTROHYBRID_OPT_1-skips-host_lock-.patch`

Adapted for int22 and committed as `2a538361225bbfb8ca8041d97d5e00e4e40e274d`; a follow-up commit `cd772e8af5ea17f92fc531cf2f617f9c7e9e15b6` corrected double-escaped C newline sequences in the stored patch artifact.

The int22 adaptation:
- Adds `src/common/astroHybrid.h` with startup switches `ASTROHYBRID_OPT_1` and `ASTROHYBRID_OPT_2`.
- Adds the conservative `SpanSettled()` fast-path check to int22's `PageManager::Impl::ApplySpan()`. It declines the fast path if any page in the region is pending and preserves the Verify-mode path.
- Moves the texture memo capacity switch to `ASTROHYBRID_OPT_2`, leaving patch 0001's `ASTROHYBRID_OPT_1` for the PageManager optimization.
- Preserves int22's `Common::StaticOnce` implementation and explicit `KYTY_TEXTURE_MEMO_SLOTS` override.

Validation:
- Local `git diff --check` passed.
- A clean worktree at the patch-0002 parent accepted `git apply --check /tmp/0002-int22.patch`.
- `git am --keep-cr /tmp/0002-int22.patch` succeeded in that clean worktree.
- No full compile or runtime test has been performed yet.
- The final patch artifact in the fork was fetched back and its C newline escapes were corrected.

### Patch 0003

Original:
`Source/kyty-hybrid/0003-feat-hybrid-kyty_gpu.dll-bridge-for-AnyPS5-s-native-.patch`

Classification: **appears cleanly applicable without source adaptation**. It adds seven new files only:
- `src/hybrid/kytyGpuApi.h`
- `src/hybrid/kytyGpuBridge.cpp`
- `src/hybrid/kytyGpuNids.inc`
- `src/hybrid/kyty_gpu.def`
- `tests/hybrid/kytyGpuLoadTest.c`
- `tools/hybrid/build_kyty_gpu.py`
- `tools/hybrid/gen_kyty_gpu_exports.py`

All seven target paths are absent from the int22 ZIP source tree. The int22 tree still contains the referenced `SymbolDatabase`, AGC, AGC-driver and VideoOut interfaces/initializers. The fork's patch-0003 artifact exactly matches the pinned original patch. This is a source-level compatibility review; the 49 KB patch has not yet been locally applied or compiled, so do not mark it fully validated.


### Patch 0004

Original:
`Source/kyty-hybrid/0004-feat-hybrid-start-Kyty-s-renderer-inside-the-host-pr.patch`

Classification: **no int22 source adaptation identified; sequential patch dependency is consistent**.
- It modifies only `src/hybrid/kytyGpuBridge.cpp` and `tests/hybrid/kytyGpuLoadTest.c`, both introduced by patch 0003.
- Its expected preimage blob IDs (`6e54a300` and `d9fab0ab`) match the new-file blob IDs declared by patch 0003.
- Checked the int22 APIs used by the renderer-thread startup path: `Common::InitializeThreads`, `Common::Subsystems`, Config/Log/Timer/Pthread/Memory/Controller/Graphics lifecycle entry points, `Libs::Graphics::WindowRun`, and SDL3 headers are present.
- The fork artifact exactly matches the pinned original patch.

This is still a static compatibility review: patch 0003/0004 have not yet been applied together in the local int22 worktree or compiled. Keep both classified as reviewed, not fully validated.


### Patch 0005

Original:
`Source/kyty-hybrid/0005-feat-hybrid-lazy-start-direct-memory-exports-and-GPU.patch`

Classification: **no immediate int22 source adaptation identified; sequential preimage chain is consistent**.
- It modifies the files introduced/extended by patches 0003–0004; the patch's expected preimage IDs match the earlier patches' declared output IDs.
- The int22 tree contains `Libs::InitLibKernel_1_Mem` and the direct-memory `LIB_FUNC` registrations used by the new export table.
- The int22 event queue API exposes `KernelEqueue`, `KernelEvent`, `KernelCreateEqueue`, `KernelAddUserEvent`, `KernelWaitEqueue` and `KernelTriggerUserEvent`; the AGC-driver and VideoOut proxy registration functions also exist.
- The patch's generated libkernel NID rows correspond to the direct-memory initializer; the additional `EXTRA` graphics NIDs are present in int22's AGC-driver registration.
- ABI 1.1 appends `donate_guest_range`; the bridge requires a host callback struct at least as large as the new ABI. The host module must therefore implement ABI 1.1 before lazy start can work.
- The fork artifact exactly matches the pinned original patch.

No local sequential apply or Windows build has been run for 0003–0005. The lazy resolver assembly, event pump lifecycle and host callback integration are particularly important compile/runtime checks; do not treat static API presence as proof of correctness.


### Patch 0006

Original:
`Source/kyty-hybrid/0006-feat-hybrid-Kyty-s-renderer-runs-Astro-Bot-inside-As.patch`

**Int22 adaptation required** in `src/kernel/memoryAddressSpace.inc`. The original patch expected `m_owned` to be adjacent to `m_granularity`, but int22 has since added `m_mapped_generation` and `m_live_stacks` members between/around those fields. The adapted patch now inserts `m_adopted` immediately after `m_owned`, preserving both int22 members and updating the preimage/postimage blob IDs for the int22 versions of `memory.cpp`, `memory.h`, and `memoryAddressSpace.inc`.

Patch artifact commit:
`bb6f1bfddb78f872895de04a7b0228c01c2e2f61`

Local source-level validation:
- Recreated the three memory-source changes on a clean worktree based on the cumulative int22 snapshot with patches 0001–0002.
- `git diff --check` passed.
- A generated memory-only patch passed `git apply --check` and applied cleanly in a second clean worktree (`PATCH6_MEMORY_APPLY_CHECK=PASS`).
- The int22 tree contains the required `AdoptHostPlaceholders` integration points, `HandleGpuFault`, `HostException::InstallFirstAccessHandler`, and the flexible/direct-memory `LIB_FUNC` registrations.
- The adapted full patch file still depends on patches 0003–0005 having been applied first. Full-series apply and Windows build remain outstanding.


### Patch 0007

Original:
`Source/kyty-hybrid/0007-feat-hybrid-relay-Kyty-s-window-input-to-the-host-pa.patch`

Classification: **no int22 source adaptation identified; sequential preimage chain is consistent**.
- It modifies the ABI header, bridge and test host introduced by patches 0003–0006; expected preimage IDs match the preceding patch outputs.
- int22 contains `libs/padData.h` with the referenced `PadData`/touch fields, Controller APIs `PadInit`, `PadOpen`, `PadGetHandle`, `PadReadState`, and `Config::GetUserId()`.
- `KytyGpuPadState` is 28 bytes as asserted; the host callback `publish_pad` is appended in ABI 1.2.
- Fork artifact exactly matches the pinned original patch.

Static compatibility review only; the cumulative 0003–0007 stack has not yet been locally applied/built, and the relay thread/pad lifecycle needs runtime testing. The host implementation must supply ABI 1.2 if it expects the new callback.


### Patch 0008

Original:
`Source/kyty-hybrid/0008-test-hybrid-refresh-GPU-loader-expectations.patch`

Classification: **no int22 adaptation identified**.
- Test-only change: updates expected exports to 101 total NIDs (82 game graphics imports, 2 extra module imports, 17 libkernel memory exports) after patch 0006, and exits immediately if `api->init()` fails.
- Its expected preimage for `tests/hybrid/kytyGpuLoadTest.c` (`45baf0d9`) matches patch 0005's output.
- Fork artifact exactly matches the pinned original.

Not locally applied yet because the cumulative hybrid files from 0003–0007 are not materialized in the local worktree; Windows test execution remains outstanding.


### Patch 0009

Original:
`Source/kyty-hybrid/0009-chore-hybrid-snapshot-Claude-milestone-4-build-work.patch`

Classification: **no int22 source adaptation identified**.
- Adds renderer configuration from environment variables: present mode, shader optimization and vblank frequency. int22's `ConfigOptions` still has all three fields and the referenced enum values.
- Updates the hybrid build script to locate `clang-cl.exe`/`lld-link.exe` beside the compiler recorded in `CMakeCache.txt` and to use `CMAKE_HOME_DIRECTORY`; those are standard CMake cache entries.
- Expected preimage IDs match the outputs of patches 0006–0007, and the fork artifact exactly matches the pinned original.

Static review only; the Windows build script has not yet been executed against an int22 build directory.


### Patch 0010

Original:
`Source/kyty-hybrid/0010-hybrid-ABI-1.3-a-closed-window-asks-the-host-to-exit.patch`

Classification: **no int22 source adaptation identified**.
- Appends the optional `request_exit` callback and bumps the bridge ABI to 1.3.
- Changes the renderer's close handling so the window loop no longer tears down Kyty while the game may still submit work; the host is asked to exit, and renderer teardown waits for the host's `shutdown`.
- Updates the test-host callback initializer with the appended null field.
- Expected preimage IDs match the outputs of patches 0007 and 0009; fork artifact exactly matches the pinned original.

Static review only; the close-window callback and shutdown sequencing have not been runtime-tested in the int22 build.


### Patch 0011

Original:
`Source/kyty-hybrid/0011-perf-add-opt-in-draw-preparation-worker-priority.patch`

Classification: **no int22 source adaptation identified**.
- Adds `Common::RaiseDrawPrepThreadPriority()`, using the existing `PriorityLevelFromEnv` and `RaiseCurrentThreadPriorityLevel` helpers on Windows.
- Calls it at DrawPrep worker startup. The `KYTY_DRAW_PREP_PRIORITY` setting defaults to 0, so existing priority behaviour is preserved unless explicitly enabled.
- int22 retains the referenced thread-priority helpers and the DrawPrep worker startup site; fork artifact exactly matches the pinned original.

Static review only; scheduling impact is not runtime-tested on the user's target machine.


### Patch 0012

Original:
`Source/kyty-hybrid/0012-perf-watchdog-lock-free-updates-of-known-events-ASTR.patch`

Classification: **no int22 source adaptation identified**.
- int22's `hangWatchdog.cpp` retains the `Event` record layout, `UpdateTimeline` anchor and mutex-protected `NoteEvent` implementation expected by the patch.
- Adds a per-event writer flag and a thread-local cache for repeat event publications. The fast path is gated by `ASTROHYBRID_WATCHDOG_FAST_EVENTS=1`; default remains off.
- Fork artifact exactly matches the pinned original.

Static review only; the lock-free diagnostic update path has not been stress-tested. It should remain disabled by default until runtime verification.


### Patch 0013

Original:
`Source/kyty-hybrid/0013-feat-hybrid-ABI-1.4-the-relay-applies-the-host-s-pad.patch`

Classification: **no int22 source adaptation identified**.
- Bumps the bridge ABI to 1.4 and appends optional `fetch_pad_output`. `ApiInit` now accepts the prior ABI 1.3 callback-table size and copies only the caller-provided bytes into a zero-initialized table.
- The output relay uses int22's existing Controller APIs. The implementation-side parameter layouts in `controller.cpp` match the bridge's 2-byte vibration, 4-byte light-bar and 120-byte trigger-effect buffers.
- Expected preimage IDs match the ABI 1.3 output from patch 0010; fork artifact exactly matches the pinned original.

Static review only; rumble, light-bar and trigger-effect output have not been tested with a real controller. A host may omit `fetch_pad_output` and remain ABI 1.3 compatible.


### Patch 0014

Original:
`Source/kyty-hybrid/0014-perf-diagnostics-log-descriptor-offset-reuse-by-bind.patch`

**Int22 adaptation required** because int22 refactored descriptor commit/encode:
- The original patch expected one audit call in `RenderExecutor::CommitBindings`; int22 moved it into `EncodeCommit` and also has a separate graphics-only offload path in `renderDraw.cpp`.
- Adapted `DescriptorOffsetAudit::Note` to receive the graphics/compute bind point and keep separate tracks/counters for graphics vs compute and push vs set.
- Updated the `RenderExecutor::NoteDescriptorOffsetAudit` declaration in `render.h`, the compute-capable call in `descriptors.cpp`, and the graphics-only call in `renderDraw.cpp`.
- int22 already includes `<chrono>` and `<cstdio>`, so the adapted patch does not add duplicate includes.

Patch artifact commit:
`5f94c38f714b45756912b2d2953c18ae1ee53fd6`

Validation:
- `git diff --check` passed.
- On a clean worktree based on the cumulative int22 snapshot with patches 0001–0002, the adapted patch passed `git apply --check` and `git am --keep-cr`.
- No build or runtime test has been performed.


### Patch 0015

Original:
`Source/kyty-hybrid/0015-perf-diagnostics-attribute-CP-draw-commit-to-render-.patch`

**Int22 adaptation required** because the renderer's commit/encode path has been substantially refactored:
- Adds `DrawCommitScope` and per-render-target pass totals to the int22 `CpGaps` ledger; emits `CpPass` summaries through int22's `Log::WriteToConsoleAndLog` path.
- Replaces the two draw-commit `CpGaps::Scope` instances in `Engine::ExecuteIndirect` and `Engine::Commit`.
- Times `RebindBuffers` and descriptor encoding at their current int22 locations. Descriptor timing is in `EncodeCommit`, filtered to graphics, rather than the old monolithic `CommitBindings`.
- Attributes the inline graphics binding commit in `ExecutePreparedDraw`, and computes the push-constant budget / attachment signature there.
- Preserves int22's CPU accounting fields in `CpGaps::ThreadState` and its log-routing implementation.

Patch artifact commit:
`7baa62592844f578329dc7811714db8f464616c9`

Validation:
- `git diff --check` passed.
- On a clean worktree based on the int22 snapshot after adapted patch 0014, the patch passed `git apply --check` and `git am --keep-cr`.
- Repeated `git apply --check` after simulating patch 0011's two `drawPrep.cpp` changes (new include and worker-priority call) also passed, confirming the patch 0015 hunks remain disjoint.
- No build or runtime test has been performed.


### Patch 0016

Original:
`Source/kyty-hybrid/0016-fix-hybrid-enable-persistent-graphics-caches-with-a-.patch`

**Int22 adaptation required** because int22 already centralizes persistent cache filenames in `PipelineCacheFileStem()` and has RenderDoc-specific cache seeding:
- Added `PipelineCacheFileTitleId()`, preferring real loader metadata and falling back only for cache filenames to validated `ASTROHYBRID_CACHE_TITLE_ID=PPSAxxxxx`.
- Changed `PipelineCacheFileStem()` to use that helper, preserving the existing `.renderdoc` suffix behavior for driver, program, shader-precompile and pipeline-journal files.
- Updated `SeedRenderDocCacheFile()` to locate the normal cache using the same fallback title ID.
- Kept `PipelineCacheTitleId()` unchanged for game filesystem / pipeline-list operations that require actual loader metadata; the environment override does not pretend Kyty owns those mounts.

Patch artifact commit:
`704ac6803e77dc359168d3953280af691d96a669`

Validation:
- `git diff --check` passed.
- On a clean worktree based on the int22 source after patch 0015, the adapted patch passed `git apply --check` and `git am --keep-cr`.
- No build or persistent-cache runtime test has been performed.


### Patch 0017

Original:
`Source/kyty-hybrid/0017-feat-add-opt-in-AstroHybrid-frame-rate-settings.patch`

**Int22 adaptation required** because int22's `PresentThread` uses `Common::SteadyNs()` and `FlipQueue::Flip()` without the older argument, and already has a ready-flips/absolute-vblank path:
- Added the same opt-in choices (`30`, `60`, `120`, `unlimited`) and Ctrl+F2 cycling.
- Adapted the limiter to int22's steady-nanosecond clock and zero-argument `Flip()`; when the next flip is rate-limited, the present thread sleeps until the earlier of the next permitted flip and the vblank deadline.
- Preserved int22's `KYTY_PRESENT_READY_FLIPS` and absolute-vblank logic.
- Reused int22's existing `videoOut.h` include in `window.cpp`; no duplicate include was added. `videoOut.cpp` already had `cstdlib`/`cstring`.

Patch artifact commit:
`a66a53072d17483d307d492c25a23fabbe9974cd`

A subsequent formatting correction normalized literal backslash-t/backslash-n sequences in the stored patch file:
`3f89b829c885129aebd7b0d2637bb34d5726b886`

Validation:
- Local `git diff --check` passed.
- On a clean worktree based on the int22 source after patch 0016, the adapted patch passed `git apply --check` and `git am --keep-cr`.
- The stored GitHub patch artifact was fetched back and confirmed to contain actual tabs and line breaks (no literal backslash-t or backslash-n sequences).
- No build or runtime test has been performed. The limiter is disabled by default unless `ASTROHYBRID_FPS_LIMIT` is set.


### Patch 0018

Original:
`Source/kyty-hybrid/0018-feat-hybrid-40-45-FPS-limits-fixed-cadence-pacing-fo.patch`

**Int22 adaptation required** for the frame limiter; the bridge addition is unchanged:
- Extends the limit choices to 30/40/45/60/120/unlimited.
- Adds `ASTROHYBRID_FPS_PACING` (default on). Small timer overshoots (up to 1 ms) carry the previous due time forward; larger delays restart the interval from the current time to avoid catch-up bursts.
- Adapted the `videoOut.cpp` hunk to int22's `SteadyNs()` clock and zero-argument `Flip()` path introduced by patch 0017.
- Adds `KYTY_GPU_FULLSCREEN=1` to the hybrid renderer options. int22's `ConfigOptions` has both `fullscreen_enabled` and `hide_cursor_enabled`; F11/Alt+Enter handling remains present.

Patch artifact commit:
`5ccfb671ec98d5c167916151dc7a478c271f0c5f`

Validation:
- The adapted `videoOut.cpp` change passed `git diff --check`, `git apply --check` and `git am --keep-cr` in a clean worktree after patch 0017.
- The bridge hunk's preimage ID `be1b565d` matches patch 0013's output; its insertion anchor is the existing renderer config block. The bridge file itself has not yet been materialized locally, so the complete two-file patch has not been locally apply-checked.
- No build or runtime test has been performed.


### Patch 0019

Original:
`Source/kyty-hybrid/0019-feat-hybrid-opt-in-real-time-game-step-ASTROHYBRID_G.patch`

**Int22 adaptation required** because the original uses the removed QPC call and old `Flip(0)` API:
- Uses int22's `Common::SteadyNs()` timestamps and zero-argument `Flip()` path for measuring actual presentation cadence.
- The game-step writer remains opt-in via `ASTROHYBRID_GAME_SPEED=1`; it updates the game's frame-rate, delta-time and microseconds-per-frame fields, clamped to 20–120 FPS.
- Guarded the Windows-only `VirtualQuery` implementation with `_WIN32`, added an explicit `windows.h` include with `NOMINMAX`, and verifies that the queried region covers the full 24-byte block before reading/writing.
- `ASTROHYBRID_GAME_STEP_ADDR` remains an override; default address is only used after checking that the memory block contains a plausible frame rate and reciprocal delta.

Patch artifact commit:
`645e166bb97cd13aab153f8a28d08a4514f92b07`

A subsequent correction restored the three intended C string newline escapes after transfer:
`2b4ed75f65d528c4bf2a561c3278d16ad5e6c39e`

Validation:
- Local `git diff --check` passed.
- On a clean worktree based on the int22 source after patch 0018's `videoOut.cpp` change, the adapted patch passed `git apply --check` and `git am --keep-cr`.
- The stored patch was fetched back and confirmed to contain actual tabs and exactly the three intended C `\\n` escapes.
- No Windows build or game runtime test has been performed. Keep the feature off unless explicitly testing it.


### Patch 0020

Original:
`Source/kyty-hybrid/0020-feat-hybrid-35-50-55-90-FPS-limits-game-speed-percen.patch`

Classification: **no additional int22 source adaptation beyond the int22 patch-0019 base**; adapted hunk uses that base:
- Expands the frame-limit choices to 30/35/40/45/50/55/60/90/120/unlimited.
- Adds `ASTROHYBRID_GAME_SPEED_PERCENT` (25–150, default 100) to scale the game's frame-step rate; 90 means 10% slower.
- Smooths measured frame rate with EMA factor 0.03, snaps to a configured limit within 6%, and avoids tiny writes below a 0.75 FPS delta.
- Retains the Windows-only, opt-in game-step writer from patch 0019.

Patch artifact commit:
`e7b9fa48d9771fc22cc316892c760fbc4e5e5448`

Validation:
- Local `git diff --check` passed.
- On a clean worktree based on the adapted int22 patch-0019 state, the patch passed `git apply --check` and `git am --keep-cr`.
- The stored GitHub patch was fetched back and confirmed to use actual tabs.
- No build or runtime test has been performed; leave `ASTROHYBRID_GAME_SPEED` disabled unless deliberately testing this game-specific timing modification.


### Patch 0021

Original:
`Source/kyty-hybrid/0021-feat-hybrid-ASTROHYBRID_WINDOW_TITLE-and-ASTROHYBRID.patch`

Classification: **no additional int22 adaptation beyond the current overlay/title state**:
- Adds `ASTROHYBRID_OVERLAY=fps|compact|full` startup modes while preserving F2 and Shift+F2 behavior.
- `fps` shows only the FPS line; `compact` starts the regular F2 panel; `full` starts the detailed Shift+F2 panel.
- Adds `ASTROHYBRID_WINDOW_TITLE` to override the diagnostic window title, after the FPS-limit suffix has been composed.
- Uses int22's existing `SetOverlayEnabled`, `g_details`, `VideoOut::FrameLimitLabel` and window-title code.

Patch artifact commit:
`6f3c2b9ce189b3eeacb6e6829f2d90b417d8e56a`

A correction commit changed the stored null-terminator literal from a two-backslash character constant to the correct C `'\\0'`:
`4464505e6cc3e4f1d427c8f1adff3abc955cfcc2`

Validation:
- Local `git diff --check`, `git apply --check` and `git am --keep-cr` passed on a clean worktree based on the adapted int22 patch-0020 state.
- The stored GitHub patch was fetched back and confirmed to contain actual tabs and the correct `'\\0'` literal.
- No build or UI runtime test has been performed.


### Patch 0022

Original:
`Source/kyty-hybrid/0022-feat-hybrid-opt-in-guest-load-fault-context-for-read.patch`

Classification: **no int22 source adaptation identified; bridge preimage matches patch 0018's output**.
- Adds the missing native-context publication for optional guest read-fault emulation, restricted to read faults whose exception address belongs to the main game module.
- int22 contains `GuestLoad::Register`, `GuestLoad::FaultScope`, `X64InstructionEmulator::DecodeGuestLoad/ApplyGuestLoad`, `FaultCost::MapEnabled/SetFaultInstruction`, and the `ExceptionInfo::exception_address/native_context` fields.
- `GetModuleHandleExW` is used to distinguish the main executable from other modules; this is Windows-specific and belongs in the Windows hybrid bridge.
- Fork artifact exactly matches the pinned original. Its expected bridge preimage `e68eb740` is patch 0018's output.

Static review only. The bridge file is created by patch 0003 and has not yet been materialized in the local worktree, so this patch has not been locally applied or built. Keep `ASTROHYBRID_GUEST_LOAD_FAULTS` disabled until fault-path testing.


### Patch 0023

Original:
`Source/kyty-hybrid/0023-feat-hybrid-opt-in-relay-of-pad-motion-sensors-to-th.patch`

Classification: **no int22 source adaptation identified; ABI and bridge preimages match patches 0013 and 0022**.
- Bumps the bridge ABI to 1.5 and appends optional `publish_pad_motion`; older hosts remain accepted because the bridge copies only the provided callback-table size and the new callback may be null.
- int22's `PadData` contains acceleration and angular-velocity fields. `controller.cpp` stores acceleration normalized by standard gravity, so the patch multiplies by 9.80665 to publish m/s²; gyro values are already rad/s.
- Motion forwarding is opt-in via `ASTROHYBRID_PAD_MOTION=1` and also requires a non-null host callback.
- Fork artifact exactly matches the pinned original. API preimage `a1e1c261` matches patch 0013 output; bridge preimage `677582ba` matches patch 0022 output.

Static review only. The bridge file is created by patch 0003 and has not yet been materialized locally, so the patch has not been applied or built. No real controller motion-sensor test has been performed.


### Patch 0024

Original:
`Source/kyty-hybrid/0024-feat-hybrid-opt-in-generation-fast-path-for-writable.patch`

**Int22 adaptation required** because int22's writable-buffer path contains additional image-preservation and watch-range behavior:
- Added a generation-validated writable-binding memo keyed by guest address, size, narrowed written-range hash and caller buffer ID.
- A hit requires matching BDA structure epoch, GPU-range-removal epoch, tracker range signature, a valid cached buffer and no image-writeback mode.
- Added invalidation accounting at all three int22 GPU-range removal paths: normal download, side readback and eager readback.
- Split int22's `ObtainWrittenBuffer` into the validating public entry and `ObtainWrittenBufferNow`; the fast path preserves int22's `WatchRange::NoteWriter` calls. Image-preservation mode disables the memo, so its side effects are not bypassed.
- Modes: `ASTROHYBRID_COMMIT_EPOCH_FASTPATH=0` off (default), unset/other nonzero on, `verify` executes the full path and compares, `exit` exits on a non-racing mismatch. Allocation is also gated by int22's `m_written_sync_skip`.

Patch artifact commit:
`3e79a533027690e8e97444be3d24cf26a6e83b6f`

Validation:
- Local `git diff --check` passed.
- On a clean worktree based on the int22 source after patch 0021, the adapted patch passed `git apply --check` and `git am --keep-cr`.
- CMake configuration was attempted, but could not complete because the environment cannot reach GitHub to fetch the Opus dependency. No compile or runtime test has been performed.
- This is a high-risk synchronization/cache fast path. Keep it off by default; first test with `ASTROHYBRID_COMMIT_EPOCH_FASTPATH=verify` before considering mode 1. The 64-bit narrowed-range key is a hash, so verification remains important.


### Patch 0025

Original:
`Source/kyty-hybrid/0025-feat-hybrid-carry-the-read-memo-s-cross-epoch-proof-.patch`

**Int22 adaptation required** because int22 already has the equivalent proof bit as `BindingMemo::settled` (rather than the original patch's new `clean` field):
- Reuses the existing settled proof, which is recorded after the locked cross-epoch check and unchanged range signature.
- `ASTROHYBRID_COMMIT_EPOCH_FASTPATH` now also enables the settled read-memo fast path. The effective mode is the maximum of the existing `KYTY_BINDING_CROSS_SETTLED` mode and the AstroHybrid mode, so verify/exit takes precedence over fast mode.
- Verify runs the locked query, counts mismatches separately from signature races, and mode `exit` exits only for a mismatch with unchanged signature.
- Extends the written-epoch summary with read fast/verify counters. No duplicate `BindingMemo::clean` field was added.

Patch artifact commit:
`43588f89157071d8c6959759205c0151c4fa4454`

Validation:
- Local `git diff --check` passed.
- On a clean worktree based on adapted patch 0024, the patch passed `git apply --check` and `git am --keep-cr`.
- The stored patch was fetched back and confirmed to contain actual tabs and the intended C string newline escapes.
- No build or runtime test has been performed; this read-side optimization is also gated by `ASTROHYBRID_COMMIT_EPOCH_FASTPATH`.



### Patch 0002

File:
`Source/kyty-hybrid/0002-perf-page-manager-ASTROHYBRID_OPT_1-skips-host_lock-.patch`

The fork's patch artifact had incorrect hunk metadata in the final `textureBindingMemo.cpp` hunk. The declared old/new counts were too small and a blank context line had accidentally been marked as a deletion. This caused `git am` to report `corrupt patch` at line 131.

Correction commit:
`b108b0a9eaf953878c9e103147206be16000bbcc`

Validation:
- Regenerated the reference patch from the previously applied local int22 commit and restored the correct `@@ -237,23 +238,13 @@` hunk plus blank context line.
- `git apply --stat` parses the corrected patch.
- `git apply --check` and `git am --keep-cr` pass in a clean worktree based on patch 0001.
- Reapplied tree hash `b5fc0cb429aa8b9fab9a015769a461a0398e2590`, matching the previously applied local patch-0002 tree exactly.


### Patch 0003

File:
`Source/kyty-hybrid/0003-feat-hybrid-kyty_gpu.dll-bridge-for-AnyPS5-s-native-.patch`

**No int22 source adaptation required so far**: the patch adds seven new files only; none of those paths exist in the int22 snapshot. The bridge references were checked against int22:
- `Libs::InitAgcDriver_1` and `Libs::LibGen5::InitVideoOut_1` registrations exist.
- `Loader::SymbolDatabase::FindByNid` still returns a record with `vaddr`.
- `Graphics::Gen5Driver::Packet`, `AgcDriverSubmitDcb` and `AgcDriverSubmitAcb` match the bridge's static layout/signatures.

The seven new-file hunk counts were checked against their actual added-line counts. No local `git apply`/build was performed for this 49 KB patch.

Important limitation: this is explicitly milestone 1 scaffolding, not a working game bridge yet. `ApiStartGraphics`, memory registration/invalidation and submit lifecycle are `NOT_IMPLEMENTED`; the bridge binds 82 NIDs and provides ABI/load tests. The build script is a separate manual Windows tool and assumes a Visual Studio 2022 Build Tools/LLVM installation. CMake's main source glob does not include `src/hybrid`, so these files do not enter the normal emulator target automatically.


### Patch 0004

File:
`Source/kyty-hybrid/0004-feat-hybrid-start-Kyty-s-renderer-inside-the-host-pr.patch`

**No int22 API adaptation identified**:
- The lifecycle calls used by the renderer thread exist in int22: `Common::InitializeThreads`, `Common::Subsystems`, `Config::Load(ConfigOptions)`, Config/Log/Timer/Pthread/Profiler/Memory/Controller/Graphics lifecycles, and `Libs::Graphics::WindowRun()`.
- `ConfigOptions::screen_width/screen_height` exist, and SDL3 exposes `SDL_EVENT_QUIT`/`SDL_PushEvent`.
- Both preimage blob IDs match the new files from patch 0003 (`kytyGpuBridge.cpp` and `kytyGpuLoadTest.c`), so the patch is ordered correctly after 0003.

This is milestone 2a only: it starts the renderer thread/window and shuts it down through SDL. Memory registration and command submission remain incomplete in the bridge. The 120-second start timeout leaves a joinable renderer thread; shutdown only posts quit when state is Graphics, so the timeout/error path needs a dedicated robustness fix before relying on it. The upstream patch's RTX 5060 timing/test report is not our validation.

No local apply/build or runtime test was performed for this patch.


### Patch 0005

File:
`Source/kyty-hybrid/0005-feat-hybrid-lazy-start-direct-memory-exports-and-GPU.patch`

int22 compatibility review:
- The 13 `libkernel.prx` NIDs in the patch match int22's `InitLibKernel_1_Mem` registrations in `src/libs/libKernel.cpp`.
- `InitLibKernel_1_Mem` exists in int22.
- The event-queue APIs used by the proxy exist: create/add-user/wait/trigger/delete queue; `KernelEvent` exposes filter/ident/data.
- `AgcDriverAddEqEvent`, `AgcDriverDeleteEqEvent`, and `VideoOutAddFlipEvent` exist with compatible declarations.
- The two additional Agc NIDs are present in int22's HLE registrations.

Port hardening applied in commit `b13b16aef95d322c43e3f24ec7d19f8f1cc0c176`:
- Host callback ABI 1.0 structs are accepted when their size reaches the old-field boundary; the struct is zeroed and copied only up to the supplied size, leaving the new ABI 1.1 `donate_guest_range` callback null for older hosts.
- Screen dimensions retain the 320-pixel minimum; guest GiB parsing uses a separate helper.
- Renderer start rejects a still-joinable thread; timeout/start-proxy failure moves state to Stopped.
- Proxy queue creation now cleans up on failure; shutdown stops/joins the pump and deletes its queue before asking SDL to close the renderer.
- Shutdown posts the SDL quit event whenever the renderer thread is joinable, not only when state already reached Graphics.
- The lazy resolver now starts graphics when the bridge was explicitly initialized but not yet started, and refuses to jump to a Kyty export unless the final state is Graphics.

Patch integrity: all 27 hunk counts in the adapted mail patch were recalculated and checked; current file length is 49,376 bytes. An intermediate commit `38cb9d4` briefly wrote a truncated patch due to a hunk-rewriter bug; the next commit `b13b16a` restored the complete upstream patch and applied the adaptations. The current branch file is full.

Remaining risks / validation:
- No local cumulative apply, Windows build, or runtime test has been performed for patches 0003–0005.
- Direct-memory NIDs are still marked `KYTY_GPU_BINDING_KYTY` (not ABI-verified); the NID-to-HLE registration match is confirmed, but argument/return ABI still needs tests.
- Event proxy add/delete behavior and shutdown races have not been exercised. The bridge only imports VideoOutAddFlipEvent; it does not import a VideoOutDeleteFlipEvent NID.
- The host API's memory-registration functions remain separate from the direct-memory NID exports; do not assume all host memory adapter paths are implemented.
- The 120-second startup timeout still relies on the host calling ApiShutdown to signal and join a renderer thread that may be stuck before SDL initialization.


### Patch 0006

File:
`Source/kyty-hybrid/0006-feat-hybrid-Kyty-s-renderer-runs-Astro-Bot-inside-As.patch`

int22 compatibility review:
- The patch's pinned preimage blob hashes for `src/kernel/memory.cpp`, `src/kernel/memory.h`, and `src/kernel/memoryAddressSpace.inc` match the uploaded int22 source snapshot.
- The adapted final `memoryAddressSpace.inc` hunk matches int22's newer `m_mapped_generation` / `m_live_stacks` member layout.
- int22 exposes `Common::HostException::InstallFirstAccessHandler`, `ExceptionInfo`, and `AccessViolationType`; `PageManager::HandleGpuFault` and `Graphics::PageFaultAccess` also exist with the expected interface.
- The four added flexible-memory NIDs (`4h6F1LLbTiw`, `aNz11fnnzi4`, `mL8NDH86iQI`, `n1-v6FgU7MQ`) match int22's `InitLibKernel_1_Mem` registrations. The full direct/flexible-memory set is 17 `libkernel.prx` entries.

Port adaptations applied in commits `603ffa30`, `c82dabc3`, `d2e5ef4d`, and `e5bc2d74`:
- Rebased the bridge hunk on the hardened patch-0005 state: preserve the renderer-thread joinable guard, use `EnvironmentGiB` for the guest window, retain Stopped-state handling for proxy-start failure, and mark the state Stopped if first-access-handler installation fails.
- Reworked the lazy resolver staging so NID slots remain unpublished until ApiInit and ApiStartGraphics both succeed; explicit ApiInit followed by lazy startup is also handled.
- Updated the load-test expectations from 97 to 101 NIDs and from 13 to 17 libkernel entries.
- Kept the int22 memory placeholder adoption hunks and added the new `m_adopted` tracking so the memory address-space destructor does not VirtualFree ranges owned by the host.
- Patch file now has 10 file sections, 189 insertions and 69 deletions; all hunk line counts were recalculated and checked.

Important runtime contract / risks:
- When `donate_guest_range` is supplied, the host must return exact, non-overlapping reserved placeholder ranges for the fixed driver range, low system-managed range, and guest window. A callback failure aborts startup; it does not fall back to ordinary address-space scanning.
- The int22 memory initializer adopts only ranges that `VirtualQuery` reports as `MEM_RESERVE` at the requested base and with sufficient region size. If any range is split or not reserved exactly as expected, initialization fails.
- Supplying any host placeholders causes the address-space initializer to skip its normal broad free-range scan and use the adopted ranges. The host therefore must supply all required ranges and ensure they do not overlap.
- The test host's `donate_guest_range` callback is still null, so the placeholder-adoption path is not covered by the load test.
- The direct/flexible-memory NID-to-HLE registration mapping is confirmed, but the imported function argument/return ABI is still not runtime-verified.
- The first-chance access-violation handler and event-pump shutdown path have not been runtime-tested.
- The build script reuses the emulator target's compile flags extracted from `agc.cpp` for the replacement `memory.cpp` object. No source-specific CMake flags were found, but this remains unbuilt/unverified.

No cumulative local apply or Windows build has yet been completed for patches 0003–0006. The current patch artifacts are reviewed/adapted, not declared build-ready.

### Patch 0026

Original:
`Source/kyty-hybrid/0026-feat-hybrid-opt-in-NVIDIA-low-latency-mode-through-V.patch`

**Int22 adaptation required** across presentation, Vulkan device creation and AGC:
- Adds `ASTROHYBRID_LOW_LATENCY=1` (default off) and `=measure` (markers/reports without driver sleep), implemented in new `lowLatency.cpp/.h`.
- Adapts the flip integration to int22's zero-argument `Flip()` API. Each queued request carries a latency frame; CPU flips are bracketed around `SubmitFlipPreparation`, GPU flip packets are counted at `AgcDcbSetFlip` and accounted after DCB submission.
- Chains `VkSwapchainLatencyCreateInfoNV` into swapchain creation, adds `VkPresentIdKHR` to presents, and records the NV latency markers/reports.
- Adds an explicit `VkPhysicalDevicePresentIdFeaturesKHR` support query before enabling either extension. The feature is enabled in the device-create chain only when the query says it is supported.
- Hardened the integration: `SetNextPresentFrame` now uses the swapchain mutex; swapchain create/destroy resets pending frame state; the report loop is bounded by the allocated timing array.
- The NV path is only enabled when both `VK_NV_low_latency2` and `VK_KHR_present_id` plus the `presentId` feature are available.

Patch artifact commits:
`42afeb7778c5a57c12f5c1a46826c579c21b4fd2`
`d17657e745d3d36df5dcfc5cd4c694ef9e523b2e`
`b5e7568554833cb56d8ed6bc11460dd0b6de3aa9` (final hunk-count correction)

Validation:
- The four modified int22 source files passed local `git diff --check`, `git apply --check` and `git am --keep-cr` in a clean worktree.
- The new low-latency source/header files were statically reviewed and included in the patch; their added-line counts and patch hunk counts were checked, but the complete six-file patch was not applied locally.
- No build or runtime test has been performed. CMake configuration remains blocked by the unavailable Opus download.
- High-risk, NVIDIA-specific driver integration. Test with `ASTROHYBRID_LOW_LATENCY=measure` first; only then consider `=1`. The implementation uses separate CPU/GPU flip counters; keep one flip source per run. Mixing sources can produce duplicate/out-of-order present IDs, which are dropped safely.


### Patch 0027

Original:
`Source/kyty-hybrid/0027-feat-hybrid-pass-trace-and-targeted-shader-dump-diag.patch`

**Int22 adaptation required**:
- Adds `passTrace.h` and traces draw/dispatch stage hashes, sampled/storage images, draw render targets, and (optionally) the first 24 dwords of buffers for one selected shader.
- `ASTROHYBRID_PASS_TRACE=<seconds>` starts the trace after that many seconds from the first traced pass and captures exactly three flips (the starting flip counts as 1/3). `ASTROHYBRID_PASS_TRACE_CB=<hex shader hash>` enables the optional buffer-word dump for that shader only.
- Adds hooks to int22's `PrepareGraphicsBindings`, direct/indirect dispatch preparation and `FlipQueue::Reserve`.
- int22 already has the more complete `KYTY_SHADER_DUMP=<folder>;<hashes>` selection, so the duplicate AstroHybrid shader-dump parser and its hardcoded default directory were not ported. Instead, the existing `KYTY_SHADER_DUMP` now also writes the original guest code as `.bin`, alongside its existing `.rdna2`, `.ir.txt` and `.spv` outputs.

Patch artifact commits:
`1f7caad7449c05ce2867a3f2d532b68429ab7a85`
`641e48c8f0779698ff92d1cb3475b8133f9ab7df` (final targeted binary-dump addition)

Validation:
- Local `git diff --check` passed.
- The adapted patch passed `git apply --check` and `git am --keep-cr` in a clean worktree based on the adapted patch 0026 source changes.
- No build or runtime test has been performed. Buffer-word reads are opt-in and should only be enabled for a known shader hash.


### Patch 0028 — deferred/blocked, not Linux-specific

Original:
`Source/kyty-hybrid/0028-feat-hybrid-opt-in-DLSS-Super-Resolution-for-the-gam.patch`

Classification: **Windows-relevant but deferred/blocked**.
- Pinned int22 already has a distinct NGX/DLSS subsystem in `src/graphics/host_gpu/renderer/dlss.cpp/.h`, loaded by `Dlss::Load`, extended by `Dlss::AppendExtensions`, initialized by `Dlss::Init`, and used by `renderPssr.cpp` through `Dlss::CreateFeature`/`Dlss::Evaluate`.
- Patch 0028 attempts to add a second, incompatible `dlss.cpp/.h` API (`Requested`, `RequiredExtensions`, `ProbeBinaryImport`) and a separate SDK-linked NGX implementation. Its `vulkanWindow.cpp` calls do not match int22's existing `AppendExtensions`/`Init` integration, so the patch cannot be applied as-is.
- The patch's `renderDraw.cpp` hook is a separate Astro Bot temporal-upscale interception; int22's PSSR-to-DLSS path is not proof that this exact game pass is already covered. Porting that hook onto int22's existing `Dlss::CreateFeature`/`Evaluate` API would be a separate semantic rewrite.
- The patch itself documents a `VK_NVX_binary_import` address-window/device-creation blocker. Its diagnostic path can enable the extension that caused the failure. Do not enable this experiment by default.
- No source changes from patch 0028 are applied. Keep the original file and count it as one deferred Windows-relevant disposition, not as a Linux exclusion.

## Existing workflow history

Workflow:
`.github/workflows/verify-v1233-kyty-patches.yml`

Current workflow behaviour:
- Checks out the adapted patch files from the fork branch `kyty-int22-port`.
- Checks the patch filenames against the immutable AstroHybrid v1.2.33 manifest.
- Applies the selected patches to pinned int22 commit `dd9f9901dbafc5419a8f8e98b8bda0eb80492b2c`.
- Uses the current disposition ledger: 76 candidate patches, 15 deferred (0028/0029/0030/0031/0033/0040/0050/0051/0052/0055/0070/0071/0076/0084/0089), 1 subsumed (0072), 4 already present (0011/0094/0095/0097), and 1 Linux-specific exclusion (0068).
- Verifies int22's existing DLSS/PSSR implementation before deferring 0028/0070, and verifies the CoreBudget implementation before skipping 0097.
- It is **manual-dispatch only** until the 76 candidate patches have passed local sequential validation. Do not trigger it yet.

Historical failures:
- Earlier int22 run #10 failed at patch 0001 because the first adaptation was malformed. Patch 0001 was subsequently corrected and locally checked.
- Earlier int21 run applied 96/96 after excluding 0068; that does not prove int22 compatibility.

A push to the workflow file accidentally queued run #34 (commit `40c898a3255d6c90871e8bbef462834a5ccbe9fb`) before push-triggering was disabled in commit `f3447aa062f06a85c20f9861a49a863cf6da064d`. Run #34 applied patch 0001, then failed at patch 0002 with the corrupt-hunk error described above. Patch 0002 was corrected and locally revalidated. Do not treat run #34 as full-series validation; no more CI runs until local sequential work is ready.

## Other context / risk notes

A DLL previously supplied by the user was identified as:
- Build ID: `u59-windows-20261024-int21-99-ga8fb0607-dirty`
- SHA-256: `b5fdf06a9668ba2295a8086add5688334008a33226d6f8e8ce934970cd80c689`

Binary string fingerprints could not conclusively establish whether every source patch was present in that DLL. Absence of a unique string is not proof that a patch was absent. The user chose to include all non-Linux patches and briefly review the regression risk of patches not conclusively fingerprinted, rather than continue an exhaustive DLL audit.

Preliminary risk-review notes (not runtime validation):
- 0051 FSR context lifecycle: retain; test context transitions.
- 0058 VRAM eviction: retain; test memory pressure/cache eviction.
- 0063 F6 60Hz physics toggle: retain; disabled by default.
- 0064 clamp physics rate to 30Hz: retain; timing-sensitive, test carefully.
- 0072 XeSS Windows header/runtime loader guard: Windows-relevant.
- 0091 descriptor allocation recovery: test descriptor-pool exhaustion/error path.
- 0092 PRT tiler RADV selection: do not classify Linux-only merely because RADV is its trigger.
- 0093 image allocation budget first: test VRAM/system-RAM allocation behaviour.

User's gaming performance control is AstroHybrid v1.2.33. They found v1.2.34 worse; do not suggest that v1.2.34 is the better baseline. They are currently content with their stable performance and do not want more game tuning unless they ask.

## Immediate next action

Static review has now continued through patch 0097. The current continuation reviewed/adapted patches 0045–0097 and recorded the per-patch findings below; it did **not** apply the cumulative series to a local Kyty checkout. The previous historical local checks for 0001/0002 and selected early patches remain as recorded, but they do not validate the full stack.

The ZIP mentioned in the historical notes is absent from the current runtime, and a local GitHub clone failed due unavailable DNS/network access. The GitHub connector can inspect individual public source files and patch artifacts, but this session cannot run local `git apply`, compile Kyty, or execute runtime tests. Do not trigger the manual workflow as a substitute.

Next: use an environment with a real checkout of pinned commit `dd9f9901dbafc5419a8f8e98b8bda0eb80492b2c`, reconcile the provisional 92-patch manifest above, then apply sequentially with `git apply --check`/`git am`, inspect every cumulative diff, and run the Windows build/tests. Key dependency clusters are 0053/0058/0061/0065/0073/0093/0096 (VMA/VRAM), 0055/0071/0089 (FSR/FrameGen), and 0082/0091 (descriptor heap). Patch 0070 needs a separate PSSR renderer rewrite before it can join the active series.

Full-series validation, Windows build and runtime testing remain outstanding. Do not claim the port complete until they are recorded.


### Patch 0007 — reviewed against int22 API; sequential apply still pending

Original:
`Source/kyty-hybrid/0007-feat-hybrid-relay-Kyty-s-window-input-to-the-host-pa.patch`

Static review:
- The patch adds ABI 1.2's optional `publish_pad` callback and a 28-byte `KytyGpuPadState`. The layout is consistent: 12 bytes of buttons/sticks/triggers/status plus two 8-byte touch records.
- int22's `src/libs/padData.h` defines two touch records and the expected fields (`buttons`, four stick axes, L2/R2, touch coordinates/IDs, `connected`); `src/libs/controller.h` declares `PadInit`, `PadOpen`, `PadGetHandle` and `PadReadState`.
- The bridge starts the relay only when `publish_pad` is non-null. Patch 0005's size-bounded, zero-initialized callback copy makes the appended ABI 1.2 callback null for older/smaller host structs, preserving backward compatibility.
- Patch 0007's preimage blob IDs correspond to the expected cumulative outputs of patches 0005/0006: API header `a1a8d609`, bridge `68eb5862`, and test host `7c3a2e42`. The patch modifies the separate `kytyGpuTestHost.c` added by patch 0005; it does not conflict with patch 0003's `kytyGpuLoadTest.c`.

Review findings / remaining checks:
- `PadReadState` is polled every 4 ms and only the two elements actually present in int22's touch array are copied.
- The relay is started before `InstallFirstAccessHandler`. If handler installation fails, the API returns an error while the relay/proxy may already be running; verify the caller always invokes `ApiShutdown` on this failure path and that shutdown joins both threads.
- Thread creation for `g_relay` is not caught; a thread-construction exception can escape `ApiStartGraphics`. Consider hardening this together with the failure cleanup after sequential application.
- No local apply, cumulative preimage verification, Windows compile, or runtime input test has been performed for patch 0007. Classification is **static API-compatible, not applied/validated**. Do not mark complete based on this review.


### Patch 0008 — reduced to the one remaining independent change

The original patch had three hunks. The two NID-count hunks (101 total / 17 libkernel memory exports) are already included in the int22-adapted patch 0006. Keeping them in patch 0008 would duplicate the same changes and make the cumulative series fail.

The fork's patch 0008 artifact was therefore reduced to the remaining test improvement only: return immediately when `api->init()` fails, before making further API calls. Commit:
`77b4d9115e0c5a6d6a523eafa6b3701bd2836445`.

The retained hunk targets a separate region of `kytyGpuLoadTest.c` from patch 0006's count changes, so there is no textual overlap. This was reviewed against the patch sequence, but no local cumulative apply or test execution was possible in this session. Keep classification **adapted/reviewed, not locally applied**.


### Patch 0009 — static int22 compatibility review

Original:
`Source/kyty-hybrid/0009-chore-hybrid-snapshot-Claude-milestone-4-build-work.patch`

- The renderer config fields and enums used by the patch are present in int22's pinned `src/common/emulatorConfig.h`: `PresentMode::{Fifo,Mailbox,Immediate}`, `ShaderOptimizationType::{None,Size,Performance}`, `ConfigOptions::present_mode`, `shader_optimization_type`, and `vblank_frequency`.
- The bridge hunks are based on the output of patch 0007 (bridge preimage `5d8208f6`) and do not overlap the input relay changes.
- The build-script change reads `CMAKE_CXX_COMPILER` and `CMAKE_HOME_DIRECTORY` from the CMake cache, then uses the compiler's directory and source root. This is compatible with ordinary CMake cache entries; the script still assumes the configured compiler is clang-cl and retains its Visual Studio Build Tools environment path.
- The `used` attributes protect the thunk slot table and lazy resolver from linker dead-stripping.

Classification: **no int22 source adaptation identified; static review only**. Patch 0007/0009 have not been sequentially applied locally, and the Windows build script has not been executed against an int22 build directory.


### Patch 0010 — static ABI/lifecycle review

Original:
`Source/kyty-hybrid/0010-hybrid-ABI-1.3-a-closed-window-asks-the-host-to-exit.patch`

- Appends `request_exit` after the ABI 1.2 `publish_pad` callback and bumps the minor version to 1.3. Patch 0005's size-bounded copy into a zero-initialized callback struct preserves older host layouts; the new callback remains null for older hosts.
- The renderer-thread changes are based on patch 0009's bridge output (`e55a6dcd`); the API header and test-host preimages correspond to patch 0007's outputs.
- The window thread deliberately remains alive after `WindowRun()` returns until the host calls shutdown, avoiding teardown while game submissions may still be in flight.
- Lifecycle caveat: `request_exit` is invoked from the renderer thread. The host callback must request process exit asynchronously/non-blockingly; it must not synchronously call `ApiShutdown` from that same renderer thread, because shutdown joins the renderer thread. Confirm the real host callback follows this contract.
- If the callback is null, window close is intentionally ignored until the host invokes shutdown.

Classification: **no int22 source adaptation identified; static review only**. No cumulative apply, Windows build, or close-window runtime test has been performed.


### Patch 0011 — static Windows thread-priority review

Original:
`Source/kyty-hybrid/0011-perf-add-opt-in-draw-preparation-worker-priority.patch`

- int22's `src/common/threads.cpp` still defines the Windows-only `RaiseCurrentThreadPriorityLevel(int)` helper and the shared `PriorityLevelFromEnv()` parser in namespace `Common`; the new wrapper can call both from the same translation unit.
- The draw-preparation worker entry point remains in `src/graphics/host_gpu/renderer/drawPrep/drawPrep.cpp`, and the include/function placement is compatible with the existing namespace.
- The new setting defaults to 0, so no priority or EcoQoS change occurs unless `KYTY_DRAW_PREP_PRIORITY` is explicitly set.

Classification: **no int22 source adaptation identified; static review only**. Scheduling effects are not tested on the target hardware; keep disabled by default until measured.


### Patch 0012 — static watchdog review; diagnostic race to investigate

Original:
`Source/kyty-hybrid/0012-perf-watchdog-lock-free-updates-of-known-events-ASTR.patch`

- int22's `Event` record, `UpdateTimeline()` and `NoteEvent()` retain the expected structural anchors. Required `<cstdlib>` and `<cstring>` headers are already included.
- The new fast path is opt-in (`ASTROHYBRID_WATCHDOG_FAST_EVENTS=1`) and defaults off. It only changes watchdog diagnostic records, not GPU/game execution state.
- Code-review concern: the fast path checks cached event identity before acquiring the per-record `writing` flag. A concurrent delete/reuse can potentially occur between that check and the later flag acquisition; revalidate `kind` and the queue/ident/filter tuple after acquiring the flag, or otherwise prove the cache entry cannot be stale, before writing. Otherwise a stale cached publisher could overwrite a deletion in the diagnostic table. The locked delete path can also fail to record deletion if the flag is busy, incrementing overflow instead.
- This is not established as a game-state correctness bug because the table is diagnostic, but it can make watchdog output inaccurate. Keep disabled until the race is resolved or stress-tested.

Classification: **int22 source anchors appear compatible; static review only, with a concurrency concern**. No apply/build/stress test has been performed.


### Patch 0013 — static ABI 1.4 controller-output review

Original:
`Source/kyty-hybrid/0013-feat-hybrid-ABI-1.4-the-relay-applies-the-host-s-pad.patch`

- The patch appends `fetch_pad_output` after the ABI 1.3 `request_exit` callback and accepts callback tables at least `offsetof(KytyGpuHostCallbacks, fetch_pad_output)` bytes long. This preserves ABI 1.3 hosts; the zero-initialized, size-bounded copy leaves the new callback null for them.
- int22's `controller.cpp` confirms the assumed layouts: `PadVibrationParam` is 2 bytes, `PadLightBarParam` is 4 bytes, `PadTriggerEffectCommand` is 56 bytes, and `PadTriggerEffectParam` is 120 bytes with an 8-byte prefix before two commands. The bridge's buffers and offsets match those layouts.
- The bridge calls existing int22 APIs `PadSetVibration`, `PadSetLightBar`, `PadResetLightBar` and `PadSetTriggerEffect`. `<algorithm>` is added for `std::max`.
- Potential behaviour to verify: the relay only sends a trigger command when `trigger_set[trigger]` is nonzero and the command differs. Confirm the host callback represents reset/disabled trigger effects explicitly; otherwise a previously applied effect could remain active when the game clears it.
- Output is applied on the same 4 ms relay thread as input polling. This is serialized but shares controller work with PadReadState.

Classification: **int22 API/layout compatible by static inspection; no local sequential apply, Windows build, or physical DualSense rumble/lightbar/trigger test performed**.


### Patch 0014 — int22 hunk-context verification

File:
`Source/kyty-hybrid/0014-perf-diagnostics-log-descriptor-offset-reuse-by-bind.patch`

The fork's adapted patch was checked against the exact pinned int22 files via GitHub source retrieval:
- All 6 old-side hunk contexts in `descriptors.cpp` were found verbatim in int22 (the Git blob is `59722fb5...`; the patch's abbreviated index is stale, but the textual preimages match).
- The single `render.h` hunk matches int22's blob `36123623...`.
- The single `renderDraw.cpp` hunk matches int22's blob `55242091...`.
- The draw-offload call is graphics-only, so passing `true` for that path is consistent; the normal encode path derives graphics/compute from the Vulkan bind point.
- int22 already includes `<chrono>`, `<cstdio>`, and `fmt/format.h`, required by the added ten-second stdout report.

Classification: **all old-side hunk contexts match pinned int22; likely cleanly applicable, but no local `git apply --check`, compile, or runtime test**. Do not equate context matching with a successful build.


### Patch 0015 — adapted CP pass-attribution diagnostics

File:
`Source/kyty-hybrid/0015-perf-diagnostics-attribute-CP-draw-commit-to-render-.patch`

The int22 context check found one real mismatch in `cpGaps.h`: int22's `Scope` class has additional state fields and retains the comment `The innermost scope continues as 'cat'`. The patch hunk was narrowed to the stable tail of the class and now inserts `DrawCommitScope` before that existing comment, preserving int22's fields/comment. The hunk count was corrected to `-354,6 +391,26`.

A separate malformed count was found in the final `renderDraw.cpp` hunk (declared 11 old lines, actually 12); corrected to `-7986,12 +8023,27`.

Validation performed against pinned int22 source fetched by exact file/ref:
- All old-side hunk contexts now match in all five target files.
- All unified-diff old/new hunk counts parse and match the actual body counts (zero count errors).
- No local `git apply --check`, compile, or runtime test has been performed. The patch is diagnostic-only and gated by `KYTY_CP_PASS_STATS=1` together with `KYTY_CP_GAP_STATS=1`.

Patch correction commits:
`85a1bcaf6e9b1ece4fa70dc0441cbb11ecb3c3d8`
`492eb69bad5b9c5a2ffdf1065f7133d98b28ea3a`


### Patch 0016 — title-ID fallback for hybrid pipeline caches

File:
`Source/kyty-hybrid/0016-fix-hybrid-enable-persistent-graphics-caches-with-a-.patch`

- The patch's base blob ID `06173e4` matches pinned int22's `pipelineCache.cpp` blob `06173e4d...` exactly.
- Both old-side hunk contexts match at the expected source locations; declared hunk counts (12/28 and 7/7) are consistent.
- int22 already includes `<cstdlib>`, `<string_view>`, `<algorithm>` and the C++20 ranges facilities used by the fallback.
- The fallback is only used when loader metadata supplies no title ID. It accepts exactly `PPSA` plus five decimal digits and affects cache filenames only; the normal loader/title metadata and filesystem ownership remain untouched.
- RenderDoc cache seeding uses the same resolved file title ID, so normal and RenderDoc cache naming remain consistent.

Classification: **exact int22 base blob and hunk contexts verified; no adaptation identified**. No local `git apply --check`, build, or cache persistence runtime test has been performed.


### Patch 0017 — opt-in frame-rate limiter, hunk metadata corrected

File:
`Source/kyty-hybrid/0017-feat-add-opt-in-AstroHybrid-frame-rate-settings.patch`

- All old-side hunk contexts match the pinned int22 files in `performanceOverlay.cpp`, `videoOut.cpp`, `videoOut.h` and `window.cpp`.
- The limiter is opt-in via `ASTROHYBRID_FPS_LIMIT=30|60|120|unlimited`; unset means disabled. Ctrl+F2 cycles only when the setting was enabled at startup. The overlay and window title show the selected state.
- The present-thread code uses the existing int22 `now_ticks`, `frequency`, `sleep_until` and zero-argument `Flip()` path. On an Immediate present mode, enabling the limiter also selects the absolute presentation loop.
- Found and corrected two malformed unified-diff hunk counts: `videoOut.cpp` first addition hunk was 41 lines, not 45; `window.cpp` title hunk was 8 new lines, not 9. Fix commit: `07a55c0fa98833ed99277bbffcfcbb04ed584491`.
- A subsequent full hunk-count parse reports zero errors.

Classification: **int22 source contexts match; hunk metadata corrected; no local apply/build/runtime timing test**. Test cadence and queue behaviour before enabling on the target.


### Patch 0018 — extend frame limits and fixed-cadence pacing

File:
`Source/kyty-hybrid/0018-feat-hybrid-40-45-FPS-limits-fixed-cadence-pacing-fo.patch`

- The `videoOut.cpp` hunk is based on patch 0017's output blob (`bb13f46`); the bridge hunk is based on patch 0013's ABI 1.4 output (`be1b565d`). The sequence dependencies are consistent.
- Adds 40/45 FPS choices and updates the environment parser/labels; these remain opt-in through `ASTROHYBRID_FPS_LIMIT`.
- Fixed-cadence mode carries forward overshoots up to 1 ms; larger lateness restarts the interval, preventing catch-up bursts. `ASTROHYBRID_FPS_PACING=0` disables the carry-forward behaviour.
- Adds `KYTY_GPU_FULLSCREEN=1` to the hybrid renderer configuration. int22's `ConfigOptions` includes both `fullscreen_enabled` and `hide_cursor_enabled`.
- Found and fixed a malformed bridge hunk count: old side was 7 lines, not 6. Fix commit: `302b7fd5658c2643d7fd551ac558054da645eef7`.
- Re-parsing the full patch now reports zero hunk-count errors.

Classification: **patch dependency chain reviewed and hunk metadata corrected; no local cumulative apply/build or frame-pacing runtime test**.


### Patch 0019 — opt-in real-time game-step adjustment

File:
`Source/kyty-hybrid/0019-feat-hybrid-opt-in-real-time-game-step-ASTROHYBRID_G.patch`

- The patch is based on patch 0018's `videoOut.cpp` output blob (`67c673f`) and adds Windows-only frame-rate block validation/update logic to the existing flip path.
- `ASTROHYBRID_GAME_SPEED` is opt-in and defaults off. The candidate block is checked with `VirtualQuery`, committed/writable protection, region extent, a plausible 10–240 Hz rate, and the reciprocal dt relation before any write. `ASTROHYBRID_GAME_STEP_ADDR` overrides the game-specific address.
- The measured flip rate is EMA-smoothed, clamped to 20–120 Hz, and snaps to the selected limiter rate when within 4%. The FPS, dt and microseconds fields are updated together on each accepted flip.
- Found and corrected a malformed hunk count in the flip integration (7 old lines, not 6). Fix commit: `3e52e68ff203d3a011452be632871fe8a84e6d78`. Full patch hunk-count parse now reports zero errors.
- This is game-specific memory mutation. Keep disabled by default; confirm the address against the exact Astro Bot executable/build and test pause/loading/scene transitions before enabling. The writable-block check does not prove that the memory still belongs to the expected game object after startup.

Classification: **patch dependency and hunk metadata reviewed; no local apply, Windows build, or runtime validation**.


### Patch 0020 — expanded frame rates and game-speed percentage validation

File:
`Source/kyty-hybrid/0020-feat-hybrid-35-50-55-90-FPS-limits-game-speed-percen.patch`

- The videoOut hunk is based on patch 0019's output blob (`a4be81c`); the frame-limit arrays and GameStep structure extend that cumulative state.
- Adds 35/50/55/90 FPS choices and changes the GameStep EMA/snap thresholds. The FPS choices remain opt-in through `ASTROHYBRID_FPS_LIMIT`.
- Adds `ASTROHYBRID_GAME_SPEED_PERCENT` (25–150; default 100). A code-review bug was fixed: `strtod("nan")` can return NaN, and passing that through `std::clamp` would write NaN into the game's timing block. The patch now requires a parsed, finite, fully consumed value (trailing whitespace allowed); invalid input retains scale 1.0 and logs a warning.
- The parser guard also rejects whitespace-only values. The patch's C escape sequences were normalized to actual C escapes (`'\\t'`, `'\\0'`, `"\\n"` in the patch representation, one backslash in the resulting C++ source).
- The hunk count and diffstat were corrected after the added validation lines. Current parse: 0 hunk-count errors; 23 insertions / 12 deletions.

Fix commits:
`e5c81cac9c4752ce5c88b6340cf94480ba6ab72c`
`5d24e53d7af7dc2bdbfcfb60d637cccee6a13827`
`8d870b7b743d24af5af0dcb8c2513f4105d71c79`
`67416f3e31bdbef855bac3e01cf97af311ed7627`
`c99c8e2097fabe70aaedf265e69098f52af8310f`
`2bd64a932b0dd53e45e8c8ed3acab94b5d879445`

No local apply, Windows build, or game-speed runtime test has been performed. Keep game-speed control disabled unless the exact target executable's memory block is confirmed.


### Patch 0021 — overlay start modes and fixed window title

File:
`Source/kyty-hybrid/0021-feat-hybrid-ASTROHYBRID_WINDOW_TITLE-and-ASTROHYBRID.patch`

- Both source files' hunk contexts match the pinned int22 files; the base blobs correspond to the output of patch 0017 (`performanceOverlay.cpp` `3887dd1`, `window.cpp` `9e724a2`).
- `ASTROHYBRID_OVERLAY=fps|compact|full` selects the startup overlay mode. The mode is initialized once on first overlay query; F2/Shift+F2 continue to work, with Shift+F2 promoting FPS-only mode to compact details.
- `ASTROHYBRID_WINDOW_TITLE` replaces the diagnostic title when nonempty. `window.cpp` already includes `<cstdlib>`, so `std::getenv` needs no include adaptation.
- Corrected the window-title hunk count (7 old lines, not 6) and diffstat (41 insertions, 3 deletions across two files). The patch now parses with zero hunk-count errors.

Fix commits:
`2115f4656d24cb479aea2020f3c1b6748f0e91e4`
`d0ff976eef703c0d102c7af1908f3e2f56dee443`
`49d38c6f5738ea2bd12886bb846433fc4d3e5ce9`

No local cumulative apply, compile, or UI runtime test has been performed.


### Patch 0022 — publish native context for opt-in guest read faults

File:
`Source/kyty-hybrid/0022-feat-hybrid-opt-in-guest-load-fault-context-for-read.patch`

- The bridge hunk is based on patch 0018's output blob (`e68eb740`), so the dependency chain follows the ABI 1.4 relay and fullscreen changes.
- Pinned int22 provides all referenced APIs: `GuestLoad::Register` and `GuestLoad::FaultScope` in `common/guestLoad.h`; `ExceptionInfo::native_context` in `common/hostException.h`; `FaultCost::MapEnabled/SetFaultInstruction`; and `X64InstructionEmulator::DecodeGuestLoad/ApplyGuestLoad`.
- The handler scopes the native context only for read faults whose faulting instruction belongs to the main executable module. Other faults continue through the existing GPU fault handler without a published guest-load context.
- The switch `ASTROHYBRID_GUEST_LOAD_FAULTS` defaults off. Keep it off until the load emulator path is tested against the exact title build; a wrong context or unsupported instruction must be declined by GuestLoad's decoder.
- Corrected the bridge hunk count (7 old lines, not 6). Fix commit: `b7cb6a43c5cec36b3c913714032eb1689696f25a`. Full patch hunk-count parse reports zero errors.

Classification: **pinned int22 API compatibility verified statically; no local cumulative apply, Windows build, or read-fault runtime test**.


### Patch 0023 — opt-in pad motion relay (ABI 1.5)

File:
`Source/kyty-hybrid/0023-feat-hybrid-opt-in-relay-of-pad-motion-sensors-to-th.patch`

- API hunk is based on patch 0013's ABI 1.4 output (`a1e1c261`); bridge hunk is based on patch 0022's guest-load-fault output (`677582ba`).
- int22's `PadData` carries acceleration in G (the controller converts SDL acceleration by dividing by standard gravity) and angular velocity in rad/s. The patch multiplies acceleration by 9.80665 to publish m/s² and passes gyro values through unchanged, matching its ABI comment.
- The callback is appended after the ABI 1.4 table; the size-bounded zero-initialized copy keeps it null for older hosts. Motion relay remains opt-in.
- The environment test was tightened from a first-character check to exact `ASTROHYBRID_PAD_MOTION=1`, so values such as `10` do not enable it accidentally.
- Corrected the relay hunk count (7 old lines, not 6). Fix commits: `0bcbef20938ef9a2b92caf47497f2b34872acea4`, `6e0d5dc5426b62d10ffe070a23c6824108dfe1c3`. Current hunk-count parse reports zero errors.

Classification: **int22 data units and callback layout statically verified; no local apply/build or physical controller motion test**.


### Patch 0024 — writable-binding generation memo; invalidation coverage fixed

File:
`Source/kyty-hybrid/0024-feat-hybrid-opt-in-generation-fast-path-for-writable.patch`

- Both base blobs match pinned int22 exactly: `bufferCache.cpp` `ba770b9b...`, `bufferCache.h` `cdffa030...`. All 9 old-side hunk contexts in `bufferCache.cpp` match the pinned source verbatim.
- The memo is allocated only when `ASTROHYBRID_COMMIT_EPOCH_FASTPATH` is enabled and the existing written-sync-skip path is active. Default mode is off; modes 2/3 are verify/exit.
- Critical invalidation review: int22 has **five** `m_gpu_modified_ranges.Subtract` sites. The initial patch incremented `m_gpu_range_removals` at only three. Two removals were untracked: the CP `WriteData` path and `KYTY_WRITE_DATA_GPU_RELEASE`. Added increments at both sites so every subtraction invalidates memo records. All five removal sites are now covered.
- Added the missing hunks at the exact int22 contexts (WriteData and WriteDataBuffer); corrected malformed counts in the existing DownloadBufferMemory and header hunks; updated diffstat.
- Full unified-diff validation: zero hunk-count errors; 268 insertions; all old-side `bufferCache.cpp` contexts match the pinned base.

Fix commits:
`b6e7c158dd825719a549dd1ec0cdaff2242d8148`
`43c363b1132c014398bc6abecbd146ad4fcba7f2`
`d962b7ff5b9783934803b8e9b60a17e423af962f`

This is a high-risk cache fast path. Keep it off until a build and verify-mode stress run establish equivalence under CPU writes, readback, side-readback, image writeback and memory pressure. No local cumulative apply/build/runtime test has been performed.


### Patch 0025 — reuse clean read-memo proof for the commit-epoch mode

File:
`Source/kyty-hybrid/0025-feat-hybrid-carry-the-read-memo-s-cross-epoch-proof-.patch`

- The patch extends the new `WrittenEpochTotals` from patch 0024 with read cross-epoch hit/verify counters and includes them in the periodic summary.
- The `ObtainReadBindingMemo` hunk uses int22's existing `BindingMemo::settled` proof and `KYTY_BINDING_CROSS_SETTLED` live switch. The hunk context matches the pinned int22 source; the other two hunks intentionally target structures/functions introduced by patch 0024.
- Compile issue found and fixed: `Live::Switch::Get()` returns `int64_t`, while `m_written_epoch_mode` is `int`. The unqualified `std::max` could not deduce one template type; changed to `std::max<int64_t>(...)`.
- The cpp preimage index `44582ae` referred to the pre-correction output of patch 0024. Because patch 0024 now has two additional invalidation lines, that index was removed so patch 0025 applies by its exact hunk context instead of advertising a stale base blob. The header index still matches patch 0024's output.
- Corrected the read-memo hunk count (12 old lines, not 13). Current hunk-count parse: zero errors; 39 insertions / 11 deletions.

Fix commits:
`26c6099a94dc2e5b66d1e1f244477566ea235f87`
`0ffb15fb09da3aafb32f0f0588c673dc8b24de1d`
`7c62ff4340158afa5c49678412efa7a99b77e31c`
`3464b724280cbe1d120a61f030b1a9ca1407e567`

No local cumulative apply, compile, or runtime verify test has been performed. Keep the writable fast path disabled until patch 0024/0025 are built and verify-tested together.


### Patch 0026 — NVIDIA low-latency integration

File:
`Source/kyty-hybrid/0026-feat-hybrid-opt-in-NVIDIA-low-latency-mode-through-V.patch`

- Existing-file old-side contexts match pinned int22 in `videoOut.cpp`, `swapchain.cpp`, `vulkanWindow.cpp`, and `agc.cpp`. The two new `lowLatency.cpp/.h` files are included by the top-level CMake source glob for `graphics/presentation/window/*.cpp/.h`.
- Device creation checks both `VK_NV_low_latency2` and `VK_KHR_present_id`, queries the `presentId` feature, enables it, and loads all four device entry points before activating the module.
- The mode is opt-in: `ASTROHYBRID_LOW_LATENCY=1`; `measure` records markers/reports without driver sleep. I corrected `VkSwapchainLatencyCreateInfoNV::latencyModeEnable` to be true only for mode 1; measure mode must not enable the low-latency mode at swapchain creation. Fix commit: `3842a3d6aeae81e9532a7fdbdec38ce557cfc29f`.
- Found malformed hunk counts in the long `Swapchain::Present` and `submit_dcb` hunks; corrected to 35/45 and 4/6. Also corrected literal tabs inside the AgcTrace/LOGF string contexts back to escaped C++ `\\t` sequences, which is required for exact matching against int22. Hunk counts now parse with zero errors.
- Synchronization design to test: BeginPresent takes the module mutex and EndPresent releases it around vkQueuePresentKHR; the latter is called on every path from Swapchain::Present. CPU/GPU flip numbering uses separate counters; the header explicitly assumes one flip source per run. DCB accounting assumes normally one flip packet per submission.
- Remaining review items: semaphore cleanup on device teardown is not implemented; confirm no device recreation within one process. Test swapchain recreation, device loss, CPU vs GPU flip paths, measure vs mode 1, and driver timing reports. The sleep wait is bounded to 100 ms.

Fix commits:
`07a64e13453d3d4e26202c0e6398ed179b934955`
`7075ad13846b713df9415ff7b127facaf29ba0c6`
`3842a3d6aeae81e9532a7fdbdec38ce557cfc29f`

No local cumulative apply, Windows build, or NVIDIA runtime test has been performed.


### Patch 0027 — pass tracing and targeted guest-shader dumps

File:
`Source/kyty-hybrid/0027-feat-hybrid-pass-trace-and-targeted-shader-dump-diag.patch`

Sequential preimage verification:
- `descriptors.cpp`: patch 0014 was applied in-memory to the pinned int22 file; patch 0027's insertion context matched that exact output.
- `pipelineCache.cpp`: patch 0016 was applied in-memory to the pinned int22 file; all three patch 0027 contexts matched that output.
- `videoOut.cpp`: patch 0026 was applied in-memory to the pinned int22 file; both patch 0027 contexts matched that output.
- `descriptors.h` and `renderCompute.cpp` base blobs match pinned int22 exactly (`51e43a4c`, `027939e6`) and all old-side contexts match.
- Top-level CMake globs include the new `passTrace.h` automatically (no source-list edit needed).

Correctness fixes made during review:
- Fixed malformed source text in the image binding call and normalized C++ string escapes.
- Fixed a race in the lazy `g_state` initialization: one thread now claims the uninitialized state with CAS, publishes the deadline before the release-store, and other threads acquire-load the state.
- Corrected the flip window: the trigger flip starts tracing; the **next three** flips are traced, rather than counting the trigger flip and only capturing two frames.
- The targeted constant-buffer dump originally dereferenced `BufferSource::address` directly. That field is a guest virtual address, not guaranteed to be a readable host pointer. The dump now checks `HostMemoryQueryReadable`, limits reads to 24 dwords, and uses `memcpy` from a byte pointer to avoid unaligned access and skip unmapped ranges.
- Fixed new-file and existing-file hunk counts and updated the diffstat. Current patch parser: zero hunk-count errors; 211 insertions.

Fix commits:
`a40402da7b7ce90af8ddf31796349649e359ee0a`
`039ca7e189597f1683a7a2258873180267b1de76`
`572f669aa6d1ed35c4a9720ec053e4c0f724a193`
`3fbaa69f4715c288e1360602dd77b67f208794aa`
`7727cc6ece3e0681ecf2c91f0e8837252385476b`
`53df8548304244a9e73a31962a7d04c379db8085`

Classification: **sequential old-side contexts verified in-memory against the cumulative int22 patch outputs; no local Git apply, build, or runtime trace has been performed**. Use only with `ASTROHYBRID_PASS_TRACE` explicitly set; targeted CB reads are now guarded, but pass tracing remains intentionally expensive.


### Patch 0028 — DLSS game-pass replacement: blocked/superseded, not in active stack

Original:
`Source/kyty-hybrid/0028-feat-hybrid-opt-in-DLSS-Super-Resolution-for-the-gam.patch`

Do **not** apply this patch to int22:
- int22 already has `src/graphics/host_gpu/renderer/dlss.cpp` and `dlss.h` (pinned blobs `4102a957...` and `a6ab19d6...`) with a dynamic NGX loader, required-extension discovery, initialization, feature creation/evaluation, and shutdown. Patch 0028 tries to add new files at those exact paths with a different API and a second `Dlss` implementation.
- Patch 0028's own subject says `(blocked)`; its body documents the `VK_NVX_binary_import` address-window failure in this process. It is not a Linux-only patch, but the original approach is explicitly known not to work on this process layout.
- It adds a static NGX SDK link and hard-coded development paths. Its narrow-to-wide path construction is not a correct UTF-8 path conversion.
- Its game constant-buffer read directly dereferences `pixel.buffer_sources[0].address`, which is a guest address; patch 0027's guarded `HostMemoryQueryReadable` approach would be required even for a revived experiment.
- The int22 DLSS subsystem is not a drop-in replacement for this game-specific pass hook. A future attempt would need to adapt the hook to int22's existing dynamic `Dlss` API and independently solve the binary-import/address-window issue, not add duplicate files.

Classification: **blocked/superseded; excluded from active patch series**. Preserve the original patch for reference. Active series now excludes 0068 (Linux-only) and 0028 (blocked/duplicate), for 95 candidate patches. This is a deliberate exception to the Windows-only filter, not a claim that 0028 is Linux-specific.


### Patch 0029 — DLSS CUDA-window note: excluded with patch 0028

Original:
`Source/kyty-hybrid/0029-docs-hybrid-DLSS-needs-the-host-s-CUDA-address-windo.patch`

This is a documentation-only follow-up to patch 0028. It targets the `dlss.h` created by 0028 (preimage blob `31e311c7`), not int22's existing `dlss.h` (pinned blob `a6ab19d6...`). The comment references `ASTROHYBRID_CUDA_HOLE` and `ASTROHYBRID_DLSS_PROBE`, which are implemented only by the blocked 0028 code and are not present in int22's DLSS subsystem. Applying the comment to int22 would document controls that do not exist.

Classification: **dependent documentation for blocked patch 0028; excluded from active stack**. Preserve for reference. Active candidate count is now 94 (excluding 0068, 0028 and 0029).


### Patch 0030 — DLSS Frame Generation via Streamline: dependent on blocked DLSS branch

Original:
`Source/kyty-hybrid/0030-feat-hybrid-opt-in-DLSS-Frame-Generation-through-Str.patch`

Do **not** include in the active int22 series:
- Its `dlss.cpp` and `dlss.h` preimages are the files created/modified by blocked patch 0028 (`7cf7cdd4`, `62f20f52`), not int22's existing dynamic NGX implementation. It calls into the AstroHybrid game-specific DLSS SR state and pass hook introduced by 0028.
- It also changes the low-latency frame hooks from patch 0026 to delegate marker/sleep ownership to Streamline Reflex. That integration is coupled to the DLSS-G runtime and its Vulkan interposer; it is not an independent drop-in.
- The new camera capture and constant-buffer scanning paths directly dereference guest virtual addresses. If revived, these must use the guarded readable-range approach added in patch 0027.
- Streamline is optional at build/runtime, but when `ASTROHYBRID_DLSSG=1` is requested in a build without the SDK, the low-latency extension path is still suppressed; this needs a fallback decision before any future integration.
- The module has no explicit `slShutdown`/interposer unload or device-teardown cleanup in this patch; lifecycle/recreate testing would be required.

Classification: **dependent on blocked patch 0028; excluded from active stack**. Preserve for a separate Streamline investigation. Active candidate count is now 93 (excluding 0068, 0028, 0029 and 0030).


### Patch 0031 — frame-generation FPS overlay: dependent on patch 0030

Original:
`Source/kyty-hybrid/0031-feat-hybrid-overlay-shows-frames-on-screen-with-fram.patch`

This patch adds `FrameGen::ShownPerGameFrame()` to the new `frameGen.cpp/.h` and uses it in the performance overlay. Those FrameGen files are created only by excluded patch 0030, so this patch cannot be applied independently.

Additional review note: the header comment says the shown ratio returns to 1 when generation is paused/window unfocused, but the implementation only updates the EMA in `PresentEnd` and does not reset it on focus loss or inactivity. If revived, add a last-present timestamp and return 1 after an inactivity timeout (or query the runtime's active state).

Classification: **dependent on excluded patch 0030; excluded from active stack**. Active candidate count is now 92 (excluding 0068 and the DLSS/Streamline chain 0028–0031).


### Patch 0017 follow-up — restore unmarked lambda-closing lines

A second format audit found four lines in the `FrameLimitChoice` lambda with no unified-diff prefix (the closing loop/if, disabled return and lambda close). They had been silently omitted by the earlier count parser and would have left the source syntactically incomplete. Restored them as added lines and corrected the first hunk to `-830,6 +830,45`. Also corrected the window-title hunk to 5 old / 8 new lines. Current parse: zero hunk-count errors; 84 insertions / 4 deletions.

Fix commits:
`8f35b4b6ab3b91751572c1506412229fc913e7ff`
`5b7e8d87c5cfaf911a6944dd50941b3f86b00bcb`

### Patch 0032 — arbitrary integer FPS limit (10–240)

File:
`Source/kyty-hybrid/0032-feat-hybrid-ASTROHYBRID_FPS_LIMIT-accepts-any-value-.patch`

- Extends the existing frame limiter with a custom whole-number limit from 10 to 240 FPS. Existing named presets and Ctrl+F2 cycling remain unchanged; cycling from custom returns to the first preset (30 FPS).
- The initial preimage index was stale for this port, and the final PresentThread context omitted int22/AstroHybrid's existing `ready_flips ||` condition. Removed the stale index and rebased that context to preserve ready-flip pacing.
- In-memory sequential apply verification succeeded for the `videoOut.cpp` file from pinned int22 through patches 0017, 0018, 0019, 0020, 0026, and then 0032. All hunks matched in sequence.
- Hunk-count parse: zero errors; 24 insertions / 3 deletions.

Fix commit:
`ae7bba2a4c869b1e8c24328e7c7b92f68419fb24`

No local Git apply, Windows build, or runtime cadence test has been performed. Test custom rates (especially 10–20 and 200–240 FPS) against present mode and the game's own flip pacing.


### Patch 0033 — adaptive DLSS-G multiplier: dependent on patch 0030

Original:
`Source/kyty-hybrid/0033-feat-hybrid-adaptive-frame-generation-multiplier-for.patch`

This patch extends `FrameGen::State` and `ApplyOptions` in the files introduced by patch 0030. Since patch 0030 is excluded, patch 0033 has no base `frameGen.cpp/.h` and cannot be applied independently.

Additional algorithm note if revived: `wanted` is clamped to at least 1 generated frame, so the adaptive multiplier can never return to native 1x even when the game's measured FPS already exceeds the target. The comment says it chooses the smallest multiplier meeting the target; that should permit 0 generated frames and explicitly set Streamline mode off, or the documented behaviour must be changed. The target/max parser and hysteresis otherwise use bounded values (target 0–400, max 1–5, up after one half-second window, down after four).

Classification: **dependent on excluded patch 0030; excluded from active stack**. Active candidate count is now 91 (excluding 0068 and DLSS/Streamline chain 0028–0033).


### Patch 0034 — controller preference and host rumble

File:
`Source/kyty-hybrid/0034-Controller-pick-the-playing-pad-rumble-strength-for-.patch`

- Rebased the stop-pad context from the original `SDL_SetGamepadLED` to int22's `SetHostPadLED`; removed stale blob indexes. All three file patches apply in-memory to pinned int22: `controller.cpp`, `controller.h`, and `window.cpp`.
- Host rumble scaling now bypasses PS5 DualSense devices, and Switch floor detection uses explicit SDL gamepad-type comparisons rather than enum numeric ranges. The rumble floor does not turn a zero motor on.
- `ASTROHYBRID_PAD_PREFER=auto|ps|xbox|switch|generic`: explicit `auto` is parsed as mode 0; unset/invalid remains off. The `ps5` alias was removed because the family selection is PlayStation (PS3/PS4/PS5), not DualSense-only.
- int22 already has `ClaimPlayerOneIfSilent`. To avoid fighting the new preference policy, `SetButton` calls it only when the preference feature is off. When enabled, `PadPressed`/Connect use `FollowPad`.
- Added fallback after preferred-family disconnect: choose a remaining real pad (not `HOST_INPUT_CONTROLLER_ID`) if no pad of the preferred family remains. `PreferredPadConnected` also ignores the host-input pseudo-pad, so it cannot masquerade as a generic controller.
- Connected pads are logged even when preference mode is unset. Non-DualSense devices get the short selection buzz; DualSense is identified by the PS5 SDL type.
- Corrected hunk ranges after the int22-specific additions. Current patch parser: zero hunk-count errors; 185 insertions / 3 deletions.

Fix commits:
`c7b759304f712188fc69a48e0acc6a80598619a1`
`dcbd48bde898ed8cd237286d2153cf46008a372d`
`a2048b5cce701a9ed74f42caf7072b392befe216`
`a663972803e0b4fa09585f46580583ebdd028c05`
`9902a323d14595e3c8f9f47ae151b5a95afd4435`
`cee8ecf8f07c544f1beb28078a13ff242c1ddf4d`
`94b2698ad7c54ef32d68420a3c61046f42851dff`

No local Git apply, Windows build, or physical controller test has been performed. Test default assignment, `auto`, each family preference, preferred-pad disconnect/reconnect, keyboard player 1, DualSense passthrough, and Switch rumble floor.


### Patch 0035 — derive gyro rate from orientation for gyro-less pads

File:
`Source/kyty-hybrid/0035-Relay-angular-velocity-from-orientation-for-pads-wit.patch`

- Dependency chain: bridge file introduced by patch 0003; input relay added by 0007; motion callback/ABI 1.5 added by 0023. Patch 0035 is therefore applied after 0023, not directly to Kyty int22.
- int22 `Libs::Controller::PadData` (via `src/libs/padData.h`) contains orientation quaternion and angular velocity fields used by the relay. The relay's existing `publish_pad_motion` callback is opt-in via `ASTROHYBRID_PAD_MOTION=1`.
- Hardened quaternion handling: reject non-finite/near-zero norm, normalize valid quaternions, and invalidate the previous sample on bad input so a reset cannot produce a spurious angular-velocity spike.
- Replaced the small-angle approximation `2*d/dt` with the exact shortest-arc quaternion angle `2*atan2(|d|, |w|)` divided by elapsed time. The existing time window remains 0.5–100 ms; native gyro readings remain authoritative and are only synthesized when all three gyro components are exactly zero.
- Added `<cmath>` for finite checks, normalization, and angle calculation.
- Unified-diff audit: zero hunk-count errors; 41 insertions, 0 deletions. This validates patch formatting only; the cumulative bridge file has not yet been materialized with a real local `git apply`, and no build/runtime motion-hand test has been done.

Fix commits:
`4fe39317e420511a9a6846a22b4f471afbff993f`
`41c78aea1430fd9888103bb48fdde164a7086b24`

Test with `ASTROHYBRID_PAD_MOTION=1`: a gyro-less virtual/keyboard-emulated pad at rest, slow tilt, rapid tilt, orientation reset, invalid/disconnected sensor samples, and a physical gyro pad (must preserve native gyro values).


### Patch 0036 — Bluetooth DualSense speaker/haptics and transferring-save mount

File:
`Source/kyty-hybrid/0036-feat-hybrid-Bluetooth-DualSense-speaker-haptics-brid.patch`

- Rebased review against pinned int22 source. The three existing Kyty files changed by this patch (`dualSenseBluetooth.cpp`, `dualSenseHaptics.cpp`, `libSaveData.cpp`) all passed in-memory hunk application against the exact pinned int22 file contents.
- Bluetooth HID fallback was tightened: when SDL provides a controller address, a serial-less HID endpoint is no longer accepted merely because its serial is missing. It must match the address in its path. If SDL has no address, the fallback still requires a unique candidate. This avoids routing speaker/haptics to a different DualSense when multiple pads are paired.
- Fixed a save-mount status bug in the original patch: it previously returned status 1 even when mounting an existing save directory. A `created` flag now returns status 1 only for a newly-created save and 0 for an existing one.
- New-save bootstrap creates `sce_sys/blocks.bin` (256 blocks, within int22's 48–16384 bounds) and a zero-initialized `SaveDataParam`; on failure it removes the newly-created directory. The status distinction now matches `mount_save_data`'s status parameter.
- Bluetooth speaker/haptics are enabled by default for wireless DualSense; `ASTROHYBRID_DS_WIRELESS_SPEAKER=0` and `ASTROHYBRID_DS_WIRELESS_HAPTICS=0` disable them separately. Speaker routing/mute report changes and actual Bluetooth HID path selection remain hardware-sensitive and need testing.
- `ASTROHYBRID_RUMBLE_SCALE` also seeds Kyty's vibration intensity, clamped to 0–100; patch 0034's separate host-rumble scaling supports 0–200. Values above 100 therefore boost the non-DualSense host rumble path but do not boost DualSense audio haptics.
- Hunk parser: zero errors; 203 insertions / 17 deletions. The three Kyty source files above passed in-memory exact-context apply. The bridge-file portion depends on the accumulated hybrid patches 0003–0035, and the build-script portion depends on the earlier hybrid tooling patch; neither was independently applied to a materialized cumulative checkout here.

Fix commits:
`e0ffbed055f0305f86725a4506e07f501a641009`
`9b0f2efe5517537b1a25ce2c1f68e118141e27eb`
`18cd5215d7fd213e2defc845576d81adbfad9ff1`
`c943c4ad43d29549fb8600897ffc8b603c66d1bb`

Runtime tests required: existing vs newly-created save mount status and data persistence; single/multiple Bluetooth DualSense pairing; SDL serial/address unavailable; speaker route and headphone mute restore; wireless speaker/haptics toggles; wired DualSense and non-DualSense fallback; rumble scaling 0, 100, 150, 200.


### Patch 0037 — throttle non-DualSense audio-to-rumble fallback

File:
`Source/kyty-hybrid/0037-fix-hybrid-restore-automatic-DualSense-speaker-routi.patch`

- The original patch subject claimed to restore DualSense speaker routing, but the code actually changes the non-DualSense fallback branch in `DualSenseHaptics::Queue`: it derives rumble motor levels from audio haptics peaks and previously sent a 100 ms SDL rumble request on every queue call.
- Renamed the patch subject to describe its actual behaviour. It now remembers the last low/high motor levels and refreshes the 100 ms rumble request only when the levels change or the 16 ms keepalive expires; it sends a zero request when the last active signal stops.
- This reduces redundant SDL rumble calls while keeping a bounded refresh interval. The timer uses SDL3's millisecond tick counter; no wall-clock conversion is involved.
- Sequential in-memory application succeeded: pinned int22 `dualSenseHaptics.cpp` -> patch 0036 -> patch 0037. Patch 0037 matched both hunks. Hunk parser: zero errors; 19 insertions / 5 deletions.
- No build or controller runtime test yet. Test audio haptics on Xbox/Switch/Generic pads, sustained level, rapidly changing level, silence transition, and controller disconnect/reconnect. DualSense speaker routing itself is not changed by this patch.

Patch commit:
`c4714c0a13c6b9b4c11fcf29caba37b8e12830f4`


### Patch 0038 — keep the AVPlayer audio/video clock stable

File:
`Source/kyty-hybrid/0038-fix-avplayer-keep-a-stable-audio-video-clock.patch`

- The original change stops resetting the shared playback clock on every decoded audio buffer; otherwise audio callback delivery jitter continually shifts the video clock.
- Found and fixed a lifecycle edge case in the original patch: `StartImpl` calls `ResetNoLock(true)`, which intentionally retains `current_audio` and its output buffer. Therefore `!current_audio` is not a reliable signal for the first audio frame after a restart/seek.
- Added an explicit `audio_clock_anchored` flag. `StartImpl` resets it for every new playback/seek, and `Audio()` anchors the shared clock exactly once when the first decoded audio frame is delivered.
- Sequential logic validated against the pinned int22 `src/libs/avPlayer.cpp`: all four hunks matched exact context in order. Hunk parser: zero errors; 12 insertions / 3 deletions.
- No build or cinematic playback test yet. Test initial start, repeated audio callbacks, seek while playing, restart after stop, paused seek-frame delivery, loop boundary, and audio-only/video-only streams.

Fix commits:
`0c3ba284982034325c84d2e6a68f42380d2048e2`
`2649c38b5f6c336f1ce55d8dc7ede1181791bf5b`


### Patch 0039 — dynamically resolve optional GetProcessDefaultCpuSets

File:
`Source/kyty-hybrid/0039-fix-wine-resolve-optional-CPU-set-API-dynamically.patch`

- Windows-only compatibility fix; not Linux-specific and remains in scope.
- Replaces the direct import of `GetProcessDefaultCpuSets` with a cached `GetProcAddress` lookup from `kernel32.dll`. If the export is unavailable (older Windows/Wine/Proton), the helper returns an empty CPU-set list rather than requiring the import at process load.
- The function pointer typedef matches the Win32 signature: `BOOL (WINAPI*)(HANDLE, PULONG, ULONG, PULONG)`.
- Exact-context in-memory application succeeded against pinned int22 `src/common/cpuPlacement.cpp`; hunk parser: zero errors; 8 insertions / 2 deletions.
- Compatibility caveat: an empty result now means either no process-default CPU sets or the API is unavailable. The caller treats both as empty; on a runtime missing the export, detection of an external Process Lasso CPU-set rule is therefore unavailable. Verify that this does not cause the emulator to override an externally configured CPU-set policy. The direct `SetProcessDefaultCpuSets` calls remain in the file and must also be checked on the actual Wine/Windows versions being targeted.
- No build or Wine/Proton runtime test yet.

No patch-file rewrite was needed. Validation base:
`2f6ad0e0fbbafdec75d34a4d04e281ff835adfbe`


### Patch 0040 — ultrawide aspect recognition for DLSS Frame Generation

File:
`Source/kyty-hybrid/0040-feat-hybrid-accept-ultrawide-render-aspects-for-DLSS.patch`

Classification: **dependent on excluded patch 0030 (Streamline/DLSS Frame Generation integration); not part of the active int22 stack.**

Evidence:
- The patch edits `RenderExecutor::NoteFrameGenCamera` and calls `FrameGen::CameraWanted()` / `FrameGen::SetCamera()`.
- Pinned int22 `src/graphics/host_gpu/renderer/dlss.cpp` has no `NoteFrameGenCamera`, `FrameGen::CameraWanted`, or `FrameGen::SetCamera`. The target implementation is supplied by the excluded Frame Generation integration, not by int22.
- Applying only this aspect-ratio hunk to int22 would be impossible and inventing a replacement camera hook would amount to porting the excluded Frame Generation subsystem.

If patch 0030 is reconsidered later, also harden its proposed aspect check with `std::isfinite(m[0])`, `std::isfinite(m[5])`, and `std::isfinite(aspect)`: NaN comparisons against the 1.0–4.0 bounds are false and should not allow an invalid projection through. The current patch computes the ratio before validating `m[0]`; guard against zero/invalid values before relying on it.

No source changes or patch commit made for 0040. Pinned int22 source blob:
`4102a957740cc42f357292a50b0391c43c3e293e`.


### Patch 0041 — Windows hybrid builder paths containing spaces

File:
`Source/kyty-hybrid/0041-build-hybrid-handle-paths-with-spaces-in-build_kyty_.patch`

- This patch modifies the hybrid Windows build helper created by patch 0003 and updated by patch 0006/0036; it is not an upstream Kyty source file.
- The int22-era builder uses uppercase `LLVM`, not the original patch's lowercase `llvm`. Adapted the patch context to preserve `LLVM`.
- Ninja path tokenization now handles both quoted paths and unquoted Ninja-escaped spaces (`$ `), then unescapes `$:` and `$ `. The quoted/unquoted `-I` and `-imsvc` include forms are parsed; both include classes unescape spaces and colons. Link response-file `/OUT:`, `/IMPLIB:`, `/PDB:`, and `/DEF:` values are quoted.
- In-memory sequential apply succeeded on the generated builder: patch 0003 creates it, patch 0006 changes the source list/LLVM variable, patch 0036 adds the DualSense sources while retaining uppercase `LLVM`, and patch 0041 applies all three hunks. Locations in the cumulative file: 50, 74, 92.
- Hunk parser: zero errors; 9 insertions / 7 deletions. No Windows build was run. Verify with a build root and output directory containing spaces, plus paths with Ninja-escaped spaces and drive-letter colons.

Fix commits:
`37efa7273cb9defca8eda735a062d04cb8636078`
`e11412f7e07e61b9f264acf6d3ce17df81cdc8b5`
`ef2fc1475b9afe2164aca7bcd7562759d436a66e`
`41926f81f864286d5da52291dc2647f43b82125e`
`5ac11408e9032b9e5b0eefc181cf536fedfcdca2`
`03a87db997712f7d24b570f3eeceb4699fea7c26`


### Patch 0042 — Switch Bluetooth input/gyro stutter and HID stalls

File:
`Source/kyty-hybrid/0042-fix-controller-avoid-Switch-BT-gyro-stutter-and-in.patch`

- Reordered patch 0034's controller hunks and rebased their line offsets to the actual int22 layout first; its `SetDevices` hunk is earlier in the int22 file than the rumble helpers, despite the old patch's order.
- Preserved the hybrid host LED relay introduced by patch 0034: all new RGB-capability checks call `SetHostPadLED`, not SDL directly. Switch-type detection uses explicit SDL enum comparisons, not a numeric enum range.
- Preserved int22's additional `TriggerEffectIntensityPercent()` multiplier when moving trigger-effect construction out of the controller mutex; applied it in both `CycleSetting` and `SetTriggerEffect`.
- Controller changes: atomic active-controller id; snapshot vibration state under `m_mutex` then send HID outside it; build trigger effects under the lock and dispatch outside it; avoid the Switch Pro home-light command; skip LED operations on pads without RGB LED capability; rate-limit nonzero Switch rumble updates to one per 45 ms while keeping zero/stop immediate; coalesce unread sensor-only state updates into the latest ring entry.
- Input pump changes: factor cursor/focus handling into `FinishHostEvent`; add `HostInputDrainEvent` using `SDL_PeepEvents` rather than calling `SDL_WaitEventTimeout(..., 0)` for every high-rate sensor event; after each normal event, drain up to 1024 already-pumped events.
- Sequential in-memory application succeeded:
  - `controller.cpp`: int22 -> 0007 -> 0013 -> 0023 -> 0034 -> 0042 (all hunks matched).
  - `hostInput.cpp` and `hostInput.h`: int22 -> 0042 (all hunks matched).
  - `window.cpp`: int22 -> 0034 -> 0042 (all hunks matched).
- Hunk parser: zero errors; 208 insertions / 100 deletions. No build or physical controller runtime test yet.
- Risks/tests: verify SDL's RGB LED property on the bundled SDL3 version; Switch Pro Bluetooth gyro bursts and rumble/LED response latency; ensure zero rumble is immediate; verify multiple connected pads; verify sensor ring does not drop button/touch transitions; check window close/focus-loss and cursor hide while draining events. The 45 ms Switch rumble limiter is global, so simultaneous Switch controllers share the throttle; this is acceptable for the single-player target but is a multi-controller limitation.

Fix commits:
`e6cf7721890404bd82242545619e442feb6f2d8d`
`6683b7f11790b4d178788562d2d75b9f9a980213`
`6e662c4b7af05841d2ab82f607b0a60fe27e00bf`
`879642c0887b42d9ed26db59c5e6ae7edd4ffdd9`
`bd2b84aefcce9106ef5e3c5a98f8c1e0ba4e554d`
`8ad8ff912334b8acac9779d7722c1010ab85232a`


### Patch 0043 — VMA sparse/ordinary image system-memory fallback

File:
`Source/kyty-hybrid/0043-fix-vma-fall-back-to-system-memory-instead-of-exitin.patch`

- Both touched files apply exactly to pinned int22: `graphicContext.h` and `vma.cpp`. All 9 hunks match in-memory; hunk parser: zero errors; 125 insertions / 41 deletions.
- Preserved int22's newer `CreateImage` retry path, including `FlushImageGraveyard()` and `ImageDestroyWorkerEnabled()`. Broadened retries from only `eErrorOutOfDeviceMemory` to out-of-device-memory, out-of-host-memory, fragmented-pool, and fragmentation results. After clearing retained images/graveyard, ordinary images may fall back to any allowed memory type when `KYTY_IMAGE_SYSMEM_FALLBACK` is enabled. Final errors now print the Vulkan result and image dimensions/format.
- Sparse image binds now use the same memory-failure classification. Non-memory Vulkan errors still go through `RequireVulkanSuccess` (they are not silently treated as memory pressure). On memory failure, retained memory is released and allocation retried; then system-memory allocation is attempted if enabled. If no memory is available, the bind is marked failed and returns false.
- If the initial sparse bind fails, `CreateSparseImage` destroys the unbound native sparse image, clears its state, and returns false so the caller can create an ordinary image. If a later mip bind fails, the existing sparse image keeps its currently bound levels and no further bind is attempted.
- Added deterministic test injection: `KYTY_DEBUG_FAIL_SPARSE_ALLOC=N` and `KYTY_DEBUG_FAIL_IMAGE_ALLOC=N` fail the first N device-local allocations of the respective kind; fallback allocations with `requiredFlags=0` are not artificially failed.
- No build/runtime test yet. Test on a constrained VRAM budget and with both debug injection variables; verify initial sparse fallback, later mip bind failure, ordinary image fallback, out-of-host-memory and fragmentation paths, `KYTY_IMAGE_SYSMEM_FALLBACK=0`, and ensure non-memory Vulkan errors still fail loudly. System-memory images may have materially slower sampling, so this is a survivability fallback, not a performance improvement.

Fix commits:
`7f9293a743aa79b940c9ffcbbfa0bd86f89bfdac`
`5f343e0ba6b5dca02938bddaf498b0a836719dfe`
`8e0cf43720040042efed17ddbb98e91a2e9eb041`


### Patch 0044 — hold-to-tilt on gyro-less pads

File:
`Source/kyty-hybrid/0044-fix-controller-pad-right-stick-tilt-only-while-View-.patch`

- Default pad behaviour changes from press-to-toggle to hold-to-tilt: while the mapped View/Back GyroToggle button is held, the right stick emulates pitch/roll; release returns the right stick to camera control. `ASTROHYBRID_TILT_TOGGLE=1` restores the old pad toggle behaviour.
- Keyboard GyroToggle remains a toggle; only pad control handling changes.
- Added `Controller::SetGyroEmulation(id, enabled)`, with shared `GyroEmulationApplies` checks so physical gyro pads ignore emulation. `ToggleGyroEmulation` now uses the same eligibility check and `ApplyGyroEmulation` state transition.
- Adapted the `controller.h` context to preserve int22's extra `bool click = true` argument on `SetTouchPad`.
- Sequential in-memory application succeeded:
  - `controller.cpp`: int22 -> 0007 -> 0013 -> 0023 -> 0034 -> 0042 -> 0044.
  - `hostInput.cpp`: int22 -> 0042 -> 0044.
  - `controller.h`: int22 -> 0034 -> 0044.
- Hunk parser: zero errors; 52 insertions / 5 deletions. No build or gameplay test yet.
- Test physical gyro pad (must ignore emulation), gyro-less pad hold/release, focus loss while held, disconnect while held, keyboard toggle, and `ASTROHYBRID_TILT_TOGGLE=1`. Multiple pad mappings to the same GyroToggle control should also be tested to ensure one source releasing does not cancel another still-held source.

Fix commits:
`785a82a840dc94dd48f1af5ea7457b9ab99a228c`

## Continuation update — 2026-12-21

This section is newer than earlier patch notes and corrects any conflicting status above.

### Additional source-level sequential checks

The following high-coupling paths have been reconstructed against files fetched from pinned int22 commit `dd9f9901dbafc5419a8f8e98b8bda0eb80492b2c`:

- `src/hybrid/kytyGpuBridge.cpp` and `src/hybrid/kytyGpuApi.h`: sequential hunk-context application succeeded for the relevant portions of 0003, 0004, 0005, 0006, 0007, 0010, 0013, 0018, 0023 and 0035. Patch 0018's bridge hunk was adapted to int22's actual `Config::ConfigOptions` setup.
- `tests/hybrid/kytyGpuTestHost.c`: the generated file from 0005, the callback-table update in 0007, and the ABI 1.3 initializer update in 0010 were checked in sequence. The 0010 initializer must be based on the 0007 result, not the pre-0007 line.
- `src/graphics/presentation/videoOut.cpp`: 0017 applies to pinned int22, and 0018 applies after 0017. Patch 0017's other touched files (`performanceOverlay.cpp`, `videoOut.h`, `window.cpp`) also accepted its hunks.
- Patch 0034's changes to `src/graphics/presentation/window/window.cpp`, `src/libs/controller.cpp`, and `src/libs/controller.h` matched the pinned int22 files. Its additional `SetDevices()` change increments the pad connection generation when the active controller ID changes, so motion and output state can be reset on a player-one device switch.

These are source-level sequential hunk-context checks, not a complete local `git apply --check`/`git am` run on the pinned checkout. In particular, the remaining non-bridge files in 0005/0006 and the intervening patches still need complete cumulative verification. No full build or runtime test has been performed.

### Adaptation details to preserve

- **0005:** retain int22's existing host callback zero-initialization and size-bounded `memcpy`; preserve the final return in `EnvironmentSize()`. Patch 0013 later raises the minimum accepted host callback size to the ABI 1.3 boundary.
- **0007:** stop the relay before proxy shutdown; reset the relay-stop flag before starting a new relay; install the relay only after renderer initialization succeeds.
- **0010:** set the renderer shutdown request before stopping relay/proxy, reset it at the next graphics start, and retain the generated test-host callback initializer update after 0007.
- **0013:** apply rumble/lightbar/trigger output only while a pad is connected; re-fetch and reapply output when the active pad generation changes; send a mode-0 trigger command when the host clears a previously active trigger effect.
- **0018:** set fullscreen through int22's existing `Config::ConfigOptions` fields, with exact `KYTY_GPU_FULLSCREEN=1` matching.
- **0023/0035:** motion is opt-in via exact `ASTROHYBRID_PAD_MOTION=1`; quaternion-derived angular velocity is used only when raw gyro is zero and the previous orientation is invalidated across disconnects or pad-generation changes.
- **0034:** `m_connected_count` now advances on an active-device switch as well as a fresh connection. This is intentional so downstream motion/output state does not carry over from the previous controller.

### Workflow correction

Commit `6b3fa17a23de908b63f5cf7a316a433f2cf96548` was the earlier 95-patch workflow revision. It is superseded by workflow commits `a5564c186f65041bbb2ffed9d34b0162973c2e6f`, `f000c59e8e094a585a773c6e0ffa4a38557f1a2f` and `17f20c70458278dccc77da14b6fd9b1417fb9209`, which encode 92 candidate patches and verify the 0070/0072/0097 dispositions, including the guard/teardown folded into 0070. The workflow remains manual-only and has not been run.

### Immediate next work

The static review continuation has reached patch 0097. Source-level replays now cover the bridge chain through 0090, the frame-limit sequence through 0032, descriptor/draw-prep support, stream-buffer alignment, buffer-cache GC, and the VMA fallback path. The full 78-patch cumulative git-am/build validation is still outstanding. The current runtime has no source ZIP and cannot clone GitHub due network/DNS restrictions; use a real local or cloud checkout before the single cumulative build run. Do not trigger the manual workflow yet. Keep the disposition ledger accurate, then record the applied commit count/tree hash, a successful Windows build, and targeted runtime tests before claiming completion.


### Patch 0045 — right-stick tilt strength and DualSense speaker mute

File:
`Source/kyty-hybrid/0045-feat-hybrid-right-stick-tilt-strength-and-DualSense-.patch`

- Static sequence review: the bridge preimage `b8628fcd` is the output of patch 0036; the controller preimage `e99e2902` is the output of patch 0044. The two hunks therefore follow the documented patch chain.
- `ASTROHYBRID_TILT_STRENGTH` is read once, defaults to 100%, treats non-positive/invalid input as default, and clamps positive values to 25–200%. The controller translation unit already includes `<algorithm>` and `<cstdlib>`.
- `ASTROHYBRID_DS_SPEAKER=0` bypasses only speaker audio, leaving haptics routing intact. It reports the submitted audio duration in microseconds; the stored int22 artifact uses ceiling division and a 1-us minimum so short blocks are not reported as zero/shortened. This matches the duration-unit contract of `DualSenseHaptics::Queue`.
- No additional int22 source adaptation identified. The fork artifact differs from the pinned original only in the speaker-duration rounding expression (floor -> ceiling).
- Static review only: no cumulative local `git apply --check`/`git am`, Windows build, or controller runtime test has been performed. Test 25/100/200% tilt, invalid/out-of-range values, speaker mute over wired and Bluetooth connections, and confirm haptics remain active.
- This isolated review does not close the earlier outstanding full-file/cumulative checks for patches 0003–0012.



### Patch 0046 — pass the launcher's Vulkan adapter selection

File:
`Source/kyty-hybrid/0046-feat-hybrid-select-the-Vulkan-adapter-from-KYTY_GPU_.patch`

- Fork artifact is byte-for-byte identical to the immutable AstroHybrid v1.2.33 patch.
- The bridge hunk's preimage `37408439` is patch 0045's output, so its sequential context is consistent.
- int22 already defines `ConfigOptions::gpu_index` as `int32_t` defaulting to `-1`; `Config::Load` copies the complete options struct. `Config::GetGpuIndex()` is consumed by `VulkanFindPhysicalDevice`, which selects the requested enumerated device and logs/keeps automatic selection when the index is unavailable.
- The bridge translation unit already includes `<cstdlib>`; `getenv`/`strtol` require no new include. No int22 source adaptation identified.
- Static compatibility review only. No cumulative local apply/build or launcher runtime test. Verify unset/empty, valid index, negative/malformed input, out-of-range index, and a selected device that fails Vulkan capability checks.



### Patch 0047 — select the Vulkan device by launcher-provided name

File:
`Source/kyty-hybrid/0047-feat-hybrid-pick-the-graphics-card-the-launcher-name.patch`

- Fork artifact is byte-for-byte identical to the immutable AstroHybrid v1.2.33 patch.
- The insertion point matches int22's `VulkanFindPhysicalDevice` index-selection block. int22 already includes `<algorithm>`, `<cctype>`, `<cstdio>`, `<cstdlib>`, `<string>` and `<vector>`, so the new case-insensitive substring matching needs no include adaptation.
- Explicit `KYTY_GPU_INDEX` takes precedence. Otherwise, `ANYPS5_GPU` filters Vulkan devices by case-insensitive name substring; multiple matches remain candidates for Kyty's existing ranking, and no match leaves automatic selection intact with a diagnostic.
- The patch's blob preimage `21165e69` differs from the pristine int22 file blob `94faf05c`, although the insertion context matches the inspected int22 source. This still needs cumulative apply verification; do not treat the matching context as a successful apply.
- The inspected Avalonia launcher files do not contain an `ANYPS5_GPU` assignment. The environment handoff from the actual launcher/host to the Kyty process therefore remains unverified and must be checked before claiming the picker works end to end.
- Static review only: no local cumulative apply, Windows build, or GPU-selection runtime test.



### Patch 0048 — retry failed buffer allocations in host/system memory

File:
`Source/kyty-hybrid/0048-fix-vram-place-a-buffer-that-does-not-fit-video-memo.patch`

- Fork artifact is byte-for-byte identical to the immutable AstroHybrid v1.2.33 patch.
- The int22 `streamBuffer.cpp` already includes `<atomic>` and `<cstdlib>`; the patch's debug counter and `strtoll` need no include changes. The constructor's allocation/retry context is present.
- The fallback preserves the initial allocation attempt, releases retained memory, retries without the within-budget restriction, then tries `VMA_MEMORY_USAGE_AUTO_PREFER_HOST` with no required memory-property flags and host-coherent preference. It clears an explicit dedicated-allocation request for the final host-memory attempt. The original fatal check remains if all attempts fail.
- `KYTY_DEBUG_FAIL_BUFFER_ALLOC=N` injects failures only for non-host-preferred attempts, so it exercises the video-memory retry/fallback path without forcing the final host attempt to fail.
- The patch's blob preimage `27b15abb` differs from the pristine int22 file blob `f08e36b8`; the visible hunk context matches, but cumulative application still needs verification.
- Static review only: no local `git apply --check`/`git am`, Windows build, or constrained-VRAM runtime test. Test BDA buffers, host-cached buffers, `KYTY_HOST_BUFFER_MB` interaction, injected failures, and confirm system-memory placement is logged and functional.



### Patch 0049 — launcher-controlled adaptive-trigger strength

File:
`Source/kyty-hybrid/0049-feat-controller-adaptive-trigger-strength-from-ASTRO.patch`

- Fork artifact is byte-for-byte identical to the immutable AstroHybrid v1.2.33 patch.
- The controller hunk's preimage `ee068423` is patch 0045's output; patches 0046–0048 do not touch `controller.cpp`, so the sequential file dependency is consistent.
- int22 already includes `<algorithm>`/`<cstdlib>`, and `GetSettingScale(TriggerEffectIntensity)` feeds `SendTriggerEffect`. The new 0–100% multiplier therefore scales both resistance and vibration while retaining the existing in-game intensity cycle.
- int22 also has `KYTY_TRIGGER_EFFECT_INTENSITY`; the two environment multipliers compose multiplicatively. A malformed non-empty `ASTROHYBRID_TRIGGER_STRENGTH` currently parses as zero (triggers off), whereas unset/empty defaults to 100. Supply a numeric value; consider hardening malformed-input handling if launcher values are not guaranteed numeric.
- No int22 source adaptation identified. Static review only; no cumulative local apply/build or physical DualSense test. Verify 0/50/100%, hotkey cycling, and interaction with `KYTY_TRIGGER_EFFECT_INTENSITY`.



### Patch 0050 — AMD FSR SDK upscaler (int22 semantic adaptation required)

File:
`Source/kyty-hybrid/0050-feat-upscale-AMD-FSR-through-the-AMD-FSR-SDK-2.4-run.patch`

- Fork artifact is byte-for-byte identical to the immutable AstroHybrid v1.2.33 patch.
- **Do not apply this patch mechanically.** Its expected preimages for `dlss.cpp`, `dlss.h`, `render.h`, `renderDraw.cpp` and `CMakeLists.txt` differ from the pinned int22 files.
- More importantly, its renderer integration targets the older `RenderExecutor::TryDlssUpscale` / `NoteDlssTargets` / `PreparedBindings` architecture. Those hooks are absent in int22. int22 instead routes libPsml's `Pssr::Request` through `RenderExecutor::ProcessPssr` in `renderPssr.cpp`; DLSS is a separate NGX backend using `Dlss::Accepts/Choose/CreateFeature/Evaluate` and `Dlss::Inputs`.
- The patch's CMake insertion point after `KYTY_NGX_SDK_DIR` is also absent: int22 loads NGX dynamically and does not use that SDK build option.
- Correct adaptation direction: implement FSR as another backend for the int22 PSSR request path, using its validated descriptors/resources and preserving the existing DLSS-first policy, PSSR linear fallback, command-buffer barriers and deferred feature/resource lifetime. Add the optional FFX SDK include path at an appropriate int22 CMake location. Do not transplant the old `TryFsrUpscale` hook into `renderDraw.cpp`.
- This remains an in-scope Windows patch requiring a semantic rewrite, **not an additional deferred/excluded disposition**. No source changes or apply tests have been made yet. Validate SDK 2.4 headers/runtime compatibility and test on supported AMD hardware before enabling it by default.



### Patches 0051–0052 — upscale context lifetime follow-ups

Files:
- `Source/kyty-hybrid/0051-fix-upscale-one-FSR-context-per-output-size-destroye.patch`
- `Source/kyty-hybrid/0052-fix-upscale-one-DLSS-feature-per-output-size-release.patch`

Both fork artifacts are byte-for-byte identical to the immutable v1.2.33 originals.

- **0051 depends on the FSR backend from 0050** and must be folded into the int22 PSSR adaptation, not applied to the old `fsr.inc` hook. Its key requirements are separate temporal contexts per output size, bounded LRU retention, per-context frame/reset history, and deferred destruction only after the command buffer has completed. int22's `CommandScheduler::DeferOperation` provides the appropriate lifetime mechanism.
- **0052 targets the obsolete `RenderExecutor::TryDlssUpscale` implementation** and cannot be applied to int22's `dlss.cpp`. int22 already defers replaced NGX feature release through `CommandScheduler::DeferOperation` in `renderPssr.cpp`, so the use-after-free protection is already present. It still keeps one feature per PSSR request context rather than retaining a separate feature per output size. If that repeated recreation is confirmed in int22, adapt the output-size/LRU policy in `PssrState::Upscale`, keyed by both request context and output dimensions.
- Neither patch has been applied or tested. Keep 0051 coupled to the 0050 FSR redesign; treat 0052's lifetime fix as already covered by int22 but its output-size caching as an adaptation question, not as a mechanical cherry-pick.



### Patch 0053 — evict clean, unused cached images on buffer-allocation pressure

File:
`Source/kyty-hybrid/0053-fix-vram-evict-unused-cached-images-when-a-buffer-do.patch`

- Fork artifact is byte-for-byte identical to the immutable v1.2.33 original.
- The `GraphicContext.h` preimage `1f042b33` follows patch 0043's output. The `streamBuffer.cpp` preimage `72f43b4a` follows patch 0048's output; 0053 must be applied after both.
- int22's `TextureCache` uses `TrackingSpinLock`, and `RetireUnusedImages` is designed to run while that lock is held. The new `try_lock` rejects same-thread recursion and contention without waiting, then retires only images that `IdleRetirable` deems safe: unmodified by the GPU, not bound/target/presentation/bindless-pinned, and unused for the requested age.
- The callback is installed by `TextureCache` construction and cleared at destruction. The pressure path retries video-memory allocation after clean-image eviction, before removing the budget restriction or using the patch-0048 host-memory fallback.
- The debug delay `KYTY_DEBUG_FAIL_BUFFER_ALLOC_AFTER` counts non-host-preferred allocation attempts, not strictly successful buffers; it is a test aid, not production behavior.
- No int22 semantic conflict identified in the reviewed paths. Some blob preimages still require cumulative verification; no local apply/build or runtime test has been performed. Test allocation while the cache lock is already held, contention from another thread, image age/eligibility, deferred destruction, and interaction with patches 0048/0058.



### Patch 0054 — learn and remove a controller gyro zero-rate bias

File:
`Source/kyty-hybrid/0054-fix-controller-remove-the-gyro-zero-rate-offset-lear.patch`

- The controller hunk follows patch 0049's output (`57d6f099`); int22's controller translation unit already has the required standard headers.
- **Found and corrected a logic bug in the original patch:** it classified a gyro as stationary when readings were merely stable relative to the first sample. A constant rotation (for example 5 deg/s) is also stable and would therefore be learned and subtracted as a zero-rate offset.
- The adapted `gyroBias.h` now requires every gyro axis to be within `GYRO_SPREAD` of zero as well as stable relative to the window's first sample and gravity. A steady rotation above the threshold can no longer be learned as bias. The stored patch artifact's new-file hunk count and blob ID were updated.
- Bias state is reset on active-controller changes; the filter uses smoothed acceleration and a one-second still window, then subtracts the learned offset before Mahony correction.
- No local cumulative apply/build or physical-controller test yet. Test a stationary Switch Pro Controller with known offset, a deliberate steady yaw rotation above 1 deg/s (must not calibrate), slow movement below the documented threshold, sensor gaps, and controller disconnect/reconnect.



### Patch 0055 — AMD FSR frame generation

File:
`Source/kyty-hybrid/0055-feat-framegen-AMD-FSR-frame-generation-through-the-A.patch`

- Fork artifact is byte-for-byte identical to the immutable v1.2.33 original.
- **Major int22 adaptation required; do not apply mechanically.** This 1,700+ line feature depends on the FSR backend/build integration from 0050–0051 and the older renderer hooks in `dlss.cpp`, `frameGen.cpp`, `renderDraw.cpp`, and `render.h`. int22's DLSS/PSSR path is structurally different: its PSSR request is processed in `renderPssr.cpp`, and the old `TryDlssUpscale`/prepared-binding hooks are absent.
- It also replaces the swapchain's creation, image enumeration, acquire and present paths with FFX frame-interpolation swapchain calls; int22's `swapchain.cpp` has a different presentation/acquire/present implementation and needs a semantic review, not just refreshed line numbers.
- The intended architecture is to keep frame generation separate from the FSR upscaler, but share the FFX runtime loader/device context and use int22's PSSR request for depth/motion inputs. Preserve int22's queue mutex, submission/present ordering, command-scheduler lifetimes, low-latency behavior, and existing swapchain recovery paths. The extra three graphics-family queues and additional VRAM reserve need capability and budget checks.
- Patch 0055's CMake and renderer hunks depend on the 0050/0052 outputs; its Vulkan-window hunk follows patch 0047's output. No source changes or apply tests have been made. This remains an in-scope feature port, not an exclusion/defer decision.



### Patch 0056 — fallback window icon

File:
`Source/kyty-hybrid/0056-fix-window-fall-back-to-ASTROHYBRID_WINDOW_ICON-or-a.patch`

- Fork artifact is byte-for-byte identical to the immutable v1.2.33 original.
- The `WindowContext::UpdateIcon` insertion context matches int22. Its translation unit already includes `<cstdlib>` and `<filesystem>`; no include or API adaptation is needed.
- If the system-content icon is unavailable, the patch tries `ASTROHYBRID_WINDOW_ICON` first, then `app0/sce_sys/icon0.png`. It only replaces the icon when PNG loading produced a valid surface.
- The patch blob preimage differs from the pristine int22 file, so the exact cumulative apply still needs checking. No local apply/build or runtime test; verify custom absolute/relative paths, missing/invalid PNGs, and the app0 fallback.



### Patch 0057 — pipeline-list title ID and app0 executable fallback

File:
`Source/kyty-hybrid/0057-fix-pipeline-support-ASTROHYBRID_CACHE_TITLE_ID-KYTY.patch`

- Adapted to the actual int22 pipeline-cache layout after patches 0016 and 0027. The original blob/line context was from a different, shorter pipeline-cache revision; the new patch uses minimal hunks at the post-0027 offsets.
- Uses `PipelineCacheFileTitleId()` for pipeline-list selection and shader-preparation gating. That helper is introduced by patch 0016 and validates the `ASTROHYBRID_CACHE_TITLE_ID` override.
- Adds `app0/eboot.bin` only when `PipelineListExecutable()` returns an empty path.
- **Removed a regression in the original hunk:** it made title-ID equality mandatory even with `KYTY_PIPELINE_LIST_CROSS=1`. int22 already implements cross-version/SKU best-effort loading with shader hashes as the safety check; that existing behavior is preserved unchanged.
- The adapted patch has no blob-index line because its exact postimage blob ID was not reconstructed. Hunk contexts and line offsets were checked against the source plus the known 0016/0027 insertions, but no local `git apply --check`, build, or shader-preparation run has been performed.



### Patch 0058 — pressure eviction before image/sparse-memory fallback

File:
`Source/kyty-hybrid/0058-fix-vram-evict-unused-cached-images-before-spilling-.patch`

- Adapted to int22's actual `GraphicContext::BindSparseImageLevels` and `CreateImage` allocation paths. The original hunk expected a different `vma.cpp` revision and did not match the current direct `vmaAllocateMemory` sparse path.
- The adapted sparse path retries after `ReleaseRetainedMemory()`, then invokes the patch-0053 cache-pressure callback, releases retained images/flushes the image graveyard, and retries before the fatal check.
- The regular image path invokes the same callback after the existing native-image-pool/destroy-worker retries and before `KYTY_IMAGE_SYSMEM_FALLBACK`. Its estimate has a 64-MiB floor and includes extent, depth, layers and sample count.
- This requires patch 0053's `GraphicContext::relieve_memory_pressure`. The callback may return zero while the cache lock is held; in that case the allocator safely continues to its existing fallback. The callback's byte count is an estimate of retired cache images, so confirm deferred image destruction actually releases memory before the immediate retry.
- Static adaptation only: no local cumulative apply/build or constrained-VRAM test. Test sparse mip binding, ordinary images, lock-held and lock-free callback paths, image-destroy-worker interaction, and system-memory fallback.



### Patch 0059 — SPIR-V uniform-buffer-standard-layout validation

File:
`Source/kyty-hybrid/0059-fix-shader-enable-uniformBufferStandardLayout-in-spi.patch`

- **Already implemented in the pinned int22 baseline; no source change is required.**
- `pipelineCache.cpp` already includes `SpirvEmitter.h` and `ValidateShaderSpirv` already calls `SetUniformBufferStandardLayout(GetHostBufferRobustness().uniform_dword_loads_return_zero)`.
- `vulkanCommon.cpp` already includes `SpirvEmitter.h` and `ShrinkFunctionArrays` already validates the rewritten module with the same option.
- Applying the patch as written would duplicate existing code and its recorded preimage is not the current int22 state. Treat 0059 as functionally satisfied/already present and skip it in the sequential apply list; count it as applied in the disposition ledger. No build was run.



### Patch 0060 — keep the window hidden during pipeline-list preparation

File:
`Source/kyty-hybrid/0060-fix-window-keep-SDL-window-hidden-during-KYTY_PIPELI.patch`

- The `WindowCreate` insertion context matches int22; patch 0056's icon fallback is later in the file and does not disturb this hunk. The window translation unit already has the required C runtime declarations.
- The window is hidden and fullscreen is cleared only while `KYTY_PIPELINE_LIST_PREPARE` is numerically nonzero. `RunListPrepare()` waits for shader/pipeline/compute/ray-tracing work, saves caches, then terminates the process, so the hidden window is intentional.
- Hardened the original condition: it used “non-empty and not exactly 0”, which hid the window for invalid text even though `EnvU64` would not start preparation. It now uses `strtoull`, matching int22's numeric environment parsing.
- No local apply/build or launcher test. Verify preparation hides the window, normal launch remains visible, and invalid/empty/zero values do not hide it.



### Patch 0061 — VRAM allocation cooldown and absurd-draw guard

File:
`Source/kyty-hybrid/0061-fix-stability-add-250ms-VRAM-allocation-cooldown-and.patch`

- Static review only; **do not apply as written**. Its `vma.cpp` hunk expects the original 0058 output, while 0058 has been adapted to int22's direct sparse-allocation path. Its `renderDraw.cpp` preimage is also from a different renderer revision; int22's draw paths have `PassCensus::Drop` handling that should be preserved.
- The 250-ms cooldown is enabled whenever `KYTY_IMAGE_SYSMEM_FALLBACK` is enabled (default on). After an allocation spills to host memory, subsequent allocations at least as large as the smallest failed request prefer host-visible memory during the cooldown. This avoids repeated driver/eviction attempts but can temporarily move many later images to system memory if the triggering request was small; measure frame times and memory placement.
- The absurd-draw guard rejects direct draws with `count * instance_count >= 2^30`. The 64-bit multiplication is safe for two uint32 inputs. It does not cover indirect draws; preserve the existing `PassCensus` reason when adapting the early returns. Extremely large but legitimate direct draws would be dropped, so test representative workloads.
- `vma.cpp` already includes the required atomic/chrono/algorithm headers. The adaptation must integrate the cooldown with the patch-0058 retry/fallback sequence and the FSR-related VMA changes still pending from 0055. No source changes, local apply, build, or runtime test have been made.



### Patch 0062 — non-fatal Vulkan results in the system-overlay callback

File:
`Source/kyty-hybrid/0062-fix-overlay-log-vkresult-and-ignore-non-fatal-results.patch`

- The `CheckVulkanResult` insertion context matches int22. `systemOverlay.cpp` already includes the logging, fmt and Vulkan-Hpp declarations needed; no include/API adaptation identified.
- Non-negative `VkResult` values (including `VK_SUBOPTIMAL_KHR`) now return normally. Negative results are logged with both Vulkan-Hpp's symbolic name and the numeric code; `VK_ERROR_OUT_OF_DATE_KHR` is logged but not treated as fatal in this ImGui callback. Other errors remain fatal.
- Static review only; no local apply/build or overlay resize/device-loss test. Verify out-of-date is handled by the main swapchain path and that genuine errors still reach the fatal check.



### Patch 0063 — F6 fixed 60-Hz game-step toggle

File:
`Source/kyty-hybrid/0063-feat-physics-add-f6-live-60hz-fixed-physics-step-toggle.patch`

- Depends on the earlier frame-rate/game-step patches (0017–0020 and 0032); its `videoOut.cpp` hunk is not applicable to pristine int22. The window hotkey hunk is independent of patches 0056/0060.
- The toggle overrides the game's per-frame `fps`, `dt` and integer microseconds values to 60 Hz; it is not an independent physics thread. It only takes effect after the game-step EMA/address has initialized and only when `ASTROHYBRID_GAME_SPEED=1` enables the underlying writer.
- Hardened the hotkey: F6 is Windows-only and now reports that the environment opt-in is required instead of logging “ON” while the game-step writer is disabled. This avoids swallowing F6 on non-Windows builds and avoids a misleading toggle state.
- The fixed step intentionally overrides any configured game-speed percentage while active. Test at sub-60 rendering rates, toggle off/on, invalid/missing env values, and verify that the game's real-time step resumes when disabled. No local cumulative apply/build or runtime test yet.



### Patch 0064 — 30-Hz minimum game-step rate

File:
`Source/kyty-hybrid/0064-fix-physics-clamp-min-game-step-rate-to-30hz.patch`

- Depends on the earlier `UpdateGameStep` implementation (0017–0020/0032); its source hunk follows patch 0063's `videoOut.cpp` state.
- Corrected the original clamp order. Clamping to 30 Hz *before* dividing by `step.scale` still allowed an effective 20-Hz step at the maximum 150% slowdown, contradicting the stated 1/30-s maximum delta. The adapted expression now applies a final 30-Hz floor after speed scaling while retaining the existing 120-Hz pre-scale ceiling.
- `std::max` is available through the existing `<algorithm>` include. No other API changes.
- Static only; no local apply/build or gameplay test. Verify 20–28 FPS input, speed scales 25/100/150%, and interaction with the F6 fixed-step override.



### Patch 0065 — emergency stale GPU-target eviction and strict system-memory fallback

File:
`Source/kyty-hybrid/0065-fix-vram-evict-stale-GPU-modified-targets-on-OOM-and.patch`

- **Do not apply as written.** It depends on patch 0053's pressure callback and changes the same cache/allocator paths as 0058/0061; its VMA hunk expects a different `CreateImage` revision and a `memory_failure` helper not yet integrated into the int22 adaptation.
- The strict final fallback is reasonable: if host-preferred allocation still fails, clear the device-local preference (`preferredFlags = 0`) and retry. This should be retained when rebasing onto the adapted 0058/0061 allocator path.
- The stale-GPU eviction is a data-integrity tradeoff: GPU-modified images may be the only copy of rendered data, and 600 unused frames do not prove they will never be sampled again. The original hunk also drops int22's `!image.bindless_pinned` eligibility guard, which must be preserved.
- Safe adaptation plan: keep stale-GPU eviction disabled by default and gate it behind an explicit `KYTY_VRAM_EVICT_STALE_GPU=1` opt-in; preserve the bindless-pinned, depth, bound, active-target and presentation exclusions; only run it after clean eviction is insufficient. Prefer the strict system-memory retry before accepting loss of stale GPU contents.
- No source changes or tests yet. Validate later-use of stale render/storage images, bindless references, depth/stencil associations, and OOM behavior with the opt-in both off and on.



### Patch 0066 — make VK_EXT_image_view_min_lod optional

File:
`Source/kyty-hybrid/0066-fix-vulkan-make-VK_EXT_image_view_min_lod-optional-f.patch`

- The `graphicContext.h` hunk follows patch 0053's output; the `vulkanWindow.cpp` hunk follows patch 0047's output. Both dependencies are consistent with the patch sequence.
- int22 currently requires `VK_EXT_image_view_min_lod`, chains its feature struct unconditionally, and attaches `VkImageViewMinLodCreateInfoEXT` whenever a view has nonzero minLod. The patch makes the extension optional, queries/enables the feature only when supported, records `image_view_min_lod_enabled`, and omits the pNext struct on unsupported GPUs.
- The feature chain also explicitly preserves `depth_clip_control` as the head of the device-create pNext chain. No semantic conflict identified; this is a compatibility fallback (views use minLod 0 when unsupported).
- Static review only; no local apply/build or Intel Arc/older-GPU runtime test. Verify device creation both with and without the extension and ensure nonzero minLod views safely fall back.



### Patch 0067 — VBS/Hyper-V write-tracking diagnostic

File:
`Source/kyty-hybrid/0067-docs-log-mention-VBS-Hyper-V-hypervisor-overhead-in-.patch`

- Adapted the insertion to int22's current `AdvanceFrame` slow-level transition; the original surrounding log text had changed. It remains Windows-only and prints only when the slow-tracking level changes to 1 or higher.
- Kept the hint conditional: the program does not query VBS status itself; it tells the user to check `Win32_DeviceGuard.VirtualizationBasedSecurityStatus=2`.
- Hardened the original advice. The optional `bcdedit /set hypervisorlaunchtype off` test now explicitly warns that it disables Hyper-V-dependent features (WSL2, VMs, Sandbox) and may reduce security protections, and gives the `auto` re-enable command. It is diagnostic text only; the program changes no boot settings.
- No local apply/build or Windows VBS test yet.



### Patch 0069 — Windows GPU telemetry in the performance overlay

File:
`Source/kyty-hybrid/0069-feat-hybrid-Windows-GPU-statistics-in-the-performanc.patch`

- Large Windows-only feature: adds `hostGpuWindows.cpp/.h`, extends `HostStats`, samples PDH GPU engine/process/memory counters, DXGI adapter/driver data, optional Intel IGCL and D3DKMT telemetry, and ACPI thermal-zone fallback; the overlay displays the available fields.
- int22's `common/CMakeLists.txt` uses `file(GLOB common_src CONFIGURE_DEPENDS "*.cpp" ...)`, so the new source is automatically included; no explicit CMake source-list edit is needed. The non-Windows stub for `SetHostGpuAdapter` is necessary because the renderer calls it on all platforms.
- The Vulkan hunk follows patch 0066's `vulkanWindow.cpp` output and selects the renderer's adapter by `VkPhysicalDeviceIDProperties::deviceLUID`, avoiding laptop multi-GPU misattribution. Sampling stays on the host-stats thread, not the render thread.
- External sources are optional/dynamically loaded; the IGCL structures use fixed layout assertions and the patch author reports testing on Intel Arc B390. This has not been independently built or verified on Intel, AMD or NVIDIA here.
- Static review only. Before accepting, Windows-build the new source and test with/without PDH, DXGI, ControlLib and D3DKMT availability; verify LUID selection on hybrid laptops, counter instance parsing, sampler teardown, and that unsupported telemetry remains unset rather than displaying stale values.



### Patch 0070 — opt-in Intel XeSS Super Resolution

File:
`Source/kyty-hybrid/0070-feat-hybrid-opt-in-Intel-XeSS-Super-Resolution-for-t.patch`

- Large new XeSS 3 Vulkan integration, with MIT headers under `3rdparty/xess`, runtime-loaded `libxess.dll`, optional instance/device extensions and feature-chain merging. The CMake include path is emulator-only; the common/renderer source globs include the new `xess.cpp`.
- Fixed two independent lifecycle/build issues in the patch artifact: full XeSS code (and `windows.h`) is now compiled only on Windows when the SDK headers exist, leaving non-Windows/unit-test stubs; and `Xess::Shutdown()` now joins context workers and destroys XeSS contexts after `device.waitIdle()` but before the Vulkan allocator/device are destroyed. The patch's unified-diff hunk counts were checked and are consistent.
- **Still not ready to apply to int22.** The integration hunks target AstroHybrid's old `TryDlssUpscale` / `TryFsrUpscale` / `NoteDlssTargets` renderer path and refer to `FrameGen::OnDeviceReady`. int22 instead routes temporal upscaling through `renderPssr.cpp` and `PssrState::Upscale`; those old symbols are absent. A semantic rewrite is required to feed XeSS the int22 PSSR request's colour, depth, motion-vector and jitter inputs, while preserving PSSR/DLSS fallback and the 0050/0055 FSR integrations.
- The Vulkan extension/feature-merge and device lifecycle pieces are reusable after the renderer rewrite. The current patch remains unbuilt; no XeSS DLL, Intel/AMD/NVIDIA runtime or fallback test has been performed.



### Patch 0071 — FSR frame generation with a single graphics queue

File:
`Source/kyty-hybrid/0071-feat-framegen-FSR-frame-generation-on-GPUs-with-one-.patch`

- Depends on the FSR frame-generation implementation from patch 0055; it cannot be integrated until that renderer/queue adaptation is rebased onto int22. The `vulkanWindow.cpp` hunk follows patch 0070's modified file, so its stale blob index was removed while retaining context-based hunks.
- On GPUs with too few graphics queues (Intel Arc's single graphics queue), it selects a separate compute family that can present and has at least three queues. It passes each queue's actual family to FSR. Cross-family async interpolation remains opt-in; otherwise FSR is configured to interpolate on the game queue.
- Adds FSR Vulkan-call diagnostics, a line-width-zero pipeline fix, and descriptor-pool retries (4096/2048/1024 sets, 32 descriptors per type). If descriptor-set allocation still fails, frame generation is shut down instead of continuing into a known GPU-freeze path. The sizing is based on the patch author's measured FSR 3.1.6 use (720 sets, largest layout 19 descriptors).
- Hardened version attempts: async-workload context variants are now tried only when `s.async` is enabled; non-async variants remain available as fallback. This aligns context creation with the cross-family queue policy.
- Unified-diff hunk counts were checked. No local cumulative apply/build or Intel/AMD/NVIDIA runtime test; the patch author reports Intel Arc B390 testing. Validate queue-family ownership, async opt-in, descriptor-pool behavior across FSR runtime versions, and safe shutdown.



### Patch 0072 — XeSS Windows-header/runtime guard

File:
`Source/kyty-hybrid/0072-fix-xess-guard-windows.h-and-XeSS-runtime-loader-wit.patch`

- **Subsumed by the adapted 0070 artifact, not present in the int22 base.** The modified 0070 patch now requires both `defined(_WIN32)` and the XeSS SDK headers; `windows.h` and DLL-loader code are inside that branch, with non-Windows/unit-test stubs.
- Because 0070 itself is deferred pending the PSSR rewrite, 0072 is also not independently applicable and must be skipped as `subsumed`, not counted as already present in the base. If 0070 is later rewritten and integrated, retain this guard in that combined change rather than applying 0072 separately.



### Patch 0073 — single VRAM heap-budget snapshot for the native image pool

File:
`Source/kyty-hybrid/0073-perf-vram-pool-single-budget-snapshot.patch`

- Reuses one `GetTotalMemoryBudget(&usage)` snapshot for pressure decisions and VRAM reporting, and computes the native-image pool byte limit from the *current* planning budget rather than caching the first budget seen. This accounts for other applications consuming VRAM.
- The pool trim now also clears already-retained images when `KYTY_NATIVE_IMAGE_POOL_COUNT=0`; without this, no new images were retained but old pool entries could remain indefinitely. It retains the unsigned-underflow guard before subtracting retired bytes.
- The defaulted `usage_out` parameter preserves existing call sites. `PoolPressure` still avoids making pressure decisions from usage when `VK_EXT_memory_budget` reporting is unavailable.
- This touches the same `vma.cpp` budget code as the pending FSR reserve adaptation in patch 0055 and the allocator changes in 0058/0061; rebase those together before applying. No local cumulative apply/build or constrained-budget test.



### Patch 0074 — reduce per-submission texture-GC overhead

File:
`Source/kyty-hybrid/0074-perf-texture-gc-submission-overhead.patch`

- The budget-GC fast path is consistent with int22: `m_budget_frame` is initialized to `UINT64_MAX` and `RunBudgetGarbageCollector(frame)` marks the frame it handled. The first collection therefore still samples usage; later submissions in that frame reuse it unless a detailed profiler sample is requested.
- Keeps `NoteFrameTick` on every submission so the live budget-GC switch retains recent frame history. The bounded legacy collector replaces its per-pass vector allocation with a 40-entry stack array; the current deletion cap is 40, so the fixed capacity is sufficient.
- No semantic conflict identified with the pending 0073 VMA snapshot change. Static review only; no local apply/build or multi-submission profiling.



### Patch 0075 — texture memo fast slot indexing and hint rejection

File:
`Source/kyty-hybrid/0075-perf-texture-memo-fast-slot.patch`

- Adds a power-of-two mask path for memo slot indexing, retaining modulo for user-configured non-power-of-two counts. int22's `SlotCount()` clamps valid counts to 64 through (2^{22}), so the mask path cannot underflow on a zero count.
- The hint lookup rejects an odd sequence or empty published tag before packing the key, then stops at the first key-word mismatch. This avoids unnecessary key packing and atomic loads on empty/mismatching entries; the existing sequence validation protocol is retained.
- No semantic change identified. Static review only; benchmark hit/miss ratios and verify concurrent Record/FindHint behavior in the cumulative build.



### Patch 0076 — avoid locked claim attempts for ready draw-prep heads

File:
`Source/kyty-hybrid/0076-perf-draw-prep-ready-head.patch`

- Adds `ClaimOrObserveHead()`: an acquire load returns immediately for `Done`/already-`Claimed` states; only a published head attempts the CAS. A failed CAS uses acquire ordering and reports the observed `Done` state when appropriate.
- `ReadyHead()` avoids the second `HeadDone()` load when the combined operation already observed `Done`; pending work still waits through the existing completion predicate. Single-thread and concurrent ring-window tests cover all three results.
- No race or sequence-wrap issue identified in static review: state values encode the head sequence, and the slot count is a power-of-two ring. No local apply/build or contention benchmark yet.



### Patch 0077 — single-region memory-tracker signature fast path

File:
`Source/kyty-hybrid/0077-perf-memory-tracker-single-region-signature.patch`

- Hoists the first region's acquire load and signature contribution out of the loop. Single-region ranges return directly; multi-region ranges continue in ascending order with the same acquire loads and missing-region invalidation.
- The existing bounds check (`size == 0`, address limit and subtraction-based overflow guard) runs before computing the last region, so the new `vaddr + size - 1` remains safe.
- Added tests cover one-byte ranges at both sides of a region boundary, a two-region sum, zero length and out-of-range spans for both ordinary and dirtied signatures. No semantic change identified; no local test run.



### Patch 0078 — reuse shader-data vector storage

File:
`Source/kyty-hybrid/0078-perf-draw-prep-shader-data-reuse.patch`

- Reuses the existing `shader_data` vector size/capacity and writes the user-data prefix directly, then zeroes the remaining words once. This is equivalent to append-then-resize-then-zero: only the prefix before `memory_offset_dword` survives in the previous implementation.
- The existing validation loop checks every user-data register against `program.user_data_base` and `resources.user_data.size()` before the new direct indexing, so the fast path does not remove bounds protection.
- No semantic change identified; no local apply/build or allocation benchmark.



### Patch 0079 — classify shader-upload site-cache hits as reuse

File:
`Source/kyty-hybrid/0079-fix-shader-upload-descriptor-reuse.patch`

- The non-table per-site cache-hit branch in int22 returns `last.allocation` directly, leaving the caller's `fresh` flag true. The dedup-table branch already uses `reused(last.allocation)`; this patch makes the per-site branch consistent.
- The `reused` helper only clears `fresh`; the existing hit/bytes-avoided counters remain unchanged. The same-tick allocation lifetime guarantee is documented in `UploadShaderData` (ring wrap submits/completes the old tick before reuse).
- No allocation/lifetime change identified. Static review only; no descriptor-write counter test or local build.



### Patch 0080 — snapshot buffer-prefetch policy and skip read-only write proofs

File:
`Source/kyty-hybrid/0080-perf-buffer-binding-stage-prefetch.patch`

- Adds `CanPrefetchReadBinding()` so each stage snapshots the live prefetch mode once, then calls the unchecked hint helper only when the memo storage exists and the policy matches. The existing public wrapper retains its guard for other callers.
- In `FindBuffers` and `RebindBuffers`, this removes repeated live-switch/memo-pointer checks inside the per-binding loops without changing which read-only, unformatted bindings are prefetched.
- Read-only bindings now skip `ResolveWrittenRanges`. int22's helper explicitly returns `nullptr` for `!resource.written`, so bypassing it is equivalent and avoids needless write-proof work. Writable bindings retain the existing proof and timing path.
- Static review only; no local apply/build or buffer-prefetch/write-range profiling.



### Patch 0081 — descriptor-set reuse array fast path

File:
`Source/kyty-hybrid/0081-perf-descriptor-reuse-array-fastpath.patch`

- Hashing now classifies each write's descriptor type once, then processes its buffer or image array while preserving the original field-mixing order.
- Matching bounds-checks each whole array slice once and uses `std::equal` with Vulkan-Hpp equality (not raw bytes/padding). The running indices start at zero and each prior slice is bounded before increment, so `size() - index` cannot underflow in the normal invariant; `Supported()` rejects null info pointers and unsupported writes before comparison.
- No descriptor identity or hash semantics change identified. Static review only; no local apply/build or descriptor-reuse collision test.



### Patch 0082 — cache the last descriptor-heap layout batch

File:
`Source/kyty-hybrid/0082-perf-descriptor-heap-last-batch.patch`

- Caches the last `unordered_map` value pointer to avoid repeated layout lookups. Pointers/references to elements survive rehash; `clear()` invalidates them.
- Found and fixed a missed invalidation in the original patch: int22's `DescriptorHeap::Commit` has **two** `m_sets.clear()` paths (default-pool reset and large-pool fallback). The adapted patch now nulls the cached pointer/layout before both clears and refreshes the cache after both fresh-batch insertions.
- Unified-diff hunk counts were checked. No local apply/build or descriptor-pool exhaustion test; validate both reset paths and repeated layout switches.



### Patch 0083 — power-of-two stream reservation alignment fast path

File:
`Source/kyty-hybrid/0083-perf-stream-reservation-alignment.patch`

- For nonzero power-of-two alignments, computes padding with unsigned wraparound masking instead of variable integer division. It checks `padding > UINT64_MAX - value` before addition.
- Alignment 1 and already-aligned values correctly produce zero padding. Zero alignment is handled by the existing earlier branch; non-power-of-two alignment retains `Common::AlignUp` and its overflow check.
- No semantic change identified. Static review only; add boundary tests for powers of two, non-powers of two and near-`UINT64_MAX` before claiming validation.



### Patch 0084 — honor zero-spin draw-prep worker settings

File:
`Source/kyty-hybrid/0084-perf-draw-prep-zero-spin.patch`

- When the selected hot/cold spin limit is zero, workers skip the clock read, relax instruction and spin counter entirely and proceed directly to the existing park path. Nonzero spin behavior is unchanged.
- The setting is sampled once per worker as before; the patch does not change hot/cold classification or wake predicates.
- Adds a 10,000-item zero-spin pipeline test with cold-token mode, checking ordered exactly-once preparation. Static review only; no local test run or CPU-usage benchmark.



### Patch 0085 — remove bounded buffer-GC candidate allocations

File:
`Source/kyty-hybrid/0085-perf-buffer-gc-bounded-candidates.patch`

- Replaces two temporary vectors with 64-entry stack arrays. `RetireUnusedBuffers` stops scanning at 64 candidates or 4096 inspected LRU entries; `RunGarbageCollector` retires at most 64/32 entries, so `dirty_count` cannot exceed the array capacity.
- Only initialized prefixes are traversed via `std::span(...).first(count)`. Side readbacks, downloads, scheduler waits and ownership checks retain their original order.
- Depends on patch 0080's `bufferCache.cpp` output (the earlier prefetch helper additions); no conflict identified. Static review only; no local apply/build or GC stress test.



### Patch 0086 — avoid redundant sampler and texture-tag initialization

File:
`Source/kyty-hybrid/0086-perf-draw-prep-sampler-tag-writes.patch`

- Replaces `assign(count, default)` with `resize(count)` for sampler and texture-tag vectors. On a successful plan, every sampler is overwritten (invalid sampler snapshots abort the plan), and every texture tag is assigned to either the hint or zero after `TryDecode` succeeds.
- A failed/partial plan is rejected by the caller; a later successful plan overwrites the full active range. No stale sampler/tag value can be consumed by a valid plan.
- Static review only; no local apply/build or allocation-count benchmark.



### Patch 0087 — hold-to-tilt when pad motion sensors are disabled

File:
`Source/kyty-hybrid/0087-fix-controller-hold-to-tilt-with-motion-controls-disabled.patch`

- Centralizes the startup-time `ASTROHYBRID_PAD_MOTION` check in `PadMotionEnabled()`. Default remains enabled; setting it to `0` leaves accelerometer/gyro sensors off.
- When motion is disabled, a controller's physical gyro no longer suppresses the existing Back/View hold-to-tilt emulation from the right stick. The pad diagnostic reports the effective mode rather than hardware sensor presence alone.
- No change to default motion behavior identified. No local build or SDL controller test; validate DualSense Create and Xbox View/Back behavior with motion on/off.



### Patch 0088 — reuse recorded bytes for disjoint draw-prep read ranges

File:
`Source/kyty-hybrid/0088-perf-draw-prep-reuse-disjoint-read-bytes.patch`

- Adds zero/one-read fast paths and a sorted-range test. When all reads are disjoint under the existing page-boundary coalescing rule, `Finish()` records their original offsets and avoids copying bytes into `m_merged`; `RangeBytes()` then reads from `m_bytes`.
- `JoinsPreviousRange` matches the previous overlap/adjacency condition exactly. If any pair overlaps or is contiguous within a page, the existing general merge/conflict-validation path still runs.
- New tests cover fragmented tails, overlapping/contiguous reads, sorted disjoint ranges, byte identity and reuse after `Reset()`. Static review only; no local test run.



### Patch 0089 — adapt DLSS frame-generation multiplier to observed runtime output

File:
`Source/kyty-hybrid/0089-perf-framegen-adaptive-multiplier-runtime-cap.patch`

- Depends on patch 0055's `frameGen.cpp` (Streamline/DLSS-G frame generation), which still needs an int22/PSSR-aware integration. It is not independently applicable to the current renderer.
- Uses the observed presented-frames/game-frame ratio to lower the maximum requested multiplier after two consecutive windows under-deliver. The ceiling is monotonic downward for the process lifetime; it does not automatically recover upward, so restarting resets the learned cap.
- Added a reset of `capped_windows` when `game_fps < 1.0`; otherwise an invalid/no-frame sample could sit between two low-output windows and incorrectly count as consecutive. Unified-diff hunk counts checked.
- Static review only; no local build or live Streamline runtime measurement. Validate noisy ratios, dropped presents, target changes and cap persistence before enabling.



### Patch 0090 — independent DualSense speaker-volume scale

File:
`Source/kyty-hybrid/0090-feat-dualsense-speaker-volume.patch`

- Adds startup-time `ASTROHYBRID_DS_SPEAKER_VOLUME` parsing as an integer percentage clamped to 0–100; unset/invalid values preserve the 100% default.
- Applies the extra scale only when `is_speaker != 0`, on top of the existing SpeakerVolume setting. Vibration/haptics continue to use only `VibrationIntensity`; they are not attenuated by this variable.
- The target bridge file is introduced by the earlier bridge scaffolding rather than present in the raw int22 branch. No local cumulative apply/build or physical DualSense speaker test.



### Patch 0091 — recover descriptor allocation after fragmented/exhausted batch allocation

File:
`Source/kyty-hybrid/0091-fix-descriptor-allocation-recovery.patch`

- Replaces shrinking batch sizes with a full-batch attempt followed by one-set-at-a-time filling when the driver reports `eErrorOutOfPoolMemory` or `eErrorFragmentedPool`. If no single set can be allocated, it retires the pool and retries from a fresh pool.
- Preserves patch 0082's last-batch cache and invalidates it before the remaining `m_sets.clear()` path. The earlier second clear is removed by this recovery flow.
- Hardened the fill loop: it now stops only on the two expected pool errors and propagates any other Vulkan error through `EXIT_IF`. The original lambda silently treated every error as ordinary pool exhaustion, potentially hiding device loss/host OOM after partial success.
- Unified-diff hunk counts checked. No local apply/build or forced pool-exhaustion/fragmentation test.



### Patch 0092 — avoid RADV miscompile in PRT tiler shift selection

File:
`Source/kyty-hybrid/0092-fix-prt-tiler-radv-select.patch`

- Replaces nested ternary selection of `uvec4` shift vectors with explicit early-return branches in both 2D and 3D PRT tiler shaders. Every specialization value maps to exactly the same vector as before, including the default case.
- The patch targets a reported RADV/Mesa 26.2 miscompile of specialization-constant vector selection; `standard64_3d.inc` already uses scalar selectors on the pinned base and needs no change.
- Static review only; run shader compilation and `GpuTilerCpuParity` on RADV plus at least one other Vulkan driver before validation.



### Patch 0093 — budget-first image allocation with unrestricted recovery

File:
`Source/kyty-hybrid/0093-fix-image-allocation-budget-first.patch`

- Enables `VMA_ALLOCATION_CREATE_WITHIN_BUDGET_BIT` only when memory usage can be reported and system-memory fallback is enabled. This asks VMA to reuse existing suballocations where possible without growing an over-budget heap first.
- Preserves the fallback ladder: retry with the existing system-memory-capable preference, then clear the budget flag and retry device-local, then clear the device-local preference for the final unrestricted system-memory attempt. The additional allocation helper similarly drops the budget flag only after expected memory/fragmentation failures.
- Error classification includes device/host OOM and Vulkan fragmentation results; unrelated errors are not treated as budget pressure. The last-resort unrestricted paths remain, avoiding a hard budget estimate becoming a permanent allocation limit.
- Must be rebased together with patches 0058/0061/0065 and 0073, all of which touch `vma.cpp` allocation and budget logic. Static review only; no local apply/build or discrete/unified-memory OOM test.



### Patch 0094 — opt-in eager readback learning for GPU-owned writes

File:
`Source/kyty-hybrid/0094-perf-int22-eager-write-readbacks.patch`

- Adds live switch `KYTY_READBACK_EAGER_WRITES`, default off. When enabled, both non-side drain and side-readback paths call the existing `NoteEagerRead` for writes as well as reads, allowing repeatedly GPU-written pages to be learned for later eager readback.
- The switch does not change readback execution/order, the existing 256-page cap, or default behavior. It only changes which page accesses feed the existing eager-read learning mechanism.
- Based on upstream int22 commits; unrelated diagnostics/shader changes are intentionally omitted. No local build or runtime test; verify write-then-read byte visibility, writer ordering, page cap and live switch transitions before enabling.



### Patch 0095 — preserve BDA store-log entries beyond the 4096-entry prefix

File:
`Source/kyty-hybrid/0095-fix-int22-bda-store-overflow.patch`

- Expands the shader-side store-log capacity from 4096 to 262144 entries, but keeps the normal settle download at a 4096-entry prefix. Only when the logged count exceeds the prefix does it lazily allocate a separate host-download buffer and copy the tail.
- The returned store vector remains in original order (prefix then tail); `log_overflow` now counts only entries beyond the full 262144 capacity, not entries merely beyond the fast prefix. The BDA capacity is added to `CodegenFingerprint` so cached shader code cannot retain the old bound.
- The tail copy has explicit shader-write→transfer-read and transfer-read→future-shader-access barriers, plus transfer-write→host-read visibility and a scheduler wait before invalidation/copy into the host vector. The tail region is not cleared by the initial settle; it remains available for the second copy.
- Critical ordering invariant: `CollectBdaWrites()` is called synchronously from the BDA settle path after pending settles are processed, and no next guest dispatch may write the shared log between its count reset and `FetchBdaStoreLogTail()`. Preserve this serialization if the settle path is refactored.
- The fault buffer grows by roughly 4 MiB; the additional tail staging buffer is allocated lazily and uses download memory. No local apply/build or >4096/overflow stress test.



### Patch 0096 — account for pending native-image retirement in budget GC

File:
`Source/kyty-hybrid/0096-perf-budget-pending-retirement.patch`

- Counts bytes for every deferred image destruction whenever driver memory usage is reportable, independent of the legacy pressure-GC switch. The deferred operation already decrements the same counter after the image slot is erased, so live-switch transitions do not leak the counter.
- `PlanImagesWithRetirements` subtracts `min(usage, pending_bytes)` only below the critical-pressure threshold. This avoids evicting additional textures while deferred destruction is expected to lower reported usage, but critical pressure continues planning from actual driver usage.
- The helper is constexpr and leaves the existing `PlanImages` policy intact. Tests cover fully covered excess, partial remaining excess, pending bytes larger than usage (no underflow), critical pressure and zero budget.
- Static review only; no local unit-test run or runtime test with delayed GPU retirement/native-image pooling.



### Patch 0097 — small-CPU reservation scaling

File:
`Source/kyty-hybrid/0097-perf-scale-small-cpu-reservation.patch`

- **Skip as already present in the pinned int22 base.** The patch targets the pre-`CoreBudget` `ComputeCpuLayout(..., preferred_mask)` signature, but base commit `dd9f9901dbafc5419a8f8e98b8bda0eb80492b2c` already has `ReserveRules`, `ComputeCoreBudget`, and the `KYTY_CPU_RESERVE_SCALE` one-logical-processor fallback.
- The existing int22 implementation also handles hybrid efficiency classes, logical/physical budgets, forced CPU selection and the minimum general-worker capacity. Replacing it with this simpler local count would regress those rules and conflict at the function signature.
- Treat 0097 as functionally satisfied by int22 and exclude it from the sequential apply list. No source changes or tests required.



### Workflow 52 — patch 0009 rebase (2026-12-21)

- Run `50647214024` checked out the pinned int22 source and all submodules, verified the 97-file manifest and the current 92/2/1/1/1 dispositions, then applied patches 0001–0008 successfully. It stopped at patch 0009; no build was started.
- Failure was a stale bridge context in `kytyGpuBridge.cpp`: milestone 2 changed the `KytyGpuLazyResolve` comment and int22's adapted bridge already had an `EnvironmentGiB` helper plus a 320-pixel minimum in `EnvironmentSize`. The original patch-0009 hunk incorrectly expected the older comment and older helper layout.
- Downloaded the run artifact and inspected the exact post-0008 bridge source and failed diff. Rebased patch 0009 to preserve the existing `EnvironmentGiB`, insert the presentation/shader/vblank environment helpers after it, update the renderer options at their post-milestone line, and mark the lazy resolver `used` against the current lifecycle comment. Unified-diff hunk counts were checked after editing.
- Patch 0009 is **not yet confirmed by a subsequent Actions run**. GitHub Actions workflow `460890359` is active, but the latest patch update did not produce a new run visible through the Actions API. Manually dispatch the workflow from the GitHub Actions UI to validate the rebased patch before proceeding.



## Current continuation update (2026-12-21)

The current disposition ledger is **76 candidate patches**, 15 deferred (0028/0029/0030/0031/0033/0040/0050/0051/0052/0055/0070/0071/0076/0084/0089), 1 subsumed (0072), 4 already present (0011/0094/0095/0097), and 1 Linux-only exclusion (0068). This supersedes older 91/92-candidate statements above.

Run #56 (`50650545870`) checked out the pinned int22 base and all manifests, then failed while applying the ABI 1.4 pad-output patch `0013` (git-am sequence item 12). No build ran. Inspection of the failure artifact found two issues in the patch itself: unchanged trigger commands could be cleared on every poll, and the trigger loop was missing a closing brace. Both were corrected. The patch's ABI-size hunk was narrowed and all hunk line counts/offsets were reconciled; a programmatic hunk-count check now passes. These corrections are **not yet validated** by a successful apply/build.

Run #57 (`50650986908`) was queued/running against the prior trigger event while the next run (`50651021666`) was pending. A further trigger was issued after the final hunk-count correction (commit `f488d26cfe486c308f08d263ba2fba034a9acfe7`). Inspect the latest workflow runs and continue from the first failing patch. Do not report the patch stack as applied or build-tested until the full sequence and Windows tests pass.
