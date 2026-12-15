## 2026-12-15 14:27 | 同步 v1.1.7 并保留虚拟显示器

### 执行环境
Codex，GPT-6，macOS x86_64，Swift 6.3.2，Node.js 22。

### 用户需求
同步上游功能，保留已有虚拟显示器和窗口恢复能力。

### 变更与原因
- 从 `0da1c69` 快进到 `717c75f`，包含 v1.1.7 和发布验证记录。未引入后续删除虚拟显示器的上游 #234。
- `apps/OpenComputerUseSmokeSuite/Sources/OpenComputerUseSmokeSuite/main.swift` 的工具集合补入新增的 `list_windows`。在独立 MCP 进程中检查 `window_id` 始终可用，只有开启虚拟显示器时才提供 `keep`、`agent_display` 和 `restore`。保留完整工具名和数量断言。
- 核对 `packages/OpenComputerUseKit/Sources/OpenComputerUseKit/AgentDisplay.swift`、`VirtualDisplayConfig.swift` 和 `packages/OpenComputerUseVirtualDisplayShim/` 与同步前一致。

### 验证
- `node --test scripts/node-repl/*.test.mjs` 通过 53 项。
- `./scripts/run-tool-smoke-tests.sh` 构建、工具与光标检查通过。只验证虚拟显示器开关和协议，未改变真实屏幕布局。
- 当前 Command Line Tools 环境缺少 XCTest，`swift test` 未能编译测试目标。
