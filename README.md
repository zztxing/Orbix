<p align="center">
  <img src="assets/Orbix.png" width="112" alt="Orbix Icon" />
</p>

<h1 align="center">Orbix</h1>

<p align="center">
  <strong>专为 2D / 3D 设计师打造的 Windows 本地离线液态玻璃悬浮工作台</strong><br />
  macOS Sequoia 质感 · 原路径安全拖放 · 零云端依赖 · 极速窗口与文件切换
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.4-0A84FF?style=flat-square" alt="Version" />
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20x64-3B82F6?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/.NET-8.0%20WPF-512BD4?style=flat-square" alt=".NET 8" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20Offline-30D158?style=flat-square" alt="Offline" />
</p>

<p align="center">
  <a href="RELEASE_NOTES.md"><strong>📦 v1.0.4 发布说明</strong></a> ·
  <a href="https://zztxing.github.io/Orbix/"><strong>🌐 在线图文使用说明书</strong></a> ·
  <a href="USER_GUIDE.md">使用说明</a> ·
  <a href="DEVELOPMENT.md">开发文档</a>
</p>

---

![Orbix v1.0.4 界面导览](assets/screenshots/00-overview-annotated.png)

<p align="center"><sub>Windows 实机截图：顶部 4 按钮控制栏 · 左翼最近文件夹 · 中心悬浮球 · 右翼最近文件 · 底部高清应用 Dock</sub></p>

