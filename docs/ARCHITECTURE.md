# Architecture and scope / 架构与实施边界

## Native calls and diagnostics / 原生调用与诊断

The x64 mod runs in explorer.exe. It loads Taskbar.dll from System32 and requires three exact symbols for the minimize rectangle calls. The taskbar view must expose TaskbarFrame::MeasureOverride. Windhawk resolves the symbols for the loaded modules using its default cache.

If Taskbar.View.dll is already loaded, Windhawk applies both sets of hooks after Wh_ModInit. Otherwise, the mod watches LoadLibraryExW in kernelbase.dll and checks again in Wh_ModAfterInit. It also checks ExplorerExtensions.dll for the required frame symbol on older shells. Only one caller installs the view hooks. Until those hooks are ready, or if installation fails, the original rectangle is used.

The outer hook calls the original function and uses thread-local state to associate the two list queries with one request. Nested requests go directly to the original handler. The log includes the window, process, monitor, DPI, task item and both rectangles. Task item addresses are meaningful only within the request. An independent process reads UI Automation and window properties for comparison.

独立 Windhawk 单文件 Mod 限定 explorer.exe 和 x86-64。初始化时从 System32 加载 Taskbar.dll，按完整修饰名解析三个最小化矩形相关符号。任务栏视图需要提供 TaskbarFrame::MeasureOverride。Windhawk 使用默认缓存解析已加载模块的符号。

若 Taskbar.View.dll 已加载，Windhawk 在 Wh_ModInit 返回后统一应用两组挂钩。否则，Mod 监听 kernelbase.dll 的 LoadLibraryExW，并在 Wh_ModAfterInit 中复查。旧版外壳也可通过 ExplorerExtensions.dll 提供必要的框架符号。只有一个调用方负责安装视图挂钩。视图挂钩就绪前或安装失败时，沿用原始矩形。

Handle 以线程局部状态标记一次请求。重复进入时直接调用原函数。Single 和 Multi 记录当前请求期间的任务组、任务项和 HRESULT，原函数成功时读取临时 RECT。Handle 返回后读取两个 POINTS，记录请求序号、时间、PID、HWND、显示器、窗口 DPI、原始和最终坐标。探针只保留当前调用的栈上状态。日志的任务项地址仅用于同次调用核对。

路径标记 `unobserved` 表示两个内部入口都未命中，`list-failed` 表示最后一次查询失败，`list-returned` 表示返回成功。只有和独立按钮位置比较后才能判定是否发生错误回退。

外部采样程序在独立进程读取 UI Automation 和窗口属性存储，避免 Explorer UI 线程等待 COM 查询。其结果以采样时间、显示器、HWND 和 PID 对照，按钮自动化 ID 只作为辅助信息。

## Live correction / 实时修正

1. A successful frame measurement or pointer entry supplies a weak frame reference. The mod keeps one frame per thread for up to eight threads. Lock contention skips the operation. XAML calls run outside the lock.
2. After S_OK, the mod scans up to 512 nodes and 32 levels in the current frame. It matches the exact HWND in the visible button's automation ID. It converts XAML units to pixels with the root scale and adds the screen origin of the island's client area.
3. The mod checks visibility, uniqueness, screen bounds, thread ownership and the signed coordinate range. With matching vertical bounds, it corrects one-pixel targets, centers outside the button and oversized group rectangles. Version 0.2.2 performs this automatically.
4. Each request measures the current layout. An unavailable frame, ambiguous identity or incomplete scan preserves the native coordinates. Multiple taskbars sharing one thread can cause the frame and host to belong to different monitors. This case and the runtime cost still need testing.

