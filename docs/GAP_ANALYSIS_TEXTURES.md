# Texture / staging VRAM pressure: gap analysis, 0.6 against the 4 GB branch

Scope: the three texture-side pieces of the old `vram-pressure-4gb-gpus` work, checked against the
0.6 renderer (`gpu/textures`, `gpu/vulkan/staging_pool.*`). Line numbers are for 0.6 *before* the
port in this branch unless marked "(now)". Nothing here has run in the real game.

## 1. Live Vulkan budget in the texture-cache collector (old `BB_GC_LIVE_BUDGET`)

Old: `GarbageCollectImages` set trigger/pressure/critical to 70/85/95 % of
`GetDeviceMemoryBudgetNow()` on every call, on any GPU.

0.6 already has:
- `TextureCache::UpdateMemoryBudget()` (`texture_cache_memory.cpp:43`) computes the marks once, in
  the constructor (`texture_cache.cpp:45`), from `Instance::GetTotalMemoryBudget()`. That figure is
  fixed at startup (`instance.cpp:589-621`: the budget minus `min(budget/8, 1 GB)`).
- `GarbageCollectImages()` (`texture_cache_memory.cpp:157`) re-derives the marks from
  `GetDeviceMemoryBudgetNow()` (70/85/95 %) only for integrated GPUs or when
  `BB_GC_BUDGET_MB` is set (`:163-170`).
- Once a second, on discrete GPUs, usage >= 92 % of the live budget sets `vram_short_until`
  (`:180-188`). That only shortens image ages (evict by submissions instead of by seconds,
  `:221-224`). It does not move the marks.
- `NoteVramShort()` (`:141`) is also called by the buffer cache when an allocation fails
  (`buffer_cache.cpp:1767`).

Gap (partial): on a discrete 4 GB card the marks stay at their start-up values. Estimated for a
~3.6 GB reported budget: pressure about 1.5 GB (the floor `DefaultPressureMemory`), critical
3 GB (`DefaultCriticalMemory`). When the desktop or another process takes 1 GB, the live budget
falls to ~2.6 GB but critical stays at 3 GB, so the aggressive tier (160-tick age, 40 deletions,
emergency pass) is never reached before allocations start to fail. The 92 % rule is the only
reaction, and it does not make the collector more aggressive, only less patient.

Ported (this branch): `texture_cache_memory.cpp:188-200` (now). The once-a-second block sets
`pressure = min(start_pressure, 85 % of live budget)` and
`critical = min(start_critical, 95 % of live budget)`. `min` means a budget that falls pulls the
marks down and a recovery puts them back, but a large card never gets marks above what 0.6
already chose, so image quality on 8 GB+ cards is unchanged. The start-time marks are kept in
`start_pressure_gc_memory` / `start_critical_gc_memory` (`texture_cache.h`). The trigger mark is
left alone (it is 0 on discrete GPUs). Switch: `BB_GC_LIVE_BUDGET=0` keeps the start-time marks.

