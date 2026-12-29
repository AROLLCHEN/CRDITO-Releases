<p align="center">
  <img src="docs/images/crdito-flow.svg" width="100%" alt="CRDITO · Component Workbench">
</p>
<h1 align="center">嘉立创器件，从选型到原理图</h1>
<p align="center">在一张工作台上核对实物、符号、封装和 3D 模型。直接放进 Altium Designer 或 OrCAD Capture，也可以按 BOM 批量建库。</p>
<p align="center">
  <a href="https://github.com/AROLLCHEN/CRDITO-Releases/releases/download/v1.0.15/CRDITO-Setup-1.0.15-win-x64.exe"><strong>下载 Windows x64 版</strong></a>
  &nbsp;·&nbsp; <a href="docs/user-guide.md">使用指南</a>
  &nbsp;·&nbsp; <a href="https://github.com/AROLLCHEN/CRDITO/issues">问题反馈</a>
</p>
<p align="center"><sub><strong>简体中文</strong> &nbsp; · &nbsp; <a href="README.en.md">English</a> &nbsp; · &nbsp; <a href="README.ja.md">日本語</a></sub></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/crdito-dark.png">
    <img src="docs/images/crdito-light.png" width="100%" alt="STM32F030C8T6 的选料列表、封装尺寸和 AD 库导出入口">
  </picture>
</p>

### 挑一颗器件，试一遍完整流程

<table>
<tr><th width="33%">01 · 查找</th><th width="34%">02 · 核对</th><th width="33%">03 · 放置</th></tr>
<tr><td valign="top">搜索 <code>OPA2192IDR</code>，切换 A、B 单元，确认电源脚属于哪个单元。</td><td valign="top">打开封装尺寸，核对 1 脚、焊盘间距和 3D 朝向。底栏可选择工程库已有封装。</td><td valign="top">打开原理图页，按下方说明放置。没有连接 CAD 时，可先导出库文件。</td></tr>
</table>

<details>
<summary><strong>运放引脚布局示例</strong></summary>

查看 OPA4277UA 四运放的 A 单元，比较输入、输出和电源脚的标注位置。

<img src="docs/images/opa4277-ad.png" alt="OPA4277UA · AD" width="100%">
</details>

## 选料与预览

**知道型号，直接搜。** 用立创编号、制造商型号或关键词查找器件。比如输入 `C23922`，选中 STM32F030C8T6，核对封装、库存和阶梯价格，点击「数据手册」查看原厂资料。

**只有规格，从筛选开始。** 搜索框留空，点「筛选」，选择贴片电阻、0603 封装，再把阻值范围设为 1–10 kΩ。可以叠加品牌、库存、价格和数据手册条件，也能在本地库和收藏中筛选。

- **原理图**：切换 `U?A`、`U?B` 等单元，核对引脚名称和编号。自动显示模式下，电阻、电容等优先显示标称值，芯片保留功能引脚名。
- **PCB 封装**：点「尺寸 (mm)」查看外形，或用「工具 → 测量封装长度」量焊盘间距。测量可吸附中心、顶点和边缘，按 `Esc` 退出。
- **四视图**：并排查看实物图、原理图、PCB 封装和 3D 模型。转动模型或切换顶视、底视，检查 1 脚方向和引出位置。

## 在原理图中放置

### Altium Designer

打开工程中的 `.SchDoc`，在 CRDITO 底栏核对符号名和封装名。封装下拉框只列出当前选定库中的封装，可沿用工程库，也可指定其他 `.PcbLib`。

- **标准模式**：点「放置到 AD」，在原理图画布内双击开始定位，再单击落件。
- **轻量模式**：在「视图」中进入轻量模式，双击器件，移入 AD 画布，等器件跟随鼠标后单击落件。可开启「连续放置同一器件」，按 `Esc` 结束。

### OrCAD Capture 与 Allegro

首次使用或更换放置脚本时，先启动 Capture，在 CRDITO 的 Cadence 模式中选择 **库管理 → 注册 Capture 放置脚本**。轻量模式在右上角「…」中操作。保存工程，重启 Capture 并打开可编辑的原理图页。

以双运放 `OPA2192IDR` 为例：在预览中选 A，点「放置到 Capture」，单击放下 A 后，B 会自动跟随鼠标。只需要 B 时，先切到 B 再放置。按 `Esc` 可提前结束。

