# Kyty int22 port status

Updated: 2026-12-20

## Target

- Repository: `lukibubi123-create/KytyInt22`
- Branch: `ci/linux-release/u59-windows-20261118-int22`
- Current head (verified 2026-12-20): `42168671fa00310c32c677072fb42dfa1b0b2cb1`
- Starting base: `85594a563b4c35b3d4f4cb05ceb828b7801d2732`
- Patch source: `lukibubi123-create/pcportastrobot:Source/kyty-hybrid/`

## Patch inventory

The initial int22 port batch covered the following subset; this is a historical batch summary, not the current AstroBot acceptance inventory. The current `Source/kyty-hybrid` directory on the AstroBot work branch contains 100 numbered patch files, 0001–0100, with no numbering gaps.

- Initial batch applied or adapted: 0001–0010, 0012–0027.
- 0011: not re-applied; classified as already present in the int22 target.
- Later int22 follow-ups and AstroBot-specific ports are recorded in the sections below.
- Existing planned deferrals remain: DLSS/frame-generation, XeSS rewrite, draw-prep concurrency, and Linux-only exclusions as listed in the verification workflow.

## Confirmed target adaptations

- Patch 0004: removed `loader/timer.h` and `Loader::Timer::Lifecycle`; int22's `src/loader/timer.h` has no such lifecycle.
- Patch 0009: added a separate `EnvironmentFrequency` parser for `KYTY_GPU_VBLANK_HZ`; the screen-size parser's 320–7680 range would silently reject normal refresh values such as 60/120/144.
- Patch 0013: made `ASTROHYBRID_PAD_MOTION` require an exact value of `1`.
- Patch 0025: adapted the read-memo verification hunk to the actual int22 brace indentation.
- Patch 0022 and later bridge changes retain the int22 timer-lifecycle adaptation.

## Evidence gathered

- Patch 0001's target file base blob matched the patch's expected base; its focused hunk was checked locally against a fixture containing the exact target hunk context.
- Patches 0001/0002 produced the expected resulting blob IDs for the touched files.
- The 82-entry GPU NID table was checked against int22's AGC, AGC-driver, and VideoOut registrations: all 80 Kyty-bound NIDs were found; two entries are host callback bridges.
- Several later patch hunks matched uniquely in the retrieved int22 files. Some resulting blob IDs differ from the patch metadata, so those files still require a local diff review; do not treat prefix/context matches as proof of full equivalence.

## Follow-up audit fixes (2026-12-20)

- Writable-binding memo fast-path hit now calls `PreserveImagesForGpuWrite` for the whole binding or each narrowed written range. The normal writable path already did this; omitting it on a memo hit could leave overlapping image-cache content stale. Commit: `eacc3a8d5c273935d1533545643cf34503b8c47f`.
- NVIDIA low-latency integration now destroys its timeline semaphore during renderer teardown, after device idle and before `vkDestroyDevice`. Commit: `fd989dfdedc0e4ae38453c4c4aba9cd3b72a52bb`.
- Hybrid startup now rolls back the renderer/event-pump/controller threads if renderer initialization, event proxy startup, first-chance handler installation, or thread creation fails. The renderer thread checks the shutdown request before entering the SDL window loop. Commits: `5e98762ba42418abb4deed3452287d20d498a674`, `96da2d254dfda1c3c5776384ddacfa20b4838a64`.
- `ApiInit` now requires `donate_guest_range`, but only reads that ABI 1.3 field after validating the callback-table version and size. Commits: `96160bddbdb58dce2ccc19985c1f5931fe1bb665`, `7fc0b9d681755c284b9bda806e4d21d92d01a270`, `3ed8e73d629237fb6091c56ae43816d513a084a3`.
- A partial failure while the host donates the fixed, system-managed, or guest address ranges now moves the bridge to `Stopped`, preventing a retry from re-adopting already-donated placeholders. Commit: `2ded845347b7e24668aef31053edc1bf23b48173`.
- Audited every `m_gpu_modified_ranges.Subtract` in `bufferCache.cpp`: all five removal sites increment the fast-path invalidation generation before subtracting.
- Confirmed `VK_KHR_present_id` is enabled through `VkPhysicalDevicePresentIdFeaturesKHR` in the device-create pNext chain when the optional low-latency extension is selected.
- Both experimental features remain opt-in; low latency is off unless `ASTROHYBRID_LOW_LATENCY=1|measure`, and the writable binding memo is off unless `ASTROHYBRID_COMMIT_EPOCH_FASTPATH` is set.

