![banner](banner.png)

# iGPU Optimizer

Lightweight Fabric 1.20.1 optimization mod built for integrated GPUs (Intel Iris Xe, AMD Vega, etc.).

## What it does
- Forces Fast graphics + disables smooth lighting and entity shadows
- Entity culling: skips rendering entities outside camera frustum or beyond configurable distance
- Caps particle rendering per frame
- Disables fog to reduce overdraw
- JSON config with hot-reload

## Results

Tested on **Intel Iris Xe** (1920x1050), Fabric 1.20.1, 120 FPS cap.

| Location | Vanilla FPS | With Mod | FPS Gain | Tick Time (ms) | Mem Allocation |
|----------|-------------|----------|----------|----------------|----------------|
| Village bell / plains | 49 | 117 | **+68 (+139%)** | 39 → 15 | 273 → 100 MB/s |
| Horses / pumpkins / plains | 48 | 109 | **+61 (+127%)** | 28 → 14 | 549 → 73 MB/s |
| Bamboo jungle | 48 | 87 | **+39 (+81%)** | 30 → 18 | 109 → 109 MB/s |

> Note: The village scene hit the 120 FPS cap with GPU at ~43%. Uncapped it can go higher.

### Before / After Screenshots

#### 1. Village bell / plains
| Vanilla (49 FPS) | With Mod (117 FPS) |
|------------------|--------------------|
| ![vanilla set 1](screenshots/set-1-v.png) | ![modded set 1](screenshots/set-1-m.png) |

#### 2. Horses / pumpkins / plains
| Vanilla (48 FPS) | With Mod (109 FPS) |
|------------------|--------------------|
| ![vanilla set 2](screenshots/set-2-v.png) | ![modded set 2](screenshots/set-2-m.png) |

#### 3. Bamboo jungle
| Vanilla (48 FPS) | With Mod (87 FPS) |
|------------------|--------------------|
| ![vanilla set 3](screenshots/set-3-v.png) | ![modded set 3](screenshots/set-3-m.png) |

## Config
Config file at `config/igpu-optimizer.json`. Changes apply within 1 second, no restart needed.

## License
GPL-3.0