<p align="center">
  <img src="docs/images/opa2192-library-check.png" width="560" alt="OPA2192 双单元原理图与两种 PCB 封装"><br>
  <sub>OPA2192IDR · 上方是 Capture 的 A、B 单元，下方是 AD 与 Allegro 封装。按库文件回读结果重绘。</sub>
</p>

## 从 BOM 批量建库

右键将器件加入「待导出清单」，可以跨多次搜索收集型号。已有 Excel 清单时，复制包含 **立创编号** 或 **LCSC Part #** 表头的区域，打开「批量导出 → 粘贴 BOM」。软件按编号去重，跳过明确标记为 DNP 的行。

<table>
  <tr>
    <td width="37%" align="center"><img src="docs/images/compact-capture.png" alt="轻量模式 · Capture 放置"></td>
    <td width="63%" align="center"><img src="docs/images/batch-export.png" alt="批量导出 · AD 库与可选文件"></td>
  </tr>
  <tr>
    <td align="center"><sub>轻量模式 · Capture 放置</sub></td>
    <td align="center"><sub>批量导出 · AD 库与可选文件</sub></td>
  </tr>
</table>

| 目标 | 导出选项 |
| --- | --- |
| AD | 输出独立的 `.SchLib` 和 `.PcbLib`，合并到统一库，或追加到指定的一对库文件。 |
| Capture | 新建 `.olb` 或合并到已有库。合并前关闭目标库；软件先备份，不覆盖同名符号。 |
| Allegro | 启用本机编译，分别指定 `.dra`、`.pad` 和可选 `.psm` 的目录。未安装 Cadence 时可导出 Capture XML 与 Allegro SKILL 源文件。 |
| 附加文件 | STEP 可单独保存。AD 导出还可选择原始符号与封装 JSON，或下载有直链的规格书 PDF。 |

Cadence 默认与 AD 使用同一份嘉立创专业版焊盘和丝印数据。需要按标准重新计算时，可选 **IPC-7352**。制造前请按数据手册复核焊盘、孔槽、极性和模型方向。

## 管理已有器件库

从 **库管理 → 添加本地库文件** 引用已有库。打开符号库先看原理图，打开封装库直接看焊盘和丝印。移除引用不会删除原文件。

- 一个 OLB 可以关联多个封装目录。若不同目录中有同名封装，可按完整路径为单个器件指定预览对象，不会改写源库。
- 已下载的完整器件可从本地缓存复用。常用型号可按项目分类收藏，也可从「基础元器件」选取电阻、电容、二极管、连接器等。
- 「导出历史」可按编号、目录或文件名查找结果，打开输出目录，或把器件重新加入待导出清单。

<details>
<summary><strong>安装与运行环境</strong></summary>

Windows 10/11 x64，安装需管理员权限。安装包内含 .NET 运行时、转换工具及 AD 扩展，不含 EDA 软件和许可。安装时若 AD 已打开，请保存工程并重启 AD。直接放置和 Cadence 本机编译需要对应软件及许可。

</details>

<details>
<summary><strong>快捷键与工程工具</strong></summary>

按 `Ctrl+F` 聚焦搜索框。按住 `Ctrl` 点击可配置的顶部菜单项，可以修改快捷键并检查冲突。打开「工具 → 开关电源计算器」，可按 Buck、Boost 或反相 Buck-Boost 拓扑估算电感和输出电容，并查看公式、纹波及 ESR 的影响。

</details>

<details>
<summary><strong>主题与屏幕适配</strong></summary>

在「设置 → 外观主题」中选择浅色、深色、青瓷、暖砂、深海、鸢尾或跟随系统。大屏可拉宽列表，小屏可进入轻量模式与 CAD 并排使用。

</details>

---

<p align="center">
  <a href="CHANGELOG.md">更新记录</a> · <a href="LICENSE">软件许可</a> · <a href="docs/THIRD-PARTY-NOTICES.md">第三方声明</a><br>
  <sub>© 2026 AROLLCHEN · CRDITO 是独立的互操作工具。请遵守数据提供方条款，随附的 npnp 3.1.0 修改版受非商业许可约束。</sub>
</p>