## Explicit hybrid milestone limitations

- `register_memory`, `unregister_memory`, and `invalidate_memory` are no longer stubs. They are lifecycle-serialized consistency notifications around Kyty's own libkernel mapping path: register verifies a committed GPU mapping and valid access flags; unregister verifies the range is no longer committed/mapped; invalidate forwards CPU-write notification to `Memory::InvalidateMemory`. They deliberately do not call `MapMemory`/`UnmapMemory` a second time, because `KernelMap*`/`KernelMunmap` already publish those transitions.
- The current `AnyPS5` host patch (0021) routes the game's direct/flexible-memory calls to Kyty and does not yet call these three notifications. Therefore their validation contract is implemented, but an end-to-end host notification handshake has not yet been demonstrated.
- The `alias` argument is currently diagnostic only; Kyty's own `GuestBackingStore` remains authoritative. No external alias is imported. The `query_memory` callback remains unused and is null in the current host callback table. These are explicit remaining boundaries, not claims of a complete external-memory adapter.

## Validation still outstanding

- No complete local Kyty int22 checkout has been assembled.
- No full `git apply`/ `git am` run over the complete repository has been completed.
- No complete C++ build of Kyty, DLL link, loader test, or game runtime test has been completed. The local container has CMake, Ninja, GCC and Clang, but lacks the required Vulkan, SDL3, Qt 6 and glslang development dependencies; the Windows `clang-cl` toolchain is also unavailable.
- The focused patch 0001 hunk-context check passed against the retrieved target section (fixture-based, not a full-file application).
- Exact target copies of `kytyGpuApi.h`, `astroHybrid.h`, and `passTrace.h` were transferred into the local workspace and verified byte-for-byte using their Git blob IDs.
- The ABI header passed GCC C11, GCC C++20, and Clang C++20 syntax checks. Layout assertions passed for PadState (28 bytes), PadOutput (128 bytes), PadMotion (24 bytes), Packet (16 bytes), and the ABI 1.3 callback-table boundary.
- `astroHybrid.h` and `passTrace.h` passed GCC/Clang C++20 syntax checks. A local state-machine test with `ASTROHYBRID_PASS_TRACE=1` confirmed delayed activation, exactly three traced flips, and deactivation.
- The exact retrieved `build_kyty_gpu.py` and `gen_kyty_gpu_exports.py` also matched their target Git blob IDs and passed `python3 -m py_compile`.
- Re-ran the ABI C11/C++20 layout checks, GCC/Clang C++20 header smoke tests, both GCC/Clang PassTrace state-machine tests with `ASTROHYBRID_PASS_TRACE=1`, and Python syntax checks; all passed.
- Static audit of the int22 `BufferCache` source found five `m_gpu_modified_ranges.Subtract` sites, each preceded by the fast-path invalidation-generation increment.
- `lowLatency.cpp` passed GCC and Clang C++20 syntax checks against a local minimal Vulkan API stub. This checks C++ syntax and internal signatures only; it is not a substitute for compiling against the pinned Vulkan-Headers SDK.
- Re-fetched the committed bridge, buffer-cache and Vulkan files and ran structural assertions for callback-table bounds checks, all three terminal donation-error paths, renderer-thread rollback paths, image preservation on both writable memo-hit variants, and low-latency semaphore destruction ordering; all assertions passed.
- Implemented the three bridge memory-notification entry points and added loader-test assertions for pre-start lifecycle rejection, invalid flags, overflowing ranges, and unmapped-range rejection after graphics startup. Re-fetched both committed files and verified the expected validation/coherence paths structurally. The Windows loader test itself has not yet been run.
- Confirmed `RenderContext::IsMapped` requires full-range containment and `RenderContext::InvalidateMemory` waits overlapping write-backs before invalidating buffer, texture, and bindless caches. The bridge checks both committed-span and full GPU-range coverage before invoking that path.
- Added compile-time ABI layout guards for the host callback table: ABI 1.3's minimum prefix is 88 bytes, and the current AnyPS5 ABI 1.5 table is 104 bytes. The AnyPS5 patch sequence 0023/0025 supplies ABI 1.3/1.5 respectively; the current host table therefore meets the bridge's minimum-size check.
- Direct GitHub archive download currently fails because the container cannot resolve GitHub hostnames. Individual files remain retrievable through the GitHub connector and can be transferred into the local workspace for targeted checks.

