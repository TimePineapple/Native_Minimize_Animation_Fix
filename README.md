# Native Minimize Animation Fix / 原生最小化动画修复

With taskbar buttons set to **Never combine**, several windows can minimize toward the same button. This mod sends each window toward its own button while keeping the native Windows animation.

任务栏按钮设为**从不合并**时，多个窗口最小化时可能会飞向同一个按钮。这个 Mod 修正动画落点，让每个窗口飞向自己的按钮，同时保留 Windows 原生动画。

## Before and after / 修复前后

### Before / 修复前

![Before the fix / 修复前](assets/before.preview.gif)

*Different windows minimize toward the same spot on the taskbar. / 不同窗口都飞向任务栏上的同一位置。*

### After / 修复后

![After the fix / 修复后](assets/after.preview.gif)

*Each window minimizes toward its own button, even when two windows belong to the same app. / 即使两个窗口属于同一个应用，最小化时也会分别飞向各自的按钮。*

## English

### How it works

The mod looks up the visible taskbar button for the window handle (HWND) and measures its current position. It corrects a one-pixel-wide target, a target centered outside the button, or an oversized group rectangle. If the match is ambiguous, Windows keeps its original coordinates.

The mod changes only the destination rectangle. Windows still controls the timing, easing, scale and opacity of the minimize and restore animations.

### Compatibility

- **Tested only on** Windows 11 25H2 (build 26200.8655, x64) with the default taskbar and 100% scaling on the primary display. Other Windows versions have not been tested.
- **Tested setup (0.2.1)** — Never combine, primary display at 100% scaling, with Remove Taskbar Window Suffixes enabled. The mod matches window handles independently of titles.
- **Known limits** — Multiple monitors and higher scaling factors still need testing. A hidden or unavailable button can leave the original destination in place.

### Getting started

The mod detects the taskbar automatically when the layout updates or buttons appear or disappear. If the first minimize after enabling the mod still goes to the wrong spot, move the pointer over the taskbar button of a running app once. No configuration is required.

## 简体中文

### 工作原理

Mod 根据窗口句柄（HWND）找到对应的可见按钮，实时测量按钮位置。当原始目标只有 1 像素宽、中心落在按钮外，或整个窗口组共用一个过宽的矩形时，Mod 会修正落点。无法唯一匹配时保留原始坐标。

Mod 只改写目标矩形。最小化和还原动画的时长、曲线、缩放和透明度仍由 Windows 控制。

### 兼容性

- **测试环境** — 仅在 Windows 11 25H2（Build 26200.8655，x64）上测试过，使用默认任务栏，主屏缩放为 100%。其他 Windows 版本尚未验证。
- **实测环境（0.2.1）** — 任务栏按钮从不合并，主屏缩放 100%，已启用 Remove Taskbar Window Suffixes。窗口匹配使用 HWND，标题后缀变化不会影响这一匹配步骤。
- **已知限制** — 多屏和更高缩放比例仍待验证。按钮隐藏或暂时无法读取时，动画可能沿用原来的落点。

### 使用方法

任务栏布局更新或按钮出现、消失时，Mod 会自动识别任务栏。如果刚启用后第一次最小化仍飞向错误位置，将鼠标移过一个已打开程序的任务栏按钮即可。无需额外配置。

## Local installation / 本地安装

In Windhawk, choose **Create a new mod**, replace the template in `mod.wh.cpp` with the contents of [native-minimize-animation-fix.wh.cpp](native-minimize-animation-fix.wh.cpp), and click **Compile Mod**. If you have the older **Native Minimize Animation Target Fix**, disable it before enabling this version.

在 Windhawk 中选择「新建 Mod」，将 [native-minimize-animation-fix.wh.cpp](native-minimize-animation-fix.wh.cpp) 的完整内容粘贴到 `mod.wh.cpp`，替换模板并点击「编译Mod」。如果已安装旧版 **Native Minimize Animation Target Fix**，请先禁用旧版，再启用新版。

[Technical analysis / 技术分析](docs/TECHNICAL_ANALYSIS.md) · [Architecture / 架构](docs/ARCHITECTURE.md) · [Test plan / 测试流程](docs/TEST_PLAN.md) · [Test report / 测试报告](docs/TEST_REPORT.md)
