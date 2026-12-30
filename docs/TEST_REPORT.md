# Test report / 测试报告

## Evidence by build / 按构建核对证据

The 0.2.6 runtime observation came from the user. The 0.2.7 results cover a local build, offline replay and live lookup and reload tests. See the [test plan](TEST_PLAN.md) for the pending checks.

0.2.6 为用户反馈。0.2.7 已完成本地编译、离线回放、现场查找和重载测试，待验项目见[测试计划](TEST_PLAN.md)。

| Build / 构建 | Evidence / 证据 | Open checks / 待核对 |
| --- | --- | --- |
| 0.2.6 | User reported normal operation / 用户反馈运行正常 | Build identity and request logs / 构建标识与请求日志 |
| 0.2.7 | Accepted for submission on the tested setup. x64 build, 18/18 replay outputs and 6/6 live destinations passed / 本次提交范围验收通过。x64 编译通过，18 条回放全部一致，6 次现场落点均正确 | First request after reload failed. Explorer startup and full T1–T12 coverage remain unverified / 运行中重载后首次请求失败。Explorer 启动及 T1–T12 全项覆盖待验证 |

## 0.2.1 result and diagnostic setup / 0.2.1 结果与诊断环境

Version 0.2.1 passed the live test at 100% scaling on the primary display under the previous mod ID. The test machine used Windows 11 25H2 build 26200.8655, Windhawk 1.7.3 and Remove Taskbar Window Suffixes 1.1.1. The local PDB matched Taskbar.dll. The diagnostic build and the independent sampler compiled with Clang 20, and all three diagnostic hooks produced records.

**0.2.1 已在主屏 100% 缩放下实测通过。测试使用改名前的本地 Mod。**

| Check / 检查 | Result / 实际结果 |
| --- | --- |
| 系统 | 25H2 26200.8655，Explorer PID 15248，已加载 Taskbar.dll、Taskbar.View.dll 和后缀 Mod 1.1.1 |
| 本机符号 | Taskbar.dll 的 RSDS 标识匹配本地 PDB。源码中三个完整修饰符号各出现一次 |
| 编译 | Windhawk 1.7.3 附带 Clang 20，C++23 x64，链接 windhawk.lib，探针与独立采样程序均返回 0 |
| 编辑器 | 用户粘贴后已逐行比对，与项目 0.1.1 源码一致。自动点击、快捷键和日志开关均未生效 |
| 运行时 | Explorer 已加载 0.1.1 诊断版。用户提供了三处 Hook 的调用日志 |
| 外部采样 | 在交互桌面运行新版采样器，退出码 0。主任务栏 DPI 96，11 个可见窗口按钮，均有独立 HWND |

## Desktop input / 桌面输入

Notepad accepted input while the Windhawk editor required manual pasting. An early sampler reported a memory read error. The revised sampler releases COM interfaces before uninitializing COM and exited normally. The cause of the earlier error remains unconfirmed.

Computer Use 成功在记事本打开并全选诊断源码。Windhawk 编辑器置前后，点击、双击和 Ctrl+A 均未改变选区，光标仍在第 1 行第 1 列。手动粘贴并编译后才能检查实际加载。

早期独立采样程序 observe-0.1.3.exe 出现内存读取错误。该程序在 COM 接口释放之前调用了 CoUninitialize，已改为先释放接口，再结束 COM 会话。新版在交互桌面正常退出，原崩溃原因仍待核实。

## Button measurements / 按钮实测

The sampler found 11 visible buttons at 96 DPI, each with a distinct HWND. Two windows from PID 17828 occupied different rectangles. These readings provide a separate reference for comparing native targets.

采样时刻为系统运行 39485687 毫秒。主任务栏上 11 个按钮的纵向边界均为 1392 至 1440。两个同进程窗口的结果如下。

| PID | HWND | Screen rectangle / 屏幕矩形 |
| --- | --- | --- |
| 17828 | 0x7037A | (694,1392,793,1440) |
| 17828 | 0xF0B3A | (793,1392,892,1440) |

这些读数建立了独立对照。仍需匹配同一布局下原生调用的输出。

## Native calls from left to right / 从左到右的原生调用

The 51 log lines cover 17 requests for 11 windows. Both list queries returned S_OK and the same rectangle as the native output. The first four windows had separate targets. Requests 8 and 9 shared a group rectangle. Requests 10–17 returned one-pixel targets across multiple applications. The independent sample was taken about 133 seconds later, after the button widths had changed. H1 was reproduced. H3 showed shared group geometry for distinct items. H2, H4 and H5 require controlled comparisons.