> **仓库说明**：本仓库为 Orbix 的公开文档仓库，托管 v1.0.4 的发布说明、图文使用说明书、使用指南与开发文档；安装包与源码包作为 [v1.0.4 Release 附件](https://github.com/zztxing/Orbix/releases/tag/v1.0.4) 提供下载（已于 2026-12-26 更新为优化版构建）。文中的构建命令需在 Orbix 源码包根目录执行。

## 本次优化更新（2026-12-26）

同一版本 `v1.0.4` 的优化构建已替换 Release 附件，新增 / 改进以下能力：

- **固定深色 / 浅色两种背景模式**：不再实时抓取桌面截图做 48px 高斯模糊，面板颜色不再随壁纸、网页或拖动位置串色；在「设置 → 外观 → 背景模式」里切换「深色模式 / 浅色模式」，旧主题值自动映射。
- **按钮与展开响应加速**：移除高开销抓屏与模糊、hover 阴影，展开动画缩短至 110–140ms、hover 动画 100–130ms；以鼠标捕获 + 4px 阈值替代阻塞式拖动；缓存最近项扫描、资源管理器窗口扫描与图标 ViewModel。单击到展开实测约 60ms。
- **双击固定**：双击中心球即可把展开状态固定下来，圆环右上角出现与圆环同款液态玻璃质感的**斜置蓝色图钉**（冰蓝到深钴蓝渐变 + 蓝色柔光）；此时鼠标移开、切走窗口或长时间无操作都不会收起。再次双击（或按 `Esc`）解除固定，恢复自动收起。
- **安装向导集成上手指引**：安装程序固定为 620×560 窗口，加装「上一步 / 下一步」3 页引导（收起态与展开态、单击与双击固定、拖动 / 右键 / `Alt + Space` / 深色浅色模式），随后进入安装设置；卸装注册表版本号同步修正为 1.0.4。

<p align="center">
  <img src="assets/screenshots/09-install-guide-01-overview.png" width="32%" alt="安装引导 1/3" />
  <img src="assets/screenshots/10-install-guide-02-double-click-pin.png" width="32%" alt="安装引导 2/3 双击固定" />
  <img src="assets/screenshots/11-install-guide-03-more.png" width="32%" alt="安装引导 3/3" />
</p>

<p align="center"><sub>安装向导 3 页操作引导（固定尺寸窗口，桌面安装时依次展示）</sub></p>

<p align="center">
  <img src="assets/screenshots/13-pin-visual-compare.png" width="46%" alt="固定态图钉视觉对比" />
  <img src="assets/screenshots/14-background-modes.png" width="50%" alt="背景固定深色 / 浅色模式对比" />
</p>

<p align="center"><sub>左：双击固定的玻璃质感蓝色图钉 · 右：背景固定深色 / 浅色模式效果（优化前 / 深色 / 浅色）</sub></p>

## 两种桌面形态（重要）

**未点击时，桌面上只有一个安静隐藏的悬浮圆环**——不会铺开任何文件夹、最近文件或应用快捷方式，也不遮挡正在进行的创作。只有点击圆环（或按 `Alt + Space`）后，工作台才以液态玻璃形态展开，显示顶部控制栏、左翼最近文件夹、右翼最近文件与底部应用 Dock；鼠标移出边界或 3.5 秒无操作后，又会自动平滑收起回那一颗圆环。

![Orbix 收起态与展开态对比](assets/screenshots/08-states-comparison.png)

<p align="center"><sub>左：默认收起态（仅隐藏圆环 + 悬停提示） · 右：点击后展开的工作台</sub></p>

- **收起态（默认）**：桌面零遮挡，只保留中心悬浮球（带常驻蓝色光晕与旋转流光，在纯黑壁纸上也清晰可见）；鼠标悬停时显示「点击展开/收起 · 双击固定展开 · 拖动移动 · 右键设置」提示，见 [原始实机截图](assets/screenshots/07-collapsed-idle.png)。
- **展开态（点击后）**：五个区域环绕悬浮球一次性呈现，支持悬停预览、原路径拖放、窗口保护与 Dock 应用切换，见 [界面导览](assets/screenshots/00-overview-annotated.png)。
- **固定展开态（双击后）**：双击中心球把展开状态锁定，圆环右上角显示蓝色玻璃图钉；鼠标移开 / 失焦 / 长时间无操作都不会收起，再次双击或按 `Esc` 恢复自动收起。

## 核心亮点

- **液态玻璃 UI 与固定双背景模式**：圆环、面板与图钉沿用同一套液态玻璃材质（渐变、高光与蓝色柔光）；面板背景固定为 **深色 / 浅色** 两套高对比度配色，不再抓屏模糊，因此不会随壁纸、网页或拖动位置串色，在纯白网页与深色软件界面上文字始终清晰锐利。
- **原路径安全拖放（P0）**：从「最近文件」直接拖拽素材到 **Blender / C4D / Photoshop / AE / PR** 时，严格输出原始磁盘绝对路径（`CF_HDROP` + `DragDropEffects.Copy`），绝不生成临时副本或缓存替换文件；清理缓存、退出或卸载绝不改动任何设计原件。
- **中心悬浮球与永久置顶守护**：单击展开 / 收起、**双击固定展开**（蓝色玻璃图钉标识，再次双击或 `Esc` 解除）、拖动自由定位、全局快捷键 `Alt + Space` 指针处唤出；内置单色冰蓝放射光波与常驻液态扫光，并配备无焦距置顶守护，始终保持在普通窗口之上而不抢占键盘焦点。
- **精细化文件夹管理**：左侧「最近文件夹」每行提供 **关闭此文件夹、固定到顶部、关闭保护、复制路径** 四枚按钮；顶部 4 按钮控制栏可一键关闭所有未保护文件夹（支持右键撤销恢复）、打开任务管理器、快速截屏与显示桌面。
- **超流畅 Dock 应用栏**：原生高清图标提取（`PrivateExtractIconsW`），为 ChatGPT / Codex 等深色透明图标自动添加白色圆角底衬；零分配高斯波缩放动画，并强化 `AttachThreadInput` 前台唤醒以解决 Electron / Codex 类应用无法置前的问题。
- **100% 本地离线与内置缓存**：零外部 NuGet 依赖、零服务器、零账号、零遥测。所有配置、快照备份与缓存均隔离保存在本机（安装版通过 `portable.flag` 内置 `data/` 与 `cache/`）。

## 快速开始

### 方式一：运行源码（开发 / 预览）

确保本机已安装 [.NET 8 Desktop Runtime / SDK](https://dotnet.microsoft.com/download/dotnet/8.0)，在**源码包根目录**运行：

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\run-dev.ps1
```

### 方式二：打包 Windows `.exe` 安装版

- **轻量安装版（数 MB，适合已安装 .NET 8 的电脑）**：
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\scripts\build-installer.ps1
  ```
- **独立免环境版（压缩单运行时，约 65–80 MB 主程序）**：
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\scripts\build-installer.ps1 -Standalone
  ```
- **免安装绿色便携版**：
  ```powershell
  powershell -ExecutionPolicy Bypass -File .\scripts\build-portable.ps1
  ```

> 产物输出至 `dist\installer\` 并附带 `SHA256SUMS.txt` 校验文件。终端用户安装步骤见 [发布说明 · 安装与启动](RELEASE_NOTES.md#四安装与启动)。

## 界面速览

| 区域 | 位置 | 能做什么 |
|---|---|---|
| ① 顶部控制栏 | 顶部药丸 | 一键关闭未保护文件夹（带数量，右键撤销）/ 任务管理器 / 快速截屏 / 显示桌面 |
| ② 左翼 · 最近文件夹 | 左侧卡片 | 每行 4 个按钮：单独关闭、置顶、关闭保护、复制路径 |
| ③ 中心悬浮球 | 正中央 | 单击展开 / 收起 · **双击固定展开**（蓝色玻璃图钉）· 拖动记忆位置 · 右键打开设置中心 |
| ④ 右翼 · 最近文件 | 右侧卡片 | 悬停 400ms 预览，拖入设计软件传递原路径，点击定位原文件 |
| ⑤ 底部应用 Dock | 底部弧条 | 高清应用图标，高斯波悬停缩放，点击直接置前唤醒 |

逐区说明与操作步骤见 **[v1.0.4 发布说明](RELEASE_NOTES.md)**，或直接打开 **[图文使用说明书（HTML 单页版）](docs/index.html)**。

## 文档导航

- [发布说明（RELEASE_NOTES.md）](RELEASE_NOTES.md) — v1.0.4 版本亮点、界面截图导览、安装与上手步骤、常见问题与校验信息
- [图文使用说明书（docs/index.html）](docs/index.html) — 单文件 HTML 图文手册，可在仓库内查看，或访问在线版 <https://zztxing.github.io/Orbix/>
- [使用说明（USER_GUIDE.md）](USER_GUIDE.md) — 安装步骤、交互手势、功能详解与常见问题
- [开发文档（DEVELOPMENT.md）](DEVELOPMENT.md) — 架构设计、核心 Win32 实现、打包与验收清单
- [v1.0.4 Release 下载](https://github.com/zztxing/Orbix/releases/tag/v1.0.4) — `Orbix-Setup-1.0.4.exe` 安装包（优化版构建）与 `Orbix-v1.0.4-Windows-Source.zip` 源码包

## 目录结构

```text
Orbix/                         # 本仓库（文档）
├── README.md                  # 项目首页
├── RELEASE_NOTES.md           # v1.0.4 发布说明（含截图与操作步骤）
├── USER_GUIDE.md              # 使用说明
├── DEVELOPMENT.md             # 开发文档
├── docs/
│   └── index.html             # 图文使用说明书（单文件 HTML）
└── assets/
    ├── Orbix.png              # 应用图标
    └── screenshots/           # Windows 实机截图
```

源码工程结构（源码包内）：

```text
Orbix/
├── Orbix.sln                  # .NET 8 解决方案（零外部 NuGet 依赖）
├── src/
│   ├── Orbix.Core/            # 数据模型、原路径安全校验、本地存储、分级搜索
│   ├── Orbix.Win32/           # Win32 API、Explorer COM 管理、窗口唤醒、高清图标、背景模糊
│   ├── Orbix.App/             # WPF 主界面、主题系统、预览窗、macOS 风格设置中心
│   └── Orbix.Setup/           # macOS 风格图形化单文件安装器
├── tests/
│   └── Orbix.Tests/           # 核心逻辑自检测试
└── scripts/
    ├── run-dev.ps1            # 一键编译并启动开发版
    ├── build-portable.ps1     # 打包免安装便携版
    └── build-installer.ps1    # 打包 macOS 风格 .exe 安装版
```

## 隐私与安全承诺

Orbix 全程离线运行，不收集任何使用数据或文件路径信息。关闭文件夹均通过 Windows `IShellWindows` COM 接口执行，**绝不结束 `explorer.exe` 进程**；卸载仅删除程序自身目录与快捷方式，**绝不触碰任何用户设计文件**。

## 许可

请根据你的开源计划在仓库根目录添加 `LICENSE` 文件（例如 MIT License）。
