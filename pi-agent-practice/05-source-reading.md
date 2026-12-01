# 实践 05：Pi Agent 源码泛读与功能定位

## 1. A 阶段输入

创建仓库根目录文件 `handoff.txt`：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile river-LR-7319
```

启动本地构建版 Pi 后输入：

```text
请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。
```

模型会话截图和实际回复待账号登录后补入。

## 2. 单轮工具调用的代码级时序

关键源码位置：

1. 用户提交：`coding-agent/src/modes/interactive/interactive-mode.ts` 的 `defaultEditor.onSubmit`，当前约第 3077 行。
2. 会话调用：同一文件在约第 3246 行调用 `this.session.prompt(text)`。
3. Agent 会话：`coding-agent/src/core/agent-session.ts` 的 `prompt()`（约第 1321 行）最终调用 `this.agent.prompt(messages)`（约第 1217 行）。
4. Agent 入口：`agent/src/agent.ts` 的 `Agent.prompt()`（约第 366 行）。
5. Agent 循环：`agent/src/agent-loop.ts` 调用 `streamFunction` 请求模型，并发出 `message_update`、`message_end`。
6. 工具执行：`read` 工具位于 `coding-agent/src/core/tools/read.ts`，默认使用 `fs/promises.readFile()` 缓冲读取文件。
7. 工具结果：`agent-loop.ts` 把工具结果 `push` 到 `currentContext.messages`，随后再次请求模型。
8. 回复显示：`interactive-mode.ts` 处理 `message_update`（约第 3365 行）和 `message_end`（约第 3400 行），刷新流式组件和最终消息。

```mermaid
sequenceDiagram
  actor User as 用户
  participant UI as interactive-mode.ts
  participant Session as AgentSession
  participant Agent as Agent / agent-loop
  participant AI as ai 适配器
  participant Remote as 远程模型
  participant Read as read 工具

  User->>UI: 提交 read handoff.txt 请求
  UI->>Session: session.prompt(text)
  Session->>Agent: agent.prompt(messages)
  Agent->>AI: streamFunction(model, context)
  AI->>Remote: 模型请求（含 read 工具定义）
  Remote-->>AI: toolCall(read, handoff.txt)
  AI-->>Agent: 流式消息/message_end
  Agent->>Read: execute(path)
  Read-->>Agent: toolResult(文件内容)
  Agent->>Agent: currentContext.messages.push(result)
  Agent->>AI: 第二轮 streamFunction
  AI->>Remote: 请求中附带 toolResult
  Remote-->>AI: 最终文本回复
  AI-->>Agent: message_update / message_end
  Agent-->>UI: 事件转发
  UI-->>User: 显示最终回复
```

可编辑源：[`diagrams/05-tool-call-sequence.mmd`](diagrams/05-tool-call-sequence.mmd)。

![单轮工具调用时序图](images/05-tool-call-sequence.png)

## 3. B 阶段：恢复会话与新建会话

### 3.1 恢复原会话

命令：

```powershell
node .\packages\coding-agent\dist\bundle\cli.js -c
```

源码路径：

- `cli/args.ts` 把 `-c` 解析成 `continue: true`。
- `main.ts` 在 `parsed.continue` 分支调用 `SessionManager.continueRecent(cwd, sessionDir)`。
- `SessionManager` 打开当前目录最近的会话文件，恢复消息历史。

然后输入：

```text
接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。
```

预期：恢复后的历史中包含 `river-LR-7319`，模型无需重新读取文件即可回答。

实际结果：待模型账号登录后补入。

### 3.2 新建会话

输入 `/new`，再发送完全相同的提示词。新会话历史为空，不应包含 A 阶段读取到的命令。

实际结果：待模型账号登录后补入。

## 4. 会话恢复对照图

```mermaid
flowchart TD
  A["A 阶段结束<br/>历史中已有 handoff.txt 内容"] --> B{"如何继续？"}

  B -->|"node .../cli.js -c"| C["SessionManager.continueRecent()"]
  C --> D["打开最近 session jsonl"]
  D --> E["恢复历史消息"]
  E --> F["用户输入 README 请求"]
  F --> G["请求模型：历史消息 + 新请求"]
  G --> H["回答可包含 river-LR-7319"]

  B -->|"/new"| I["创建空历史新会话"]
  I --> J["用户输入相同 README 请求"]
  J --> K["请求模型：仅新请求"]
  K --> L["不知道 river-LR-7319<br/>可能要求重新读文件"]
```

可编辑源：[`diagrams/05-session-restore.mmd`](diagrams/05-session-restore.mmd)。

![恢复旧会话与新建会话对照](images/05-session-restore.png)

## 5. 证据位置

- `images/05-tool-call.png`
- `images/05-resume.png`
- `images/05-new-session.png`