## Required next work

1. Reconstruct a local working copy from the exact int22 files needed by each patch group; keep original files and patches immutable.
2. Run real local patch application/checks against those files, and reconcile every result-blob mismatch.
3. Build the hybrid DLL and the changed Kyty objects with the target int22 Windows toolchain.
4. Run the loader test, then validate renderer startup, guest memory adoption, event/input relays, and the opt-in performance paths separately.
5. Keep experimental switches off by default until their verify/stress modes and runtime behavior have been checked.


## Patch acceptance policy (2026-12-20)

The objective is AstroBot frame-time parity, not generic ABI completeness. For an AstroHybrid patch, the default decision is to port/adapt it when it has a plausible AstroBot runtime or frame-time benefit and the int22 target does not demonstrably provide equivalent behavior. Lack of a benchmark is not, by itself, a reason to defer it.

- Prefer porting in cases of uncertainty when the change is localized and its correctness risks can be bounded by code review and focused tests.
- Mark a patch as already present only when the target implementation is demonstrably equivalent for the AstroBot call path, not merely because it has a similarly named API or a general-purpose subsystem.
- Defer only for a concrete blocker: incompatible architecture/API, substantial correctness or stability risk, missing third-party SDK/dependency, platform mismatch, or a feature not used by AstroBot.
- For larger or riskier optimizations, keep the patch isolated and opt-in where practical; do not silently enable experimental behavior by default.
- Revisit previous deferrals under this policy. In particular, draw-preparation concurrency and GPU-produced draw-buffer paths must be compared by behavior and call path, not dismissed solely because int22 has its own worker/cache implementation.

The 97-patch inventory remains a bookkeeping baseline, not a final acceptance decision. Existing labels such as deferred and already present are provisional until checked against this AstroBot-first policy.


## AstroBot-first follow-up (2026-12-20)

- Ported the substance of patch 0084 to int22 `workerGate.h`: when the effective worker spin budget is zero, workers now park without executing `WorkerRelax` loops or repeated clock reads. Commit: `a2752701e20697bfd4a729377fb91ec8b41b8bdc`.
- Ported patch 0076's ready-head observation to int22 `window.h` and `drawPrep.cpp`: an acquire load identifies worker-claimed/pending and completed heads; only an actually Published head attempts the claim CAS. This avoids a failed locked RMW on a worker-owned head. Commit: `5b1e9d7493cf1d4a433a3fc0dccaf904c19a6d7f`.
- Re-fetched all three changed target files and verified the intended code paths structurally. No full target build or DrawPrepTests execution was available; runtime/performance impact remains unmeasured.


- Ported patch 0086 to int22 `bindingPlan.cpp`: sampler and texture-tag vectors now retain capacity between draw preparations; every successful plan overwrites all active entries, including zeroing missed texture hints. This removes redundant initialization while preserving the failed-plan contract.
- Ported patch 0085 to int22 `bufferCache.cpp`: both bounded buffer-GC candidate lists now use fixed 64-entry stack arrays instead of per-collection vector allocations. The dirty list is bounded by the existing retirement limit (32 or 64); async and synchronous retirement iterate only populated entries.
- Target commit: `40ab41b2a1fd0f606f69c513aa190353ff2c3187`. Re-fetched both changed files after the branch update. Changes were checked structurally; no full int22 build or runtime test was available.


