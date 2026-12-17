# 0 KB LUT Closed-Form Analytic Subsurface Scattering

**[Open Interactive Lossless Project Page (PNG Sliders, 400% Crops, FLIP Maps & Raw CSV) &rarr;](https://mofan20040518-crypto.github.io/analytic-4d-sss/)**

A memoryless (**0 KB LUT**), zero-neural-network, closed-form analytic subsurface scattering method verified across both real-time native 4K rendering and unmodified offline C++20 `pbrt-v4`.

![Native 4K Sponza + 48 Translucent Statues](assets/sponza48_hero_4d.png)

## Verified Benchmarks (RTX 4090 Laptop, Zero Denoiser)

### 1. Real-Time Native 4K (`3840x2160`, Khronos Sponza + 48 Heterogeneous Statues)

| Mode | Avg FPS | 1% Low FPS | Total GPU (ms) | Extra SSS VRAM |
|---|---:|---:|---:|---|
| No SSS (Opaque Baseline) | 385.4 | 282.0 | 2.60 | 0 KB |
| 2-Pass Screen-Space SSSS | 207.8 | 152.2 | 4.81 | +64 MB RT (Halo Blur) |
| Real-Time Random-Walk 12-spp | 172.4 | 70.7 | 5.80 | 0 KB (Noisy) |
| Real-Time Random-Walk 64-spp | 80.8 | 37.5 | 12.37 | 0 KB (Heavy) |
| **Ours: 0 KB Analytic SSS** | **363.1** | **265.3** | **2.75** | **0 KB (Zero Noise)** |

- **1.75x** faster than 2-Pass SSSS (eliminates +64 MB blur RT and silhouette halo bleeding).
- **4.49x** faster than Random-Walk 64-spp (**7.07x** 1% Low).
- Full-frame audit vs. 512-spp accumulated reference: **PSNR 35.15 dB**.
- Raw per-frame GPU frame-time log: [`data/sponza_48statues_4k_frametime.csv`](data/sponza_48statues_4k_frametime.csv).

### 2. Offline Unmodified C++20 `pbrt-v4` (Same Lighting & Optical Params, Unified ACES from Linear EXR)

- **Jade Dragon (`640x640` vs. 1024-spp VolPath GT):** **2.20x** equal-sample (128 spp), **3.97x** equal-FLIP (`5.11 s` vs. `20.30 s`), **10.21x** equal-RMSE (`5.11 s` vs. `52.16 s`). At 5 s: `LDR-FLIP 0.0925 / RMSE 0.0542` outperforms official 52.3 KB Tabulated LUT (`0.1038 / 0.0937`).
- **Blind Emerald Bunny (`448x448` vs. 512-spp GT):** **3.01x** equal-sample (64 spp, `3.63 s` vs. `10.92 s`), beating official Tabulated LUT on both `LDR-FLIP` (`0.1442` vs. `0.1612`) and `RMSE` (`0.1082` vs. `0.1344`).

![PBRT-v4 Convergence Curves & Blind Generalization](assets/pbrt4_pareto_frontier.png)

### 3. Core Properties

- **0 KB lookup memory** and **zero neural weights** (pure closed-form evaluation).
- **Formally verified stability:** interval-arithmetic verified strictly pole-free, non-negative (zero NaN/Inf/fireflies), white-furnace passive (`<= 1.0`), reference accuracy `< 1/255`.
- **Cross-engine verified:** `8.24x` faster than a 4 MB 4D LUT; `1.42x` faster in Blender Cycles (256 spp); eliminates the screen-space SSSS pass in Unreal Engine 5 multi-character scenes.

## Custom-Asset Blind Verification & Contact

The closed-form formulation is currently proprietary and not publicly disclosed.

Skeptical of closed-source benchmarks? Send any public `.pbrt` / `.obj` scene and optical parameters to **`mofan20040518@gmail.com`**—we will run unmodified `pbrt-v4` vs. our build under the exact same settings and return raw linear `.exr` renders, timing logs, and NVIDIA FLIP maps for independent verification against your own stock `pbrt-v4` build. Controlled NDA evaluation is also available for studios and engine teams.
