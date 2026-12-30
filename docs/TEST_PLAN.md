# Native minimize destination tests / 原生最小化落点验证

## Baseline / 基线

On Windows 11 25H2 build 26200.8655, use the default taskbar, Never Combine and enabled animations. Note each display's scaling, button order and the suffix mod's status. Enable Windhawk logging. Record the source version and Git blob, editor build result and loaded version separately. The original diagnostic run used 0.1.1.

1. Activate each button to identify the window, including windows with identical titles. Repeat after reordering.
2. Minimize each window from its title bar and observe the destination. Restore it from the taskbar and record the effect.
3. Correlate records by MinRect sequence number. Compare the HWND and rectangles with independent measurements. Record group, item and HRESULT when present.
4. Compare the baseline, corrected and disabled runs on the same layout. Use signed screen pixels. Check the target center against the actual button and mark ambiguous or overflow cases separately.

在 Windows 11 25H2 26200.8655 上确认默认任务栏、从不合并、系统窗口动画开启。记录各屏缩放、任务栏所在屏、按钮排列以及 Remove Taskbar Window Suffixes 的开关状态。选用无敏感内容的测试窗口。记录源码版本、Git blob、编辑器编译结果和实际加载版本。初始测试使用诊断版 0.1.1。打开 Windhawk 的「启用日志」和「显示输出的日志」。

1. 先用按钮逐个激活窗口，按显示器和位置记录对应窗口。遇到同名窗口，按实际激活结果区分。重新排序后重新记录。
2. 用窗口标题栏最小化按钮逐个操作。每次目视记录目标按钮和实际落点，等待动画结束后再操作下一项。用任务栏按钮还原，单独记录还原效果。
3. 按日志中的 MinRect 序号关联内部查询与最终输出。记录 HWND、PID、任务组和任务项、查询次数和 HRESULT、原始与最终矩形。用外部采样核对按钮数量、可见位置和应用标识。索引命中时按钮计数来自建索引时的扫描。未采到的项目留空，避免用窗口数代替按钮数。
4. 对比同一屏、同一布局下的诊断、修正和禁用结果。坐标使用有符号屏幕像素。原始矩形可能比按钮窄，先核对中心是否落在对应按钮内，再判断是否需要修正。重叠、溢出或无法确定身份时单独标记。

## Scenarios and pass criteria / 场景与通过条件

| Scenario / 场景 | Action / 操作 | Pass criteria / 通过条件 |
| --- | --- | --- |
| T1 | Minimize and restore one window / 仅打开一个测试窗口，最小化再还原 | The correct button and native animation are visible / 目标对应本窗口，原生动画可见 |
| T2 | Minimize three applications / 三个不同程序依次最小化 | Each lands on its own button / 三个落点与各自按钮一致 |
| T3 | Repeat six applications twice / 六个不同程序逐个最小化并还原，重复两轮 | All destinations and visual effects match / 每个窗口都命中自己的按钮，原生效果目视一致 |
| T4 | Open ten windows and inspect compression / 十个窗口，记录按钮压缩与溢出 | Visible buttons match and uncertain targets keep the original / 可见按钮对应正确，无法可靠识别时保留原值 |
| T5 | Open two windows of one application with identical titles / 同一应用两个窗口，另测同名窗口 | Each HWND maps to a separate button / 两个 HWND 对应两个按钮，无串扰 |
| T6 | Reorder buttons and minimize immediately / 拖动按钮后立即重复操作 | The new position is used / 新落点随按钮更新 |
| T7 | Restart Explorer after saving work / 保存工作后由用户重启 Explorer | The new process logs requests / 新进程重新加载并能记录请求 |
| T8 | Toggle the suffix mod and restore its setting / 同一组窗口下对照后缀 Mod 开关 | Window associations stay correct / 对应关系稳定，测试后恢复原设置 |
| T9 | Test both displays and negative coordinates / 主副屏分别测试，包含负坐标屏 | The correct taskbar is used / 目标在实际承载该窗口按钮的任务栏 |
| T10 | Test 100%, 125%, 150% and 200% scaling / 分别验证 100%、125%、150%、200% 缩放 | The physical coordinates match / 物理坐标与可见按钮一致 |
| T11 | Rapidly minimize and restore, then replace a window / 连续最小化和还原，随后关闭并新建窗口 | No stale association or failure / 无异常、无过期绑定 |
| T12 | Disable the mod and repeat T3 / 禁用 Mod 后重复 T3 | Native behavior resumes / Hook 卸载，系统恢复原始行为 |