- Ported patch 0091 to `descriptorHeap.cpp`: if a descriptor-set batch is refused with out-of-pool/fragmentation, retry one set at a time. Under `KYTY_DESCRIPTOR_FIT`, decrement per-type and set room only for each successful allocation; stop advertising remaining room after a single-set refusal. This preserves the int22 fit accounting and large-layout path. 
- Ported patch 0092 to both PRT tiler shaders: replace specialization-constant vector ternary selection with scalar early-return selectors, avoiding the reported RADV/Mesa miscompile while preserving the shift tables.
- Ported patch 0096: pending deferred image destruction is now accounted regardless of the pressure-GC policy when driver usage is reportable. Budget planning discounts those pending bytes only below critical pressure; at critical pressure it still plans from actual reported usage. Added unit cases for both branches in `VramBudgetTests.cpp`.
- Target commits: `4f1c924fbcd19f97cd00e019874b24b0dc4b31a5` (0091/0092) and `9ffd09ee90261e54763651a4fa355281d008cf3a` (0096). Files were re-fetched after each update; no full int22 build or runtime test was available.


- Ported patch 0088 to `drawPrep/readSet.h`: when sorted reads are disjoint under the existing page-boundary join rule, finalized ranges now point directly into the recorded-byte storage instead of copying into `m_merged`. Overlapping/adjacent reads retain the original conflict-checking merge path. Added fragmented-tail, reset, and disjoint-range coverage to `DrawPrepTests.cpp`. The fast path is deliberately after the existing lean-mode failure/online checks so it cannot clear ranges already assembled by lean recording. Commits: `da06add60ed284c52b95d168852f242f7db1cab1` and corrective `913960ab5dcdd48e8dda3bf639f879974efef365`.
- Adapted patch 0093 to int22's current allocator (which has no matching `InVramImageCooldown` path): sparse-image allocations and native image creation first request VMA's within-budget allocation flag when driver usage is reportable and system-memory fallback is enabled. On allocation failure, retry without the budget gate; native image creation then retains its existing system-memory fallback behavior. Verified that the pinned VMA submodule revision defines `VMA_ALLOCATION_CREATE_WITHIN_BUDGET_BIT`. Commit: `deeb72c154cbed3b1dc092cfb84483b3f608a5f4`.
- The read-set changes, descriptor recovery, PRT selector changes, pending-retirement accounting, and image allocation changes have been re-fetched from the target branch. These are structural checks only; no full int22 build, shader compilation, or runtime test has been completed.


- Ported patch 0077: `MemoryTracker::SumRegions` now has a direct single-region path while retaining the same acquire-load order and missing-region behavior; added one-byte, boundary-crossing, dirty-signature and invalid-range assertions. Commit: `06ce49101a6382550b81fa1936c8e6b2a887c321`.
- Ported patch 0078: draw-prep shader data now resizes retained storage, writes the validated user-data prefix directly and zeroes the remainder once, instead of clear/reserve/append plus a second fill. Same commit as 0077.
- Ported patch 0079: same-tick shader-upload site-cache hits now return through the `reused(...)` path, so the caller's descriptor/push-shadow reuse accounting sees the allocation as reused. Commit: `a97ff0db624fa0445a101468d4f46a72081ddcf8`.
- Ported patch 0080: prefetch policy is sampled once per prepared stage, then the hot loop issues hints directly; the existing per-binding API retains its guarded behavior for other callers. Same commit as 0079.
- Ported patch 0081: descriptor reuse hashing classifies each write's descriptor type once; matching checks the full typed array slice with a single bounds check and `std::equal`. Commit: `8b1bdc7ce3cf61b2714f4bf3d1dc2fc377f6cbd8`.
- Ported patch 0082: `DescriptorHeap` caches the last layout's map-node pointer and invalidates it before both `m_sets.clear()` sites. Ported patch 0083: stream-ring alignment uses a mask fast path for power-of-two alignments, retaining the general overflow-checked path otherwise. Commit: `a753bfb27dba7ee04f21584d7690ae78f3d34e6d`.
- Patch 0097 does not need the older patch body: the current int22 target already has the newer `ReserveRules`/`ComputeCoreBudget` implementation behind `KYTY_CPU_RESERVE_SCALE`, including small-CPU one-logical fallback and forced-processor handling.
- Re-fetched all changed files and checked the expected branches, cache invalidation sites and helper declarations. No full C++ build or runtime measurement was available.


