# Native Minimize Animation Fix / 原生最小化动画修复

## Online installation / 在线安装

本 Mod 已收录在 Windhawk Beta 的额外 Mod 目录中，可以在线安装。

1. [下载并安装 Windhawk 2.0 Beta 1](https://github.com/ramensoftware/windhawk/releases/download/2.0.0-beta.1/windhawk_setup.exe)。
2. 打开「设置」，启用额外 Mod 选项 **Show external mods (experimental)** 并确认。
3. 打开「探索」，搜索 **原生最小化动画修复** 或 **Native Minimize Animation Fix**，进入详情页并点击「安装」。

This mod is available in Windhawk Beta's external mod catalog.

1. [Download and install Windhawk 2.0 Beta 1](https://github.com/ramensoftware/windhawk/releases/download/2.0.0-beta.1/windhawk_setup.exe).
2. In **Settings**, turn on **Show external mods (experimental)** and confirm.
3. In **Explore**, search for **Native Minimize Animation Fix**, open the result, and click **Install**.

## What it fixes / 修复内容

After opening about six or seven apps in Windows 11, minimize animations usually head toward the wrong place on the taskbar. This mod directs the animation to the visible window button or combined app button while keeping the native Windows animation.

Windows 11 打开约六七个程序后，窗口的最小化动画通常会飞向任务栏上的错误位置。这个 Mod 将动画导向当前可见的窗口按钮或应用组按钮，并保留 Windows 原生动画。

## Before and after / 修复前后

### Before / 修复前

![Before the fix / 修复前](assets/before.preview.gif)

*Different windows minimize toward the same spot on the taskbar. / 不同窗口都飞向任务栏上的同一位置。*

### After / 修复后

![After the fix / 修复后](assets/after.preview.gif)

*With buttons expanded, each window minimizes toward its own button. / 按钮展开时，每个窗口最小化都飞向自己的按钮。*

## English

### How it works

The mod looks for the visible button that matches the window handle (HWND). For combined buttons, it matches the native task group's AppID to the visible group button. It measures the current button and corrects the horizontal destination when the original rectangle is one pixel wide, centered outside the button, or wider than the button and encompasses it. Windows keeps its original coordinates when a unique visible button cannot be identified.

The mod changes only the destination rectangle. Windows still controls the timing, easing, scale and opacity of the minimize and restore animations.

### Compatibility

- **Tested only on** Windows 11 25H2 (build 26200.8655, x64) with the default taskbar and 100% scaling on the primary display. Other Windows versions have not been tested.
- **Centered taskbar (0.2.8)** — Verified at 100% scaling with Always combine, Never combine, and the automatic transition in When taskbar is full.
- **Tested setup (0.2.1)** — Never combine, primary display at 100% scaling, with Remove Taskbar Window Suffixes enabled. The mod matches window handles independently of titles.
- **Known limits** — Multiple monitors and higher scaling factors still need testing. A hidden or unavailable button can leave the original destination in place.

### Getting started

The mod detects the taskbar automatically when the layout updates or buttons appear or disappear. If the first minimize after enabling the mod still goes to the wrong spot, move the pointer over the taskbar button of a running app once. No configuration is required.

## 简体中文

### 工作原理

Mod 优先按窗口句柄（HWND）查找可见的独立按钮。按钮合并时，按 Windows 原生任务组的 AppID 匹配可见组按钮。Mod 实时测量按钮位置，在原始目标只有 1 像素宽、中心落在按钮外，或用过宽的矩形包住按钮时修正横向落点。无法唯一确认可见按钮时，沿用 Windows 原始坐标。

Mod 只改写目标矩形。最小化和还原动画的时长、曲线、缩放和透明度仍由 Windows 控制。

### 兼容性

- **测试环境** — 仅在 Windows 11 25H2（Build 26200.8655，x64）上测试过，使用默认任务栏，主屏缩放为 100%。其他 Windows 版本尚未验证。
- **居中任务栏（0.2.8）** — 在 100% 缩放下验证了「始终合并」「从不」以及「任务栏已满时」触发自动合并前后的落点。
- **实测环境（0.2.1）** — 任务栏按钮从不合并，主屏缩放 100%，已启用 Remove Taskbar Window Suffixes。窗口匹配使用 HWND，标题后缀变化不会影响这一匹配步骤。
- **已知限制** — 多屏和更高缩放比例仍待验证。按钮隐藏或暂时无法读取时，动画可能沿用原来的落点。

### 使用方法

任务栏布局更新或按钮出现、消失时，Mod 会自动识别任务栏。如果刚启用后第一次最小化仍飞向错误位置，将鼠标移过一个已打开程序的任务栏按钮即可。无需额外配置。

## Local installation / 本地安装

In Windhawk, choose **Create a new mod**, replace the template in `mod.wh.cpp` with the contents of [native-minimize-animation-fix.wh.cpp](native-minimize-animation-fix.wh.cpp), and click **Compile Mod**. If you have the older **Native Minimize Animation Target Fix**, disable it before enabling this version.

在 Windhawk 中选择「新建 Mod」，将 [native-minimize-animation-fix.wh.cpp](native-minimize-animation-fix.wh.cpp) 的完整内容粘贴到 `mod.wh.cpp`，替换模板并点击「编译Mod」。如果已安装旧版 **Native Minimize Animation Target Fix**，请先禁用旧版，再启用新版。

[Technical analysis / 技术分析](docs/TECHNICAL_ANALYSIS.md) · [Architecture / 架构](docs/ARCHITECTURE.md) · [Test plan / 测试流程](docs/TEST_PLAN.md) · [Test report / 测试报告](docs/TEST_REPORT.md)