用户提供 12:01:08 至 12:01:25 的 51 行日志。17 次请求涉及 11 个 HWND，每次 single、multi、raw、final 均相同，内部返回均为 S_OK。按窗口去重后，前四个窗口各有单独的矩形。第 8、9 次为同组不同任务项，返回相同的 198 像素宽矩形。第 10、11 次为不同应用，返回相同的 1 像素宽矩形。第 12 至 17 次涉及四个 HWND，均返回另一个 1 像素宽矩形。

| Request / 请求 | Original X / 原始水平区间 | Later sample / 后续独立采样的按钮区间 |
| --- | --- | --- |
| 8、9 | 658–856 | 682–781、781–880 |
| 10、11 | 658–659 | 880–968、968–1087 |
| 12、13 | 682–683 | 1087–1267 |
| 14、15 | 682–683 | 1267–1343 |
| 16 | 682–683 | 1343–1419 |
| 17 | 682–683 | 968–1087 |

采样在日志结束后约 133 秒进行，期间按钮宽度变化，因此只用来核对身份和位置分离。H1 已复现。H3 有组级矩形共用的证据，任务项身份本身不同。H2、H4 和 H5 的因果关系仍待对照。

## Version 0.2.0 / 0.2.0 验证

All five symbols were unique in the matching PDBs. Fourteen offline cases passed. In the live run, all 20 requests found a button but returned outside-tray. The button bounds were local to the island and the native outputs were in screen coordinates.

Clang 20 编译通过，五个完整符号在本机对应 PDB 中各出现一次。离线回放 14 项通过，包含 11 个窗口的修正判断、空矩形、纵向不一致和负坐标。前四个正常窗口及同组的拆分边界使用重建数据，后五个使用后续采样。实际写入、XAML 线程和加载行为仍待实机验证。

17:40:17 至 17:40:37 的日志包含 20 次请求、14 个 HWND。Explorer 已加载 0.2.0。全部请求都找到按钮，但全部为 outside-tray，final 等于 raw。第 12 至 20 次的 7 个 HWND 共用 865–866 的原始水平目标。第 11 次的正常按钮恰好从 865 开始。所有按钮的进程内 Y 边界为 0–48。

## Version 0.2.1 / 0.2.1 坐标转换

The tray and island shared thread 18412 and a 2560 × 48 client area at (0,1392). Twenty replay cases and four geometry checks passed. In the live test, nine of 18 requests were corrected and nine retained the original rectangle. The user confirmed the animation destinations. Multiple monitors, higher DPI and Explorer restart still need testing.

独立采样确认主任务栏与 XAML 承载窗口均属于线程 18412，客户区为 2560×48，原点为 (0,1392)，DPI 为 96。使用此原点与日志中的局部矩形回放 ToScreen 和 NeedsCorrection，20 次均符合预期。11 次保留原目标，9 次应修正。第 12 次应从 (865,1392,866,1440) 改为 (1045,1392,1181,1440)。另有四项几何检查通过，覆盖负坐标、越界和错误原点。

0.2.1 已用 Windhawk 附带的 Clang 编译。17:51 的实机日志包含 18 次请求、16 个窗口和 13 个进程。9 次异常目标均从同一条 1 像素宽的区域修正到各自按钮，另 9 次保留原始矩形。用户确认动画落点正常。多屏、高 DPI、Explorer 重启及其他场景仍待验证。

## 0.2.3 lookup timing / 0.2.3 查找耗时

The candidate and comparison builds compiled with Windhawk Clang 20. All eight symbols were unique in the local PDBs. These results cover lookup only. The production mod in Explorer remained on 0.2.2.

候选版和对照版均通过 Windhawk Clang 20 编译，八个符号在对应本机 PDB 中各出现一次。以下结果只涉及查找过程，Explorer 中的正式版仍为 0.2.2。

| Test / 测试 | Full scan / 扫描 | Index hit / 命中 | Rebuild / 重建 |
| --- | ---: | ---: | ---: |
| Simulated buttons, median / 模拟按钮中位数 | 657.7 ns | 67.9 ns | 1853.7 ns |
| Desktop UI Automation, median / 桌面 UIA 中位数 | 1225.10 μs | 199.30 μs | 1258.80 μs |
| Desktop UI Automation, P95 / 桌面 UIA 第 95 百分位 | 1793.20 μs | 326.80 μs | 1905.50 μs |

The replay used 18 requests from the 17:51 log and a simulated layout with 21 buttons. Seven rounds of 1,000 repetitions per case produced the medians. All final rectangles matched. Moving, reusing, duplicating and unloading a button and replacing its frame also passed. The 17 hits after the first scan assumed a stable layout.

