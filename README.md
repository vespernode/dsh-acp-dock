# DSH ACP Dock

`@vespernode/dsh-acp-dock` 是 DeepSeek Harness（DSH）的外部 ACP Agent 接入与编排插件。ACP 是让 DSH 与外部 Agent 通信的协议。通过同一个会话入口，你可以选择不同 Agent 的模型，也可以把任务交给另一个 Agent 处理。

## 主要能力

- **统一接入**　支持 Claude Code、Codex、Antigravity、Cursor、Devin 和自定义 ACP Agent。可在 DSH 中管理连接、账号和模型。
- **参数化选模**　模型选择器按 Agent 分组选项，展示模型支持的配置和推理档位。推理档位按模型展示和校验，切换模型时使用目标模型自己的设置。
- **跨模型上下文交接**　借鉴 T3 Code，会话内切换 Agent 时可带上此前的可见对话。通过 `acp_delegate` 委派任务时，可设置 `handoff_context: 'recent'`，让子 Agent 在独立会话中收到一段近期上下文。
- **CLI 更新与 Agent Teams**　可在 Agent 设置中检查并更新支持托管更新的 CLI。宿主开启 Agent Teams 后，已配置的外部 Agent 可以加入团队协作。

## 快速上手

1. 首次使用时，先打开 DSH 桌面端完成初始化，再退出。使用桌面端随附的 `dsh` 命令安装到 `desktop` profile。

   ```sh
   dsh plugin --profile desktop add github:vespernode/dsh-acp-dock
   ```

2. 重新打开 DSH，进入 **设置 → Agent**，选择或新增 Agent，完成登录或填写启动命令与凭据。测试连接、同步模型，然后启用该 Agent。
3. 回到会话，在底部模型选择器中选定 Agent、模型和可用的推理档位。需要委派时，先在 Agent 设置中开启 **允许作为子代理**。

### 把当前讨论交给另一个 Agent

先用 `acp_agents` 查看实际的 Agent 和模型 ID，再用 `acp_delegate` 发起任务。下面以实例 ID 为 `codex` 为例。

```json
{
  "agent": "codex",
  "prompt": "根据前面的讨论列出回归测试场景。",
  "handoff_context": "recent"
}
```

委派依赖 DSH 桌面端的子代理和确认服务。如需指定模型，请传入 `acp_agents` 返回的实际模型 ID。

### 从 dsh-acp-agents 切换

在原有桌面 profile 中用新包替换旧插件。继续使用原来的 `DSH_HOME`，默认目录是 `~/.dsh`。新包沿用已有账号目录、Provider ID 和运行时数据，并读取原有文件。

- `acp-agents.json` 保存 Agent 实例和模型配置。
- `acp-agent-sessions.json` 保存 DSH 会话与外部 Agent 会话的映射。
- `acp-tasks.json` 保存委派任务的状态和回执。

## 致谢 / Acknowledgments

- 感谢最上游原作者提供 DSH ACP 插件和 T3 Code 的 MIT 开源实现。[ChisaAlter/dsh-acp-agents](https://github.com/ChisaAlter/dsh-acp-agents) · [pingdotgg/t3code](https://github.com/pingdotgg/t3code)
- 感谢上游维护者持续维护和改进 DSH ACP 插件。[wtiaw/dsh-acp-agents](https://github.com/wtiaw/dsh-acp-agents)