- Ported patch 0073: `GetTotalMemoryBudget` can now return the usage from the same VMA heap snapshot. Native-image pool pressure and reporting use one budget/usage snapshot; the pool byte ceiling is recomputed from the current planning budget rather than permanently caching the first budget. Retirement also trims an already oversized pool after a budget shrink, even when the new image itself cannot be retained. Commit: `67da9020900e66ffb327e229ed0d77f92066aed6`.
- Ported patch 0074: texture GC skips repeated heap-usage queries between frames when budget GC is active (except requested profiler samples) and replaces its bounded 10/20/40-entry legacy candidate vector with a fixed 40-entry array. Commit: `164fa75f44b7492770681adbe2c919c32f0fed81`.
- Ported patch 0075: texture memo slot selection uses a low-bit mask for power-of-two sizes and retains modulo for custom irregular sizes; empty published slots reject hints before key reads. All four primary slot calculations use the helper. Commit: `a6be05e62e61ba12101be10476c170be23a35646`.
- Re-fetched the budget API, VMA pool, texture-GC and texture-memo files and checked the new signatures, one-snapshot paths, bounded candidate storage and all slot-index call sites. Full build and runtime checks remain outstanding.


- Adapted patch 0043 to the current allocator and the newer budget-first path: sparse-level binds now classify all memory failures, release retained images, retry, and optionally fall back to an allowed non-device-local memory type. If the initial sparse bind still cannot allocate, sparse creation is undone so the caller can create an ordinary image. Later failed binds leave existing levels intact and stop retrying. Native image allocation now applies the same failure classification and logs the final Vulkan result. Added sparse/image allocation fault-injection switches. Commit: `3e786b76e7b5edbff7d0737dc8fca7cc4a1c5e99`.
- Ported patch 0048: a device-local buffer that still cannot allocate after retained-pool release and an over-budget retry now has a last-resort host-memory allocation path. This is slower for GPU access but avoids aborting on large buffers; added `KYTY_DEBUG_FAIL_BUFFER_ALLOC` injection. Commit: `6e0b7af5cbf81889a45790bb7ba4a04dcd1c8b51`.
- Ported patches 0053/0058: buffer and image allocation failures can request immediate eviction of clean cached images unused for at least two frames, before falling back to host/system memory. The texture cache exposes this through a `GraphicContext` callback; its tracking lock uses nonblocking `try_lock`, so the callback returns without re-entering or waiting if the cache is already locked. Successful relief releases retained image memory and flushes the image graveyard before retrying allocation. The image retry is integrated with int22's budget-first allocator and sparse fallback. Commits: `338949f86015a7ba7de799c3b1660798731741dd` and `6935d1224a71183362c16452521c4e89bdd7b23a`.
- Patch 0065's optional eviction of GPU-modified targets after 600 idle frames remains excluded: those native contents can be the only copy of rendered data, and age alone does not prove that discarding them is correct. The clean-image pressure path above is safe without that assumption.
- Re-fetched the allocator, texture cache, stream buffer, and lock files and checked callback lifecycle, nonblocking lock, sparse fallback, and buffer fallback branches. No full build or forced-OOM runtime test has been run.


