# Native minimize coordinates / 原生最小化目标的来源与验证

## Local evidence / 本机证据

Explorer PID 15248 loaded Taskbar.dll from System32 and Taskbar.View.dll from the system app directory on Windows 11 25H2 build 26200.8655. The numeric Taskbar.dll version is 10.0.26100.8655, while the version string shows 10.0.10011.16384. These values describe the sampled machine. The mod resolves symbols for the loaded image at runtime.

The RSDS GUID and age match the cached Windhawk PDB. The public symbol below identifies an x64 member function returning void with this, HWND and POINTS* arguments. It first writes four 16-bit coordinates, then calls CTaskBand::_MatchWindow. On success it passes the group, item and a temporary rectangle through an interface and may overwrite the four coordinates. Failure can leave the default target. Both list implementations expose GetMinRect with group, item and RECT* parameters and return HRESULT. Logs are needed to distinguish these paths.

采样时的系统为 Windows 11 25H2，Build 26200.8655。Explorer 进程 15248 加载了 System32 的 Taskbar.dll 和系统应用目录中的 Taskbar.View.dll。Taskbar.dll 的文件版本数值字段为 10.0.26100.8655，版本字符串显示 10.0.10011.16384。这些版本号记录了采样环境。Mod 运行时按实际加载的映像解析符号。

读取 Taskbar.dll 的 CodeView RSDS 记录，GUID 为 1E77E087ED336BB8BC1C6964AB2E4D87，Age 为 1，与本机 Windhawk 符号目录一致。对应公开符号为 `?_HandleGetMinRect@CTaskBand@@IEAAXPEAUHWND__@@PEAUtagPOINTS@@@Z`。x64 成员函数返回 void，参数依次为 this、HWND、POINTS*。

从该符号定位到的本机函数先取一个默认矩形，向输出缓冲区的 0、2、4、6 字节处各写一个 16 位值。随后直接调用 CTaskBand::_MatchWindow。成功后经接口间接调用传入任务组、任务项和临时矩形，成功路径再次写入四个 16 位值。匹配或后续查询失败时可能保留初始值。间接调用的实际实现需要运行时确认。PDB 同时包含 CTaskListWnd 与 CTaskListWndMulti 的 GetMinRect，均接收 ITaskGroup*、ITaskItem*、RECT* 并返回 HRESULT。

这说明多个窗口得到同一坐标有可检验的原生回退路径。是否触发仍需日志。原生调用前后的坐标、内部查询结果与实际按钮位置需要逐次关联。

## Call chain and lifetime / 调用链和数据生命周期

The reference implementation handles HSHELL_GETMINRECT (5) on SHELLHOOK. The taskbar maps an HWND to a group and item, computes a rectangle and returns its corners for the native animation. The message route, restore behavior and downstream caching require local verification.

Two POINTS occupy eight bytes. Their signed 16-bit coordinates describe the upper-left and lower-right corners. A temporary RECT uses four 32-bit LONG values. Some messages pack the corners into the first two LONGs. Read the output only after the original function returns and use the pointer only for the current call. Preserve the output when the coordinates overflow or the match is ambiguous.

参考实现处理注册消息 SHELLHOOK 的 HSHELL_GETMINRECT（5）。接收端通过 HWND 请求目标，任务栏匹配组和项、计算矩形并返回角点。原生动画随后消费目标。消息是否在本机实际经过这些入口、还原是否同样查询、下游是否缓存，均需实机验证。

函数的 POINTS[2] 共 8 字节。两个角点分别为左上、右下，分量为有符号 16 位。RECT 是四个 32 位 LONG，属于计算时的临时表示。消息结构可能把两个角点压在前两个 LONG，后两个为零。输出指针只在当前调用有效。必须先调用原函数，再读取结果。修正时要检查全部坐标可表示，越界、歧义和失效时保留原值。

## Floating Taskbar 2.3.0

The hook calls the original function first, selects a monitor using the original rectangle or window position, then reads the frame's XamlRoot on the same thread. It checks running buttons before all buttons. A SHELLHOOK fallback runs only if the main hook is unavailable.

The matcher reads the window's AppUserModelID and process path. It compares the button's AutomationId with application IDs and executable names, then tries normalized titles. Ties retain the first candidate, which can confuse windows from the same application.