回放使用 17:51 日志中的 18 次请求和 21 个模拟按钮。每组重复 1000 次，共七组，取中位数。全部落点一致，按钮移动、复用、重复、卸载及更换框架的测试均通过。首次扫描后的 17 次命中以布局稳定为前提。

The desktop test used 16 real buttons and five passes. All 80 comparisons returned identical screen rectangles. The external UIA test includes cross-process costs. Its timing cannot establish the speed of XAML inside Explorer.

桌面测试使用 16 个实际按钮，连续采样五轮，80 次对照的屏幕矩形一致。外部 UIA 测试包含跨进程开销，无法据此推断 Explorer 内的 XAML 耗时。

For in-process measurements, use the temporary comparison source at `.agent_tmp/lookup-perf/compare.wh.cpp`. It returns the baseline coordinates while measuring both paths. Check `MinRectBench` for `base_us`, `candidate_us`, `lookup` and `equal`. The comparison build runs both paths and is intended for testing only.

进程内测量使用临时对照源码 `.agent_tmp/lookup-perf/compare.wh.cpp`。它返回基线坐标，同时测量两条路径。检查 `MinRectBench` 日志中的 `base_us`、`candidate_us`、`lookup` 和 `equal`。对照版每次执行两次查找，仅用于测试。

## 0.2.4 tray reopening / 0.2.4 托盘重开

The 0.2.3-scan test build used the same scan logic as 0.2.4. On build 26200.8655 at 96 DPI, requests 1 and 2 returned no-frame after reloading the mod. After moving the pointer across taskbar buttons, requests 9–12 all returned corrected and the user confirmed the animation destinations. The initial frame capture can still delay correction.

测试版 0.2.3-scan 与 0.2.4 使用相同的扫描逻辑。在 26200.8655、96 DPI 下，重新加载 Mod 后第 1、2 次请求返回 no-frame。鼠标移过任务栏按钮后，第 9 至 12 次均返回 corrected，用户确认动画落点恢复正常。首次获取任务栏框架仍可能延迟修正。

| Requests / 请求 | HWND | Offscreen / 屏幕外 | Matches / 有效匹配 | Final screen rectangle / 最终屏幕矩形 |
| --- | --- | ---: | ---: | --- |
| 9, 10 | 0x141414 | 5 | 1 | (1833,1392,1909,1440) |
| 11 | 0xA102A | 4 | 1 | (1743,1392,1833,1440) |
| 12 | 0xA102A | 4 | 1 | (1744,1392,1834,1440) |

The 18 historical replay outputs matched. Simulated offscreen elements before and after a visible match, offscreen-only matches and duplicate visible matches all passed. The live run covered the test build.

历史回放的 18 个输出全部一致。屏幕外元素位于有效匹配前后、只有屏幕外匹配和多个可见匹配的四种模拟场景均通过。实机验证使用测试版。

## 0.2.5 automatic frame discovery / 0.2.5 自动获取任务栏框架

The 0.2.5-frame test build captured the frame from the repeater at 00:46:24.224 on thread 18412. The first WeChat request at 00:46:25.865 skipped five offscreen elements and found one visible match. The output changed from (898,1392,899,1440) to (1811,1392,1887,1440), matching the button. The repeated log represents one request. A static layout immediately after reload and an Explorer restart still need testing.

测试版 0.2.5-frame 于 00:46:24.224 在 18412 线程通过 repeater 取得框架。00:46:25.865 的首次微信请求跳过五个屏幕外元素，找到一个可见匹配项。输出从 (898,1392,899,1440) 改为 (1811,1392,1887,1440)，与按钮矩形一致。重复日志按一次请求统计。重新加载后布局一直静止的情况和 Explorer 重启仍待验证。

## 0.2.7 build and replay / 0.2.7 编译与回放

On 2026-12-30, Windhawk 1.7.3 with Clang 20.1.3 built the x64 DLL from source blob `8a7dd40fe4eb7bc13f64cd14ec5cd46b0e32845b`. The offline harness used the source lookup, coordinate conversion and decision functions with simulated XAML nodes and taskbar geometry. All 18 historical outputs matched, with nine corrections, nine native results and 17 index hits. The duplicate HWND used a scan while an ordinary window retained its index hit. Offscreen-only, duplicate visible matches, vertical mismatch, layout invalidation and missing frame cases passed.

