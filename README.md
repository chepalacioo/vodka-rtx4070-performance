# VODKA 0.7.6 — RTX 4070 / Ryzen 5 7600X performance report

Community test of GTA VI with the Series X profile, comparing two gameplay sessions on the same PC. Tested December 16–17, 2026. This is an observational report, not an official benchmark or a controlled experiment.

## Results at a glance

| Gameplay session | Mean sampled FPS | Minimum sample | Maximum sample | Samples |
|---|---:|---:|---:|---:|
| A — ViceHook / ViceMenu loaded | 25.1 | 17.6 | 28.5 | 4 |
| B — no trainer load recorded (likely disabled) | 42.0 | 19.7 | 50.5 | 31 |

Session A averaged **40.3% lower FPS** than session B. The player reported substantial stuttering with the trainer installed, although its menu worked. The log also recorded repeated hitches around 170–190 ms in session A. Both measured sessions ended with a normal game-stopped log entry; neither recorded a crash during these samples.

**Important:** Session B does not explicitly confirm that all mods were disabled. Different gameplay scenes, session durations and warm-up conditions may affect the result. This comparison suggests a performance regression worth investigating; it does not establish that ViceHook or ViceMenu alone caused it.

## Test system

| Component | Value |
|---|---|
| CPU | AMD Ryzen 5 7600X (6 cores / 12 threads) |
| GPU | NVIDIA GeForce RTX 4070, 12 GB VRAM (12,010 MiB reported) |
| RAM | 32 GB DDR5-6000 (user-reported; pending verification) |
| OS | Windows 11, build 26300 (earlier diagnostic) |
| NVIDIA driver | 610.88 (earlier diagnostic; not reverified) |
| Game build | Xbox Series v1.0.2.1 |
| Launcher / runner | VODKA 0.7.6 |
| Runner build | 0f331e0875b1-20261216010048 |

## Graphics configuration

| Setting | Value |
|---|---|
| Preset | Custom |
| Console profile | Series X |
| Output resolution | 1920 × 1200 |
| Upscaler | DLSS — Ultra Quality (1472 × 928 internal resolution shown in launcher) |
| FPS limit | 60 |
| Frame generation | Off |
| Reflex | On |
| Reflex 2 Frame Warp | Off |
| Depth of field | Off |
| Motion blur | Off |
| MFG-Unlocker | Recommended off for stability; current toggle not independently verified |
| Hardware ray tracing | Not verified for these sessions |

The 60 FPS limit is a cap, not an achieved FPS value. The Series X profile was selected in the launcher. Previous troubleshooting included access violations (0xC0000005) and breakpoint exceptions (0x80000003). The player reported a stable session after tuning frame-generation-related options; the exact contribution of each change remains unknown.

## Trainer configuration

- Release: [ViceHook v0.12.0](https://github.com/0x000NULL/vicehook/releases/tag/v0.12.0).
- Package: ViceHook-0.12.0-windows-x64.zip.
- Native mod files: ViceHook.dll and ViceMenu.asi, copied to the VODKA native mods folder. Native mods enabled in the launcher when testing the trainer.
- Session A log: ViceHook.dll loaded; ViceMenu.asi was left to ViceHook for loading.
- Individual trainer features/toggles were not recorded. Do not assume a specific cheat was active.
- Session B: no trainer load entries found in the supplied log.

## Log-derived FPS samples

These are gameplay FPS samples, approximately five seconds apart. Menu samples were excluded. The mean is the arithmetic mean of logged samples, not a frame-weighted benchmark; minimum samples are not 1% lows. Relative sample index is used instead of personal log paths or absolute timestamps.

| Sample | A — trainer loaded | B — no trainer load recorded |
|---:|---:|---:|
| 1 | 27.7 | 19.7 |
| 2 | 26.6 | 35.4 |
| 3 | 17.6 | 38.8 |
| 4 | 28.5 | 45.6 |
| 5 | — | 46.9 |
| 6 | — | 46.4 |
| 7 | — | 46.4 |
| 8 | — | 46.1 |
| 9 | — | 45.8 |
| 10 | — | 46.2 |
| 11 | — | 46.0 |
| 12 | — | 41.7 |
| 13 | — | 36.8 |
| 14 | — | 39.9 |
| 15 | — | 47.4 |
| 16 | — | 47.3 |
| 17 | — | 47.7 |
| 18 | — | 47.6 |
| 19 | — | 36.4 |
| 20 | — | 36.3 |
| 21 | — | 35.0 |
| 22 | — | 36.4 |
| 23 | — | 47.7 |
| 24 | — | 45.0 |
| 25 | — | 33.5 |
| 26 | — | 35.4 |
| 27 | — | 40.7 |
| 28 | — | 50.5 |
| 29 | — | 43.7 |
| 30 | — | 43.3 |
| 31 | — | 46.9 |

## Next steps / reproducibility

1. Keep driver, game build, save, route, resolution and all VODKA settings fixed. Warm up shader caches before measuring.
2. Measure at least three runs each: native mods disabled; trainer loaded with menu closed; trainer loaded with menu open. Record trainer toggles and explicitly confirm mod loading in logs.
3. Capture average FPS, frame-time distribution, 1% lows, GPU utilization/VRAM and CPU utilization over equal durations.
4. Repeat with VODKA 0.7.7 separately; the launcher offered this update but it was not tested in the measurements above.
5. Compare Series S separately if desired, without changing other settings.

## Upstream projects

- [VODKA — skuza-oss/vodka](https://github.com/skuza-oss/vodka)
- [ViceHook / ViceMenu — 0x000NULL/vicehook](https://github.com/0x000NULL/vicehook)

This repository documents settings and performance observations only. No game files, mod binaries, full private logs, saves or personal system paths are included. Contributions with comparable, anonymized measurements are welcome via Issues.

## Resumen en español

En VODKA 0.7.6, con Ryzen 5 7600X, RTX 4070 y perfil Series X a 1920 × 1200, se obtuvieron 25,1 FPS de media con ViceHook/ViceMenu v0.12.0 cargado, frente a 42,0 FPS en una sesión sin registro de carga del trainer. La diferencia observada equivale a una caída del 40,3 %. Es una comparación preliminar: falta repetirla con idéntico recorrido, duración, ajustes y confirmación explícita de los mods desactivados.