The geometry code transforms element bounds to root-relative DIPs, scales and rounds each edge, then adds the island's ClientToScreen origin. The original rectangle alone cannot reliably identify the monitor.

源码的 CTaskBand_HandleGetMinRect_Hook 先执行原函数，使用原始矩形选择显示器，失败后尝试窗口正常位置和当前显示器。通过同线程的任务栏 frame 弱引用取得 XamlRoot，优先枚举运行按钮，再枚举全部按钮。它还提供独立的 SHELLHOOK 消息回退，只有主 Hook 不存在时才使用。

GetWindowMatchIdentifiers 通过窗口属性存储读取 AppUserModelID，通过 PID 查询可执行文件路径。按钮的 AutomationId 去掉 Appid 前缀后与应用 ID、路径、文件名或进程名比较。没有应用匹配时再比较规范化标题。分数相同时保留先遇到的候选。相同应用的多个窗口可能同分，固定图标也可能有相同应用 ID。

TryGetElementScreenRect 用 ActualWidth、ActualHeight 和 TransformToVisual 取得 DIP 边界，乘 XamlRoot 的 RasterizationScale，四边分别取整，再加 Island 的 ClientToScreen 原点。可复用这一坐标公式，需独立解决 frame 来源和窗口身份。原始目标可能已经指向错误的显示器，不能据此单独选择任务栏。

[Floating Taskbar 源码](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/floating-taskbar.wh.cpp)（读取的 Git blob 为 edc92ec6c50cd9bc474d6d25e291a74705ae5e1a）

## MinRectFix in Taskbar Centered Condensed / Taskbar Centered Condensed 的 MinRectFix

The supplied zhisync snapshot contains centering and layout logic. The three files checked lack MinRectFix. The implementation described here comes from DarkionAvey's Windhawk mod.

1. Layout measurements combine the horizontal offset, visual scale, rasterization scale and monitor origin. The native vertical coordinates are retained.
2. Each monitor has an immutable snapshot updated by layout events. The mod clears it when the custom surface is unnecessary or during unload. Missed events can leave stale coordinates.
3. Message handlers support ordinary rectangles and packed points. A thread-local record suppresses duplicate edits to the same payload within one second.
4. The mod transforms the horizontal interval, compares titles or process names and breaks ties by proximity. It uses the measured interval on a match, otherwise the transformed interval, then clamps the center and restores the original encoding.

The default taskbar needs fresh measurements and reliable window identity. This project omits the custom surface transform and proximity guesses.

给定的 zhisync 仓库 master 快照 b14813683437a8ad909814d11db491b6ec4629b2 中，TaskbarCenter.cpp 处理客户区、居中和按钮布局。该文件、Taskbar10.cpp 和 dllmain.c 均未发现 MinRectFix。下面的实现来自 DarkionAvey 的同名 Windhawk 项目。

1. 布局过程读取 Taskbar.TaskListButton 的有效根坐标和自动化名称。将水平边界加上布局偏移，围绕缩放中心变换，再乘栅格化比例并加显示器左边界。测量记录的 Y 值仅为占位，修正时保留原生 Y。
2. 每个显示器按设备名保存不可变快照，包含测量按钮、偏移、缩放、DPI 和限制范围。每次布局更新替换快照。无需虚拟表面且缩放接近 1 时清除该屏记录，卸载时清空。日志是否输出与快照是否更新是两个条件。布局事件缺失时仍可能读到旧值。
3. SendMessageW 原调用返回后以及相关消息处理路径检查消息类型、参数和窗口，支持普通 RECT 及压缩角点。线程局部记录以参数地址、HWND、原始值和一秒时间窗避免重复修正。
4. 按目标窗口所在屏取快照。先把原始水平位置按该屏偏移与比例变换，再按标题完全相等、包含、进程名包含分级选择。同级取最接近原始中心的按钮。匹配成功则替换 X 区间，否则仍用变换值。最后限制中心位置并按原编码写回。

默认任务栏没有该项目的虚拟表面。这里沿用按屏测量和及时失效的原则，舍弃布局变换、同分取近、全局消息 Hook 和猜测回退。