- Follow-up hardening for the 0053/0058 callback: publish `GraphicContext::relieve_memory_pressure` only at the end of successful `TextureCache` construction, after its other potentially allocating initialization. This avoids leaving a callback that captures a partially constructed cache if initialization fails. Commit: `157f76240111823985bd004de8f2a412e6eb74d4`.
- Follow-up audit found that image creation reaches VMA from `TextureCache::FindImage` while the same thread already owns `m_lock`; the original nonblocking pressure callback therefore returned without evicting anything on that path. Added `TrackingSpinLock::IsOwnedByCurrentThread()` and let `RelieveMemoryPressure` reuse existing ownership, while retaining nonblocking acquisition for other threads. Also replaced `RetireUnusedImages`' dynamic candidate vector with a bounded 4096-entry stack array, removing a heap allocation from regular GC as well as OOM recovery. Commit: `3ba48ce6009d0664d85abf409cc4cdd56afa158f`. Re-fetched both changed files and verified ownership reuse, conditional unlock, fixed-capacity collection and bounded iteration structurally; no full build or runtime test was available.


#
### Wait-path / worker audit (follow-up)
- `DrawPrep::PrepareClaimed` runs shader preparation, repeat/run-key work and `PlanBindings` on the same worker before publishing `Done`. The six-worker pool parallelizes across draws, not within the head draw. `Engine::ReadyHead` must wait for that one head if a worker claimed it; later unclaimed slots can only be stolen after the configured delay, and stealing is disabled by default because earlier measurements found little wall-time gain and possible commit-order delay. This remains a primary candidate for frame-time investigation; do not change scheduling blindly without AstroBot phase/wait data.
- Graphics pipeline creation was a larger serial-path candidate: `KYTY_PIPELINE_PREFETCH` was default-off, so no prefetch pool was constructed and `GetGraphicsPipelineImpl` built a cache miss synchronously on the command/commit thread. DrawPrep already calls `PrefetchBindingPipeline` from the preparing worker when prefetch is enabled; the existing queue compiles on two cold-priority workers and the draw still waits for its exact pipeline if it is not ready. Changed the switch default to on while preserving explicit `KYTY_PIPELINE_PREFETCH=0` opt-out. Commit: `4cf729e7b5205d6c3b8afb629c8112befbbac92f`. This moves work off the commit critical path and overlaps it with subsequent draw preparation; it does not guarantee a wait-free pipeline miss.
- `StagePrepWorker` is a single detached helper and `Join` busy-spins. Its parallel PS/VS materialization is only used by the non-speculative `TryGetParallel` path; the DrawPrep speculative path instead materializes the draw on its assigned DrawPrep worker. A multi-helper redesign is therefore not automatically a gain for the normal parallel DrawPrep path and is deferred pending evidence that the fallback path matters for AstroBot.
- `EncodeOffload` is another single-worker ordered queue; `Settle` waits for every posted job before the command stream/shadow is touched. It is an opt-in encoding path, and the jobs are bounded command encoding rather than whole draw preparation. Keep as a secondary candidate; inspect wait/splice counters before adding workers because ordering and shadow ownership are deliberate.
- Compute graphics-pipeline work has a similar serial fallback: ordinary `GetComputePipeline` creates a cache miss on the command processor. Background compute pipeline creation exists for RT/call-split/huge kernels, and `ComputePrewarm` can prebuild replayed compute programs. `KYTY_PIPELINE_COMPUTE_AHEAD` remains opt-in because it waits for an in-flight build and requires speculative program prefetch. The prewarm default is now enabled automatically when `KYTY_SHADER_PRECOMPILE=1` is explicitly selected (or a prepared pipeline list is loaded); `KYTY_PIPELINE_PREWARM_COMPUTE=0` still opts out. This only helps subsequent runs with journal entries and does not change first-run dispatch behavior. Target commit: `d99dad9212246787d80523cefc6785da7e46b2da`. Follow-up comment documents the new activation conditions and actual 1..16 thread range; target commit: `42168671fa00310c32c677072fb42dfa1b0b2cb1`.
- No full build or AstroBot runtime test was available for the pipeline-prefetch default change. Verify startup logs show `Pipeline prefetch: 2 compile workers`, then compare `GraphicsPipelineCreate`, pipeline prefetch wait totals, and draw-prep head waits on the same AstroBot scene before changing worker counts.

