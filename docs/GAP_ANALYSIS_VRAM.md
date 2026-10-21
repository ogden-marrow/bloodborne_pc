# VRAM pressure on 4 GB GPUs: gap analysis of 0.6 against the `vram-pressure-4gb-gpus` fixes

Scope: `gpu/buffers/buffer_cache.cpp/.h`, `gpu/buffers/fault_buffer.cpp`, `gpu/layer/buffer_cache_layer.cpp`
(read only), `gpu/textures/texture_cache_memory.cpp` (read only). Line numbers refer to the 0.6
commit `8185b88`, before this port. Allocation fallbacks in `buffer.cpp`/`image.cpp` and the texture
cache are handled elsewhere and not covered here.

## Which code runs when

0.6 runs the new memory model on every GPU (`run.sh`: `BB_PC_MODEL=1`, so `BB_GUEST_IN_PLACE=1`), through
the layer memory module (`BbGuestMemory::LayerMemory()`, `LayerMode()` in `buffer_cache.cpp:544`).
There the game's memory is bound in place and VRAM holds **mirrors** (`gpu/layer/buffer_cache_layer.cpp`),
not the 64 KiB residency blocks in 64 MiB chunks. The residency blocks (`AllocateResidency`,
`residency_chunks`) are used by:

- the **copies model** (`BB_PC_MODEL=0`, `BB_AS_0_3=1`, or a driver that fails the startup checks of
  `BbGuestMemory::Usable`): the situation of the bug report;
- the **sparse arena in place model** (`BB_LAYER_MEMORY=0`, AMD only): `ProcessIdleBlocks` demotions.

So the report's "guest memory copies never released" maps to the copies model in 0.6; the new default
model has its own, different mechanism.

## Verdict per piece

| Piece of the old fix | 0.6 status | Where / why |
|---|---|---|
| `VramTight()` against the live budget plus headroom (`BB_VRAM_HEADROOM_MB`) | **Partly.** Live budget exists, the tight test does not. | `Instance::GetDeviceMemoryBudgetNow()` (`vulkan/instance.cpp:634`, honours `BB_VRAM_LIMIT_MB`, `instance.cpp:21`) and `GetDeviceMemoryUsage()` (`:623`). The new model has `VramPromotionsPaused()` (`buffer_cache.cpp` ~3965: usage over `BB_VRAM_PROMOTE_PERCENT`=90 % of the live budget, or near the texture collector's critical mark) which only gates new mirrors. Nothing of that is consulted in the copies model or the sparse in place model; the only pressure signal there is `TextureCache::VramShort()` (`texture_cache_memory.cpp:137-143`), a 30 s flag raised *after* an allocation has already failed (`buffer_cache.cpp:1767`). **Ported** as `BufferCache::VramTight()`. |
| `AllocateResidency(bytes, may_fail)` that never aborts, retries smaller, sets an emergency state, returns null | **Partly.** | 0.6 already has `may_fail`, retries with the request's size (`:1765-1771`), tries the arena's other memory types (`other_types`, `:1773-1790`) and, for `FixedArena()`, falls back to system memory (`:1696-1706`). `may_fail` is only passed in `EnsureResident` for the copies model (`:1618`); the last attempt (`:1626`) and the 'no may_fail' path still end in `ASSERT_MSG(memory, ...)` (`:1815`) after one wait for the GPU. Missing: the **emergency state** (nothing makes the idle pass run at once after a refusal) and the tight-aware spare block (the 64 MiB spare was allocated in the background with VRAM already short, `:1825`). **Ported:** `vram_emergency`, spare block gated on `!VramTight()`. **Not ported:** the final `ASSERT_MSG` stays. In the copies model with a sparse NVIDIA arena there is no other memory to bind to, so a request that still fails after evicting everything evictable has no place to go (the old branch had the same: its `allocate` lambda used `Vulkan::Check`). |
| Old-model eviction of cold blocks under pressure (idle >= 15 s, not GPU-modified, not pinned) via `EvictVramBlock`, log "VRAM is tight: dropped N MiB" | **Partly.** | `EvictIdleCopies` (`:2002`) and `EvictVramBlock` (`:1965`) exist and are called from `ProcessIdleBlocks` (`:2036-2048`): 60 s idle on cards up to 8 GB, **5 s** while `VramShort()`; and from `EnsureResident` with 2 s (`:1588`) and 1 s (`:1623`). Differences from the fix: (a) pressure is only noticed after a refusal, not when the budget gets tight; (b) the windows are 5/2/1 s, the range our traces showed flickers the background black (24-25 % of blocks dropped with a 2 s window were needed again within 2 s; 15 s: about 5 %); (c) no pinning (next row); (d) the GPU-modified test missed `gpu_modified_ranges`. **Ported:** tight trigger, 15 s pressure window (`BB_OLD_MODEL_EVICT_WINDOW`, `BB_OLD_MODEL_EVICT=0` restores 5 s), the extra GPU-modified test, and the log line. |
| `PinBlocks()`: blocks read by device address never evicted | **Missing.** | `fault_buffer.cpp` (~146) passes faulted ranges to `ObtainBuffer` but nothing records them; `EvictIdleCopies`/`ProcessDemotions` cannot know a shader read them by device address. **Ported** (`PinBlocks`, `pinned_blocks`, checked in `EvictIdleCopies`). Pins are ignored only in the last resort before an allocation has to succeed. Only the copies model needs it: in the layer model a demoted block stays readable in the game's memory. |
| Tight-aware timing of the in place idle pass (idle limit, evacuation interval and cooldown, empty chunk delay) | **Missing**, only on the sparse in place path. | `ProcessIdleBlocks` in place branch (`:2054-2104`) uses fixed 60 s / 10 s / 60 s / 5 s. The layer model has its own pressure logic (next row). **Ported** through `ResidencyPolicy`, identical to the old code, and only active when `VramTight()` or after a refusal; with room the numbers are the old constants. |
| New model (layer mirrors): idle and pressure demotion | **Covered by 0.6.** | `LayerProcessIdle` (`buffer_cache_layer.cpp:892`, `BB_VRAM_IDLE_SECONDS`), `LayerYieldToImages` (`:997`, `BB_VRAM_PRESSURE_IDLE_SECONDS`, default 3 s, driven by the texture collector's critical mark), `LayerCompactMirrors` (`:925`), `VramPromotionsPaused` and `LayerMirrorFloor` (`buffer_cache.cpp` ~3955-4010). A demoted mirror block goes back to the game's memory, so device-address readers stay valid (no pin needed). Not changed. Whether a mirror allocation can still fail hard is decided in `buffer.cpp` (other agent). |
| Pure policy header and unit test | **Missing.** | **Ported:** `gpu/buffers/residency_policy.h`, `tests/test_residency_policy.cpp`, target `residency-policy-test` in `gpu/CMakeLists.txt`. |

## What the port deliberately leaves alone

- The layer model (default on every GPU): no behaviour change.
- AMD/other cards with room: `VramTight()` is false (budget minus usage above 640 MiB), so
  `ProcessIdleBlocks` keeps its previous constants and `EvictIdleCopies` runs as before. Nothing is
  decided by vendor. `VramTight()` returns false for integrated GPUs and when `VK_EXT_memory_budget`
  is missing.
- `BB_TIGHT_IN_PLACE` (read new blocks in place while tight, off by default in the old branch) and the
  `BbTrace` event log were not ported.