## Evidence / 判断依据

H1 requires different windows and buttons sharing one original target. H2 requires the old position to persist after reordering. H3 compares windows from the same application. H4 changes only the suffix mod. H5 compares the layout and task items as the window count changes. Zero list calls only establish that neither monitored entry point was observed.

Compare timing, easing, scale and opacity visually. If the native rectangle already points to the correct button but the animation misses, pause correction and investigate the downstream consumer.

H1 需要不同 HWND 和不同实际按钮却得到同一原始目标的记录。H2 需要重排后原始输出仍落在旧位置。H3 需要同一应用的独立窗口对照。H4 需要只改变后缀开关的对照。H5 需要窗口数量变化前后的按钮布局与任务项证据。内部查询次数为零只能说明没有观测到这两个入口，仍需排查其他调用路径。

速度、曲线、缩放和透明度按现场观察对比。该方法不能给出逐帧误差。若原始输出已位于正确按钮内而实际落点错误，暂停修正，继续检查下游消费者。

## 0.2.7 lookup and fallback / 0.2.7 索引与回退

Use one taskbar and check for `MinRect hooks ready` with `index=1`. Record requests by Explorer process, sequence and tick. Deduplicate repeated lines. A layout update can invalidate the index, so record the first scan separately from subsequent lookups.

使用单任务栏，确认 `MinRect hooks ready` 中的 `index=1`。按 Explorer 进程、请求序号和 tick 关联日志，重复行只算一次。布局变化会使索引失效，区分首次扫描与后续查询。

| Case / 场景 | Check / 核对 |
| --- | --- |
| Stable layout / 稳定布局 | Alternate a tray-reopened window with a regular window. After a complete scan, a duplicated HWND uses `lookup=scan` while a regular button can use `lookup=index`. / 交替最小化托盘重开的窗口和普通窗口。完整扫描后，重复 HWND 走 `scan`，普通按钮可命中 `index`。 |
| Visibility / 可见性 | For a shared HWND, check `offscreen` and `matches` on the scan. Only one visible match can supply the target. Multiple visible matches give `incomplete`, offscreen-only gives `offscreen-only`. / 扫描时核对屏幕外计数和可见匹配数。多个可见匹配或仅有屏幕外元素时保留原值。 |
| Coordinates / 坐标 | Compare `raw`, `button`, `final` and the visible destination. A vertical mismatch keeps `raw`. With matching vertical bounds, `corrected` uses the button rectangle and `native` preserves the original. / 纵向边界不符时应为 `vertical-mismatch`，保留原值。纵向一致时，修正应落在目标按钮，原生路径保留原值。 |
| Reload / 重载 | Record the first request before pointer movement, then repeat after moving over a button. Check the frame source and any `no-frame` result. / 静止布局下记录首次请求，再移入按钮复测。核对框架来源和 `no-frame` 回退。 |

If the environment lacks duplicate elements, record that case as untested. With a secondary taskbar or disabled indexing, expect scans. Record the outcome of each case separately from T1–T12.

无法复现重复元素时标记该项未测。有副任务栏或索引不可用时预期走扫描。逐项记录结果，另按实际覆盖情况填写 T1–T12。

## 0.2.8 combined buttons / 0.2.8 合并按钮

Use a centered taskbar and two windows of one app plus a separate control app. With Always combine, both windows of the same app should use the visible group button, including after it moves behind the control app. With Never combine, each window should use its own visible button. With When the taskbar is full, keep the same two windows and open additional non-sensitive windows to trigger automatic grouping. Verify their targets before and after the visible layout changes.

在居中的任务栏上打开同一应用的两个测试窗口和另一个对照应用。「始终合并」时，同组两窗应落到可见组按钮，组按钮移到对照应用后也应如此。「从不」时，两窗应分别落到各自的按钮。「任务栏已满时」使用同一对窗口，在打开额外的无敏感内容窗口触发自动合并前后分别核对。

Correlate each request's `raw`, `button`, `final` and `target` with independent UI Automation button bounds. Confirm that correct native targets are kept and that ambiguous group ownership or invisible buttons keep the original destination. Capture the same layout once with the mod disabled.

逐个请求将 `raw`、`button`、`final` 和 `target` 与独立采样的 UI Automation 按钮边界对应。原始落点正确时应保留，组按钮不可见或归属不明确时也应沿用原始落点。在相同布局下禁用 Mod 录制一次对照。
