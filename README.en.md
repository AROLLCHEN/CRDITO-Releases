<p align="center">
  <img src="docs/images/crdito-flow.svg" width="100%" alt="CRDITO · Component Workbench">
</p>
<h1 align="center">From an LCSC part number to a placed symbol</h1>
<p align="center">Inspect the product photo, schematic, footprint and 3D model together. Place in Altium Designer or OrCAD Capture, or turn a BOM into a library.</p>
<p align="center">
  <a href="https://github.com/AROLLCHEN/CRDITO-Releases/releases/download/v1.0.16/CRDITO-Setup-1.0.16-win-x64.exe"><strong>Download x64</strong></a>
  &nbsp;·&nbsp; <a href="docs/user-guide.md">Guide (中文)</a>
  &nbsp;·&nbsp; <a href="https://github.com/AROLLCHEN/CRDITO/issues">Issues</a>
</p>
<p align="center"><sub><a href="README.md">简体中文</a> &nbsp; · &nbsp; <strong>English</strong> &nbsp; · &nbsp; <a href="README.ja.md">日本語</a></sub></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/crdito-dark.png">
    <img src="docs/images/crdito-light.png" width="100%" alt="STM32F030C8T6 results, footprint dimensions and AD library export">
  </picture>
</p>

### Try a dual op amp

<table>
<tr><th width="33%">01 · Find</th><th width="34%">02 · Inspect</th><th width="33%">03 · Place</th></tr>
<tr><td valign="top">Search for <code>OPA2192IDR</code>. Switch between A and B to check which unit carries the supply pins.</td><td valign="top">Check pin 1, pitch and model orientation. Pick a footprint from the project library in the bottom bar.</td><td valign="top">Open a schematic sheet and follow the steps below. Without a connected editor, export the libraries first.</td></tr>
</table>

<details>
<summary><strong>Op amp pin layout</strong></summary>

Unit A of an OPA4277UA: separate input, output and supply labels.

<img src="docs/images/opa4277-ad.png" alt="OPA4277UA · AD" width="100%">
</details>

## Finding and inspecting parts

**Know the part number?** Search by LCSC ID, manufacturer part number or keyword. Try `C23922` to see the STM32F030C8T6 package, stock and price breaks. Select **数据手册** to open the datasheet.

**Starting with a specification?** Leave search blank and open **筛选**. Select chip resistors, choose 0603 and set the resistance range to 1–10 kΩ. Combine filters for brand, stock, price and datasheet availability. Filters also work on your local library and favorites.

- **Schematic:** Switch between units such as `U?A` and `U?B`. Automatic display favors nominal values for passives and functional pin names for ICs.
- **Footprint:** Select **尺寸 (mm)** for overall dimensions. Use **工具 → 测量封装长度** to measure pad spacing. Snap to centers, corners and edges, then press `Esc` to exit.
- **Four views:** Compare the product photo, schematic, footprint and 3D model. Rotate the model or switch to the top or bottom view to inspect pin 1 and lead orientation.

## Placing parts

### Altium Designer

Open a project `.SchDoc`. Check the symbol and footprint names in the bottom bar. The footprint list is limited to the selected library. Use the project library or choose another `.PcbLib`.

- **Standard mode:** Choose **放置到 AD** and double-click the schematic canvas to start positioning. Click to place.
- **Compact mode:** Switch via **视图**, double-click the part, move onto the AD canvas and click once the part follows the pointer. For repeated copies of the same part, enable **连续放置同一器件**. Press `Esc` to stop.

### OrCAD Capture and Allegro

To register or replace the placement script, start Capture and select Cadence in CRDITO. Choose **工具 → 注册 Capture 放置脚本** (under **…** in compact mode). Save your design, restart Capture and open an editable schematic page.

For the dual op amp `OPA2192IDR`, preview A and select **放置到 Capture**. Click to place A and pick up B automatically. To place only B, start from its preview. Press `Esc` to stop early.

<p align="center">
  <img src="docs/images/opa2192-library-check.png" width="560" alt="OPA2192 Capture sections and two PCB footprints"><br>
  <sub>OPA2192IDR · Capture units A and B above the AD and Allegro footprints. Redrawn from OLB, PcbLib and DRA readback.</sub>
