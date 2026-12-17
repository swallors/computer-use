## 2026-12-17 | macOS 后台输入性能与命中复核

Codex（GPT-6）在 macOS 26.2 Intel、Swift 6.3.2 上执行。用户要求对速度和精准度优化给出计划、分版测试、边界及最终对比。

- ComputerUseService 的 sky_key 输入与按键沿用 actionResult，禁用回读时省去完整截图和 AX 刷新。调用方需要界面结果时须显式观察。保留原有只读恢复和原生默认回读。
- SkyClickSimulation 在启动及目标按下前核对 WindowServer 单窗身份、位置及尺寸，过期时要求重新观察。
- OpenComputerUseKitTests 新增窗口几何断言。macos-text-input-smoke 增加实际输入和退格观察。macos-disabled-control-smoke 识别禁用标签。MacOSSnapshotGeometryFixture 先将带 ICC 的 PNG 统一为 sRGB，再用原阈值验色。macos-tree-budget-smoke 以根和缩进行的连续索引计数，避免把文件大小误认成节点。
- 分版结果见 [执行计划](../../exec-plans/completed/20261217-input-readback.md)。Release、Debug 均编译通过。真实输入、窗口、动作结果、禁用控件、身份、截图与 AX 观测、批读和几何夹具通过。大目录完整观察超出默认时间。CLT 无 XCTest，单独链接 Debug 模块执行几何断言通过。没有重建安装包或改动权限。

## 后续 AX 定位优化

用户同意以 C 为基准继续 D、E 实验。AccessibilitySnapshot、ComputerUseService、ToolDispatcher、工具定义、CLI 与 Node REPL 支持按集合限制直接子项和仅按标签查询，旧按钮索引在改名后失效。新增参数校验、真实面板与改名回归。Release 及 Node REPL 测试通过，未安装，XCTest 仍不可用。分版范围与未验证项见 [执行计划](../../exec-plans/completed/20261217-ax-budget.md)。

## 大集合自动观察与深读复测

按用户确认继续优化 AX。AccessibilitySnapshot 根据行集合大小、选中项与可见行自动抽样；AXSnapshotReadCache 对行文本采用较小预取集。补充工具说明、语义边界和真实文件面板测试。跨版本对照与未解决的显式深读超时见 [执行计划](../../exec-plans/completed/20261217-ax-auto.md)。不合入并发实验，不替换安装版。

## F 版编辑序列
按用户确认继续优化动态等待和批处理。新增 macOS input_sequence 与 REPL inputSequence，复用 sky_key 焦点周期，普通退格按光标变化动态等待。同步原生工具契约、JS、真实文本和参数测试。见 [分版验证](../../exec-plans/completed/20261217-input-sequence.md)。未更新安装包。
