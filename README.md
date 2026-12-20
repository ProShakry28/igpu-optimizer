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
Tested on Intel Iris Xe (1920x1050):
- Before: 49 FPS
- After: 112 FPS (VSync off)

## Config
Config file at `config/igpu-optimizer.json`. Changes apply within 1 second, no restart needed.

## License
GPL-3.0