</p>

## Building libraries from a BOM

Right-click a result to queue it across searches. To import a spreadsheet selection, copy a range including the **LCSC Part #** or **立创编号** header and choose **批量导出 → 粘贴 BOM**. Duplicate IDs are consolidated and rows explicitly marked DNP are skipped.

<table>
  <tr>
    <td width="37%" align="center"><img src="docs/images/compact-capture.png" alt="Compact mode · Capture placement"></td>
    <td width="63%" align="center"><img src="docs/images/batch-export.png" alt="Batch export · AD libraries and optional files"></td>
  </tr>
  <tr>
    <td align="center"><sub>Compact mode · Capture placement</sub></td>
    <td align="center"><sub>Batch export · AD libraries and optional files</sub></td>
  </tr>
</table>

| Output | Options |
| --- | --- |
| AD | Create standalone `.SchLib` and `.PcbLib` files, merge into a shared library or append to a specific pair of files. |
| Capture | Create an `.olb` or merge into an existing one. Close the destination first. CRDITO backs it up and does not overwrite symbols with the same name. |
| Allegro | Enable local compilation and select separate folders for `.dra`, `.pad` and optional `.psm` files. Without Cadence, export Capture XML and Allegro SKILL source. |
| Extras | Save STEP separately. AD export also offers raw symbol and footprint JSON and datasheet PDFs where direct links exist. |

Cadence defaults to the same EasyEDA Pro pad and silkscreen geometry as AD. The alternative preserves the source pads and adjusts silkscreen and courtyard geometry. Verify pads, slots, polarity and model orientation against the datasheet before fabrication.

## Working with existing libraries

**Personal library.** AD and Cadence share one catalog. Successful placements and exports add parts to it. Browsing and previewing parts leave the catalog unchanged. Under **库文件 → 添加**, select multiple folders or paste paths from a spreadsheet.

**Private library.** Open **私有库** and select a synced folder, sign in to GitHub in your browser, or connect via WebDAV. For GitHub, install Git Credential Manager with Git for Windows and select a writable private repository. To restrict access to one repository, use a fine-grained token with Contents read and write permissions. Click **同步总库** on each computer to exchange missing parts and versions. This is a manual operation. Connecting only reads the directory.

Use **库管理 → 添加本地库文件** to reference a library. Symbol files open in the schematic view; footprint files show pads and silkscreen. Removing a reference leaves the original file intact.

- Link multiple footprint folders to one OLB. Resolve duplicate names by selecting the full path for that part's preview, without rewriting the source library.
- Reuse complete parts from the local cache. Organize favorites by project or pick resistors, capacitors, diodes and connectors from the basic parts list.
- Search export history by part ID, folder or filename. Open the output folder or return selected parts to the export queue.

<details>
<summary><strong>Installation and requirements</strong></summary>

Windows 10/11 x64. Run the installer as administrator. It includes the .NET runtime, conversion tools and AD extension. Restart AD if it was open during installation. Interactive placement and native Cadence builds require your own EDA software and licenses.

</details>

<details>
<summary><strong>Keyboard shortcuts and design tools</strong></summary>

Press `Ctrl+F` to search. Hold `Ctrl` and click a configurable menu command to change its shortcut and check for conflicts. The power calculator under **工具** estimates inductance and output capacitance for buck, boost and inverting buck-boost converters, with equations, ripple and ESR contributions.

</details>

<details>
<summary><strong>Appearance and screen sizes</strong></summary>

Choose Light, Dark, Jade, Sand, Ocean, Iris or the Windows setting in Settings → Appearance. Resize the result pane or dock the compact sidebar beside your editor.

</details>

---

<p align="center">
  <a href="CHANGELOG.md">Changelog</a> · <a href="LICENSE">License</a> · <a href="docs/THIRD-PARTY-NOTICES.md">Third-party notices</a><br>
  <sub>© 2026 AROLLCHEN · CRDITO is independent of the named vendors. Observe data provider terms.</sub>
</p>