2026-12-30 使用 Windhawk 1.7.3 的 Clang 20.1.3 编译 x64 DLL，源码 blob 为 `8a7dd40fe4eb7bc13f64cd14ec5cd46b0e32845b`。离线回放使用源码的查找、坐标转换和决策函数，模拟 XAML 节点与任务栏几何。18 条历史输出全部一致，9 次修正、9 次保留原值、17 次索引命中。重复 HWND 走扫描，普通窗口仍可命中索引。仅屏幕外元素、多个可见匹配、纵向不一致、布局失效和缺少框架等场景均通过。

On Windows 11 25H2 build 26200.8655, Explorer listed `local@native-minimize-animation-fix_0.2.7_694345.dll`. The saved source matched the workspace after newline normalization. The isolated build and installed DLL differed in binary content. The following run covers the installed module.

Windows 11 25H2 26200.8655 上，Explorer 模块列表包含 `local@native-minimize-animation-fix_0.2.7_694345.dll`。Windhawk 保存的源码与工作区统一换行后相同。隔离编译产物和已安装 DLL 的二进制内容有差异。下方记录的是已安装版本的运行结果。

## 0.2.7 live lookup / 0.2.7 现场查找

On 2026-12-30 from 11:24:09.604 to 11:24:15.402, DbgViewMini captured six requests from Explorer PID 66376 at 96 DPI. Process IDs identified WeChat and Notepad. Each request had two successful list calls returning the same one-pixel rectangle (696,1392,697,1440). All six corrected outputs matched the button and the local rectangle translated by (0,1392).

2026-12-30 11:24:09.604 至 11:24:15.402，DbgViewMini 记录了 Explorer 进程 66376 的六次请求。窗口与任务栏均为 96 DPI，日志记录 15 个按钮。按进程 ID 核对微信和记事本。每次 single 和 multi 都成功返回同一个宽 1 像素的矩形 (696,1392,697,1440)。六次均为 corrected，final 与 button 一致，也与 local 加上原点 (0,1392) 的结果一致。

| Requests / 请求 | Window / 窗口 | Lookup / 查找 | Offscreen / 屏幕外 | Visible matches / 可见匹配 | Final / 最终矩形 |
| --- | --- | --- | --- | --- | --- |
| 132, 134, 135 | WeChat / 微信 | scan | 1 | 1 | (1751,1392,1827,1440) |
| 133, 136 | Notepad / 记事本 | index | 0 | 1 | (1663,1392,1751,1440) |
| 137 | Notepad / 记事本 | scan | 0 | 1 | (1663,1392,1751,1440) |

WeChat skipped one offscreen element on each scan. Notepad still used the index twice. Request 137 used a scan with the same output. The log does not identify the reason for that scan. The user confirmed that all six animations ended at the correct buttons for WeChat and Notepad.

微信每次扫描都跳过一个屏幕外元素。记事本仍有两次索引命中。第 137 次走扫描，输出与前两次相同，日志未记录切换原因。用户确认这六次最小化动画都落到各自按钮，微信和记事本均正常。

## 0.2.7 first request after reload / 0.2.7 重载后首次请求

On 2026-12-30, the user disabled and re-enabled the mod and minimized Notepad without moving the pointer over the taskbar. The first animation missed its button. All three requests came from Explorer PID 66376 on thread 35720 for the same Notepad window at 96 DPI. Both list calls returned (790,1392,791,1440) each time.

2026-12-30，用户禁用再启用 Mod，鼠标未移入任务栏便最小化记事本。首次动画落点错误。三次请求均来自 Explorer 进程 66376、线程 35720，目标为同一记事本窗口，窗口 DPI 为 96。每次 single 和 multi 都成功返回 (790,1392,791,1440)。

| Request / 请求 | Time / 时间 | Action / 动作 | Buttons / 按钮数 | Final / 最终矩形 |
| --- | --- | --- | --- | --- |
| 1 | 11:36:04.100 | no-frame | 0 | (790,1392,791,1440) |
| 2 | 11:36:15.523 | corrected | 17 | (1727,1392,1815,1440) |
| 3 | 11:36:16.912 | corrected | 17 | (1727,1392,1815,1440) |

The first request failed before the button scan. Both later scans found one visible match and returned the button rectangle. The user moved the pointer over other running apps on the taskbar and then restored Notepad with Alt+Tab between requests 1 and 2. In a separate trial, the user reported another wrong destination when using Alt+Tab alone without moving over the taskbar. The first trial has request logs. The second is a visual observation.

