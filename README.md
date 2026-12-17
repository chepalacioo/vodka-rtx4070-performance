# VODKA 0.7.6 vs 0.7.7 — RTX 4070 / Ryzen 5 7600X performance report

Community test of GTA VI using the Series X profile, comparing three gameplay sessions on the same PC on December 16–17, 2026. This is an observational report, not an official benchmark or controlled experiment.

## Results at a glance

| Session | Runner | Trainer | Mean sampled FPS | Minimum sample | Maximum sample | Samples |
|---|---|---|---:|---:|---:|---:|
| A | 0.7.6 | ViceHook / ViceMenu 0.12.0 loaded | 25.1 | 17.6 | 28.5 | 4 |
| B | 0.7.6 | No trainer load recorded (likely disabled) | 42.0 | 19.7 | 50.5 | 31 |
| C | 0.7.7 | Off (user-reported; no trainer load in log) | **43.4** | 17.5 | **60.0** | 55 |

- **0.7.7 vs 0.7.6 (C vs B): +3.3% mean sampled FPS.** The player reported better perceived stability. Median sampled FPS was 42.2 in C vs 45.0 in B; therefore the increase in mean is not evidence of improvement in every aspect of performance.
- Session A averaged 40.3% lower FPS than session B, with repeated hitches around 170–190 ms. The trainer menu worked but the player reported significant stutter.
- All three sessions have a game-stopped log entry; no crash was recorded in these sessions.

**Important:** Session B does not explicitly confirm that all mods were disabled. Gameplay scenes, session lengths and warm-up conditions differed. These are exploratory observations, not proof of a causal update or trainer effect.

## Test system

| Component | Value |
|---|---|
| CPU | AMD Ryzen 5 7600X (6 cores / 12 threads) |
| GPU | NVIDIA GeForce RTX 4070, 12 GB VRAM (12,010 MiB reported) |
| RAM | 32 GB DDR5-6000 (user-reported; 0.7.7 log reports 31 GiB accessible; speed not verified) |
| OS | Windows 11, build 26300 (earlier diagnostic) |
| NVIDIA driver | 610.88 (confirmed in 0.7.7 log) |
| Game build | Xbox Series v1.0.2.1 |
| Launcher / runner | VODKA 0.7.6 and 0.7.7 |
| 0.7.6 runner build | 0f331e0875b1-20261216010048 |
| 0.7.7 runner build | 6a4f304a73eb-20261217013752 |

## Graphics configuration

| Setting | Value |
|---|---|
| Preset | Custom |
| Console profile | Series X |
| Output resolution | 1920 × 1200 |
| Upscaler | DLSS — Ultra Quality (1472 × 928 internal resolution shown in 0.7.6 launcher) |
| FPS limit | 60 |
| Frame generation | Off at session C startup; no generation change recorded |
| Reflex | On |
| Reflex 2 Frame Warp | Off |
| Depth of field | Off |
| Motion blur | Off |
| MFG-Unlocker | Recommended off for stability; actual toggle not independently verified |
| Hardware ray tracing | Exact user-facing setting not verified |

The 60 FPS limit is a cap, not an achieved average. Earlier troubleshooting included access violations (0xC0000005) and breakpoint exceptions (0x80000003). The player reported a stable session after tuning frame-generation-related options; the contribution of each change remains unknown.

## VODKA 0.7.7 — detailed observations

First gameplay sample to last: 4 min 54 s, after startup shader/pipeline work. 55 samples with more than 1,000 draws/frame were retained to exclude obvious menus and loading screens. The first sample, 17.5 FPS, includes the entry/loading transition; retaining it avoids hiding the initial performance cost.

| Metric | Result |
|---|---:|
| Mean sampled FPS (all retained samples) | 43.4 |
| Mean sampled FPS after first sample | 43.9 |
| Minimum sample after first sample | 33.4 |
| Median sampled FPS | 42.2 |
| Samples at or above 40 FPS | 32 / 55 |
| Maximum sampled FPS | 60.0 |
| Peak logged card memory | 8,200 MiB (~8.0 GiB) |
| Median of per-window p99 present intervals | 34.8 ms |
| Worst recorded present interval in retained windows | 648.3 ms (entry transition) |
| Hitch warnings in entire session | 8 (all around initial loading / entry) |
| Missing host pipeline drops per retained sample | 0 |
| Crash recorded | None |

All eight logged hitch warnings occurred around entry, with no further warnings after the first ~10 seconds of sampled gameplay. The per-window p99 statistic is not a global p99 or a 1% low. The 60 FPS peak is one gameplay-classified sample; it is not sustained 60 FPS.

### Shader replacement warning after update

Before this session the launcher reported a shader-replace integrity warning, even after shader preparation. A read-only comparison using per-file SHA-256 hashes found all 183 installed files identical to the locally downloaded 0.7.7 ZIP, with no missing, changed or extra files; the runner and launcher executables also matched that ZIP. The ZIP digest was not independently verified against the upstream release. Session C reported 96 usable replacement shaders and 0 refused. This suggests a potential verification or packaging issue, not proof of corruption or a launcher bug. Whether the warning disappeared after gameplay was not confirmed.

## Trainer configuration (0.7.6)

