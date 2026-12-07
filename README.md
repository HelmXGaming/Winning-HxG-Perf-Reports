# Performance reports

Frame rates of Winning - HxG Build on players' PCs, sent by **Perf Logger** (the Winning Launcher's Performance report toggle, or Perf Logger.cmd).
Rendered fps leave out the first minute of each run (shaders being made); *shown* adds frame generation.
Reports are published here only when their sender chose to.

**2** runs from **1** PCs. Updated by itself when a report comes in.

## RTX 5070 Laptop GPU · AMD Ryzen 7 7840HS · 62 GB RAM (laptop)

| Date | Build | Preset | Picture | Rendered fps | Slowest tenth | Shown fps | ms a frame | Where | |
|---|---|---|---|--:|--:|--:|--:|---|---|
| 2026-12-07 | winning-larp-00af3db58 | Custom | Series X, 2560x1440, DLSS Auto | **25.2** | 18.2 | 25.2 | 39.7 | City Drive, Gas Station Shopping, The Y | [details](runs/2026-12-07_1906_laptop-rtx-5070-laptop-gpu_custom_35b22d.md) |
| 2026-12-07 | winning-larp-3d1a55a | Custom | Series X, 2560x1440, DLSS Performance, 2x FG | **19** | 13.4 | 38 | 52.9 | Complete Chaos | [details](runs/2026-12-07_0657_laptop-rtx-5070-laptop-gpu_custom_d915a2.md) |

---

Raw reports are in [`reports/`](reports/); these pages are made from them by `tools/pages.py`.
Only numbers, hardware names and settings are sent: no log text, folder paths or user names.