Not ported, only noted: the old branch's `TextureCache::ReserveForImage`
(`texture_cache.cpp:1094` in the old tree): before creating an image that would pass the budget
it frees clean, idle images first. 0.6 has no equivalent. Its call site is the image creation
path (`gpu/textures/image.cpp`, another agent's file), so it is a follow-up there: call a
`ReserveForImage(bytes, begin, end)` before `HostImage::Create`, skipping GPU-written images
(`SafeToDownload()`) and images overlapping the new range. `BB_IMAGE_HEADROOM_MB` (256) was its knob.

## 2. Device-local staging ring: keep 64 MiB, trim after 5 s (1 s when tight)

Old: `StagingBufferPool::TickFrame/TrimRing` kept 64 MiB of the DeviceLocal ring and freed blocks idle
for 5 s, 1 s when `usage + 640 MiB > budget`.

0.6 has: `StagingBufferPool::TrimIdle()` (`staging_pool.cpp:206`, was `:163`): all three memory
types idle for `IdleFrames = 3000` (`:27`), and a keep value only for HostUncached
(`BB_STAGING_KEEP_MB`, 512). DeviceLocal keeps 0, but the idle time is the same ~30 s as the host
memory, with no reaction to pressure. DeviceLocal staging is real VRAM: used by the detiler
(`detiler.cpp:212, :241`) and `runtime.cpp:502`.

Gap (full): no 64 MiB keep, no 5 s idle, no pressure reaction. An upload burst leaves up to
hundreds of MB of 16 MiB DeviceLocal segments in VRAM for 30 s.

Ported: `staging_pool.cpp` `UpdatePressure()` (`:187`) and `TrimIdle()` (`:206`). DeviceLocal keeps
`DeviceKeepBytes` (64 MiB = 4 segments) and its segments and whole buffers go after 5 s idle, 1 s
when `vram_tight` (`usage + 640 MiB > GetDeviceMemoryBudgetNow()`, checked every 16th tick, discrete
GPUs only). One difference from the old code: in 0.6 `TickFrame` runs once per *guest submission*
(`rasterizer.cpp:1221-1222`, hundreds a second), not per displayed frame, so the old 300/60 "frames"
would be about 1 s / 0.1 s. The idle time is therefore in seconds, converted with a
submissions-per-second figure measured once a second (`frames_per_second`). Switch:
`BB_STAGING_PRESSURE_TRIM=0` restores the old 0.6 behaviour (keep 0, 3000 ticks).

## 3. Pure VRAM manager model and tests

0.6 does not have `vram_manager.h` or `test_vram_manager.cpp`. Ported unchanged except for the
include path: `gpu/vulkan/vram_manager.h` (header only, no Vulkan) and `tests/test_vram_manager.cpp`
(fail-Nth fault injection, seeded random scenarios). CMake target `vram-manager-test`
(`gpu/CMakeLists.txt`, in the explicit test targets block, `EXCLUDE_FROM_ALL`, `-UNDEBUG -Wall
-Wextra -Werror`). The model is not wired into the renderer; it is a specification the allocation
fallback and residency work can be checked against.

## 4. Image quality with `upscaler=fsr3, preset=3 (Performance)` at 1920x1080 (review only)

Why it looks soft:
1. Preset 3 renders at half size in each axis: 960x540 for a 1920x1080 output. The scale table is
   `{1.0, 1.5, 1.7, 2.0, 3.0}` (`upscale/scene_resolution.h:13-16`, `shim/bbport_settings.cpp:427`),
   applied at `vk_temporal_upscaler.cpp:436`. That is only 25 % of the output pixels; FSR 3 at 2x
   is a noticeably soft mode by design. It is the main cause.
2. Scaled presets upscale the game's already-tonemapped LDR frame, not the HDR scene
   (`vk_temporal_upscaler.cpp:550`). Bloom, blur and other post effects run at 960x540 and are
   then magnified.
3. Texture LOD bias is `log2(render/output)` = -1.0 at preset 3, but only for draws with at least
   five render targets, the G-buffer (`raster_bind.cpp:288-300`, `vk_temporal_upscaler.cpp:1499`).
   Forward and transparent passes are not biased. Anisotropy follows the guest's sampler only
   (`textures/sampler.cpp:15-18`, `:41-43`).
4. Sharpening is RCAS at 0.3 by default (`shim/bbport_settings.h:97-98`), capped at 1.0 for FSR
   (`vk_temporal_upscaler.cpp:1339, :2113`); values above 1 need `ExtraSharpen` (`:917`).
5. The reactive mask is off by default (`bbport_settings.h:100`); transparencies and particles
   ghost or smear.
6. Final blit to the swapchain is `Filter::eLinear` (`render/presenter.cpp:546`); harmless when
   the window equals the output, soft if it does not.

Cheap wins, in order:
- Use preset 1 (Quality, 1280x720, 1.5x) or 2 (Balanced, 1130x636). Even Quality is below native
  1080p in pixels, so the scene proxy targets do not grow past the native-size VRAM cost. This
  needs no code change (`BB_UPSCALE_PRESET`, `bbport.ini`, or the menu). Note that a preset
  change may need a restart when `BB_RENDER_RES` is set (`bbport_settings.cpp:324-336`).
- On an RTX 3050 Ti, try the DLSS provider (`upscale/vk_dlss.cpp`; `bbport_settings.h:20` lists
  the provider names) instead of FSR 3: usually better reconstruction at 2x (not tested here). Needs the DLSS bridge of this build to
  work.
- Raise the mip bias coverage to forward passes, or force anisotropy 8x-16x for scene samplers
  when an upscaler is active (`sampler.cpp:15` plus `raster_bind.cpp:290`); texture sampling cost
  is small on this GPU.
- Turn the reactive mask on in the menu and try sharpness 0.5-0.7.
- VRAM side: a lower preset also shrinks the scene proxy targets
  (`vk_scene_resolution.cpp`), so preset 3 saves VRAM; raising to preset 1 costs about
  (1280x720)/(960x540) = 1.8x the proxy size. Measure before and after.

## What is verified and what is not

Compiled with `-fsyntax-only` using the flags from the 0.6 `build.ninja` for
`texture_cache_memory.cpp` and `staging_pool.cpp`; the model test builds with its CMake flags
and passes. The collector and staging changes have not been run, not even in the real game: the
thresholds (85 %, 95 %, 640 MiB, 5 s/1 s, 64 MiB) are copied from the old branch, whose
effect was measured on its own code, not on the 0.6 renderer.
