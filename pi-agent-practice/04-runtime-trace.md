# 实践 04：Pi Agent 的模型调用与运行流程

## 1. 源码修改

文件：`packages/agent/src/agent-loop.ts`

### 1.1 模型请求前

当前源码在第 361 行附近调用 `streamFunction(...)`。插入位置如下：

```ts
console.error("[P4] Agent 即将请求模型");
const response = await streamFunction(config.model, llmContext, {
	...config,
	apiKey: resolvedApiKey,
	signal,
});
```

### 1.2 工具结果加入上下文后

当前源码的 `for` 循环在第 243 行附近。插入位置如下：

```ts
for (const result of toolResults) {
	currentContext.messages.push(result);
	console.error("[P4] 工具结果已加入上下文");
	newMessages.push(result);
}
```

完整 diff 已保存到个人材料中的 `evidence/04-source-changes.diff`。

![agent-loop.ts 中两处 P4 日志](images/04-agent-loop.png)

## 2. 重新构建

执行：

```powershell
npm run build:offline
```

结果：

```text
Built packages\coding-agent\dist\bundle (56 files, 8.3 MiB)
BUILD_EXIT_CODE=0
```

完整日志保存在 `evidence/04-build.log`。

## 3. 运行测试文件

在仓库根目录创建 `practice4.txt`：

```text
实验代号：LR-CLX-7319
```

启动构建产物：

```powershell
node .\packages\coding-agent\dist\bundle\cli.js
```

## 4. 会话 A：直接问答

输入：

```text
请直接用一句话解释什么是 Git 分支。
```

预期：

- 不调用文件工具。
- 典型情况下只出现一次 `[P4] Agent 即将请求模型`。
- 模型直接返回解释。

实际记录：

> 待模型账号登录后补入。截图命名：`images/04-session-a.png`。

## 5. 会话 B：读取文件

新建会话后输入：

```text
请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。
```

预期日志顺序：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

实际记录：

> 待模型账号登录后补入。截图命名：`images/04-session-b-1.png`、`images/04-session-b-2.png`。

## 6. 两次运行对比

| 项目 | 会话 A | 会话 B |
|---|---|---|
| 用户输入 | 直接解释 Git 分支 | 要求读取 `practice4.txt` |
| 是否调用工具 | 预期否 | 预期调用 `read` |
| 模型请求轮数 | 预期 1 | 预期 2 |
| 最终结果 | 待补 | 应返回 `LR-CLX-7319` |

谁实际读了文件：不是模型直接读取，而是 Agent 根据模型产生的工具调用执行 `read` 工具；`read.ts` 通过 `fs/promises.readFile()` 读取文件，再作为工具结果返回。

下一轮模型请求多带了什么：多带了 `toolResult` 消息，其中包含文件路径、内容和读取结果。`agent-loop.ts` 把它加入 `currentContext.messages` 后再次请求模型。

## 7. 调用链

```mermaid
flowchart LR
  user["用户输入"] --> codingAgent["coding-agent<br/>interactive-mode.ts"]
  codingAgent --> session["AgentSession.prompt()"]
  session --> agent["Agent.prompt()"]
  agent --> loop["agent-loop.ts"]
  loop -->|"[P4] Agent 即将请求模型"| ai["ai 适配器"]
  ai --> remote["远程模型服务"]
  remote -->|toolCall: read| loop
  loop --> read["read 工具<br/>fs/promises.readFile"]
  read --> loop
  loop -->|"[P4] 工具结果已加入上下文"| loop
  loop --> ai
  ai --> remote
  remote -->|最终回复| codingAgent
```

可编辑源：[`diagrams/04-runtime-flow.mmd`](diagrams/04-runtime-flow.mmd)。

![模型请求与工具结果回填流程](images/04-runtime-flow.png)

## 8. 原理

模型本身只能产生“我要调用 read”的结构化工具调用，不能直接访问本机文件。实际读取由本地 Agent/工具层执行。工具结果必须加入会话上下文，并触发下一次模型请求，模型才能基于文件内容生成最终回答。