1. TaskbarFrame 的 MeasureOverride 和 TaskListButton 的 OnPointerEntered 在原调用成功后捕获所属任务栏的弱引用。每个线程最多保留一个 frame，最多八个线程。锁竞争时直接跳过，所有 XAML 查询都在锁外完成。
2. 原生查询返回 S_OK 后，在同线程的已加载 frame 中遍历最多 512 个节点、32 层，读取可见 TaskListButton 的 AutomationPeer。只接受完全解析为当前 HWND 的 `Window: 0x…` 标识。使用 TransformToVisual 和 TransformBounds 获取相对 XAML 根的 DIP 边界，乘 RasterizationScale 后取整得到局部像素。查找同线程同屏的唯一 DesktopWindowContentBridge，用 ClientToScreen 获取客户区原点，逐边相加得到屏幕坐标。日志分别记录 local、origin 和 button。
3. 校验窗口存活、按钮唯一、可见、坐标可表示、任务栏同屏同线程、按钮在任务栏边界内。要求原始矩形与按钮纵向边界一致。对于 1 像素宽的目标、中心在按钮外或覆盖整个按钮且明显更宽的组矩形，写入两个 POINTS。0.2.2 起自动执行修正。
4. 不缓存坐标。窗口关闭、布局变化或弱引用失效时重新读取。缺少 frame、线程不一致、按钮未加载、标识未知或超过预算时保留原值。同一线程的多个任务栏只能捕获最近一个，可能发生框架与承载窗口跨屏错配。实际开销和多屏行为待验证。

## 0.2.3 button lookup / 0.2.3 按钮查找

The index holds weak references to buttons, keyed by HWND. It is scoped to the captured frame on its UI thread. The mod uses a full scan if a secondary tray is present or any of the three optional lifecycle hooks is unavailable. A layout measurement, element preparation or clearing, or task item property change invalidates the index. A hit rechecks the frame, HWND and visibility, then measures the button again. No rectangle is cached.

索引按 HWND 保存按钮弱引用，限定在当前 UI 线程捕获的任务栏框架内。存在副任务栏或三个可选生命周期 Hook 中任意一个不可用时，继续完整扫描。布局测量、元素创建或回收、任务项属性变化都会使索引失效。命中后重新核对框架、HWND 和可见性，实时测量按钮。索引不保存矩形。

The mod publishes the index after a complete scan of a stable layout with one visible match for the requested window. A duplicate HWND gets an empty weak reference. Looking up that HWND triggers a full scan while other windows can still use the index. An expired reference or an identity mismatch triggers a fresh scan. The runtime coverage of lifecycle notifications still needs verification.

布局稳定、扫描完整且目标窗口只有一个可见匹配项时，Mod 保存索引。重复的 HWND 用空弱引用标记，查询该窗口时完整扫描，其他窗口仍可使用索引。弱引用失效或身份不一致时重新扫描。生命周期事件能否覆盖所有实际变化仍需实机验证。

## 0.2.4 offscreen buttons / 0.2.4 屏幕外按钮

A full scan can encounter several elements with the same HWND. It counts offscreen elements separately and continues looking for a single visible match. Only that match can supply a rectangle. An incomplete scan, multiple visible matches or an offscreen-only result leaves the original rectangle intact.

完整扫描可能遇到多个带有同一 HWND 的元素。屏幕外元素单独计数，扫描继续查找唯一可见的匹配项。只有该匹配项可以提供目标矩形。扫描未完成、有多个可见匹配项或只有屏幕外元素时保留原始矩形。

## 0.2.5 automatic frame discovery / 0.2.5 自动获取任务栏框架

If the current UI thread has no loaded frame, the mod also checks the frame after layout arrangement and walks up from the ItemsRepeater when a button is prepared or cleared. These callbacks use the same weak reference as measurement and pointer entry. A lookup before any of these events can still return no-frame.

当前 UI 线程缺少已加载的框架时，Mod 会在排列布局后检查框架，也会在按钮准备或清理时从 ItemsRepeater 向上查找。所有入口与布局测量、鼠标移入共用同一个弱引用。若查询早于这些事件，仍可能返回 no-frame。
