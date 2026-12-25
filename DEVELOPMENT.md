# Orbix 开发文档（v1.0.4）

本文档面向参与 Orbix 维护、二次开发与打包发布的开发者。

## 1. 技术栈与约束

- **框架**：`.NET 8`（`net8.0` / `net8.0-windows`）、WPF + WinForms `NotifyIcon`（系统托盘）
- **依赖策略**：**零外部 NuGet 包**，完全基于 .NET BCL 与 Win32 / COM P/Invoke，确保 100% 可离线构建
- **DPI 感知**：`PerMonitorV2`（在 `.csproj` 与 `app.manifest` 中声明）
- **数据安全底线（P0）**：
  - 仅操作与传递原始绝对路径，禁止以临时副本/缓存/快捷方式替代用户原件。
  - 关闭文件夹必须使用 `Shell.Application` (`IShellWindows`) COM 接口，禁止 `taskkill explorer.exe`。
  - 退出、清缓存或卸载时严禁删除或修改任何用户设计文件。

## 2. 解决方案结构

- **`src/Orbix.Core`**（跨平台纯逻辑层）
  - `Models/`：`OrbixConfig`、`HistoryEntry`、`AppEntry`、`ExplorerWindowEntry`
  - `Security/OriginalPathGuard.cs`：路径规范化与原路径安全校验
  - `Services/TieredSearchEngine.cs`：基于授权根目录的分级搜索
  - `Storage/LocalConfigStore.cs`：支持安装/便携双模式（检测同目录 `portable.flag`），原子写入 + `.bak` 回退 + 快照备份；同时维护内置 `CacheDirectory`
- **`src/Orbix.Win32`**（Windows 互操作层）
  - `NativeMethods.cs`：Win32 / DWM / User32 / Kernel32 声明
  - `BackdropCaptureService.cs`：旧版桌面抓屏采样服务；优化构建已改为固定深色 / 浅色背景模式，不再由主界面调用（保留文件以兼容旧配置）
  - `ExplorerWindowService.cs`：枚举、保护过滤、一键关闭、单窗口关闭（`CloseSingleFolderWindow`）与撤销栈
  - `RunningAppService.cs`：前台 MRU 记录、主窗口优选与跨线程强唤醒
  - `NativeIconProvider.cs`：`PrivateExtractIconsW` 高清图标提取 + `DetectDarkTransparentIcon` 深色透明图标白底自动检测
  - `NativeDragDropService.cs`：原生 `CF_HDROP` (`DragDropEffects.Copy`) 拖放
  - `WindowsRecentProvider.cs`：读取 Windows 最近文件与目录
  - `ShellRevealService.cs`：打开文件夹与在资源管理器中定位原文件
- **`src/Orbix.App`**（WPF 桌面端）
  - `Themes/ThemeE2.xaml` 与 `ThemeManager.cs`：固定深色 / 浅色两套动态资源字典（`ThemeManager.ApplyTheme` 将旧主题值映射为 `DARK` / `LIGHT`）
  - `Views/RadialOverlayWindow.*`：主悬浮球、放射光波、左右翼列表、顶部 4 按钮、底部 Dock
  - `Views/FilePreviewWindow.*`：400ms 悬停轻量预览窗（`OnLoad` 非锁定加载）
  - `Views/SettingsWindow.*`：macOS Sequoia 风格设置中心
  - `Assets/Orbix.png` / `Orbix.ico`：应用主图标与托盘图标
- **`src/Orbix.Setup`**（macOS 风格图形化单文件安装器）
  - 读取内嵌 `Payload/OrbixPayload.zip` 释放程序与 `portable.flag`，创建 `data/` 与 `cache/`，支持自定义路径、快捷方式、开机自启与注册表干净卸载项；窗口固定 620×560，内置 3 页「下一步」操作引导（`GuideStep0..2`，其中第 2 页重点介绍双击固定）
- **`tests/Orbix.Tests`**：基础单元自检

## 3. 关键技术方案与踩坑记录

1. **中心球点击、双击固定与拖动共存（WPF `DragMove()` 吞事件）**
   - WPF 的 `DragMove()` 会内部消费 `WM_LBUTTONUP` 且阻塞事件循环，导致点击响应慢、`MouseLeftButtonUp` 不触发。
   - **解法**：`CenterOrb_MouseLeftButtonDown` 中 `CaptureMouse()`，以 `4px` 位移阈值区分点击与拖动；点击用 `GetDoubleClickTime()`（限制 350–600ms）判定双击，双击调用 `TogglePinnedExpanded()` 切换 `_isPinnedExpanded` 并显示 `OrbPinBadge` 玻璃图钉；单击展开后若再次单击，先经 `_collapsePendingTimer` 等待双击窗口再收起，避免误判。

