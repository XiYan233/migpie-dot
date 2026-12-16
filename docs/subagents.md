# Dot 协作如何确认子代理执行

2026-12-16，在 macOS 上用 Codex CLI 0.172.0 验证。**建议让主任务明确分工，按独立线程统计执行结果。** 如果产品需要精确控制发起的任务数量，可以另外提供由客户端管理的独立会话。

**为什么不再发送 `multiAgentMode`**

当前网关的 [AddUserMessage 请求](../lib/aeon-client.mjs#L1956) 走 ASB。用户报告的 HTTP 400 说明该服务在解析 protobuf 时就拒绝了这个字段。Codex App Server 的 `turn/start` 使用另一套协议。本机稳定版 `TurnStartParams` 没有这个字段，实验版中 `TurnStartParams`、`ThreadStartParams` 与 `ThreadSettingsUpdateParams` 都把它标为已弃用且忽略。可以在临时目录复核本机版本。

```sh
codex --version
schema_dir=$(mktemp -d)
codex app-server generate-ts --out "$schema_dir/stable"
codex app-server generate-ts --experimental --out "$schema_dir/experimental"
rg -n -B 3 'multiAgentMode\?' "$schema_dir/stable/v2" "$schema_dir/experimental/v2" -g '*Params.ts'
codex features list | rg 'multi_agent'
```

实验版 `TurnStartParams.ts` 的原文为 `@deprecated Ignored. Use effort: "ultra" for proactive multi-agent behavior.` 本机 `features.multi_agent_v2` 是 Codex 运行时选项，和单次消息的字段分属不同层次。不要把它复制进 ASB 请求。

[官方子代理指南](https://developers.openai.com/codex/subagents/)说明，明确要求分工可以触发委派。支持 Ultra 的模型和账号还可以主动委派。Ultra 不保证启动指定数量。当前插件的[档位映射](../lib/constants.mjs#L315)保留 `gpt-6.3-astra` 的 Ultra，`gpt-6.2-sol` 则映射到 Max。接入本机 App Server 时应以 `model/list` 的结果选择模型和档位。

**本机实验**

启动真实的 `codex app-server --stdio`，使用临时目录、只读临时线程和本地模拟 Responses 服务。模拟模型按脚本返回两次独立的委派工具调用，由 Codex 执行。实验没有使用用户账号、云端模型或项目文件。两轮实验均省略 `multiAgentMode`。

| 进程配置 | 观察到的启动信号 | 观察到的完成信号 |
| --- | --- | --- |
| `features.multi_agent_v2=true` | 两个 `subAgentActivity` 的 `kind=started`，路径各为 `/root/apple`、`/root/pear` | 两个子线程各自的 `turn/completed`，以及父线程上的两条 `kind=completed` |
| `features.multi_agent_v2=false` | 两个 `collabAgentToolCall` 的 `tool=spawnAgent`，分别提供不同的 `receiverThreadIds` | 两个子线程各自的 `turn/completed`，状态为 `completed` |

两组都创建了两个不同于父线程的线程。模拟提供方缺少模型元数据，主轮次请求 Ultra，模拟服务实际收到 Medium。实验验证的是本机调度与事件格式，不能说明真实模型会自主委派、某个账号支持 Ultra，或 Dot 云端会发送同样的事件。

区分工具调用结束与子代理执行结束时，需要留意两个细节。

- V2 的一条 `kind=started` 活动会先后出现在 `item/started` 和 `item/completed` 中。后者只表示这条活动记录已结束。按 `agentThreadId` 去重，读取 `kind` 判断代理进度。
- V1 的 `spawnAgent` 调用显示 `completed` 时，`agentsStates` 仍是 `pendingInit`。只能由相应子线程的轮次状态或该代理后续的完成状态确认执行结束。主线程也可能在工具调用失败后返回 `completed`。

**建议接入步骤**

1. 复用 [delegateTask](../lib/delegation.mjs#L80) 中的文件快照、权限检查和任务分工。现有 `count` 只写入主任务指令。可以用“启动两名独立子代理。第一名核对 3 件、单价 12 元、优惠 5 元的应付金额。第二名独立检查数量为零和未填数量的区别。等待两人完成后逐项汇总。”做只读验收。
2. 在现有 ASB 路径上继续按[可观测的上游活动](../lib/aeon-client.mjs#L1545)统计。接入本机 App Server 时，另写适配器按下面的流程处理 JSON-RPC 通知。不要假设 ASB 也会发 V1 消息。
3. 给面板和 MCP 返回 `agentsRequested`、`agentsSeen`、`agentsCompleted`。例如请求 2 个、看到 1 个且完成 1 个，显示“请求 2 个，已观察到 1 个，已完成 1 个”。当前[面板](../ui/collaboration.js#L203)此时显示 1/1。零事件显示“未确认子代理启动”，保留主任务结果。避免在没有收到事件时自动重发，以免重复消耗。
4. 把已完成的子任务和主任务的状态分开。跟踪本次父任务的子线程集合，对每个子线程按轮次处理状态。忽略其他任务的通知。若要证明并发，还需验证两个子任务的执行时间有重叠。

[App Server 公开协议](https://developers.openai.com/codex/app-server/)使用一行一条 JSON 消息。先发 `initialize`，收到响应后发 `initialized`，再用 `model/list` 选择支持的模型。以下为简化的客户端调用示意，`rpc` 按请求 ID 匹配响应，通知监听器需在发起任务前安装。

```js
const { thread } = await rpc("thread/start", {
  model, ephemeral: true, sandbox: "read-only", approvalPolicy: "never",
})
const { turn } = await rpc("turn/start", {
  threadId: thread.id,
  input: [{ type: "text", text: prompt }],
  effort,
})
```

`turn/start` 的响应仅确认任务已受理。跟踪父线程和父轮次的 `item/completed`，记录对应子线程 ID，另行匹配这些子线程的 `turn/completed`。主线程只有在自身 `turn/completed` 且状态成功时才可提交汇总。收到取消时对仍活动的轮次调用 `turn/interrupt`。本机只读沙箱仍可读取文件，生产接入前应把文件和可用工具限制到用户授权的范围。

如果必须由客户端精确发起 N 个任务，按用户选择创建 N 个独立的只读线程，并行提交不同的任务。等它们各自完成或失败后，把成功结果和缺失项交给一次独立汇总。界面将其标为“独立会话”，单独统计失败和取消。两人加汇总至少发起三轮模型任务，会增加用量。客户端只能保证发起数量，无法保证每一轮都成功。

**验收标准**

- 请求两名，主任务有文本但无活动，显示未确认。
- 同一条启动记录重复两次，仍只有一名，完成数为零。
- 只收到工具创建成功和 `pendingInit`，完成数为零。
- 两名中一名完成、一名中断，报告完成一名和中断一名。
- 两个不同的子线程各完成一次，主任务也成功，才能确认本轮的两名子代理都完成。追问时清空本轮统计，排除旧轮次和无关线程。
