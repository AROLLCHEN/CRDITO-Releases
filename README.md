<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="src/Lcsc2Ad.App/Assets/Crdito-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="src/Lcsc2Ad.App/Assets/Crdito.svg">
    <img src="src/Lcsc2Ad.App/Assets/Crdito.svg" width="104" height="104" alt="CRDITO Logo">
  </picture>
  <h1>CRDITO</h1>
  <p><strong>面向 Altium Designer 和 Cadence 的嘉立创器件库工具</strong></p>
  <p>按型号或规格选料，核对符号、封装和 3D 模型，直接放置或批量建库。</p>
  <p>
    简体中文 · <a href="README.en.md">English</a> · <a href="README.ja.md">日本語</a>
  </p>
  <p>
    <a href="https://github.com/AROLLCHEN/CRDITO-Releases/releases/latest"><img src="https://img.shields.io/github/v/release/AROLLCHEN/CRDITO-Releases?display_name=tag&style=flat-square&color=0969da" alt="最新版本"></a>
    <a href="https://github.com/AROLLCHEN/CRDITO-Releases/releases"><img src="https://img.shields.io/github/downloads/AROLLCHEN/CRDITO-Releases/total?style=flat-square&color=1f883d" alt="下载量"></a>
    <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?style=flat-square" alt="Windows 10/11">
    <img src="https://img.shields.io/badge/EDA-Altium%20%7C%20Cadence-a35c00?style=flat-square" alt="Altium Designer / Cadence">
    <img src="https://img.shields.io/badge/license-Proprietary-555?style=flat-square" alt="专有许可证">
  </p>
  <p>
    <a href="https://github.com/AROLLCHEN/CRDITO-Releases/releases/download/v1.0.14/CRDITO-Setup-1.0.14-win-x64.exe"><strong>下载 CRDITO 1.0.14</strong></a>
    ·
    <a href="https://github.com/AROLLCHEN/CRDITO-Releases/releases/latest">查看发行说明</a>
  </p>
</div>

## 快速开始

1. 下载上方 **Windows x64 安装包**。支持 Windows 10/11，内含 .NET 运行时和转换工具。安装需管理员权限，可自选安装目录。
2. 在顶栏选择 **AD** 或 **Cadence**。搜索立创编号或型号，例如 `C110074`；没有具体型号时，直接点“筛选”，按品类、规格、库存或价格缩小范围。
3. 在四视图中核对实物图、原理图、封装和 3D 模型。可切换符号单元、测量焊盘间距，也可右键加入待导出清单。

| 目标 | 放置 | 导出 |
| --- | --- | --- |
| Altium Designer | 打开可编辑的 SchDoc，点“放置到 AD”，再双击画布开始定位。轻量模式可双击器件，移入画布后单击落件。 | 独立生成或合并到 `.SchLib`、`.PcbLib`，无需启动 AD。 |
| OrCAD Capture / Allegro | 打开原理图页，点“放置到 Capture”。确认当前单元后自动挂载下一单元，按 `Esc` 结束。 | 导出 Capture XML 和 Allegro SKILL；本机编译可分别保存 `.olb`、`.dra`、`.psm`、`.pad` 和 STEP。 |

> **升级到 1.0.14 后使用 Capture**：先启动 Capture，在 CRDITO 的 Cadence 模式中点 **库管理 → 注册 Capture 放置脚本**（轻量模式点 **…**）。保存工程并重启 Capture。仅安装新版不会替换当前会话已加载的脚本。

安装程序会尝试注册 AD 扩展，安装后请重启已打开的 AD。直接放置和 Cadence 原生编译需要相应的 EDA 软件与许可，安装包不含这些软件。

## 1.0.14 更新

- **多单元放置**：修复上一单元的鼠标松开事件误停下一单元的问题。运放符号给输入、输出、电源和单元字母分别留出空间。
- **封装一致性**：Cadence 默认与 AD 使用同一份嘉立创专业版封装数据，保留焊盘方向、丝印线宽和极性标记。需要重新计算焊盘时可选 IPC-7352。
- **库管理**：引用现有库文件，为一个 OLB 关联多个封装目录。选料时可直接查看引脚表、参数和匹配的封装。
- **批量导出**：可粘贴 BOM、加入常用基础器件、查看导出历史。STEP、规格书和源数据可按导出模式选取。

<p align="center">
  <img src="docs/images/opa2192-library-check.png" width="730" alt="OPA2192 的 Capture 双单元符号与 AD、Allegro 封装对照"><br>
  <sub>OPA2192IDR：由 OLB、PcbLib 和 DRA 回读数据重绘，非编辑器截图。制板前请对照数据手册核查实际库文件。</sub>
</p>

[详细操作指南](docs/user-guide.md) · [更新记录](CHANGELOG.md) · [反馈问题](https://github.com/AROLLCHEN/CRDITO/issues)

## 数据与许可

在线查询和导出按需获取器件数据。请遵守数据来源及相关权利人的使用条款。CRDITO 是独立的互操作工具，未获上述厂商赞助或背书。

© 2026 AROLLCHEN · [软件许可](LICENSE) · [第三方组件声明](docs/THIRD-PARTY-NOTICES.md)。随附的 npnp 3.1.0 修改版受非商业许可约束。