- Follow-up compute-path audit: ordinary non-RT/non-call-split/non-huge compute dispatches still call `GetComputePipeline` synchronously on the command processor. Journal replay prewarms all replayed compute pipelines when `KYTY_PIPELINE_PREWARM_COMPUTE` creates the prewarm queue; its default is on when a prepared `KYTY_PIPELINE_LIST` exists or `KYTY_SHADER_PRECOMPILE=1` is explicitly enabled, otherwise off. The ahead-of-dispatch route requires both `KYTY_PIPELINE_PREFETCH_PROGRAMS=1` (default off) and `KYTY_PIPELINE_COMPUTE_AHEAD=1` (default off), and only starts after a successful speculative compute-program preparation. The prewarm worker queue is low-priority; a dispatch that arrives before completion promotes its job and waits. The feature remains opt-in at the shader-precompile level: without shader precompile or a prepared list, the queue stays disabled. When enabled, it may compile every journaled compute program, so verify replay counts and `ComputePipelineCreate` / compute-ahead wait totals on an AstroBot scene.
- DrawPrep head-of-line audit: `ReadyHead` has a self-claim fast path, acquire-ready path and a wait path; when another worker owns the head it cannot commit later completed slots out of order. `KYTY_DRAW_PREP_STEAL` is disabled by default and existing comments record prior workloads where stealing reduced CP idle spin but did not reduce wall time, sometimes delaying ordered commits. `PrepareClaimed` does the full slot preparation, repeat/run-key hashing and binding plan before publishing completion. No safe within-draw split is evident from this call path, so no worker-count/stealing change made.

- Confirmed an additional lock-scope issue in `GetComputePipeline`: after the initial ahead-wait, it acquires the shared `m_mutex` and retains it across `CreatePipelineInternal` / `vkCreateComputePipelines`, error handling, registration and publication. Thus a cold ordinary compute pipeline serializes other users of the pipeline-cache mutex for the full driver compile, not just the map lookup. This is a credible cross-pipeline head-of-line source. Not changed yet: the same mutex also protects shared pipeline-cache state, and `VkPipelineCache` host access must remain externally synchronized; safely shortening the scope needs a separate driver-cache synchronization strategy plus per-key in-flight/deduplication and publication-race handling (including the existing compute-prewarm worker). A naive unlock around Vulkan creation risks duplicate builds and unsynchronized driver-cache access.

## Remaining feature-patch decisions