- Release: [ViceHook v0.12.0](https://github.com/0x000NULL/vicehook/releases/tag/v0.12.0).
- Package: ViceHook-0.12.0-windows-x64.zip.
- Native mod files: ViceHook.dll and ViceMenu.asi, copied to the VODKA native mods folder. Native mods enabled when testing the trainer in A.
- A log: ViceHook.dll loaded; ViceMenu.asi was left to ViceHook for loading.
- Individual trainer toggles were not recorded; do not assume specific cheats were active.
- B: no trainer load entries found. C: user chose not to use the trainer, and no ViceHook/ViceMenu load was recorded.

## Log-derived FPS samples

Approximately five seconds between measurements; menu samples were excluded. The mean is the arithmetic mean of logged samples, not a frame-weighted benchmark; minimum samples are not 1% lows. Rows index measurements within each session, not matched locations or times.

| Sample | A — 0.7.6 trainer | B — 0.7.6 no trainer load | C — 0.7.7 trainer off |
|---:|---:|---:|---:|
| 1 | 27.7 | 19.7 | 17.5 |
| 2 | 26.6 | 35.4 | 35.7 |
| 3 | 17.6 | 38.8 | 34.7 |
| 4 | 28.5 | 45.6 | 43.6 |
| 5 | — | 46.9 | 38.3 |
| 6 | — | 46.4 | 49.7 |
| 7 | — | 46.4 | 48.9 |
| 8 | — | 46.1 | 49.7 |
| 9 | — | 45.8 | 50.2 |
| 10 | — | 46.2 | 50.7 |
| 11 | — | 46.0 | 41.9 |
| 12 | — | 41.7 | 37.3 |
| 13 | — | 36.8 | 36.4 |
| 14 | — | 39.9 | 45.4 |
| 15 | — | 47.4 | 37.8 |
| 16 | — | 47.3 | 46.0 |
| 17 | — | 47.7 | 38.2 |
| 18 | — | 47.6 | 37.3 |
| 19 | — | 36.4 | 36.5 |
| 20 | — | 36.3 | 36.8 |
| 21 | — | 35.0 | 36.7 |
| 22 | — | 36.4 | 33.4 |
| 23 | — | 47.7 | 42.0 |
| 24 | — | 45.0 | 44.0 |
| 25 | — | 33.5 | 42.0 |
| 26 | — | 35.4 | 40.6 |
| 27 | — | 40.7 | 43.9 |
| 28 | — | 50.5 | 35.3 |
| 29 | — | 43.7 | 39.8 |
| 30 | — | 43.3 | 55.8 |
| 31 | — | 46.9 | 55.0 |
| 32 | — | — | 52.5 |
| 33 | — | — | 59.9 |
| 34 | — | — | 59.9 |
| 35 | — | — | 59.8 |
| 36 | — | — | 60.0 |
| 37 | — | — | 58.4 |
| 38 | — | — | 50.1 |
| 39 | — | — | 43.7 |
| 40 | — | — | 44.5 |
| 41 | — | — | 37.0 |
| 42 | — | — | 38.4 |
| 43 | — | — | 37.1 |
| 44 | — | — | 37.9 |
| 45 | — | — | 36.5 |
| 46 | — | — | 37.2 |
| 47 | — | — | 37.7 |
| 48 | — | — | 38.9 |
| 49 | — | — | 42.2 |
| 50 | — | — | 42.6 |
| 51 | — | — | 45.3 |
| 52 | — | — | 50.2 |
| 53 | — | — | 46.1 |
| 54 | — | — | 45.7 |
| 55 | — | — | 44.9 |

## Next steps / reproducibility

1. Keep driver, game build, save, route, resolution and all VODKA settings fixed. Warm caches before measuring.
2. Repeat each version for at least three equal-duration runs without native mods, and explicitly confirm mod status.
3. If testing the trainer again, separately test menu closed and open; record toggles and load status.
4. Capture frame-time distribution, 1% lows, GPU utilization/VRAM and CPU utilization.
5. Compare Series S and the hardware ray-tracing toggle separately, without changing other settings.

## Upstream projects

- [VODKA — skuza-oss/vodka](https://github.com/skuza-oss/vodka) ([0.7.6](https://github.com/skuza-oss/vodka/releases/tag/v0.7.6), [0.7.7](https://github.com/skuza-oss/vodka/releases/tag/v0.7.7))
- [ViceHook / ViceMenu — 0x000NULL/vicehook](https://github.com/0x000NULL/vicehook)

This repository documents settings and performance observations only. No game files, mod binaries, full private logs, saves or personal system paths are included. Contributions with comparable anonymized measurements are welcome via Issues.

## Resumen en español

Con Ryzen 5 7600X, RTX 4070, perfil Series X y resolución 1920 × 1200, VODKA 0.7.7 alcanzó 43,4 FPS promedio (55 muestras), frente a 42,0 FPS en 0.7.6 sin registro de carga del trainer y 25,1 FPS con ViceHook/ViceMenu 0.12.0. La mejora media observada es del 3,3 %. En la nueva sesión, los tirones registrados se limitaron al inicio y no se registraron crasheos. Los resultados son preliminares: falta repetir la prueba bajo condiciones idénticas.