首次请求在扫描按钮前返回。后两次均扫描到唯一可见匹配，输出与按钮矩形一致。用户确认第 1 次与第 2 次之间先用鼠标扫过任务栏中其他运行程序的按钮，再用 Alt+Tab 还原记事本。另一次对照中，用户直接用 Alt+Tab 还原，鼠标未扫过任务栏，再次最小化仍飞错。第一轮有请求日志，第二轮为用户目视反馈。

## 0.2.7 submission scope / 0.2.7 本次提交范围

The user accepted the tested build for submission on 2026-12-30. The scope covers the x64 build, offline replay and WeChat and Notepad destinations on Windows 11 25H2 build 26200.8655 at 96 DPI with the taskbar frame available. The reload failure above is a known limitation. Moving the pointer over a running app's taskbar button restored correction in the observed run. Startup with the mod already enabled and the full T1–T12 matrix remain unverified.

2026-12-30 用户确认按本次实测范围提交。验收覆盖 x64 编译、离线回放及 Windows 11 25H2 26200.8655、96 DPI 下已取得任务栏框架时的微信和记事本落点。运行中重载后首次最小化失败列为已知限制。本次实测中鼠标扫过运行中程序的任务栏按钮后恢复修正。保持 Mod 启用时的 Explorer 启动及 T1–T12 全项覆盖仍待验证。


## 0.2.8 centered taskbar / 0.2.8 居中任务栏

On 2026-12-30, Windhawk 2.0.0-beta.1 compiled and loaded `local@native-minimize-animation-fix_0.2.8_554897.dll` on Windows 11 25H2 build 26200.8655 (x64). The default, centered primary taskbar ran at 96 DPI. The input source SHA-256 was `5FA7E98D250F3EFD4D4E14350B1D85D53FB0B0DF90B7E4603606DCB3BACF5DBA`.

2026-12-30，Windows 11 25H2 Build 26200.8655（x64）使用默认的居中主任务栏，DPI 为 96。Windhawk 2.0.0-beta.1 本地编译并在 Explorer 加载了上述 0.2.8 DLL。表中坐标均为物理屏幕像素，最终矩形与独立 UI Automation 采样一致。

| Layout / 布局 | MinRect | Original x / 原始 x | Final x / 最终 x |
| --- | --- | --- | --- |
| Always combine, already correct / 始终合并，原始落点正确 | 1, 2 | 1324–1368 | 1324–1368, native / 保留 |
| Always combine, group moved after control / 始终合并，双窗口组移至对照应用之后 | 10, 11 | 1324–1325 | 1413–1457, both group members / 两窗同一组按钮 |
| Always combine, separate control / 始终合并，独立对照应用 | 12 | 1324–1325 | 1369–1413, control button / 对照按钮 |
| Never combine / 从不 | 4–9 | 1193–1194 | 1374–1434, 1434–1493, 1493–1586, per window / 各窗口按钮 |
| When full, before grouping / 任务栏已满时，实际合并前 | 13, 14 | 1264–1265 | 1661–1771 and 1552–1661, separate buttons / 各窗口按钮 |
| When full, after automatic grouping of 38 windows / 任务栏已满时，38 扇同组窗口触发自动合并 | 35–38 | 1302–1303 | 1590–1733, same group for both sampled windows / 两个采样窗口同一组按钮 |

The x64 Clang 20.1.3 build passed. The 18 historical replay cases still passed. The new group replay failed on the first grouped case with 0.2.7 and passed on 0.2.8, including unique, hidden and duplicate targets, expanded priority and rectangle rejection. The grouped and expanded runs and the disabled comparison were recorded under `.agent_tmp/grouped-minimize-destination/`. Multi-display layouts with a shared UI thread retain the original group destination and were not tested live.

x64 Clang 20.1.3 编译通过，18 个历史回放用例均通过。新增合并用例在 0.2.7 上首次匹配失败，在 0.2.8 上通过，覆盖唯一目标、隐藏和重复目标、优先匹配展开按钮及矩形拒绝。居中合并、展开和禁用对照录像保存在上述本地目录。共用 UI 线程的多任务栏会保留原始组落点，该环境尚未现场测试。

## Recording a new run / 新增验收记录

Append one section per build and run. Record the date, source version and blob, loaded build, Windows and Windhawk versions, taskbar layout, display scaling and relevant mods. Identify the scenario, action, expected and observed destinations, log reference and result. Note missing evidence and pending cases.

每次运行按构建追加一节。记录日期、源码版本与 blob、实际加载版本、系统与 Windhawk 版本、任务栏布局、缩放和相关 Mod。逐项记录场景、操作、预期与实际落点、日志位置及结果。注明缺失证据和待验项。