- **0028 / 0052 – DLSS SR and per-output feature reuse: already present for AstroBot's PSSR path.** int22's `vulkanWindow.cpp` loads NGX, appends its reported instance/device extensions, initializes and shuts it down. `renderPssr.cpp` calls `Dlss::Accepts/Takes/Choose/CreateFeature/Evaluate` for the guest PSSR request and keeps a bounded context/feature cache keyed by guest context and creation/output dimensions. No duplicate draw-interception port is needed. Runtime availability can still depend on the NVIDIA NGX/Vulkan extension path; the game's PSSR fallback remains.
- **0029:** documentation for the DLSS/CUDA address-window limitation; no code change needed.
- **0030 / 0033 / 0055 / 0071 / 0089 – frame generation: deferred.** int22 has no FrameGen/FSR frame-generation implementation or swapchain replacement path. These patches require Streamline or AMD FSR frame-generation runtimes, extra queue/swapchain integration and present-thread hooks. Frame generation changes displayed cadence rather than AstroBot's simulation/render work and can add latency; no safe, localized int22 port is demonstrated.
- **0050 / 0051 – AMD FSR Super Resolution: deferred.** The patch requires AMD FFX SDK headers and signed runtime DLLs and hooks the newer draw-interception upscale path. int22's actual AstroBot path is `RenderExecutor::ProcessPssr` in `renderPssr.cpp`, with already-resolved PSSR resources and a separate `PssrState`; the patch does not target that interface. Adapting it requires a new PSSR backend, not a mechanical patch.
- **0070 / 0072 – XeSS Super Resolution: deferred for the same concrete PSSR architecture mismatch.** The public headers are bundled in the patch, but the runtime DLL remains external. Its 1,000-line integration expects `TryXessUpscale`/draw interception and depth-pair tracking; int22 resolves the request's depth, motion and colour resources inside `ProcessPssr`. Reusing that implementation safely would require a dedicated XeSS backend for the PSSR interface and feature-chain/lifecycle review, not a direct cherry-pick.
- **0061 – VRAM cooldown plus absurd-draw guard: not adopted.** The allocation cooldown is largely subsumed by the new clean-image eviction and host-memory fallbacks; the draw guard can discard an unusually large but otherwise valid draw, with no AstroBot call-path evidence that it is needed.
- **0065 – stale GPU-modified target eviction: excluded for data-preservation risk** (see above).
- **0087 – hold-to-tilt controller fix: not directly applicable.** int22's `GameController` uses a different gyro-emulation implementation and has no `GyroEmulationApplies` call path from the patch; porting requires a separate input behavior change.
- **0090 – DualSense speaker-volume control: not a frame-time fix and no AstroBot requirement has been demonstrated.


## Live repository snapshot (verified 2026-12-20)

- AstroBot code snapshot before these documentation-only audit commits: `8ab010497f425f43270c5cc1fdf74a1c9f18a853`.
- Kyty reference branch `KytyInt22:ci/linux-release/u59-windows-20261118-int22`: `42168671fa00310c32c677072fb42dfa1b0b2cb1`.
- The three AstroBot follow-up patch files 0098–0100 are present in the work branch. Their patch hunk counts and contents were reviewed, but full-series application/build/runtime validation remains outstanding.

## AstroBot source-series integration (2026-12-20)

The int22 follow-up changes were checked against the actual AstroBot build source
series in `pcportastrobot`. Three follow-up patches were added to
`Source/kyty-hybrid`:

- **0098 – graphics pipeline prefetch default-on.** The int22 change is a
  one-line default switch. The AstroBot patch preserves the existing opt-out
  (`KYTY_PIPELINE_PREFETCH=0`) and targets the pinned int21 source series.
- **0099 – compute pipeline prewarm with shader replay.** The AstroBot patch
  enables replayed compute prewarm when `KYTY_SHADER_PRECOMPILE` is enabled or a
  prepared pipeline list exists. The explicit `KYTY_PIPELINE_PREWARM_COMPUTE=0`
  override remains available.
- **0100 – re-entrant VRAM pressure eviction and bounded candidates.** The
  existing AstroBot patches 0053/0058 already contain buffer-triggered clean
  image eviction; 0048 already provides the host-memory buffer fallback, and
  0043 already provides sparse/native image fallback. The int22 follow-up adds
  current-thread lock ownership reuse and fixed 4096-entry candidate storage,
  avoiding a guaranteed no-op when allocation is reached under the cache lock
  and avoiding heap allocation during OOM recovery.

The corresponding int22 commits were therefore not copied as commit objects.
Their AstroBot-relevant behavior is represented as new patches against the
canonical pinned int21 source series. The other VRAM fallback changes were
already present in AstroBot's patch series and were not duplicated.

**Validation boundary:** the three patch files and documentation are committed
to the AstroBot work branch. Their hunks were adapted from the pinned int21
source layout and the int22 diffs, but a complete local application of all
100 patches, a Kyty build, and an AstroBot runtime test have not been performed.
The two pipeline changes are expected to reduce cold pipeline stalls only when
the relevant prefetch/replay paths are active; no 60-FPS or runtime performance
claim is made.
