# DSH ACP Dock

> 基于 [ChisaAlter/dsh-acp-agents](https://github.com/ChisaAlter/dsh-acp-agents)（MIT）修改。

`@vespernode/dsh-acp-dock` 是面向 DeepSeek Harness（DSH）的外部 Agent 接入与编排插件。它把多种基于 ACP（Agent Client Protocol）的外部编码 Agent 接入 DSH，让你在同一个工作台里切换不同 Agent 的模型、跨模型交接上下文，或将子任务委派给其他 Agent 协同完成。

## 定位与技术路线

本项目不是独立的桌面应用，而是运行在 DSH 内部的 Cordis 插件：界面、会话管理、审批流、沙箱与 Agent Teams 均复用 DSH 原生能力，插件本身专注于**外部 Agent 的全 ACP 接入、会话桥接、模型参数管理与多 Agent 编排**。

与 [T3 Code](https://github.com/pingdotgg/t3code) 相比，两者在体量与形态上差异很大——T3 Code 是自带完整桌面端、服务端和多种内置 Agent 的独立产品，而本项目只是 DSH 内的轻量接入层，绝大部分外部 Agent 均通过 ACP 协议接入。本项目仅复用了 T3 Code 中与 ACP 相关的 provider 运行时代码（`provider-acp`、`provider-acp-registry`、`effect-acp` 等 148 个 TypeScript 文件，锁定在上游提交 `531cee6`），在构建期打包为 `lib/vendor/agent-runtime.cjs` 与 `lib/vendor/mcp-bridge.cjs`。所有额外引入的上游修复与本地适配补丁均逐条登记在 `tools/runtime-build/upstream/SOURCE.json` 中，便于追溯与校验。

## 核心特性

### 1. 多 Agent 统一接入与独立账号隔离
- 内置 **Claude Code**、**Codex**、**Antigravity**、**Devin** 预设，同时支持 **Cursor** 与自定义 ACP Agent。
- 每个 Agent 实例拥有独立的凭据目录（`acp-profiles/`）、环境变量和模型配置；关闭 Agent 后仍保留登录态，可随时重新启用或按需增删实例。

### 2. 模型目录探测与参数化选模
- 自动探测并同步外部 Agent 暴露的模型目录，在 DSH 选择器中按 Agent 分组展示。
- 推理档位（effort）与配置项按模型独立维护与校验，切换模型时自动采用目标模型自身的参数，不会串用上一个模型的配置；支持模型收藏、隐藏与上下文窗口识别。

### 3. 会话桥接与跨模型上下文交接
- 将外部 ACP 会话适配为 DSH 的 LLM Provider，在同一会话内切换 Agent 时可将此前的可见对话一并交接。
- 自动识别并隔离标题生成、摘要压缩、视觉描述、下一句预测等辅助调用，避免污染外部 Agent 的真实对话历史。
- 发起委派时支持 `handoff_context: "recent"`，让子 Agent 在独立会话中携带近期上下文直接开工。

### 4. 子代理委派与 Agent Teams 协作
- 通过内置 MCP 服务向宿主暴露委派与团队工具，支持查看可用实例、派发异步任务、拉取回执与取消执行，任务状态持久化到 `acp-tasks.json`。
- 模型发起的委派受 DSH 桌面端确认机制保护，并在界面展示实时活动状态；宿主开启 Agent Teams 后，外部 Agent 可直接接入共享任务板参与协作。

### 5. 受管 CLI 版本检查与更新
- 支持对接 ACP Registry 与 Antigravity 官方 manifest，在 **设置 → Agent** 中检查版本并完成受管 CLI 的就地更新。

### 6. 安全与沙箱边界
- 严格遵循审批策略与沙箱模式，`read-only` 与 plan 模式下不授予静默执行权限。
- 对委派工作目录与文件访问执行符号链接规范化及路径逃逸校验（包含 Windows UNC 与设备路径边界检查）。
- 内置 MCP 服务的通信令牌按连接动态签发并在结束时回收。

## 安装与配置

### 前置条件
- 已安装并完成首次初始化的 **DSH 桌面端**（提供 `dsh` 命令）
- **Node.js** `^22.19.0 || >=24.0.0`

### 安装步骤

1. 退出 DSH 桌面端，将插件安装到 `desktop` profile：

   ```sh
   dsh plugin --profile desktop add github:vespernode/dsh-acp-dock
   ```

2. 重新启动 DSH，打开 **设置 → Agent**，选择内置预设或新建自定义 ACP Agent，完成登录或配置启动命令与凭据。
3. 执行连接测试并同步模型，启用该 Agent。如需作为子代理被调用，同时开启 **允许作为子代理**。
4. 回到会话窗口，即可在模型选择器中切换对应的 Agent、模型及推理档位。

### 从 `dsh-acp-agents` 迁移与互斥说明

为保证原有数据可直接沿用，本包保留了 `/dsh-acp-agents` RPC 路由、Provider ID 前缀及 `~/.dsh` 下的存储文件名：

- **请勿同时启用** `dsh-acp-dock` 与 `dsh-acp-agents`，两者会争用同一套路由与配置；切换前请先禁用或移除旧插件。
- 两者共享 `DSH_HOME`（默认 `~/.dsh`），旧插件（如上游 `0.5.0`）生成的 `acp-*.json` 配置与 `acp-profiles/` 账号目录可直接复用。
- 本仓库版本号从 `0.1.0` 起步，与上游 `0.5.x` 属于独立版本线，上游修复需按需手动合并。

## MCP 工具与委派示例

插件内置 MCP 服务提供以下工具：

| 工具 | 说明 |
| --- | --- |
| `acp_agents` | 列出当前可委派的 Agent 实例、模型 ID 与能力 |
| `acp_delegate` | 向指定 Agent 发起委派任务，支持附带近期上下文 |
| `acp_result` | 查询或读取委派任务的执行结果 |
| `acp_cancel` | 取消正在运行的委派任务 |
| `team_task_create` / `team_task_list` / `team_task_get` / `team_task_update` | Agent Teams 共享任务板操作 |

委派前建议先调用 `acp_agents` 获取实际的实例 ID 与模型 ID，再调用 `acp_delegate`（以 `codex` 为例）：

```json
{
  "agent": "codex",
  "prompt": "结合前面的讨论，补充需要覆盖的回归测试场景。",
  "handoff_context": "recent"
}
```

## 本地数据与项目结构

### 运行时数据（默认位于 `~/.dsh`）

| 文件 / 目录 | 用途 |
| --- | --- |
| `acp-agents.json` | Agent 实例与模型配置 |
| `acp-agent-sessions.json` | DSH 会话与外部 ACP 会话映射 |
| `acp-tasks.json` | 委派任务状态与回执记录 |
| `acp-error.log` | 插件错误日志 |
| `acp-profiles/` | 各 Agent 实例独立的账号与凭据目录 |

### 代码模块

| 路径 | 职责 |
| --- | --- |
| `lib/index.js` | Cordis 插件入口，接入 `llm`、`connection`、`webServer` |
| `lib/presets.js` | 内置 Agent 预设、Provider ID 与运行环境构造 |
| `lib/acp-session.js`、`lib/acp-turn.js` | ACP 会话生命周期与回合调度 |
| `lib/catalog-models.js`、`lib/acp-config-options.js` | 模型目录探测与模型参数规范化 |
| `lib/llm-adapter.js`、`lib/prompt-context.js` | LLM Provider 适配、辅助调用过滤与上下文交接 |
| `lib/delegation*.js`、`lib/tasks.js`、`lib/desktop-confirm.js` | 任务委派、目录安全校验、桌面确认与持久化 |
| `lib/team.js` | Agent Teams 协作工具 |
| `lib/cli-updater.js` | 受管 CLI 版本检查与更新 |
| `lib/mcp-server.js`、`lib/http-transport.js` | 内置 MCP 服务、RPC 与 HTTP 传输 |
| `client-src/` → `client/` | DSH 设置页与模型选择器前端（esbuild 构建） |
| `tools/runtime-build/` → `lib/vendor/` | ACP 运行时快照构建与一致性校验 |

## 开发与验证

```sh
npm test              # 运行主测试集
npm run test:client   # 运行前端兼容测试
npm run build:client  # 重新构建前端产物
npm run check:client  # 校验前端产物与源码一致
npm run check:runtime # 校验运行时产物与快照一致
npm run check:t3code  # 校验上游快照元数据与本地补丁
npm run sync:t3code   # 同步 T3 Code 运行时快照
```

## 许可证与致谢

本项目采用 MIT License，`LICENSE` 中保留原作者版权声明。内置 ACP 运行时改编自 T3 Code，相关版权与许可说明见 `THIRD_PARTY_NOTICES.md` 与 `tools/runtime-build/upstream/LICENSE`。

- 感谢最上游原作者提供 DSH ACP 插件和 T3 Code 的 MIT 开源实现：[ChisaAlter/dsh-acp-agents](https://github.com/ChisaAlter/dsh-acp-agents) · [pingdotgg/t3code](https://github.com/pingdotgg/t3code)
- 感谢上游维护者持续维护和改进 DSH ACP 插件：[wtiaw/dsh-acp-agents](https://github.com/wtiaw/dsh-acp-agents)
