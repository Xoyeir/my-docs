# 实践 02：组织建仓与 Pi Agent 源码分析

## 1. 源码获取

- 小组 Organization：`Learning-Rate-LR`
- 小组仓库：https://github.com/Learning-Rate-LR/pi-hunnu-2026
- 本地目录：`D:\workshop\projects\my-docs\pi-hunnu-2026`
- 当前分支：`main`
- 基线提交：`1e0fe20497ede31346957636d1ee38a2e61f69d0`
- 远端：`origin https://github.com/Learning-Rate-LR/pi-hunnu-2026.git`
- clone 时工作区干净，后续分析未覆盖已有源码。

实践用的个人修改隔离在 `homework/chenlingxiang` 分支，`main` 保留小组基线。

![小组 Organization 仓库](images/02-group-repo.png)

![本地仓库、分支与提交号](images/02-repo-info.png)

## 2. 当前版本与作业表格的差异

作业表格列出了 `schema`、`codemode`、`mcp`、`env` 等子目录，但当前小组仓库已经发生重构：

- `schema` 不再作为独立工作区。类型和校验主要位于 `packages/telemetry/src/index.ts`、`packages/ai/src/utils/validation.ts` 等位置。
- `codemode` 在当前仓库中没有对应包或源码目录。全仓搜索 `codemode`/`code mode` 未发现独立实现。
- `mcp` 不再内置于 `coding-agent`。`packages/coding-agent/README.md` 明确写明 “No MCP”，需要时通过扩展或 `pi-mcp-adapter` 一类包增加。
- `env` 不再作为独立包。Node.js 环境抽象位于 `packages/agent/src/harness/env/nodejs.ts`，Bun/sandbox 环境处理位于 `packages/coding-agent/src/bun/`。
- 当前构建还新增了 `session-backends/sqlite-node`、`protocol`、`client`、`server`、`coding-agent` 等工作区。

因此下面的分析和依赖图以当前 `main` 源码为准，不把旧作业表格中的文件夹名直接当作现存包名。

## 3. 构建顺序

根 `package.json` 的 `scripts.build` 按以下顺序调用子包：

```text
chord
  -> tui
  -> telemetry
  -> ai
  -> durable
  -> agent
  -> session-backends/sqlite-node
  -> protocol
  -> client
  -> server
  -> coding-agent
```

这个顺序大体满足依赖的拓扑关系，但并不表示相邻构建的包一定互相依赖。例如 `tui` 与 `telemetry` 都先于 `ai` 构建，但 `tui` 本身不依赖 `telemetry`。

## 4. 模块分析

| 子模块 | 主要功能 | 本模块 build 做什么、生成什么 | 直接依赖的内部模块 | 依据 |
|---|---|---|---|---|
| `telemetry` | 定义与厂商无关的遥测契约、事件和 schema 类型辅助 | `tsgo -p tsconfig.build.json`，生成 `packages/telemetry/dist` | 无 | `packages/telemetry/package.json`、`src/index.ts` |
| `schema`（当前为内嵌能力） | 遥测 schema 定义、工具参数 JSON Schema/TypeBox 校验 | 随 `telemetry`、`ai` 或 `agent` 一起编译，不再单独生成包 | 无独立内部包 | `telemetry/src/index.ts`、`ai/src/utils/validation.ts` |
| `chord` | Application composition runtime：服务、插件 facet、复制状态和远程服务边界 | `tsgo`，生成 `packages/chord/dist` | 无 | `packages/chord/package.json`、`README.md` |
| `tui` | 终端组件、差分渲染、编辑器、滚动、终端图片和主题 | `tsgo`，生成 `packages/tui/dist`；原生构建是单独命令 | 无 | `packages/tui/package.json`、`README.md` |
| `codemode`（当前不存在） | 当前版本没有对应独立包或源码目录 | 无独立 build 步骤 | 无 | 全仓搜索 `codemode` 没有实现 |
| `mcp`（当前外置） | MCP 连接一般由扩展提供，不属于核心构建 | 无内置 build 步骤；安装扩展后由扩展加载 | 核心不直接依赖 | `coding-agent/README.md` 的 “No MCP” |
| `ai` | 统一模型/API 适配器、模型目录、工具 schema、流式响应 | 先联网生成模型目录，再 `tsgo` 并复制 provider data 到 `dist` | `telemetry` | `packages/ai/package.json`、`scripts/generate-models.ts` |
| `durable` | 持久会话、任务和文档运行时 | `tsgo`，生成 `packages/durable/dist` | `chord`、`ai` | `packages/durable/package.json`、`README.md` |
| `env`（当前为内嵌能力） | Node 文件系统、进程、终端等执行环境抽象 | 随 `agent` 和 `coding-agent` 编译 | 作为父包内部代码，无独立包依赖 | `packages/agent/src/harness/env/nodejs.ts`、`coding-agent/src/bun/` |
| `agent` | 通用 Agent 状态机、循环、工具执行、事件流和会话上下文 | `tsgo`，生成 `packages/agent/dist` | `chord`、`ai`、`telemetry` | `packages/agent/package.json`、`src/agent.ts`、`src/agent-loop.ts` |
| `coding-agent` | CLI、TUI、命令、工具、会话、配置、扩展和资源加载 | 先 unbundled `tsgo`，再生成 `dist/bundle` | `chord`、`agent`、`ai`、`tui`、`client`、`protocol`、`server` | `packages/coding-agent/package.json`、`scripts.build` |
| `session-backends/sqlite-node` | Node SQLite 会话存储后端 | `tsgo` 后复制数据库迁移文件 | `agent`、`ai` | `packages/session-backends/sqlite-node/package.json` |
| `protocol` | 远程会话的传输无关 CBOR 协议 | `tsgo`，生成协议包 | `chord` | `packages/protocol/package.json` |
| `client` | 远程会话客户端 | `tsgo` | `chord`、`protocol` | `packages/client/package.json` |
| `server` | 实验性远程会话服务端 | `tsgo` | `chord`、`agent`、`protocol` | `packages/server/package.json` |

