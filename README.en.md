<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="src/Lcsc2Ad.App/Assets/Crdito-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="src/Lcsc2Ad.App/Assets/Crdito.svg">
    <img src="src/Lcsc2Ad.App/Assets/Crdito.svg" width="104" height="104" alt="CRDITO Logo">
  </picture>
  <h1>CRDITO</h1>
  <p><strong>JLC / LCSC parts for Altium Designer and Cadence</strong></p>
  <p>Find parts by specifications, check the symbol, footprint and 3D model, then place or export them.</p>
  <p>
    <a href="README.md">简体中文</a> · English · <a href="README.ja.md">日本語</a>
  </p>
  <p>
    <a href="https://github.com/AROLLCHEN/CRDITO-Releases/releases/latest"><img src="https://img.shields.io/github/v/release/AROLLCHEN/CRDITO-Releases?display_name=tag&style=flat-square&color=0969da" alt="Latest release"></a>
    <a href="https://github.com/AROLLCHEN/CRDITO-Releases/releases"><img src="https://img.shields.io/github/downloads/AROLLCHEN/CRDITO-Releases/total?style=flat-square&color=1f883d" alt="Downloads"></a>
    <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=flat-square" alt="Windows 10/11">
    <img src="https://img.shields.io/badge/EDA-Altium%20%7C%20Cadence-a35c00?style=flat-square" alt="Altium Designer / Cadence">
    <img src="https://img.shields.io/badge/license-Proprietary-555?style=flat-square" alt="Proprietary license">
  </p>
  <p>
    <a href="https://github.com/AROLLCHEN/CRDITO-Releases/releases/download/v1.0.14/CRDITO-Setup-1.0.14-win-x64.exe"><strong>Download CRDITO 1.0.14</strong></a>
    ·
    <a href="https://github.com/AROLLCHEN/CRDITO-Releases/releases/latest">Release notes</a>
  </p>
</div>

## Quick start

1. Download the **Windows x64 installer** above. It includes the .NET runtime and conversion tools for Windows 10/11. Run as administrator and choose the installation folder.
2. Select **AD** or **Cadence**. Search by LCSC ID (try `C110074`) or part number, or use the filter without a keyword to narrow results by category, parameters, stock and price.
3. Compare the product photo, schematic, footprint and 3D model. Switch between units, measure pad spacing or right-click a result to queue it for export.

| Target | Placement | Export |
| --- | --- | --- |
| Altium Designer | Open a SchDoc, select “放置到 AD” and double-click the canvas to start. In compact mode, double-click the part, move onto the canvas and click to place it. | Create or merge `.SchLib` and `.PcbLib` libraries without running AD. |
| OrCAD Capture / Allegro | Open an editable schematic page and select “放置到 Capture”. Place one unit to pick up the next. Press `Esc` to stop. | Export Capture XML and Allegro SKILL, or use local tools to save `.olb`, `.dra`, `.psm`, `.pad` and STEP separately. |

> **Capture users upgrading to 1.0.14:** Start Capture, switch CRDITO to Cadence and choose **库管理 → 注册 Capture 放置脚本** (under **…** in compact mode). Save your design and restart Capture. Installing CRDITO alone does not reload a running session’s script.

The installer attempts to register the AD extension. Restart AD if it was running. Interactive placement and native Cadence compilation require the corresponding EDA tools and licenses, sold separately.

## What's new in 1.0.14

- **Multi-unit placement:** A late mouse release from the previous unit no longer cancels the next. Amplifier symbols leave room for power pins, signal labels and section letters.
- **Shared footprint geometry:** Cadence defaults to the same EasyEDA Pro pad and silkscreen data as AD. IPC-7352 remains an option for recalculated lands.
- **Local libraries:** Reference existing files, link multiple footprint directories to one OLB, and inspect pins, parameters and matching patterns.
- **Batch export:** Paste a BOM, add common parts, review export history and choose optional files according to the export mode.

<p align="center">
  <img src="docs/images/opa2192-library-check.png" width="730" alt="OPA2192 Capture sections and matching AD and Allegro land patterns"><br>
  <sub>OPA2192IDR redrawn from OLB, PcbLib and DRA readback, not an editor screenshot. Verify the native libraries against the datasheet before fabrication.</sub>
</p>

[User guide (Chinese)](docs/user-guide.md) · [Changelog](CHANGELOG.md) · [Report an issue](https://github.com/AROLLCHEN/CRDITO/issues)

## Data and licensing

Part data is retrieved on demand. Follow the terms of the data providers and rights holders. CRDITO is an independent interoperability tool, not sponsored or endorsed by the vendors named above.

© 2026 AROLLCHEN · [License](LICENSE) · [Third-party notices](docs/THIRD-PARTY-NOTICES.md). The modified npnp 3.1.0 backend is subject to its non-commercial license.