[指定仓库源码](https://github.com/zhisync/win.11_ExplorerPatcher/blob/b14813683437a8ad909814d11db491b6ec4629b2/ExplorerPatcher/TaskbarCenter.cpp) · [MinRectFix 源码](https://github.com/DarkionAvey/windhawk-taskbar-centered-condensed/blob/06197c3e1af28e38df0ecee880ce05f682cd526d/taskbar-dock-like.wh.cpp#L5087)

## Windows Animations 1.3.7

An asynchronous UI Automation lookup scores buttons and list items using title and process hints. It maps the physical bounding rectangle into animation coordinates. Its cache checks window identity, monitor, edge, layout generation and the set of top-level windows. A process-level fallback can confuse multiple windows of the same application.

The minimize and restore options were disabled during the initial inspection. Remove Taskbar Window Suffixes 1.1.1 was loaded and modified text returned to taskbar.dll. A controlled comparison is needed to establish its effect.

异步查询遍历指定任务栏下的 UI Automation Button 和 ListItem，按标题、进程提示与词项评分，读取 CurrentBoundingRectangle，再将物理屏幕坐标映射到动画空间。按 HWND、身份标记、显示器、任务栏边和布局代次校验缓存，并检查顶层窗口集合。查询失败时存在进程级和几何回退。这里仅借鉴独立观测和失效检查，进程回退无法区分同一应用的多个 HWND。

本机初查该 Mod 的最小化和还原开关都为 0，随后其安装记录消失。Remove Taskbar Window Suffixes 1.1.1 已加载，源码对来自 taskbar.dll 的 InternalGetWindowText 调用处理后缀。改名能否影响原生匹配需要开关对照。

[Windows Animations 源码](https://github.com/ramensoftware/windhawk-mods/blob/main/mods/windows-animations.wh.cpp#L4409)（Git blob 为 e1b2b72c002e2205e34a7891aea836c01dc53f60）

## Diagnostics and design boundaries / 诊断与设计边界

Use the HWND and task item to identify the button. PID, application ID and path are supporting evidence. An independent check can compare the foreground window after activating each button. Titles and order alone are insufficient.

Compare shared targets for H1, reordered positions for H2, same-process windows for H3, suffix settings for H4 and layout changes with window count for H5.

优先追踪 HWND 到任务项再到按钮的关联。PID、应用 ID 和路径只做辅助校验。独立观测通过按钮激活后的前台 HWND 建立对应关系。标题或顺序相同不能证明身份。探针默认只读，运行中仅使用精确符号，禁止跨版本复用地址。

H1 比较多个 HWND 的原始输出和独立按钮位置。H2 比较同一窗口重排前后的位置。H3 对比同进程不同 HWND。H4 在相同布局下检查后缀开关。H5 记录按钮数和位置变化，区分窗口数、溢出和任务项变化。需要实机证据才能判断。

## Button identity on the test machine / 本机按钮身份实测

The UI Automation tree exposed Taskbar.TaskListButtonAutomationPeer. All 11 visible buttons had a Window: 0x… ID identifying a live HWND. Two windows from PID 17828 occupied distinct rectangles. Other layouts and pinned icons can expose different identifiers.

Version 0.2.0 matched HWNDs in process, but peer Y coordinates were 0–48 while external UI Automation returned 1392–1440. Version 0.2.1 explicitly converts the XAML bounds using the island's screen origin.

系统的 UI Automation 树通过 `Taskbar.TaskListButtonAutomationPeer` 暴露按钮，类名与 XAML 元素的 `Taskbar.TaskListButton` 不同。本次 11 个可见按钮的 AutomationId 均为 `Window: 0x…`，均能解析为有效 HWND。每个按钮的 CurrentBoundingRectangle 直接给出屏幕像素。PID 17828 有两个独立窗口，按钮互不重叠。这个结果支持优先检查窗口标识，仍需验证原生请求 HWND 与按钮标识的一致性。其他布局和固定图标可能使用不同格式。

0.2.0 实测确认进程内的 AutomationPeer 能按 HWND 匹配按钮，但 GetBoundingRectangle 的 Y 为 0–48。外部 UIA 输出为 1392–1440。两种接口在本机上的坐标原点不同。0.2.1 使用 XAML 变换和承载窗口原点进行显式转换。 [微软 AutomationPeer 文档](https://learn.microsoft.com/en-us/uwp/api/windows.ui.xaml.automation.peers.automationpeer.getboundingrectangle?view=winrt-26100)