## 5. 模块层级与依赖关系

箭头方向统一为“使用方 -> 被依赖方”。完整可编辑源见
[`diagrams/02-module-dependencies.mmd`](diagrams/02-module-dependencies.mmd)。

```mermaid
flowchart LR
  subgraph Foundation["基础层"]
    chord["chord<br/>组合运行时"]
    tui["tui<br/>终端界面"]
    telemetry["telemetry<br/>遥测与 schema"]
    schema["schema<br/>内嵌于 telemetry / ai"]
  end

  subgraph Runtime["运行时与能力层"]
    ai["ai<br/>模型与 API"]
    durable["durable<br/>持久运行时"]
    env["env<br/>内嵌于 agent / coding-agent"]
  end

  subgraph AgentLayer["Agent 层"]
    agent["agent<br/>循环、工具、状态"]
  end

  subgraph Transport["传输与会话层"]
    sqlite["session-backends/sqlite-node"]
    protocol["protocol"]
    client["client"]
    server["server"]
  end

  subgraph CLI["应用层"]
    codingAgent["coding-agent<br/>CLI 与交互界面"]
  end

  externalMCP["mcp<br/>外部扩展"]
  missingCodeMode["codemode<br/>当前版本不存在"]

  ai --> telemetry
  durable --> chord
  durable --> ai
  agent --> chord
  agent --> ai
  agent --> telemetry
  sqlite --> agent
  sqlite --> ai
  protocol --> chord
  client --> chord
  client --> protocol
  server --> chord
  server --> agent
  server --> protocol
  codingAgent --> chord
  codingAgent --> agent
  codingAgent --> ai
  codingAgent --> tui
  codingAgent --> client
  codingAgent --> protocol
  codingAgent --> server
  schema -.-> telemetry
  schema -.-> ai
  env -.-> agent
  env -.-> codingAgent
  externalMCP -.-> codingAgent
  missingCodeMode -.-> codingAgent
```

层级划分依据：

1. 基础层不依赖其他 Pi 工作区，或只提供被广泛复用的基础设施。
2. 运行时层封装模型、持久状态和执行环境。
3. Agent 层把模型、工具和状态组织成可运行循环。
4. 传输与会话层把 Agent 能力扩展到 SQLite、远程协议和服务端。
5. `coding-agent` 组合上述能力，对用户提供 CLI/TUI。

![模块层级与直接依赖](images/02-module-dependencies.png)

## 6. 三个问题

### 6.1 根目录与子模块的 `npm run build` 分别做什么？

根目录和子模块的 `npm run build` 都先读取各自最近的 `package.json` 中的 `scripts.build`。npm 本身不规定构建流程，只是执行其中定义的命令。

根目录的脚本负责编排：用 `cd` 和 `&&` 按顺序进入各工作区，前一步成功才执行下一步。

子模块根据自己的 `tsconfig.build.json` 执行 TypeScript 编译。`ai` 更特殊：先运行 `scripts/generate-models.ts` 拉取模型目录并生成 provider 数据，再执行类型检查和数据复制。`coding-agent` 还会在 unbundled 构建后调用 `scripts/build-coding-agent-bundle.mjs` 生成发布用 bundle。

### 6.2 构建顺序和模块依赖有什么关系？

构建顺序基本是依赖图的拓扑排序：被依赖的包先构建，使用方后构建，保证导入的类型和产物存在。

但相邻构建的模块不一定直接依赖。例如：

- `chord` 和 `tui` 都在前部，但二者没有依赖关系。
- `tui` 在 `telemetry` 前构建，但 `tui` 不依赖 `telemetry`。
- `durable` 在当前构建序列中紧随 `ai`，但它同时依赖 `chord` 和 `ai`，而非只依赖相邻包。

### 6.3 一条至少涉及三个模块的依赖路径

选择：

```text
coding-agent -> agent -> ai -> telemetry
```

- `coding-agent` 负责接收用户输入、组织会话并调用 Agent。
- `agent` 负责运行循环、维护上下文、执行工具。
- `ai` 负责把统一请求转换成具体模型提供商协议。
- `telemetry` 提供可复用的事件/schema 契约。

另一条较短路径是 `coding-agent -> agent -> chord`：`coding-agent` 通过 Agent 使用 Chord 的服务组合与运行时能力。

## 7. 本次重点分析

本人重点分析了 `agent` 与 `coding-agent`：

- `agent/src/agent.ts` 暴露 `Agent.prompt()` 和 `continue()`。
- `agent/src/agent-loop.ts` 组织模型请求、流式消息、工具调用和工具结果回填。
- `coding-agent/src/modes/interactive/interactive-mode.ts` 接收用户提交并订阅 `message_update`、`message_end` 事件显示回复。
- `coding-agent/src/core/agent-session.ts` 负责会话持久化、恢复和模型状态。

## 8. 截图

![根 package.json 配置](images/02-package-config.png)

来源截图：

- `images/02-repo-info.png`
- `images/02-package-config.png`
- `images/02-module-dependencies.png`