2. **透明间隙误触发收起 & 点开即关**
   - 依赖 `Window_MouseLeave` 会因中心球与左右卡片间的透明区域导致瞬时误判。
   - **解法**：改用 Win32 `GetCursorPos` 外框边界轮询器（`150ms` 间隔，含 `24px` 容差），配合展开后 `650ms` 保护期与 `3.5s` 无操作自动收起。

3. **Dock 悬停动画卡顿与冻结异常**
   - 在 `DataTemplate` 中直接动画化 `TransformGroup` 会触发 `Cannot animate a frozen Freezable` 崩溃；在 `MouseMove` 里频繁 `BeginAnimation` 会造成严重掉帧。
   - **解法**：通过 `EnsureMutableTransforms()` 在代码后台创建可变变换对象，并在 `BottomDock_MouseMove` 中采用**零分配直写** `scale.ScaleX` / `scale.ScaleY` / `translate.Y` 实现 60–144fps 丝滑高斯波。

4. **Codex / Electron / Store 应用无法唤醒**
   - `EnumWindows` 往往先遇到隐藏 helper/tooltip 窗口；且跨进程调用 `SetForegroundWindow` 容易被 Windows 前台锁拦截。
   - **解法**：过滤 `DWMWA_CLOAKED`、`WS_EX_TOOLWINDOW` 与有 `GW_OWNER` 的窗口，按窗口面积挑选真实主窗口；激活时结合 `AttachThreadInput` + `BringWindowToTop` + `SetForegroundWindow` + `SwitchToThisWindow`，失败时回退到单实例可执行路径唤醒。

5. **固定深色 / 浅色背景模式（取代实时抓屏模糊）**
   - 旧版 `CaptureAndBindBackdrop()` 抓屏 + 48px `BlurEffect` + 亮度采样，导致面板颜色随打开位置变化、拖动后冻结且拖慢响应。
   - **解法**：移除抓屏与模糊，`ThemeManager.ApplyTheme` 仅输出 `DARK` / `LIGHT` 两套 token（含 `GlassFillGradient`、`GlassRimGradient` 及悬停 / Toast / 搜索框 / Tooltip 等动态画刷），XAML 统一用 `DynamicResource` 绑定，配置键为 camelCase `themeId`；同时缩短展开 / hover 动画、移除 hover 阴影，并缓存最近项扫描、Explorer 窗口扫描与 VM 图标。

6. **无焦距永久置顶**
   - 单靠 `Topmost="True"` 易被任务栏切换或全屏窗口压下。通过 `_topmostGuardTimer`（`1.8s`）调用 `SetWindowPos(hwnd, HWND_TOPMOST, 0, 0, 0, 0, SWP_NOMOVE | SWP_NOSIZE | SWP_NOACTIVATE)` 轻守护，确保不抢占用户焦点。

7. **WPF 与 WinForms 命名空间冲突**
   - `.csproj` 中配置 `<Using Remove="System.Windows.Forms" />`、`<Using Remove="System.Drawing" />` 与 `<Using Include="System.IO" />`，避免 `Path` / `Application` / `Brush` 歧义。

## 4. 构建与发布

```powershell
# 开发运行
powershell -ExecutionPolicy Bypass -File .\scripts\run-dev.ps1

# 打包轻量安装版（依赖本机 .NET 8，约数 MB）
powershell -ExecutionPolicy Bypass -File .\scripts\build-installer.ps1

# 打包独立载荷安装版（压缩单运行时，如需安装器本身免 .NET 8，请同时将 Orbix.Setup 发布设为 --self-contained true）
powershell -ExecutionPolicy Bypass -File .\scripts\build-installer.ps1 -Standalone

# 打包免安装绿色便携版
powershell -ExecutionPolicy Bypass -File .\scripts\build-portable.ps1
```

> 所有 `.ps1` 脚本须保存为 **UTF-8 with BOM**（`utf-8-sig`），以防 Windows PowerShell 5.1 中文乱码。

## 5. 发布前回归验收清单

- [ ] **UI 与对比度**：深色桌面与纯白网页背景下文字、图标、按钮均可清晰辨认。
- [ ] **交互与置顶**：点击展开/收起正常、拖动位置持久化、Dock 缩放丝滑、`Alt+Space` 指针处唤出、切换多窗口后仍保持置顶且不抢焦点。
- [ ] **窗口保护**：单独关闭与一键关闭均跳过已保护文件夹，右键可撤销恢复。
- [ ] **原路径安全（实机）**：拖放贴图至 Blender / C4D / PS / AE 保存后清缓存并冷重开宿主，确认贴图链接为原始绝对路径。
- [ ] **多屏与 DPI（实机）**：不同缩放比例副屏、热拔插屏幕边缘吸附表现正常。
